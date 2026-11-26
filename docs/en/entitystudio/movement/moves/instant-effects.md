# Instant Effects

An **instant effect** writes a body's movement state once, on its next tick, and is gone: a teleport, a change of mode, an impulse, new gravity, a sprint started. This page covers the three nodes that queue one, when each side runs it, the seven kinds, and the nodes for modes, gravity and up.

| | |
| --- | --- |
| Lasts | One tick |
| Lives in | The tick's request on the player's game (so a replay applies it again), or a queue on the server |
| At once | Up to 8 waiting for the next tick, and up to 32 scheduled for later ticks |
| Kinds | Seven built in, picked on the node; another mod can add more |

## The Three Nodes

All are under Add Node → **Movement**. Each has one setting, **Instant Movement Effect**: pick the kind, and its settings become the node's pins.

<figure>
<img src="/assets/entitystudio/movement/instant-effect-node.webp" alt="A Schedule Instant Movement Effect As Authority node with Teleport Effect picked in its Instant Movement Effect row: Target Location, Use Actor Rotation and Target Yaw as pins, Next and Return Value on the right">
<figcaption><b>Schedule Instant Movement Effect As Authority</b> with <b>Teleport Effect</b> picked: the kind's settings became pins (<b>Target Location</b>, <b>Use Actor Rotation</b>, <b>Target Yaw</b>), <b>Return Value</b> on the right.</figcaption>
</figure>

| Node | Runs | On | Use it for |
| --- | --- | --- | --- |
| **Queue Instant Movement Effect** | On the body's next tick | The side that calls it | A script that runs the same way on both sides |
| **Schedule Instant Movement Effect** | A few ticks later: **Event Scheduling Min Delay** on **Character Movement** (0.3 s by default, rounded up to whole ticks) | The side that calls it | Two sides whose own scripts schedule the same effect, so they run it on the same tick |
| **Schedule Instant Movement Effect As Authority** | **Event Scheduling Min Delay** later, on the server and on the player's game steering the body, on the same tick | The server only | Anything the server decides for a body a player steers: a launch pad, a knockback, a teleport. No correction |

| Returns false when | |
| --- | --- |
| No kind is picked, or one this side does not know | Also logged once |
| The copy does not work out its own movement | Another player's view of a body: it is drawn from the server's ticks |
| The run answers a hit the other side decides | A client's copy of a hit would apply the effect twice; hits are the server's |
| The queue is full | 8 for the next tick, 32 scheduled |
| **As Authority**, called anywhere but the server | Also logged once: `… ran in a script on a client and did nothing there` |

### Which One, for a Player's Body

```mermaid
flowchart LR
    S["Server decides"] --> A["Schedule As Authority"]
    A --> W["Wait about 0.3 s"]
    W --> B["Server and player run it on the same tick"]
```

| Called | **Queue** / **Schedule** | **Schedule … As Authority** |
| --- | --- | --- |
| On the server only | The server applies it; the player's game is corrected into it a round trip later (a snap) | Both apply it on the same tick, about 0.3 s from now. No snap |
| On the player's game only | The player's guess: the server never applied it, so the next correction takes it back | Does nothing; the log says so once |
| By a script that runs on both sides, on the same tick | **Queue** on both: applied on both, no correction. **Schedule** on both: applied on both on the same later tick | |
| On another player's view of the body | Does nothing | Does nothing |

The delay is the price of no correction. Hide it with an animation that leads into the effect (a crouch before a launch), or raise **Event Scheduling Min Delay** above the round trip of your players. An effect that arrives late anyway is fitted in by a replay, still without a correction.

::: warning A client and the server both scheduling the server's effect run it twice
**As Authority** sends the effect to the player's game itself. A script that also schedules the same effect on the player's game applies it twice there.
:::

## The Kinds

### Teleport Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Target Location** | 0, 0, 0 | Where to, world position |
| **Use Actor Rotation** | On | Keep the facing the body has. Off turns it to **Target Yaw** |
| **Target Yaw** | 0 | The facing afterwards, degrees, when **Use Actor Rotation** is off. A yaw only: pitch and roll are kept |

Nothing traces the way, so it passes through walls to get there. It does not end inside one: a solid spot is lifted clear, or the teleport is refused.

### Jump Impulse Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Upwards Speed** | 8.4 | Blocks per second along the body's up. 8.4 is a normal jump; 0 does nothing |
| **Air Mode** | Empty | The mode the jumping body goes into. Empty: the body's own air mode. Name one only to send this body somewhere else |

It replaces the speed the body had along its up rather than adding to it, so a body already falling gets the same jump as one standing. To add to what the body is doing, use **Apply Velocity Effect** with **Additive Velocity**.

### Apply Velocity Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Velocity To Apply** | 0, 0, 0 | Blocks per second, world axes |
| **Additive Velocity** | Off | Add to the velocity the body has. Off replaces it |
| **Force Movement Mode** | Empty | A mode to switch to first, picked from a list. Empty leaves the mode alone |

The impulse ES has instead of an "add impulse" node. Name a mode for a launch from the ground: on a body still walking, ground friction eats an upward impulse on the same tick; naming falling makes a launch a launch.

