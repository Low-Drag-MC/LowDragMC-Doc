# Moves from Scripts

A body's movement mode decides how it walks, falls and swims. Scripts add movement on top of that through three channels: a **layered move** that moves the body for a while, an **instant effect** that changes its state once, and a **modifier** that changes the numbers it moves by. This section covers the three, how to react to what the body is doing, how to draw a move of your own, and how a montage's travel is bent or written while it plays.

| Page | Covers |
| --- | --- |
| [Layered Moves](./layered-moves.md) | **Queue Layered Move**, the eight built-in moves, how moves mix, how they end |
| [Instant Effects](./instant-effects.md) | Teleports, mode changes, impulses, gravity and up, and when each side runs them |
| [Modifiers](./modifiers.md) | Slows, speed caps, slower turning, locking to a plane |
| [Tags and Events](./tags-and-events.md) | The tags a body holds, the nodes that ask for them, and the events that fire when they change |
| [Move Graphs](./move-graphs.md) | Drawing a layered move or a turning rule of your own |
| [Motion Warping](./motion-warping.md) | Bending a montage's travel onto a target, scaling it, or writing it from a script: lunges and dashes |

## The Three Channels

| Channel | What it does | Lasts | Typical use | Node |
| --- | --- | --- | --- | --- |
| **Layered move** | Proposes a velocity (and a turn) every tick, mixed with what the mode proposes | A duration, one tick, or until cancelled | A knock-up, a launch, a jump to a spot, a push | **Queue Layered Move** |
| **Instant effect** | Writes the body's state once, on its next tick | One tick | A teleport, a change of mode, an impulse, new gravity or up, starting a sprint | **Queue Instant Movement Effect**, **Schedule Instant Movement Effect**, **Queue Next Mode** |
| **Modifier** | Changes the numbers the mode moves by, without moving the body | A duration, one tick, or until cancelled | A slow, a speed cap, slower turning, keeping a body on a plane | **Queue Movement Modifier** |

All three live in the body's movement state: the player's own game predicts them, the server checks them, and a correction replays them. That is why there is no "add impulse" node: an impulse written straight into the velocity would be lost at the first correction. An impulse is an instant effect (**Apply Velocity Effect**) or a one-tick layered move.

::: tip The wrong channel fails quietly
A slow written as a layered move has to propose a velocity, so it fights the mode and the body stutters. Written as an instant effect, it lasts one tick. A slow is a modifier.
:::

A montage's travel is a layered move too: a montage whose clips have root motion moves the body through the same channel. How that travel mixes with walking is on [Montage Root Motion](../../animation/montages/root-motion.md); the windows that bend or rewrite it are on [Motion Warping](./motion-warping.md).

## One Tick

What happens inside one movement step, in order:

```mermaid
flowchart LR
    E["Instant effects"] --> M["Modifiers set numbers"]
    M --> R["Rules pick mode"]
    R --> L["Layered moves"]
    L --> O["Mode proposes"]
    O --> X["Mix"]
    X --> F["Finish velocity"]
    F --> S["Sweep"]
```

