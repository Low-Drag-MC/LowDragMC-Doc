# The Control Rig Node

The **Control Rig** node runs a **Control Rig** asset on the pose flowing through the Anim Graph. The pose goes into the rig's bones, the rig moves them by its own rules ("keep the hand on the weapon", "lean into the turn"), and the result comes out. A Control Rig is an asset of its own, made and edited in its own editor (Resources → **Animation** → **Control Rig**); this page is about using one in an Animation Blueprint.

```mermaid
flowchart LR
    P["Pose in"] --> B["Rig bones"]
    V["Pins and curves"] --> R["Rig runs"]
    B --> R
    R --> O["Pose out"]
```

Bones are matched to the skeleton by name. A bone of the rig the skeleton does not have takes no part.

## Adding One

| Way | Gives |
| --- | --- |
| Drag a Control Rig asset from **Resources** onto the Anim Graph | A Control Rig node with that rig chosen |
| Right-click → **Add Node** → **Pose** → **Control Rig** | An empty node: pick the rig in its **Control Rig** row |

The node's title names the rig: `Control Rig: lean_rig`. Wire it like any skeletal control: the pose into **Source**, **Pose** on towards **Output Pose**, after the Slot if montages should be corrected too.

<figure>
<img src="/assets/entitystudio/animation/control-rig-node.webp" alt="A Control Rig node selected: Control Rig, Settings, Pins and Curves in the Inspector">
<figcaption>A <b>Control Rig</b> node from <b>Add Node</b>, no rig picked yet.</figcaption>
</figure>

## The Node's Pins

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | The pose written into the rig's bones |
| **Control Rig** | Control Rig | | Only while the **Control Rig** row is made a pin: the rig comes from the graph, a Control Rig variable for instance |
| One pin per ticked variable or control | Number, Bool or Vector, as the rig declares it | What the variable or control has by itself | Sets it every frame. See [Pins](#pins) |
| **Alpha** / **Enabled** | As **Alpha Input Type** says | 1 / true | See [Alpha](./skeletal-controls.md#alpha) |
| **Pose** (out) | Pose | | The pose the rig made |

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Control Rig** | None | The rig to run. Can be made a pin, to choose the rig while the game runs |
| **Settings** › **Reset Input Pose to Initial** | On | Put every bone of the rig back to its initial transform before the pose is written in, so a bone the incoming pose does not have starts each frame from rest rather than from where the rig left it |
| **Settings** › **Transfer Input Pose** | On | Write the incoming pose into the rig's bones before it runs. Off, the rig works from its own initial transforms and ignores the animation below it |
| **Settings** › **Transfer Input Curves** | On | Before the rig runs, give each of its curves the value the graph has for a curve of the same name. A curve nothing plays this frame is left with no value. Off, every rig curve starts each frame with no value |
| **Settings** › **Initial Pose from Skeleton** | Off | Take every bone's initial transform from this character's skeleton instead of the rig's own: for a rig made on one character and used on another of different proportions |

Either way, a curve the rig gives a value goes on from this node: whatever reads curves after it reads the rig's value. See [Curves](../../clips/curves.md).

::: warning Readers during the update see last frame's rig value
The rig runs when the pose is worked out, after the update has already been read. Whatever reads a curve during the update (**Get Curve Value** in the Event Graph, a **Blend**'s **Anim Curve Value**) gets the value the rig gave it on the frame before. Skeletal controls after the node, which read the pose flowing into them, get this frame's.
:::

## Pins

The **Pins** category lists the rig's input variables and its animatable controls, one tick box each. Tick one to give the node a pin for it.

| Row | Ticked | Unticked |
| --- | --- | --- |
| A variable | A pin that sets the variable every frame, from what is wired in or the number typed on the pin | It keeps its own default, or what a script set it to |
| A control | A pin that sets the control's value every frame, kept within the control's limits | The rig's own value |

A new pin starts at what the variable or control has by itself, so ticking one changes nothing until you wire or type something.

Listed: the rig's public, writable variables of a type a pin can carry, then its animatable controls. A row ticked for something the rig no longer has stays listed, so it can be unticked.

::: info Nothing to make a pin of
The list reads **Nothing to make a pin of** when the rig has no input variables or animatable controls, when no rig is chosen, or when the rig comes from a pin: such a rig is not known until the graph runs.
:::

## Curves

Curves of the graph read into number variables of the rig, and number variables written back out as curves.

| List | Each row | Does |
| --- | --- | --- |
| **Curves to Variables** | **Curve** (a name), **Variable** (a number variable of the rig) | Every frame, sets the variable to the value the graph has for the curve. While nothing plays the curve, the variable keeps the value it had |
| **Variables to Curves** | **Variable**, **Curve** | Every frame, writes the variable out as a curve for whatever reads curves after this node. A rig curve of the same name gives way to it |

**+** adds a row; rows can be removed and reordered.

The value of a curve here is what the whole graph comes to for it, blended from everything playing it, not only from what is wired into this node. A curve of the rig's own with the same name as one of the graph's needs no row: those cross by themselves (with **Transfer Input Curves** on).

## Event Queue

The events the rig runs each frame, in order. **+** adds a row; each row's **Event** is one of:

| Event | Runs |
| --- | --- |
| **Forwards Solve** | The every-frame event: controls and the incoming pose in, bones out |
| **Backwards Solve** | The other direction: from the bones, the control values that would have put them there. What a rig layered on an animation runs first |
| **Construction** | Rebuilds the rig's elements. In the queue, it does so every frame, which costs |
| The rig's own events | Events the rig's author added, by their names |

An empty queue runs the rig's own: the **Forwards Solve**.

## Alpha and Performance

The node has the **Alpha** and **Performance** categories every skeletal control has: see [Shared Settings](./skeletal-controls.md#shared-settings).

::: warning
At an alpha of 0, and past the **LOD Threshold**, the rig does not run at all: anything it simulates stands still meanwhile, and picks up from there when it runs again.
:::

## When It Does Nothing

| Situation | What happens |
| --- | --- |
| The rig it names is not registered (a typo, a missing asset) | The pose passes through, and the log says once `control rig '…' is not registered; the node naming it does nothing` |
| A ticked pin or a curve row names something the rig no longer has | Skipped, with a warning once in the log |
| The rig fails while it runs | The pose passes through; the debugger's **Control Rig** section shows it stopped until it starts over |
| No rig is chosen | The pose passes through |

## Example

A rig `lean_rig` made for `es_player`, with a public number variable `Lean` that bends the spine sideways:

<!-- check: lean_rig cannot be built from this wiki yet: there is no Control Rig asset or editor page. Link the Control Rig chapter's page that builds it once it exists -->


1. Drag `lean_rig` from Resources onto `my_anim`'s Anim Graph, between the Slot and **Output Pose**.
2. In **Pins**, tick `Lean`. The node grows a **Lean** pin.
3. Add a Float variable `Lean` to the blueprint and wire it into the pin; or, to let the clips drive it, add a row to **Curves to Variables**: **Curve** `Lean`, **Variable** `Lean`, and key a `Lean` curve on the turning clips.
4. Change `Lean` in **Preview Values** and watch the spine bend.

To see the rig running inside a live entity, open the [Debugger](../../../editor/debugger.md): the **Animation Blueprint** component's tab has a **Control Rig** section, see [Control Rig](../debugging-and-performance.md#control-rig).
