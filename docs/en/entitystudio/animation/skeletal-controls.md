# Skeletal Controls and IK

Clips are recorded in advance: they cannot know where the ground is, where a target stands, or that the left hand should stay on a two-handed sword. **Skeletal controls** are Anim Graph nodes that move bones directly, after the clips are blended. Each takes a pose in, changes some bones, and passes the pose on.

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

| Node | Does | Section |
| --- | --- | --- |
| **Modify Bone** | Sets, or adds to, one bone's position, rotation and scale | [Modify Bone](#modify-bone) |
| **Look At** | Turns one bone so one of its axes points at a point | [Look At](#look-at) |
| **Apply Limits** | Holds bones inside a range of angles | [Apply Limits](#apply-limits) |
| **Observe Bone** | Changes nothing: shows where a bone is at that point of the graph | [Observe Bone](#observe-bone) |
| **Two Bone IK** | Bends a two-bone limb so its end reaches a point | [Two Bone IK](#two-bone-ik) |
| **Leg IK** | Bends every leg so its foot reaches its IK foot bone | [Leg IK](#leg-ik) |
| **FABRIK** | Pulls a chain of any length onto a point | [FABRIK](#fabrik) |
| **CCDIK** | Turns a chain onto a point one joint at a time | [CCDIK](#ccdik) |
| **Spline IK** | Lays a chain along a curve you shape | [Spline IK](#spline-ik) |
| **Foot Placement** | Plants the feet on the ground under them and lowers the pelvis | [Foot Placement](#foot-placement) |
| **Stride Warping** | Lengthens or shortens the stride so the feet do not slide | [Stride Warping](#stride-warping) |
| **Orientation Warping** | Turns the lower body onto the direction of travel, the spine back | [Orientation Warping](#orientation-warping) |
| **Anim Dynamics** | A chain of bones that swings with simple physics: hair, a tail | [Physics Nodes](./physics-nodes.md#anim-dynamics) |
| **Rigid Body** | Simulates a Physics Asset's bodies on the pose | [Physics Nodes](./physics-nodes.md#rigid-body) |
| **Control Rig** | Runs a Control Rig asset on the pose | [The Control Rig Node](./control-rig-node.md) |

All of them are in **Add Node** under **Pose › Skeletal Controls**, except **Control Rig**, which is under **Pose › Control Rig**.

## Adding One

1. In the Anim Graph, right-click → **Add Node** → **Pose** → **Skeletal Controls**, or type part of the name.
2. Wire the pose to change into **Source**, and the node's **Pose** on to what comes next: the next control, or **Output Pose**.
3. Select the node. Its settings are in the **Inspector**: its bones first, then its own categories, then **Alpha** and **Performance**.
4. Fill each bone field: type the bone's name, or drag the bone from the **Skeleton** panel onto it. A name the previewed rig does not have turns red; it is kept, since the blueprint may be meant for another rig.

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

Alpha is how strongly the control is applied. At **0** the pose passes through untouched; at **1** the control has its full effect; in between, the bones it moved are blended back towards the animation.

**Alpha Input Type** decides what drives it. Changing it changes the pin on the node.

| Alpha Input Type | Pin on the node | Rows shown | Use it for |
| --- | --- | --- | --- |
| **Float Value** (default) | **Alpha**, a number, 1 when unwired | **Alpha Scale Bias**, **Alpha Scale Bias Clamp** | A weight the Event Graph works out: an aim strength, a fade |
| **Bool Value** | **Enabled**, true when unwired | **Blend Settings** | On or off, with a fade: hand IK while a two-handed weapon is drawn |
| **Anim Curve Value** | None | **Alpha Curve Name**, **Alpha Scale Bias Clamp** | The clips say when: a `FootIK` curve keyed 1 while the foot is planted. See [Curves](./curves.md) |

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/alpha-input-type.webp" alt="A Look At selected: the Alpha category open, its Alpha Input Type list showing Float Value, Bool Value and Anim Curve Value">
<figcaption><b>Alpha Input Type</b>, in the node's <b>Alpha</b> category.</figcaption>
</figure>

#### Float Value

The pin's value goes through **Alpha Scale Bias Clamp** (below), then **Alpha Scale Bias**, then is clamped to 0..1.

| Setting | Default | What it does |
| --- | --- | --- |
| **Alpha Scale Bias** › **Scale** | 1 | Multiplies the value. −1 flips it |
| **Alpha Scale Bias** › **Bias** | 0 | Added after the scale. **Scale** −1 with **Bias** 1 turns an alpha upside down: 1 − alpha |

#### Bool Value

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend In Time** | 0 | Seconds from off to full strength when **Enabled** turns true. 0 snaps |
| **Blend Out Time** | 0 | Seconds from full strength to off when **Enabled** turns false. 0 snaps |
| **Blend Option** | Hermite Cubic | The shape of the fade: the same list a transition's blend mode offers, from **Linear** to **Exponential In Out**, and **Custom** |
| **Custom Curve** | Empty (a straight line) | The shape a **Custom** fade follows: left to right the fade's progress, bottom to top the strength. **Shift**+click adds a key, drag moves one, **Delete** removes; double-click opens the full curve editor; **Load** copies in a preset. Read only when **Blend Option** is **Custom** |

The first frame always snaps: a node that starts enabled starts at full strength.

#### Anim Curve Value

| Setting | Default | What it does |
| --- | --- | --- |
| **Alpha Curve Name** | Empty | The curve to read. A skeletal control reads it off the pose flowing in, blended from whatever is playing. A name nothing plays reads 0, and the control stays off |

`FootIK` is the customary name for a foot's curve. How curves are keyed and blended: [Curves](./curves.md).

#### Alpha Scale Bias Clamp

Shared by **Float Value** and **Anim Curve Value**. Four stages, in this order, each behind its own switch and off by default:

```mermaid
flowchart LR
    V["Value"] --> M["Map Range"]
    M --> S["Scale and Bias"]
    S --> C["Clamp Result"]
    C --> I["Interp Result"]
    I --> A["Alpha"]
```

| Setting | Default | What it does |
| --- | --- | --- |
| **Map Range** | Off | Remap the value from the in range onto the out range first, unclamped. For a curve keyed 0..100 that should read 0..1 |
| **In Range Min** / **In Range Max** | 0 / 1 | The values that map to the out range's ends. An empty in range (min = max) maps everything at or past the max to 1, the rest to 0 |
| **Out Range Min** / **Out Range Max** | 0 / 1 | What they become |
| **Scale** | 1 | Multiplies the value after the mapping |
| **Bias** | 0 | Added after the scale |
| **Clamp Result** | Off | Keep the value between **Clamp Min** and **Clamp Max** |
| **Clamp Min** / **Clamp Max** | 0 / 1 | The floor and ceiling |
| **Interp Result** | Off | Ease towards the value instead of jumping, at one speed going up and another coming down |
| **Interp Speed Increasing** | 10 | How fast it climbs, as a fraction of the remaining gap per second: 10 closes most of it in a tenth of a second. 0 arrives at once |
| **Interp Speed Decreasing** | 10 | The same on the way down |

::: warning A curve alpha is not clamped
A Float alpha is clamped to 0..1 at the very end whatever these rows say. A Curve alpha is not: a curve keyed above 1 overdrives the control. Key curves 0..1, or turn **Clamp Result** on.
:::

::: tip IK that fades in and drops off at once
**Interp Result** on, **Interp Speed Increasing** 10, **Interp Speed Decreasing** 0.
:::

### Performance

| Setting | Default | What it does |
| --- | --- | --- |
| **LOD Threshold** | −1 | The last size bracket this control still runs at, −1 for every bracket. Brackets come from **Update Rate Optimization** on the Animation Blueprint component, by how big the entity is on screen: 0 for one filling it. 0 here means "only when close enough to see the difference". Past the threshold the control does not even read its pins |

With **Update Rate Optimization** off (the default) every entity is in bracket 0, so every control runs; it never applies in the editor's preview either. See the component's [Performance and Server](./animation-blueprint/component.md#performance-and-server) rows and [Performance](./debugging-and-performance.md#performance).

### Settings That Can Be Pins

Some rows have a small toggle at their right end, **Pin**. Ticked, the setting becomes an input pin on the node and the row's own editor hides; the graph drives it, and an unwired pin keeps the value the row had (see [Settings as Pins](./animation-blueprint/anim-graph.md#settings-as-pins)). Which settings can be pins is listed with each node. A few start as pins: Rigid Body's **External Force**, Orientation Warping's **Current Clip** and **Target Time**.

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
The preview has no move tool: a gizmo cannot be dragged. To move a target, change what feeds it: a pin's value, or a variable in [Preview Values](./animation-blueprint/editor.md#preview-values).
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
<figcaption>An <b>Observe Bone</b> on <code>hand_r</code>, placed after the <a href="#two-bone-ik">Two Bone IK</a> described below.</figcaption>
</figure>

## IK

IK (inverse kinematics) works backwards: from where the end of a limb should be, to how the joints before it must bend.

| Node | Chain | Goal | Use it for |
| --- | --- | --- | --- |
| **Two Bone IK** | Exactly two bones and their end | A point, and a point the elbow or knee bends towards | A hand on a handle, a hand on a second grip, one foot on a step |
| **Leg IK** | Each leg in a list | A bone already in the pose (the IK foot) | The end of a foot placement or stride warping setup |
| **FABRIK** | Any length | A point | Reaching: an arm of three bones, a crane, a tentacle |
| **CCDIK** | Any length, joint by joint | A point | Chains that curl: a tail, a spine leaning in |
| **Spline IK** | Any length | A curve you shape | Spines, necks and tails bent smoothly |

## Two Bone IK

Bends a limb of two bones so its end reaches the effector. The **IK Bone** is the end of the limb (a hand, a foot); its parent and grandparent are the two bones that bend. The joint target says which way the elbow or knee points.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Effector Location** | Vector | 0, 0, 0 | Where the end of the limb should reach, in **Effector Location Space** |
| **Joint Target Location** | Vector | 0, 0, 0 | A point the elbow or knee bends towards, in **Joint Target Location Space** |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

| Setting | Default | What it does |
| --- | --- | --- |
| **IK Bone** | Empty | The end of the limb: the wrist, the ankle |
| **Lower Bone** | Empty | Leave empty: the IK bone's two parents are the limb. Set it when the IK bone is a marker sitting at the shin's tail rather than a joint: the shin goes here, the limb is the shin and its parent, and the marker is never written |
| **IK** › **Allow Stretching** | Off | Let the limb grow past its length rather than fall short of a far goal. Off, a goal out of reach straightens the limb towards it |
| **IK** › **Start Stretch Ratio** | 1 | The reach, as a fraction of the limb's length, past which stretching starts. 0.9 eases it in |
| **IK** › **Max Stretch Scale** | 1.2 | How long the limb may become: 1.2 is a fifth longer at most |
| **IK** › **Allow Twist** | On | Off, the bones keep the twist about their own axis the animation gave them: what stops a knee rolling as the goal moves |
| **IK** › **Twist Axis** | 0, 1, 0 | The bone's own axis twist is measured about, when **Allow Twist** is off |
| **Effector** › **Effector Location Space** | Component Space | The frame of **Effector Location**. In **Bone Space** it is an offset from the **Effector Target** bone: at zero the limb reaches for that bone |
| **Effector** › **Effector Target** | Empty | The bone **Effector Location** is relative to, in the two bone spaces |
| **Effector** › **Take Rotation from Effector Space** | Off | The end bone takes the effector bone's rotation (bone spaces only) |
| **Effector** › **Maintain Effector Rel Rot** | Off | The end bone keeps its rotation relative to the bone above it, so a foot stays at its angle to the shin. Off, it keeps its rotation in the rig's space |
| **Joint Target** › **Joint Target Location Space** | Component Space | The frame of **Joint Target Location** |
| **Joint Target** › **Joint Target** | Empty | The bone **Joint Target Location** is relative to, in the bone spaces. A rig may carry a bone in front of each knee for this |

::: warning
- Both pins unwired are (0, 0, 0) in Component Space: the ground between the feet. A fresh node pulls the hand down to the floor and bends the elbow towards it. Set both before judging the result.
- There is no joint limit: a goal behind the knee folds it backwards. Leg IK has the limit.
:::

**Example: `es_player`'s left hand on the right hand's grip**

For a two-handed weapon held in `grip_r`:

1. After the Slot, add **Two Bone IK**. **IK Bone**: `hand_l` (the limb is `lower_arm_l` and `upper_arm_l`).
2. **Effector Location Space**: **Bone Space**; **Effector Target**: `grip_r`. With **Effector Location** at (0, 0, 0) the left hand goes to the grip; nudge it with the pin, in the grip's own frame.
3. **Joint Target Location Space**: **Component Space**; **Joint Target Location** (−0.6, 1.0, 0.3): out to its left and behind, so the elbow points out.
4. **Alpha Input Type**: **Bool Value**; wire a Bool variable `TwoHanded` into **Enabled**; **Blend In Time** and **Blend Out Time** 0.15.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/two-bone-ik.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/two-bone-ik.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/two-bone-ik.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/two-bone-ik.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Steps 1 to 3 on a blueprint playing <code>hold_right</code>, with <b>Alpha</b> typed between 0 and 1 rather than switched by a variable. The amber triangle is the limb; the red lines go to the joint target.</figcaption>
</figure>

## Leg IK

Bends each leg so its foot reaches its IK foot bone. Every goal is a bone already in the pose, usually one a [Foot Placement](#foot-placement) or [Stride Warping](#stride-warping) before it moved, so the node has no pins of its own.

Leg IK knows a knee from an elbow: a minimum angle so the leg never folds onto itself, a remembered bend direction for when the leg is too straight to tell, soft IK so the knee does not pop at full extension, and a twist correction that turns the leg to match the IK foot's facing.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

Can be pins: **Soft Percent Length**, **Soft Alpha**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Settings** › **Reach Precision** | 0.001 | How close the foot must be to the IK bone to count as reached. A foot within this is left alone |
| **Settings** › **Max Iterations** | 12 | The iteration cap for a leg of more than two bones. A two-bone leg solves in one step |
| **Settings** › **Soft Percent Length** | 1 | Below 1, the foot approaches full extension softly from this fraction of the leg's length on, so the knee does not pop straight. 1 is off; 0.97 is a good start |
| **Settings** › **Soft Alpha** | 1 | How much of the softening applies |

The **Legs** list holds one row per leg, titled by its FK foot bone; **+** adds one.

| Row setting | Default | What it does |
| --- | --- | --- |
| **IK Foot Bone** | Empty | The goal: the bone the foot is put on. Whatever moved it decided where the foot goes |
| **FK Foot Bone** | Empty | The foot of the leg that bends. The leg is this bone and **Num Bones in Limb** of its parents |
| **Lower Bone** | Empty | Set it to the shin when the FK foot is a marker at the shin's tail: the foot is then the shin's tail, where the marker sat in the bind pose |
| **Num Bones in Limb** | 2 | Bones above the foot that belong to the leg: a knee and a hip. A leg of fewer than three joints in all is dropped |
| **Min Rotation Angle** | 15 | With the rotation limit on, the knee never closes past this many degrees |
| **Foot Bone Forward Axis** | Y | Which of the foot's own axes points forward, for the twist correction |
| **Hinge Rotation Axis** | None | The hip's axis the knee hinges about. Set, the leg remembers which way it last bent and reuses it when it is too straight to tell, as on a block's edge with a locked knee. None turns the memory off |
| **Enable Rotation Limit** | Off | Keep the knee from bending backwards or closing past **Min Rotation Angle**. Legs of more than two bones only |
| **Enable Knee Twist Correction** | On | Turn the whole leg about the hip-to-foot line so the FK foot faces the way the IK foot does |
| **Twist Offset Curve Name** | Empty | A curve, in degrees, that turns the knee out or in while hip and foot stay put. About ±15 is reasonable |

::: warning
A leg whose foot is a marker at the shin's tail gets no knee twist correction, whatever its row says: with no real foot bone there is no foot facing to correct towards.
:::

For `es_player`, see [Putting the Leg Nodes Together](#putting-the-leg-nodes-together).

## FABRIK

Pulls a chain of any length onto an effector. The chain runs from the **Root Bone** to the **Tip Bone**, however many bones lie between, and every bone keeps its length.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Effector Location** | Vector | 0, 0, 0 | Where the tip should reach |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

| Setting | Default | What it does |
| --- | --- | --- |
| **Tip Bone** | Empty | The far end, the one that reaches. Must be below the **Root Bone** |
| **Root Bone** | Empty | The near end. It never moves: the anchor the chain is pulled from. Bones above it are untouched |
| **End Effector** › **Effector Transform Space** | Component Space | The frame of **Effector Location**. **Bone Space** reads it as an offset from **Effector Target** |
| **End Effector** › **Effector Target** | Empty | The bone the location is relative to, in the two bone spaces |
| **End Effector** › **Effector Rotation Source** | Keep Local Space Rotation | Where the tip's rotation comes from: **Keep Component Space Rotation**, **Keep Local Space Rotation**, or **Copy from Target**. FABRIK only decides positions; without this the tip points wherever the last segment ended up |
| **Solver** › **Precision** | 0.01 | How near the goal counts as solved, in blocks. Smaller costs more passes. 0 is refused |
| **Solver** › **Max Iterations** | 10 | The cost ceiling per frame. A chain not done by then points the right way but stops short |

**Example: `es_player` reaches forward with its right arm**

1. Add **FABRIK**. **Tip Bone** `hand_r`, **Root Bone** `upper_arm_r`: the shoulder joint stays, the arm reaches.
2. Wire a Vector variable `ReachTarget` into **Effector Location**, Component Space. (0.35, 1.5, −0.45) is in front of the right shoulder, a little above it.
3. The green line in the preview is the chain the node owns; the red cross, the target. A chain short of the cross is out of reach: the arm is about 0.53 blocks from shoulder to wrist.

## CCDIK

Turns a chain onto an effector one joint at a time: each joint rotates to point the chain's end at the effector, over and over until it is close enough or out of passes. Per-joint limits keep a tail or a tentacle from folding back on itself.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Effector Location** | Vector | 0, 0, 0 | Where the tip should reach |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

| Setting | Default | What it does |
| --- | --- | --- |
| **Tip Bone** | Empty | The far end, the one that reaches. Must be below the **Root Bone** |
| **Root Bone** | Empty | The near end. Never turned: the sweep runs strictly between it and the tip |
| **Effector** › **Effector Location Space** | Component Space | The frame of **Effector Location** |
| **Effector** › **Effector Target** | Empty | The bone the location is relative to, in the two bone spaces |
| **Solver** › **Precision** | 0.01 | How near counts as solved, in blocks. 0 is refused |
| **Solver** › **Max Iterations** | 10 | Sweeps allowed per frame. CCDIK takes small steps: it wants more than FABRIK |
| **Solver** › **Start from Tail** | On | Sweep from the joint nearest the tip towards the root. From the tail, the end does most of the reaching and the base barely moves (an arm); from the root, the whole chain swings |
| **Solver** › **Enable Rotation Limit** | Off | Whether each joint's allowance is used up over the solve, so a joint that has spent it stops |
| **Solver** › **Rotation Limits** | Empty | How far each joint may turn per step, in degrees, root first, comma separated. Missing entries are 30 |

::: warning Rotation Limits always apply
**Enable Rotation Limit** off does not mean unlimited: each joint is clamped to its angle on every step either way. The angle is the step size, so a 0 freezes that joint. The first number belongs to the **Root Bone**, which never turns.
:::

**Example: `es_player` leans in towards a point**

1. Add **CCDIK**. **Root Bone** `hips`, **Tip Bone** `head`: `spine`, `chest` and `neck` turn.
2. **Start from Tail** off, so the whole upper body leans rather than only the neck.
3. **Rotation Limits** `0, 10, 15, 25`: `hips` (unused), then `spine`, `chest`, `neck`.
4. **Effector Location** (0, 1.3, −0.6), Component Space: ahead of the chest, a little below the head.

## Spline IK

Lays a chain along a curve. The curve starts as the chain's own bind pose; a list of control points moves it, each an offset from where the bind pose put it. Nothing aims it: the shape is authored, which is what sets it apart from the other chain solvers.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

Can be pins: **Roll**, **Twist Start**, **Twist End**, **Stretch**, **Offset**: promote them to animate the shape from the graph.

| Setting | Default | What it does |
| --- | --- | --- |
| **Start Bone** | Empty | The first bone. The curve begins here and this bone never leaves it |
| **End Bone** | Empty | The last bone, below the start. Everything between is laid along the curve |
| **Curve** › **Bone Axis** | X | Which of a bone's own axes runs down the chain. Wrong, and the bones lie on the curve facing sideways |
| **Curve** › **Auto Calculate Spline** | On | One control point per bone. Off, **Point Count** handles approximate the chain: fewer to drag, smoother over a long chain |
| **Curve** › **Point Count** | 2 | Handles when not auto-calculating. 2 is a straight line between the ends; 3 lets it bow |
| **Curve** › **Stretch** | 0 | 0 keeps every bone its length, so a chain shorter than the curve stops early. 1 scales the bones to cover the whole curve |
| **Curve** › **Offset** | 0 | How far along the curve the first bone sits, in blocks |
| **Twist** › **Roll** | 0 | A constant twist about the bone axis along the whole chain, degrees |
| **Twist** › **Twist Start** / **Twist End** | 0 / 0 | The twist at each end, degrees. Different values corkscrew the chain |
| **Twist** › **Twist Blend** | Linear | How the twist is spread between the ends. **Custom** follows the curve under it |
| **Twist** › **Custom Curve** | Empty | Left to right the chain from start to end, bottom to top how far from **Twist Start** to **Twist End**. Same gestures as any curve field |

The **Control Points** list holds the handles, in order from the start bone; **+** adds one. A handle with no row is left where the bind pose has it.

| Point setting | Default | What it does |
| --- | --- | --- |
| **Translation** | 0, 0, 0 | The handle moved from its bind-pose spot, in the rig's own space |
| **Rotation** | 0, 0, 0 | The handle turned, Euler degrees. The bones take the curve's rotation as they pass |
| **Scale** | 1, 1, 1 | The handle's scale, multiplied on. The bones take it as they pass |

::: tip
Not sure which axis your bones run along? Put an [Observe Bone](#observe-bone) on one and look at its triad.
:::

**Example: a hunched `es_player`**

1. Add **Spline IK**. **Start Bone** `spine`, **End Bone** `head`.
2. **Bone Axis**: **Y**: `es_player`'s spine bones run upwards along Y.
3. **Auto Calculate Spline** stays on: four handles, on `spine`, `chest`, `neck`, `head`.
4. Add four **Point** rows. Leave the first two at zero. Third (`neck`): **Translation** (0, 0, −0.08). Fourth (`head`): **Translation** (0, −0.05, −0.2). The neck and head come forward and down; the orange curve and pink handles show the shape.

<figure>
<img src="/assets/entitystudio/animation/spline-ik.webp" alt="es_player seen from the side with Spline IK from spine to head: the green chain and pink handles bow the neck and head forward; the Inspector shows Start Bone spine, End Bone head and four Point rows under Control Points, the third with Translation z -0.08">
<figcaption>The example from the side. The green line is the chain, the pink crosses the four handles.</figcaption>
</figure>

## Foot Placement

Plants the feet on the ground under them and lowers the pelvis to match: a body standing on stairs with one foot a block higher, feet that stay put while planted instead of sliding. It reads the pose, the ground and the character, and writes the IK foot bones and the pelvis. A [Leg IK](#leg-ik) after it bends the legs to meet them.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

| Setting | Default | What it does |
| --- | --- | --- |
| **Settings** › **Pelvis Bone** | Empty | The pelvis the legs hang from. Required: each hip is measured against it, and it is moved to keep the feet reachable |
| **Settings** › **IK Foot Root Bone** | Empty | The bone whose plane is the ground the animation was made on. Empty uses the rig's origin plane |
| **Settings** › **Plant Speed Mode** | Manual | Where each foot's speed comes from. **Manual** reads the leg's **Speed Curve Name** (a leg without one never plants). **Graph** measures how far the foot moved plus how far the body carried it, and needs no curve |

The **Legs** list holds one row per foot, titled by its FK foot bone.

| Row setting | Default | What it does |
| --- | --- | --- |
| **FK Foot Bone** | Empty | The foot as the animation has it: read, never written |
| **IK Foot Bone** | Empty | The bone this node writes, and the goal the Leg IK after it reads. On a rig whose foot is a marker, the same marker as the FK foot |
| **Ball Bone** | Empty | The ball of the foot, a child of the FK foot: a planted foot pivots about it and the heel lifts before the leg over-extends. Empty: the foot pivots about the ankle and never lifts a heel |
| **Lower Bone** | Empty | Set to the shin when the FK foot is a marker at the shin's tail |
| **Num Bones in Limb** | 2 | Bones above the foot that make the leg. Their lengths add up to how far the foot can ever reach |
| **Speed Curve Name** | Empty | A curve carrying the foot's speed. Read in **Manual** mode only |
| **Disable Lock Curve Name** | Empty | A curve that, at 1, keeps this foot from locking |
| **Disable Leg Curve Name** | Empty | A curve that, at 1, leaves this leg exactly as the animation has it |

Lengths below are in blocks, speeds per second.

**Plant Settings**: when a foot counts as planted, what a plant holds still, and when it lets go.

| Setting | Default | What it does |
| --- | --- | --- |
| **Speed Threshold** | 0.6 | Below this foot speed the foot may plant; at it, the foot is fully aligned to the ground |
| **Distance to Ground** | 0.1 | How close to the animation's own ground the foot must be to plant |
| **Lock Type** | Pivot Around Ball | What a planted foot holds: **Pivot Around Ball** keeps the toes and lets the heel lift; **Pivot Around Ankle** keeps the ankle's position, rotation from the animation; **Lock Rotation** holds both; **Unlocked** never locks |
| **Unplant Radius** | 0.35 | How far, sideways, the planted foot may be from where the animation now has it before it lets go |
| **Replant Radius Ratio** | 0.35 | It replants once back within this fraction of the unplant radius. 1: it never lets go, and slides |
| **Unplant Angle** | 45 | Degrees the planted foot may be twisted from the animation before it lets go |
| **Replant Angle Ratio** | 0.5 | It replants within this fraction of the unplant angle |
| **Max Extension Ratio** | 0.5 | How much of the leg's remaining reach a plant may use before the foot is pulled back towards the hip. 1 allows a straight leg |
| **Min Extension Ratio** | 0.2 | The leg is never compressed shorter than this fraction of its length |
| **Separating Distance** | 0 | Keep each free foot at least this far from the plane between the feet, so they do not cross. 0 is off |
| **Unalignment Speed Threshold** | 2 | Above this foot speed the foot ignores the ground; between this and **Speed Threshold** it is blended |
| **Ankle Twist Reduction** | 0.75 | How much of the ankle twist from turning the foot onto the ground is taken back out |
| **Reconstruct World Plant from Velocity** | Off | Rebuild last frame's plant from the rig minus the character's velocity, instead of remembering it in the world |
| **Adjust Heel Before Planting** | Off | Lift the heel against over-extension even before the foot has planted |

**Interpolation Settings**: the springs. A stiffness's square root is the spring's frequency; a damping of 1 is critical, below it overshoots.

| Setting | Default | What it does |
| --- | --- | --- |
| **Unplant Linear Stiffness** / **Damping** | 250 / 1 | How fast a foot that just let go springs back to where the animation has it |
| **Unplant Angular Stiffness** / **Damping** | 450 / 1 | The same for its rotation |
| **Separation Stiffness** / **Damping** | 1000 / 1 | Not read: the separation spring uses the floor's. Changing them does nothing |
| **Floor Linear Stiffness** / **Damping** | 1000 / 1 | How fast the plant plane's height follows the ground found. Stiffer snaps to a step, softer eases over it |
| **Floor Angular Stiffness** / **Damping** | 450 / 1 | How fast the plant plane's slope follows. Block tops are level, so this moves only on ground reported as sloped |
| **Enable Floor Interpolation** | On | Off, the plant plane is exactly what was found this frame, and a step is a pop |
| **Smooth Root Bone** | Off | Move the root bone by the pelvis's smoothed offset too |
| **Enable Separation Interpolation** | On | Spring the separation push rather than apply it at once |

**Trace Settings**: the probe under each foot. In the world, the probe is the column of blocks under the foot.

| Setting | Default | What it does |
| --- | --- | --- |
| **Start Offset** | −0.75 | Where the probe starts; negative is above the foot. High enough to see a step about to be landed on |
| **End Offset** | 1 | Where it ends; positive is below. Low enough to find ground under a lifted foot |
| **Sweep Radius** | 0.05 | How wide the probe is: it covers five block columns, the centre and one to each side, the highest hit winning |
| **Max Ground Penetration** | 0.1 | How far the smoothed plant plane may sink below the ground found. Negative is off |
| **Enabled** | On | Off, no probe runs and the ground is the plane the character stands on |

**Pelvis Settings**: how the pelvis follows the feet down.

| Setting | Default | What it does |
| --- | --- | --- |
| **Max Offset** | 0.5 | The most the pelvis may move from the animation. At the limit a foot may not reach its ground |
| **Linear Stiffness** / **Linear Damping** | 350 / 1 | The pelvis's spring |
| **Horizontal Rebalancing Weight** | 0.3 | How much the pelvis shifts sideways over the feet's offsets. High values move the mesh off its body box |
| **Max Offset Horizontal** | 0.1 | The most sideways foot offset the pelvis drop accounts for. Past it the planted feet roll, then slide |
| **Heel Lift Ratio** | 0.5 | 1 lifts the heel before dropping the pelvis, 0 drops the pelvis first |
| **Pelvis Height Mode** | All Legs | Not read: every leg is solved whatever it says |
| **Actor Movement Compensation Mode** | Component Space | What the pelvis does when the body itself moves up a block. **Component Space** follows the body: it pops up the step as a vanilla body does. **World Space** holds and springs. **Sudden Motion Only** holds through a step, which leaves a body sunk to the hips on every block-high step |
| **Enable Interpolation** | On | Spring the pelvis to its offset rather than snap |
| **Disable Pelvis Offset in Air** | On | No step compensation while the character is not on the ground |
| **Disable Pelvis Curve Name** | Empty | A curve that, at 1, leaves the pelvis where the animation has it |

::: warning
- **Manual** speed mode with no **Speed Curve Name** never plants a foot. Clips without speed curves (all of `es_player.glb`'s) need **Graph**.
- On its own the node only moves the IK foot bones. Without a **Leg IK** after it, the legs do not follow.
- In the blueprint's preview the ground is the **Floor** (the preview's **View** menu, on by default). Off, the feet have nothing to find and the pose is exactly the animation's: how to tell the animation's fault from the ground's.
:::

## Stride Warping

Makes the feet cover the ground the body covers, at the cadence the clip was made at: a walk played for a faster body lengthens its stride instead of sliding its feet. It moves the IK feet and pulls the pelvis after them; a [Leg IK](#leg-ik) after it bends the legs.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Stride Direction** | Vector | 0, 0, −1 | Which way a stride points; the rig's forward |
| **Stride Scale** | Number | 1 | How much longer or shorter each stride is, in **Manual** mode |
| **Locomotion Speed** | Number | 0 | How fast the body moves, in **Graph** mode: divided by the clip's own speed |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

Can be a pin: **Min Root Motion Speed**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Settings** › **Mode** | Manual | **Manual** takes the **Stride Scale** pin. **Graph** divides **Locomotion Speed** by the clip's own root motion speed, and strides the way the root motion goes. Graph needs a clip that travels, with **Enable Root Motion** on |
| **Settings** › **Pelvis Bone** | Empty | The bone the legs hang from, pulled towards feet warped out of reach |
| **Settings** › **IK Foot Root Bone** | Empty | The bone the IK feet hang from, which gives the floor its plane. Empty uses the rig's origin |
| **Settings** › **Min Root Motion Speed** | 0.1 | In Graph mode, the clip speed below which the scale snaps back to 1 |
| **Settings** › **Disable If Missing Root Motion** | On | In Graph mode, leave the pose alone when nothing below carries root motion. Off, run at a scale of 1 |
| **Advanced** › **Orient Using Floor Normal** | On | Lay the stride direction flat on the floor first, so a body on a slope strides along it |
| **Advanced** › **Compensate Using Thigh Rotation** | On | Turn each thigh to follow its warped foot, so the leg keeps its shape |
| **Advanced** › **Clamp Using FK Limits** | On | Do not let a warped foot end further from its thigh than the animation's leg reached. Needs the row above |
| **Floor Normal** › **Space** / **Direction** | World Space / 0, 1, 0 | Which way the floor faces. **Space** is **Component Space**, **World Space** or **IK Foot Root Local Space** |
| **Gravity** › **Space** / **Direction** | World Space / 0, −1, 0 | Which way is down: each thigh is dropped along it to find the point its stride is scaled about |
| **Stride Scale Modifier** | All off | Map range, scale and bias, clamp and ease on the scale, whichever mode made it. The same rows as [Alpha Scale Bias Clamp](#alpha-scale-bias-clamp) |
| **Pelvis Solver** › **Pelvis Stiffness** | 150 | The spring carrying the pelvis to where the solver put it |
| **Pelvis Solver** › **Pelvis Damping Ratio** | 1 | Its damping. 1 is critical; below it the pelvis overshoots |
| **Pelvis Solver** › **Pelvis Adjustment Alpha** | 0.5 | How much of the solved adjustment to take, so some of the animation's pelvis motion survives |
| **Pelvis Solver** › **Pelvis Max Distance** | 0.1 | The furthest the pelvis may end from where the animation had it |
| **Pelvis Solver** › **Pelvis Error Tolerance** | 0.0001 | The solve stops once a pass moves the pelvis less than this |
| **Pelvis Solver** › **Pelvis Max Iterations** | 3 | How many passes the solve may take |

The **Feet** list holds one row per foot:

| Row setting | Default | What it does |
| --- | --- | --- |
| **IK Foot Bone** | Empty | The bone this node moves, and the goal the Leg IK below bends the leg onto |
| **FK Foot Bone** | Empty | The foot as the animation has it: how long the leg was, which the clamp keeps to |
| **Thigh Bone** | Empty | The top of this leg. Each foot's stride is scaled about a point under its own thigh |

::: warning
`es_player.glb`'s clips walk on the spot: they carry no root motion, so **Graph** mode has nothing to divide by. Use **Manual** and work the scale out yourself: **Stride Scale** = `Speed` ÷ the speed the clip was made for.
:::

## Orientation Warping

Turns the lower body onto the direction the body really travels and turns the spine back by the same amount, so one forward run strafes in every direction with the chest still facing where the character looks.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **Orientation Angle** | Number | 0 | **Manual** mode: the angle to warp by, degrees |
| **Locomotion Angle** | Number | 0 | **Graph** mode: the direction of travel, degrees from the rig's forward |
| **Locomotion Direction** | Vector | 0, 0, 0 | **Graph** mode: the direction of travel in the world. Wins over the angle when it is not zero |
| **Manual Root Motion Velocity** | Vector | 0, 0, 0 | Read with **Use Manual Root Motion Velocity** on |
| **Current Clip** | Clip | Empty | The clip whose root motion is read ahead, for **Target Time**. A pin from the start |
| **Clip Time** | Number | 0 | Where that clip's playhead is |
| **Target Time** | Number | 0.8 | A pin from the start; see below |
| **Alpha** | Number | 1 | |
| **Pose** (out) | Pose | | |

Can also be pins: **Distributed Bone Orientation Alpha**, **Min Root Motion Speed**, **Locomotion Angle Delta Threshold**, **Scale By Global Blend Weight**, **Use Manual Root Motion Velocity**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Current Clip** | Empty, pinned | The row behind the pin, at the top of the Inspector |
| **Settings** › **Mode** | Manual | **Manual** takes **Orientation Angle**. **Graph** measures the angle between the clip's root motion and the direction of travel; a clip made on the spot has no root motion, and the node holds at zero |
| **Settings** › **Rotation Axis** | Y | The axis the body turns about. Y is up |
| **Settings** › **Root Bone** | Empty | The bone the body's share of the turn goes on. Empty: the rig's first bone. Set it on a rig with several top-level bones |
| **Settings** › **IK Foot Root Bone** | Empty | The bone every IK foot hangs from. It takes the share of the turn the body did not |
| **Settings** › **Distributed Bone Orientation Alpha** | 0.5 | How the turn is split: 1 turns the body and leaves the IK feet alone, 0 turns only the IK chain, 0.5 halves it |
| **Settings** › **Min Root Motion Speed** | 0.1 | Root motion slower than this (blocks per second) warps by nothing: starts, stops and idles are left alone. Above 0, keep the interpolation on, or the angle snaps to zero as the body slows |
| **Settings** › **Locomotion Angle Delta Threshold** | 90 | Past this many degrees the direction is inverted instead: a forward run on a body going backwards becomes a run played backwards, not a body folded in half. 0 turns it off |
| **Spine Bones** | Empty list | The bones turned back so the upper body keeps facing where it looked. One whole turn is shared along them: three bones take a third each |
| **IK Foot Bones** | Empty list | The IK feet carried round by the IK foot root. Their position follows; their own orientation does not change |
| **Interpolation** › **Rotation Interp Speed** | 10 | Alpha per second towards the target angle. 0 snaps. The first frame always snaps |
| **Interpolation** › **Max Correction Degrees** | 180 | The most it may correct in a second, and the clamp on the angle |
| **Interpolation** › **Counter Compensate By Root Motion** | On | Hand the clip's own turning straight through instead of fighting it. Off if your root motion is jittery and you want it smoothed |
| **Interpolation** › **Counter Compensate Interp Speed** | 45 | Smoothing on that hand-through. 0 stutters |
| **Interpolation** › **Max Root Motion Delta To Compensate** | 45 | A root-motion turn bigger than this in one frame is not handed through: it is a pivot or a bad blend |
| **Experimental** › **Target Time** | 0.8 | How far ahead in the clip the root motion is read, seconds. Whichever of now and then needs the smaller warp wins. Needs **Current Clip**. 0 reads only this frame |
| **Experimental** › **Scale By Global Blend Weight** | Off | Scale the angle by how much this branch counts right now, so a warp fades with its branch through a transition |
| **Experimental** › **Use Manual Root Motion Velocity** | Off | Take the root motion velocity from the pin |

::: warning It needs IK feet
The node does nothing unless it has at least one spine bone, an **IK Foot Root Bone** and at least one **IK Foot Bones** row. `es_player` has no IK foot bones, so it cannot use Orientation Warping as it is: the rig needs an IK foot root with an IK foot under it per leg.

In **Manual** mode an angle of 0 or ±180 does nothing at all.
:::

**Example**, on a rig with IK feet, playing only forward clips:

1. **Mode** **Manual**; wire the `Direction` variable (the angle between facing and travel, −180..180) into **Orientation Angle**.
2. **Root Bone** the rig's root, **IK Foot Root Bone** its IK root; **Spine Bones**: the spine and chest; **IK Foot Bones**: both IK feet.
3. A **Leg IK** after it bends the legs onto the moved feet.

## Putting the Leg Nodes Together

The leg controls hand their work on through the IK foot bones, so their order is fixed:

```mermaid
flowchart LR
    L["Locomotion"] --> S["Slot"]
    S --> W["Stride Warping"]
    W --> F["Foot Placement"]
    F --> K["Leg IK"]
    K --> O["Output Pose"]
```

`es_player` has no separate IK foot bones: its feet are their own goals. Each foot is a joint at the tail of its shin, so name it as both feet and give the shin as **Lower Bone**:

| Setting | Left | Right |
| --- | --- | --- |
| **Pelvis Bone** | `hips` | |
| **FK Foot Bone** | `foot_l` | `foot_r` |
| **IK Foot Bone** | `foot_l` | `foot_r` |
| **Lower Bone** | `lower_leg_l` | `lower_leg_r` |
| **Num Bones in Limb** | 2 | 2 |
| **Ball Bone** | Empty: no toe bone, so the foot pivots at the ankle | |
| **Thigh Bone** (Stride Warping) | `upper_leg_l` | `upper_leg_r` |
| **IK Foot Root Bone** | Empty | |

**Feet on steps for `es_player`**

1. After the Slot, add **Foot Placement**, then **Leg IK**, then **Output Pose**.
2. Foot Placement: **Pelvis Bone** `hips`; **Plant Speed Mode** **Graph**; two **Legs** rows as in the table.
3. Leg IK: two **Legs** rows with the same bones.
4. In the preview, with **Floor** on, the feet are drawn green while they swing and red while planted.
5. Play it and walk onto a slab or up stairs: the lower foot reaches down, the pelvis drops to let it.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/foot-placement.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/foot-placement.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/foot-placement.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/foot-placement.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Foot Placement and Leg IK after the <code>locomotion</code> blend space, set up as in the table, played as the player: astride a slab and halfway up a stair, first with both at <b>Alpha</b> 0, then at 1.</figcaption>
</figure>

<!-- check: Stride Warping with the same es_player bones not verified in game -->


## Physics

Two nodes simulate bones instead of solving them:

| Node | Simulates | Needs |
| --- | --- | --- |
| **Anim Dynamics** | A chain of bones with simple physics: hair, a tail, a hanging lantern | Nothing else: its bodies, limits and forces are on the node |
| **Rigid Body** | The bodies of a Physics Asset: loose parts, a whole ragdoll | A **Physics Asset** |

Both are on [Physics Nodes](./physics-nodes.md).

## Control Rig

The **Control Rig** node runs a **Control Rig** asset on the pose: a graph of its own that sets bones by rules. Its settings, pins and curves are on [The Control Rig Node](./control-rig-node.md).
