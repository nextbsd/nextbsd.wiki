Running NextBSD on an M-series Mac using [UTM](https://mac.getutm.app/), from
download through to an optional [Gershwin](https://github.com/gershwin-desktop)
desktop. For QEMU on other platforms, see [Getting Started](Getting-Started).

## Download the image

Grab the latest ARM64 ISO image from the [continuous release](https://github.com/nextbsd/nextbsd/releases/tag/continuous).

## Create the VM

* Click + to open the VM creation wizard

* Click Virtualize on the first screen named Start

* Click Linux under Preconfigured

* Leave the default settings and click Continue on the Hardware screen

* On the virtualization screen also leave the default settings but click Browse to choose the ISO, select the ISO, and click continue

* On the storage screen leave the default settings and click Continue

* On the Shared Directory screen leave the default settings and click Continue

* Name the VM NextBSD or whatever you like and click Save


### Optionally enable bridged mode (required for ssh)

* Right click the new VM

* Click edit and select Network

* On the Network screen select Bridged (Advanced) for network mode
  * For wifi Automatic may not work and an adapter may need to be chosen for bridged interface on this screen!

<img width="100%" alt="Screenshot of the login window" src="https://github.com/user-attachments/assets/e61fa4a5-e505-46a7-bb4b-ba93bab1cb78" />

## Installing NextBSD

* Boot the VM. The console logs you in automatically as `admin`. Type the following

```sh
sudo nextbsd-installer
```

* Click enter on the first screen and select the disk normally `vtbd0` and press enter

* Press right arrow to select Shut Down and press enter on the final screen

* After the VM is powered down click CD/DVD and click clear to eject the media used for the install

### Optionally installing Gershwin Desktop

After installation the UTM VM console logs you in automatically as `admin`, or use this command to ssh remotely from your Mac

```sh
ssh admin@virt-10-0
```

In the case of multiple NextBSD VM's you can confirm the hostname by typing `hostname` in the UTM VM console.

These steps need root, so start a root shell first with `sudo -i`. The following process will install the bleeding edge version of Gershwin Desktop from developer branches which is more useful for testing resolution change functionality and other new items.

```sh
sudo -i
pkg update
pkg install -y NextBSD-xlibre NextBSD-toolchain   # NextBSD-toolchain provides git
git clone -b dev https://github.com/gershwin-desktop/gershwin-developer.git /Developer
/Developer/Library/Scripts/bootstrap.sh
BRANCH=dev /Developer/Library/Scripts/checkout.sh
cd /Developer && make install
. /System/Library/Makefiles/GNUstep.sh
dscli init
cd /System/Library/LaunchDaemons/
REPO=https://raw.githubusercontent.com/gershwin-desktop/gershwin-desktop/main
BASE=$REPO/targets/nextbsd/overlays/System/Library/LaunchDaemons
fetch $BASE/org.gnustep.gdomap.plist
fetch $BASE/org.freedesktop.dbus-system.plist
fetch $BASE/io.github.gershwin-desktop.dshelper.plist
fetch $BASE/io.github.gershwin-desktop.loginwindow.plist
reboot
```

After the reboot is complete you can log in as `admin` with no password at the Gershwin login window.  Passwords can be set and users can be managed with `sudo dscli`.

![Screenshot of the Gershwin desktop](https://github.com/user-attachments/assets/8b0bfe69-73cc-41af-8817-d343c47b35cd)

## Where next

- [Command Reference](Command-Reference) — the Darwin-derived commands worth trying first
- [Service Management with launchd](Service-Management-with-launchd) — there is no `rc.conf` here
- [Installing Packages](Installing-Packages) — pointing `pkg` at the NextBSD repository
