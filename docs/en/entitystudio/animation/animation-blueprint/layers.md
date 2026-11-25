# Animation Layers

An **animation layer** is a named piece of pose graph that another blueprint can replace while the entity runs. One locomotion blueprint calls its `UpperBody` layer; a sword blueprint fills `UpperBody` with sword poses, a bow blueprint fills it with bow poses. Changing weapon swaps the upper body without touching the legs, and the walk does not restart.

```mermaid
flowchart LR
    M["my_anim Main"] --> L["Linked Anim Layer UpperBody"]
    L --> D["my_anim's own UpperBody"]
    L --> S["sword_anim's UpperBody"]
    L --> B["bow_anim's UpperBody"]
```

| Part | Where | Does |
| --- | --- | --- |
| A layer | **Animation Layers** in the Blueprint tab | Declares a name and the poses it takes in, and holds a default body |
| **Linked Anim Layer** | A node in a pose graph | Calls the layer: hands it poses, gets its pose back |
| **Input Pose** | A node inside a layer | The pose the caller handed in |
| **Layer Overlay** | On the **Animation Blueprint** component | The blueprints whose bodies replace the layer's own |

## Declaring a Layer

Click **+** on **Animation Layers** in the Blueprint tab, or right-click it → **Add Animation Layer**. The layer is named `NewLayer` (then `NewLayer1`…), takes one input called `In Pose`, and opens in a tab of its own holding an **Input Pose** and an **Output Pose**, not yet wired together.

| Setting | Default | What it does |
| --- | --- | --- |
| **Name** | `NewLayer` | What calls and overlays match it by. Cannot be blank, `Main`, or another layer's name: a name that is refused stays as it was |
| **Input Poses** | `In Pose` | The poses a caller hands in, comma separated: `In Pose` or `Base, Aim`. Spaces round each name are dropped, and so are blank and repeated names. Empty makes a layer that builds its pose from nothing |

Together, the name and the input poses are the layer's **signature**: another blueprint can stand in for the layer only if it declares the same one.

| To | Do |
| --- | --- |
| Open its graph | Double-click its row, or right-click → **Open Layer** |
| Rename it | Its **Name** in the Inspector, or right-click → **Rename Layer**. Every **Linked Anim Layer** calling it follows |
| Rename an input | Change that name in **Input Poses**: the list is read in order, so the first name replaces the first input. **Input Pose** nodes reading it follow |
| Add an input | Add a name at the end: each **Linked Anim Layer** grows a pin for it |
| Delete it | Right-click → **Delete Layer**. Its tab closes; calls to it show `Error: unknown animation layer: '…'` |

The layer's row shows its signature: `UpperBody  (In Pose)`.

::: warning The input list is matched by position
Each name replaces the one that was in its place. Removing a name from the front of `Base, Aim` leaves `Aim` in first place: the **Input Pose** nodes that read `Base` now read `Aim`, the wires into each **Linked Anim Layer**'s first pin now feed `Aim`, and the wires that fed `Aim` lose their pin. To drop an input, remove it from the end, or check the wires after.
:::

::: warning Renaming does not reach other blueprints
Renaming `UpperBody` in `my_anim`, or changing its inputs, renames nothing in `sword_anim` or `bow_anim`. Their `UpperBody` no longer matches, and stops filling it until you rename it there too.
:::

## The Layer's Body

A layer's tab is a pose graph like the Main Anim Graph: clips, blend spaces, state machines, skeletal controls, ending in its **Output Pose**. What it builds here is what runs when no overlay replaces it.

### Input Pose

The pose the caller handed in, on one pin. It sits in the layer's tab when the layer is made; it can be deleted (a full-body layer that ignores its input is a good layer) and added again from **Add Node**.

