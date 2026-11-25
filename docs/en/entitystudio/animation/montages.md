# Montages and Slots

A **montage** is a one-off move played on top of whatever the Anim Graph is doing: a sword swing, drinking a potion, a hit reaction. It blends in, plays, and blends back out by itself, so the graph does not need a state for every action.

```mermaid
flowchart LR
    L["Locomotion"] --> S["Slot: DefaultSlot"]
    M["Montage: swing"] -.-> S
    S --> O["Output Pose"]
```

The graph needs a **Slot** node where the montage may take over. While nothing plays in that slot, the pose passes straight through.

| A montage has | Which is |
| --- | --- |
| Slot tracks | One row of clips per slot it plays on: `DefaultSlot`, an upper-body slot… |
| Segments | The clips on a slot track, end to end. Each plays a window of one clip, at a rate, a number of times |
| Sections | Named points along it. Each says which section plays after it: combos, loops, endings |
| Notifies and curves | Its own, on top of the ones inside its clips |
| Blend In, Blend Out | How it fades in over the graph's pose, and back out |

## The Montage Editor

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

| Pane | Where | Holds |
| --- | --- | --- |
| **Basic Settings** | Left | The montage's own settings, see [Basic Settings](#basic-settings) |
| **Skeleton** | Left, a tab beside Basic Settings | The preview rig's bones. Click one to see it drawn white in the preview; drag one onto a notify's **Bone** field |
| **Preview** | Middle, top | The montage playing on the preview model |
| **Timeline** | Middle, bottom | Sections, slot tracks, notifies and curves, with the transport. See [The Timeline](#the-timeline) |
| **Inspector** | Right | Whatever is selected on the timeline. With nothing selected: the montage's **Name**, **Length** and **Summary** (slots, segments, sections, length) |

The bar at the top holds **Save** and the status: **Saved**, **Unsaved changes** or **Read-only**. The tab's name gets a `*` while there is something to save, and closing it then asks first. Every change goes on the editor's undo history (**Ctrl+Z**).

Montages are never imported: you make every one, so every one you make is editable. A montage that is not a file of your project, such as one a mod registers in Java, opens **Read-only**.

### The Preview

The preview plays the montage the way a character in the world does, on a graph of its own that is only a Slot for the **Preview Slot**, then the output. It needs no Animation Blueprint, and shows one slot at a time. When the Preview Slot has nothing on it and another slot has, the preview switches to that slot.

| On the preview's header | Does | Default |
| --- | --- | --- |
| **RM: Reset** | The model follows the montage's root motion and comes back each time the montage starts over | Yes |
| **RM: Loop** | The model follows the root motion and keeps what it travelled | |
| **RM: Ignore** | The model stays where it is | |
| **View** → **Bones** | Draw the rig through the model while a bone is selected in the Skeleton tab, the selected one white | On |
| **View** → **FX Scrub** | Effects stand for the playhead: scrubbing replays them at the age that moment calls for | On |
| **View** → **Clear FX On Loop** | Each time round, what the last round left in the air goes | On |
| **View** → **Display Info** | Triangles, bones, particles and the preview's own cost, in a corner | |

The root motion and View choices are the editor's, not the montage's: they are not saved with it. A montage that has no Preview Subject saved borrows the model its first clip was imported with, when it is opened.

## Basic Settings

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Name** | `Montage` | The montage's name, as the [montage events](#montage-events) report it and their **By name** filter matches | Not the file name: renaming the file leaves this alone |
| **Group** | `DefaultGroup` | Playing a montage stops every montage in the same group. Empty means `DefaultGroup` | See [Groups](#groups) |
| **Tags** | None | What kind of montage this is, as gameplay tags: `ability.attack.light`, `ability.dodge`. A script listening to montages can hear a whole tag instead of one montage: `ability.attack` hears every attack | Not the Group: tags never stop anything |
| **Blend In** | 0.25 s, **Hermite Cubic** | How it fades in, see [Blend In and Blend Out](#blend-in-and-blend-out) | |
| **Blend Out** | 0.25 s, **Hermite Cubic** | How it fades out at its end, or when stopped with its own blend | |
| **Blend Out Trigger Time** | -1 | Seconds before the end at which the automatic blend out starts. -1 uses the Blend Out time, so the blend ends with the montage | See [How a Montage Ends](#how-a-montage-ends) |
| **Auto Blend Out** | On | Blend out on reaching the end of a section that leads nowhere. Off, the montage stays on its last frame until stopped | Off for a pose held until a script lets go |
| **Sync Group** | Empty | Kept with the montage, but nothing reads it when the montage plays <!-- check: Montage.syncGroup() has no runtime reader (SlotNode leaves sync groups out); confirm before documenting a use --> | Leave it empty |
| **Link Sections In Order** | **Create Default** | Links every section to the next one in time, and the last to nothing | A plain chain after you added sections by hand |
| **Unlink All Sections** | **Clear** | Unlinks every section: each plays to its end and blends out | A montage of separate moves, picked by **Starting Section** |
| **Preview Subject** | None (guessed on open) | What the preview shows: **None**, a **Source Model**, or a **Prefab** | Never read in the game |
| **Preview Skeleton** | Empty | Leave empty to use the subject's own rig; set it when the montage's clips are made for another skeleton | |
| **Preview Slot** | The first slot | Which slot the preview shows. Segments on other slots do not show | |
| **Frame Rate** | 30 | Frames per second for the ruler's frame numbers and for snapping (1 to 240). The montage itself keeps times in seconds | An editor setting, not saved |
| **Snap to Frames** | On | Drags land on frame boundaries. The same switch as the one on the timeline's transport bar. Hold **Ctrl** while dragging to ignore it once | |

### Blend In and Blend Out

**Blend In** and **Blend Out** are groups of the same four rows:

| Row | Default | What it does |
| --- | --- | --- |
| **Time** | 0.25 | Seconds the blend takes. 0 cuts straight in or out |
| **Blend Option** | **Hermite Cubic** | The shape of the blend, each drawn beside its name. The same fifteen shapes a transition's Blend Mode offers (see [State Machines](./animation-blueprint/state-machines.md)): **Linear**, **Cubic**, **Hermite Cubic**, **Sinusoidal**, **Quadratic In Out**, **Cubic In Out**, **Quartic In Out**, **Quintic In Out**, **Circular In**, **Circular Out**, **Circular In Out**, **Exponential In**, **Exponential Out**, **Exponential In Out**, **Custom** |
| **Custom Curve** | Linear | Shown with **Custom** only. Left to right is the blend's progress, bottom to top how far in the montage is, kept between 0 and 1. **Shift+click** adds a key, drag moves one, **Delete** removes the selected; double-click opens the full curve editor, **Load** copies in a preset. Kept when another shape is picked, so going back to Custom does not lose it |
| **Blend Profile** | **None** | A per-bone table on the skeleton, by name: the bones it lists blend sooner or harder than the rest, so the sword arm arrives before the legs. Only **Time Factor** and **Weight Factor** profiles are offered |

::: info Blend profiles come from the skeleton
The list shows the profiles of the preview's skeleton. The name is looked up again on whatever skeleton the montage plays on, so a skeleton without that profile blends every bone alike. Blend masks are left out on purpose: a mask gives the bones it does not list no weight at all, and a montage blending by one would drop them.
:::

### How a Montage Ends

A montage plays section after section along their links. It ends where it reaches the end of a section whose **Next Section** is **None** (see [Sections](#sections)).

| Auto Blend Out | Blend Out Trigger Time | At the end |
| --- | --- | --- |
| On | -1 | The blend out starts **Blend Out** time before the end and finishes exactly as the montage does |
| On | 0 or more | The blend out starts that many seconds before the end and takes the **Blend Out** time. If that runs past the end, the last frame is held while it fades |
| Off | Not used | The montage stays on its last frame at full weight until something stops it |

Something can also end it early: [Montage Stop](#component-functions), another montage of its [group](#groups), an ability ending. That is an **interrupted** end. A stop blends out over the time it asks for (-1 is the montage's own Blend Out); a montage pushed out by another of its group blends out over the newcomer's **Blend In**.

::: warning A montage that never ends by itself
With **Auto Blend Out** off, the montage only ends when stopped, so a Play Montage node never reaches **On Completed**: it hears **On Interrupted** instead.
:::

## The Timeline

<figure>
<img src="/assets/entitystudio/animation/montage-timeline.webp" alt="The swing montage editor with the swing_right segment selected and its rows in the Inspector">
<figcaption>The <code>swing</code> montage, its segment selected.</figcaption>
</figure>

| Row | Holds | **+** on its header |
| --- | --- | --- |
| **Montage** | The **Sections** row and one row per slot track | **New Slot** |
| **Sections** | The section markers, see [Sections](#sections) | |
| A slot row (**DefaultSlot**) | That slot's segments, see below | |
| **Notifies** | The montage's own notify tracks, see [Notifies and Curves on a Montage](#notifies-and-curves-on-a-montage) | Adds a notify track |
| **Curves** | The montage's own curves | Adds an empty curve: double-click in its graph to key it |

The transport is the clip editor's (see [Clips](./clips.md)), and its keys work while the montage editor has the focus:

| Key | Does |
| --- | --- |
| **Space** | Play / pause |
| **Home** / **End** | To the start / to the end |
| **←** / **→** (or **,** / **.**) | One frame back / forward |
| **L** | Loop on / off (on by default) |
| **[** / **]** | Slower / faster preview |
| **Delete** | Delete what is selected on the timeline |
| **Ctrl+C**, **Ctrl+V** | Copy and paste section markers or notifies, pasted at the playhead |

Drag on the ruler to scrub. The preview follows the section links as the game does: a section linked to itself loops, one linked to nothing ends. With **Loop** on, a chain that ended starts again from the start of the section it ended in, not from 0, so you can watch the second stage of a combo over and over.

A dragged notify or marker snaps to frames, to segment edges, to section markers and to the montage's curve keys.

### Slot Tracks and Segments

Drag a clip from Resources → **Animation Clip** onto a slot row: it becomes a **segment**, the whole clip once at rate 1.

| Segments | Rule |
| --- | --- |
| Order | Always end to end from 0, with no gaps. A dropped clip goes after whichever segment ends before the drop point |
| Moving | Drag a block. Dragged past its neighbour, the two swap |
| Length | Not dragged: set the clip window, rate and loops in the Inspector |
| Colour | Green. Orange when its **End Time** runs past its clip, or its clip cannot be found: the clip got shorter, or was renamed or deleted |
| Hover | Shows the clip and where the segment starts and ends |
| The montage's length | The end of the furthest segment, over every slot. Sections and notifies past it are pulled back to it when segments get shorter |

Click a segment to select it. Right-click it for **Delete Segment** and **Reset Segment Length**, above the slot's own menu.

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

### Slot Rows

<figure>
<img src="/assets/entitystudio/animation/montage-slot-menu.webp" alt="Right-click on the DefaultSlot header: New Slot, Duplicate Slot, Preview Slot">
<figcaption>Right-click a slot's header. <b>Delete Slot</b> is there too once a montage has more than one slot.</figcaption>
</figure>

A slot row's header shows the slot's name, with **●** after the one the preview shows.

| To | Do |
| --- | --- |
| Add a slot | **+** on the **Montage** row, or right-click a slot → **New Slot**. It is called `Slot`, then `Slot 2`… |
| Rename it | Click its header, then **Slot Name** in the Inspector. A name another slot has is refused |
| Show it in the preview | Right-click → **Preview Slot**, or tick **Preview Slot** in the Inspector |
| Copy it with its segments | Right-click → **Duplicate Slot**: `<name> Copy`, below it |
| Remove it | Right-click → **Delete Slot**. Not offered for the last one: a montage always has a slot |

The slot's name has to match a **Slot** node's **Slot Name** in the graph that plays it, letter for letter. See [Slots](#slots).

## Sections

A **section** is a named point on the montage. It runs from its own time to the next section's time, or to the end. The montage starts at the first section, which always sits at 0. When a section ends, the montage goes on to that section's **Next Section**, wherever it is on the timeline.

<figure>
<img src="/assets/entitystudio/animation/montage-section-details.webp" alt="The montage editor with three sections on the Sections row, Section2 selected: its Name, Time 0.1 and the Next Section list open with None, Default, Section2 and Section3">
<figcaption>Two sections added to <code>swing</code> with a double-click each. <code>Section2</code> selected: its <b>Next Section</b> list.</figcaption>
</figure>

| On the **Sections** row | Does |
| --- | --- |
| Right-click empty space → **New Montage Section at…** | Adds one at that time. Right-clicking the row's header adds one at the playhead |
| Double-click empty space | Adds one there |
| Drag a marker | Moves it. The first one stays at 0 |
| Select, then **Delete** (or right-click → **Delete Selection**) | Removes it, and unlinks every section that led to it. The last section cannot be removed |
| **Ctrl+C**, **Ctrl+V** | Copies markers and pastes them at the playhead |

A new section is called `Section<n>` (rename it in the Inspector). The section just before it in time, if it led nowhere, now leads to it, so adding sections left to right builds a chain.

Each marker's label says where it leads: `Hit1 > Hit2` leads on, `Hold (loop)` leads back into itself, `End` leads nowhere.

| Section row | What it does |
| --- | --- |
| **Name** | Unique in the montage. Renaming one relinks every section that named it |
| **Time** | Where it starts, in seconds. The first section's is fixed at 0 |
| **Next Section** | **None**, or any section, itself included. Itself loops; **None** ends the montage there |

### Chains, Loops and Branches

```mermaid
flowchart LR
    A["Draw"] --> B["Hold"]
    B --> B
    C["Release"]
```

| Next Section | When the section ends |
| --- | --- |
| Another section | Playback jumps to that section's start, even one earlier on the timeline |
| Itself | It plays again, for as long as nothing changes the link |
| **None** | The montage ends: it blends out (see [How a Montage Ends](#how-a-montage-ends)), even if more sections follow on the timeline |

Played backwards (a negative play rate), a montage follows its links backwards.

Links can also change while it plays, from a script or an ability:

| Call | Does | For |
| --- | --- | --- |
| **Montage Set Next Section** | Changes where a section leads, for this play only | A combo: the next hit is linked in only if the button comes in time |
| **Montage Jump To Section** | Goes to a section at once | Breaking out of a loop: `Hold` jumps to `Release` when the button is let go |

A jump or a relink made while the montage is already blending out at its end brings it back in: it was told to go on.

**Example: a two-hit combo.** On the `swing` montage's **DefaultSlot**, drop `swing_right` twice. Add a section `Hit2` where the second segment starts and rename the first `Hit1`. **Clear** the links, so each hit ends on its own. When the attack button comes in while `Hit1` plays, call **Montage Set Next Section** with `Hit1` → `Hit2`: the second swing follows straight on instead of the blend out.

## Slots and Groups

### Slots

A montage plays **into a slot**. The Anim Graph decides where each slot sits with a **Slot** node (Add Node → Pose → **Slot**, titled **Slot: DefaultSlot**):

| Slot node | Default | What it is |
| --- | --- | --- |
| **Source** (in) | | The pose to show while nothing plays here |
| **Pose** (out) | | The source, with whatever plays in this slot over it |
| **Slot Name** (Inspector) | `DefaultSlot` | Which slot. A montage names the same one |

| At runtime | What happens |
| --- | --- |
| A montage on a slot the graph has no Slot node for | Nothing shows. The notifies inside its clips do not fire either; the montage's own Notifies track still does |
| A montage with several slot tracks | Each track plays at its own Slot node, at once: the whole body on `DefaultSlot`, the arms on an upper-body slot |
| A montage (not additive) at full weight in a slot | Nothing under that Slot is updated: the players and state machines below it wait until the montage blends out |
| A montage whose clips are additive | Added on top of the source instead of replacing it: a recoil over a run. Set on the clip, see [Additive Animation](./blending.md#additive-animation) |
| Root motion | Read from the first slot track only, see [Root Motion](#root-motion) |

::: tip Where to put the Slot
Put `DefaultSlot` after the locomotion and before the skeletal controls, so feet IK and look-at still apply over a montage. For a montage that moves only the upper body, put a second Slot (say `UpperBody`) into the blend branch of a [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) and play the montage on that slot: the legs keep walking.
:::

::: warning The most common reason a montage does not show
The graph has no Slot of that name, or the Slot is on a branch that is not playing. The montage then plays, sends its events, and shows nothing.
:::

### Groups

Every montage belongs to a **Group** (`DefaultGroup` unless you type another).

| Rule | |
| --- | --- |
| A new montage stops its group | Playing a montage with **Should Stop All Montages** on (the default) blends out every montage of the same group, over the new one's **Blend In**. A new swing cuts the old one |
| Other groups are left alone | An `UpperBody` group of arm moves can play over a full-body `DefaultGroup` montage |
| One root motion montage at a time | A new montage with root motion stops the one already moving the body, whatever its group |

**Tags** are a different thing: they only describe the montage, for listeners that filter by tag. They never stop anything.

## Notifies and Curves on a Montage

A montage has a **Notifies** row of its own, which works as a clip's does: **+** adds a track, right-click a track for **Add Notify...** and **Add Notify State...**. See [Notifies](./notifies.md#adding-one) and [Managing Tracks](./notifies.md#managing-tracks).

| Notifies that fire as a montage plays | |
| --- | --- |
| On the montage's own **Notifies** row | Yes, at the montage's time |
| Inside the clips of its segments | Yes, when the play passes them, if the clip's slot has a Slot node that is playing |

On a montage, every notify also has **Branching Point**: it fires on its exact frame from inside the montage's step, instead of at the end of the update, so it can stop or redirect the montage on that same frame. See [Trigger Settings](./notifies.md#trigger-settings).

### Montage-Only Notifies

These are offered on a montage's Notifies row only. Their settings are in [Notifies](./notifies.md#montage-only-notifies).

| Notify | Kind | Does |
| --- | --- | --- |
| **Montage Notify** | Point | Calls back the Play Montage that started this play (**On Notify Begin**), and every **On Montage Notify Begin** listener, by its **Name**. Always a branching point |
| **Montage Notify Window** | Stretch | The same with an end: **On Notify Begin** and **On Notify End**. Always a branching point. **Is Montage Window Open** asks whether one of this name is open |
| **Combo Cancel Point** | Point | Where a combo move playing this montage goes on to the next one |
| **Interruptible Window** | Stretch | The abilities, by tag, that may cut the move short while the playhead is inside it |
| **GameplayCue (Burst)**, **GameplayCue (Looping)** | Point, stretch | Plays a gameplay cue on the body, on each machine that plays the montage |

The combat windows (attack windows, input locks, turn windows, combo windows, motion warping, root motion scale) can be put on a montage too; the combat chapter covers them.

### Curves

The **Curves** row holds the montage's own named curves, keyed in montage time. They are read as the montage plays, together with the curves inside its clips. Where both have a curve of the same name, the montage's wins. See [Curves](./curves.md).

## Playing a Montage

| From | Use | Calls back |
| --- | --- | --- |
| A Script, or the Animation Blueprint's Event Graph | [Play Montage](#play-montage) | Yes: blended in, blend out, completed, interrupted, notifies |
| An ability | [Play Montage And Wait](#play-montage-and-wait) | Yes, and ties the montage to the ability |
| Anywhere a script runs, a notify's Script included | [Montage Play](#component-functions) on the Animation Blueprint component | No: returns the length |

All of them play on an **Animation Blueprint** component: the object's own, else the first one below it. The montage is named by its place in Resources.

::: info Where a montage plays
Played on the server, a montage reaches every player who sees the body, and the server advances it, fires its notifies and applies its root motion without posing the body (see **Server Pose Evaluation** on the component). Played only on a client, it stays on that client. The client that steers a body can play it ahead of the server, and the two plays are matched up as one.
:::

### Play Montage

<figure style="max-width: 720px">
<img src="/assets/entitystudio/animation/play-montage-node.webp" alt="A Play Montage node with Montage To Play set to swing; On Completed and On Interrupted each run a Print, and On Notify Begin runs a Print fed by Notify Name">
<figcaption><b>Play Montage</b> in a Script. Each <b>On …</b> output runs later, when that happens to the play.</figcaption>
</figure>

**Play Montage** (node menu → **Montage**) starts the montage and goes on at once; its **On …** outputs fire later, as the play goes.

| Input | Default | What it does |
| --- | --- | --- |
| **Object** | This script's object | Whose Animation Blueprint plays it: the object's own, else the first one below it |
| **Montage To Play** | | The montage. Empty plays nothing and says so in the log once |
| **Play Rate** | 1 | How fast. Negative plays it backwards |
| **Starting Position** | 0 | Where to start, in seconds |
| **Starting Section** | Empty | The section to start at. When it names a section, it wins over Starting Position |
| **Should Stop All Montages** | On | Stop whatever else plays in the montage's [group](#groups) first |
| **Prediction Key** | 0 | Leave 0. On the client that steers the body a key is made; to have the server's play be the same play, send the **Key** output up with a Server RPC and feed it in here on the server |
| **Root Motion Mix Mode** | **Override All** | How this play's root motion combines with the movement, see [Root Motion](#root-motion) |
| **Turn During Root Motion** | `MOVER_SETTING` | Whether the movement may still turn the body while this play carries it. `MOVER_SETTING`: the Character Movement's **Allow Turn During Root Motion** decides. `LOCKED`: the clip owns the facing. `ALLOWED`: both turns add up <!-- check: RootMotionTurn has no lang entries, so the picker shows the raw constant names MOVER_SETTING / LOCKED / ALLOWED --> |

| Output | Fires | Hands over |
| --- | --- | --- |
| (exec) | At once, after the play started | |
| **Async Task** | | The task itself, with **Instance ID** (this play, what the montage events name it by; -1 when nothing played), **Length** (the montage's length in seconds) and **Key** (the prediction key it was made under) |
| **On Blended In** | The blend in finished: the montage is fully on | |
| **On Blend Out** | It began blending out at its end, not interrupted | |
| **On Completed** | It played to its end and finished blending out | |
| **On Interrupted** | Something cut it short, or it could not play at all | |
| **On Notify Begin** | A **Montage Notify** of this play fired, or a **Montage Notify Window** opened | **Notify Name** |
| **On Notify End** | A **Montage Notify Window** of this play closed | **Notify Name** |

```mermaid
flowchart LR
    P["Play"] --> I["On Blended In"]
    I --> B["On Blend Out"]
    B --> C["On Completed"]
    P -.-> X["On Interrupted"]
```

An interrupted play says **On Interrupted** once and never **On Completed**. **On Notify Begin** and **On Notify End** hear only this play's notifies, not another montage's of the same name.

::: warning It plays nothing, and says On Interrupted at once, when
There is no Animation Blueprint at or below **Object**; **Montage To Play** is empty or names no montage; or the montage has no segments. A **Starting Section** that names no section is only logged: the play starts at Starting Position. Each run of the node starts another play: reached again while the first still plays, with **Should Stop All Montages** on, the first one is interrupted.
:::

### Play Montage And Wait

The ability system's version. It plays the montage as the ability's own, so the ability's montage calls act on it, and an ability that ends stops it. Its outputs are Play Montage's (**On Completed**, **On Blended In**, **On Blend Out**, **On Interrupted**, **On Notify Begin**, **On Notify End**) plus **On Cancelled**, for a montage that could not play or a task cancelled by name. Its own inputs:

| Input | Default | What it does |
| --- | --- | --- |
| **Task Instance Name** | Empty | A name to end or cancel the task by |
| **Rate** | 1 | How fast |
| **Start Section**, **Start Time Seconds** | Empty, 0 | Where to start |
| **Stop When Ability Ends** | On | Stop the montage if the ability ends first, while it is still the ability's |
| **Allow Interrupt After Blend Out** | Off | Still say On Interrupted for an interruption after the blend out began |

**Object**, **Stop All Montages**, **Prediction Key**, **Root Motion Mix Mode** and **Turn During Root Motion** are as on Play Montage. Abilities can also play a single clip on a named slot without making a montage asset (**Play Anim And Wait**). The gameplay chapter covers abilities. <!-- check: link the gameplay chapter's ability task page once it exists -->

### Component Functions

The **Animation Blueprint** component has the montage calls a script uses to steer what plays (node menu → **Montage**). Each has a **Target**: the component, or an object meaning the first Animation Blueprint at or below it; unwired, the script's own object.

A **Montage** pin left empty means every montage, or the one playing. One naming a montage that cannot be found does nothing (and says so in the log once): a renamed montage must not turn a **Montage Stop** into "stop everything".

| Function | Inputs | Returns | Does |
| --- | --- | --- | --- |
| **Montage Play** | **Montage To Play**; **In Play Rate** (1); **Return Value Type** (`montage_length` or `duration`); **In Time To Start Montage At** (0); **Stop All Montages** (on) | Number | Plays the montage, with no callbacks: what a notify's script uses, where a task cannot be held. Returns its length, or with `duration` the length over the rate. 0 when nothing played |
| **Montage Stop** | **In Blend Out Time** (-1: the montage's own); **Montage** | | Blends the montage out, or every playing one when empty. Counts as interrupted |
| **Montage Jump To Section** | **Section Name**; **Montage** | | Jumps to the section's start, or its end when playing backwards |
| **Montage Set Next Section** | **Section Name To Change**; **Next Section**; **Montage** | | Changes which section plays after another, for this play. Empty Next Section unlinks; a name that is no section is refused and the link kept |
| **Montage Is Playing** | **Montage** | Yes / no | Playing and not blending out. Empty: whether any is |
| **Montage Is Active** | **Montage** | Yes / no | On and not blending out, paused or not |
| **Montage Set Play Rate** | **Montage**; **New Play Rate** (1) | | Changes the speed of a montage already playing; empty, of every active one. Below 0 plays backwards |
| **Montage Get Play Rate** | **Montage** | Number | Its speed; 0 when it is not playing (and when it is frozen at 0: Montage Is Playing tells the two apart) |
| **Montage Get Position** | **Montage** | Number | Where it is, in seconds; 0 when it is not playing |
| **Montage Set Position** | **Montage**; **New Position** | | Moves a playing montage to a point, in seconds |
| **Montage Get Current Section** | **Montage** | Text | The section it is in; empty when it is not playing |
| **Is Any Montage Playing** | | Yes / no | Whether any montage is on at all, paused or blending out included |
| **Is Montage Window Open** | **Window** | Yes / no | Whether a **Montage Notify Window** (or an attack window) of that name is open on any montage of the body right now. Closed by the montage on every way out of the window: its end, a jump, a stop |

<!-- check: Return Value Type's picker shows the raw values montage_length / duration (MontagePlayReturnType has no lang entries) -->

::: tip Changes made ahead of the server
On the client that steers the body, **Montage Jump To Section**, **Montage Set Next Section** and **Montage Set Play Rate** act at once and are not pulled back by the server's older state. A rate set by the server reaches the other players on its next update.
:::

## Montage Events

Anything that wants to know what a body's montages are doing, whoever played them, listens with an **Event** node: pick the event in its **Event** row, in a Script or in the Animation Blueprint's [Event Graph](./animation-blueprint/event-graph.md). It hears the montages of its own object's Animation Blueprint, else the first one below it.

<figure style="max-width: 460px">
<img src="/assets/entitystudio/animation/montage-event-node.webp" alt="An Event node set to On Montage Notify Begin: Notify Hit, Which montage By tag ability.attack; outputs Next, Montage, Montage Ref, Instance Id, Name">
<figcaption>An <b>Event</b> set to <b>On Montage Notify Begin</b>, waiting for <code>Hit</code> on any montage tagged <code>ability.attack</code>.</figcaption>
</figure>

| Event | Fires when | Its own outputs |
| --- | --- | --- |
| **On Montage Started** | A montage begins | |
| **On Montage Blended In** | It reaches full weight (with no blend in, the tick after it started) | |
| **On Montage Section Changed** | It enters another section: a link, a jump, or a loop back into the same one | **Section**, **Looped** |
| **On Montage Blending Out** | It begins blending out, at its end or because something stopped it. The place to hand control back | **Interrupted** |
| **On Montage Ended** | It has finished blending out and is gone. Later than Blending Out: use it to clean up | **Interrupted** |
| **On Montage Notify Begin** | A **Montage Notify** fires, or a **Montage Notify Window** opens | **Name** |
| **On Montage Notify End** | A **Montage Notify Window** closes, by playing past its end or by the montage being stopped inside it | **Name** |

Every one also hands over **Montage** (the montage's **Name**), **Montage Ref** (its place in Resources, what a Play Montage pin holds) and **Instance Id** (the play, as Play Montage's **Instance ID**).

| Filter pin | On | Hears |
| --- | --- | --- |
| **Which montage** | Every event | **Any montage**, **This montage** (one asset), **By tag** (every montage carrying the tag or one under it), **By name** (the montage's Name). Empty hears every montage |
| **Notify** | The two notify events | Only notifies of this name. Empty hears every montage notify |

```mermaid
flowchart LR
    S["Started"] --> I["Blended In"]
    I --> C["Section Changed"]
    C --> O["Blending Out"]
    O --> E["Ended"]
```

::: tip Where to react
The Animation Blueprint's Event Graph runs on the players' machines only, to drive the look. To make something happen in the game (damage in a window, the next combo step), listen in a Script on the prefab, which runs on the server too, and check you are on the server before applying it.
:::

## Root Motion

A montage moves the body by its clips' root motion when they have **Enable Root Motion** on: a lunge goes forward exactly as far as the animation does. The clip side (import options, Enable Root Motion, Force Root Lock) is in [Clips and Root Motion](./clips.md#root-motion).

| Rule | |
| --- | --- |
| Which montages have root motion | One with any segment, on any slot, whose clip has **Enable Root Motion** on. With the default mix mode it owns the body's movement while it plays |
| Where the travel comes from | The first slot track only |
| A clip whose root never moves | With Enable Root Motion on, it holds the body where it stands: how a stance is played |
| What moves the body | The body's **Character Movement**: the travel goes through it, so walls and slopes still stop it. With no movement component, the montage moves the object the Animation Blueprint component is on, directly |
| The blueprint's **Root Motion Mode** | **Root Motion from Montages Only** (the default) and **Root Motion from Everything** let a montage move the body; **Ignore Root Motion** and **No Root Motion Extraction** do not |
| One at a time | A new montage with root motion stops the one already moving the body |

**Root Motion Mix Mode** on Play Montage says how the travel meets what the movement would have done:

| Root Motion Mix Mode | The montage's travel |
| --- | --- |
| **Override All** (default) | Replaces everything the movement proposed: speed and turn. While falling, and while the montage blends out, it leaves the vertical speed alone so gravity still pulls |
| **Override Except Vertical Velocity** | Replaces the horizontal speed only: gravity, a jump still rising, a lift still carrying stay |
| **Override Velocity** | Replaces the speed; the turn too, only if the montage turns |
| **Additive Velocity** | Is added to what the movement proposed: a shove while running |

Notify windows on the montage can bend its travel: **Root Motion Scale** multiplies it (a lunge that goes twice as far), **Motion Warping** bends it to end on a target. The combat chapter covers them.

::: info The clips of es_player.glb walk on the spot
Their travel is none: Minecraft's own movement moves a player. A `swing` montage made of `swing_right` therefore moves no one. With Enable Root Motion on, it would hold a body with Character Movement still for the length of the swing; left off, the body keeps walking, so put such a swing on an upper-body slot.
:::

## What to Read Next

- [Notifies](./notifies.md): every notify type and its settings.
- [Blending, Layers and Additives](./blending.md): the upper-body slot under a Layered Blend Per Bone.
- [Clips and Root Motion](./clips.md#root-motion): making a clip whose travel a montage can carry.
