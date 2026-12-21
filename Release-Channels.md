# Release channels

How NextBSD builds and ships more than one channel, what a computer does with them, and what to keep in mind for the next release. Epic [#697](https://github.com/nextbsd/nextbsd/issues/697) (E48); Beta was cut on 2026-12-20.

## The channels

| Channel | Branch | Built | Version today |
|---|---|---|---|
| Continuous | `main` | on merge for components; by hand for nextbsd-pkg and images | 27.0.0 (27.1.0 from the FreeBSD 15.2 move) |
| Beta | `beta` | by hand only | 27.0.0, on FreeBSD 15.1 |
| Release | not yet | a 27.x version (27.1.0 or later) or 28.0 ([E80, #988](https://github.com/nextbsd/nextbsd/issues/988)) | — |

NextBSD 27.0 stays a Public Beta. The Release channel may start with a 27.x version such as 27.1.0, or with 28.0 on FreeBSD 16.0.

## One workflow, two branches

Every repo in the build chain has a permanent `beta` branch next to `main`. The **same workflow file** is on both, and the branch it runs from picks the channel:

```yaml
env:
  BUILD_RELEASE: ${{ (github.base_ref || github.ref_name) == 'beta' && 'beta-build' || 'continuous' }}
```

So nothing is copied between channels: Beta is built all the way up from Beta inputs.

| What | Continuous | Beta |
|---|---|---|
| Component repos' release | `continuous` | `beta-build` (a tag named `beta` would clash with the branch) |
| U-Boot (nextbsd-kernel-extensions) | `continuous-u-boot` | `beta-u-boot` |
| Xnextbsd (apps-xlibre) | `xnextbsd-latest` | `xnextbsd-beta` |
| Toolchain container images | `amd64-latest`, `arm64-latest` | `amd64-beta`, `arm64-beta` |
| nextbsd-overlays | `main` | `beta` |
| Desktop and GNUstep sources | `main` / `master` | `beta` in each source repo (including the 7 nextbsd-gnustep-corelibs repos) |
| nextbsd-pkg | `continuous-amd64`, `continuous-arm64` | `beta-amd64`, `beta-arm64` |
| Images (nextbsd) | `continuous-server`, `continuous-desktop` | `beta-server`, `beta-desktop` |

A workflow publishes only from `main` (push or hand run) or from a **hand run** on `beta`. Pull requests into `beta` build Beta but never publish.

## Building Beta

`repository_dispatch` always runs on the receiving repo's default branch, so Beta never cascades: start each repo by hand, in dependency order, once the repos before it have published:

```sh
gh workflow run build.yml -R nextbsd/<repo> --ref refs/heads/beta
```

Order: toolchain → kernel → freebsd-compat → userland → freebsd-compat again (its collision list needs userland) → contrib, kernel-extensions (+ graphics, audio, nvidia) → displayserver-support → xlibs → mesa, gnustep-support → xlibre, printing-support, apps-xlibre (`xnextbsd.yml`) → gnustep → desktop → nextbsd-pkg → nextbsd (images).

Before each step, check the inputs as a visitor (`curl https://api.github.com/repos/nextbsd/<repo>/releases/tags/beta-build`): published, not a draft, every file Continuous has.

## Keeping Beta up to date

Code goes into `main` first; `beta` is then synced from `main` (a merge, or a fast-forward where `beta` has nothing of its own). The only branch with its own change is **nextbsd-overlays' `beta`**, where `NextBSD.conf` links to `channels/beta.conf`; a merge from `main` keeps it.

## On a computer

- `/etc/pkg/channels/continuous.conf`, `beta.conf` and `release.conf` each point at that channel's nextbsd-pkg release. They're **owned by NextBSD-overlays** (its `system-files` list), so updates fix them.
- `/etc/pkg/NextBSD.conf` is a **link** to one of them, and the link is the only record of the computer's channel. It's on the `machine-files` list: no package owns it and updates never touch it.
- Update.app and Server.app (and `serveradmin update channel`) list a channel only once its release exists for the computer's architecture, and switch by moving the link.
- Switching to a channel with a **higher** build is an ordinary upgrade. Switching to a **lower** build is a forced install into a new boot environment. Either way the old system stays in Startup Manager; updates keep the newest three.

From the command line:

```sh
serveradmin update channel          # list channels
serveradmin update channel beta     # switch
serveradmin update check
serveradmin update install
serveradmin update restart
```

## Versions and build numbers

- The version is the kernel's `kern.osrelease` (from `abi/ABI` in nextbsd-kernel); nextbsd-pkg uses it as the first part of every package version, `27.0.0.<build>`.
- **Major** (27, 28) is in the pkg ABI (`NextBSD:27:<arch>`) and changes only with a new FreeBSD major: 28.0 = FreeBSD 16.0.
- **Minor** moves when Continuous moves on: `main` became **27.1.0** (2026-12-20, before its FreeBSD 15.2 move) while Beta stays 27.0.0, so every Continuous build is newer than every Beta build whatever the build numbers ([#794](https://github.com/nextbsd/nextbsd/issues/794)). The pkg ABI stays `NextBSD:27`, so switching stays an ordinary install. How to do a minor bump: [Minor version bump](Minor-Version-Bump).
- **Build** is counted per version and starts at 1 (27.1.0.1), kept as `build/<version>.<n>` tags in nextbsd-pkg ([#997](https://github.com/nextbsd/nextbsd/issues/997)). Both channels share one count per version, so a number names exactly one build. 27.0.0 used run numbers up to 291, and its count continues from there.

## Adding the Release channel

- It can start with any version: a 27.x Release (27.1.0 or later) shares the pkg ABI `NextBSD:27` and the package label 2700000 with Beta and Continuous, so switching between all three is an ordinary install. A 28.0 Release needs the major upgrade path in E80 first.

- `release.conf` is already on every computer, pointing at `release-<arch>`; the day nextbsd-pkg publishes `release-amd64`, Update.app lists Release with no update needed.
- Decide the branch and release names for every repo the way Beta did (a `release` branch would need a release tag other than `release`).
- Releases must stay **published**, not drafts, and immutable releases must stay **off** for channel tags: every build replaces their files.

## Things that bit us

- **A configuration change reaches images only through a package build.** After nextbsd-overlays#47, Continuous images failed until nextbsd-pkg was rebuilt, because the image expects every `system-files` file from the package.
- **Switching to a build from before a change can undo it.** Beta 290 → Continuous 281 removed the channel files (281's NextBSD-overlays didn't have them) and left `NextBSD.conf` dangling, so that computer couldn't check for updates. A newer build on the other channel fixes it.
- **Ghost runs.** GitHub sometimes leaves a hand-started run queued with no jobs, refusing cancel, force-cancel and delete. It can come back to life much later (one did after 44 minutes) and publish over a newer build. Start a fresh run, and cancel the ghost the moment it has jobs.
- **Download servers go down.** Seven builds failed on one day (freedesktop.org from GitHub's runners, mirrors.kernel.org for everyone, a changed xterm file). `sources.lock` entries can list backup addresses separated by `|` (nextbsd-xlibre#43, nextbsd-gnustep-support#21); other repos still need them.
- **Two runs of one channel at once** would overwrite each other's release; nothing stops that yet.
