# Root Motion

A walk can be recorded two ways: walking on the spot, or really moving forward. In the second, the travel is in the **root** joint: **root motion**. ES takes that travel out of the clip when the model is imported, and then each player of the clip decides what to do with it: put it back into the pose, use it to move the entity, or throw it away. This page covers what is taken out, the two root motion settings on a clip, the blueprint's **Root Motion Mode**, and how to see a clip's travel in the editor.

The clips of `es_player.glb` walk on the spot: Minecraft's own movement moves a player, and the animation only has to match it. Root motion is for moves whose travel the animation decides: a lunge, a dodge roll, a climb onto a ledge.

```mermaid
flowchart LR
    I["Import"] --> T["Travel curve"]
    I --> P["Pose on the spot"]
    T --> M["Who plays it"]
    M --> A["Back in the pose"]
    M --> E["Moves the entity"]
    M --> X["Thrown away"]
```

| Where | Setting | Default | Decides |
| --- | --- | --- | --- |
| Import | **Extract Root Motion** | On | Whether the travel is taken out of the clip at all |
| Import | **Extract Vertical Root Motion** | On | Whether height is taken out too |
| Import | **Extract Root Motion Turn** | On | Whether turning is taken out too |
| Clip | **Enable Root Motion** | Off | Whether this clip's travel moves the entity: in a montage, and in the Anim Graph under **Root Motion from Everything** |
| Clip | **Force Root Lock** | Off | Whether the root is pinned to its first frame |
| Animation Blueprint | **Root Motion Mode** | **Root Motion from Montages Only** | Which clips may move the entity |

## What the Import Takes Out

### The Root Joint

One joint of the model carries its travel. The import picks it once for the whole file, from all its clips together:

| The root joint is | So that |
| --- | --- |
| The topmost joint that some clip of the file really moves | A joint that only exists (an exported armature object with a constant key) is passed over |
| Above every skinned bone the clips move, with no skinned bone above it | An arm-only clip does not mistake the shoulder for the character's root; IK targets and helpers at the top of the rig are passed over |

In a typical rig that is the hips or a `root` joint above them. A clip in which that joint never moves has no travel.

### Import Settings