### Change Mode Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Desired Mode Name** | Empty | The mode to enter. Empty, or a mode the body does not have, does nothing |
| **Should Reenter** | Off | Enter it again even when the body is already in it, running its entering again: how a mode that remembers something about the world is told to look again |

The same as **Queue Next Mode**, see below.

### Set Gravity Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Override Gravity** | **Off** | On to use **Gravity Acceleration**; off goes back to the world's gravity |
| **Gravity Acceleration** | 0, 0, 0 | Blocks per second squared, world axes, the way the body falls. Zero with the override on is no gravity |

The body's up turns away from its gravity, unless the up is overridden too. The body's box turns with the up, about its feet; where the turned box no longer fits (a body stood up off the wall it was walking on), the body is moved to the nearest place it does, beside the wall. The same goes for **Set Up Direction Effect**.

### Set Up Direction Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Override Up Direction** | **Off** | On to use **Up Direction**; off goes back to the up its gravity implies |
| **Up Direction** | 0, 1, 0 | Which way is up, world axes, any length. Zero has no direction and turns the override off |

What turning a body onto a wall is made of: see [Platforms, Gravity and Up](../character-movement/platforms-and-gravity.md) for what changes with the up (the camera, the mouse, the pitch limits).

::: warning Both overrides start off
Picking **Set Gravity Effect** or **Set Up Direction Effect** and typing a vector is not enough: tick **Override Gravity** / **Override Up Direction** too, or the effect puts the world's back.
:::

### Set Sprinting Effect

| Pin | Default | What it does |
| --- | --- | --- |
| **Sprinting** | Off | On starts the sprint; off stops it |

A start is not held against the sprint rules: with nothing pushing the body forward, the sprint stops again.

## Queue Next Mode

**Queue Next Mode** puts the body in a mode on its next tick: a **Change Mode Effect** in one node.

| Pin | Default | What it does |
| --- | --- | --- |
| **Desired Mode Name** | Empty | The mode, picked from a list |
| **Should Reenter** | Off | Enter it again even when the body is in it |
| **Return Value** | | Whether it was queued |

| | |
| --- | --- |
| A request, not a lock | The mode's rules still run afterwards. A body sent to falling while it stands on the ground is back in walking a tick later |
| Flight | A body put in flying this way stays flying without creative permission, until something asks for another mode |
| A montage that rises | Played between two of these: flying before it starts, falling after it ends. In walking, a montage's height is not taken, see [Montage Root Motion](../../animation/montages/root-motion.md#what-moves-the-body) |
| Sides | As **Queue Instant Movement Effect**: on the side that calls it |

The **Suggested Movement Mode** field of **Set Movement Input** is weaker still: a suggestion that rides the movement request, see [Input in Scripts](../input/input-in-scripts.md).

## Gravity and Up

| Node | Pins | What it does |
| --- | --- | --- |
| **Set Gravity Override** | **Override Gravity**, **Gravity Acceleration** | As **Set Gravity Effect**, queued on this copy for its next tick |
| **Set Up Direction Override** | **Override Up Direction**, **Up Direction** (default 0, 1, 0) | As **Set Up Direction Effect**, queued on this copy for its next tick |
| **Get Gravity Acceleration** | | What the body falls under, blocks per second squared: the override (zero included) or the world's. Has run pins |
| **Get Up Direction** | | Which way is up for the body, one block long. Has run pins |

The two setters change only the copy they run on. To turn a body a player steers on the same tick on both sides, use **Schedule Instant Movement Effect As Authority** with the effect instead.

## Example: Back to the Spawn Point

A command block, a trap or the server's script decides that a player goes back to spawn.

1. In the script, on the server (a **Server RPC** entry, an entry that only the server hears, or behind **Switch Has Authority**): **Schedule Instant Movement Effect As Authority**.
2. **Instant Movement Effect** → **Teleport Effect**.
3. **Target Location**: the spawn point, for example (0, 64, 0). Leave **Use Actor Rotation** on.

About 0.3 s later the player is there, on the server and on the player's own game on the same tick. With **Queue Instant Movement Effect** instead, the player is moved at once on the server and snaps there on their own game a round trip later.

<!-- check: verify in game: a teleport scheduled as authority moves the player without a correction (the debugger's correction count stays still) -->

For an example that turns the body onto a wall, see [Platforms, Gravity and Up](../character-movement/platforms-and-gravity.md).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A jump effect does nothing | **Jump Impulse Effect**'s **Upwards Speed** set to 0 |
| Gravity or up does not change | **Override Gravity** / **Override Up Direction** left off |
| The player snaps back after an effect | Queued on the player's game only (an **Input Action** entry). Queue it on the server, ideally **As Authority** |
| The player snaps forward a moment after an effect | Queued on the server with **Queue**: use **Schedule … As Authority** |
| The effect happens twice on the player's game | **As Authority** on the server and a schedule on the player's game for the same thing |
| An upward impulse from the ground goes nowhere | The body was still walking: name falling in **Force Movement Mode** |
| A mode change does not stick | The mode's rules moved the body on, as they should: a body on the ground walks |
| Nothing happens in a hit's script on a client | Refused there: the server's copy of the hit applies it |
