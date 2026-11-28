> **NextBSD currently runs without swap.** `swapd` is no longer started at boot,
> and installs are on [ZFS](ZFS), where `swapd`'s swap files can't be used. When
> memory runs out, the kernel stops the largest process. For big builds, limit
> the number of parallel jobs to what fits in RAM. The rest of this page
> describes `swapd`, which can still be run by hand on a UFS volume.

NextBSD's swap design uses **files**, as macOS does, not a swap partition.
`swapd` adds swap files when the system runs short and removes them when it no
longer needs them. Crash dumps go to a preallocated file in the same directory.

## How swap works

Swap files live in **`/private/var/vm`** and are called `swapfile0`,
`swapfile1`, and so on. `swapd(8)` manages them. It is NextBSD's version of
Darwin's `dynamic_pager`, runs as the launchd job `org.nextbsd.swapd`, and is on
by default.

- **At boot**, `swapd` turns `swapfile0` on if it exists and deletes the other
  `swapfile<N>`. If there is no swap at all, it creates `swapfile0` straight
  away.
- **It grows** when free swap falls below `vm.nswap_lowat`. The kernel tells it
  directly; it doesn't poll. It turns on the next file. After every new file it
  preallocates a spare, so the next one only needs turning on.
- **It shrinks** when free swap has stayed above `vm.nswap_hiwat` for five
  minutes, and would still be above it without the newest file. It checks every
  minute while more than one file is in use. It removes the newest file only.
  **The oldest file in use is never removed.**

File sizes go **256 MiB, 256 MiB, 512 MiB, then 1 GiB** for each file after
that. Limits:

- no file is larger than physical memory;
- a file is not created if it would take more than **one eighth of the free
  space** on the volume. On a small disk this can mean no swap at all, and
  `swapd` logs why;
- total swap stops at half of `vm.swap_maxpages` (all of it if
  `kern.maxswzone` has been raised).

Files are always preallocated, never sparse. If `/etc/fstab` lists swap, `swapd`
also runs `swapon -a` once at start, since there is no `rc` to do it.

## Seeing it

```sh
swapinfo -h                          # each swap file, its size and use
swapctl -l                           # the same, another format
vm_stat                              # memory and paging counters, Darwin format
sysctl vm.nswap_lowat vm.nswap_hiwat # the grow and shrink thresholds, in pages
```

`swapd` logs to `/var/log/swapd.stderr`. The lines to look for:

| Line | Meaning |
|---|---|
| `SWAPD-START` | `swapd` started, and how many files were already in use |
| `SWAPD-GROW` | a file was turned on, with its size |
| `SWAPD-SPARE` | a spare file was preallocated |
| `SWAPD-SHRINK` | a file was turned off and removed |

Anything else in that log is a reason something didn't happen: not enough free
space, a filesystem that isn't UFS, and so on.

## Tuning

By default the thresholds follow the amount of swap configured: about **10%
free** to grow and **25% free** to shrink (never below 128 and 512 pages), and
they are recalculated each time a file is added or removed.

To fix them instead, set both in **pages** in `/etc/sysctl.conf`. `sysctl
hw.pagesize` gives the page size. With 4 KiB pages, for 256 MiB and 1 GiB:

```sh
vm.nswap_lowat=65536
vm.nswap_hiwat=262144
```

`vm.nswap_lowat` must not be greater than `vm.nswap_hiwat`. Once set, they no
longer follow the amount of swap.

`swapd` takes the `dynamic_pager` options:

| Option | Meaning |
|---|---|
| `-F filename` | base name of the swap files; default `/private/var/vm/swapfile` |
| `-S bytes` | every file this fixed size, instead of the growing sizes |
| `-H bytes` | grow when less than this much swap is free (sets `vm.nswap_lowat`) |
| `-L bytes` | consider shrinking when more than this much is free (sets `vm.nswap_hiwat`) |
| `-P priority` | accepted and ignored |

`-H` and `-L` only set the two sysctls, so `/etc/sysctl.conf` does the same job
and survives upgrades. For `-S`, add it to `ProgramArguments` in
`/System/Library/LaunchDaemons/org.nextbsd.swapd.plist` and reload the job.
Package upgrades replace that file, so you'll need to do it again after one.

```sh
sudo launchctl unload /System/Library/LaunchDaemons/org.nextbsd.swapd.plist
sudo launchctl load   /System/Library/LaunchDaemons/org.nextbsd.swapd.plist
```

The files in use stay on while `swapd` is stopped, and the new `swapd` picks
them up again.

## Swap by hand

`swapon` accepts a regular file on UFS. The file must be fully allocated: a
file with holes, such as one made with `truncate`, fails with `EINVAL`. Write
zeros instead, and don't use a `swapfile<N>` name, which belongs to `swapd`:

