On a ZFS install, NextBSD keeps each version of the system in its own **boot environment**: a complete, bootable copy of everything packages install. An update goes into a new boot environment and the system you're using isn't touched, so going back is a restart into the earlier one. Accounts, home folders, apps, settings and logs live outside the boot environments and are the same whichever version you start.

This page covers how updates, rollbacks, Update.app, `pkg upgrade` and the startup keys work together.

> **Status (November 2026).**
>
> - **Built, and in images from the next build after 192:**
>   - Update.app and `pkg upgrade` install into a new boot environment on ZFS;
>   - Installed Versions in Update.app;
>   - `bootenv` and `boot -r` at the loader prompt;
>   - the graphical Startup Manager: on every start with more than one version, and on ⌥ Option.
> - **Not built yet:**
>   - Safe Boot;
>   - Recovery.
>
> On 192 and earlier, Update and `pkg upgrade` still update in place, so make a boot environment by hand first; see [Doing it by hand](#doing-it-by-hand).

## What a boot environment holds

| Goes back with the version | Shared by every version |
|---|---|
| `/System`, `/usr`, `/bin`, `/sbin`, `/boot` (the kernel and its extensions), `/private/etc`, the package database, and everything packages install | `/Local`: accounts, network settings, home folders, apps installed for everyone<br>`/root`, `/private/tmp`, `/private/var/log`, `/private/var/tmp` |

See [ZFS](ZFS) for the datasets. A UFS install has no boot environments: it updates in place and can't go back.

## Names

A boot environment is named after the version and build it holds:

```
NextBSD/ROOT/27.0.0-192
```

These are the same numbers `uname` and the ISO's file name show. If the name is already taken (the same build installed twice, or a name someone chose by hand), the new boot environment gets `-2`, `-3` and so on: `27.0.0-192-2`.

- **The installer** names the first one this way ([nextbsd-userland#674](https://github.com/nextbsd/nextbsd-userland/issues/674)). Installs made before that change call it `default`, which keeps working.
- **Install-over** (the installer's upgrade mode) already writes a new boot environment named after the build. Installs before #674 used the form `NextBSD-27.0.0-187`.
- **Update.app and `pkg upgrade`** use the same names: the new boot environment is named after the version installed into it.

### Boot environments you make yourself

You can make your own with any name, for example `bectl create test`. NextBSD shows it but never manages it:

- **Shown by name:** Installed Versions and the Startup Manager list it under its own name.
- **Never removed automatically:** "Keep the last 3" only counts and removes boot environments named after a build.
- **Updating from it:** an update made while you're running `test` is cloned from `test`, so your changes carry into the new version, which is still named after its build.

## How an update installs

On a ZFS install, Update.app installs every update into a new boot environment:

1. **Copy:** clone the running system (`bectl create 27.0.0-193`). A clone starts out almost empty, because it shares everything unchanged with the original.
2. **Mount** the clone.
3. **Install:** upgrade the packages inside it (`pkg -r <mounted clone> upgrade`). The running system isn't touched.
4. **Boot loader:** update it on the EFI system partition, from the new version.
5. **Activate:** make the clone the one that starts next (`bectl activate 27.0.0-193`).
6. **Restart** into the new version when you're ready. Until then you keep working in the old one.

If anything fails, Update removes the incomplete clone and nothing else has changed. After a successful update it removes the oldest versions beyond the number you keep (three unless you change it).

Behind both Update.app and `pkg upgrade` is one command, `/usr/libexec/nextbsd/bootenv-update`, with four verbs:

| Verb | Does |
|---|---|
| `check` | Does `/` live in a ZFS boot environment? |
| `begin` | Clone the running system and mount the clone. |
| `commit` | Name the clone after its version, copy its loader to the EFI partition, make it start next, and remove old versions. |
| `abort` | Remove the clone. |

How many versions are kept is `keep=N` in `/Local/Library/Preferences/org.nextbsd.bootenv-update.conf`.

On a UFS install, Update installs over the running system as it does today.

## `pkg upgrade`

`pkg upgrade` from Terminal follows the same rule. **If anything from the NextBSD repository would change, the whole upgrade goes into a new boot environment**, the way Update.app does it, and pkg finishes with:

```
NextBSD 27.0.0-193 is installed. Restart to start it.
```

- **Everything goes in the new boot environment**, including packages from other repositories. Third-party packages are part of the boot environment too. Upgrading them in place after the clone was taken would leave the new version without those upgrades.
- **Upgrades that touch only other repositories** (FreeBSD ports, your own repository) happen in place, as they do now.
- **UFS installs** always upgrade in place.

Update.app and `pkg upgrade` use the same engine, so they behave the same way. pkg's prompt, progress and package scripts run inside the new boot environment (`pkg -r <clone> upgrade`). Answering no, ^C, or a failure removes it again. To upgrade in place anyway, set `NEXTBSD_PKG_IN_PLACE=1`.

## Going back

### In Update.app

**Update → Installed Versions** lists every boot environment with its size. They are marked **Running** and **Starts next**.

- **Restart Into…** makes that version the one that starts, then restarts. Apps and system files go back to that version; your accounts, files and settings stay as they are. The newer version stays installed, and you can return to it the same way.
- **Remove…** deletes a version (`bectl destroy`). It isn't offered for the running version or the one that starts next.
- **Keep the last _N_ most recent versions** (2, 3, 5 or 10) sets how many Update keeps after an update.

If you start an earlier version, Update says so and offers to restart into the newest. It doesn't offer the newest as an update again while you're on an earlier one.

### At startup

| Hold from power-on | Starts | Status |
|---|---|---|
| ⌥ Option | The **Startup Manager**: every installed version. ← → to choose, Return to start. | Built (other bootable disks, such as an installer stick, aren't listed yet) |
| ⌘V (or V) | Verbose boot: the text console | Works today |
| ⌘S (or S) | Single-user | Works today |
| Esc | The text boot loader, stopped at its `OK` prompt | Works today |
| ⇧ Shift | Safe Boot | Planned |
| ⌘R | Recovery | To be designed |

On a PC keyboard, ⌘ is the Windows key. A version picked in the Startup Manager starts **once**; the next restart starts the usual one again.

With more than one version installed, **every** start shows the Startup Manager for 3 seconds, counting down ("Starting 27.0.0-193 in 2 seconds. Press any key to choose."), then starts the usual version; any key stops the count. `nextbsd_startup_delay` in `/boot/loader.conf` changes the seconds; `0` (or `NO`) shows only the logo. It takes the boot screen's colour: black on NextBSD, grey on Gershwin. Holding Option opens it without the countdown. To change which version starts every time, use Installed Versions. In the Startup Manager, V and S add verbose or single-user to that one start.

Option is a modifier on its own, so the loader can only see it when the computer's firmware reports held modifier keys. At the prompt (hold Esc while starting, or press a key during a serial console's countdown):

```
OK bootenv                   list the installed versions
OK bootenv 27.0.0-191        start one, once
OK boot -r                   the Startup Manager (a numbered list without a framebuffer)
OK boot -v                   verbose
OK boot -s                   single-user
```

Still to decide ([nextbsd-freebsd-compat#95](https://github.com/nextbsd/nextbsd-freebsd-compat/issues/95)):

- whether `-r` stays the version picker or becomes Recovery, to match ⌘R (today it picks the version);
- what Safe Boot turns off.

On the Raspberry Pi 500+, whether its USB keyboard's Option and ⌘ reach the loader through U-Boot still needs testing.

## Doing it by hand

This works today on any ZFS install. Before a risky change, keep a copy of the system you're running:

```sh
bectl create before-upgrade       # a copy of the running system
pkg upgrade                       # today this upgrades in place
```

If the upgraded system misbehaves, go back:

```sh
bectl activate before-upgrade     # start the copy from now on
shutdown -r now
```

Or start it once: `bectl activate -t before-upgrade`, and the restart after that goes back to the current one.

Other commands:

```sh
bectl list                        # N = running now, R = starts on restart
bectl mount 27.0.0-191 /mnt       # look inside one without starting it
bectl destroy before-upgrade      # remove one you no longer need
```

**On a Raspberry Pi** that starts its kernel straight from the FAT partition (older Pi images), the kernel isn't part of the boot environment. Going back restores everything except the kernel. Pis that boot through U-Boot and `loader.efi` keep the kernel in the boot environment, as PCs do ([nextbsd#687](https://github.com/nextbsd/nextbsd/issues/687)).

## Known gaps

- **Settings in `/private/etc` go back with the version.** Joining a directory server (`dsjoin`) writes the `/Network` line in `/etc/fstab` and the time source in `/etc/ntp.conf`. Going back to a version from before the join drops those lines, while the binding in `/Local` stays, leaving the machine half joined. Moving the join into `/Local/Library` is planned (E31 phase 2, [nextbsd#600](https://github.com/nextbsd/nextbsd/issues/600)). Other hand edits under `/etc` (sudoers, pkg repositories) also go back with the version.
- **Older names:** `default`, and install-over's `NextBSD-27.0.0-187` form, count as Update's own, so cleanup removes them once they're older than the versions kept.

## Space

A new boot environment starts almost empty, because it shares unchanged files with the one it was cloned from. Each update replaces most packages, though, so after a few updates each one holds about a full system, roughly 2 GB. Keeping three costs about 6 GB. `bectl list` shows each one's space. Removing old ones in Installed Versions, or with `bectl destroy`, gives it back.

## See also

- [ZFS](ZFS): the pool, the datasets, and copying a system to another disk
- [Installing Packages](Installing-Packages): repositories and `pkg`
- [Boot Screen](Boot-Screen): the splash, and booting verbose or single-user
- Design mockups: Update.app's Installed Versions ([apps-update#3](https://github.com/nextbsd/apps-update/pull/3), `mockups/update.html`)
