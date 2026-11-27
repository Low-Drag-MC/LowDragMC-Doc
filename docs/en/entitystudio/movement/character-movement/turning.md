# Turning

Which way a body faces, and how fast it gets there. The two are decided apart: what steers the body says where to face (Player Input, a script, a montage's Turn Window), and the movement says how fast to turn (Walking's **Turn Generator**, or **Turn Rate**). This page covers both, three ready-made feels for `my_character`, and what else turns a body.

```mermaid
flowchart LR
    A["Player Input rows"] --> F["Facing asked for"]
    B["Script Orientation Intent"] --> F
    C["Turn Window"] --> F
    F --> V["Remain Vertical"]
    V --> G["Turn Generator or Turn Rate"]
    G --> T["New facing"]
```

| Question | Answered by | Where it is worked out |
| --- | --- | --- |
| Where to face | **Player Input**'s rows; a script's **Orientation Intent**; an open **Turn Window** | Where the request is made: the steering player's game, or the server for a body the server steers. The answer travels in the request, so the server and every replay turn the body the same way |
| How fast | An open **Turn Window**'s **Rate**; Walking's **Turn Generator**; otherwise **Turn Rate** | In the movement, on every copy that works the movement out |

First person has its own row for the first question, see [First and Third Person](../camera/first-and-third-person.md).

## Where the Body Faces

### Player Input's Rows

The **Player Input** component asks for a facing every tick, after the script's entries have run.

| Row | Default | What it does |
| --- | --- | --- |
| **Orient To Movement (Third Person)** | On | On: the body faces the way it travels. Off: while it moves, it faces where the camera looks, so the angle between facing and travel becomes a full strafe axis for a 2D blend space |
| **Orient To Movement (First Person)** | Off | The same choice while the player looks through first person. See [First and Third Person](../camera/first-and-third-person.md) |
| **Finish Turns** | On | Letting go of the keys mid-turn, the body finishes turning toward the last direction instead of stopping where it was. On something that turns and carries it (a boat, a turntable), that last direction turns with it |

What the body is asked to face, tick by tick:

