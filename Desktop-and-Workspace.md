How the NextBSD desktop looks and behaves, and how to change it. Everything here is in **Workspace → Preferences** (⌘,), and changes apply at once to every running app.

## Styles: NeXT, Mac and Windows

**Preferences → Desktop → Choose your style** sets the whole look in one step, the way NeXTSTEP and Rhapsody offered NeXT, Mac and Windows interfaces:

| | NeXT | Mac | Windows |
|---|---|---|---|
| **Menus** | A floating menu at the top left, with tear-off submenus | A menu bar across the top of the screen | A menu bar inside each window |
| **Dock** | Down the right edge, as tiles | Along the bottom, on a see-through panel | Along the bottom as a taskbar: apps in the middle, the clock and Recycler at the right, a short line under running apps |
| **Title bar buttons** | Miniaturize at the left, close at the right | Close, minimize and zoom at the left | Minimize, maximize and close at the right |
| **Scrollers** | On the left, both arrows at the bottom | On the right, arrows together | On the right, an arrow at each end |

A style is a starting point. Each pop-up below the pictures (Menu style, Dock position, Dock style, Minimize windows, Scroller style, Window style) can be changed on its own, and **Use theme default** goes back to what the theme sets.

### Title bar buttons in the NeXT style

On the window you're working in, close is red and miniaturize amber. On the other windows they keep their colours, dimmed. A close button with a dot means the window has unsaved changes.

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

Rename is also in the **File** menu, and a slow second click on a name starts renaming it.

## Your Applications folder

Every account's **Applications** folder (`~/Applications`) has **Software** and **Terminal** in it from the start. They're links to the apps in `/System/Applications`, so they work wherever your home is, on `/Local` or `/Network`. Workspace puts back either link if it's missing when you log in. Apps you install for yourself go in this folder too.
