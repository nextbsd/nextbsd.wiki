NextBSD uses **`pkg(8)`**, the same package manager as FreeBSD, and the kernel is
ABI-compatible, so ordinary FreeBSD packages install and run.

There are two repositories in play: NextBSD's own (the OS and its optional base
packages) and FreeBSD's (third-party software).

## Repositories

**Nothing to set up.** Every published `.img` and `.iso` ships both repositories
enabled, so `pkg` works the moment you boot:

| File | Repository | Priority |
|---|---|:--:|
| `/private/etc/pkg/NextBSD.conf` | NextBSD: the OS and the optional base packages | 100 |
| `/usr/local/etc/pkg/repos/FreeBSD.conf` | FreeBSD's ports repository, for third-party software | 0 |
| `/private/etc/pkg.conf` | pkg's settings (`IGNORE_OSVERSION`) | — |

NextBSD's own configuration lives in `/private/etc`, like the rest of the system's
configuration. Repositories you add yourself go in `/usr/local/etc/pkg/repos/`.

> **The FreeBSD repository is temporary.** It ships for now so third-party software
> installs out of the box, but it will be dropped from the images in the future.
> After that, add it yourself if you want FreeBSD packages, as
> `/usr/local/etc/pkg/repos/FreeBSD.conf`:
>
> ```
> FreeBSD: {
>   url: "pkg+https://pkg.FreeBSD.org/${ABI}/latest",
>   mirror_type: "srv",
>   enabled: yes
> }
> ```

The NextBSD repository points at the continuous release for the machine's
architecture (`continuous-${MACHINE}`), so it tracks whatever was published most
recently.

### pkg is NextBSD's own

The `pkg` you run is NextBSD's build of pkg 2.8.4, and it only ever comes from the
NextBSD repository:

- `pkg upgrade` never replaces pkg with FreeBSD's, even though the FreeBSD repository
  is enabled.
- Packages from any repository other than NextBSD may only install files under
  `/usr/local` and `/var`. They can't overwrite the OS.

## Updating the OS

```sh
pkg update
pkg upgrade                       # rolling: picks up each new snapshot
```

A booted image already has `NextBSD-everything` installed, so `pkg upgrade` is the
normal way to move a system forward. To reinstall the core set explicitly:

```sh
pkg install NextBSD-everything
```

### The core OS: `NextBSD-everything`

| Package | Contents |
|---|---|
| `NextBSD-freebsd-compat` | Base: libc, PAM, FreeBSD-source commands |
| `NextBSD-kernel` | The kernel |
| `NextBSD-kernel-extensions` | Driver kexts (17 on amd64, the virtio-gpu stack on arm64) |
| `NextBSD-userland` | Darwin Mach runtime and daemons |
| `NextBSD-contrib` | Third-party base programs: sudo, zsh, pico |
| `pkg` | NextBSD's pkg(8) |
| `NextBSD-everything` | Meta-package depending on all of the above |

Every `NextBSD-*` package, and `pkg`, is marked **vital**: `pkg delete` refuses to
remove it unless you add `-f`.

## Optional base packages

NextBSD also publishes **optional base packages**. They're built and maintained with
the OS, installed into `/usr` and `/usr/X11` (not `/usr/local`), and upgraded by
`pkg upgrade` like the core set. They aren't part of `NextBSD-everything`: install
the ones you want by name.

| Package | What it gives you | Also installs | Size (amd64) |
|---|---|---|--:|
| `NextBSD-xlibre` | The X server (XLibre 25.1.9), drivers and tools | displayserver-support, xlibs, mesa, mesa-x11 | 10 MB |
| `NextBSD-mesa` | OpenGL, EGL and GBM without X (Mesa, libglvnd, GLU) | displayserver-support | 94 MB |
| `NextBSD-mesa-x11` | Mesa's X parts: GLX, `libGL` and the X11 EGL platform | mesa, xlibs | 2 MB |
| `NextBSD-xlibs` | X client libraries (libX11, libxcb, ...) | displayserver-support | 14 MB |
| `NextBSD-displayserver-support` | Libraries shared by display servers: libdrm, freetype, fontconfig, libxkbcommon, libinput | — | 11 MB |
| `NextBSD-gnustep-support` | Libraries GNUstep needs: image formats, GnuTLS, cairo, sound, SQLite, FFmpeg | displayserver-support, xlibs | 30 MB |
| `NextBSD-printing-support` | Printing (Apple's CUPS) | gnustep-support | 13 MB |
| `NextBSD-toolchain` | The on-machine compiler and build tools: clang/lld 19.1.7, gmake, pkgconf, Git, CMake, autoconf, automake, libtool | — | 287 MB |

Sizes are installed sizes and don't include what a package also installs.

For example, to get a working X server:

```sh
pkg install NextBSD-xlibre
```

The X server is installed with a launchd agent, `org.nextbsd.xlibre`, that is
disabled by default.

To build software on the machine itself:

```sh
pkg install NextBSD-toolchain
```

Optional base packages are vital like the rest of the OS, so removing one takes
`-f`: `pkg delete -f NextBSD-toolchain`.

> **Packages are currently unsigned.** `NextBSD.conf` sets `signature_type: none`, so
> `pkg` can't verify authenticity. Signing is one of the remaining pre-production
> steps.

## Recreating the config

You shouldn't need this. If `/private/etc/pkg/NextBSD.conf` is lost, write it as
follows. NextBSD's pkg fills in `${MACHINE}` (`amd64` or `arm64`) itself.

```
NextBSD: {
  url: "https://github.com/nextbsd/nextbsd-pkg/releases/download/continuous-${MACHINE}",
  enabled: yes,
  signature_type: none,
  priority: 100
}
```

## Everyday package use

```sh
pkg update              # refresh repository catalogues
pkg search nginx        # find something
pkg install nginx       # install it
pkg info                # what's installed
pkg info -l nginx       # what files a package owns
pkg delete nginx        # remove it
pkg upgrade             # update everything
pkg autoremove          # drop orphaned dependencies
```

Third-party packages land under `/usr/local`, exactly as on FreeBSD.

## Starting what you installed

A package that installs an `rc.d` script will not start the FreeBSD way: there is
no `rc.conf` here. You need a launchd job plist in
`/Local/Library/LaunchDaemons/` instead. See
**[Service Management with launchd](Service-Management-with-launchd)** for how to
write one, including the foreground-flag trap that catches most people.

## Keeping a system current

There is no stable release train yet. The NextBSD repository is republished by hand
from the latest builds, so `pkg upgrade` tracks that rolling stream. See the
[continuous release](https://github.com/nextbsd/nextbsd/releases/tag/continuous)
for the current images.

Check what you are running:

```sh
nextbsd-version       # userland build stamp
nextbsd-version -k    # installed kernel
nextbsd-version -r    # running kernel
```
