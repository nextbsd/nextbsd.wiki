NextBSD's userland is mostly Darwin-derived, so a number of familiar BSD tools
are replaced by their Apple equivalents. Everything below ships on the image, and
each entry names its manual page where one is installed — `man launchctl`,
`man 8 ioreg`, and so on.

Standard FreeBSD tools you already know — `ps`, `top`, `netstat`, `ifconfig`,
`vi`, `pkg` — are all still present. This page covers what is *different*.

---

## Services

### `launchctl(1)` — control launchd jobs

launchd is PID 1. It starts, monitors and restarts every system service. Each
logged-in user also gets a per-user launchd, `com.apple.launchd.peruser.<uid>`,
which runs that user's LaunchAgents. NextBSD's launchd and launchctl are Apple's
launchd-842, the version in OS X 10.9.

```sh
sudo launchctl list                   # the system launchd (PID 1): daemons, per-user launchds
launchctl list                        # your own per-user launchd: your agents and sessions
launchctl list com.apple.syslogd      # the plist for one job
launchctl load -w /System/Library/LaunchDaemons/com.apple.notifyd.plist
launchctl unload -w /System/Library/LaunchDaemons/com.apple.notifyd.plist
launchctl managername                 # your session type: Background for a normal login
```

`-w` makes the change persist across reboots by marking the job (dis)abled rather
than only acting on the running system.

`launchctl` run as root always talks to PID 1, which is why `sudo launchctl list`
and `launchctl list` differ. Both include `0x….anonymous.<name>` entries:
processes launchd did not start but which have talked to it, such as login
shells and `sshd` sessions. `launchctl print`, `kickstart`, `bootout` and the
other OS X 10.10 subcommands do not exist here.

See **[Service Management with launchd](Service-Management-with-launchd)** for
sample output of both listings, per-user sessions and LaunchAgents, the other
subcommands, and writing your own job plists. Related pages: `launchd(8)`,
`launchd.plist(5)`, `pam_launchd(8)`.

---

## Hardware and kernel extensions

### `ioreg(8)` — browse the IORegistry

The IOKit registry is in-kernel and exposed at `/dev/ioregistry`. `ioreg` walks
it. This is what replaces poking at `devinfo` or `devd` state.

```sh
ioreg -l              # the whole registry tree with properties
ioreg -c PCIDevice    # filter by class
ioreg -n hostb0       # find one node by name
```

### `kextstat(8)`, `kextload(8)`, `kextunload(8)` — kernel extensions

```sh
kextstat                       # what's loaded
kextload /System/Library/Extensions/Foo.kext
kextunload /System/Library/Extensions/Foo.kext
```

> **`kldload` and friends are gone on purpose.** The build removes the
> `kldload`, `kldunload`, `kldstat` and `kldconfig` command-line tools to match
> Darwin's shape. The `kld*(2)` *syscalls* remain, so anything linking against
> them still works — only the CLI front-ends were retired. If a tutorial tells
> you to run `kldstat`, run `kextstat` instead.
>
> A program that calls `kldload("foo.ko")` for a module that is compiled into
> the kernel, or already loaded from a kext, gets `EEXIST`, as it would on
> FreeBSD once the module is loaded. Programs that treat `EEXIST` as success
> work unchanged.

`kextd(8)` is the daemon behind these, started by launchd at boot.

---

## Logging

### `syslog(1)` — query the ASL store

NextBSD runs Darwin's `syslogd` (the Apple System Logger), not FreeBSD's. Logs
are structured records, and `syslog` is how you query them.

```sh
syslog -F bsd                   # tail the log in familiar BSD text format
syslog -k Sender ipconfigd      # only records from one sender
syslog -k Level le err          # only errors and worse
```

`syslogd(8)` is the daemon; `asl.conf(5)` and `syslog.conf(5)` configure it, and
`aslmanager(8)` handles rotation and expiry. `newsyslog(8)` is also present.

