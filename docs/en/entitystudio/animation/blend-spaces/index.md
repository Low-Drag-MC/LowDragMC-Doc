# Blend Spaces

A **blend space** lays clips out along one or two values and blends the ones nearest the current value. Lay `idle` at speed 0, `walk_forward` at 2, `trot_forward` at 4 and `sprint_forward` at 6 (blocks per second): at speed 3 the entity is halfway between a walk and a trot, with no seam.

```mermaid
flowchart LR
    I["X and Y"] --> S["Smoothing"]
    S --> C["Clamp or wrap"]
    C --> W["Sample weights"]
    W --> P["Blended pose"]
```

Each frame the blend space takes the values wired into it, smooths them if you asked it to, finds the samples around that point and blends their poses. All its samples play in step, so a walk and a trot land on the same foot while they blend.

## Making One

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blend-space.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blend-space.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blend-space.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/blend-space.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Resources → **Animation** → **Blend Space**, pick **global** (or a folder of your own), right-click empty space → **Add a New Resource**, and rename it `locomotion`.
2. Double-click it. In **Asset Details**, set **Preview Subject** to **Prefab**, `es:my_first_entity`: what the preview shows.
3. A new blend space has one axis, **X**, from 0 to 1. Open **Horizontal Axis**: **Name** `Speed`, **Maximum** 6, **Grid Divisions** 6.
4. Drag clips from Resources → **Animation Clip** (the **cache** folder) onto the **Layout** grid: `idle` at 0, `walk_forward` at 2, `trot_forward` at 4, `sprint_forward` at 6.
5. Drag in the grid to move the preview point and watch the blend. **Save**.

::: tip
Set the axis range before you place samples. Changing **Minimum** or **Maximum** later does not move the samples, so they end up somewhere else on the grid.
:::

## The Editor

<figure>
<img src="/assets/entitystudio/animation/blendspace-editor-numbered.webp" alt="The blend space editor on locomotion with its three parts numbered">
<figcaption>The blend space editor on <code>locomotion</code>.</figcaption>
</figure>

