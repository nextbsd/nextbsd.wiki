NextBSD runs on the **Raspberry Pi 5 family** (Pi 5, Pi 500 and Pi 500+, BCM2712), from the Pi image or installed onto SD, NVMe or USB. This page collects what is specific to the Pi: display resolution and performance, and editing `config.txt` on an installed system.

## Display resolution and performance

On a 4K monitor the Pi drives the panel at its full 3840×2160 and draws the desktop at 2× (HiDPI), so it looks like 1920×1080 but the GPU fills **four times as many pixels**. Switching the panel itself to 1920×1080 draws the same desktop at 1× and makes everything on screen noticeably faster: window moves, scrolling, video, the Browser.

### Switch to 1920×1080 (and back)

Use **Displays.app** (System Applications), or `wsctl` in Terminal as root:

```sh
# Which display is it, and what can it do?
/usr/libexec/WindowServer/wsctl displays
/usr/libexec/WindowServer/wsctl displays modes 1

# Drive the panel at 1920x1080, 60 Hz, then keep the change.
/usr/libexec/WindowServer/wsctl displays 1 mode 1920x1080@60.00 confirm
/usr/libexec/WindowServer/wsctl displays keep
```

`1` is the display's id from the first column of `wsctl displays`, and the mode must be one that `wsctl displays modes 1` lists. `confirm` makes it a trial change, the way Displays.app asks "Keep this display setting?": `wsctl displays keep` saves it, and `wsctl displays revert` goes back to the previous mode. Run the `keep` only once the picture looks right.

To go back to 4K:

```sh
/usr/libexec/WindowServer/wsctl displays 1 mode 3840x2160@59.99 confirm
/usr/libexec/WindowServer/wsctl displays keep
```

or `wsctl displays 1 mode preferred confirm` for the monitor's own preferred mode.

Check the result with `wsctl displays`: `panel=1920x1080@60.00 scale=1` is the fast mode; `panel=3840x2160@59.99 scale=2` is full 4K.

### It stays after a reboot

The choice is saved per monitor in `/Local/Library/Preferences/org.nextbsd.windowserver.displays.plist` (for example `AUS-aa35-01010101/mode = 1920x1080@60000`), and WindowServer applies it every time it starts. Nothing in `config.txt` is needed for the desktop.

### Why not set the resolution in config.txt?

The desktop is drawn by the kernel mode-setting driver through WindowServer, not by the firmware, so the firmware's video settings don't reach it. And the firmware itself was measured to **ignore** `hdmi_group`/`hdmi_mode` and `framebuffer_width`/`framebuffer_height`: it reads the monitor's EDID and picks the mode itself. Those lines only ever affect the boot screen before WindowServer starts, and on the Pi even that is decided by EDID. Use Displays.app or `wsctl displays` for resolution.

## Editing config.txt on an installed system

`config.txt` is read by the Pi's EEPROM bootloader at power-on. It lives on the small **FAT boot partition** (slice 1) of the disk the Pi boots from, not on the root file system, and it isn't mounted while NextBSD runs. Edit it when you need a firmware setting: a device-tree overlay or parameter, `usb_max_current_enable`, `enable_uart`, `hdmi_force_hotplug`, and so on. The comments in the file explain every line it ships with.

### Step by step

1. **Find the boot disk's FAT partition.** It is slice 1 of the disk you installed to:

   | Installed on | FAT partition |
   |---|---|
   | NVMe | `/dev/nda0s1` |
   | microSD | `/dev/mmcsd0s1` (or `/dev/sdda0s1`) |
   | USB disk | `/dev/da0s1` |

   `gpart show` lists the disks; the boot disk has a small `fat32lba` slice 1 (100 MB) and a large `freebsd` slice 2.

2. **Mount it** (as root):

   ```sh
   mkdir -p /tmp/bootfat
   mount -t msdosfs /dev/nda0s1 /tmp/bootfat
   ```

3. **Back it up**, so you can undo the change:

   ```sh
   cp /tmp/bootfat/config.txt /root/config.txt.backup
   ```

4. **Edit it** with any editor (`pico`, `nano`, `ee` or `vi`):

   ```sh
   pico /tmp/bootfat/config.txt
   ```

   Change or add one setting at a time, so that if the Pi doesn't boot you know which line did it. Keep `kernel=u-boot.bin`, `arm_64bit=1`, `enable_uart=1` and `dtparam=pciex1` as they are: the installed system needs them to boot.

5. **Write it and unmount it**:

   ```sh
   sync
   umount /tmp/bootfat
   ```

6. **Reboot** (`shutdown -r now`, or Restart in the Workspace menu). The firmware reads `config.txt` only at boot.

### If the Pi no longer boots

Put the backup back from another computer: take the disk out (or put the microSD in a card reader), and the FAT partition shows up as an ordinary drive on macOS, Windows or Linux. Replace `config.txt` with your saved copy, or remove the line you added. On NVMe, boot the Pi from a NextBSD Pi image on a USB stick or microSD instead, mount `/dev/nda0s1` as above and fix the file from there.

## See also

- [Installing NextBSD](Installing-NextBSD): the Pi image and installing to NVMe, SD or USB.
- [ZFS](ZFS): how the Pi's FAT boot partition and ZFS pool fit together.
- [Updates and Boot Environments](Updates-and-Boot-Environments): kernel updates and going back on the Pi.
- [Hardware Support](Hardware-Support): drivers and kexts.
