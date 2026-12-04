**Server** manages this NextBSD computer and every other NextBSD computer on your network, from one window. It's for people who have never used a shell: there's nothing to configure, and at most you type root's password once per computer.

> **Status (November 2026).** Server.app ([apps-server](https://github.com/nextbsd/apps-server)), `serveradmin` and the Bonjour advertisement ([nextbsd-userland](https://github.com/nextbsd/nextbsd-userland)) are written and tested on UTM VMs, but aren't in images yet. Planned in E42 ([nextbsd/nextbsd#654](https://github.com/nextbsd/nextbsd/issues/654)); see the [plan](https://github.com/nextbsd/nextbsd-userland/wiki/E42-Server-App-Plan).

## Your computers

- **This computer** is always first in the sidebar.
- Under **On this network** are the NextBSD computers Server finds by itself, by Bonjour name (`srv-01.local`). Nothing is ever added by hand: every NextBSD computer with Remote Login on advertises `_nextbsd-admin._tcp`.
- A computer you've opened stays listed while it's asleep or away. One you never opened drops off when it goes.
- **NextBSD only.** Anything else is refused: "srv-04 isn't a NextBSD computer. Server only manages NextBSD."

## How Server connects

Server connects to every computer as **root over Remote Login (SSH)**, this one included (`root@localhost`). You never type a user name.

| Root on that computer | What you see |
|---|---|
| Has no password, or Server's key is already there | Nothing: it connects |
| Has a password | "Password for root on srv-04", **once**; Server then adds its own key there and doesn't ask again |

- Server's keys are in `~/Library/Server/keys`, with its own `known_hosts`.
- A computer's identity is remembered the first time. If it ever changes, Server stops and says so.

Each request runs **`serveradmin`** on that computer: one typed subcommand with checked arguments, answered in JSON. Server never runs a command it makes up. Everything Server does, you can also do in Terminal with `serveradmin`; see `man serveradmin`:

```sh
serveradmin status
serveradmin users list
serveradmin pool list
serveradmin jail create nginx
```

## Sections

| Section | What it does | serveradmin |
|---|---|---|
| **Overview** | Processor, memory, the main pool, accounts, jails | `status` |
| **Users** | Share this computer's accounts, or use another's ([Directory Services](Directory-Services)); add users, administrators, passwords; **Limit Space** per person (each home folder is its own dataset) | `users`, `directory`, `quota` |
| **Updates** | Update.app for any computer: check, download, install, restart; Installed Versions ([Updates and Boot Environments](Updates-and-Boot-Environments)) | `update` |
| **Storage** | Pools and their disks; **Check for Errors** (scrub); **New Pool** (one disk, mirror, RAID-Z) and **Add Disks** from disks not in use | `pool`, `disk` |
| **Jails** | FreeBSD jails, below | `jailbase`, `jail` |
| **Logs** | Crash dumps over the network, who's connected, recent events | `crashdumps`, `log` |

## Jails

A jail is a separate **FreeBSD** system running on a NextBSD computer, with its own name on your network. Install nginx in a jail named `nginx`, and http://nginx.local works from any computer on the network.

- **One base system per computer.** It's FreeBSD's pkgbase set `FreeBSD-set-base-jail` at the release NextBSD is built from (15.1 for 27.0), and every jail shares it read-only. **Set Up Base System** installs it; **Upgrade** upgrades every jail at once, and **Go Back** returns to the version before.
- **Create Jail asks only for a name.** It's refused if this computer already has that jail, or anything on the network already answers `name.local`.
- **Each jail** has its own `/etc`, `/var`, `/root`, `/home`, `/tmp` and `/usr/local`. Its settings are ZFS properties on its dataset (`org.nextbsd.jail:*`); there's no `jail.conf`. It's bridged onto your network, gets its address from DHCP, and announces `name.local` with Bonjour. Inside it, `uname -s` says FreeBSD.
- **Move or Clone** a jail to another computer with the button, or by dragging it onto the computer in the sidebar. A clone needs a new name and gets its own keys and address. Both computers' bases must be the same FreeBSD release.
- **Wired Ethernet is required:** Wi-Fi can't be bridged.

The datasets are `<pool>/jails/base` and `<pool>/jails/containers/<name>`, mounted under `/usr/local/jails`. The `org.nextbsd.jails` launchd job starts jails at boot.

### Known limitation in 27.0: jails after a restart

The boot job starts jails once, early in startup, and only when the wired Ethernet link is already up. On some computers the link comes up a few seconds later, for example with a **Realtek 2.5GbE** port, and then the jails stay stopped. After a restart, open Server, go to **Jails** and click **Start** for each one (or run `serveradmin jail start --all` as root).

In NextBSD 28.0 jails become event-driven: they start when the wired link comes up and stop when the cable is unplugged, with nothing running in between ([nextbsd-userland#709](https://github.com/nextbsd/nextbsd-userland/issues/709), epic E63 [nextbsd#801](https://github.com/nextbsd/nextbsd/issues/801)).

## Crash dumps over the network

One computer can collect kernel crash dumps from the others, so you can look at a crash even when the crashed computer's own disk is the problem:

1. On the collector, choose **Logs → Collect Them Here**. It runs `netdumpd` (the `org.nextbsd.netdumpd` launchd job).
2. Switch on **Sends here** for each computer that should send there. Server sets up `dumpon -s` on it, and a job at boot points it at the collector's address again.

Received dumps are listed with the panic message, under `/var/crash/<computer>` on the collector. Sending needs a wired interface whose driver supports netdump. Otherwise a computer keeps its dumps on its own disk ([Memory, Swap and Crash Dumps](Memory-Swap-and-Crash-Dumps)).

## See also

- `man serveradmin`
- Server Help, in the app's Help menu
