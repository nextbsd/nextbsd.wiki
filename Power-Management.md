Power management on NextBSD works the way it does on a Mac. Two pieces do the
work. The kernel's **`IOPMrootDomain`** runs every sleep and wake. **`powerd`**
is Apple's power management daemon, and it decides when they happen. You drive
it with Apple's commands: **`pmset(1)`** for settings, battery state, schedules
and logs, **`caffeinate(8)`** to keep the machine awake, and `shutdown(8)`,
`reboot(8)` and `halt(8)` to stop the system.

Everything on this page is a command-line tool or a property list. The flags
are Darwin's, so a script written for a Mac runs here without editing.

## How it works

**`powerd` starts at boot and owns the policy.** launchd starts it as the job
`org.nextbsd.powerd`, from `/System/Library/CoreServices/powerd.bundle/powerd`,
where macOS keeps it too. It is not meant to be run by hand. It is built from
Apple's PowerManagement sources and serves Apple's two Mach services,
`com.apple.PowerManagement.control` and `com.apple.iokit.powerdxpc`. That means
programs that use `IOPMLib` and `IOPowerSources` talk to it unchanged.

```sh
launchctl list | grep powerd
```

**The kernel runs the sleep itself.** `IOPMrootDomain` is an entry in the IOKit
registry and a device, `/dev/iopmroot`. Every sleep request goes through it,
whatever started it: `pmset sleepnow`, the lid, the power button, idle sleep,
`acpiconf -s 3` or `zzz`. It does what xnu's root domain does:

1. Tell every registered process the system is about to sleep, and wait for
   each one to answer. `powerd` passes the message on to its own clients and
   holds the sleep until they answer, for up to 28 seconds.
2. Suspend (ACPI S3).
3. On wake, tell everyone the system is powering on again, and record why it
   woke.

An idle sleep first asks whether anyone objects, and a single objection
cancels it. A sleep you ask for can't be refused, only delayed while
processes answer.

**Batteries are IOKit entries.** The kernel publishes one `IOPMPowerSource`
entry for each ACPI battery while the battery is present. It refreshes the
entry when the embedded controller reports a change, and every 60 seconds. `powerd`
combines them into one internal battery, `InternalBattery-0`: with two
batteries, their capacities and currents are added together. A machine with
no battery has no entries, and `powerd` reports it as running on AC power.

## Battery and AC

```
$ pmset -g batt
Now drawing from 'Battery Power'
 -InternalBattery-0 (id=4653155)	84%; discharging; 3:12 remaining present: true
```

`pmset -g ps` is the same command. While on AC power the line says `charging`,
`charged`, `finishing charge` or `AC attached; not charging`. For about 16
seconds after the power source changes or the machine wakes, the time is
`(no estimate)` while `powerd` recalculates it. On a machine with no battery,
`pmset -g batt` prints only `Now drawing from 'AC Power'`.

`pmset -g pslog` keeps printing the state as it changes. It is useful for
catching a battery that suddenly drops from 30% to nothing.

The raw kernel view is in the registry. Each physical battery reports its own
capacities in mAh, a signed `Amperage` in mA (negative while discharging),
`Voltage`, `CycleCount`, `ExternalConnected`, `IsCharging`, `AtWarnLevel` and
`AtCriticalLevel`:

```sh
ioreg -l -c IOPMPowerSource
```

The same state is in the dynamic store, for scripts:

```sh
echo 'show State:/IOKit/PowerSources/InternalBattery-0' | scutil
```

| Key | What |
|---|---|
| `State:/IOKit/PowerSources/InternalBattery-0` | The internal battery: `Current Capacity` (%), `Power Source State` (`AC Power` or `Battery Power`), `Is Charging`, `Time to Empty`, `Time to Full Charge` (minutes, -1 while calculating) |
| `State:/IOKit/PowerAdapter` | Present while a battery machine is on AC power |
| `State:/IOKit/LowBatteryWarning` | 1 none, 2 early warning, 3 final warning |
| `State:/IOKit/PowerManagement/CurrentSettings` | The settings in effect |

A machine with no battery has no `PowerSources` or `PowerAdapter` key, as with a
Mac desktop.

**When the battery reaches its critical level** while the machine is running on
it, `powerd` puts the machine to sleep ("Low Power Sleep").

