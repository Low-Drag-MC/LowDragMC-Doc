# Animation

Every frame, ES works out a **pose** for each animated model: where every bone is. A pose can come from a single clip, or from a graph that blends many clips by what the entity is doing, plays one-off moves over them, and then adjusts bones directly: a head turned toward a target, feet on uneven ground, a cape swinging.

```mermaid
flowchart LR
    C["Clips"] --> G["Anim Graph"]
    E["Event Graph"] --> V["Variables"]
    V --> G
    M["Montages"] --> S["Slot"]
    G --> S
    S --> K["Skeletal controls"]
    K --> O["Output Pose"]
    O --> R["Renderers"]
```

| Part | Is | Read |
| --- | --- | --- |
| Clip | One recorded motion: `idle`, `walk_forward`, `swing_right` | [Clips and Root Motion](./clips.md) |
| Animation Blueprint | An asset with two graphs: the Event Graph works out values, the Anim Graph turns them into a pose | [Animation Blueprints](./animation-blueprint/index.md) |
| Variables | The values in between: speed, direction, is it falling | [Variables](./animation-blueprint/variables.md) |
| State machine | States such as idle, move, jump, and when to go from one to another | [State Machines](./animation-blueprint/state-machines.md) |
| Blend space | Clips laid out along one or two values, blended by where the value is | [Blend Spaces](./blend-spaces.md) |
| Montage | A one-off move, played on top through a slot, then blended back out | [Montages and Slots](./montages.md) |
| Notify | A marker on a clip's timeline: a sound, an effect, an event | [Notifies](./notifies.md) |
| Skeletal control | A node that moves bones directly: IK, look at, physics | [Skeletal Controls and IK](./skeletal-controls.md) |
| Curve | A named number along a clip: drives node strengths and morph targets | [Curves and Morph Targets](./curves.md) |

## Two Components

| Component | Plays | Use it for |
| --- | --- | --- |
| **Animation** | One clip, on a loop | Props, idle decorations, a first test |
| **Animation Blueprint** | An Animation Blueprint asset | Anything that reacts: characters, mobs, bosses |

An object has one or the other: both pose the skeleton. Put it on the object above the bones, as `es_player` in [Your First Entity](../getting-started/first-entity.md). Both are described in full in [The Animation Blueprint Component](./animation-blueprint/component.md).

## What to Use for What

| You want | Use |
| --- | --- |
| Idle, walk and run blended by speed | A [blend space](./blend-spaces.md) |
| Walking in eight directions | A [2D blend space](./blend-spaces.md#_8-way-locomotion) |
| Separate phases: stand, move, jump, fall, land | A [state machine](./animation-blueprint/state-machines.md) |
| A sword swing, a drink, a hit reaction, over whatever else plays | A [montage](./montages.md) |
| The upper body doing something else than the legs | [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) |
| Aim up and down on top of any pose | An [aim offset](./blending.md#aim-offsets) |
| Feet that do not slide at any speed | [Sync groups](./animation-blueprint/anim-graph.md#sync-groups-and-markers), [Stride Warping](./skeletal-controls.md#stride-warping) |
| The head following a target | [Look At](./skeletal-controls.md#look-at) |
| Feet on stairs and slopes | [Foot Placement](./skeletal-controls.md#foot-placement), [Leg IK](./skeletal-controls.md#leg-ik) |
| A cape, hair or a tail that swings | [Anim Dynamics](./physics-nodes.md#anim-dynamics) |
| A ragdoll limb, a hit that throws an arm | [Rigid Body](./physics-nodes.md#rigid-body) |
| Bones set by rules of your own | The [Control Rig node](./control-rig-node.md) |
| A footstep sound, a dust puff | A [notify](./notifies.md) |
| A gun or a mount swapping part of the graph | [Animation layers](./animation-blueprint/layers.md) |

## In This Chapter

| Page | Covers |
| --- | --- |
| [Clips and Root Motion](./clips.md) | The clip editor pane by pane, sync markers, corrections, copies, root motion |
| **Animation Blueprints** | |
| [Overview](./animation-blueprint/index.md) | What runs, in what order, on which side and thread; your first blueprint |
| [The Editor](./animation-blueprint/editor.md) | Every pane, Basic Settings, Preview Values, the canvas |
| [Variables](./animation-blueprint/variables.md) | Types, scope, replication, defaults, overrides |
| [The Event Graph](./animation-blueprint/event-graph.md) | Every event, reading the entity, helpers, functions |
| [The Anim Graph](./animation-blueprint/anim-graph.md) | Pose flow, players, sync groups, settings as pins, alpha, cached poses |
| [State Machines](./animation-blueprint/state-machines.md) | States, every transition setting, rules, crossfades |
| [Node Reference](./animation-blueprint/nodes.md) | Every Anim Graph node with its pins and settings |
| [Animation Layers](./animation-blueprint/layers.md) | Layers, linked layers, overlays |
| [Java Updates](./animation-blueprint/java-updates.md) | Vanilla Player and every variable it writes |
| [The Component](./animation-blueprint/component.md) | Every row of the Animation Blueprint and Animation components |
| [Blend Spaces](./blend-spaces.md) | Axes, smoothing, samples, 2D locomotion, aim offsets |
| [Montages and Slots](./montages.md) | The montage editor, sections, slots, groups, playing one |
| [Notifies](./notifies.md) | Every notify type and its settings, where they are received |
| [Blending, Layers and Additives](./blending.md) | Blend nodes, per-bone blending, additives, aim offsets |
| [Skeletal Controls and IK](./skeletal-controls.md) | Every bone-moving node and its settings |
| [Physics Nodes](./physics-nodes.md) | Anim Dynamics and Rigid Body |
| [Control Rig Node](./control-rig-node.md) | Running a Control Rig inside the Anim Graph |
| [Curves and Morph Targets](./curves.md) | Curves on clips and montages, what reads them, morph targets |
| [Debugging and Performance](./debugging-and-performance.md) | Watching the graph run, and what each setting costs |

## Where It Runs

The Event Graph and the pose are worked out on each player's game, for the entities that player sees. The server keeps montages in step, so a swing's hit lands when the animation says, and can work out poses itself when something on the server needs them: see [Client and Server](./animation-blueprint/index.md#client-and-server).
