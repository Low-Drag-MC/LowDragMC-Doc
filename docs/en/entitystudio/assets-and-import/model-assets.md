# Skeletons, Meshes, Materials and Clips

The four kinds of asset a model brings, what each one is for, and where to change it.

| Asset | Is | Its editor | From a source model |
| --- | --- | --- | --- |
| Skeleton | The bones, and how they hang together | Bones, a preview, blend profiles | Read-only; **Create Copy** makes one you can change |
| Mesh | The shape, and how it bends with the bones | None: its tile shows it as wireframe | Read-only |
| Material | How a mesh is drawn | Type, shader, colours and textures, render state | Read-only |
| Animation Clip | The bones' poses over time | Settings, a preview and a timeline | Read-only; **Create Editable Copy** makes one you can change |

## Materials

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/material-edit.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/material-edit.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/material-edit.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/material-edit.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>A new material that draws Minecraft's diamond block texture.</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/assets/material-editor.webp" alt="The material editor">
</figure>

| Setting | Choices |
| --- | --- |
| **Type** | **Shader** for your own meshes; **Equipped Armor**, **Player Cape** and **Equipped Elytra** draw what the wearer has on |
| **Shader** | **Lit** (shaded by the world's light), **Unlit**, **Lit Decal**, **Enchantment Glint** |
| **Base Color**, **Emission** | Where the colour comes from, below, and a tint |
| **Render State** | **Blend** (opaque, cutout, translucent, additive), **Two Sided**, **Cutoff** for cutout |

Each texture setting has a source:

| Source | Draws | For example |
| --- | --- | --- |
| **Texture** | A texture file, by its name | A texture that came with the model |
| **Player Skin** | The skin of the player wearing it | A player model, as in [Your First Entity](../getting-started/first-entity.md#_3-give-it-a-skin) |
| **World UI** | A world UI the prefab draws | A screen on a machine |
| **White** | Plain white, so the tint is the colour | A solid colour |
| **Game Texture** | Any texture of Minecraft or a mod, by **Location** | `minecraft:textures/block/diamond_block.png` |
| **Atlas Sprite** | A sprite of a texture atlas | A block's texture as the game stitches it |

Press **Save** for the changes to reach the files; until then they live only in the editor's tab.

::: tip Changing an imported material
Materials imported with a source model are read-only. Make a new material (**Add a New Resource** in your folder), set it up, and drag it onto the renderer's material row instead.
:::

## Animation Clips

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/clip-copy.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/clip-copy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

<figure>
<img src="/assets/entitystudio/assets/clip-editor.webp" alt="The clip editor: settings, preview and timeline">
</figure>

| Part | Holds |
| --- | --- |
| **Basic Settings** | Loop, root motion, additive, duration, frame rate, and what the preview shows |
| **Preview** | The clip played on a model |
| **Timeline** | Notifies, curves and sync markers, covered in the Animation chapter |

Imported clips are read-only: right-click one → **Create Editable Copy** saves a copy in a folder you pick, and opens it.

## Skeletons

<figure>
<img src="/assets/entitystudio/assets/skeleton-editor.webp" alt="The skeleton editor: bones, preview and blend profiles">
</figure>

Double-click a skeleton to see its bones and try them in the preview. Its own settings are **blend profiles**, which the Animation chapter covers.

## Meshes and Textures

A mesh has no editor: renderers use it as it was imported. Textures are not assets of their own: they are image files written beside the materials that use them.
