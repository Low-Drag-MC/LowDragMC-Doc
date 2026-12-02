# The Character Movement Component

**Character Movement** goes on a prefab's object, usually the root, and moves the body the prefab is worn by. This page covers how to add it, how its Inspector is laid out, and every row of the component itself. The settings groups and mode groups below those rows have pages of their own.

## Adding It

Select the object, then **Add Component** → **Movement** → **Character Movement**.

| | |
| --- | --- |
| One per object | The editor does not let you add a second one to the same object |
| One per body | A body is moved by the first switched-on mover found on a prefab it wears with **Moves the Body** on. Give a body one |
| Takes over | While it runs on a prefab worn as **Replace**, **Moves Only** or **Logic**, Minecraft's own movement for that body is off. Worn as **Skin** or **Additive**, it only reads the body, see [How It Is Worn](../../prefabs/in-the-world.md#how-it-is-worn) |
| Switched off | The switch in its header hands the body back to Minecraft; it is not left standing frozen |
| Steered by | **Player Input**, an **AI Controller** or **Walk Forward** on the same prefab. On its own it falls and can be pushed, and walks nowhere |
| Body Shape | A **Body Shape** on its object or below sets the box it moves, per stance, see [Body Shape](./body-shape.md) |

Its numbers start as a vanilla player's: a walk of 4.317 blocks a second, a jump leaving the ground at 8.4, a sprint 1.3 times the walk.

## The Inspector

<figure>
<img src="/assets/entitystudio/movement/character-movement-rows.webp" alt="The Character Movement component's own rows in the Inspector, at their defaults">
<figcaption>The component's own rows, <b>Starting Mode</b> to <b>Run Particle Speed</b>, at their defaults.</figcaption>
</figure>

The Inspector shows four parts, top to bottom:

