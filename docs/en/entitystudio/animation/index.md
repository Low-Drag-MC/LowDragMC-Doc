# Animation

Every frame, ES works out a **pose** for each animated model: where every bone is. A pose can come from a single clip, or from a graph that blends many clips by what the entity is doing, plays one-off moves over them, and then adjusts bones directly: a head turned toward a target, feet on uneven ground, hair swinging.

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
| Clip | One recorded motion: `idle`, `walk_forward`, `swing_right` | [Animation Clips](./clips/index.md) |
| Animation Blueprint | An asset with two graphs: the Event Graph works out values, the Anim Graph turns them into a pose | [Animation Blueprints](./animation-blueprint/index.md) |
| Variables | The values in between: speed, direction, is it falling | [Variables](./animation-blueprint/variables.md) |
| State machine | States such as idle, move, jump, and when to go from one to another | [State Machines](./animation-blueprint/anim-graph/state-machines.md) |
| Blend space | Clips laid out along one or two values, blended by where the value is | [Blend Spaces](./blend-spaces/index.md) |
| Montage | A one-off move, played on top through a slot, then blended back out | [Montages](./montages/index.md) |
| Notify | A marker on a clip's timeline: a sound, an effect, an event | [Notifies](./clips/notifies.md) |
| Skeletal control | A node that moves bones directly: IK, look at, physics | [Skeletal Controls](./animation-blueprint/anim-graph/skeletal-controls.md) |
| Curve | A named number along a clip: drives node strengths and morph targets | [Curves and Morph Targets](./clips/curves.md) |

## Two Components

| Component | Plays | Use it for |
| --- | --- | --- |
| **Animation** | One clip, looping if the clip is set to loop | Props, idle decorations, a first test |
| **Animation Blueprint** | An Animation Blueprint asset | Anything that reacts: characters, mobs, bosses |

An object has one or the other: both pose the skeleton. Put it on the object above the bones, as `es_player` in [Your First Entity](../getting-started/first-entity.md). Both are described in full in [The Animation Blueprint Component](./animation-blueprint/component.md).

## What to Use for What

