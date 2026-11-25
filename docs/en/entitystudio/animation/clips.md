# Clips and Root Motion

An **animation clip** is one recorded motion of a skeleton: keys for each bone over time, plus markers and curves beside them. Clips come from model files (`es_player.glb` brings 104), and play either alone on an **Animation** component or inside an Animation Blueprint.

## The Clip Editor

Double-click a clip in Resources → **Animation** → **Animation Clip**.

<figure>
<img src="/assets/entitystudio/assets/clip-editor.webp" alt="The clip editor: Basic Settings and Skeleton Tree on the left, the preview, the timeline below">
<figcaption>The clip editor, on a clip imported from <code>es_player.glb</code>.</figcaption>
</figure>

| Pane | Holds |
| --- | --- |
| **Basic Settings** | The settings below, and which model the preview uses |
| **Skeleton Tree** | The bones; select one to see its keys |
| **Preview** | The clip playing on a model, with play, step and speed controls |
| **Timeline** | Rows for **Notifies**, **Curves**, **Sync Markers**, **Additive Layer Tracks** and the bones' keys |

A clip imported as part of a source model is read only, and says so in its status. **Make Copy** in the editor (or **Create Editable Copy** on its tile) writes a copy you can change; see [Skeletons, Meshes, Materials and Clips](../assets-and-import/model-assets.md#animation-clips).

## Basic Settings

| Setting | Means |
| --- | --- |
| **Loop** | Plays again from the start when it ends. A player node can override it |
| **Enable Root Motion** | The clip's travel moves the entity when a montage plays it, see below |
| **Force Root Lock** | Holds the root where it is on the first frame, for a travelling clip played by the graph |
| **Additive** | Whether the clip is a difference to add on top of other poses, see [Additive Animation](./blending.md#additive-animation) |
| **Frame Rate**, **Snap to Frames** | How the timeline counts and snaps |

| Timeline row | Holds |
| --- | --- |
| **Notifies** | Events at points or over stretches of the clip: sounds, effects, gameplay windows. See [Notifies](./notifies.md) |
| **Curves** | Named values over time. See [Curves](./curves.md) |
| **Sync Markers** | Named points such as `left_foot_down`: clips in the same sync group line up by them when blended, so feet do not cross |
| **Additive Layer Tracks** | Corrections to a joint, layered over the clip's own keys |

## Root Motion

A walk can be recorded two ways: walking on the spot, or actually moving forward. In the second, the travel is in the **root**: **root motion**. ES separates it from the pose, so the entity can move by exactly what the animation did.

The clips of `es_player.glb` walk on the spot: Minecraft's own movement moves a player, and the animation only has to match it. Root motion is for moves whose travel the animation decides, such as a lunge or a dodge roll.

| Where | Setting | Does |
| --- | --- | --- |
| Import | **Extract Root Motion** (and its vertical and turn options) | Takes the root's travel out of the clip's pose and keeps it beside it |
| Clip | **Enable Root Motion** | A montage playing this clip moves the entity by it |
| Animation Blueprint | **Root Motion Mode** | Which clips may move the entity: **Root Motion from Montages Only** (default), **Root Motion from Everything**, **Ignore Root Motion**, **No Root Motion Extraction** |
| Preview | **RM: Reset** / **RM: Loop** / **RM: Ignore** | In the editor: put the model back each loop, let it walk away, or leave the travel out |

With the default mode, clips the graph plays keep their travel inside the pose, and the entity moves by its movement component as usual. A montage, such as a lunge, moves the entity by its root motion instead, through **Character Movement**, so walls and slopes still stop it.
