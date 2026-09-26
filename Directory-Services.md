NextBSD keeps regular accounts in property lists under
`/Local/Library/DirectoryServices`, as **[User Management](User-Management)**
describes. A **directory server** is a machine that shares that directory, and
its home directories, over NFS. A **client** is a machine that mounts them and
logs its users in with a home on the server. Five commands move a machine
between the roles, and nothing else about the system changes.

## The three roles

| Role | Accounts come from | Homes are in | Running |
|---|---|---|---|
| **standalone** | `/Local/Library/DirectoryServices` | `/Local/Users` | nothing extra. This is how a machine ships. |
| **server** | `/Local/Library/DirectoryServices`, exported over NFS and advertised over Bonjour as `_nextbsd-ds._tcp` | `/Local/Users`, exported | `rpcbind`, `mountd`, `nfsd` |
| **client** | the server's, mounted at `/Network/Library/DirectoryServices` | `/Network/Users`, mounted from the server's `/Local/Users` | `network-mount`, once per boot |

A machine is exactly one of these. A server is not also a client, and the
commands refuse to make it one.

## What decides the role

Every one of the five commands, and every account tool, asks one question in
one order and takes the first answer:

| Test | Result |
|---|---|
| `/Local/Library/DirectoryServices/Domain.plist` exists | **server**. `/Network` is not consulted at all. |
| `/Network/Library/DirectoryServices/Domain.plist` exists | **client**, bound to a server |
| neither | **standalone** |

`Domain.plist` is a marker. `dspromote` writes it and `dsdemote` removes it.
It holds an empty dictionary and its contents are never read: any file at that
path makes the machine a server. It is the same file at the same path that
Gershwin's `dscli` uses (`dscli promote` writes it, `dscli demote` removes
it), so a machine promoted by either tool is a server to both.

Two things follow from the order:

- The exported `DirectoryServices` directory carries the server's own
  `Domain.plist` with it, so on a client the marker appears under `/Network`.
  That is what makes a client a client. It is also why `/Local` is checked
  first: a server that ever saw its own export mounted back onto `/Network`
  would otherwise report itself somebody else's client, and every account tool
  on the one machine that owns the accounts would refuse to manage them.
- A client whose server has been demoted reads as standalone at once, because
  the marker leaves the export and nothing has to tell the client. A client
  whose `/Network` is simply not mounted reads as standalone too, on purpose:
  the tools then behave as they would on a machine that never joined.
  `dsleave` is the one exception, so a client that cannot reach its server can
  still unbind.

`Binding.plist`, in the same directory, records which server a client mounts
from. `dsjoin` writes it, `dsleave` removes it and `network-mount` reads it at
boot, before `/Network` exists. It names the server in messages but does not
decide the role.

## One layout, three roles

Promotion moves nothing. The property lists live in
`/Local/Library/DirectoryServices` on every machine in every role, and a server
*shares* that directory and `/Local/Users` rather than relocating either.

What makes that work is `nss_directory_services`. On every lookup it reads
`/Network/Library/DirectoryServices/Users.plist` if that file exists and
`/Local/Library/DirectoryServices/Users.plist` otherwise, and it computes the
home from whichever file it read: `/Network/Users/<name>` or
`/Local/Users/<name>`. A record has no home field, so there is nothing to
rewrite when the role changes.

| Machine | `/Network` mounted? | Reads | Home for `joe` |
|---|---|---|---|
| standalone | no | `/Local/…/Users.plist` | `/Local/Users/joe` |
| server | no. Nothing mounts `/Network` on a server. | `/Local/…/Users.plist` | `/Local/Users/joe` |
| client | yes, the server's `/Local` paths | `/Network/…/Users.plist` | `/Network/Users/joe` |

So a server's homes are in `/Local/Users` because they really are local: they
are files on its own disk, which it happens also to export. A client's homes
are in `/Network/Users` because that is where it mounted the server's
`/Local/Users`. An NFS export path and a client's mount point are independent,
which is the whole trick. The client mounts `server:/Local/Users` at its own
`/Network/Users`, and the same account resolves to `/Local/Users/joe` on the
server and `/Network/Users/joe` on the client, both naming one directory.

Nothing is symlinked, nothing is copied, and nothing under `/Network` is
touched on a server. This is also what `/Network` means on Darwin: resources
mounted from somewhere else, which a server's own accounts are not.

## The commands

All five are one binary. Everything but `dsstatus` must run as root, and every
command but `dsstatus` takes `-v` to report each artefact as it is written or
removed.

