Bluetooth on NextBSD is owned by **`bluetoothd(8)`**, a daemon launchd starts at
boot. You drive it with **`bluetooth(8)`**, and you do not run `bluetoothd` by
hand. They are the only two Bluetooth programs on the system: pairing, the HID
host for keyboards and mice, headphone audio, firmware loading and the
diagnostics all live in them.

`bluetooth` is a pure-C Mach client — it looks up the `org.nextbsd.bluetooth`
Mach service and issues MIG RPCs. It links neither CoreFoundation nor
SystemConfiguration, and it is the supported way to drive Bluetooth.

## How it works

**Bluetooth is on by default, and it remembers.** `bluetoothd` starts at boot as
the launchd job `org.nextbsd.bluetoothd` and powers every controller on as it
arrives. If you turn Bluetooth off, that choice is saved and applies to
controllers that arrive later too, until you turn it back on.

`bluetoothd` doesn't search for hardware. It waits to be told about it, the
same way `wland` waits for Wi-Fi radios:

1. When a USB Bluetooth controller is matched, its driver kext (`NgUbt.kext`)
   publishes an **`IOBluetoothHostController`** entry in the IOKit registry, and
   retires it when the controller goes away.
2. `bluetoothd` holds IOKit matching notifications for that class. When an entry
   appears, it loads the rest of the kernel Bluetooth stack (the first time
   only), initialises the controller, names it after the computer, and powers
   it on.
3. Paired devices then **reconnect on their own**, before anyone logs in. A
   paired keyboard works at the login window and on the console.

**Intel and Realtek USB controllers need firmware** before they can work; until
they get it they are just a USB device. `bluetoothd` spots them, loads the
firmware itself from
`/System/Library/Extensions/NgUbt.kext/Contents/Resources/firmware`, and resets
the device so that it comes back as a controller. There is nothing to install
and no separate loader to run. `bluetooth status` shows what the firmware loader
did.

To see which controllers the system knows about:

```sh
ioreg -l -c IOBluetoothHostController
```

**With no Bluetooth hardware,** `bluetoothd` logs one line and sits idle: no
polling, no kexts loaded beyond the driver. Plugging in a supported USB adapter
later brings it up without restarting anything.

## Everyday use

```sh
bluetooth scan
bluetooth pair <device>
bluetooth status
```

That is the whole workflow. Paired devices are remembered and reconnect by
themselves from then on. A worked example — a mouse, a keyboard and a pair of
headphones:

```
# bluetooth scan
scanning for 10 seconds...
ADDRESS                   NAME          CLASS       LINK    SIGNAL      PAIRED
F4:73:35:12:34:56/random  Desk Mouse    mouse       LE      ***  -58    no
C8:2E:47:11:22:33/random  Desk Keyboard keyboard    LE      **   -64    no
B8:D5:0B:12:34:56         Headphones    headphones  BR/EDR  ***  -55    no

# bluetooth pair "desk mouse"
pairing with F4:73:35:12:34:56/random...
paired with F4:73:35:12:34:56/random

# bluetooth pair "desk keyboard"
pairing with C8:2E:47:11:22:33/random...
Type 123456 on C8:2E:47:11:22:33/random, then press Enter on it
paired with C8:2E:47:11:22:33/random

# bluetooth pair headphones
pairing with B8:D5:0B:12:34:56...
paired with B8:D5:0B:12:34:56

# bluetooth status
state:         active
power:         on
discoverable:  off
auto-connect:  on
paired:        3
connected:     Desk Mouse F4:73:35:12:34:56/random (HOGP)
connected:     Desk Keyboard C8:2E:47:11:22:33/random (HOGP)
connected:     Headphones B8:D5:0B:12:34:56 (A2DPSink,AVRCP,HFP)

controller:    ubt0
  transport:   USB 8087:0a2b
  state:       on
  address:     A4:34:D9:01:02:03
  name:        nextbsd
  powered:     on
  discoverable: off
  features:    SSP LE EIR
```

