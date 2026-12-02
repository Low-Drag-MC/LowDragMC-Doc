# Settings

The numbers Character Movement moves by live in **settings bundles**: named groups that several modes share, such as **Walk Speed**, read by walking and by falling's air control. This page goes through every row of the seven bundles, which mode reads which, what changes the numbers while the game runs, and where to change them.

<figure>
<img src="/assets/entitystudio/movement/settings-group.webp" alt="The Character Movement Settings group at its defaults, the Ground Mode row clicked and listing the modes">
<figcaption><b>Character Movement Settings</b> at its defaults. Clicked, <b>Ground Mode</b> lists the modes; type to search them.</figcaption>
</figure>

The defaults are a vanilla player's, turned from Minecraft's per-tick numbers into per-second ones, so a body walks, sprints, swims and flies at a Minecraft player's speeds out of the box. Its jumps carry further than Minecraft's, see [How Far](./stances-and-jumps.md#how-far).

## Which Mode Reads Which

| Bundle | Read by |
| --- | --- |
| **Character Movement Settings** | Every mode. Walking and Falling take their speeds from it, Climbing its **Acceleration** and **Braking**. Every mode reads **Turn Rate**, **Remain Vertical** and the three mode names; every mode but Gliding **Accelerate To Velocity Input** |
| **Stance Settings** | Walking, and Falling for the speed it steers toward |
| **Falling Settings** | Falling |
| **Swimming Settings** | Swimming, the **Enter Fluid** rule (**Swim Depth**) and the **Leave Fluid** rule (**Stop Swimming Depth**) |
| **Flight Settings** | Flying |
| **Climbing Settings** | Climbing |
| **Planar Constraint** | The component itself, whatever mode runs |

Gliding's numbers are on the mode, not in a bundle: see [Gliding](./modes.md#gliding).

::: info Why bundles
A modifier (a slow, a speed cap) changes the bundles for the ticks it runs, and nothing else. So a number in a bundle is one a slow can reach; a number on a mode is out of every modifier's reach. See [Modifiers](../moves/modifiers.md).
:::

## Character Movement Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Remain Vertical** | On | | On: the body turns only about its up. A facing asked for with a pitch in it is levelled first, and a body something tipped is turned back upright at **Turn Rate**. Off: it points its nose wherever it is asked to face, a flier following the camera. Gliding tilts the body either way |
| **Ground Mode** | **Walking** | A mode | The mode a body lands into, and the one it goes to when flight or a glide ends on a floor |
| **Air Mode** | **Falling** | A mode | The mode it goes to on leaving the ground: walking off an edge, a jump, leaving water or a ladder, levitation |
| **Swimming Mode** | **Swimming** | A mode | The mode it goes to in fluid deep enough. The depth is **Swim Depth**, in **Swimming Settings** |
| **Walk Speed** | 4.317 | 0–40 | Blocks per second on the ground: Minecraft's walk. Also the speed air control steers toward. The number a slow or a haste changes |
| **Acceleration** | 55 | 1–200 | How hard the body pushes toward the speed it is asking for, blocks per second each second. At 55 it is at full walk in 2 ticks |
| **Accelerate To Velocity Input** | On | | Only for a request that asks for a velocity rather than a direction: a path follower, a script steering to a point. On: the velocity is reached at **Acceleration**. Off: it is had on the next tick. Either way a body already going faster is brought down to it at once, so it does not slide past where it was steering |
| **Braking** | 40 | 0–200 | Slowing down with nothing asked for, blocks per second each second. At 40 a walk stops in 3 ticks |
| **Stop Threshold** | 0.05 | 0–1 | Below this speed, with nothing asked of it, the body is stopped dead, blocks per second. Braking reaches zero on its own; this ends the slow drift left where braking is weak (a low **Braking**, or in the air, where **Air Control** scales it down), which a locomotion blend would read as walking |
| **Floor Sweep Distance** | 0.4 | 0–2 | How far below a walking body its floor is looked for after every move, in blocks. A floor within it is where the body is put back: an animation's root motion height does not lift a walking body, and a step down that shallow is walked rather than fallen. None within it, and the body is in the air |
| **Jump Speed** | 8.4 | 0–40 | The upward speed a jump leaves the ground with, blocks per second: Minecraft's 0.42 a tick. Heights for other values are on [Jumps and Stances](./stances-and-jumps.md) |
| **Turn Rate** | 500 | −1–3600 | How fast the body may turn toward where it is trying to face, degrees per second. Negative snaps at once. 500 makes a half turn in a little over a third of a second. Not used by a mode with a **Turn Generator**, and replaced by a montage's open Turn Window. See [Turning](./turning.md) |
| **Allow Turn During Root Motion** | Off | | Off: while a montage's root motion carries the body, the clip owns its facing. On: the mode's own turn still runs, and the clip's rotation goes on top. One montage at a time: **Turn During Root Motion** on **Play Montage**, see [Root Motion](../../animation/montages/root-motion.md#turning) |
| **Ignore Base Rotation** | Off | | Off: a platform that turns turns the body's facing with it. On: the facing is left alone; the body is still carried round. For a body whose facing has another owner: a turret, a boss that always faces the player. See [Platforms, Gravity and Up](./platforms-and-gravity.md) |

**Ground Mode**, **Air Mode** and **Swimming Mode** are dropdowns of the modes, by name. They exist so a mod's own walking or air mode can take the place of the shipped one and every rule still finds it. Naming a mode the body does not have makes every hand-over to it do nothing.

## Stance Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Sprint Multiplier** | 1.3 | 0–10 | **Walk Speed** while sprinting: 5.6 blocks a second at the defaults |
| **Sneak Multiplier** | 0.3 | 0–2 | **Walk Speed** while crouching: 1.3 |
| **Prone Speed Multiplier** | 0.15 | 0–2 | **Walk Speed** while prone: 0.65. Keep it below **Sneak Multiplier**, or a crawl reads as a crouch |

Prone takes the place of crouch; sprint multiplies on top of either, as in Minecraft: a body that crouches while sprinting goes at 0.3 × 1.3 of the walk. Walking reads these, and so does Falling for the speed air control steers toward: a sprint jump keeps the sprint's pace in the air. See [Jumps and Stances](./stances-and-jumps.md).

## Falling Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Air Control** | 0.2 | 0–1 | The share of **Acceleration**, and of **Braking**, the body has in the air. 0: no steering in mid-air. 1: as on the ground. Braking takes the same share, so a body does not stop dead mid-jump |
| **Terminal Velocity** | 78.4 | 0–200 | The fastest a body falls, blocks per second: Minecraft's |

## Swimming Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Swim Speed** | 2.2 | 0–20 | Speed across, under a full push, blocks per second |
| **Swim Up/Down Speed** | 2 | 0–20 | How fast **Jump** rises and **Descend** sinks |
| **Sink Speed** | 0.6 | 0–10 | The drift down with neither held. 0 floats |
| **Water Drag** | 4 | 0–40 | How hard the fluid pulls the velocity toward what is asked, per second: 4 closes a fifth of the gap each tick, Minecraft's water. The speed settles exactly on what is asked, so the speeds above mean what they say |
| **Lava Factor** | 0.35 | 0–1 | Every swimming number above, times this while the fluid is lava |
| **Swim Depth** | 0.6 | 0–3 | How deep fluid must overlap the body, in blocks up from the bottom of its box, for it to swim. Measured against its own box: ankle-deep on something tall and waist-deep on something short are the same number |
| **Stop Swimming Depth** | −0.5 | −1–3 | How deep a swimming body must stay to go on swimming, in blocks, measured as **Swim Depth** is. Below 0, how far its feet may come up out of the fluid and still swim: held at **Jump** at the surface, a body bobs out and back and stays swimming, falling meanwhile as in the air. Keep it under **Swim Depth**: above it, **Swim Depth** is used. Standing on something out of the fluid ends the swim at once |
| **Out of Water Speed** | 6 | 0–20 | The upward speed given to a swimmer pushed against something with room 0.6 higher and out of the water, every tick it is still pushed: enough for a bank level with the water, not one a block higher. 0 never climbs out |

## Flight Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Flight Speed** | 10.9 | 0–100 | Level speed in flight, blocks per second: Minecraft's creative flight |
| **Flight Sprint Multiplier** | 2 | 0–10 | **Flight Speed** while sprinting: 21.8 |
| **Flight Climb Speed** | 7.5 | 0–100 | How fast **Jump** gains height and **Descend** loses it |
| **Flight Drag** | 1.8 | 0–40 | How fast level flight closes in on what is asked, per second: Minecraft's 0.91 kept each tick. What makes flight coast to a stop rather than stop dead |
| **Flight Vertical Drag** | 8 | 0–40 | The same for up and down, and quicker on purpose: Minecraft's 0.6 a tick. The difference is how creative flight feels |

## Climbing Settings

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Climb Speed** | 3 | 0–20 | Sideways speed on a ladder, a vine or scaffolding, blocks per second: Minecraft's |
| **Climb Lift** | 4 | 0–20 | The upward speed set every tick the body pushes into the climbable or holds **Jump**. Not the speed it climbs at: it is set after the move, so a tick of gravity (1.6) comes off before the next one, and 4 climbs at about 2.4 blocks a second. At 1.6 or less, pushing into a ladder no longer lifts the body |
| **Climb Slide Speed** | 3 | 0–20 | The fastest a body slides down a climbable: Minecraft's, which makes a ladder safe from any height |

## Planar Constraint

| Row | Default | What it does |
| --- | --- | --- |
| **Lock To A Plane** | Off | Holds the body's movement to a plane: a side-scrolling corridor, a boss that circles on one ring, a rail. The step loses its part off the plane, and a body pushed off it (shoved, slid along a wall, teleported) is pulled back on the next step |
| **Plane Normal** | 0, 0, 1 | Which way is "off the plane", any length. Zero names no plane and leaves the body free. The default runs the body along the X axis |
| **Plane Offset** | 0 | Where the plane sits along its normal. With the default normal, the world Z the body is held at. World space, so a prefab with it set is held to one place in one world |

To lock a body for a while from a script, queue a **Plane Constraint Modifier** with the numbers it worked out, see [Modifiers](../moves/modifiers.md#plane-constraint-modifier).

## What Changes the Numbers While the Game Runs

| Number | Modifiers and attributes | Effects and blocks |
| --- | --- | --- |
| **Walk Speed** | **Scaled Speed Modifier** (**Speed Scale**), **Speed Cap Modifier**; the body's `es:move_speed` attribute | The Speed and Slowness effects; soul sand and honey underfoot (0.4), a mod's slow block by its own factor; Soul Speed takes soul sand's back |
| **Acceleration**, **Braking** | **Scaled Speed Modifier** (**Acceleration Scale**); `es:move_speed` | Ice and other slippery blocks, a mod's included, on the ground |
| **Jump Speed** | **Scaled Speed Modifier** (**Jump Scale**); the body's `es:jump_height_scale` attribute | Minecraft's jump strength attribute, Jump Boost, and honey underfoot (half), see [How High](./stances-and-jumps.md#how-high) |
| **Swim Speed** | **Speed Scale**, **Speed Cap Modifier** | Dolphin's Grace, Depth Strider, sprinting under water; **Lava Factor** in lava |
| **Swim Up/Down Speed** | **Speed Scale** | **Lava Factor** in lava |
| **Flight Speed** | **Speed Scale**, **Speed Cap Modifier** | Not the Speed effect |
| **Flight Climb Speed** | **Speed Scale** | |
| **Climb Speed** | **Speed Scale**, **Speed Cap Modifier** | Not the Speed effect |
| **Turn Rate** | **Scaled Turn Modifier**, only when the rate is above 0 | |
| **Air Control**, **Terminal Velocity**, **Sink Speed**, **Climb Lift**, **Climb Slide Speed**, the stance multipliers | None | Slow Falling caps the fall; Levitation lifts in place of gravity |
| Gliding's rows | None: they are on the mode | |

The block underfoot slows every mode but Gliding by its speed factor: to 0.4 on soul sand and honey, a mod's block by its own. Soul Speed boots take soul sand's slowdown away. The modifiers are on [Modifiers](../moves/modifiers.md). `es:move_speed` and `es:jump_height_scale` are attributes of the body's **Ability System**: the abilities chapter covers them.

## Changing Settings

| Where | What it changes |
| --- | --- |
| The prefab, in the Inspector | Every body built from it, on every side. The usual way |
| A [variant](../../prefabs/nested-prefabs.md#variants) | Single numbers for one kind of body; the rest follow the parent |
| The Simulation's **Runtime** tab | That running copy only. For a body a player steers, make the same change on **Server** and on **This Client** (the choice at the top of **Runtime**): then both sides walk by it and nothing is corrected. A change on one alone makes the two disagree, and the player is corrected. See [Runtime](../../editor/simulation.md#runtime) |
| The prefab, while simulating | Saved, it rebuilds everything made from it at once, see [Changing the Prefab While It Runs](../../editor/simulation.md#changing-the-prefab-while-it-runs) |
| During play | A modifier: settings are never sent or rolled back, a modifier is |
| From Java | `settings()`, see [Settings and Rows](../java/movement.md#settings-and-rows) |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/settings-live.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/settings-live.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/settings-live.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/settings-live.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Simulating <code>my_character</code>: <b>Acceleration</b> set from 55 to 2 on the <b>Server</b> copy and then on <b>This Client</b> in <b>Runtime</b>, and the walk now takes two seconds to get going. Stopping is <b>Braking</b>'s, so it stays quick. <b>Stop</b> drops the change: the prefab still says 55.</figcaption>
</figure>

<!-- check: a change on one copy alone was not tried in game; the line above about corrections for it is from the code -->


## Recipes

| You want | Change |
| --- | --- |
| A heavy body, slow to start and stop | **Acceleration** 15, **Braking** 10 |
| Snappy control, steering in the air as on the ground | **Acceleration** 200, **Braking** 200, **Air Control** 1 |
| No steering at all once in the air | **Air Control** 0 |
| A quicker walk without a quicker sprint | **Walk Speed** up, **Sprint Multiplier** down to match |
| A body that floats in water | **Sink Speed** 0 |
| A body that can never climb out of water | **Out of Water Speed** 0 |
| Faster creative flight | **Flight Speed** up; **Flight Drag** up as well for a sharper stop |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A slowed body still falls as fast | A slow does not change gravity or **Terminal Velocity**. In the air it lowers only the speed **Air Control** steers toward |
| The body never lands, never leaves water | **Ground Mode** or **Air Mode** names a mode the body does not have |
| Glide numbers ignore a slow | They are Gliding's own rows; no modifier reaches them |
| A setting changed on the running copy makes the player jitter | It was changed on one side only. Change the prefab, or use a modifier |
