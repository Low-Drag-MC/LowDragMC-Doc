# Components

Every built-in component, by its category in **Add Component**. **1** marks those an object can have only one of. The text is the component's own description, the one **Add Component** shows; hover a component's name in the Inspector to read it there.

## Rendering

| Component | 1 | Does |
| --- | --- | --- |
| Skinned Mesh Renderer | ✔ | Draws a model that bends with its bones, such as a character's body posed by animation |
| Mesh Renderer | ✔ | Draws a rigid mesh at its object, moving with whatever the object is parented to, such as a bone |
| Item Renderer | | Draws one item you pick, saved in the prefab, at its object, the way Minecraft draws items |
| Inventory Renderer | | Draws whatever the wearer has in one slot, a hand, an armour slot or its inventory, at its object |
| Block Renderer | | Draws one block state, turned the way you choose, centred on its object and one block across |
| Player Skin | ✔ | Shows or hides parts of a player model to match the wearer's skin: arm width, second layer, invisibility. See [The Built-in Player](./built-in-player.md#player-skin) |
| World UI | | Shows an interface in the world at its object, such as a health bar, a name plate or a sign |
| HUD | | Shows an interface over the game, on the screen of whoever looks through this body |
| Camera | ✔ | The lens you look through while looking through this prefab: where it is, where it points, its field of view and roll |
| Spring Arm | ✔ | An arm reaching back from the body that follows the view, shortens against walls and carries the Camera |
| Light | | A light at its object |
| Photon FX Player | | Plays a Photon FX at its object, attached to it or left where it was spawned. Clients only |

## Animation

| Component | 1 | Does |
| --- | --- | --- |
| Animation | | Plays one animation clip on a model's skeleton, with no graph to author |
| Animation Blueprint | ✔ | Runs an Animation Blueprint on a skeleton: its states, blends and montages make the pose the model is drawn in. See [Animation](../animation/index.md) |
| Physical Animation | | Pulls a pose source's simulating bodies toward the animation, so a flung limb or a ragdoll still tries to hold its pose |

An object has one animation source: **Animation** or **Animation Blueprint**, not both.

## Movement

| Component | 1 | Does |
| --- | --- | --- |
| Character Movement | ✔ | Moves the entity with its own walking, falling, swimming, climbing, flying and gliding, in place of vanilla movement |
| Body Shape | ✔ | Sets the size of the entity's own box, per stance: what Minecraft moves, pushes and sees out of |
| Temporary Mover | ✔ | Lent to a body with no mover of its own so a move such as a knock-up can move it, then taken away again. Added automatically |
| Radial Force | | Pushes or pulls everything within a radius: steadily while enabled, or in one shove |

## Collision

| Component | 1 | Does |
| --- | --- | --- |
| Collider | | A box, sphere or capsule that attacks, triggers and traces find. Comes as **Hurt Box**, **Shield**, **Attack Volume** and **Trigger** |
| Rigid Body | ✔ | Makes its object a body of the world's physics, shaped by the colliders under it: it falls, tumbles and is pushed |
| Physics Constraint | | Joins two rigid bodies, or one to the world, with limits, drives and a breaking point |

## Control

| Component | 1 | Does |
| --- | --- | --- |
| Player Input | ✔ | Lets the person at the keyboard steer this body. Adds **Input Context** and **Controller** too |
| Input Context | | Makes a set of key bindings live while this prefab is on the player, and takes them away when it comes off |
| Controller | ✔ | Holds where the body is aimed, and the input locks that stop it walking or turning its view |
| Walk Forward | | Walks its body straight ahead at a fixed speed, with no player or AI steering it |
| AI Controller | ✔ | An AI steering this body: it asks for moves, chooses what to look at, and is told when each move ends. Adds **Path Following** and **Nav Mover** too |
| Path Following | ✔ | Finds and follows the path for each move an AI Controller asks for, and reports how each move ended |
| Nav Mover | ✔ | Turns the path being followed into the mover's input each tick |
| Nav Invoker | | Has navigation built round this body so AI coming to it can find paths |
| Nav Link | | Adds ways the ground does not give, such as across a gap or down a high ledge |
| Nav Modifier | | Changes the navigation area of the ground round its body |
| AI Perception | ✔ | Gives a body senses such as sight, hearing and damage, and tells its scripts what it perceives and forgets |
| AI Perception Stimuli Source | ✔ | Makes its body a source of the senses it lists, so AI Perception can perceive it |
| State Tree | | Runs a State Tree asset on its body, on the server by default: AI behaviour, or any logic made of states |
| Script | | Runs a Script asset on the object: Begin Play, End Play and Tick, plus entries for events, input and remote calls |

## Gameplay

| Component | 1 | Does |
| --- | --- | --- |
| Ability System | ✔ | Holds a body's gameplay state: its tags, attributes, active effects and granted abilities, all decided by the server |
| Boss Bar | | Puts Minecraft's boss bar on the screens of those who see this body, filled by its health or any attribute |
| Sequence Player | | Plays a sequence: a cutscene, a camera move, a finisher |
| Motion Warping | ✔ | Holds the named targets that a montage's root motion bends toward, so a lunge or a leap lands where it should |
| World Reticle | ✔ | Makes a prefab a reticle: the marker put where the aiming player's aim lands |
| Single Line Trace Target Actor | ✔ | Lets an ability target whatever the player aims at |
| Ground Trace Target Actor | ✔ | Lets an ability pick a spot on the ground where the player aims |
| Radius Target Actor | ✔ | Lets an ability take every living body within a radius of a point |

Which side of the game each one runs on is in [Objects and Components](./objects-and-components.md#server-and-client).