**Put the device in pairing mode before you scan for it.** A scan finds Classic
(BR/EDR) and LE devices together; LE devices with a random address carry a
`/random` suffix.

**Naming a device.** Wherever a command takes a device you can give its address
(`AA:BB:CC:DD:EE:FF`; the `/random` suffix may be left off) or the start of its
name, ignoring case. Names are looked up among paired devices first, then among
what the last scan found, and must match exactly one device. Quote names with
spaces.

Most commands also take an optional trailing controller, such as `ubt0`; omit it
and `bluetooth` acts on the first controller, which on most machines is the only
one.

### Commands

| Command | Does |
|---|---|
| `bluetooth status` | Daemon state, saved policy, paired count, firmware, connected devices with their profiles, and each controller |
| `bluetooth power on\|off [node]` | Power controllers on or off, and remember it. Off disconnects every device |
| `bluetooth scan [-t seconds] [node]` | Discover nearby devices (default 10 s, at most 60) |
| `bluetooth list` | The paired devices: address, name, class, link, auto-connect, connection state, profiles |
| `bluetooth pair <device> [pin]` | Pair, answering any question on the terminal |
| `bluetooth confirm <device> yes\|no\|passkey\|pin` | Answer a pairing prompt from another terminal or a script |
| `bluetooth connect <device>` | Connect a paired device and wait (up to 30 s) |
| `bluetooth disconnect <device>` | Disconnect a device |
| `bluetooth unpair <device>` | Forget a device: its keys, its entry, and its link |
| `bluetooth device <device>` | One device's name, class, pairing, link, controller, signal and profiles |
| `bluetooth autoconnect <device> on\|off` | Whether a paired device is reconnected when a controller powers up |
| `bluetooth discoverable on\|off [-t seconds] [node]` | Let other devices find this computer |

`connect` is rarely needed: paired devices normally reconnect by themselves, and
it is there for when one has not. **`disconnect` is not permanent for keyboards
and mice** — they come back at the next key press or movement. Use `unpair` to
stop that.

`discoverable on` is saved and survives a reboot; `discoverable on -t 120` turns
itself off after two minutes and is not saved.

### Pairing prompts

Pairing is always started from this machine. A pairing a remote device tries to
start is refused and logged, and an incoming connection from a device that is
not paired is dropped.

What `pair` asks depends on the device:

| Device | What happens |
|---|---|
| Mouse, headphones, speaker (nothing to compare) | No question. Running `pair` was the yes. |
| Keyboard | `pair` prints a six-digit passkey. Type it on the keyboard, then press Enter **on the keyboard**. |
| Device with a display | `pair` shows a number; answer `yes` if the device shows the same one. Or the device shows a passkey for you to type at the prompt. |
| Old (legacy) device with a PIN | `pair` asks for the PIN, or give it on the command line: `bluetooth pair <device> 0000` |

Ctrl-C refuses the pairing. **A prompt not answered within 60 seconds fails the
pairing** — run `pair` again.

Without a terminal, or with `--no-prompt`, `pair` doesn't ask. It prints one
line and exits with status 3, and you answer with `confirm`:

```
$ bluetooth pair 00:1B:66:AA:BB:CC --no-prompt
address=00:1B:66:AA:BB:CC method=numeric-comparison passkey=482913 expires=59
$ echo $?
3
$ bluetooth confirm 00:1B:66:AA:BB:CC yes
```

`method` is one of `numeric-comparison`, `passkey-entry`, `passkey-display` or
`pin`. For `passkey-display` there is nothing to answer: type the passkey on the
device and the pairing finishes on its own.

### Auto-connect

Every paired device is reconnected when a controller powers up — at boot,
after `bluetooth power on`, or when a USB adapter is plugged in — with no user
action and whether or not anyone is logged in. Turn it off for one device:

```sh
bluetooth autoconnect headphones off
```

Keyboards and mice that reconnect by themselves are left to do so: after the
first session, `bluetoothd` just listens for them. A paired LE keyboard or mouse
is picked up the moment it advertises, while `bluetoothd` scans quietly in the
background.

