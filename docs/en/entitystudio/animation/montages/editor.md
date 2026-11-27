# The Montage Editor

The montage editor is where a montage is put together: which clips play on which slot, where its sections are, how it blends, and its own notifies and curves. This page goes through every pane and every row; what sections, blends and notifies do at runtime is on their own pages.

## Making a Montage

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Resources → **Animation** → **Montage**, right-click a folder → **Add a New Resource**, rename it `swing`, double-click it.
2. A new montage has one slot track, **DefaultSlot**, and one section, **Default**, at 0.
3. If the preview is empty, set **Preview Subject** in **Basic Settings** to **Prefab**, `es:my_first_entity`.
4. Drag a clip from Resources → **Animation Clip** (here `swing_right`) onto the **DefaultSlot** row of the timeline.
5. Press **Space** to play it in the preview. **Save** (**Ctrl+S**).

A new montage starts as:

| Setting | Starts at |
| --- | --- |
| **Name** | `Montage` |
| **Group** | `DefaultGroup` |
| Slot tracks | One, **DefaultSlot**, empty |
| Sections | One, **Default**, at 0, leading nowhere |
| **Blend In**, **Blend Out** | 0.25 s each, **Hermite Cubic**, no profile |
| **Blend Out Trigger Time** | -1 |
| **Auto Blend Out** | On |

