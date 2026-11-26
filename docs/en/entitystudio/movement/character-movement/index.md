# Character Movement

**Character Movement** is the component that moves a body in place of Minecraft. Each tick it takes what was asked of the body, picks one of its six movement modes, works out the step, and moves the body's box through the world. This section covers the component, its modes and the rules between them, its settings, jumps and stances, turning, the body's box, platforms and gravity, rigid bodies, and debugging.

<figure>
<img src="/assets/entitystudio/movement/character-movement-inspector.webp" alt="Character Movement in the Inspector of my_character's root object, its four parts numbered">
<figcaption>Character Movement on <code>my_character</code>'s root: 1 its own rows, 2 a settings group (<b>Character Movement Settings</b>), 3 a mode group (<b>Walking</b>), 4 <b>Transitions</b>. The other settings and mode groups are folded here to fit.</figcaption>
</figure>

## What It Does Each Tick

| # | Step | Read |
| --- | --- | --- |
| 1 | Takes the tick's request: the push, the buttons (**Jump**, **Crouch**, **Sprint**…), where the player looks | [Input in Scripts](../input/input-in-scripts.md) |
| 2 | Asks the running mode's rules whether to change mode: water deep enough means **Swimming**, nothing underfoot means **Falling** | [Movement Modes](./modes.md) |
| 3 | The mode works out the step, a velocity and a turn, from the request and the settings | [Movement Modes](./modes.md), [Settings](./settings.md) |
| 4 | Layered moves (a launch, a knockback, a montage's travel) and modifiers (a slow) mix in | [Moves from Scripts](../moves/index.md) |
| 5 | The sweep moves the body's box: stopped by walls, up steps, carried by what it stands on | [Platforms, Gravity and Up](./platforms-and-gravity.md) |

After the tick, the Animation Blueprint reads the result (speed, mode, tags) and the camera follows the body. The full order inside one tick, with instant effects and the finish velocity, is on [One Tick](../moves/index.md#one-tick).

It steers nothing on its own. Something else on the prefab says where to go each tick:

| Steered by | For |
| --- | --- |
| **Player Input** | A body a player steers, see [Input](../input/index.md) |
| **AI Controller** | A creature that finds its own way (the AI chapter) |
| **Walk Forward** | A body that only walks straight ahead at a fixed speed: a test dummy, a moving prop |

With nothing steering it, the body still falls and can be pushed, but never walks anywhere.

## Modes and Rules

A **movement mode** is one way of moving, with its own physics: walking on a floor, falling under gravity, swimming. A **rule** (the Inspector calls them **Transitions**) moves the body from one mode to another. Each mode carries the rules that may pull a body out of it, and asks them, in order, before it moves.

```mermaid
flowchart LR
    W["Walking"] --> F["Falling"]
    F --> W
    W --> S["Swimming"]
    F --> S
    S --> F
    W --> C["Climbing"]
    F --> C
    C --> F
    W --> FL["Flying"]
    F --> FL
    FL --> W
    FL --> F
    F --> G["Gliding"]
    G --> W
    G --> F
```

| Mode | The body is |
| --- | --- |
| **Walking** | On the ground |
| **Falling** | In the air under gravity: a jump, a fall, levitation |
| **Swimming** | In water or lava deep enough |
| **Climbing** | Inside a ladder, a vine or scaffolding |
| **Flying** | In creative flight, switched on with **Toggle Flight** |
| **Gliding** | On an open elytra |

The picture shows the main ways; a few more go straight across (a glide into water is a swim). Every mode, every rule and the order they are asked in are on [Movement Modes](./modes.md).

## Three Kinds of Data

| Kind | Is | Example | Where in the Inspector |
| --- | --- | --- | --- |
| **Settings** | Numbers several modes share, in named bundles | **Walk Speed** is read by walking and by falling's air control | One group per bundle: [Settings](./settings.md) |
| A mode's own rows | What belongs to one mode only. Only **Gliding** has numbers; every mode has its **Gameplay Tags**, and **Walking** its **Turn Generator** | **Glide Drag** | One group per mode: [Movement Modes](./modes.md) |
| **Tags** | What the body is doing, as gameplay tags its mode and stance give it | `mover.is_on_ground`, `mover.is_in_air` | Read in scripts and blueprints: [Tags and Events](../moves/tags-and-events.md) |

::: tip Ask by tag, not by mode name
"Is it in the air" is `mover.is_in_air` (or **Is Airborne**), not "is the mode Falling": Flying and Gliding are in the air too, and so is any mode a mod adds later that carries the tag. The same holds for an Animation Blueprint's state machine, see [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads).
:::

## Two Sides

A body a player steers has a copy of Character Movement on the server, one on that player's game, and one on every other player's game.

```mermaid
flowchart LR
    K["Keys"] --> RQ["Request"]
    RQ --> PC["Player's copy moves now"]
    RQ --> UP["Sent to server"]
    UP --> SC["Server's copy moves"]
    SC --> CP["Compared"]
    CP --> CO["Correction"]
    CO --> RP["Player rewinds and replays"]
    SC --> OT["Other players draw it"]
```

| Copy | Does |
| --- | --- |
| The steering player's | Moves the body at once from the player's own request, without waiting for the server |
| The server's | Runs the same request through the same modes. Its answer is the real one |
| A correction | Where the two disagree, the server sends where the body is; the player's game goes back to that tick and replays every request since |
| Every other player's | Works nothing out: it draws the frames the server sends, slightly behind |

A body no player steers (an AI creature, a prop) is moved by the server alone, and every player draws it.

What an author has to keep in mind:

| Rule | Because | Read |
| --- | --- | --- |
| Change a player's movement from the server | The request travels up by itself; a layered move or modifier a script queues does not. Queued on the player's game only, it does nothing | [Which Side Queues It](../moves/index.md#which-side-queues-it) |
| A tag added on one side only does not count | **Add Gameplay Tag** changes that copy alone, and is never sent | [Added Tags](../moves/tags-and-events.md#added-tags) |
| Settings are the prefab's | They are never sent and never rolled back. Changing one on one copy only (in the Simulation's [Runtime](../../editor/simulation.md#runtime) tab on **This Client**, or from Java) makes the two copies move differently. For a change during play, queue a [modifier](../moves/modifiers.md) | [Settings](./settings.md) |
| Many corrections mean the two copies disagree | Something one side knows and the other does not | [Debugging](./debugging.md) |

To see corrections: the Character Movement debugger counts them, and `/es movelog true` writes each one to the log (play, then `/es movelog` prints the count). See [Debugging](./debugging.md).

## Bodies Without Character Movement

| Body | Moved by |
| --- | --- |
| No prefab, or a prefab with no Character Movement | Minecraft |
| A prefab with Character Movement worn without **Moves the Body** (**Skin**, **Additive**) | Minecraft. The component only reads the body |
| A prefab with Character Movement worn as **Replace**, **Moves Only** or **Logic** | Character Movement |
| The same, with the component switched off | Minecraft again: switching it off hands the body back rather than leaving it frozen |

See [How It Is Worn](../../prefabs/in-the-world.md#how-it-is-worn) for the ways to wear a prefab, and [Vanilla or ES Movement](../vanilla-and-es-movement.md) for what changes when ES moves the body.

A layered move that reaches a body Minecraft moves (a knock-up on a zombie) has ES lend the body a **Temporary Mover** for the length of the move; you never add one yourself. See [Bodies Without Character Movement](../moves/index.md#bodies-without-character-movement).

## In This Section

| Page | Covers |
| --- | --- |
| [The Character Movement Component](./component.md) | How the Inspector is laid out, and every row of the component itself |
| [Movement Modes](./modes.md) | The six modes, the ten rules between them, changing mode from a script |
| [Settings](./settings.md) | Every number of every settings bundle, and what changes them while the game runs |
| [Jumps and Stances](./stances-and-jumps.md) | Jump and double jump, crouch, prone, sprint, flight, up and down in water |
| [Turning](./turning.md) | Which way the body faces, and how fast it turns there |
| [Body Shape](./body-shape.md) | The body's box, standing and in each stance |
| [Platforms, Gravity and Up](./platforms-and-gravity.md) | Moving platforms, gravity of your own, walking on walls |
| [Rigid Bodies](./rigid-bodies.md) | Crates and other physics bodies: walls, pushed, or physics itself |
| [Debugging](./debugging.md) | The debugger, the F3+E card, and what each symptom means |

Adding a mode, a rule or a settings bundle of your own takes Java: [Adding to Movement](../java/movement.md#adding-to-movement).
