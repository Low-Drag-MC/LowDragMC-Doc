# Skeletal Controls

Clips are recorded in advance: they cannot know where the ground is, where a target stands, or that the left hand should stay on a two-handed sword. **Skeletal controls** are Anim Graph nodes that move bones directly, after the clips are blended. Each takes a pose in, changes some bones, and passes the pose on. This page covers what they all share (adding one, spaces, **Alpha**, **Performance**, gizmos) and the single-bone controls; the IK solvers and the leg nodes have pages of their own.

```mermaid
flowchart LR
    A["Blended pose"] --> S["Slot"]
    S --> B["Foot Placement"]
    B --> C["Leg IK"]
    C --> D["Look At"]
    D --> O["Output Pose"]
```

<figure>
<img src="/assets/entitystudio/animation/add-node-ik.webp" alt="Add Node in the Anim Graph, searched for ik: CCDIK, FABRIK, Leg IK, Spline IK, Two Bone IK">
<figcaption>Right-click the Anim Graph → <b>Add Node</b>, searched for <code>ik</code>.</figcaption>
</figure>

## The Nodes

Every node that moves bones, and where it is described:

| Node | Does | Described in |
| --- | --- | --- |
| **Modify Bone** | Sets, or adds to, one bone's position, rotation and scale | [Modify Bone](#modify-bone) |
| **Look At** | Turns one bone so one of its axes points at a point | [Look At](#look-at) |
| **Apply Limits** | Holds bones inside a range of angles | [Apply Limits](#apply-limits) |
| **Observe Bone** | Changes nothing: shows where a bone is at that point of the graph | [Observe Bone](#observe-bone) |
| **Two Bone IK** | Bends a two-bone limb so its end reaches a point | [IK](./ik.md#two-bone-ik) |
| **Leg IK** | Bends every leg so its foot reaches its IK foot bone | [IK](./ik.md#leg-ik) |
| **FABRIK** | Pulls a chain of any length onto a point | [IK](./ik.md#fabrik) |
| **CCDIK** | Turns a chain onto a point one joint at a time | [IK](./ik.md#ccdik) |
| **Spline IK** | Lays a chain along a curve you shape | [IK](./ik.md#spline-ik) |
| **Foot Placement** | Plants the feet on the ground under them and lowers the pelvis | [Feet and Warping](./feet-and-warping.md#foot-placement) |
| **Stride Warping** | Lengthens or shortens the stride so the feet do not slide | [Feet and Warping](./feet-and-warping.md#stride-warping) |
| **Orientation Warping** | Turns the lower body onto the direction of travel, the spine back | [Feet and Warping](./feet-and-warping.md#orientation-warping) |
| **Anim Dynamics** | A chain of bones that swings with simple physics: hair, a tail | [Physics Nodes](./physics-nodes.md#anim-dynamics) |
| **Rigid Body** | Simulates a Physics Asset's bodies on the pose | [Physics Nodes](./physics-nodes.md#rigid-body) |
| **Control Rig** | Runs a Control Rig asset on the pose | [The Control Rig Node](./control-rig-node.md) |

All of them are in **Add Node** under **Pose › Skeletal Controls**, except **Control Rig**, which is under **Pose › Control Rig**.

## Adding One

1. In the Anim Graph, right-click → **Add Node** → **Pose** → **Skeletal Controls**, or type part of the name.
2. Wire the pose to change into **Source**, and the node's **Pose** on to what comes next: the next control, or **Output Pose**.
3. Select the node. Its settings are in the **Inspector**: its bones first, then its own categories, then **Alpha** and **Performance**.
4. Fill each bone field: type the bone's name, or drag the bone from the **Skeleton** tab onto it. A name the previewed rig does not have turns red; it is kept, since the blueprint may be meant for another rig.

The node's title follows its main bone: `Look At: head`, `Two Bone IK: hand_l`.

| Rule | Why |
| --- | --- |
| Order matters | Each node works on the pose it is given. Foot Placement before Leg IK; Look At after anything that turns the spine, or the spine turns the head away again |
| After the **Slot** | A control only changes the pose wired into it. Placed before the Slot, a montage playing in that slot replaces its work |
| One bone, one owner | Two nodes writing the same bone: the later one decides, from what the earlier one left |

<figure>
<img src="/assets/entitystudio/animation/skeletal-control-inspector.webp" alt="A new Two Bone IK node selected: Source, Effector Location, Joint Target Location and Alpha pins; IK Bone, Lower Bone and the IK group in the Inspector">
<figcaption>A new <b>Two Bone IK</b> selected: its pins on the node, its settings in the graph's <b>Inspector</b> panel.</figcaption>
</figure>

## Spaces

Many settings ask which frame a position or rotation is given in. The same four choices appear everywhere:

| Space | Means | For `es_player` |
| --- | --- | --- |
| **World Space** | The level's coordinates, in blocks. In the blueprint's preview there is no level: it is the rig's own space | A point in the world: what the character looks at |
| **Component Space** | The rig's own space: the whole character's frame, which moves and turns with it | Origin on the ground between the feet, +Y up, −Z the way it faces, +X to its right |
| **Parent Bone Space** | The frame of the bone's parent | The numbers a clip keys for that bone |
| **Bone Space** | A bone's own frame: the node's bone, or the target bone named beside the setting | "Just in front of the right grip" |

Lengths in a rig ES imported are in blocks: the import bakes the model's scale into the bones. Rotations typed as three numbers are Euler degrees about X, then Y, then Z.

::: tip
Before typing a position, put an [Observe Bone](#observe-bone) on the bone and read where it is, in the space you are about to use.
:::

For `es_player` in Component Space, roughly: `hips` at (0, 0.70, 0), `chest` at (0, 1.11, 0), `head` at (0, 1.41, 0), `upper_arm_r` at (0.35, 1.29, 0), `hand_r` at (0.35, 0.76, 0), `foot_r` at (0.12, 0.12, 0). Its arms and legs hang straight down in the rest pose.

## Shared Settings

Every skeletal control ends with two categories, **Alpha** and **Performance**. Two exceptions:

| Node | Has |
| --- | --- |
| **Observe Bone** | No Alpha: it writes nothing. Performance only |
| **Anim Dynamics** | A plain **Alpha** pin, and neither category |

### Alpha

How strongly the control is applied: at **0** the pose passes through untouched, at **1** the control has its full effect, in between the bones it moved are blended back towards the animation. **Alpha Input Type** picks what drives it (a number, 1 while unwired on a skeletal control; a switch with a fade; or a curve, read off the pose flowing into the control this frame), and every type and row works as described in the Anim Graph's [Alpha](./index.md#alpha).

### Performance

| Setting | Default | What it does |
| --- | --- | --- |
| **LOD Threshold** | −1 | The last size bracket this control still runs at, −1 for every bracket. Brackets come from **Update Rate Optimization** on the Animation Blueprint component, by how big the entity is on screen: 0 for one filling it. 0 here means "only when close enough to see the difference". Past the threshold the control does not even read its pins |

With **Update Rate Optimization** off (the default) every entity is in bracket 0, so every control runs; it never applies in the editor's preview either. See the component's [Performance and Server](../component.md#performance-and-server) rows and [Performance](../debugging-and-performance.md#performance).

### Settings That Can Be Pins

Some rows have a small toggle at their right end, **Pin**. Ticked, the setting becomes an input pin on the node and the row's own editor hides; the graph drives it, and an unwired pin keeps the value the row had (see [Settings as Pins](./index.md#settings-as-pins)). Which settings can be pins is listed with each node. A few start as pins: Rigid Body's **External Force**, Orientation Warping's **Current Clip** and **Target Time**.

### Gizmos in the Preview

In the Animation Blueprint editor's preview, controls draw what they did, from their own solve. The **Gizmos** menu on the preview's top bar switches each kind:

| Row | Default | Means |
| --- | --- | --- |
| **Visible** | On | Draw this kind at all |
| **Show All** | Off | Draw it for every node rather than only the selected one. Matters for **Anim Dynamics** and **Rigid Body**, which otherwise draw only the node selected in the graph |

| Gizmo | Draws |
| --- | --- |
| **Look At** | Yellow: bone to where it looks this frame. Blue: to the target. Green: to the old target while it swings. Red arrow: the turned look-at axis, with a ring for **Look At Clamp** |
| **Two Bone IK** | The limb's three joints as an amber triangle; red lines from each to the joint target |
| **Leg IK** | Each leg foot to hip in green; a red cross on the IK foot it was bent onto. A leg the node dropped draws nothing |
| **FABRIK** / **CCDIK** | The chain it moved (green for FABRIK, blue for CCDIK); a red cross where the effector is |
| **Spline IK** | The curve in orange, its handles as pink crosses, the chain in green |
| **Foot Placement** | The animation's foot in blue; the placed foot red when planted, orange when replanted, green when free; a line down to the ground it plants on, with the unplant and replant circles |
| **Orientation Warping** | Red: where the body travels. Blue: where the animation travels (Graph mode). Green: where the lower body was turned |
| **Observed Bones** | A small axis triad on each observed bone: X red, Y green, Z blue |
| **Anim Dynamics** / **Rigid Body** | See [Physics Nodes](./physics-nodes.md#gizmos) |

::: info Pictures, not handles
The preview has no move tool: a gizmo cannot be dragged. To move a target, change what feeds it: a pin's value, or a variable in [Preview Values](../editor.md#preview-values).
:::

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/gizmos-menu.webp" alt="The Animation Blueprint preview with its Gizmos menu open, one entry per kind of gizmo, and a Look At's ring and yellow line on es_player's head">
<figcaption>The preview's <b>Gizmos</b> menu. Each entry opens to <b>Visible</b> and <b>Show All</b>.</figcaption>
</figure>

## Modify Bone

Sets, or adds to, one bone's translation, rotation and scale. Each of the three has its own mode and space, and every mode starts at **Ignore**: a fresh node moves nothing until you switch one on.

Use it for a bone driven by a number: a head turned by a variable, a bigger head, a tail raised by a stance. The built-in player turns its head, arms and wings with a row of Modify Bone nodes.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | The pose to change |
| **Translation** | Vector | 0, 0, 0 | The position, used as **Translation Mode** says |
| **Rotation** | Vector | 0, 0, 0 | The rotation as Euler degrees, used as **Rotation Mode** says |
| **Scale** | Vector | 1, 1, 1 | The scale, used as **Scale Mode** says |
| **Alpha** | Number | 1 | See [Alpha](#alpha) |
| **Pose** (out) | Pose | | The changed pose |

| Setting | Default | What it does |
| --- | --- | --- |
| **Bone to Modify** | Empty | The bone. Its children come along, as under any bone |
| **Translation Mode** | Ignore | **Ignore** leaves the animation's position; **Replace Existing** sets it to the pin; **Add to Existing** adds the pin to it |
| **Translation Space** | Component Space | The frame of the **Translation** pin. In **Bone Space** an added (0, 0.1, 0) moves the bone along itself |
| **Rotation Mode** | Ignore | **Replace Existing** sets the rotation to the pin; **Add to Existing** turns the bone by the pin on top of the animation |
| **Rotation Space** | Component Space | The frame of the **Rotation** pin |
| **Scale Mode** | Ignore | **Replace Existing** sets the scale; **Add to Existing** multiplies it by the pin |
| **Scale Space** | Component Space | The frame of the **Scale** pin |

Scale is applied first, then rotation, then translation. None of these settings can be a pin.

::: warning
- **Replace Existing** throws the animation's value away for that channel. To keep the clip's motion and add yours, use **Add to Existing**.
- One node turns about X, then Y, then Z. A head that both nods and turns, done in one node, rolls when turned aside: use two nodes, pitch first, then yaw over it, as the built-in player does.
:::

**Example: turn `es_player`'s head by a variable**

1. In `my_anim`, add a **Vector** variable `HeadTurn`.
2. Between the locomotion and **Output Pose**, add **Modify Bone**. **Bone to Modify**: `head`.
3. **Rotation Mode**: **Add to Existing**. **Rotation Space**: **Component Space**.
4. Drag `HeadTurn` onto the graph and wire it into **Rotation**.
5. In **Preview Values**, set `HeadTurn`: (0, −30, 0) turns the head 30° to its right, (0, 30, 0) to its left, (−20, 0, 0) tips it to look down.

## Look At

Turns one bone so that one of its axes points at a point: a head following a target, a turret tracking, an eye.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Look At Location** | Vector | 1, 0, 0 | The point to look at: in the world, or, with **Look At Target** set, an offset in that bone's own space |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

Can be pins: **Look At Clamp**, **Interpolation Time**, **Interpolation Trigger Threshold**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Bone to Modify** | Empty | The bone that turns. Its children come along |
| **Target** › **Look At Target** | Empty | A bone to look at. Set, the pin is an offset in that bone's space; empty, the pin is a point in the world |
| **Look At Axis** › **Axis** | 0, 1, 0 | The bone's axis that is pointed at the target. Normalised when read; a zero vector falls back to the default |
| **Look At Axis** › **In Local Space** | On | On, the axis is the bone's own and turns with it. Off, it is a fixed direction in the rig's space |
| **Use Look Up Axis** | Off | Keep the look in the plane perpendicular to the **Look Up Axis**: a head that turns but never tilts |
| **Look Up Axis** | 1, 0, 0 (local) | The axis the look is kept perpendicular to |
| **Interpolation Type** | Linear | The shape of the swing to a new target: **Linear**, **Cubic**, **Sinusoidal**, **Ease In Out Exponent 2** to **5** |
| **Look At Clamp** | 0 | The most the axis may turn away from where the animation has it, in degrees. 0 is no limit. A target further round is looked towards, not at |
| **Interpolation Time** | 0 | Seconds the look takes to swing from the old target to a new one. 0 snaps |
| **Interpolation Trigger Threshold** | 0 | How far the target must move, in blocks, to count as a new target and start a swing. 0 follows every move |

::: warning
- The default axis, +Y, runs along the bone. On a head that is the top of the head pointing at the target. Set the axis to the way the face points.
- An unwired **Look At Location** is (1, 0, 0), a point near the world's origin: in the game, the head turns towards it. Wire the pin.
- With **Interpolation Time** above 0, the very first swing starts from the rig's origin.
- The turn is added to the animation's. Put Look At after anything that moves the spine.
:::

**Example: `es_player` looks at a point**

1. Add a **Vector** variable `LookTarget`, default (0, 1.6, −2).
2. After the locomotion (and the Slot), add **Look At**. **Bone to Modify**: `head`.
3. **Look At Axis**: **Axis** (0, 0, −1), **In Local Space** off: the way `es_player` faces, in the rig's space.
4. **Look At Clamp** 70, **Interpolation Time** 0.2, **Interpolation Type** **Sinusoidal**.
5. Wire `LookTarget` into **Look At Location**.
6. In the preview the body stands at the origin, so (0, 1.6, −2) is two blocks in front, at eye height. Change `LookTarget` in **Preview Values**: (2, 1.6, −1) is ahead and to its right; (−1, 1.6, 2) is behind it on its left, past the clamp, so the head turns 70° and stops.
7. In the game, write `LookTarget` from the Event Graph every update: a position in the world.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/look-at.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/look-at.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/look-at.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/look-at.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Here the point is typed straight into <b>Look At Location</b> rather than wired from a variable, and <b>Interpolation Type</b> is left at <b>Linear</b>. The red ring is the clamp; the yellow line is where the head looks.</figcaption>
</figure>

## Apply Limits

Holds bones inside a range of angles each, measured from the bind pose. Put it after the controls that might push a joint too far (IK, Look At, Modify Bone) to keep their result inside what the joint can do.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

The **Limits** list holds one row per bone; **+** adds one.

| Row setting | Default | What it does |
| --- | --- | --- |
| **Bone** | Empty | The bone kept inside the range |
| **Limit Min** | −180, −180, −180 | How far it may turn from its bind pose in the negative direction, degrees about X, then Y, then Z (the reading Modify Bone's rotation uses). −180 on an axis leaves that axis free |
| **Limit Max** | 180, 180, 180 | The same in the positive direction. Both 0 on an axis pins it to the bind pose |
| **Offset** | 0, 0, 0 | Moves the whole range, so a limit can sit around something other than the bind pose |

Rows are applied parent first, whatever order they are listed in, so limiting two bones of one chain works. A bone the rig does not have is skipped; a node whose bones are all missing does nothing.

::: warning
**Offset** is set here, not on a pin: a range that has to move while the game runs cannot be expressed yet.
:::

**Example**: after the [Look At](#look-at) above, add **Apply Limits** with one row: **Bone** `head`, **Limit Min** (−40, −70, −10), **Limit Max** (40, 70, 10). The head may nod 40° and turn 70° either way, and barely roll.

## Observe Bone

Reads one bone out of the pose at the point it sits in the graph, and shows the numbers. It moves nothing: it is the tool the other controls are tuned with.

| Pin | Type | What |
| --- | --- | --- |
| **Source** | Pose | |
| **Pose** (out) | Pose | The same pose, untouched |

| Setting | Default | What it does |
| --- | --- | --- |
| **Bone to Observe** | Empty | The bone to read. The node's title names it, so several can be told apart |
| **Skeletal Control** › **Display Space** | Component Space | The frame of the readout: **Component Space** (the rig's, what every control works in), **Parent Bone Space** (the bone's own local transform, what the animation keyed), **World Space** (adds the entity's place in the level), **Bone Space** (the bone against itself: identity unless **Relative to Ref Pose** is on) |
| **Skeletal Control** › **Relative to Ref Pose** | Off | Show the difference from the bind pose instead. Reads cleanly in Parent Bone Space |
| **Observed** › **Translation** | | Where the bone is, in the display space |
| **Observed** › **Rotation** | | How it is turned, Euler degrees about X, then Y, then Z |
| **Observed** › **Scale** | | 1, 1, 1 unless something scales it |

The readout follows the live preview. It shows dashes (`---`) until the preview has evaluated.

::: tip Before and after
The readout is the bone at the node's place in the graph; the triad in the preview is the bone in the final pose. Put an Observe Bone before an IK and the two differ by exactly what the IK did.
:::

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/observe-bone.webp" alt="An Observe Bone on hand_r selected after a Two Bone IK: Display Space Component Space, and the Observed rows with the translation, rotation and scale it reads">
<figcaption>An <b>Observe Bone</b> on <code>hand_r</code>, placed after the <a href="./ik.html#two-bone-ik">Two Bone IK</a> example on the IK page.</figcaption>
</figure>

## Next

- [IK](./ik.md): Two Bone IK, Leg IK, FABRIK, CCDIK and Spline IK.
- [Feet and Warping](./feet-and-warping.md): Foot Placement, Stride Warping, Orientation Warping, and the leg nodes together.
- [Physics Nodes](./physics-nodes.md) and [The Control Rig Node](./control-rig-node.md): the other bone-moving nodes.
