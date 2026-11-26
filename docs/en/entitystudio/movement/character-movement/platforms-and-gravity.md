# Platforms, Gravity and Up

A body with **Character Movement** rides what it stands on (a boat, a minecart, a moving rigid body) with nothing to set up. Its gravity and its up can be changed from a script, which is how a body walks on a wall. This page covers both: what counts as a platform and what it does to a body, where gravity comes from, and what changes when a body's up turns.

## Platforms

### What Counts

| Platform | Examples | Notes |
| --- | --- | --- |
| An entity that can be collided with | Boats, minecarts, shulkers | Most mobs are not: they cannot be collided with. Minecraft itself carries nothing (a boat slides out from under a player standing on it); ES does |
| A rigid body | A prefab's crate, lift or deck: a **Rigid Body** with colliders | The body on a prefab's root object is the server's and the same on every game. A rigid body on any other object of a prefab is a part of that entity: **Get Movement Base Part** tells the parts apart |

A platform is looked for only under a body standing on something, along the body's own down: a body on a wall stands on what is on the wall.

### What It Does

| When | The body |
| --- | --- |
| Standing on it | Is carried along, swept so that a wall stops the carry. Its own walk is added on top. To Minecraft it stands on the ground the whole time, and the carry is not walked: no footsteps, no view bobbing, and a body standing still on a sailing boat is drawn standing: the **Vanilla Player** update of an animation blueprint reads it as standing, and Minecraft's own model does not walk in place <!-- check: the vanilla model's legs resting while carried is in master's working tree, not yet committed, at the time of writing --> |
| It turns | The body's facing turns with it, unless **Ignore Base Rotation**, and so does the last direction it was pushed (**Finish Turns**). Its momentum does not turn: a body running across a turning deck keeps running the way it was going |
| Walking or jumping off | Keeps the platform's velocity where it stood, the swing of a turning platform included |
| In the air off it | Is no longer carried, but is still measured against it while it falls, up to 16 blocks from where it left: a jump on a moving deck that lands on it again is not corrected |
| The platform moved after the body's tick (a rigid body, an entity that ticks later) | Is carried again once the level has ticked, unless **Supports Based Movement** is off |

With **Rigid Bodies** set to **Physics backend (a rigid body)**, the physics carries the body instead, and it has no platform of its own as far as the nodes below are concerned, see [Rigid Bodies](./rigid-bodies.md).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/moving-platform.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/moving-platform.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/moving-platform.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/moving-platform.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> standing on a boat that moves along a channel: carried with it, turned with it at the bend, and still moving with it in the air after a jump to the bank.</figcaption>
</figure>

### The Settings

| Setting | Where | Default | What it does |
| --- | --- | --- | --- |
| **Supports Based Movement** | **Character Movement** | On | Carries the body again after the level has ticked. Off, a platform that moves after the body's own tick leaves the body a tick behind it, and **On Based Movement Applied** is never raised; the carry at the start of each tick still happens. Off suits a crowd of bodies that never stand on anything that moves |
| **Ignore Base Rotation** | **Character Movement Settings** | Off | On: a turning platform leaves the body's facing alone (it is still carried round the circle). For a body whose facing has another owner: a boss that always looks at the player, a turret |
| **Base Relative Movement** | **Player Input** | On | Says where the body is asked to go relative to the platform rather than the world. A request is worked out again later, on the server and on every replay; relative to the platform it means the same then. Off, a platform that turned in between carries a "walk that way" off at an angle |
| **Can Character Step Up On** | **Body Shape** | **No** | Whether other bodies may step up onto this body's parts, see [Body Shape](./body-shape.md) |

### Example: Standing on a Boat

Nothing to add to `my_character`. Put a boat on a stream of flowing water, stand on top of it and let it drift: the body goes with it and turns with it at the bends. Jump off to the side, and the body flies on at the boat's speed.

<!-- check: carrying, turning and the jump off were seen in game with a boat moved along a still channel (a boat drifting on flowing water was not tried) -->


### In Scripts

