NextBSD keeps regular user accounts in **DirectoryServices property lists**, not
in `/etc/master.passwd`. System accounts stay in `master.passwd`, as they do on
any BSD.

That split is finished on the lookup side and still in progress on the writing
side, so this page says plainly what is true today and what is coming. It will
grow a section per command as each one lands.

## Where an account lives

| Store | Holds | Looked up by |
|---|---|---|
| `/Local/Library/DirectoryServices/Users.plist` | regular users on this machine | `nss_directory_services` |
| `/Local/Library/DirectoryServices/Groups.plist` | groups on this machine | the same |
| `/Network/Library/DirectoryServices/` | the same two files from a directory server, when joined | preferred over `/Local` when present |
| `/etc/master.passwd` | root and system accounts | libc's `files` source |

`/etc/nsswitch.conf` asks the directory first and falls back:

```
passwd: directory_services files
group:  directory_services files
```

So an account in either store resolves, and a name in the directory wins.

**Homes are computed, not stored.** There is no home field in a record. A user
called `joe` has `/Local/Users/joe`, or `/Network/Users/joe` on a joined
machine. Nothing can give an account a home somewhere else, which is why the
tools do not offer to.

## Identity ranges

| Range | Use |
|---|---|
| 0-999 | system accounts, in `master.passwd` |
| 1000-4999 | unused, a deliberate gap |
| 5000 | the `admin` group, and the administrator account seeded with the image |
| 5001 and up | regular users and their private groups |

## What ships today

Every familiar command is present and works. **The ones from base still write
`master.passwd`**, so an account you create with them today is a system-store
account, not a directory one. It resolves and logs in normally; it simply is not
in the plists.

| Command | State today |
|---|---|
| `adduser`, `rmuser` | from base; write `master.passwd` |
| `passwd`, `chpass`, `chfn`, `chsh` | from base; write `master.passwd` |
| `pw` | from base; writes `master.passwd` |
| `vipw` | from base, and stays: it is the right tool for `master.passwd` |
| `createhomedir` | **NextBSD's own**, builds a home from the user template |

### `createhomedir(8)`

The one account tool that is already NextBSD's. It builds or repairs a home from
`/System/Library/User Template`, which is where the folder set and the shell dot
files come from, and it never overwrites a file that already exists.

```sh
createhomedir -u joe        # one user
createhomedir -a           # every user who has no home yet
createhomedir -c -u joe     # check, without creating anything
```

It only touches homes under `/Local/Users` and `/Network/Users`, so it cannot
disturb `/root` or a system account.

### The administrator account

An image seeds one account, `admin`, uid and gid 5000, with **no password**, and
in the `admin` group. `/etc/sudoers` grants `%admin`, so it can use `sudo`
without one.

The console logs it in automatically, but only while all of the following hold:
it is the only account in the directory, it is named `admin`, and it still has
no password. Set a password on it, or add a second account, and the automatic
login stops. Nothing needs to be turned off.

**Setting a password on it needs a hand edit today.** This is the sharpest
consequence of the writing side being unfinished, so it is worth stating
carefully.

`passwd` from base refuses any account it did not get from `/etc/master.passwd`
or NIS. It checks the source the account was resolved from and errors out:

```
Sorry, `passwd' can only change passwords for local or NIS users.
```

`admin` comes from the directory, so that is exactly what happens. Until
NextBSD's own `passwd` lands there is no shipped command that will set its
password, and `pw` is not a substitute: it would write a second, separate
`admin` into `master.passwd`, which the directory entry would then shadow.

So do it by editing the record. Generate a hash, then replace the
`noPassword` key with a `passwordHash` one:

```sh
openssl passwd -6                 # prompts, prints a $6$... hash
vi /Local/Library/DirectoryServices/Users.plist
```

The record becomes:

```xml
    <key>passwordHash</key>
    <string>$6$...</string>
```

with the `<key>noPassword</key><true/>` pair removed. Nothing needs restarting;
the next lookup reads the file.

That also stops the automatic console login, because the rule requires the sole
account to still have no password.

### Root

Root ships **disabled**, Darwin-style: the password field in `master.passwd` is
`*`, which no password can ever match, and the shell is `/bin/sh`. You reach
root through `sudo` from an `admin` member.

To give root a password, which is the equivalent of Darwin's `dsenableroot`:

```sh
sudo passwd root
```

## What is changing

NextBSD is replacing the account tools with its own, at the same paths, so that
`adduser` and `passwd` write the directory for a regular user and
`master.passwd` for root and system accounts, choosing by uid. The commands keep
their names and their flags; what changes is where the record goes.

They have to arrive together rather than one at a time, for the reason above:
a tool that creates a directory account is not much use while the tool that
changes its password still refuses to touch one. `passwd` in particular cannot
simply be wrapped, which is why it is being replaced rather than adapted.

Tracked as
**[EPIC: E18](https://github.com/nextbsd/nextbsd/issues/495)**. As each command
lands, it gets a section here with its usage and, where its behaviour differs
from the BSD you may know, the difference stated plainly rather than left for
you to discover.

Two divergences already decided, so you can plan around them:

- **`chfn` and `chsh` edit only their own field.** On FreeBSD the two names are
  synonyms for `chpass` and either can edit anything. Here `chfn` takes only the
  real name and `chsh` only the shell.
- **A batch file for `adduser` has six fields, not ten.** The four dropped name
  things a property list cannot hold, and keeping them as empty columns would
  imply they might work.

## See also

- **[Filesystem Layout](Filesystem-Layout)** — why accounts live under `/Local/Library`
- **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)** — the mechanism a directory server uses to announce itself
- `createhomedir(8)`, `nsswitch.conf(5)`, `pw(8)`, `vipw(8)`
