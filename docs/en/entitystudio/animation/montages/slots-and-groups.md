# Slots and Groups

A montage plays **into a slot**: a named place in the Anim Graph where a **Slot** node lets it take over. **Groups** decide which montages stop each other, and **tags** say what kind of montage something is. This page covers the Slot node, where to put it, several montages and several slots at once, an upper-body slot, groups and tags.

## The Slot Node

Add it in the Anim Graph: right-click → **Add Node** → **Pose** → **Slot**. Its title shows its slot: **Slot: DefaultSlot**.

| Pin | Type | Is |
| --- | --- | --- |
| **Source** (in) | Pose | The pose to show while nothing plays in this slot |
| **Pose** (out) | Pose | The source, with whatever plays in this slot over it |

| Setting | Default | What it does |
| --- | --- | --- |
| **Slot Name** (Inspector only) | `DefaultSlot` | Which slot this node shows. A montage's slot track names the same one, letter for letter, upper and lower case included. Typed, not picked: there is no list of slots. Left empty, it means `DefaultSlot` |

Montages are not listed on the node and nothing has to be set up per montage: any montage that has a track for this slot name shows here when it plays.

## What a Slot Does Each Frame

| In the slot | The **Source** branch | The **Pose** out |
| --- | --- | --- |
| Nothing | Updated as usual | The source, untouched |
| A montage blending in or out, at weight w | Updated at weight 1 − w | The montage's pose over the source, by w |
| A montage at full weight | **Not updated at all**: its players and state machines wait where they are | The montage's pose alone |
| An additive montage | Updated at full weight | The source with the montage's difference added. See [Additive Montages](./additive-and-dynamic.md#additive-montages) |
| Several montages | Updated at 1 − the sum of their weights | Each montage by its weight; when the weights add up to more than 1, each is divided by the total |
| A gap between segments, or a segment whose clip cannot be found | | The rig's rest pose, for that montage (a missing clip is logged once) |

::: warning What waits under a full-weight montage
While a montage covers its slot fully, nothing under the Slot moves on: a state machine does not check its transitions, a walk cycle's playhead stops, its footstep notifies do not fire and its curves are not read. When the montage blends out, they pick up where they stopped. Variables and the Event Graph keep running, so the first frame after the montage the state machine may switch at once.
:::

The montage's own notifies and curves are covered in [Notifies and Curves](./notifies-and-curves.md); blend weights and their shapes in [Blending In and Out](./blending.md).

## Where to Put the Slot

```mermaid
flowchart LR
    L["Locomotion"] --> S["Slot: DefaultSlot"]
    S --> F["Foot Placement"]
    F --> K["Look At"]
    K --> O(["Output Pose"])
```

| The Slot sits | Then |
| --- | --- |
| After the locomotion, before the skeletal controls (recommended) | Feet IK, look-at and the other skeletal controls still apply over a montage: the swing plants its feet on the step it stands on |
| After the skeletal controls, right before **Output Pose** | The montage replaces their result too: no foot placement while it plays |
| Inside one state of a state machine | It shows montages only while that state plays. In any other state the montage plays, sends its events, and shows nothing |
| In an animation layer's graph | Works: a layer sees the montages of the body it runs on. See [Animation Layers](../animation-blueprint/layers.md) |
| Twice, two Slot nodes with the same name | Both show the montage, and where both are in the pose it counts twice: an additive montage is added twice, a montage's curves summed twice. The bar under the graph warns: `another Slot node already plays slot '…'`. Keep one |

## When a Montage Does Not Show

::: warning The most common reason a montage does not show
The graph has no Slot of that name, or the Slot is on a branch that is not playing. The montage then plays, sends its events, and shows nothing.
:::

| Check | |
| --- | --- |
| The slot name | The montage's track name and the node's **Slot Name** are the same, letter for letter |
| The branch | The Slot is on the path to **Output Pose** and that branch has weight: not inside an inactive state, not behind a Blend at alpha 0 |
| The component | The body has an **Animation Blueprint** component (the plain **Animation** component plays no montages) whose **Blueprint** and **Skeleton** are set |
| The montage | It has at least one segment. An empty montage plays nothing; **Play Montage** says **On Interrupted** at once |
| The blends | A very short montage with long blends barely shows, see [Short Montages](./blending.md#short-montages) |
| The group | Another montage of the same group started right after and stopped it |

On a slot that shows nothing, the notifies inside the montage's clips do not fire either (on players' games; the server runs no graph and fires them for every slot track); the notifies on the montage's own **Notifies** row still do. See [Which Notifies Fire](./notifies-and-curves.md#which-notifies-fire).

## Several Slot Tracks in One Montage

A montage can have a track per slot. Each plays at its own Slot node, at the same time and on the same clock: one position, one set of sections, one blend weight.

| | |
| --- | --- |
| Use it for | One move that drives two places in the graph: the whole body on `DefaultSlot`, a separate arm layer on `UpperBody` |
| Root motion | Read from the first (top) track only, see [Root Motion](./root-motion.md) |
| A track whose slot the graph does not have | That part shows nothing; the rest plays |
| Notifies in its clips | Fire for each track whose Slot node was playing on the last frame; on the server, which runs no graph, for every track |
| The editor's preview | Shows one track at a time, the **Preview Slot** |

## An Upper-Body Slot

