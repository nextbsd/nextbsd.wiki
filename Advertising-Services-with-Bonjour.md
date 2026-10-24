A machine running NextBSD answers to `<name>.local` as soon as
`mDNSResponder` is up. It also publishes a `_device-info._tcp` record carrying
its hardware model, as a Mac does. But that only advertises the *host*. Advertising a
*service*, so that it turns up in `dns-sd -B` or any Bonjour browser,
normally means writing code: a DNS-SD registration lives only as long as the
process that made it.

NextBSD's `mDNSResponder` reads **static service files** instead. You drop a
property list into one directory, and the daemon holds the registration for
you. No code, no daemon of your own, no restart.

## The directory

```
/Local/Library/Preferences/mDNSResponder/Services/<anything>.plist
```

It does not exist on a fresh install — create it yourself:

```sh
mkdir -p /Local/Library/Preferences/mDNSResponder/Services
```

One file describes one service. The filename is yours to choose; only the
`.plist` extension matters. See **[Filesystem Layout](Filesystem-Layout)** for
why this is `/Local/Library` rather than `/Library`.

If you have used Avahi on Linux, this is the same idea as
`/etc/avahi/services`.

## The keys

The file is an XML property list with a dictionary at the top level.

| Key | Type | Required | Meaning |
|---|---|---|---|
| `Name` | string | **yes** | The instance name people see. Up to 62 characters, spaces and punctuation allowed. |
| `Type` | string | **yes** | The service type, `_name._tcp` or `_name._udp`. A trailing dot is optional. |
| `Port` | integer | **yes** | 1–65535. An `<integer>`, not a `<string>`. |
| `Domain` | string | no | Defaults to `local.` |
| `Host` | string | no | Target host. Defaults to this machine. |
| `TXT` | dict | no | String keys and string values, published as `key=value`. |

`Name` is a display name, not a hostname — "Joe's NextBSD Box" is fine.

## Worked example: ssh and sftp

`sshd` is enabled by default on NextBSD and listening on port 22, but nothing
announces it. Two files fix that. The service types are the ones Apple and
OpenSSH use, so browsers that look for them — `dns-sd -B`, Cyberduck,
Transmit, most SFTP clients with a "Bonjour" or "Local network" pane — will
find the machine without anyone typing an address.

Create `ssh.plist`:

```sh
cat > /Local/Library/Preferences/mDNSResponder/Services/ssh.plist <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Name</key>
	<string>NextBSD</string>
	<key>Type</key>
	<string>_ssh._tcp</string>
	<key>Port</key>
	<integer>22</integer>
</dict>
</plist>
PLIST
```

And `sftp.plist`:

```sh
cat > /Local/Library/Preferences/mDNSResponder/Services/sftp.plist <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Name</key>
	<string>NextBSD</string>
	<key>Type</key>
	<string>_sftp-ssh._tcp</string>
	<key>Port</key>
	<integer>22</integer>
</dict>
</plist>
PLIST
```

Both are port 22 and both are `_tcp`, because SFTP is a subsystem of the same
`sshd`. Two service types, one daemon — which is exactly how Darwin advertises
Remote Login.

That is the whole procedure. The daemon notices the new files within a second
or two; there is nothing to reload.

## Checking that it worked

Browse from the machine itself, or from any other machine on the network:

```sh
dns-sd -B _ssh._tcp              # should list an instance named NextBSD
dns-sd -B _sftp-ssh._tcp
```

Resolve one to see the host, port and any TXT values:

```sh
dns-sd -L NextBSD _ssh._tcp local
```

Both commands run until interrupted, so quit them with Ctrl-C. An instance
appearing in `dns-sd -B` from a *second* machine is the real confirmation;
browsing from the same host only proves the daemon accepted the file.

## How the daemon keeps up

`mDNSResponder` registers every file in the directory when it starts, then
watches the directory with `kqueue(2)` and keeps the live set in step:

| You do this | The daemon does this |
|---|---|
| Add a file | Registers the service |
| Remove a file | Deregisters the service |
| Change a file | Deregisters and re-registers it |

So editing a service file is enough; `launchctl unload`/`load` on
`com.apple.mDNSResponder` is never needed for this. Files whose names begin
with a dot, files not ending in `.plist`, and anything that is not a regular
file are ignored, which means your editor's backup and swap files are
harmless.

Two smaller details worth knowing. A file is capped at 64 KiB. And if the
directory does not exist when the daemon starts, it retries every 30 seconds,
so creating the directory later works without a restart.

## Adding TXT records

Many service types carry metadata in TXT records. `_http._tcp` uses a `path`
key, for example:

```xml
	<key>Type</key>
	<string>_http._tcp</string>
	<key>Port</key>
	<integer>8080</integer>
	<key>TXT</key>
	<dict>
		<key>path</key>
		<string>/status</string>
	</dict>
```

Every value must be a string, including numbers and booleans. The whole TXT
record is limited to 264 bytes, counting the keys, the `=` signs and a length
byte per entry.

## When nothing shows up

A malformed file is skipped, never fatal, and always logged. The log messages
are prefixed `MDNS-STATIC`:

```sh
syslog -k Sender mDNSResponder | grep MDNS-STATIC
syslog -F bsd | grep MDNS-STATIC          # if the first turns up nothing
```

The usual causes, in the order they bite people:

- **`Port` written as a `<string>`.** It must be `<integer>`.
- **`Type` missing its transport.** `_ssh` is rejected; `_ssh._tcp` is right.
- **The plist is not well formed.** A missing `</plist>` is the classic one.
  The parser rejects the file whole.
- **`Name` too long.** The limit is 62 characters.

A file that was rejected is reported once and then left alone until it
changes, so fix the file and the daemon will pick it up on its own. If the
service registers but peers cannot reach it, that is a firewall or a
not-actually-listening service, not Bonjour — check with `sockstat -l` first.

## What this does not do

These files are an *announcement*, nothing more. `mDNSResponder` does not
start the service, does not check that anything is listening on the port, and
will keep advertising a service whose daemon has died. Keep the file and the
service in step yourself, and remove the file when you disable the service.

This also differs from Darwin, where the advertisement is a property of the
launchd job — Apple's `ssh.plist` carries
`Sockets` → `Listeners` → `Bonjour` = `["ssh", "sftp-ssh"]`, so the
announcement appears and disappears with Remote Login. NextBSD's `launchd`
accepts that key but nothing acts on it yet, and its `sshd` runs standalone
rather than socket-activated
([nextbsd#164](https://github.com/nextbsd/nextbsd/issues/164)). Static
service files are the supported mechanism today, and they were added for
`dscli promote`, which has to announce a directory server and then exit
([nextbsd-userland#250](https://github.com/nextbsd/nextbsd-userland/issues/250)).

## See also

- **[Service Management with launchd](Service-Management-with-launchd)** — enabling and disabling `sshd` itself
- **[Setting the Hostname](Setting-the-Hostname)** — what decides the `.local` name being advertised
- **[Filesystem Layout](Filesystem-Layout)** — the `/Local/Library` domain
- **[Command Reference](Command-Reference)** — `dns-sd` and the rest of the Darwin tools
- `dns-sd(1)`, `mDNSResponder(8)`
