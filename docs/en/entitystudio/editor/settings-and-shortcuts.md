# Settings, Layout and Shortcuts

Arrange the editor the way you work, change its keys, and look up every default shortcut.

## Settings

**File → settings**, or **Ctrl+Alt+S**. Unfold **settings** on the left for its pages. **Apply** or **Confirm** keeps your changes; **Cancel** drops them.

| Page | What you set there |
| --- | --- |
| **Appearance** | The editor's theme; **Window size** (how large the editor's text and controls are); **Open in Its Own Window** |
| **Keymap** | Every shortcut: search for an action, click its key and press a new one. **Reset to default** puts one back; a clash with another shortcut is pointed out |
| **Behavior** | Whether a project opens with the layout and Resources folder you left it with; how many recent projects File remembers |

<figure>
<img src="/assets/entitystudio/editor/settings-keymap.webp" alt="The Keymap page of the settings">
<figcaption>The <b>Keymap</b> page.</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/editor/settings-appearance.webp" alt="The Appearance page of the settings">
<figcaption>The <b>Appearance</b> page.</figcaption>
</figure>

## Layout

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/docking.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/docking.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/docking.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/docking.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| To | Do |
| --- | --- |
| Move a panel | Drag its tab. Drop it near the edge of another panel to split that panel, or on its tabs to join them |
| Resize panels | Drag the line between them |
| Fill the editor with one panel | Double-click its tab, or **Ctrl+M**; again to put it back |
| Float a panel in a window of its own | Right-click its tab → **Float in New Window**; **Dock Back** returns it |
| Close tabs | Right-click a tab → **Close**, **Close Others**, **Close All** |

The editor remembers the layout of each kind of document and opens the next one the same way.

## Its Own Window

The button at the top right of the editor, beside the close button, moves the editor into a desktop window of its own, with the game still running in the other. With two screens, put one on each. The same button docks it back into the game window.

## Default Shortcuts

### Everywhere

| Action | Key |
| --- | --- |
| Save / Save As | **Ctrl+S** / **Ctrl+Shift+S** |
| Open | **Ctrl+O** |
| Settings | **Ctrl+Alt+S** |
| Undo / Redo | **Ctrl+Z** / **Ctrl+Y** or **Ctrl+Shift+Z** |
| Copy / Cut / Paste / Duplicate | **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D** |
| Select all / Find | **Ctrl+A** / **Ctrl+F** |
| Next / previous tab | **Ctrl+Tab** or **Ctrl+PgDn** / **Ctrl+Shift+Tab** or **Ctrl+PgUp** |
| Maximize the panel | **Ctrl+M** |

### Scene

| Action | Key |
| --- | --- |
| No handles / Move / Rotate / Scale | **Q** / **W** / **E** / **R** |
| World or own axes | **X** |
| Fly | Hold the right button, then **W A S D**, **E** up, **Q** down, **Shift** faster |

### Simulation

| Action | Key |
| --- | --- |
| Play / Stop | **Alt+P** |
| Edit Mode | **Alt+E** |
| Fullscreen / back to the editor | **Alt+Enter** |
| Pause / Resume | **Pause** |
| Give back the mouse and keyboard | **Esc** |
| Select body: look at it / put it on the floor / delete it | **F** / **End** / **Delete** |

### Timelines

In editors with a timeline, such as clips, montages and sequences:

| Action | Key |
| --- | --- |
| Play / Pause | **Space** |
| Go to start / end | **Home** / **End** |
| Previous / next frame | **←** or **,** / **→** or **.** |
| Loop on or off | **L** |
| Slower / faster | **[** / **]** |

Every one of these can be changed under **Keymap**.
