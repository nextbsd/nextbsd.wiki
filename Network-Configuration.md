NextBSD configures its network interfaces the way macOS does. There is no
`ifconfig_em0=` line in `rc.conf`, because there is no `rc.conf`. Two daemons
started by launchd do the work instead:

- **`ipconfigd`** (`com.apple.IPConfiguration`) configures each interface. It
  runs DHCPv4, static IPv4 and IPv6 autoconfiguration.
- **`configd`** holds the results in `SCDynamicStore`, the system-wide store of
  network state. Every other daemon reads from it, including `hostnamed`,
  `mDNSResponder` and `wland`.

You do not need to configure anything on a typical network. Every interface with
a link gets DHCP and IPv6 autoconfiguration. This page is for checking what
happened, and for the cases where that default is not what you want.

## What happens with no configuration

| | Behaviour |
|---|---|
| **IPv4** | DHCP on every interface that has a link, all at once. Each interface keeps its own lease and renews it. |
| **IPv6** | SLAAC (stateless autoconfiguration) from Router Advertisements, alongside IPv4. |
| **Default route** | When several interfaces are up, one is elected **primary**. Its router becomes the default route. |
| **DNS** | `/etc/resolv.conf` is rewritten from the primary interface's DNS servers. Do not edit it by hand. |
| **Link down / cable pulled** | The address, route and published state are removed. They come back when the link returns. |
| **USB or hot-plugged NIC** | Configured as soon as it appears. When it is removed, its state is cleaned up. |
| **Wi-Fi** | DHCP waits until `wland` reports the port is authenticated. See [Wireless Networking](Wireless-Networking). |

## Checking what you got

```sh
ipconfig getifaddr em0                     # 10.0.2.15
ipconfig getoption em0 router              # 10.0.2.2
ipconfig getoption em0 domain_name_server  # 10.0.2.3
ipconfig getoption "" router               # "" means the primary interface
ipconfig getsummary em0                    # the full state of em0's service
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
```

`netstat -rn`, `ifconfig` and `sockstat` still work and report the same state
from the kernel's side.

The `getoption` names are `subnet_mask`, `router`, `domain_name_server`,
`host_name`, `lease_time` and `server_identifier`. You can also pass a numeric
DHCP option code. Options the lease does not record, such as `domain_name`,
report not found.

## Static IPv4

There are two ways to set a static address. Use the first to try something
out. Use the second when it has to survive a reboot.

### For now: `ipconfig set`

```sh
sudo ipconfig set em0 MANUAL 192.168.1.50 255.255.255.0
```

This takes effect at once. `ipconfigd` stops DHCP on `em0`, removes the
leased address, checks that `192.168.1.50` is not already in use (an RFC 5227
ARP probe), then installs it. If you leave out the mask, the classful mask is
used.

Two things to know:

- **It does not set a router.** Apple's `ipconfig set` has no router argument,
  so the interface has no default route. For a router, use the preferences file
  below.
- **It is not saved.** The setting lasts until the next `ipconfig set` on that
  interface, a restart of `ipconfigd`, or a reboot.

Other methods:

```sh
sudo ipconfig set em0 DHCP      # back to DHCP
sudo ipconfig set em0 NONE      # remove the configuration and leave em0 alone
```

After `NONE`, link changes no longer bring DHCP back. The interface stays
unconfigured until you run `ipconfig set em0 DHCP` or `ipconfigd` restarts.

### Permanently: network preferences

Persistent settings live in the same file macOS uses, which also holds the
hostname:

```
/Local/Library/Preferences/SystemConfiguration/preferences.plist
```

