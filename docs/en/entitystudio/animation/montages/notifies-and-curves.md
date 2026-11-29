# Notifies and Curves

A montage has notify tracks and curves of its own, on top of the ones inside its clips, and it can carry notify types a clip cannot: ones that call back whoever played the montage, and **branching points** that act on the exact frame. This page covers what is special to montages; how to add and edit notifies and curves, and every common notify type, is on the clip pages: [Notifies](../clips/notifies.md) and [Curves and Morph Targets](../clips/curves.md).

## The Notifies Row

The montage editor's **Notifies** row works as a clip's does: **+** on its header adds a track, right-click a track for **Add Notify...** and **Add Notify State...**, drag to move, **Delete** to remove. See [Adding One](../clips/notifies.md#adding-one) and [Managing Tracks](../clips/notifies.md#managing-tracks).

| On a montage | |
| --- | --- |
| Times | Seconds from the montage's start, not a clip's |
| The add menus | Also list the montage-only types below |
| **Bone** fields | Take a bone dragged from the **Skeleton** tab |
| Snapping | To frames, segment edges, section markers and the montage's curve keys |
| **Trigger Settings** | Also have **Branching Point**, see [Branching Points](#branching-points) |
| Past the end | A notify past the montage's end is pulled back to it when segments get shorter; a window is moved back whole |

## Which Notifies Fire

| Notifies that fire as a montage plays | |
| --- | --- |
| On the montage's own **Notifies** row | Yes, at the montage's time |
| Inside the clips of its segments | Yes, when the play passes them, if that slot's **Slot** node was in use on the last frame |
| On a slot the Anim Graph does not use | The notifies inside that slot's clips do not fire on that game (on players' games; the server runs no graph and fires them for every slot track). The montage's own row still does |
| A clip in a sync group | Does not apply: a montage's notifies always count as the leader's, **Trigger On Follower** or not |

So a footstep keyed on `walk_forward` sounds when `walk_forward` plays inside a montage, too; a damage window that must fire whatever slot setup a blueprint has belongs on the montage's own row.

## Montage-Only Notifies

Offered only in the montage editor's notify menus: they are about a montage being played, which a clip alone is not.

| Type | Kind | Setting | What it does |
| --- | --- | --- | --- |
| **Montage Notify** | Point | **Name** | Fires **On Notify Begin** on the **Play Montage** node that started this play, and every **On Montage Notify Begin** entry |
| **Montage Notify Window** | Window | **Name** | The same with an end: **On Notify Begin** as it opens, **On Notify End** as it closes |
| **GameplayCue (Burst)** | Point | **Gameplay Cue** | Plays the cue on the body, at that instant |
| **GameplayCue (Looping)** | Window | **Gameplay Cue** | Puts the cue on as the window opens and takes it off as it closes, however it closes |
| **Combo Cancel Point** | Point | **Name** | Where a combo move starts the next one, see [Montages for Combos](../../gameplay/combos/montages-for-combos.md) |
| **Interruptible Window** | Window | **Interruptible By** | When an ability may cut the move short, see [Cancels and Buffering](../../gameplay/combos/cancels-and-buffering.md) |

### Montage Notify and Montage Notify Window

| | |
| --- | --- |
| **Name** | Empty when added. What **On Notify Begin** / **On Notify End** report as **Notify Name**, what the montage events' **Notify** filter matches, and what the bar shows. Give it one: an empty name is never counted as an open window |
| Heard by | The **Play Montage** (or **Play Montage And Wait**) that started this play, and only that one: two swings in flight each hear their own. Also every **On Montage Notify Begin / End** event entry of the body, see [Montage Events](./events.md) |
| When | Always a [branching point](#branching-points): on their exact frame, inside the montage's step. They have no **Branching Point** row |
| **Is Montage Window Open** | True while a **Montage Notify Window** of that name is open on any montage of the body. Two plays with a window of the same name open count separately: the first to close does not close the other. A **Montage Notify** (a point) never counts as open |
| Closing | On every way out: the playhead leaving it (**Reached End** true), a jump out of it, the montage being interrupted or ending inside it (closed at once) |
| An **Attack Window** | Is heard by the same entries, by its **Name**, as if it were a Montage Notify Window, and counts for **Is Montage Window Open** |

A Montage Notify on a montage nobody started with Play Montage (a **Montage Play** function, a replicated play) still reaches the **On Montage Notify Begin** entries; there is simply no node to call back.

### GameplayCue (Burst) and GameplayCue (Looping)

| | |
| --- | --- |
| **Gameplay Cue** | The cue's tag. The bar reads `<tag> (Burst)` for the point |
| Played on | The body the montage animates, with the body as its instigator. When the montage is the one an ability is playing, the cue gets that ability's level |
| Where | On each game that plays the montage, on that game alone: nothing is sent over the network for it. On the server, where nothing is drawn, the cue plays nothing |

Gameplay cues, and the assets that say what a cue tag looks and sounds like, are on [Gameplay Cues](../../gameplay/cues.md#from-a-montage).

### Combo Cancel Point and Interruptible Window

Both are used by combo moves and abilities rather than by the montage itself:

| Notify | In short | More |
| --- | --- | --- |
| **Combo Cancel Point** | Where a combo move playing this montage starts the next one. **Name** picks it for a move when the montage has several; a move naming none goes on at the earliest | [Montages for Combos](../../gameplay/combos/montages-for-combos.md) |
| **Interruptible Window** | **Interruptible By** lists ability tags (`ability.dodge` lets every ability under it). Once a montage has one, an ability that would cancel it is refused outside the windows that list it; a montage with none can be cut short whenever something cancels it | [Cancels and Buffering](../../gameplay/combos/cancels-and-buffering.md) |

The other combat windows (**Attack Window**, **Tag Window**, **Input Lock Window**, **Turn Window**, **Combo Window**, **Motion Warping**, **Root Motion Scale**…) can be put on a montage too; see [Combat and Gameplay Windows](../clips/notifies.md#combat-and-gameplay-windows). How the **Combo Window**, **Input Lock Window** and **Turn Window** time a combo is on [Montages for Combos](../../gameplay/combos/montages-for-combos.md).

## Branching Points

A normal (queued) notify is noted during the update and fired after it, with everything else. A **branching point** fires at its exact position from inside the montage's step: whatever its handler does (jump to a section, change the next section, stop the montage) is what the rest of that step sees.

| | Queued (default) | Branching point |
| --- | --- | --- |
| Fires | After the update | At its exact frame, inside the montage's step |
| Can change where the montage goes this frame | No | Yes |
| Where | Clips and montages | A montage's own notify tracks only |
| Which | Any notify with **Branching Point** off | **Montage Notify**, **Montage Notify Window** always; any other notify on the montage's row with **Branching Point** on |
| For | Anything that only reacts: a sound, an effect, a variable | Section jumps, combo windows, stopping the montage on time |

**Branching Point** is in the notify's **Trigger Settings**, in the montage editor only: "Fire on its exact frame from inside the montage's step instead of queued to the end of the update - so it can stop or redirect the montage on that same frame."

::: warning
A branching point is not filtered by **Trigger Weight Threshold**, **Trigger Chance**, **Trigger On Dedicated Server** or **Trigger On Follower**: it fires whenever the montage's playhead reaches it. **Fire In Editor** still applies.
:::
<!-- check: branching points skip all four Trigger Settings filters (MontageInstance sends them straight to NotifyDispatcher.point/begin, never through NotifyQueue.add), yet the Inspector still shows the rows for them. Confirm this is intended before publishing the warning. -->

| Why it matters | |
| --- | --- |
| A combo window that closes where its section ends | As a branching point, its end fires before the montage reads the section's link, so a handler that relinks in it counts on that boundary |
| A stop on a precise frame | **Montage Stop** from a branching point acts before the montage moves past it |
| A long frame | A queued notify fires after the whole step; a step of 0.1 s that crossed a window's start and the section end both, fires them together, too late to redirect anything |

## Notifies on Section Boundaries

| A notify at | Fires |
| --- | --- |
| 0 | On the play's first step |
| The montage's very end | As the montage reaches its end |
| A section boundary | As the end of the section before it. A window ending on a boundary closes before the montage reads the link |
| The start of a section a link jumps back to (a loop) | Every lap |
| The position a play starts at, a jump lands on, or **Montage Set Position** puts the playhead at | On the next step. The notifies between the old and the new position do not fire |

## Notifies While Blending

| The montage is | Its notifies |
| --- | --- |
| Blending in | Fire from its first frame. The weight they are checked against is the larger of before and after the step |
| At full weight | Fire |
| Blending out at its end (not interrupted) | Keep firing as the playhead goes on; open windows stay open until it leaves them or the montage ends |
| Interrupted (stopped, pushed out by another montage, its ability ended) | None fire from the moment of the cut, even while the pose fades. **Montage Notify Window**s and other branching windows close at once, with **Reached End** false; queued windows (a **Notify State**, a **Timed Photon FX**) close on the next update |
| Frozen by its component (**Speed** 0) | Windows stay open and keep ticking; nothing new fires |
| At play rate 0 (**Montage Set Play Rate** 0), or paused from Java | **Montage Notify Window**s and other branching windows stay open. Other windows (a **Notify State**, a **Timed Photon FX**) close on the next update and open again when the montage moves on <!-- check: MontageInstance.advance keeps queued windows alive only on a zero-length step (deltaSeconds == 0); at rate 0 or paused nothing is collected, so NotifyDispatcher ends them. Confirm, this reads like a bug (a hit-stop at rate 0 restarts a sword trail) --> |
| Played backwards | Points fire as the playhead passes them; a window opens at its end and closes at its start |
| Corrected by the server on another player's game | Moved forward: the notifies in between fire, a **Montage Notify** point excepted. Moved back: none fire again |

A notify's **Trigger Weight Threshold** is checked against the montage's blend weight: a footstep at 0.5 stops firing once the montage is less than half in. See [Weight](../clips/notifies.md#weight).

<figure>
<img src="/assets/entitystudio/animation/montage-notify-rows.webp" alt="The combo montage in the editor: sections Hit1, Hit2, Hit3 over swing_right, swing_left, swing_right; on the Notifies row the Montage Notify Windows Window1 and Window2 and a GameplayCue (Burst) point at 0.75 s, selected, its Gameplay Cue in the Inspector; the WeaponTrail curve open on the Curves row">
<figcaption>The <code>combo</code> montage: <code>Window1</code> and <code>Window2</code> on its <b>Notifies</b> row, a <b>GameplayCue (Burst)</b> at the third strike (selected), and a <code>WeaponTrail</code> curve on its <b>Curves</b> row.</figcaption>
</figure>

## Where Montage Notifies Fire

A montage is advanced on the server as well as on each player's game, so its notifies fire on both.

| Notify | Server | Each player's game that plays it |
| --- | --- | --- |
| **Montage Notify**, **Montage Notify Window** | Yes: scripts listening there hear them | Yes |
| **Script**, **Script State** | Yes (on a dedicated server, only with **Trigger On Dedicated Server** on, the default) | Yes |
| **Play Sound**, **Play Photon FX**, **Timed Photon FX** | Do nothing | Yes |
| **Notify**, **Notify State** (heard by the Event Graph) | Reach nobody: the server runs no Event Graph | Yes |
| **GameplayCue** | Plays nothing | Yes, on that game alone |
| Combat windows | Decided there | As each window says |

Put **Switch Has Authority** in front of anything that must happen once (damage, spawning), or it happens on every side. A hit test against a bone on the server (a sword's attack window) needs **Server Pose Evaluation** → **While a Montage Plays** on the component: by default the server has no pose, see [The Component](../animation-blueprint/component.md#performance-and-server). A body that nothing draws (a player's own body in first person) still advances its montages and fires their notifies, on the game tick instead of the frame.

## Curves on a Montage

A montage has curves of its own, on the **Curves** row of the montage editor's timeline: **+** adds an empty curve, double-click in its graph to key it. They are edited exactly as on a clip and read by the same readers. See [Adding a Curve to a Clip](../clips/curves.md#adding-a-curve-to-a-clip) and [Reading a Curve](../clips/curves.md#reading-a-curve).

| | |
| --- | --- |
| Time | The montage's own: a curve can cross from one segment to the next, and carries on through a gap between segments |
| Weight | Added in by the montage's weight, as the montage's pose is. With several montages on a slot weighing more than 1 together, each is divided by the total |
| A montage curve and a segment clip's curve of the same name | The montage's replaces the clip's: the clip's is skipped |
| A montage curve and a curve of the graph underneath | Added together, by their weights, as any two curves are. See [How Curves Blend](../clips/curves.md#how-curves-blend) |
| Blend profiles | Do not apply: a curve has no bones, it follows the montage's own weight |
| On the server | Not read: curves exist where the graph runs, on players' games |

| Use a montage curve for | Because |
| --- | --- |
| A value that spans the whole move: `WeaponTrail` from the first swing's start to the last swing's end | It runs on the montage's time, across segments |
| Overriding one clip's curve in this montage only: `FootIK` at 0 while `swing_right` plays | Same name replaces the clip's |
| A morph target over the move | A curve with a morph target's name drives it, see [Morph Targets](../clips/curves.md#morph-targets) |

## Next

- [Montage Events](./events.md): the entries that hear montage notifies.
- [Sections](./sections.md): what branching points are usually for.
