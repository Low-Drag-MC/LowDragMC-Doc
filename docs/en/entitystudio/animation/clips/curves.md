# Curves and Morph Targets

A **curve** is a named number that changes over a clip's or a montage's time, beside its bone keys: how far through a turn the body is, whether the left foot is planted, how wide the mouth is open. When clips blend, their curves blend with them, so the graph reads one value for whatever is playing. A **morph target** is a second shape of a mesh, mixed in by a weight; a curve of the same name drives it.

```mermaid
flowchart LR
    C["Clip curves"] --> B["Blended value"]
    M["Montage curves"] --> B
    B --> G["Get Curve Value"]
    B --> A["Control Alpha"]
    B --> R["Control Rig"]
    B --> T["Morph targets"]
```

| A curve | |
| --- | --- |
| Is | A name and some keys on a clip's or a montage's timeline |
| Is found by | Its name only. Two clips with a curve of the same name feed the same value |
| Is read by | The Event Graph, node strengths, the Control Rig node, morph targets: see [Reading a Curve](#reading-a-curve) |
| Is not | A variable. A curve named `Speed` does not touch the variable `Speed` |

## Adding a Curve to a Clip

<figure>
<img src="/assets/entitystudio/animation/clip-curves.webp" alt="The clip editor on an editable copy of walk_forward, with a new curve under Curves">
<figcaption>A curve added to an editable copy of <code>walk_forward</code>.</figcaption>
</figure>

1. Open an editable clip. A clip imported with a model is read only: **Create Editable Copy** first, see [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies).
2. On the timeline's **Curves** group, press **+**. An empty curve called `Curve` is added (`Curve 1`, `Curve 2`... if the name is taken).
3. Select its row. In the **Inspector**, type its real **Name**.
4. Open the row with the toggle on its header: the row grows a graph.
5. Double-click in the graph to add a key there, at that time and that value. **Save**.

The row's header shows the curve's value at the playhead.

| A curve | |
| --- | --- |
| Before its first key, after its last | Keeps that key's value. A curve with one key is that value for the whole clip |
| With no keys | Is left out of the saved clip: it reads 0, like a name nothing has |
| With a key past the clip's end | Makes the clip longer to reach it, see [Duration](./index.md#duration) |
| On a read-only clip | Can be opened and read, not changed |

Clips imported from a file bring no curves: `es_player.glb`'s clips have none. Curves are added here.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-curve-keys.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-curve-keys.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-curve-keys.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-curve-keys.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>A curve <code>Lean</code> on the copy of <code>trot_forward</code>: four keys, then <b>Interpolation</b> <b>Cubic</b>. The header shows the value at the playhead.</figcaption>
</figure>

### Working on the Graph

| To | Do |
| --- | --- |
| Add a key | Double-click empty graph space: a key at that time and value. Snaps to a frame while **Snap to Frames** is on; hold **Ctrl** for no snap |
| Select | Click a key. **Shift**- or **Ctrl**-click adds or removes one. Drag on empty space for a box |
| Move | Drag a key; everything selected moves together. Sideways moves it in time, up and down its value. A key cannot pass its neighbours |
| Place exactly | Select one key: **Time** and **Value** in the Inspector. A time another key already has is refused |
| Delete | **Delete**, or right-click the key → **Delete Key** |
| Copy, paste | **Ctrl+C**, **Ctrl+V**. Works into another clip's curve too |
| Shape a Cubic curve | Select exactly one key: its two tangent handles appear. Drag them |
| Zoom the values | **Alt** + mouse wheel. The plain wheel goes to the timeline |
| Open a closed row from its lane | Double-click the lane: the row opens with the nearest key selected |
| Remove the curve | The remove button on its header, or right-click the lane → **Remove Curve** |
| Undo | **Ctrl+Z** |

Right-clicking a key opens its menu: **Delete Key**; **Interpolation** (the whole curve's, the same as in the Inspector); and on a **Cubic** curve, **Tangents** › **Flat** (no slope either side of the key) or **Auto** (the slope through its two neighbours). Each is one undo step.

Snapping also catches other keys, notifies, the playhead, 0 and the clip's end within a few pixels: lining a curve key up with a footstep notify above it is one drag.

### Interpolation

One setting for the whole curve: select its row and pick **Interpolation** in the Inspector. A new curve is **Linear**.

| Interpolation | Between two keys |
| --- | --- |
| **Step** | Holds the first key's value until the next key: on/off flags |
| **Linear** | A straight line: what reading two numbers off a timeline suggests |
| **Cubic** | A smooth curve, shaped by each key's tangent handles |

Switching to **Cubic** makes tangents from the neighbouring slopes, so the curve keeps its shape; switching away keeps them, so coming back is not a fresh guess.

### The Inspector

| Selected | Shows |
| --- | --- |
| The curve's row | **Name**, **Interpolation** |
| One key | **Time**, **Value**, **Interpolation** |

**Name** is the curve. It is how every reader finds it and how two clips' curves blend together. A name another curve in this clip already has is refused, not merged.

## Curves on Montages

A montage has curves of its own, on the **Curves** group of the montage editor's timeline, edited exactly as on a clip and read by the same readers. How they run on the montage's own time and how they combine with the curves of its segments' clips is on [Montage Notifies and Curves](../montages/notifies-and-curves.md).

## How Curves Blend

Every frame, each curve is the sum, over everything playing, of the curve's value times how much that thing counts.

| Playing | Curve `FootIK` | Read |
| --- | --- | --- |
| `walk_forward` alone, keyed 1 | 1 | 1 |
| `walk_forward` (1) and `trot_forward` (1), half and half | 0.5 × 1 + 0.5 × 1 | 1 |
| `walk_forward` (1) and `idle` (no such curve), half and half | 0.5 × 1 | **0.5** |
| Nothing with that curve | | 0 |

::: warning A curve only one side has is halved
A clip without the curve contributes nothing, not "no opinion". In a 50/50 blend the other clip's 1 reads 0.5. Key the curve on every clip of a blend, even where it is 0 or 1 all along.
:::

| Also | |
| --- | --- |
| Additive clips | Under an Apply node, their curves are added as differences from their base pose, as the bones are: the clip's value minus the base's value of the same name. See [Additive Clips](./additive.md#how-the-difference-is-worked-out). An additive montage adds them as differences against its base too |
| A **Layered Blend Per Bone** | Its **Curve Blend Option** decides how the base's and the layers' curves combine. By default a layer's value replaces the base's for a curve both play, rather than adding to it. See [Layered Blend Per Bone](../animation-blueprint/anim-graph/blending.md#layered-blend-per-bone) |
| Animation layers | A linked layer's curves are added into the graph that calls it |
| Clips chosen while the game runs | A clip a variable feeds to a player can only carry curves some clip in the blueprint already has; a name no clip in the graph carries is dropped |
| The Control Rig node | Can change a curve, and write new ones: whatever reads curves after it reads the rig's value |

## Reading a Curve

| Reader | Where | Reads |
| --- | --- | --- |
| **Get Curve Value** | Event Graph | The value by name. What the last update blended: one update behind |
| **Alpha Input Type** › **Anim Curve Value** | Any skeletal control | The curve on the pose flowing into the node, this update. See [Alpha](../animation-blueprint/anim-graph/index.md#anim-curve-value) |
| **Alpha Input Type** › **Anim Curve Value** | The **Blend** node | The curve as the previous update finished it |
| **Twist Offset Curve Name** | Leg IK, per leg | Degrees to turn the knee out or in. See [Leg IK](../animation-blueprint/anim-graph/ik.md#leg-ik) |
| **Speed Curve Name**, **Disable Lock Curve Name**, **Disable Leg Curve Name**, **Disable Pelvis Curve Name** | Foot Placement | A foot's speed; 1 to switch a part off. See [Foot Placement](../animation-blueprint/anim-graph/feet-and-warping.md#foot-placement) |
| **Curves to Variables**, **Transfer Input Curves** | Control Rig node | Into the rig's variables and curves. See [The Control Rig Node](../animation-blueprint/anim-graph/control-rig-node.md#curves) |
| Morph targets | Renderers | A curve with a morph target's name drives it. See [Morph Targets](#morph-targets) |

A name nothing plays reads 0 everywhere. A typo is not an error: it is a curve that is always 0.

### In the Event Graph

**Get Curve Value** takes a **Curve Name** and gives the number. More on the Event Graph: [Event Graph](../animation-blueprint/event-graph.md).

```mermaid
flowchart LR
    E["Event Update"] --> S["Set Lean"]
    G["Get Curve Value Lean"] --> S
```

1. In `my_anim`'s Event Graph, add **Get Curve Value**; type `Lean` into its **Curve Name**.
2. Wire it into a **Set** of a Float variable `Lean`, run from **Event Update**.
3. Use `Lean` anywhere in the Anim Graph.

### As a Node's Strength

The quickest use of a curve needs no Event Graph at all: a skeletal control whose **Alpha Input Type** is **Anim Curve Value**.

**Example: the head stops tracking during a swing**

The [Look At](../animation-blueprint/anim-graph/skeletal-controls.md#look-at) on `head` should let go while the `swing` montage plays.

1. Open the `swing` montage and add a curve `LookOff` on its **Curves** group, as on a clip: **Step**, 0 at the start, 1 where the swing begins, 0 where it ends.
2. On the Look At: **Alpha Input Type** **Anim Curve Value**, **Alpha Curve Name** `LookOff`.
3. In **Alpha Scale Bias Clamp**: **Map Range** on, **In Range Min** 0, **In Range Max** 1, **Out Range Min** 1, **Out Range Max** 0: the alpha is 1 while `LookOff` is 0 (and while nothing plays it), 0 while it is 1.
4. **Interp Result** on, **Interp Speed Increasing** 10 and **Interp Speed Decreasing** 10, so the head lets go and comes back smoothly instead of snapping.

The Look At must be after the Slot: the montage's curve reaches only the nodes its pose flows through.

## Morph Targets

A **morph target** (blend shape, shape key) is a second shape of a mesh, such as a smile or a blink, mixed in by a weight from 0 to 1.

### Importing Them

Morph targets come in with the mesh whenever a `.glb` or `.gltf` file has them; there is no setting for it.

| From the file | Becomes |
| --- | --- |
| Shape names (the exporter's `targetNames`) | The morph target names. Unnamed shapes are `morph_0`, `morph_1`... |
| A shape that moves nothing | Dropped, with a note in the import report |
| A shape with no position changes | Skipped, with a note |
| Animated shape weights (glTF `weights` channels) | **Not imported**: the report says the channel is unsupported |

::: warning Animated weights are not imported
A clip that animates a face in the file arrives without it. Key the shapes again as curves with the same names as the morph targets.
:::

`es_player.glb` has no morph targets: block models rarely need them.

### Setting a Weight

| Way | How | Saved and sent to other players |
| --- | --- | --- |
| By animation | A curve with **the same name as the morph target**. Every renderer at or below the object carrying the Animation Blueprint component takes it | No: every copy of the character runs the same animation and works it out |
| By hand | The renderer's Inspector has a slider per morph target, 0 to 1 | Yes |
| By script | **Set Morph Weight** on the renderer, or on an object for every renderer at or below it | Yes |

The renderer's sliders come from the mesh's shapes, not from what is set: a neutral face still lists every shape.

### Which Wins

| Set | Drawn |
| --- | --- |
| Only a curve drives the shape | The curve's value |
| A slider or **Set Morph Weight** gives it a value too | That value, over the curve |
| That value is set back to 0 | The curve again (with **Remove Zero Weight** on, the default) |
| **Clear Morph Weights** | Every shape back to its curve, or to 0 |

While a curve drives a shape, its slider's tooltip says so: an animation curve of this name is driving it, a value set here overrides it, and 0 hands it back.

### Script Members

Under **Morph Targets** in a script's node menu:

| Member | Pins | Does |
| --- | --- | --- |
| **Set Morph Weight** | **Target**, **Morph**, **Weight**, **Remove Zero Weight** (on) | Sets how far the renderer is pushed towards the named shape, 0 to 1, overriding a curve of that name. Off, **Remove Zero Weight** holds the shape at 0 over the curve. A name the mesh lacks is kept, and takes effect once the renderer draws a mesh that has it |
| **Get Morph Weight** | **Body**, **Morph** → number | What **Set Morph Weight** left on that shape: the first renderer at or below that has one set answers. Never a curve's value; 0 if nothing was set |
| **Clear Morph Weights** | **Target** | Forgets every scripted weight: back to the neutral face, curves driving what they drive |

<!-- media: still, morph-sliders, a Skinned Mesh Renderer's Inspector on a model with morph targets (not es_player): one slider per shape, one of them with the curve-driven tooltip showing while the animation runs -->

## Curve Fields and the Curves Asset

Clip and montage curves are values over time, read while the animation plays. A different kind of curve shows up in settings: a **curve field**, a shape drawn right in the Inspector, such as the **Custom Curve** of a blend whose shape is **Custom**.

| | Clip and montage curves | Curve fields |
| --- | --- | --- |
| Holds | A value over the clip's time | A shape, usually 0 to 1 across 0 to 1 |
| Found by | Name | Nothing: it belongs to the setting |
| Edited | On the timeline | In the Inspector, or the Curve Editor window |
| Interpolation | Per curve: Step, Linear, Cubic | Per key, with tangent modes |
| Examples | `FootIK`, `Lean`, a morph target's weight | A transition's **Blend Curve**, a montage's blend **Custom Curve**, a skeletal control's Bool **Custom Curve**, Spline IK's twist **Custom Curve** |

### Editing a Curve Field

| To | Do |
| --- | --- |
| Add a key | **Shift**+click on the plot |
| Move a key | Drag it |
| Delete | Select, then **Delete** |
| Interpolation of a key | Right-click the key, or **1** to **5** with it selected |
| Fit the view | **F** |
| Copy in a preset or a saved curve | **Load** |
| Keep a copy in the library | **Save** |
| Copy in a library curve | Drag it from **Resources** onto the row |
| The full editor | Double-click the plot, or the curve editor button: a window of its own on this same curve |

Each gesture, load or drop is one undo step. A curve loaded from the library is copied in: changing the library's curve later does not change it.

### The Curve Editor

The full editor is the same in its own window (from a curve field) and in a Curves asset's tab.

| To | Do |
| --- | --- |
| Select | Click a key. **Shift**-click adds, **Alt**-click removes, **Ctrl**-click toggles; drag on empty space for a box. **Ctrl+A** all, **Ctrl+D** none, **Ctrl+I** invert |
| Add a key | Middle-click on the curve (and drag it straight away), **Enter** at the mouse's time, or right-click → **Add Key** |
| Move | Drag a key or a tangent handle. **Shift** while dragging locks to the first axis moved along |
| Pan | Right-drag, or **Alt** + middle-drag |
| Zoom | **Alt** + right-drag |
| Fit | **F** |
| Cut, copy, paste | **Ctrl+X**, **Ctrl+C**, **Ctrl+V**. **Ctrl+Shift+V** pastes and merges; **Alt+V** pastes relative |
| Snap selected keys to frames | **Ctrl+H** (**Smart Snap**) |
| Delete | **Delete** |
| Clear the selection | **Esc** |

| Key | Interpolation |
| --- | --- |
| **1** | Cubic, automatic tangents |
| **2** | Cubic, flat tangents you set |
| **3** | Cubic, broken tangents: in and out move separately |
| **4** | Linear |
| **5** | Constant |
| **6** | Flatten the tangents |
| **Ctrl+W** | Weighted tangents on or off |

The toolbar holds the same, plus:

| Toolbar | Does |
| --- | --- |
| **Time** / **Value** | The selected keys' time and value; **Multiple Values** when they differ |
| Axis snapping | **Both**, **X Only**, **Y Only** |
| Time snapping | Moved keys land on frames, at a rate you pick (or **Custom...**) |
| Value snapping | Moved and added keys land on the horizontal grid lines; **Grid Spacing** **Automatic** or **Custom...** |
| **Flatten**, **Straighten**, **Weighted Tangents** | On the selected keys |
| **Curves** › **Pre-Infinity**, **Post-Infinity** | What the curve does before its first key and after its last: **Cycle**, **Cycle with Offset**, **Oscillate (Ping Pong)**, **Linear**, **Constant** |
| **Filter...** | **Bake**, **Simplify**, **Smart Reduce** or **Smart Snap** the selected keys, or every key when none is selected |
| **View** | **Frame**, **Fit**, **Tangent Visibility** (**All Tangents**, **User Tangents**, **Selected Keys**, **No Tangents**), **Auto Frame Curves**, **Curve Tool Tips**, **Value Indicators** |

### The Curves Asset

A **Curves** asset is one saved curve shape, kept in the library to be copied into curve fields. Nothing reads it while the game runs.

| To | Do |
| --- | --- |
| Find them | Resources → **Curves** |
| Make one | **+** on that page: a new curve with no keys |
| Edit one | Double-click it: it opens in its own tab, with the Curve Editor. **Save** writes it; closing with unsaved changes asks first |
| Save one from a field | **Save** on any curve field |
| Use one | **Load** on a curve field, or drag it onto the field's row: the shape is copied in |

The built-in presets are read-only: **Linear**, **Linear Down**, **Smooth**, **Smooth Down**, **Ease In**, **Ease Out**, **Sinusoidal**, **Quadratic In Out**, **Cubic In Out**, **Quartic In Out**, **Quintic In Out**, **Circular In**, **Circular Out**, **Circular In Out**, **Exp In**, **Exp Out**, **Exp In Out**, **Bump**, **Dip**. Open one and use **Create Editable Copy** to start from it.

::: info Copied, never linked
A field that loaded a library curve keeps its own copy. Editing the library curve afterwards changes nothing that loaded it, and deleting it breaks nothing.
:::

<figure>
<img src="/assets/entitystudio/animation/curve-asset-editor.webp" alt="The built-in Bump curve open in its own tab: Save, Create Editable Copy and Read-only (built-in) above the Curve Editor toolbar and a bump from 0 to 1 and back">
<figcaption>The built-in <b>Bump</b> open in its own tab. It is read-only: <b>Create Editable Copy</b> to change it.</figcaption>
</figure>
