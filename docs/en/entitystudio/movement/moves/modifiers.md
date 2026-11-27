# Modifiers

A **movement modifier** changes the numbers a body moves by for a while, without moving it: half speed while aiming, a cap in deep mud, slower turning under a heavy weapon, a body held on a plane. This page covers **Queue Movement Modifier**, the four kinds, how two of them combine, and how they end.

| | |
| --- | --- |
| Changes | The tick's settings (walk speed, acceleration, turn rate…), worked out afresh every tick from the authored ones and every running modifier. Nothing is written back, so nothing needs undoing when it ends |
| Lasts | Its **Duration**: seconds, 0 for one tick, below zero until cancelled |
| Lives in | The body's movement state: predicted, checked, replayed, sent to every player |
| At once | Up to 16 on one body |
| Queued by | **Queue Movement Modifier**, on the server. The ability system's movement-speed attribute uses one of its own, see the abilities chapter <!-- check: link the GAS chapter's attributes page once it exists --> |

## Queue Movement Modifier

Add Node → **Movement** → **Queue Movement Modifier**. Pick the kind in its **Movement Modifier** setting; the kind's settings become pins.

| Pin | Default | What it does |
| --- | --- | --- |
| **Movement Modifier** | None | The kind, see [The Kinds](#the-kinds). A kind another mod adds is listed too |
| (the kind's pins) | The kind's defaults | Below |
| **Gameplay Tags** | Empty | Tags the body holds while it runs: what **Cancel Features With Tag** matches and **Has Gameplay Tag** finds, in a script or an Animation Blueprint. Also what tells two of a kind apart, see below |
| **Duration** | −1 | Seconds. Below zero lasts until cancelled; 0 applies for exactly one tick |
| **Return Value** | | The modifier's handle, a number to cancel it by. 0 when it was refused: no kind picked, run on a client, 16 already on the body, or one of the same kind and tags already there |

It becomes active on the body's next tick.

::: warning The server's call
**Queue Movement Modifier** runs on the server only; on a client it does nothing (the log says so once). The server decides who is slowed, and a slow a player's game applied alone would be taken back by the next correction. From a key press, send the press up with **Call Server RPC**, as in the example below.
:::

### Two of a Kind

| Already running | A new one | Result |
| --- | --- | --- |
| None of that kind | Any | Starts |
| Same kind, **same tags** | Queued | Refused: not stacked, and the running one is not restarted. The node returns 0, no handle |
| Same kind, different tags | Queued | Both run. Two **Scaled Speed** multiply (two halves make a quarter); two **Speed Cap** give the lower |
| Another kind | Queued | Both run |

The scaling kinds apply first, in the order they started; caps apply last, so a cap holds over a haste whichever started first.

## Ending One

| Node | Runs on | Pins | What it does |
| --- | --- | --- | --- |
| **Cancel Modifier From Handle** | The server only | **Modifier Handle** | Ends the modifier with that handle. Returns false when it had already ended, which is no mistake. On a client it does nothing, and the log says so once |
| **Is Modifier Active Or Queued** | Anywhere | **Modifier Handle** | True while it runs or waits to start: how a script holding a handle learns the slow wore off |
| **Cancel Features With Tag** | The side that calls it | **Tag To Cancel**, **Require Exact Match** | Ends every modifier and layered move carrying the tag (or a tag under it). A queued one never starts |

A handle means something only on the machine that queued the modifier: keep it in the server's script that made it. To end a slow from anywhere else (a cleanse, an ability, another script), tag it and cancel it by tag. On a body a player steers, cancel on the server.

## The Kinds

### Scaled Speed Modifier

| Pin | Default | What it does |
| --- | --- | --- |
| **Speed Scale** | 1 | Multiplies the top speeds: walking, swimming (up and down too), flying (up and down too), and across a ladder (not up it). 0.5 is half speed |
| **Acceleration Scale** | 1 | Multiplies how fast the body gets up to speed, and how fast it brakes |
| **Jump Scale** | 1 | Multiplies the speed a jump leaves the ground with. The height goes roughly with its square, so 0.5 jumps less than half as high |

Falling numbers (air control, terminal velocity) and a ladder's climb are not changed: a slowed body still falls normally and can still climb. A mode another mod adds keeps its own speeds.

### Speed Cap Modifier

| Pin | Default | What it does |
| --- | --- | --- |
| **Max Speed** | 4.317 | The top speed the body is held to, blocks per second: its walk, swim and fly speeds and how fast it climbs a ladder. 4.317 is a normal walk |

| | |
| --- | --- |
| Only lowers | A cap above the body's own top speed does nothing |
| On the base speed | A sprint's **Sprint Multiplier**, the block underfoot and effects such as Speed still scale it: a sprinting body goes faster than the cap |
| Not acceleration | The body reaches the lower speed at its usual pace, which reads as terrain rather than a debuff |
| Scale or cap | A scale is relative (half a sprinter is still faster than a walker); a cap is absolute (the mud does not care how fast you were). Use a cap for rules about the world, a scale for effects on the body |

### Scaled Turn Modifier

| Pin | Default | What it does |
| --- | --- | --- |
| **Turn Rate Scale** | 1 | Multiplies the body's **Turn Rate**. 0.5 turns half as fast, 0 stops it turning |

It does not reach a body whose **Turn Rate** is below zero (snapping has no half), nor a mode with a **Turn Generator**, which replaces the rate. To hold the facing, ask for none: **Set Movement Input**'s **Orientation Intent** with a zero direction. See [Turning](../character-movement/turning.md).

### Plane Constraint Modifier

| Pin | Default | What it does |
| --- | --- | --- |
| **Plane Normal** | 0, 0, 1 | Which way is "off the plane". Any length. Zero names no plane and does nothing |
| **Plane Offset** | 0 | Where the plane sits along its normal. With normal (0, 0, 1), simply the world Z the body is held at |

The body moves only within the plane while it runs: a side-scrolling section, a tightrope. It turns on the **Planar Constraint** settings of **Character Movement** for its duration, see [Settings](../character-movement/settings.md).

## Example: Slow While Aiming

Holding the right mouse button slows `my_character` to 40 % and gives it the tag `my.aiming`, which its Animation Blueprint can read to play an aiming pose. The key asks the server, which queues the slow: it arrives a round trip after the press, not on the press itself.

1. Define the tag `my.aiming` in a Tags asset (Resources → **Tags**; see the abilities chapter). <!-- check: link the GAS chapter's tags page once it exists -->
2. A new Input Action `my_aim` (**Digital (Bool)**, no triggers), bound in your context `my_keys` to the raw key `key.mouse.right`. Suppress the vanilla right-click there if the hand should not use items while aiming, see [Input Contexts](../input/input-contexts.md).
3. In `my_controls`, an **Input Action** entry for `my_aim`:
   - **Started** → **Call Server RPC** `aim_start`.
   - **Completed** → **Call Server RPC** `aim_end`.
4. A **Server RPC** entry `aim_start` → **Queue Movement Modifier**: **Scaled Speed Modifier**, **Speed Scale** 0.4, **Gameplay Tags** `my.aiming`, **Duration** −1.
5. A **Server RPC** entry `aim_end` → **Cancel Features With Tag**: **Tag To Cancel** `my.aiming`.

Hold the right button and walk: the body slows from 4.32 to 1.73 blocks a second; release, and it walks at 4.32 again. The debugger's **Mover** section (and **F3 + E**'s card) lists `es:scaled_speed` under **Modifiers** while it runs, with its tag `[my.aiming]`, and `my.aiming` under **Tags**.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/aim-slow.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/aim-slow.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/aim-slow.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/aim-slow.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>With <b>F3 + E</b> on: walking at <code>speed 4.32</code>; the right button held, the card lists <code>es:scaled_speed #1 … until cancelled [my.aiming]</code> under <b>Modifiers</b> and the speed drops to 1.73; let go, the line goes and the walk is back to 4.32. The client line counts one correction as the slow starts and one as it ends.</figcaption>
</figure>

| When | What the player sees (singleplayer) |
| --- | --- |
| The press | The slow on the next tick: the server queues it for the tick it is running, which the player's game has already moved past at full speed |
| The slow starts | One correction, 0.39 blocks back: the ticks the player ran at full speed, run again slowed |
| The release | One more, 0.39 blocks, the other way round |

With lag the two corrections grow with it: each is the difference in speed over the time the player's game runs ahead of the server.

Tagged and cancelled by tag, the slow cannot be left behind: pressing again while it runs asks for a second one, which is refused (same kind, same tags), and the release ends the one running.

## Watching Modifiers

The [debugger](../character-movement/debugging.md)'s **Mover** section lists them under **Modifiers**: the kind, `#` and its handle, the time run over the duration, `[queued]` before it starts, and its tags.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| Nothing happens on the key | Queued in an **Input Action** entry, on the player's game. Queue it in a **Server RPC** entry |
| A second slow does nothing, its handle is 0 | Same kind and same tags as one already running: refused. Give it other tags to stack it |
| **Cancel Modifier From Handle** does nothing | The handle came from another machine, or is 0 (the modifier was refused); or it ran on a client. Cancel by tag |
| The slow never ends | **Duration** −1 (the default) and nothing cancels it |
| A sprinting body goes faster than the **Speed Cap** | Expected: the cap is on the base speed, and the sprint multiplies it |
| **Scaled Turn Modifier** does nothing | The body turns by a **Turn Generator**, or its **Turn Rate** is negative |
| A slow made as a layered move stutters | A layered move proposes a velocity and fights the mode. A slow is a modifier |
