NextBSD runs Linux programs through the kernel's Linux compatibility layer. The
programs live in a small Linux system, a **Devuan** root at `/compat/linux`,
which you build once with `nextbsd-linux-bootstrap` and then manage with Linux's
own `apt`. Programs from it run as your normal user, with your home folder,
alongside native ones.

This page walks through it with Chromium as the example.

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
chroot /compat/linux apt-get install chromium
```

The first package that pulls in `tzdata` asks for your time zone. Answer it, or
set the zone first so it doesn't ask
([nextbsd-userland#520](https://github.com/nextbsd/nextbsd-userland/issues/520)
will do this automatically):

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
/compat/linux/usr/lib/chromium/chromium --no-sandbox &
```

- **Use the program's own path**, `/compat/linux/usr/lib/chromium/chromium`, not
  `/compat/linux/usr/bin/chromium`. The `bin` one is a shell script; run from
  outside the root, NextBSD's `/bin/sh` would run it and look for its files
  outside `/compat/linux`.
- **`--no-sandbox` is required.** Chromium's Linux sandbox depends on Linux
  features the compatibility layer doesn't provide (namespaces and seccomp), so
  without the flag it refuses to start. The cost is that a malicious web page
  that breaks into Chromium gets your user's rights, instead of being confined.
  Electron apps (VS Code and others) need the same flag.

To start it from an ssh session or a text console instead, log in as **the user
who started X** and name the display:

```sh
DISPLAY=:0 /compat/linux/usr/lib/chromium/chromium --no-sandbox &
```

To type just `chromium`, add an alias to your `~/.zshrc`:

```sh
alias chromium='/compat/linux/usr/lib/chromium/chromium --no-sandbox'
```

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

- **`linux: … unsupported …` lines in `dmesg`.** The compatibility layer notes
  each Linux feature a program asks for and doesn't get, such as `TCP_INFO`,
  some `prctl` options or `landlock`. Chromium prints hundreds of these. They
  are harmless unless the program actually fails.
- **Blank or slow window in a virtual machine.** Without GPU acceleration the
  X server draws in software. If Chromium's window stays blank, add
  `--disable-gpu`.
- **"cannot open display".** Run the program as the user who started X, from
  inside the session or with `DISPLAY=:0`.

## See also

- [Installing Packages](Installing-Packages) for `NextBSD-xlibre`
- [Installing Gershwin Desktop](Installing-Gershwin-Desktop)
