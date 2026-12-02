# The Clip Editor

The clip editor opens one clip in a tab of its own: it plays the clip on a model, lists the bones, and lays the clip's notifies, curves, corrections and sync markers out on a timeline. This page goes through it pane by pane, then covers posing and keying bones, corrections, and **Edit in Sequence**.

Double-click a clip in Resources → **Animation** → **Animation Clip** to open it. The clips of an imported source model are in its **cache** folder and open read only: see [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies).

<figure>
<img src="/assets/entitystudio/assets/clip-editor.webp" alt="The clip editor: Basic Settings and Skeleton Tree on the left, the preview, the timeline below, the Inspector on the right">
<figcaption>The clip editor, on a clip imported from <code>es_player.glb</code>.</figcaption>
</figure>

## The Panes

| Pane | Where | Holds |
| --- | --- | --- |
| Toolbar | Top | **Save**, **Create Editable Copy**, **Edit in Sequence** and the status, see [Toolbar](#toolbar) |
| **Basic Settings** | Left, first tab | The clip's settings and what the preview shows, see [Basic Settings](./index.md#basic-settings) |
| **Skeleton Tree** | Left, second tab | The bones of the preview model, coloured by what the clip does to them, see [Skeleton Tree](#skeleton-tree) |
| **Preview** | Centre | The clip playing on a model, with its own toolbar, see [The Preview](#the-preview) |
| **Timeline** | Centre, below | The transport and the rows for **Notifies**, **Curves**, **Additive Layer Tracks** and **Sync Markers**, see [The Timeline](#the-timeline) |
| **Inspector** | Right | Whatever is selected: a notify, a key, a marker. With nothing selected, the selected bone's pose. See [The Inspector](#the-inspector) |

Every pane can be dragged elsewhere inside the tab, stacked as a tab beside another, or floated, like the editor's own panels. Panes of a clip tab stay in that tab: they cannot be dropped into the main editor or into another clip's tab.

### Toolbar

| Button | Does |
| --- | --- |
| **Save** | Writes the clip back to its file (also **Ctrl+S** while you work anywhere in the clip's tab). Greyed while there is nothing to save, and on a read-only clip |
| **Create Editable Copy** | Writes the clip, as it is in the tab with unsaved changes, to a file you choose and opens the copy. Reads **Duplicate** on a clip you can edit. See [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies) |
| **Edit in Sequence** | Edits the clip's bone keys in a sequence, see [Edit in Sequence](#edit-in-sequence) |
| Status | **Saved**, **Unsaved changes**, or **Read-only (imported)** in yellow |

The tab's title is the file's name, with an asterisk after it while there are unsaved changes. While the clip is linked to a sequence, a bar under the toolbar says so; see [The Link Bar](#the-link-bar).

## The Preview

The preview plays the clip on the **Preview Subject**, on a wireframe floor, in a small world of its own. It always plays the clip as it is in the tab, saved or not: a key dragged on the timeline shows at once.

Notifies fire here as they would in the game: sounds play, effects appear, and the notify's bar lights up on the timeline while it fires. See [Previewing](./notifies.md#previewing).

| On the preview's toolbar | Does |
| --- | --- |
| **Persp** | The projection: perspective or orthographic |
| **RM: Reset** / **RM: Loop** / **RM: Ignore** | What the preview does with the clip's travel. See [Root Motion in the Preview](./root-motion.md#root-motion-in-the-preview) |
| **Path: on** / **Path: off** | Draws the clip's travel as a line, with a cross at the playhead. On by default |
| **View** | A menu of ticks, below |
| *N* **moved** | How many bones you have moved and not keyed yet, in yellow. Hidden when there are none |
| **Key** | Turns every moved bone into a correction key at the playhead, see [Additive Layer Tracks](#additive-layer-tracks) |
| **Reset** | Throws away every bone move that has not been keyed |

| **View** item | Default | What it does |
| --- | --- | --- |
| **Bones** | On | Draws the skeleton through the model while a bone is selected in the Skeleton Tree, the selected bone in white |
| **FX Scrub** | On | Effects follow the playhead: while paused, moving the playhead replays them from their notify, so a window shows its effect at the age that moment calls for. Costs a re-simulation on every move |
| **Clear FX On Loop** | On | Each time round, what the last round left in the air is cleared. Off, a long effect piles up one copy per loop |
| **Display Info** | On | A readout in the corner: triangles, vertices, bones, particles, and how many milliseconds this preview's pose takes. The frame rate shown is the whole game's |

The **View** items are the editor's settings, shared by every open clip and kept after the tab closes. The **RM** and **Path** choices belong to the tab and last as long as it does.

A small column of icons at the top left of the picture holds the move, turn and scale toggles and the world / local axes toggle: the same as **W**, **E**, **R** and **X**. It is greyed while no bone is selected.

The camera moves as in the Scene: drag to turn around the model, scroll to zoom, hold the right button and **W A S D** to fly. See [Scene View](../../editor/scene-view.md#moving-the-camera). The small axes in the corner show which way it looks. A new preview model is framed by itself a few frames after it appears.

### Posing a Bone

You can move a bone at any moment, playing or paused, with nothing to switch on first.

1. Select the bone in the [Skeleton Tree](#skeleton-tree), or click it in the preview.
2. Drag the handles. **W**, **E** and **R** pick moving, turning and scaling; **Q** hides the handles; **X** switches between world axes and the bone's own.
3. Or type in the **Inspector**: it shows the bone's **Position**, **Rotation** (degrees) and **Scale** at the playhead, in its parent's space. Typing a number moves the bone exactly as dragging does.

A moved bone stays where you put it while the clip plays around it: the move is laid over the animation at every frame. It is not part of the clip yet:

| A move | |
| --- | --- |
| Shows | In the preview at once, and in the *N* **moved** count |
| Is saved | No. **Save** does not write it, and the tab is not marked unsaved for it |
| Becomes part of the clip | When you press **Key**: it turns into a correction key at the playhead, see [Additive Layer Tracks](#additive-layer-tracks) |
| Goes away | With **Reset**, or when a linked sequence writes the clip |
| Undo | Each drag, and each typed value, is one undo step |

::: tip The keys work only while you are not typing
**W**, **E**, **R**, **Q** and **X** do nothing while a text field has the focus, or while the camera is flying with the right button held.
:::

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

A clip made for another skeleton looks broken in the preview; a tree full of grey names is how you tell. A preview with no skinned mesh at all (a bare skeleton) colours nothing dark.

| To | Do |
| --- | --- |
| Select a bone | Click it. The preview draws the skeleton, the handles move to the bone, and the **Inspector** shows its pose |
| Show the bone again in the Inspector after selecting a key or notify | Click the bone again |
| Let go of it | Click empty space in the tree: the skeleton drawing goes away |
| Start a correction on it | Right-click → **Add Correction Track**: an empty row under **Additive Layer Tracks** |
| Remove its correction | Right-click → **Remove This Joint's Correction**. The clip's own keys are never removed here |
| Put its name into a notify's **Bone** field | Drag it there |

With no preview model the tab says **No preview model. Pick one in Basic Settings.**

## The Timeline

The timeline is a transport bar, a ruler, and a column of rows. The red line is the playhead; the white line on the ruler is the clip's end; the ruler counts frames (`f0`, `f6`…) at the **Frame Rate** of [Basic Settings](./index.md#basic-settings).

### Transport

| Button | Key | Does |
| --- | --- | --- |
| To start | **Home** | Jumps to the first frame. Playing stays playing |
| One frame back | **Left** or **,** | Steps back one frame of the **Frame Rate** |
| Play / pause | **Space** | Plays from the playhead. From the very end it starts over |
| One frame forward | **Right** or **.** | Steps forward one frame |
| To end | **End** | Jumps to the last frame |
| **x1.0** | **[** and **]** | Playback speed: **x0.1**, **x0.25**, **x0.5**, **x1.0**, **x2.0**, **x5.0**, **x10.0**. Preview only |
| `0.000 / 0.519s  f0` | | Playhead time, clip length, and the frame the playhead is on |
| Tick box | | **Snap to Frames** |
| **Fit** | | Fits the whole clip into the view |
| **-** / **+** | | Zoom out and in |

The keys work wherever the clip editor has the focus, but not while you type in a field. There is no stop button and no loop button: **Home** while paused is a stop, and the preview loops when the clip's **Loop** is on and stops at the end when it is off.

| On the timeline | Does |
| --- | --- |
| Click or drag on the ruler | Moves the playhead, snapped to frames. Hold **Ctrl** to place it freely |
| Mouse wheel | Zooms in and out around the cursor |
| **Ctrl** + wheel, or a sideways wheel | Moves the view earlier or later |
| **Shift** + wheel | Scrolls the rows up and down |
| Drag the divider between the names and the rows | Widens or narrows the name column |
| Click a row's arrow | Opens or closes it |

### Track Groups

<figure>
<img src="/assets/entitystudio/animation/clip-timeline-groups.webp" alt="The timeline of an editable copy of walk_forward with its four groups open: Notifies with a Play Sound point on track 1 at frame 6 and a Notify State window named Stride on track 2; Curves with FootIK opened into its graph; Additive Layer Tracks with lower_arm_r opened into Translation, Rotation (deg) and Scale; Sync Markers with two markers at frames 6 and 18">
<figcaption>All four groups of a copy of <code>walk_forward</code> in use: two notify tracks, the curve <code>FootIK</code> opened into its graph, a correction on <code>lower_arm_r</code>, and two sync markers.</figcaption>
</figure>

| Group | **+** beside it | Holds |
| --- | --- | --- |
| **Notifies** | Adds a notify track | Events at points or over stretches of the clip: sounds, effects, gameplay windows. See [Notifies](./notifies.md) |
| **Curves** | Adds an empty curve | Named values over time. See [Curves and Morph Targets](./curves.md) |
| **Additive Layer Tracks** | Adds a correction row for the bone selected in the Skeleton Tree. Nothing happens when no bone is selected | Corrections to bones, layered over the clip's own keys. See [Additive Layer Tracks](#additive-layer-tracks) |
| **Sync Markers** | Adds a marker at the playhead | Named points such as `LeftFoot` that other clips line up by. See [Sync Markers](./sync-markers.md) |

The **+** buttons are missing on a read-only clip.

### Notifies, Curves and Sync Markers

Each has a page of its own:

| Rows | In short | In full |
| --- | --- | --- |
| **Notifies** | Right-click a notify track → **Add Notify...** or **Add Notify State...**, drag a notify to move it, select it to set it up in the **Inspector** | [Notifies](./notifies.md#adding-one) |
| **Curves** | **+** adds a curve called `Curve`; name it in the **Inspector**, open its row, double-click its graph to key it | [Curves and Morph Targets](./curves.md#adding-a-curve-to-a-clip) |
| **Sync Markers** | **+** or a double-click adds a marker called `Marker`; name it in the **Inspector** | [Sync Markers](./sync-markers.md#adding-and-editing-markers) |

<figure>
<img src="/assets/entitystudio/animation/clip-curves.webp" alt="A clip's Curves row open, showing a curve graph with keys">
</figure>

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

The preview shows corrections at once, and saving folds them into what the game plays. The file keeps both, so the correction rows are still there the next time you open it. Nothing in the game knows a correction existed: it plays the folded keys.

::: info Not the same as an additive clip
A correction changes this clip. The **Additive** setting in Basic Settings is something else: it makes the whole clip a difference to be added on top of other animations. See [Additive Clips](./additive.md).
:::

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

A keyed bone gets a key on all three of its rows (position, turn and scale) at once, even for the parts you did not touch. The key lands on the nearest frame while **Snap to Frames** is on. One press of **Key** is one undo step, however many bones it keyed. **Key** and **Reset** are on the preview's toolbar, and at the bottom of the **Inspector** while a bone is selected.

::: warning One key holds for the whole clip
Before its first key and after its last, a correction keeps that key's value. A single key bends the bone for the whole clip. Key the start and end unmoved first, as in steps 2 and 3, so the correction has somewhere to come from and go back to.
:::

| Row | Holds |
| --- | --- |
| The bone's row | All nine curves at once, drawn faintly; it opens into the three rows below. The icon on it removes the correction |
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
| Delete keys | **Delete**, while the timeline has the focus. Or right-click a key → **Delete Key**. The same menu sets the row's **Interpolation**, and on a Cubic row the key's **Tangents** (**Flat** or **Auto**) |
| Copy and paste | **Ctrl+C**, move the playhead, **Ctrl+V**. Keys land at the playhead with their spacing kept, in this clip or another |
| Show one curve only | Click its name in the list on the left. Click it again, or the empty space below the list, for all of them |
| Zoom the values | **Alt** + wheel over the graph |
| Shape a smooth key | Select a single key on a **Cubic** curve and drag its two handles |

The list on the left of an open row shows each curve's colour (X red, Y green, Z blue), its name, and its value at the playhead. A closed row shows a faint line of each curve and a dot per key.

| **Inspector**, key selected | What it is |
| --- | --- |
| **Time** | Seconds. A time another key of the same curve already has is refused |
| The values | One row per component |
| **Interpolation** | How the curve goes from key to key. It applies to the whole curve |

| **Interpolation** | Between two keys |
| --- | --- |
| **Step** | Holds the first key's value, then jumps |
| **Linear** | A straight line. New curves and corrections start with this |
| **Cubic** | A smooth curve shaped by each key's handles. Switching to it works out handles from the neighbouring keys, so the curve keeps its shape; switching away keeps them for when you come back |

::: info A key is all three axes
A correction key holds X, Y and Z together. Dragging one axis's key sideways moves the other two with it; up and down changes only that axis.
:::

### Snapping

With **Snap to Frames** on, a dragged key, notify or marker lands on a whole frame, unless one of these is within a few pixels, in which case it lands there instead:

| Snaps to | |
| --- | --- |
| The playhead, 0, the clip's end | |
| Every notify's start, and every window's end | Lining a curve key up with the footstep above it is one drag |
| Every curve key and every correction key | |

Sync markers are not snap targets. Hold **Ctrl** while dragging to turn all of it off for that drag.

::: warning Dragging past the end makes the clip longer
A key, notify or marker dragged past the white line lengthens the clip to reach it. See [Duration](./index.md#duration).
:::

## The Inspector

What the **Inspector** shows follows the last thing you clicked:

| Selected | Shows |
| --- | --- |
| Nothing, and no bone | **Bone**: **Select a bone in the Skeleton Tree to pose it.** |
| A bone | **Bone** and its name, **Position**, **Rotation**, **Scale** at the playhead, then **Key** and **Reset**. With no preview model: **No preview model, so this bone has no pose to show.** |
| A notify | The notify's own settings, then **Notify Color**, **Time**, **Duration**, **Track**, **Trigger Settings** and **Advanced**. See [Trigger Settings](./notifies.md#trigger-settings) |
| Several notifies or markers | Nothing: settings are shown for one at a time |
| A curve's row | **Name**, **Interpolation** |
| A correction's **Translation**, **Rotation (deg)** or **Scale** row | **Interpolation** |
| A correction's bone row | Nothing of its own: the pane keeps showing the bone |
| A key | **Time**, its values, **Interpolation** |
| A sync marker | **Name**, **Time** |

Numbers typed into the Inspector are one undo step each. A row that is edited behind its back (a key dragged on the timeline, say) updates by itself.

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

<!-- check: link the Sequence chapter once it exists -->

The same menu is on the clip editor's toolbar, and under a clip's right-click in Resources.

| Entry | Does |
| --- | --- |
| **Edit Bone by Bone (FK)** | A sequence with a control for every bone, keyed from the clip |
| **Edit With a Rig Asset** ▸ | A sequence with the clip keyed into the controls of a Control Rig asset (see [The Control Rig Node](../animation-blueprint/anim-graph/control-rig-node.md)). Bones the rig does not move keep the clip's animation. Only rigs whose graph has a **Backwards Solve** event can be used: that is what turns each frame of the clip into control values |
| **Only Rigs for This Skeleton** | Lists only rigs whose bones are all in the clip's skeleton, and rigs that take their bones from whatever they are put on. On by default |
| **Open Linked Sequence** | Opens the sequence this clip is edited in |
| **Link Settings...** | How the sequence writes into the clip, below |
| **Unlink** | The sequence stops writing into the clip. Both stay as they are; nothing is undone |

Entries that cannot be used are greyed, with the reason after their name: **(choose a Preview Subject first)**, **(not linked to one)**, **(that sequence is gone)**, **No rig asset can read a clip back into its controls**, **No rig asset fits this skeleton (turn off Only Rigs for This Skeleton to see all)**.

It makes two assets:

| Asset | Where | Is |
| --- | --- | --- |
| `<clip>Sequence` | Next to the clip | The sequence, linked to the clip. A number is added if the name is taken |
| `<clip>_body` | With your prefabs | A prefab of the **Preview Subject**: the stand-in body the sequence moves |

| If the clip | Edit in Sequence |
| --- | --- |
| Has no **Preview Subject** | Refuses: **choose a Preview Subject first** |
| Has unsaved changes | Asks to save first: the sequence is made from the saved clip |
| Is already linked to a sequence | Asks: **Open It**, or **Make a New One** (the old sequence is kept but no longer linked) |
| Is read only | Copies it into your library and links the copy. The message says where it went |
| Has corrections | Puts them into the sequence's keys. The first write back folds them into the clip's own keys and clears the correction rows |
| Has keys between the frames of any common frame rate | Reads it at the nearest rate and says so: a key between two of those frames is lost in the sequence, and writing back changes the clip there |
| Is edited with a rig | Checks how closely the rig gives the clip back, and says so: within 0.01 blocks and 1° is fine; beyond that the message names the bone furthest off. Where the rig cannot reach, the body will not follow the clip |

The new sequence opens with its preview on, and its bar says what was made, from which clip, played by which stand-in.

### The Link Bar

While a clip is linked, a bar under its toolbar says so:

| The bar says | Means | Buttons |
| --- | --- | --- |
| **Linked to the sequence …: saving that sequence overwrites this clip's bone keys** | Linked, written on every save of the sequence | **Open Sequence** |
| **Linked to the sequence …: it writes this clip's bone keys when Write Back Now is pressed there** | Linked, with **Write Back on Save** off | **Open Sequence** |
| **Linked to the sequence …, which is gone** | The sequence was deleted | **Unlink** |
| **The link to the sequence … is broken: that sequence writes into …** (or **writes into no clip**) | The two no longer name each other, because one was copied or changed outside the editor | **Relink** (the sequence writes into this clip again), **Unlink** |

To unlink a working link, use **Unlink** in the **Edit in Sequence** menu.

Bone keys are replaced at each write back; the clip's notifies, curves and sync markers are kept. Bones you moved in the clip editor and had not keyed are let go of when the sequence writes the clip. Only Control Rig tracks laid over the body's pose are written into the clip; other tracks on the body show in the sequence but are not saved in the clip.

| **Link Settings** | Default | What it does |
| --- | --- | --- |
| **Frame Rate** | The rate the clip's keys are on | Keys a second written into the clip: one per frame, for every bone |
| **Reduce Keys** | Off | Leaves out keys the motion does not need: a key is dropped where a straight line between its neighbours still passes within **Tolerance**. Off: a key every frame |
| **Tolerance** | 0.01 | How far a dropped key may be off: degrees for turns, the skeleton's units for positions, each number for scale. Bigger drops more |
| **Write Back on Save** | On | Saving the sequence writes the clip. Off: only **Write Back Now** in the sequence does |

::: warning Save the clip before the sequence writes into it
If the clip's own tab has unsaved changes, the write back is refused rather than throwing them away: **Not written back: … has unsaved changes in its own tab.** Save or close the clip's tab, then save the sequence again or press **Write Back Now** there. Closing the sequence while a write back is owed asks: **Write Back and Close** or **Close Anyway**.
:::

## Saving, Undo and Closing

| | |
| --- | --- |
| Save | **Save**, or **Ctrl+S** anywhere in the clip's tab. The file holds the clip as the game plays it, plus the editor's part: the correction rows, the preview rows, the link to a sequence. The game never reads the editor's part |
| Undo, redo | Every edit: settings, keys, notifies, markers, curves, corrections, bone moves. A drag is one step |
| Close | A tab with unsaved changes asks whether to save first. If the save fails, the tab stays open |
| A save that fails | **Save Failed**: **The clip could not be written. See the log for the cause.** The tab stays unsaved |

## Keyboard Shortcuts

| Key | Does |
| --- | --- |
| **Space** | Play / pause |
| **Home** / **End** | To the first / last frame |
| **Left**, **,** / **Right**, **.** | One frame back / forward |
| **[** / **]** | Slower / faster preview |
| **W** / **E** / **R** / **Q** | Move / turn / scale handles, or none |
| **X** | World axes or the bone's own |
| **Delete** | Delete the selected keys, notifies or markers |
| **Ctrl+C** / **Ctrl+V** | Copy / paste keys, notifies or markers, at the playhead |
| **Ctrl+Z** / **Ctrl+Y** (or **Ctrl+Shift+Z**) | Undo / redo |
| **Ctrl+S** | Save, anywhere in the clip's tab |
| **Ctrl** while dragging | No snapping |
| **Alt** + wheel | Zoom a curve graph's values |

The keys can be changed in the editor's settings, see [Settings and Shortcuts](../../editor/settings-and-shortcuts.md).
