# Blending, Layers and Additives

The Anim Graph's pose nodes take poses in and give one pose out. This page covers the ones that mix poses: by a weight, by a choice, by bone, or by adding one pose's difference on top of another. Their pins are also listed in the [node reference](./animation-blueprint/nodes.md); how the graph runs is in [The Anim Graph](./animation-blueprint/anim-graph.md).

| Node | Does | Use it for |
| --- | --- | --- |
| [Blend](#blend) | Mixes A and B by a weight you drive every frame | A gradual change: a tired walk and a fresh one |
| [Blend Poses by Bool](#blend-poses-by-bool) | Picks one of two poses, fading over its own time | Armed or not, in water or not |
| [Blend Poses by Int](#blend-poses-by-int) | Picks one of several poses by a number | A stance, a movement mode |
| [Blend Space](./blend-spaces.md) | Mixes clips laid out by one or two numbers, in step | Speed and direction |
| [Layered Blend Per Bone](#layered-blend-per-bone) | A different pose on some bones | The upper body doing something else than the legs |
| [Apply Additive](#additive-animation) | Adds a difference on top of a pose | Breathing, a lean, a recoil |
| [Aim Offset](#aim-offsets) | Leans the body toward where it looks | Aiming a bow up and down over any pose |

## Mixing Poses

### Blend

Mixes two poses: **Alpha** 0 is all **A**, 1 is all **B**, 0.3 is 70 % A and 30 % B. A mixer, not a switch: the alpha is yours every frame and can stay at 0.3 for ever.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **A**, **B** | Pose | | The two poses |
| **Alpha** | Float | 0 | How far toward B. Becomes **Enabled** (Bool) or disappears with another **Alpha Input Type** |
| **Pose** (out) | Pose | | The mix |

| Setting | Default | What it does |
| --- | --- | --- |
| **Settings** › **Alpha Input Type** | **Float Value** | What drives the alpha: the **Alpha** pin, a switch faded in and out (**Bool Value**), or a curve of the clips playing (**Anim Curve Value**). Each has its own rows: see [Alpha](./animation-blueprint/anim-graph.md#alpha) |
| **Option** › **Reset Child On Activation** | Off | A side that comes back from no weight starts again from its beginning, rather than from where it stopped |
| **Option** › **Always Update Children** | Off | The side with no weight keeps playing unseen, so it is where it would have been when it comes back. Can be [a pin](./animation-blueprint/anim-graph.md#settings-as-pins) |

A side with no weight is not updated: its time freezes until it comes back, unless **Always Update Children** is on.

::: tip Speed into a Blend
`Speed` from 0 to 6 into **Alpha**: turn on **Map Range** under **Alpha Scale Bias Clamp**, **In Range** 2 to 4, **Out Range** 0 to 1. Below 2 it is all A, above 4 all B, in between a mix.
:::

::: warning
Two walk cycles mixed by a Blend drift out of step and look like a limp. Put both players in one [sync group](./animation-blueprint/anim-graph.md#sync-groups-and-markers), or use a [Blend Space](./blend-spaces.md) instead.
:::

### Blend Poses by Bool

Picks between two poses on a true-or-false, and fades into the one picked over its own blend time.

<figure>
<img src="/assets/entitystudio/animation/blend-by-bool.webp" alt="A Blend Poses by Bool node selected with its blend times, Blend Type and Option groups">
<figcaption><b>Blend Poses by Bool</b> selected.</figcaption>
</figure>

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **True Blend Time** | Float | 0.1 | Seconds to fade into **True** |
| **False Blend Time** | Float | 0.1 | Seconds to fade into **False** |
| **True**, **False** | Pose | | The two poses |
| **Active** | Bool | off | Which one to show |
| **Pose** (out) | Pose | | The faded result |

The two blend times are pins from the start: wire them, or type a value into them. Turn off a blend time's **Pin** toggle in the Inspector to make it a plain setting again.

How the fade works:

| Aspect | Behaviour |
| --- | --- |
| It remembers | Each pose has its own weight, moving toward the one picked. A switch is a fade, not a cut, and picked again mid-fade it fades from where it was |
| Fade time | The picked pose's blend time, scaled by how far it has to go: from no weight, the whole time; from half, half of it |
| The very first pick | Snaps: there was nothing to fade from |
| A pose at no weight | Is not worked out at all |

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend Type** › **Blend Type** | **Hermite Cubic** | The shape of the fade: the list in [Blend Mode](./animation-blueprint/state-machines.md#blend-mode). **Custom** follows the curve below |
| **Blend Type** › **Custom Blend Curve** | Straight line | The shape a **Custom** fade follows: left to right the fade's progress, bottom to top the picked pose's weight. **Shift**+click adds a key, drag moves one, **Delete** removes, double-click opens the full curve editor, **Load** copies in a preset |
| **Blend Type** › **Blend Profile** | (none) | A blend profile from the skeleton, to fade some bones faster than others: a **Time Factor** of 0.5 gets there in half the blend time. (none) fades the whole skeleton at once |
| **Blend Type** › **Separate Profile For False** | Off | Fade into **False** with a profile of its own, while **Blend Profile** still fades into **True** |
| **Blend Type** › **Blend Profile For False** | (none) | The profile the fade into **False** uses, read only when the row above is on |
| **Option** › **Child Update Mode** | **Default** | What the pose not shown does, below |

| **Child Update Mode** | The pose not shown | Use it for |
| --- | --- | --- |
| **Default** | Stops, and picks up where it stopped when it comes back | Most cases |
| **Reset Child On Activate** | Starts again from its beginning when it comes back from no weight | A pose that should always start fresh: a draw, a reaction |
| **Always Tick Children** | Keeps playing unseen | A cycle that must stay in step with time while hidden |

::: warning
Under **Always Tick Children** a pose that is not shown still counts as playing a little: its clips' notifies can fire.
:::

### Blend Poses by Int

The same, for a number choosing between several poses.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Blend Time 0** … **N** | Float | 0.1 each | Seconds to fade into each pose |
| **Pose 0** … **N** | Pose | | The poses |
| **Index** | Int | 0 | Which pose to show. Outside the range, the nearest pose |
| **Pose** (out) | Pose | | The faded result |

| Setting | Default | What it does |
| --- | --- | --- |
| **Pose Count** | 2 | How many poses, 1 to 32. The pins follow |
| **Blend Time 0** … **N** | 0.1 | As the pins, when unpinned |
| **Blend Type**, **Custom Blend Curve**, **Blend Profile** | **Hermite Cubic**, straight line, (none) | As on [Blend Poses by Bool](#blend-poses-by-bool) |
| **Option** › **Child Update Mode** | **Default** | What the poses not shown do |

Changed again before a fade has finished, three or more poses fade at once, each from where it was.

Example: an Int variable `Mode` picks how the entity moves. **Pose Count** 3: **Pose 0** the `locomotion` blend space, **Pose 1** `swim_forward`, **Pose 2** `fly_hover`, with **Blend Time 1** at 0.4 so diving in is slower than the rest.

### Which One

| You have | Use |
| --- | --- |
| A number that should mix continuously | **Blend** |
| A yes/no that should fade over a time | **Blend Poses by Bool** |
| A choice among a few poses | **Blend Poses by Int** |
| Clips laid out by speed or direction | **Blend Space** |
| Phases with rules for when to change: take-off, air, landing | A [state machine](./animation-blueprint/state-machines.md) |

## Layered Blend Per Bone

Blends poses with a different weight per bone: the legs keep walking while the arms or the spine do something else, such as `hold_right` from `es_player.glb`.

<figure>
<img src="/assets/entitystudio/animation/layered-blend.webp" alt="A Layered Blend Per Bone node selected: Layer 0 Bones and Branch Filter in the Inspector">
<figcaption><b>Layered Blend Per Bone</b> selected: <b>Layer 0 Bones</b> and the <b>Branch Filter</b> mode.</figcaption>
</figure>

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Base** | Pose | | The pose everything falls back to |
| **Blend N** | Pose | | The pose layer N's bones take |
| **Weight N** | Float | 1 | How much of layer N, 0 to 1, over all its bones |
| **Pose** (out) | Pose | | The result |

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend Mode** | **Branch Filter** | **Branch Filter**: each layer lists bones on the node. **Blend Mask**: each layer names a blend mask of the skeleton |
| **Layers** | One layer | The layers: **+** adds one (and a **Blend N** / **Weight N** pair), **−** removes the selected one, drag a layer to reorder it; its wires move with it. 1 to 8 layers; the last one cannot be removed |

Switching **Blend Mode** keeps both the bone lists and the masks, so changing your mind loses nothing.

### Branch Filters

In **Branch Filter** mode each layer is a list, **Layer N Bones**, one row per bone:

| Row field | Is |
| --- | --- |
| **Bone** | A bone of the rig. Type its name, or drag a bone from the **Skeleton** tab onto the row (replaces it) or onto the layer's header (adds a row). A name the preview rig does not have turns red |
| **Depth** | How the bone and everything under it come in, -1 to 64 |

| **Depth** | Means |
| --- | --- |
| `0` | This bone and all bones under it, at full weight |
| `3` | Ramps in over three joints: this bone 1/3, its child 2/3, its grandchild and below fully |
| `-1` | Takes this bone and its children back out |

Overlapping rows add up. The usual shape is one bone at 0 and an exclusion under it: `spine` 0 for the whole upper body, `neck` -1 to leave the head to the base pose.

The `es_player` skeleton, for reference:

```mermaid
flowchart LR
    R["root"] --> H["hips"]
    H --> S["spine"]
    S --> C["chest"]
    C --> N["neck, head"]
    C --> AL["shoulder_l to grip_l"]
    C --> AR["shoulder_r to grip_r"]
    C --> K["cape, wing_l, wing_r"]
    H --> L["upper_leg_l, _r to foot"]
```

### Blend Masks

In **Blend Mask** mode each layer names a **blend mask**: a blend profile of the skeleton set to **Blend Mask** mode, with a weight per bone. Bones the mask does not list get 0.

| Use | When |
| --- | --- |
| Branch filters | A one-off, on this node only |
| A blend mask | The same bone set in several places, or weights that are not a simple ramp: an arm at 0.6, the hand at 1 |

Pick the mask on the layer's **Layer N Mask** row, or drag it from the **Skeleton** tab onto the row. Only masks are offered and accepted: a transition profile there would give every bone it does not list full weight and replace the whole skeleton. Masks are made in the skeleton's editor, see [Skeletons](../assets-and-import/model-assets.md#skeletons).

### How the Layers Combine

1. The result starts as **Base**.
2. Each layer, in order, takes over its bones by its per-bone weight × **Weight N**. A later layer wins where two overlap.
3. Bones are mixed in local space, each relative to its parent: a layered upper body rides on whatever the hips below it are doing. There is no mesh-space option on this node.

A layer's clips fire notifies and add curves by its **Weight N**, not by how many bones it covers.

::: warning
The bar under the graph warns about a layer with no bones or no mask (`layer has no effect`), and lists a bone or a mask the rig does not have, by layer.
:::

### Example: Holding an Item While Walking

```mermaid
flowchart LR
    W["Blend Space: locomotion"] --> X["Layered Blend Per Bone"]
    H["Play hold_right"] --> X
    X --> O(["Output Pose"])
```

`locomotion` into **Base**, `hold_right` into **Blend 0**. What **Layer 0 Bones** decides:

| Layer 0 Bones | Gives |
| --- | --- |
| `shoulder_r`, Depth 0 | Only the right arm holds; the legs, body and left arm walk |
| `spine`, Depth 2 | The whole upper body takes `hold_right`: half on `spine`, fully from `chest` up |
| `spine` Depth 0, `neck` Depth -1 | The upper body, but the head keeps the walk's own movement |

To raise the arm only while something is held, drive **Weight 0** from a Bool `HoldingItem` through a **Select** (**True** 1, **False** 0), or put a Blend Poses by Bool on the **Blend 0** branch for a timed fade. For a montage that should move only the upper body, put a second [Slot](./montages.md) on the **Blend 0** branch.

## Cached Poses

**Save Cached Pose** works out a branch once and stores it under a name; **Use Cached Pose** reads it back, as many times as you need. Without it, one branch wired into three places is worked out three times: a whole locomotion state machine, for instance, used as both the base and the legs of a layered blend. Names are only seen in the graph they were saved in. Details: [Cached Poses](./animation-blueprint/anim-graph.md#cached-poses).

## Additive Animation

An **additive** clip does not hold a pose: it holds a difference, such as "lean 10° left" or "breathe in". Added on top of any pose, it moves that pose by the same amount. Its "nothing" is no rotation and no movement, so an additive at alpha 0, or an empty **Additive** pin, changes nothing.

### Making a Clip Additive

Clips imported with a model are read only: make a copy first (**Make Copy** in the clip editor, or **Create Editable Copy** on its tile). Then in the copy's **Basic Settings**:

| Setting | Value | Means |
| --- | --- | --- |
| **Additive** | **Not additive** | An ordinary clip |
| | **Local space** | Each bone's difference relative to its parent. For **Apply Additive** |
| | **Mesh space rotation** | Rotations in the model's own frame. For **Apply Mesh Space Additive** and aim offsets |
| **Base Pose** | **Skeleton reference pose** | The difference is taken from the skeleton's rest pose |
| | **Scaled animation** | From **Base Animation**, followed along as this clip plays |
| | **Animation frame** | From one frame (**Base Frame**) of **Base Animation** |
| | **Frame of this animation** | From one frame (**Base Frame**) of this clip |
| **Base Animation** | a clip | Read by **Scaled animation** and **Animation frame** |
| **Base Frame** | a frame | Read by the two "frame" base poses |

### Apply Additive

Adds an additive pose to a base pose.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Base** | Pose | | The pose being added to |
| **Additive** | Pose | | A Sequence Player or Blend Space of **Local space** additive clips, or a Make Dynamic Additive |
| **Alpha** | Float | 1 | How much of the difference, 0 to 1 |
| **Pose** (out) | Pose | | The result |

**Alpha** defaults to 1, unlike a Blend's 0: an additive with nothing wired to its alpha is meant to be on. At an alpha near 0 the additive branch is not updated and its time freezes: a recoil that has faded out costs nothing.

### Apply Mesh Space Additive

The same, with the difference applied in the character's frame rather than each bone's parent's. Use it when the additive has to keep pointing somewhere whatever the body underneath does: an aim stays on target, where the local-space version would be swung round by the spine. Its clips must be **Mesh space rotation** additives. Same pins as Apply Additive.

### Make Dynamic Additive

Makes an additive from two ordinary poses while the game runs: **Source** minus **Base**.

| Pin | Is |
| --- | --- |
| **Base** | The pose to measure against |
| **Source** | The pose you want |
| **Additive** (out) | The difference |

| Setting | Default | Means |
| --- | --- | --- |
| **Mesh Space** | Off | On, the difference is a mesh-space rotation one, for Apply Mesh Space Additive |

For a difference no clip could carry because one side is whatever the character is doing now: a hit reaction recorded on the idle, minus the idle, laid over a run.

::: warning Mixing up the kinds
When the blueprint is put on an entity, ES checks what feeds each additive input and writes to the game log if:
- a clip that is **Not additive** feeds an additive input: it would be added as if it were a difference, folding the character up;
- a **Local space** clip feeds Apply Mesh Space Additive, or a **Mesh space rotation** clip feeds Apply Additive;
- a Make Dynamic Additive's **Mesh Space** does not match the node it feeds.
:::

## Aim Offsets

An **Aim Offset** leans the body toward where the character looks, on top of whatever it is doing. It is a blend space of **Mesh space rotation** additive clips, sampled by one or two numbers and applied as a mesh-space additive: the legs keep walking, the arms and chest point.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Base** | Pose | | The pose to lean: walking, standing… |
| **X** | Float | 0 | The blend space's horizontal axis: yaw (how far the look is turned from where the body faces), or the only axis of a one-axis space |
| **Y** | Float | 0 | Its vertical axis: pitch, when the space has two |
| **Alpha** | Float | 1 | How much of the lean |
| **Pose** (out) | Pose | | The leaned pose |

| Setting | Default | Is |
| --- | --- | --- |
| **Blend Space** | none | The blend space of aim poses. Can be a pin |
| **syncGroup**, **syncRole** | blank, **Can Be Leader** | As on any player |

It has no **Play Rate**: its samples are poses at angles, not cycles. Underneath it is a Blend Space node wired into an Apply Mesh Space Additive, which you can also build by hand.

### Building One from the Bow Aims

`es_player.glb` has six bow-drawing poses. `_right` and `_left` say **which hand holds the bow**, not a direction; the aim goes up, level and down:

| Clips | Aim |
| --- | --- |
| `bow_aim_up_right`, `bow_aim_up_left` | Up |
| `bow_aim_right`, `bow_aim_left` | Level |
| `bow_aim_down_right`, `bow_aim_down_left` | Down |

So the aim blend space has one axis, pitch. For a bow in the right hand:

1. Make editable copies of `bow_aim_up_right`, `bow_aim_right` and `bow_aim_down_right`.
2. In each copy's **Basic Settings**: **Additive** → **Mesh space rotation**, **Base Pose** → **Animation frame**, **Base Animation** → `bow_aim_right`, **Base Frame** 0. Each copy now holds its difference from the level aim; the level copy holds only its own small movement. Save each.
3. Make a blend space `bow_aim`. Leave **Two Dimensional** off; name the horizontal axis `Pitch`, **Minimum** -60, **Maximum** 60.
4. Drag the copies onto the grid: up at -60, level at 0, down at 60.
5. In the Anim Graph, build the base: the `locomotion` blend space into **Base** of a [Layered Blend Per Bone](#layered-blend-per-bone), `bow_aim_right` into **Blend 0** with `spine` at Depth 0: walking legs, the bow drawn level.
6. Add an **Aim Offset**, set its **Blend Space** to `bow_aim`, wire the layered pose into **Base** and a pitch variable into **X**.

```mermaid
flowchart LR
    LO["Blend Space: locomotion"] --> LB["Layered Blend Per Bone"]
    BA["Play bow_aim_right"] --> LB
    LB --> AO["Aim Offset: bow_aim"]
    P["AimPitch"] --> AO
    AO --> O(["Output Pose"])
```

The pitch is in degrees, down positive, as Minecraft counts it: -60 looks up. A blueprint with the **Vanilla Player** Java update gets a Float variable `AimPitch` written exactly that way, clamped to ±60. See [Java Updates](./animation-blueprint/java-updates.md).

<figure>
<img src="/assets/entitystudio/animation/aim-offset-blendspace.webp" alt="The bow_aim blend space editor: one Pitch axis from -60 to 60 with the three additive copies at -60, 0 and 60, the preview point at -45, and the preview character drawing the bow upward">
<figcaption><code>bow_aim</code> in its editor, the preview point at -45. The preview plays additive samples over the clip they were measured from, here <code>bow_aim_right</code>.</figcaption>
</figure>

::: tip Without additives
The six clips are whole poses, so they also work without an Aim Offset: put the three of one hand in an ordinary one-axis blend space on `Pitch` and use it as the layer's **Blend 0** pose. The Aim Offset way is for laying the aim over poses that differ (walking, sneaking, riding) without making a bow version of each.
:::

## Animation Layers

An **animation layer** is a named hole in the graph that another blueprint can fill: a sword's blueprint fills the character's `UpperBody` layer, a bow's fills it differently, and the character's own graph never changes.

| Step | Where |
| --- | --- |
| Declare a layer | **Animation Layers** → **+** in the Blueprint tab: a name and its **Input Poses** |
| Use it | A **Linked Anim Layer** node in the Anim Graph, set to the layer's name; it grows one pin per input pose |
| Fill it | Another blueprint with a layer of the same name and inputs; inside, **Input Pose** is the pose handed in |
| Swap what fills it | **Layer Overlay** on the Animation Blueprint component |

Swapping the overlay never restarts the base graph: state machines and playheads keep running, which is the point of changing weapon mid-stride. Everything else is in [Animation Layers](./animation-blueprint/layers.md).

## Pose Snapshot

**Pose Snapshot** gives back a pose a script saved by name with **Save Pose Snapshot**: what a body getting up from a ragdoll blends out of. See [Pose Snapshot](./animation-blueprint/anim-graph.md#pose-snapshot).