## Keyboards and mice

Both Classic and LE keyboards and mice work, and they behave the same way. Most
recent ones are LE-only; `pair` picks Classic or LE from what the scan saw, so
there is nothing to choose.

- **A mouse pairs with no question.** It works as soon as `pair` returns.
- **A keyboard asks for a passkey.** `pair` prints six digits; type them on the
  keyboard and press its Enter key.
- **They appear to the system as ordinary HID devices,** like a USB keyboard or
  mouse. Keyboard LEDs (Caps Lock and so on) work. Keyboards reach the console
  and the login window as well as your session.
- **They reconnect on their own** after a reboot, before login. A keyboard that
  has gone to sleep comes back at its next key press.
- **When one disconnects,** any key it was holding down is released.

## Headphones

When paired headphones or a speaker connect, `bluetoothd` starts a mixer for them
and they appear as a sound device:

| Device | What |
|---|---|
| `/dev/dsp.btN` | The headset's own device, one per headset (`/dev/dsp.bt0`, ...) |
| `/dev/dsp` | Also goes to the first headset that connects, while `AutoSwitchAudio` is on (the default). The normal system device comes back when the headset goes. |

So programs that play to the default device play to the headphones as soon as
they connect. `bluetooth audio` shows what is playing where:

```sh
bluetooth audio                         # audio preferences, and every device with audio now
bluetooth audio headphones volume 90    # set the headset's volume, 0-127
bluetooth audio headphones off          # don't play to this headset (on by default)
bluetooth audio autoswitch off          # headsets that connect no longer take /dev/dsp
```

`autoswitch` applies to the next headset that connects.

**Media keys work.** The headset's play, pause, stop, next, previous, volume,
mute, fast-forward and rewind buttons arrive as ordinary media keys. Volume
changes on the headset are followed, and `bluetooth audio <device> volume` sets
it from this side.

### The microphone: calls and video meetings

Headphones play in stereo (A2DP), which has no microphone. For a call, switch the
headset to the Hands-Free Profile **before the call starts**:

```sh
bluetooth audio headphones hfp
bluetooth audio                  # shows when the microphone is on
```

Now the same `/dev/dsp.btN` (and `/dev/dsp`, if the headset owns it) records
from the headset's microphone as well as playing to it. Programs don't need to
reopen anything.

**It is not automatic.** Starting to record from `/dev/dsp` does not switch the
headset by itself. Run `hfp` first, or the program records nothing from the
headset.

Speech is wide band (mSBC) when the headset and controller allow it, and
narrowband (CVSD) otherwise. **If the microphone or playback sounds garbled,**
hold the headset to narrowband:

```sh
bluetooth audio headphones hfp cvsd
```

Playback on HFP is speech quality. When the call is over, go back to stereo:

```sh
bluetooth audio headphones a2dp
```

The headset also returns to stereo by itself when it hangs up or disconnects.

### Being a speaker (A2DP sink)

This machine can also be a Bluetooth speaker, so a phone can play through it.
It is **off by default**, since it advertises the machine to everything nearby:

```sh
bluetooth audio sink on
```

The phone's audio plays to `/dev/dsp`, one stream at a time. Pair the phone from
this machine first, as with any other device.

## Where state lives

### Live state: `scutil`

`bluetoothd` publishes what it is doing in the dynamic store:

| Key | What |
|---|---|
| `State:/Bluetooth` | The daemon: `State` (`Idle`, `Active` or `NoIORegistry`), adapters, paired devices and the policy settings |
| `State:/Bluetooth/Adapter/<node>` | One controller: address, name, transport, USB IDs, powered, discoverable, scanning |
| `State:/Bluetooth/Device/<addr>` | One paired or connected device: name, class, controller, connected, profiles, signal |
| `State:/Bluetooth/Device/<addr>/Audio` | A device's audio: role, route (`A2DP` or `HFP`), codec, volume, microphone, battery |
| `State:/Bluetooth/Adapter/<node>/A2DPSink` | The speaker role: enabled, and the phone playing |
| `State:/Bluetooth/Pairing/<addr>` | A pairing prompt waiting for an answer |
| `State:/Bluetooth/Firmware/<ugen>` | A firmware download |