| Pane | Holds |
| --- | --- |
| **Asset Details** | Everything about the asset in one list: the preview subject, the axes and every sample. See [Asset Details](#asset-details) |
| **Preview** | The blend playing on the preview subject, at the point set on the grid |
| **Layout** | The grid of samples, with the **Save** button above it. See [The Layout Grid](#the-layout-grid) |

The preview plays what is in the editor, saved or not: move a sample and the preview blends the new layout at once.

| Preview control | Does |
| --- | --- |
| Restart | Starts the blend's cycle again from the beginning |
| Play / pause | Also **Space** |
| Speed list | Plays the preview at x0.1 to x10.0 |
| **RM: Ignore** / **RM: Reset** / **RM: Loop** | What the preview does with travel the importer took out of the clips: play on the spot, put the body back each time the cycle comes round, or keep walking. See [Root Motion](../clips/root-motion.md) |
| **View** | **Floor** (the ground under the model) and **Display Info** (triangles, bones and what the preview costs) |

### Saving

| To | Do |
| --- | --- |
| Save | **Save** above the grid, or **Ctrl+S** in the Layout pane |
| See whether there are unsaved changes | The tab's name ends in `*` |
| Throw changes away | Close the tab and choose not to save |

<!-- check: the blend space editor seems to have no undo history (nothing in gui/editor/blendspace registers one); confirm Ctrl+Z does nothing there, then add a tip saying so -->

Blueprints refer to a blend space by its path, so a saved change reaches every blueprint that uses it: none of them has to be saved again.

### Built-in Blend Spaces

The built-in player's blend spaces (`locomotion`, `sneak`, `crawl`, `fly`, `turn`, `sneak_turn`, `bow_aim_right`, `bow_aim_left`) are listed under **built-in**. They open as **(built-in, read only)**: you can select samples and move the preview point, but nothing changes and **Save** does nothing. To change one, right-click it → **Copy** into a folder of your own.

The built-in `locomotion` is a finished 2D space: open it to see how one is laid out. `bow_aim_right` and `bow_aim_left` are one-axis spaces over the view's pitch, -60 to 60, of whole bow poses (not additive ones); they share their names with the clips they play. See [Without Additives](./aim-offsets.md#without-additives).

## Asset Details

| Row | What it is |
| --- | --- |
| **Preview Subject** | What the preview shows: **None**, **Source Model** (then pick the **Model**) or **Prefab** (then pick the **Prefab**). A view setting: it is kept beside the asset, never in it, and changing it is not an unsaved change. A blend space opened without one picks the model its clips were imported from |
| **Two Dimensional** | Off: one axis. On: adds the **Vertical Axis**. Its settings are kept while it is off, so turning it back on restores them |
| **Horizontal Axis** | The X axis, see [Axis Settings](#axis-settings) |
| **Vertical Axis** | The Y axis, only with **Two Dimensional** on |
| **N Blend Samples** | One group per sample, see [Samples](#samples) |

## Axis Settings

Both axes have the same rows.

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Name** | `X`, `Y` | The axis's label on the grid | Name it after what you wire in: `Speed`, `Direction`. The node's pins stay **X** and **Y** whatever the name |
| **Minimum** | 0 on X, -1 on Y | The smallest value. An input below it is clamped to it, or comes back in at the other end with **Wrap Input** | Changing it does not move samples |
| **Maximum** | 1 on both | The largest value, clamped or wrapped the same way | Must be above **Minimum**: if it is not, the asset is saved with it just above |
| **Grid Divisions** | 4 | How many cells the grid has along this axis, 1 to 64. Only for placing samples: the blend ignores it | Make the lines fall where samples go: 8 on a -180 to 180 axis gives a line every 45° |
| **Snap to Grid** | On | A sample dropped or dragged on the grid lands on the nearest line | Off for values between lines. Numbers typed in [Samples](#samples) are never snapped |
| **Wrap Input** | Off | The axis is a circle: an input past one end comes back in at the other, and smoothing goes the short way round instead of back across the grid | On for a direction from -180 to 180, where both ends mean straight back. Put the **same clip at both ends**: wrapping changes how the input moves, not which samples blend |
| **Smoothing Time** | 0 | Seconds the input takes to settle after it changes. 0 is no smoothing. Above 0, more rows appear | See [Smoothing](#smoothing) |

### Smoothing

<figure>
<img src="/assets/entitystudio/animation/blendspace-smoothing-rows.webp" alt="Horizontal Axis with Smoothing Time 0.4 and the Smoothing Type list open">
<figcaption><b>Smoothing Time</b> above 0: <b>Smoothing Type</b>, <b>Damping Ratio</b> and <b>Max Speed</b> appear.</figcaption>
</figure>

Without smoothing, an input that jumps (a speed going from 0 to 6 in one tick) pops the blend. With it, the blend follows the input over **Smoothing Time**.

| Row | Shown when | Default |
| --- | --- | --- |
| **Smoothing Type** | **Smoothing Time** is above 0 | **Spring Damper** |
| **Damping Ratio** | The type is **Spring Damper** | 1 |
| **Max Speed** | The type is **Exponential** or **Spring Damper** | 0 (no limit) |

| Smoothing Type | Follows the input by | After Smoothing Time |
| --- | --- | --- |
| **Averaged** | Averaging every input of the last Smoothing Time, all counting the same | Fully there |
| **Linear** | The same average, an input counting less in a straight line as it gets older | Fully there |
| **Cubic** | The same average, recent inputs counting almost fully and old ones dropping off late | Fully there |
| **Ease In/Out** | The same average, inputs from half the window back counting most, the newest and the oldest least | Fully there |
| **Exponential** | Closing the gap in proportion to how big it is: fast at first, gentle at the end | About 93% of the way |
| **Spring Damper** | Pulling the value toward the input like a spring | About 97% of the way |

| Setting | What it does |
| --- | --- |
| **Damping Ratio** | **Spring Damper** only. 1 gets there quickly and smoothly without passing the target. Below 1 overshoots and swings back: around 0.7 can look more natural. 0 never settles. Above 1 is sluggish |
| **Max Speed** | The fastest the smoothed value may move, in axis units per second: 90 on a direction axis turns it at most 90° a second. 0 is no limit |

| When | Smoothing |
| --- | --- |
| The node starts again (its state in a [state machine](../animation-blueprint/anim-graph/state-machines.md) is entered) | Starts fresh and takes the first input as it is, so the blend does not sweep across the space from an old value |
| You change **Smoothing Type** or **Smoothing Time** | Starts fresh |
| The preview is paused | Takes the input as it is: the blend jumps straight to the preview point |
| A **Spring Damper** overshoots on an axis without **Wrap Input** | Stops at the end of the axis |

::: tip
The built-in player's `locomotion` uses **Exponential**: 0.3 s on its speed axis and 0.4 s on its direction axis. That follows a change of keys within a stride, while a brief near-stop as the body turns round does not swing the blend across the space.
:::

## Samples

**N Blend Samples** lists every sample as a group named after its clip and its place in the list, counted from 0: placed in the order of [Making One](#making-one), `walk_forward` is `walk_forward (1)`. The selected sample's group is open; the others are folded.

| Row | What it does |
| --- | --- |
| **Clip** | The clip this sample plays. Pick another to swap it in place |
| **X** | Where it sits on the horizontal axis, in axis units |
| **Y** | Where it sits on the vertical axis (2D only) |
| **Delete Sample** | Removes it |

Numbers typed here are used as they are: not snapped, and not kept inside the axis range.

A sample whose clip cannot be found keeps its place, so the samples around it still blend across the right ranges, but it adds no pose. The blueprint using the blend space reports `clip not found` for it.

## The Layout Grid

The grid shows the axes' ranges, with the samples as dots named by their clips. A line across the top recalls the gestures.

| To | Do |
| --- | --- |
| Add a sample | Drag a clip from Resources onto the grid. It lands on the nearest line of each axis that has **Snap to Grid** on, and is selected |
| Select a sample | Click it. Its group opens in Asset Details |
| Move a sample | Drag it. The blend is worked out again when you let go |
| Delete a sample | Right-click it → **Delete Sample** |
| Move the preview point | Press and drag anywhere else on the grid |
| Move the preview point over a sample | Hold **Ctrl** as you press: the press moves the point instead of picking up the sample |

| On the grid | Shows |
| --- | --- |
| Green cross | The preview point: where you asked the blend to be |
| Dim green dot | Where the blend really is: the point after smoothing, clamped or wrapped. It trails the cross when **Smoothing Time** is set, and on a wrapping axis goes round through the edge |
| Grey lines | Which samples blend with which: the triangles of a 2D space, the line of a 1D one |
| Orange ring | The selected sample |
| Numbers and names at the edges | Each axis's **Minimum**, **Maximum** and **Name** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blendspace-wrap-smoothing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blendspace-wrap-smoothing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blendspace-wrap-smoothing.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/blendspace-wrap-smoothing.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>locomotion_8way</code> with <b>Smoothing Time</b> 1 on Direction, so the dim dot is slow enough to follow. With <b>Wrap Input</b> on it leaves through one edge and comes in at the other; off, it sweeps back across the grid.</figcaption>
</figure>

On a built-in or other read-only blend space, samples can be selected and the preview point moved, but nothing is added, moved or deleted.

## How Samples Blend

First, each axis is measured as a fraction of its range: 0 at **Minimum**, 1 at **Maximum**. Distances on a 0 to 6 speed axis and a -180 to 180 direction axis then count the same, so one axis does not swamp the other.

| Layout | Samples blended at a point |
| --- | --- |
| 1D | The two samples either side, by distance. At speed 3 in `locomotion`, half `walk_forward` (at 2) and half `trot_forward` (at 4). Past the last sample, that sample alone |
| 2D | The samples are joined into triangles, drawn as the grey lines. Inside a triangle, its three corners share the blend by how close the point is to each. Never more than three samples at once |
| 2D, point outside every triangle | The two ends of the nearest edge |
| 2D with fewer than three samples, or all on one line | Blended along that line, as a 1D space |
| Two samples in the same place | Only one of them plays |

::: tip
On a regular grid, each square cell is cut into two triangles, so a point inside a cell blends three of its four corners. The grey lines show which diagonal was taken. Long, thin triangles make blends that change abruptly as the point crosses them: add a sample to break them up.
:::

The same weights blend everything else the samples carry:

| Carried by the samples | Comes out as |
| --- | --- |
| Poses | One pose, each sample counting by its weight |
| [Curves](../clips/curves.md) | The weighted mix: **Get Curve Value** reads the value at the blend the character is at |
| Root motion | The weighted travel, used as the blueprint's **Root Motion Mode** says. See [Root Motion](../clips/root-motion.md) |
| Notifies | Fired by each sample that has weight, see below |

## Sync Between Samples

All samples of a blend space share one position in their cycle, as a fraction from 0 to 1. Each sample plays at that fraction of its own length: when the walk is a quarter of the way through its cycle, so is the trot.

The cycle moves at a speed set by the blend. Its length is the samples' lengths averaged by their weights. `walk_forward` lasts about 0.82 s and `trot_forward` about 0.9 s: halfway between them both go round in about 0.86 s, the walk a little slower than its own pace and the trot a little faster.

| Because of the shared cycle | So |
| --- | --- |
| The samples stay at the same point of their stride | Clips must be at the same point of the stride at the same fraction of their cycle. The moving clips of `es_player.glb` all start their loop at the same point (the middle of the left foot's stance), so they line up as they are. Their touchdowns do not fall at quite the same fractions, see [Sync Markers](../clips/sync-markers.md#why-markers) |
| The fraction is all that counts | [Sync markers](../clips/sync-markers.md) on the clips are not used between the samples of one blend space |
| The blend space owns the cycle | It always loops, whatever its clips' **Loop** says |
| **Play Rate** on the node scales the cycle | Every sample, its notifies, curves and travel speed up or slow down together, and stay in step |

::: warning Pitfall: double footsteps
Each sample with weight fires its own notifies, at its own share of the pose. A footstep on `walk_forward` and one on `trot_forward` both play while the two blend. Raise the notify's **Trigger Weight Threshold** so only a sample that makes up most of the pose plays it: about 0.5 on a 1D space. See [Trigger Settings](../clips/notifies.md#trigger-settings) and [Notifies and Blending](../clips/notifies.md#notifies-and-blending).
:::

::: tip Idle inside the space
`idle` in the same space works, but the cycle length mixes in idle's own length, and a stride starts wherever the shared cycle happens to be when the body sets off. The other way is to keep standing out of the space: a state machine with a stand state playing `idle` and a move state playing the blend space. Entering the move state starts the blend space's cycle from the beginning, so every stride starts the same way. The built-in player keeps standing out of its `locomotion` too.
:::

### In a Sync Group

The shared cycle keeps the samples of one blend space in step. To keep a blend space in step with other players as well (an upper-body layer with the legs, a player in another state), the **Blend Space** node can join a **sync group**. As the leader it sets the group's pace by its shared cycle; as a follower it moves at the group's pace and ignores its own **Play Rate**. See [A Blend Space in a Group](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#a-blend-space-in-a-group).

## 8-Way Locomotion

A 2D blend space can walk in every direction: direction across, speed up. Here it is built from the eight `walk_*` clips of `es_player.glb`, round `idle`.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blendspace-8way.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blendspace-8way.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blendspace-8way.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/blendspace-8way.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Built with the axes and samples below; smoothing left at 0 here.</figcaption>
</figure>

1. Make a blend space, `locomotion_8way`, and set its **Preview Subject** to **Prefab**, `es:my_first_entity`.
2. Turn **Two Dimensional** on.
3. **Horizontal Axis**: **Name** `Direction`, **Minimum** -180, **Maximum** 180, **Grid Divisions** 8, **Wrap Input** on, **Smoothing Time** 0.4, **Smoothing Type** **Exponential**.
4. **Vertical Axis**: **Name** `Speed`, **Minimum** 0, **Maximum** 6, **Grid Divisions** 3 (rows at 0, 2, 4 and 6), **Smoothing Time** 0.3, **Smoothing Type** **Exponential**.
5. Drop the walk clips along the Speed 2 row and `idle` on every point of the Speed 0 row, as in the table below. `walk_backward` goes at both ends: -180 and 180 are the same direction.
6. Drag the cross round the grid. The preview should walk every way and slow to a stand at the bottom. **Save**.

| Speed ↓ / Direction → | -180 | -135 | -90 | -45 | 0 | 45 | 90 | 135 | 180 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 6 (optional) | `run_backward` | `run_backward_left` | `run_left` | `run_forward_left` | `sprint_forward` | `run_forward_right` | `run_right` | `run_backward_right` | `run_backward` |
| 4 (optional) | `trot_backward` | `trot_backward_left` | `trot_left` | `trot_forward_left` | `trot_forward` | `trot_forward_right` | `trot_right` | `trot_backward_right` | `trot_backward` |
| 2 | `walk_backward` | `walk_backward_left` | `walk_left` | `walk_forward_left` | `walk_forward` | `walk_forward_right` | `walk_right` | `walk_backward_right` | `walk_backward` |
| 0 | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` |

Direction is measured from where the body faces: 0 straight ahead, -90 to its left, 90 to its right, -180 and 180 straight back.

| Why | |
| --- | --- |
| `idle` on every point of the 0 row | The bottom edge is a full row, so any direction at speed 0 is a plain stand, and between 0 and 2 each walk fades into it. With a single `idle` in the middle, the bottom corners would be outside every triangle |
| The same clip at -180 and 180 | **Wrap Input** makes the input go round, but the triangles do not: each end needs its own sample |
| Smoothing on Direction, with **Wrap Input** | Straight back can read 180 one tick and -180 the next. Smoothing on a wrapping axis goes the short way round, so the walk does not flicker through the side walks |

::: tip Feet that do not slide
The clips were made for particular speeds. The built-in player's `locomotion` puts `walk_*` at 1.6, `trot_*` at 4.317 and `run_*` (with `sprint_forward`) at 5.612 blocks per second: a player slowed by using an item, walking, and sprinting. To place rows there, turn **Snap to Grid** off on the Speed axis and type the **Y** values in [Samples](#samples).
:::

### Feeding It

In `my_anim`, add Float variables `Speed` and `Direction`, drag `locomotion_8way` onto the Anim Graph, and wire `Direction` into **X** and `Speed` into **Y**.

| On | Fill them with |
| --- | --- |
| A player, or a mob Minecraft moves | The **Vanilla Player** Java Update: it writes `Speed` (blocks per second over the ground) and `Direction` (degrees from facing, positive to the right) when the blueprint has them |
| An entity ES moves | The Event Graph: **Get Owning Movement** → **Get Ground Speed** into `Speed`; **Calculate Direction**, from **Get Velocity** and **Get Actor Yaw**, into `Direction` |

See [Java Updates](../animation-blueprint/java-updates.md) and [The Event Graph](../animation-blueprint/event-graph.md).

## Additive Samples and Aim Offsets

A blend space's samples can also be **additive** clips: differences to add on top of another pose rather than poses of their own. Laid out by angle and played through the **Aim Offset** node, they lean the upper body toward where the character looks, over whatever it is doing. That is an **aim offset**, and it has its own page: [Aim Offsets](./aim-offsets.md).

| With additive samples | The editor |
| --- | --- |
| The preview | Plays the samples over the clip they were measured from (their **Base Animation**), or over the rest pose, so you see the aim as it will look on a character rather than a bare difference |
| The grid, axes and smoothing | Work exactly as on any blend space |

Keep additive and ordinary clips in separate blend spaces: one additive sample switches the whole preview to playing additively.

## In the Anim Graph

Drag a blend space from Resources onto an Anim Graph: it becomes a **Blend Space** node, titled `Blend Space: locomotion`. Dropped into a [state machine](../animation-blueprint/anim-graph/state-machines.md), it becomes a state named after it, with the node already wired to the state's **Output Pose**. The node is also in **Add Node**, under **Pose**.

Wire the axis values into its **X** and **Y** pins, in the axes' own units: `Speed` in blocks per second for `locomotion`, `Direction` in degrees and `Speed` for `locomotion_8way`. Its **Play Rate** pin speeds the shared cycle up or down. Every pin and setting of the node, and choosing the blend space with a variable: [Blend Space](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#blend-space).

## Next

- [Aim Offsets](./aim-offsets.md): additive samples laid out by angle.
- [Playing Clips and Blend Spaces](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md): the Blend Space node, and sync groups.
