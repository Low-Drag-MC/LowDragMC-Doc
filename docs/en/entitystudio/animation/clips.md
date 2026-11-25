# Clips and Root Motion

An **animation clip** is one recorded motion of a skeleton: keys for each bone over time, plus markers and curves beside them. Clips come from model files (`es_player.glb` brings 104), and play either alone on an **Animation** component or inside an Animation Blueprint.

This page covers the clip editor pane by pane, then **root motion**: how a clip's travel can move the entity.

## The Clip Editor

Double-click a clip in Resources → **Animation** → **Animation Clip**. The clips of an imported source model are in its **cache** folder.

<figure>
<img src="/assets/entitystudio/assets/clip-editor.webp" alt="The clip editor: Basic Settings and Skeleton Tree on the left, the preview, the timeline below, the Inspector on the right">
<figcaption>The clip editor, on a clip imported from <code>es_player.glb</code>.</figcaption>
</figure>

| Pane | Where | Holds |
| --- | --- | --- |
| Toolbar | Top | **Save**, **Make Copy**, **Edit in Sequence** and the status |
| **Basic Settings** | Left, first tab | The clip's settings and what the preview shows, see [Basic Settings](#basic-settings) |
| **Skeleton Tree** | Left, second tab | The bones of the preview model, coloured by what the clip does to them, see [Skeleton Tree](#skeleton-tree) |
| **Preview** | Centre | The clip playing on a model, with its own toolbar, see [The Preview](#the-preview) |
| **Timeline** | Centre, below | The transport and the rows for **Notifies**, **Curves**, **Additive Layer Tracks** and **Sync Markers**, see [The Timeline](#the-timeline) |
| **Inspector** | Right | Whatever is selected: a notify, a key, a marker. With nothing selected, the selected bone's pose |

Every pane can be dragged elsewhere or floated, like the editor's own panels. A clip opens in one tab only: opening it again brings its tab to the front.

### Toolbar

| Button | Does |
| --- | --- |
| **Save** | Writes the clip back to its file (also **Ctrl+S**). Greyed while there is nothing to save, and on a read-only clip |
| **Make Copy** | Writes the clip to a file you choose and opens the copy, see [Read-Only Clips and Copies](#read-only-clips-and-copies) |
| **Edit in Sequence** | Edits the clip's bone keys in a sequence, see [Edit in Sequence](#edit-in-sequence) |
| Status | **Saved**, **Unsaved changes**, or **Read-only (imported)** in yellow |

Closing a tab with unsaved changes asks whether to save first. Undo and redo cover every edit, bone moves included.

## Basic Settings

The first rows belong to the clip and are saved with it. The rows from **Preview Subject** down only change how the editor shows it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Name** | The name in the model file | The clip's own name, stored inside it. Resources and the tab show the file's name instead |
| **Loop** | On (import setting **Clips Loop**) | Whether playback wraps from the end to the start. A player node in an Anim Graph can override it for that one use |
| **Enable Root Motion** | Off | A montage playing this clip moves the entity by the clip's travel, and owns its movement while it plays. See [On the Clip](#on-the-clip) |
| **Force Root Lock** | Off | Holds the root where the first frame has it, wherever the clip plays. See [On the Clip](#on-the-clip) |
| **Additive** | **Not additive** | Whether the clip's poses are differences to add on top of another pose. See [Additive Settings](#additive-settings) |
| **Base Pose** | **Skeleton reference pose** | What an additive clip's differences are measured from |
| **Base Animation** | Empty | The other clip two of the base poses read |
| **Base Frame** | 0 | The frame two of the base poses read |
| **Duration** | The last key's time | Seconds. Raising it pads the clip past its last key. Lowering it below the last key does nothing: the keys decide where a clip ends. To shorten a clip, delete keys |
| **Contents** | | Read only: how many joints, keys and notifies the clip has, such as `25 joints, 442 keys, 0 notifies` |
| **Preview Subject** | Worked out on opening | What the preview shows the clip on: **None**, a **Source Model** (the imported file whole) or a **Prefab** (the character as you assembled it) |
| **Preview Skeleton** | Empty | Leave it empty to use the subject's own skeleton. Set it when the clip was made for another skeleton than the model carries: the pose then goes onto the model's bones by name |
| **Preview Subject** · **Reset to Auto** | | Fills both rows above the way opening the clip did: the source model it came from, or else the imported model that knows the most of its bone names |
| **Frame Rate** | 30 | How the ruler counts frames and what snapping lands on, 1 to 240. Clips store times in seconds, so this changes nothing in the clip |
| **Snap to Frames** | On | Drags land on whole frames. The same setting as the tick box on the timeline's transport bar. Hold **Ctrl** while dragging to ignore it once |

::: info Preview settings are not part of the animation
A clip finds its bones by name and belongs to no model. **Preview Subject** and **Preview Skeleton** are saved with the clip so the editor shows it the same way next time, but nothing in the game reads them. For a read-only clip they are remembered beside the library instead.
:::

::: warning A model and a skeleton that do not belong together
Nothing checks that a hand-picked **Preview Subject** and **Preview Skeleton** match. A mesh follows its bones by name, so the vertices of every bone the skeleton lacks collapse to one point. If the model looks crushed, press **Reset to Auto**.
:::

On a read-only clip, **Name**, **Duration**, **Loop**, **Enable Root Motion** and **Force Root Lock** are shown as plain values, then **Contents** and the preview rows, which you can still change.

### Additive Settings

An additive clip holds differences instead of a pose: "lean 10° further forward", "turn the spine 30° to the right". It is added on top of whatever else plays, by an **Apply Additive** node or a montage on an additive slot. See [Additive Animation](./blending.md#additive-animation).

| **Additive** | The clip's poses are | Use it for |
| --- | --- | --- |
| **Not additive** | The pose itself | Every ordinary clip |
| **Local space** | Differences of each bone from its base, bone by bone | A recoil, a breath, a lean over any pose |
| **Mesh space rotation** | Rotations in the character's own frame: "30° right" means right for the whole character, not around the spine's parent | Aim poses for an [aim offset](./blend-spaces.md#aim-offsets) |

| **Base Pose** | Measured from | Reads |
| --- | --- | --- |
| **Skeleton reference pose** | The skeleton's bind pose | Nothing else |
| **Scaled animation** | **Base Animation**, at the same point of its length as this clip is of its own: halfway through this clip reads halfway through the base | **Base Animation** |
| **Animation frame** | One frame of **Base Animation** | **Base Animation**, **Base Frame** |
| **Frame of this animation** | One frame of this clip itself, often 0 | **Base Frame** |

All four rows are always shown. The ones a base pose does not read are ignored.

::: tip Base Frame counts keys, not ruler frames
**Base Frame** counts the clip's own keys: 0 is its first. It does not follow the editor's **Frame Rate**.
:::

## The Preview

The preview plays the clip on the **Preview Subject**, on a wireframe floor. Notifies fire here as they would in the game: sounds play, effects appear, and the notify's bar lights up on the timeline while it fires.

| On the preview's toolbar | Does |
| --- | --- |
| **Persp** | The projection: perspective or orthographic |
| **RM: Reset** / **RM: Loop** / **RM: Ignore** | What the preview does with the clip's travel. See [Root Motion in the Preview](#root-motion-in-the-preview) |
| **Path: on** / **Path: off** | Draws the clip's travel on the floor, with a cross at the playhead. On by default |
| **View** | A menu of ticks, below |
| *N* **moved** | How many bones you have moved and not keyed yet. Hidden when there are none |
| **Key** | Turns every moved bone into a correction key at the playhead, see [Additive Layer Tracks](#additive-layer-tracks) |
| **Reset** | Throws away every bone move that has not been keyed |

| **View** item | Default | What it does |
| --- | --- | --- |
| **Bones** | On | Draws the skeleton through the model while a bone is selected in the Skeleton Tree, the selected bone in white |
| **FX Scrub** | On | Effects follow the playhead: while paused, moving the playhead replays them from their notify, so a window shows its effect at the age that moment calls for |
| **Clear FX On Loop** | On | Each time round, what the last round left in the air is cleared. Off, a long effect piles up one copy per loop |
| **Display Info** | | A readout in the corner: triangles, vertices, bones, particles, and how long the pose takes to work out |

The **View** items are shared by every open clip. The **RM** and **Path** choices belong to the tab and last as long as it does.

**Moving a bone:** select it in the Skeleton Tree, or click it in the preview, then drag the handles. **W**, **E** and **R** pick moving, turning and scaling; **Q** hides the handles; **X** switches between world axes and the bone's own. The **Inspector** shows the bone's **Position**, **Rotation** and **Scale** at the playhead, and typing a number there moves the bone the same way dragging does. A moved bone stays where you put it while the clip plays around it, until you press **Key** or **Reset**.

## Skeleton Tree

<figure>
<img src="/assets/entitystudio/animation/clip-skeleton-tree.webp" alt="The Skeleton Tree of an editable walk_forward copy, with dimmed bones">
<figcaption>The <b>Skeleton Tree</b>: dimmed names are bones this clip does not move.</figcaption>
</figure>

The tree lists the bones of the preview model. Type in the box at the top to filter them. The colour of a name answers two questions at once:

| Name colour | Means | Tooltip says |
| --- | --- | --- |
| White | A mesh follows this bone, and the clip animates it | |
| Grey | A mesh follows it, but this clip never moves it: it just follows its parent | Either the animation never touched it, or the clip was made for another skeleton |
| Dark | No mesh follows this bone: moving it changes nothing you can see | An exporter's helper, an IK target, or a leftover from another rig |

A clip made for another skeleton looks broken in the preview; a tree full of grey names is how you tell.

| To | Do |
| --- | --- |
| Select a bone | Click it. The preview draws the skeleton, the handles move to the bone, and the **Inspector** shows its pose |
| Let go of it | Click empty space in the tree: the skeleton drawing goes away |
| Start a correction on it | Right-click → **Add Correction Track** |
| Remove its correction | Right-click → **Remove This Joint's Correction** |
| Put its name into a notify's **Bone** field | Drag it there |

With no preview model the tab says **No preview model. Pick one in Basic Settings.**

## The Timeline

The timeline is a transport bar, a ruler, and a column of rows. The red line is the playhead; the white line on the ruler is the clip's end; the ruler counts frames (`f0`, `f6`…) at the **Frame Rate**.

### Transport

| Button | Key | Does |
| --- | --- | --- |
| To start | **Home** | Jumps to the first frame. Playing stays playing |
| One frame back | **Left** or **,** | Steps back one frame of the **Frame Rate** |
| Play / pause | **Space** | Plays from the playhead. From the very end it starts over |
| One frame forward | **Right** or **.** | Steps forward one frame |
| To end | **End** | Jumps to the last frame |
| **x1.0** | **[** and **]** | Playback speed: ×0.1, ×0.25, ×0.5, ×1, ×2, ×5, ×10. Preview only |
| `0.000 / 0.519s f0` | | Playhead time, clip length, and the frame the playhead is on |
| Tick box | | **Snap to Frames** |
| **Fit** | | Fits the whole clip into the view |
| **-** / **+** | | Zoom out and in |

The keys work wherever the clip editor has the focus, but not while you type in a field. There is no loop button in the clip editor: the preview loops when the clip's **Loop** is on, and stops at the end when it is off.

| On the timeline | Does |
| --- | --- |
| Click or drag on the ruler | Moves the playhead, snapped to frames. Hold **Ctrl** to place it freely |
| Mouse wheel | Zooms in and out around the cursor |
| **Ctrl** + wheel, or a sideways wheel | Moves the view earlier or later |
| **Shift** + wheel | Scrolls the rows up and down |
| Drag the divider between the names and the rows | Widens or narrows the name column |

### Track Groups

| Group | **+** beside it | Holds |
| --- | --- | --- |
| **Notifies** | Adds a notify track | Events at points or over stretches of the clip: sounds, effects, gameplay windows. See [Notifies](./notifies.md) |
| **Curves** | Adds an empty curve | Named values over time. See [Curves](./curves.md) |
| **Additive Layer Tracks** | Adds a correction track for the bone selected in the Skeleton Tree | Corrections to bones, layered over the clip's own keys. See [Additive Layer Tracks](#additive-layer-tracks) |
| **Sync Markers** | Adds a marker at the playhead | Named points such as `LeftFoot` that other clips line up by. See [Sync Markers](#sync-markers) |

The **+** buttons are missing on a read-only clip.

### Notifies and Curves

Notify tracks are covered in full in [Notifies](./notifies.md#adding-one). In short: right-click a notify track → **Add Notify...** or **Add Notify State...**, drag a notify to move it, and select it to set it up in the **Inspector**.

<figure>
<img src="/assets/entitystudio/animation/clip-curves.webp" alt="A clip's Curves row open, showing a curve graph with keys">
</figure>

A new curve is called `Curve` and has no keys. Select its row and set **Name** in the **Inspector**: the name is how **Get Curve Value** finds it and how two clips' curves blend, so a name already taken in the clip is refused. Double-click in its graph to add keys, as in [Editing Keys](#editing-keys). Right-click the row → **Remove Curve** deletes it. See [Curves](./curves.md) for what curves can drive.

### Sync Markers

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-sync-markers.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-sync-markers.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>In <code>walk_forward</code> the right foot lands at frame 6 and the left at 18; in <code>trot_forward</code> the left lands at frame 1 and the right at 14. Same two names in both clips, at different frames.</figcaption>
</figure>

A sync marker is a named point in the clip, such as the moment the left foot lands. Nothing happens when the playhead crosses one: it is a landmark for other clips.

When several players share a **Sync Group** in an Anim Graph, the one that counts most in the blend leads, and the others follow it:

| The leader's clip | The followers line up by |
| --- | --- |
| Has sync markers | The markers: "40% of the way from `LeftFoot` to `RightFoot`" is the same moment of the step in a walk and a trot, however different their lengths |
| Has none, or the leader is a blend space | How far through its loop the leader is. Good enough for clips whose steps fall at the same fractions of the loop |

A follower without markers of the leader's names follows by how far through its loop it is. So mark every clip of a locomotion set with the same names, at the same moments of the step.

| To | Do |
| --- | --- |
| Add a marker | Move the playhead there, then **+** on **Sync Markers**. Or double-click the lane, or right-click it → **Add sync marker at…** |
| Name it | Select it: **Name** and **Time** are in the **Inspector**. New markers are called `Marker` |
| Move it | Drag it. It snaps to frames |
| Select several | Drag a box on the lane. **Shift** or **Ctrl** + click adds or removes one |
| Delete it | **Delete**, or right-click → **Delete Selection** |
| Copy it to another clip | **Ctrl+C**, then **Ctrl+V** in the other clip: they land at its playhead |

::: tip Names must match exactly
`LeftFoot` and `left_foot` are different markers. The follower looks for exactly the leader's names.
:::

### Additive Layer Tracks

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-correction.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-correction.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-correction.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-correction.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>lower_arm_r</code> keyed unmoved at the first and last frames, then turned in the middle by typing into <b>Rotation</b> and keyed. A <code>lower_arm_r</code> row appears under <b>Additive Layer Tracks</b>.</figcaption>
</figure>

A **correction** is a change to one bone, keyed over time and laid on top of the clip's own animation: the arm bent a little further, the head turned toward the camera, a hand that went through the body moved out. The clip's own keys stay as they were; the correction lives beside them, one row per bone, and can be changed or removed at any time.

```mermaid
flowchart LR
    A["Clip keys"] --> C["Clip as played"]
    B["Correction"] --> C
```

The preview shows corrections at once, and saving folds them into what the game plays. The file keeps both, so the correction rows are still there the next time you open it.

**Making a correction:**

1. Select the bone in the Skeleton Tree, or click it in the preview.
2. Move the playhead to where the correction should start, and press **Key** without moving anything. This pins "no correction here".
3. Do the same where it should end.
4. Move the playhead between them, move or turn the bone with the handles (or type in the **Inspector**), and press **Key**.

The correction now rises from nothing to your pose and back. **+** on **Additive Layer Tracks** opens an empty row for the selected bone if you want the row first; pressing **Key** makes it anyway.

| **Key** keys | As |
| --- | --- |
| Every bone you moved | The move, on top of whatever correction the bone already has at the playhead |
| The selected bone, not moved | The correction as it already is at the playhead: none, if it has none yet |
| Every other bone | Nothing |

One press of **Key** is one undo step, however many bones it keyed. **Key** and **Reset** are on the preview's toolbar, and at the bottom of the **Inspector** while a bone is selected.

::: warning One key holds for the whole clip
Before its first key and after its last, a correction keeps that key's value. A single key bends the bone for the whole clip. Key the start and end unmoved first, as in steps 2 and 3, so the correction has somewhere to come from and go back to.
:::

| Row | Holds |
| --- | --- |
| The bone's row | All nine curves at once, closed. The icon on it removes the correction |
| **Translation** | **X**, **Y**, **Z**: moves along the bone's own axes, after its animated turn |
| **Rotation (deg)** | **Roll**, **Pitch**, **Yaw**: turns in the bone's own frame, in degrees |
| **Scale** | **X**, **Y**, **Z**: multiplies the bone's scale |

Right-click a bone's row → **Key** keys that bone at the playhead; **Remove This Joint's Correction** removes it. New correction rows interpolate linearly. A selected correction key shows **Time** and its **Offset X/Y/Z**, **Turn X/Y/Z (deg)** or **Scale X/Y/Z** in the **Inspector**: type 0 (or 1 for scale) to end a correction exactly.

### Bone Keys

The timeline has no rows for the bones' own keys. A clip from a model file has a key on every bone on every frame, and drawn that is a wall of dots that tells you nothing. The bones' animation is made in a modelling tool; in ES you change it in one of two ways:

| You want | Use |
| --- | --- |
| A fix on top of the animation, removable later | [Additive Layer Tracks](#additive-layer-tracks) |
| To change the animation itself, key by key | [Edit in Sequence](#edit-in-sequence) |

### Editing Keys

Curve rows and correction rows hold keys, and both are edited the same way. Click the arrow beside a row to open its graph; drag the bottom edge of an open row to make it taller.

| To | Do |
| --- | --- |
| Open a row on a key | Double-click the closed row near the key |
| Add a key | Double-click empty space in the graph: it lands at that time and value, on the curve nearest the cursor |
| Select keys | Click one. Drag a box on empty graph space for several. **Shift** or **Ctrl** + click adds or removes one |
| Move keys | Drag them: sideways changes their time, up and down their value. The whole selection moves together. Keys cannot pass their neighbours or go before 0 |
| Delete keys | **Delete**, while the timeline has the focus |
| Copy and paste | **Ctrl+C**, move the playhead, **Ctrl+V**. Keys land at the playhead with their spacing kept, in this clip or another |
| Show one curve only | Click its name in the list on the left. Click it again, or the empty space below the list, for all of them |
| Zoom the values | **Alt** + wheel over the graph |
| Shape a smooth key | Select a single key on a **Cubic** curve and drag its two handles |

The list on the left of an open row shows each curve's colour (X red, Y green, Z blue), its name, and its value at the playhead.

| **Inspector**, key selected | What it is |
| --- | --- |
| **Time** | Seconds. A time another key of the same curve already has is refused |
| The values | One row per component |
| **Interpolation** | How the curve goes from key to key. It applies to the whole curve |

| **Interpolation** | Between two keys |
| --- | --- |
| **Step** | Holds the first key's value, then jumps |
| **Linear** | A straight line. New curves and corrections start with this |
| **Cubic** | A smooth curve shaped by each key's handles. Switching to it works out handles from the neighbouring keys, so the curve keeps its shape |

::: info A key is all three axes
A correction key holds X, Y and Z together. Dragging one axis's key sideways moves the other two with it; up and down changes only that axis.
:::

## Read-Only Clips and Copies

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/clip-copy.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/clip-copy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

The clips of a source model live in the **cache** folder, which is deleted and rebuilt every time the model is imported again. So they are read only: you can open them, play them and look at every key, but not change them. The status says **Read-only (imported)**.

To change one, make a copy:

1. In the clip editor, press **Make Copy**. Or right-click the clip in Resources → **Create Editable Copy**.
2. Pick a folder and a name. The dialog starts in your library folder (**global**) with the clip's own name; folders inside the cache are hidden.
3. If a file of that name exists, it asks: **A file of that name already exists. Overwrite it?**
4. The copy opens in a tab of its own. The read-only original stays open as it was.

| The copy | |
| --- | --- |
| Has | The keys, travel, notifies, curves, sync markers and settings, as the original is saved |
| Has not | Unsaved changes of the original. Its corrections are folded into the copy's keys, so the copy has no correction rows |
| Follows the original | No. Importing the model again changes only the original |

::: warning Copies cannot go into the cache
A copy saved under the cache would vanish the next time the model is imported. The dialog refuses it: **Clips cannot be saved under cache/.**
:::

On a read-only clip, edits such as **Key** or dragging a notify do nothing; with a bone selected the **Inspector** says **This clip is read-only. Create an editable copy to pose it.**

## Edit in Sequence

<figure>
<img src="/assets/entitystudio/animation/clip-edit-in-sequence-menu.webp" alt="The clip editor on a copy of swing_right with its Edit in Sequence menu open: Edit Bone by Bone (FK), Edit With a Rig Asset, Only Rigs for This Skeleton, and the greyed Open Linked Sequence, Link Settings and Unlink">
<figcaption>The <b>Edit in Sequence</b> menu on an editable copy of <code>swing_right</code>.</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/animation/clip-edit-in-sequence.webp" alt="The sequence made by Edit Bone by Bone: a bar saying it is linked to the clip swing_right, the stand-in body in the preview, and a body track with a Control Rig: Bone by Bone (FK) section holding a key row per bone">
<figcaption>After <b>Edit Bone by Bone (FK)</b>: a new sequence, linked to the clip, with a key row per bone under the stand-in <code>body</code>.</figcaption>
</figure>

**Edit in Sequence** changes the bones' own keys. It makes a sequence with a body standing in for the clip's character, puts the clip's keys into it, and opens it. You edit the keys in the Sequence editor; saving the sequence writes them back into the clip.

The same menu is on the clip editor's toolbar, and under a clip's right-click in Resources.

| Entry | Does |
| --- | --- |
| **Edit Bone by Bone (FK)** | A sequence with a control for every bone, keyed from the clip |
| **Edit With a Rig Asset** ▸ | A sequence with the clip keyed into the controls of a [Control Rig](./skeletal-controls.md#control-rig) asset. Bones the rig does not move keep the clip's animation. Only rigs whose graph has a **Backwards Solve** event can be used: that is what turns each frame of the clip into control values |
| **Only Rigs for This Skeleton** | Lists only rigs whose bones are all in the clip's skeleton, and rigs that take their bones from whatever they are put on. On by default |
| **Open Linked Sequence** | Opens the sequence this clip is edited in |
| **Link Settings...** | How the sequence writes into the clip, below |
| **Unlink** | The sequence stops writing into the clip. Both stay as they are |

Entries that cannot be used are greyed, with the reason after their name.

It makes two assets:

| Asset | Where | Is |
| --- | --- | --- |
| `<clip>Sequence` | Next to the clip | The sequence, linked to the clip |
| `<clip>_body` | With your prefabs | A prefab of the **Preview Subject**: the stand-in body the sequence moves |

| If the clip | Edit in Sequence |
| --- | --- |
| Has no **Preview Subject** | Refuses: **choose a Preview Subject first** |
| Has unsaved changes | Asks to save first: the sequence is made from the saved clip |
| Is already linked to a sequence | Asks: **Open It**, or **Make a New One** (the old sequence is kept but no longer linked) |
| Is read only | Copies it into your library and links the copy. The message says where it went |
| Has corrections | Puts them into the sequence's keys. The first write back folds them into the clip's own keys and clears the correction rows |

While linked, a bar under the clip's toolbar says so (**Linked to the sequence …: saving that sequence overwrites this clip's bone keys**), with **Open Sequence** and **Unlink**. Bone keys are replaced at each write back; the clip's notifies, curves and sync markers are kept.

| **Link Settings** | Default | What it does |
| --- | --- | --- |
| **Frame Rate** | The rate the clip's keys are on | Keys a second written into the clip: one per frame, for every bone |
| **Reduce Keys** | Off | Leaves out keys the motion does not need: a key is dropped where a straight line between its neighbours still passes within **Tolerance**. Off: a key every frame |
| **Tolerance** | 0.01 | How far a dropped key may be off: degrees for turns, the skeleton's units for positions. Bigger drops more |
| **Write Back on Save** | On | Saving the sequence writes the clip. Off: only **Write Back Now** in the sequence does |

::: warning Save the clip before the sequence writes into it
If the clip's own tab has unsaved changes, the write back is refused rather than throwing them away. Save or close the clip's tab, then save the sequence again or press **Write Back Now** there.
:::

## Root Motion

A walk can be recorded two ways: walking on the spot, or really moving forward. In the second, the travel is in the **root** bone: **root motion**. ES can take that travel out of the pose and use it to move the entity, so the entity moves by exactly what the animation does.

The clips of `es_player.glb` walk on the spot: Minecraft's own movement moves a player, and the animation only has to match it. Root motion is for moves whose travel the animation decides: a lunge, a dodge roll, a climb onto a ledge.

```mermaid
flowchart LR
    I["Import extracts"] --> T["Travel curve"]
    T --> M["Root Motion Mode"]
    M --> P["Stays in pose"]
    M --> E["Moves the entity"]
```

| Where | Setting | Default | Decides |
| --- | --- | --- | --- |
| Import | **Extract Root Motion** | On | Whether the travel is taken out of the clip at all |
| Import | **Extract Vertical Root Motion** | On | Whether height is taken out too |
| Import | **Extract Root Motion Turn** | On | Whether turning is taken out too |
| Clip | **Enable Root Motion** | Off | Whether a montage playing this clip moves the entity |
| Clip | **Force Root Lock** | Off | Whether the root is pinned to its first frame |
| Animation Blueprint | **Root Motion Mode** | **Root Motion from Montages Only** | Which clips may move the entity |

### Import Settings

These are on the source model, see [Importing Models](../assets-and-import/importing-models.md#settings). Changing one imports the model again.

| Setting | On | Off |
| --- | --- | --- |
| **Extract Root Motion** | The root's sideways travel and its turn are lifted out of every clip into a travel curve | The travel stays in the pose: the mesh walks away from the entity |
| **Extract Vertical Root Motion** | Height is lifted too: a clip that rises can carry the body up | Height stays in the pose: crouches and hops stay in the mesh, and a clip that rises leaves the body behind |
| **Extract Root Motion Turn** | A clip that turns the character turns its body | The turn stays in the pose and the body keeps its facing. Turn it off when the root bone is the hips and every swing twists them and back |

### On the Clip

| Setting | What it does | Pitfall |
| --- | --- | --- |
| **Enable Root Motion** | A montage playing this clip moves the entity by its travel, and owns the entity's movement while it plays. On a clip with no travel at all, the entity is held where it stands: that is how a stance is played | A clip imported with **Extract Root Motion** off still has its travel in the pose. Ticked, the entity is held while the mesh walks away. Import it with extraction on first |
| **Force Root Lock** | Pins the root where the first frame has it, wherever the clip plays, even where its travel is not used. Position (height included) and heading are held; the lean still plays | Leave it off for a clip whose crouch is the point, such as a landing. On a clip with no extracted travel it does nothing |

**Force Root Lock** is for a clip made travelling (a walk that moves forward each loop, a jump that lifts the root) and played by a state machine under the default mode, which plays the root as made: without it, the mesh walks off ahead of the entity and snaps back each loop.

### Root Motion Mode

Set on the Animation Blueprint, in **Basic Settings**. See [Root Motion Mode](./animation-blueprint/editor.md#root-motion-mode).

| **Root Motion Mode** | Clips the graph plays | Montage clips with **Enable Root Motion** | Use it for |
| --- | --- | --- | --- |
| **Root Motion from Montages Only** (default) | Keep their travel in the pose: a travelling walk walks away | Move the entity | Most characters: movement code moves them, montages do the special moves |
| **Root Motion from Everything** | Play on the spot; their travel moves the entity, mixed by each clip's weight in the blend | Move the entity | A character whose walking speed is the animation's |
| **Ignore Root Motion** | Play on the spot; the travel is thrown away | Play on the spot; the travel is thrown away | Showing moves without them going anywhere |
| **No Root Motion Extraction** | The root plays as made | The root plays as made | Clips made for another use, played as they are |

In a montage, a clip without **Enable Root Motion** keeps its travel in the pose under every mode.

A clip with **Enable Root Motion** (and under **Root Motion from Everything**, every clip) also hands its travel to the graph's **Stride Warping**, **Orientation Warping** and **Foot Placement** nodes, which read it whatever the mode. See [Skeletal Controls and IK](./skeletal-controls.md).

### Montages and Character Movement

A montage's travel comes from its **first** slot track only, and only from the parts whose clip has **Enable Root Motion**. See [Montages](./montages.md#root-motion).

| The entity has | The montage's travel |
| --- | --- |
| A movement component, such as **Character Movement** | Is handed to it as a move inside its own step. Walls, slopes and steps stop it as they stop walking, and the movement mode decides about height: flying follows it, walking keeps the body on its floor, falling leaves it to gravity. Between the server and players it is kept in step like the rest of the movement |
| No movement component | Moves the object the Animation Blueprint component is on, directly |

### Root Motion Scale

**Root Motion Scale** is a notify window that multiplies a montage's travel while the playhead is inside it, per axis in the clip's own space: `×2` makes a lunge go twice as far, `×0.5` a dodge half as far. Its one setting is **Scale** (1, 1, 1).

Put it on the montage's own notify track, or on a clip in the montage's first slot track. It acts on travel carried by a movement component. See [Notifies](./notifies.md#combat-and-gameplay-windows).

### Root Motion in the Preview

The clip editor's preview has its own switches, so you can look at a clip's travel without a blueprint:

| Preview | Shows |
| --- | --- |
| **RM: Reset** (default) | The model moves along the travel and jumps back each time round |
| **RM: Loop** | The model keeps going, round after round |
| **RM: Ignore** | The clip on the spot |
| **Path: on** | The travel drawn on the floor, with a cross at the playhead |

A clip that walks on the spot, like those of `es_player.glb`, has no travel: the three **RM** choices look the same and **Path** draws nothing. That is the quickest way to tell whether a clip carries root motion at all.
