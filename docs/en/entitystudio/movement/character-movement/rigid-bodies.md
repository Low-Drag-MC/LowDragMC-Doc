# Rigid Bodies

Crates, planks, lids and ragdolls are bodies of the world's physics: prefabs with a **Rigid Body** and colliders. **Character Movement**'s **Rigid Bodies** row says what a character is to them: something they stop, something that shoves them as a Minecraft mob does, or a rigid body itself. How to build the bodies is the physics chapter's subject.

## The Three Settings

| **Rigid Bodies** | The character | Crates and planks | In multiplayer | Use it for |
| --- | --- | --- | --- | --- |
| **Walls (default)** | Stopped by them as by walls and floors; carried when it stands on a moving one | Feel nothing: it puts no force into them | A crate stops the body in the same place on the server and on the player's game: no corrections | Most characters |
| **Pushes (as a vanilla entity)** | Pushes them with its box, as a Minecraft mob does, and its weight presses on the one it stands on | Slide when walked into; a plank tips under it | Each side has its own physics. A body only the server moves (an AI, a boss) pushes as a mob does; a player's body is corrected wherever a push comes out otherwise on the server | Mobs and bosses that should shove props aside |
| **Physics backend (a rigid body)** | Is a rigid body itself, moved by the physics | Pushed, weighed down, kicked off when it jumps from them | The player's game works out the body and the bodies round it ahead of the server, and runs the physics again where the server disagrees | A player who should push crates, rock planks and feel the props under their feet |

<!-- media: video, rigid-bodies, in game about 30 s, my_character in front of three crate prefabs and a plank laid across a block: Walls, walk into a crate and stop; switch to Pushes, walk on and the crate slides ahead; switch to Physics backend, the crate is knocked over; walk up onto the plank, which tips under the body -->

## How the Physics Backend Moves a Body

The movement modes stay the same; what they ask for is handed to the physics.

| | |
| --- | --- |
| On the ground | A joint drives the body across what it stands on toward the velocity the mode wants, with no more force than reaches it within the tick. A spring holds it at its step height above the ground and presses down on what it stands on |
| In any other mode | Its velocity is the one the mode asks for |
| Leaving the ground | An impulse goes into what it leaves: a jump off a plank kicks the plank |
| What it stands on | Carries it and turns it, through the joints. It has no platform of its own: **Get Movement Base** gives none and **On Based Movement Applied** is not raised |
| Its shape | A capsule as wide and as tall as its box, floating at its step height; made again when the box changes, as in a crouch |
| Its mass | The entity's; a crouch does not make it lighter |
| Slopes | Stands on ground up to 45° |

| Limit | |
| --- | --- |
| Where it runs | On the server and on the game of the player steering the body. Every other player sees the server's frames |
| Riding | While the body rides something, it is no rigid body: its vehicle moves it |
| Tiny boxes | A box narrower than 0.05 or lower than 0.1 blocks stays with the ordinary movement |

## Rows on Other Components

| Row | On | What it does here |
| --- | --- | --- |
| **Physics Collision** | **Body Shape** | Off: the character and the rigid bodies pass through each other, whatever **Rigid Bodies** says. What a game does when the character's ragdoll takes over. See [Body Shape](./body-shape.md) |
| **Can Character Step Up On** | **Body Shape** | Whether other bodies may step up onto this character's own parts |
| **Can Character Step Up On** | A crate's **Collider** | **Yes** (the collider's default): a crate lower than the step height is stepped onto like a slab. **No**: it stops the character, or with **Pushes** is pushed along. Set **No** on a low crate meant to be pushed |

Standing on a moving rigid body, a lift or a deck, is covered on [Platforms, Gravity and Up](./platforms-and-gravity.md).

## Example: Three Crates

A crate: a prefab with a **Rigid Body** on its root object and a box **Collider** on the **Physics Actor** preset under it. Placed in the world, it falls, lands, and stops creatures and players like a wall.

1. Put three crates in front of you, and a plank across a block.
2. Wearing `my_character`, walk into a crate: it stops you.
3. In `my_character`'s **Character Movement**, set **Rigid Bodies** to **Pushes (as a vanilla entity)**, save, run `/es reload` (see [After You Change a Prefab](../../prefabs/in-the-world.md#after-you-change-a-prefab)), and walk into a crate again: it slides ahead of you.
4. Set **Physics backend (a rigid body)**, save, `/es reload`, and run into one: it tips over. Walk onto the plank: it rocks under your weight.

<!-- check: verify in game the three steps above, and whether a crate whose collider keeps Can Character Step Up On at Yes is stepped onto rather than pushed with Pushes -->

Also in a [simulation](../../editor/simulation.md): save, and it reloads at once.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The character walks through crates | **Physics Collision** is off on its **Body Shape**; or the crate's collider is on a preset with no physics (**Hurt Box**, **Trigger**), so the crate has no body |
| A player pushing crates is pulled back in multiplayer | **Pushes** on a player's body: each side pushes the crate its own way. Use **Physics backend** for a player, or **Walls** |
| The character climbs a low crate instead of pushing it | The crate's collider says **Yes** to **Can Character Step Up On** |
| The physics stops while riding | Expected: a body that rides is moved by its vehicle |
| **Get Movement Base** says none on a moving deck | **Physics backend**: the physics carries the body, not the movement |
