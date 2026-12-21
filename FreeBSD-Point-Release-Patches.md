# FreeBSD point-release move: what broke in our patches

NextBSD carries source patches on top of FreeBSD: the kernel's in `nextbsd-kernel/patches`, the world's in `nextbsd-freebsd-compat/patches`. When main moves to a new FreeBSD branch (releng/15.1 → releng/15.2, then 15.3, 16.0…), some of them stop applying, and some still apply but are wrong. This page records what broke at each move and why, grouped by kind, because the same kinds come back every time.

The build order and the pins are in [Minor version bump](Minor-Version-Bump#moving-to-a-new-freebsd-point-release).

## How to rebase a series

1. Check out the new branch, and fetch the old one into the same checkout (shallow is fine). `git am --3way` needs the old files to merge against.
2. Replay the series with `git am --3way`, one patch at a time. Stop at the first failure.
3. When the 3-way merge can't do it, reset the files, run `git apply --reject` on that patch, and place each `.rej` hunk by hand in the new code. Read the new code around it first: the hunk may belong somewhere else now.
4. `git am --continue`, and go on.
5. When every patch is in, regenerate **every** patch file from the commits (`git format-patch --zero-commit`), not only the ones fixed by hand. A patch that `git am --3way` merged by itself still fails the build's plain `git apply`.
6. Check the result: apply the stored patch files with plain `git apply`, in `series` order, to a clean checkout of the new branch. Then compare that tree with the rebased branch; there must be no difference.
7. Look again at every patch that changes or calls a FreeBSD function. A patch can apply without a conflict and still be wrong (see "Applies, but the API changed" below).

## Kinds of breakage

### Already in FreeBSD: drop the patch

Backports from FreeBSD main reach the next point release. Look for them first.

- `git apply -R --check` finds a backport that is in the new branch exactly as we carried it.
- Upstream often changes a fix slightly on the way, so it no longer reverses cleanly. Then grep the new branch for the lines the patch adds. If they are all there, drop it.
- A NextBSD patch can be made unneeded by FreeBSD doing the same job its own way. Read what the new branch does before rebasing the patch.

### Only the surrounding lines changed

Most failures. The patch's own lines are still right, but FreeBSD changed the lines around them: a new `#define` next to ours, a function moved, a comment reworded, a blank line gone. Place the hunk by hand in the same spot.

One failure can cause others: a later patch that depends on an earlier one fails only because the earlier one did. Fix the first failure and replay again before working on the later ones.

### FreeBSD restructured the code

FreeBSD moved the code our patch touches into a helper, split a function, or renamed things. Find where the same work happens now, and make the same change there. Our change itself stays the same.

### Numbers FreeBSD has now taken

FreeBSD adds system calls, flags and IDs. A patch that reserves a range of numbers must move above whatever FreeBSD now uses.

### Applies, but the API changed

The dangerous kind. A FreeBSD function gets a new argument or a new rule, and our code calls it the old way. A missing argument stops the compile. A changed rule doesn't, and the patch still looks fine.

Before moving, list the FreeBSD functions our patches call or change, and diff each one between the old and new branch.

### Version checks that flip

NextBSD's `__FreeBSD_version` is 27xxxxx, above every FreeBSD version. Each new branch adds code like `#if __FreeBSD_version < 1700000` or `>= 1600000`, which then takes the path FreeBSD meant for a future version. Audit the whole tree for these at every move. The audit must compare the numbers as numbers, not as text.

### The compiler moved (we don't follow)

A point release can import a new LLVM. **NextBSD doesn't follow it within a major:** clang 19.1.7 is the compiler for all of NextBSD 27.x (FreeBSD 15.x), like an LTS distribution's toolchain, and LLVM moves with 16.0. This works because NextBSD's base ships no compiler; base only provides headers and libraries. At each move, check that the new libc++ still supports our clang, and that the kernel and world build with it. If one ever doesn't, the maintainer decides; LLVM is never bumped as a side effect. The rule is in the freebsd-base-bump skill.

## releng/15.1 → releng/15.2 (27.1.0, December 2026)

Kernel: 136 patches. 4 dropped, 12 fixed by hand, 4 merged by `git am --3way` and regenerated, and the other 116 applied as they were. World: 23 patches; 3 fixed by hand and 1 added. FreeBSD's LLVM moved from 19.1.7 to 21.1.8; NextBSD stays on clang 19.1.7.

_Status: all of these apply in order to releng/15.2 (188a89823), and the tree they give matches the rebased branch. CI builds and boot tests are still to come; this page will say when they have passed._

### Dropped (kernel)

| Patch | Why |
|---|---|
| `0073` linsysfs DRM render node entries | 15.2 creates the render node entries for PCI display devices itself (`226:128+N`, `renderDN`). Our platform-device code (`0102`) still needs its own. |
| `0104` cuse server reference leak | Backport; in 15.2 exactly as carried (reverses cleanly). |
| `0105` cuse server cleanup | Backport; in 15.2 with small changes. It no longer reverses, but all 14 lines it adds are in 15.2's `cuse.c`. |
| `0127` linux epoll_pwait signal mask | Backport; in 15.2. |

### Fixed by hand (kernel)

| Patch | Kind | What changed in 15.2 and what we did |
|---|---|---|
| `0001` lkmnosys syscall band | Numbers taken | 15.2 adds system calls 603–605 (`pdopenpid`, `pddupfd`, `pdptrace`). Our 48 dynamic slots move to 606–653. mach.ko finds its slots at load and publishes them in `sysctl mach.syscall.<name>`, so nothing else hard-codes the numbers. |
| `0029` reap orphans adopted by init | Surrounding lines, **and API changed** | `proc.h` lost a blank line next to our `P2_ORPHAN_AUTOREAP` (bit `0x04000000` is still free). Worse, it applied but was wrong: 15.2's `proc_reap()` takes a fifth argument, the reference being dropped. A zombie is freed only when no reference is left (`p_zombieref`: the parent's and an open process descriptor's). Our sweep stands in for the parent, so it now drops `PZOMBIEREF_PARENT`, and it skips zombies whose process descriptor is still open: those are freed when the descriptor closes. Without that skip, the sweep would find the same zombie again forever. |
| `0037` flag processes orphaned onto the reaper | Restructured | 15.2's `procdesc_close()` now checks `p_zombieref` before reparenting. Our flag is set just before `proc_reparent()` in the branch that isn't traced, as before. |
| `0038` LinuxKPI `dma_alloc_wc` | Surrounding lines | Our wrappers go before `struct lkpi_devres_dmam_coherent` in `linux_pci.c`. `0039` and `0043` then applied (cascade). |
| `0054` map scatterlist entries one by one | Restructured | 15.2 fixed the sync directions in `linux_dma_map_sg_attrs()`/`unmap` (to device = PREWRITE, both = PREWRITE\|PREREAD). Our per-entry loop now uses 15.2's directions. |
| `0055` zero from `dma_map_sg_attrs` is failure | Surrounding lines | Goes after 15.2's new `orig_nents` line in `dma_map_sgtable()`. |
| `0082` extent-map swap pager | Surrounding lines | `geom_vfs.h` changed around our declarations. 15.2's new `g_vfs_close_unlocked()` calls `g_vfs_close()`, so our accounting still sees every close. |
| `0096` text console for boot prompts and fatal traps | Surrounding lines | 15.2 now unmutes the console in `parse_dir_ask()` itself; we still leave the boot splash, which covers the console. `trap_diag()` gained an argument (we don't call it). |
| `0102` linsysfs entries for platform DRM devices | FreeBSD did part of the job | With `0073` gone, `0102` now brings the shared helper (`linsysfs_create_drm_minor()`, `LINSYSFS_DRM_MAJOR`) itself, for platform devices only, and leaves 15.2's PCI code alone. |
| `0112` virtio_gpu hands over to VirtIOGraphics | Surrounding lines | 15.2 added a `VTGPU_FORMAT` block after our defines. The feature bits we use are all in 15.2's `virtio_gpu.h`. |
| `0113` `ostype` jail parameter | Restructured | 15.2 names jail options with `JAIL_PARAM_*` macros. Ours stays a literal `"ostype"`, next to `osrelease` as before. |
| `0120` kick the reap sweep from `procdesc_close` | Restructured | 15.2 moved the unlocking into a new `procdesc_close_tail()`. Our kick must run with no locks held, so it goes after that call. |

### Merged by `git am --3way`, regenerated (kernel)

`0036`, `0081`, `0090` and `0092` applied with a 3-way merge but not with the build's plain `git apply`. Only their context lines changed.

### World

| Patch | Kind | What changed in 15.2 and what we did |
|---|---|---|
| `0001` crtbrand ABI note | Numbers | 15.2 hard-codes `1502000` instead of `1501000`. We still use `__FreeBSD_version`. |
| `0006` public libzstd | Surrounding lines | 15.2 dropped the `deprecated` source directory from libzstd's Makefile, and `ObsoleteFiles.inc` has newer entries at the top. |
| `0018` loader images | Surrounding lines | `gfxfb_blt()` gained a shadow framebuffer path; our helper goes before it. |
| `0024` libcasper `pdfork` fallback (new) | Version check flips | 15.2's Casper uses `pdfork(PD_NOWAITPID)` and retries without the flag on kernels that don't have it, but only when `__FreeBSD_version < 1700000`. At 27xxxxx that retry would be compiled out, though a NextBSD world can run on an older kernel while it upgrades or switches channels. `0024` keeps it. |

The version audit found nothing else new in the world. In the kernel it found OpenZFS's `nvpair.c` (`0106`, still needed) and `efiio.h` (world `0005`, still needed). `bnxt`'s check is true both ways and needs no patch.

### Not a patch, but part of the move

- **FreeBSD's LLVM went 19.1.7 → 21.1.8; ours didn't.** We first bumped the toolchain to match, then dropped it: 15.2's libc++ supports Clang 19 and later, FreeBSD's own CI cross-builds 15.2 with older clangs, and moving the compiler would also have moved GNUstep, the WebKit SDK, Mesa and the on-device clang. The toolchain, its static LLVM, mesa-clc and the on-device clang (triple `*-freebsd15.1`) stay as they are.
- **Our fork had no `releng/15.2`.** freebsd-src's Sync Fork job now syncs both branches. Only `CHAIN_BRANCH` starts the build chain.
- **The automatic kext builds don't start** (their dispatch token returns 403, nextbsd-kernel#463). Start them by hand after the kernel.
