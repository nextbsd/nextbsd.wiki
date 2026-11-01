NextBSD mounts disks the Darwin way. `diskarbitrationd(8)`, started by launchd,
notices a disk when it appears, works out what filesystem is on it and mounts it
under **`/Volumes`**, as a Mac does. There are no rules to write and no
`/mnt` or `/media` to manage. There is also **no `diskutil`**: you use the
standard tools (`mount`, `umount`, `gpart`, `newfs`) plus the files and commands
on this page.

## What mounts automatically

Plug in a disk carrying one of these and it mounts on `/Volumes/<label>`:

| Filesystem | Mounted |
|---|---|
| FAT (`msdosfs`) | read-write |
| UFS | read-write |
| ISO 9660 (`cd9660`) | read-only |
| UDF | read-only |

The mount point comes from the volume's label:

- a volume with no label mounts on `/Volumes/Untitled`;
- if the name is taken, the next is `/Volumes/<name> 1`, then `<name> 2`, and so on;
- a `/` in a label becomes `:`.

The daemon creates each mount point when it mounts the volume and removes it
afterwards.

**Left alone:** anything that was already mounted when `diskarbitrationd`
reached it: the root filesystem, `/etc/fstab` mounts made at boot, and the live
image's boot media. A volume that an `/etc/fstab` line names, and the disk it
sits on, are left alone too. Internal disks that carry a system volume are
never handed to a user.

### Default mount options

Removable and external disks are **untrusted**, and get:

| Option | Why |
|---|---|
| `nosuid` | set-uid programs on a stick do not run as their owner |
| `noatime` | fewer writes to flash |
| owner and mode (FAT only) | FAT stores no owners, so its files belong to the disk's owner (see [The console user](#the-console-user)), mode `755` |

Internal disks are trusted, so they get neither `nosuid` nor `noatime`. A UFS
stick keeps the owners stored on it.

**Dirty volumes are never repaired automatically.** A volume that was not
unmounted cleanly mounts read-only. To repair it, unmount it, run `fsck` on it
yourself, then unplug it and plug it back in.

### Not mountable yet

