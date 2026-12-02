# Blending, Additives and Cached Poses

The players on [Playing Clips and Blend Spaces](./playing-clips-and-blend-spaces.md) make poses; the nodes on this page combine them. They mix two or more poses by a weight or a choice, give some bones a different pose than others, add one pose's difference on top of another, and share one branch between several places. How weight travels through the graph is on [The Anim Graph](./index.md#weight-decides-what-runs).

| Node | Does | Use it for |
| --- | --- | --- |
| [Blend](#blend) | Mixes **A** and **B** by a weight you drive every frame | A gradual change: a tired walk and a fresh one |
| [Blend Poses by Bool](#blend-poses-by-bool) | Picks one of two poses, fading over its own time | Armed or not, in water or not |
| [Blend Poses by Int](#blend-poses-by-int) | Picks one of several poses by a number | A stance, a movement mode |
| [Layered Blend Per Bone](#layered-blend-per-bone) | A different pose on some bones | The upper body doing something else than the legs |
| [Apply Additive](#apply-additive) | Adds a difference on top of a pose | Breathing, a lean, a recoil |
| [Apply Mesh Space Additive](#apply-mesh-space-additive) | The same, in the character's own frame | Aim poses |
| [Make Dynamic Additive](#make-dynamic-additive) | Makes a difference out of two poses while the game runs | A difference no clip carries |
| [Save / Use Cached Pose](#cached-poses) | Works a branch out once and reads it in several places | One locomotion feeding two inputs |
| [Pose Snapshot](#pose-snapshot) | A pose a script saved by name | Getting up from where a ragdoll lay |

Clips laid out by speed or direction are mixed by a [Blend Space](./playing-clips-and-blend-spaces.md#blend-space); phases with rules for when to change are a [state machine](./state-machines.md).

## Mixing Poses

### Blend

Mixes two poses: **Alpha** 0 is all **A**, 1 is all **B**, 0.3 is 70 % A and 30 % B. A mixer, not a switch: the alpha is yours every frame and can stay at 0.3 for ever.

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **A**, **B** | Pose | | The two poses |
| **Alpha** | Float | 0 | How far toward **B**. Becomes **Enabled** (Bool, on) or disappears with another **Alpha Input Type** |
| **Always Update Children** | Bool | off | Only while that setting is pinned |
| **Pose** (out) | Pose | | The mix |

| Setting | Default | What it does |
| --- | --- | --- |
| **Settings** › **Alpha Input Type** | **Float Value** | What drives the alpha: the **Alpha** pin, a switch faded in and out (**Bool Value**), or a curve of the clips playing (**Anim Curve Value**). Each has its own rows, see [Alpha](./index.md#alpha) |
| **Option** › **Reset Child On Activation** | Off | A side that comes back from no weight starts again from its beginning, rather than from where it stopped |
| **Option** › **Always Update Children** | Off | The side with no weight keeps playing unseen, so it is where it would have been when it comes back. Pinnable |

| Alpha | **A** | **B** |
| --- | --- | --- |
| 0 | Updated at the Blend's whole weight | Not updated: its time freezes |
| Between | At its share, 1 − alpha | At its share, alpha |
| 1 | Not updated | At the whole weight |

The alpha is held between 0 and 1 whatever is wired in.

::: tip Speed into a Blend
To blend by `Speed` (0 to 6) rather than by a 0 to 1 number, turn on **Map Range** under **Alpha Scale Bias Clamp**: see the tip under [Float Value](./index.md#float-value).
:::

::: warning
- Two walk cycles mixed by a Blend drift out of step and look like a limp. Put both players in one [sync group](./playing-clips-and-blend-spaces.md#sync-groups-and-markers), or use a [Blend Space](./playing-clips-and-blend-spaces.md#blend-space) instead.
- With **Always Update Children** on, the hidden side still counts as playing a little: its clips' notifies can fire.
:::

### Blend Poses by Bool

Picks between two poses on a true-or-false, and fades into the one picked over its own blend time.

<figure>
<img src="/assets/entitystudio/animation/blend-by-bool.webp" alt="A Blend Poses by Bool node selected with its blend times, Blend Type and Option groups">
<figcaption><b>Blend Poses by Bool</b> selected.</figcaption>
</figure>

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **True Blend Time** | Float | 0.1 | Seconds to fade into **True** |
| **False Blend Time** | Float | 0.1 | Seconds to fade into **False** |
| **True**, **False** | Pose | | The two poses |
| **Active** | Bool | off | Which one to show |
| **Pose** (out) | Pose | | The faded result |

The two blend times are pins from the start: wire them, or type a value into them. Turn off a blend time's **Pin** toggle in the Inspector to make it a plain setting again.

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend Type** › **Blend Type** | **Hermite Cubic** | The shape of the fade: the list in [Blend Mode](./state-machines.md#blend-mode). **Custom** follows the curve below |
| **Blend Type** › **Custom Blend Curve** | Straight line | The shape a **Custom** fade follows: left to right the fade's progress, bottom to top the picked pose's weight. Edited like any curve field, see [Editing a Curve Field](../../clips/curves.md#editing-a-curve-field) and [Custom Curve](./state-machines.md#custom-curve) |
| **Blend Type** › **Blend Profile** | (none) | A blend profile from the skeleton, to fade some bones faster than others. See [Blend Profiles](#blend-profiles) |
| **Blend Type** › **Separate Profile For False** | Off | Fade into **False** with a profile of its own, while **Blend Profile** still fades into **True** |
| **Blend Type** › **Blend Profile For False** | (none) | The profile the fade into **False** uses. Read only when the row above is on; shown either way |
| **Option** › **Child Update Mode** | **Default** | What the pose not shown does, see [Child Update Mode](#child-update-mode) |

### Blend Poses by Int

The same, for a number choosing between several poses.

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Blend Time 0** … **N** | Float | 0.1 each | Seconds to fade into each pose. Pins from the start |
| **Pose 0** … **N** | Pose | | The poses |
| **Index** | Int | 0 | Which pose to show. Below 0, pose 0; past the last, the last. A fraction is dropped |
| **Pose** (out) | Pose | | The faded result |

| Setting | Default | What it does |
| --- | --- | --- |
| **Pose Count** | 2 | How many poses, 1 to 32. The pins follow |
| **Blend Time 0** … **N** | 0.1 | As the pins, when unpinned |
| **Blend Type**, **Custom Blend Curve**, **Blend Profile** | **Hermite Cubic**, straight line, (none) | As on [Blend Poses by Bool](#blend-poses-by-bool) |
| **Option** › **Child Update Mode** | **Default** | What the poses not shown do |

Example: an Int variable `Mode` picks how the entity moves. **Pose Count** 3: **Pose 0** the `locomotion` blend space, **Pose 1** `swim_forward`, **Pose 2** `fly_hover`, with **Blend Time 1** at 0.4 so diving in is slower than the rest. The built-in player is built the same way on a much larger scale: its `Base` variable picks among 23 poses, see [Java Updates](../java-updates.md#base).

### How a Blend List Fades

Blend Poses by Bool and by Int (the **blend lists**) fade the same way:

| Aspect | Behaviour |
| --- | --- |
| It remembers | Each pose has its own weight, moving toward 1 for the one picked and toward 0 for the rest. A switch is a fade, not a cut |
| Picked again mid-fade | It fades from where it was. Changed again before a fade has finished, three or more poses fade at once, each from where it was |
| Fade time | The picked pose's blend time, scaled by how far it has to go: from no weight, the whole time; from half, half of it |
| The very first pick | Snaps: there was nothing to fade from |
| A blend time of 0 | A cut. Below 0 counts as 0 |
| A pose at no weight | Is not worked out at all |

#### Child Update Mode

| **Child Update Mode** | A pose not shown | Use it for |
| --- | --- | --- |
| **Default** | Stops, and picks up where it stopped when it comes back | Most cases |
| **Reset Child On Activate** | Starts again from its beginning when it is picked while at no weight | A pose that should always start fresh: a draw, a landing, a reaction. The built-in player's lists use it |
| **Always Tick Children** | Keeps playing unseen | A cycle that must stay in step with time while hidden |

::: warning
Under **Always Tick Children** a pose that is not shown still counts as playing a little: its clips' notifies can fire.
:::

#### Blend Profiles

A **blend profile** is a table on the skeleton giving some bones their own speed: the legs arrive before the arms. The **Blend Profile** row lists the preview rig's profiles made for fades (**Time Factor** and **Weight Factor**, whose numbers are explained under [Blend Profile](./state-machines.md#blend-profile)); you can also drag one from the **Skeleton** tab onto the row. A **Blend Mask** profile is not offered and not accepted here: it is for [Layered Blend Per Bone](#blend-masks).

The profile used is the one of the pose being picked, decided at each pick: that is how **Blend Profile For False** gives the fade into **False** its own profile. Profiles are made in the skeleton's editor.

### Which One

| You have | Use |
| --- | --- |
| A number that should mix continuously | **Blend** |
| A yes/no that should fade over a time | **Blend Poses by Bool** |
| A choice among a few poses | **Blend Poses by Int** |
| Clips laid out by speed or direction | **Blend Space** |
| Phases with rules for when to change: take-off, air, landing | A [state machine](./state-machines.md) |

## Layered Blend Per Bone

Blends poses with a different weight per bone: the legs keep walking while the arms or the spine do something else, such as `hold_right` from `es_player.glb`.

<figure>
<img src="/assets/entitystudio/animation/layered-blend.webp" alt="A Layered Blend Per Bone node selected: Layer 0 Bones and Branch Filter in the Inspector">
<figcaption><b>Layered Blend Per Bone</b> selected: <b>Layer 0 Bones</b> and the <b>Branch Filter</b> mode.</figcaption>
</figure>

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Base** | Pose | | The pose everything falls back to |
| **Blend N** | Pose | | The pose layer N's bones take |
| **Weight N** | Float | 1 | How much of layer N, 0 to 1, over all its bones. Held between 0 and 1 |
| **Pose** (out) | Pose | | The result |

| Setting | Default | What it does |
| --- | --- | --- |
| **Layers** | One layer | The layers, one row each: **+** adds one (and a **Blend N** / **Weight N** pair), **−** removes the selected one, drag a row's grip to reorder. Wires move with their layer. 1 to 8 layers; the last one cannot be removed |
| **Blend Mode** | **Branch Filter** | **Branch Filter**: each layer lists bones on the node. **Blend Mask**: each layer names a blend mask of the skeleton |
| **Curve Blend Option** | **Override** | How the curves the base and the layers play are put together. **Override**: a layer that plays a curve sets it to its own value, and the last such layer wins; the base keeps the curves no layer plays. **Do Not Override**: the base keeps its curves, and a layer only adds the ones nothing before it plays. **Blend By Weight**: the base plus each layer at its weight, so a curve both play is summed. **Normalize By Weight**: the same, divided by the sum of the weights. **Use Base Pose**: the base's curves only. **Use Max Value** / **Use Min Value**: the largest / smallest value any of them plays. A curve that comes in through a **Use Cached Pose** or a **Linked Anim Layer** is not combined here: it was already counted once |

Switching **Blend Mode** keeps both the bone lists and the masks, so changing your mind loses nothing. Each layer's row shows only what the current mode reads.

### Branch Filters

In **Branch Filter** mode each layer is a list, **Layer N Bones**, one row per bone:

| Row field | What it is |
| --- | --- |
| **Bone** | A bone of the rig. Type its name, or drag a bone from the **Skeleton** tab onto the row (replaces it) or onto the layer's header (adds a row). A name the preview rig does not have turns red |
| **Depth** | How the bone and everything under it come in, -1 to 64. New rows start at 0 |

| **Depth** | The bone | Its child | Its grandchild | Below |
| --- | --- | --- | --- | --- |
| `0` or `1` | Full | Full | Full | Full |
| `2` | 1/2 | Full | Full | Full |
| `3` | 1/3 | 2/3 | Full | Full |
| `-1` | Taken back out | Out | Out | Out |

Rows are applied **top to bottom**, each adding to what the rows above gave and held between 0 and 1. So order matters:

| Rows | Gives |
| --- | --- |
| `spine` 0, then `neck` -1 | The upper body without the head |
| `neck` -1, then `spine` 0 | The whole upper body, head included: the exclusion came first and the inclusion put the head back |

Put exclusions after the row they cut into. Drag a row by its grip to reorder.

The `es_player` skeleton, for reference:

```mermaid
flowchart LR
    R["root"] --> H["hips"]
    H --> S["spine"]
    S --> C["chest"]
    C --> N["neck, head"]
    C --> AL["shoulder_l to grip_l"]
    C --> AR["shoulder_r to grip_r"]
    C --> K["wing_l, wing_r"]
    H --> L["upper_leg_l, _r to foot"]
```

### Blend Masks

In **Blend Mask** mode each layer names a **blend mask**: a blend profile of the skeleton set to **Blend Mask** mode, with a weight per bone. Bones the mask does not list get 0.

| Use | When |
| --- | --- |
| Branch filters | A one-off, on this node only |
| A blend mask | The same bone set in several places, or weights that are not a simple ramp: an arm at 0.6, the hand at 1 |

Pick the mask on the layer's **Layer N Mask** row, or drag it from the **Skeleton** tab onto the row. Only masks are offered and accepted: a transition profile there would give every bone it does not list full weight and replace the whole skeleton. Masks are made in the skeleton's editor, see [Skeletons](../../../assets-and-import/model-assets.md#skeletons).

### How the Layers Combine

```mermaid
flowchart LR
    B["Base"] --> L0["Layer 0"]
    L0 --> L1["Layer 1"]
    L1 --> O(["Pose"])
```

1. The result starts as **Base**.
2. Each layer, in order, takes over its bones by its per-bone weight × **Weight N**. A later layer wins where two overlap.
3. Bones are mixed each relative to its parent: a layered upper body rides on whatever the hips below it are doing. There is no option to mix in the character's own frame on this node.

| Updated at | |
| --- | --- |
| **Base** | The node's whole weight, even where layers cover every bone: its notifies fire and its curves count in full, except where a layer's take their place (see **Curve Blend Option**) |
| Layer N | **Weight N**, not by how many bones it covers. Below 0.0001 it is not updated at all |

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
| `spine` Depth 0, then `neck` Depth -1 | The upper body, but the head keeps the walk's own movement |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/layered-blend-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/layered-blend-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/layered-blend-hold.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/layered-blend-hold.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The three rows of the table in turn, typed into the node's <b>Layer 0 Bones</b> in the graph's Inspector while the preview walks at <code>Speed</code> 2. The second bone row comes from the <b>+</b> under the first.</figcaption>
</figure>

To raise the arm only while something is held, drive **Weight 0** from a Bool `HoldingItem` through a **Select** (**True** 1, **False** 0), or put a **Blend Poses by Bool** on the **Blend 0** branch for a timed fade. For a montage that should move only the upper body, put a second **Slot** on the **Blend 0** branch: see [Slots and Groups](../../montages/slots-and-groups.md).

## Additive Animation

An **additive** pose does not hold a pose: it holds a difference, such as "lean 10° left" or "breathe in". Added on top of any pose, it moves that pose by the same amount. Its "nothing" is no turn and no movement, so an additive at alpha 0, or an empty **Additive** pin, changes nothing.

Additive poses come from clips whose **Additive** setting is on (making them, and what each **Base Pose** means: [Additive Clips](../../clips/additive.md)), or from a [Make Dynamic Additive](#make-dynamic-additive) node.

| Feeds an **Additive** pin | Gives |
| --- | --- |
| A Sequence Player playing an additive clip | That clip's difference, moving as the clip plays |
| A Blend Space whose samples are additive | The mixed difference |
| A Make Dynamic Additive | A difference made from two poses |

### Apply Additive

Adds an additive pose to a base pose, each bone relative to its parent.

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Base** | Pose | | The pose being added to |
| **Additive** | Pose | | A difference of the **Local space** kind |
| **Alpha** | Float | 1 | How much of the difference, 0 to 1. Held between 0 and 1 |
| **Pose** (out) | Pose | | The result |

| Branch | Updated at |
| --- | --- |
| **Base** | The node's whole weight: it is the pose, not a share of it |
| **Additive** | The node's weight × **Alpha**. Below 0.0001 it is not updated: its time freezes, and a recoil that has faded out costs nothing |

**Alpha** defaults to 1, unlike a Blend's 0: an additive with nothing wired to its alpha is meant to be on.

::: warning A faded-out one-shot resumes, it does not restart
Under an **Alpha** of 0 the additive branch freezes where it was. A one-shot (a flinch, a recoil) brought back by raising the alpha carries on from where it stopped, often its last frame. For a one-shot that plays from its start each time, play it as an additive montage: see [Additive and Dynamic Montages](../../montages/additive-and-dynamic.md).
:::

### Apply Mesh Space Additive

The same pins and the same rules, with the difference added in the character's own frame instead of each bone's parent's. Use it when the additive has to keep pointing somewhere whatever the body underneath does: an aim stays on target, where the local-space version would be swung round by the spine. Its additive must be of the **Mesh space rotation** kind.

The **Aim Offset** node is a blend space wired into one of these: see [Aim Offsets](../../blend-spaces/aim-offsets.md).

### Make Dynamic Additive

Makes an additive from two ordinary poses while the game runs: **Source** minus **Base**. For a difference no clip could carry because one side is whatever the character is doing now.

| Pin | Type | What it is |
| --- | --- | --- |
| **Base** | Pose | The pose to measure from |
| **Source** | Pose | The pose you want |
| **Additive** (out) | Pose | The difference: wire it into an Apply node's **Additive** pin |

| Setting | Default | What it does |
| --- | --- | --- |
| **Mesh Space** | Off | Off: a **Local space** difference, for **Apply Additive**. On: a **Mesh space rotation** difference, for **Apply Mesh Space Additive** |

Both inputs are updated at the node's whole weight: neither is a share of the result, they are the two things compared. So both play their notifies and both add their curves.

### Example: Breathing over a Walk

`idle` breathes. Its difference from its own first frame is only that movement, without the standing pose under it, so it can be laid over any other pose. Two ways to get it:

| With an additive clip | With Make Dynamic Additive |
| --- | --- |
| Make an editable copy of `idle`, `idle_breath`. **Additive** **Local space**, **Base Pose** **Frame of this animation**, **Base Frame** 0. Play it with a Sequence Player into **Additive** | **Source**: a Sequence Player playing `idle`. **Base**: another playing `idle` with **Play Rate** 0, so it holds its first frame. Wire **Additive** out into the Apply node |
| One asset more; nothing extra worked out each frame | No asset; two players worked out each frame |

```mermaid
flowchart LR
    L["Blend Space: locomotion"] --> A["Apply Additive"]
    S["Play idle"] --> D["Make Dynamic Additive"]
    Z["Play idle, rate 0"] --> D
    D --> A
    A --> O(["Output Pose"])
```

Either way, `locomotion` goes into **Base** of an **Apply Additive** and **Alpha** 0.5 adds half a breath to the walk.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/additive-breathing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/additive-breathing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/additive-breathing.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/additive-breathing.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The Make Dynamic Additive version, walking at <code>Speed</code> 2, seen from the side. The Apply Additive's <b>Alpha</b> typed 0, 0.5, then 1: the upper body takes on <code>idle</code>'s slow rise and fall on top of the stride.</figcaption>
</figure>

::: warning Mixing up the kinds
When the blueprint is put on an entity, ES checks everything feeding an **Additive** pin (clips, blend space samples, a Make Dynamic Additive's **Mesh Space**) and writes a warning to the game log when it is not additive, or not the kind the Apply node wants. The messages and what each means: [When the Kinds Do Not Match](../../clips/additive.md#when-the-kinds-do-not-match). Clips and blend spaces picked through a variable at run time are not checked.
:::

## Cached Poses

**Save Cached Pose** works out a branch once a frame and keeps it under a name; **Use Cached Pose** reads it back, as many times as you need. It is the only way to use one branch in several places: a pose output feeds one input.

| Node | Pins | Setting | Title |
| --- | --- | --- | --- |
| **Save Cached Pose** | **Pose** in. No output: it stands on its own | **Cache Name**, default `Cache` | `Save Cached Pose: Locomotion` |
| **Use Cached Pose** | **Pose** out | **Cache Name**: the name to read, default `Cache` | `Use Cached Pose: Locomotion` |

```mermaid
flowchart LR
    SM["Locomotion state machine"] --> SV["Save Cached Pose"]
    U1["Use Cached Pose"] --> LB["Layered Blend Per Bone"]
    U2["Use Cached Pose"] --> BL["Blend"]
    H["Play hold_right"] --> BL
    BL --> LB
```

Here one locomotion state machine feeds both the legs (the layered blend's **Base**) and half of the upper body (a **Blend** with `hold_right`, into **Blend 0**). Without the cache it would have to be built twice, as two state machines with their own states and playheads drifting apart.

| How it runs | |
| --- | --- |
| Updated | Once a frame, before the rest of the graph, at the largest weight any of its readers had the frame before |
| Worked out | Once a frame, the first time a reader asks |
| Notifies, curves, root motion | Once, at that largest weight, however many readers there are |
| A cache nobody read last frame | Is not updated this frame: when a reader appears (its state is entered), the cached branch shows where it stopped and moves from the next frame on |

| Scope | |
| --- | --- |
| A name is seen only in the graph it was saved in | The Main Anim Graph, one state's graph, or one layer's graph. A Use Cached Pose inside a state cannot read a cache saved in the Main Anim Graph |
| Inside an animation layer | A cached branch may not contain the layer's **Input Pose** |

::: warning
- `Save Cached Pose has no name`: **Cache Name** is empty.
- `duplicate cached pose name: '…'`: two Save Cached Pose nodes in one graph with the same name.
- `unknown cached pose: '…'`: no Save Cached Pose of that name in this graph. Names must match exactly.
- `cached pose cycle through '…'`: a cache that reads itself, directly or through another cache.
:::

## Pose Snapshot

**Pose Snapshot** gives back a pose saved under a name while the game runs: what a body getting up after lying as a ragdoll blends out of.

| Pin | Type | What it is |
| --- | --- | --- |
| **Pose** (out) | Pose | The saved pose |

| Setting | Default | What it does |
| --- | --- | --- |
| **Snapshot Name** | Empty | The name the pose was saved under. The node is titled with it: `Pose Snapshot: GetUp` |

The pose is saved by a script calling **Save Pose Snapshot** on the Animation Blueprint component, with a name (see [Script Functions](../component.md#others)):

| | |
| --- | --- |
| What is kept | The pose as drawn at that moment, physics included |
| Saving again under the same name | Replaces it |
| A name nothing was saved under | The node gives the rest pose |

To get up from a ragdoll: as physics lets go, a script calls **Save Pose Snapshot** with `GetUp`. The graph then shows **Pose Snapshot: GetUp** in a state of its own and crossfades from it into the get-up clip, so the body rises from where it lay. Ragdolls themselves are covered in the Physics chapter.

<!-- check: link the Physics chapter's ragdoll page once it exists -->

## Aim Offsets

Leaning the upper body toward where the character looks has its own page: [Aim Offsets](../../blend-spaces/aim-offsets.md).

## Animation Layers

Holes in the graph that another blueprint can fill (a weapon's upper body swapped in without editing the character's graph) have their own page: [Animation Layers](../layers.md).

## Next

- [State Machines](./state-machines.md): switching between poses by rules.
- [Skeletal Controls](./skeletal-controls.md): adjusting single bones after the blend.
