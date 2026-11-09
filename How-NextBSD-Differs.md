NextBSD is derived from FreeBSD, and most of what you know still applies. The
differences are concentrated in the system plumbing — process one, service
management, logging, device events and network configuration — all of which come
from Darwin instead.

## Side by side

| Other BSDs | NextBSD |
|---|---|
| `init(8)` is PID 1 | **`launchd(8)`** is PID 1 |
| Services via `rc(8)` — `rc.conf` plus `rc.d/*` scripts | Services as **`.plist` files** under `/System/Library/LaunchDaemons/` |
| Per-user services: none, or a user `crontab` | A **per-user launchd** for each logged-in user, running that user's LaunchAgents; logins join it through `pam_launchd` |
| The base `syslogd(8)` | **Darwin's `syslogd`** (Apple System Logger) plus `notifyd` as a cross-process event bus |
| Device events via `devd`/`devmatch` (FreeBSD), `devpubd`/`drvctl` (NetBSD), `hotplugd` (OpenBSD) | **In-kernel IORegistry** at `/dev/ioregistry`, browsed with `ioreg` |
| Modules via `kldload` (FreeBSD) or `modload`/`modctl` (NetBSD); OpenBSD dropped them | **Kernel extensions** via `kextload`/`kextstat`; the `kld*` CLIs are retired, the syscalls remain |
| A base DHCP client — `dhclient`, `dhcpcd`, `dhcpleased` | **`ipconfigd`** — DHCPv4, DHCPv6, static addresses and IPv6 SLAAC for each network service, conflict detection, publishing to `SCDynamicStore` |
| `ifconfig_*` and `defaultrouter` in `rc.conf` | **Network services** in `preferences.plist`, edited with `scutil --net` or `scutil --prefs`, or `ipconfig set` for the running system |
| Link and address changes through the routing socket | **Darwin kernel events** on a `PF_SYSTEM` socket, plus `com.apple.system.config.network_change` on the notification bus |
| `mdnsd`, if installed | **Darwin's `mDNSResponder`** with the full client API |
| Removable media mounted by hand on `/mnt` or `/media`, or by an automounter you set up | **`diskarbitrationd`** mounts them on `/Volumes/<label>` as they appear, owned by the console user; `/etc/fstab` is policy for it. See [Disks and Removable Media](Disks-and-Removable-Media) |
| A swap partition listed in `/etc/fstab` | **Swap files** in `/private/var/vm`, added and removed by `swapd` as needed. See [Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps) |
| `dumpdev` in `rc.conf`, usually the swap partition | **`dumpon` to a preallocated file**, `/private/var/vm/kernelcore`; off by default |
| Nothing equivalent | **`configd`** and `SCDynamicStore` — the system-wide key/value store Darwin daemons expect, inspected with `scutil` |
| Nothing equivalent | **Mach IPC** in-kernel, with `libsystem_kernel`, `libdispatch`, `libxpc`, `liblaunch` and `libCoreFoundation` in userland |
| `uname -s` names the upstream BSD | `uname -s` is **`NextBSD`**, `uname -r` is **27.0.0**, and `nextbsd-version` reports the image's build stamp |
| `pkg` installs the upstream BSD's packages | `pkg` installs **NextBSD's own packages**, ABI `NextBSD:27:<arch>`: the core OS and optional base packages |

## Packages

NextBSD has its own version, **27.0.0** (`uname -r`, version number 2700000), and
its own package ABI, **`NextBSD:27:<arch>`**. `pkg` works, but NextBSD publishes
only base packages: the `NextBSD-*` core OS and the optional base packages you
install by name, such as `NextBSD-xlibre` and `NextBSD-toolchain`.

FreeBSD's packages are built for `FreeBSD:15:<arch>` and **aren't supported**. The
image doesn't configure FreeBSD's package repository. You can add it by hand, but
nothing guarantees that FreeBSD packages keep working, and in future they may only
run inside a jail or under `/compat/freebsd`. See
[Installing Packages](Installing-Packages).

## What has not changed

The kernel is derived from FreeBSD, so:

- **Standard tools are all present** — `ps`, `top`, `netstat`, `ifconfig`, `vi`, `sh`, `find`, `grep`.
- **UFS, GEOM, jails, the network stack** and the rest of the kernel behave as FreeBSD does.
- **Third-party source code** generally builds as it would on FreeBSD, with
  `NextBSD-toolchain` installed. The compiler still targets `*-freebsd15.1`, but
  `__FreeBSD_version` is 2700000, so code that checks it sees a newer FreeBSD.

The POSIX command suites — `file_cmds`, `shell_cmds`, `text_cmds`, `adv_cmds`,
`system_cmds` — deliberately come from **FreeBSD**, not Darwin. For generic POSIX
tools Apple's versions buy nothing, so NextBSD uses curated FreeBSD source
instead.

## What runs at boot

```
+----------------+      +----------------+      +------------------+
|   launchctl    |----->|    launchd     |<-----| .plist files in  |
| /bin/launchctl |      |  /sbin/launchd |      | /System/Library/ |
+----------------+      | (PID 1)        |      |   LaunchDaemons/ |
                        +----------------+      +------------------+
                                |
                                | starts + monitors
                                v
   +----------------+----------------+---------------+---------------+
   | syslogd + ASL  |   notifyd      | mDNSResponder |   configd     |
   | ASL log store  | event pub/sub  | Bonjour/DNS-SD| SCDynamicStore|
   +----------------+----------------+---------------+---------------+
   |diskarbitrationd|     swapd      |               |
   | disks, /Volumes|   swap files   |               |
   +----------------+----------------+               |
                                                     |
                                                     | publishes to
                                                     v
                                            +------------------+
                                            |  ipconfigd       |
                                            |  (DHCP + lease)  |
                                            +------------------+
```

These talk to each other over **Mach IPC**, implemented in-kernel and reached
from userland through `libsystem_kernel`. Daemons needing a property store use
`configd`'s `SCDynamicStore` via `libSystemConfiguration`.

## Heritage

This project is a **re-implementation** of the
[original NextBSD](https://github.com/NextBSD/NextBSD), not a fork of it. It
reuses some of the original's solutions — `libxpc` among them, carrying
enhancements from [ravynOS](https://ravynos.com) — but is built entirely
differently.

For the long technical account of what was ported and how, see
[PORTING.md](https://github.com/nextbsd/nextbsd/blob/main/PORTING.md) in
the main repository.

## See also

- **[Command Reference](Command-Reference)** — the commands that replace familiar ones
- **[Project Repositories](Project-Repositories)** — how it is all built
