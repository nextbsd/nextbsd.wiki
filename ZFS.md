NextBSD installs onto **ZFS**. The installer (Installer.app, or the text installer on the live media) puts every new install on a ZFS pool, on PCs (amd64 and arm64) and on the Raspberry Pi 5 family. There is nothing to choose: the screens are the same as before. The install media themselves (the live ISOs and the Raspberry Pi image) still use UFS; only the installed system is ZFS.

ZFS is FreeBSD's own OpenZFS, compiled into the NextBSD kernel, so nothing has to be loaded at boot. `zfs`, `zpool` and `bectl` are in the base system.

## The pool and its datasets

The pool is called **`NextBSD`**. Everything the operating system installs lives in a **boot environment** under `NextBSD/ROOT`; the things people and admins create live in datasets of their own, shared by every boot environment.

| Dataset | Mounted at | Rolls back with the system? |
|---|---|---|
| `NextBSD/ROOT/27.0.0-192` | `/` | Yes: this is the boot environment, named after the version and build in it (`default` on installs made before [nextbsd-userland#674](https://github.com/nextbsd/nextbsd-userland/issues/674)). `/System`, `/usr`, `/bin`, `/boot`, `/private/etc`, `/private/var/db` (the package database) and everything else packages install. |
| `NextBSD/Local` | `/Local` | No. Accounts and groups (`/Local/Library/DirectoryServices`), network settings, the display arrangement, home folders (`/Local/Users`) and apps installed for everyone (`/Local/Applications`). |
| `NextBSD/root` | `/root` | No. Root's home folder. |
| `NextBSD/private/tmp` | `/private/tmp` (`/tmp`) | No. `setuid=off`. |
| `NextBSD/private/var/log` | `/private/var/log` | No. Logs keep their history across a rollback. `exec=off`, `setuid=off`. |
| `NextBSD/private/var/tmp` | `/private/var/tmp` | No. `setuid=off`. |

The pool uses `compression=lz4`, `atime=off`, `autotrim=on` and 4K sectors (`ashift=12`).

```sh
zpool list                 # the pool
zfs list -o name,mountpoint,used    # the datasets
```

## How it boots

- **PCs:** the disk has three GPT partitions: BIOS boot code (`gptzfsboot`), the EFI system partition (`loader.efi`) and the pool. The loader boots whatever boot environment the pool's `bootfs` property names, so nothing in `/boot/loader.conf` names the root and switching boot environments needs no edits.
- **Raspberry Pi 5 family:** the Pi's firmware can only read FAT, so the disk keeps its FAT boot partition (`config.txt`, the device tree and `kernel8.img`) and the pool sits on the second partition. `cmdline.txt` on the FAT partition names the root, for example `vfs.root.mountfrom=zfs:NextBSD/ROOT/27.0.0-192 vfs.mountroot.timeout=30`; the kernel finds and imports the pool itself. The timeout matters for USB disks, which can appear a few seconds after the kernel first looks. Until the Pi boots through a loader ([nextbsd#687](https://github.com/nextbsd/nextbsd/issues/687)), its kernel lives on the FAT partition, outside the boot environment.
- **At every boot**, launchd's boot pass makes `/` read-write (no `fsck` on ZFS), mounts every dataset (`zfs mount -a`) before anything reads `/Local`, shares any datasets marked for NFS (`zfs share -a`), imports other pools listed in `/etc/zfs/zpool.cache`, and sets the **host ID** (`kern.hostid`) from `/etc/hostid`, creating it on first boot.

## Boot environments

A boot environment is a complete, bootable copy of the system. Because the shared datasets live outside it, going back to an earlier boot environment undoes system and package changes without touching accounts, home folders, apps, settings or logs.

```sh
bectl list                        # boot environments; N = active now, R = on reboot
bectl create before-change        # a copy of the running system
bectl activate before-change      # boot it next time
bectl destroy before-change
```

**Installing over an existing ZFS install** (the installer's upgrade mode) writes the new system into a **new** boot environment named after the build, for example `27.0.0-193` (`NextBSD-27.0.0-187` before [nextbsd-userland#674](https://github.com/nextbsd/nextbsd-userland/issues/674)), makes it the one that boots, and leaves the old one in place. Accounts, home folders, apps, settings, the host ID and the SSH host keys carry over.

How updates, `pkg upgrade`, Update.app and the startup keys use boot environments, and how to go back to an earlier version, is on [Updates and Boot Environments](Updates-and-Boot-Environments).

## Copying a system to another disk

On an installed system, Installer.app can copy the running system to another disk. On ZFS the copy gets a pool named **`NextBSD-xxxx`** (random hex), never `NextBSD`: the kernel finds its root pool by name, so two attached disks must not share one.

- **From a ZFS system**, the copy is made from a snapshot with `zfs send` / `zfs receive`, so it's consistent while you keep working.
- **From a UFS system** (installs made before ZFS), the copy is made file by file into the new datasets. This is how an existing UFS install moves to ZFS without reinstalling.
- The copy is its own machine: it gets new SSH host keys, a new host ID and machine ID, and no DHCP leases, display arrangement or pool cache from the original. Accounts, apps and settings come along.

## Memory

ZFS caches file data in memory (the ARC). NextBSD keeps **FreeBSD's defaults**: the cache can grow into memory that is otherwise free (up to RAM minus 1 GB) and gives it back when programs need it. That's why `top` can show little free memory on a ZFS system; it's normal. Whether NextBSD should change any ZFS defaults is an open question ([nextbsd#691](https://github.com/nextbsd/nextbsd/issues/691)); for now nothing is tuned.

NextBSD runs **without swap**: see [Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps).

## Directory services

With `/Local` as one dataset, a ZFS machine can be a directory server or client exactly as before: `dspromote`'s check that the accounts and home folders are on `/Local`'s file system passes, and `/Local` is exported over NFS as it is on UFS. See [Directory Services](Directory-Services).

## See also

- [Updates and Boot Environments](Updates-and-Boot-Environments)
- [Installing NextBSD](Installing-NextBSD)
- [Filesystem Layout](Filesystem-Layout)
- [Disks and Removable Media](Disks-and-Removable-Media)
- [Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps)
