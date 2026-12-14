**A BSD whose system plumbing comes from Darwin.** `launchd` is PID 1, services
are `.plist` files, hardware events flow through an in-kernel IOKit registry over
Mach IPC, and the network is configured by `ipconfigd` talking to `configd` — all
on a FreeBSD-derived kernel that reports `NextBSD` for `uname -s`.

Drivers arrive the Darwin way too, as **kernel extensions** matched by the IOKit
registry: KMS graphics drivers for the GPUs a VM presents — QEMU's Bochs VGA,
virtio-gpu on both amd64 and arm64, and VirtualBox — alongside Intel, AMD,
Radeon and NVIDIA kexts for real cards, plus Intel wireless and Ethernet.
See [Hardware Support](Hardware-Support).

![The NextBSD console after booting the live image: the getty line, the Welcome to NextBSD! banner, a "Running from live media" note with four first steps, and the admin prompt](https://raw.githubusercontent.com/wiki/nextbsd/nextbsd/images/console-live-iso.png)

*What the console shows after booting the live image.*

If you have ten minutes and a spare VM, start with **[Getting Started](Getting-Started)**.

---

## New here?

| Page | What it covers |
|---|---|
| **[Getting Started](Getting-Started)** | Download an image and boot it in QEMU. No install required. |
| **[Apple Silicon Mac (UTM) Guide](<Apple-Silicon-Mac-(UTM)-Guide>)** | Step-by-step on an M-series Mac, including the Gershwin desktop. |
| **[Installing NextBSD](Installing-NextBSD)** | Put it on a disk with `nextbsd-installer`. |
| **[Installing Packages](Installing-Packages)** | Point `pkg` at the NextBSD repository and keep a system current. |

## Using the system

| Page | What it covers |
|---|---|
| **[Command Reference](Command-Reference)** | The Darwin-derived commands: `launchctl`, `ioreg`, `syslog`, `kextstat`, and friends. |
| **[Service Management with launchd](Service-Management-with-launchd)** | Starting, stopping and writing services as property lists. |
| **[Network Configuration](Network-Configuration)** | DHCP, static addresses, IPv6 and DNS with `ipconfig` and `scutil`. |
| **[Setting the Hostname](Setting-the-Hostname)** | Name the machine with `scutil --set`. |
| **[Hardware Support](Hardware-Support)** | Graphics, network and Bluetooth controller kexts. |
| **[Disks and Removable Media](Disks-and-Removable-Media)** | What mounts on `/Volumes`, `/etc/fstab` as policy, and the console user. |
| **[Wireless Networking](Wireless-Networking)** | Scanning, joining and troubleshooting Wi-Fi with `wlan`. |
| **[Bluetooth](Bluetooth)** | Pairing keyboards, mice and headphones with `bluetooth`, the headset microphone, and troubleshooting. |
| **[Power Management](Power-Management)** | Battery, sleep, the power button, `caffeinate`, scheduled wakes and shutting down, with `pmset` and `powerd`. |
| **[Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps)** | Swap files managed by `swapd`, encrypted swap, and saving kernel crash dumps. |
| **[Running Linux Applications](Running-Linux-Applications)** | Build the Devuan root with `nextbsd-linux-bootstrap`, install with `apt`, run Firefox as your user. |
| **[Running FreeBSD Applications](Running-FreeBSD-Applications)** | Build the FreeBSD root with `nextbsd-freebsd-bootstrap`, install FreeBSD packages, run them as your user. |
| **[Filesystem Layout](Filesystem-Layout)** | The four-domain model, and where things actually live. |

## Understanding the design

| Page | What it covers |
|---|---|
| **[How NextBSD Differs](How-NextBSD-Differs)** | Side-by-side with FreeBSD, NetBSD and OpenBSD. |
| **[Project Repositories](Project-Repositories)** | How the pieces are built and which repo owns what. |

---

## The short version

Coming from FreeBSD, three things will surprise you immediately:

1. **There is no `rc.conf`.** Services are property lists under
   `/System/Library/LaunchDaemons/`, controlled with `launchctl`.
   See [Service Management with launchd](Service-Management-with-launchd).
2. **There is no `kldload` — and nothing to configure.** The `kld*` command-line
   tools are deliberately removed; `kextload`, `kextunload` and `kextstat`
   replace them. (The `kld` *syscalls* remain — only the CLI front-ends are
   gone.) There is also no driver setup anywhere — no `if_em_load="YES"` in
   `loader.conf`, no `kld_list="i915kms"` in `rc.conf`, and no `rc.conf` to put
   them in. **Graphics included:** there is no `drm-kmod` to install and no KMS
   module to enable — and because NextBSD ports KMS drivers FreeBSD does not
   ship, a VM's virtual GPU gets real KMS, so there is usually no display-server
   configuration to write either. `kextd` matches every driver, GPUs among them, to hardware
   by device ID at boot, so a supported card works because it is plugged in,
   not because you listed it. See [Hardware Support](Hardware-Support).
3. **`ipconfig` is not `ifconfig`.** NextBSD ships Darwin's `ipconfig`, a
   different tool with a different CLI. Both it and FreeBSD's `ifconfig` are
   present.

## Getting help

- **[Discussions](https://github.com/orgs/nextbsd/discussions)** — questions, ideas, showing off what you built.
- **[Issues](https://github.com/nextbsd/nextbsd/issues)** — bugs in the OS or its build.
- **[nextbsd.org](https://nextbsd.org/)** — project overview and component status.

## Contributing

| Page | What it covers |
|---|---|
| **[Contributing](Contributing)** | Find a ticket, fork, enable Actions, and get a change through CI. Fork PRs run the full build. |
| **[Roadmap](https://github.com/orgs/nextbsd/projects/1)** | Twelve epics over every open issue. The **Start here** tab lists work that is ready to pick up. |

> **NextBSD is pre-production.** Continuous builds are published on every merge
> and are boot-tested in CI, but there is no stable release yet. Run it in a VM
> before you run it on anything you care about.