| You want | Use |
| --- | --- |
| Idle, walk and run blended by speed | A [blend space](./blend-spaces/index.md) |
| Walking in eight directions | A [2D blend space](./blend-spaces/index.md#_8-way-locomotion) |
| Separate phases: stand, move, jump, fall, land | A [state machine](./animation-blueprint/anim-graph/state-machines.md) |
| A sword swing, a drink, a hit reaction, over whatever else plays | A [montage](./montages/index.md) |
| The upper body doing something else than the legs | [Layered Blend Per Bone](./animation-blueprint/anim-graph/blending.md#layered-blend-per-bone) |
| Aim up and down on top of any pose | An [aim offset](./blend-spaces/aim-offsets.md) |
| Feet that do not slide at any speed | [Sync groups](./animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#sync-groups-and-markers), [Stride Warping](./animation-blueprint/anim-graph/feet-and-warping.md#stride-warping) |
| The head following a target | [Look At](./animation-blueprint/anim-graph/skeletal-controls.md#look-at) |
| Feet on stairs and slopes | [Foot Placement](./animation-blueprint/anim-graph/feet-and-warping.md#foot-placement), [Leg IK](./animation-blueprint/anim-graph/ik.md#leg-ik) |
| Hair or a tail that swings | [Anim Dynamics](./animation-blueprint/anim-graph/physics-nodes.md#anim-dynamics) |
| A ragdoll limb, a hit that throws an arm | [Rigid Body](./animation-blueprint/anim-graph/physics-nodes.md#rigid-body) |
| Bones set by rules of your own | The [Control Rig node](./animation-blueprint/anim-graph/control-rig-node.md) |
| A footstep sound, a dust puff | A [notify](./clips/notifies.md) |
| A gun or a mount swapping part of the graph | [Animation layers](./animation-blueprint/layers.md) |

## In This Chapter

The chapter follows what you edit: each asset type has its section, with everything that is set on it; the Animation Blueprint section ends with the Anim Graph and its nodes.

**[Animation Clips](./clips/index.md)**: one recorded motion, and everything laid on its timeline.

| Page | Covers |
| --- | --- |
| [Animation Clips](./clips/index.md) | Where clips come from, read-only clips and copies, Basic Settings |
| [The Clip Editor](./clips/clip-editor.md) | The panes, the preview, the timeline, keying bones, corrections, Edit in Sequence |
| [Root Motion](./clips/root-motion.md) | What travel is taken out of a clip, and who moves the entity |
| [Additive Clips](./clips/additive.md) | Clips that hold a difference, and the base pose it is measured from |
| [Notifies](./clips/notifies.md) | Every notify type and its settings, and where they are received |
| [Curves and Morph Targets](./clips/curves.md) | Curves on clips, what reads them, morph targets |
| [Sync Markers](./clips/sync-markers.md) | Landmarks that keep blended clips' feet together |

**[Blend Spaces](./blend-spaces/index.md)**: clips laid out on one or two values.

| Page | Covers |
| --- | --- |
| [Blend Spaces](./blend-spaces/index.md) | The editor, axes, samples, 8-way locomotion |
| [Aim Offsets](./blend-spaces/aim-offsets.md) | Additive aim poses laid over any pose, the Aim Offset node |

**[Montages](./montages/index.md)**: one-off moves played over the graph.

| Page | Covers |
| --- | --- |
| [Montages](./montages/index.md) | What a montage is, when to use one, the whole flow |
| [The Montage Editor](./montages/editor.md) | The panes, Basic Settings, slot tracks and segments |
| [Sections](./montages/sections.md) | Chains, loops, branches, jumping, a three-hit example |
| [Slots and Groups](./montages/slots-and-groups.md) | The Slot node, upper-body slots, groups, several montages at once |
| [Blending In and Out](./montages/blending.md) | Blend times and shapes, blend profiles, how a montage ends |
| [Additive and Dynamic Montages](./montages/additive-and-dynamic.md) | Montages added on top; playing a clip without a montage asset |
| [Notifies and Curves](./montages/notifies-and-curves.md) | Montage-only notifies, branching points, curves on a montage |
| [Playing Montages](./montages/playing.md) | Play Montage, Play Montage And Wait, component functions, Java |
| [Montage Events](./montages/events.md) | Started, blending out, ended, interrupted, notify begin and end |
| [Root Motion](./montages/root-motion.md) | A montage moving the body with the character's movement |
| [Multiplayer](./montages/multiplayer.md) | Who plays a montage, what other players see, prediction |

**[Animation Blueprints](./animation-blueprint/index.md)**: an entity's whole animation logic.

| Page | Covers |
| --- | --- |
| [Overview](./animation-blueprint/index.md) | What runs, in what order, on which side and thread; your first blueprint |
| [The Editor](./animation-blueprint/editor.md) | Every pane, Basic Settings, Preview Values, the canvas |
| [Variables](./animation-blueprint/variables.md) | Types, scope, replication, defaults, overrides |
| [The Event Graph](./animation-blueprint/event-graph.md) | Every event, reading the entity, helpers, functions |
| [Animation Layers](./animation-blueprint/layers.md) | Layers, linked layers, overlays |
| [Java Updates](./animation-blueprint/java-updates.md) | Vanilla Player and every variable it writes |
| [The Component](./animation-blueprint/component.md) | Every row of the Animation Blueprint and Animation components |
| [Debugging and Performance](./animation-blueprint/debugging-and-performance.md) | Watching a blueprint run, and what each setting costs |

**[The Anim Graph](./animation-blueprint/anim-graph/index.md)**: the pose, node by node.

| Page | Covers |
| --- | --- |
| [How It Works](./animation-blueprint/anim-graph/index.md) | Pose flow, pins and wires, settings as pins, alpha, errors |
| [Playing Clips and Blend Spaces](./animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md) | Sequence Player, Blend Space, sync groups |
| [Blending](./animation-blueprint/anim-graph/blending.md) | Blend nodes, per-bone blending, additives, cached poses, snapshots |
| [State Machines](./animation-blueprint/anim-graph/state-machines.md) | States, every transition setting, rules, crossfades |
| [Skeletal Controls](./animation-blueprint/anim-graph/skeletal-controls.md) | What every bone-moving node shares; Modify Bone, Look At, Apply Limits, Observe Bone |
| [IK](./animation-blueprint/anim-graph/ik.md) | Two Bone IK, Leg IK, FABRIK, CCDIK, Spline IK |
| [Feet and Warping](./animation-blueprint/anim-graph/feet-and-warping.md) | Foot Placement, Stride Warping, Orientation Warping, the leg nodes together |
| [Physics Nodes](./animation-blueprint/anim-graph/physics-nodes.md) | Anim Dynamics and Rigid Body |
| [Control Rig Node](./animation-blueprint/anim-graph/control-rig-node.md) | Running a Control Rig inside the Anim Graph |
| [Node Reference](./animation-blueprint/anim-graph/node-reference.md) | Every Anim Graph node with its pins and settings |

## Where It Runs

The Event Graph and the pose are worked out on each player's game, for the entities that player sees. The server keeps montages in step, so a swing's hit lands when the animation says, and can work out poses itself when something on the server needs them: see [Client and Server](./animation-blueprint/index.md#client-and-server).
