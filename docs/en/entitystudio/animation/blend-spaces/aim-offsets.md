# Aim Offsets

An **aim offset** leans the upper body toward where the character looks, on top of whatever it is already doing: walking, sneaking, riding. This page builds one for a bow from the `bow_aim_*` clips of `es_player.glb`, then covers every setting of the **Aim Offset** node.

An aim offset is not an asset type of its own. It is an ordinary [blend space](./index.md) whose samples are **Mesh space rotation** additive clips, played through the **Aim Offset** node in the Anim Graph.

```mermaid
flowchart LR
    B["Base pose"] --> A["Aim Offset"]
    S["Blend space of aim poses"] --> A
    P["AimPitch"] --> A
    A --> O(["Leaning pose"])
```

| Part | What it is |
| --- | --- |
| The samples | Clips that hold a **difference**: "how far each bone turns away from aiming level". See [Additive Clips](../clips/additive.md) |
| The blend space | Lays those differences out by angle: up at one end, down at the other |
| The **Aim Offset** node | Picks the point in the space from the look angle and adds the result on top of the **Base** pose, in the character's own frame |

Underneath, the node is a [Blend Space](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#blend-space) node feeding an [Apply Mesh Space Additive](../animation-blueprint/anim-graph/blending.md#apply-mesh-space-additive). You can build that pair by hand; the Aim Offset node is the same thing in one box, and it checks that its samples are the right kind.

## Why Mesh Space Rotations

Each bone of a pose is stored relative to its parent: the forearm relative to the upper arm, the upper arm relative to the chest. A difference measured that way ("turn the shoulder 30° up from the chest") changes meaning when the chest underneath leans: on a walk whose spine sways, the bow would sway with it.

A **Mesh space rotation** additive measures each turn in the character's own frame instead: "turn the shoulder to point 30° up, for the whole character". Added that way, the aim keeps pointing where it should whatever the spine below it does.

| Additive kind | Added | For |
| --- | --- | --- |
| **Local space** | Bone by bone, relative to each parent | A breath, a lean, a recoil: movements that should ride along with the body. Use **Apply Additive** |
| **Mesh space rotation** | In the character's own frame | Aim poses. Use the **Aim Offset** node or **Apply Mesh Space Additive** |

## The Bow Clips

`es_player.glb` has six bow-drawing poses. `_right` and `_left` name **the hand holding the bow**, not a direction:

| Clip | Bow in | Aim |
| --- | --- | --- |
| `bow_aim_up_right` | Right hand | Up |
| `bow_aim_right` | Right hand | Level |
| `bow_aim_down_right` | Right hand | Down |
| `bow_aim_up_left` | Left hand | Up |
| `bow_aim_left` | Left hand | Level |
| `bow_aim_down_left` | Left hand | Down |

They only cover up and down, so the aim offset for one hand is a one-axis space over pitch. The steps below build the right-hand one; the left hand is the same with the `_left` clips.

## Make the Samples Additive

Imported clips are read only. For each of `bow_aim_up_right`, `bow_aim_right` and `bow_aim_down_right`, right-click it in Resources → **Create Editable Copy** (or open it and press **Make Copy**; see [Read-Only Clips and Copies](../clips/index.md#read-only-clips-and-copies)). Name the copies so you can tell them from the originals, for instance `bow_aim_up_add`, `bow_aim_level_add` and `bow_aim_down_add`.

In each copy's **Basic Settings**:

| Setting | Value | Why |
| --- | --- | --- |
| **Additive** | **Mesh space rotation** | The clip now holds how far each bone turns, in the character's frame |
| **Base Pose** | **Animation frame** | The turns are measured from one frame of another clip |
| **Base Animation** | `bow_aim_right` (the imported one) | The level aim. Measured from it, the level copy adds nothing, and the up and down copies add exactly how far they turn away from level |
| **Base Frame** | 0 | Its first key |

**Save** each copy.

<figure style="max-width: 720px">
<img src="/assets/entitystudio/animation/aim-offset-additive-settings.webp" alt="Basic Settings of the copy bow_aim_up_add: Additive Mesh space rotation, Base Pose Animation frame, Base Animation bow_aim_right, Base Frame 0; beside it the clip editor's preview with the character drawing the bow upward">
<figcaption><code>bow_aim_up_add</code>'s four additive rows, beside its preview. The clip editor shows the clip's whole pose, not the difference: see <a href="../clips/additive.html#how-the-difference-is-worked-out">How the Difference Is Worked Out</a>.</figcaption>
</figure>

| Base Pose | Works for an aim offset? |
| --- | --- |
| **Animation frame** of the level pose | Yes, the usual choice: level adds nothing, so the point at 0 is the base pose untouched |
| **Frame of this animation** | No: each copy is measured against its own frame, so a pose that holds still adds nothing at all |
| **Skeleton reference pose** | Each sample becomes "the whole bow pose, measured from the rest pose", added on top of a base that already holds the bow: the bow is drawn twice over |
| **Scaled animation** | For moving samples measured against a moving base. Not needed for still poses |

What each base pose means, and what **Base Frame** counts, is on [Additive Clips](../clips/additive.md).

## Lay Them Out

Make a blend space, `bow_aim` (Resources → **Animation** → **Blend Space**, right-click → **Add a New Resource**), and leave **Two Dimensional** off. Set its **Preview Subject** to **Prefab**, `es:my_first_entity`.

| Setting | Value |
| --- | --- |
| **Horizontal Axis** → **Name** | `Pitch` |
| **Minimum**, **Maximum** | -60, 60 |
| **Grid Divisions** | 2 (lines at -60, 0 and 60) |
| **Wrap Input** | Off: looking up and looking down are not the same place |
| **Smoothing Time** | 0, or about 0.1 to take the jitter out of a twitchy mouse |

Drag the three copies onto the grid:

| Sample | Pitch |
| --- | --- |
| `bow_aim_up_add` | -60 |
| `bow_aim_level_add` | 0 |
| `bow_aim_down_add` | 60 |

Pitch is counted as Minecraft counts it: **negative looking up**, positive looking down. Between the samples the blend is linear: at -30 the aim is half the up copy, half the level one.

Every axis setting (smoothing, clamping, grid) works as on any blend space, see [Axis Settings](./index.md#axis-settings).

### Two Axes

With clips that also turn left and right, an aim offset is two-dimensional: **X** is yaw (how far the look is turned from where the body faces), **Y** is pitch. A common grid is nine poses:

| Pitch ↓ / Yaw → | -90 | 0 | 90 |
| --- | --- | --- | --- |
| -60 (up) | Up left | Up | Up right |
| 0 | Left | Level (adds nothing) | Right |
| 60 (down) | Down left | Down | Down right |

`es_player.glb` has no left and right aims; this needs clips of your own, made additive the same way, all measured from the level pose.

| Axis | Setting |
| --- | --- |
| Yaw | **Minimum** -90, **Maximum** 90, **Grid Divisions** 2. Not **Wrap Input**: the look clamps at the edge instead of swinging round to the other side |
| Pitch | **Minimum** -60, **Maximum** 60, **Grid Divisions** 2 |

## The Preview

<figure>
<img src="/assets/entitystudio/animation/aim-offset-blendspace.webp" alt="The bow_aim blend space editor: one Pitch axis from -60 to 60 with bow_aim_up_add, bow_aim_level_add and bow_aim_down_add at -60, 0 and 60, the preview point at -45, and the preview character drawing the bow upward">
<figcaption><code>bow_aim</code> with the preview point at -45: mostly the up copy, over <code>bow_aim_right</code>, so the bow is drawn upward.</figcaption>
</figure>

An additive sample on its own is a difference, not a pose: shown bare it would fold the character up. So while a blend space has additive samples, its editor plays them the way an Aim Offset node would, over a base:

| The first additive sample's **Base Pose** | The preview plays the samples over |
| --- | --- |
| **Animation frame** or **Scaled animation** | Its **Base Animation**, played as an ordinary clip: here `bow_aim_right` |
| **Skeleton reference pose** or **Frame of this animation** | The skeleton's rest pose |

Drag the cross from one end of the grid to the other: the bow should sweep from up to down with the rest of the body holding still.

::: info What the preview assumes
- The preview always adds the samples in the character's frame, as the Aim Offset node does, whatever kind of additive they are.
- It reads the base from the first additive sample only. Measure every sample from the same base, as the steps above do.
- One additive sample is enough to switch the whole preview to this mode: keep additive and ordinary clips in separate blend spaces.
:::

## The Aim Offset Node

<figure style="max-width: 760px">
<img src="/assets/entitystudio/animation/aim-offset-node.webp" alt="An Aim Offset node titled Aim Offset: bow_aim, with Play bow_aim_right wired into Base, Get AimPitch into X, Alpha left at 1, and its Pose into Output Pose">
<figcaption>The bow held level from <code>bow_aim_right</code> as the base, <code>AimPitch</code> into <b>X</b>.</figcaption>
</figure>

Add it from **Add Node** → **Pose** → **Aim Offset**, then pick `bow_aim` on its **Blend Space** row in the graph's **Inspector** (or drag `bow_aim` from Resources onto the row). The node's title becomes `Aim Offset: bow_aim`.

Dragging a blend space from Resources onto the graph makes a plain **Blend Space** node, not an Aim Offset: add the Aim Offset from **Add Node**.

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Blend Space** | Blend Space | The row's asset | Only while the setting is pinned, see below |
| **Base** | Pose | | The pose to lean: the bow held level |
| **X** | Float | 0 | The point on the blend space's horizontal axis, in its units: pitch for `bow_aim`, yaw for a two-axis space |
| **Y** | Float | 0 | The vertical axis, pitch on a two-axis space. A one-axis space ignores it |
| **Alpha** | Float | 1 | How much of the lean: 0 none, 1 all. Kept between 0 and 1 |
| **Pose** (out) | Pose | | The base with the lean added |

| Setting | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Blend Space** | Empty | The blend space of aim poses | Empty is an error, and the node then gives the rest pose, not its **Base** |
| **Blend Space** › **Pin** | Off | Makes **Blend Space** an input pin, fed by a Blend Space variable's getter. Changing the variable starts the new space from the beginning | A space picked through a variable is not checked for the right kind of samples |
| **syncGroup** | Empty | A [sync group](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#sync-groups-and-markers) for its samples' cycle | Leave it empty: aim poses are not cycles to keep in step |
| **syncRole** | **Can Be Leader** | Its role in that group | |

<!-- check: the two sync rows (gui/editor/animgraph/nodes/SyncOptions.java:25-33) have no display name and show their raw option ids syncGroup / syncRole in the Inspector; use the real labels here once they have some -->

It has no **Play Rate**: its samples are poses at angles, not cycles, so its cycle always runs at the samples' own pace.

| Alpha | Then |
| --- | --- |
| 1 | The full lean |
| Between 0 and 1 | Part of the lean: the aim points partway |
| 0 (below 0.0001) | The base passes straight through, and the samples are not even updated |

::: tip Lean only while aiming
Wire a weight into **Alpha** instead of leaving it at 1: the lean then comes and goes with the bow. On the **Vanilla Player** variables, `UpperWeight` is 1 while an upper-body action such as a bow draw is going on and eases to 0 after.
:::

### When It Complains

| Message | Where | Means |
| --- | --- | --- |
| `Aim Offset has no blend space assigned` | The bar under the graph | **Blend Space** is empty: the node gives the rest pose |
| `clip … feeds an additive input but is not marked additive …` | The game log, when the blueprint is put on an entity | A sample is an ordinary clip: its whole pose would be added on top of the base, folding the character up |
| `clip … is a local-space additive but feeds an Apply Mesh Space Additive` | The game log | A sample is **Local space**: set it to **Mesh space rotation** |

The full list of these checks: [When the Kinds Do Not Match](../clips/additive.md#when-the-kinds-do-not-match).

## Feed It the Angle

| On | `AimPitch` comes from |
| --- | --- |
| A player, or a mob Minecraft moves | The **Vanilla Player** Java Update: it writes `AimPitch`, the view's pitch in degrees, down positive, clamped to -60..60, when the blueprint has a Float variable of that name. See [Java Updates](../animation-blueprint/java-updates.md) |
| An entity ES moves | The Event Graph: **Get Owning Movement** → **Get Control Pitch** into a Float variable `AimPitch`. Also degrees, down positive. It is not clamped, but the axis clamps it: anything past 60 plays as 60. See [The Event Graph](../animation-blueprint/event-graph.md) |

For a two-axis aim offset, **X** wants the look's yaw relative to the body, positive to the right:

| Step | Where |
| --- | --- |
| **Get Control Yaw** and **Get Actor Yaw** into two Float variables, `ControlYaw` and `ActorYaw` | Event Graph |
| `ControlYaw` **Subtract** `ActorYaw`, then **Wrap Degrees** to bring it into -180..180, into **X** | Anim Graph |

Without **Wrap Degrees**, a body facing 350° looking at 10° reads -340 instead of 20 and clamps to the wrong edge.

## Put It in the Graph

In `my_anim`, with **Vanilla Player** picked in **Java Updates** (so `Speed` and `AimPitch` are written):

```mermaid
flowchart LR
    L["Blend Space: locomotion"] --> LB["Layered Blend Per Bone"]
    BA["Play bow_aim_right"] --> AO["Aim Offset: bow_aim"]
    P["Get AimPitch"] --> AO
    AO --> LB
    LB --> O(["Output Pose"])
```

1. The legs: `locomotion` with `Speed` into **X**, into **Base** of a **Layered Blend Per Bone**.
2. The arms: a Sequence Player playing `bow_aim_right`, into **Base** of the **Aim Offset** `bow_aim`, with `AimPitch` into **X**.
3. The Aim Offset's **Pose** into **Blend 0** of the layered blend. **Layer 0 Bones**: `spine`, **Depth** 0, so the whole upper body takes the aimed pose and the legs keep walking.
4. The layered blend into **Output Pose**. Set `AimPitch` in **Preview Values** and watch the bow follow.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/aim-offset-in-graph.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/aim-offset-in-graph.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/aim-offset-in-graph.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/aim-offset-in-graph.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The graph above in <code>my_anim</code>, walking at <code>Speed</code> 2. <b>Preview Values</b> → <code>AimPitch</code> typed -60, -30, 0, 30, 60 and back: the legs keep walking while the arms draw the bow up and down.</figcaption>
</figure>

| Why this order | |
| --- | --- |
| The Aim Offset on the upper-body branch | The lean is added only where the bow pose is. Placed after the layered blend instead, it adds its lean to whatever the upper body is doing, bow or not |
| `bow_aim_right` as the Aim Offset's base | The samples were measured from it, so the point at 0 gives exactly that pose, and the up and down copies turn away from it |

To draw the bow only while the player is drawing, drive **Weight 0** of the layered blend from `UpperWeight`, picked only when `UpperAction` is 0 ("bow aim, right hand"): `Equal` (`UpperAction`, 0) into the **Cond** of a **Select**, `UpperWeight` into **True**, 0 into **False**, the **Select** into **Weight 0**. Details of the layered blend: [Layered Blend Per Bone](../animation-blueprint/anim-graph/blending.md#layered-blend-per-bone).

## Without Additives

The six bow clips are whole poses, so they also work without an aim offset: put the three of one hand in an ordinary one-axis blend space on `Pitch` and play it with a plain **Blend Space** node on the upper-body branch. That is what the built-in player does: its own blend spaces `bow_aim_right` and `bow_aim_left` (under **built-in** in Resources; note they share their names with the clips) lay the whole poses at -60, 0 and 60 and are fed `AimPitch`.

| Way | Good for | Cost |
| --- | --- | --- |
| Plain blend space of whole poses | One fixed stance: the bow drawn standing or walking, always the same upper body | Each stance that should aim (sneaking, riding) needs its own set of poses |
| Aim offset of additives | Laying the same aim over any upper body: walking, sneaking, riding, a recoil | Three editable copies with additive settings |

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| The character folds up or doubles its bow pose | A sample is not additive, or was measured from **Skeleton reference pose** | Set **Additive** to **Mesh space rotation** and **Base Pose** to **Animation frame** of the level pose |
| The aim points the wrong way up or down | The samples are at the wrong ends: pitch is negative looking up | Up copy at -60, down copy at 60 |
| The aim follows the spine's sway | The samples are **Local space** additives | **Mesh space rotation** |
| The point at 0 is not the plain base pose | The level copy was not measured from the clip used as **Base** | Measure all samples from the same clip you play into **Base** |
| The whole character goes to its rest pose | The Aim Offset has no **Blend Space** | Pick one; the bar under the graph says so |
| The lean is there even with no bow | The Aim Offset sits after the layered blend, or its **Alpha** is always 1 | Put it on the upper-body branch, or drive **Alpha** |
