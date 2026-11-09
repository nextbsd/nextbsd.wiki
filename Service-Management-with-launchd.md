NextBSD has **no `rc.conf` and no `rc.d` scripts**. `launchd` is PID 1, and every
service is described by a property list.

If you are coming from FreeBSD, the translation is:

| FreeBSD | NextBSD |
|---|---|
| `sshd_enable="YES"` in `rc.conf` | `com.openssh.sshd.plist` present and loaded |
| `service sshd start` | `launchctl load /System/Library/LaunchDaemons/com.openssh.sshd.plist` |
| `service sshd stop` | `launchctl unload …` |
| `service -e` | `launchctl list` |
| `/usr/local/etc/rc.d/foo` | `/Local/Library/LaunchDaemons/foo.plist` |

## Where job plists live

launchd scans two directories, in this order:

| Directory | For |
|---|---|
| `/System/Library/LaunchDaemons/` | OS-provided daemons. Treat as immutable. |
| `/Local/Library/LaunchDaemons/` | Anything you or a package installs on this machine. |

Put your own services in `/Local/Library/LaunchDaemons/`. See
**[Filesystem Layout](Filesystem-Layout)** for why the split exists.

## What ships by default

| Plist | Service |
|---|---|
| `com.apple.syslogd.plist` | Apple System Logger |
| `com.apple.aslmanager.plist` | Log rotation and expiry |
| `com.apple.notifyd.plist` | Named-event notification bus |
| `com.apple.configd.plist` | `SCDynamicStore`, the system config store |
| `com.apple.IPConfiguration.plist` | `ipconfigd` — configures interfaces from network services |
| `org.nextbsd.PreferencesMonitor.plist` | Publishes saved network configuration and creates default services |
| `com.apple.mDNSResponder.plist` | Bonjour / DNS-SD |
| `com.apple.hostnamed.plist` | Hostname management |
| `com.apple.kextd.plist` | Kernel extension daemon |
| `com.apple.DiskArbitration.plist` | `diskarbitrationd` — mounts disks and removable media on `/Volumes`. See [Disks and Removable Media](Disks-and-Removable-Media) |
| `com.openssh.sshd.plist` | OpenSSH server |
| `org.nextbsd.wland.plist` | Wireless daemon |
| `org.nextbsd.bluetoothd.plist` | `bluetoothd` — Bluetooth. See [Bluetooth](Bluetooth) |
| `org.nextbsd.getty.plist` | The login prompt: on the serial console if the system booted with one, otherwise on `ttyv0` |
| `org.nextbsd.swapd.plist` | `swapd` — swap files in `/private/var/vm`. See [Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps) |

These also ship, but are **disabled** (`Disabled` is true in the plist), so they
don't start and don't appear in `launchctl list` until something enables them:

| Plist | Service | Enabled by |
|---|---|---|
| `org.nextbsd.autofsd.plist` | Loads the AutoFS kext and starts `automountd` | you, with `launchctl load -w` |
| `org.nextbsd.automountd.plist` | `automountd`, the automounter; started by `autofsd`, not at boot | `autofsd` |
| `org.nextbsd.rpcbind.plist` | `rpcbind`, for NFS | `dspromote`; see [Directory Services](Directory-Services) |
| `org.nextbsd.mountd.plist` | `mountd`, serving `/etc/exports` | `dspromote` |
| `org.nextbsd.nfsd.plist` | `nfsd`, the NFS server | `dspromote` |
| `org.nextbsd.ntpd.plist` | `ntpd`, time sync | you, with `launchctl load -w` |

## Everyday commands

```sh
launchctl list                          # jobs in *your* launchd (see below)
sudo launchctl list                     # jobs in the system launchd (PID 1)
launchctl list com.apple.syslogd        # one job's plist, as loaded

launchctl load   -w /Local/Library/LaunchDaemons/com.example.myservice.plist
launchctl unload -w /Local/Library/LaunchDaemons/com.example.myservice.plist
```

The `-w` flag persists the change across reboots by writing the job's
enabled/disabled state, rather than only affecting the running system. Without
it, a `load` lasts until the next boot.

