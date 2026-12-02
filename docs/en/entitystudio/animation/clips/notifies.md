# Notifies

A **notify** is a marker on a clip's or a montage's timeline that fires when playback reaches it: a footstep sound when a foot lands, a dust puff, an event for the Event Graph. A **notify state** covers a stretch of time instead, with a begin, a tick every update inside it, and an end: a sword trail for the length of a swing, a "can be hit" window.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-add.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-add.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-add.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-add.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| | Point | Window (notify state) |
| --- | --- | --- |
| On the timeline | A tick with a small square | A coloured bar with two draggable ends |
| Fires | Once, as the playhead crosses it | **Begin** on entering, **Tick** every update inside, **End** on leaving |
| Shortest | | 1/30 s |
| Added from | **Add Notify...** | **Add Notify State...** |

Whether a notify is a point or a window is decided by its type, not by its length: a **Play Sound** cannot be stretched into a window.

A notify placed on a clip fires wherever that clip plays: alone, in the Anim Graph, inside a blend space, inside a montage. A notify placed on a montage fires only when that montage plays. This page covers notifies on clips; the montage editor's notify rows work the same way, and what is special to montages is on [Montage Notifies and Curves](../montages/notifies-and-curves.md).

## Adding One

1. Open an editable clip or montage. A clip imported with a model is read only: **Create Editable Copy** first, see [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies).
2. In the timeline, the **Notifies** group always has at least one track, named `1`.
3. Right-click the track where it should fire → **Add Notify...** (a point) or **Add Notify State...** (a window).
4. Pick from the submenu:

   | Entry | Makes |
   | --- | --- |
   | **New Notify...** / **New Notify State...** | A named **Notify** / **Notify State** called `Notify`. Type its real name into **Name** in the Inspector |
   | A name already used in this clip or montage | Another named notify of that name, so the Event Graph's handler for it catches this one too |
   | A type (**Play Sound**, **Script**…) | A notify of that type. Montage-only types are listed only in the montage editor |

5. The new notify is selected and its settings open in the **Inspector**, on the right.
6. Drag it to move it; drag a window's ends to resize it. **Save**.

The notify lands where you right-clicked, on a frame while **Snap to Frames** is on (hold **Ctrl** as you right-click to place it freely). A new window is 1/30 s long. Each add is one undo step.

Double-clicking empty space on a track is the quick way: it adds a named **Notify** called `Notify` right there.

<figure>
<img src="/assets/entitystudio/animation/notify-menu.webp" alt="Add Notify submenu on a notify track: New Notify, Notify, Script, Play Sound, Play Photon FX">
<figcaption>Right-click a notify track → <b>Add Notify...</b></figcaption>
</figure>

### Working on the Lane

| To | Do |
| --- | --- |
| Select | Click it. **Ctrl**- or **Shift**-click adds or removes one. Drag on empty lane space for a box, across tracks if you like |
| Move | Drag it. Everything selected moves together, on every track |
| Resize a window | Drag its left or right end |
| Place exactly | Type **Time** (and **Duration**) in the Inspector |
| Snap | A drag lands on a frame while **Snap to Frames** is on, and on any key, notify, the playhead, 0 or the end within a few pixels. Hold **Ctrl** to drag freely |
| Delete | **Delete**, or right-click → **Delete Selection** |
| Change its type | Right-click → **Replace with Notify...** / **Replace with Notify State...**. It keeps its place, track, colour and trigger settings; a name carries over when both types have one; the new type's own settings start at their defaults. A point turned into a window gets 1/30 s, a window turned into a point loses its length |
| Copy, paste | **Ctrl+C**, then **Ctrl+V**: pastes at the playhead, into the track you last worked in, spacing kept. Type, settings, length and trigger settings all come along. Works into another clip too |
| Read a point's name | Hold **Ctrl**, or hover it (name and time). A window shows its name inside the bar |
| Undo | **Ctrl+Z** |

On a read-only clip a notify can be selected and read, but not moved, edited or added.

### Bones and the Gizmo