| Command | Does | Writes | launchd jobs |
|---|---|---|---|
| `dspromote` | makes this machine a server | `/etc/exports`, the Bonjour record, `Domain.plist` | loads `org.nextbsd.rpcbind`, `org.nextbsd.mountd`, `org.nextbsd.nfsd` |
| `dsdemote` | undoes that | removes all three | unloads the three |
| `dsjoin server` | binds this machine to a server | `Binding.plist`; the managed block in `/etc/ntp.conf`, so the client keeps the server's time | loads `org.nextbsd.network-mount` |
| `dsleave` | undoes that | removes the binding, empties the block, unmounts `/Network/Users` and `/Network/Library/DirectoryServices` | unloads it |
| `dsstatus` | reports the role | nothing | nothing |

Jobs are loaded with `launchctl load -w`, so a role survives a reboot. The four
job plists ship in `/System/Library/LaunchDaemons` with `Disabled` set, so
nothing NFS-related runs on a machine that has not been promoted or joined.
See **[Service Management with launchd](Service-Management-with-launchd)**.

`dsjoin` takes a host name or an address and does not browse for one.
`server.local` is the natural choice: the server advertises itself under its
own hostname (see **[Setting the Hostname](Setting-the-Hostname)**) and
`mDNSResponder` resolves `.local` names. `dns-sd -B _nextbsd-ds._tcp` shows
what is being advertised, from any machine on the network.

The commands refuse rather than guess. `dspromote` refuses on a machine that is
already a server or is bound to one; `dsjoin` refuses on a server and on a
machine that is already bound, naming the server, because leaving implicitly
would unmount home directories from under anyone logged in; `dsdemote` and
`dsleave` refuse where there is nothing to undo. The exit status is 1 for a
wrong role or an artefact that could not be written, and 2 for a usage error.

Two details about what `dspromote` writes. `/etc/exports` is written whole and
`dsdemote` deletes it, so anything else the machine exported is not preserved.
On the usual layout it is a single line:

```
# Written by dspromote(8). Removed by dsdemote(8).
/Local/Users /Local/Library/DirectoryServices -alldirs
```

And the Bonjour record is a static service file at
`/Local/Library/Preferences/mDNSResponder/Services/org.nextbsd.directory.plist`,
which is the mechanism **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)**
describes. It names the machine's hostname, the type `_nextbsd-ds._tcp` and
port 2049, which is `nfsd`.

## Worked example: two machines

Two fresh machines on one network, running the same image. Call them `server`
and `client`. Set both hostnames first, as
**[Setting the Hostname](Setting-the-Hostname)** describes, so that
`server.local` resolves; the rest of this example uses those two names. Run
everything as root.

### 1. Promote the server

```sh
# on server
dspromote -v
```

```
  wrote /etc/exports
  advertised _nextbsd-ds._tcp as server
  wrote /Local/Library/DirectoryServices/Domain.plist
  launchctl load org.nextbsd.rpcbind
  launchctl load org.nextbsd.mountd
  launchctl load org.nextbsd.nfsd
This machine is now a directory server.
```

```sh
dsstatus
```

```
directory server
  accounts   /Local/Library/DirectoryServices (shared)
  homes      /Local/Users (shared)
  exports    /etc/exports
  advertised _nextbsd-ds._tcp
```

From the client, confirm that the server is visible before joining it:

```sh
# on client
dns-sd -B _nextbsd-ds._tcp        # an instance named "server"; Ctrl-C to quit
rpcinfo -p server.local           # mountd and nfs registered
```

### 2. Create an account on the server

```sh
# on server
adduser -c "Joe Maloney" joe      # asks for the password, then a summary
```

This is ordinary account management and nothing about being a server changes
it. The record goes into `/Local/Library/DirectoryServices/Users.plist` and
`createhomedir` builds `/Local/Users/joe` from the user template. Both are now
inside the export.

### 3. Join the client

```sh
# on client
dsjoin -v server.local
```

```
  wrote /Local/Library/DirectoryServices/Binding.plist
  set the time source in /etc/ntp.conf
  launchctl load org.nextbsd.network-mount
Joined server.local.
```

`network-mount` mounts with `bg`, so it returns at once and the mounts land a
moment later. Then:

```sh
dsstatus
```

```
bound to server.local
  accounts   /Network/Library/DirectoryServices
  homes      /Network/Users
```

If it still says `standalone`, the mount has not landed yet. `mount -t nfs`
lists both mounts once it has, and `/var/log/network-mount.stderr` says what
was tried.

### 4. Log in with a network home

```sh
# on client
id joe
```