## Sleep

### Going to sleep

```sh
sudo pmset sleepnow              # sleep now
sudo shutdown -s now             # the same, through shutdown
sudo shutdown -s +15             # in 15 minutes, with the usual warnings
```

Both need root. **Closing the lid** sleeps the machine ("Clamshell Sleep"),
and opening it wakes the machine. The lid's state is in the root domain:

```sh
ioreg -n IOPMrootDomain | grep Clamshell
```

`AppleClamshellState` is true while the lid is closed. Machines without a lid
have no such property. Changes are also posted with `notify(3)` as
`com.apple.system.powermanagement.clamshellstate` (1 = closed).

**Machines that can't suspend** report `IOSleepSupported` as false in the root
domain. That includes arm64 machines and virtual machines without S3. On them
`pmset sleepnow` fails with `Unable to sleep system: error 0xe00002c7`, and the
lid, the power button and idle sleep never put them to sleep.

### The power button

What a press does depends on whether `powerd` is running:

| | Power button press |
|---|---|
| **`powerd` running** (normal) | Sleeps the machine ("Power Button Sleep"). A press within 3 seconds of a wake is ignored, so the press that woke the machine doesn't put it straight back to sleep. On a machine that can't suspend, the press is ignored. |
| **`powerd` not running** | The kernel's ACPI action applies: `hw.acpi.power_button_state`, normally `S5`, powers off. |

The same applies to the lid (`hw.acpi.lid_switch_state`) and the sleep button
(`hw.acpi.sleep_button_state`). While `powerd` runs, the kernel sets those three
sysctls to `NONE` and acts on `powerd`'s policy instead. When `powerd` exits,
the kernel restores them.

Every press also reaches userland as a key press: evdev `KEY_POWER` (or
`KEY_SLEEP`), from an `IOHIDDevice` entry. A window server can show a
restart, sleep or shut-down choice from it, as macOS does. Nothing in the base
system does that, so **to turn off a virtual machine, use `shutdown -p now`**
inside it. The hypervisor's ACPI power-off is a power button press, and
`powerd` ignores it on a machine that can't sleep.

### Idle sleep and display sleep

`powerd` keeps Apple's Energy Saver settings. Show them, and set them as root:

```sh
pmset -g                          # the settings in effect, and what overrides them
pmset -g custom                   # every power source's settings
sudo pmset -a displaysleep 15     # all power sources
sudo pmset -b sleep 5             # on battery only
sudo pmset -c sleep 0             # on AC: never idle-sleep
sudo pmset restoredefaults
```

`-a` is all power sources, `-b` battery, `-c` charger (AC) and `-u` UPS. Times are
in minutes, and 0 means never.