```sh
echo 'list State:/Bluetooth.*' | scutil
echo 'show State:/Bluetooth' | scutil
echo 'show State:/Bluetooth/Device/B8:D5:0B:12:34:56/Audio' | scutil
```

Each change is also announced with `notify_post(3)` on
`org.nextbsd.bluetooth.adapter`, `.scan`, `.pairing`, `.device`, `.firmware` and
`.audio`.

### Saved settings: the plists

Two files in `/Local/Library/Preferences/SystemConfiguration`:

| File | What |
|---|---|
| `org.nextbsd.Bluetooth.plist` | Mode 0644. The policy and the paired devices. |
| `org.nextbsd.Bluetooth.keys.plist` | Mode 0600, root only. The link keys (Classic) and LE keys. |

The policy keys, each set by a `bluetooth` command:

| Key | Default | Set with |
|---|---|---|
| `ControllerPowerState` | on (missing means on) | `bluetooth power` |
| `DiscoverableState` | off | `bluetooth discoverable` |
| `AutoConnect` | on | — |
| `AutoSwitchAudio` | on | `bluetooth audio autoswitch` |
| `A2DPSink` | off | `bluetooth audio sink` |

`PairedDevices` holds one dictionary per device, keyed by its address
(`aa-bb-cc-dd-ee-ff`), with its name, class, profiles, the cached HID descriptor
that lets a keyboard reconnect without a service query, and its per-device
`AutoConnect` and `Audio` switches.

A missing or corrupt file reads as empty; `bluetoothd` never fails to start
because of it.

> **Keys are stored in plaintext.** The keys file is root-owned and mode 0600,
> but it is not a keychain — the same as Wi-Fi passphrases. It is a file of its
> own so that a keychain can replace it later.

### Logs

The log is at **`/var/log/bluetoothd.stderr`**. Hands-free lines carry the
`bluetoothd[hfp]` and `bluetoothd[sco]` prefixes. Key bytes are never logged.

## Troubleshooting

### Diagnostics

`bluetooth` carries the diagnostics too; there is no separate HCI or L2CAP tool.

**`bluetooth info`** — what the controller says about itself, and its open links:

```
# bluetooth info
controller:    ubt0
address:       A4:34:D9:01:02:03
manufacturer:  Intel 2
HCI version:   4.2 (0x08) revision 0x0100
LMP version:   4.2 (0x08) subversion 0x0100
features:      bf fe 0f fe db ff 7b 87 (SSP, LE, EIR)
ACL buffers:   4 x 1021 bytes
SCO buffers:   6 x 96 bytes
LE buffers:    shared with ACL
free credits:  1 command, 4 ACL, 6 SCO
commands:      58 sent, 61 events received
ACL packets:   1204 in, 37 out
SCO packets:   0 in, 0 out
bytes:         14212 in, 702 out

ADDRESS                   LINK HANDLE ROLE     ENCRYPTED MODE   PENDING
F4:73:35:12:34:56/random  LE   0x0040 central  yes       active 0
```

**`bluetooth ping`** — L2CAP echo to a Classic device, paired or not. The first
round trip is slow because the device is paged first. LE has no echo, so LE
devices cannot be pinged.

```
# bluetooth ping -c 3 headphones
L2CAP echo to B8:D5:0B:12:34:56, 44 bytes of data
44 bytes from B8:D5:0B:12:34:56 seq=1 time=1342.118 ms
44 bytes from B8:D5:0B:12:34:56 seq=2 time=21.402 ms
44 bytes from B8:D5:0B:12:34:56 seq=3 time=19.877 ms
--- B8:D5:0B:12:34:56 ---
3 sent, 3 received, round trip min/avg/max 19.877/461.132/1342.118 ms
```

