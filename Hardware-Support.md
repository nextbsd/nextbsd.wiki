# Hardware Support

Drivers on NextBSD arrive as **kernel extensions** — `.kext` bundles managed with
`kextload`, `kextunload` and `kextstat`, matched to hardware by the in-kernel
IOKit registry rather than by `devd` rules.

There is no `.ko` module tree to fall back on: `/boot/kernel` holds only the
kernel itself, so anything not compiled in must arrive as a kext. See
**[Filesystem Layout](Filesystem-Layout)** for why.

## Graphics (KMS)

Kernel mode-setting drivers, built from Linux 6.12 DRM sources layered on
`drm-kmod`.

### Virtual GPUs

The best-supported path today, because it is what CI boot-tests on every change.

| Kext | Binds | Notes |
|---|---|---|
| `BochsGraphics.kext` | QEMU / Bochs VGA | The reference driver — CI boots a VM and verifies it binds |
| `VirtIOGraphics.kext` | virtio-gpu | QEMU, KVM, UTM. Builds for **both** amd64 and arm64 |
| `VBoxGraphics.kext` | VirtualBox (`80ee:beef`) | amd64 |

If you are running NextBSD in a VM — which is how most people meet it — one of
these is what puts a console on your screen.

### Physical GPUs

| Kext | Hardware |
|---|---|
| `IntelGraphics.kext` | Intel integrated (i915) |
| `AMDGraphics.kext` | AMD (amdgpu) |
| `RadeonGraphics.kext` | older AMD/ATI (radeon) |
| `NVIDIAGraphics595.kext` | NVIDIA, 595 series driver |

### Shared support kexts

The small virtual-GPU drivers rest on a helper layer that `drm-kmod` does not
ship, vendored and built as its own kexts so two drivers cannot collide on
exported symbols:

| Kext | Provides |
|---|---|
| `IOGraphics.kext` | The DRM core |
| `IOGraphicsExtras.kext` | Simple-KMS, VRAM GEM and shadow-plane helpers |
| `IOGraphicsShmem.kext` | shmem GEM plus fbdev-over-shmem |
| `LinuxVirtIO.kext` | The LinuxKPI virtio shim — FreeBSD's LinuxKPI has no virtio at all |

As the graphics work puts it: *the cost of a small virtual-GPU driver is the
helper layer, not the driver.*

## Networking

| Kext | Hardware |
|---|---|
| `IntelWiFi.kext` | Intel wireless (iwlwifi) |
| `IntelEthernet.kext` | Intel Ethernet (em / e1000) |

Both have their IOKit matching tables generated directly from the driver source
at build time — the PCI ID list the in-kernel matcher reads is derived from
`drv.c` and `e1000_hw.h` rather than hand-maintained, so it cannot drift from
the driver it binds.

Beyond these, everything the FreeBSD-derived kernel supports natively still
works; kexts are for drivers that are loadable rather than compiled in.

## Serial

| Kext | Provides |
|---|---|
| `Nmdm.kext` | Null-modem pseudo-serial devices |

## Working with kexts

```sh
kextstat                                        # what's loaded right now
kextload   /System/Library/Extensions/Foo.kext
kextunload /System/Library/Extensions/Foo.kext
```

`kextd(8)` runs from launchd and handles matching at boot. Remember that
`kldload` and `kldstat` do **not** exist here — they were deliberately removed.

## Current limits

Worth knowing before you plan around any of this:

- **The graphics kext series is explicitly experimental.** It builds and boot-tests
  in CI, and `BochsGraphics` is verified binding inside a booted VM, but it is
  young code under active development.
- **The `NextBSD-kernel-extensions` package is amd64-only today.** arm64 systems
  get the kernel and userland packages; kexts are not yet packaged for them.
- **Coverage is narrow by BSD standards.** This is a young project — the driver
  list above is the list, not a sample.
- Kexts are built against the exact kernel config and source they will load into,
  so stock FreeBSD `kmod` packages will not load reliably.

## See also

- **[Command Reference](Command-Reference)** — `kextstat`, `kextload`, `ioreg`
- **[Filesystem Layout](Filesystem-Layout)** — why `/boot/kernel` is empty
- **[Project Repositories](Project-Repositories)** — [nextbsd-kernel-modules](https://github.com/nextbsd-redux/nextbsd-kernel-modules) builds all of the above