| Step | |
| --- | --- |
| Instant effects | Everything queued for this tick is applied before anything moves |
| Modifiers | The tick's numbers (walk speed, acceleration, turn rate…) are worked out from the authored ones and every running modifier |
| Rules | The mode's transition rules pick the mode for this tick |
| Layered moves | Every running move proposes its part, and they are combined, see [How Moves Mix](./layered-moves.md#how-moves-mix) |
| Mode | The mode proposes its own move. Skipped when a layered move overrides everything (**Override All**) |
| Mix | The layered moves' combination is added to the mode's proposal, or replaces it |
| Finish velocity | A move that ended this tick leaves the velocity it was told to leave |
| Sweep | The body moves, stopped by walls, up steps, carried by what it stands on |

## Which Side Queues It

A player's own game runs the body ahead of the server, and the server checks it. Each node below says where it may run, and what happens when only one side runs it. This is the rule behind every page in this section.

| Node | Runs on | Called only on the server, for a body a player steers | Called only on the player's game |
| --- | --- | --- | --- |
| **Queue Layered Move** | The server only | The server moves the body; the player is corrected into it a round trip later | Does nothing; the log says so once |
| **Queue Movement Modifier**, **Cancel Modifier From Handle** | The server only | Applies; the player is corrected into it | Does nothing; the log says so once |
| **Cancel Movement Effects** | The server only | Ends every layered move; the player is corrected | Does nothing; the log says so once |
| **Schedule Instant Movement Effect As Authority** | The server only | Runs on the server and on the player's game on the same tick, about 0.3 s later. No correction | Does nothing; the log says so once |
| **Queue Instant Movement Effect**, **Schedule Instant Movement Effect** | Whichever side calls it | Runs on the server; the player is corrected into it | The player's guess: the server never ran it, so the next correction takes it back |
| **Queue Next Mode**, **Set Gravity Override**, **Set Up Direction Override** | Whichever side calls it | As above | As above |
| **Cancel Features With Tag** | Whichever side calls it | Ends what carries the tag there; the player is corrected | Taken back unless the server does the same |
| **Add Gameplay Tag**, **Remove Gameplay Tag** | That copy only | Never sent anywhere, see [Tags and Events](./tags-and-events.md#added-tags) | Never sent anywhere |

The nodes that run "on whichever side calls it" do nothing on a copy that does not work out its own movement (another player's view of a body), and refuse to run in answer to a hit that the other side decides: hits are the server's, and a client's copy of the hit would apply the effect twice.

::: warning Queueing from an Input Action entry does nothing on the server's side
An **Input Action** entry runs only on the player's own game. A **Queue Layered Move** or **Queue Movement Modifier** there does nothing, and neither do the server-only nodes above; the log says so once for each (`… ran in a script on a client and did nothing there`). Send the key press up with **Call Server RPC** and queue it in the **Server RPC** entry, as on [Modifiers](./modifiers.md#example-slow-while-aiming).
:::

The only thing a key press sends up by itself is the movement request (**Set Movement Input**, see [Input in Scripts](../input/input-in-scripts.md)). Everything else a script queues stays on the side that queued it.

```mermaid
flowchart LR
    K["Key on player's game"] --> P["Server RPC"]
    P --> Q["Server queues move"]
    Q --> S["State sent"]
    S --> C["Player corrected into it"]
```

A server-queued move reaches the player who steers the body a round trip late, as a correction. For a knock-up the player did not ask for, that is right. For the player's own dash, it feels late: a player's own move is a montage the player's game plays ahead under a prediction key, see [Example: a Dash](./motion-warping.md#example-a-dash).

## Which One to Use

| You want | Use | Page |
| --- | --- | --- |
| A player's dash, dodge or lunge | A montage played ahead on the player's game, its travel from root motion or a **Script Root Motion** window | [Example: a Dash](./motion-warping.md#example-a-dash) |
| A lunge that lands on its target | A **Motion Warping** window and a warp target | [Motion Warping](./motion-warping.md) |
| A knock-up or knockback from a hit | **Queue Layered Move** (**Jump To**, **Linear Velocity**, **Launch**) in the server's **On Hit** | [Layered Moves](./layered-moves.md#example-a-knock-up-on-a-hit) |
| A launch pad or a shove the server decides, felt at once by the player | **Schedule Instant Movement Effect As Authority** with **Apply Velocity Effect** | [Instant Effects](./instant-effects.md) |
| A teleport | **Teleport Effect** | [Instant Effects](./instant-effects.md#teleport-effect) |
| To put the body in a mode | **Queue Next Mode** | [Instant Effects](./instant-effects.md#queue-next-mode) |
| A slow, a haste | **Scaled Speed Modifier** | [Modifiers](./modifiers.md) |
| A speed limit from the terrain | **Speed Cap Modifier** | [Modifiers](./modifiers.md#speed-cap-modifier) |
| Dust when the body lands | **On Mover Tag Added** on `mover.is_on_ground` | [Tags and Events](./tags-and-events.md#example-dust-on-landing) |
| A move none of the built-ins makes | A move graph | [Move Graphs](./move-graphs.md) |
| A push or pull on everything around a point | The **Radial Force** component | [below](#radial-force) |
| A move carried by an animation | A montage with root motion | [Montage Root Motion](../../animation/montages/root-motion.md) |

## Radial Force

The **Radial Force** component (Add Component → **Movement**) pushes, or pulls, every body within a radius of its object: steadily while it is enabled, or in one shove with **Fire Impulse**.

<figure>
<img src="/assets/entitystudio/movement/radial-force-rows.webp" alt="The Radial Force component in the Inspector at its defaults: Radius 2, Inner Radius 0, Falloff Constant, Force Strength 10, Impulse Strength 10, Ignore Owning Actor and Ignore Instigator ticked, Affects Non Living not">
<figcaption><b>Radial Force</b> as added, every row at its default.</figcaption>
</figure>

| Row | Default | What it does |
| --- | --- | --- |
| **Radius** | 2 | How far it reaches, in blocks (0 to 256) |
| **Inner Radius** | 0 | Nearer the middle than this, nothing is pushed. A pull with an inner radius brings bodies to rest in its still eye instead of through the middle and out |
| **Falloff** | **Constant** | **Constant**: as strong at the edge as at the middle. **Linear**: fading to nothing at the edge |
| **Force Strength** | 10 | The steady push while enabled, blocks per second per second, away from the middle. Below zero pulls. It builds speed against whatever holds a body back until the two balance |
| **Impulse Strength** | 10 | The shove **Fire Impulse** gives, in blocks per second, as a change of velocity |
| **Ignore Owning Actor** | On | Leaves alone the body this prefab is on |
| **Ignore Instigator** | On | Leaves alone the one the prefab was spawned for (the **Instigator** of the spawn) |
| **Affects Non Living** | Off | Reaches dropped items and arrows too. Off: living bodies only. Simulating rigid bodies are pushed either way |

| | |
| --- | --- |
| **Fire Impulse** | One shove now, on everything in range. Returns the bodies it reached; nothing on a client |
| Where it pushes | On the server only. A client's copy of the prefab pushes nothing, and is free to draw effects |
| A body with **Character Movement**, a player's included | Pushed through its own movement, scheduled as the server's so the player's game runs it on the same tick: no correction |
| Any other entity | Pushed the way Minecraft pushes it, as a hit's knockback is |
| Weight | None: a large creature gets the same push as a small one |

::: tip A single blast
The component keeps pushing every tick while it is enabled. For an explosion, set **Force Strength** to 0 and call **Fire Impulse** once from the prefab's script, on **Begin Play**.
:::

## Bodies Without Character Movement

A vanilla mob has no movement of ES's. When **Queue Layered Move** reaches one (a knock-up on a zombie), ES lends it a **Temporary Mover** for the length of the move: a small built-in prefab with **Character Movement**, never drawn. While it is on, the mob's own pathfinding moves nothing; once no layered move is left (or none arrives within 20 ticks), it is taken off and Minecraft has the body back. You never add it yourself.

Instant effects and modifiers are not lent a mover: on a body with no **Character Movement** they do nothing.

## Next

Start with [Layered Moves](./layered-moves.md): the mixing rules there are the ones every other page refers to.
