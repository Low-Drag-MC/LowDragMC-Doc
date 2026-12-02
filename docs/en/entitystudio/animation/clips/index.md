# Animation Clips

An **animation clip** is one recorded motion of a skeleton: keys for each bone over time, with notifies, curves and sync markers beside them. This page covers what a clip holds, where clips come from, the read-only clips an import makes and the copies you edit, and every row of a clip's **Basic Settings**.

`es_player.glb` brings 104 clips (`idle`, `walk_forward`, `swing_right`, `bow_aim_right`…). They are what the examples in this chapter use.

## What a Clip Holds

```mermaid
flowchart LR
    K["Bone keys"] --> C["Clip"]
    T["Travel"] --> C
    N["Notifies"] --> C
    V["Curves"] --> C
    S["Sync markers"] --> C
    B["Settings"] --> C
```

| Part | Is | Edited in | Read |
| --- | --- | --- | --- |
| Bone keys | Position, rotation and scale keys for each bone, found by the bone's name | A modelling tool, or [Edit in Sequence](./clip-editor.md#edit-in-sequence); fixes on top as [corrections](./clip-editor.md#additive-layer-tracks) | [The Clip Editor](./clip-editor.md) |
| Travel | The root joint's movement, lifted out of the pose when the model is imported | Not editable: it comes from the import | [Root Motion](./root-motion.md) |
| Notifies | Events at a moment or over a stretch: a footstep sound, a sword trail, an attack window | The timeline's **Notifies** rows | [Notifies](./notifies.md) |
| Curves | Named numbers over time: `FootIK`, `Lean`, a face shape | The timeline's **Curves** rows | [Curves and Morph Targets](./curves.md) |
| Sync markers | Named moments, such as `LeftFoot`, that other clips line up by | The timeline's **Sync Markers** row | [Sync Markers](./sync-markers.md) |
| Settings | Loop, root motion, additive, duration | **Basic Settings** | [Basic Settings](#basic-settings) |

A clip belongs to no model. It finds its bones by name when it is played, so one clip plays on every rig whose bones carry the same names. A bone name the rig lacks is skipped. In an Animation Blueprint, the game log lists the skipped names when the blueprint is put on an entity (`clip walk_forward: joint not in skeleton: …`).

## Where Clips Come From

| You | You get | Editable |
| --- | --- | --- |
| Import a model as a **Source Model** | Every clip in the file, in the model's **cache** folder | No: read only, see [below](#read-only-clips-and-copies) |
| Import a model as **Separate Assets**, or drop the file on the **Animation Clip** page | The clips you tick, written into a folder you pick | Yes |
| Press **Create Editable Copy** in the clip editor, or right-click a clip → **Create Editable Copy** (both read **Duplicate** on a clip you can edit) | A copy of one clip, in a file you pick | Yes |
| Press **+** on the **Animation Clip** page | An empty clip whose **Name** is its file's name (`new_res`, then `new_res_1`…): no keys, 1/60 s long, looping | Yes |
| Bake a sequence with **Bake to a New Clip...** in the Sequence editor | A clip of what a body does in the sequence | Yes |

<!-- check: link the Sequence chapter's baking section once it exists -->

The import settings that shape every clip of a model (**Clips Loop**, **Extract Root Motion**, **Extract Vertical Root Motion**, **Extract Root Motion Turn**, **Bake Helper Joints**) are on the source model; see [Importing Models](../../assets-and-import/importing-models.md#settings). Changing one imports the model again and rebuilds its clips.

Clips are in Resources → **Animation** → **Animation Clip**. Double-click one to open it in the [clip editor](./clip-editor.md). A clip opens in one tab only: opening it again brings its tab to the front.

## Where a Clip Plays

| Played by | How | Its **Loop** |
| --- | --- | --- |
| An **Animation** component | Alone, from the start, as soon as the object exists | Wraps at the end, or stops on the last frame |
| A **Sequence Player** in an Anim Graph | As one node of a pose. See [Playing Clips and Blend Spaces](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md) | The node's **Loop**: **Use Clip's Setting** (the default) follows the clip; **Loop** and **Once** override it |
| A blend space | As one sample, mixed with its neighbours. See [Blend Spaces](../blend-spaces/index.md) | Ignored: the samples always cycle together |
| A montage | As a segment of a slot track. See [Montages](../montages/index.md) | Ignored: the segment's **Loop Count** says how often it plays |
| The clip editor | On the **Preview Subject** | Wraps, or stops at the end |

The **Animation** component, and the **Animation Blueprint** component that runs a graph, are described in [The Component](../animation-blueprint/component.md).

## Read-Only Clips and Copies

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/clip-copy.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/clip-copy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

The clips of a source model live in its **cache** folder, which is deleted and rebuilt every time the model is imported again. So they are read only: you can open them, play them and look at every key, but not change them. The status in the clip editor's toolbar says **Read-only (imported)**, in yellow.

To change one, make a copy:

1. In the clip editor, press **Create Editable Copy**. Or right-click the clip in Resources → **Create Editable Copy**.
2. Pick a folder and a name. The dialog starts in your library folder (**global**) with the clip's own name; folders inside the cache are hidden.
3. If a file of that name exists, it asks: **A file of that name already exists. Overwrite it?**
4. The copy opens in a tab of its own. The read-only original stays open as it was.

| The copy | |
| --- | --- |
| Has | The keys, travel, notifies, curves, sync markers and settings |
| Made from the clip editor | The clip as it is in the tab: unsaved changes and correction rows included |
| Made from the Resources right-click | The clip as it is saved. Its corrections are folded into the copy's keys, so the copy has no correction rows |
| Follows the original | No. Importing the model again changes only the original |

::: warning Copies cannot go into the cache
A copy saved under the cache would vanish the next time the model is imported. The dialog refuses it: **Clips cannot be saved under cache/.** A folder of your own that happens to be called `cache` is fine: only the import's cache is refused.
:::

On a read-only clip:

| You can | You cannot |
| --- | --- |
| Play it, scrub it, select notifies, keys and markers and read their settings | Move, add or delete anything: drags, **Key**, the **+** buttons and the right-click menus do nothing or are missing |
| Change the preview rows of **Basic Settings** (they are remembered beside the library, not in the clip) | Change the clip's own rows: they are shown as plain values |
| Select a bone and read its pose | Pose it: the **Inspector** says **This clip is read-only. Create an editable copy to pose it.** |
| Use **Edit in Sequence**: it copies the clip into your library first | **Save** (greyed) |

## Basic Settings

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/clip-basic-settings.webp" alt="The Basic Settings tab of an editable copy of walk_forward: Name, Loop, Enable Root Motion, Force Root Lock, Additive, Base Pose, Base Animation, Base Frame, Duration, Contents, Preview Subject set to Source Model with Model es_player, Preview Skeleton, Reset to Auto, Frame Rate 30 and Snap to Frames, each with a magnifier at the right end of its row">
<figcaption>Basic Settings of an editable copy of <code>walk_forward</code>, previewed on the <code>es_player</code> source model.</figcaption>
</figure>

The first rows belong to the clip and are saved with it. The rows from **Preview Subject** down only change how the editor shows it.

| Setting | Default | What it does | More |
| --- | --- | --- | --- |
| **Name** | The name in the model file | The clip's own name, stored inside it. Resources and the tab show the file's name instead | |
| **Loop** | On (import setting **Clips Loop**) | Whether playback wraps from the end to the start. A player node in an Anim Graph can override it for that one use | [Where a Clip Plays](#where-a-clip-plays) |
| **Enable Root Motion** | Off | A montage playing this clip moves the entity by the clip's travel, and owns its movement while it plays. An Anim Graph under **Root Motion from Everything** moves it too | [Root Motion](./root-motion.md#on-the-clip) |
| **Force Root Lock** | Off | Holds the root where the first frame has it, wherever the clip plays | [Root Motion](./root-motion.md#on-the-clip) |
| **Additive** | **Not additive** | Whether the clip's poses are differences to add on top of another pose | [Additive Clips](./additive.md) |
| **Base Pose** | **Skeleton reference pose** | What an additive clip's differences are measured from | [Base Pose](./additive.md#base-pose) |
| **Base Animation** | Empty | The other clip two of the base poses read. Pick a clip, or drag one onto the row | [Base Pose](./additive.md#base-pose) |
| **Base Frame** | 0 | The frame two of the base poses read | [Base Pose](./additive.md#base-pose) |
| **Duration** | The last key's time | Seconds. Raising it pads the clip past its last key. Lowering it below the last key does nothing: the keys decide where a clip ends. To shorten a clip, delete keys | [Duration](#duration) |
| **Contents** | | Read only: how many joints, keys and notifies the clip has, such as `25 joints, 442 keys, 0 notifies` | |
| **Preview Subject** | Worked out on opening | What the preview shows the clip on: **None**, a **Source Model** (the imported file whole: every mesh, its skeleton, its materials) or a **Prefab** (the character as you assembled it, with its materials and the props on its bones). A **Model** or **Prefab** row below it picks which | [Preview Subject](#preview-subject) |
| **Preview Skeleton** | Empty | Leave it empty to use the subject's own skeleton. Set it when the clip was made for another skeleton than the model carries: the pose then goes onto the model's bones by name | |
| **Preview Subject** · **Reset to Auto** | | Fills both rows above the way opening the clip did | [Preview Subject](#preview-subject) |
| **Frame Rate** | 30 | How the ruler counts frames and what snapping lands on, 1 to 240. Clips store times in seconds, so this changes nothing in the clip | |
| **Snap to Frames** | On | Drags land on whole frames. The same setting as the tick box on the timeline's transport bar. Hold **Ctrl** while dragging to ignore it once | |

Rows with a magnifier at their right end have a tooltip with the same explanation; hover the magnifier.

On a read-only clip, **Name**, **Duration**, **Loop**, **Enable Root Motion** and **Force Root Lock** are shown as plain values, then **Contents** and the preview rows, which you can still change. The four additive rows are not shown.

Every change to the clip's own rows is one undo step. **Frame Rate** and **Snap to Frames** last as long as the tab.

### Duration

A clip ends at whichever is later: **Duration**, or the last thing on its timeline (a bone key, a notify's end, a curve key, a correction key, a sync marker).

| You | The clip |
| --- | --- |
| Raise **Duration** past the last key | Is padded: every bone holds its last key until the new end. On a looping clip, the loop pauses there before it wraps |
| Lower it below the last key | Stays as long as its keys. The row snaps back to the real length |
| Drag a key, notify or marker past the end (the white line on the ruler) | Grows to reach it. Drag it back and the clip shrinks again, down to **Duration** |
| Delete the last keys | Shrinks to the new last key, or to **Duration** if that is later |

::: warning A notify dragged past the end makes the clip longer
Nothing stops a drag at the clip's end. A footstep dropped a little past the white line pads a looping walk with a pause at the end of every loop. Watch the length in the transport's readout (`0.000 / 1.033s`) after moving things near the end.
:::

### Preview Subject

A clip finds its bones by name and belongs to no model, so the editor has to choose what to show it on. Opening a clip that has no **Preview Subject** saved works one out:

1. The source model it was imported from, when it is still in that model's cache.
2. Otherwise, the imported model whose skeleton knows the most of the clip's bone names, at least half of them. Models without meshes (an animation-only file) are passed over.
3. Otherwise **None**: pick one by hand.

The guess is always a **Source Model**, never a prefab: which prefab a character became is your choice. A guess does not mark the tab unsaved; picking by hand does.

::: info Preview settings are not part of the animation
**Preview Subject** and **Preview Skeleton** are saved with the clip so the editor shows it the same way next time, but nothing in the game reads them. For a read-only clip they are remembered beside the library instead.
:::

::: warning A model and a skeleton that do not belong together
Nothing checks that a hand-picked **Preview Subject** and **Preview Skeleton** match. A mesh follows its bones by name, so the vertices of every bone the skeleton lacks collapse to one point. If the model looks crushed, press **Reset to Auto**.
:::

A clip made for another skeleton than the preview's looks broken in the preview. The [Skeleton Tree](./clip-editor.md#skeleton-tree) shows it: most bone names are grey.

## Renaming, Moving and Deleting

| To | Do | What happens |
| --- | --- | --- |
| Rename or move a clip | In Resources, as any asset | The file is carried over whole: its corrections, its preview rows and its link to a sequence go with it. An open tab follows it |
| Delete a clip | In Resources, as any asset | It asks first. A Sequence Player that names the clip plays the rest pose instead, and the game log says which clip is missing (`clip not found: …`) |
| Rename the clip inside | Its **Name** row | Only the clip's own name changes; everything that uses it finds it by its file |

## What to Read Next

| Page | Covers |
| --- | --- |
| [The Clip Editor](./clip-editor.md) | The panes, the preview, the timeline, keying bones, corrections, Edit in Sequence |
| [Root Motion](./root-motion.md) | The travel a clip carries and who it moves |
| [Additive Clips](./additive.md) | Clips that hold differences, and what they are measured from |
| [Notifies](./notifies.md) | Every notify type and its settings |
| [Curves and Morph Targets](./curves.md) | Named values along a clip |
| [Sync Markers](./sync-markers.md) | Lining up clips of different lengths |