These are on the source model, see [Importing Models](../../assets-and-import/importing-models.md#settings). Changing one imports the model again.

| Setting | On | Off |
| --- | --- | --- |
| **Extract Root Motion** | The root's sideways travel and its turn are lifted out of every clip into a travel curve | The travel stays in the pose: the mesh walks away from the entity, and nothing can move the entity by it |
| **Extract Vertical Root Motion** | Height is lifted too: a clip that rises can carry the body up | Height stays in the pose: crouches and hops stay in the mesh, and a clip that rises leaves the body behind |
| **Extract Root Motion Turn** | A clip that turns the character turns its body | The turn stays in the pose and the body keeps its facing. Turn it off when the root joint is the hips and every swing twists them and back |

"Sideways" and "height" are the model's own directions, not the joint's axes: a rig exported lying on its side is split correctly.

What stays in the pose after the import:

| Part of the root | Lifted out | Left in the pose |
| --- | --- | --- |
| Sideways position | Always (with **Extract Root Motion**) | The first frame's, for the whole clip |
| Height | With **Extract Vertical Root Motion** | The first frame's; without it, all of the height |
| Heading (turn about the up axis) | With **Extract Root Motion Turn** | The first frame's; without it, all of the turn |
| Lean, roll, tilt | Never | All of it |

::: warning Cubic root keys are left alone
A clip whose root joint's position is keyed with cubic interpolation keeps its travel in the pose, and one whose root rotation is cubic keeps its turn in the pose: splitting a cubic curve would mangle it. The import report says so, per clip: `'…': root joint translates with CUBIC keys; root motion left in the pose.` or `'…': root joint rotates with CUBIC keys; its heading is left in the pose.` Export the root with linear keys to get its travel.
:::

The travel cannot be edited in ES: it is made again from the file at each import. Corrections and [Edit in Sequence](./clip-editor.md#edit-in-sequence) change bone keys only. A clip written back from a sequence keeps its travel as it was; moving the root in the sequence changes the pose, not the travel.

## On the Clip

Both are in the clip's [Basic Settings](./index.md#basic-settings). Each change is one undo step.

| Setting | What it does | Pitfall |
| --- | --- | --- |
| **Enable Root Motion** | A montage playing this clip moves the entity by its travel, and owns the entity's movement while it plays. An Anim Graph under **Root Motion from Everything** moves the entity by it too. Under that mode and **Ignore Root Motion** it is also what takes the travel out of the pose: without it, the root moves in the pose as made. On a clip with no travel at all, the entity is held where it stands: that is how a stance is played | A clip imported with **Extract Root Motion** off (or with cubic root keys) still has its travel in the pose. Ticked, the entity is held while the mesh walks away. Import it with extraction on first |
| **Force Root Lock** | Pins the root where the first frame has it, wherever the clip plays, even where its travel is not used. Position (height included) and heading are held; the lean still plays | Leave it off for a clip whose crouch is the point, such as a landing. On a clip with no extracted travel it does nothing |

**Force Root Lock** is for a clip made travelling (a walk that moves forward each loop, a jump that lifts the root) and played by a state machine under the default mode, which plays the root as made: without it, the mesh walks off ahead of the entity and snaps back each loop. Locking changes only what the pose shows: a montage that takes the clip's travel as movement still takes it.

**Enable Root Motion** has a second, quieter effect in the Anim Graph: a clip with it on always hands its travel to the graph's **Stride Warping**, **Orientation Warping** and **Foot Placement** nodes, whatever the mode. See [Feet and Warping](../animation-blueprint/anim-graph/feet-and-warping.md).

## Root Motion Mode

Set on the Animation Blueprint, in [Basic Settings](../animation-blueprint/editor.md#basic-settings). It decides which clips may move the body by their travel; this is its home, the other pages link here.

| **Root Motion Mode** | Clips the graph plays | Montage clips with **Enable Root Motion** | Use it for |
| --- | --- | --- | --- |
| **Root Motion from Montages Only** (default) | Keep their travel in the pose: a travelling walk walks away | Move the entity | Most characters: movement code moves them, montages do the special moves (attacks and dodges that travel). Make the walk clips play on the spot; the clips of `es_player.glb` do |
| **Root Motion from Everything** | Those with **Enable Root Motion** play on the spot; their travel, mixed by each clip's weight in the blend, moves the object the Animation Blueprint component is on, on each player's game. Those without it keep their travel in the pose and move nothing | Move the entity | A creature whose every step decides where it goes <!-- check: graph travel is added to owner.transform().localPosition on players' games only (AnimationBlueprintComponent.applyRootMotion), not handed to the movement component; confirm in game what this does to an entity before recommending the mode --> |
| **Ignore Root Motion** | Those with **Enable Root Motion** play on the spot, their travel thrown away. Those without it keep their travel in the pose | On players' games, play on the spot; but the server still moves the entity, see below | Showing moves without them going anywhere |
| **No Root Motion Extraction** | The root plays as made | On players' games, the root plays as made; but the server still moves the entity, see below | Clips played exactly as they were made, travel and all |

"Plays on the spot" means the travel curve is not put back: the root stays at its first frame's place, height and heading (or keeps the height and turn the import left in the pose).

In a montage, a clip without **Enable Root Motion** keeps its travel in the pose under every mode.

::: warning The server does not read the mode
The mode is known only where the graph runs, on players' games. The server runs no graph and always lets a montage clip with **Enable Root Motion** move the entity, whatever the blueprint says, and the players' games are corrected to it. To keep a montage from moving a body, turn **Enable Root Motion** off on its clips. See [Root Motion Mode and the Server](../montages/root-motion.md#root-motion-mode-and-the-server).
:::

### Who Moves What

The same clip, played different ways:

| Played by | Its travel |
| --- | --- |
| An **Animation** component | Height and turn play in the pose; the sideways travel does not. The object never moves. A travelling walk walks on the spot, bobbing and turning as made |
| A **Sequence Player** or **Blend Space** in an Anim Graph | As **Root Motion Mode** and the clip's own **Enable Root Motion** say, above. A blend space mixes its samples' travel by their weights |
| A montage's first slot track, clip with **Enable Root Motion** | Moves the entity: on players' games under the two "from" modes, on the server whatever the mode. See [Montage Root Motion](../montages/root-motion.md) |
| A montage's other slot tracks | Stays in the pose: only the first slot track moves the entity |
| Any player, clip with **Force Root Lock** | The pose holds the first frame's root, whatever the mode |
| An Apply Additive, or an additive montage (the clip is [additive](./additive.md)) | As any clip above: its travel, the difference against its base, stays in the pose unless it is taken out, and moves the entity only with **Enable Root Motion** on. One measured against a base animation moves only by what it travels beyond that base |
| The clip editor's preview | As the **RM** choice says, below |

## In a Montage

A montage is the usual way travel moves an entity. In short:

| | |
| --- | --- |
| Which clips | Those on the montage's **first** slot track with **Enable Root Motion** on |
| What it moves | The entity's movement component (such as **Character Movement**), as a move inside its own step: walls, slopes and steps stop it as they stop walking. With no movement component, the object the Animation Blueprint component is on, directly |
| How it mixes with the movement | The **Root Motion Mix Mode** of **Play Montage** |

The montage side is on [Montage Root Motion](../montages/root-motion.md).

### Changing the Travel

Notify windows placed on the clip (or on the montage) bend its travel while the playhead is inside them. They act on a montage's travel carried by a movement component:

| Window | Does |
| --- | --- |
| **Root Motion Scale** | Multiplies the travel per axis in the clip's own space: **Scale** (1, 1, 1). `×2` makes a lunge go twice as far, `×0.5` a dodge half as far. The bar shows the factor, such as `×2` |
| **Motion Warping** | Bends the travel so it ends on a named warp target: a lunge that lands on its victim, a climb whose hands reach the ledge |
| **Script Root Motion** | A script's **On Root Motion** entry rewrites each update's travel |

See [Combat and Gameplay Windows](./notifies.md#combat-and-gameplay-windows).

## Root Motion in the Preview

<!-- media: video, clip-root-motion-preview, a clip that really travels (not from es_player.glb, whose clips walk on the spot: a roll or lunge from another model): RM: Reset with Path: on, the model moving along the yellow path and snapping back; then RM: Loop, the model walking away lap after lap; then RM: Ignore, the model on the spot while the path is still drawn -->

The clip editor's preview has its own switches, so you can look at a clip's travel without a blueprint:

| Preview | Shows |
| --- | --- |
| **RM: Reset** (default) | The model moves along the travel and jumps back each time round. Scrubbing puts it where the travel has it at the playhead |
| **RM: Loop** | The model keeps going, round after round, turning as the clip turns |
| **RM: Ignore** | The clip without its sideways travel. Height and turn still show in the pose, unless **Force Root Lock** is on |
| **Path: on** | The travel drawn as a line along the root's path, starting on the floor and rising and falling only as the clip does (a jump), with a cross at the playhead. Drawn under every **RM** choice, **RM: Ignore** included |

A clip that walks on the spot, like those of `es_player.glb`, has no forward travel: **Path** draws only a small knot on the floor (the hips' sway and bob), and the three **RM** choices look almost the same. That is the quickest way to tell whether a clip carries root motion at all.

The blend space editor and the montage editor have the same **RM** choice, and the Animation Blueprint editor's preview has it too; none of them is saved with the asset.

::: tip Seeing what Force Root Lock does
Tick **Force Root Lock**, then pick **RM: Ignore**: the model shows what a player that does not take the travel shows, the clip held at its first frame's place and heading.
:::

## Example: Is This Clip Travelling?

1. Open `walk_forward` from the `es_player` cache. **Path: on** draws only a small knot on the floor, and **RM: Reset** and **RM: Ignore** look almost the same: no forward travel. A blueprint can play it under any mode.
2. Open a clip of your own that moves forward as it plays. **Path: on** draws its route; **RM: Ignore** shows it on the spot.
3. To make it a lunge a montage carries: **Create Editable Copy**, tick **Enable Root Motion** on the copy, **Save**, and put the copy on the first slot track of a montage.
4. To play it in a state machine without the mesh running ahead of the entity: tick **Force Root Lock** on the copy instead, and let the movement move the entity.

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| The mesh walks away from the entity and snaps back each loop | A travelling clip in the graph under **Root Motion from Montages Only** | **Force Root Lock** on the clip |
| A montage holds the entity still while the mesh moves off | **Enable Root Motion** on a clip whose travel was left in the pose (extraction off, or cubic root keys) | Import with **Extract Root Motion** on and linear root keys |
| A rising clip leaves the body behind | **Extract Vertical Root Motion** off | Turn it on, so the height is travel the movement can follow |
| Every swing turns the whole body a little | The root joint is the hips, and **Extract Root Motion Turn** lifted their twist | Turn **Extract Root Motion Turn** off |
| The entity stays still under a montage | The clip is on a second slot track, or its **Enable Root Motion** is off | Put it on the first slot track; tick **Enable Root Motion** |
| A montage moves the entity although the blueprint says **Ignore Root Motion** | The server runs no graph and always lets a montage carry the body | Turn **Enable Root Motion** off on the montage's clips |