| Node | What it gives |
| --- | --- |
| **Get Movement Base** | What the body stands on and is carried by. None on plain ground and in the air: after a jump off a platform, none until it lands |
| **Get Movement Base Part** | Which part of it: −1 for the whole, or with none |
| **Get Movement Base Velocity** (on the movement) | How fast the platform moves where the body stands, its turn included: what a jump off takes with it |
| **Get World Velocity** | The body's own velocity plus the platform's: what a shot leading a target on a moving deck aims by. **Get Velocity** leaves the platform out |
| **Is A Dynamic Base**, **Is Base Simulating Physics** | Whether a platform can move (every platform here can), and whether the physics moves it |
| **Get Movement Base Transform** | Where a platform is and how it is turned |
| **Get Movement Base Velocity** (of a base), **Get Movement Base Velocity At Point** | How fast a platform moves at its own origin, or at a world point on it |
| **Get Movement Base Entity**, **Get Movement Base Kind** | The entity a platform is (none for a rigid body), and its kind: `es:entity` or `minebox3d:body` |
| **Transform Based Location To World**, **Transform World Location To Based**, and the same for **Direction** and **Rotator** | Positions, directions and rotations taken onto a platform and back |

Two nodes are called **Get Movement Base Velocity**: the movement's own (for the point the body stands on) and one that takes a base pin (for the platform's origin).

