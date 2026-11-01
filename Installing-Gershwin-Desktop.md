### Using the Live ISO's from Gershwin Desktop recommended

Updated 10-30-2026

https://github.com/gershwin-desktop/gershwin-desktop/releases/tag/nextbsd-rc (more stable)
https://github.com/gershwin-desktop/gershwin-desktop/releases/tag/nextbsd-dev (more work in progress features, includes Software Update.app)

* Note the default login is admin with no password

ARM64 ISO's and image for RPI5 will come in the future.  

The nextbsd-rc images are kept more stable, nextbsd-dev is built from more current work in progress development branches of what is coming next before it is pushed to stable.

After logging in as admin, with no password, you can navigate to /System/Applications/Utiltiies to use the Installation Assistant to install.

### Manual installation

Install NextBSD to disk first using:

```
netbsd-installer
```

The following can be used to install Gershwin Desktop on the continuous image without a desktop manually:

```
pkg update
pkg install -y NextBSD-xlibre NextBSD-toolchain   # NextBSD-toolchain provides git
git clone https://github.com/gershwin-desktop/gershwin-developer.git /Developer
/Developer/Library/Scripts/bootstrap.sh
/Developer/Library/Scripts/checkout.sh
cd /Developer && make install
. /System/Library/Makefiles/GNUstep.sh
cd /System/Library/LaunchDaemons/
REPO=https://raw.githubusercontent.com/gershwin-desktop/gershwin-desktop/main
BASE=$REPO/targets/nextbsd/overlays/System/Library/LaunchDaemons
fetch $BASE/org.gnustep.gdomap.plist
fetch $BASE/org.freedesktop.dbus-system.plist
fetch $BASE/io.github.gershwin-desktop.dshelper.plist
fetch $BASE/io.github.gershwin-desktop.loginwindow.plist
reboot
```

To use the more cutting edge development branches which may have more issues:

* Note DBUS can be installed like above but it is being replaced by minibus + native distributed objects in dev

```
pkg update
pkg install -y NextBSD-xlibre NextBSD-toolchain   # NextBSD-toolchain provides git
git clone -b dev https://github.com/gershwin-desktop/gershwin-developer.git /Developer
/Developer/Library/Scripts/bootstrap.sh
BRANCH=dev /Developer/Library/Scripts/checkout.sh
cd /Developer && make install
. /System/Library/Makefiles/GNUstep.sh
cd /System/Library/LaunchDaemons/
REPO=https://raw.githubusercontent.com/gershwin-desktop/gershwin-desktop/main
BASE=$REPO/targets/nextbsd/overlays/System/Library/LaunchDaemons
fetch $BASE/org.gnustep.gdomap.plist
fetch $BASE/io.github.gershwin-desktop.dshelper.plist
fetch $BASE/io.github.gershwin-desktop.loginwindow.plist
reboot
```