| Filesystem | Status |
|---|---|
| exFAT, NTFS | Recognised, but their FUSE mount programs don't ship, so the mount fails and the log says the helper is not installed. Planned: [nextbsd#600](https://github.com/nextbsd/nextbsd/issues/600). |
| HFS+ | Planned: [nextbsd#73](https://github.com/nextbsd/nextbsd/issues/73). |
| ZFS data pools | Planned: [nextbsd-userland#477](https://github.com/nextbsd/nextbsd-userland/issues/477). |

## Seeing what is mounted

```sh
mount                     # everything, with options
ls /Volumes               # what diskarbitrationd mounted
geom disk list            # the disks the kernel sees
```

## Unmounting and ejecting

As root, `umount` works as it always has:

```sh
umount /Volumes/TESTSTICK
```

Programs can also ask `diskarbitrationd` to unmount or eject through
`libDiskArbitration`, as on a Mac. Other programs then get a chance to approve or
refuse, and a refusal names the program that refused. That is also how the
console user unmounts without root.

**Eject** works on a whole disk. It unmounts every volume on the disk first; if
one will not unmount, the eject stops. It then ejects the media: a CD drive opens
its tray, and a USB or SCSI disk (`da`) is stopped. After ejecting a USB stick,
unplug it and plug it back in to use it again.

## `/etc/fstab` as policy

NextBSD ships no `/etc/fstab`. Create one when you want to change how
`diskarbitrationd` mounts a particular volume. Each line names a volume that the
daemon has already found. The file is not a list of things to mount at boot.

A volume is matched by:

| Match | Matches |
|---|---|
| `UUID=<uuid>` | the volume UUID or the GPT partition UUID |
| `LABEL=<name>` | the volume label, exactly (write a space as `\040`) |
| `DEVICE=<plist>` | an XML property-list dictionary, every key of which must equal the disk's description |

The other fields mean:

- **Mount point:** `none` means the usual `/Volumes/<name>`. Any other mount
  point must already exist; the daemon does not create it.
- **Type:** `auto` matches any filesystem. Anything else must equal the
  `mount(8)` type: `msdosfs`, `ufs`, `cd9660`, `udf`, `exfat` or `ntfs`.
- **Options:** `noauto` stops the automatic mount. `auto` turns it on, and also
  mounts the volume before anyone is logged in. Every other option goes to
  `mount(8)`, after the defaults, so a line can override them (for example
  `suid`).

The first matching line, in file order, wins. The examples from the man page:

```text
UUID=DF000C7E-AE0C-3B15-B730-DFD2EF15CB91 /export ufs     ro
UUID=FAB060E9-79F7-33FF-BE85-E1D3ABD3EDEA none    msdosfs rw,noauto
LABEL=The\040Volume\040Name\040Is\040This none    msdosfs ro
```

`diskarbitrationd` ignores lines that name a device path (`/dev/da0p1`),
`tmpfs`, NFS exports and swap. It re-reads the file, if it has changed, at the
next disk event, so there is nothing to restart.

## The console user

On a Mac, removable media belong to whoever is logged in at the console.
NextBSD does the same. The console user is the `State:/Users/ConsoleUser` key in
`configd`, and the console user:

- owns the removable and external disks, and the volumes on them;
- can mount, unmount and eject them without root, through `libDiskArbitration`;
- has their volumes unmounted and their disks ejected when they log out.

FAT volumes that mount while somebody is logged in show that user as the owner
of every file.

The graphical login program records the console user at login and clears it at
logout, once the desktop is installed with that support. Without a graphical
login (console or SSH only), nobody is recorded. An admin can record somebody by
hand with `/usr/libexec/consoleuser`:

```sh
sudo /usr/libexec/consoleuser set alice      # alice is now the console user
/usr/libexec/consoleuser show                # alice uid=1001 gid=1001 sessions=1, or none
sudo /usr/libexec/consoleuser clear          # nobody: the same as a logout
```

To read the key itself:

```sh
echo 'show State:/Users/ConsoleUser' | scutil
```

`set` and `clear` need root. See `consoleuser(8)`.

## `autodiskmount.plist`

`/Local/Library/Preferences/SystemConfiguration/autodiskmount.plist` holds the
daemon's preferences. NextBSD ships it with two keys:

| Key | Shipped | Effect |
|---|---|---|
| `AutomountDisksWithoutUserLogin` | `true` | Removable and external disks mount even when nobody is logged in, owned by root. |
| `DAMountTrustExternal` | `false` | External disks keep the untrusted options (`nosuid`, `noatime`). |

Changing them:

- **Delete `AutomountDisksWithoutUserLogin`** for Apple's default: removable and
  external disks wait until somebody logs in, then mount owned by that user. Do
  this only on a machine where a console user gets recorded.
- **Set it to `false`** for Apple's other mode: removable media wait for a login,
  and external disks mount straight away, trusted. (On its own,
  `AutomountDisksWithoutUserLogin` also trusts external disks; the shipped
  `DAMountTrustExternal` key is what stops that.)
- **Delete `DAMountTrustExternal`** to mount external disks as trusted.

The daemon also reads these keys from the same file:

| Key | Default | Effect |
|---|---|---|
| `DAMountNoAccessTimeUntrusted` | `true` | add `noatime` on untrusted disks |
| `DAMountNoExecuteUntrusted` | `false` | add `noexec` on untrusted disks |
| `DAAutoMountDisable` | `false` | `true` stops all automatic mounts |

The daemon re-reads the file when it changes, so there is nothing to restart.

## Encrypted and mirrored disks

The GEOM layers ship as kernel extensions (`GeomEli`, `GeomMirror`,
`GeomStripe`, `GeomConcat`, `GeomMultipath`). Each one loads by itself when a
disk carrying its metadata appears, so there is nothing to put in
`loader.conf`. A mirror assembles by itself; check it with `gmirror status`.

An encrypted disk still needs its key:

```sh
sudo geli attach da0p1        # asks for the passphrase; -k for a key file
```

The decrypted provider `/dev/da0p1.eli` then appears like any other disk.

## Troubleshooting

`diskarbitrationd` logs to `/var/log/diskarbitrationd.stderr`. Each line is
tagged:

| Tag | What it reports |
|---|---|
| `DA-PROBE` | what filesystem was found on a disk, its label and UUID, whether it is clean |
| `DA-MOUNT` | each mount: the type, mount point, options, trust and owner; or why it did not mount |
| `DA-FSTAB` | `/etc/fstab` read, its entries, and which line matched a volume |
| `DA-CONSOLE` | console-user changes, ownership handed over or back, unmounts and ejects at logout |
| `DA-REQUEST` | unmount and eject requests, and who was refused |
| `DA-PREFS` | `autodiskmount.plist` read |

```sh
tail -f /var/log/diskarbitrationd.stderr     # then plug the disk in
```

## Testing disk arbitration

You can try all of this from the command line today. With the graphical login,
logging in and out does steps 2 and 4 for you.

### Prepare a test stick

This erases the stick. Run it as root. Most sticks come formatted FAT32 and work
as they are, so you may not need it.

1. Find the stick, usually `da0`, and make sure it isn't the system disk:

   ```sh
   geom disk list
   mount | grep ' on / '
   ```

2. If it mounted, unmount it: `umount /Volumes/<name>`.
3. Format it FAT32, labelled `TESTSTICK`:

   ```sh
   gpart destroy -F da0
   gpart create -s mbr da0
   gpart add -t fat32lba da0
   newfs_msdos -F 32 -L TESTSTICK /dev/da0s1
   ```

4. Unplug it and plug it back in. It mounts at `/Volumes/TESTSTICK`.

FAT is the best format to test with. UFS works too (`gpart create -s gpt da0`,
`gpart add -t freebsd-ufs da0`, `newfs -U -L TESTSTICK /dev/da0p1`), but UFS
stores owners on the disk, so the top folder of a new UFS stick belongs to root
until you `chmod` it. For other formats, see [Not mountable yet](#not-mountable-yet).

### Test steps

In a second terminal, keep the log open: `tail -f /var/log/diskarbitrationd.stderr`.

1. **Nobody logged in.** `/usr/libexec/consoleuser show` prints `none`. Plug the
   stick in. It mounts, owned by root, because of
   `AutomountDisksWithoutUserLogin`:

   ```sh
   mount | grep TESTSTICK          # msdosfs, nosuid, noatime
   ls -ld /Volumes/TESTSTICK       # root wheel, drwxr-xr-x
   ```

   The log shows a `DA-PROBE` line for the stick, then `DA-MOUNT` lines with
   `trusted=0 owner=0:0` and the mount point.

2. **Log a user in.** As root:

   ```sh
   /usr/libexec/consoleuser set alice
   /usr/libexec/consoleuser show
   echo 'show State:/Users/ConsoleUser' | scutil
   ```

   The disk and the volume now belong to `alice`. That shows in the log, not
   in `ls`: `DA-CONSOLE` lines say the disk is "now owned by the console user"
   and the volume, "mounted while nobody was logged in", is too. The files
   still show root, because a FAT volume's owner is fixed when it is mounted.

3. **Unmount and eject as the user, without root.** Plain `umount` fails for
   `alice`, because root made the mount. A program that uses
   `libDiskArbitration` can do it. The image's test client `datest` is one
   (it is a test tool, not a supported command). As `alice`:

   ```sh
   /usr/tests/freebsd-launchd-mach/datest --unmount /Volumes/TESTSTICK
   /usr/tests/freebsd-launchd-mach/datest --eject da0
   ```

   Each exits 0 on success. As another non-root user they are refused, and the
   log shows a `DA-REQUEST` line saying that uid "is not the owner". Unplug the
   stick and plug it back in. With `alice` logged in it now mounts owned by `alice`:
   `ls -ld /Volumes/TESTSTICK` shows `alice`.

4. **Log the user out.** As root:

   ```sh
   /usr/libexec/consoleuser clear
   ```

   The log shows `DA-CONSOLE: logout of uid …: unmounting` for the volume and
   then `ejecting` for the disk. `/Volumes/TESTSTICK` is gone. Unplug the stick
   and plug it back in: with nobody logged in, it mounts owned by root again, as
   in step 1.

5. **Optional: a network account.** If the machine is a directory client, repeat
   steps 2 to 4 with an account whose home is in `/Network/Users`. The results
   are the same.

## See also

- **[Filesystem Layout](Filesystem-Layout)**: where `/Volumes` and the preferences live
- **[Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps)**: the other storage `diskarbitrationd` doesn't manage
- **[Hardware Support](Hardware-Support)**: how kernel extensions load
- `diskarbitrationd(8)`, `consoleuser(8)`, `fstab(5)`, `geli(8)`, `gmirror(8)`
