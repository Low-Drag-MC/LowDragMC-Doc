# Feet and Warping

Three skeletal controls fit the legs to the ground and to how the body really moves: **Foot Placement** plants the feet on the blocks under them, **Stride Warping** lengthens or shortens the stride, **Orientation Warping** turns the lower body onto the direction of travel. None of them bends a leg: they move the **IK foot bones** (and the pelvis, or the body and the spine), and a [Leg IK](./ik.md#leg-ik) after them bends each leg onto its IK foot. Adding them, the spaces, **Alpha**, **Performance** and the preview's gizmos work as on [Skeletal Controls](./skeletal-controls.md).

| Node | Does |
| --- | --- |
| [Foot Placement](#foot-placement) | Plants the feet on the ground under them and lowers the pelvis |
| [Stride Warping](#stride-warping) | Lengthens or shortens the stride so the feet do not slide |
| [Orientation Warping](#orientation-warping) | Turns the lower body onto the direction of travel, the spine back |

In their settings, an **FK foot bone** is the foot as the animation has it, and an **IK foot bone** is the goal these nodes move and the Leg IK reads (see [IK](./ik.md) for the two words). A rig may carry separate IK foot bones; `es_player` does not, and uses its feet as their own goals: see [Putting the Leg Nodes Together](#putting-the-leg-nodes-together).

## Foot Placement

Plants the feet on the ground under them and lowers the pelvis to match: a body standing on stairs with one foot a block higher, feet that stay put while planted instead of sliding. It reads the pose, the ground and the character, and writes the IK foot bones and the pelvis. A [Leg IK](./ik.md#leg-ik) after it bends the legs to meet them.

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
| **Replant Radius Ratio** | 0.35 | It replants once back within this fraction of the unplant radius. At 1 a planted foot is never let go for having drifted: it is held no further than the unplant radius away and slides along with the body |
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

Makes the feet cover the ground the body covers, at the cadence the clip was made at: a walk played for a faster body lengthens its stride instead of sliding its feet. It moves the IK feet and pulls the pelvis after them; a [Leg IK](./ik.md#leg-ik) after it bends the legs.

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
| **Stride Scale Modifier** | All off | Map range, scale and bias, clamp and ease on the scale, whichever mode made it. The same rows as an alpha's **Alpha Scale Bias Clamp**, see [Float Value](./index.md#float-value) |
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

## Next

- [IK](./ik.md#leg-ik): the Leg IK that ends every leg setup.
- [Physics Nodes](./physics-nodes.md): bones that swing instead of being solved.
