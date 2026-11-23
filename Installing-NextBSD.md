Booting the image gives you a live, working system. When you want it on a disk,
`nextbsd-installer` does that.

On an Apple Silicon Mac, the **[Apple Silicon Mac (UTM) Guide](<Apple-Silicon-Mac-(UTM)-Guide>)**
walks through this in a VM with screenshots.

## Before you start

- Boot from the `.img` or `.iso`. The console logs you in automatically as
  `admin`, which can use `sudo` without a password.
- Know which disk you are installing to. In a VM this is usually `vtbd0`; on
  real hardware, `ada0` (SATA) or `nvd0` (NVMe).
- **The target disk is erased.** Nothing on it survives.

## Running the installer

```sh
sudo nextbsd-installer
```

It is keyboard-driven — arrow keys to move, Enter to confirm — and steps through
five screens:

| Screen | What it asks |
|---|---|
| **Mode** | How to install. Press Enter for the default. |
| **Disk** | Which disk to install to. Pick it, press Enter. |
| **Account** | Root password and hostname. |
| **Install** | Progress. Partitioning, the ZFS pool and datasets, the file copy, boot code. |
| **Finish** | Reboot or shut down. |

On the Finish screen, use the arrow keys to choose **Shut Down**, then eject the
install media before powering back on — otherwise you boot the installer again.

## How it works

Worth knowing, because it explains why the install is unusually forgiving:

The installer **clones the running system** onto the target, onto a **ZFS**
pool called `NextBSD`, with a boot environment for the system and separate
datasets for accounts, home folders, apps and logs; see [ZFS](ZFS). The install
media stay UFS; only the installed system is ZFS, on PCs and on the Raspberry
Pi alike. The loader boots the boot environment the pool's `bootfs` names (on a
Pi, `cmdline.txt` names it), so nothing names the root by device node and no
`/etc/fstab` is needed.

So the install is **disk-path agnostic** — `ada0`, `nvd0` and `vtbd0` all work
with no edits, and moving the disk to a different controller does not break
booting.

There is **no swap**; see [Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps).

The dangerous work — partitioning, the pool, the clone, boot code and ESP setup —
lives in auditable `/bin/sh` scripts that the UI runs and monitors, not in the
binary itself.

## After installing

The console logs you in automatically as `admin`, as on the live image. Over
SSH, if your network reaches the box:

```sh
ssh admin@<hostname>
```

Use `sudo` from there for anything that needs root.

Substitute the hostname you set during install. If you have forgotten it, run
`hostname` at the console.

Then:

- **[Installing Packages](Installing-Packages)** — point `pkg` at the NextBSD repo
- **[Command Reference](Command-Reference)** — what to try first
- **[Service Management with launchd](Service-Management-with-launchd)** — enabling services

## Testing the installer without a disk

If you want to see the UI without touching hardware, it runs on any host:

```sh
cmake -S src/nextbsd-installer -B build -G Ninja
cmake --build build -j
./build/nextbsd-installer --demo
```

`--demo` presents synthetic disks and simulates the install, and is implied
automatically on any non-FreeBSD host. `--dry-run` makes the engine print each
command instead of running it. Source lives in
[`nextbsd-userland/src/nextbsd-installer`](https://github.com/nextbsd/nextbsd-userland/tree/main/src/nextbsd-installer).