### `notifyutil(1)` — the notification bus

`notifyd` is a lightweight named-event bus that Darwin-source daemons use to
signal each other. `notifyutil` lets you watch and post events by hand, which is
useful when debugging why a daemon is not reacting to something.

```sh
notifyutil -w com.apple.system.config.network_change   # watch a key
notifyutil -p com.example.my.event                     # post one
```

See `notify(3)` for the C API and `notifyd(8)` for the daemon.

---

## Networking

### `ipconfig` — Darwin's IP configuration client

This is **not** FreeBSD's `ifconfig`. It is a different tool with different
arguments, and both are on the system. `ipconfig` asks `ipconfigd` what it has
configured, and tells it to change.

```sh
ipconfig getifaddr em0                     # IP address of one interface
ipconfig getoption em0 router              # one DHCP option: router, domain_name_server, lease_time, ...
ipconfig getoption "" domain_name_server   # "" means the primary interface
ipconfig getpacket em0                     # the DHCP reply the lease came from
ipconfig getv6packet em0                   # the last DHCPv6 reply
ipconfig getdhcpduid                       # this machine's DHCPv6 client identifier
ipconfig getsummary em0                    # everything about em0: method, addresses, DHCP state, link
ipconfig ifcount                           # number of interfaces with an IPv4 address
ipconfig waitall                           # block until every service has finished configuring
sudo ipconfig set em0 MANUAL 192.168.1.50 255.255.255.0   # static address, until reboot
sudo ipconfig set em0 DHCP                 # back to DHCP
sudo ipconfig set em0 NONE                 # stop IPv4 and leave it off
sudo ipconfig set em0 LINKLOCAL            # also BOOTP, INFORM <ip>, FAILOVER <ip>
sudo ipconfig set em0 NONE-V6              # also AUTOMATIC-V6, MANUAL-V6 <ip> <prefix>, NONE-V4
```

`ipconfigd` is the daemon. It runs DHCPv4, DHCPv6, the other IPv4 methods and
IPv6 SLAAC and static addresses for each network service, handles address
conflicts and lease renewal, and publishes the results into `configd`'s
`SCDynamicStore`, where other daemons read them.

`ipconfig set` only lasts until a reboot or a restart of `ipconfigd`. To make a
setting permanent, with a router and DNS servers, see
**[Network Configuration](Network-Configuration)**. The manual page is
`ipconfig(8)`.

### `scutil(8)` — system configuration

Apple's `scutil`, which reads and writes `configd`'s dynamic store and the
system preferences.

```sh
sudo scutil --set ComputerName nextbsd     # name the machine; takes effect at once
scutil --get HostName                      # also ComputerName, LocalHostName
scutil -w State:/Network/Global/IPv4 -t 30 # wait up to 30 s for a primary interface
echo 'show State:/Network/Global/IPv4' | scutil   # read one dynamic-store key
scutil                                     # interactive: list, show, n.add, n.watch, help
sudo scutil --net                          # interactive editor for network services
sudo scutil --prefs                        # interactive editor for preferences.plist
scutil --dns [hostname]                    # resolver configuration, or the resolver for one name
scutil --nwi [interface]                   # interfaces with connectivity, best first
scutil --proxy                             # proxy configuration
scutil -r www.example.com                  # reachability; add -W to keep watching
sudo scutil --renew em0                    # renew DHCP and solicit a router now
```

In `scutil --net` and `scutil --prefs`, `commit` saves and `apply` makes the
running system use what was saved. `scutil --set` does both. For static
addresses and services, see **[Network Configuration](Network-Configuration)**.

### `caffeinate(8)` and `pmset(1)` — power management

Darwin's flags, unchanged. `powerd` enforces the assertions and runs sleep,
batteries and schedules.

```sh
caffeinate -i make -j8         # no idle sleep while the build runs
pmset -g batt                  # battery state
pmset -g assertions            # who is keeping the machine awake
sudo pmset sleepnow            # sleep now
```

