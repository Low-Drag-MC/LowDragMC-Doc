# Hierarchy and Inspector

The **Hierarchy** is the prefab's tree of objects. The **Inspector** shows the selected object: its own settings and its components.

## Hierarchy

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/hierarchy.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/hierarchy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/hierarchy.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/hierarchy.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| To | Do |
| --- | --- |
| Add an object | Right-click its parent → **Add Child Object** |
| Rename it | Select it, then type in **Name** at the top of the Inspector |
| Move it under another object | Drag its row onto the other row |
| Move it before or after another | Drag it onto the top or bottom edge of the other row |
| Duplicate it | Right-click → **Duplicate** |
| Copy it under another object | Right-click → **Copy**, then right-click the new parent → **Paste as Child** |
| Delete it | Right-click → **Remove Object** |
| Hide it while you work | The eye at the start of its row. Only the editor hides it; the prefab is unchanged |
| Find it | Type in the search box above the tree |

An object under a bone moves with that bone as the model animates: a hat on `head`, a sword on `grip_r`.

The search box takes part of a name, ignoring case. `body > hand` finds a `hand` somewhere under `body`; `/arm_[lr]/` is a regular expression.

Dropping a model or a prefab from Resources onto a row puts it under that row. A prefab placed inside another has a **Prefab** submenu as well (open, apply, revert, unpack): see [Nested Prefabs and Overrides](../prefabs/nested-prefabs.md).

## Inspector

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/inspector.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/inspector.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/inspector.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/inspector.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

### The Object's Own Rows

| Row | Is |
| --- | --- |
| **Name** | The object's name |
| **Enabled** | Off: the object and everything under it does nothing |
| **Visible** | Off: the object and everything under it is not drawn |
| **Worn As** | Only on the prefab's root: how the prefab is worn when nobody says, see [Simulation](./simulation.md#play-as-player) |
| **Position**, **Rotation**, **Scale** | Where the object is, relative to its parent |

### Components

Each component has a header, then its settings.

| Part of the header | Does |
| --- | --- |
| Switch | Turns the component on or off |
| Name | Click to fold or unfold its settings |
| **⋯** | **Move Up**, **Move Down**, **Remove Component** |

A **?** beside a setting explains it when you hover it.

### Adding a Component

<figure>
<img src="/assets/entitystudio/editor/add-component.webp" alt="The Add Component list, grouped, with a search box">
<figcaption><b>Add Component</b>, at the bottom of the Inspector.</figcaption>
</figure>

Type to filter the list, then double-click a component, or pick it with the arrow keys and press **Enter**.

## History

Every change goes into **History**, the tab beside the Inspector.

| To | Do |
| --- | --- |
| Undo | **Ctrl+Z** |
| Redo | **Ctrl+Y** or **Ctrl+Shift+Z** |
| Go back to any step | Click it in History |

History keeps the last 20 steps.
