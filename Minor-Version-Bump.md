# Minor version bump (27.1.0, 27.2.0, …)

How NextBSD moves `main` (Continuous) to a new minor version while the `beta` branches keep the old one. Written while doing **27.0.0 → 27.1.0** (December 2026, E82 nextbsd/nextbsd#990). Expect to do it again for 27.2.0 a few months later. FreeBSD 16.0 will be NextBSD 28.0: a new *major* also changes the pkg ABI and needs more planning (nextbsd-kernel's `freebsd-base-bump` skill).

A minor bump comes in two parts, which can be done on different days:

1. **The version**: the number in `uname -r`, the banner, the packages, the ISO names, and the kext ABI. 27.1.0 did this first, still on FreeBSD 15.1.
2. **The FreeBSD base**: moving to the next point release (releng/15.2). See [Moving to a new FreeBSD point release](#moving-to-a-new-freebsd-point-release) below.

See also: [Release Channels](Release-Channels), and nextbsd-kernel's `.claude/skills/freebsd-base-bump/SKILL.md` (the `__FreeBSD_version` rules, the gate audit, every place the base is pinned).

## The numbers

| | 27.0.0 (Beta) | 27.1.0 (Continuous) | Changed where |
|---|---|---|---|
| `uname -r`, banner, `KERNEL-VERSION` | 27.0.0 | 27.1.0 | nextbsd-kernel `abi/ABI` |
| Kext ABI (`KERNEL-ABI-VERSION`) | 27.0 | 27.1 | follows `abi/ABI` |
| `__FreeBSD_version`, `uname -K` (kernel) | 2700000 | 2701000 | worked out from `abi/ABI` |
| `__FreeBSD_version` (world, `osreldate.h`) | 2700000 | 2701000 | nextbsd-freebsd-compat `NEXTBSD_VERSION` |
| pkg ABI | `NextBSD:27:<arch>` | **unchanged** | (only a new major changes it) |
| Package osversion annotation | 2700000 | **2700000, unchanged** | nextbsd-pkg `NBOSVERSION` (see below) |
| Package and ISO version | 27.0.0.291 / 27.0.0-291 | **27.1.0.1** / 27.1.0-1 | nextbsd-pkg build-number job |

`__FreeBSD_version` = major×100000 + minor×1000 + patch×10.

**Why a minor bump with each FreeBSD point release:** pkg compares versions part by part, so every 27.1.0.N is newer than every 27.0.0.M, whatever the build numbers. Continuous stays above Beta, and switching channels is an ordinary install.

**Why the pkg ABI and the package osversion don't move:** pkg refuses a repository whose ABI differs from the system's, and refuses a package whose osversion is above the running system's ("Newer FreeBSD version for package … running kernel: 2700000"). An update runs from the old system, so either change would stop a 27.0 computer (Beta) from upgrading to 27.1 (Continuous). NextBSD's pkg works out the running value from `uname -r` (27.0.0 → 2700000), so packages stamped with the major's value (2700000) install on every 27.x.

**Build numbers start again at 1 for each version** (nextbsd/nextbsd#997). nextbsd-pkg's `number` job counts the `build/<version>.<n>` tags in nextbsd-pkg and claims the next one as a tag; both channels share one count per version. Boot environments (`27.1.0-1`), Update.app and pkg all compare the whole version, so 27.1.0-1 is newer than 27.0.0-291.

## Before starting

- The `beta` branches must exist in every repo that changes (see [Release Channels](Release-Channels)). Beta keeps building the old version from them.
- From here on, `beta` is **no longer a fast-forward of `main`** in the repos that change (nextbsd-kernel, nextbsd-freebsd-compat, and later the base-move repos). A fix Beta needs is picked onto `beta` by hand.
- If any build of the old version may still be made after the bump, make sure nextbsd-pkg has its highest build tagged (27.0.0: `build/27.0.0.290` and `.291` were tagged on the commit that built them, so Beta continues at 292).

## Part 1: the version

### Changes (one number per repo)

| Repo | Change |
|---|---|
| nextbsd-kernel | `abi/ABI`: `version 27.1.0`. README's version section. `ci/prepare-src.sh` works out `__FreeBSD_version` from it, so nothing else. (27.1.0: nextbsd-kernel#487) |
| nextbsd-freebsd-compat | `NEXTBSD_VERSION: 27.1.0` in `.github/workflows/build.yml`. (27.1.0: nextbsd-freebsd-compat#102) |
| nextbsd-pkg | Nothing for a minor. It takes the version from the kernel's `KERNEL-VERSION` and checks the world agrees. (The per-version count came in nextbsd-pkg#75.) |
| nextbsd-contrib | Nothing for a minor: its triple map keys on the major (`__FreeBSD_version / 100000` = 27 → `freebsd15.1`). For the FreeBSD base move it needs the minor (Part 2). |
| Kext repos | No edits: `KERNEL-ABI-VERSION` comes from the kernel SDK. They must be **rebuilt** on the new kernel. |
| Apps | Nothing: apps' own `CFBundleVersion` values (27.0 in apps-settings) are app versions, not the system's. Update.app and About read SystemVersion.plist. |

### Order

1. Merge nextbsd-kernel (CI builds and boots it). main publishes `continuous` with `KERNEL-VERSION` 27.1.0 and the kernel SDK.
2. Rebuild the kexts on main, by hand: nextbsd-kernel-extensions, -audio and -graphics, then -nvidia once graphics has published (`gh workflow run build.yml -R nextbsd/<repo> --ref main`). A kernel merge dispatches none of them, and a 27.0 kext refuses a 27.1 kernel.
3. Merge nextbsd-freebsd-compat. A merge publishes the world but does **not** start nextbsd-contrib or nextbsd-userland (only the full chain from nextbsd/freebsd-src does), so start both by hand on main once it has published: `gh workflow run build.yml -R nextbsd/nextbsd-contrib --ref main`, the same for nextbsd-userland. Their programs carry the world's `__FreeBSD_version`.
4. When all of those have published, start nextbsd-pkg on main (the maintainer's call). It fails early if the world and kernel disagree, and names the build `27.1.0.1`.
5. Start the image build on main (nextbsd/nextbsd). The ISOs are `NextBSD-*-27.1.0-1.iso`.
6. Test switching both ways on fresh UTM VMs (nextbsd/nextbsd#996).

**27.1.0 (2026-12-21, about 1h40 from the kernel merge to the images):** kernel 04:25, kexts 04:25–04:33, world 04:12, contrib and userland 04:34–04:38, nextbsd-pkg 27.1.0.1 at 04:51 (its upgrade test took the published 27.0.0.291 to 27.1.0.1 on both architectures), images 05:17 (`NextBSD-*-27.1.0-1.iso`, installs boot `NextBSD/ROOT/27.1.0-1`). Still to do: the channel-switching test on VMs (nextbsd/nextbsd#996).

## Moving to a new FreeBSD point release

What broke at each move, patch by patch, has its own page: [FreeBSD 15.1 → 15.2](FreeBSD-15.1-to-15.2). Before the next move, start a page like it (15.2 → 15.3).

### Pins and plumbing

- **nextbsd/freebsd-src** (our fork) has no `releng/15.2` until it's synced; its Sync Fork workflow tracks only `releng/15.1` and starts the chain through nextbsd-toolchain. It must track both (old for Beta, new for main), and only the new one dispatches main's chain.
- Where the base is pinned: nextbsd-toolchain `FREEBSD_BRANCH` (Dockerfiles and workflow; the kernel and world build from the `/usr/src` baked into the toolchain image), nextbsd-kernel and nextbsd-freebsd-compat `FREEBSD_BRANCH`, nextbsd-contrib's triple map (needs the minor: 2701000 → 15.2), nextbsd-pkg's VM `release:` for pkg-static, and nextbsd-kernel-extensions-graphics (`FREEBSD_BRANCH` still reads releng/15.0; `DRM_KMOD_REF`).
- **drm-kmod** is pinned by tag (`drm_v6.12.85_3`) in nextbsd-kernel-extensions-graphics' workflow, so its `beta` branch keeps Beta's drm-kmod. Moving it is a pin and `graphics/drm-kmod-patches` change there.
- **The patches at 15.2:** kernel 4 dropped, 16 rebased; world 3 rebased, 1 added. Details in [FreeBSD 15.1 → 15.2](FreeBSD-15.1-to-15.2).
- **The compiler stays:** 15.2 imports LLVM 21.1.8, but NextBSD keeps clang 19.1.7 for all of 27.x, like an LTS toolchain (LLVM moves with 16.0). Don't touch nextbsd-toolchain's `llvm/source.env` or nextbsd-mesa's `LLVM_STATIC_TAG` on a point-release move.
- **The kernel and world build from the toolchain image's `/usr/src`,** so nextbsd-toolchain must publish a 15.2 image before a kernel or world PR on 15.2 can build.

### How to rebase a series

1. Check out the new branch, and fetch the old one into the same checkout (shallow is fine). `git am --3way` needs the old files to merge against.
2. Replay the series with `git am --3way`, one patch at a time. Stop at the first failure.
3. When the 3-way merge can't do it, reset the files, run `git apply --reject` on that patch, and place each `.rej` hunk by hand in the new code. Read the new code around it first: the hunk may belong somewhere else now.
4. `git am --continue`, and go on.
5. When every patch is in, regenerate **every** patch file from the commits (`git format-patch --zero-commit`), not only the ones fixed by hand. A patch that `git am --3way` merged by itself still fails the build's plain `git apply`.
6. Check the result: apply the stored patch files with plain `git apply`, in `series` order, to a clean checkout of the new branch. Then compare that tree with the rebased branch; there must be no difference.
7. Look again at every patch that changes or calls a FreeBSD function. A patch can apply without a conflict and still be wrong (see "Applies, but the API changed" below).

### Kinds of breakage

#### Already in FreeBSD: drop the patch

Backports from FreeBSD main reach the next point release. Look for them first.

- `git apply -R --check` finds a backport that is in the new branch exactly as we carried it.
- Upstream often changes a fix slightly on the way, so it no longer reverses cleanly. Then grep the new branch for the lines the patch adds. If they are all there, drop it.
- A NextBSD patch can be made unneeded by FreeBSD doing the same job its own way. Read what the new branch does before rebasing the patch.

#### Only the surrounding lines changed

Most failures. The patch's own lines are still right, but FreeBSD changed the lines around them: a new `#define` next to ours, a function moved, a comment reworded, a blank line gone. Place the hunk by hand in the same spot.

One failure can cause others: a later patch that depends on an earlier one fails only because the earlier one did. Fix the first failure and replay again before working on the later ones.

#### FreeBSD restructured the code

FreeBSD moved the code our patch touches into a helper, split a function, or renamed things. Find where the same work happens now, and make the same change there. Our change itself stays the same.

#### Numbers FreeBSD has now taken

FreeBSD adds system calls, flags and IDs. A patch that reserves a range of numbers must move above whatever FreeBSD now uses.

#### Applies, but the API changed

The dangerous kind. A FreeBSD function gets a new argument or a new rule, and our code calls it the old way. A missing argument stops the compile. A changed rule doesn't, and the patch still looks fine.

Before moving, list the FreeBSD functions our patches call or change, and diff each one between the old and new branch.

#### Version checks that flip

NextBSD's `__FreeBSD_version` is 27xxxxx, above every FreeBSD version. Each new branch adds code like `#if __FreeBSD_version < 1700000` or `>= 1600000`, which then takes the path FreeBSD meant for a future version. Audit the whole tree for these at every move. The audit must compare the numbers as numbers, not as text.

#### The kext ABI moved

A point release can change the layout of kernel or LinuxKPI structures kexts use (15.2: `struct scatterlist`, and `struct device` through `dev_pm_info`). The kext ABI version is NextBSD's minor (27.1 for 15.2), set before the move, so kexts built against the old base still match by version and load, then crash. The kernel PR's boot smoke test uses the published kexts, so it fails until the kernel is merged and every kext repo is rebuilt on its SDK. Diff `sys/compat/linuxkpi/common/include` (and `sys/sys/bus.h`, `sys/sys/kobj.h`) for struct changes before the move, so the failure is expected rather than a surprise.

#### The compiler moved (we don't follow)

A point release can import a new LLVM. **NextBSD doesn't follow it within a major:** clang 19.1.7 is the compiler for all of NextBSD 27.x (FreeBSD 15.x), like an LTS distribution's toolchain, and LLVM moves with 16.0. This works because NextBSD's base ships no compiler; base only provides headers and libraries. At each move, check that the new libc++ still supports our clang, and that the kernel and world build with it. Also list FreeBSD's compiler-version gates above our clang (`git grep -nE 'COMPILER_VERSION\} *(>=|>) *2[0-9]{5}' -- '*.mk' '*Makefile*'`): FreeBSD tunes warnings for the compiler it ships, and a flag turned off only from a newer clang stays on for ours. At 15.2 that was `bsd.sys.mk`'s C++ warnings (world `0025`). If one ever doesn't, the maintainer decides; LLVM is never bumped as a side effect. The rule is in the freebsd-base-bump skill.

## Things that bit us

- (27.1.0) Two different numbers look alike. The **system's** `__FreeBSD_version` (kernel and world, `uname -K`) goes up with the version: 2701000 for 27.1.0. The **label on each package** (pkg's osversion annotation, nextbsd-pkg `NBOSVERSION`) stays **2700000** for every 27.x: pkg refuses a package labelled above the running system, and a Beta computer running 27.0 reports 2700000, so a 2701000 label would have stopped Beta computers switching to Continuous.
