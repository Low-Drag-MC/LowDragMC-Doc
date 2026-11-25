# Nested Prefabs and Overrides

A prefab can hold other prefabs: a sword in each hand, a hat, a backpack. Make the sword once as a prefab of its own, put it wherever it is needed, and a change to the sword reaches every one of them. Each place can still differ in a few settings: those are **overrides**.

```mermaid
flowchart LR
    S["Prefab sword"] --> A["In grip_r"]
    S --> B["In grip_l, overridden: gold"]
```

The sword on this page is the one made in [Objects and Components](./objects-and-components.md#adding-one).

## Putting a Prefab in Another

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/place-sword.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/place-sword.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/place-sword.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/prefabs/place-sword.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Open the prefab that will hold it: `my_first_entity`.
2. In **Resources**, on the **Assets** tab, open `ldlib2/assets/es/prefabs`.
3. Drag `sword.esprefab` onto a row of the Hierarchy. It goes under that object: on `grip_r`, it is in the right hand and moves with it.

Dropped on empty space, it goes under the root. Hold **Ctrl** while dropping it on a row for more choices: add it as a child, or replace that object with it.

| A nested prefab | Looks like |
| --- | --- |
| Its top object | A prefab icon on the row |
| Its objects | Blue names. They cannot be moved or deleted here, only in the sword prefab itself |
| Objects you add under it | Names starting with `+` |
| A prefab whose file is gone | Red. It is kept as saved until the file is back |

### The Prefab Row

<figure>
<img src="/assets/entitystudio/prefabs/prefab-header.webp" alt="The Inspector of a nested sword: Prefab 'sword' with Open, Overrides and Replace buttons above its own rows">
<figcaption>Selecting a nested prefab's top object adds a <b>Prefab</b> row to the Inspector.</figcaption>
</figure>

| Button | Does |
| --- | --- |
| **Open** | Opens the sword prefab itself, to change every sword |
| **Overrides** | Lists what this one sword changes, see below |
| **Replace...** | Swaps it for another prefab |

### Making a Prefab out of an Object

The other way round works too: drag a row of the Hierarchy onto the `prefabs` folder on the **Assets** tab. The object and everything under it become a new prefab, named after the object, and the row becomes a nested prefab of it. The root object cannot be dragged out this way.

Dragging the top of a nested prefab asks first: **Original Prefab** (a new prefab of its own) or **Prefab Variant** (see [Variants](#variants)).

## Overrides

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/overrides.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/overrides.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/overrides.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/prefabs/overrides.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Change anything on one nested sword and that change is an override: it belongs to this place only. The rest of the sword still follows the prefab.

| Counts as an override | Shown |
| --- | --- |
| A changed setting | A blue bar beside the row, its name in bold |
| An added component or object | The component's bar marked; the object's name starting with `+` |
| A removed component | A grey row, **Removed**, with **Revert** and **Apply Removal…** |

The top object's name, position and rotation are not counted: each place has its own anyway.

| To | Do |
| --- | --- |
| Undo one override | Right-click the row → **Revert** |
| Make it the prefab's own, for every sword | Right-click the row → **Apply to Prefab 'sword'** |
| See them all | **Overrides** in the Inspector |

<figure>
<img src="/assets/entitystudio/prefabs/overrides-dialog.webp" alt="The overrides list of the left sword: one changed item, with Revert and Apply buttons">
<figcaption><b>Overrides</b>: each change with its own <b>Revert</b> and <b>Apply…</b>, and <b>Revert All</b> and <b>Apply All</b> at the bottom.</figcaption>
</figure>

An override whose setting no longer exists in the prefab, because the prefab changed, is kept as unused; **Remove Unused** clears them.

When prefabs nest more than one deep, **Apply** offers each level: **Apply to Prefab** for the prefab the setting comes from, **Apply as Override in Prefab** to keep it as an override one level up.

## The Prefab Menu

<figure>
<img src="/assets/entitystudio/prefabs/prefab-menu.webp" alt="Right-click on the nested sword: the Prefab submenu with Open Prefab, Replace, Unpack and Unpack Completely">
<figcaption>Right-click a nested prefab's row → <b>Prefab</b>.</figcaption>
</figure>

| Entry | Does |
| --- | --- |
| **Open Prefab 'sword'** | Opens the sword prefab |
| **Replace...** | Swaps it for another prefab; its overrides are dropped |
| **Replace and Keep Overrides...** | Swaps it, keeping the overrides that still fit |
| **Revert All** / **Apply All to Prefab** | Every override of this place at once |
| **Unpack** | Turns it into plain objects: no longer linked to the prefab. A prefab nested inside it stays a prefab |
| **Unpack Completely** | The same, all the way down |

On a plain object, **Prefab → Replace...** swaps it for a prefab, and **Reconnect Prefab...** turns it into a placed prefab again, for instance after an **Unpack**: where it differs from the prefab is kept as overrides.

## Variants

<figure>
<img src="/assets/entitystudio/prefabs/variant-menu.webp" alt="Right-click a prefab file on the Assets tab: Create Prefab Variant">
<figcaption>Right-click a prefab's file → <b>Create Prefab Variant</b>.</figcaption>
</figure>

A **variant** is a prefab made of another prefab plus its own overrides: `sword_variant` is the sword, perhaps golden. Change the sword and the variant follows; change the variant and only the variant changes. Use one for a family: a zombie, and a zombie with a helmet.

## Rules

| Rule | Why |
| --- | --- |
| A prefab cannot hold itself, even several levels down | It would never end |
| Saving a prefab updates every open document that holds it | What you see is always the saved prefab plus the overrides |
| Placed in the world, a nested prefab is part of the tree | The entity does not know it was nested: it is one tree, built once |
