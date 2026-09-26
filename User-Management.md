NextBSD keeps regular user accounts in **DirectoryServices property lists**, not
in `/etc/master.passwd`. System accounts stay in `master.passwd`, as they do on
any BSD.

Every account tool is NextBSD's own and writes whichever store the account
belongs in. This page says where a record goes, and, for each command, where
its behaviour differs from the BSD you may know.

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

## Which tool writes where

Every familiar command is present, at its usual path, and each one knows
which store it is working on. You do not pick.

| Command | Writes |
|---|---|
| `adduser`, `rmuser` | the property lists; a system account is refused and sent to `pw` |
| `passwd`, `chpass`, `chfn`, `chsh` | whichever store the account is already in |
| `pw` | either, chosen by the account's shape; the `master.passwd` side is FreeBSD's own `pw`, vendored in |
| `vipw` | from base, and stays: it is the right tool for `master.passwd` |
| `createhomedir` | nothing in either store; it creates the home directory |

### `createhomedir(8)`

Creates a home directory, mode 0755 and owned by the user, **and nothing inside
it**. `adduser` runs it once the record is written, and `/etc/pam.d/login` and
`sshd` run it at login for an account that has no home, so by hand it is for
the cases those miss: a plist restored or copied from another machine, or an
account written by something other than `adduser`, such as Gershwin's `dscli`.
An existing home is left alone.

```sh
createhomedir -u joe        # one user
createhomedir -a -v         # every user who has no home yet, naming each
createhomedir -n -u joe     # dry run: say what would be created, create nothing
```

Only homes under `/Local/Users` and `/Network/Users` are considered: `-c`
limits it to the first, `-s` to the second, and `-b`, the default, means both.
On a directory server only `/Local/Users` is used and `-s` is refused, since
`/Network` there could only be the machine's own export seen back through a
mount. A uid of 999 or below is skipped whatever its home field says, so
`/root`, `/var/empty` and `/nonexistent` stay as they are.

It used to copy `/System/Library/User Template` into the new home, nine
folders and a `.zshrc`. That tree is gone. Gershwin's Workspace creates the
standard folders at startup, so a second set shipped here only produced two of
some and none of others, and `/etc/zprofile` and the global zshrc mean an
account needs no dot files of its own.

### The administrator account

An image seeds one account, `admin`, uid and gid 5000, with **no password**, and
in the `admin` group. `/etc/sudoers` grants `%admin`, so it can use `sudo`
without one.

The console logs it in automatically, but only while all of the following hold:
it is the only account in the directory, it is named `admin`, and it still has
no password. Set a password on it, or add a second account, and the automatic
login stops. Nothing needs to be turned off.

**Setting a password on it** is `passwd`, as `admin` itself or as root:

```sh
passwd                # as admin: nothing is asked first, there is no old password
sudo passwd admin     # the same, from root
```

`passwd` edits an account where it lives, so this writes `Users.plist` and
nothing needs restarting; the next lookup reads the file. It also stops the
automatic console login, because the rule requires the sole account to still
have no password.

### Root

Root ships **disabled**, Darwin-style: the password field in `master.passwd` is
`*`, which no password can ever match, and the shell is `/bin/sh`. You reach
root through `sudo` from an `admin` member.

To give root a password, which is the equivalent of Darwin's `dsenableroot`:

```sh
sudo passwd root
```

## The commands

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

The account gets a private group of its own, same name and same gid, unless
`-g` names an existing one, and its home is created by `createhomedir` once
the record is written; `-D` skips that.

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

## On a joined machine

A machine bound to a directory server reads its accounts from the server's copy
of the property lists under `/Network`, and those records are the server's to
change. So `adduser`, `rmuser`, `passwd`, `chpass` and `pw` all refuse there,
before touching anything, and exit 2:

```
passwd: this machine is joined to ds.example.net; change the password there
```

Each names the server, read from
`/Local/Library/DirectoryServices/Binding.plist`, and says what to do instead:

| Command | Says |
|---|---|
| `adduser` | create the account on the server |
| `rmuser` | remove the account on the server |
| `passwd` | change the password there |
| `chpass`, `chfn`, `chsh` | change the record there |
| `pw` | change the account there |

Two things are exempt. `pw usershow` and `pw groupshow` still answer, because
reading is fine on a client and reporting what the server says is useful. And
the server itself is never refused: it is recognised by
`/Local/Library/DirectoryServices/Domain.plist`, which is asked about first, so
a server that happens to have `/Network` mounted does not mistake its own
export for somebody else's domain. Joined means
`/Network/Library/DirectoryServices/Domain.plist` is present. A machine that
was never joined, or whose mount is not up yet at boot, is standalone, and the
tools behave exactly as they always did.

## See also

- **[Filesystem Layout](Filesystem-Layout)** — why accounts live under `/Local/Library`
- **[Directory Services](Directory-Services)** — sharing these accounts with other machines, and why the tools refuse on a bound client
- **[Advertising Services with Bonjour](Advertising-Services-with-Bonjour)** — the mechanism a directory server uses to announce itself
- `createhomedir(8)`, `nsswitch.conf(5)`, `pw(8)`, `vipw(8)`
