# Vanilla or ES Movement

A prefab is worn either over Minecraft's movement or in place of it. This page helps you pick one for your character, and lists what stays as in Minecraft once ES moves a player, and what does not.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/vanilla-vs-es.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/vanilla-vs-es.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/vanilla-vs-es.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/vanilla-vs-es.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The same stairs climbed twice with <b>F3 + E</b> on: <code>my_first_entity</code> worn as Skin, with no Character Movement card, then <code>my_character</code> worn as Replace, whose Character Movement card appears on the right.</figcaption>
</figure>

## Three Ways to Wear It

| **Worn As** | `[how]` | The entity's own model | Who moves it | Use it for |
| --- | --- | --- | --- | --- |
| **Skin** | `skin` | Hidden | Minecraft, as always | A new look on a player or a mob that behaves exactly as before. The built-in player, `es:player`, is worn this way |
| **Replace** | `replace` | Hidden | The prefab's **Character Movement** | A character of your own: its own speeds, a double jump, prone, a camera, moves and montages that carry the body |
| **Moves Only** | `control` | Still drawn, its legs swinging as it walks | The prefab's **Character Movement** | ES's movement with the vanilla model, or with only a few parts of your own on top |

A hidden model takes its armour and held items with it: a prefab worn as Skin or Replace draws those itself if it wants them. The name tag still shows. **Additive** and **Logic**, the two other ways, and the switches all five are made of, are on [How It Is Worn](../prefabs/in-the-world.md#how-it-is-worn).

| You want | Wear it |
| --- | --- |
| A model and an animation blueprint, and Minecraft's movement unchanged | **Skin**, with the blueprint's **Vanilla Player** update, see [Java Updates](../animation/animation-blueprint/java-updates.md#vanilla-player) |
| Your own speeds, jumps, stances or turning | **Replace** |
| A dash or a lunge carried by a montage | **Replace** or **Moves Only**: a montage's travel moves the body through its **Character Movement**, see [Montage Root Motion](../animation/montages/root-motion.md) |
| A shoulder camera only | Either: a **Spring Arm** follows the view on a Skin too, see [Camera](./camera/index.md#which-camera-is-used) |

Wearing a prefab with movement as **Skin** leaves its **Character Movement** doing nothing: Minecraft moves the body, and **Get Owning Movement** in its blueprint finds nothing.

## What Stays as in Minecraft

Once ES moves a player, these behave as a player in Minecraft does:

| | With ES's movement |
| --- | --- |
| Sprinting | **Ctrl**, or **W** tapped twice, starts it. It cannot start with three drumsticks of food or fewer, while using an item, while blind, with an elytra open, or crouched. It goes on after Ctrl is let go, and ends when you stop, run head-on into a wall, run out of food, come up out of water, or land a hit while sprinting. Crouching does not end a sprint already going |
| Ladders, vines, scaffolding | Walk into one, or hold **Space**, to climb. Crouch to hold still; on scaffolding, crouching lets you down instead. An open trapdoor over a ladder climbs like a ladder |
| Elytra | Opened as in Minecraft, by jumping in the air with one on; steered by looking, not by W A S D; worn down as it flies. With **Air Jumps** left, a press in the air is an air jump: the press after the last one opens the elytra |
| Potions | Speed and Slowness change the walk; Slow Falling caps the fall; Levitation lifts. Dolphin's Grace and Depth Strider speed up swimming. Blindness stops a sprint from starting |
| Slow blocks | Soul sand and honey slow the walk, and so does a mod's block that slows; Soul Speed takes soul sand's slowdown away. Cobwebs, sweet berry bushes and powder snow hold the body |
| Jumping | Jump Boost, the jump strength attribute and honey change the jump's height as in Minecraft. A sprinting jump pushes the body forward. Other mods hear the jump as a player's. How far a jump carries is not Minecraft's, see below |
| Knockback and explosions | They reach the body, and so do fireworks, water currents, bubble columns and other entities shoving it. Knockback resistance still lowers them. **Pushed By The World**, on **Character Movement** and on by default, switches all of them off |
| Fall damage | Taken on landing as in Minecraft. Climbing and creative flight clear the fall; a glide sinking slower than 10 blocks a second lands safely, a faster one hurts |
| The vanilla flags | Sneaking, swimming, sprinting and flying are written back onto the player every tick, so Minecraft and other mods read them as usual: fall damage, the flying speed, a crouching player's name tag |
| Crouching at an edge | Stops you at the drop, as sneaking does |
| Hunger and statistics | Walking, sprinting, swimming and jumping make you hungry and count toward the statistics and advancements as before |
| Riding | In a boat or a minecart or on a horse, the vehicle moves you, as in Minecraft |

## What Is Different

| | With ES's movement | Why |
| --- | --- | --- |
| Creative flight | Only through the prefab's script: a **Toggle Flight** request to take off, **Jump** and **Descend** to go up and down. Minecraft's double tap on Space, and its Space and Shift in flight, are switched off for a body ES moves. **Default Controls** binds **Toggle Flight** to a double tap on Space, and [Your First Character](./first-character.md#_3-write-the-controls) writes the three | A body flies because its prefab says it can, not because it is a player. The game mode still decides whether flight is allowed: a double tap where it is not does nothing, and is not remembered for later |
| Jump distance | With the default settings, jumps carry further than Minecraft's and do not grow. A single sprinting jump covers 4.00 blocks (Minecraft 3.63); sprinting jumps one after another stay at 4.00, where Minecraft's grow to 4.28. A walking jump covers 2.59 blocks (Minecraft 2.04); walking off a 3-block ledge, the body lands 2.16 blocks out (Minecraft 1.49). Holding **Space** does not jump again on landing: each jump is a new press. See [How Far](./character-movement/stances-and-jumps.md#how-far) | In the air the body keeps steering toward its walking or sprinting pace (**Air Control** on **Falling Settings**) instead of following Minecraft's own air movement. The jump goes when the key goes down |
| Swimming | **Jump** swims up, **Descend** down; with neither held the body sinks slowly (**Sink Speed**, 0.6 blocks a second). Once the water covers more than **Swim Depth** of the body (0.6 blocks) it is in **Swimming**, upright, as a player wading or treading water is. It lies flat, with the 0.6 high swimming box and Minecraft's swimming pose, only while it sprints with its head under water, as in Minecraft | Up and down are asked for, not worked out from floating |
| Run particles | The dust at the feet comes from how fast the body actually goes: from 0.9 of the sprint it could do right now (**Run Particle Speed**), not from the sprint flag. That sprint counts what speeds or slows the body: a walk under Speed raises none, a sprint slowed by soul sand or a modifier still does. None while sprinting into a wall; some on a dash a montage carries. **Run Particles** off: none | A sprint flag stays up where the body is not going anywhere |
| Gliding | The body really pitches nose down and up with the glide: every player sees it, and an animation blueprint reads it (**Get Actor Pitch**) | Minecraft only tilts the drawn model |
| Fireworks, currents, blows | Decided by the server and put on your movement a moment later, on the same tick on both sides, so there is no correction. A rocket's boost or a current is felt slightly late. Bubble columns and slime blocks, met during the body's own move, act at once | Only the server has the world as it is; a push your game worked out from what it sees would be one the server never made |
| Facing | In third person the body turns to face the way it walks (**Orient To Movement (Third Person)** on **Player Input**); in first person it faces where you look | Set on **Player Input**, see [Turning](./character-movement/turning.md) |
| Ice and slippery blocks | Slippery by ES's own grip rule: the body takes longer to speed up and to stop, close to Minecraft's feel without matching it tick for tick. How slippery a block is, a mod's block included, is read as Minecraft reads it | |
| Where you are | Your game moves you at once, the server moves you too from the same keys, and its answer wins: your game no longer reports a position of its own. Where they disagree you are corrected | See [Two Sides](./index.md#two-sides) |


::: tip Fly in creative
A prefab worn as **Replace** with no **Toggle Flight** entry cannot fly, even in creative. If your character should not fly, that is all it takes; if it should, see [Your First Character](./first-character.md#_3-write-the-controls).
:::

## Going Back to Minecraft's Movement

| Do | And |
| --- | --- |
| `/es unmount @s body` | The prefab comes off: your own model, Minecraft's movement |
| Switch **Character Movement** off on its bar | The body goes back to Minecraft's movement; it is not left frozen. Switch it on again to take it back |
| Wear it as **Skin** | Its look stays; Minecraft moves you |

## Who Is Moving This Body

<figure><img src="/assets/entitystudio/movement/es-status.webp" alt="The chat after /es status wearing my_character as Replace: 'body' replace -> es:my_character, 29 objects and 10 components, mover character_movement (es:walking, 0.00 b/s), producer player_input, facing body 0.0, look 0.0, facing the travel in third person, the camera in first, driving this entity: true"><figcaption><code>/es status</code> wearing <code>my_character</code> as Replace: its mover with the id of its mode, <code>es:walking</code>, what steers it, which way it faces, and <code>driving this entity: true</code>.</figcaption></figure>

| Ask | Shows |
| --- | --- |
| `/es status` | Each prefab you wear: its name, how it is worn and the prefab. Under it, its mover (the component, the id of the mode it is in, such as `es:walking`, and its speed), what steers it (`player_input`), which way the body and the look point and which of the two it faces (both rules, `the travel in third person, the camera in first`, when **Player Input** turns the body differently in the two perspectives), and, for a prefab worn to move you, `driving this entity: true` when its movement is the one moving you |
| **F3 + E** | The summary of the ES entity you are, component by component, see [Debugger](../editor/debugger.md#f3-e) |

No `driving this entity` line, or `false`, means Minecraft moves you: the prefab is worn as Skin, or its **Character Movement** is switched off. A mover listed under a Skin prefab is there, but moves nothing.
