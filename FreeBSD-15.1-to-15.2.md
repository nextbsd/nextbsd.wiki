# FreeBSD 15.1 → 15.2: what broke in our patches

NextBSD 27.1.0, December 2026: main (Continuous) moved from releng/15.1 to releng/15.2; Beta stays on releng/15.1. This page records which of the kernel's patches (`nextbsd-kernel/patches`) and the world's (`nextbsd-freebsd-compat/patches`) broke and why. The method and the kinds of breakage, which come back at every move, are in [Minor version bump](Minor-Version-Bump#moving-to-a-new-freebsd-point-release). Each move gets its own page like this one: the next is 15.2 → 15.3.

Kernel: 136 patches. 4 dropped, 12 fixed by hand, 4 merged by `git am --3way` and regenerated, and the other 116 applied as they were. World: 23 patches; 3 fixed by hand and 3 added. FreeBSD's LLVM moved from 19.1.7 to 21.1.8; NextBSD stays on clang 19.1.7.

_Status: all of these apply in order to releng/15.2 (188a89823), and the tree they give matches the rebased branch. Kernel and world build on both architectures. The kernel PR's boot smoke tests fail, as expected, until the kexts are rebuilt (see "The kext ABI moved" below); this page will say when they pass._

## Kext repos

The kext repos build against the published kernel SDK, so their breakage only shows once the kernel is merged. On 15.2:

| Repo | What broke | Why | Fix |
|---|---|---|---|
| kexts | `LinuxKpiWlan` not built | #36 built a patched copy of `linux_80211.c` to carry stable/15's station fix (dada5634d4d2). 15.2 includes it, so the patch failed as "previously applied". The copy's source list also lacked 15.2's new `linuxkpi_80211_pm.c`. | Build FreeBSD's `sys/modules/linuxkpi_wlan` again (kexts#59). The beta branch keeps the backport. |
| graphics | `virtio_gpu` redefinitions | 15.2's LinuxKPI adds `vmemdup_user()` and `dma_sync_sgtable_for_device()`, which our `virtgpu_drv.h` defined itself. | Use LinuxKPI's (graphics#147). |
| graphics | `lkpi_pci_msi_desc_alloc` conflicting types | We vendor LinuxKPI's `interrupt.h` for the #51 IRQ dispatcher; 15.2 added a prototype there (`unsigned int` argument) that our copy lacked. | Take 15.2's change into our copy. |
| audio, nvidia | nothing | | Rebuilt as they were. |

Check at each move: backports in the kext repos that the new branch already has, local shims that the new LinuxKPI now defines, and LinuxKPI headers we vendor (`graphics/lkpi/linux/`) against upstream's changes to the same files.

## The kext ABI moved

15.2 changes LinuxKPI structures that the DRM kexts compile against: `struct scatterlist` gains `dma_length`, and `struct dev_pm_info` (embedded in `struct device`) gains `can_wakeup`. Kexts built against the 15.1 kernel still load, since both report ABI 27.1, but they crash. The kernel PR's smoke image uses the kexts published on `continuous`, so both smoke tests panicked right after a DRM driver attached. In QEMU, `virtio_gpu`'s `drm_gem_shmem_get_pages_sgt` handed a 15.1-shaped scatterlist to the kernel's `linux_dma_map_sg_attrs`. The same image without a GPU booted cleanly.

So the kernel PR's smoke test **cannot pass before the merge**. The order is: merge the kernel, let it publish, rebuild every kext repo on its SDK, then re-run the kernel smoke test. Expect this at every point-release move: diff `sys/compat/linuxkpi/common/include` for struct changes to know in advance.


## Dropped (kernel)

| Patch | Why |
|---|---|
| `0073` linsysfs DRM render node entries | 15.2 creates the render node entries for PCI display devices itself (`226:128+N`, `renderDN`). Our platform-device code (`0102`) still needs its own. |
| `0104` cuse server reference leak | Backport; in 15.2 exactly as carried (reverses cleanly). |
| `0105` cuse server cleanup | Backport; in 15.2 with small changes. It no longer reverses, but all 14 lines it adds are in 15.2's `cuse.c`. |
| `0127` linux epoll_pwait signal mask | Backport; in 15.2. |

## Fixed by hand (kernel)

| Patch | Kind | What changed in 15.2 and what we did |
|---|---|---|
| `0001` lkmnosys syscall band | Numbers taken | 15.2 adds system calls 603–605 (`pdopenpid`, `pddupfd`, `pdptrace`). Our 48 dynamic slots move to 606–653. mach.ko finds its slots at load and publishes them in `sysctl mach.syscall.<name>`, so nothing else hard-codes the numbers. |
| `0029` reap orphans adopted by init | Surrounding lines, **and API changed** | `proc.h` lost a blank line next to our `P2_ORPHAN_AUTOREAP` (bit `0x04000000` is still free). Worse, it applied but was wrong: 15.2's `proc_reap()` takes a fifth argument, the reference being dropped. A zombie is freed only when no reference is left (`p_zombieref`: the parent's and an open process descriptor's). Our sweep stands in for the parent, so it now drops `PZOMBIEREF_PARENT`, and it skips zombies whose process descriptor is still open: those are freed when the descriptor closes. Without that skip, the sweep would find the same zombie again forever. |
| `0037` flag processes orphaned onto the reaper | Restructured | 15.2's `procdesc_close()` now checks `p_zombieref` before reparenting. Our flag is set just before `proc_reparent()` in the branch that isn't traced, as before. |
| `0038` LinuxKPI `dma_alloc_wc` | Surrounding lines, **and FreeBSD did part of the job** | Our wrappers go before `struct lkpi_devres_dmam_coherent` in `linux_pci.c`. `0039` and `0043` then applied (cascade). It applied, but the first build failed: 15.2 adds real `dma_alloc_noncoherent()`/`dma_free_noncoherent()` (ath11k Wi-Fi uses them), and `0038`'s stopgap versions defined them again. `0038` now leaves them to 15.2. A patch that applies can still clash with what the new branch added. |
| `0054` map scatterlist entries one by one | Restructured | 15.2 fixed the sync directions in `linux_dma_map_sg_attrs()`/`unmap` (to device = PREWRITE, both = PREWRITE\|PREREAD). Our per-entry loop now uses 15.2's directions. |
| `0055` zero from `dma_map_sg_attrs` is failure | Surrounding lines | Goes after 15.2's new `orig_nents` line in `dma_map_sgtable()`. |
| `0082` extent-map swap pager | Surrounding lines | `geom_vfs.h` changed around our declarations. 15.2's new `g_vfs_close_unlocked()` calls `g_vfs_close()`, so our accounting still sees every close. |
| `0096` text console for boot prompts and fatal traps | Surrounding lines | 15.2 now unmutes the console in `parse_dir_ask()` itself; we still leave the boot splash, which covers the console. `trap_diag()` gained an argument (we don't call it). |
| `0102` linsysfs entries for platform DRM devices | FreeBSD did part of the job | With `0073` gone, `0102` now brings the shared helper (`linsysfs_create_drm_minor()`, `LINSYSFS_DRM_MAJOR`) itself, for platform devices only, and leaves 15.2's PCI code alone. |
| `0112` virtio_gpu hands over to VirtIOGraphics | Surrounding lines | 15.2 added a `VTGPU_FORMAT` block after our defines. The feature bits we use are all in 15.2's `virtio_gpu.h`. |
| `0113` `ostype` jail parameter | Restructured | 15.2 names jail options with `JAIL_PARAM_*` macros. Ours stays a literal `"ostype"`, next to `osrelease` as before. |
| `0120` kick the reap sweep from `procdesc_close` | Restructured | 15.2 moved the unlocking into a new `procdesc_close_tail()`. Our kick must run with no locks held, so it goes after that call. |

## Merged by `git am --3way`, regenerated (kernel)

`0036`, `0081`, `0090` and `0092` applied with a 3-way merge but not with the build's plain `git apply`. Only their context lines changed.

## World

| Patch | Kind | What changed in 15.2 and what we did |
|---|---|---|
| `0001` crtbrand ABI note | Numbers | 15.2 hard-codes `1502000` instead of `1501000`. We still use `__FreeBSD_version`. |
| `0006` public libzstd | Surrounding lines | 15.2 dropped the `deprecated` source directory from libzstd's Makefile, and `ObsoleteFiles.inc` has newer entries at the top. |
| `0018` loader images | Surrounding lines | `gfxfb_blt()` gained a shadow framebuffer path; our helper goes before it. |
| `0024` libcasper `pdfork` fallback (new) | Version check flips | 15.2's Casper uses `pdfork(PD_NOWAITPID)` and retries without the flag on kernels that don't have it, but only when `__FreeBSD_version < 1700000`. At 27xxxxx that retry would be compiled out, though a NextBSD world can run on an older kernel while it upgrades or switches channels. `0024` keeps it. |
| `0025` C++ warnings under clang 19 (new) | Compiler gate | 15.2's `bsd.sys.mk` turns off `-Wc++20-extensions`, `-Wc++23-lambda-attributes` and `-Wnullability-completeness` for C++ only from clang 21. Its libc++ 21 headers need that, and world builds with `-Wsystem-headers -Werror`, so with our clang 19 every C++ program failed. `0025` applies them from clang 19. The version audit couldn't see it: it is a `COMPILER_VERSION` gate in `share/mk`, not a `__FreeBSD_version` one. |
| `0026` no zfsd, no libdevdctl (new) | Not needed | Both unused on NextBSD; libdevdctl was the first program to hit the `0025` failure, which is how we noticed (nextbsd/nextbsd#1045). |

The version audit found nothing else new in the world. In the kernel it found OpenZFS's `nvpair.c` (`0106`, still needed) and `efiio.h` (world `0005`, still needed). `bnxt`'s check is true both ways and needs no patch.

## Not a patch, but part of the move

- **FreeBSD's LLVM went 19.1.7 → 21.1.8; ours didn't.** We first bumped the toolchain to match, then dropped it: 15.2's libc++ supports Clang 19 and later, FreeBSD's own CI cross-builds 15.2 with older clangs, and moving the compiler would also have moved GNUstep, the WebKit SDK, Mesa and the on-device clang. The toolchain, its static LLVM, mesa-clc and the on-device clang (triple `*-freebsd15.1`) stay as they are.
- **Our fork had no `releng/15.2`.** freebsd-src's Sync Fork job now syncs both branches. Only `CHAIN_BRANCH` starts the build chain.
- **The automatic kext builds don't start** (their dispatch token returns 403, nextbsd-kernel#463). Start them by hand after the kernel.
