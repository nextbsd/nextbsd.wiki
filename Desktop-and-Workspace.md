How the NextBSD desktop looks and behaves, and how to change it. Everything here is in **Workspace → Preferences** (⌘,), and changes apply at once to every running app.

## Styles: NeXT, Mac and Windows

**Preferences → Desktop → Choose your style** sets the whole look in one step, the way NeXTSTEP and Rhapsody offered NeXT, Mac and Windows interfaces:

| | NeXT | Mac | Windows |
|---|---|---|---|
| **Menus** | A floating menu at the top left, with tear-off submenus | A menu bar across the top of the screen | A menu bar inside each window |
| **Dock** | Down the right edge, as tiles | Along the bottom, on a see-through panel | Along the bottom as a taskbar: apps in the middle, the clock and Recycler at the right, a short line under running apps |
| **Title bar buttons** | Miniaturize at the left, close at the right | Close, minimize and zoom at the left | Minimize, maximize and close at the right |
| **Scrollers** | On the left, both arrows at the bottom | On the right, arrows together | On the right, an arrow at each end |

A style is a starting point. Each pop-up below the pictures (Menu style, Dock position, Dock style, Minimize windows, Scroller style, Window style, Desktop icons) can be changed on its own, and **Use theme default** goes back to what the theme sets.

### Title bar buttons in the NeXT style

Miniaturize and close are small squares a shade lighter than the title bar (graphite in Dark, silver in Light), with their symbols. On windows you aren't working in they fade toward the title bar. A close button with a dot means the window has unsaved changes.

## Windows always stack

Windows overlap and float, in every style. **Preferences → Desktop** no longer has a **Window mode** or a **Tiling** section: tiled windows covered the desktop, so tiling never worked with desktop icons. A tiling mode saved before goes back to stacking the next time you log in.

## Appearance: Dark and Light

**Appearance** switches every app between **Dark** (the default) and **Light** at once, including menus that are already open.

## Menus

NeXT menus are rounded, frosted panels: what's behind them is blurred, as on a Mac, so they stay readable over any window or background. Key equivalents show as symbols: ⌘ Command, ⌥ Option, ⌃ Control, ⇧ Shift.

Switching the menu style while windows are open is safe:

- A window that ends up under the NeXT menu moves just clear of it.
- A menu that was open closes.
- The menu keeps its order (About and Preferences at the top, Quit at the bottom).

## Desktop icons

The desktop always shows what's in your **Desktop** folder (`~/Desktop`). **Preferences → Desktop → Desktop icons** chooses whether the disks are there too:

| Desktop icons | Shows | Default for |
|---|---|---|
| **Files and folders** | what's in `~/Desktop` | NeXT, Windows |
| **Files, folders and disks** | what's in `~/Desktop`, **NextBSD** (the startup disk, like Macintosh HD on a Mac), and each disk as it's connected (a USB stick, an SD card, another drive) | Mac |

**Use style default** follows the style, and choosing a style goes back to its default. Windows 11 doesn't put drives on its desktop either. There's no longer a way to hide the desktop icons: a **Hide** saved before reads as **Files and folders**, and **Show** as **Files, folders and disks**.

Icons line up from the top right (from the top left in the Windows style), clear of the menu bar and the Dock: the disks first, NextBSD at the top, then your files in the **Sort By** order. When something goes away (the disks when you switch to NeXT or Windows, a file you delete), the icons after it move up. An icon you drag somewhere stays where you put it; a disk you've moved keeps its place even while it's unplugged. **Clean Up** and **Sort By** let every icon line up again.

| On the desktop | What it does |
|---|---|
| Click, Shift-click, ⌘-click, or drag a box around icons | Choose them |
| Double-click, ⌘↓, or Return/Enter in the NeXT and Windows styles | Open (a folder or disk in a File Viewer) |
| F2, a slow second click on the name, or Return/Enter in the Mac style | Rename |
| ⌘⌫ | Move to the Trash |
| Typing a name | Choose the first icon that starts with it |
| Drag an icon | Move it; onto a folder or disk, move it there |
| Drag files from a File Viewer | Copy them to the Desktop folder, where they're dropped |

**Right-click** the desktop for **New Folder**, **Paste Item** (both where you clicked), **Clean Up**, **Sort By** (name, kind or date) and **Change Background…**. Right-click a file or folder for Open, Open With…, Get Info, Rename, Make Alias, Show in File Viewer, Add to Dock, Add to Favorites, Copy, Duplicate and Move to Trash; a disk for Open, Get Info and **Eject**. NextBSD itself can't be ejected.

### Ejecting a disk

**Eject** (on the desktop or in a File Viewer) unmounts every volume on the disk, then ejects it: it's safe to unplug once its icon goes. If an app still has a file open on it, the disk stays and Workspace says so. The person logged in at the screen can eject the disks they plugged in; the login window tells the system who that is.

## Desktop background

**Preferences → Background** chooses what's behind the windows: a colour, or an animated InnerSpace module. Modules live in `Library/InnerSpace` (`/System/Library/InnerSpace` for those that come with NextBSD).

**Solid Color** is the default for new accounts: NeXT slate in Dark, Gershwin grey in Light. **Options…** has a colour for each appearance (**In Dark** and **In Light**), each offering NeXT slate, Midnight blue, Deep teal, Plum, Forest, Black, Gershwin grey, Steel, Soft blue and Sand. Changing Appearance changes the colour at once.

**Tomorrow Never Knows** draws with OpenGL where the computer has it, and on the CPU where it doesn't (as in most virtual machines).

## File Viewer from the keyboard

A new File Viewer is ready for the keyboard at once: the keys go to its files, not the search field.

| Keys | What they do |
|---|---|
| Arrow keys | Choose an item. With nothing chosen, the first arrow chooses the first item. |
| Return or Enter | NeXT and Windows styles: open the chosen items, as a double click does. Mac style: rename the chosen item, as on a Mac |
| ⌘O or ⌘↓ | Open, in every style |
| F2 | Rename the chosen item, in every style (Escape cancels) |
| Typing a name | Jump to the first item that starts with it |
| ⌘N | New File Viewer |
| ⌘F | Search |

Rename is also in the **File** menu, and a slow second click on a name starts renaming it. The **window style** (Preferences → Desktop) decides what Return does: NeXTSTEP opened with a double-click or **File → Open**, and renamed by clicking the selected file's name in the icon path; Windows opens with Enter and renames with F2; a Mac renames with Return and opens with ⌘O.

Rename is greyed out, and Return, F2 and the slow click do nothing, for what can't be renamed: the startup disk, other disks, ZFS datasets (such as a home folder that's a dataset of its own), and anything in a folder you can't change, such as `/System`. In a sticky folder such as `/tmp`, only your own items can be renamed. Get Info's name field follows the same rule. Right-click between items for **New Folder** and **Paste Item**; **Make Alias** puts a link to an item next to it.

### The startup disk

Opening **NextBSD** (`/`) shows only NextBSD's own folders: **Local**, **Network**, **System**, **Volumes** and **Developer**. The rest of the system (bin, etc, usr, var and so on) shows with **Show hidden files and directories** (Preferences → General, or the View menu), which is off until you turn it on.

## Your Applications folder

Every account's **Applications** folder (`~/Applications`) has **Software** and **Terminal** in it from the start. They're links to the apps in `/System/Applications`, so they work wherever your home is, on `/Local` or `/Network`. Workspace puts back either link if it's missing when you log in. Apps you install for yourself go in this folder too.
