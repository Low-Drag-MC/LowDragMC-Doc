# Debugging and Performance

How to watch an Animation Blueprint while it runs, in its editor and on an entity in the game, and every setting that changes what it costs. The debugger window itself is described in [Debugger](../../editor/debugger.md); this page covers what it shows of animation.

## Where to Watch It

| Where | Watches | Use it for |
| --- | --- | --- |
| The blueprint editor's preview | The blueprint on its **Preview Subject**, driven by **Preview Values** | Building and tuning: change a value, watch the graph react |
| The debugger: `/es debugger`, or **Runtime** while simulating | One entity in the world: the blueprint's graphs, read only, lit by that entity | "Why does this creature do that?" in the real game |
| **F3 + E** | Text over the game, for the entity you are and the one you look at | A quick look without opening anything |
| An **Observe Bone** node | One bone's place at one point of the graph | Tuning IK and the other skeletal controls |

The blueprint editor follows only its own preview: it does not attach to an entity in the world. To see a running entity's graphs, open its **Animation Blueprint** component in the debugger: the same graphs appear there, lit by that entity.

## In the Blueprint Editor

The preview is always being watched: its graphs light up as it plays, with nothing to switch on.

| To | Do |
| --- | --- |
| Drive the variables | **Preview Values** in the Blueprint tab: change **Speed** and watch the walk turn into a trot. Nothing there is saved. See [Preview Values](./editor.md#preview-values) |
| Look at one moment | Pause under the picture (**Space**). The graphs hold what they showed |
| Slow it down | The speed button under the picture: **x0.1**, **x0.25**, **x0.5** |
| Start again | Restart under the picture: every player back to its start, every state machine back to **Entry** |
| See what it costs | **View** → **Display Info**: the corner shows `anim 0.123 ms`, this preview's own pose time |

There is no stepping frame by frame in the preview. **Java Updates** do not run there, so the variables they write sit at their defaults: see [What Runs in the Preview](./editor.md#what-runs-in-the-preview).

## Reading a Live Graph

The same marks appear in the editor's preview and in the debugger.

| You see | On | Means |
| --- | --- | --- |
| A bright, thick wire with dots travelling along it | A pose wire | Pose flows through it. The thicker and brighter, the more weight that branch has in the final pose |
| A thin, plain wire | A pose wire | No weight: the branch is skipped this frame, its playheads frozen where they were |
| Dots standing still | A pose wire | The preview is paused |
| A bar filling along the bottom edge | **Sequence Player**, **Blend Space** | Where the playhead is in the clip, start to end. No bar: the player did not run this frame |
| A green outline, brighter with weight | A state | The state is in the pose. Two glow during a crossfade |
| `73% · 1.2s` above a state | A state | Its share of its machine's pose, and how long it has been the current state |
| `27%` above a state | A state | A state fading out: its share only |
| A transition lit green, a dot running along it | A transition | A crossfade in progress; the dot is how far it has got |
| **Observed** › **Translation**, **Rotation**, **Scale** in the **Inspector** | **Observe Bone** | Where that bone is at that point of the graph. See [Observe Bone](./anim-graph/skeletal-controls.md#observe-bone) |

Only pose wires light up. Number, true/false and vector wires look as always, and nothing on the **Event Graph** lights up: read their results as variables, in **Preview Values** or in the debugger's **Live** list.

A layer called from two places in the graph runs as two copies. Its tab shows the copy that carries more weight this frame.

The state machine marks are explained in full, crossfades stacked on crossfades included, in [State Machines](./anim-graph/state-machines.md#watching-it-run).

## On an Entity: the Debugger

1. Open the debugger: `/es debugger` in the game, or, while [simulating](../../editor/simulation.md), the **Runtime** tab.
2. Unfold the body down to the object that carries the blueprint, such as `es_player`.
3. Double-click its **Animation Blueprint** component. Its tab opens.

<figure>
<img src="/assets/entitystudio/animation/abp-debugger-window.webp" alt="The debugger window: the Hierarchy down to the Animation Blueprint component of my_first_entity worn by the player; its tab with Pose Source, then the Live list (Blueprint my_anim, State machines Locomotion Moving 100%, Variables with Speed 4.32) beside the lit Main Anim Graph: Locomotion, Linked Anim Layer UpperBody, Slot DefaultSlot, Output Pose">
<figcaption><code>my_first_entity</code> worn by the player, walking: its <b>Animation Blueprint</b> tab. Worn, the top line starts with the player's name. <b>Control Rig</b> is folded: this blueprint has none.</figcaption>
</figure>

The tab's top line is where the component sits (`my_first_entity #37 › body › Root › es_player`), and under it `this client's copy`: animation is worked out on each player's game, never on the server, so the debugger shows your game's copy. The tab holds three sections, each folding under its title.

| Section | Shows |
| --- | --- |
| **Pose Source** | Whether anything is posed, and whether the pose reaches the bones |
| **Animation Blueprint** | The live values on the left, the blueprint's graphs on the right |
| **Control Rig** | Each **Control Rig** node's rig, see [below](#control-rig) |

### Pose Source

| Line | Means |
| --- | --- |
| `25 joints, 25 bound to objects` | The skeleton's joints, and how many of them move an object of the Hierarchy. Blue when fewer are bound: a joint with no object, sometimes on purpose (a helper joint), sometimes an object renamed so it no longer matches |
| `pose #545` | Counts every pose made. It keeps counting while the game is paused (the pose is still made, with no time passing); standing still, nothing is posing it: the entity is not being drawn |
| `no skeleton — nothing to pose` (red) | The component has no **Skeleton**: the model stays in its rest pose. See [The Component](./component.md#putting-a-blueprint-on-a-prefab) |
| **Physics** lines | Only with a physics asset: what simulates and what follows the animation. Covered with physics assets <!-- link: Physics chapter, when it exists --> |

### Animation Blueprint

On the left, **Live**: the values of this moment. On the right, the blueprint's graphs as tabs: **Main Anim Graph**, **Event Graph**, and one tab per layer.

| The graphs | |
| --- | --- |
| Read only | Nothing can be moved, wired or typed into |
| Lit | As described in [Reading a Live Graph](#reading-a-live-graph), by this entity |
| Diving | Double-click a state machine, a state or a transition's rule to go in, as in the editor |
| **Inspector** | Folded, to leave room for the graph: one click on its arrow opens it, read only. An **Observe Bone**'s readout is there |
| Kept current | Saving the blueprint again reopens the graphs; a rebuilt entity is followed |

The **Live** list, top to bottom:

| Line | Example | Means |
| --- | --- | --- |
| `Blueprint` | `Blueprint  my_anim` | The blueprint the list shows: the one the component plays, or the overlay picked above the list (`Blueprint  bow_anim`), see [Picking an Overlay](#picking-an-overlay) |
| Not running (red) | `not running — its assets have not all resolved here` | The blueprint, the skeleton or a clip has not loaded on this game, or failed to: the model is in its rest pose. A blueprint that does not compile says why in the log |
| **State machines** | `Locomotion  Walk 73% · 1.2s  ← Idle 27%` | Each machine that ran this frame: its current state, that state's share and time in it, then `←` each state still fading out, with its share. Blue while a crossfade runs |
| | | A machine on a branch with no weight is left out: it is frozen, and would describe a moment that is gone |
| **Montages** | `swing  Default  0.42s  ×1  w 1.00` | Each montage on: its section, position, play rate and weight. A clip played as a montage reads `hurt on` and its slot |
| | `[blending out]` / `[paused]` | Ending, or held |
| **Rigid bodies** | `… (the body's)  3/12 simulated · 2 steps 0.08 ms` | Each **Rigid Body** node: the physics asset (`the body's` when it uses the component's own), how many bodies simulate, the steps and time it took this frame. `[not running]`: no weight reaches it; `deferred`: its **Simulation Timing** is **Deferred** |
| **Variables** | `Speed  4.32` | Every variable, as the blueprint holds it now: what the Event Graph and the Java Updates wrote. Assets by their short name |

::: tip Not the same as Get Anim Variable
The **Variables** here are what the Anim Graph reads this frame. A script's **Get Anim Variable** reads what scripts set, not what the Event Graph worked out. When the two differ, the Event Graph has overwritten the script's value.
:::

#### Picking an Overlay

When the component has blueprints in **Layer Overlay**, a picker appears above the list: **This blueprint**, then each overlay by name, such as `bow_anim`. Picking an overlay shows its name on the first **Live** line (`Blueprint  bow_anim`), its own variables and state machines, and its own graphs on the right. Its **Main Anim Graph** tab stays dark: an overlay runs only its layers. See [Animation Layers](./layers.md#watching-layers-run).

<figure>
<img src="/assets/entitystudio/animation/abp-debugger-overlay.webp" alt="The debugger with bow_anim picked above the Live list: the list reads Blueprint bow_anim; the UpperBody tab shows bow_anim's layer lit, Input Pose and Play bow_aim_right into a Layered Blend Per Bone into Output Pose">
<figcaption><code>bow_anim</code> in <b>Layer Overlay</b>, picked above the <b>Live</b> list: its own lines, and its <b>UpperBody</b> tab lit. (Its <b>Main Anim Graph</b> tab stays dark.)</figcaption>
</figure>

#### When There Are No Graphs

If the blueprint's graphs are not in this game's library (a blueprint written in Java, or one shipped with only its compiled form), the right side says `no graph to show — …`. The **Live** list still works.

### Control Rig

One entry per **Control Rig** node in the blueprint. With several, a picker above the list chooses which one the right side shows.

| Line | Means |
| --- | --- |
| The rig's name, then `43 elements: 25 bones, 6 controls…` | What the rig is made of |
| `weight 0.50 · has: …` | The node's alpha, and the events the rig can run. Blue when below 1 |
| `stopped: it broke while running…` (red) | The rig failed and stays stopped until it starts over |
| `214 instructions · 4.1 µs a frame` | What a frame of it costs, with its three slowest nodes under it |
| **Variables**, **Controls**, **Said** | Its variables (`in`, `out` or `its own`), its controls' current values, and the messages it gave |

On the right, the rig's graphs, read only, with the steps it runs under them; the rig can be stopped after a node and stepped from there while the section is in sight. While you look at it, the rig also draws its controls in the world. See [The Control Rig Node](./anim-graph/control-rig-node.md). <!-- check: link the Control Rig chapter's debugging page once it exists -->

### What the Debugger Does Not Show

| Not shown | Instead |
| --- | --- |
| Earlier moments: there is no recording and no scrubbing | Freeze the world, see [Holding One Moment](#holding-one-moment) |
| Curve values | In the Event Graph, store **Get Curve Value** in a variable: it shows under **Variables**. See [Reading the Entity](./event-graph.md#reading-the-entity) |
| Which notifies fired | Make the notify's event set a variable, such as `LastStep`. See [Notify Events](./event-graph.md#notify-events) |
| The server's copy | Nothing to show: the server runs no Event Graph and no Anim Graph. The montages it plays reach your copy and show on its **Montages** lines |
| Value wires and the Event Graph lit | The **Variables** lines |
| A **Control Rig** node inside an overlay's layer | The **Control Rig** section lists only the base blueprint's own nodes |

## F3 + E

Hold **F3** and press **E**. For the entity you are and the one under your crosshair, the card of the **Animation Blueprint** component holds the same lines as the debugger's **Pose Source** and **Live** list: state machines, montages, rigid bodies, every variable. Each Control Rig is summed up in a few lines. There are no graphs, and overlays are not listed. See [F3 + E](../../editor/debugger.md#f3-e).

<figure>
<img src="/assets/entitystudio/animation/abp-f3e.webp" alt="F3 + E over the game while walking as my_first_entity: the card reads You: Dev, Animation Blueprint, Pose, Blueprint my_anim, State machines Locomotion Moving 100% 2.5s, and the Variables with Speed 4.32">
<figcaption><b>F3 + E</b> while walking as <code>my_first_entity</code>: the card of its <b>Animation Blueprint</b> component.</figcaption>
</figure>

## Holding One Moment

| Where | Freeze | Step |
| --- | --- | --- |
| Blueprint editor | Pause under the preview | None; **x0.1** for slow motion |
| A simulation | **Pause** in the Game view | **Frame Skip**: one tick. See [The Game View](../../editor/simulation.md#the-game-view) |
| Your own world | `/tick freeze`: every body stands still except players and what they ride | `/tick step` |
| A simulation, slowed | **Runtime Settings** → **Speed**: ×0.25, ×0.5 | |

A frozen world stops the animation with it: the debugger's graphs and lines hold that moment while you read them.

## Common Problems

| You see | Look at | Usually |
| --- | --- | --- |
| The model stands in its rest pose | **Pose Source**, and the first **Live** line | No **Skeleton**, an asset that has not loaded, or a blueprint that does not compile (the log says `failed to compile`) |
| Some bones do not move | `… joints, … bound to objects` | Objects renamed or missing under **Root Bone** |
| A state machine stays in one state | Its **State machines** line, then the variables its rules read | A variable never set: on a prefab worn as **Skin**, `Speed` needs the **Vanilla Player** Java Update |
| A variable a script sets does nothing | **Variables** | The Event Graph sets the same name and wins: it runs after |
| A variable is right in the game but 0 in the preview | | Java Updates do not run in the preview. Use **Preview Values** |
| An overlay changes nothing | The picker, and the log | Its layer's name or input poses do not match. See [When Nothing Fills It](./layers.md#when-nothing-fills-it) |
| Nothing moves, `pose #` counting | **State machines**, **Montages** | Time is not passing for it: the game is paused, the world is frozen, or the component's **Speed** is 0 |
| `pose #` stands still | | Nothing draws the entity: an entity out of sight does no animation work |
| A clip in a state never shows | The wire into the state, its bar | The state never gets weight: check the transitions into it |

## Performance

An Animation Blueprint costs time on each player's game, for every entity that game draws, every frame. The server pays almost nothing: it advances montages, and poses only when **Server Pose Evaluation** asks it to.

### What Costs What

| Part | Paid | Costs more with | Cheaper by |
| --- | --- | --- | --- |
| **Event Graph** and **Java Updates** | Per entity, every update | Many nodes, heavy calls | **Event Graph on Worker** |
| The Anim Graph's branches | Only branches with weight: a branch at 0 is skipped, its playheads frozen | Many clips blending at once | Blends that settle at 0 or 1 rather than hovering in between |
| Blend spaces | Up to three of their clips sampled at once (two in a 1D space) | | |
| State machines | The current state, and every state a running crossfade still holds | Crossfades started on top of each other | A shorter **Blend Duration** |
| One branch used in several places | Once per place it is wired into | | A [cached pose](./anim-graph/blending.md#cached-poses): worked out once |
| Skeletal controls | Each one works out where every bone of the rig is, then solves | Many in a row | **Alpha** at 0 skips one; **LOD Threshold** |
| Animation layers | The layer's body, plus every wired input pose, even one the body never reads | Inputs wired for nothing | Leave an unused input unwired: it is the rest pose, next to free |

### The Component's Settings

The settings that change what an entity costs (**Update Rate Optimization**, **Pose Graph on Worker**, **Event Graph on Worker**, **Server Pose Evaluation**, **Disable Rigid Body Anim Node**) are rows of the **Animation Blueprint** component, each with what it saves and its pitfall: see [Performance and Server](./component.md#performance-and-server) and [The Rig](./component.md#the-rig). **Update Rate Optimization** is explained in full [below](#update-rate-optimization); the two worker switches in [Worker Threads](./index.md#worker-threads).

From Java, four of them can be changed while the entity runs: `setUpdateRateOptimization(boolean)`, `setParallelPoseGraph(boolean)` and `setParallelEventGraph(boolean)` on `AnimationBlueprintComponent` take effect on the next frame, `setServerPoseEvaluation(ServerPoseEvaluation)` on the next tick. A boss that has just become what the player is fighting, for instance, can have its **Update Rate Optimization** turned off.

### Update Rate Optimization

With it on, the smaller the entity is on screen, the less often its pose is worked out. On the frames in between, the pose shown is blended towards the last one worked out, so it still moves smoothly.

| Size bracket | The entity's standing height on screen | Worked out | Frames between |
| --- | --- | --- | --- |
| 0 | About the whole height of the screen | Every frame | |
| 1 | About two thirds of it or more | Every 2nd frame | Blended |
| 2 | Smaller | Every 3rd frame | Blended |

<!-- check: at the default field of view a player-sized entity falls into bracket 2 once it is about 2 blocks from the camera (thresholds 0.24 / 0.12 squared screen radius, ESUpdateRate.DEFAULT_THRESHOLDS); confirm in game before adding the number -->

| Rule | |
| --- | --- |
| The first frame, and the frame it comes into view | Always worked out in full |
| A crowd | Spread out: entities skip on different frames, so the work does not arrive in bursts |
| On a skipped frame | The Event Graph and the Java Updates do not run either; montages do not move on |
| The time skipped | Handed over on the next frame that runs: nothing walks in slow motion. **Event Update**'s **Delta Time** covers it |
| Notifies | None is lost; each fires on the next frame that runs |
| Skeletal controls | Their **LOD Threshold** is compared against the bracket. With this setting off, every entity is in bracket 0 |
| In the editor's preview | Never applies |

::: warning Leave it off when
- **The animation drives gameplay.** Root motion travels the same distance, in coarser steps: a landing or a step onto a ledge can differ.
- **Something must happen on an exact frame.** Notifies fire up to two frames late: fine for a footstep, not for a hit window.
- **The entity is always close**, such as a prefab worn as **Skin**: in third person your own character would be throttled too.
- **A joint the clips disagree about** (a helper joint) would be seen swinging out and back at each change of clip, on the blended frames.
:::

### Worker Threads

What runs where, what keeps the Event Graph on the main thread (any blueprint with **Vanilla Player**, for one), what the log says, and how to step through Java on a worker: [Worker Threads](./index.md#worker-threads).

### Per-Node Costs

| Node | Costs | Turn down with |
| --- | --- | --- |
| Every skeletal control | Works out the whole rig's bone positions, then solves | **Alpha** 0 (nothing past its input); **LOD Threshold**. See [Shared Settings](./anim-graph/skeletal-controls.md#shared-settings) |
| **FABRIK**, **CCDIK** | Passes over the chain until it reaches the goal | **Max Iterations** (10), a larger **Precision** |
| **Leg IK** | One step for a two-bone leg; passes for a longer one | **Max Iterations** (12) |
| **Foot Placement** | Probes the ground under each foot, five block columns each, every frame | **Trace Settings** › **Enabled** off: no probe, the ground is the plane the character stands on. See [Foot Placement](./anim-graph/feet-and-warping.md#foot-placement) |
| **Anim Dynamics** | A small simulation, stepped **Substep Rate** times a second | **Num Solver Iterations Pre Update**; **Do Update** off; **Alpha** 0 and **LOD Threshold** stop it, as on every skeletal control. See [Advanced](./anim-graph/physics-nodes.md#advanced) |
| **Rigid Body** | One simulation per node per entity: its bodies, and the world gathered round them | **Simulation Timing** **Deferred** (a frame behind); **Enable World Geometry** off; **Allow CCD** off. See [Rigid Body](./anim-graph/physics-nodes.md#rigid-body) |
| **Control Rig** | Runs the rig's graph every frame | **Alpha** 0 and **LOD Threshold** stop it entirely; keep **Construction** out of its **Event Queue**, where it rebuilds the rig every frame. See [Event Queue](./anim-graph/control-rig-node.md#event-queue) |

::: tip Rigid Body nodes on a slow machine
Each player can switch every **Rigid Body** node off on their own game: `rigidBodyNodes = false` under `[physics]` in the client configuration, `config/es-client.toml`. It takes effect at once; the hair and cloth then hang as animated.
:::

### Crowds: What Is Shared

A hundred entities playing `my_anim` do not cost a hundred blueprints.

| Shared by every entity playing the same blueprint on the same skeleton | Each entity's own |
| --- | --- |
| The compiled graph, with its clips, blend spaces and bone mapping | Playheads, state machine positions, variables |
| The Event Graph's structure | Its run of the Event Graph and of each Java Update |
| An overlay's compiled graph, for everyone wearing it | An overlay's instance: its own variables and its own Event Graph run |
| | The pose, and a second one only while it is being blended under **Update Rate Optimization** |

| When | Cost |
| --- | --- |
| The first entity plays a blueprint | It is compiled. With a large prefab that frame can stutter: [preloading](../../assets-and-import/loading.md) moves the work earlier |
| The blueprint is saved again while entities play it | One compile for the whole crowd, not one each |
| The first entity wears an overlay | The overlay is compiled, on the game's own thread |

### Debugging Costs Nothing Until You Look

The lit graphs need each node's weight recorded every frame. That recording is on only for the editor's preview and for an entity whose **Animation Blueprint** tab is in front in a debugger, and goes off again when the tab goes behind. **F3 + E** reads without it. A Control Rig shown in the debugger is timed node by node while it is in sight, and only then.

### Measuring

| Tool | Tells you |
| --- | --- |
| **View** → **Display Info** in the blueprint editor | `anim … ms`: the preview's own pose time. The frame rate beside it is the whole game's |
| The debugger's **Rigid bodies** lines | Steps and milliseconds per **Rigid Body** node this frame |
| The debugger's **Control Rig** section | Microseconds a frame per rig, and its three slowest nodes |
| `/es spikes <ms>` | Records every frame slower than that, with how much of it was ES; `/es spikes` reads them back, `/es spikes off` stops. 50 is a good first threshold at 60 fps |

<!-- check: link the Performance page once the wiki has one (dev-assets wiki plan, sections/02-editor.md) -->

### A Crowd Checklist

1. **Update Rate Optimization** on for the crowd's prefab; off for the player and for bosses.
2. A **LOD Threshold** on the skeletal controls nobody notices from afar (foot placement, look-at, small IK): at 1 they run only on entities filling about two thirds of the screen's height or more.
3. **Rigid Body** nodes with **Simulation Timing** **Deferred**, and **Enable World Geometry** only where they must touch blocks.
4. Blends that rest at 0 or 1, so idle branches are skipped.
5. **Event Graph on Worker** left on; check the log for `stays on the render thread`. A blueprint that picks **Vanilla Player** stays on the main thread anyway, with no line in the log.
6. The prefab preloaded before the crowd arrives.

## Next

- [The Animation Blueprint Component](./component.md): every row of the component.
- [Debugger](../../editor/debugger.md): the window, its Hierarchy, the other components' debuggers.
