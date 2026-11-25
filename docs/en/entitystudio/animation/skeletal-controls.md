# Skeletal Controls and IK

Clips are recorded in advance; they cannot know where the ground is, where the target stands, or how a cape should swing. **Skeletal controls** are Anim Graph nodes that move bones directly, after the clips are blended: they take a pose in and give the adjusted pose out.

```mermaid
flowchart LR
    A["Blended pose"] --> B["Foot Placement"]
    B --> C["Look At"]
    C --> D["Anim Dynamics"]
    D --> O["Output Pose"]
```

They are under **Pose › Skeletal Controls** in **Add Node**. Put them after the blending and before **Output Pose**; each one works on the pose it is given, so their order matters.

<figure>
<img src="/assets/entitystudio/animation/add-node-ik.webp" alt="Add Node in the Anim Graph, searched for ik: CCDIK, FABRIK, Leg IK, Spline IK, Two Bone IK">
<figcaption>Right-click the Anim Graph → <b>Add Node</b>, searched for <code>ik</code>.</figcaption>
</figure>

## What They All Share

| Setting | Means |
| --- | --- |
| **Alpha** | How much of the change is applied, from 0 to 1 |
| **Alpha Input Type** | What drives it: **Float Value** (the **Alpha** pin), **Bool Value** (an **Enabled** pin, faded in and out), or **Anim Curve Value** (a curve of the playing clips, see [Curves](./curves.md)) |
| **LOD Threshold** | Skip it on entities small on screen: the last size bracket it still runs at, `-1` for all. See [Performance](./debugging-and-performance.md#performance) |

Selecting a skeletal control draws what it does in the editor's preview: its target, its chain, its limits.

## Moving a Bone

| Node | Does |
| --- | --- |
| **Modify Bone** | Sets a bone's position, rotation or scale, or adds to them, in the space you choose |
| **Look At** | Turns a bone, usually the head, to face a target |
| **Apply Limits** | Keeps bones' rotations inside limits, after something else may have pushed them out |
| **Observe Bone** | Changes nothing: shows a bone's position and rotation on the node, to check what the pose is |

## IK

IK (inverse kinematics) works backwards from where the end of a limb should be to how the joints before it must bend.

| Node | Chain | Use it for |
| --- | --- | --- |
| **Two Bone IK** | Two bones and their end: upper arm, forearm, hand | A hand on a handle, a foot on a step. A pole target says which way the elbow or knee points |
| **Leg IK** | Each leg, bent so its foot reaches its own IK foot bone | Feet that follow IK bones animated in the clips |
| **FABRIK** | Any length, pulled onto a target | Reaching: a tentacle, a crane arm |
| **CCDIK** | Any length, turned onto a target one joint at a time | Chains that bend joint by joint: a tail, a spine |
| **Spline IK** | Any length, bent along a curve | Spines, tails, necks bent smoothly |
| **Foot Placement** | Both feet and the pelvis | Feet planted on the ground under them; the pelvis lowers to match |

## Locomotion Fixes

| Node | Does |
| --- | --- |
| **Stride Warping** | Makes the feet cover the ground the body covers, at the clip's own cadence, so feet do not slide when the entity moves faster or slower than the clip |
| **Orientation Warping** | Turns the lower body onto the direction of travel and the spine back: moving sideways with forward clips |

## Physics

| Node | Simulates | Needs |
| --- | --- | --- |
| **Anim Dynamics** | A chain of bones with simple physics: a cape, hair, a tail, a hanging lantern | Nothing else: its bodies, limits and forces are set on the node |
| **Rigid Body** | The bodies of a physics asset: loose parts, a whole ragdoll | A **Physics Asset**, the one on the Animation Blueprint component or the node's own |

In the editor, selecting Anim Dynamics draws its chain where the simulation has it, which is not where the animation put it: that difference is the effect.

## Control Rig

The **Control Rig** node (under **Pose › Control Rig**) runs a **Control Rig** asset on the pose: a graph of its own that sets bones by rules, such as "keep the hand on the weapon" or "lean into the turn". Drag a Control Rig asset from Resources onto the Anim Graph to make one.

| Setting group | Holds |
| --- | --- |
| **Settings** | Whether the rig starts from the incoming pose and curves, or from the skeleton's rest pose |
| **Pins** | Rig variables shown as pins on the node, to feed them from the Anim Graph |
| **Curves** | **Curves to Variables** and **Variables to Curves**: the rig reading and writing clip curves |

A Control Rig is an asset of its own, edited in its own editor (Resources → **Animation** → **Control Rig**).