See **[Power Management](Power-Management)** for settings, schedules and the
power button.

### `dns-sd(1)` — Bonjour / DNS-SD

NextBSD ships Apple's `mDNSResponder` with its full client API.

```sh
dns-sd -B _ssh._tcp           # browse for SSH services on the network
dns-sd -R "My Box" _http._tcp . 8080   # register a service
```

To advertise a service permanently, without keeping `dns-sd -R` running, see
**[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)**.

Related: `mDNSResponder(8)`, `dnsextd(8)`, `nss_mdns.conf(5)`.

### `wlan(8)` — wireless

`wland(8)` owns 802.11 and is started by launchd; `wlan` is how you talk to it.

```sh
wlan list                            # interfaces wland manages
wlan scan                            # SSID, BSSID, signal, channel, security
wlan connect Home hunter2hunter2     # join, and remember the network
wlan connect Corp --eap peap --user alice --server-name radius.corp.example   # WPA-Enterprise
wlan status                          # current association
wlan disconnect                      # leave, and stop autojoining
```

Every command takes an optional trailing interface; omit it and `wlan` uses the
first interface `wland` owns. Omit the passphrase for an open network.

If `wlan status` reports `associated` rather than `connected`, you have no IP
**on purpose** — the port is not keyed yet and `ipconfigd` deliberately holds
DHCP until the 4-way handshake finishes. See
**[Wireless Networking](Wireless-Networking)** for that distinction and for
troubleshooting.

### `bluetooth(8)` — Bluetooth

`bluetoothd(8)` owns Bluetooth and is started by launchd; `bluetooth` is how you
talk to it.

```sh
bluetooth scan                       # nearby devices, Classic and LE
bluetooth pair "desk keyboard"       # pair by name or address, and remember it
bluetooth list                       # paired devices
bluetooth status                     # controllers and connected devices
bluetooth audio headphones hfp       # open a headset's microphone for a call
bluetooth power off                  # and remember it
```

Paired devices reconnect on their own, before login. See
**[Bluetooth](Bluetooth)** for pairing prompts, headphones and troubleshooting.

---

## System identity

### `uname(1)` and `nextbsd-version` — versions and build stamps

```sh
uname -r              # kernel release: 27.0.0 (same as sysctl kern.osrelease)
uname -v              # kernel build (same as sysctl kern.version)
uname -K              # version number: 2700000 (same as sysctl kern.osreldate)
uname -U              # version number userland was built for: 2700000
pkg config ABI        # package ABI: NextBSD:27:amd64 or NextBSD:27:aarch64
nextbsd-version       # image build stamp, e.g. NextBSD 20260820-185023
```

The kernel release, **27.0.0**, is the NextBSD version. `uname -v` prints
`NextBSD Kernel Version 27.0.0: <date>; root:nextbsd-kernel-<commit>~<attempt>/RELEASE_<ARCH>`,
which names the exact kernel build. The version number, **2700000**, is what C
code sees as `__FreeBSD_version`.

`nextbsd-version` prints the image's UTC build stamp. It's the same timestamp as
the image name and `/etc/os-release`, so those three always agree. It takes no
options, and it doesn't change when `pkg upgrade` installs a newer kernel or
userland: use `uname -v` and `pkg info` for those.

### `sw_vers(1)` — the OS version

Darwin's `sw_vers`, reading `/System/Library/CoreServices/SystemVersion.plist`.

```sh
sw_vers                   # ProductName, ProductVersion and BuildVersion
sw_vers -productVersion   # 27.0.0, the same as uname -r
sw_vers -buildVersion     # the build number of the installed NextBSD-everything package
```

### `hostname(1)` — the machine's name

```sh
hostname                        # the current name
sysctl kern.hostname            # same value, from the kernel
```

