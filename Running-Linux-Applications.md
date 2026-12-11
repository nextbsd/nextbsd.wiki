NextBSD runs Linux programs through the kernel's Linux compatibility layer. The
programs live in a small Linux system, a **Devuan** root at `/compat/linux`,
which you build once with `nextbsd-linux-bootstrap` and then manage with Linux's
own `apt`. Programs from it run as your normal user, with your home folder,
alongside native ones.

This page walks through it with Firefox as the example.

> **Chromium currently doesn't work.** Recent versions crash as they start. A
> fix is planned for NextBSD 28.0 ([#902](https://github.com/nextbsd/nextbsd/issues/902)).
> Use Firefox until then. See [Chromium](#chromium) for why.

## 1. Build the Linux root

As root:

```sh
nextbsd-linux-bootstrap
```

It downloads a Devuan 6 (Excalibur) base and builds it in place at
`/compat/linux`. It needs a network connection and takes a few minutes. The base
already has the libraries graphical programs need (OpenGL/Mesa, X11, GTK 3,
fonts and sound), and it knows your users, so your account and your home under
`/Local/Users/<name>` look the same inside it.

Running it again **wipes `/compat/linux` and builds a fresh root**, so anything
you installed in it is removed.

The root's filesystems (`/proc`, `/sys`, `/dev`, `/tmp` and your home) are
mounted at every boot, so there is nothing else to set up.

## 2. Install a program

Packages are installed as root, with `apt` running inside the root:

```sh
chroot /compat/linux apt-get update
chroot /compat/linux apt-get install firefox-esr
```

The first package that pulls in `tzdata` asks for your time zone. Answer it, or
set the zone first so it doesn't ask:

```sh
ln -sf /usr/share/zoneinfo/America/Chicago /compat/linux/etc/localtime
echo America/Chicago > /compat/linux/etc/timezone
```

## 3. Have an X server running

Graphical Linux programs draw through X, so they must be started **inside a
running X session**:

- If you use the Gershwin desktop, you already have one.
- Otherwise, install the X server, which is the recommended way:

  ```sh
  pkg install NextBSD-xlibre
  ```

  Then, as your normal user, start a session with `startx`. It opens a basic
  window manager with terminal windows.

## 4. Run it as your normal user

From a terminal **inside the X session**, not as root:

```sh
/compat/linux/usr/lib/firefox-esr/firefox-esr &
```

**Use the program's own path**, `/compat/linux/usr/lib/firefox-esr/firefox-esr`,
not `/compat/linux/usr/bin/firefox-esr`. The `bin` one is a shell script; run
from outside the root, NextBSD's `/bin/sh` would run it and look for its files
outside `/compat/linux`.

To start it from an ssh session or a text console instead, log in as **the user
who started X** and name the display:

```sh
DISPLAY=:0 /compat/linux/usr/lib/firefox-esr/firefox-esr &
```

To type just `firefox`, add an alias to your `~/.zshrc`:

```sh
alias firefox='/compat/linux/usr/lib/firefox-esr/firefox-esr'
```

### Add it to XLibre's Applications menu

In XLibre.app you can start a program from the **Applications** menu instead of
typing its path. To add Firefox, run this in Terminal as your normal user:

```sh
defaults write org.nextbsd.XLibre XLibreApplications '({Name = "Firefox"; Command = "/compat/linux/usr/lib/firefox-esr/firefox-esr";})'
```

Then quit XLibre and open it again. Choose **Applications › Firefox**.

To add more programs, list them all, separated by commas. Each time, the command
replaces the whole list. A `Key` gives a program a shortcut, here **⌘K**:

```sh
defaults write org.nextbsd.XLibre XLibreApplications '(
  {Name = "Firefox"; Command = "/compat/linux/usr/lib/firefox-esr/firefox-esr";},
  {Name = "Clock"; Command = "xclock -digital"; Key = "k";}
)'
```

To go back to just xterm:

```sh
defaults delete org.nextbsd.XLibre XLibreApplications
```

### Chromium

**Chromium crashes as it starts, and a fix is planned for NextBSD 28.0**
([#902](https://github.com/nextbsd/nextbsd/issues/902)). It affects Chromium 154
and later, and probably other programs built on those versions, such as Electron
apps. You may see `Trace/BPT trap`, or `exited on signal 5` in `dmesg`.

It used to work. Chromium changed, not NextBSD: its processes share
memory, and it now gets a read-only handle to that memory by opening
`/proc/self/fd`. Linux returns a read-only handle there. NextBSD, like FreeBSD,
returns the original, writable one. Chromium checks, and quits on purpose.

Your mounts are fine. Leave `/compat/linux/dev/fd` mounted: other Linux programs,
such as Claude Code, need it.

The rest of this section is for a version of Chromium without the problem:

```sh
/compat/linux/usr/lib/chromium/chromium --no-sandbox &
```

- **`--no-sandbox` is required.** Chromium's Linux sandbox depends on Linux
  features the compatibility layer doesn't provide (namespaces and seccomp), so
  without the flag it refuses to start. The cost is that a malicious web page
  that breaks into Chromium gets your user's rights, instead of being confined.
  Electron apps (VS Code and others) need the same flag.
- **For GPU acceleration, add `--use-angle=gles-egl`** (with the `=`; Chromium
  silently ignores `--use-angle-gles-egl`):

  ```sh
  /compat/linux/usr/lib/chromium/chromium --no-sandbox --use-angle=gles-egl &
  ```

  **Why it isn't on by default:** Chromium draws through ANGLE. On a Linux
  desktop, ANGLE's default backend is desktop OpenGL through GLX, and on
  NextBSD's X server that path doesn't work well: Chromium logs repeated
  `glXGetMscRateOML` errors and runs slowly or falls back to software. ANGLE's
  OpenGL ES backend over EGL works, but Chromium only picks it when told to.
  Linux distributions add the flag for you in their Chromium launcher config
  (Raspberry Pi OS starts Chromium with `--use-angle=gles`); NextBSD doesn't ship
  such a config yet (nextbsd/apps-xlibre#36).

  To check it worked, open `chrome://gpu`: `GL_RENDERER` should name your GPU
  (for example `ANGLE (Intel, ...)` or `V3D 7.1`), not `llvmpipe` or
  `SwiftShader`. It needs an X server with GPU (DRI3) support; without it,
  Chromium falls back to software rendering whatever the flag.

## 5. Sound

NextBSD's sound devices are OSS (`/dev/dsp`, `/dev/mixer`). Linux programs play
through ALSA instead, and ALSA's default device is a Linux sound card the
compatibility layer doesn't provide. Until ALSA is pointed at OSS, Linux
programs are silent even though native ones play. The root already has
`libasound2` and `libpulse0`; it needs ALSA's OSS plugin and a config file.

As root:

```sh
chroot /compat/linux apt-get install libasound2-plugins alsa-utils
cat > /compat/linux/etc/asound.conf <<'EOF'
pcm.!default {
    type oss
    device /dev/dsp
}
ctl.!default {
    type oss
    device /dev/mixer
}
EOF
```

- **`libasound2-plugins`** has ALSA's `oss` plugin.
- **`alsa-utils`** has `aplay` and `speaker-test`, for testing.
- **`asound.conf`** sends ALSA's default playback to `/dev/dsp` and its mixer to
  `/dev/mixer`. Every Linux program in the root uses it, Chromium included.

Restart any Linux program that was already running.

### Programs that only support PulseAudio

Chromium falls back to ALSA when there is no PulseAudio server, so it works with
the setup above. Some programs only talk to PulseAudio and stay silent even when
`aplay` works. For those, install `apulse`. It gives a program the PulseAudio
library on top of ALSA, with no PulseAudio server:

```sh
chroot /compat/linux apt-get install apulse
```

Then start the program through it, as your normal user:

```sh
/compat/linux/usr/bin/apulse /compat/linux/path/to/program &
```

Don't install the `pulseaudio` server package; nothing here needs it.

### Several programs at once

NextBSD's sound driver mixes programs itself, with virtual channels
(`sysctl hw.snd.vchans_enable` is `1`), so several programs can play at the same
time. ALSA's `dmix` isn't needed, and doesn't work here: it needs a real ALSA
sound card underneath, and refuses the OSS plugin with `Invalid type 'oss' for
slave PCM`.

### Testing

Each step tests one more layer, so the first one that fails shows where the
problem is. The `dd` lines play a second of loud static, so turn the volume down
first.

1. **NextBSD's sound device.** `cat /dev/sndstat` should list a `pcm` device
   marked `default`. Then play from NextBSD itself:

   ```sh
   dd if=/dev/urandom of=/dev/dsp bs=8k count=40
   ```

2. **A Linux program on `/dev/dsp`,** without ALSA:

   ```sh
   chroot /compat/linux dd if=/dev/urandom of=/dev/dsp bs=8k count=40
   ```

3. **ALSA,** the path most Linux programs use:

   ```sh
   chroot /compat/linux speaker-test -D default -t sine -l 1
   chroot /compat/linux aplay /usr/share/sounds/alsa/Front_Center.wav
   ```

4. **The PulseAudio library through `apulse`.** `paplay` is a small PulseAudio
   player; `--no-install-recommends` keeps the PulseAudio server out:

   ```sh
   chroot /compat/linux apt-get install --no-install-recommends pulseaudio-utils
   chroot /compat/linux apulse paplay /usr/share/sounds/alsa/Front_Center.wav
   ```

5. **As your normal user,** outside the root, the way programs actually run:

   ```sh
   /compat/linux/usr/bin/aplay /compat/linux/usr/share/sounds/alsa/Front_Center.wav
   ```

Volume is set on the NextBSD side, with `mixer` (for example
`mixer vol=80 pcm=80`).

## AppImages

AppImages use the same Linux root. Run them with `runappimage`:

```sh
chmod +x ~/Downloads/Some.AppImage
runappimage ~/Downloads/Some.AppImage
```

## A shell inside the root

- `chroot /compat/linux` gives a **root** shell inside the Linux system, in `/`,
  for package work. It doesn't log you in as yourself.
- `chroot /compat/linux su - <name>` logs you in as yourself inside the root, in
  your home folder, with your shell settings.

## Troubleshooting

- **Chromium stops with `Trace/BPT trap` or `signal 5`.** A known problem, to be
  fixed in NextBSD 28.0. See [Chromium](#chromium).
- **`linux: … unsupported …` lines in `dmesg`.** The compatibility layer notes
  each Linux feature a program asks for and doesn't get, such as `TCP_INFO`,
  some `prctl` options or `landlock`. Chromium prints hundreds of these. They
  are harmless unless the program actually fails.
- **Blank or slow window in a virtual machine.** Without GPU acceleration the
  X server draws in software. If Chromium's window stays blank, add
  `--disable-gpu`.
- **"cannot open display".** Run the program as the user who started X, from
  inside the session or with `DISPLAY=:0`.
- **No sound, `cannot find card '0'` or `Unknown PCM default`.** ALSA has no
  `/etc/asound.conf` in the root, so it looks for a Linux sound card. Set it up
  as in [Sound](#5-sound).
- **`Unknown PCM type oss` or a missing `libasound_module_pcm_oss.so`.** The
  OSS plugin isn't installed: `chroot /compat/linux apt-get install
  libasound2-plugins`.
- **`aplay` works but a program is silent.** The program only supports
  PulseAudio. Start it through `apulse`.
- **`/dev/sndstat` lists no devices.** The machine has no sound device NextBSD
  has a driver for. In a virtual machine, give it an Intel HD Audio controller.

## See also

- [Installing Packages](Installing-Packages) for `NextBSD-xlibre`
- [Installing Gershwin Desktop](Installing-Gershwin-Desktop)