```sh
sudo dd if=/dev/zero of=/private/var/vm/extraswap bs=1m count=2048
sudo chmod 600 /private/var/vm/extraswap
sudo swapon /private/var/vm/extraswap
sudo swapoff /private/var/vm/extraswap
```

While a file is in use as swap the kernel writes its blocks directly, so the
file is locked: writing to it, truncating, deleting or renaming it fails with
`ETXTBSY`. Reading it, `stat`, `chmod` and `chown` still work. The filesystem
it is on can't be unmounted, or made read-only, until it is turned off.

To turn the file on at every boot, list it in `/etc/fstab` as swap:

```text
/private/var/vm/extraswap none swap sw 0 0
```

`swapd` runs `swapon -a` for it at start.

## Encrypted swap

Off by default. When it is on, every page written to swap is encrypted with
**AES-256-XTS** under a key made at random when swap is first turned on. The
key is kept only in kernel memory and is discarded when the last swap file is
turned off, so nothing written to swap can be read after a reboot.

To turn it on, add this line to `/boot/loader.conf` (or `/etc/sysctl.conf`) and
reboot:

```sh
vm.swap_encrypt=1
```

The setting takes effect from the next time swap is turned on with no swap
already in use, which in practice means the next boot. To check what the
current swap is doing:

```sh
sysctl vm.swap_encrypted     # 1: the swap in use now is encrypted
```

Crash dumps are **not** encrypted by this.

## Crash dumps

To collect crash dumps from other computers over the network, see [Server](Server#crash-dumps-over-the-network).

Crash dumps aren't saved by default. To save them, give the kernel a
preallocated file on UFS to write a dump to, and run `savecore` after the
reboot to copy the dump out.

### Once

1. Preallocate the file. Make it large enough to hold a dump; `count` is in
   MiB:

   ```sh
   sudo dd if=/dev/zero of=/private/var/vm/kernelcore bs=1m count=<N>
   ```

2. Tell the kernel to dump there:

   ```sh
   sudo dumpon /private/var/vm/kernelcore
   dumpon -l                                     # shows /private/var/vm/kernelcore
   ```

   While a dump file is configured, it is locked like a swap file. To stop
   using it, run `sudo dumpon -r /private/var/vm/kernelcore`, or
   `sudo dumpon off` to remove every dump device.

3. After a panic and reboot, copy the dump out **before** running `dumpon`
   again:

   ```sh
   sudo mkdir -p /private/var/crash
   sudo savecore /private/var/crash /private/var/vm/kernelcore
   ```

`dumpon` lasts only until the next reboot.

### At every boot

To set it up at every boot, add a job that runs `savecore` first, then `dumpon`.
After creating `/private/var/vm/kernelcore` as above, save this as
`/Local/Library/LaunchDaemons/local.crashdump.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>local.crashdump</string>

    <key>ProgramArguments</key>
    <array>
        <string>/bin/sh</string>
        <string>-c</string>
        <string>mkdir -p /private/var/crash; savecore /private/var/crash /private/var/vm/kernelcore; dumpon /private/var/vm/kernelcore</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/var/log/crashdump.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/crashdump.log</string>
</dict>
</plist>
```

Then load it. It also runs once now:

```sh
sudo launchctl load -w /Local/Library/LaunchDaemons/local.crashdump.plist
dumpon -l
```

## Limits

- **UFS only.** Swap files and dump files need UFS. If `/private/var/vm` is on
  ZFS, `swapd` logs that and exits, and `swapon` and `dumpon` refuse the file.
  ZFS swap and dumps are planned:
  [nextbsd-kernel#389](https://github.com/nextbsd/nextbsd-kernel/issues/389),
  [#390](https://github.com/nextbsd/nextbsd-kernel/issues/390),
  [#222](https://github.com/nextbsd/nextbsd-kernel/issues/222) and
  [#220](https://github.com/nextbsd/nextbsd-kernel/issues/220).
- **No memory compression.** `vm_stat` prints Darwin's rows from before the
  compressor. The `speculative`, `throttled` and `purgeable` rows always read
  0, because the VM system has no such queues. Compression is a parked idea:
  [nextbsd-kernel#227](https://github.com/nextbsd/nextbsd-kernel/issues/227).
- **Wired memory:** how much compiling more drivers into the kernel adds is
  being measured in [nextbsd#393](https://github.com/nextbsd/nextbsd/issues/393).

## See also

- **[Disks and Removable Media](Disks-and-Removable-Media)**: mounting everything else
- **[Service Management with launchd](Service-Management-with-launchd)**: job plists and `launchctl`
- **[Filesystem Layout](Filesystem-Layout)**: `/private/var/vm` and the other paths
- `swapd(8)`, `swapon(8)`, `swapinfo(8)`, `dumpon(8)`, `savecore(8)`
