# Additive Clips

An **additive** clip does not hold a pose: it holds a difference, such as "lean 10° further forward" or "flinch the shoulders back". Added on top of any other pose, it moves that pose by the same amount: a flinch over a walk, a breath over an aim, an aim over a run. This page covers the clip's side: the four additive rows of **Basic Settings**, what the difference is measured from, and how it is worked out. The nodes that add it are on [Blending](../animation-blueprint/anim-graph/blending.md#additive-animation).

```mermaid
flowchart LR
    C["Clip pose"] --> D["Difference"]
    B["Base pose"] --> D
    D --> R["Result"]
    P["Any pose"] --> R
```

| | An ordinary clip | An additive clip |
| --- | --- | --- |
| A Sequence Player playing it, wired to **Output Pose** | The character takes its pose | A difference with nothing under it: a crumpled character |
| The clip editor's preview, an **Animation** component | The clip | The clip's whole pose, as if it were not additive: see [How the Difference Is Worked Out](#how-the-difference-is-worked-out) |
| Belongs | Anywhere a pose goes | Under an **Apply Additive** or **Apply Mesh Space Additive**, in an aim offset, or in a montage over a Slot |
| Its "nothing" | The rest pose | No change at all: no turn, no movement, scale × 1 |

## Making a Clip Additive

Clips imported with a model are read only: make a copy first (**Create Editable Copy** in the clip editor, or right-click the clip → **Create Editable Copy**, see [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies)). Then set the four rows in the copy's **Basic Settings** and **Save**.

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/clip-additive-rows.webp" alt="Basic Settings of hurt_additive, an editable copy of hurt: Additive set to Local space, Base Pose to Frame of this animation, Base Animation empty, Base Frame 0">
<figcaption><code>hurt_additive</code>: <b>Local space</b>, measured from its own first frame. Its <b>Name</b> row still says <code>hurt</code>: a copy keeps the name stored inside the clip.</figcaption>
</figure>

| Row | Default | What it does |
| --- | --- | --- |
| **Additive** | **Not additive** | Whether the clip's poses are differences, and of which kind |
| **Base Pose** | **Skeleton reference pose** | What the differences are measured from |
| **Base Animation** | Empty | The other clip that **Scaled animation** and **Animation frame** read. Pick a clip, or drag one onto the row. Ignored by the other two |
| **Base Frame** | 0 | The frame that **Animation frame** and **Frame of this animation** read. Ignored by the other two |

All four rows are always shown on an editable clip; the ones a base pose does not read are ignored, as their tooltips say. A read-only clip does not show them. Each change is one undo step.

### Additive

| **Additive** | The clip's poses are | Use it for |
| --- | --- | --- |
| **Not additive** | The pose itself | Every ordinary clip |
| **Local space** | Differences of each bone from its base, bone by bone, each in its parent's frame | A recoil, a flinch, a breath, a lean over any pose. Added by **Apply Additive** |
| **Mesh space rotation** | Turns measured in the character's own frame: "30° right" means right for the whole character, not around the spine's parent. Position and scale differences are as in **Local space** | Aim poses that must keep pointing the same way whatever the body under them does. Added by **Apply Mesh Space Additive** and the Aim Offset node, see [Aim Offsets](../blend-spaces/aim-offsets.md) |

The difference between the two shows when the base pose is bent: a **Local space** "turn the chest 30° right" over a character leaning forward turns the chest about the leaning spine; a **Mesh space rotation** one turns it 30° right as seen from above, whatever the spine is doing.

### Base Pose

| **Base Pose** | Measured from | Reads | Use it for |
| --- | --- | --- | --- |
| **Skeleton reference pose** | The skeleton's bind pose | Nothing else | Clips made as offsets from the rig's rest pose |
| **Scaled animation** | **Base Animation**, at the same point of its length as this clip is of its own: halfway through this clip reads halfway through the base | **Base Animation** | "This walk, but leaning": a clip made from another one, whose base moves along with it |
| **Animation frame** | One frame of **Base Animation** | **Base Animation**, **Base Frame** | Poses measured from one shared pose, such as the bow aims from the level aim |
| **Frame of this animation** | One frame of this clip itself, often 0 | **Base Frame** | A move that starts from a neutral pose: a flinch, a recoil, a nod. The first frame is "nothing" and the rest is the move |

Three of the four measure from one fixed pose. **Scaled animation** reads the base clip again every frame, so it costs a second sample per frame.

::: tip Base Frame counts keys, not ruler frames
**Base Frame** counts the clip's own keys: 0 is its first, 1 its second. It does not follow the editor's **Frame Rate**. A number past the last key reads the clip's end. In a clip with keys at uneven times, the count follows the bone with the most keys.
:::

::: warning A missing Base Animation
**Scaled animation** or **Animation frame** with an empty or unfound **Base Animation** does not refuse to play: it measures from the skeleton's bind pose instead, and the game log says so when the blueprint is put on an entity (`additive clip '…' wanted base pose ANIM_FRAME from '…', which is not here — measuring from the bind pose instead`). The log names the clip by its **Name** row, which a copy keeps from its original. The character then looks wrong rather than broken. Check the log when an additive looks too strong.
:::

## How the Difference Is Worked Out

The clip's keys are not changed when you make it additive: it still holds ordinary poses, and the difference is worked out each time the clip is played. So the clip editor's preview shows the clip's own whole pose, as before; the difference only shows in a graph, a blend space or a montage.

Each frame, bone by bone:

| Part | Difference | Added back on top of a pose |
| --- | --- | --- |
| Turn | The clip's turn relative to the base's | Applied after the pose's own turn |
| Position | The clip's position minus the base's | Added to the pose's position |
| Scale | The clip's scale divided by the base's | Multiplies the pose's scale |

| Also | |
| --- | --- |
| A bone the clip does not animate | Is the same in the clip and the base, so its difference is none |
| Curves | Become differences too: the clip's value minus the base's value of the same name. A curve the base does not have is kept as it is. See [Curves](./curves.md#how-curves-blend) |
| The root | Its height and heading are compared as made, so a dip of the hips or a twist shows in the difference. Its travel is part of the difference too, unless it is taken out as any clip's is, see [Who Moves What](./root-motion.md#who-moves-what) |
| **Force Root Lock** | On the clip or on its base, holds that side's root at its first frame before comparing |
| Weight | At part weight, the difference is scaled down from "no change" smoothly: half a 40° turn is a 20° turn |

## Using an Additive Clip

| Where | Needs | Read |
| --- | --- | --- |
| A Sequence Player into **Apply Additive** | **Local space** | [Apply Additive](../animation-blueprint/anim-graph/blending.md#apply-additive) |
| A Sequence Player into **Apply Mesh Space Additive** | **Mesh space rotation** | [Apply Mesh Space Additive](../animation-blueprint/anim-graph/blending.md#apply-mesh-space-additive) |
| A blend space of additive clips, into either | Every sample of the kind the node wants | [Blend Spaces](../blend-spaces/index.md) |
| An aim offset | **Mesh space rotation** samples | [Aim Offsets](../blend-spaces/aim-offsets.md) |
| A montage segment | Either kind: the montage is added over what the Slot passes through instead of replacing it | [Additive and Dynamic Montages](../montages/additive-and-dynamic.md) |
| Nowhere: two ordinary poses instead | Nothing on the clip: **Make Dynamic Additive** subtracts one live pose from another | [Make Dynamic Additive](../animation-blueprint/anim-graph/blending.md#make-dynamic-additive) |

A Sequence Player playing an additive clip on its own puts out the difference, not a pose. Wired straight into **Output Pose**, it folds the character up.

### When the Kinds Do Not Match

When the blueprint is put on an entity, ES checks what feeds each additive input and writes to the game log if:

| Logged | Means |
| --- | --- |
| `clip … feeds an additive input but is not marked additive` | A **Not additive** clip under an Apply node: its whole pose is added as if it were a difference, folding the character up |
| `clip … is a local-space additive but feeds an Apply Mesh Space Additive` (or the other way round) | The **Additive** kind does not match the node |
| `Make Dynamic Additive produces … deltas but feeds an …` | A **Make Dynamic Additive**'s **Mesh Space** does not match the node it feeds |

A Sequence Player whose clip comes from a variable is not checked: its clip is only known while the game runs.

## Example: A Flinch Over Walking

`hurt` is a whole-body flinch from a standing pose. Made additive, it can be laid over walking, idling or aiming without a flinch clip for each.

1. Right-click `hurt` in the `es_player` cache → **Create Editable Copy**, name it `hurt_additive`.
2. In the copy's **Basic Settings**: **Additive** → **Local space**, **Base Pose** → **Frame of this animation**, **Base Frame** 0. **Save**. The first frame is now "no change", and the rest of the clip is how far the flinch moves from it.
3. In `my_anim`'s Anim Graph, wire the `locomotion` blend space (with `Speed` in its **X**) into **Base** of an **Apply Additive**, a Sequence Player playing `hurt_additive` into **Additive**, and the Apply Additive into **Output Pose**.
4. Set **Preview Values** → `Speed` to 2: the character walks, flinching on every loop of `hurt_additive`.
5. To flinch once, when hit, play `hurt_additive` as a montage over a Slot instead of a looping player; see [Additive and Dynamic Montages](../montages/additive-and-dynamic.md).

```mermaid
flowchart LR
    L["Blend Space locomotion"] --> A["Apply Additive"]
    H["Play hurt_additive"] --> A
    A --> O(["Output Pose"])
```

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/additive-flinch.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/additive-flinch.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/additive-flinch.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/additive-flinch.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_anim</code> at <code>Speed</code> 2: the plain walk, then step 3 wired (<code>locomotion</code> into <b>Base</b>, the Apply Additive into <b>Output Pose</b>) and the flinch rides over the walk; then <b>Alpha</b> 0.5, a smaller flinch.</figcaption>
</figure>

**Animation frame** with **Base Animation** `idle` and **Base Frame** 0 would work too, as long as `hurt` starts from the same stance as `idle`. Measuring from its own first frame needs no other clip and cannot drift if `idle` changes.

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| The character folds in half | A **Not additive** clip under an Apply node, or an additive clip wired straight to the output | Check the game log; set **Additive** on the clip, or move it under an Apply node |
| The additive is twice as strong as it should be, or the character leans in its rest pose | **Base Pose** is **Skeleton reference pose** but the clip was made from another pose | Measure from that pose: **Animation frame** or **Frame of this animation** |
| An aim drifts as the body bends | A **Local space** aim | **Mesh space rotation**, under **Apply Mesh Space Additive** or an aim offset |
| A curve on the additive clip reads near 0 under **Apply Additive** | There, curves become differences too: a curve keyed 1 on both the clip and its base reads 0. (An additive montage adds the clip's curves as they are keyed, see [Additive and Dynamic Montages](../montages/additive-and-dynamic.md#rules)) | Key it on the clip only, or read it from another clip |
| The clip editor shows the whole pose, not the difference | Expected: the keys are unchanged | Look at it in a graph, a blend space or a montage |
| The clip looks different after its base clip was edited | **Scaled animation** and **Animation frame** read the base clip as it is now | Measure from the clip's own frame if it must not follow the base |
