# Sections

A **section** is a named stretch of a montage, with a link saying which section plays after it. Sections turn one montage into a small program: a chain of attacks, a loop held until a button is let go, a choice between two endings made while it plays. This page covers making sections, linking them, steering them at runtime, and two worked examples.

```mermaid
flowchart LR
    A["Hit1"] --> B["Hit2"]
    B --> C["Hit3"]
    D["Hold"] --> D
    D --> E["Release"]
```

## What a Section Is

| | |
| --- | --- |
| Where it starts | At its own **Time** |
| Where it ends | At the next section's **Time**, or at the montage's end |
| The first one | Always sits at 0. A play starts there unless it names another section or a position |
| **Next Section** | Where playback goes when this section ends: another section (anywhere on the timeline, earlier ones too), itself, or **None** |
| Segments | Sections and segments are independent: a section may start in the middle of a clip, and one section may cover several clips |

Every montage has at least one section; a new one has **Default** at 0, leading nowhere.

## Making Sections

<figure>
<img src="/assets/entitystudio/animation/montage-section-details.webp" alt="The montage editor with three sections on the Sections row, Section2 selected: its Name, Time 0.1 and the Next Section list open with None, Default, Section2 and Section3">
<figcaption>Two sections added to <code>swing</code> with a double-click each. <code>Section2</code> selected: its <b>Next Section</b> list.</figcaption>
</figure>

| On the **Sections** row | Does |
| --- | --- |
| Right-click empty space → **New Montage Section at…** | Adds one at that time. Right-clicking the row's header adds one at the playhead |
| Double-click empty space | Adds one there |
| Drag a marker | Moves it. The first one stays at 0. It snaps to frames, segment edges, other markers and curve keys |
| Select, then **Delete** (or right-click → **Delete Selection**) | Removes it, and unlinks every section that led to it. The last section cannot be removed |
| **Ctrl+C**, **Ctrl+V** | Copies markers and pastes them at the playhead, spacing kept. A pasted marker whose name is taken keeps a new `Section<n>` name instead |
| Hover a marker | Its label and its time |

| When you add one | |
| --- | --- |
| Its name | `Section<n>`, where n is the number of sections it makes: the first one added to a new montage is `Section2`. Rename it in the Inspector |
| Its time | Where you clicked, kept between 0 and the montage's end |
| Its link | None. But the section just before it in time, if that one led nowhere, now leads to it: adding sections left to right builds a chain |

Each marker's label says where it leads:

| Label | Means |
| --- | --- |
| `Hit1 > Hit2` | Leads on to `Hit2` |
| `Hold (loop)` | Leads back into itself |
| `Hit3` (the name alone) | Leads nowhere: the montage ends here |

## Section Settings

Click a marker; the Inspector shows:

| Row | What it does |
| --- | --- |
| **Name** | Unique in the montage. Renaming one relinks every section that named it. An empty or taken name is refused |
| **Time** | Where it starts, in seconds. The first section's is fixed at 0 (its tooltip says so) |
| **Next Section** | **None**, or any section, itself included. Itself loops; **None** ends the montage there |

Section names are what scripts use (**Starting Section**, **Montage Jump To Section**…): keep them short and fixed, like `Hit1`, `Hold`, `Release`.

## Linking Them All at Once

Two buttons in **Basic Settings** relink every section in one go (one undo step each):

| Row | Button | Does | For |
| --- | --- | --- | --- |
| **Link Sections In Order** | **Create Default** | Each section leads to the next one in time; the last leads nowhere | A plain chain, after sections were moved or added out of order |
| **Unlink All Sections** | **Clear** | No section leads anywhere: each plays to its end and the montage blends out | A montage of separate moves, picked by **Starting Section**, or chained only from a script |

## Chains, Loops and Branches