| # | Part | Holds | Folded |
| --- | --- | --- | --- |
| 1 | The component's own rows | **Starting Mode** to **Run Particle Speed**, [below](#every-row) | |
| 2 | A group per settings bundle | **Planar Constraint**, **Character Movement Settings**, **Stance Settings**, **Falling Settings**, **Swimming Settings**, **Climbing Settings**, **Flight Settings**, in that order: the component's own first, then each as the first mode that reads it comes. See [Settings](./settings.md) | Open |
| 3 | A group per mode | **Walking**, **Falling**, **Swimming**, **Climbing**, **Flying**, **Gliding**. Each has its **Gameplay Tags**; **Walking** adds **Turn Generator**, **Gliding** five numbers of its own. See [Movement Modes](./modes.md) | Open |
| 4 | **Transitions** | A group per rule on each mode, titled by both, such as **Walking > Leave Ground**, each with **Allow Mode Reentry** and **First Sub Step Only**. See [The Rules](./modes.md#the-rules) | Folded, and each rule in it too |

A mover a mod builds from other modes shows only the bundles and modes it has: one with no swimming has no **Swimming Settings** group.

Every row is saved with the prefab. A [variant](../../prefabs/nested-prefabs.md#variants) can override a single number and keep following its parent for the rest.
<!-- check: verify that a variant of my_first_entity overriding one setting (Walk Speed) keeps the others following the parent -->

## Every Row

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Starting Mode** | **(none)** | A mode | The mode a fresh body begins in, and stays in until something changes it. **(none)**, or a mode the body does not have, is the mover's own: Falling for Character Movement, so the first tick finds the floor |
| **Event Scheduling Min Delay** | 0.3 | 0–5 s | How far ahead a scheduled instant effect or layered move is put, so the player predicting this body hears of it before it happens and both sides run it on the same tick. Rounded up to whole ticks, at least one |
| **Up Blend Time** | 0.5 | 0–5 s | How long a change of up takes to draw, for a quarter turn or more; a smaller turn takes its share. Drawing only: the body turned in the simulation on the tick the change landed |
| **Pushed By The World** | On | | Whether knockback, explosions, fireworks, water currents, bubble columns and other entities can shove the body |
| **Supports Based Movement** | On | | Whether the body is carried a second time after the level has ticked, so it keeps up with a platform that moves later in the tick |
| **Rigid Bodies** | **Walls (default)** | **Walls (default)**, **Pushes (as a vanilla entity)**, **Physics backend (a rigid body)** | What the body is to the level's rigid bodies: they stop it like walls; it pushes them with its box; or it is a rigid body itself. See [Rigid Bodies](./rigid-bodies.md) |
| **Handle Jump** | On | | Jump when **Jump** goes down and the body stands on the ground |
| **Air Jumps** | 0 | 0–8 | Jumps the body may make in the air before it stands again. 1 is a double jump. Read only while **Handle Jump** is on |
| **Run Particles** | On | | Whether running kicks up Minecraft's dust at the feet |
| **Run Particle Speed** | 0.9 | 0–2 | How fast the body has to go for the dust, as a share of its sprint speed (**Walk Speed** × **Sprint Multiplier**, as whatever slows or hastens the body leaves it now) |

### Starting Mode

A dropdown of every mode the movers in the game have, by name; type to search by name or id. Hover a mode to see its id and which movers build it. A `namespace:path` typed that is not in the list is offered too, for a mode a mod adds while the game runs.

| Pick | For |
| --- | --- |
| **(none)** | Anything with legs: it starts falling and lands on the first tick |
| **Flying** | A body that always flies: a ghost, a drone. Started there by the game, it stays flying without creative permission, even resting on a floor, until something asks for another mode (as with [Queue Next Mode](../moves/instant-effects.md#queue-next-mode)) |
| **Swimming** | A fish that starts in water. It leaves the water as any swimmer does, see [Swimming](./modes.md#swimming) |

Only a fresh body reads it. Changing it does not move a body that has already begun.

### Event Scheduling Min Delay

Read by **Schedule Instant Movement Effect** and **Schedule Instant Movement Effect As Authority**, see [Instant Effects](../moves/instant-effects.md), and by the **Radial Force** component.

| Value | Effect |
| --- | --- |
| Longer than the round trip to your players | The player's game hears of the effect before its tick: no replay, no correction. The wait is longer |
| Shorter | It starts sooner; a player who hears late fits it in by a replay, still without a correction |

### Pushed By The World

How much a body is pushed is not here: Minecraft's knockback resistance attributes scale the push before it arrives. This row only says whether it arrives.

| Off for | Because |
| --- | --- |
| A lift, a cutscene rig | It must be exactly where its script puts it |
| A boss that decides where it stands | A player's arrows and explosions must not shove it about |

::: warning Off also stops fireworks
A firework rocket's boost reaches the body as a push. A body with **Pushed By The World** off cannot speed up a glide with rockets.
:::

### Supports Based Movement

On, a body standing on something that moves after it in the tick (a rigid body, an entity that ticks later) is carried again once the level has ticked, and scripts hear **On Based Movement Applied**. Off, it trails such a platform by a tick and the event never comes; the carry at the start of each tick still happens. Turn it off only for a crowd of bodies that never stand on anything that moves. See [Platforms, Gravity and Up](./platforms-and-gravity.md).

### Handle Jump and Air Jumps

| **Handle Jump** | **Air Jumps** | Pressing **Jump** |
| --- | --- | --- |
| On | 0 | Jumps from the ground. In the air, nothing |
| On | 1 or more | Jumps from the ground, then that many times more in the air. Walking off an edge leaves all of them to use |
| Off | Any | Never jumps. **Jump** still swims up, flies up and climbs a ladder |

Turn **Handle Jump** off for a body whose jump something else decides: a script that plays a montage, an ability. **Air Jumps** works only with it on. See [Jumps and Stances](./stances-and-jumps.md).

### Run Particles and Run Particle Speed

The dust goes by how fast the body actually moves, not by the sprint key. At the defaults the line is 0.9 × 4.317 × 1.3, about 5.05 blocks a second: a sprint (5.6) kicks dust up, a walk (4.3) does not, and a body a dash carries kicks it up too. Against a wall, or in a move that holds the body still, there is none. Minecraft's own conditions still apply: none in water or lava, while crouching, or once dead.

The line follows the sprint the body could do now, under its running modifiers, its speed effects and the block it stands on: a body under Speed does not kick up dust at a walk, and one slowed by a modifier still does at its slower sprint.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The body does not move at all | Nothing steers it (no **Player Input** with a script, no AI), or the prefab is worn as **Skin**, or the component is switched off |
| It moves as in Minecraft, not by these numbers | The prefab is worn without **Moves the Body**: Character Movement only reads the body |
| A double jump never happens | **Handle Jump** is off, or **Air Jumps** is 0 |
| An elytra glide does not speed up with rockets | **Pushed By The World** is off |
| A body set to start flying lands and walks | **Starting Mode** was changed after it began; only a fresh body reads it |

## Next

- [Movement Modes](./modes.md): the groups below these rows.
- [Settings](./settings.md): every number in the settings groups.
