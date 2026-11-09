Wireless on NextBSD is owned by **`wland(8)`**, a daemon launchd starts at boot.
You drive it with **`wlan(8)`**, and you do not run `wland` by hand.

`wlan` is a pure-C Mach client — it looks up the `org.nextbsd.wlan` Mach service
and issues MIG RPCs. It links neither CoreFoundation nor SystemConfiguration,
and it is the supported way to drive WLAN.

## How `wland` finds your radio

`wland` doesn't search for Wi-Fi hardware. It waits to be told about it,
the way `airportd` reacts to IO80211 family objects on macOS:

1. At boot, kextd loads the 802.11 stack (`Wlan.kext`) and the driver kext for
   your card when IOKit matches the hardware.
2. When the driver registers its radio with the 802.11 stack, the stack publishes
   an **`IO80211Controller`** entry in the IOKit registry. The entry is named after
   the radio (for example `iwlwifi0`), sits under `IOResources`, and carries the
   device, driver and MAC address as properties. It's published only once the
   driver has finished attaching, which for drivers like iwlwifi means after the
   firmware has loaded, so the radio is ready to use.
3. `wland` holds IOKit matching notifications for `IO80211Controller`. When an
   entry appears, it creates the `wlan` interface, starts `wpa_supplicant` and
   autojoins known networks. When the entry goes away (the kext is unloaded or a
   USB adapter is unplugged), it shuts that interface down cleanly: it stops
   `wpa_supplicant` and clears the interface's AirPort state in `configd`.

To see which radios the system knows about:

```sh
ioreg -l -c IO80211Controller
```

So it doesn't matter whether launchd starts `wland` before or after the Wi-Fi
kexts load. **With no Wi-Fi hardware, no `IO80211Controller` entry is ever
published,** so `wland` sits in its run loop doing nothing: no polling, no CPU
use, one line in its log. Plugging in a supported USB adapter later brings it
up without restarting anything.

## Joining a network

```sh
wlan scan
wlan connect <ssid> <passphrase>
wlan status
```

That is the whole workflow. A worked example:

```
# wlan scan
SSID                             BSSID              SIGNAL   CH SECURITY
Home                             a4:2b:b0:11:22:33  ****  -42   6 WPA2
Cafe                             de:ad:be:ef:00:01  **    -71  36 open

# wlan connect Home hunter2hunter2
associating with 'Home' on wlan0...

# wlan status
interface: wlan0
state:     connected
ssid:      Home
bssid:     a4:2b:b0:11:22:33
signal:    -42 dBm
channel:   6
security:  WPA2
```

Omit the passphrase for an open network. Omit the interface — every command
takes an optional trailing one — and `wlan` acts on the first interface `wland`
owns, which on a single-radio machine is the only one.

**Networks are remembered.** A successful `connect` stores the network, so
`wland` autojoins it at the next boot without asking again. `disconnect` stops
the autojoin until you ask for that network again.

## WPA-Enterprise (802.1X)

Join a WPA-Enterprise network with `--eap`, naming the EAP type and your
identity. Type the password at the prompt:

```
# wlan connect Corp --eap peap --user alice \
    --ca-cert /Local/Library/Corp/ca.pem --server-name radius.corp.example
802.1X password for alice:
associating with 'Corp' on wlan0 (802.1X)...
```

`wlan connect` refuses a network the last scan showed as WPA-Enterprise unless
`--eap` is given. Like any other network, an enterprise network is remembered
and autojoined, and its password is stored with it.

| Option | Does |
|---|---|
| `--eap peap\|ttls\|tls` | The EAP type |
| `--user <name>` | The identity. Always required, including for EAP-TLS |
| `--password <password>` | The password for PEAP or EAP-TTLS. If absent, it is read without echo from the terminal, or as one line of standard input when that is not a terminal |
| `--anonymous-identity <name>` | The outer identity sent before the encrypted tunnel starts |
| `--ttls-inner mschapv2\|pap\|chap` | The inner method for EAP-TTLS, `mschapv2` by default |
| `--client-cert <path>` | The client certificate for EAP-TLS, in PEM. Not needed when `--private-key` is a PKCS#12 file |
| `--private-key <path>` | The private key for EAP-TLS, in PEM or PKCS#12. Refused if it is group- or world-readable |
| `--key-passphrase <passphrase>` | The private key's passphrase, if it has one |

**The server is verified by default.** Give at least one of these, or
`wlan connect` fails:

| Option | Does |
|---|---|
| `--ca-cert <path>` | The CA certificate the server's certificate must chain to, in PEM |
| `--ca-cert hash://server/sha256/<hex>` | Pins the SHA-256 hash of the server's certificate |
| `--server-name <name>` | The server's certificate must carry this name, or a name ending in `.<name>`. Without `--ca-cert`, its chain is checked against `/etc/ssl/cert.pem` |
| `--no-verify-server` | Do not verify the server. Anyone advertising the SSID can then collect your credentials |