| Setting | AC | Battery | What |
|---|---|---|---|
| `displaysleep` | 10 | 2 | Minutes without input before the display goes off |
| `sleep` | 10 | 10 | Minutes without input before the system sleeps |
| `ttyskeepawake` | 1 | 1 | Active remote logins (`ssh`) hold off idle sleep while their terminals are in use |
| `lowpowermode` | 0 | 0 | Low Power Mode; see [CPU power](#cpu-power) |

Those are Apple's defaults for an Intel Mac. pmset drops settings this machine
can't honour, so `pmset -g` shows only the ones that apply. Changes are saved in
the system-wide `com.apple.PowerManagement` preferences under
`/Local/Library/Preferences`, and `powerd` picks them up straight away.

**Idle time comes from input.** The kernel's `IOHIDSystem` entry reports
`HIDIdleTime`, the nanoseconds since the last keyboard, mouse or touch input:

```sh
ioreg -n IOHIDSystem | grep HIDIdleTime
```

**It reads 0 until a program, normally the window server, has an input device
open.** A 0 means the user counts as active, so on a console-only machine
neither the display nor the system ever goes idle. When a window server is running,
`displaysleep` minutes without input turn the display off. Then `sleep` minutes
without input ask for an idle sleep, which any process can veto. Input after
the display has gone off turns it back on at once.

```sh
pmset displaysleepnow             # turn the display off now (any user)
```

### What the window server listens to

`powerd` doesn't blank the screen itself. It publishes the display state with
`notify(3)` as **`com.apple.iokit.hid.displayStatus`**: state 1 while the
display should be on, 0 once it should be off. A window server registers for
that name and turns the screen off and on to match, in place of its own
screen-saver and DPMS timers.

```sh
notifyutil -g com.apple.iokit.hid.displayStatus
```

## Keeping the machine awake: assertions

Programs hold off sleep with **power assertions**, as on macOS.
`caffeinate(8)` makes them from the command line:

```sh
caffeinate -i make -j8            # no idle sleep while the build runs
caffeinate -d mpv film.mkv        # no display sleep while watching
caffeinate -s ./backup.sh         # no system sleep while it runs (on AC)
caffeinate -i -t 3600             # for an hour, then exit
caffeinate -i -w 4242             # until process 4242 exits
```

| Flag | Assertion | Effect |
|---|---|---|
| `-i` (the default) | `PreventUserIdleSystemSleep` | No idle sleep |
| `-d` | `PreventUserIdleDisplaySleep` | No display sleep, and so no idle sleep either |
| `-s` | `PreventSystemSleep` | No idle sleep, held in the root domain; only on AC power |
| `-u` | `UserIsActive` | Counts as input: turns the display on, for 5 seconds unless `-t` is given |
| `-t seconds` | | Release after this long |
| `-w pid` | | Release when that process exits |

With a command, the assertion lasts as long as the command runs, and
`caffeinate` exits with the command's status. Without one, it lasts until you
press Ctrl-C. An assertion always dies with the process that made it.

Assertions hold off **idle** sleep. They don't stop a sleep you ask for:
`pmset sleepnow`, the lid or the power button still put the machine to sleep.

To see who is keeping the machine awake:

```
$ pmset -g assertions
```

This lists the assertion types in effect, with each process and assertion
name: `caffeinate` shows up as "caffeinate command-line tool". `pmset -g`
also notes which settings are being overridden, and by whom.

## Scheduled power events

`powerd` keeps a list of one-time and repeating events. Setting them needs
root.

```sh
sudo pmset schedule wake "11/04/26 07:30:00"
sudo pmset schedule sleep "11/03/26 23:00:00"
sudo pmset schedule shutdown "11/03/26 23:30:00" backup-script
sudo pmset schedule restart "11/04/26 03:00:00"
sudo pmset schedule poweron "11/04/26 07:00:00"
sudo pmset schedule cancel wake "11/04/26 07:30:00"
sudo pmset schedule cancelall

sudo pmset repeat wakeorpoweron MTWRF 07:00:00 sleep MTWRF 23:00:00
sudo pmset repeat cancel

pmset -g sched                    # everything scheduled
```

The date is `"MM/dd/yy HH:mm:ss"`, 24-hour local time, in quotes. The weekdays
are a subset of `MTWRFSU`. The optional last word in `schedule` records who
scheduled the event. `repeat` allows one power-on event (`wake`, `poweron` or
`wakeorpoweron`) and one power-off event (`sleep`, `shutdown` or `restart`).

- **`sleep`** asks the root domain to sleep, with the reason "Scheduled
  Sleep".
- **`shutdown`** and **`restart`** power off or reboot through launchd, as
  `shutdown -p` and `shutdown -r` do.
- **`wake`** sets the hardware clock's alarm. `powerd` arms the earliest
  wake time each time the machine goes to sleep, and the alarm wakes it.
- **`poweron`** sets the alarm when the machine powers off, so the machine
  turns itself back on.

The schedule is saved in
`/Local/Library/Preferences/SystemConfiguration/com.apple.AutoWake.plist`.

**How far ahead the alarm reaches.** `wake` and `poweron` use the PC's
real-time clock (RTC) alarm, and how far ahead it can be set depends on the
firmware:

| The firmware's RTC has | An alarm can be set up to |
|---|---|
| Only the time registers | 24 hours ahead |
| A day-of-month alarm (most Intel machines) | 28 days ahead |
| A month alarm as well | One year ahead |

An event further away than that is kept and listed, but no alarm is set for it.
The kernel logs `IOPMrootDomain: RTC alarm for <time> not set (error N)`.
Machines with no RTC alarm, including every arm64 machine, can't be woken or
powered on by a schedule. `sleep`, `shutdown` and `restart` events don't need
the alarm and work everywhere.

## Shutting down and restarting

NextBSD ships Apple's `reboot`, `halt` and `shutdown`. They ask launchd to stop
every job and then reboot or power off.

```sh
sudo shutdown -r now              # restart
sudo shutdown -h now              # power off
sudo shutdown -p now              # the same
sudo shutdown -r +30 "Back soon"  # in 30 minutes, warning logged-in users
sudo reboot
sudo halt                         # powers off
sudo poweroff                     # shutdown -p now
```

Two things work as on macOS rather than as on other BSDs:

- **`halt` and `shutdown -h` power the machine off.** They don't leave it at a
  halted prompt.
- **`shutdown` needs an action.** One of `-r` (reboot), `-h` or `-p` (power
  off), `-s` (sleep), `-c` (power cycle) or `-k` (log everyone out and block
  logins) is required. Plain `shutdown now` is a usage error.

`reboot -k kernel` boots another kernel once, through `/boot/nextboot.conf`. A
scheduled `shutdown` can be cancelled by killing it; it removes its
`/var/run/nologin` as it exits.

## CPU power

`powerd` sets the processor's energy/performance preference to match the
power source, as a Mac's platform plugin does. On Intel processors with
hardware P-states, it writes `dev.hwpstate_intel.N.epp` for every CPU. The
hardware then picks the frequency:

| Profile | EPP |
|---|---|
| AC power | 50 |
| Battery or UPS | 75 |
| Low Power Mode on | 100 (most power saving) |
| An assertion forcing full speed | 0 |

`powerd` sets it again at every power-source change, and the kernel keeps it
across sleep.

```sh
sysctl dev.hwpstate_intel.0.epp
sudo pmset -b lowpowermode 1      # Low Power Mode on battery
sudo pmset -a lowpowermode 0
```

On processors that only have frequency levels (`dev.cpu.0.freq_levels`), Low
Power Mode selects the lowest level, and turning it off selects the highest.
Otherwise the frequency is left alone. On a machine with neither control,
`powerd` doesn't touch the CPU and `lowpowermode` isn't offered.

NextBSD doesn't ship FreeBSD's `powerd` CPU frequency daemon. `powerd` now
means Apple's daemon, which does this job.

## Logs

**`pmset -g log` is the power management history**, as on macOS. `powerd`
records each start, sleep and wake, along with assertion activity. The records
go into the ASL store `/var/log/powermanagement` and nowhere else, not the
console and not the system log. Each sleep and the wake that follows it share
the root domain's `SleepWakeUUID`, and pmset groups them under a `UUID:`
heading. A sleep line shows the reason, the battery level and the power
source, for example `Entering Sleep state due to 'Clamshell Sleep' Using Batt
(Charge:84%)`, along with how long the machine slept. The wake after it says
why the machine woke, for example `Wake from Normal Sleep [CDNVA] : due to
EC.LidOpen (User)/User`. A software sleep also names the process that asked
for it, as `'Software Sleep pid=1234'`.

| Where | What |
|---|---|
| `pmset -g log` | Start, Sleep, Wake and Assertions records, from `/var/log/powermanagement` |
| `/var/log/powerd.stderr` | `powerd`'s diagnostics: a short `Sleep:` and `Wake:` line for each cycle, `Scheduled wake:`, `Sleep cancelled`, the lid, and errors |
| The kernel message buffer (`dmesg`) | Root-domain warnings: clients that didn't answer in time, RTC alarms that couldn't be set |

```sh
pmset -g log
tail -f /var/log/powerd.stderr
```

## Troubleshooting

### Why did it wake, and why did it sleep?

The root domain keeps the answer:

```sh
ioreg -n IOPMrootDomain
```

| Property | Values |
|---|---|
| `Wake Reason` | `PWRB (User)` power button, `EC.LidOpen (User)` lid, `RTC (Alarm)` scheduled wake, empty if unknown |
| `Wake Type` | `User`, `Alarm`, or empty |
| `Last Sleep Reason` | `Software Sleep`, `Idle Sleep`, `Clamshell Sleep`, `Power Button Sleep`, `Low Power Sleep`, ... |
| `IOSleepSupported` | Whether this machine can suspend at all |
| `SleepDisabled` | Set while sleep is disabled |

The times of the last sleep and wake are `sysctl kern.sleeptime kern.waketime`.
`hw.acpi.wake_power_button` is 1 if the power button caused the last wake.

### When something is wrong

| Symptom | Check |
|---|---|
| `Sleep error 0xe00002c1; You must run this as root.` | Use `sudo`. |
| `Unable to sleep system: error 0xe00002c7` | This machine can't suspend (`IOSleepSupported` is false). |
| `Unable to sleep system: error 0xe00002e2` | Sleep is disabled, or the system is shutting down. |
| The machine never idle-sleeps | `pmset -g assertions` for a process holding it awake, and `pmset -g` for `sleep 0`. An open `ssh` session holds it too while `ttyskeepawake` is 1. With no window server, `HIDIdleTime` is 0 and idle sleep never starts. |
| Sleep takes a long time to start | A process didn't answer the will-sleep message. `dmesg` shows `IOPMrootDomain: PM notification timeout (pid N, name)`. The root domain waits `kern.pmtimeout` seconds (0 means the default, 30). |
| `suspend request timed out, forcing sleep now` on the console | ACPI's own timeout, `hw.acpi.suspend_ack_timeout` (45 seconds), ran out before the root domain finished. Keep it above `kern.pmtimeout`. Both are sysctls and loader tunables. |
| A scheduled wake didn't happen | `pmset -g sched` to see it is there, then `dmesg` for `RTC alarm ... not set`: it was further ahead than the RTC can reach, or the machine has no RTC alarm. |
| The lid or power button does nothing, or powers off instead of sleeping | `launchctl list \| grep powerd`. Without `powerd`, the `hw.acpi.*_state` sysctls decide. |
| `pmset -g batt` or `pmset -g assertions` fails, or shows nothing | `powerd` isn't running. Check `launchctl list \| grep powerd` and `/var/log/powerd.stderr`. |

## Files

| Path | What |
|---|---|
| `/System/Library/CoreServices/powerd.bundle/powerd` | The daemon |
| `/System/Library/LaunchDaemons/org.nextbsd.powerd.plist` | Its launchd job |
| `/usr/bin/pmset` | Settings, status, schedules and logs |
| `/usr/bin/caffeinate` | Power assertions from the command line |
| `/sbin/shutdown`, `/sbin/reboot`, `/sbin/halt`, `/sbin/poweroff` | Stopping the system |
| `/dev/iopmroot` | The kernel's root domain |
| `/Local/Library/Preferences/SystemConfiguration/com.apple.AutoWake.plist` | Scheduled and repeating events |
| `/var/log/powerd.stderr` | `powerd`'s log |
| `/var/log/powermanagement` | The ASL store `pmset -g log` reads |

## Current limits

- **No hibernation, Power Nap or dark wake.** Sleep is ACPI S3, and the
  hibernation and standby settings aren't offered.
- **No sleep on arm64.** The root domain is there, but those machines can't
  suspend, and they have no RTC alarm for scheduled wakes.
- **Idle and display sleep need a window server.** On a console-only machine
  nothing goes idle.
- **After `pmset displaysleepnow`, the display wakes only on input that comes
  after 30 seconds with none.** Input sooner than that doesn't wake it.
- **No battery health.** There is no condition, calibration or adapter wattage
  report.
- **No display dimming or brightness control.**

Power management is tracked in the
[E17 Power management epic](https://github.com/nextbsd/nextbsd/issues/490).

## Thanks

`caffeinate` and the first `IOPMAssertion` stubs were ported by
[@isaim0011](https://github.com/isaim0011) in
[nextbsd-userland#245](https://github.com/nextbsd/nextbsd-userland/pull/245),
the first contribution to NextBSD's power management. Thank you.

## See also

- **[Service Management with launchd](Service-Management-with-launchd)**: `org.nextbsd.powerd` and the other jobs
- **[Hardware Support](Hardware-Support)**: driver kexts and how they load
- **[Command Reference](Command-Reference)**: the rest of the Darwin-derived tools
- `pmset(1)`, `caffeinate(8)`, `powerd(8)`, `shutdown(8)`, `reboot(8)`, `ioreg(8)`, `scutil(8)`, `notifyutil(1)`
