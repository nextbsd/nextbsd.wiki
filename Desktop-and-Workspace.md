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

## Window mode: stacking or tiling

**Window mode** chooses whether windows overlap (**Stacking**) or WindowServer lays them out side by side (**Tiling**).

- **NeXT always stacks.** The pop-up is off in the NeXT style, and choosing NeXT goes back to stacking.
- **Mac** keeps its menu bar while tiling. The focus, and with it the menu bar, moves only when you click a window or open an app, never because the pointer passes over another tile.
- **Windows** puts the menus in each tile. The tile under the pointer has the focus.

The **Tiling** section sets the layout (Dwindle or Master), the gaps between and around windows, and a border around the active window. WindowServer's tiling keys use the **⌘⌥** modifier (`TilingModifier`). Its settings are in `/System/Library/Preferences/org.nextbsd.WindowServer.plist`.

Tiling in the Mac style is still being finished (nextbsd/nextbsd#709): every app should be drivable from the keyboard alone, and this page will list the keys.

## Appearance: Dark and Light

**Appearance** switches every app between **Dark** (the default) and **Light** at once, including menus that are already open.

## Menus

NeXT menus are rounded, frosted panels: what's behind them is blurred, as on a Mac, so they stay readable over any window or background. Key equivalents show as symbols: ⌘ Command, ⌥ Option, ⌃ Control, ⇧ Shift.

Switching the menu style while windows are open is safe:

- A window that ends up under the NeXT menu moves just clear of it.
- A menu that was open closes.
- The menu keeps its order (About and Preferences at the top, Quit at the bottom).

## Desktop icons

With desktop icons on, the desktop shows:

- **NextBSD**, the startup disk, like Macintosh HD on a Mac;
- each disk as it's connected (a USB stick, an SD card, another drive);
- what's in your **Desktop** folder (`~/Desktop`).

**Preferences → Desktop → Desktop icons** chooses: **Use style default**, **Show** or **Hide**. The Mac and Windows styles show them; NeXT doesn't, as NeXTSTEP didn't, but **Show** turns them on there too. Tiling never shows them, since its windows cover the desktop, and the pop-up is greyed out. Choosing a style goes back to its default.

Icons fill from the top right (from the top left in the Windows style), clear of the menu bar and the Dock, and stay where you put them. **Clean Up** and **Sort By** arrange them again.

| On the desktop | What it does |
|---|---|
| Click, Shift-click, ⌘-click, or drag a box around icons | Choose them |
| Double-click, Return, Enter or ⌘↓ | Open (a folder or disk in a File Viewer) |
| F2, or a slow second click on the name | Rename |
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
| Return or Enter | Open the chosen items, as a double click does |
| ⌘↓ | Open, as on a Mac |
| F2 | Rename the chosen item (Escape cancels) |
| Typing a name | Jump to the first item that starts with it |
| ⌘N | New File Viewer |
| ⌘F | Search |

Rename is also in the **File** menu, and a slow second click on a name starts renaming it. Right-click between items for **New Folder** and **Paste Item**; **Make Alias** puts a link to an item next to it.

### The startup disk

Opening **NextBSD** (`/`) shows only NextBSD's own folders: **Local**, **Network**, **System**, **Volumes** and **Developer**. The rest of the system (bin, etc, usr, var and so on) shows with **Show hidden files and directories** (Preferences → General, or the View menu), which is off until you turn it on.

## Your Applications folder

Every account's **Applications** folder (`~/Applications`) has **Software** and **Terminal** in it from the start. They're links to the apps in `/System/Applications`, so they work wherever your home is, on `/Local` or `/Network`. Workspace puts back either link if it's missing when you log in. Apps you install for yourself go in this folder too.
