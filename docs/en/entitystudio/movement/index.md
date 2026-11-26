# Movement, Input and Camera

How a key press becomes a step of the body. An entity with no **Character Movement** is moved by Minecraft, as a prefab worn as **Skin** is. Give its prefab Character Movement and wear it as **Replace**, and ES works out every step itself: walking, falling, swimming, climbing, flying and gliding, the keys that steer it and the camera that follows it.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/overview.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/overview.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/overview.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/overview.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> as this chapter leaves it, behind its shoulder camera: a walk, a sprint, up two one-block steps, up a ladder, into a pool and out at its bank, and the dash on V.</figcaption>
</figure>

## From a Key to a Step

```mermaid
flowchart LR
    K["Key"] --> X["Input Context"]
    X --> A["Input Action"]
    A --> E["Input Action entry"]
    E --> S["Set Movement Input"]
    S --> R["Request"]
    subgraph CM["Character Movement"]
        RU["Rules pick the mode"] --> MO["Mode works out the step"]
        MO --> MI["Moves mix in"]
        MI --> SW["Sweep"]
    end
    R --> RU
    SW --> B["Body"]
    B --> AN["Animation Blueprint reads"]
    B --> CA["Camera follows"]
```

| Part | Is | Read |
| --- | --- | --- |
| Key | A key of the keyboard or the mouse: one of Minecraft's key mappings, which the player can rebind in Controls, or a raw key, which stays where you put it | [Input Contexts](./input/input-contexts.md) |
| **Input Context** | Which keys count right now, and which action each one feeds | [Input Contexts](./input/input-contexts.md) |
| **Input Action** | One thing the player can do, such as Move or Jump, whatever key does it | [Input Actions](./input/input-actions.md) |
| **Input Action** entry | Where a script hears an action, in a Script on the prefab | [Input in Scripts](./input/input-in-scripts.md) |
| **Set Movement Input** | The node that says what the action means: push this way, jump, crouch, sprint | [Input in Scripts](./input/input-in-scripts.md) |
| Request | Everything asked of the body for one tick. It is what travels to the server | [Two Sides](#two-sides) |
| **Character Movement** | The component that moves the body: a table of modes and the rules between them | [Character Movement](./character-movement/index.md) |
| Moves mixing in | Launches, knockbacks, slows, a montage's travel, added by scripts and by the world | [Moves from Scripts](./moves/index.md) |
| Sweep | The body's box moved through the world: stopped by walls, up steps, carried by what it stands on | [Platforms, Gravity and Up](./character-movement/platforms-and-gravity.md) |
| Animation Blueprint | Reads how the body moves (speed, mode, falling) to pick its animation | [Reading the Entity](../animation/animation-blueprint/event-graph.md#reading-the-entity) |
| Camera | Follows the body you look through | [Camera](./camera/index.md) |

Inside one tick there are more steps than this picture shows (instant effects first, modifiers before the mode, the finishing velocity after it): see [One Tick](./moves/index.md#one-tick).

## The Parts

### Input Actions

An **Input Action** is one thing the player can do, named apart from any key: Move, Jump, Sneak. A script listens to the action, never to a key, so the same script works whichever key the player picked, and a weapon prefab can bind its own key to an action the character already knows.

ES ships the actions every character has (**Move**, **Look**, **Jump**, **Sneak**, **Sprint**, **Toggle Flight**) and eight fighting actions (**Attack**, **Heavy Attack**, **Skill**, **Dodge**, **Block**, **Interact**, **Confirm**, **Cancel**). Their ids are `es_move`, `es_jump` and so on. See [Input Actions](./input/input-actions.md).

### Input Contexts

An **Input Context** says which keys feed which actions. It is live while a prefab whose **Input Context** component names it is worn by the player, or while a script adds it. Take the prefab off and its keys go with it.

The built-in **Default Controls** binds movement to W, A, S and D, Jump and Toggle Flight to Space (Toggle Flight on a double tap), Sneak to Shift and Sprint to Ctrl, all through Minecraft's own key mappings. It binds nothing to **Look**, so the mouse turns the view as in Minecraft, and nothing to the fighting actions: which key fights is your game's choice. See [Input Contexts](./input/input-contexts.md).

### Entries and Requests

A key means nothing until a script says so. An **Input Action** entry in a Script runs every frame its action does something, and a **Set Movement Input** node there writes what it means into the request: **Move** this way, **Jump**, **Crouch**.

The request is rebuilt from nothing every tick. A button nobody pressed this tick is up, a push nobody made is zero: you never write what happens when a key is let go. See [Input in Scripts](./input/input-in-scripts.md).

::: warning Player Input alone moves nothing
**Player Input** knows no keys. With no **Input Action** entry listening, it asks the body for nothing and the body stands still. [Your First Character](./first-character.md) writes the five entries that make it walk.
:::

### Character Movement

**Character Movement** is a table of movement modes and the rules for going from one to another. Each tick the rules pick the mode (walking off a ledge is the **Leave Ground** rule, into **Falling**), and the mode works out the step from the request.

| Mode | When |
| --- | --- |
| **Walking** | On the ground |
| **Falling** | In the air, under gravity: a jump, a fall |
| **Swimming** | In water or lava deep enough |
| **Climbing** | On a ladder, a vine or scaffolding |
| **Flying** | Creative flight, switched on by **Toggle Flight** |
| **Gliding** | With an open elytra |

Its numbers start as a vanilla player's: a walk of 4.317 blocks a second, a jump leaving the ground at 8.4, a sprint 1.3 times the walk. See [Character Movement](./character-movement/index.md).

### Camera

What the player sees while looking through the body. Without a **Camera** component it is Minecraft's own view; with a **Spring Arm** and a **Camera** it is a follow camera of your own. A camera lives only on the player's own game: it is never sent anywhere, and it follows the body that player is looking through. See [Camera](./camera/index.md).

## Two Sides

A world runs on a server, even in single player, and each player's game is a client. The body a player steers is moved on both.

```mermaid
flowchart LR
    P["Player's game moves at once"] --> U["Request sent up"]
    U --> S["Server moves it the same way"]
    S --> C["Correction where they differ"]
    C --> RP["Player's game rewinds and replays"]
    S --> O["Other players draw the server's frames"]
```

| Who | Does |
| --- | --- |
| The steering player's game | Reads the keys, builds the request, and moves the body at once, without waiting for the server |
| The server | Gets each tick's request with the look direction, and moves the body by it the same way. Its answer is the real one |
| A correction | Where the two disagree, the server sends where the body is; the player's game goes back to that tick and replays the requests since |
| Every other player's game | Runs no movement for this body: it draws the frames the server sends, slightly behind |

**The request travels to the server by itself. Moves a script queues do not.**

| Thing | Reaches the server |
| --- | --- |
| The request (**Set Movement Input**) | By itself, every tick |
| Which keys were down, and the input's triggers and modifiers | Never: the server only ever sees the request |
| A layered move or modifier queued in an **Input Action** entry | Never: an **Input Action** entry runs on the player's game only. Queue it on the server, see [Which Side Queues It](./moves/index.md#which-side-queues-it) |
| A montage the player plays ahead | Played again by the server under the same prediction key, sent with **Call Server RPC**, see [Example: a Dash](./moves/motion-warping.md#example-a-dash) |
| The camera | Never |

This is why a player's own dash, dodge or lunge is a montage played on both sides, and a knock-up from a hit is a move the server queues: the player's own move must start at once on the player's game, a hit is the server's to decide. The pages under [Moves from Scripts](./moves/index.md) all follow from this rule; prediction itself is covered in the multiplayer chapter.

## One Press, Step by Step

Hold **W**, then press **Space**, on `my_character` from [Your First Character](./first-character.md):

| # | What happens | Where | Read |
| --- | --- | --- | --- |
| 1 | W is held. **Default Controls** feeds it to **Move**, worth (1, 0): X forward, Y to the side | Player's game, every frame | [Input Actions](./input/input-actions.md) |
| 2 | The **Input Action** entry for **Move** fires **Triggered**; **Set Movement Input** writes its **Value** into **Move** | Player's game, every frame | [Input in Scripts](./input/input-in-scripts.md) |
| 3 | The tick's request is taken, with the look direction, and sent up | Player's game, then the server | [Two Sides](#two-sides) |
| 4 | **Walking** speeds the body up toward **Walk Speed**, 4.317 blocks a second, the way the camera looks | Both | [Movement Modes](./character-movement/modes.md) |
| 5 | Space: the **Jump** entry writes **Jump**. The body is on the ground, so it jumps: it is put in **Falling** and leaves the ground at **Jump Speed**, 8.4 blocks a second, keeping its run | Both | [Jumps and Stances](./character-movement/stances-and-jumps.md) |
| 6 | Gravity brings it down; it lands, and is back in **Walking** | Both | [Movement Modes](./character-movement/modes.md) |
| 7 | The Animation Blueprint reads **Is Falling** and plays its jump | Every game that draws the body | [Movement Reads](../animation/animation-blueprint/event-graph.md#movement-reads) |
| 8 | The camera, or the Spring Arm holding it, follows the view | Player's game only | [Spring Arm](./camera/spring-arm.md) |

## Where to Go

| You want | Read |
| --- | --- |
| A character the player steers, from your own model | [Your First Character](./first-character.md) |
| To choose between Minecraft's movement and ES's, and know what changes | [Vanilla or ES Movement](./vanilla-and-es-movement.md) |
| Keys and actions of your own | [Input Actions](./input/input-actions.md), [Input Contexts](./input/input-contexts.md) |
| A hold, a double tap, a combination of keys | [Triggers and Modifiers](./input/triggers-and-modifiers.md) |
| What a key does, in a script | [Input in Scripts](./input/input-in-scripts.md) |
| Walk speed, jump height, every number of the movement | [Settings](./character-movement/settings.md) |
| A double jump, prone, sprint, flight | [Jumps and Stances](./character-movement/stances-and-jumps.md) |
| The body facing its travel, or the camera | [Turning](./character-movement/turning.md) |
| The size of the body's box, standing and crouched | [Body Shape](./character-movement/body-shape.md) |
| Walking on walls, moving platforms, other gravity | [Platforms, Gravity and Up](./character-movement/platforms-and-gravity.md) |
| Pushing boxes, being pushed by them | [Rigid Bodies](./character-movement/rigid-bodies.md) |
| Why the body jitters, or is pulled back | [Debugging](./character-movement/debugging.md) |
| A camera over the shoulder | [Spring Arm](./camera/spring-arm.md) |
| Seeing your own body in first person | [First and Third Person](./camera/first-and-third-person.md) |
| A player's dash or dodge | [Example: a Dash](./moves/motion-warping.md#example-a-dash) |
| A knock-up from a hit | [Layered Moves](./moves/layered-moves.md#example-a-knock-up-on-a-hit) |
| A slow while aiming | [Modifiers](./moves/modifiers.md#example-slow-while-aiming) |
| Dust when the body lands | [Tags and Events](./moves/tags-and-events.md#example-dust-on-landing) |
| A lunge that lands on its target | [Motion Warping](./moves/motion-warping.md) |
| A move none of the built-ins makes | [Move Graphs](./moves/move-graphs.md) |
| Everything above in one character, animated by mode | [Case: a Playable Character](./case-playable-character.md) |
| All of it from Java | [Movement in Java](./java/movement.md), [Input in Java](./java/input.md) |

## In This Chapter

| Section | Covers |
| --- | --- |
| [Your First Character](./first-character.md) | A variant of `my_first_entity` that walks, sprints, jumps, crouches and flies with ES's movement |
| [Vanilla or ES Movement](./vanilla-and-es-movement.md) | Skin, Replace, Moves Only; what stays as in Minecraft and what does not |
| [Input](./input/index.md) | Actions, contexts, triggers and modifiers, and the nodes that turn them into a request |
| [Character Movement](./character-movement/index.md) | The component, its modes and settings, stances, turning, the body's box, platforms and gravity, rigid bodies, debugging |
| [Camera](./camera/index.md) | Spring Arm, Camera, first and third person, the camera in the editor, scripts and shakes |
| [Moves from Scripts](./moves/index.md) | Layered moves, instant effects, modifiers, tags and events, move graphs, Motion Warping |
| [Case: a Playable Character](./case-playable-character.md) | The chapter put together on `my_character`, with a state machine that animates every mode |
| Java: [Movement](./java/movement.md), [Input](./java/input.md) | Every call behind the nodes, and how a mod adds modes, moves, triggers and inputs of its own |

| You are | Read |
| --- | --- |
| Making content in the editor | From [Your First Character](./first-character.md) on, in order |
| A mod developer | This page, [Character Movement](./character-movement/index.md) and [Moves from Scripts](./moves/index.md), then the two Java pages |
