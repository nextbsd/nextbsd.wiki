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

## The commands

> **In review, not yet on an image.** The five commands below arrive together
> in [nextbsd-userland#291](https://github.com/nextbsd/nextbsd-userland/pull/291).
> Until that merges, the versions on your machine are the ones from base and
> they write `master.passwd`, as described above. They have to land together:
> a tool that creates a directory account is not much use while the tool that
> changes its password still refuses to touch one.

Each of these keeps the name and the shape you know. What changes is where the
record goes, and a few places where this system cannot honestly do what the
familiar tool does. Those are listed rather than left to be discovered.

### `adduser(8)`

Six questions: username, full name, shell, whether the account administers the
machine, and the password twice. Then a summary and a confirmation.

```sh
adduser                       # ask everything
adduser --admin -c "Joe" joe  # ask only for the password
adduser -w none -c "Kiosk" kiosk
```

Giving a name on the command line turns off the questions, so it can be
scripted. The password is the exception and is never defaulted silently.

**Different here:** no prompts for the home directory, login class or
password ageing, because the records have no such fields. A batch file has six
colon-separated fields rather than ten, for the same reason, and carries a
`#format: nextbsd-1` line so a later format can be told apart.

### `passwd(1)`

```sh
passwd              # your own
passwd joe          # someone else's, root only
passwd -l joe       # lock, keeping the password underneath
passwd -u joe       # unlock, restoring it
passwd -d joe       # no password at all
```

An account is edited wherever it already lives, so `passwd root` reaches
`master.passwd` and `passwd joe` reaches the property lists, with nothing to
choose.

**Different here:** `-d`, `-l` and `-u` work only on directory accounts.
`master.passwd` has its own conventions for a disabled account and
`vipw(8)` is the tool for those.

### `chpass(1)`, `chfn(1)`, `chsh(1)`

```sh
chsh -s /bin/sh          # your shell
chfn -f "Joe Maloney"    # your full name
chpass                   # print your record
```

**Different here, and worth knowing:** the three names are not
interchangeable. On other BSDs they are one command and any of them will edit
anything. Here `chfn` only changes the name and `chsh` only the shell. A
command called `chsh` that can quietly rewrite your full name is a trap.

There is also no editor session, since there are only two editable fields, and
a user changing their own record is asked for their password first. That last
one is an addition: the record is owned by root and the tool is setuid, so file
ownership proves nothing about who is at the keyboard.

`ypchpass`, `ypchfn` and `ypchsh` exist only to say that NIS is not supported.

A system account is a different matter. It lives in `/etc/master.passwd` and has
the fields the property lists do not model — login class, password ageing, an
expiry date — so it gets FreeBSD's `chpass`, vendored into this one, with the
full `$EDITOR` session it has always had. You do not have to say which kind of
account it is: it is looked up, and wherever it lives decides.

### `rmuser(8)`

```sh
rmuser joe               # asks, and defaults to yes
rmuser --keep-home joe   # leave the files
rmuser -y joe kate       # ask nothing
```

Removes the record, every group membership, the crontab, queued `at` jobs, the
processes and, unless told otherwise, the home.

`adduser` gives each account a group of its own — same name, same gid, no other
members — and `rmuser` removes that group with the account. All three have to
hold: a group that only shares the name, or that still has members, belongs to
somebody and is left alone. Without this every removed account would leave an
orphan group behind, and the next account given that gid would inherit a group
named after somebody else.

**Different here:** the home question defaults to yes. Removing the last member
of the `admin` group is refused without `-y`, because root has no password and
that would leave single-user mode as the only way back in. The mail spool and
System V IPC objects are not cleaned up: there is no mail transport, and IPC
removal is unverified against this kernel.

### `pw(8)`

```sh
pw useradd joe                    # a regular account
pw usershow joe
pw groupmod staff -m joe
```

`pw` decides which store to use and you do not have to. An existing account is
edited where it lives. A new one is a system account if its id is 999 or below,
if its name begins with an underscore, or if it has no login shell and nowhere
to live. Everything else is a directory account.

System accounts are handed to FreeBSD's own `pw`, with the command line
untouched. That `pw` is vendored into this one rather than run as a second
binary, so there is a single command at a single path. A package creating a
daemon user is served by exactly the code that has always served it, and
`/etc/pw.conf` is read as it always was.

**Different here:** `-L`, `-d` and `-l` are refused for a directory account,
naming the field that does not exist rather than ignoring the flag. All three
still work for a system account.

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
