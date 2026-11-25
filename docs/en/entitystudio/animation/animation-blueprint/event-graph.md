# The Event Graph

The **Event Graph** is the part of a blueprint that thinks: before each pose it reads what the entity is doing (how fast it goes, whether it is falling, which way it looks) and writes that into variables for the Anim Graph. It is a script graph, with every node a script has, plus a few made for animation.

```mermaid
flowchart LR
    U(["Event Update"]) --> B["Branch"]
    M["Get Owning Movement"] --> NN["Not Null"]
    NN --> B
    B --> S["Set Speed"]
    G["Get Ground Speed"] --> S
```

Open it with its tab, or by double-clicking **Event Graph** in the Blueprint tab. It starts with one node, **Event Update**, which cannot be deleted.

## Events

An event node is where a run starts. Add one with **Add Node** and search for its name.

| Event | Runs | Pins out |
| --- | --- | --- |
| **Event Update** | Every update, before the pose is worked out. The heart of the graph | **Delta Time**: seconds since the graph last ran, times the component's **Speed**. Not a fixed tick: an entity far away or under Update Rate Optimization runs less often and gets a larger number |
| **Event Initialize Animation** | Once, as the blueprint starts on an entity, before its first update. In the editor's preview too | |
| **Event Linked Animation Layers Initialized** | Once, right after **Event Initialize Animation**, as the layers from **Layer Overlay** are first linked | |
| **Begin Play** | Once, right after those, before the first update. Only in the game, never in the preview; again if the component is switched off and on | |
| **Event Post Evaluate Animation** | After each frame's pose is done, on the main thread. Not on frames the pose was skipped | |
| **On Animation Notify** | When a playing clip passes a named notify, see below | **Name** |
| **On Anim Notify State Begin** | When a playing clip enters a notify window | **Name**, **Total Duration** (seconds) |
| **On Anim Notify State Tick** | Every frame the playhead is inside a notify window | **Name**, **Frame Delta** (seconds) |
| **On Anim Notify State End** | When the playhead leaves a notify window, or the animation stops inside it | **Name**, **Reached End**: true when it played through, false when a transition or a stop cut it short |
| **Event** → a montage event | When a montage on this blueprint starts, blends in or out, ends, changes section, or passes a montage notify | See [Montage Events](#montage-events) |

The Event Graph runs on each player's game only, for the entities it draws. The server runs none of it. See [Client and Server](./index.md#client-and-server).

### Notify Events

The four notify events hear the **Notify** and **Notify State** types placed on a clip's timeline, by their name. See [Notifies](../clips/notifies.md).

| Setting | Does |
| --- | --- |
| `notify` (in the node's settings) | Which name to listen for, exactly: `footstep` does not hear `Footstep` or `footstep_left`. Empty hears every one, and the **Name** pin says which fired |

| Also heard | From |
| --- | --- |
| A state's **Entered Notify**, **Left Notify**, **Fully Blended Notify** | A state machine state, see [State Machines](./anim-graph/state-machines.md) |
| A transition's **Start Notify**, **End Notify**, **Interrupt Notify** | A state machine transition |

| Not heard | Goes to |
| --- | --- |
| **Play Sound**, **Play Photon FX**, **Script** notifies | Run their own work; they never reach the Event Graph |
| Montage notifies (**Montage Notify**, **Montage Notify Window**) | The montage events below |

Notify events run on the main thread, after the frame's pose is done, so they may do anything a script may.

### Montage Events

Add an **Event** node and pick one of the montage events (**On Montage Started**, **On Montage Blending Out**, **On Montage Ended**, **On Montage Notify Begin** and the rest): they hear every montage played on this blueprint's component, whoever played it. Every event, its outputs, its filters and the order they come in: [Montage Events](../montages/events.md).

## Variable Nodes

| Node | Does | Pins |
| --- | --- | --- |
| **Get Variable** | Reads a variable | Out: its value, of the variable's type |
| **Set Variable** | Writes a variable. What every update exists to do | In: run, the value. Out: run |

Drag a variable from the Blueprint tab onto the graph and pick **Get Speed** or **Set Speed**. See [Variables](./variables.md#reading-and-setting-it).

A **Get** after a **Set** of the same variable reads the new value. The Anim Graph reads what the Event Graph left at the end of the update.

## Helper Nodes

Two nodes remember a value from one update to the next. Each keeps its own memory, per node and per entity.

### Interp To

Eases a value toward a target, so a variable glides instead of jumping: wire the raw speed in, blend on what comes out, and the blend space eases from walk to run.

| Pin | Default | Means |
| --- | --- | --- |
| **Target** (in) | 0 | Where to go |
| **Rate** (in) | 10 | How fast. Each update covers `Rate × Delta Time` of what is left to go, all of it once that reaches 1: higher is snappier |
| Out | | The eased value. Starts at 0 |

With a **Rate** of 10, at 60 frames a second, each frame covers a sixth of the gap: about nine tenths of the way in a quarter of a second.

### Previous Value

What a value was on the previous update: compare it with the value now to act on the update something changes, such as the frame the entity leaves the ground.

| Pin | Means |
| --- | --- |
| **Value** (in) | The value to remember |
| Out | What it was last update. On the very first update, the value itself |

Both are `float` only, and both step once per update even if nothing downstream used them that update: after two seconds in the air, **Previous Value** still gives last frame's value.

### Script Nodes

Everything a script graph has works here: **Branch**, **Sequence**, **Select**, **Compare**, **Greater Than**, **Not Null**, maths and vector nodes, waits, timers, custom events, **Bind Event**. See the Scripting chapter. <!-- link: Scripting chapter, when it exists -->

::: warning Waits and timers keep the graph on the main thread
A wait, a timer, **Bind Event** or a **Custom Script Event** keeps the whole Event Graph off the worker threads. See [Worker Threads](./index.md#worker-threads).
:::

## Reading the Entity

The blueprint reads the entity through its movement component. Start every read from **Get Owning Movement**.

| Node | Gives |
| --- | --- |
| **Get Owning Movement** | The movement component this blueprint animates: the nearest one above it in its prefab, such as **Character Movement**, while it is moving a body. Nothing otherwise |
| **Get Curve Value** | The value a named curve of the playing animation had at the last update; 0 for a curve nothing plays. See [Curves](../clips/curves.md) |
| **Calculate Direction** | Which way a velocity goes, relative to a facing, in degrees: see below |

**Get Owning Movement** gives nothing:

| When | So |
| --- | --- |
| In the editor's preview | Use **Preview Values** there |
| On a prefab worn as **Skin** | Minecraft moves the wearer, not an ES movement. Use the **Vanilla Player** Java Update, see [Java Updates](./java-updates.md) |
| On a prefab with no movement component | Same as Skin |

Wire it into the **Target** of each read. A read whose Target is unwired, or wired to nothing, is skipped and gives 0 or false. So open every update with **Not Null** → **Branch**: otherwise, where there is no movement, the Event Graph sets every variable to 0 each update, and Preview Values cannot move them.

### Movement Reads

On any movement component:

| Node | Gives | Unit |
| --- | --- | --- |
| **Get Velocity** | How fast the body moves, world space, its own movement only (not the boat it stands on) | Blocks per second, `Vector3` |
| **Get Ground Speed** | Its speed along the ground: the velocity with the part along its up left out. What a walk or a run is picked by | Blocks per second |
| **Get Max Speed** | The fastest its movement mode lets it go right now | Blocks per second |
| **Get Actor Yaw** | Which way the body faces, as Minecraft measures yaw | Degrees |
| **Get Actor Pitch** / **Get Actor Roll** | How far it is tipped nose down / rolled right side down | Degrees |
| **Get Angular Velocity Degrees** | How fast it turns, as (pitch, yaw, roll) rates; yaw positive turning right. Non-zero for a body turning on the spot | Degrees per second |
| **Get Control Yaw** / **Get Control Pitch** | Where it is told to look; its own facing until anything steers it. For aim offsets | Degrees |
| **Get Movement Intent** | Which way it is trying to go, length 0 to 1. Full while walking into a wall, zero while carried by a knockback. The same on every player's game | `Vector3` |
| **Get Movement Mode Name** | The mode it is in, such as `es:walking`; empty before it has one | |
| **Is Movement Mode** | Whether it is in the mode picked: **Walking**, **Falling**, **Swimming**, **Climbing**, **Flying**, **Gliding** | true / false |
| **Has Gameplay Tag** | Whether its movement carries a tag | true / false |
| **Get Up Direction** | Which way is up for the body, one block long. Has run pins: place it in the chain | `Vector3` |
| **Get Gravity Acceleration** | What it falls under. Has run pins | Blocks per second², `Vector3` |

On **Character Movement**:

| Node | True when |
| --- | --- |
| **Is Grounded** | Its feet are on something walkable, whatever the mode: also while swimming with a floor under it |
| **Is On Ground** | Its mode puts it on the ground, such as walking |
| **Is Airborne** | Its mode has it in the air: falling, flying and gliding alike |
| **Is Falling** | It is falling |
| **Is Swimming** / **Is Flying** / **Is Gliding** / **Is Climbing** | It is in that kind of movement |
| **Is Crouching** | It is crouching. The same on every player's game |
| **Is Sprinting** | It sprints while asked to move: a sprint key held standing still is not a sprint |
| **Get Ground Normal** | Which way the floor faces, one block long; zero off the ground |

::: tip Ask for the state, not the mode
A state machine that switches on "in the air" should read **Is Falling** or **Is Airborne**, not **Is Movement Mode** → **Falling**: a mode added later that is also in the air then works too.
:::

### Calculate Direction

For a direction blend space (`walk_forward`, `walk_left`, `walk_backward`…): which way the body moves compared with where it faces.

| Pin | Default | Means |
| --- | --- | --- |
| **Velocity** | | How it moves, world space: **Get Velocity**, or **Get Movement Intent** for what it is trying to do |
| **Facing** | | Its yaw: **Get Actor Yaw** |
| **Dead Zone** | 0.01 | Below this speed it counts as still and the answer is 0, so a stopping body does not flicker between directions |
| **Up** | The world's | The up the facing is measured about: **Get Up Direction** for a body on a wall |
| Out | | 0 straight ahead, −90 strafing left, +90 strafing right, ±180 straight back |

## Example: Speed, Direction and Falling

The Event Graph of `my_anim`, for a prefab moved by **Character Movement**. Declare three variables first: `Speed` (`float`), `Direction` (`float`), `Falling` (`bool`).

```mermaid
flowchart LR
    U(["Event Update"]) --> B["Branch"]
    OM["Get Owning Movement"] --> NN["Not Null"]
    NN --> B
    B --> S1["Set Speed"]
    S1 --> S2["Set Direction"]
    S2 --> S3["Set Falling"]
    GS["Get Ground Speed"] --> S1
    GV["Get Velocity"] --> CD["Calculate Direction"]
    AY["Get Actor Yaw"] --> CD
    CD --> S2
    F["Is Falling"] --> S3
```

| # | Node | Wired from | Wired to |
| --- | --- | --- | --- |
| 1 | **Get Owning Movement** | | **Not Null**, and the **Target** of 4, 5, 6, 8 |
| 2 | **Not Null** | 1 | **Branch**'s condition |
| 3 | **Branch** | **Event Update**'s run pin | True → 7 |
| 4 | **Get Ground Speed** | Target: 1 | 7's value |
| 5 | **Get Velocity** | Target: 1 | 9's **Velocity** |
| 6 | **Get Actor Yaw** | Target: 1 | 9's **Facing** |
| 7 | **Set Speed** | Run: 3 True | Run → 10 |
| 8 | **Is Falling** | Target: 1 | 11's value |
| 9 | **Calculate Direction** | 5, 6 | 10's value |
| 10 | **Set Direction** | Run: 7 | Run → 11 |
| 11 | **Set Falling** | Run: 10 | |

<figure>
<img src="/assets/entitystudio/animation/abp-event-graph-example.webp" alt="The finished Event Graph: Event Update into a Branch on Not Null of Get Owning Movement, then Set Speed, Set Direction and Set Falling in a row, fed by Get Ground Speed, Calculate Direction of Get Velocity and Get Actor Yaw, and Is Falling">
<figcaption>The graph of the table above. One <b>Get Owning Movement</b> feeds the <b>Target</b> of every reading.</figcaption>
</figure>

The Anim Graph then blends `locomotion` by `Speed`, a direction blend space by `Direction`, and a state machine goes to its jump states while `Falling` is true. In the preview the **Branch** takes its False side, so **Preview Values** stay in control.

To ease the speed, put an **Interp To** between **Get Ground Speed** and **Set Speed**, **Rate** 8.

## Functions

Select some nodes, right-click → **Create Subgraph from Selection**: they become one node, a function, which you can reuse and fold away. Double-click it to go inside; the path above the graph brings you back. Variables, movement reads and every node work inside a function as outside.

## Calling Components

Every function a component offers to scripts can be called here, searched by name in **Add Node**: on the **Animation Blueprint** component itself, the montage functions (**Montage Play**, **Montage Stop**, **Montage Is Playing** and the rest), listed with their pins on [Playing a Montage](../montages/playing.md#component-functions), and **Save Pose Snapshot** and **Reset Anim Instance Dynamics**, on [The Component](./component.md#others). Using one of them keeps the Event Graph on the main thread; the movement reads above do not.

## Thread Safety

With **Event Graph on Worker** on (the default), the Event Graph runs on a worker thread unless one of its nodes, or a picked Java Update such as **Vanilla Player**, keeps it on the main thread. What is safe, what is not, and what the log says: [Worker Threads](./index.md#worker-threads).

## Next

- [The Anim Graph](./anim-graph/index.md): turning the variables into a pose.
- [Java Updates](./java-updates.md): variables written in Java, for prefabs Minecraft moves.
