# Animation

Every frame, ES works out a **pose** for each animated model: where every bone is. A pose can come from a single clip, or from a graph that blends many clips by what the entity is doing, plays one-off moves over them, and then adjusts bones directly: a head turned toward a target, feet on uneven ground.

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

| Part | Is | Page |
| --- | --- | --- |
| Clip | One recorded motion: `idle`, `walk_forward`, `swing_right` | [Clips and Root Motion](./clips.md) |
| Animation Blueprint | An asset with two graphs: the Event Graph works out values, the Anim Graph turns them into a pose | [Animation Blueprints](./animation-blueprints.md) |
| Variables | The values in between: speed, direction, is it falling | [Animation Blueprints](./animation-blueprints.md#variables) |
| State machine | States such as idle, move, jump, and when to go from one to another | [State Machines](./state-machines.md) |
| Blend space | Clips laid out along one or two values, blended by where the value is | [Blend Spaces](./blend-spaces.md) |
| Montage | A one-off move, played on top through a slot, then blended back out | [Montages and Slots](./montages.md) |
| Notify | A marker on a clip's timeline: a sound, an effect, an event | [Notifies](./notifies.md) |
| Skeletal control | A node that moves bones directly: IK, look at, physics | [Skeletal Controls and IK](./skeletal-controls.md) |

## Two Components

| Component | Plays | Use it for |
| --- | --- | --- |
| **Animation** | One clip, on a loop | Props, idle decorations, a first test |
| **Animation Blueprint** | An Animation Blueprint asset | Anything that reacts: characters, mobs, bosses |

An object has one or the other: both pose the skeleton. Put it on the object above the bones, as `es_player` in [Your First Entity](../getting-started/first-entity.md).

## What to Use for What

| You want | Use |
| --- | --- |
| Idle, walk and run blended by speed | A [blend space](./blend-spaces.md) |
| Separate phases: stand, move, jump, fall, land | A [state machine](./state-machines.md) |
| A sword swing, a drink, a hit reaction, over whatever else plays | A [montage](./montages.md) |
| The upper body doing something else than the legs | [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) |
| Aim up and down on top of any pose | An [aim offset](./blending.md#aim-offsets) |
| The head following a target | [Look At](./skeletal-controls.md) |
| Feet on stairs and slopes | [Foot Placement or Leg IK](./skeletal-controls.md#ik) |
| A cape, hair or a tail that swings | [Anim Dynamics](./skeletal-controls.md#physics) |
| A footstep sound, a dust puff | A [notify](./notifies.md) |

## Where It Runs

The Event Graph and the pose are worked out on each player's game, for the entities that player sees. The server keeps montages in step, so a swing's hit lands when the animation says, and can work out poses itself when something on the server needs them: see [Debugging and Performance](./debugging-and-performance.md#performance).