```
uid=5001(joe) gid=5001(joe) groups=5001(joe)
```

The account was never created on the client; it is being read from the
server's `Users.plist` through `/Network`. Now log in as `joe` at the console
or over `ssh`, and look around:

```sh
pwd                               # /Network/Users/joe
touch ~/hello
```

```sh
# on server
ls /Local/Users/joe/hello         # the same file
```

That is the one-layout model in practice: one directory, two paths, and
nothing moved.

### 5. Undo both

Leave first, then demote. A client left bound to a demoted server stays bound
and fails to mount at its next boot (see the gaps below). Log `joe` out of the
client first: a busy mount is not forced, and `dsleave` will report it as
still mounted and leave it for you to unmount by hand.

```sh
# on client
dsleave -v
```

```
  launchctl unload org.nextbsd.network-mount
  removed /Local/Library/DirectoryServices/Binding.plist
  unmounted /Network/Users
  unmounted /Network/Library/DirectoryServices
  cleared the time source in /etc/ntp.conf
Left server.local.
```

```sh
# on server
dsdemote -v
```

```
  launchctl unload org.nextbsd.rpcbind
  launchctl unload org.nextbsd.mountd
  launchctl unload org.nextbsd.nfsd
  removed /Local/Library/DirectoryServices/Domain.plist
  removed /etc/exports
  withdrew _nextbsd-ds._tcp
This machine is standalone again.
```

`dsstatus` on both now says `standalone`. `joe` still exists on the server,
with the home still in `/Local/Users/joe`: the account and the files never
left, the server only stopped sharing them.

## Managing accounts

On a standalone machine and on a server, `adduser`, `rmuser`, `pw`, `passwd`,
`chpass`, `chfn` and `chsh` write the property lists exactly as
**[User Management](User-Management)** describes. Promotion changes nothing
about them. The files they write simply happen to be exported, and a client
sees the change on its next lookup.

**On a bound client they refuse.** Each of them checks the role before doing
anything and exits 2 with a message naming the server:

```
adduser: this machine is joined to server.local; create the account on the server
rmuser: this machine is joined to server.local; remove the account on the server
pw: this machine is joined to server.local; change the account there
passwd: this machine is joined to server.local; change the password there
chpass: this machine is joined to server.local; change the record there
```

`pw usershow` and `pw groupshow` are exempt, since reading is fine on a client
and reporting what the server says is useful. Root and the system accounts
live in `/etc/master.passwd` and are untouched by all of this, on every
machine in every role.

While bound, a client's own property lists in `/Local` are shadowed entirely.
Every regular account it resolves is the server's. Those local records are
not deleted, and they come back the moment `/Network` is no longer mounted.

**Gershwin's `dscli` coexists.** It manages users and groups in the same
`Users.plist` and `Groups.plist`, writes password hashes in the same SHA-512
format, and promotes and demotes with the same `Domain.plist` marker. An
account created with either toolset is read by both, and a machine promoted
by either is a server to both.

## Known gaps

These are real, and worth knowing before you deploy.

**A bound client cannot change any password.** The account tools refuse, as
above, and there is no way around them: the exports squash root and the
property lists are root's files, so from a client they are read-only. Change
passwords on the server.

**A client whose server is unreachable may have no local account to log in
with.** While bound, every regular account comes from the server and the
client's own accounts are shadowed. Root ships without a password. If the
server disappears while the mount is up, there may be nobody left to log in as
on the client. The `/Local` fallback only helps once `/Network` is genuinely
gone.

**Any machine can advertise `_nextbsd-ds._tcp`, and there is no authentication
of the server.** `dsjoin` binds to whatever answers the name you give it and
takes its property lists as the truth: uids, group memberships, `admin`
membership and password hashes. The NFS mount is plain NFSv3 and does not
verify the server either. Use this on a network you trust.

**`dsdemote` does not notify bound clients.** There is no notification
protocol. A client of a demoted server stays bound, fails to mount at its next
boot, and reads as standalone in the meantime. Run `dsleave` on each client;
it works whether or not the server can still be reached.

## See also

- **[User Management](User-Management)** — the account tools and the property lists they write
- **[Service Management with launchd](Service-Management-with-launchd)** — the four jobs these commands load and unload
- **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)** — the static service file `dspromote` writes
- **[Setting the Hostname](Setting-the-Hostname)** — the name a server advertises under
- **[Filesystem Layout](Filesystem-Layout)** — the `/Local` and `/Network` domains
- `dspromote(8)`, `exports(5)`, `mountd(8)`, `nfsd(8)`, `createhomedir(8)`
