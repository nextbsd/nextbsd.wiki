**You do not need commit access, a FreeBSD machine, or a local cross-build to
contribute to NextBSD.** Fork a repo, push a branch, open a pull request — and
the full CI runs on your fork's PR, including a real boot test. This page covers
finding something to work on, and getting a change through the build.

If you want to understand the build chain first,
[Project Repositories](Project-Repositories) is the map.

---

## 1. Find something to work on

Everything open lives on one board:

### **[→ The NextBSD Roadmap](https://github.com/orgs/nextbsd/projects/1)**

<!-- SCREENSHOT: Roadmap view -->

It opens on **Roadmap** — twelve epics, each with a progress bar over its own
issues. Every open issue in every repo hangs off one of them as a sub-issue, so
expanding an epic shows its actual work.

| Tab | What it is for |
|---|---|
| **Roadmap** | The twelve epics. Start here to see what the project is actually doing. |
| **Start here** | Issues marked `Ready` — understood well enough that someone else can pick them up. **This is the tab you want.** |
| **Going stale** | Everything active, oldest first. Good for finding neglected work. |
| **Icebox** | Researched but deliberately not scheduled. Not looking for volunteers. |

Two labels are worth knowing:

- **`good first issue`** — small, self-contained, and no Mach or IOKit knowledge
  needed to start.
- **`area:*`** — the twelve epics, mirrored onto the issues themselves so they
  work in ordinary issue search. For example
  [`label:area:rpi5`](https://github.com/search?q=org%3Anextbsd+is%3Aissue+is%3Aopen+label%3Aarea%3Arpi5&type=issues).

**Say something on the issue before you start.** Some tickets are `Ready` but
have context that never made it into the body, and several link to a detailed
design plan at [pkgdemon.github.io](https://pkgdemon.github.io/) that is worth
reading first.

---

## 2. Fork and branch

Fork the repo that owns the change — see [Project Repositories](Project-Repositories)
if you are not sure which one that is.

```sh
gh repo fork nextbsd/nextbsd-kernel --clone
cd nextbsd-kernel
git checkout -b fix-my-thing
```

**Work on a branch, not `main`.** Two repos (`nextbsd` and `nextbsd-kernel`)
build on `push`, and the publish jobs are gated on `refs/heads/main` — which is
also your fork's default branch. Pushing to your fork's `main` starts jobs that
try to cut releases on your fork. Harmless, but noisy and slow.

For kernel work specifically, the tree is **never forked in place**: changes are
`git format-patch` diffs in `patches/` listed in `patches/series`, or NextBSD's
own code in `src-overlay/`. See
[`patches/README.md`](https://github.com/nextbsd/nextbsd-kernel/blob/main/patches/README.md).

---

## 3. Enable Actions on your fork

GitHub disables workflows on new forks. To run builds on your own fork before
opening a PR, go to the **Actions** tab and accept the prompt:

> *I understand my workflows, go ahead and enable them*

<!-- SCREENSHOT: Actions enable prompt -->

Then pick a workflow and use **Run workflow** — every build workflow in the org
supports `workflow_dispatch`.

This works because the two things a build needs are public: the cross-build
toolchain container (`ghcr.io/nextbsd/nextbsd-kernel-toolchain`) pulls
anonymously, and each repo's rolling `continuous` release is a public download.
Nothing in a normal build needs a secret.

---

## 4. What CI does, and does not, do on a fork

**Pull requests from forks get the full build.** This is deliberate, not
accidental — the workflows use the automatic read-only `github.token` for
cross-repo reads precisely so that fork PRs work, and keep the org's PAT on the
cross-repo dispatch steps that forks can never reach.

| Repository | What a fork PR runs |
|---|---|
| **nextbsd-kernel** | Kernel build on amd64 and arm64, assembles a disk image from the sibling `continuous` artifacts, then boots it under KVM |
| **nextbsd-kernel-extensions-graphics** | Module build, drm-kmod build, graphics personality self-test, kext smoke test |
| **nextbsd-kernel-extensions-nvidia** | NVIDIA kext build, NVIDIA personality self-test |
| **nextbsd-userland** | Cross-build of the Darwin layer on both arches |
| **nextbsd** | Image and ISO build, then `img-test` and `iso-test` |
| **nextbsd-pkg** | Package assembly |

**What never runs from a fork:** the `publish` jobs and every cross-repo
`repository_dispatch`. Those need the org's `DISPATCH_TOKEN`, and GitHub does
not give repository secrets to pull requests from forks. That is a safety
property, not a limitation — a fork cannot publish an artifact or trigger a
downstream repo. If you see those jobs skipped, that is correct.

> **Green CI is not evidence.** A passing run means the thing built and reached
> a login prompt. It does not mean the change works — CI has passed kernels that
> bricked real hardware, and the boot tests declare success at the login prompt
> even if the machine resets seconds later ([#428](https://github.com/nextbsd/nextbsd/issues/428)).
> Say what you actually tested in the PR description, and say plainly if you
> could not test it.

---

## 5. Open the pull request

Push the branch and open the PR against `main`. Useful things to include:

- **The issue number**, as `Fixes #123` — it closes the issue and keeps the
  roadmap honest. A recent audit found work that had shipped months earlier
  while its ticket stayed open, purely because nothing linked the two.
- **What you tested, and on what.** "Boots on a Pi 500+" and "CI green" are very
  different claims.
- **What you did not test**, especially for hardware you do not have.

Iterate with force-pushes on your branch rather than a chain of revert commits,
so CI runs stay attributable to a single state of the tree.

---

## Where to ask

- **[Discussions](https://github.com/orgs/nextbsd/discussions)** — questions,
  ideas, and anything not yet a bug.
- **On the issue itself** — best place for "I am picking this up" or "this
  ticket seems out of date".

NextBSD is pre-production and moving fast. If a wiki page contradicts the code,
the code is right and the page is a bug worth reporting.