`-c` sets the count (default 5; 0 runs until Ctrl-C), `-s` the payload size
(default 44, at most 668), `-i` the interval in seconds.

**`bluetooth sdp`** (or `browse`) — every service record a Classic device offers,
paired or not, with the well-known names filled in:

```
$ bluetooth sdp 00:1B:66:AA:BB:CC
record 0x00010001: AudioSink
  0x0000 ServiceRecordHandle: 0x00010001
  0x0001 ServiceClassIDList: { 0x110b (AudioSink) }
```

For controller debugging, root can send one raw HCI command with
`bluetooth hci [-n node] ogf ocf [byte ...]` (hexadecimal, multi-byte values
least significant byte first). `bluetoothd` is not told what such a command
changes.

### When something is wrong

| Message | Means |
|---|---|
| `cannot reach org.nextbsd.bluetooth — is bluetoothd running?` | `bluetoothd` is not running. Check `launchctl list \| grep bluetoothd` and `/var/log/bluetoothd.stderr`. |
| `no Bluetooth adapters` | No controller is present, or none is up yet. `bluetooth status` shows whether firmware is still loading. |
| `adapter is powered off` | Turn it on with `bluetooth power on`. |
| `no device called ...` | The name matches no paired device and nothing the last scan found. Put the device in pairing mode and scan again, or give its address. |
| `... matches more than one device` | Give more of the name, or the address. |
| `only root can send raw HCI commands` | Run `hci` as root. |
| `the controller did not answer` | A raw HCI command got no answer within 5 seconds. |

`bluetooth` exits 0 on success, 1 on an error (including when `bluetoothd`
cannot be reached), 2 on a usage error, and 3 when `pair` needs an answer it was
told not to ask for.

If `State:/Bluetooth` says `NoIORegistry`, the kernel has no `/dev/ioregistry`,
so `bluetoothd` cannot see any controller. It stays up to answer `bluetooth` but
can do nothing else.

## Files

| Path | What |
|---|---|
| `/usr/sbin/bluetoothd` | The daemon |
| `/usr/sbin/bluetooth` | The command |
| `/System/Library/LaunchDaemons/org.nextbsd.bluetoothd.plist` | Its launchd job |
| `/var/log/bluetoothd.stderr` | The log |
| `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.Bluetooth.plist` | Policy and paired devices |
| `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.Bluetooth.keys.plist` | Pairing keys (root only) |
| `/System/Library/Extensions/NgUbt.kext/Contents/Resources/firmware` | Intel and Realtek controller firmware |

## Current limits

- **The microphone has to be switched on by hand** with `bluetooth audio
  <device> hfp` before a call; recording from `/dev/dsp` doesn't switch the
  headset by itself.
- **A headset needs stereo audio to get a microphone.** One without A2DP, or
  with its audio switched off (`bluetooth audio <device> off`), gets no
  microphone.
- **There are no phone calls.** Hands-free is there for the microphone; the
  headset is told there is service and no call.
- **Pairing can only be started from this machine.** A device that tries to
  pair with it is refused.
- **The speaker role plays one stream at a time.**
- **No networking or serial over Bluetooth** (PAN, RFCOMM serial ports).
- **`bluetooth hci` shows only the event that answers the command,** not the
  events a command answered by Command Status produces later, such as an
  inquiry's results.
- **While `ping`, `sdp` or `hci` waits** on a device or the controller, other
  `bluetooth` commands wait behind it.

Bluetooth is tracked in the
[E16 Bluetooth epic](https://github.com/nextbsd/nextbsd/issues/473).

## See also

- **[Wireless Networking](Wireless-Networking)** — the same daemon-and-CLI shape for Wi-Fi
- **[Hardware Support](Hardware-Support)** — driver kexts and how they load
- **[Service Management with launchd](Service-Management-with-launchd)** — `org.nextbsd.bluetoothd` and the other jobs
- `bluetooth(8)`, `bluetoothd(8)`, `scutil(8)`, `ioreg(8)`, `virtual_oss(8)`
