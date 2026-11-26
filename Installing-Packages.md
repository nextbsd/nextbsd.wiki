NextBSD uses **`pkg(8)`** as its package manager, with its own package repository.
Everything NextBSD publishes comes from there: the OS itself and the optional base
packages.

NextBSD's packages are built for NextBSD's own ABI, **`NextBSD:27:<arch>`**. FreeBSD's
packages aren't supported. If you need one anyway, see
[Using FreeBSD packages (unsupported)](#using-freebsd-packages-unsupported) at the end
of this page.

## Repositories

**Nothing to set up.** Every published `.img` and `.iso` ships the NextBSD repository
enabled, so `pkg` works the moment you boot:

| File | What it is |
|---|---|
| `/private/etc/pkg/NextBSD.conf` | The NextBSD repository: the OS and the optional base packages |
| `/private/etc/pkg.conf` | pkg's settings |

NextBSD's own configuration lives in `/private/etc`, like the rest of the system's
configuration. NextBSD publishes only base packages (the core OS and the optional
base packages below), and doesn't configure any other repository.

The NextBSD repository points at the continuous release for the machine's
architecture (`continuous-${MACHINE}`), so it tracks whatever was published most
recently.

### How pkg works on NextBSD

The `pkg` you run is NextBSD's build of pkg 2.8.4, and it only ever comes from the
NextBSD repository:

- **ABI.** pkg works out the system's ABI, `NextBSD:27:<arch>`, by itself, and only
  installs packages built for it. `pkg config ABI` prints it.
- **Configuration** is read from `/private/etc/pkg.conf` and the repository in
  `/private/etc/pkg/`.
- **pkg itself** only ever comes from the NextBSD repository. `pkg upgrade` never
  replaces it from any other repository.

## Updating the OS

```sh
pkg update
pkg upgrade                       # rolling: picks up each new snapshot
```

A booted image already has `NextBSD-everything` installed, so `pkg upgrade` is the
normal way to move a system forward. On a ZFS install, keep a boot environment to go
back to before upgrading; see [Updates and Boot Environments](Updates-and-Boot-Environments)
for how that works today and how updates will install into their own boot environments. To reinstall the core set explicitly:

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
| `NextBSD-xlibre` | The X server (XLibre 25.1.9), drivers and tools | displayserver-support, xlibs, mesa, mesa-x11 | 23 MB |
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

## Everyday package use

```sh
pkg update                        # refresh the repository catalogue
pkg search NextBSD-               # list what the NextBSD repository offers
pkg install NextBSD-printing-support
pkg info                          # what's installed
pkg info -l NextBSD-xlibre        # what files a package owns
pkg upgrade                       # update everything
pkg autoremove                    # drop orphaned dependencies
```

## Keeping a system current

There is no stable release train yet. The NextBSD repository is republished by hand
from the latest builds, so `pkg upgrade` tracks that rolling stream. See the
[continuous release](https://github.com/nextbsd/nextbsd/releases/tag/continuous)
for the current images.

Check what you are running:

```sh
nextbsd-version       # userland build stamp
uname -r              # NextBSD's release, 27.0.0
uname -K              # NextBSD's version number, 2700000
```

---

## Using FreeBSD packages (unsupported)

> **Unsupported. Optional. It may break.**
>
> NextBSD no longer ships or configures FreeBSD's package repository, and **FreeBSD
> packages are no longer officially supported** on NextBSD. They're built for FreeBSD
> 15 (`FreeBSD:15:<arch>`), not for NextBSD. Many still install and run today, but
> nothing guarantees it, and a NextBSD update can break them at any time. In the
> future, FreeBSD packages may only work inside a jail or under a `/compat/freebsd`
> prefix. Don't report problems with them as NextBSD bugs.

If you still want them, you add FreeBSD's repository yourself and name it on every
pkg command that uses it.

### 1. Add FreeBSD's signing key

NextBSD doesn't ship FreeBSD's package signing key (`/usr/share/keys/pkg`), so keep
a copy of its fingerprint next to the repository configuration:

```sh
mkdir -p /usr/local/etc/pkg/fingerprints/FreeBSD/trusted
cat > /usr/local/etc/pkg/fingerprints/FreeBSD/trusted/pkg.freebsd.org.2013102301 <<'EOF'
function: "sha256"
fingerprint: "b0170035af3acc5f3f3ae1859dc717101b4e6c1d0a794ad554928ca0cbb2f438"
EOF
```

### 2. Add the repository

Create `/usr/local/etc/pkg/repos/FreeBSD.conf`, with your architecture in the URL:
`amd64`, or **`aarch64`** on arm64 (pkg's name for 64-bit ARM, not `arm64`).

```
FreeBSD: {
  url: "pkg+https://pkg.FreeBSD.org/FreeBSD:15:amd64/latest",
  mirror_type: "srv",
  signature_type: "fingerprints",
  fingerprints: "/usr/local/etc/pkg/fingerprints/FreeBSD",
  enabled: no
}
```

Keep it **`enabled: no`**. pkg refuses a repository whose packages don't match the
system's ABI, so with the repository enabled every plain `pkg update` and
`pkg upgrade` of NextBSD fails with *"repository FreeBSD contains packages with wrong
ABI"*. A disabled repository is still used when you name it with `-r`.

### 3. Run pkg against it

Give pkg FreeBSD's ABI in the environment of that one command, and name the
repository. In these examples `nginx` is a **FreeBSD package** from FreeBSD's
repository. NextBSD doesn't build it.

```sh
ABI=FreeBSD:15:amd64 OSVERSION=1501000 IGNORE_OSVERSION=yes \
    pkg install -r FreeBSD nginx
```

On arm64, use `ABI=FreeBSD:15:aarch64`. The other variables:

- `IGNORE_OSVERSION=yes` stops pkg comparing the packages' FreeBSD version with the
  system's.
- `OSVERSION=1501000` only stops pkg from printing *"Setting ABI requires setting
  OSVERSION"* on every run. Leave it out if you don't mind the message.

Use the same prefix for anything else that reads the FreeBSD repository:

```sh
ABI=FreeBSD:15:amd64 OSVERSION=1501000 IGNORE_OSVERSION=yes pkg search -r FreeBSD nginx
ABI=FreeBSD:15:amd64 OSVERSION=1501000 IGNORE_OSVERSION=yes pkg upgrade -r FreeBSD
```

Don't set `ABI` in `/private/etc/pkg.conf`. That makes pkg treat the whole system as
FreeBSD, and it then can't see NextBSD's own packages, so `pkg upgrade` stops
updating the OS.

FreeBSD packages land under `/usr/local`. They can't overwrite NextBSD's own files:
pkg only lets packages from other repositories install under `/usr/local` and `/var`.

### Starting what you installed

A FreeBSD package that installs an `rc.d` script won't start the FreeBSD way: there
is no `rc.conf` here. You need a launchd job plist in
`/Local/Library/LaunchDaemons/` instead. See
**[Service Management with launchd](Service-Management-with-launchd)** for how to
write one, including the foreground-flag trap that catches most people.

### Caveats

- **Not supported.** It may stop working with any NextBSD update.
- **Not tested.** NextBSD's CI never installs or runs FreeBSD packages.
- **Library clashes.** A FreeBSD package can bring its own copy of a library that
  NextBSD already ships in base, and the two can conflict at run time.
- **Future direction.** FreeBSD packages may later be supported only inside a jail
  or under a `/compat/freebsd` prefix, not on the host.
- To stop using them, delete the packages with `pkg delete` and remove
  `/usr/local/etc/pkg/repos/FreeBSD.conf`.
