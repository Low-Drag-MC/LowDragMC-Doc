# Your First Entity

From a model file to an entity walking in your world: import, build, test in the editor, then into the game.

<figure>
<img src="/assets/entitystudio/getting-started/world-entity.webp" alt="The finished entity walking on the spot">
<figcaption>Where you will be at the end of this page.</figcaption>
</figure>

**You need:** ES [installed](./installation.md), a single-player world, and the model:

| File | What it is |
| --- | --- |
| <a href="/LowDragMC-Doc/entitystudio/es_player.glb" download>es_player.glb</a> | A Minecraft-style player: a skeleton, block meshes and 104 animation clips |

Any `.glb` or `.gltf` model works the same way; only the names differ. The model and its animations are MIT licensed: use them in your own projects freely.

## 1. Import the Model

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-import.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-import.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-import.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-import.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Run `/es editor`, then **File → New → Prefab → Empty**.
2. In **Resources**, open the **Source Model** page and its **global** folder.
3. Drag `es_player.glb` from your file manager onto the panel.
4. In the import dialog, keep **Source Model**. Under **Meshes**, untick **All**, then tick `body` and the arms that fit your skin.
5. Click **Import**, then **Confirm**.

The file carries more than one body. This tutorial needs two meshes, `body` and one pair of arms:

| Meshes in the file | What they are | Now |
| --- | --- | --- |
| `body` | Head, body and legs | ✔ |
| `arms_wide` | Arms for a classic skin (4 pixels wide, like Steve) | ✔ if your skin is classic |
| `arms_slim` | Arms for a slim skin (3 pixels wide, like Alex) | ✔ if your skin is slim |
| `layer_*` | The skin's outer layer: hat, jacket, sleeves, trousers | |
| `armor_*`, `cloak`, `elytra` | Armour, cape and elytra | |

::: tip Which arms?
You picked classic or slim when you set your skin, in the launcher or on minecraft.net. The wrong arms leave see-through strips on them.
:::

The model is now a **source model**: ES has read its skeleton, meshes, materials and clips, and lists them read-only in the Resources pages.

## 2. Put It in the Prefab

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-place.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-place.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-place.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-place.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Drag the `es_player` tile from the Source Model page into the **Hierarchy**.
2. Select `es_player` and unfold it.

| In the Hierarchy | Is |
| --- | --- |
| `es_player` | The model, with an **Animation** component already on it |
| `root` | The skeleton: every bone is an object |
| `body`, and `arms_wide` or `arms_slim` | The meshes, each with a **Skinned Mesh Renderer** |

::: tip Black and purple?
That is the missing-texture pattern. `es_player.glb` has no texture of its own: a Minecraft player's skin comes from the player. The next step gives it one.
:::

## 3. Give It a Skin

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-skin.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-skin.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-skin.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-skin.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. In **Resources**, open the **Material** page and its **global** folder.
2. Right-click an empty spot → **Add a New Resource**.
3. Double-click the new material. Set **Base Color** to **Player Skin**, then click **Save**.
4. Click the **Scene** tab to go back. Select `body`, unfold its **Skinned Mesh Renderer**, and drag the material onto **Material 0**.
5. Do the same for the arms.

**Player Skin** shows the skin of the player wearing the model, or your own skin on anything else.

## 4. Make It Walk

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-animate.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-animate.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-animate.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-animate.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Select `es_player` and unfold its **Animation** component.
2. In **Resources**, open the **Animation** group, then **Animation Clip**. The clips from the file are in the **cache** folder.
3. Search for `walk_forward` and drag it onto the **Clip** row.

The Scene plays it at once. The Animation component plays one clip, on a loop; try `idle` or `sprint_forward` too.

## 5. Save It and Try It in the Editor

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-play.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. **File → Save**. Name it `my_first_entity.esprefab` and click **Confirm**.
2. Click the **Game** tab. In its bar, set the mode to **Play as Player** and **Worn As** to **Skin**.
3. Press **Play**, the green button.
4. Click into the picture to play: you are wearing your entity, and the camera starts behind you. **Esc** gives the mouse back.
5. Press **Stop**, the red button.

Play runs the prefab in a **sandbox**: a temporary world of its own, so nothing you do there reaches your real world. The mode sets how the prefab goes in:

| Mode | The prefab | You |
| --- | --- | --- |
| Play as Player | Worn by you | Play it |
| Place (Living) | Placed in front of you, as a living entity that can take damage | Watch, flying freely |
| Place (Prop) | Placed in front of you | Watch, flying freely |

**Skin** hides your own model while you wear it, as the `skin` in step 7 does. [Simulation](../editor/simulation.md) covers every mode and way of wearing.

## 6. Spawn It in Your World

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-spawn.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-spawn.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-spawn.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-spawn.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Close the editor: **File → Exit**.
2. Run:

```mcfunction
/es spawn es:my_first_entity
```

The entity appears a few blocks in front of you, facing the way you face, walking on the spot.

## 7. Wear It Yourself

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-wear.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-wear.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-wear.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-wear.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

```mcfunction
/es mount @s body es:my_first_entity skin
```

Press F5 to see yourself: you are the model now. The last word says how it is worn:

| Ending | Your own model | Who moves you |
| --- | --- | --- |
| `skin` | Hidden | Minecraft, as always |
| `additive` (or nothing) | Still drawn, together with the prefab | Minecraft, as always |
| `replace` | Hidden | The prefab's own movement components |

This prefab has no movement of its own, so `skin` is the one to use. It plays its one clip whatever you do; making the animation follow what the player does is the job of an animation blueprint, in the Animation chapter.

## What You Just Used

| You did | It was | Read more |
| --- | --- | --- |
| Imported `es_player.glb` | A source model and its assets | [Core Concepts: Assets](./core-concepts.md#assets) |
| Built the tree in the Hierarchy | A prefab | [Core Concepts: Prefabs](./core-concepts.md#prefabs) |
| Set the Animation and the Skinned Mesh Renderer | Components | [Core Concepts: Components](./core-concepts.md#components) |
| Pressed Play | A simulation in a sandbox world | [Simulation](../editor/simulation.md) |
| `/es spawn`, `/es mount` | Entities | [Core Concepts: Entities](./core-concepts.md#entities) |

## Next

[Editor Tour](./editor-tour.md): the rest of the editor, panel by panel.
