# IK

The IK nodes bend a chain of bones so its end reaches a goal: a hand onto a grip, a foot onto its IK foot bone, a tail towards a point. They are skeletal controls, so adding one, the spaces their positions are given in, **Alpha**, **Performance** and the preview's gizmos work as on [Skeletal Controls](./skeletal-controls.md).

IK (inverse kinematics) works backwards: from where the end of a limb should be, to how the joints before it must bend. FK (forward kinematics) is the ordinary way round, the way a clip poses a limb: each joint turned from its parent, down to the end. So in a setting, an **FK** bone is a bone as the animation has it, and an **IK** bone is the goal a solver bends the limb onto.

| Node | Chain | Goal | Use it for |
| --- | --- | --- | --- |
| [Two Bone IK](#two-bone-ik) | Exactly two bones and their end | A point, and a point the elbow or knee bends towards | A hand on a handle, a hand on a second grip, one foot on a step |
| [Leg IK](#leg-ik) | Each leg in a list | A bone already in the pose (the IK foot) | The end of a foot placement or stride warping setup |
| [FABRIK](#fabrik) | Any length | A point | Reaching: an arm of three bones, a crane, a tentacle |
| [CCDIK](#ccdik) | Any length, joint by joint | A point | Chains that curl: a tail, a spine leaning in |
| [Spline IK](#spline-ik) | Any length | A curve you shape | Spines, necks and tails bent smoothly |

The nodes that move the IK foot bones a **Leg IK** then bends the legs onto (**Foot Placement**, **Stride Warping**, **Orientation Warping**) are on [Feet and Warping](./feet-and-warping.md).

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
- There is no joint limit: a goal behind the knee folds it backwards. Leg IK's **Enable Rotation Limit** does not help on a two-bone leg either, such as `es_player`'s: it applies only to legs of more than two bones.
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

Bends each leg so its foot reaches its IK foot bone. Every goal is a bone already in the pose, usually one a [Foot Placement](./feet-and-warping.md#foot-placement) or [Stride Warping](./feet-and-warping.md#stride-warping) before it moved, so the node has no pins of its own.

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
| **Enable Rotation Limit** | Off | Keep the knee from bending backwards or closing past **Min Rotation Angle**. Legs of more than two bones only: on a two-bone leg it does nothing |
| **Enable Knee Twist Correction** | On | Turn the whole leg about the hip-to-foot line so the FK foot faces the way the IK foot does |
| **Twist Offset Curve Name** | Empty | A curve, in degrees, that turns the knee out or in while hip and foot stay put. About ±15 is reasonable |

::: warning
A leg whose foot is a marker at the shin's tail gets no knee twist correction, whatever its row says: with no real foot bone there is no foot facing to correct towards.
:::

For `es_player`, see [Putting the Leg Nodes Together](./feet-and-warping.md#putting-the-leg-nodes-together).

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
| **Twist** › **Custom Curve** | Empty | Left to right the chain from start to end, bottom to top how far from **Twist Start** to **Twist End**. Edited like any curve field, see [Editing a Curve Field](../../clips/curves.md#editing-a-curve-field) |

The **Control Points** list holds the handles, in order from the start bone; **+** adds one. A handle with no row is left where the bind pose has it.

| Point setting | Default | What it does |
| --- | --- | --- |
| **Translation** | 0, 0, 0 | The handle moved from its bind-pose spot, in the rig's own space |
| **Rotation** | 0, 0, 0 | The handle turned, Euler degrees. The bones take the curve's rotation as they pass |
| **Scale** | 1, 1, 1 | The handle's scale, multiplied on. The bones take it as they pass |

::: tip
Not sure which axis your bones run along? Put an [Observe Bone](./skeletal-controls.md#observe-bone) on one and look at its triad.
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

## Next

- [Feet and Warping](./feet-and-warping.md): the nodes that move the IK feet a Leg IK bends the legs onto.
- [Skeletal Controls](./skeletal-controls.md): spaces, **Alpha**, gizmos and the other bone-moving nodes.