`swing_right` moves the right arm, the spine and the chest, and holds the legs where the idle's first frame has them. On `DefaultSlot` it freezes the legs of a walking character for the length of the swing. Played on an upper-body slot under a **Layered Blend Per Bone**, the legs keep walking.

```mermaid
flowchart LR
    B["Blend Space: locomotion"] --> SC["Save Cached Pose: Loco"]
    U1["Use Cached Pose: Loco"] --> LB["Layered Blend Per Bone"]
    U2["Use Cached Pose: Loco"] --> UB["Slot: UpperBody"]
    UB --> LB
    LB --> DS["Slot: DefaultSlot"]
    DS --> O(["Output Pose"])
```

1. In `my_anim`, wire `locomotion` into a **Save Cached Pose** with **Cache Name** `Loco`. See [Cached Poses](../animation-blueprint/anim-graph/blending.md#cached-poses).
2. Add two **Use Cached Pose** nodes reading `Loco`.
3. Add a **Layered Blend Per Bone**. One `Loco` into **Base**.
4. Add a **Slot**, set its **Slot Name** to `UpperBody`. The other `Loco` into its **Source**, its **Pose** into **Blend 0**.
5. On the Layered Blend Per Bone, **Layer 0 Bones**: `spine`, **Depth** 0, so everything from the spine up follows the slot. See [Layered Blend Per Bone](../animation-blueprint/anim-graph/blending.md#layered-blend-per-bone).
6. Keep a `DefaultSlot` after it, for montages that move the whole body (a hit reaction, a roll).
7. Open `swing`, click the **DefaultSlot** header and set its **Slot Name** to `UpperBody`. Save both.

Playing `swing` now swings the upper body while the legs walk. The cached pose keeps one playhead for `locomotion`, so the legs under the swing and the body around it are in step.

| Upper-body montage | Watch out |
| --- | --- |
| The upper body rides on the hips | Bones are blended in local space: a swing made standing, played over a run, leans with the run's hips |
| Root motion | An upper-body montage should not carry the body: leave **Enable Root Motion** off on its clips, or put it on a montage of its own on `DefaultSlot` |
| Its group | Give upper-body montages their own **Group** (say `UpperBody`) if a full-body montage of `DefaultGroup` must not stop them, and the other way round |

<figure>
<img src="/assets/entitystudio/animation/montage-upper-body-graph.webp" alt="my_anim's Main Anim Graph: Get Speed into locomotion into Save Cached Pose: Loco along the top; below, Use Cached Pose: Loco into the Base of a Layered Blend Per Bone, a second Use Cached Pose: Loco into Slot: UpperBody into Blend 0; the layered blend into Slot: DefaultSlot into Output Pose. The layered blend is selected and the graph's Inspector shows Layer 0 Bones: spine, Depth 0">
<figcaption>Steps 1 to 6 in <code>my_anim</code>, the Layered Blend Per Bone selected: its <b>Layer 0 Bones</b> say <code>spine</code>, <b>Depth</b> 0.</figcaption>
</figure>

## Groups

Every montage belongs to a **Group** (`DefaultGroup` unless you type another in **Basic Settings**).

| Rule | |
| --- | --- |
| A new montage stops its group | Playing a montage with **Should Stop All Montages** on (the default) blends out every montage of the same group, playing or already blending out, over the new one's **Blend In**. They end as interrupted. A new swing cuts the old one |
| Other groups are left alone | An `UpperBody` group of arm moves can play over a full-body `DefaultGroup` montage |
| **Should Stop All Montages** off | The new montage plays beside the others of its group; on one slot they share it by weight |
| One root-motion montage at a time | A new montage with root motion stops the one already moving the body, whatever its group, over the new one's **Blend In** |
| A clip played as a montage | Is always in `DefaultGroup`, see [Dynamic Montages](./additive-and-dynamic.md#dynamic-montages) |
| The same montage again | Is another play: the first one is stopped as any other montage of its group |

### Several Montages at Once

| Two montages | Same slot | Different slots |
| --- | --- | --- |
| Same group | The newer one stops the older, which blends out under it | The newer one still stops the older: a group is not about slots |
| Different groups | Both play; on that slot they share the pose by weight (each divided by the total above 1) | Both play, each in its own place |

A montage stopped by a newcomer of its group blends out over the newcomer's **Blend In**, so the crossfade between the two takes exactly that long. See [Blending In and Out](./blending.md#ways-a-montage-ends).

## Tags

**Tags** describe what kind of montage this is, as gameplay tags: `ability.attack.light`, `ability.attack.heavy`, `ability.dodge`. Pick them in **Basic Settings** → **Tags**, one per row (**+** adds a row).

| | |
| --- | --- |
| What reads them | The **By tag** filter of the [montage events](./events.md#filters): `#ability.attack` hears every montage tagged `ability.attack` or anything under it, light and heavy alike |
| What they never do | Stop anything. Stopping is the **Group**'s job |
| A name that is not a registered tag | Dropped when the montage loads (and logged) |

| Tags or Group? | |
| --- | --- |
| "Every attack" for a script that listens | Tags: `ability.attack` |
| "An attack cuts the previous attack" | Group: put the attacks in one group |
| Both | Fine: they are independent |

## Next

- [Blending In and Out](./blending.md): what the weight does, and how a montage ends.
- [Playing a Montage](./playing.md): the nodes and functions that start one.