For keeping something in step with what the body rides, use the event **On Based Movement Applied**, see [Tags and Events](../moves/tags-and-events.md#on-based-movement-applied).

## Gravity

### Where It Comes From

| Source | Effect on the body |
| --- | --- |
| Minecraft's **Gravity** attribute | The world's pull for a living body: 0.08, a player's, is 32 blocks per second squared |
| Minecraft's NoGravity | No pull |
| **Slow Falling** | Caps the fall, and goes on capping it under an override |
| **Levitation** | Lifts the body, through the rule of the same name, see [Movement Modes](./modes.md) |
| An override from a script | Replaces the world's pull outright, its direction included: the **Gravity** attribute and NoGravity stop counting. Zero is a legal override: no gravity |

There are no gravity zones or volumes: a body's gravity changes only when a script (or Java) changes it.

::: info `/es gravity` is Minecraft's NoGravity
`/es gravity false` turns on Minecraft's NoGravity for the nearest entity placed with `/es spawn` (not `/es spawn alive`), within 256 blocks; `true` turns it off again. It does not set the override, and does nothing to a player.
:::

### Changing It

The nodes are on [Instant Effects](../moves/instant-effects.md#gravity-and-up):

| To | Use | On |
| --- | --- | --- |
| Turn a player's body, the same on the server and on their game | **Schedule Instant Movement Effect As Authority** with **Set Gravity Effect** or **Set Up Direction Effect** | The server. It lands **Event Scheduling Min Delay** (0.3 s) after the server's tick, on the same tick on both sides, with no correction |
| Change a body the server alone moves (a mob) | **Set Gravity Override** / **Set Up Direction Override** | The server, next tick |
| Read it | **Get Gravity Acceleration**, **Get Up Direction** | Anywhere |

Both effects start with their override off: tick **Override Gravity** or **Override Up Direction**, see [Set Gravity Effect](../moves/instant-effects.md#set-gravity-effect).

## Up

A body's up is, in order: its up override; else the opposite of an overriding gravity; else the world's up. So turning the gravity turns the body with it, and an up override is for a body whose up should differ from its pull.

::: warning Only the part of gravity along the body's down pulls it
Turned with **Set Up Direction Effect** alone, a body whose up points sideways still has the world's gravity, straight down, and none of it lies along its new down: it does not fall onto its new floor. To stand a body on a wall, turn its **gravity** toward the wall; the up follows.
:::

<!-- check: verify in game that an up override of (1, 0, 0) with the world's gravity leaves the body without a pull toward the wall (MoveEnv.resolveGravity takes only the gravity along -up) -->

### What Turns With It

| | |
| --- | --- |
| The box | Stands along the up: feet on the wall, head away from it |
| Walking, jumping, stepping | In the body's own frame: forward on a wall is forward along the wall, a jump goes away from it |
| The eyes and the look | Up the body's up: looking "up" from a wall looks away from it |
| The drawing | Turns over smoothly in **Up Blend Time** (on **Character Movement**, default 0.5 s, 0 to 5) for a quarter turn or more, a smaller turn in its share of it. Drawing only: the movement turned on the tick the change landed |
| The camera | Turns over with the body, by the shortest way round |
| The mouse | Turns about the new up, and Minecraft's limit of 90° up or down is measured against it |

## Example: Walking on a Wall

Pressing **G** pulls `my_character` toward a wall east of it, so it lands on the wall and walks along it; pressing **G** again gives the world's gravity back. The key asks the server, and the server schedules the change **Event Scheduling Min Delay** (0.3 s) ahead, so the player's game makes it on the same tick as the server: a fraction of a second after the press, never pulled back.

1. A new Input Action `my_wall`: **Digital (Bool)**, trigger **Pressed**. Bind it to the raw key `key.keyboard.g` in your context `my_keys`, see [Your Own Keys](../input/input-contexts.md#your-own-keys).
2. In `my_controls`, a Boolean variable `on_wall`, and an **Input Action** entry for `my_wall`: **Triggered** → **Call Server RPC** `wall`.
3. A **Server RPC** entry `wall` → **Branch** on `on_wall`:
   - **False** → **Schedule Instant Movement Effect As Authority**, **Instant Movement Effect** **Set Gravity Effect**, **Override Gravity** on, **Gravity Acceleration** (32, 0, 0) → set `on_wall` to true.
   - **True** → **Schedule Instant Movement Effect As Authority**, **Set Gravity Effect**, **Override Gravity** off → set `on_wall` to false.
4. Stand two blocks west of a wall at least five blocks high, and press **G**.

A moment later (4 ticks, 0.2 s, after the press in singleplayer) the body falls sideways onto the wall, its up turns to (−1, 0, 0), and the camera turns over with it in half a second. **W** walks along the wall. To come down, **Space** jumps away from the wall, and **G** in the air gives the world's gravity back: the body turns upright and lands beside the wall. For a wall in another direction, point **Gravity Acceleration** at it: (0, 0, 32) for a wall to the south.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/wall-walk.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/wall-walk.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/wall-walk.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/wall-walk.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Two blocks west of a five-block wall: G, and a moment later the body falls sideways onto the wall and the camera turns over; W walks along it; Space jumps off, G in the air, and the body turns upright and lands. No correction from start to end.</figcaption>
</figure>

| Measured (singleplayer) | |
| --- | --- |
| Press to change | 4 ticks (0.2 s) on the player's game, the same tick on the server: the change is scheduled 0.3 s ahead of the server's tick for the body, which runs behind the player's own |
| Corrections | None, onto the wall or off it |
| `on_wall` | Kept between the two presses: the second **G** took the **True** branch |

::: warning Jump off before giving the gravity back
The body turns upright where its feet are. Pressed while standing on the wall, **G** stands the box up with its feet at the wall's face, so half of it is inside the wall, and the camera behind with it.
:::

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The body turns but floats, or slides off the wall | Only the up was changed: turn the gravity |
| Nothing happens | **Override Gravity** / **Override Up Direction** left off; or **Schedule … As Authority** called on the player's game, where it does nothing and the log says so once |
| The player is pulled back after the change | **Set Gravity Override** / **Set Up Direction Override** ran on the player's game only |
| The player snaps a moment after the change | It was queued on the server without **As Authority**: the player's game was corrected into it |
| The facing spins with the boat | Expected: **Ignore Base Rotation** on keeps it |
| Walking on a turning platform goes off at an angle | **Base Relative Movement** is off on **Player Input** |
| The body lags a tick behind a rigid-body lift | **Supports Based Movement** is off |
| `/es gravity false` does nothing to the player | It sets Minecraft's NoGravity on the nearest ES entity, not on you |
