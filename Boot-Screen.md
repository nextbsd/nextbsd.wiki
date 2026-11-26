NextBSD boots the way a Mac does. A normal boot shows a splash screen: the NextBSD cube with a spinner below it, and no text. The splash stays up until the login prompt or the login window appears. A verbose or single-user boot shows the usual text console instead.

## What you see

| Boot | Screen |
|---|---|
| Normal | The splash from the boot loader until login. Black background with a white spinner, or grey (`#5F6770`) with a dark spinner when the Gershwin login window is installed. |
| Verbose (`-v`) | Text console with every kernel and launchd message. |
| Single-user (`-s`) | Text console, ending at a root shell. |
| Serial console attached | Text console. The splash is never used when the loader or firmware sends the console to a serial port. |

The screen never goes black and never shows text between the boot loader and login. When the graphics driver loads, the console moves to the driver's framebuffer with the splash already drawn on it, the way Darwin's console moves to a new framebuffer address.

How the splash ends depends on what you log in with:

- **Login prompt (getty):** the splash clears to black and the `login:` prompt appears.
- **Login window (Gershwin):** the login window takes the screen with the splash still on it. The cube and spinner disappear and the login panel appears on the same grey. Gershwin never shows a text console.

A boot that stops before login keeps spinning, as a Mac does. To see where it stopped, boot verbose (hold Command-V).

## Choosing the style

The loader variable `bootsplash_style` sets the style: `black` (the default) or `grey`. The base system never sets it. The package **`NextBSD-bootloader-gershwin`** sets `grey`, by installing `/boot/loader.conf.d/bootsplash.conf`:

```sh
pkg install NextBSD-bootloader-gershwin   # grey from the next boot
pkg delete NextBSD-bootloader-gershwin    # back to black
```

Keep `bootsplash_style` in that one file. The loader reads `loader.conf.d` in directory order, so a second file setting it gives an unpredictable result.

The boot loader and its splash images are in the **`NextBSD-bootloader`** package, which every NextBSD system has. On a Raspberry Pi 5 there is no boot loader: the kernel draws the splash itself and always uses black.

## Booting verbose or single-user

Hold a startup key from power-on until the screen changes, as on a Mac:

| Key | Boot |
|---|---|
| Command-V (Windows-V on a PC keyboard), or V | Verbose |
| Command-S (Windows-S), or S | Single-user |
| Esc | Text boot loader, stopped at its `OK` prompt |

The loader reads the keys once, when it starts. Once the splash is on screen, no key leaves it.

Option, to choose which installed version to start, is planned; see [Updates and Boot Environments](Updates-and-Boot-Environments#at-startup).

To boot verbose or single-user every time, set it in `loader.conf.d`:

```sh
# /boot/loader.conf.d/verbose.conf: delete the file to go back
boot_verbose="YES"     # or boot_single="YES"
```

You can also pass `-v` or `-s` as UEFI load options for `loader.efi`, or attach a serial console. A boot that fails inside the loader, for example because it can't find a kernel, drops to the text console and shows everything the loader printed.

## When something goes wrong

- **Root filesystem prompts** (`mountroot>`) and **GELI passphrase prompts** switch to the text console so they can be answered.
- **A kernel panic** replaces the splash with the full panic text. A friendlier, Mac-style panic screen is planned separately ([nextbsd#620](https://github.com/nextbsd/nextbsd/issues/620)).

## Checking the boot mode

The console state is in the `hw.iokit.console` sysctls:

```sh
sysctl hw.iokit.console
```

| Sysctl | Meaning |
|---|---|
| `boot_display` | `1` graphics boot, `2` text boot |
| `style` | `0` black, `1` grey |
| `state` | `graphics` (splash spinning), `paused` (spinner paused while a driver starts), `released` (a display server owns the screen), `text` |
| `width`, `height`, `depth`, `rowbytes`, `scale` | the console framebuffer |

## Hardware

The splash stays on screen without a flash on Intel graphics, AMD APUs with DCN 3.0 or later, QEMU's standard VGA (bochs), the Raspberry Pi 5, and NVIDIA up to the point where the display server starts. On some AMD GPUs the spinner pauses for one to three seconds while the driver starts; the splash stays on screen. Other GPUs can show a brief flash when their driver sets its first display mode. Fixing those is tracked under the graphical boot epic ([nextbsd#542](https://github.com/nextbsd/nextbsd/issues/542)).