`launchctl` run as root always talks to the system launchd, PID 1. Run as an
ordinary user, it talks to that user's own launchd — see
[Per-user launchd and sessions](#per-user-launchd-and-sessions). That is why
`launchctl list` and `sudo launchctl list` show different things.

## Reading `launchctl list`

NextBSD's `launchd` and `launchctl` are Apple's **launchd-842**, the version in
OS X 10.9, and the listing looks the same as it does there.

`launchctl list` shows **jobs a particular launchd knows about**, not every
process. Something appears for one of two reasons:

1. **It was loaded from a plist** — a LaunchDaemon in PID 1, or a LaunchAgent
   in your per-user launchd. It is listed whether or not it is running.
2. **It is an anonymous job** — a process launchd did not start, but which has
   talked to it, for example a login shell or `sshd` session. launchd records it
   so it can track it, and lists it as `0x….anonymous.<name>`.

A process that never contacts launchd does not appear, so `ps ax` shows far more
than either list.

| Column | Meaning |
|---|---|
| `PID` | The process ID if the job is running, `-` if it is not |
| `Status` | `-` while the job is running. Once it has exited, its last exit status (`0` is a clean exit) |
| `Label` | The job's `Label` from its plist, or `0x….anonymous.<name>` for an anonymous job |

### `sudo launchctl list` — the system launchd

As root you see PID 1: every LaunchDaemon, the per-user launchds themselves, the
system session's bootstrapper, and anonymous jobs that have talked to PID 1.
From a real system, trimmed:

```text
admin@nextbsd ~ % sudo launchctl list
PID     Status  Label
153     -       0x47808504d200.anonymous.sshd-session
154     -       0x47808504cf00.anonymous.launchctl
53      -       0x47808504c900.anonymous.zsh
151     -       com.apple.launchd.peruser.0
-       0       com.apple.launchd.peruser.5000
33      -       com.apple.DiskArbitration
34      -       com.apple.IPConfiguration
47      -       com.apple.aslmanager
35      -       com.apple.configd
36      -       com.apple.hostnamed
32      -       com.apple.kextd
37      -       com.apple.mDNSResponder
38      -       com.apple.notifyd
39      -       com.apple.syslogd
40      -       com.openssh.sshd
41      -       org.nextbsd.getty
43      -       org.nextbsd.swapd
42      -       org.nextbsd.wland
-       0       com.apple.launchctl.System
```

- **`com.apple.launchd.peruser.<uid>`** is one user's own launchd, started by
  PID 1 the first time that user logs in. The uid is in the label: `.0` is root,
  `.5000` the default `admin` account.
- **`-  0` on a per-user launchd is normal.** It exits about ten seconds after
  that user's last session ends, and PID 1 starts it again on the next login.
- **`com.apple.launchctl.System`** is the bootstrapper that loaded every
  LaunchDaemon at boot. It shows `-  0` once it has finished.

### `launchctl list` — your own launchd

As an ordinary user you see your per-user launchd: your LaunchAgents, its
session bootstrapper, and the processes of your login sessions. For `admin`
logged in over SSH:

```text
admin@nextbsd ~ % launchctl list
PID     Status  Label
162     -       0x596553a68c00.anonymous.sshd-session
163     -       0x596553a68900.anonymous.launchctl
157     -       0x596553a68000.anonymous.sshd-session
-       0       com.apple.launchctl.Background
```

Your LaunchAgents would appear here too. None ship by default.

## Per-user launchd and sessions

Every login — on the console or over SSH — goes through `pam_launchd`, listed in
`/etc/pam.d/login` and `/etc/pam.d/sshd`. It asks PID 1 for the user's
per-user launchd, starting it if needed, and moves the login into that
launchd's **`Background`** session:

```sh
launchctl managername     # Background, for a normal login
launchctl manageruid      # your uid
launchctl managerpid      # the PID of your per-user launchd
```

If the per-user launchd does not answer within three seconds, `pam_launchd`
leaves the login in the system bootstrap and it continues normally, so a problem
there can never block a login.

### LaunchAgents

A per-user launchd runs **LaunchAgents**: jobs that run as you, for as long as
you are logged in. They are plists like daemons, read from:

| Directory | For |
|---|---|
| `~/Library/LaunchAgents/` | Your own agents |
| `/Local/Library/LaunchAgents/` | Agents for every user, installed on this machine |
| `/System/Library/LaunchAgents/` | OS-provided agents |

An agent only loads into a session its plist allows, and launchd's default is
`Aqua`, the graphical session. For a command-line or SSH login, put
`LimitLoadToSessionType` in the plist:

```xml
<key>LimitLoadToSessionType</key>
<string>Background</string>
```

To load your own agents into your current session:

```sh
launchctl load -S Background -D user
```

`-D user` only reaches `~/Library/LaunchAgents` together with `-S`, as on
OS X 10.9. The system's own boot-time load never reads per-user directories.

### StandardIO sessions

`pam_launchd` puts logins in the `Background` session by default. To use a
`StandardIO` session instead, which ends when the login process exits, add
`launchd_session_type=StandardIO` to the `pam_launchd.so` line in the
`pam.d` file. See `pam_launchd(8)`.

### Running a command in another user's context

As root:

```sh
launchctl asuser 5000 launchctl list     # admin's per-user launchd, from root
```

## Other `launchctl` subcommands

| Command | What it does |
|---|---|
| `launchctl start <label>` / `stop <label>` | Start or stop a loaded job now, without changing whether it is loaded |
| `launchctl limit` | Show resource limits for launchd and the jobs it starts, including NextBSD's extra ones (`sbsize`, `vmem`, `npts`, `swap`, `kqueues`, `umtxp`, `pipebuf`) |
| `launchctl limit maxproc <soft> <hard>` | Raise the process limit. On NextBSD this raises `kern.maxprocperuid`; `kern.maxproc` can only be set at boot, from the loader |
| `launchctl debug <label>` | The job's next start stops just before it executes, so a debugger can attach (`lldb -p <pid>`, then continue). On OS X the stop comes just after exec, at the first instruction |
| `launchctl bsexec <pid> <command>` | Run a command in another process's bootstrap. Root, or a process you could `ptrace` |
| `launchctl bslist <pid> -j` | List the services in another process's bootstrap. Without `-j` the PID is ignored and your own bootstrap is listed, as on OS X 10.9 |
| `launchctl bstree` | Print the whole bootstrap tree (can take a while) |
| `launchctl submit -l <label> -- <command>` | Run a command as a job without writing a plist |
| `launchctl getenv` / `setenv` / `unsetenv` | launchd's environment for the jobs it starts |

`launchctl list <label>` for a job that is not loaded prints
`Could not find service "<label>"`.

**Not available:** the subcommands Apple added to `launchctl` in OS X 10.10 —
`print`, `kickstart`, `enable`, `disable`, `bootstrap gui/…`, `bootout` and
`version`. NextBSD follows launchd-842 (OS X 10.9), which does not have them.

## Writing a job plist

A minimal service that runs one program and is restarted if it exits:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.myservice</string>

    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/myservice</string>
        <string>--foreground</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/var/log/myservice.log</string>
    <key>StandardErrorPath</key>
    <string>/var/log/myservice.log</string>
</dict>
</plist>
```

Save it as `/Local/Library/LaunchDaemons/com.example.myservice.plist`, then:

```sh
launchctl load -w /Local/Library/LaunchDaemons/com.example.myservice.plist
launchctl list com.example.myservice
```

`man launchd.plist` documents every available key.

### The one mistake everyone makes

**Your program must not fork into the background.** launchd tracks the process it
started; if that process forks and the parent exits, launchd sees the service die
and — with `KeepAlive` set — restarts it, forever.

Almost every daemon has a flag for this: `-f`, `--foreground`, `-D`, `--nodaemon`.
Use it. If you see a service respawning in a tight loop, this is nearly always
why.

## Permissions

launchd refuses to load a daemon plist that is group- or world-writable. The
correct mode is `644`, owned `root:wheel`:

```sh
chown root:wheel /Local/Library/LaunchDaemons/com.example.myservice.plist
chmod 644 /Local/Library/LaunchDaemons/com.example.myservice.plist
```

Files created by root already come out this way under the default `umask` of
`022`, so this is usually only needed after copying from elsewhere.

## Debugging a service that will not start

```sh
launchctl list com.example.myservice    # is it even loaded?
syslog -k Sender com.example.myservice  # what did it say before dying?
syslog -F bsd | tail -50                # recent system log
```

To see what launchd itself is doing, turn on its own logging:

```sh
sudo kill -INFO 1     # PID 1: debug, performance and shutdown logs, until reboot
```

PID 1 then writes `launchd-debug.system.log` and `launchd-perf.system.log` in
`/private/var/log/com.apple.launchd/`. To have debug logging from the start of
boot, create `/private/var/db/.launchd_log_debug` (or `.launchd_log_shutdown`,
`.launchd_log_perf`) and reboot. Each per-user launchd keeps its own logs in
`/private/var/log/com.apple.launchd.peruser.<uid>/`.

Check, in order: the plist parses as valid XML; the `Label` matches the filename;
`ProgramArguments[0]` is an absolute path to something executable; and the program
stays in the foreground.

## See also

- **[Command Reference](Command-Reference)** — `launchctl` and the logging tools
- **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)** — announcing a service you have just enabled
- **[Filesystem Layout](Filesystem-Layout)** — System vs Local domains
- `launchd(8)`, `launchd.plist(5)`, `launchctl(1)`, `pam_launchd(8)`
