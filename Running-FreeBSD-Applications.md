NextBSD runs FreeBSD programs unchanged: they live in a small FreeBSD system, a
**FreeBSD root** at `/compat/freebsd`, which you build once with
`nextbsd-freebsd-bootstrap` and then fill with FreeBSD's own packages. Programs
from it run as your normal user, with your home folder, alongside native ones.

This page walks through it with **Mousepad**, a GTK text editor, as the example.
For programs that run in a terminal, see [Terminal programs](#5-terminal-programs).
For Linux programs, see [Running Linux Applications](Running-Linux-Applications).

The FreeBSD root is for **standalone programs**. NextBSD's own programs never
use the libraries inside it, and its packages never mix with NextBSD's.

## 1. Build the FreeBSD root

As root:

```sh
nextbsd-freebsd-bootstrap
```

It installs FreeBSD's own base system at `/compat/freebsd`, at the FreeBSD
release this NextBSD is synced to (`sw_vers -freebsdRelease`, for example
`15.1-RELEASE`). It needs a network connection and takes about a minute.

- **What it installs:** FreeBSD's `FreeBSD-set-minimal-jail` set and FreeBSD's
  runtime libraries, from FreeBSD's `base_release` repository; then, from
  FreeBSD's packages, FreeBSD's own `pkg` and **zsh**, with NextBSD's zsh
  settings and its two plugins (autosuggestions and syntax highlighting), so
  your shell inside the root is the one you're used to. That is about 160 MB.
  Programs you add bring their own libraries: a GTK program such as Mousepad
  takes the root to about 950 MB.
- **On ZFS** the root is its own dataset, `<pool>/compat/freebsd`, outside the
  boot environments, so it stays the same when NextBSD is upgraded.
- **It knows your users:** your account, your groups and your home under
  `/Local/Users/<name>` look the same inside it.
- **Fonts:** it uses NextBSD's fonts, from `/System/Library/Fonts`,
  `/Local/Library/Fonts` and `~/Library/Fonts`.

Running it again **erases `/compat/freebsd` and builds a fresh root**, so
anything you installed in it is removed. In a terminal it asks first; type
`yes` to go ahead.

The root's file systems (`/dev`, `/tmp`, `/Local`, `/Network`, your home and
NextBSD's fonts) are mounted at every boot, so there is nothing else to set up.
`/compat/freebsd/.nextbsd-freebsd-root` records the release it was built from.

## 2. Install a program

Packages are installed as an administrator, with FreeBSD's `pkg` running inside
the root:

```sh
sudo nextbsd-freebsd pkg install mousepad
```

- They come from **FreeBSD's `quarterly` repository**, the same packages a
  FreeBSD system installs.
- The first install reads FreeBSD's package catalogue, which takes a minute
  or two; later installs take seconds.
- **Never mix the two package systems.** `sudo nextbsd-freebsd pkg …` changes
  only the FreeBSD root; plain `pkg` changes NextBSD. Don't add FreeBSD's
  repository to NextBSD's `pkg`, and don't run NextBSD's `pkg` on the root.
- Any `pkg` command works the same way: `sudo nextbsd-freebsd pkg search
  editor`, `… pkg info`, `… pkg delete mousepad`.

## 3. Have an X server running

Graphical FreeBSD programs draw through X, on **XLibre**:

- If you use the Gershwin desktop, you already have an X session.
- On the NextBSD desktop, open **XLibre** from Applications. It puts X programs
  on the desktop next to your other windows and opens an xterm.

## 4. Run it as your normal user

From a terminal inside the X session, such as XLibre's xterm, not as root:

```sh
nextbsd-freebsd run mousepad &
```

`nextbsd-freebsd run` runs one program from the root, as you, in the current
folder (or your home folder if the root doesn't have it). To start it from
Terminal, an ssh session or a text console instead, log in as the user who
started X and name the display:

```sh
DISPLAY=:0 nextbsd-freebsd run mousepad &
```

To type just `mousepad`, add an alias to your `~/.zshrc`:

```sh
alias mousepad='nextbsd-freebsd run mousepad'
```

### Add it to XLibre's Applications menu

To start Mousepad from XLibre's **Applications** menu, run this in Terminal as
your normal user:

```sh
defaults write org.nextbsd.XLibre XLibreApplications '({Name = "Mousepad"; Command = "nextbsd-freebsd run mousepad";})'
```

Then quit XLibre and open it again. The command replaces the whole list; see
[Running Linux Applications](Running-Linux-Applications#add-it-to-xlibres-applications-menu)
for several entries and shortcuts.

### Sound

FreeBSD programs use the sound device directly (OSS, `/dev/dsp`), the same way
NextBSD's own programs do, so there is nothing to set up. Volume is set on the
NextBSD side with `mixer`.

## 5. Terminal programs

Programs that run in a terminal don't need an X server. Run them from Terminal,
a text console or an ssh session. For example, `jq`, a JSON tool:

```sh
sudo nextbsd-freebsd pkg install jq
echo '{"name": "NextBSD", "release": 27}' | nextbsd-freebsd run jq .name
```

### A shell inside the root

```sh
nextbsd-freebsd
```

opens a login shell in the FreeBSD root, as you, in your home folder: zsh, with
NextBSD's settings. Every program you
start from it is FreeBSD's, with the root's `/usr/local/bin` first in `PATH`.
Type `exit` to leave.

### Building FreeBSD's source in the root

The root can build FreeBSD's source tree, a kernel included, with FreeBSD's
own compiler. Install the development tools first:

```sh
sudo nextbsd-freebsd pkg install -r FreeBSD-base FreeBSD-set-devel
sudo nextbsd-freebsd pkg install git python3
```

Then, in a shell inside the root, set three things the build needs:

```sh
export UNAME_s=FreeBSD
export MAKEOBJDIRPREFIX=$HOME/obj
mkdir -p $MAKEOBJDIRPREFIX
NB="WITHOUT_CLANG_BOOTSTRAP=yes WITHOUT_LLD_BOOTSTRAP=yes WITHOUT_ELFTOOLCHAIN_BOOTSTRAP=yes"
cd ~/src
make -j4 $NB kernel-toolchain
make -j4 $NB buildkernel KERNCONF=GENERIC
```

- **`UNAME_s=FreeBSD`** is the important one. The root reports `NextBSD`, so
  without it FreeBSD's build thinks it is cross-building from a foreign
  system and stops with `Host tool '/bin/bash' is missing`.
- **`MAKEOBJDIRPREFIX`** must point at a folder that already exists.
- **The `WITHOUT_…_BOOTSTRAP` options** use the root's own clang instead of
  building a new one first, which would take hours. That's safe when the
  source is the same FreeBSD release as the root.
- **Run `kernel-toolchain` before `buildkernel`.** `buildkernel` uses the
  `config` it builds, not the one in the root, and fails with
  `config: not found` without it.
- **NextBSD's kernel** (nextbsd-kernel) is prepared by `ci/prepare-src.sh`,
  written for its Linux build container. In the root it also needs GNU `sed`
  first in `PATH` (`sudo nextbsd-freebsd pkg install gsed`, then a folder with
  `sed` linked to `/usr/local/bin/gsed`), and its system-call step run as
  plain `make -C sys/kern sysent` instead of through `make.py`.

## 6. Updating

**Packages in the root**, including FreeBSD's security fixes for the root's
base system:

```sh
sudo nextbsd-freebsd pkg upgrade
```

**A new FreeBSD release.** When NextBSD moves to a new FreeBSD release (15.2,
then 16.0), the root stays on the one it was built from; FreeBSD programs keep
running on the newer system. `nextbsd-freebsd-bootstrap upgrade`, to move the
root to the new release without losing your packages, is coming after the 27.0
beta ([#932](https://github.com/nextbsd/nextbsd/issues/932)). Until then, to move
it, build a fresh root with `nextbsd-freebsd-bootstrap` and install your
programs again.

## Troubleshooting

- **`uname` says NextBSD.** Inside the root, `uname -s` prints `NextBSD`, not
  `FreeBSD`: the kernel answers for NextBSD. FreeBSD's `pkg` still picks
  FreeBSD's packages, and nearly every program doesn't care. The rare install
  script that checks `uname` may take a wrong turn; setting `UNAME_s=FreeBSD`
  makes `uname` answer FreeBSD for that command.
- **`ping`, `su` and other setuid programs don't work.** Normal users enter the
  root without the right to gain privileges, so setuid programs inside it can't.
  Administrators (members of `wheel`) enter without that limit. Use NextBSD's
  own `ping`, and `sudo` outside the root.
- **The shell inside the root is `/bin/sh`, not zsh.** The bootstrap couldn't
  install zsh, usually because there was no network; it says so as it
  finishes. Add it with `sudo nextbsd-freebsd pkg install zsh`.
- **"cannot open display".** Start XLibre first, and run the program as the
  user who started it, from its xterm or with `DISPLAY=:0`.
- **Text is missing or a window is enormous.** The root can't see any fonts.
  Check `mount -p | grep Fonts` lists `/compat/freebsd/System/Library/Fonts`;
  if not, restart the computer, or run `nextbsd-freebsd-bootstrap` to build the
  root again.
- **`nextbsd-freebsd-bootstrap` says the root is still in use.** A program from
  the root is running, or you have a shell open in it. Quit it, then run the
  bootstrap again. Nothing has been changed when it says this.
- **Deleting the root by hand.** Don't use `rm -rf`: FreeBSD's base files carry
  the system-immutable flag (`schg`), and the root has file systems mounted
  inside it, your home included. Run `nextbsd-freebsd-bootstrap`, which unmounts
  everything safely, or on ZFS `zfs destroy -r <pool>/compat/freebsd` after
  `umount` of everything under `/compat/freebsd`.

## See also

- `nextbsd-freebsd-bootstrap(8)` and `nextbsd-freebsd(1)`
- [Running Linux Applications](Running-Linux-Applications)
- [Installing Packages](Installing-Packages) for NextBSD's own packages
