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

## Where next

- [Command Reference](Command-Reference) — the Darwin-derived commands worth trying first
- [Service Management with launchd](Service-Management-with-launchd) — there is no `rc.conf` here
- [Installing Packages](Installing-Packages) — pointing `pkg` at the NextBSD repository
