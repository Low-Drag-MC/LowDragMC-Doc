# Layered Moves

A **layered move** moves a body for a while on top of its movement mode: a knock-up that throws it into the air, a launch, a jump onto a ledge, a pull toward an explosion. Every tick it proposes a velocity, and that is mixed with what the mode proposes. This page covers **Queue Layered Move**, every pin of the eight built-in moves, how moves mix and end, and what they are not for.

| | |
| --- | --- |
| Lives in | The body's movement state: predicted, checked by the server, replayed by corrections, saved with the world, sent to every player |
| Lasts | Its **Duration** in seconds. 0 is exactly one tick; below zero, until something cancels it |
| At once | Up to 8 on one body. A ninth is refused (the node returns false) rather than pushing out one already running |
| Queued by | **Queue Layered Move**, on the server. Also by montages (their root motion), by **Character Movement**'s **Air Jumps**, and by Java |

## Queue Layered Move

Add Node → **Movement** → **Queue Layered Move**.

<figure>
<img src="/assets/entitystudio/movement/layered-move-picker.webp" alt="A Queue Layered Move node with Move set to Jump To and Jump To's pins below it; over it, the Select Resource dialog the Move row opens, its registered folder listing the eight built-in moves by id: es:linear_velocity, es:jump_impulse, es:jump_to, es:move_to, es:move_to_dynamic, es:radial_impulse, es:launch, es:multi_jump">
<figcaption><b>Move</b> set to <b>Jump To</b>: its pins appear on the node. Clicked, the row opens a picker: the eight built-in moves are in its <b>registered</b> folder, by id (<code>es:jump_to</code> is <b>Jump To</b>); your move graphs are in <b>global</b>. Shown as a list here (the folder's right-click menu: <b>List</b>, <b>Small</b>).</figcaption>
</figure>

| Pin | Default | What it does |
| --- | --- | --- |
| **Body** | The hit's target, else this script's body | Who to move. Unwired in an entry that answers a hit (such as **On Hit**), the body the hit struck; anywhere else, the body this script's prefab is on |
| **Move** | None | Which move: a built-in or one of your [move graphs](./move-graphs.md). Click the row to pick one: the built-ins are in the picker's **registered** folder under their ids (`es:jump_to` is **Jump To**), your move graphs in **global**. Picking one adds its pins to the node |
| **Gameplay Tags** | Empty | Tags the body holds while the move runs. What **Cancel Features With Tag** ends it by and **Has Gameplay Tag** finds, see [Tags and Events](./tags-and-events.md) |
| (the move's pins) | The move's own defaults | Listed per move below. A move graph's pins are its parameters, by their variable names |
| **Return Value** | | True when the move was queued. False with no move picked, on a client, on a body nothing can move, for a move this side cannot find, or when 8 are already running |

It starts on the body's next tick. It works on a body with no **Character Movement** too (a vanilla mob): one is lent for the length of the move, see [Bodies Without Character Movement](./index.md#bodies-without-character-movement).

::: warning The server's call
**Queue Layered Move** runs on the server only; on a client it does nothing (the log says so once). A move a player's game started alone would be a guess the server never made, and the next correction would take it away. An **Input Action** entry runs on the player's game: send the press up with **Call Server RPC** and queue the move in the **Server RPC** entry. <!-- check: issue 92 being fixed; confirm the log line once the fix lands -->
:::

::: tip Branch before it
A queued move takes the body over for its duration (a vanilla mob's AI and Minecraft's knockback are paused) even when it does nothing. Decide in the script whether it should happen; do not queue one with a strength of 0.
:::

### Not for a Player's Own Dash

Queued on the server, a move reaches the player steering the body a round trip later, as a correction: the dash starts late, and on a slow connection the player is pulled forward. A player's own move (a dash, a dodge, a lunge) is a montage that the player's game plays at once under a prediction key, and the server plays under the same key; its travel comes from the clips' root motion, or from a **Script Root Motion** window when the clips walk on the spot. See [Example: a Dash](./motion-warping.md#example-a-dash).

Queue layered moves for what happens *to* a body: a knock-up from a hit, a launch pad's throw, a pull toward a vortex.

## The Pins Every Move Has

After its own pins, every built-in move has these. A move graph carries the same settings on its **Proposed Move** node instead, where they are named **Finish Velocity**, **Settle X / Y / Z** and **Settle Clamp**, see [Move Graphs](./move-graphs.md#the-proposed-move-node).

| Pin | Default | What it does |
| --- | --- | --- |
| **Mix Mode** | The move's own (see each move) | How its velocity combines with the mode's and with other moves', see [Mix Modes](#mix-modes) |
| **Priority** | 0 | Which of two overriding moves wins. Higher wins; on a tie, the one that has been running longer. Additive moves never compare priorities |
| **Duration** | The move's own | Seconds. 0 is one tick, below zero until cancelled. Moves that have a **Duration** pin of their own show it once, among their own pins |
| **Finish Velocity Mode** | **Maintain** | What the body is left moving at on the tick the move ends, see [How a Move Ends](#how-a-move-ends) |
| **Finish Set Velocity** | 0, 0, 0 | With **Set**: the velocity it ends at, blocks per second |
| **Finish Clamp Velocity** | 0 | With **Clamp**: the speed it is capped at, blocks per second, keeping its direction |

The pins have no tooltips in the editor yet; this page is their reference.

### Mix Modes

| **Mix Mode** | The move's velocity | Gravity while it runs | The mode's turning |
| --- | --- | --- | --- |
| **Additive Velocity** | Is added to what the mode proposed: the body still walks, and is pushed too | Still pulls | Kept; a turn the move proposes is added |
| **Override Velocity** | Replaces the mode's velocity, all three axes | Discarded: the move decides the height | Kept, unless the move proposes a turn of its own, which replaces it |
| **Override Except Vertical Velocity** | Replaces the horizontal velocity; the mode keeps the vertical | Still pulls; a jump still rising and a lift still carrying stay | As **Override Velocity** |
| **Override All** | Replaces everything the mode proposed. The mode is not even asked for a move this tick | Discarded | As **Override Velocity** |

The built-in moves never propose a turn: under any mix mode, the body keeps turning the way its mode turns it. A montage's root motion and a move graph always propose one, even a turn of zero, so under an override they hold the facing.

## How Moves Mix

```mermaid
flowchart LR
    A["Each move proposes"] --> B["Overrides: highest priority wins"]
    B --> C["Additive: summed, unless an override won"]
    C --> D["Mixed into the mode"]
    D --> E["Finish velocity"]
```

| Rule | |
| --- | --- |
| Moves first, mode after | Every running move proposes, they are combined, and only then is the mode asked. Under **Override All** it is not asked at all |
| Additive under an override | Once an **Override Velocity** or **Override All** move is in the combination, every additive move is skipped entirely, not added on top: a wind does not nudge a body being knocked back. **Override Except Vertical Velocity** does not block additive moves |
| Two overrides | The higher **Priority** wins; on a tie, the one that has been running longer. A move that arrives second does not interrupt one already on screen unless it asks to with a higher priority |
| Order | The result does not depend on which move was queued first |
| A move's preferred mode | A move may ask for a mode (**Jump To** asks for falling, **Launch** for its **Force Movement Mode**). It is taken before the mode is asked, on the move's first tick only, so a body that lands during the move walks again |
| Montage travel in a fall | A montage's **Override All** travel becomes **Override Except Vertical Velocity** while the body falls or glides, so gravity keeps pulling, see [Montage Root Motion](../../animation/montages/root-motion.md#mix-modes) |

## How a Move Ends

| The move | Ends |
| --- | --- |
| Reaches its **Duration** | On the tick its time runs out. A 0.2 s move at 20 ticks a second runs exactly 4 ticks |
| Has **Duration** below zero | Never on its own: cancel it |
| Is a built-in that ends on a condition | **Multi Jump** when the body stands again or has no jumps left |
| Is a move graph with **Is Finished** | The tick that pin is true, see [Move Graphs](./move-graphs.md#is-finished) |
| Is cancelled | By **Cancel Features With Tag** (the moves carrying a tag), or **Cancel Movement Effects** (all of them) |

| **Finish Velocity Mode** | On the tick it ends, the body's velocity | Use it for |
| --- | --- | --- |
| **Maintain** | Is left as the move had it; the mode takes it from there (walking brakes it, falling lets it fly) | A shove, a launch |
| **Set** | Becomes **Finish Set Velocity**. A move that left the vertical to the mode leaves it alone here too | `0, 0, 0`: stop dead at the end of a dash |
| **Clamp** | Keeps its direction, capped at **Finish Clamp Velocity** | A burst of speed that hands back a running pace |

A cancelled move ends the same way as one that ran out: its finish velocity applies.

### Cancelling

| Node | Runs on | Ends |
| --- | --- | --- |
| **Cancel Features With Tag** | The side that calls it | Every layered move and modifier carrying the tag (or a tag under it, unless **Require Exact Match**). A queued one never starts. Returns whether anything carried it |
| **Has Features With Tag** | Anywhere | Asks, without ending anything: true when a running, queued or scheduled move or modifier carries the tag |
| **Cancel Movement Effects** | The server only | Every layered move on the body, a montage's travel included. Returns how many. For a parry that cancels a knock-up, a cleanse. To end only some, tag them and use **Cancel Features With Tag** |

On a body a player steers, cancel on the server: a cancel on the player's game alone is taken back by the next correction.

## The Built-in Moves

They are in the **registered** folder of Resources → **Scripts** → **Move Graph**, read only: double-click one to see its description and pins. Each lists its own pins here; the [pins every move has](#the-pins-every-move-has) follow them on the node.

| Move | In one line | Default **Mix Mode** | Default **Duration** |
| --- | --- | --- | --- |
| [Linear Velocity](#linear-velocity) | A velocity for a while | **Additive Velocity** | 0 (one tick) |
| [Jump Impulse](#jump-impulse) | An upward speed held for a while | **Override Velocity** | 0 (one tick) |
| [Jump To](#jump-to) | An arc: this far, this high, in this long | **Override Velocity** | 1 |
| [Move To](#move-to) | A straight line to a place, in a set time | **Override Velocity** | 1 |
| [Move To (Moving Target)](#move-to-moving-target) | The same, to an entity that keeps moving | **Override Velocity** | 1 |
| [Radial Impulse](#radial-impulse) | A push from (or pull toward) a point, within a radius | **Additive Velocity** | 0 (one tick) |
| [Launch](#launch) | A velocity at once, after putting the body in a mode | **Override Velocity** | 0 (one tick) |
| [Multi Jump](#multi-jump) | Jumps in the air until the body stands again | **Override Velocity** | −1 (until it ends itself) |

### Linear Velocity

| Pin | Default | What it does |
| --- | --- | --- |
| **Velocity** | 0, 0, 0 | Blocks per second. In the world's axes, unless one of the two below is on |
| **Duration** | 0 | Seconds. 0 is one tick: a knockback. Give a dash or a push a real duration |
| **Velocity Start Relative** | Off | **Velocity** is relative to where the body faces on the move's first tick (+Z forward, +Y up, +X to its left), then fixed: turning afterwards does not steer it |
| **Velocity Always Relative** | Off | Relative to where the body faces every tick: turning steers it. Wins over **Velocity Start Relative** when both are on |

| Shape | Set |
| --- | --- |
| Knockback | **Duration** 0, **Mix Mode** **Override Velocity**: for that tick the velocity is the answer |
| Shove along the facing | **Velocity** (0, 2, 8), **Velocity Start Relative** on, **Duration** 0.2, **Override Velocity** |
| Wind, conveyor | **Duration** −1 or long, **Additive Velocity**: the body can walk against it |

::: warning Duration 0 is one tick
A 20 blocks-per-second push for one tick moves the body one block. Most pushes want a duration.
:::

### Jump Impulse

| Pin | Default | What it does |
| --- | --- | --- |
| **Upwards Speed** | 8.4 | Blocks per second along the body's up. 8.4 is a normal jump |
| **Duration** | 0 | Seconds the upward speed is held. 0 is a single launch that gravity starts eating at once; longer holds the climb at a fixed rate |

Each tick it replaces the vertical speed and keeps the horizontal, so a jump taken at a run goes somewhere. Leaving a moving platform, the platform's speed is kept. It works only as **Override Velocity**: under any other mix mode it does nothing and the log says so once.

### Jump To

| Pin | Default | What it does |
| --- | --- | --- |
| **Jump Distance** | 4 | How far along the facing the arc ends, blocks. 0 is straight up and down |
| **Jump Height** | 1.5 | How high the arc peaks, blocks |
| **Duration** | 1 | Seconds the arc takes. Must be above 0: at 0 it does nothing and the log says so |
| **Use Actor Rotation** | On | The arc runs along the body's facing, read each tick. Turning the body mid-jump bends the arc |
| **Jump Rotation** | 0 | With **Use Actor Rotation** off: the direction of the arc, a yaw in degrees as Minecraft measures it (0 faces south) |

A path, not a force: each tick it proposes the velocity that keeps the body on the arc, so gravity cannot change where it lands. On its first tick it puts the body in falling. When it ends (**Maintain**) the body falls on with the speed it had at the end of the arc.

### Move To

| Pin | Default | What it does |
| --- | --- | --- |
| **Target Location** | 0, 0, 0 | Where to, world position |
| **Duration** | 1 | Seconds to get there. Must be above 0 |
| **Restrict Speed To Expected** | Off | On: never faster than the line's own pace, so a body held up by a wall does not rush to catch up once freed |

The line starts where the body stands when the move is queued. Each tick the body is aimed at where the line says it should be by the end of that tick: knocked off the line, it is brought back.

### Move To (Moving Target)

| Pin | Default | What it does |
| --- | --- | --- |
| **Location Actor** | None | An entity to move to. Its position becomes the target every tick |
| **Target Location** | 0, 0, 0 | Where to, when **Location Actor** is empty |
| **Duration** | 1 | Seconds to get there |
| **Restrict Speed To Expected** | Off | As on **Move To** |

The line still starts where the body was queued, so a target that runs away makes the line longer and the body faster. An entity that is gone or unloaded leaves the target where it last was.

### Radial Impulse

| Pin | Default | What it does |
| --- | --- | --- |
| **Location** | 0, 0, 0 | The centre, world position |
| **Location Actor** | None | An entity to be the centre instead, read every tick |
| **Radius** | 1 | How far from the centre a body is reached, blocks |
| **Magnitude** | 0 | Blocks per second at full strength. **0 pushes nothing**: set it |
| **Is Push** | On | Away from the centre; off pulls toward it |
| **No Vertical Velocity** | Off | Nothing along the body's up: a push that keeps feet on the ground |
| **Use Fixed World Direction** | Off | Push along the two angles below instead of away from the centre |
| **Fixed World Yaw**, **Fixed World Pitch** | 0, 0 | The fixed direction, degrees |
| **Duration** | 0 | Seconds. 0 is one tick: a blast |

A body outside **Radius** gets nothing from it (not a stop: the move simply does not take part). For an explosion that reaches everything around it, the [Radial Force](./index.md#radial-force) component's **Fire Impulse** is simpler.

### Launch

| Pin | Default | What it does |
| --- | --- | --- |
| **Launch Velocity** | 0, 0, 0 | Blocks per second, world axes |
| **Force Movement Mode** | Empty | A mode to put the body in first, picked from the list of modes, such as Falling (`es:falling`). Empty for none <!-- check: issue 88 being fixed; confirm this pin is a mode picker once the fix lands (before the fix it is a text pin: type es:falling) --> |

A launch pad: one tick, overriding, by default. Naming `es:falling` matters for a launch from the ground: in walking, ground friction would brake the launch on the same tick.

### Multi Jump

| Pin | Default | What it does |
| --- | --- | --- |
| **Maximum In Air Jumps** | 1 | Jumps the body may make in the air before it stands again (at least 1) |
| **Upwards Speed** | 8.4 | Blocks per second of each jump |

It runs until the body stands on a walkable floor again or has used its jumps. Each fresh press of jump in the air is one jump. For a character's double jump, set **Air Jumps** on **Character Movement** instead: it queues this move itself, on both sides, as the jump is pressed or the body walks off an edge. See [Jump, Crouch, Prone, Sprint, Fly](../character-movement/stances-and-jumps.md).

## Example: a Knock-up on a Hit

The `swing` montage's attack throws what it hits into the air. The hit is decided on the server, so the knock-up is queued there.

1. On the `swing` montage, an **Attack Window** over the strike (see the combat chapter). <!-- check: link the combat chapter's Attack Window page once it exists -->
2. In the attacker's script: an **On Hit** entry for that window.
3. From it, **Queue Layered Move**: **Body** unwired (the body the hit struck), **Move** **Jump To**, **Jump Distance** 0, **Jump Height** 2.5, **Duration** 0.6, **Gameplay Tags** `my.knocked_up` (a tag you defined in a Tags asset).

<!-- check: verify in game: On Hit with Body unwired knocks up the struck body, a vanilla villager included -->

The struck body goes straight up 2.5 blocks and down again over 0.6 s, then falls on from there if the ground is lower. For a knock-back as well, give **Jump Distance** a value and turn **Use Actor Rotation** off: **Jump Rotation** is then the direction, which the script can take from the attacker's yaw. A vanilla mob is lent a mover for it. A player struck is corrected into the move a round trip later, which for a hit taken is what should happen. A parry that should cancel it: **Cancel Features With Tag** `my.knocked_up`, on the server.

## Watching Moves

The [debugger](../character-movement/debugging.md)'s **Mover** section lists the running moves under **Layered moves**: the kind, the mix mode, the time run over the duration, the priority when not 0, the finish velocity when not **Maintain**, and the tags.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| Nothing happens when the key is pressed | Queued in an **Input Action** entry, on the player's game. Queue it in a **Server RPC** entry |
| A player's dash starts late, or the player is pulled forward | Queued on the server for the player's own move. Use a predicted montage, see [Example: a Dash](./motion-warping.md#example-a-dash) |
| A push barely moves the body | **Duration** 0 (one tick) on **Linear Velocity** or **Radial Impulse** |
| **Radial Impulse** does nothing | **Magnitude** is 0, or the body is outside **Radius** |
| **Jump Impulse** does nothing, log says so | Its **Mix Mode** was changed from **Override Velocity** |
| **Jump To** or **Move To** does nothing, log says so | **Duration** 0 |
| A launch from the ground goes nowhere | Walking braked it: set **Force Movement Mode** to `es:falling` |
| A wind stops pushing during a knockback | Expected: an override skips every additive move while it runs |
| The body cannot turn during a move | A move graph or montage under an override proposes its own turn, zero included. Built-in moves never take the turn away |
| The node returns false | No move picked, run on a client, 8 moves already running, or a move graph that does not compile (the log names its errors) |
| The log says `Queue Layered Move has a '…' pin that '…' no longer declares` | The move graph was edited and lost that parameter. Pick the move again on the node to refresh its pins |
