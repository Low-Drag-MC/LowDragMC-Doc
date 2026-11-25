# Blending, Layers and Additives

The Anim Graph's pose nodes take poses in and give one pose out. This page covers the ones that mix poses: by a weight, by a choice, by bone, or by adding one pose's difference on top of another.

## Mixing Two or More Poses

| Node | Does | Use it for |
| --- | --- | --- |
| **Blend** | Mixes A and B: **Alpha** 0 is all A, 1 is all B | A gradual change: tired walk vs fresh walk |
| **Blend Poses by Bool** | Picks between two poses on a true-or-false, fading over its own blend time | Armed or not, in water or not |
| **Blend Poses by Int** | Picks one of several poses by a number, fading into each over its **Blend Time** | A stance, a weapon kind |
| **Blend Space** | Mixes clips laid out by one or two numbers | Speed and direction, see [Blend Spaces](./blend-spaces.md) |

**Blend Poses by Int** settings:

| Setting | Means |
| --- | --- |
| **Pose Count** | How many pose pins it has |
| **Blend Time N** | How long fading into pose N takes |
| **Blend Type** | The shape of the fade: Hermite Cubic by default, or a drawn curve with **Custom** |
| **Blend Profile** | A blend profile of the skeleton: some bones fade faster than others |
| **Child Update Mode** | What the poses not shown do: pause and resume, restart when they come back, or keep playing unseen |

## Layered Blend Per Bone

Blends two poses with a different weight per bone: the legs keep walking while the spine and arms do something else, such as `hold_right` from `es_player.glb`.

```mermaid
flowchart LR
    W["Locomotion"] --> B["Base"]
    H["hold_right"] --> L["Blend 0: from spine"]
    B --> X["Layered Blend Per Bone"]
    L --> X
    X --> O["Output Pose"]
```

| Pin or setting | Is |
| --- | --- |
| **Base** | The pose everything falls back to |
| **Blend N** | A pose the chosen bones take |
| **Weight N** | An overall multiplier for that layer |
| **Bones** (per layer) | The bones it starts from, each with a **Depth**: 0 is that bone and everything under it at full weight; 3 ramps in over three joints; -1 takes a bone back out |
| **Blend Mask** | Instead of bones, a mask: a blend profile of the skeleton set to Blend Mask mode, with a weight per bone |

Drag a bone from the **Skeleton** tab of the blueprint editor onto a node's bone list, or a profile onto a **Blend Mask** row.

## Cached Poses

**Save Cached Pose** works out a branch once and stores it under a name; **Use Cached Pose** reads it back, as many times as you need. Without it, one branch wired into three places is worked out three times: a whole locomotion state machine, for instance, used as both the base and the legs of a layered blend.

## Additive Animation

An **additive** clip does not hold a pose: it holds a difference, such as "lean 10° left" or "breathe in". Added on top of any pose, it moves that pose by the same amount.

| Clip setting (Basic Settings) | Means |
| --- | --- |
| **Additive** | **Not additive**, **Local space** (each bone relative to its parent), or **Mesh space rotation** (rotations in the model's own frame, for aiming) |
| **Base Pose** | What the difference is taken from: the skeleton's rest pose, a frame of another clip (**Base Animation**, **Base Frame**), or a frame of this clip |

| Node | Does |
| --- | --- |
| **Apply Additive** | Adds an additive pose to a base pose, by **Alpha** |
| **Apply Mesh Space Additive** | The same for a mesh-space additive |
| **Make Dynamic Additive** | Turns two ordinary poses into the difference between them, at run time |

## Aim Offsets

An **Aim Offset** node leans the upper body toward where the character looks, on top of whatever it is doing. It samples a blend space of **Mesh space rotation** additive clips by two angles:

| Pin | Is |
| --- | --- |
| **Base** | The pose to lean: walking, standing… |
| **X** | Yaw: how far the look is turned from where the body faces |
| **Y** | Pitch |
| **Alpha** | How much of the lean |

`es_player.glb` has aim poses for a bow: `bow_aim_left`, `bow_aim_right` and their `_up_` and `_down_` versions. Set them to **Mesh space rotation**, lay them out in a 2D blend space by yaw and pitch, and use that blend space in an Aim Offset node.

## Animation Layers

An **animation layer** is a named hole in the graph that another blueprint can fill: a sword's blueprint fills the character's "upper body" layer, a bow's fills it differently, and the character's own graph never changes.

| Step | Where |
| --- | --- |
| Declare a layer | **Animation Layers** → **+** in the Blueprint tab: a name and its **Input Poses** |
| Use it | A **Linked Anim Layer** node in the Anim Graph, by the layer's name |
| Fill it | Another blueprint with a layer of the same name; inside, **Input Pose** is the pose handed in |
| Swap what fills it | **Layer Overlay** on the Animation Blueprint component: the blueprints that supply the layers |

## Pose Snapshot

**Pose Snapshot** gives back a pose a script saved by name with **Save Pose Snapshot**: what a body getting up from a ragdoll blends out of.