| Next Section | When the section ends |
| --- | --- |
| Another section | Playback jumps to that section's start, even one earlier on the timeline |
| Itself | It plays again, for as long as nothing changes the link |
| **None** | The montage ends: it blends out (see [How a Montage Ends](./blending.md#how-a-montage-ends)), even if more sections follow on the timeline |

| Shape | Set up as | Steered by |
| --- | --- | --- |
| A chain: `Hit1` → `Hit2` → `Hit3` | Each leads to the next | Nothing: it plays through |
| A combo that continues only on a press | All unlinked | **Montage Set Next Section** when the press comes in time |
| A loop: `Hold` | `Hold` leads to itself | **Montage Jump To Section** `Release` to leave it |
| A branch: `Swing` then `Recover` or `Finisher` | `Swing` leads to `Recover` | **Montage Set Next Section** `Swing` → `Finisher` when earned |
| A bank of moves: `Left`, `Right`, `Overhead` | All unlinked | **Starting Section** picks which one plays |

Played backwards (a negative play rate), a montage follows its links backwards: at the start of a section it goes to the section that leads to it, and it ends at the start of a section nothing leads to.

## Where a Play Starts

| Play Montage input | Effect |
| --- | --- |
| **Starting Section** names a section | The play starts at that section's start. It wins over **Starting Position** |
| **Starting Section** names no section | Logged once, and ignored: the play starts at **Starting Position** |
| **Starting Position** | Seconds from the montage's start, kept between 0 and its length |

Starting at a section is not the same as starting at 0 and jumping: a root-motion montage started at a section carries the body by that section's travel from the first frame. See [Root Motion](./root-motion.md).

## Changing Links While It Plays

| Call | Where | Does |
| --- | --- | --- |
| **Montage Set Next Section** | Animation Blueprint component, see [Component Functions](./playing.md#component-functions) | Changes where one section leads, for this play only. Empty **Next Section** unlinks; a name that is no section of the montage is refused and the old link kept |
| **Montage Jump To Section** | Animation Blueprint component | Goes to a section at once: its start, or its end when playing backwards |
| **Montage Set Next Section Name** | An ability, on the montage it is playing | As Set Next Section, but a next name the montage has not got unlinks |
| **Montage Jump To Section** | An ability, on the montage it is playing | As the component's, and also asked of the server from a client |
| **Montage Get Current Section** | Animation Blueprint component | The section the playhead is in; empty when nothing plays |

The asset is never changed: links set this way belong to this play, and the next play starts with the links saved in the montage.

| Relink or jump? | |
| --- | --- |
| **Montage Set Next Section** | The current section plays to its end, then the new link is followed. The handover is where the author lined the poses up: committed, smooth |
| **Montage Jump To Section** | The current section is cut where it is. Responsive, but the pose jumps unless the blend hides it |

::: warning Set the link before the blend out starts
A section that leads nowhere starts the montage's automatic blend out **Blend Out** time before its end (or **Blend Out Trigger Time** before it). From that moment no call steers the montage any more, see [A montage blending out is not playing](./playing.md#component-functions). With `swing_right` (0.3 s) and a 0.25 s Blend Out, a link must come in the first 0.05 s.

For a combo, either link the sections in the asset and unlink them when the press does not come, or set **Blend Out Trigger Time** to 0 so the blend out starts at the very end of the section (the last frame is held while it fades).
:::

## What Happens at a Section Boundary

In this order, within the update that reaches the boundary:

1. The [branching points](./notifies-and-curves.md#branching-points) up to the boundary fire, inside the step (a window ending exactly on the boundary closes first). Other notifies are only noted; they fire after the update. See [Notifies on Section Boundaries](./notifies-and-curves.md#notifies-on-section-boundaries).
2. The link is read now, after those branching points, so a link set by one of them counts on this very boundary.
3. The playhead goes to the next section. **On Montage Section Changed** (**Looped** when it went back into the same section) is heard after the update, with the other montage events. See [Montage Events](./events.md#order-and-timing).
4. A montage carrying the body starts that section's travel. See [Root Motion](./root-motion.md#sections-jumps-and-rate-changes).

A notify at the start of a section that a link jumps back to fires each time round, so a loop plays its sounds every lap.

## Example: Hold and Release

A bow shot whose aim is held until the key is let go, with `es_player` clips.

```mermaid
flowchart LR
    H["Hold: bow_aim_right"] --> H
    H -.-> R["Release: bow_shoot_right"]
```

1. Make a montage `bow_shot`. Drop `bow_aim_right`, then `bow_shoot_right`, on **DefaultSlot**.
2. Rename the **Default** section `Hold`.
3. Double-click the **Sections** row where the second segment starts (the marker snaps to the segment edge). Rename the new section `Release`.
4. Adding `Release` linked `Hold` to it. Select `Hold` and set its **Next Section** to `Hold`: the label reads `Hold (loop)`. `Release` leads to **None**.
5. In the script: on the key's press, **Play Montage** `bow_shot`. On its release, one of:

| On release | Result |
| --- | --- |
| **Montage Jump To Section** `Release` | The shot fires at once, wherever the aim loop was |
| **Montage Set Next Section** `Hold` → `Release` | The current lap of the aim finishes, then the shot |

In the preview the montage loops `Hold` for ever; scrub into `Release` to see the shot.

## Example: A Three-Hit Combo

The `combo` montage: three swings, each played only if the attack key is pressed again in time.

| Section | Time | Clip under it | Next Section |
| --- | --- | --- | --- |
| `Hit1` | 0 | `swing_right` | **None** |
| `Hit2` | 0.3 | `swing_left` | **None** |
| `Hit3` | 0.6 | `swing_right` | **None** |

1. Make `combo`. Drop `swing_right`, `swing_left`, `swing_right` on **DefaultSlot**: 0.9 s in all.
2. Rename **Default** to `Hit1`; double-click the **Sections** row at 0.3 and at 0.6, rename them `Hit2` and `Hit3`.
3. **Unlink All Sections** → **Clear**: each hit now ends the montage unless told otherwise.
4. **Blend In** **Time** 0.05, **Blend Out** **Time** 0.1, **Blend Out Trigger Time** 0: the blend out starts at the end of a hit, so a press counts until its last frame.
5. On the **Notifies** row, add a **Montage Notify Window** named `Window1` from 0.1 to 0.3, and one named `Window2` from 0.4 to 0.6: the moments a press continues the chain. See [Montage-Only Notifies](./notifies-and-curves.md#montage-only-notifies).
6. In the prefab's script, on the attack key:

```mermaid
flowchart LR
    K["Attack key"] --> P{"Montage Is Playing combo"}
    P --> N["no: Play Montage combo"]
    P --> W1{"Window1 open"}
    W1 --> L1["Set Next: Hit1 to Hit2"]
    P --> W2{"Window2 open"}
    W2 --> L2["Set Next: Hit2 to Hit3"]
```

| Node | Settings |
| --- | --- |
| **Montage Is Playing** | **Montage** `combo`. False: **Play Montage** `combo` |
| **Is Montage Window Open** | **Window** `Window1`. True: **Montage Set Next Section**, **Section Name To Change** `Hit1`, **Next Section** `Hit2`, **Montage** `combo` |
| **Is Montage Window Open** | **Window** `Window2`. True: **Montage Set Next Section** `Hit2` → `Hit3` |

A press outside the windows does nothing; no press, and the hit plays out and the montage blends out. For a snappier chain that cuts each recovery short, use **Montage Jump To Section** `Hit2` / `Hit3` inside the windows instead.

::: info In multiplayer
A key is heard on the player's own game. To have the server and the other players see the chain, the server has to play and relink the montage too. See [Multiplayer](./multiplayer.md#steering-ahead-of-the-server).
:::

A combo is sections plus links or jumps. For more than a short chain, a **Combo Graph** plays one montage per move, with windows, cancel points and a press that waits: see [Combos](../../gameplay/combos/index.md), and for buffering and cancels [Cancels and Buffering](../../gameplay/combos/cancels-and-buffering.md).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-combo-sections.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-combo-sections.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-combo-sections.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-combo-sections.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The <code>combo</code> montage in its editor: added left to right, its sections play through; after <b>Unlink All Sections</b> → <b>Clear</b>, <code>Hit2</code> plays alone (Loop on). <code>Window1</code> and <code>Window2</code> sit on the <b>Notifies</b> row and light up while the playhead is inside them.</figcaption>
</figure>

## Sections in the Preview

| The preview | |
| --- | --- |
| Follows links | As the game does: a loop loops, a section leading nowhere ends the play |
| **Loop** on | A play that ended starts again from the start of the section it ended in. With all sections unlinked, put the playhead in `Hit2` and press **Space** to watch `Hit2` alone, over and over |
| Scrubbing | Moves freely across sections, links or not |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The montage plays all its sections though nothing linked them | Adding sections left to right linked them. **Clear** them |
| A section never plays | Nothing leads to it. Start there (**Starting Section**), link to it, or jump to it |
| A combo press in the last part of a hit is ignored | The automatic blend out had already started. See the warning above |
| **Montage Set Next Section** does nothing | A name is misspelled (they are case sensitive), or the montage is blending out |
| A loop never ends | Nothing jumps or relinks out of it, and **Auto Blend Out** cannot act on a section that leads somewhere. Stop it with **Montage Stop**, or jump out |
