# Montages for Combos

A combo graph says which move follows which; each move's montage says when. This page covers what a montage needs to be a good combo move, every setting of the **Combo Window** and the **Combo Cancel Point**, where the damage goes, and how the other windows (**Input Lock Window**, **Turn Window**, **Interruptible Window**, attack windows) behave inside a combo.

<figure><img src="/assets/entitystudio/gameplay/combo-montage-track.webp" alt="The swing montage in its editor: Basic Settings on the left with Name swing, Group DefaultGroup, Blend In Time 0.05 and Blend Out Time 0.1; on the timeline's Notifies row, track 1 holds the pink Montage Notify Hit at 0.15 s and the purple Combo Cancel Point at 0.2 s, track 2 the purple Combo Window next from 0.05 s to the end, and track 3 the green Interruptible Window ability.dodge from 0.2 s to the end"><figcaption><code>swing</code> as this section leaves it: <code>Hit</code> and the cancel point on the first track, <code>next</code> on the second, the dodge's <b>Interruptible Window</b> on the third; <b>Blend In</b> 0.05 and <b>Blend Out</b> 0.1 on the left.</figcaption></figure>

## What Each Move's Montage Needs

| The montage needs | For | Without it |
| --- | --- | --- |
| A slot track on a slot the body's Animation Blueprint plays | Being seen | The move plays and its notifies fire, but nothing shows. See [When a Montage Does Not Show](../../animation/montages/slots-and-groups.md#when-a-montage-does-not-show) |
| A [**Combo Window**](#combo-window) for every window its ways on name | When a press counts | A way that names a window the montage lacks is never taken: its **Window** row says so in red, `Not on the montage - never taken` |
| A [**Combo Cancel Point**](#combo-cancel-point) | Where the next move starts | The next move waits until this one has played out |
| A **Montage Notify** where the blow lands | Damage, through **Event On Combo Move Notify** | Nothing tells the ability when to hit. An attack window is the other way |
| Short **Blend In** and **Blend Out** for a short clip | A fast swing that shows whole | A 0.3 s swing with the default 0.25 s blends barely shows |
| The same **Group** as the other moves' montages | Each move cutting the one before | The previous move's montage plays on beside the new one |

Optional, as the move needs them: an **Interruptible Window** for dodges and blocks, an **Input Lock Window**, a **Turn Window**, an attack window. See [Other Windows Inside a Combo](#other-windows-inside-a-combo).

## How a Move Plays Its Montage

| | |
| --- | --- |
| From where | Always from its start (0 s), whole. A move cannot start at a section |
| Speed | The move's **Play Rate**, times `/es ability globalscale` when that is set. Every time on the montage (windows, the cancel point, notifies) is montage time: at **Play Rate** 0.8 a cancel point at 0.2 s comes 0.25 s after the move starts |
| What it stops | As **Play Montage And Wait** with **Stop All Montages** on: every montage of its group, the previous move's included, blends out over the new one's **Blend In**. See [Groups](../../animation/montages/slots-and-groups.md#groups) |
| Root motion | As the move's **Root Motion Mix Mode** and **Turn During Root Motion** say, which are **Play Montage And Wait**'s pins of the same name. See [Root Motion](../../animation/montages/root-motion.md) |
| Cut by another montage | A montage that stops this one (a dodge's montage in the same group, say) ends the combo at once, as the cut begins, not when the pose has faded |
| Played out | Its end reached with nothing queued: the combo, and the ability, end |
| Two moves, one montage | Fine: `Light1` and `Light3` both play `swing`. Two moves that should go on at different points name different cancel points, see [Several Cancel Points](#several-cancel-points) |

### Sections Inside a Move

A move is a whole montage; the graph never looks at its sections. While the move plays, the montage follows its own section links as it always does.

| The montage | In a combo |
| --- | --- |
| One section, or a plain chain | Plays through; the move ends at the end of the chain |
| A section that leads nowhere before the end | The play ends there, and so does the move. A press waiting for a cancel point the play never reached goes on as the play ends |
| A section that loops | The move never plays out. It ends only by a way with **Immediate** on, or by something cutting it: see [Finishers, Holds and Charges](./finishers-and-charges.md) for a charge that loops until the key is let go |
| Three swings as three sections of one montage | Not three moves. Split them into three montages, one per move. A string of sections driven by a script is the animation chapter's [Example: A Three-Hit Combo](../../animation/montages/sections.md#example-a-three-hit-combo); a combo graph adds windows per move, cooldowns, other keys and prediction |

## Combo Window

A named span of the montage. A way on whose **Window** names it is taken only by a press made while the playhead is inside it.

**Adding one:** on the montage's **Notifies** row, right-click the track → **Add Notify State...** → **Combo Window**, then set its **Window Name** in the **Inspector**. Drag its ends to fit. It is drawn in purple, labelled with its name.

| Setting | Default | What it does |
| --- | --- | --- |
| **Window Name** | Empty | What a way on names this window by. Typing on the bar names it too. A window with no name is offered to no way |
| **Tag** | None | A tag the body holds while the playhead is inside the window, for anything that asks. Nothing for the combo itself |
| **Count** | 1 | How many times the tag is held, 1 to 64 |
| **Time**, **Duration** | Where you placed it, 1/30 s | Where the window opens, and for how long, in montage seconds |

| Rule | |
| --- | --- |
| On the montage's own row only | The combo reads windows from the montage's own **Notifies** row. A clip's notify menu does not offer a **Combo Window**; one already inside a clip does nothing for a combo |
| One name, several windows | A montage may open the same name twice; a press inside any of them counts |
| Different names, different ways | `light` over the follow-through for the next light move, `heavy` later for a heavy one: each way names its own |
| The way's list | A way's **Window** list shows **Whole Move** and every named window on the montage of the move the way leaves |
| A window the montage lacks | A way keeps a name after the window is renamed or deleted, and its **Window** row shows `Not on the montage - never taken` in red. It is never taken, and the move's own key never reaches **After Its Windows** (the window counts as never closing) |
| A press before the window | Is lost, not saved for when it opens. Open the window early |
| After every window has closed | Once the windows of a move's ways for a key have all closed and the cancel point has passed, a press of that key does what the move's **After Its Windows** says. See [How the Next Move Is Chosen](./choosing-the-next-move.md) |

In the montage editor's preview a window lights up while the playhead is inside it.

## Combo Cancel Point

A marker where the next move starts. It does nothing as the playhead crosses it; the combo reads where it is.

**Adding one:** right-click the **Notifies** track → **Add Notify...** → **Combo Cancel Point**. Montage only: it is not offered on a clip. Drawn as a small purple point; hold **Ctrl**, or hover it, to read its name.

| Setting | Default | What it does |
| --- | --- | --- |
| **Name** | Empty | What a move picks this marker by in its **Cancel Point** row, for a montage with several. Typing on the marker names it too. Leave it empty when no move needs to tell it apart |
| **Time** | Where you placed it | Montage seconds |

| A press for the next move, taken | The next move starts |
| --- | --- |
| Before the cancel point | At the cancel point, on its exact frame (inside the montage's step, not a tick later) |
| At or after it | At once |
| On a way with **Immediate** on | At once, wherever the playhead is |
| No cancel point on the montage | At the montage's end: the move plays out first |

Place it after the blow: the next move cuts this one at the cancel point, and a notify after the cut never fires. Place it before the end, or the string has a pause in it: the time between the cancel point and the end is what the next move saves.

### What Happens at the Cancel Point

When a move is waiting, in this order:

| # | | Page |
| --- | --- | --- |
| 1 | The playing move lets go of its **Committed Tags** | [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md) |
| 2 | An ability that was waiting for a window that opens here starts first: a dodge buffered during the blow | [Cancels and Buffering](./cancels-and-buffering.md) |
| 3 | The waiting move starts, unless step 2 ended the combo | |

A move's **Committed Tags** are held from its start to its cancel point (to its end, when the montage marks none). A cancel point at 0 holds none.

### Several Cancel Points

| On the montage | A move with **Cancel Point** |
| --- | --- |
| One marker, no name | **Earliest** (the default) takes it |
| Several markers | **Earliest** takes the first; a name takes the earliest marker of that name |
| A name the montage does not have | The move plays out. The move's row says so in red: `Not on the montage - plays out` |

Use it when two moves share a montage but should go on at different points: a quick `swing` that goes on early in a light string, and the same `swing` going on late as an opener.

The move's **Cancel Point** row shows where its marker is: `0.20 s (on the montage)`, or `Plays out (the montage marks none)`. See [The Combo Graph Editor](./combo-editor.md).

## Damage: Montage Notify

Put a **Montage Notify** (Add Notify... → **Montage Notify**) where the blow lands, with a **Name** such as `Hit`. The ability's graph hears it on **Event On Combo Move Notify**:

| Pin | Holds |
| --- | --- |
| **Move** | The name of the move playing: `Light2` |
| **Notify Name** | The notify's **Name**: `Hit` |

| Rule | |
| --- | --- |
| Which notifies | Every **Montage Notify** of the move playing, and a **Montage Notify Window** as it opens |
| Where | On each side that runs the combo: the player's game and the server. Damage to a body without an Ability System lands from the server's run, as in [Your First Ability](../first-ability.md#_6-make-the-ability) |
| After the cancel point | A notify the next move cut off never fires. Keep the blow before the cancel point |
| Several on one montage | **Branch** on **Notify Name** |
| Different damage per move | **Branch** on **Move** |

Hitting along the blade's path rather than one line from the eyes is an attack window's job, and it works the same inside a combo move as in any montage (covered in the combat chapter). <!-- check: link the combat chapter's attack window page once it exists -->

## Blends

| Setting | For a 0.3 s swing in a combo | Why |
| --- | --- | --- |
| **Blend In** **Time** | 0.05 | The previous move fades out over this. Long, and the two swings smear |
| **Blend Out** **Time** | 0.1 | The last move of a string fades back to the idle over this. With the default **Blend Out Trigger Time** it starts 0.1 s before the end |

**Blend In** + **Blend Out** at or under the montage's length, much less for fast moves. See [Short Montages](../../animation/montages/blending.md#short-montages).

## Other Windows Inside a Combo

Each of these works on a combo move as on any montage. What changes is what "the move" and "the ability" are: the move is this montage, and the ability is the whole string.

| Window | Settings (defaults) | Inside a combo |
| --- | --- | --- |
| **Interruptible Window** | **Interruptible By** (empty: its bar reads `Nobody`). Montage only, drawn in green | Says when other abilities may cut the move. Once the montage has one, an ability whose **Cancel Abilities With Tag** names the combo ability's asset tags is refused outside the windows that list it, or waits if it buffers. A montage with none is cut whenever something cancels it. Not asked: an ability that cancels nothing (its own montage still cuts the move if it plays one in the same group), and the built-in crowd control. See [Cancels and Buffering](./cancels-and-buffering.md) |
| **Input Lock Window** | **Locked** (**Move**, **Velocity**, **Jump**, **Crouch**), **Move Ends It After** (off), **Steered By** (**Anyone**) | Holds the body still during the blow. **Move Ends It After** ends the ability playing the montage: here, the whole string. See below, and every row in [Windows in a Montage](../../movement/input/input-in-scripts.md#windows-in-a-montage) |
| **Turn Window** | **Turn** (**Locked**), **Rate** (360), **Warp Target**, **Steered By** (**Anyone**) | **Locked** keeps the facing through the blow; **Control Rotation** at the start of a move lets the mouse aim each swing. Under the montage's root motion an open Turn Window still turns the body; outside one, the move's own **Turn During Root Motion** decides. See [Turning](../../movement/character-movement/turning.md) |
| Attack windows | (combat chapter) | Hit what the blade passes through, per move. The same in a combo as anywhere |
| **Tag Window** | **Tag**, **Count** | A tag over a span, which a way's **Required Tags** or another ability can ask for |

### Input Lock and the Next Move

| The **Input Lock Window** | In a combo |
| --- | --- |
| Ends at the cancel point, a move waiting | The next move starts at the cancel point and the window is cut, not reached: **Move Ends It After** does not end the string |
| Ends with nothing waiting, **Move Ends It After** on | The first movement key after it ends the ability: walking out of the recovery ends the string. The next click starts it again at the **Entry** |
| Locks **Move** | The body cannot walk during the blow. Lock only **Jump** and **Crouch** on a move whose next swing is aimed by the movement keys, or where the player may step between blows |

## A Combo Move, Laid Out

`swing` as the pages of this section leave it:

| Time | On the **Notifies** row | Added in |
| --- | --- | --- |
| 0.05 – 0.3 s | **Combo Window** `next` | [Your First Combo](./first-combo.md#_2-mark-the-windows) |
| 0.15 s | **Montage Notify** `Hit` | [Your First Ability](../first-ability.md#_5-mark-the-blow-on-swing) |
| 0.2 s | **Combo Cancel Point** | [Your First Combo](./first-combo.md#_2-mark-the-windows) |
| 0.2 – 0.3 s | **Combo Window** `late`, if you built the held heavy | [Variant: Heavy on a Held Click](./finishers-and-charges.md#variant-heavy-on-a-held-click) |
| 0.2 – 0.3 s | **Interruptible Window**, **Interruptible By** `ability.dodge` | [Example: A Dodge-Cancel](./cancels-and-buffering.md#example-a-dodge-cancel) |

**Blend In** 0.05, **Blend Out** 0.1, **Group** `DefaultGroup`.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A way is never taken | Its **Window** names a window the montage does not have: renamed, deleted (the row says so in red), or put inside a clip instead of on the montage's own row |
| The next move waits for the end | No **Combo Cancel Point**, or the move's **Cancel Point** names a marker the montage lacks (red in the move's row) |
| A press early in the swing does nothing | It came before the window opened. Presses are not kept for a window that has not opened yet |
| The blow never lands on a move that is cut short | The **Montage Notify** is after the cancel point |
| Two swings show at once | The moves' montages are in different groups, so the new one does not stop the old one |
| The string ends when the player walks between blows | An **Input Lock Window** with **Move Ends It After**, ending before a click came in |
| A dodge never gets out of a swing | The montage has an **Interruptible Window**, and none lists the dodge's asset tag |
| A dodge cuts a swing at any moment | The dodge's **Cancel Abilities With Tag** does not name the combo ability's asset tags, so no window is asked and its montage simply cuts the swing; or the montage has no **Interruptible Window** at all |
| A charge never lets go | The move's montage loops, and the way out of it has no **Immediate** |
