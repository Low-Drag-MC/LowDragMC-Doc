# Animation Blueprints

An **Animation Blueprint** is an asset that decides, every frame, what pose a model is in. It reads what the entity is doing, turns that into a handful of values, and blends clips by those values into one pose. This page explains what it is made of and how it runs; the other pages of this section go through each part.

```mermaid
flowchart LR
    E["Entity"] --> J["Java Updates"]
    J --> EG["Event Graph"]
    EG --> V["Variables"]
    V --> AG["Anim Graph"]
    AG --> P["Pose"]
    P --> R["Renderers"]
```

## What It Is Made Of

| Part | Is | Page |
| --- | --- | --- |
| **Variables** | Named values between the graphs: `Speed`, `Direction`, `Falling`. One table for the whole blueprint | [Variables](./variables.md) |
| **Event Graph** | A script that runs before each pose: reads the entity and sets variables | [The Event Graph](./event-graph.md) |
| **Main Anim Graph** | Turns the variables into a pose: clips, blend spaces, state machines, montage slots, skeletal controls, ending in **Output Pose** | [The Anim Graph](./anim-graph/index.md) |
| **Animation Layers** | Named pieces of pose graph another blueprint can replace, such as an upper body per weapon | [Animation Layers](./layers.md) |
| **Java Updates** | Code written in Java that sets variables before the Event Graph. **Vanilla Player** comes with ES | [Java Updates](./java-updates.md) |
| **Basic Settings** | What the editor previews it on, the rig it is made for, how it treats root motion | [The Editor](./editor.md#basic-settings) |

A blueprint plays on a prefab through the **Animation Blueprint** component, see [The Animation Blueprint Component](./component.md).

## The Order Each Update Runs In

On a player's game, for each entity that player can see, every frame:

```mermaid
flowchart TB
    M["Montages advance"] --> G["Gameplay values in"]
    G --> J["Java Updates"]
    J --> U["Event Update"]
    U --> A["Anim Graph"]
    A --> O["Output Pose"]
    O --> PE["Post Evaluate"]
    PE --> N["Notify events"]
    N --> R["Renderers draw"]
```

| Step | What happens | Thread |
| --- | --- | --- |
| 1. Montages | Playing montages move on by this frame's time, before the graph, so the graph samples them where they now are | Main |
| 2. Gameplay values | Values set from outside the blueprint (a script's **Set Anim Variable**, a replicated variable) are written into the variables | Main |
| 3. **Java Updates** | Each picked Java Update runs, top to bottom | Main, or a worker with the Event Graph |
| 4. **Event Update** | The Event Graph runs from **Event Update**: it may read, change or ignore what the Java Updates wrote | Main, or a worker |
| 5. Anim Graph | Pulled from **Output Pose**: state machines decide, blends weigh, clips and montage slots are sampled, skeletal controls move bones | A worker, or main |
| 6. Pose | The pose is turned into bone matrices; root motion moves the body | Same as 5 |
| 7. **Event Post Evaluate Animation** | Runs after the pose is done | Main |
| 8. Notifies | **On Animation Notify** and the **On Anim Notify State** events for what the clips passed this frame | Main |
| 9. Drawing | Skinned renderers and anything attached to a bone use the new pose | Main |

Before the very first update, once: **Event Initialize Animation**, then **Event Linked Animation Layers Initialized**, then **Begin Play** (in the game only). See [The Event Graph](./event-graph.md#events).

Because the Event Graph runs first in the same update, a variable it sets is the value the Anim Graph reads in that same frame.

### Frames and Ticks

| Runs per | What |
| --- | --- |
| Rendered frame (as often as the screen draws) | The Event Graph, the Java Updates, the Anim Graph, notifies, Post Evaluate |
| Game tick (20 a second) | Sending replicated variables, **Begin Play** and the events the Event Graph listens to, montages on the server |

**Delta Time** on **Event Update** is the time since the Event Graph last ran, times the component's **Speed**. It is not a fixed tick.

::: info Nothing runs for what nobody sees
The pose, the Event Graph and the Java Updates only run for an entity that was drawn recently. An entity behind you costs nothing; when it comes back into view it picks up from where its values are. Montages still advance on the tick while it is out of view, so a swing does not freeze.
:::

## Client and Server

| | A player's game | The server |
| --- | --- | --- |
| Event Graph and Java Updates | Run, for each entity it draws | Never run |
| Anim Graph (the pose) | Worked out, for each entity it draws | Not worked out, unless **Server Pose Evaluation** says so |
| Montages | Played and blended | Played too, on the tick: they fire their notifies and move the body by their root motion there |
| Variables | Set by the Event Graph each frame | Set by scripts and commands; sent to the players only if ticked **Replicate** |

The server keeps montages in step: when a montage is played, the server's copy advances on the same clock, so a hit window opens on the server when the animation says. By default the server has no pose at all; **Server Pose Evaluation** → **While a Montage Plays** gives it one while a montage plays, for hit tests against a hand or a weapon. See [The Component](./component.md#performance-and-server) and [Montages](../montages/index.md).

## Worker Threads

Working out poses for many entities is spread over worker threads, beside the game; the main thread waits for them at the end of the frame. Two switches on the component control it, both on by default. This section is where threads are explained; the other pages link here.

| Switch | Moves to a worker | Turn it off when |
| --- | --- | --- |
| **Pose Graph on Worker** | The Anim Graph: states, blends, playheads, skeletal controls | A custom node written in Java reaches outside its own entity |
| **Event Graph on Worker** | The Java Updates and the Event Graph, together with the pose | A node in the Event Graph writes something shared: spawns a particle, plays a sound, changes another entity, fills a cache in Java. Also while debugging the graph. Turning it off leaves **Pose Graph on Worker** as it is |

| Safe on a worker | Keeps the whole Event Graph on the main thread, even with **Event Graph on Worker** on |
| --- | --- |
| Reading the world, the entity, its movement | A node that says it may not leave the main thread: **Montage Play**, **Montage Is Playing** and most other component functions, even the ones that only ask |
| Variables, maths, **Interp To**, **Previous Value**, **Calculate Direction** | A script's waiting or listening nodes: a wait, a timer, **Bind Event**, a **Custom Script Event** |
| | A picked Java Update that is not ready for a worker. **Vanilla Player** is not: every blueprint that picks it (the built-in player's, `my_anim`) runs its Java Updates and Event Graph on the main thread |
| | A blueprint linked in through **Layer Overlay** that has such an Event Graph: the base and its overlays go to a worker together or not at all |

| Also | |
| --- | --- |
| The log | Says once per blueprint which node kept it there: `Event Graph stays on the render thread: it contains '…'`. A Java Update keeps it there without a log line. Nothing breaks; it costs a little time |
| A node that says it is safe | May still write something shared. For such a node, turn **Event Graph on Worker** off |
| A blueprint's first run | Its Event Graph runs on the main thread first; it may move to a worker from the next frame |
| Debugging Java | Turn both switches off while stepping through a Java Update or a custom node in a Java debugger: a breakpoint on a worker stops whichever thread reaches it |
| Always on the main thread | **Event Post Evaluate Animation**, the notify events and the montage events, after the worker is done |

From Java, both switches can be changed while the entity runs: see [The Component's Settings](./debugging-and-performance.md#the-component-s-settings).

## Compiling

There is no compile button. Every change re-checks the whole blueprint at once, and what is wrong shows in the bar at the bottom of the graph, see [The Editor](./editor.md#the-diagnostics-bar).

| Message | Means |
| --- | --- |
| `Error: …` | The blueprint cannot play. In the game, an entity using it stays in its rest pose and the log says `failed to compile` |
| `Warning: …` | It plays, but something does nothing: an unconnected pose input, a node nothing reads |
| `Error: 2 error(s) inside this blueprint's animation layers — open the layer's tab to see them` | Shown on the **Main Anim Graph**: an error sits in a layer's own tab |

Each message shows in the tab of the graph its node is in. A bone name that is not on the rig is reported too. Every message of a pose graph: [When the Graph Complains](./anim-graph/index.md#when-the-graph-complains).

## What Is Saved

A blueprint is one file, `<name>.es_abp.nbt`, in a folder of the Resources panel. **Save** in any graph tab writes the whole blueprint:

| Saved | Used by |
| --- | --- |
| Basic Settings | The editor |
| The variables, with their types, defaults, **Scope** and **Replicate** | The Event Graph, the component's **Blueprint Overrides** |
| Main Anim Graph, Event Graph, every layer | The editor, and the game |
| A compiled form of the graphs | The game: it plays this, not the graphs you see |

## Built-in Blueprints

Blueprints that come with ES, such as the built-in player's, are listed under **built-in** on the **Animation Blueprint** page of Resources. They open like any other, with `(built-in, read only)` on the tab:

| You can | You cannot |
| --- | --- |
| Look at every graph, setting and variable | Change, add or delete anything; **Save** is hidden |
| Play the preview and change **Preview Values** | |

To change one, copy it into your own folder: right-click it in Resources → **Copy**, pick the folder and a name. The copy is an ordinary blueprint. See [The Built-in Player](../../prefabs/built-in-player.md).

## Your First Blueprint

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Walk, trot and sprint blended by speed, with the `locomotion` blend space from [Blend Spaces](../blend-spaces/index.md):

1. Resources → **Animation** → **Animation Blueprint**, right-click a folder → **Add a New Resource**. Name it `my_anim` and double-click it.
2. In **Basic Settings**, set **Preview Subject** to **Prefab**, `es:my_first_entity` (or **Source Model**, `es_player`).
3. **+** on **Variables**; in the Inspector, name it `Speed`.
4. Drag `locomotion` from Resources onto the **Main Anim Graph**, and wire its **Pose** into **Output Pose**.
5. Drag `Speed` from the Blueprint tab onto the graph and wire it into the blend space's **X**.
6. In **Preview Values**, change **Speed**: the preview walks, trots, sprints. **Save**.

To make it walk with you in the game, see [Putting a Blueprint on a Prefab](./component.md#putting-a-blueprint-on-a-prefab).

## Next

| Read | For |
| --- | --- |
| [The Editor](./editor.md) | Every pane and setting of the editor |
| [Variables](./variables.md) | Types, scope, replication, overrides |
| [The Event Graph](./event-graph.md) | Reading the entity |
| [The Anim Graph](./anim-graph/index.md) | Building the pose |
| [The Animation Blueprint Component](./component.md) | Putting it on a prefab |