::: warning A 0.3 s swing with 0.25 s blends
With the default blends, `swing` (one 0.3 s `swing_right`) starts blending out before it has blended in and barely shows. Shorten the blends for a short move: see [Short Montages](./blending.md#short-montages).
:::

Montages are never imported: you make every one, so every one you make is editable. A montage that is not a file of your project, such as one a mod registers in Java, opens **Read-only**.

## The Panes

<figure>
<img src="/assets/entitystudio/animation/montage-timeline.webp" alt="The swing montage editor with the swing_right segment selected and its rows in the Inspector">
<figcaption>The <code>swing</code> montage, its segment selected.</figcaption>
</figure>

| Pane | Where | Holds |
| --- | --- | --- |
| **Basic Settings** | Left | The montage's own settings, see [Basic Settings](#basic-settings) |
| **Skeleton** | Left, a tab beside Basic Settings | The preview rig's bones. Click one to see it drawn white in the preview; drag one onto a notify's **Bone** field |
| **Preview** | Middle, top | The montage playing on the preview model, see [The Preview](#the-preview) |
| **Timeline** | Middle, bottom | Sections, slot tracks, notifies and curves, with the transport. See [The Timeline](#the-timeline) |
| **Inspector** | Right | Whatever is selected on the timeline, see [The Inspector](#the-inspector) |

The bar at the top holds **Save** and the status: **Saved**, **Unsaved changes** or **Read-only**. **Save** is only active while there is something to save. The tab's name gets a `*` while there is something to save, and closing it then asks first. Every change goes on the editor's undo history (**Ctrl+Z**).

## The Preview

The preview plays the montage the way a character in the world does: through the same montage player, on a graph of its own that is only a **Slot** for the **Preview Slot**, then the output. It needs no Animation Blueprint, and shows one slot at a time. When the Preview Slot has nothing on it and another slot has, the preview switches to that slot.

| On the preview's header | Does | Default |
| --- | --- | --- |
| **RM: Reset** | The model follows the montage's root motion and comes back each time the montage starts over | Yes |
| **RM: Loop** | The model follows the root motion and keeps what it travelled | |
| **RM: Ignore** | The model stays where it is | |
| **View** → **Bones** | Draw the rig through the model while a bone is selected in the Skeleton tab, the selected one white | On |
| **View** → **FX Scrub** | Effects stand for the playhead: scrubbing replays them at the age that moment calls for | On |
| **View** → **Clear FX On Loop** | Each time round, what the last round left in the air goes | On |
| **View** → **Display Info** | Triangles, bones, particles and the preview's own cost, in a corner | |

The root motion and **View** choices are the editor's, not the montage's: they are not saved with it, and the **View** ones are shared with the clip editor. A montage that has no Preview Subject saved borrows the model its first clip was imported with, when it is opened.

| The preview | Does |
| --- | --- |
| Section links | Followed as in the game: a section linked to itself loops, one linked to nothing ends. See [Sections](./sections.md) |
| **Loop** on (the transport's loop switch) | A chain that ended starts again from the start of the section it ended in, not from 0, so you can watch the second stage of a combo over and over |
| **Loop** off | The playhead stops where the chain ended: the end of the last section played, not always the end of the montage |
| An edit while playing | Restarts the play from the same position, with the edit in it |
| Notifies | Fire as the playhead crosses them, when their **Fire In Editor** is on. See [Notifies and Curves](./notifies-and-curves.md) |

## Basic Settings

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Name** | `Montage` | The montage's name, as the [montage events](./events.md) report it and their **By name** filter matches. Also how a call that names a montage (**Montage Stop**, **Montage Is Playing**…) recognises a play of it after the file was saved again | Not the file name: renaming the file leaves it alone. Every new montage is called `Montage` until you change it: give each its own, see the warning below |
| **Group** | `DefaultGroup` | Playing a montage stops every montage in the same group. Empty means `DefaultGroup` | See [Groups](./slots-and-groups.md#groups) |
| **Tags** | None | What kind of montage this is, as gameplay tags: `ability.attack.light`, `ability.dodge`. One picker per row; **+** adds a row | Not the Group: tags never stop anything. See [Tags](./slots-and-groups.md#tags) |
| **Blend In** | 0.25 s, **Hermite Cubic** | How it fades in: **Time**, **Blend Option**, **Custom Curve**, **Blend Profile** | See [Blending In and Out](./blending.md#blend-in-and-blend-out) |
| **Blend Out** | 0.25 s, **Hermite Cubic** | How it fades out at its end, or when stopped with its own blend | |
| **Blend Out Trigger Time** | -1 | Seconds before the end at which the automatic blend out starts. -1 uses the Blend Out time, so the blend ends with the montage | See [How a Montage Ends](./blending.md#how-a-montage-ends) |
| **Auto Blend Out** | On | Blend out on reaching the end of a section that leads nowhere. Off, the montage stays on its last frame until stopped | Off for a pose held until a script lets go |
| **Sync Group** | Empty | Kept with the montage, but nothing reads it when the montage plays <!-- check: Montage.syncGroup() has no runtime reader (SlotNode leaves sync groups out) and the row has no tooltip; confirm before documenting a use --> | Leave it empty |
| **Link Sections In Order** | **Create Default** | Links every section to the next one in time, and the last to nothing | A plain chain after you added sections by hand. See [Sections](./sections.md#linking-them-all-at-once) |
| **Unlink All Sections** | **Clear** | Unlinks every section: each plays to its end and blends out | A montage of separate moves, picked by **Starting Section** |
| **Preview Subject** | None (guessed on open) | What the preview shows: **None**, a **Source Model**, or a **Prefab** | Saved with the montage, never read in the game |
| **Preview Skeleton** | Empty | Leave empty to use the subject's own rig; set it when the montage's clips are made for another skeleton. Also decides which blend profiles the **Blend Profile** lists offer | |
| **Preview Slot** | The first slot | Which slot the preview shows. Segments on other slots do not show | Saved with the montage, never read in the game |
| **Frame Rate** | 30 | Frames per second for the ruler's frame numbers and for snapping (1 to 240). The montage itself keeps times in seconds | An editor setting, not saved |
| **Snap to Frames** | On | Drags land on frame boundaries. The same switch as the one on the timeline's transport bar. Hold **Ctrl** while dragging to ignore it once | An editor setting, not saved |

::: warning Give every montage its own Name
A call that names a montage finds its play by the montage itself, or failing that by its **Name**. Two montages left at the default `Montage` share a Name: **Montage Stop** on `swing` can then stop a playing `combo`, and **Montage Is Playing** on one answers for the other. A **By name** event filter matches both as well.
<!-- check: MontagePlayer.sameMontage falls back to the Name field, so two montages with the same Name are taken for each other; confirm this is intended -->
:::

## The Inspector

| Selected | The Inspector shows |
| --- | --- |
| Nothing | The montage's **Name**, **Length** (the furthest segment end, in seconds) and **Summary** (slots, segments, sections, length), read only |
| A segment | Its clip window, rate and loops, see [Segment Settings](#segment-settings) |
| A slot's header | **Slot Name** and **Preview Slot**, see [Slot Rows](#slot-rows) |
| A section marker | **Name**, **Time**, **Next Section**, see [Section Settings](./sections.md#section-settings) |
| A notify | Its type's settings and the trigger settings, see [Notifies and Curves](./notifies-and-curves.md) |
| A curve | The curve's name and keys, see [Curves](../clips/curves.md) |

## The Timeline

| Row | Holds | **+** on its header |
| --- | --- | --- |
| **Montage** | The **Sections** row and one row per slot track | **New Slot** |
| **Sections** | The section markers, see [Sections](./sections.md) | |
| A slot row (**DefaultSlot**) | That slot's segments, see below | |
| **Notifies** | The montage's own notify tracks, see [Notifies and Curves](./notifies-and-curves.md) | Adds a notify track |
| **Curves** | The montage's own curves | Adds an empty curve: double-click in its graph to key it |

The transport bar holds the play buttons, **Loop**, the preview speed (**x1.0**), the playhead's time over the length and its frame number, and the **Snap to Frames** box. On the right, **Fit** zooms to the whole montage, **-** and **+** zoom out and in. Its keys work while the montage editor has the focus:

| Key | Does |
| --- | --- |
| **Space** | Play / pause |
| **Home** / **End** | To the start / to the end |
| **←** / **→** (or **,** / **.**) | One frame back / forward |
| **L** | Loop on / off (on by default) |
| **[** / **]** | Slower / faster preview |
| **Delete** | Delete what is selected on the timeline |
| **Ctrl+C**, **Ctrl+V** | Copy and paste section markers or notifies, pasted at the playhead |

Drag on the ruler to scrub. A dragged notify or marker snaps to frames (with **Snap to Frames** on), to segment edges, to section markers and to the montage's curve keys. The transport is the clip editor's, see [The Clip Editor](../clips/clip-editor.md).

## Slot Tracks and Segments

A **slot track** is one row of clips for one slot. A **segment** is one clip on it. Drag a clip from Resources → **Animation Clip** onto a slot row: it becomes a segment, the whole clip once at rate 1.

| Segments | Rule |
| --- | --- |
| Order | Always end to end from 0, with no gaps. A dropped clip goes after whichever segment ends before the drop point |
| Moving | Drag a block. Dragged past its neighbour, the two swap |
| Length | Not dragged: set the clip window, rate and loops in the Inspector |
| Colour | Green. Orange when its **End Time** runs past its clip, or its clip cannot be found: the clip got shorter, or was renamed or deleted |
| Hover | Shows the clip and where the segment starts and ends |
| The montage's length | The end of the furthest segment, over every slot. Sections and notifies past it are pulled back to it when segments get shorter; a notify window is moved back whole rather than cut |

Click a segment to select it. Right-click it for **Delete Segment** and **Reset Segment Length**, above the slot's own menu.

### Segment Settings

| Segment row | Default | What it does |
| --- | --- | --- |
| **Animation** | The dropped clip | Which clip. Picking another resets the window to the whole new clip |
| **Starting Position** | Read only | Where the segment sits on the track. The segments before it decide it: drag the block to reorder |
| **Start Time** | 0 | Where in the clip the segment begins, in clip seconds |
| **End Time** | The clip's length | Where in the clip it ends. Shortening the window shortens the segment; it does not speed the clip up, that is **Play Rate**. An end before the start is refused |
| **Play Rate** | 1 | Clip seconds per track second. 2 plays it twice as fast in half the track; a negative rate plays the window backwards. About 0 counts as 1 |
| **Loop Count** | 1 | How many times the window plays before the segment ends (1 to 1000) |
| **Length on Track** | Read only | Loop Count × (End Time − Start Time) ÷ Play Rate (taken without its sign), in track seconds, with the sum written out. The segments after it move with it |
| **Segment Length** | **Reset to Clip** | Puts **Start Time** and **End Time** back to the whole clip. Fixes an orange block after the clip changed |

| `swing_right` (0.3 s) with | Length on Track |
| --- | --- |
| The defaults | 0.3 s |
| **Play Rate** 2 | 0.15 s |
| **Play Rate** -1 | 0.3 s, the swing played backwards |
| **Start Time** 0.1, **End Time** 0.2 | 0.1 s: only the strike |
| **Loop Count** 3 | 0.9 s: three swings in a row |

::: tip Segment rate and montage rate are different things
A segment's **Play Rate** is part of the asset: it changes the montage's length. The rate a montage is played at (**Play Rate** on Play Montage, **Montage Set Play Rate**) scales the whole montage, sections and notifies included, and changes nothing in the asset.
:::

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-segment-settings.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-segment-settings.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-segment-settings.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-segment-settings.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The <code>swing_right</code> segment: <b>Play Rate</b> 2 halves its block, <b>Loop Count</b> 3 triples it, <b>Start Time</b> 0.1 trims it to the strike and <b>Reset to Clip</b> puts the whole clip back. <code>swing_left</code> dropped after it, then dragged past it: the two swap.</figcaption>
</figure>

### Slot Rows

<figure>
<img src="/assets/entitystudio/animation/montage-slot-menu.webp" alt="Right-click on the DefaultSlot header: New Slot, Duplicate Slot, Preview Slot">
<figcaption>Right-click a slot's header. <b>Delete Slot</b> is there too once a montage has more than one slot.</figcaption>
</figure>

A slot row's header shows the slot's name, with **●** after the one the preview shows.

| To | Do |
| --- | --- |
| Add a slot | **+** on the **Montage** row, or right-click a slot → **New Slot**. It is called `Slot`, then `Slot 2`… |
| Rename it | Click its header, then **Slot Name** in the Inspector. An empty name, or one another slot has, is refused |
| Show it in the preview | Right-click → **Preview Slot**, or tick **Preview Slot** in the Inspector |
| Copy it with its segments | Right-click → **Duplicate Slot**: `<name> Copy`, below it |
| Remove it | Right-click → **Delete Slot**. Not offered for the last one: a montage always has a slot |

The slot's name has to match a **Slot** node's **Slot Name** in the graph that plays it, letter for letter. What several slot tracks do at runtime is in [Slots and Groups](./slots-and-groups.md#several-slot-tracks-in-one-montage).

::: warning Root motion comes from the first slot track only
Only the top slot track's clips can move the body. Put the clip that carries the travel on the first row. See [Root Motion](./root-motion.md).
:::

## The Skeleton Tab

The **Skeleton** tab lists the preview rig's bones. With no preview model it says **No preview model. Pick one in Basic Settings.**

| To | Do |
| --- | --- |
| See where a bone is | Click it: with **View** → **Bones** on, the rig is drawn through the model, this bone white |
| Fill a notify's **Bone** field | Drag the bone onto it (**Drag a bone onto a notify's Bone field.**) |

## Saving and Files

| | |
| --- | --- |
| Save | **Save** on the top bar, or **Ctrl+S**. If the file cannot be written, **Save failed** says so and the tab stays unsaved |
| File | A `.es_montage.nbt` file in the folder you made it in |
| Saved with it | Everything in **Basic Settings** except **Frame Rate** and **Snap to Frames**; the slot tracks, sections, notifies and curves |
| Used in the game | Everything but the three preview rows |
| A montage registered in Java | Opens **Read-only**: it can be looked at and previewed, not changed |

Changing a montage that is already playing in the world does not change the plays already running: each play keeps the montage it started with. The next play uses the saved version. Calls that name a montage (**Montage Stop**, **Montage Is Playing**…) still find a running play of it after a save.

## Next

- [Sections](./sections.md): chains, loops and combos.
- [Slots and Groups](./slots-and-groups.md): getting the montage into the graph.
