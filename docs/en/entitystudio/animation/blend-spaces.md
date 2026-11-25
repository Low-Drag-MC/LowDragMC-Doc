# Blend Spaces

A **blend space** lays clips out along one or two values and blends the ones nearest the current value. Lay `idle` at speed 0, `walk_forward` at 2, `trot_forward` at 4 and `sprint_forward` at 6 (blocks per second): at speed 3 the entity is halfway between a walk and a trot, with no seam.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blend-space.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blend-space.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blend-space.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/blend-space.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

## Making One

1. Resources → **Animation** → **Blend Space**, right-click a folder → **Add a New Resource**, and rename it `locomotion`.
2. Double-click it. In **Asset Details**, set **Preview Subject** to **Prefab**, `es:my_first_entity`: what the preview shows.
3. A new blend space has one axis, **X**, from 0 to 1. Set the **Horizontal Axis**: name it `Speed`, **Maximum** 6, **Grid Divisions** 6.
4. Drag clips from Resources → **Animation Clip** (the **cache** folder) onto the **Layout** grid, each where it belongs.
5. Drag in the grid to move the preview point and watch the blend. **Save**.

| On the grid | Does |
| --- | --- |
| Drag a clip onto it | Adds a sample there, snapped to the grid |
| Drag a sample | Moves it |
| Right-click a sample → **Delete Sample** | Removes it |
| Drag on empty grid | Moves the preview point |
| Hold **Ctrl** while dragging | Snaps the preview point onto a sample |

A dimmer second marker shows where the blend really is when the input is smoothed or wraps around.

## Axis Settings

**Two Dimensional** adds a second axis: speed and direction, or yaw and pitch.

| Setting | Means |
| --- | --- |
| **Name** | The axis's name, shown on the node's pin |
| **Minimum**, **Maximum** | Its range |
| **Grid Divisions** | How many cells the grid has along it |
| **Snap to Grid** | Samples land on grid points |
| **Wrap Input** | The ends meet: for a direction from -180° to 180°, so 179° and -179° are neighbours |
| **Smoothing Time** | How long the blend takes to follow a change of the input, instead of jumping. More rows appear when it is above 0: the curve it follows |

**Asset Details** also lists every sample with its clip and place, for exact numbers.

With two axes, direction across and speed up, the eight walk clips of `es_player.glb` (`walk_forward`, `walk_left`, `walk_backward_right`…) lay out round `idle`: direction from -180° to 180° with **Wrap Input** on, speed from 0 up.

## Using One

Drag a blend space from Resources onto an Anim Graph: it becomes a **Blend Space** node. Wire a variable into its **X** (and **Y**) pin; **Play Rate** speeds it up or slows it down. See [Animation Blueprints](./animation-blueprints.md).

An [Aim Offset](./blending.md#aim-offsets) uses a blend space too, of aim poses.
