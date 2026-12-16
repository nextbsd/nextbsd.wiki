`serveradmin` manages a NextBSD computer from Terminal. [Server](Server) runs it on each computer for everything it does, so anything you can do in Server, you can also do with these commands.

This page covers NextBSD 27.0. The manual page on your computer, `man serveradmin`, matches the version you have installed.

## Using it

Run it **as root**, on the computer you want to manage or over SSH:

```sh
serveradmin status
ssh root@srv-04.local serveradmin status
```

- **Every answer is JSON**, one object on one line.
- **`--progress`**, anywhere in the command, makes the long jobs (`jailbase setup`, `upgrade` and `remove`, and `jail create`) print a line of JSON for each step before the answer.
- **`--json`** is accepted and changes nothing.
- **Some commands start work and return right away**, and say so below.

In the commands on this page, words in capitals are yours to fill in, `|` means choose one, and `[ ]` means optional.

### Errors

An error is JSON too, with an explanation and a short code that scripts can check:

```json
{"error": "no pool named tank", "code": "not-found"}
```

| Exit status | Meaning |
|---|---|
| 0 | It worked |
| 1 | It failed |
| 2 | The command was typed wrong; nothing was done |

## All commands

| Command | What it manages |
|---|---|
| [`status`](#status) | What this computer is and how it's doing |
| [`users`](#users), [`quota`](#quota) | Accounts and their disk space |
| [`directory`](#directory) | Sharing accounts between computers |
| [`update`](#update) | NextBSD updates and installed versions |
| [`pool`](#pool), [`disk`](#disk) | ZFS storage |
| [`jailbase`](#jailbase), [`jail`](#jail) | FreeBSD jails |
| [`crashdumps`](#crashdumps) | Kernel crash dumps over the network |
| [`log`](#log) | Who's signed in, and recent events |
| [`pair`](#pair) | Keys that let Server connect |
| [`job`](#job) | Cancelling a long job |

## status

| Command | What it does |
|---|---|
| `status` | Shows the NextBSD version, computer name and model, processor and memory use, pools, accounts role, number of jails, wired Ethernet, and uptime |

## users

| Command | What it does |
|---|---|
| `users list` | Lists the accounts |
| `users add NAME "FULL NAME" [--admin]` | Adds an account, as an administrator with `--admin`. Set its password next |
| `users password NAME` | Sets the account's password, which it reads from standard input |
| `users admin NAME on\|off` | Makes the account an administrator, or stops it being one |
| `users remove NAME` | **Removes the account and its home folder.** It doesn't ask first |

The last administrator can't be removed or turned off.

```sh
serveradmin users add sam "Sam Example"
serveradmin users admin sam on
```

## quota

| Command | What it does |
|---|---|
| `quota set USER SIZE` | Limits the space a person's home folder can use, for example `10G` |
| `quota set USER none` | Removes the limit |

The home folder must be its own ZFS dataset, and the limit can't be less than it already uses.

## directory

See [Directory Services](Directory-Services) for what these do.

| Command | What it does |
|---|---|
| `directory status` | Shows whether this computer shares accounts, uses another's, or neither |
| `directory servers` | Lists the computers on your network that share their accounts |
| `directory promote` | Shares this computer's accounts |
| `directory demote` | Stops sharing them |
| `directory join SERVER` | Uses another computer's accounts |
| `directory leave` | Stops using them |

## update

These are the same updates as Update.app's. See [Updates and Boot Environments](Updates-and-Boot-Environments).

| Command | What it does |
|---|---|
| `update status` | Shows any available update, the progress of a running one, and the installed versions |
| `update check` | Starts looking for an update |
| `update download` | Starts downloading it |
| `update install` | Starts installing it |
| `update cancel` | Cancels the one that's running |
| `update restart` | **Restarts the computer** to finish |
| `update start-version VERSION` | Chooses an installed version to start up from |
| `update remove-version VERSION` | Removes an installed version |
| `update keep N` | Sets how many versions to keep, from 2 to 10 |

`check`, `download` and `install` return right away. Run `update status` to see how they're going.

## pool

> **These commands erase disks.** `pool create`, `pool add` and `pool attach` erase every disk you name, and don't ask first.

| Command | What it does |
|---|---|
| `pool list` | Lists the pools and their disks |
| `pool scrub POOL` | Starts checking a pool for errors |
| `pool scrub-stop POOL` | Stops checking |
| `pool create NAME single\|mirror\|raidz DISK...` | Makes a pool, mounted at `/NAME` |
| `pool add POOL single\|mirror\|raidz DISK...` | Makes a pool bigger by adding disks |
| `pool attach POOL DISK NEWDISK` | Mirrors a pool's disk onto a new one |

| Layout | Disks needed | If a disk fails |
|---|---|---|
| `single` | 1 or more | Everything in the pool is lost |
| `mirror` | 2 or more | Safe while one is left |
| `raidz` | 3 or more | Safe if only one fails |

Only disks that `disk list` shows can be used:

```sh
serveradmin disk list
serveradmin pool create tank mirror da1 da2
```

## disk

| Command | What it does |
|---|---|
| `disk list` | Lists the disks that are free to use: not in a pool, not mounted and not swap |

## jailbase

Every jail on a computer shares one FreeBSD base system. Set it up once, before making the first jail. It needs a connected wired Ethernet port.

| Command | What it does |
|---|---|
| `jailbase status` | Shows the base system's version, and whether jails start with the computer |
| `jailbase check` | Looks for a newer version |
| `jailbase setup` | Downloads and installs it, and turns on starting jails with the computer |
| `jailbase upgrade` | Upgrades it for every jail. Running jails restart once |
| `jailbase revert` | Goes back to the version before the last upgrade. Running jails restart once |
| `jailbase remove` | Removes it, once every jail is deleted |

## jail

| Command | What it does |
|---|---|
| `jail list` | Lists the jails, with their addresses and settings |
| `jail create NAME` | Makes a jail and starts it |
| `jail start NAME` | Starts a jail |
| `jail start --all` | Starts every jail that's set to start with the computer |
| `jail stop --all` | Stops every running jail (serverd runs it at shutdown) |
| `jail linkup` | What serverd runs when the wired link comes up: the first time each boot it starts the jails set to start, then it only puts the port back into bridge0 |
| `jail stop NAME` | Stops a jail |
| `jail restart NAME` | Stops a jail and starts it again |
| `jail delete NAME` | **Deletes a jail and everything in it**, even if it's running. It doesn't ask first |
| `jail security NAME OPTION on\|off` | Changes a [security option](#jail-security-options) |
| `jail autostart NAME on\|off` | Sets whether it starts with the computer |
| `jail name-check NAME` | Says whether a new jail could have this name |
| `jail release NAME` | Shows the FreeBSD release it runs |
| `jail console-check NAME` | Shows whether it's running, and its jail ID |
| `jail send NAME` | Writes a copy of a jail to standard output, for `jail receive` |
| `jail receive NAME move\|clone RELEASE [ARCH]` | Makes a jail from that copy and starts it |

Names use lowercase letters, digits and hyphens. A name can't already be in use on this computer or your network.

```sh
serveradmin jailbase setup
serveradmin jail create nginx
jexec nginx sh
```

The last command opens a shell inside the jail, like Server's **Console** button.

### Jail security options

These are in Server under **Jails → Security**. A change takes effect when the jail restarts.

| Option | New jails | What it allows |
|---|---|---|
| `raw_sockets` | On | `ping` and other network diagnostics |
| `sysvipc` | Off | SysV IPC, which some databases need |
| `procfs` | Off | `/proc`, which some programs need. Programs in the jail can see each other's details there |

With `procfs` on, NextBSD mounts `/proc` in the jail each time it starts. Linux programs in the jail get the same file systems they have on the computer itself: `proc`, `sys`, `dev`, `dev/fd`, `dev/shm` and `tmp`, for those folders the jail has in `/compat/linux` by then. If you install Linux programs in a jail that's already running, restart it once. The jail itself isn't allowed to mount anything.

```sh
serveradmin jail security nginx procfs on
serveradmin jail restart nginx
```

> `procfs` is new and isn't in every 27.0 build. If yours says `security takes raw_sockets or sysvipc`, update NextBSD.

### Copying a jail to another computer

Both computers need the same FreeBSD release for their jails and the same kind of processor. This clones the jail `web` on this computer as `web2` on srv-04:

```sh
serveradmin jail release web
serveradmin jail send web | ssh root@srv-04.local serveradmin jail receive web2 clone 15.1-RELEASE amd64
```

- `RELEASE` is the answer from the first command, and `ARCH` is this computer's processor, `amd64` or `aarch64`.
- **`clone`** makes a separate jail with a new name, its own SSH keys and its own address.
- **`move`** keeps the name and keys. Stop the jail on the first computer before sending it, so there aren't two with the same name, and delete it there once the new one works.

## crashdumps

One computer can collect the others' kernel crash dumps. [Server](Server#crash-dumps-over-the-network) explains how.

| Command | What it does |
|---|---|
| `crashdumps status` | Shows whether this computer collects dumps, and where it sends its own |
| `crashdumps collect on\|off` | Starts or stops collecting them here |
| `crashdumps send COMPUTER` | Sends this computer's dumps to another one |
| `crashdumps send off` | Stops sending them |
| `crashdumps refresh` | Points crash dumps at the collecting computer again, with this computer's current address. serverd runs it whenever that address changes |
| `crashdumps expect COMPUTER` | On the collecting computer, makes the folder for one that will send here |
| `crashdumps list` | Lists the dumps collected here |
| `crashdumps delete COMPUTER HOST N` | Deletes one. Use the values `list` shows, or `-` for `COMPUTER` if it isn't in a computer's folder |

## log

| Command | What it does |
|---|---|
| `log sessions` | Shows who's signed in |
| `log recent [N]` | Shows the last `N` lines of the system log, up to 4000. Without `N`, 200 |
| `log search WORD` | Finds recent lines in the system log that contain a word |

## pair

Server uses these so it only has to ask for root's password once.

| Command | What it does |
|---|---|
| `pair --list` | Lists the keys allowed to connect as root |
| `pair --add-key "KEY"` | Allows an ed25519 public key to connect as root |
| `pair --remove FINGERPRINT` | Removes a key, by the fingerprint `--list` shows |

## job

| Command | What it does |
|---|---|
| `job cancel` | Stops the long job that's running and undoes what it had half done |

## See also

- [Server](Server)
- `man serveradmin`
