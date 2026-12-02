# Anim Graph Node Reference

Every node of the Anim Graph, grouped as **Add Node** groups them, with every pin and setting: the nodes **Add Node** offers, plus **Output Pose**, **Result** and **Entry**, which come with their graph, and **State Machine**, which comes from the right-click menu. For how the graph runs, pins, sync groups and the shared **Alpha** settings, read [The Anim Graph](./index.md) first.

| Group | Nodes |
| --- | --- |
| [Pose](#pose) | [Output Pose](#output-pose) · [Sequence Player](#sequence-player) · [Blend Space](#blend-space) · [Blend](#blend) · [Blend Poses by Bool](#blend-poses-by-bool) · [Blend Poses by Int](#blend-poses-by-int) · [Layered Blend Per Bone](#layered-blend-per-bone) · [Save Cached Pose](#save-cached-pose) · [Use Cached Pose](#use-cached-pose) · [Slot](#slot) · [Apply Additive](#apply-additive) · [Apply Mesh Space Additive](#apply-mesh-space-additive) · [Make Dynamic Additive](#make-dynamic-additive) · [Aim Offset](#aim-offset) · [Pose Snapshot](#pose-snapshot) · [Linked Anim Layer](#linked-anim-layer) · [Input Pose](#input-pose) · [State Machine](#state-machine) |
| [Pose › Skeletal Controls](#pose-skeletal-controls) | [Modify Bone](#modify-bone) · [Two Bone IK](#two-bone-ik) · [Leg IK](#leg-ik) · [Foot Placement](#foot-placement) · [FABRIK](#fabrik) · [CCDIK](#ccdik) · [Spline IK](#spline-ik) · [Look At](#look-at) · [Apply Limits](#apply-limits) · [Observe Bone](#observe-bone) · [Orientation Warping](#orientation-warping) · [Stride Warping](#stride-warping) · [Anim Dynamics](#anim-dynamics) · [Rigid Body](#rigid-body) |
| [Pose › Control Rig](#pose-control-rig) | [Control Rig](#control-rig) |
| [Variables](#variables) | [Get Float Variable](#get-float-variable) · [Get Vector Variable](#get-vector-variable) · [Get Bool Variable](#get-bool-variable) · [Get Reference Variable](#get-reference-variable) |
| [Math](#math) | [Add](#add) · [Subtract](#subtract) · [Multiply](#multiply) · [Divide](#divide) · [Clamp](#clamp) · [Absolute](#absolute) · [Square Root](#square-root) · [Sin (deg)](#sin) · [Cos (deg)](#cos) · [Atan2 (deg)](#atan2) · [Wrap Degrees](#wrap-degrees) |
| [Vector](#vector) | [Make Vector](#make-vector) · [Break Vector](#break-vector) · [Vector +](#vector-add) · [Vector -](#vector-subtract) · [Vector × Scale](#vector-scale) · [Dot Product](#dot-product) · [Vector Length](#vector-length) · [Normalize](#normalize) |
| [Compare](#compare) | [Greater](#greater) · [Less](#less) · [Greater Equal](#greater-equal) · [Less Equal](#less-equal) · [Equal](#equal) · [Not Equal](#not-equal) |
| [Logic](#logic) | [AND](#and) · [OR](#or) · [NOT](#not) · [Select](#select) |
| [Functions](#functions) | [Call Function](#call-function) |
| [Rule](#rule) | [Result](#result) · [State Time](#state-time) · [Playback Ratio](#playback-ratio) |
| [State](#state) | [Entry](#entry) |

| Where | Which groups **Add Node** offers |
| --- | --- |
| The Main Anim Graph, a state's graph | Pose (with its sub-groups Skeletal Controls and Control Rig), Variables, Math, Vector, Compare, Logic, Functions |
| An animation layer's graph | The same, plus **Input Pose** |
| A transition rule | Variables, Math, Vector, Compare, Logic, Functions, Rule |
| A state machine | None: states come from the right-click menu, **Entry** is there from the start |

Settings are in the graph's **Inspector** when the node is selected. "Pinnable" means the setting can be turned into a pin, see [Settings as Pins](./index.md#settings-as-pins).

<figure>
<img src="/assets/entitystudio/animation/add-node-library.webp" alt="Add Node with nothing typed: Constants, Contexts and Nodes">
<figcaption><b>Add Node</b> with nothing typed: open <b>Nodes</b> for the groups, or type to search.</figcaption>
</figure>


## Pose

### Output Pose

The pose this graph answers with.

Every Anim Graph has exactly one, made with the graph; it cannot be added from **Add Node** or deleted. The graph is pulled from here: this node asks whatever is wired into it for a pose, that node asks its own inputs, and only branches actually reached do any work.

| Pin | Type | Is |
| --- | --- | --- |
| **Result** (in) | Pose | The finished pose for this frame |

No settings.

### Sequence Player

Plays one clip: the leaf of nearly every graph. Dragging a clip onto the graph makes one.

It owns a playhead: it remembers where it is between frames, advances by the frame time × **Play Rate**, and fires the clip's notifies as it passes them. Two Sequence Players on the same clip are two separate playheads. Titled `Play <clip>`.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Clip** (in, when pinned) | Clip | the row's clip | Which clip, from a Clip variable |
| **Loop** (in, when pinned) | Bool | what the row said: on for **Loop**, off for **Once**, the clip's own **Loop** under **Use Clip's Setting** | On loops, off plays once |
| **Start Position** (in, when pinned) | Float | the row's value | Seconds into the clip to start at |
| **Play Rate** (in) | Float | 1 | A multiplier on time. 1 is the clip's own speed, 0.5 half, negative backwards |
| **Pose** (out) | Pose | | The clip's pose at the playhead |

| Setting | Default | Is |
| --- | --- | --- |
| **Clip** | none | Which clip. Pinnable |
| **Loop** | **Use Clip's Setting** | **Use Clip's Setting**, **Loop** (start again at the end) or **Once** (rest on the last frame, what a state leaving on Exit Time wants). Pinnable |
| **Start Position** | 0 | Seconds into the clip to begin, each time it starts. Used to desynchronise two copies of the same idle so a crowd does not breathe in unison. Pinnable |
| **Sync Group** | blank | The sync group it plays in, see [Sync Groups](./playing-clips-and-blend-spaces.md#sync-groups-and-markers) |
| **Sync Role** | **Can Be Leader** | **Can Be Leader** or **Always Follower** |

::: warning
No clip is an error: `Sequence Player has no clip assigned`.
:::

### Blend Space

Samples a blend space: one pose mixed out of several, placed by one or two numbers. Dragging a blend space onto the graph makes one.

This is how locomotion is built. The asset lays clips out on a grid (speed against direction, say); this node reads the point you give it and mixes the neighbours, with their playheads kept in step, which a hand-wired Blend cannot do. Titled `Blend Space: <asset>`.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Blend Space** (in, when pinned) | Blend Space | the row's asset | Which blend space, from a variable |
| **X** (in) | Float | 0 | The horizontal axis of the asset's grid |
| **Y** (in) | Float | 0 | The vertical axis, for a two-axis space. Ignored by a one-axis space |
| **Play Rate** (in) | Float | 1 | A multiplier on the mixed cycle's speed |
| **Pose** (out) | Pose | | The mixed pose |

| Setting | Default | Is |
| --- | --- | --- |
| **Blend Space** | none | Which blend space. Pinnable |
| **Sync Group**, **Sync Role** | blank, **Can Be Leader** | As on the Sequence Player |

More in [Playing Clips and Blend Spaces](./playing-clips-and-blend-spaces.md#blend-space) and [Blend Spaces](../../blend-spaces/index.md).

### Blend

Mixes two poses. **Alpha** 0 is all **A**, 1 is all **B**; the alpha can also be a switch faded over a time, or a named curve.

A mixer, not a switch: the alpha can stay at 0.3 for ever. A side with no weight is not updated, so its time freezes until it comes back.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **A** (in) | Pose | | The pose at alpha 0 |
| **B** (in) | Pose | | The pose at alpha 1 |
| **Alpha** (in, **Float Value**) | Float | 0 | How far between them, 0 to 1 |
| **Enabled** (in, **Bool Value**) | Bool | on | On fades to **B**, off back to **A**, over the **Blend Settings** times |
| **Always Update Children** (in, when pinned) | Bool | | See below |
| **Pose** (out) | Pose | | The mix |

With **Anim Curve Value** there is no alpha pin.

| Setting | Default | Is |
| --- | --- | --- |
| **Settings** › **Alpha Input Type** and its rows | **Float Value** | What drives the alpha, see [Alpha](./index.md#alpha) |
| **Option** › **Reset Child On Activation** | Off | A pose that comes back from no weight starts again from its beginning, rather than from where it stopped |
| **Option** › **Always Update Children** | Off | The pose with no weight keeps playing unseen, so it is where it would have been when it comes back. Pinnable |

::: warning
A blend of two clips that are not in step looks like a limp. A [Blend Space](#blend-space), or a [sync group](./playing-clips-and-blend-spaces.md#sync-groups-and-markers), keeps two walk cycles landing on the same foot.
:::

### Blend Poses by Bool

Picks between two poses on a true-or-false, and fades into the one picked over its own blend time.

The difference from a plain Blend is memory: it holds a weight for each pose and moves them toward the one picked, so a switch is a fade rather than a cut, and picked again mid-fade, it fades from where it was. A pose with no weight left is not worked out.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **True Blend Time** (in) | Float | 0.1 | Seconds to fade into **True**. A pin from the start |
| **False Blend Time** (in) | Float | 0.1 | Seconds to fade into **False** |
| **True** (in) | Pose | | Shown while **Active** is on |
| **False** (in) | Pose | | Shown while **Active** is off |
| **Active** (in) | Bool | off | Which one to show |
| **Pose** (out) | Pose | | The faded result |

| Setting | Default | Is |
| --- | --- | --- |
| **True Blend Time**, **False Blend Time** | 0.1 | As the pins, when unpinned |
| **Blend Type** › **Blend Type** | **Hermite Cubic** | The shape of the fade, the list in [Blend Mode](./state-machines.md#blend-mode) |
| **Blend Type** › **Custom Blend Curve** | Straight line | The shape a **Custom** fade follows |
| **Blend Type** › **Blend Profile** | (none) | A blend profile from the skeleton, to fade some bones faster than others |
| **Blend Type** › **Separate Profile For False** | Off | Fade into **False** with a profile of its own |
| **Blend Type** › **Blend Profile For False** | (none) | That profile, read only when the row above is on |
| **Option** › **Child Update Mode** | **Default** | What the pose not shown does, see [Child Update Mode](./blending.md#child-update-mode) |

### Blend Poses by Int

The same, for a number choosing between several poses.

**Blend Time N** is how long fading into pose N takes. Picked again before a fade has finished, three or more poses fade at once. An **Index** outside the range takes the nearest pose.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Blend Time 0** … **N** (in) | Float | 0.1 each | Seconds to fade into each pose. Pins from the start |
| **Pose 0** … **N** (in) | Pose | | The poses |
| **Index** (in) | Int | 0 | Which pose to show |
| **Pose** (out) | Pose | | The faded result |

| Setting | Default | Is |
| --- | --- | --- |
| **Pose Count** | 2 | How many pose pins to show, 1 to 32 |
| **Blend Time 0** … **N** | 0.1 | As the pins, when unpinned |
| **Blend Type**, **Custom Blend Curve**, **Blend Profile** | **Hermite Cubic**, straight line, (none) | As on Blend Poses by Bool |
| **Option** › **Child Update Mode** | **Default** | What the poses not shown do |

### Layered Blend Per Bone

Blends poses with a different weight per bone: the spine and arms take one pose, the legs keep the base.

How an upper-body animation is played over a walk. The per-bone weights come from a list of bones (a branch filter) or from a blend mask on the skeleton. Each layer adds a **Blend N** and **Weight N** pair.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Base** (in) | Pose | | The pose everything falls back to |
| **Blend N** (in) | Pose | | The pose layer N's bones take |
| **Weight N** (in) | Float | 1 | An overall multiplier on layer N's per-bone weights, 0 to 1 |
| **Pose** (out) | Pose | | The layered result |

| Setting | Default | Is |
| --- | --- | --- |
| **Blend Mode** | **Branch Filter** | **Branch Filter**: each layer lists bones. **Blend Mask**: each layer names a blend mask of the skeleton |
| **Layers** | One | The layers, 1 to 8: **+** adds, **−** removes, drag to reorder. Each is **Layer N Bones** (a **Bone** and a **Depth** per row) or **Layer N Mask** |
| **Curve Blend Option** | **Override** | How the base's and the layers' curves are put together: a layer's value replaces the base's by default. See [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) |

Full detail in [Layered Blend Per Bone](./blending.md#layered-blend-per-bone).

### Save Cached Pose

Works out a branch once and stores it under a name.

For a pose several places need. A pose output feeds only one input (a second wire is an error), so without it the branch has to be built again for each place, and a Sequence Player in each copy is its own playhead, drifting apart from the others. Titled `Save Cached Pose: <name>`.

| Pin | Type | Is |
| --- | --- | --- |
| **Pose** (in) | Pose | The branch to keep |

| Setting | Default | Is |
| --- | --- | --- |
| **Cache Name** | `Cache` | The name **Use Cached Pose** asks for |

::: warning
It has no output and stands on its own. Names must be unique within the graph, and are only seen in the graph they are saved in. See [Cached Poses](./blending.md#cached-poses).
:::

### Use Cached Pose

Reads back a pose a **Save Cached Pose** stored this frame.

| Pin | Type | Is |
| --- | --- | --- |
| **Pose** (out) | Pose | The cached pose |

| Setting | Default | Is |
| --- | --- | --- |
| **Cache Name** | `Cache` | Which cache to read |

::: warning
A name no **Save Cached Pose** in this graph saves is a compile error, not a pose: `unknown cached pose: '…'`. See [Cached Poses](./blending.md#cached-poses).
:::

### Slot

Where a montage takes over. The pose passes straight through until something plays in this slot.

Attacks, hit reactions and emotes are montages, and a montage plays into a slot. Without a Slot node on the branch, a montage has nowhere to appear. Titled `Slot: <name>`.

| Pin | Type | Is |
| --- | --- | --- |
| **Source** (in) | Pose | The pose to show while nothing is playing here |
| **Pose** (out) | Pose | Source, or the montage over it |

| Setting | Default | Is |
| --- | --- | --- |
| **Slot Name** | `DefaultSlot` | Which slot. A montage names the same one |

See [Slots and Groups](../../montages/slots-and-groups.md).

### Apply Additive

Adds a difference pose on top of another, in local space.

An additive pose is not a pose but a **difference**: a breathing layer, a lean, a recoil. Its "nothing" is zero rotation and zero movement, so an unwired **Additive** pin changes nothing.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Base** (in) | Pose | | The pose being added to |
| **Additive** (in) | Pose | | The difference to add: an additive clip, or a Make Dynamic Additive |
| **Alpha** (in) | Float | 1 | How much of it, 0 to 1 |
| **Pose** (out) | Pose | | The result |

No settings. Below a tiny alpha the additive branch is not updated, so its time freezes. See [Additive Animation](./blending.md#additive-animation).

### Apply Mesh Space Additive

The same, in mesh space: the difference is applied in the character's frame rather than each bone's parent's.

Use it when the additive has to keep pointing somewhere whatever the body underneath does: an aim stays on target, where the local-space version would be swung round by the spine. Pins as [Apply Additive](#apply-additive). Its additive clips must be **Mesh space rotation** ones.

### Make Dynamic Additive

Turns two poses into the difference between them.

For an additive whose base is not known when the clip was made: subtract the pose the character is in now from the pose you want, and feed the result to an Apply Additive.

| Pin | Type | Is |
| --- | --- | --- |
| **Base** (in) | Pose | The pose to measure against |
| **Source** (in) | Pose | The pose you want |
| **Additive** (out) | Pose | Source minus Base |

| Setting | Default | Is |
| --- | --- | --- |
| **Mesh Space** | Off | Make a mesh-space rotation difference, for **Apply Mesh Space Additive** |

### Aim Offset

Leans the upper body toward where the character looks.

A blend space sampled by two numbers and applied as a mesh-space additive, which is why it can be laid over a walk without moving the legs. The asset is an ordinary blend space; what makes it an aim offset is being used here. Titled `Aim Offset: <asset>`.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Blend Space** (in, when pinned) | Blend Space | the row's asset | Which blend space, from a variable |
| **Base** (in) | Pose | | The pose to lean |
| **X** (in) | Float | 0 | The blend space's horizontal axis, in its own units: pitch on a one-axis space such as `bow_aim`, yaw (how far the look is turned from where the body faces) on a two-axis one |
| **Y** (in) | Float | 0 | Its vertical axis: pitch on a two-axis space. Ignored by a one-axis space |
| **Alpha** (in) | Float | 1 | How much of the lean, 0 to 1 |
| **Pose** (out) | Pose | | The leaned pose |

| Setting | Default | Is |
| --- | --- | --- |
| **Blend Space** | none | A blend space of **Mesh space rotation** additive clips. Pinnable. Empty is a compile error |
| **Sync Group**, **Sync Role** | blank, **Can Be Leader** | As on the Sequence Player |

It has no **Play Rate**: its samples are poses at angles, not cycles. A blend space of ordinary clips here is reported in the game log when the blueprint loads. Building one: [Aim Offsets](../../blend-spaces/aim-offsets.md).

### Pose Snapshot

The pose a script saved under a name with **Save Pose Snapshot**.

What a body getting up after lying as a ragdoll blends out of: save the pose as physics lets go, then blend from this node to the get-up clip. A name nothing was saved under gives the rest pose. Titled `Pose Snapshot: <name>`.

| Pin | Type | Is |
| --- | --- | --- |
| **Pose** (out) | Pose | The saved pose |

| Setting | Default | Is |
| --- | --- | --- |
| **Snapshot Name** | blank | The name the pose was saved under |

### Linked Anim Layer

Calls into an animation layer: how a weapon or a mount replaces part of a character's graph without editing it. Titled `Linked Anim Layer: <layer>`.

| Pin | Type | Is |
| --- | --- | --- |
| One per **Input Pose** of the layer (in) | Pose | The poses handed to the layer, named as the layer declares them. `In Pose` until a layer is chosen |
| **Pose** (out) | Pose | What the layer made |

| Setting | Default | Is |
| --- | --- | --- |
| **Layer** | blank | Which of the blueprint's animation layers to run |

See [Animation Layers](../layers.md).

### Input Pose

Inside a layer, the pose the caller handed in. Only offered in an animation layer's graph.

| Pin | Type | Is |
| --- | --- | --- |
| Named after the input (out) | Pose | The pose passed to this input by the Linked Anim Layer |

| Setting | Default | Is |
| --- | --- | --- |
| **Input Pose** | the layer's first input | Which of the layer's **Input Poses** to read |

### State Machine

Not in **Add Node**: right-click the graph → **Add State Machine**. A node holding states and the transitions between them; double-click it to go inside. Named `State Machine` until renamed.

| Pin | Type | Is |
| --- | --- | --- |
| **Pose** (out) | Pose | The current state's pose, or the crossfade between states |

See [State Machines](./state-machines.md).

## Pose › Skeletal Controls {#pose-skeletal-controls}

Nodes that move bones directly, after the clips are blended. All share these pins and settings, except that **Observe Bone** has no alpha (it writes nothing).

| Pin | Type | Is |
| --- | --- | --- |
| **Source** (in) | Pose | The pose to adjust |
| **Alpha** or **Enabled** (in) | Float or Bool | The strength, by **Alpha Input Type**; no pin with **Anim Curve Value** |
| **Pose** (out) | Pose | The adjusted pose |

| Setting group | Is |
| --- | --- |
| **Alpha** | **Alpha Input Type** and its rows, see [Alpha](./index.md#alpha) |
| **Performance** › **LOD Threshold** | The last screen-size bracket the control still runs at; -1 (default) is every bracket |

Each node's own settings are on [Skeletal Controls](./skeletal-controls.md) (Modify Bone, Look At, Apply Limits, Observe Bone), [IK](./ik.md), [Feet and Warping](./feet-and-warping.md) (Foot Placement, Stride and Orientation Warping) and [Physics Nodes](./physics-nodes.md) (Anim Dynamics, Rigid Body). Below, their purpose and their own pins.

### Modify Bone

Sets, or adds to, one bone's translation, rotation and scale. Each of the three channels has its own mode and space; every mode starts at **Ignore**, so a new node moves nothing until a channel is switched on.

| Pin | Type | Is |
| --- | --- | --- |
| **Translation** | Vector | The translation, used as its mode says |
| **Rotation** | Vector | The rotation as angles in degrees, used as its mode says |
| **Scale** | Vector | The scale, used as its mode says |

### Two Bone IK

Bends a limb of two bones so its end reaches a point. The **IK Bone** is the end of the limb (a hand, a foot); its two parents are the limb. The joint target says which way the elbow or knee points.

| Pin | Type | Is |
| --- | --- | --- |
| **Effector Location** | Vector | Where the end of the limb should reach |
| **Joint Target Location** | Vector | A point the elbow or knee bends toward |

### Leg IK

Bends each leg so its foot reaches its IK foot bone. Every leg's goal is a bone already in the pose (usually one a **Foot Placement** before it moved), so it has no pins of its own. The legs are a list in the Inspector, one row per leg.

### Foot Placement

Plants the feet on the ground under them and lowers the pelvis to match. It reads the pose, the ground and the character, and writes the IK foot bones and the pelvis; a **Leg IK** after it bends the legs to meet them. No pins of its own; the feet are a list, one row per foot.

### FABRIK

Pulls a chain of any length onto a point. The chain runs between the two bones named in the Inspector, however many lie between, and every bone keeps its length.

| Pin | Type | Is |
| --- | --- | --- |
| **Effector Location** | Vector | Where the end of the chain should reach |

### CCDIK

Turns a chain onto a point one joint at a time: each joint rotates to point the chain's end at the target, over and over until close enough or out of iterations. A per-joint angle limit keeps a tail or a tentacle from folding back on itself.

| Pin | Type | Is |
| --- | --- | --- |
| **Effector Location** | Vector | Where the end of the chain should reach |

### Spline IK

Bends a chain along a curve shaped by control points, each an offset from the rest pose. No pins of its own: the shape is set, not aimed.

### Look At

Turns one bone to face a point: a head following a target, a turret tracking. Which axis points, how far it may turn and how it eases there are in the Inspector.

| Pin | Type | Is |
| --- | --- | --- |
| **Look At Location** | Vector | The point to look at |

### Apply Limits

Holds bones inside a range of angles each. Placed after other controls, it keeps what they did inside what the joints can do. No pins of its own.

### Observe Bone

Shows one bone's transform at this point in the graph and changes nothing. The readout is in the Inspector, read from the live preview, and the viewport marks the bone. It has no alpha: it writes nothing.

| Pin | Type | Is |
| --- | --- | --- |
| **Source** (in) | Pose | The pose to look at |
| **Pose** (out) | Pose | The same pose, unchanged |

### Orientation Warping

Turns the lower body onto the direction of travel and the spine back, so one forward run strafes in every direction with the chest still facing where the character looks.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Orientation Angle** | Float | 0 | The angle to warp by, read in Manual mode |
| **Locomotion Angle** | Float | 0 | The direction of travel as an angle |
| **Locomotion Direction** | Vector | 0, 0, 0 | The direction of travel as a vector |
| **Manual Root Motion Velocity** | Vector | 0, 0, 0 | A root motion velocity to use instead of the graph's, when that option is on |
| **Current Clip** | Clip | | The clip whose root motion is read ahead of the playhead, for **Target Time**. Optional. A pin from the start |
| **Clip Time** | Float | 0 | Where in that clip the playhead is |
| **Target Time** | Float | 0.8 | Seconds ahead to read the clip's root motion. A pin from the start |

Which pins it reads depends on its mode: see [Orientation Warping](./feet-and-warping.md#orientation-warping).

### Stride Warping

Makes the feet cover the ground the body covers, at the cadence the clip was made at: a walk played faster lengthens its stride instead of sliding its feet.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Stride Direction** | Vector | 0, 0, -1 | Which way a stride points: the rig's forward |
| **Stride Scale** | Float | 1 | How much longer or shorter each stride is, in Manual mode |
| **Locomotion Speed** | Float | 0 | How fast the body moves, in Graph mode: divided by the clip's own speed |

### Anim Dynamics

Runs a physical simulation on a chain of bones: hair, a skirt, a scabbard, a ribbon. The chain follows the body and swings behind it. Its bodies, limits and forces are set on the node itself.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Source** (in) | Pose | | The pose the chain hangs off |
| **Alpha** (in) | Float | 1 | How much of the simulated result to use, 0 to 1. **Enabled** (Bool), or none, by **Alpha Input Type** |
| **Pose** (out) | Pose | | The pose with the chain simulated |

It has the shared **Alpha** and **Performance** settings, as above.

::: tip
A chain that explodes usually needs a smaller step, not a softer spring: an angular spring on a short bone is far stiffer than the same spring on a long one.
:::

### Rigid Body

Simulates a physics asset's bodies on the pose: hair, clothes and charms. The bodies set to Simulated swing, the rest follow the animation, and only the simulated bones are written back. With no asset of its own it simulates the one on the Animation Blueprint component.

| Pin | Type | Is |
| --- | --- | --- |
| **External Force** | Vector | A force on every simulated body, in the world. A pin from the start |
| **Override Physics Asset** (when pinned) | Physics Asset | The node's own physics asset |

## Pose › Control Rig {#pose-control-rig}

### Control Rig

Runs a Control Rig on the pose: the pose goes into the rig's bones, the rig moves them by its own rules, and the result comes out. Dragging a Control Rig asset onto the graph makes one.

Bones are matched to the skeleton by name; a bone the skeleton does not have takes no part. At an alpha of zero, and past the LOD threshold, the rig does not run at all, so anything it simulates stands still meanwhile.

| Pin | Type | Is |
| --- | --- | --- |
| **Source** (in) | Pose | The pose going into the rig |
| **Control Rig** (in, when pinned) | Control Rig | Which rig, from a variable |
| One per ticked variable or control (in) | Float, Bool or Vector | Named after it; each starts at the value it has on its own |
| **Alpha** or **Enabled** (in) | | As for skeletal controls |
| **Pose** (out) | Pose | The rig's result |

| Setting group | Is |
| --- | --- |
| **Control Rig** | Which rig. Pinnable |
| **Settings**, **Pins**, **Curves**, **Event Queue**, alpha and performance | See [Control Rig Node](./control-rig-node.md) |

## Variables

All four read one of the blueprint's variables, named in the **Variable** row. The node is titled `Get <name>`, and its one output, **Value**, takes the variable's own type. Dragging a variable from the Blueprint tab makes the right one. Offered in the Anim Graph and in transition rules.

| Setting | Default | Is |
| --- | --- | --- |
| **Variable** | blank | Which variable. A name the blueprint does not have is an error, not a silent zero |

### Get Float Variable

Reads a number variable: Float, or Int.

| Pin | Type | Is |
| --- | --- | --- |
| **Value** (out) | Float, or Int for an `int` variable | The variable's value now |

### Get Vector Variable

Reads a variable of three numbers.

| Pin | Type | Is |
| --- | --- | --- |
| **Value** (out) | Vector | The variable's value now |

### Get Bool Variable

Reads a true-or-false variable.

| Pin | Type | Is |
| --- | --- | --- |
| **Value** (out) | Bool | The variable's value now |

### Get Reference Variable

Reads a variable that holds an asset or an object rather than a number: a Clip, a Blend Space.

Its pin is the variable's own type, so it plugs into exactly the pins that take one: a Sequence Player whose **Clip** is pinned takes a Clip variable, and changing the variable while the graph runs changes what it plays.

| Pin | Type | Is |
| --- | --- | --- |
| **Value** (out) | The variable's type | The asset the variable holds now |

## Math

Value nodes, offered in the Anim Graph and in transition rules. An unwired input holds the value typed into it. Angles are in degrees.

### Add

**A** + **B**.

| Pin | Type | Default |
| --- | --- | --- |
| **A**, **B** (in) | Float | 0 |
| **Out** (out) | Float | |

### Subtract

**A** − **B**. Pins as [Add](#add).

### Multiply

**A** × **B**.

| Pin | Type | Default |
| --- | --- | --- |
| **A**, **B** (in) | Float | 1 |
| **Out** (out) | Float | |

### Divide

**A** / **B**. Dividing by zero gives 0 rather than an error. Pins as [Multiply](#multiply).

### Clamp

**Value**, held between **Min** and **Max**.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Value** (in) | Float | 0 | The number being held |
| **Min** (in) | Float | 0 | The lower bound |
| **Max** (in) | Float | 1 | The upper bound |
| **Out** (out) | Float | | The held number |

::: tip
Often a condition in disguise: `x − Clamp(x, −k, k)` is 0 while `x` is inside the band and the overshoot outside it.
:::

### Absolute

The size of a number, sign thrown away.

| Pin | Type | Default |
| --- | --- | --- |
| **In** (in) | Float | 0 |
| **Out** (out) | Float | |

### Square Root {#square-root}

The square root. A negative **In** gives 0. Pins as [Absolute](#absolute).

### Sin (deg) {#sin}

Sine of an angle in degrees. Pins as [Absolute](#absolute).

### Cos (deg) {#cos}

Cosine of an angle in degrees. Pins as [Absolute](#absolute).

### Atan2 (deg) {#atan2}

The angle, in degrees, whose sine side is **A** and cosine side is **B**: `atan2(A, B)`, the inverse of Sin and Cos together. For a direction (x, z) measured from +Z, wire x into **A** and z into **B**.

Two inputs rather than one so it knows which quarter the direction is in: a single ratio cannot tell north-east from south-west, and a body turned 180° the wrong way is the usual symptom.

| Pin | Type | Default |
| --- | --- | --- |
| **A**, **B** (in) | Float | 0 |
| **Out** (out) | Float | |

### Wrap Degrees

Folds an angle into −180 to 180: the shortest way round.

The node every turning rule needs. `350 − 10` is 340 as a number but "turn 20° left" as a heading; without this, a small turn the short way goes most of the way round the long way. Pins as [Absolute](#absolute).

## Vector

Value nodes on three numbers: a location, a direction, angles. A vector pin never takes a number: build one with **Make Vector**.

### Make Vector

Three numbers into a vector.

| Pin | Type | Default |
| --- | --- | --- |
| **X**, **Y**, **Z** (in) | Float | 0 |
| **Value** (out) | Vector | |

### Break Vector

A vector into its three numbers.

| Pin | Type |
| --- | --- |
| **Value** (in) | Vector |
| **X**, **Y**, **Z** (out) | Float |

### Vector + {#vector-add}

**A** + **B**, component by component.

| Pin | Type |
| --- | --- |
| **A**, **B** (in) | Vector |
| **Value** (out) | Vector |

### Vector - {#vector-subtract}

**A** − **B**, component by component. Pins as [Vector +](#vector-add).

### Vector × Scale {#vector-scale}

A vector times a number: same direction, different length.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Value** (in) | Vector | | The direction |
| **Scale** (in) | Float | 1 | How long to make it |
| **Value** (out) | Vector | | The scaled vector |

### Dot Product

How much of **A** points along **B**. With two vectors of length 1 it is the cosine of the angle between them: 1 facing the same way, 0 at right angles, −1 opposite. "Is the body moving the way it faces" is this node and a comparison.

| Pin | Type |
| --- | --- |
| **A**, **B** (in) | Vector |
| **Value** (out) | Float |

### Vector Length

How long a vector is.

| Pin | Type |
| --- | --- |
| **Value** (in) | Vector |
| **Value** (out) | Float |

### Normalize

The same direction, exactly 1 long. A zero vector stays zero.

| Pin | Type |
| --- | --- |
| **Value** (in) | Vector |
| **Value** (out) | Vector |

## Compare

Two numbers in, true or false out. The usual shape of a transition rule: `Speed` into **A**, a threshold typed into **B**.

| Pin | Type | Default |
| --- | --- | --- |
| **A**, **B** (in) | Float | 0 |
| **Out** (out) | Bool | |

### Greater

True when **A** > **B**.

### Less

True when **A** < **B**.

### Greater Equal

True when **A** ≥ **B**.

### Less Equal

True when **A** ≤ **B**.

### Equal

True when **A** equals **B**.

::: warning
Exact equality on decimal numbers almost never holds. Compare the difference against a small number instead: `Absolute(A − B) < 0.01`.
:::

### Not Equal

True when **A** does not equal **B**.

## Logic

### AND

True when both are true.

| Pin | Type | Default |
| --- | --- | --- |
| **A**, **B** (in) | Bool | off |
| **Out** (out) | Bool | |

### OR

True when either is true. Pins as [AND](#and).

### NOT

Flips true and false.

| Pin | Type | Default |
| --- | --- | --- |
| **In** (in) | Bool | off |
| **Out** (out) | Bool | |

### Select

**Cond** ? **True** : **False**: one number or the other.

Both sides are worked out whichever way the condition goes: there is no branching, Select picks between two numbers that are both already there.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Cond** (in) | Bool | off | Which side to take |
| **True** (in) | Float | 0 | The value when the condition holds |
| **False** (in) | Float | 0 | The value when it does not |
| **Out** (out) | Float | | The chosen value |

## Functions

### Call Function

Calls a function registered by name, and grows the pins that function takes.

| Setting | Default | Is |
| --- | --- | --- |
| **Function** | blank | The function's name. Titled `Call <name>` |

| Pin | Type | Is |
| --- | --- | --- |
| **arg0**, **arg1**… (in) | Float or Vector | The function's inputs, as its signature says |
| **Value** (out) | Float or Vector | Its result |

ES registers these:

| **Function** | Inputs | Gives |
| --- | --- | --- |
| `es.lerp` | three numbers: from, to, t | From + (to − from) × t, with t held between 0 and 1 |
| `es.distance` | two vectors | The distance between the two points |
| `es.yaw_between` | two vectors | The signed angle in degrees, about the vertical, from the first direction to the second |
| `es.cross` | two vectors | Their cross product, a vector |
| `es.flatten` | a vector | The same vector with its height (Y) set to 0: horizontal speed when a jump must not count |

Other mods can register more. A name nobody registered gives a node with no pins, and the graph's error lists the names that exist.

## Rule

Only in a transition's rule graph. See [State Machines](./state-machines.md#rules).

### Result

Whether the transition fires. Every rule graph has exactly one, made with the graph; it cannot be added or deleted.

The rule is asked every frame its source state is the machine's current state. True hands over to the destination.

| Pin | Type | Is |
| --- | --- | --- |
| **Can Enter** (in) | Bool | True to take this transition. Unwired: no rule, so only **Exit Time** can fire it |

Selecting it shows the transition's settings (**Blend Duration**, **Has Exit Time**, **Exit Time**, **Priority**, **Disabled**, **Min Time Before Re-entry**, the three notifies, **Blend Profile**), the same as selecting the transition's arrow, which also has **Blend Mode**. See [Transition Settings](./state-machines.md#transition-settings).

### State Time

Seconds the source state has been active. 0 on the frame it is entered.

The usual way to say "not at once": a condition ANDed with `State Time > 0.2` cannot fire on the frame the state was entered, which is the shape of most one-frame flicker bugs.

| Pin | Type | Is |
| --- | --- | --- |
| **Seconds** (out) | Float | Time in the state |

### Playback Ratio

How far through its clip the source state's animation is: 0 at the start, 1 at the end.

Reads the state's own player, so "has the attack finished" is this against a number rather than a stopwatch kept in step with the clip's length. With several players in the state, the one with the most weight.

| Pin | Type | Is |
| --- | --- | --- |
| **Ratio** (out) | Float | 0 to 1. A looping clip goes back to 0 each loop |

## State

### Entry

Where a state machine starts. One per machine, made with it; it cannot be added or deleted. Drag from it to the state the machine should start in.

| Pin | Type | Is |
| --- | --- | --- |
| **Out** (out) | Transition | To the starting state. One only: dragging it to another state moves it |
