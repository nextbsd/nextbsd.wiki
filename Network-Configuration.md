NextBSD configures its network interfaces the way macOS does. There is no
`ifconfig_em0=` line in `rc.conf`, because there is no `rc.conf`. Three daemons
started by launchd do the work instead:

- **`PreferencesMonitor`** (`org.nextbsd.PreferencesMonitor`) reads the saved
  network configuration, publishes it to the running system, and creates a
  default service for each new interface.
- **`ipconfigd`** (`com.apple.IPConfiguration`) configures each interface from
  its network service. It runs DHCPv4, DHCPv6, the other IPv4 methods, and IPv6
  autoconfiguration and static addresses.
- **`configd`** holds the results in `SCDynamicStore`, the system-wide store of
  network state. Every other daemon reads from it, including `hostnamed`,
  `mDNSResponder` and `wland`.

You do not need to configure anything on a typical network. A fresh system has a
default network service for every wired and Wi-Fi interface, and each one uses
DHCP and IPv6 autoconfiguration. This page is for checking what happened, and
for the cases where that default is not what you want.

## What happens with no configuration

| | Behaviour |
|---|---|
| **Network services** | The first boot creates a set named **Automatic** with a default service for each wired and Wi-Fi interface. See [Network services](#network-services). |
| **IPv4** | DHCP on every service that has a link, all at once. Each interface keeps its own lease and renews it. If no server answers, the interface gets a link-local address and DHCP keeps trying. |
| **IPv6** | SLAAC (stateless autoconfiguration) from Router Advertisements, plus DHCPv6 when the network asks for it. See [IPv6](#ipv6). |
| **Default route** | When several services are up, one is elected **primary**. Its router becomes the default route. See [Choosing the primary service](#choosing-the-primary-service). |
| **DNS** | `/etc/resolv.conf` is rewritten from the primary service's DNS configuration. Do not edit it by hand. See [DNS](#dns). |
| **Link down / cable pulled** | The address, route and published state are removed. They come back when the link returns. |
| **USB or hot-plugged NIC** | Gets a default service the first time it appears, and is configured at once. When it is removed, its state is cleaned up. |
| **Wi-Fi** | DHCP waits until `wland` reports the port is authenticated. See [Wireless Networking](Wireless-Networking). |

## Checking what you got

```sh
ipconfig getifaddr em0                     # 10.0.2.15
ipconfig getoption em0 router              # 10.0.2.2
ipconfig getoption em0 domain_name_server  # 10.0.2.3
ipconfig getoption "" router               # "" means the primary interface
ipconfig getsummary em0                    # the full state of em0's service
ipconfig getpacket em0                     # the DHCP reply the lease came from
ipconfig getv6packet em0                   # the last DHCPv6 reply
ipconfig getdhcpduid                       # this machine's DHCPv6 client identifier
```

`getsummary` prints the service in Apple's format:

```
<dictionary> {
  IPv4 : <array> {
    0 : <dictionary> {
      Addresses : <array> {
        0 : 10.0.2.15
      }
      ConfigMethod : DHCP
      DHCP : <dictionary> {
        State : BOUND
      }
      IsPublished : TRUE
      Router : 10.0.2.2
      SubnetMasks : <array> {
        0 : 255.255.255.0
      }
    }
  }
  InterfaceType : Ethernet
  LinkStatusActive : TRUE
}
```

To see what `ipconfigd` published for other daemons, ask `configd` directly with
`scutil`:

```sh
echo 'show State:/Network/Global/IPv4' | scutil      # primary interface and router
echo 'show State:/Network/Interface/em0/IPv4' | scutil
echo 'show State:/Network/Interface/em0/IPv6' | scutil
echo 'list State:/Network/.*' | scutil               # every network key
scutil --nwi                     # interfaces with connectivity, best first
scutil --dns                     # the resolver configuration
scutil --dns www.example.com     # only the resolver that would answer this name
scutil --proxy                   # the proxy configuration
scutil -r www.example.com        # is this name or address reachable?
scutil -W -r www.example.com     # the same, and print again each time it changes
```

`scutil -r` prints `Reachable`, `Connection Required`, `Local Address` and
`Directly Reachable Address`, or `Not Reachable` when none of them apply.

To ask for a DHCP renewal now:

```sh
sudo scutil --renew em0
```

A bound DHCP lease is renewed at once, and a Router Solicitation is sent if the
interface has IPv6. A Manual service keeps its IPv4 configuration.

`netstat -rn`, `ifconfig` and `sockstat` still work and report the same state
from the kernel's side.

`getoption` reads the DHCP reply the client accepted, so it can report any
option the server sent, using the names `getpacket` prints, such as
`domain_name`, or a numeric DHCP option code. A Manual service has no DHCP
packet, so `getoption` reports not found for it.

## Network services

A **network service** describes one interface, and the **current set** lists the
services in use. `ipconfigd` configures only an interface that a service in the
current set names. An interface that no service names is left alone, and down if
it was down.

**The default set.** On the first boot, `PreferencesMonitor` creates a set named
**Automatic**, makes it the current set, and adds a default service for each
wired and Wi-Fi interface: `Ethernet`, `Ethernet 2` and so on, or `Wi-Fi`. A
default service uses DHCP for IPv4 and `Automatic` for IPv6, and also has empty
`DNS`, `Proxies` and `SMB` settings.

**New interfaces.** An interface the machine has not seen before gets a default
service as soon as it appears, with no prompt. This covers wired and Wi-Fi
interfaces only. Bond, Bridge and VLAN interfaces are configured by hand.

**Deleted services stay deleted.**
`/Local/Library/Preferences/SystemConfiguration/NetworkInterfaces.plist` records
every interface the machine has seen, by name and MAC address. A known interface
is never given a service again, so a service you delete stays deleted across
reboots. A different NIC that takes a known name counts as new.

**Disabling a service.** A disabled service is treated as if it were not there.
Use `disable service` in `scutil --net`, below. If more than one service names
an interface, the first in `ServiceOrder` is the one used.

Each service publishes its state under `State:/Network/Service/<serviceID>/…`,
where `<serviceID>` is the ID from the preferences file. A service made with
`ipconfig set` uses `<METHOD>-<if>` instead, such as `DHCP-em0` or
`MANUAL-V6-em0`.

### Choosing the primary service

When more than one service is up, `ipconfigd` elects a primary. Its router
becomes the default route and its DNS configuration goes into
`/etc/resolv.conf`. The election compares:

1. **`PrimaryRank`**: `First`, then unset, then `Last`. A service ranked
   `Never` is never primary.
2. **`ServiceOrder`**, the set's list of service IDs, earliest first.
3. Wired over Wi-Fi, for services `ServiceOrder` does not list.

A link-local address stands aside: it is primary only when nothing else is
bound, so a failed DHCP on one interface does not take the primary away from a
healthy one. Changing the order or a rank re-elects without restarting any
service.

On a first boot, `ServiceOrder` has wired before Wi-Fi. An interface added
later goes at the end of the list, so a wired NIC added afterwards ranks below
Wi-Fi until you move it. In `scutil --net`, `set service order <n>` moves the
selected service and `set service rank Never` keeps it from being primary.
`First` and `Last` are stored with the service. For example, with
`scutil --prefs`:

```sh
sudo scutil --prefs <<'EOF'
get /NetworkServices/ETH0
d.add PrimaryRank First
set /NetworkServices/ETH0
commit
apply
quit
EOF
```

## Static IPv4

There are three ways to set a static address:

| Method | Lasts | Router and DNS | Takes effect |
|---|---|---|---|
| `ipconfig set` | Until `ipconfigd` restarts | No | Immediately |
| `scutil --net` | Permanently | Yes | After `apply` |
| `scutil --prefs` | Permanently | Yes | After `apply` |
| Edit `preferences.plist` by hand | Permanently | Yes | After a reboot or a `PreferencesMonitor` restart |

All three are root-only.

### Temporary: `ipconfig set`

```sh
sudo ipconfig set em0 MANUAL 192.168.1.50 255.255.255.0
```

This takes effect at once. `ipconfigd` stops DHCP on `em0`, removes the
leased address, checks that `192.168.1.50` is not already in use (an RFC 5227
ARP probe), then installs it. If you leave out the mask, the classful mask is
used.

Two things to know:

- **It does not set a router.** Apple's `ipconfig set` has no router argument,
  so the interface has no default route. For a router, use one of the permanent
  methods below.
- **It is not saved.** The setting lasts until the next `ipconfig set` on that
  interface, a restart of `ipconfigd`, or a reboot.

Other methods:

```sh
sudo ipconfig set em0 DHCP      # back to DHCP
sudo ipconfig set em0 NONE      # remove the IPv4 configuration and leave IPv4 off
```

`ipconfig set` changes one address family at a time, so `NONE` stops IPv4 only
and IPv6 keeps running. Use `NONE-V6` to stop IPv6. After `NONE`, link changes
no longer bring DHCP back. The interface stays without IPv4 until you run
another `ipconfig set` or `ipconfigd` restarts. The other methods are under
[IPv4 methods](#ipv4-methods) and [IPv6](#ipv6).

### Where permanent settings live

Permanent settings are stored in the same file macOS uses, which also holds the
hostname:

```
/Local/Library/Preferences/SystemConfiguration/preferences.plist
```

The file uses Apple's layout. The permanent methods below all write the same
keys to this file. `scutil --net` and `scutil --prefs` are interactive editors,
and the third method uses a text editor.

Saving and applying are two separate steps. **`commit`** writes the file, and
changes nothing on the running system. **`apply`** tells the running system to
act on what the file holds. `scutil --net` and `scutil --prefs` have both
commands, and a change takes effect only after `apply`. `scutil --set` does both.

### Permanent: `scutil --net`

`scutil --net` is Apple's interactive editor for sets, services and protocols.
It is the simplest way to change a default service, because the service already
exists. This gives `em0`'s service a static address, a router and two DNS
servers:

```
sudo scutil --net
> show services
> select service Ethernet
> select protocol IPv4
> set protocol config Manual Addresses 192.168.1.50 SubnetMasks 255.255.255.0 Router 192.168.1.1
> select protocol DNS
> set protocol nameserver 192.168.1.1,9.9.9.9
> commit
> apply
> quit
```

`show services` lists the service names. Type `help` at the `>` prompt for the
command list, and `set protocol ?` for the options of the selected protocol.

`create service`, `create set`, `remove service`, `remove set`, `disable service`
and `enable service` work the same way, followed by `commit` and `apply`. The
IPv4 methods `scutil --net` offers are `Manual`, `DHCP`, `LinkLocal`, `INFORM`
and `BOOTP`. For `Failover`, use `scutil --prefs`.

### Permanent: `scutil --prefs`

`scutil --prefs` is Apple's interactive editor for the preferences file. You
build a dictionary with `d.init` and `d.add`, store it at a path with `set`, and
save with `commit` and `apply`. You can pipe the commands in as one command, or
type them at its `>` prompt. Both examples below create a service for `em0` with
a static address, a router and two DNS servers, keeping IPv6 automatic.

As one command, for scripts or pasting:

```sh
sudo scutil --prefs <<'EOF'
d.init
d.add DeviceName em0
d.add Type Ethernet
d.add Hardware Ethernet
set /NetworkServices/ETH0/Interface
d.init
d.add ConfigMethod Manual
d.add Addresses * 192.168.1.50
d.add SubnetMasks * 255.255.255.0
d.add Router 192.168.1.1
set /NetworkServices/ETH0/IPv4
d.init
d.add ServerAddresses * 192.168.1.1 9.9.9.9
set /NetworkServices/ETH0/DNS
d.init
d.add ConfigMethod Automatic
set /NetworkServices/ETH0/IPv6
set /Sets/SET0/Network/Service/ETH0 /NetworkServices/ETH0
get /
d.add CurrentSet /Sets/SET0
set /
commit
apply
quit
EOF
```

Or interactively, typing the same commands at the prompt:

```
sudo scutil --prefs
> d.init
> d.add DeviceName em0
> d.add Type Ethernet
> d.add Hardware Ethernet
> set /NetworkServices/ETH0/Interface
> d.init
> d.add ConfigMethod Manual
> d.add Addresses * 192.168.1.50
> d.add SubnetMasks * 255.255.255.0
> d.add Router 192.168.1.1
> set /NetworkServices/ETH0/IPv4
> d.init
> d.add ServerAddresses * 192.168.1.1 9.9.9.9
> set /NetworkServices/ETH0/DNS
> d.init
> d.add ConfigMethod Automatic
> set /NetworkServices/ETH0/IPv6
> set /Sets/SET0/Network/Service/ETH0 /NetworkServices/ETH0
> get /
> d.add CurrentSet /Sets/SET0
> set /
> commit
> apply
> quit
```

What the steps do:

- **The first four blocks** create the service, named `ETH0`, with its
  interface, its IPv4 settings, its DNS servers and an `IPv6` entity set to
  `Automatic`. A `*` after the key makes the value an array.
- **`set /Sets/SET0/Network/Service/ETH0 /NetworkServices/ETH0`** adds the
  service to a set named `SET0`. With a second argument, `set` writes a link to
  that path rather than a dictionary, so the service has to exist first.
- **`get /`, `d.add CurrentSet …`, `set /`** make `SET0` the current set. `get
  /` loads the existing top-level values first, so nothing else in the file is
  lost. Only `ETH0` is in `SET0`, so any other interface the old set named has no
  service until you add one to `SET0` too.
- **`commit`** saves the file. **`apply`** tells the running system to use it.
  `ipconfigd` switches `em0` to the new address straight away: it removes the
  DHCP lease, probes the new address, then installs the address, the route and
  the DNS servers.

A service with no `IPv6` entity gets no IPv6 (see [IPv6](#ipv6)), which is why
this recipe adds one.

Check the result:

```sh
ipconfig getsummary em0       # ConfigMethod : Manual
netstat -rn                   # default via 192.168.1.1
cat /etc/resolv.conf
```

To go back to DHCP, change the method, then commit and apply:

```sh
sudo scutil --prefs <<'EOF'
d.init
d.add ConfigMethod DHCP
set /NetworkServices/ETH0/IPv4
commit
apply
quit
EOF
```

Or interactively:

```
sudo scutil --prefs
> d.init
> d.add ConfigMethod DHCP
> set /NetworkServices/ETH0/IPv4
> commit
> apply
> quit
```

Under DHCP, DNS servers come from the lease unless the service has its own `DNS`
entity (see [DNS](#dns)). To use the lease's servers, also run
`remove /NetworkServices/ETH0/DNS` before `commit`.

Type `help` at the `>` prompt for the full command list, and `get <path>` then
`d.show` to see what is stored at a path. `ETH0` and `SET0` are only names. macOS
uses UUIDs, which `uuidgen` makes, but any unique string works.

A method set with `ipconfig set` takes priority over the saved configuration
for as long as `ipconfigd` runs. If you used `ipconfig set` on the interface
earlier in this boot, restart `ipconfigd` to go back to the saved setting:

```sh
sudo launchctl unload /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
sudo launchctl load   /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
```

### Permanent: editing the XML by hand

You can also write the file directly, which is useful when you prepare an image.
This example matches the `scutil` one above:

```sh
sudo mkdir -p /Local/Library/Preferences/SystemConfiguration
sudo tee /Local/Library/Preferences/SystemConfiguration/preferences.plist >/dev/null <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CurrentSet</key>
	<string>/Sets/5D9A1B30-0000-4000-8000-000000000001</string>
	<key>NetworkServices</key>
	<dict>
		<key>8F3C2E10-0000-4000-8000-000000000001</key>
		<dict>
			<key>UserDefinedName</key>
			<string>Ethernet</string>
			<key>Interface</key>
			<dict>
				<key>DeviceName</key>
				<string>em0</string>
				<key>Type</key>
				<string>Ethernet</string>
				<key>Hardware</key>
				<string>Ethernet</string>
			</dict>
			<key>IPv4</key>
			<dict>
				<key>ConfigMethod</key>
				<string>Manual</string>
				<key>Addresses</key>
				<array>
					<string>192.168.1.50</string>
				</array>
				<key>SubnetMasks</key>
				<array>
					<string>255.255.255.0</string>
				</array>
				<key>Router</key>
				<string>192.168.1.1</string>
			</dict>
			<key>DNS</key>
			<dict>
				<key>ServerAddresses</key>
				<array>
					<string>192.168.1.1</string>
					<string>9.9.9.9</string>
				</array>
			</dict>
			<key>IPv6</key>
			<dict>
				<key>ConfigMethod</key>
				<string>Automatic</string>
			</dict>
		</dict>
	</dict>
	<key>Sets</key>
	<dict>
		<key>5D9A1B30-0000-4000-8000-000000000001</key>
		<dict>
			<key>UserDefinedName</key>
			<string>Automatic</string>
			<key>Network</key>
			<dict>
				<key>Service</key>
				<dict>
					<key>8F3C2E10-0000-4000-8000-000000000001</key>
					<dict>
						<key>__LINK__</key>
						<string>/NetworkServices/8F3C2E10-0000-4000-8000-000000000001</string>
					</dict>
				</dict>
			</dict>
		</dict>
	</dict>
</dict>
</plist>
PLIST
sudo chmod 644 /Local/Library/Preferences/SystemConfiguration/preferences.plist
```

Some notes on the file:

- **The two IDs are only names.** The service ID appears three times and the
  set ID twice, and every copy has to match.
- **This replaces the whole file.** If you had set a hostname, set it again
  afterwards with `sudo scutil --set ComputerName …`. `scutil` adds the
  name without touching the network keys.
- **`ConfigMethod`** is any of the methods under
  [IPv4 methods](#ipv4-methods).
- **`SubnetMasks`** can be left out, in which case the classful mask is used.
  **`Router`** and **`DNS`** are also optional.
- **`IPv6`** is needed if you want IPv6 on the interface. See [IPv6](#ipv6).
- **More interfaces** need one service each in `NetworkServices` and one
  `__LINK__` entry each in the set. An interface that no service names is not
  configured.
- **Wi-Fi** interfaces use `Type` `Ethernet` and `Hardware` `AirPort` in the
  `Interface` dictionary.

To apply the file, reboot. To apply it without rebooting, restart
`PreferencesMonitor`, which reads the file when it starts. `ipconfigd` then
follows the new configuration:

```sh
sudo launchctl unload /System/Library/LaunchDaemons/org.nextbsd.PreferencesMonitor.plist
sudo launchctl load   /System/Library/LaunchDaemons/org.nextbsd.PreferencesMonitor.plist
ipconfig getsummary em0       # ConfigMethod : Manual
```

The restart is needed because `PreferencesMonitor` is told about changes saved
and applied through the SystemConfiguration API, which is what `scutil` uses,
but not about edits to the file itself.

To return to the default configuration, delete the `CurrentSet`,
`NetworkServices` and `Sets` keys (or the whole file, if it holds nothing else)
and restart `PreferencesMonitor` the same way. It creates the **Automatic** set
again, with a default service for each wired and Wi-Fi interface.

### Turning IPv4 off on one interface

Give the interface a service with no `IPv4` dictionary. With `scutil --prefs`,
that means the `Interface` block and the set link from the example, with no
`set …/IPv4`. `ipconfigd` runs no IPv4 on that interface. If the service has an
`IPv6` entity, IPv6 still runs, and the interface is brought up for it.

To leave an interface completely alone, for example one that another tool
manages, give it no service at all: remove its service, or disable it.

## IPv4 methods

`ConfigMethod` in a service's `IPv4` dictionary, and the `ipconfig set` method,
can be any of these:

| `ConfigMethod` | `ipconfig set` | What it does |
|---|---|---|
| `DHCP` | `DHCP` | Leases an address from a DHCP server. |
| `Manual` | `MANUAL <ip> [mask]` | A static address, with an optional `Router`. |
| `LinkLocal` | `LINKLOCAL` | A 169.254/16 address, with no router. It tries the interface's previous address first, then random ones. |
| `INFORM` | `INFORM <ip> [mask]` | A static address, with the router, the DNS servers and, if none is configured, the mask taken from a DHCP server. The address stays if no server answers. |
| `BOOTP` | `BOOTP` | An address from a BOOTP server, with no lease. If none answers it tries again every two minutes. |
| `Failover` | `FAILOVER <ip> [mask [timeout]]` | A static address with no router, started after up to five seconds. If `FailoverAddressTimeout` is set, or `timeout` is greater than zero, the address is removed after that many seconds, until the link or the method changes. |

To stop IPv4 only, `ipconfig set` also takes `NONE` and `NONE-V4`.

**Link-local fallback.** A `DHCP` service that gets no answer installs a
link-local address after about 15 seconds and keeps it while DHCP keeps trying,
every 60 seconds. When a lease binds, the link-local address is removed.

## IPv6

Each service sets its own IPv6 method in an `IPv6` dictionary. **A service with
no `IPv6` dictionary gets no IPv6:** `ipconfigd` turns IPv6 off on that
interface. To keep IPv6 on a service you create yourself, give it an `IPv6`
dictionary with `ConfigMethod` `Automatic`. The default services already have
one, and the examples above add one.

| `ConfigMethod` | `ipconfig set` | What it does |
|---|---|---|
| `Automatic` | `AUTOMATIC-V6` | SLAAC and, when the network asks for it, DHCPv6. `RouterAdvertisement` is treated the same way. |
| `Manual` | `MANUAL-V6 <ip> <prefix>` | A static address. A link-local address (`fe80::/10`) is not accepted. |
| `LinkLocal` | | A link-local `fe80::` address only. |

To stop IPv6 only, use `ipconfig set em0 NONE-V6`. IPv6 and IPv4 run
independently: changing one does not touch the other.

A `Manual` `IPv6` dictionary holds an `Addresses` array and a `PrefixLength`
array of numbers, one for each address. The first address is the one used. If
`PrefixLength` is left out, `/64` is used. With `scutil --prefs`:

```sh
sudo scutil --prefs <<'EOF'
d.init
d.add ConfigMethod Manual
d.add Addresses * 2001:db8::50
d.add PrefixLength * # 64
set /NetworkServices/ETH0/IPv6
commit
apply
quit
EOF
```

Under `Automatic`, on every service with a link, `ipconfigd`:

- listens for Router Advertisements and configures a SLAAC address from the
  advertised prefix;
- waits for **duplicate address detection** to finish before publishing the
  address or installing a default route, so other daemons never see an address
  that might be taken;
- keeps listening, and follows the **router lifetime**: if the router stops
  advertising or sends a lifetime of zero, the `::/0` route moves to another
  router or is removed.

### DHCPv6

Under `Automatic`, the first Router Advertisement of a service start decides
whether DHCPv6 runs, and `scutil --renew` reads it again:

| Router Advertisement | What happens |
|---|---|
| `M` set | Stateful DHCPv6: an address and a lease from a DHCPv6 server, alongside any SLAAC address. |
| `O` set, `M` clear | Stateless DHCPv6: the DNS servers and domain list only. |
| Neither set | DHCPv6 is not used. |

If no DHCPv6 server answers, the client keeps trying and nothing else changes.
A `State:/Network/Service/<id>/DHCPv6` key holds the accepted reply, and
`ipconfig getv6packet` prints it. The DHCPv6 client identifier is kept in
`/var/db/dhcpclient/DUID_IA.plist`, and `ipconfig getdhcpduid` prints it, for
registering the machine with a server.

## DNS

`ipconfigd` merges DNS from three places for each service and writes the primary
service's result to `/etc/resolv.conf`: DHCPv4 options, Router Advertisements
(RDNSS) and DHCPv6 replies, and the service's own `DNS` entity. Search domains
come from DHCP options 15 and 119, and from DHCPv6. A service's `DNS` entity
overrides what the network supplies:

- **`ServerAddresses`** replaces the network's servers when the list is usable.
  It can hold IPv4 and IPv6 addresses. IPv4 servers need active IPv4 and IPv6
  servers need active IPv6, except for loopback. A link-local IPv6 server is
  given its interface automatically, so write it without a `%` scope.
- **`SearchDomains`** and **`SortList`** replace the network's, and an empty
  array still replaces.
- **`DomainName`**, **`Options`**, **`SearchOrder`**, **`ServerPort`** and
  **`ServerTimeout`** use the service's value first.
- **`SupplementalMatchDomains`** adds resolvers for particular domains. These
  appear in `scutil --dns` only: the system's resolver reads
  `/etc/resolv.conf`.

For example, to give a service IPv6 DNS servers and a search domain:

```sh
sudo scutil --prefs <<'EOF'
d.init
d.add ServerAddresses * 2001:4860:4860::8888 9.9.9.9
d.add SearchDomains * example.com
set /NetworkServices/ETH0/DNS
commit
apply
quit
EOF
```

An `apply` that changes only DNS does not restart DHCP or disturb the lease. A
service created with `ipconfig set` has no saved `DNS` entity. When the primary
service has no DNS configuration, `/etc/resolv.conf` is removed.

## Address conflicts

If another machine claims your address, the kernel reports an ARP collision (or
a duplicated IPv6 address), `configd` publishes it, and `ipconfigd` responds as
macOS does:

- It **defends** the address with a gratuitous ARP, up to three times in a row.
- It **gives the address up** if the other machine keeps claiming it, or if the
  conflict arrives within ten seconds of the address being assigned.
  - Under **DHCP** it declines the lease, waits ten seconds and asks for a new
    one.
  - Under **Manual** it waits five minutes and tries the same address again.

Each step is logged to `/var/log/ipconfigd.stderr`.

## Waiting for the network in scripts

```sh
ipconfig waitall              # until every service has finished configuring IPv4 (90 s max by default)
ipconfig waitall 30           # the same, giving up after 30 s
scutil -w State:/Network/Global/IPv4 -t 60   # until there is a primary IPv4 interface
```

`waitall` always exits 0, so it only delays the script. `scutil -w` exits
non-zero if the key never appears, so you can test its result.

## Watching for changes

Whenever the network configuration changes, `configd` and `ipconfigd` post
`com.apple.system.config.network_change` on the notification bus. This is the
same event macOS posts, so ported software that listens for it works unchanged.

```sh
notifyutil -w com.apple.system.config.network_change     # print each change
```

To see exactly which keys changed, watch them from `scutil`:

```sh
scutil
> n.add State:/Network/Global/IPv4
> n.add State:/Network/Interface/[^/]+/IPv4 pattern
> n.watch
```

Underneath, the kernel reports link and address events over Darwin's
`PF_SYSTEM` kernel-event socket (`KEV_DL_*`, `KEV_INET_*`, `KEV_INET6_*`),
which is how `configd`, `ipconfigd`, `mDNSResponder` and `launchd` all learn
that an interface came, went or changed.

## When something is wrong

| Symptom | Look at |
|---|---|
| No address at all | `ipconfig getsummary em0`. `LinkStatusActive : TRUE` means the link is up, and `Active : FALSE` means it is down. Then check `ConfigMethod`. `NONE` means `ipconfig set … NONE` or a service with IPv4 off. |
| Manual address not applied | Did you run `apply` after `commit`? Then `/var/log/ipconfigd.stderr`. On startup, and on every change, it logs each interface's method, for example `em0: ConfigMethod Manual 192.168.1.50`, or `invalid IPv4 configuration; leaving it alone` if the service is malformed. |
| Address set but no default route | A static address from `ipconfig set` has no router. Use `scutil --net`, `scutil --prefs` or the XML file, which can include a `Router`. |
| No IPv6 address | The service may have no `IPv6` dictionary. See [IPv6](#ipv6). |
| No configuration at all on an interface | It may have no service in the current set, perhaps because its default service was deleted. See [Network services](#network-services). |
| Wrong DNS servers | `/etc/resolv.conf` follows the **primary** interface. Check which one that is with `show State:/Network/Global/IPv4` in `scutil`. |
| Wi-Fi associated but no address | See [Wireless Networking](Wireless-Networking). DHCP waits until the port is authenticated. |

The daemon's log is **`/var/log/ipconfigd.stderr`**.

## Current limits

- **`6to4`** is accepted in the file but has no service behind it. That
  interface's IPv6 is left alone, and `ipconfig set … 6TO4` answers `operation
  not supported`.
- **`scutil --net`** stores a Manual `PrefixLength` as a single number, which
  `ipconfigd` rejects, so set a static IPv6 address with `scutil --prefs` or in
  XML. `scutil --net` does not offer `Failover` or the IPv6 `LinkLocal` method.
  It cannot create Bond, Bridge or VLAN interfaces.
- **`scutil --renew`** does not re-run `INFORM`.

## See also

- **[Command Reference](Command-Reference)**: `ipconfig`, `scutil`, `notifyutil`
- **[Setting the Hostname](Setting-the-Hostname)**: the other half of `preferences.plist`
- **[Wireless Networking](Wireless-Networking)**: `wlan` and `wland`
- **[Filesystem Layout](Filesystem-Layout)**: why the file is under `/Local/Library`
- `scutil(8)`, `ipconfig(8)`, `configd(8)`, `notifyutil(1)`