The file uses Apple's layout. A **network service** describes one interface,
and the **current set** lists the services in use. NextBSD does not have a
Network preference pane yet
([nextbsd#396](https://github.com/nextbsd/nextbsd/issues/396)), so for now you
write the file yourself. This example gives `em0` a static address, a router
and two DNS servers:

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
  set ID twice, and every copy has to match. macOS uses UUIDs (`uuidgen` makes
  one), but any unique string works.
- **This replaces the whole file.** If you had set a hostname, set it again
  afterwards with `sudo scutil --set ComputerName …`. `scutil` adds the
  name without touching the network keys.
- **`ConfigMethod`** is `Manual` or `DHCP`. A `DHCP` service is useful when you
  want to keep DHCP but supply your own DNS servers.
- **`SubnetMasks`** can be left out, in which case the classful mask is used.
  **`Router`** and **`DNS`** are also optional.
- **More interfaces** need one service each in `NetworkServices` and one
  `__LINK__` entry each in the set. An interface that no service names stays
  on DHCP.

To apply the file, reboot. To apply it without rebooting, clear the interface
and restart `ipconfigd`, which reads the file when it starts:

```sh
sudo ipconfig set em0 NONE
sudo launchctl unload /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
sudo launchctl load   /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
ipconfig getsummary em0       # ConfigMethod : Manual
```

`ipconfigd` also watches the file. Any program that saves it through the
SystemConfiguration API (a future Network pane, or `scutil --prefs`) changes the
interface straight away. Editing the file directly does not notify it, which is
why the restart is needed.

To return to DHCP everywhere, delete the `CurrentSet`, `NetworkServices` and
`Sets` keys (or the whole file, if it holds nothing else) and restart
`ipconfigd` the same way.

### Turning IPv4 off on one interface

Give the interface a service with no `IPv4` dictionary. `ipconfigd` leaves an
interface like that completely alone: it does not bring it up and does not run
DHCP on it. Do this for an interface that another tool manages.

## IPv6

IPv6 is automatic and has no settings yet. On every interface with a link,
`ipconfigd`:

- listens for Router Advertisements and configures a SLAAC address from the
  advertised prefix;
- waits for **duplicate address detection** to finish before publishing the
  address or installing a default route, so other daemons never see an address
  that might be taken;
- keeps listening, and follows the **router lifetime**: if the router stops
  advertising or sends a lifetime of zero, the `::/0` route moves to another
  router or is removed.

IPv6 runs alongside IPv4 whether IPv4 is DHCP or Manual. `ipconfig set` accepts
the IPv6 methods (`AUTOMATIC-V6`, `MANUAL-V6`, `NONE-V6`) but answers
`operation not supported` for now. IPv6 cannot be switched off for one
interface yet, and DHCPv6 is not supported.

## Address conflicts

If another machine claims your address, the kernel reports an ARP collision (or
a duplicated IPv6 address), `configd` publishes it, and `ipconfigd` responds as
macOS does:

- It **defends** the address with a gratuitous ARP, up to five times in a row.
- It **gives the address up** if the other machine keeps claiming it, or if the
  conflict arrives within ten seconds of the address being assigned.
  - Under **DHCP** it declines the lease, waits ten seconds and asks for a new
    one.
  - Under **Manual** it waits five minutes and tries the same address again.

Each step is logged to `/var/log/ipconfigd.stderr`.

## Waiting for the network in scripts

```sh
ipconfig waitall              # until every interface has finished DHCP (90 s max by default)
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
| Manual address not applied | `/var/log/ipconfigd.stderr`. On startup, and on every change, it logs each interface's method, for example `em0: ConfigMethod Manual 192.168.1.50`, or `invalid IPv4 configuration; leaving it alone` if the service is malformed. |
| Address set but no default route | A static address from `ipconfig set` has no router. Use the preferences file. |
| Wrong DNS servers | `/etc/resolv.conf` follows the **primary** interface. Check which one that is with `show State:/Network/Global/IPv4` in `scutil`. |
| Wi-Fi associated but no address | See [Wireless Networking](Wireless-Networking). DHCP waits until the port is authenticated. |

The daemon's log is **`/var/log/ipconfigd.stderr`**.

## Current limits

- **No Network preference pane yet.** Persistent settings have to be written
  by hand ([nextbsd#396](https://github.com/nextbsd/nextbsd/issues/396)).
- **IPv4 methods:** only `DHCP`, `Manual` and none. `BOOTP`, `INFORM`,
  `LinkLocal` and `Failover` are accepted in the file but not acted on. An
  interface set to one of them is left alone rather than given DHCP.
- **DNS:** only `ServerAddresses`, and only IPv4 servers. Search domains from the
  preferences file are not applied.
- **IPv6:** SLAAC only. There is no DHCPv6, no static IPv6 and no per-interface
  switch.
- **`scutil --net`, `--dns`, `--proxy` and `--renew`** are not ported yet. Use
  `ipconfig`, and `scutil` in interactive mode.
- **No `ipconfig(8)` manual page** is installed. `ipconfig` with no arguments
  prints its usage.

## See also

- **[Command Reference](Command-Reference)**: `ipconfig`, `scutil`, `notifyutil`
- **[Setting the Hostname](Setting-the-Hostname)**: the other half of `preferences.plist`
- **[Wireless Networking](Wireless-Networking)**: `wlan` and `wland`
- **[Filesystem Layout](Filesystem-Layout)**: why the file is under `/Local/Library`
- `scutil(8)`, `configd(8)`, `notifyutil(1)`