EAP errors are logged in `/var/log/wland.stderr`. After a failure, `wland` holds
off autojoining enterprise networks for 5 minutes, doubling up to an hour. A
successful connection or an explicit `wlan connect` ends the hold.

## Commands

| Command | Does |
|---|---|
| `wlan list` | List the WLAN interfaces `wland` manages |
| `wlan scan [if]` | Scan and print SSID, BSSID, signal, channel, security |
| `wlan status [if]` | Current association — state, SSID, BSSID, signal, channel, security |
| `wlan connect <ssid> [passphrase] [if]` | Associate, and remember the network |
| `wlan connect <ssid> --eap peap\|ttls\|tls --user <name> … [if]` | Join a WPA-Enterprise network. See [WPA-Enterprise](#wpa-enterprise-8021x) |
| `wlan disconnect [if]` | Disassociate and stop autojoining |

`wlan list` is authoritative in a way `ifconfig` is not: net80211 VAPs go through
`ether_ifattach` and report `IFT_ETHER`, so media type alone cannot tell `wlan0`
from `em0`.

## "It says connected but I have no IP"

This is the one thing worth reading before you need it. 802.11 has two moments
that look alike and are not:

| State | Meaning |
|---|---|
| **`associated`** | Joined the BSS, net80211 in RUN state — **but the port is not yet keyed.** The interface reports link UP at this instant, which is exactly why a naive DHCP client fires a DHCPDISCOVER here and has every packet silently dropped. |
| **`connected`** | The WPA 4-way handshake finished and the port is keyed. *Now* traffic flows. |

NextBSD does not guess. `wland` publishes
`State:/Network/Interface/<if>/AirPort` with an `Authenticated` flag that is true
only in the `connected` state, and `ipconfigd` holds DHCP until it sees it.

So if `wlan status` says `associated`, **you have no IP address on purpose** —
that is the system working correctly. Wait a moment and check again. If it stays
at `associated`, authentication is failing, and that is nearly always a wrong
passphrase.

`connect` returns as soon as the association has been *requested*, not when it
completes — holding a Mach reply port open through a 4-way handshake would be
rude. Watch progress with `wlan status`.

`scan` waits for the sweep to finish and then prints the results. If the sweep
has not finished within 15 seconds, it prints what `wland` has cached, writes a
notice to standard error and exits 0.

## When something is wrong

| Message | Means |
|---|---|
| `cannot reach org.nextbsd.wlan` | `wland` is not running. Check `launchctl list \| grep wland` and `/var/log/wland.stderr`. |
| `no WLAN interfaces` | No radio has registered with the 802.11 stack (no `IO80211Controller` entry), so `wland` has nothing to manage. Check `sysctl net.wlan.devices` and `kextstat`: if they're empty, no driver attached to your card. |
| `wpa_supplicant is not reachable` | The interface exists but its `wpa_supplicant` died or never started. `/var/log/wland.stderr` will say why. |
| `scan failed` | `wpa_supplicant` reported that the sweep failed. `wlan scan` exits 1, and `/var/log/wland.stderr` has the event. |
| `scan did not finish within 15 seconds` | No result arrived in time. The list printed is whatever `wland` had cached. |
| `this is a WPA-Enterprise (802.1X) network` | `connect` was given no `--eap` for a network that needs it. |
| `server verification needs --ca-cert or --server-name` | Give one of them, or `--no-verify-server` to turn verification off. |

The log is at **`/var/log/wland.stderr`** and is the first place to look for any
of these. To see what `wland` has told the rest of the system, including the
`Authenticated` flag that DHCP waits for, ask `configd`:

```sh
echo 'show State:/Network/Interface/wlan0/AirPort' | scutil
```

Driver support matters here too: Intel wireless arrives as
`IntelIwlwifi.kext`, which carries its own firmware. See
**[Hardware Support](Hardware-Support)**. If `kextstat`
does not show a driver bound to your card, `wland` has no radio to manage.

## Files

| Path | What |
|---|---|
| `/usr/sbin/wland` | The daemon |
| `/System/Library/LaunchDaemons/org.nextbsd.wland.plist` | Its launchd job |
| `/var/log/wland.stderr` | The log |
| `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.wland.plist` | Known networks |

> **Passphrases are stored in plaintext** in the known-networks plist, along
> with the password of a WPA-Enterprise network. It is not a keychain. Do not
> put a passphrase there that you care about elsewhere.

## See also

- **[Network Configuration](Network-Configuration)** — addresses, DNS and static IP once you are connected
- **[Hardware Support](Hardware-Support)** — wireless driver kexts
- **[Command Reference](Command-Reference)** — the other Darwin-derived tools
- `wlan(8)`, `wland(8)`, `scutil(8)`, `wpa_supplicant(8)`
