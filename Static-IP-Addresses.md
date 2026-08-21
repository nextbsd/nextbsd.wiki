> **Read this first.** NextBSD has no supported static-IP mechanism yet.
> `ipconfigd` is DHCP-only, and the page below is a **workaround**, not a
> configuration interface. Expect it to be replaced by a real one.

## Why there is no simple answer

On FreeBSD you would put `ifconfig_em0="inet 192.0.2.10 netmask 255.255.255.0"`
in `rc.conf`. That does nothing here — there is no `rc.conf` and `rc` never runs.
See **[Service Management with launchd](Service-Management-with-launchd)**.

The Darwin equivalent would be `ipconfig set em0 MANUAL 192.0.2.10 255.255.255.0`.
That does not work either: the ported `ipconfig` currently ships **two**
subcommands, `getifaddr` and `ifcount`. Apple's has around 25, including `set`;
the rest grow in as the MIG interface does.

And `ipconfigd` itself has no configuration file, no preferences plist, and no
per-interface opt-out. Its rule is simple: **every non-loopback interface whose
link comes up gets DHCP.** It will even bring an administratively-down interface
up so its link can negotiate — so you cannot dodge it by leaving an interface
down.

That last point is what makes this awkward. Configuring an address by hand does
not tell `ipconfigd` anything, and the next link event hands that interface to a
DHCP worker which overwrites your address, your default route, and
`/etc/resolv.conf`.

## The workaround

The only lever available today is the `ipconfigd` launchd job itself.

> **This disables DHCP for the whole machine, not one interface.** If you also
> use Wi-Fi, or any other interface that expects DHCP, it stops working too.
> There is no per-interface exclusion.

### 1. Stop ipconfigd

```sh
launchctl unload -w /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
```

`-w` persists the change, so it stays unloaded across reboots.

### 2. Configure the interface

```sh
ifconfig em0 inet 192.0.2.10 netmask 255.255.255.0
route add default 192.0.2.1
```

Substitute your interface, address, mask and gateway. `ifconfig` here is
FreeBSD's, and works exactly as it does on FreeBSD.

### 3. Set DNS

```sh
cat > /etc/resolv.conf <<'RESOLV'
nameserver 192.0.2.1
nameserver 9.9.9.9
RESOLV
```

With `ipconfigd` stopped, nothing rewrites this file any more — it had been
regenerating it on every lease.

### 4. Verify

```sh
ifconfig em0
netstat -rn
ping -c3 192.0.2.1        # the gateway
ping -c3 9.9.9.9          # off-network
host nextbsd.org          # DNS
```

### 5. Make it survive reboot

Steps 2 and 3 last until the next boot. To persist them, write a launchd job that
replays them. Save as
`/Local/Library/LaunchDaemons/org.local.staticnet.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>org.local.staticnet</string>

    <key>ProgramArguments</key>
    <array>
        <string>/bin/sh</string>
        <string>/Local/Library/Scripts/staticnet.sh</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <false/>

    <key>StandardOutPath</key>
    <string>/var/log/staticnet.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/staticnet.log</string>
</dict>
</plist>
```

`KeepAlive` is **false** here on purpose: this job runs a script that exits, and
launchd would otherwise restart it forever. That is the opposite of the usual
advice for daemons — see the foreground note in
[Service Management with launchd](Service-Management-with-launchd).

And `/Local/Library/Scripts/staticnet.sh`:

```sh
#!/bin/sh
ifconfig em0 inet 192.0.2.10 netmask 255.255.255.0
route add default 192.0.2.1
cat > /etc/resolv.conf <<RESOLV
nameserver 192.0.2.1
RESOLV
```

Then:

```sh
chmod 755 /Local/Library/Scripts/staticnet.sh
chown root:wheel /Local/Library/LaunchDaemons/org.local.staticnet.plist
chmod 644 /Local/Library/LaunchDaemons/org.local.staticnet.plist
launchctl load -w /Local/Library/LaunchDaemons/org.local.staticnet.plist
```

## Going back to DHCP

```sh
launchctl unload -w /Local/Library/LaunchDaemons/org.local.staticnet.plist
launchctl load   -w /System/Library/LaunchDaemons/com.apple.IPConfiguration.plist
```

Reboot, or flap the link, and `ipconfigd` takes the interface back.

## A temporary address, without any of this

If you only need an address for the current session — a quick test, a one-off
copy — plain `ifconfig` works and you can leave `ipconfigd` running:

```sh
ifconfig em0 inet 192.0.2.10 netmask 255.255.255.0
```

Understand what you have: `ipconfigd` still owns that interface, and the next
link event or reboot starts a DHCP worker that overwrites the address, the
default route and `/etc/resolv.conf`. Fine for ten minutes, not for a server.

## See also

- **[Service Management with launchd](Service-Management-with-launchd)** — loading, unloading, writing job plists
- **[Command Reference](Command-Reference)** — `ipconfig` and the networking tools
- **[Wireless Networking](Wireless-Networking)** — Wi-Fi, which also depends on `ipconfigd`
