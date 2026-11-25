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
| **Name** | `NewLayer` | What calls and overlays match it by. Cannot be blank, `Main`, or another layer's name |
| **Input Poses** | `In Pose` | The poses a caller hands in, comma separated: `In Pose` or `Base, Aim`. Empty makes a layer that builds its pose from nothing |

Together, the name and the input poses are the layer's **signature**: another blueprint can stand in for the layer only if it declares the same one.

| To | Do |
| --- | --- |
| Open its graph | Double-click its row, or right-click → **Open Layer** |
| Rename it | Its **Name** in the Inspector, or right-click → **Rename Layer**. Every **Linked Anim Layer** calling it follows |
| Rename an input | Change that name in **Input Poses**: the list is read in order, so the first name replaces the first input. **Input Pose** nodes reading it follow |
| Add an input | Add a name at the end: each **Linked Anim Layer** grows a pin for it |
| Delete it | Right-click → **Delete Layer**. Its tab closes; calls to it show `Error: unknown animation layer: '…'` |

The layer's row shows its signature: `UpperBody  (In Pose)`.

## The Layer's Body

A layer's tab is a pose graph like the Main Anim Graph: clips, blend spaces, state machines, skeletal controls, ending in its **Output Pose**. What it builds here is what runs when no overlay replaces it.

### Input Pose

| Setting | Does |
| --- | --- |
| **Input** | Which of the layer's input poses this node gives. Empty means the first |
| Out | That pose, named after the input |

Only in a layer's graph; it is not offered elsewhere.

| Message | Means |
| --- | --- |
| `Input Pose is only available inside an animation layer` | It was pasted into the Main Anim Graph |
| `Input Pose reads an input this layer no longer declares` | Its input was removed from **Input Poses**: pick another |
| `Input Pose cannot be read inside a Save Cached Pose subtree` | Move it out from under the **Save Cached Pose** |

## Calling a Layer

Add a **Linked Anim Layer** node to the Main Anim Graph (or a state, or another layer), and pick the layer in its **Layer** setting in the graph's Inspector.

| | |
| --- | --- |
| Title | `Linked Anim Layer: UpperBody` |
| Inputs | One pose pin per input of the layer, named after it |
| Out | **Pose**: what the layer built |
| **Layer** | Which layer to call. Until one is picked: `Error: Linked Anim Layer has no layer assigned` |

A typical upper-body layer takes the locomotion pose in and changes the arms:

```mermaid
flowchart LR
    BS["locomotion"] --> LL["Linked Anim Layer UpperBody"]
    LL --> OP["Output Pose"]
```

Inside `UpperBody`: **Input Pose** → **Layered Blend Per Bone** (base: the input; layer: `hold_right` from the spine up) → **Output Pose**. See [Layered Blend Per Bone](../blending.md#layered-blend-per-bone).

<figure>
<img src="/assets/entitystudio/animation/abp-layer-main.webp" alt="The Main Anim Graph: Get Speed into a Blend Space of locomotion, through Linked Anim Layer: UpperBody, into Output Pose">
<figcaption>The Main Anim Graph calls the layer: the locomotion pose goes in on <b>In Pose</b>, the layer's result comes out on <b>Pose</b>.</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/animation/abp-layer-body.webp" alt="The UpperBody layer tab: Input Pose into the Base of a Layered Blend Per Bone, Play hold_right into Blend 0, its Pose into Output Pose">
<figcaption>Inside the <code>UpperBody</code> tab: the input as the base, <code>hold_right</code> blended over it from <code>spine</code> up.</figcaption>
</figure>

## Filling a Layer from Another Blueprint

An **overlay** is a blueprint that declares a layer of the same name and inputs, and builds its own body for it. Its Main Anim Graph is never run as an overlay; only its layers are.

1. Make `bow_anim`, with **Target Skeleton** or **Preview Subject** on the same rig as `my_anim`.
2. **+** on **Animation Layers**; name it `UpperBody`, **Input Poses** `In Pose`, as in `my_anim`.
3. Build its body: **Input Pose** → a **Layered Blend Per Bone** with `bow_aim_right` from `spine` up → **Output Pose**. Save.
4. On the prefab, on its **Animation Blueprint** component (which plays `my_anim`), add `bow_anim` to **Layer Overlay**.

| An overlay | |
| --- | --- |
| Matches | By layer name and input poses. Order in the **Layer Overlay** list does not matter: each layer is filled by whichever overlay declares it |
| Fills | Only the layers it declares. The rest keep `my_anim`'s own bodies |
| Runs | Its own Event Graph and Java Updates, with its own variables: a weapon's overlay can work out what only it needs |
| Also gets | Values set on the component from outside, such as a script's **Set Anim Variable**, by name |
| Starts | Its **Event Initialize Animation** runs when it is linked |
| Must be | Made for the same skeleton as the blueprint it fills |

Changing **Layer Overlay** while the entity runs never restarts the base blueprint: state machines and clips keep going, which is the point of changing weapon mid-stride. Removing an overlay brings the layer's own body back.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-layer-overlay.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-layer-overlay.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_first_entity</code> played as the player, wearing <code>my_anim</code>: first with its own <code>UpperBody</code>, then with <code>bow_anim</code> added to <b>Layer Overlay</b> on the prefab. The arms draw the bow; the legs still walk with <code>my_anim</code>.</figcaption>
</figure>

### When Nothing Fills It

| Situation | Result |
| --- | --- |
| **Layer Overlay** is empty | Each layer runs its own body in this blueprint |
| An overlay declares none of the layers the graph calls | Nothing changes; the log says `layer overlay '…' implements none of the layers this graph calls (names and input poses must match)` |
| An overlay is made for another skeleton | Not linked; the log says it cannot be linked |
| An overlay has errors | Not linked; the log says it failed to compile |
| The layer's own **Output Pose** is not wired | The rest pose, with a warning in the layer's tab. A new layer starts like this: its **Input Pose** is not wired to its **Output Pose** |

## Event Linked Animation Layers Initialized

Runs once in the base blueprint's Event Graph, right after **Event Initialize Animation**, as its overlays are first linked. Whatever has to happen once the layers are in place goes after it. See [The Event Graph](./event-graph.md#events).

## Next

- [Java Updates](./java-updates.md): variables written by Java code.
- [The Animation Blueprint Component](./component.md): where **Layer Overlay** lives.
