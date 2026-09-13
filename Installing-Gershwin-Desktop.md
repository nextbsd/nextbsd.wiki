### Using the LiveCD from Gershwin Desktop recommended

There are LiveCD's with Gershwin Desktop preinstalled for AMD64, ARM64 ISO's image will come in the future.

https://github.com/gershwin-desktop/gershwin-desktop/tags

After logging in as admin, with no password, you can navigate to /System/Applications/Utiltiies to use the Installation Assistant to install.

### Manual installation

The following can be used to install Gershwin Desktop on the continuous image without a desktop manually:

```
pkg update
pkg install -y xlibre git
git clone https://github.com/gershwin-desktop/gershwin-developer.git /Developer
/Developer/Library/Scripts/bootstrap.sh
/Developer/Library/Scripts/checkout.sh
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