`hostname` reports the name, but a name set with it is lost at the next boot,
when `hostnamed` chooses again from system preferences, DHCP, reverse DNS and
Bonjour, in that order. To set a name that lasts, use `scutil`:

```sh
sudo scutil --set ComputerName nextbsd
```

See **[Setting the Hostname](Setting-the-Hostname)** for `HostName` and
`LocalHostName`, and for how the name is chosen.

---

## Installation and disks

### `nextbsd-installer`

A keyboard-driven text-mode installer. Run it as root from a booted image to lay
NextBSD onto a disk — see **[Installing NextBSD](Installing-NextBSD)**.

### `diskarbitrationd(8)`

Darwin's disk-arbitration daemon, started by launchd. It hears about disks from
the in-kernel IOKit registry, probes them, and mounts FAT, UFS, ISO 9660 and UDF
volumes on `/Volumes/<label>`. `/etc/fstab` changes how a volume mounts, and the
console user owns removable media. Programs talk to it through
`libDiskArbitration`. It logs to `/var/log/diskarbitrationd.stderr`.

There is **no `diskutil`**: use `mount`, `umount`, `gpart` and `newfs`. See
**[Disks and Removable Media](Disks-and-Removable-Media)**.

### `consoleuser(8)` — record the console user

Writes the `State:/Users/ConsoleUser` key in `configd`, which
`diskarbitrationd` uses to decide who owns removable media. The graphical login
program runs it at login and logout; on a console or SSH-only machine an admin
can run it by hand.

```sh
sudo /usr/libexec/consoleuser set alice   # alice is the console user
/usr/libexec/consoleuser show             # alice uid=1001 gid=1001 sessions=1, or none
sudo /usr/libexec/consoleuser clear       # nobody: unmounts and ejects alice's media
```

### `cpdup(1)`

A fast filesystem cloner. The installer uses it internally to copy the running
system onto the target disk, and it is available for general use.

---

## Memory

### `swapd(8)` — swap files

NextBSD's form of Darwin's `dynamic_pager`, run by launchd as
`org.nextbsd.swapd`. It adds swap files in `/private/var/vm` when free swap runs
low and removes them when it is no longer needed. It logs to
`/var/log/swapd.stderr`. See
**[Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps)**.

```sh
swapinfo -h           # the swap files in use
```

### `vm_stat` — memory statistics

Darwin's `vm_stat`, reading FreeBSD's VM counters. The output has Darwin's
format and row names, so scripts that parse it keep working. The
`speculative`, `throttled` and `purgeable` rows always read 0, because FreeBSD
has no such queues. There is no man page.

```sh
vm_stat               # once
vm_stat -c 5 1        # five times, one second apart
```

---

## Development tools

### `mig(1)` and `migcom(1)`

Darwin's Mach Interface Generator — it turns `.defs` interface descriptions into
client and server RPC stubs. You need these only if you are writing something
that speaks Mach IPC directly.

---

## Manual pages by section

| Section | Pages |
|---|---|
| **1** — commands | `launchctl`, `syslog`, `notifyutil`, `dns-sd`, `sw_vers`, `cpdup`, `mig`, `migcom`, `pmset` |
| **3** — library | `notify`, `asl`, `syslog`, the `dispatch_*` family |
| **5** — file formats | `launchd.plist`, `asl.conf`, `syslog.conf`, `newsyslog.conf`, `nss_mdns.conf`, `fstab` |
| **8** — daemons and admin | `launchd`, `pam_launchd`, `configd`, `scutil`, `syslogd`, `notifyd`, `mDNSResponder`, `dnsextd`, `ioreg`, `kextd`, `kextload`, `kextunload`, `kextstat`, `diskarbitrationd`, `consoleuser`, `swapd`, `aslmanager`, `newsyslog`, `wlan`, `wland`, `bluetooth`, `bluetoothd`, `powerd`, `caffeinate`, `shutdown`, `reboot`, `libnss_mdns`, `ipconfig` |

`man -k <topic>` searches all of them.
