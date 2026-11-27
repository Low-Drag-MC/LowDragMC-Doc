# Importing Models

A model file becomes assets through the import dialog: a skeleton, meshes, materials, animation clips, and a physics asset if you ask for one.

| Format | |
| --- | --- |
| `.glb`, `.gltf` | Recommended: skeleton, skinned meshes, materials, animations |
| `.obj` | Meshes and materials, no skeleton or animations |
| `.fbx` | Not supported: export glTF from your modelling program, or convert it |

## Starting an Import

| Drop the file on, or use | You get |
| --- | --- |
| The **Source Model** page, or right-click it → **Import Model...** | The full dialog: Source Model or Separate Assets |
| The **Skeleton**, **Mesh**, **Material**, **Animation Clip** or **Physics Asset** page | Only that kind, as separate assets, into the folder the page shows |
| The **Assets** tab | **Import as** a type, into the folder open there |

Dropping works from any file manager: drag the file onto the editor.

## The Import Dialog

<figure>
<img src="/assets/entitystudio/assets/import-dialog-numbered.webp" alt="The import dialog for a file already in the project, its parts numbered">
</figure>

| # | Part | What it does |
| --- | --- | --- |
| 1 | **Import As** | **Source Model** or **Separate Assets**, see [Assets](./index.md#two-ways-to-import). Importing a file that is already a source model adds **Name Taken**: **Keep Both** or **Replace It** |
| 2 | What the file holds | One list per kind. **All** ticks or unticks the whole list; tick only what you need |
| 3 | **Settings** | How the model is brought in, below |
| 4 | **Import** | Imports, then shows a report |

### Settings

| Setting | Default | Change it when |
| --- | --- | --- |
| **Height in Blocks** | 1.9 | The model should stand at another height. It is made exactly this tall, whatever units it was exported in. 0 turns it off |
| **Scale Factor** | 1 | Height in Blocks is 0: one unit of the file becomes this many blocks |
| **Face Forward** | On | The model comes in back to front: turn it off for a model already made facing Minecraft's forward |
| **Create Physics Asset** | Off | You want ragdoll or physics bodies for the skeleton |
| **Clips Loop** | On | Most clips should play once |
| **Extract Root Motion** | On | The clips' travel should stay in the animation instead of moving the entity |
| **Extract Vertical Root Motion** | On | Jumps and crouches should stay in the animation |
| **Extract Root Motion Turn** | On | The root joint is the hips, and its sway should not turn the whole entity |
| **Bake Helper Joints** | Off | The rig blends badly because of a helper joint above the hips |

Every setting has a **?**: hover it for the full explanation.

## After Importing a Source Model

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-settings.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-settings.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-settings.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/import-settings.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| To | Do |
| --- | --- |
| Change an import setting, or what is imported | Select the source model's tile: its settings and lists are in the Inspector. Each change imports it again |
| See what it imported | The ▶ on its tile shows them; drag them, or double-click to look inside |
| Build a prefab from it | Drag its tile into the Hierarchy |
| Check it against its file | Double-click its tile: it imports again if the file changed, and shows the report |

The file itself is kept in `ldlib2/assets/es/sources/`. When the editor opens, a source model whose file has changed is imported again.

::: warning Prefabs keep the size they were built at
A prefab already built from a source model keeps its old size after **Height in Blocks** or **Scale Factor** changes: its bones are saved in the prefab. Build it again from the source model to take the new size.
:::

## A New Version of the File

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-again.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-again.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-again.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/import-again.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Import the file again as a Source Model and pick:

| Name Taken | Result |
| --- | --- |
| **Replace It** | The same source model, imported from the new file. Everything that uses it keeps working |
| **Keep Both** (the default) | A second source model, `es_player_2`, beside the first |

## Separate Assets

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-separate.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-separate.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-separate.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/import-separate.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Pick **Separate Assets**, or drop the file on the page of the kind you want.
2. **Folder**: where the files go. **...** picks another; the cache cannot be one.
3. **List in resource panels**: tick it so the folder shows on each page it now holds assets for.
4. Tick what to import, then **Import**.

Textures are written beside the materials. If a file of the same name is already there, **Name Taken** asks: **Replace** it, or **Keep Both** with a number added to the new name.

## The Report

<figure>
<img src="/assets/entitystudio/assets/import-report.webp" alt="An import report: two animations written into a folder">
</figure>

Every import ends with a report: where the assets went and how many of each, then anything worth knowing about the file, coloured by how serious it is. A failed import says why.