| | Keys pushing a direction | Nothing pushed |
| --- | --- | --- |
| **Orient To Movement** on | The direction it is pushed | **Finish Turns** on: the last direction pushed. Off: nothing, it holds its facing |
| **Orient To Movement** off | Where the camera looks, its pitch included | The same as above: the last direction (the camera's, as the keys came up), or nothing |
| A body with no camera (a mob, a body nothing looks through) | The direction it is pushed, whatever the row says | As above |

Standing still with **Orient To Movement** off, turning the camera does not turn the body: nothing asks it to. To have the camera drag a standing body round, pick **Leashed To Look** below.

::: tip Change it on the player's game
The perspective and these rows are read where the request is made. A script that turns **Orient To Movement** off while aiming has to run on the steering player's game (an **Input Action** entry does); the same change made only in a **Server RPC** changes nothing a player sees.
:::

<!-- check: the script node that sets the row is named Set Orient To Movement (ScriptProperty name orientToMovement, category es_input) -->

### From a Script

**Set Movement Input**'s **Orientation Intent** field asks for a facing as a world direction, and wins over Player Input's rows for that tick: an AI watching something, a lock-on. A zero direction means "deliberately do not turn": the way an attack holds its facing. See [Input in Scripts](../input/input-in-scripts.md).

### While a Turn Window Is Open

A **Turn Window** on a montage (see [Combat and Gameplay Windows](../../animation/clips/notifies.md#combat-and-gameplay-windows)) takes over both questions for its span, after Player Input and the script have spoken.

| Row | Default | What it does |
| --- | --- | --- |
| **Turn** | **Locked** | **Locked**: the body keeps its facing; only an animation that turns itself turns it. **Movement**: toward the way it is asked to move. **Control Rotation**: toward where its controller looks, so the mouse steers the body with no key held. **Warp Target**: toward the warp target named below. **Default**: the body's own rules, for a span inside another window |
| **Rate** | 360 | Degrees a second, in place of the mode's **Turn Rate** and **Turn Generator**. −1 turns at once. Unused by **Locked** and **Default** |
| **Warp Target** | Empty | The warp target **Warp Target** faces, by name. None on the body: it holds its facing |
| **Steered By** | **Anyone** | Which bodies it holds: **Anyone**, **Player** (a body a player steers), **Not Player** (a mob, a boss) |

Windows nest: the last one opened is in force. When a window closes, the body's own rules are back. Under a montage's root motion the window's turn goes on, except **Locked**, which leaves the facing to the clip. The gameplay chapter covers the other combat windows.

### What Else Turns the Body

| What | Effect | More |
| --- | --- | --- |
| A montage carrying the body by root motion | The clip owns the facing: the movement's own turn is dropped unless **Allow Turn During Root Motion** (Character Movement Settings) or the play's **Turn During Root Motion** says otherwise | [Montage Root Motion](../../animation/montages/root-motion.md#turning) |
| A platform that turns | Turns the body with it, unless **Ignore Base Rotation** | [Platforms, Gravity and Up](./platforms-and-gravity.md) |
| A layered move or move graph mixed with an override | Its turn replaces the mode's for as long as it runs | [The Turn Under Each Mix Mode](../moves/move-graphs.md#the-turn-under-each-mix-mode) |
| Gliding | Turns toward where the controller looks, yaw and pitch, at **Turn Rate**, whatever Player Input asks. An open **Turn Window** still decides instead | [Movement Modes](./modes.md) |
| Nothing at all | The body keeps its facing: nothing turns a body unless something asks | |

## How Fast It Turns

The first that applies decides:

| | Rate |
| --- | --- |
| 1. A **Turn Window** is open | Its **Rate** |
| 2. The body is walking and Walking has a **Turn Generator** | The generator |
| 3. Otherwise (every other mode, or **Turn Generator** left at **Turn Rate**) | **Turn Rate**, in **Character Movement Settings** |

**Turn Rate** is 500 degrees per second by default (−1 to 3600): a 180° turn in a little over a third of a second. A negative rate snaps to the facing at once. It is one budget for all three axes together. The row's place among the other settings is on [Settings](./settings.md).

To slow turning for a while (a heavy swing, a stun), queue a **Scaled Turn Modifier** on the server: it multiplies **Turn Rate**, but does not reach a negative rate or a **Turn Generator**. See [Scaled Turn Modifier](../moves/modifiers.md#scaled-turn-modifier).

### Turn Generator

In **Character Movement**'s **Walking** group. Only Walking has one: every other mode turns at **Turn Rate**. Pick a kind, and its rows appear under it.

<figure>
<img src="/assets/entitystudio/movement/turn-generator-rows.webp" alt="The Walking group with Turn Generator set to Leashed To Look, Leash 50 and Heading Rate 500 under it">
<figcaption>The <b>Walking</b> group, <b>Turn Generator</b> set to <b>Leashed To Look</b>: its <b>Leash</b> and <b>Heading Rate</b> rows appear under it.</figcaption>
</figure>

| Kind | Rows (default) | How it turns |
| --- | --- | --- |
| **Turn Rate** | None | As with no generator: the settings' **Turn Rate** |
| **Linear** | **Heading Rate** 500, **Pitch Rate** −1, **Roll Rate** −1 | A fixed rate per axis, degrees per second; negative snaps. Pitch and roll snap by default: they are usually driven by something that has already decided the whole pose |
| **Exact Damped** | **Half Life** 0.15 | Covers half of whatever turn is left every **Half Life** seconds: quick at first, easing in, the same however the tick is sliced. 0 or less does not turn at all |
| **Leashed To Look** | **Leash** 50 (0 to 180), **Heading Rate** 500 | Turns at **Heading Rate**, then never lets the body lag more than **Leash** degrees behind where the camera looks: spin the camera slowly and the body stays put; spin it past the leash and the body is dragged along, standing or not. 50 is Minecraft's own; 0 pins the body to the camera; 180 is **Linear**. Pitch and roll snap. The leash holds only while something looks through the body |
| **Graph** | **Turn Graph**, and a row per variable the graph declares | A move graph answers how fast to turn toward **Target Yaw**, **Target Pitch** and **Target Roll**; only the turning part of its answer is read. A graph that cannot be found turns the body not at all. See [A Turn Graph](../moves/move-graphs.md#a-turn-graph) |

The generator is asked every tick it walks, whether or not anything asks for a facing: that is how **Leashed To Look** drags a body that stands still.

::: warning In the air, the generator is gone
A body pinned to the camera with **Leashed To Look** at 0 turns at **Turn Rate** the moment it jumps, swims, climbs or flies: only Walking has a **Turn Generator**.
:::

## Remain Vertical

A row of **Character Movement Settings**, on by default.

| **Remain Vertical** | The body |
| --- | --- |
| On | Turns only about its up. A facing asked for with a pitch in it is levelled first, and a body that was tipped is turned back upright |
| Off | Turns its nose to wherever it is asked to face: a flier following the camera. Needs a facing with a pitch in it: **Orient To Movement** off, or a script's **Orientation Intent** |

Gliding tilts the body toward the look either way, see [Movement Modes](./modes.md).

## Three Feels

On `my_character`'s root object: **Player Input** for the first column, **Character Movement** → **Walking** → **Turn Generator** for the second.

| Feel | Player Input | Turn Generator | The body | Animation |
| --- | --- | --- | --- | --- |
| Minecraft's leash | **Orient To Movement (Third Person)** on | **Leashed To Look**, **Leash** 50 | Turns toward where it walks, but never more than 50° from where you look. Standing, it stays put until the camera turns past 50°, then is dragged along | The 8-way blend space: walking backward, the body stays within 50° of the camera, so it travels at an angle to its facing |
| Third-person action | **Orient To Movement (Third Person)** on | **Turn Rate**, with **Turn Rate** 720 in **Character Movement Settings** | Always faces where it runs, turning fast. The camera turns freely round a standing body | The `locomotion` blend space, forward only |
| Strafing shooter | **Orient To Movement (Third Person)** off | **Leashed To Look**, **Leash** 0 | Always faces where the camera looks, standing or moving. **A** steps sideways | The 8-way blend space, see [8-Way Locomotion](../../animation/blend-spaces/index.md#_8-way-locomotion) |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/turning-styles.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/turning-styles.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/turning-styles.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/turning-styles.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The three feels with the camera held still: <b>Orient To Movement</b> on and <b>Turn Rate</b> 720, the body turns to face each way it walks; off with <b>Leash</b> 0, it keeps facing ahead and steps sideways and back; <b>Leash</b> 50, the camera turned 140° drags the body round to 90°.</figcaption>
</figure>

<!-- check: how close Minecraft's leash comes to a vanilla player's body was not compared in game; the three feels above were seen as described -->

## Watching It

| Where | Line | Means |
| --- | --- | --- |
| Debugger, **Mover** → **Motion** | `facing … pitch … roll …` | Where the body faces now |
| Debugger, **Mover** → **Motion** | `turning … pitch … roll … °/s` | How fast it turns, yaw first as on the `facing` line; only while it turns |
| Debugger, **Mover** → **Input** | `face …` | The facing the request asked for |
| Debugger, **Mover** → **Input** | `es:turn_override` | A Turn Window is open: its rate |
| Debugger, **Player Input** | `faces where it moves` / `faces where it looks` · `finishes turns` | Player Input's rows for this perspective |

See [Debugging](./debugging.md).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The body never turns | **Turn Rate** 0, or a **Scaled Turn Modifier** at 0; **Exact Damped** with **Half Life** 0; a **Graph** whose graph cannot be found; a script asking a zero **Orientation Intent**; a **Locked** Turn Window; a root-motion montage owning the facing |
| The body snaps round at once | A negative **Turn Rate** or **Heading Rate** |
| Turning the camera turns a standing body | **Leashed To Look**: the leash working. Raise **Leash**, or pick another kind |
| A strafing body swings round when it jumps | Only Walking has a **Turn Generator**: in the air, **Turn Rate** applies |
| Walking sideways plays the forward walk | **Orient To Movement** is on, so the body faces its travel. Turn it off and use an 8-way blend space |
| Turning **Orient To Movement** off from a script does nothing | It ran on the server only. Change it in an **Input Action** entry |
| The body does not pitch with the camera | **Remain Vertical** is on |
| In first person the body does not face where it walks | **Orient To Movement (First Person)** is off by default |
