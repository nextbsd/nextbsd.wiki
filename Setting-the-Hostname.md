NextBSD has **no `hostname=` line in `rc.conf`**, because there is no `rc.conf`.
`hostnamed`, a launchd daemon that ports Apple's hostname logic, chooses the
hostname at every boot. To override it, use `scutil`, exactly as you would on a
Mac:

```sh
sudo scutil --set ComputerName nextbsd
```

The new name is saved at once and lasts across reboots. **For now, reboot to
put it into effect.** The running system, including `hostname` and the Bonjour
`.local` name, keeps the old name until then ([nextbsd-userland#433](https://github.com/nextbsd/nextbsd-userland/issues/433)).

## How the name is chosen

`hostnamed` runs as `com.apple.hostnamed` under launchd. It works down a fixed
list of sources and uses the first one that gives a name:

| # | Tier | Source |
|---|---|---|
| 1 | **System preferences** | `HostName`, or else `ComputerName`, as set with `scutil --set` |
| 2 | DHCP | Option 12 (host name) from the primary service's lease |
| 3 | Reverse DNS | The PTR record for the primary IP address |
| 4 | Bonjour | The mDNS `LocalHostName` |
| 5 | Synthesised | A slug derived from the machine's identity, e.g. `virt-10-0` |

A fresh install has no preferences, so an unconfigured machine gets its name from
tier 2, 3 or 5. That is why a VM often boots with a name nobody chose. A name
set in tier 1 always wins, and it is the supported way to choose your own.

`hostnamed` also follows changes after boot. If the DHCP lease or the primary
interface changes, it works through the list again.

## The three names

macOS keeps three separate names, and so does NextBSD:

| Name | What it is | Example |
|---|---|---|
| **`ComputerName`** | The friendly name. It is used for the other two when they are not set. | `nextbsd` |
| **`HostName`** | What `hostname(1)` and `gethostname(3)` return. It can be fully qualified. | `build01.example.com` |
| **`LocalHostName`** | The Bonjour name, which becomes `<name>.local`. It cannot contain dots. | `build01` |

Most people only set `ComputerName`, which names everything. Set the other two
when they need to be different:

```sh
sudo scutil --set ComputerName  nextbsd
sudo scutil --set HostName      build01.example.com   # hostname(1) only
sudo scutil --set LocalHostName build01               # build01.local only
```

You can read each one back. A name that was never set reports `not set`:

```sh
scutil --get ComputerName
scutil --get HostName
scutil --get LocalHostName
hostname                       # what the kernel has now
```

## Reverting to the default

Set a name to the empty string to clear it:

```sh
sudo scutil --set HostName ""
sudo scutil --set LocalHostName ""
sudo scutil --set ComputerName ""
```

When all three are clear, the machine goes back down the list to its DHCP, PTR
or synthesised name.

## Where it is stored

`scutil` writes the names to the system preferences file, using the same layout
macOS uses:

```
/Local/Library/Preferences/SystemConfiguration/preferences.plist
```

`ComputerName` and `HostName` are at the preference path `/System/System`, and
`LocalHostName` is at `/System/Network/HostNames`. The same file holds
persistent network settings. See
**[Network Configuration](Network-Configuration)**. `scutil` changes only the
keys it sets and leaves everything else in the file alone.

### Writing the file by hand

You can still write the file yourself, which is useful for preparing an image.
This sets `ComputerName` to `nextbsd`:

```sh
sudo mkdir -p /Local/Library/Preferences/SystemConfiguration
sudo tee /Local/Library/Preferences/SystemConfiguration/preferences.plist >/dev/null <<'PLIST'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>System</key>
	<dict>
		<key>System</key>
		<dict>
			<key>ComputerName</key>
			<string>nextbsd</string>
			<key>ComputerNameEncoding</key>
			<integer>0</integer>
		</dict>
	</dict>
</dict>
</plist>
PLIST
sudo chmod 644 /Local/Library/Preferences/SystemConfiguration/preferences.plist
```

The running system does not see a change made this way. `hostnamed` is told
about changes made through the preferences API (which is what `scutil` uses),
but not about edits to the file itself. Reboot, or restart the daemon:

```sh
sudo launchctl unload /System/Library/LaunchDaemons/com.apple.hostnamed.plist
sudo launchctl load   /System/Library/LaunchDaemons/com.apple.hostnamed.plist
```

### About that nesting

The doubled `System` key is not a typo. Preferences are addressed by *path*, and
the hostname lives at the path `/System/System`, which on disk is a `System`
dictionary inside a `System` dictionary. `ComputerNameEncoding` is `0`, the value
of `kCFStringEncodingUTF8`.

This is the same on-disk layout Darwin uses, so `scutil` writes exactly this
shape here and on a Mac. Only the directory differs
(`/Library/…` there, `/Local/Library/…` here, per
**[Filesystem Layout](Filesystem-Layout)**).

## Two things to expect

**Your Bonjour name changes with it**, unless you have set `LocalHostName`
separately. `hostnamed` publishes the new name to `mDNSResponder` as well, so
after the reboot the machine stops answering to `oldname.local` and answers to
`nextbsd.local` instead. If you are working over
SSH, reconnect after the reboot with `ssh admin@nextbsd.local`. The old name
no longer resolves.

**The configured name is in place from early in boot.** The boot-time hostname
reads your preferences file, so the console getty banner and anything else that
samples the hostname early show the configured name, not a synthesised one
(fixed in [nextbsd-userland#66](https://github.com/nextbsd/nextbsd-userland/issues/66)
and [#325](https://github.com/nextbsd/nextbsd/issues/325)).

## See also

- **[Filesystem Layout](Filesystem-Layout)** — why this is `/Local/Library`, not `/Library`
- **[Network Configuration](Network-Configuration)** — addresses, DNS and the rest of `preferences.plist`
- **[Service Management with launchd](Service-Management-with-launchd)** — `launchctl load` / `unload`
- **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)** — advertising services under that `.local` name
- **[Command Reference](Command-Reference)** — the rest of the Darwin-derived tools
- `scutil(8)`, `hostname(1)`, `configd(8)`, `mDNSResponder(8)`
