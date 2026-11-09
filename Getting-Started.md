The fastest way to see NextBSD is to boot a published image in a VM. Nothing is
installed, nothing is partitioned, and you can throw it away afterwards.

On an Apple Silicon Mac, use the **[Apple Silicon Mac (UTM) Guide](<Apple-Silicon-Mac-(UTM)-Guide>)**
instead — it is a friendlier path than raw QEMU.

## 1. Download an image

Grab the latest build from the
**[continuous release](https://github.com/nextbsd/nextbsd/releases/tag/continuous)**.

Every successful build of `main` publishes four things per architecture:

| Asset | Use it for |
|---|---|
| `NextBSD-<arch>-<stamp>.img.zip` | Booting in a VM, or `dd` to a USB stick |
| `NextBSD-<arch>-<stamp>.iso.zip` | Optical media, and VM software that wants an ISO |
| `*.sha256` | Verifying the download |

`<arch>` is `amd64` (x86-64) or `arm64` (AArch64). Both are built, boot-tested
and published on every merge. `<stamp>` is the UTC build time, `YYYYMMDD-HHMMSS`.

Unzip with whatever your platform provides — Finder, Explorer, or:

```sh
unzip NextBSD-amd64-*.img.zip
```

### Verifying the download

```sh
sha256sum -c NextBSD-amd64-*.img.zip.sha256     # Linux
shasum -a 256 -c NextBSD-amd64-*.img.zip.sha256 # macOS
sha256 -c "$(cat NextBSD-amd64-*.img.zip.sha256)" NextBSD-amd64-*.img.zip  # FreeBSD
```

## 2. Boot it

### amd64 under QEMU

```sh
img=$(echo NextBSD-amd64-*.img)
qemu-system-x86_64 \
  -accel kvm -cpu host -m 2048 \
  -bios /usr/share/OVMF/OVMF_CODE.fd \
  -drive file="$img",format=raw,if=virtio \
  -nic user,model=e1000 \
  -nographic
```

### arm64 under QEMU

The machine type is `virt` and the firmware is AAVMF rather than OVMF. One extra
detail: virtio-net needs its PXE option ROM disabled with `romfile=`, because the
arm64 QEMU packages do not ship one.

```sh
img=$(echo NextBSD-arm64-*.img)
qemu-system-aarch64 \
  -accel kvm -cpu host -m 2048 -machine virt \
  -bios /usr/share/qemu-efi-aarch64/QEMU_EFI.fd \
  -drive file="$img",format=raw,if=virtio \
  -netdev user,id=net0 -device virtio-net-pci,netdev=net0,romfile= \
  -nographic
```

> `-accel kvm -cpu host` only works when your host CPU matches the image
> architecture. Drop both flags to emulate instead — it works, but it is slow.

### On real hardware

Write the `.img` to a USB stick and boot it. The image carries both BIOS and UEFI
boot paths and a read-write UFS root, so it boots as-is on most machines.

```sh
sudo dd if=NextBSD-amd64-<stamp>.img of=/dev/sdX bs=4M status=progress conv=fsync
```

Check the device name twice. `dd` will overwrite whatever you point it at.

## 3. Log in

After roughly ten seconds the console logs you in automatically as **`admin`**,
the one account a fresh image has. It has no password and can use `sudo`
without one. Use `sudo` for anything that needs root, or `sudo -i` for a root
shell. Setting a password on `admin`, or adding a second account, stops the
automatic login; see [User Management](User-Management).

On the live image, the console then looks like this:

![The NextBSD console after booting the live image: the getty line, the Welcome to NextBSD! banner, a "Running from live media" note with four first steps, and the admin prompt](https://raw.githubusercontent.com/wiki/nextbsd/nextbsd/images/console-live-iso.png)

The banner comes from `nextbsd-fetch`. On live media it adds the four first
steps — set a password, set the time zone, connect to wireless, install to
disk. An installed system shows the same banner with your root disk under
`storage`, and leaves the first steps out:

![The NextBSD console on an installed system: the getty line, the Welcome to NextBSD! banner with the root disk under storage, and the admin prompt](https://raw.githubusercontent.com/wiki/nextbsd/nextbsd/images/console-installed.png)

A normal boot hides the kernel's messages, so you only see a few lines from
launchd before the shell prompt. To watch everything — the kernel probing
devices, launchd starting its daemons, DHCP on each network interface —
type `boot -v` at the loader prompt instead.

## 4. Confirm it is really NextBSD

```sh
uname -a            # ostype reads NextBSD, not FreeBSD
uname -r            # the kernel release, 27.0.0
uname -v            # the kernel's build: NextBSD Kernel Version 27.0.0: <date>; ...
uname -K            # the version number, 2700000
pkg config ABI      # the package ABI, NextBSD:27:amd64 (or NextBSD:27:aarch64)
nextbsd-version     # the image's build stamp, e.g. NextBSD 20260820-185023
cat /etc/os-release
```

The kernel release, **27.0.0**, is the NextBSD version. `uname -v` adds which
kernel build you are running, as
`root:nextbsd-kernel-<commit>~<attempt>/RELEASE_<ARCH>`. `nextbsd-version` and
`/etc/os-release` carry the UTC timestamp of the image you installed. The kernel
and userland are built in separate repositories at different times, so that
timestamp doesn't identify the kernel build.

## 5. Networking

`ipconfigd`, Darwin's IP configuration daemon, runs DHCP and IPv6
autoconfiguration on each wired and Wi-Fi interface with a link. Under QEMU's user-mode
networking you will get `10.0.2.15/24`, gateway `10.0.2.2`, DNS at `10.0.2.3`.

```sh
ipconfig getifaddr em0   # the interface's IP address
ipconfig getsummary em0  # method, addresses, router, DHCP state
netstat -rn              # routing table, exactly as you'd expect
```

To use a static address instead, see **[Network Configuration](Network-Configuration)**.

`ipconfig(8)` here is **Darwin's** tool, not FreeBSD's `ifconfig(8)`. Both are on
the image and they are not interchangeable.

## Where next

- Poke at the running system: **[Command Reference](Command-Reference)**
- Put it on a disk: **[Installing NextBSD](Installing-NextBSD)**
- Install software: **[Installing Packages](Installing-Packages)**