| | |
| --- | --- |
| Title | **Input Pose** |
| Out | The pose, its pin named after the input it reads: **In Pose** |
| **Input Pose** (setting, in the graph's Inspector) | Which of the layer's input poses this node gives, from a list of the layer's **Input Poses**. Empty means the first |

Several **Input Pose** nodes may read the same input: the caller works it out once and each of them copies it.

| Message | Means |
| --- | --- |
| `Input Pose is only available inside an animation layer` | It was pasted into the Main Anim Graph |
| `Input Pose reads an input this layer no longer declares` | Its input was removed from **Input Poses**: pick another |
| `Input Pose 0 is out of range: this layer declares 0 input pose(s)` | The layer's **Input Poses** is empty: it has nothing to give. Delete the node |
| `Input Pose cannot be read inside a Save Cached Pose subtree` | Move it out from under the **Save Cached Pose** |

**Add Node** offers it in the layer's own tab only: not in the Main Anim Graph, and not inside the states of a state machine in the layer. To use the input together with a state machine, combine the two at the layer's top level, for instance with a [Layered Blend Per Bone](./anim-graph/blending.md#layered-blend-per-bone).

<!-- check: Input Pose is not in Add Node inside a state of a machine in a layer (state bodies are AnimGraph, the node is registered for AnimLayerGraph only); the compiler would accept one pasted there (LayerInputPoseEditorNode.layer walks out through nested graphs) — confirm whether pasting works before mentioning it -->

## Calling a Layer

Add a **Linked Anim Layer** node to the Main Anim Graph, to a state's graph, or to another layer's tab, and pick the layer in its **Layer** setting in the graph's Inspector. It is not offered in the Event Graph.

| | |
| --- | --- |
| Title | `Linked Anim Layer: UpperBody`; **Linked Anim Layer** until a layer is picked |
| Inputs | One pose pin per input of the layer, named after it, in the layer's order. Until a layer is picked: one pin, **In Pose** |
| Out | **Pose**: what the layer built |
| **Layer** | Which layer to call: a list of this blueprint's own layers. Only shown in the graph's Inspector, not on the node |

| Input pin | |
| --- | --- |
| Wired | Worked out every frame the node has weight, and handed to the layer, whether its body reads it or not |
| Unwired | The rest pose. No warning: a layer that ignores its input is common |

| Message | Means |
| --- | --- |
| `Linked Anim Layer has no layer assigned` | Pick one in **Layer** |
| `unknown animation layer: 'UpperBody' (declared: Hands)` | The layer it names was deleted, or the node was pasted from another blueprint. The list in brackets is what this blueprint declares; `(this blueprint declares none)` when it has none |
| `animation layer 'Hands' calls itself (through …)` | A layer calls itself, directly or through other layers. The blueprint does not play until the loop is broken |

Like any node, a **Linked Anim Layer** on a branch with no weight is not run at all: the layer's playheads and state machines stand still until its branch counts again.

A typical upper-body layer takes the locomotion pose in and changes the arms:

```mermaid
flowchart LR
    BS["locomotion"] --> LL["Linked Anim Layer UpperBody"]
    LL --> OP["Output Pose"]
```

Inside `UpperBody`: **Input Pose** → **Layered Blend Per Bone** (base: the input; layer: `hold_right` from the spine up) → **Output Pose**. See [Layered Blend Per Bone](./anim-graph/blending.md#layered-blend-per-bone).

<figure>
<img src="/assets/entitystudio/animation/abp-layer-main.webp" alt="The Main Anim Graph: Get Speed into a Blend Space of locomotion, through Linked Anim Layer: UpperBody, into Output Pose">
<figcaption>The Main Anim Graph calls the layer: the locomotion pose goes in on <b>In Pose</b>, the layer's result comes out on <b>Pose</b>.</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/animation/abp-layer-body.webp" alt="The UpperBody layer tab: Input Pose into the Base of a Layered Blend Per Bone, Play hold_right into Blend 0, its Pose into Output Pose">
<figcaption>Inside the <code>UpperBody</code> tab: the input as the base, <code>hold_right</code> blended over it from <code>spine</code> up.</figcaption>
</figure>

### A Layer with Two Inputs

A layer can take more than one pose. An aiming layer with **Input Poses** `Base, Aim` gets two pins on every call: the locomotion on **Base**, an aim pose on **Aim**. Inside, two **Input Pose** nodes, one set to `Base` and one to `Aim`, give them back.

<figure>
<img src="/assets/entitystudio/animation/layer-two-inputs.webp" alt="The Main Anim Graph: Get Speed into locomotion, its Pose into the Base pin of Linked Anim Layer: Aiming, a Sequence Player of bow_aim_right into its Aim pin, and the layer's Pose into Output Pose">
<img src="/assets/entitystudio/animation/layer-two-inputs-body.webp" alt="The Aiming tab: an Input Pose node reading Base into the Base of a Layered Blend Per Bone, a second Input Pose node reading Aim into Blend 0, the layered blend into Output Pose">
<figcaption>Above, the Main Anim Graph calls <code>Aiming</code> (<b>Input Poses</b> <code>Base, Aim</code>): <code>locomotion</code> on <b>Base</b>, <code>bow_aim_right</code> on <b>Aim</b>. Below, inside the <code>Aiming</code> tab: one <b>Input Pose</b> set to <code>Base</code>, one to <code>Aim</code>, combined here by a Layered Blend Per Bone from <code>spine</code> up.</figcaption>
</figure>

### Calling One Layer from Two Places

| The layer is run by | Two **Linked Anim Layer** nodes calling it give |
| --- | --- |
| Its own body | Two independent copies: each with its own playheads and state machines, each worked out |
| An overlay | One copy, moved on once a frame: the playheads are shared. Its pose is worked out once per call, each with that call's input poses |

## Filling a Layer from Another Blueprint

An **overlay** is a blueprint that declares a layer of the same name and inputs, and builds its own body for it. Its Main Anim Graph is never run as an overlay; only its layers are.

1. Make `bow_anim`, with **Target Skeleton** or **Preview Subject** on the same rig as `my_anim`.
2. **+** on **Animation Layers**; name it `UpperBody`, **Input Poses** `In Pose`, as in `my_anim`.
3. Build its body: **Input Pose** → a **Layered Blend Per Bone** with `bow_aim_right` from `spine` up → **Output Pose**. Save.
4. On the prefab, on its **Animation Blueprint** component (which plays `my_anim`), add `bow_anim` to **Layer Overlay**.

| An overlay | |
| --- | --- |
| Matches | By layer name and input poses, see below |
| Fills | Only the layers it declares. The rest keep `my_anim`'s own bodies |
| Runs | Its own Event Graph and Java Updates, with its own variables: a weapon's overlay can work out what only it needs |
| Also gets | Values set on the component from outside, such as a script's **Set Anim Variable**, by name |
| Starts | Its **Event Initialize Animation** runs when it is linked |
| Is played on | This entity's skeleton: its clips should be made for the same rig as `my_anim`'s |

Changing **Layer Overlay** while the entity runs never restarts the base blueprint: state machines and clips keep going, which is the point of changing weapon mid-stride. Removing an overlay brings the layer's own body back.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-layer-overlay.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-layer-overlay.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_first_entity</code> played as the player, wearing <code>my_anim</code>: first with its own <code>UpperBody</code>, then with <code>bow_anim</code> added to <b>Layer Overlay</b> on the prefab. The arms draw the bow; the legs still walk with <code>my_anim</code>.</figcaption>
</figure>

### Matching

| Rule | |
| --- | --- |
| Same name | Exactly: `upperBody` does not fill `UpperBody` |
| Same input poses | The same names in the same order. `In Pose` and `Base` are different layers even though both take one pose |
| Called | Only a layer some **Linked Anim Layer** calls can be filled. A layer declared but never called is never asked for |
| Two overlays declaring the same layer | The one lower in the **Layer Overlay** list fills it. The list cannot be reordered: remove the one that should lose |
| Blank rows, the same overlay twice | Ignored |

### The Overlay's Own Variables

An overlay has its own variable table. A variable called `Speed` in `bow_anim` is not `my_anim`'s `Speed`: it is only written by what writes `bow_anim`'s variables.

| Writes the overlay's variables | Does not |
| --- | --- |
| Its own Event Graph | `my_anim`'s Event Graph |
| Its own **Java Updates**, picked in its **Basic Settings** | `my_anim`'s Java Updates |
| Values set on the component from outside, by name: **Set Anim Variable**, replicated variables, `/es param` | **Blueprint Overrides** on the component: they are for `my_anim`'s **Exposed** variables only |

::: tip An overlay that needs the movement
If `bow_anim`'s body reads `Speed`, give `bow_anim` the **Vanilla Player** Java Update too, or work `Speed` out in its own Event Graph. Otherwise it stays at its default, and the overlay plays as if the character stood still. See [Java Updates](./java-updates.md).
:::

### Events in an Overlay

| Event | In the overlay |
| --- | --- |
| **Event Initialize Animation** | When it is linked, after the base blueprint's own. Again whenever it is built anew, such as after it is saved |
| **Begin Play** | In the game, with the base blueprint's; an overlay linked later gets it when it is linked |
| **Event Update** | Every update, right after the base blueprint's, whether or not its layer has weight just then |
| **Event Post Evaluate Animation** | After the base blueprint's |
| **On Animation Notify**, the **On Anim Notify State** events | For the clips its own layer bodies play. Notifies of a montage go to the base blueprint |
| **Event Linked Animation Layers Initialized** | Never: that one belongs to the base blueprint, see [below](#event-linked-animation-layers-initialized) |

When an overlay is taken off, its Event Graph is stopped: its waits, timers and bound events go with it.

### What the Overlay Shares with the Base

| | |
| --- | --- |
| Montages | A **Slot** node inside an overlay's layer plays the base's montages, as one in the base would. See [Slots and Groups](../montages/slots-and-groups.md) |
| Sync groups | Its players join the base's [sync groups](./anim-graph/playing-clips-and-blend-spaces.md#sync-groups-and-markers) of the same name: a bow walk can stay in step with the legs |
| Curves | Its clips' curves are added to the base's: **Get Curve Value** in `my_anim`, curve alphas and morph targets see them |
| Root motion | What its clips extract moves the body like the base's own |
| The entity | Its Event Graph reads the same entity and movement as the base's |
| Size on screen | Under **Update Rate Optimization**, the same size bracket as the base, for its skeletal controls' **LOD Threshold** |

### Changing Overlays While It Runs

**Layer Overlay** is part of what the server sends to every player and saves with the world. From Java, set it on the server with `setLayerRefs(List<String>)` on the `AnimationBlueprintComponent`, the overlays' references in a list; `layerRefs()` reads it back.

| Change | What happens |
| --- | --- |
| An overlay added | Built and linked a frame or so later, or as soon as its asset has loaded. The base keeps playing |
| Overlays that stay in the list | Keep going where they were: their playheads and variables are untouched |
| An overlay taken off | Let go: the layers it filled return to the base's own bodies. Added again later, it starts afresh, with its variables at their defaults |
| Another overlay now fills a layer | Its body takes over from the next frame; the base's state machines and playheads are untouched |

<!-- check: changing Layer Overlay from the Runtime inspector while playing is under investigation; describe it here once settled -->

### Editing an Overlay While in Game

Save `bow_anim` while an entity wears it, and within about sixty frames the entity rebuilds it from the new save: its layer starts over (playheads at their start, state machines at **Entry**), its variables go back to their defaults, and its **Event Initialize Animation** runs again. `my_anim` keeps playing.

Saving `my_anim` itself rebuilds the whole blueprint: the base starts over, with its overlays.

### When Nothing Fills It

| Situation | Result |
| --- | --- |
| **Layer Overlay** is empty | Each layer runs its own body in this blueprint |
| An overlay declares none of the layers the graph calls | Nothing changes; the log says `layer overlay '…' implements none of the layers this graph calls (names and input poses must match)`, once |
| An overlay matches some layers but not others | It fills the ones that match; the others keep their own bodies, and nothing is logged about them |
| An overlay's asset cannot be found | The layers keep their own bodies; the log says once `layer overlay '…' was not found, or has no compiled graph; the layers it would fill keep their own bodies`. It is linked as soon as the asset turns up |
| An overlay has errors | Not linked; the log says it failed to compile, or failed to load |
| An overlay's clips are made for another rig | It is linked and played on this rig: the bones this rig lacks are left out, one log line each (`layer overlay '…': clip …: joint not in skeleton: …`) |
| The layer's own **Output Pose** is not wired | The rest pose, with a warning in the layer's tab. A new layer starts like this: its **Input Pose** is not wired to its **Output Pose** |

## Event Linked Animation Layers Initialized

Runs once in the base blueprint's Event Graph, right after **Event Initialize Animation**, as its overlays are first linked. Whatever has to happen once the layers are in place goes after it. See [The Event Graph](./event-graph.md#events).

It runs once whether or not every overlay could be linked yet: an overlay whose asset is still loading is linked later, without the event running again. It runs again only when the base blueprint itself is rebuilt.

## Watching Layers Run

| Where | Shows |
| --- | --- |
| The blueprint editor's preview | The layers' own bodies. **Layer Overlay** is not applied in the preview, even with a prefab as **Preview Subject** |
| The debugger | The entity as it plays, overlays included |

In the debugger's **Animation Blueprint** section, the base blueprint's layer tab is lit while its own body runs. Once an overlay fills the layer, that tab goes dark: pick the overlay, such as `bow_anim`, in the picker above the **Live** list to see its variables and its lit `UpperBody` tab. See [Debugging and Performance](./debugging-and-performance.md#picking-an-overlay).

::: tip Preview an overlay's body in its own editor
`bow_anim`'s Main Anim Graph never runs as an overlay, so it is free to serve as a test bench: in it, wire a **Sequence Player** playing `walk_forward` into a **Linked Anim Layer: UpperBody**, and that into **Output Pose**. `bow_anim`'s own preview then shows its bow arms over the walk.
:::

## Performance

| | Cost |
| --- | --- |
| An overlay's compiled graph | Made once and shared by every entity wearing it. The first entity to wear it compiles it, on the game's own thread |
| Each entity wearing an overlay | Its own copy: its variables, and its Event Graph and Java Updates run every update, even while its layer has no weight |
| Input poses | Every wired input of a **Linked Anim Layer** is worked out, whether the body reads it or not |
| The layer's own body called twice | Two copies, both worked out. An overlay called twice is moved on once |
| Worker threads | The base and its overlays go to a worker together or not at all: one overlay whose Event Graph must stay on the main thread keeps them all there |

See [Debugging and Performance](./debugging-and-performance.md#performance).

## Next

- [Java Updates](./java-updates.md): variables written by Java code.
- [The Animation Blueprint Component](./component.md): where **Layer Overlay** lives.