A **Bone** field (Play Sound, the Photon FX notifies, several combat windows) takes a typed name, or a bone dragged from the **Skeleton Tree** (in the montage editor, the **Skeleton** pane). A name the previewed rig does not have turns red, and is kept: the clip may be meant for another rig.

Select one **Play Photon FX** or **Timed Photon FX** notify alone, then pick the move, turn or scale tool on the preview's left edge: a gizmo appears at the notify's spot. Drag it to the hand: the move, turn and scale are written back into **Location Offset**, **Rotation Offset** and **Scale**, in the bone's own frame.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-fx-gizmo.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-fx-gizmo.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-fx-gizmo.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-fx-gizmo.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>A <b>Play Photon FX</b> on <code>hand_r</code> (the hit burst, Scale 0.3), selected, the move tool picked, and its gizmo dragged up and along Z: <b>Location Offset</b> follows, and on Play the burst fires at the new spot.</figcaption>
</figure>

### Previewing

| In the editor | |
| --- | --- |
| Notifies fire | As the preview plays across them, if their **Fire In Editor** is on |
| Their bar | Lights up yellow as it fires |
| Dragging the playhead while paused | Fires nothing |
| Sounds | Play flat and at full volume wherever the camera is, while the notify's **Preview Ignore Attenuation** is on |
| Scripts | Run, with nothing on their **Entity** pin |
| Effects while paused | With **FX Scrub** on (the preview's **View** menu, on by default) moving the playhead replays every effect to the age it would have at that moment. Pin an **Editor Seed** on the notify to get the same particles each time |
| Effects on a loop | With **Clear FX On Loop** on (default) each lap clears what the last lap left in the air |

## Managing Tracks

Notify tracks are rows for keeping notifies apart: sounds on one, effects on another, gameplay windows on a third. A track changes nothing about when a notify fires, except that two notifies at the same moment fire top track first.

| To | Do |
| --- | --- |
| Add a track | **+** on the **Notifies** header: a new track at the bottom, with its name box open |
| Rename | Double-click the track's header, or right-click it → **Rename Notify Track**. **Enter** keeps it, **Esc** puts the old name back |
| Insert one here | Right-click → **Insert Notify Track**: a new track takes this place, this one and those below move down |
| Remove | Right-click → **Remove Notify Track**. A track with notifies says **Remove Notify Track (and its N notifies)**, and deletes them with it. The last track cannot be removed |
| Move a notify to another track | Its **Track** row in the Inspector |

New tracks are named by their number: `1`, `2`, `3`.

::: tip
The **Track** row counts from 1 at the top, as new tracks are named: **Track** 1 is the first track, whatever it has been renamed to.
:::

<figure>
<img src="/assets/entitystudio/animation/notify-track-menu.webp" alt="Right-click on a notify track header: Rename, Insert and Remove Notify Track">
<figcaption>Right-click a track's header.</figcaption>
</figure>

## Types

| Type | Kind | Placed on | Does |
| --- | --- | --- | --- |
| **Notify** | Point | Clip, montage | A name the Event Graph hears |
| **Notify State** | Window | Clip, montage | A named window the Event Graph hears begin, tick and end |
| **Play Sound** | Point | Clip, montage | Plays a sound at the body or at a bone |
| **Play Photon FX** | Point | Clip, montage | Starts a Photon effect at a bone, then leaves it to its own timeline |
| **Timed Photon FX** | Window | Clip, montage | A Photon effect that starts and stops with the window, and can animate the effect's properties |
| **Script** | Point | Clip, montage | Runs a Script asset's **Anim Notify** entry |
| **Script State** | Window | Clip, montage | Runs a Script asset's **Anim Notify State Begin / Tick / End** entries |
| **Montage Notify**, **Montage Notify Window** | Point, window | Montage | Goes back to whoever played the montage. See [Montage-Only Notifies](#montage-only-notifies) |
| **GameplayCue (Burst)**, **GameplayCue (Looping)** | Point, window | Montage | Plays a gameplay cue. See [Montage-Only Notifies](#montage-only-notifies) |
| Combat and gameplay windows | Mostly windows | Clip, montage | See [Combat and Gameplay Windows](#combat-and-gameplay-windows) |

Every notify also has the shared rows in [Trigger Settings](#trigger-settings). Types added by other mods appear in the same menus.

::: info
A notify of a type that is not installed (from a mod that is missing) is kept exactly as saved, drawn red, and never fires.
:::

### Notify and Notify State

The plainest kinds: a name, and nothing else. They do nothing themselves; the Animation Blueprint's Event Graph does something when it hears the name.

| Setting | Default | What it does |
| --- | --- | --- |
| **Name** | `Notify` | What the Event Graph hears it as. **On Animation Notify** (for a **Notify**) and **On Anim Notify State Begin / Tick / End** (for a **Notify State**) run when their `notify` option matches the name exactly, or is empty |

Use them for anything the blueprint decides: set a variable while a window is open, count steps, switch a layer.

::: warning
Names match exactly, upper and lower case included: `FootDown` and `footdown` are two notifies.

They need an Event Graph. On an object posed by an **Animation** component (one clip on a loop) there is none, and a **Notify** reaches nobody. The other types work there.
:::

### Play Sound

Plays a sound the game has registered, once, when the playhead crosses it.

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Sound** | `minecraft:ui.button.click` | The sound, by its id. Type to search every registered sound | `minecraft:block.stone.step` for a footstep |
| **Preview** → **Play** | | Plays the picked sound once, flat, to hear it | |
| **Volume Multiplier** | 1 | 0 to 4 | |
| **Pitch Multiplier** | 1 | 0.5 to 2 | |
| **Category** | `NEUTRAL` | Which of the game's volume sliders it obeys: `NEUTRAL` is Friendly Creatures, `HOSTILE` Hostile Creatures, `PLAYERS` Players, and so on | A monster's roar: `HOSTILE` |
| **Follow** | Off | On, the sound moves with the bone (or the body) while it plays, and stops if the entity is removed. Off, it stays where it fired | A long sound on something moving fast |
| **Bone** | Empty | The bone it plays at. Empty, or a bone the pose lacks: the centre of the entity | `foot_l` / `foot_r` for footsteps |
| **Preview Ignore Attenuation** | On | In the editor's preview, play it flat and at full volume wherever the camera is | Off places it in the preview scene, usually out of earshot |

Sounds play on each player's game, never on the server: every player whose game plays the animation hears it once.

### Play Photon FX

Starts a Photon effect, once, when the playhead crosses it. After that the effect lives out its own timeline: the notify does not stop it.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-fx.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-fx.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-fx.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-fx.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>On a copy of <code>swing_right</code>: a <b>Play Photon FX</b> hit burst at 0.1 s on <code>hand_r</code>, Scale 0.3, then a <b>Timed Photon FX</b> sword slash on <code>hand_r</code> over the swing, Scale 0.5.</figcaption>
</figure>

::: tip The effects in the video
The effects on this page, a hit burst, a sword slash and a trail, are in [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip) (7 MB). Unzip it into the `ldlib2` folder of your game directory, so that its `assets` folder lands on the one there, and they appear in the **Photon FX** search as `ares_wither_queen/hit`, `hovl_sword_slash_2` and `ares_wither_queen/ghost_trail`.
:::

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Photon FX** | Empty | The effect, by its id. Type to search every `.fx` the game can see | |
| **Bone** | Empty | The bone it spawns at. Empty: the body | `foot_l` for a dust puff |
| **Location Offset** | 0, 0, 0 | Where it spawns, in the bone's own frame | Or drag the gizmo, see [Bones and the Gizmo](#bones-and-the-gizmo) |
| **Rotation Offset** | 0, 0, 0 | Degrees, turned on top of the bone's rotation | |
| **Scale** | 1, 1, 1 | Its size | |
| **Attached** | On | On, it follows the bone while it plays. Off, it stays where it spawned | Off for dust left on the ground |
| **Play Rate** | 1 | 0 to 10. 1 normal, 0.5 half speed, 0 frozen. Scales the particles and the effect's own timeline together | Above 1 costs the extra simulated time; 1 costs nothing |
| **Follow Animation Rate** | Off | Multiplies **Play Rate** by the montage's own play rate, so a montage played at half speed carries its effect with it | Only a montage has a rate to read: on a clip in the graph it stays at **Play Rate** |
| **Editor Seed** | 0 | The random seed in the editor's preview. 0 is a fresh one each time, as always in a world | Pin one to see the same particles while scrubbing |

::: warning Looping effects
When the picked effect has an emitter that loops on its own, a red line under **Photon FX** says so: fired from a point, it plays until it is stopped or the body goes. For an effect that should end, use **Timed Photon FX**.
:::

### Timed Photon FX

A window: the effect starts when the window opens and stops when it closes, however it closes (played through, cut short by a transition, the montage stopped).

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Photon FX**, **Bone**, **Location Offset**, **Rotation Offset**, **Scale**, **Play Rate**, **Follow Animation Rate**, **Editor Seed** | | As on **Play Photon FX** | **Follow Animation Rate** follows a rate change mid-play too |
| **Attached** | Constant 1 | How much of the bone's movement the effect takes. **Constant** 1 follows it the whole window, **Constant** 0 spawns and leaves it. A **Curve** says it over the window: left to right is the way through the window, bottom to top the follow. In between, the effect sits part way between where it was let go and where the bone is | A sword trail that holds the blade through the swing, then is let go |
| **Destroy At End** | Off | When the window closes: on removes every particle at once, off stops emitting and lets what is in the air fade | On for an aura that must vanish with the stance |
| **Animated Properties** | Empty | A list of the effect's properties to animate over the window, see below | |

The window does not stretch the effect: it runs at its own pace (**Play Rate**), and the window decides when it starts and stops.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/timed-fx-attached.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/timed-fx-attached.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/timed-fx-attached.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/timed-fx-attached.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>A <b>Timed Photon FX</b> trail on <code>hand_r</code> over a copy of <code>swing_right</code>, the preview slowed to <b>x0.25</b> and the effect's <b>Play Rate</b> set to 0.25 to keep pace with it. With <b>Attached</b> 1 the trail follows the hand; as a <b>Curve</b> that drops from 1 to 0 halfway through the window, the trail is let go and stays in the air while the arm swings on. The trail is <code>ares_wither_queen/ghost_trail</code>, in the download above.</figcaption>
</figure>

#### Animated Properties

Each row animates one property of one object inside the effect, across the window.

| Row | What it does |
| --- | --- |
| **Object** | An object of the effect, as its author named it in the effect editor. The root the whole effect is placed by is not one of them |
| **Property** | Its transform (position, rotation, scale) or one of its named settings |
| **Color** | Only for a colour property: a colour or a gradient, running from the window's start to its end |

A number property gets a row of curves under the notify's track on the timeline (one curve per channel), starting at the effect's own value. Key them as on any curve row, see [Curves](./curves.md).

### Script and Script State

Runs a Script asset: the notify's behaviour is a graph you write once and place on any clip.

| Setting | Default | What it does |
| --- | --- | --- |
| **Script** | Empty | The Script asset it enters when it fires |
| **Name** | Empty | What the script's entries are told it fired as, and what the bar says. Empty: the script's own name |

The script answers with these entries:

| Entry | Runs | Pins |
| --- | --- | --- |
| **Anim Notify** | When a **Script** notify fires | **Name**, **Entity** |
| **Anim Notify State Begin** | When a **Script State** window opens | **Name**, **Entity**, **Total Duration** (seconds of clip time) |
| **Anim Notify State Tick** | Every update inside it | **Name**, **Entity**, **Frame Delta** (clip time this update covered) |
| **Anim Notify State End** | When it closes | **Name**, **Entity**, **Reached End** (false when cut short) |

Each entry has a `notify` option: a name to react to, or empty for every notify that names this script. **Entity** is the animated entity, and empty in the editor's preview.

::: warning
One script runs for every entity playing the clip: keep no per-entity state in its variables.

A script notify fires on every side that plays the animation: on a montage that means the server and each player's game. Put **Switch Has Authority** in front of anything that must happen once, such as damage. Turn off **Trigger On Dedicated Server** for a script that only makes something visible.
:::

## Montage-Only Notifies

**Montage Notify**, **Montage Notify Window**, **GameplayCue (Burst)** and **GameplayCue (Looping)** are offered only in the montage editor's notify menus: they are about a montage being played, which a clip alone is not. Their settings, who hears them, and the **Branching Point** setting every montage notify has are on [Montage Notifies and Curves](../montages/notifies-and-curves.md). The montage events that hear them are on [Montage Events](../montages/events.md).

**Combo Cancel Point** and **Interruptible Window** are montage only as well: a combo move starts the next one at its montage's cancel point, see [Montages for Combos](../../gameplay/combos/montages-for-combos.md), and an ability that would cut the move short waits for an interruptible window, see [Cancels and Buffering](../../gameplay/combos/cancels-and-buffering.md).

## Combat and Gameplay Windows

These drive combat and movement rather than sound or sight. Each has many settings of its own; they are covered in full in the combat chapter, and the three combo ones in [Combos](../../gameplay/combos/index.md). In short:

| Type | Kind | Placed on | In one line |
| --- | --- | --- | --- |
| **Attack Window** | Window | Clip, montage | Sweeps an attack volume through the world while open; what it hits receives the window's effects and events |
| **Tag Window** | Window | Clip, montage | The body holds a gameplay tag while the playhead is inside |
| **Collision Window** | Window | Clip, montage | Turns some of the prefab's volumes on for the window: a raised shield, a grab volume |
| **Input Lock Window** | Window | Clip, montage | The body may not walk, jump or crouch inside it; can end the move when the body moves after it |
| **Turn Window** | Window | Clip, montage | How the body turns inside it: not at all, toward its movement, toward where its controller looks, or toward a warp target |
| **Combo Window** | Window | Montage | A press inside it goes on to the next move of a combo. A combo reads it from the montage's own **Notifies** row, so a clip's notify menu does not offer it (one placed on a clip earlier still loads, and does nothing for combos). See [Montages for Combos](../../gameplay/combos/montages-for-combos.md) |
| **Combo Cancel Point** | Point | Montage | Where a combo move starts the next one, see [Montages for Combos](../../gameplay/combos/montages-for-combos.md) |
| **Interruptible Window** | Window | Montage | When an ability may cut the move short, see [Cancels and Buffering](../../gameplay/combos/cancels-and-buffering.md) |
| **Input Context Window** | Window | Clip, montage | Adds an input context to the player's keys for the window |
| **Motion Warping** | Window | Clip, montage | Bends the animation's travel so it ends on a named warp target |
| **Root Motion Scale** | Window | Clip, montage | Multiplies the animation's travel per axis: a lunge that goes twice as far |
| **Script Root Motion** | Window | Clip, montage | A script's **On Root Motion** entry rewrites each update's travel |

## Trigger Settings

Select a notify and the Inspector shows, top to bottom:

1. The type's own settings, under the type's name (the tables above).
2. **Notify Color**, **Time**, **Duration** (windows only), **Track**.
3. **Trigger Settings**, folded: when it may fire.
4. **Advanced**, folded: **Fire In Editor**.

<figure style="max-width: 400px">
<img src="/assets/entitystudio/animation/notify-inspector.webp" alt="The Inspector of a selected notify: Name, Notify Color, Time, Track, then Trigger Settings and Advanced unfolded">
<figcaption>A plain <b>Notify</b> selected, with <b>Trigger Settings</b> and <b>Advanced</b> opened.</figcaption>
</figure>

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Notify Color** | The type's | The bar's colour on the timeline | Colour-code a busy montage |
| **Time** | Where you placed it | Seconds from the start: of the clip, or of the montage | |
| **Duration** | | Windows only. Seconds, at least 1/30 | |
| **Track** | | Which notify track it sits on, 1 at the top | |
| **Trigger Weight Threshold** | 0.0001 | The animation's share of the final pose below which it does not fire | See [Notifies and Blending](#notifies-and-blending) |
| **Trigger Chance** | 1 | 0 never, 1 always: rolled each time it is crossed. Points only; a window has no such row | 0.3 for a grunt on some swings only |
| **Trigger On Dedicated Server** | On | Off skips it on a dedicated server, where nothing is drawn or heard | Off for a **Script** that only makes something visible. Sounds and effects never run on a server anyway |
| **Trigger On Follower** | Off | In a sync group, also fire from a clip that follows the leader. Off, only the leader's notifies fire | See [Sync Groups](#sync-groups) |
| **Branching Point** | Off | Montage editor only. Fire on its exact frame from inside the montage's step, instead of after the update with everything else, so it can stop or redirect the montage on that same frame | See [Branching Points](#branching-points) |
| **Fire In Editor** | On | Also run while the editor's preview plays | Off keeps a loud sound or a script out of the preview |

Each setting is one undo step. Several notifies selected at once show no settings: select one.

A crossing is checked against the trigger settings in this order, and the first that fails drops it:

1. A sync-group follower's notify is dropped unless **Trigger On Follower** is on.
2. On a dedicated server, one with **Trigger On Dedicated Server** off is dropped.
3. One whose clip counts for less than **Trigger Weight Threshold** is dropped.
4. A point rolls **Trigger Chance**. A window never rolls.

## Receiving Notifies

| Notify | Arrives at | Runs on |
| --- | --- | --- |
| **Notify** | The Event Graph's **On Animation Notify** | Each player's game |
| **Notify State** | The Event Graph's **On Anim Notify State Begin / Tick / End** | Each player's game |
| A state's or transition's notify | The Event Graph's **On Animation Notify**, see [State Notifies](../animation-blueprint/anim-graph/state-machines.md#state-notifies) | Each player's game |
| **Montage Notify**, **Montage Notify Window** | The **Play Montage** node's **On Notify Begin** / **On Notify End**; **On Montage Notify Begin / End** entries. See [Montage Events](../montages/events.md) | Wherever the montage plays |
| **Script**, **Script State** | The Script asset's **Anim Notify** entries | Wherever the animation plays |
| **Play Sound**, the Photon FX notifies, **GameplayCue** | Nothing: they do their job themselves | Each player's game |

### In the Event Graph

| Entry | Runs | Pins out |
| --- | --- | --- |
| **On Animation Notify** | A **Notify** is crossed | **Name** |
| **On Anim Notify State Begin** | The playhead enters a **Notify State** | **Name**, **Total Duration** |
| **On Anim Notify State Tick** | Every update inside it | **Name**, **Frame Delta** |
| **On Anim Notify State End** | It leaves, or the animation stops inside | **Name**, **Reached End** |

Each has a `notify` option. Set it to one name, or leave it empty to run for every notify and branch on **Name**. Place as many as you need. They run on the game thread once the update's animation work is done, never in the middle of working out the pose.

<figure style="max-width: 640px">
<img src="/assets/entitystudio/animation/notify-event-graph.webp" alt="An Event Graph with three entries: On Animation Notify with its notify set to FootDown, and On Anim Notify State Begin and End both set to Swing, beside Event Update">
<figcaption>Three entries, each with the name it waits for typed into its own row. The row shows as <code>notify</code>.</figcaption>
</figure>

### Where Notifies Fire

| The animation is played by | Its notifies fire on |
| --- | --- |
| The Anim Graph (players, blend spaces, state machines) | Each player's game; the graph does not run on the server |
| A montage | The server, and each player's game that plays it |
| The editor's preview | The editor, for notifies with **Fire In Editor** on |

Sounds, effects and the Event Graph exist only on players' games, so those notifies do nothing on the server whatever the settings.

## Notifies and Blending

Every update, ES notes each notify the playhead crossed together with the clip's share of the pose at that moment, filters them, and only then fires them, in this order:

```mermaid
flowchart LR
    A["Points fire"] --> B["Closed windows end"]
    B --> C["New windows begin"]
    C --> D["Open windows tick"]
```

A window that hands over to another on the same frame (one swing into the next) closes before the next one opens.

| When | Then |
| --- | --- |
| The clip loops | Each notify fires once per lap |
| Playback is paused inside a window | The window stays open |
| Playback runs backwards | Points fire as the playhead passes them; a window ends at its start |
| The animation is stopped or cut off inside a window | The window ends at once, with **Reached End** false |
| Two players play the same clip | A window opens once; a point fires once per player |

### Weight

Each clip's notifies carry its share of the final pose: 1 alone, 0.5 halfway through a crossfade. Below the notify's **Trigger Weight Threshold** it does not fire. The default, 0.0001, means "whenever the clip counts at all".

| Situation | What fires |
| --- | --- |
| A state machine crossfades from `walk_forward` to `sprint_forward` | Both clips' notifies, for as long as both count |
| The `locomotion` blend space between `walk_forward` and `trot_forward` | Every sample that counts fires its own notifies, at its own share |
| A window's clip fades below the threshold | The window ends there, with **Reached End** false |

::: tip Footsteps fire twice
In a blend, both walk and trot play their footsteps. Raise **Trigger Weight Threshold** on the footstep notifies to 0.5: only the clip that counts most at that moment plays its step. Or put the clips in a sync group, below.
:::

### Sync Groups

In a sync group, by default **only the leader's notifies fire**: with walk and trot in one group you hear one set of footsteps, and **Trigger On Follower** makes a notify fire from followers too. Who counts as the leader for this, a blend space leading included: [Notifies in a Group](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#notifies-in-a-group).

### Montages

A clip's notifies also fire when the clip plays as a segment of a montage, at the montage's weight rather than a blend's, and sync groups do not apply there. How a montage's notifies fire while it blends in and out, and what happens on a slot the Anim Graph does not use, is on [Montage Notifies and Curves](../montages/notifies-and-curves.md).

### Branching Points

A notify on a clip is always queued: noted during the update and fired after it, with everything else. Only a notify on a montage's own notify tracks can be a **branching point**, fired at its exact frame from inside the montage's step so its handler can jump to a section or stop the montage on that frame. See [Montage Notifies and Curves](../montages/notifies-and-curves.md).

## Example: Footsteps on `walk_forward`

`walk_forward` puts its right foot down at frame 6 and its left at frame 18.

1. Right-click `walk_forward` in the `es_player` cache → **Create Editable Copy**, and open the copy.
2. Right-click the notify track `1` at frame 6 → **Add Notify...** → **Play Sound**. In the **Inspector**: **Sound** `minecraft:block.stone.step`, **Bone** `foot_r`.
3. Open **Trigger Settings** and set **Trigger Weight Threshold** to 0.5: a step plays only while this clip makes up at least half of the pose, so a blend with the trot does not play two sets of steps.
4. Copy it (**Ctrl+C**), move the playhead to frame 18, **Ctrl+V**: the copy keeps every setting. Change its **Bone** to `foot_l`. (Or add the second one the same way as the first, and set its threshold too.)
5. **Save**. Play the preview: each step sounds as its foot lands. Use the copy wherever the walk plays, such as in place of `walk_forward` in the `locomotion` blend space.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-footsteps.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-footsteps.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-footsteps.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-footsteps.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>A <b>Play Sound</b> at frame 6 on <code>foot_r</code>, its threshold set to 0.5, copied to frame 18 and moved to <code>foot_l</code>. Played, each point lights as its foot lands (the video has no sound).</figcaption>
</figure>

## Next

- [Montage Notifies and Curves](../montages/notifies-and-curves.md): the montage-only types, branching points, notifies while a montage blends.
- [Curves and Morph Targets](./curves.md): values over time rather than moments.
- [Sync Markers](./sync-markers.md): landmarks that fire nothing.
