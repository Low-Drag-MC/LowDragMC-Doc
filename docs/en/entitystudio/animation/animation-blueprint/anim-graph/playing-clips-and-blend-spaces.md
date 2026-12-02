# Playing Clips and Blend Spaces

Every pose in an Anim Graph starts at a **player**: a node that turns an animation asset into a pose and keeps a playhead running through it. This page covers the two players in full, every pin and setting, and **sync groups**, which keep several players in step.

| Node | Plays | Title on the graph |
| --- | --- | --- |
| [Sequence Player](#sequence-player) | One [clip](../../clips/index.md) | `Play walk_forward` |
| [Blend Space](#blend-space) | A [blend space](../../blend-spaces/index.md): several clips mixed by one or two numbers, in step | `Blend Space: locomotion` |
| **Aim Offset** | A blend space of aim poses, added on top of another pose | `Aim Offset: bow_aim`. Its own page: [Aim Offsets](../../blend-spaces/aim-offsets.md) |

How a pose travels from a player to **Output Pose**, and what a branch's weight does to it, is on [The Anim Graph](./index.md#how-a-pose-flows).

## Sequence Player

Plays one clip: the leaf of nearly every graph.

<figure>
<img src="/assets/entitystudio/animation/anim-graph-sequence-player.webp" alt="A Sequence Player playing walk_forward selected, its settings in the graph Inspector panel: Clip, Loop, Start Position, Sync Group, Sync Role">
<figcaption>A Sequence Player selected: its settings are in the graph's <b>Inspector</b> panel, each pinnable one with a <b>Pin</b> toggle on the right.</figcaption>
</figure>

| To add one | Do |
| --- | --- |
| From a clip | Drag the clip from Resources onto the graph. The node is made with the clip set and is titled after it: `Play walk_forward` |
| Empty | **Add Node** → **Pose** → **Sequence Player**, then pick the clip on its **Clip** row |
| As a whole state | Drag the clip into a [state machine](./state-machines.md): a state named after the clip, with the player already wired to the state's **Output Pose** |
| Change the clip | Pick another on the **Clip** row, or drag a clip from Resources onto the row. The title follows |

### Pins

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Clip** | Clip | The row's clip | Only while **Clip** is pinned. See [Choosing the Clip with a Variable](#choosing-the-clip-with-a-variable) |
| **Loop** | Bool | What the row said: on for **Loop**, off for **Once**, and under **Use Clip's Setting** the clip's own **Loop** | Only while **Loop** is pinned. On loops, off plays once |
| **Start Position** | Float | The row's value | Only while **Start Position** is pinned |
| **Play Rate** | Float | 1 | A multiplier on time, read every frame. See [Play Rate](#play-rate) |
| **Pose** (out) | Pose | | The clip's pose at the playhead |

Pinned settings come first on the node, in the order the Inspector lists them, then **Play Rate**.

### Settings

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Clip** | Empty | Which clip. Pinnable | Empty is an error: `Sequence Player has no clip assigned` |
| **Loop** | **Use Clip's Setting** | Whether the playhead wraps at the end. See [Loop](#loop). Pinnable | **Once** for a state that leaves on [Exit Time](./state-machines.md#exit-time) |
| **Start Position** | 0 | Seconds into the clip where the playhead starts, each time the player starts again. Pinnable | Different values on two copies of `idle` so a crowd does not breathe in unison |
| **Sync Group** | Empty | The [sync group](#sync-groups-and-markers) it plays in. Empty is none | Two walk cycles mixed by a **Blend** |
| **Sync Role** | **Can Be Leader** | **Can Be Leader** or **Always Follower** in that group | **Always Follower** for a player whose length must never set the pace |

### Loop

| **Loop** | At the end of the clip | Playing backwards, at the start |
| --- | --- | --- |
| **Use Clip's Setting** | Whatever the clip's own **Loop** says (see [Basic Settings](../../clips/index.md#basic-settings)) | The same |
| **Loop** | Wraps to the start, whatever the clip says | Wraps to the end |
| **Once** | Stops on the last frame and stays there. A clip that loops on its own still holds its last frame here, rather than jumping back to its first | Stops on the first frame |

Pinned, **Loop** becomes a Bool pin: on loops, off plays once. There is no pinned form of **Use Clip's Setting**: the pin starts as what the row gave at that moment (under **Use Clip's Setting**, the clip's own **Loop**), so pinning changes nothing until you wire or tick the pin. From then on the pin decides: a later change to the clip's own **Loop** no longer reaches this player.

### Play Rate

| **Play Rate** | The playhead |
| --- | --- |
| 1 | The clip's own speed |
| 0.5 / 2 | Half / double speed. Notifies, curves and root motion speed up or slow down with it |
| 0 | Stands still: the pose holds, and no notifies fire |
| Negative | Runs backwards. On **Once**, it stops at the start: set **Start Position** to the clip's length to play a one-shot in reverse |
| Anything, while the player follows a sync group | Ignored: a follower moves at the group's pace |

The pin is read every frame, so wire a variable into it to keep the feet on the ground: the **Vanilla Player**'s `Rate` exists for that, see [Java Updates](../java-updates.md#rate).

### Start Position

| Situation | Where the playhead starts |
| --- | --- |
| A value inside the clip | That many seconds in |
| Past the end, on a looping player | Wrapped round into the clip |
| Past the end, on **Once** | On the last frame |
| Pinned and wired | The value the pin has at the moment the player starts again. Changing it while the player runs does nothing until the next restart |

The player starts again (playhead back to **Start Position**, sync position forgotten) when:

| Event | See |
| --- | --- |
| The entity's graph is first created | |
| Its state in a state machine is entered fresh | [State Machines](./state-machines.md) |
| A **Blend** with **Reset Child On Activation**, or a blend list with **Reset Child On Activate**, brings its branch back from no weight | [Blending](./blending.md) |
| A pinned **Clip** changes to another clip | [Choosing the Clip with a Variable](#choosing-the-clip-with-a-variable) |

### What It Does Each Frame

| It | Notes |
| --- | --- |
| Keeps its own playhead | Two Sequence Players on the same clip are two separate playheads |
| Moves the playhead by the frame's time × **Play Rate** | Only while it carries weight: a branch nobody looks at keeps its place. See [Weight](./index.md#weight-decides-what-runs) |
| Fires the clip's notifies as the playhead passes them | With its share of the pose as their weight, see [Notifies and Blending](../../clips/notifies.md#notifies-and-blending). In a sync group, only the leader's fire by default |
| Adds the clip's curves | Each value times its share of the pose: a walk at 30 % of the pose gives 30 % of its curve values. See [Curves](../../clips/curves.md) |
| Handles the clip's travel | At its share of the pose. Whether the travel moves the entity, stays in the pose or is thrown away is the blueprint's **Root Motion Mode**, see [Root Motion Mode](../../clips/root-motion.md#root-motion-mode) |

A clip that cannot be found when the entity loads plays the rest pose, and the game log says which (`clip not found`).

### Additive Clips

A clip whose **Additive** is set holds differences, not a pose. A Sequence Player playing one outputs that difference: on its own it would fold the character up. Wire it into the **Additive** pin of an **Apply Additive** or **Apply Mesh Space Additive**, see [Additive Animation](./blending.md#additive-animation). Its curves come out as differences too, and so does its travel, unless the travel is taken out as any clip's is (see [Who Moves What](../../clips/root-motion.md#who-moves-what)). Making a clip additive: [Additive Clips](../../clips/additive.md).

### Choosing the Clip with a Variable

A weapon's idle, a creature's taunt, picked while the game runs: pin **Clip** and feed it from a variable.

1. In the Blueprint tab, add a variable `IdleClip` and set its **Type** to the clip asset type (see [Type](../variables.md#type)). Give it a default, such as `idle`.
2. Select the Sequence Player and switch on the **Pin** toggle at the end of the **Clip** row. A **Clip** pin appears on the node.
3. Drag `IdleClip` from the Blueprint tab onto the graph and wire its getter into **Clip**.

| When | Then |
| --- | --- |
| The variable names another clip | The player starts again from **Start Position** with the new clip, rather than coming in partway through |
| The variable is empty, or names a clip that cannot be found | The rest pose |
| The pin is unwired | It plays the clip it was pinned with |

::: warning What a clip pin cannot do
- Only a variable's getter can feed it. Anything else wired in is an error: `a Sequence Player's Clip pin can only be driven by a variable of that asset type …`.
- A clip picked this way is not checked when the blueprint loads: if it is additive under a plain player, nothing warns you.
- Its curves count only for curve names the blueprint already knows from a clip it names directly (a player's **Clip** row, a blend space's samples). Other curves of that clip are skipped.
:::

### Example: Characters That Share a Blueprint

Several prefabs play `my_anim`. Two things should differ between them: which idle they play, and where in it they start, so that a row of them does not breathe in unison.

1. Add two variables with **Scope** **Exposed**: `IdleClip` (the clip type, default `idle`) and `IdleOffset` (`float`, default 0).
2. On the idle's Sequence Player, pin **Clip** and **Start Position**. Wire the getter of `IdleClip` into **Clip** and of `IdleOffset` into **Start Position**.
3. Save. Each prefab's **Animation Blueprint** component now has `IdleClip` and `IdleOffset` rows under **Blueprint Overrides**: give each prefab its own idle and its own offset, say 0, 0.7 and 1.4 seconds.

See [Scope](../variables.md#scope) and [Blueprint Overrides](../variables.md#blueprint-overrides).

::: tip
An unpinned setting is cheaper to read and easier to see in the Inspector. Pin only what something has to change.
:::

## Blend Space

Plays a [blend space](../../blend-spaces/index.md): one pose mixed out of several clips, placed by one or two numbers. This is how locomotion is built.

<figure>
<img src="/assets/entitystudio/animation/blendspace-node.webp" alt="A Blend Space node made by dropping locomotion_8way on the Anim Graph: pins X, Y and Play Rate, wired into Output Pose; its Inspector with Blend Space, Sync Group and Sync Role">
<figcaption><code>locomotion_8way</code> dropped on the Anim Graph and selected. Wire <code>Direction</code> into <b>X</b> and <code>Speed</code> into <b>Y</b>.</figcaption>
</figure>

| To add one | Do |
| --- | --- |
| From a blend space | Drag it from Resources onto the graph: a **Blend Space** node titled `Blend Space: locomotion` |
| Empty | **Add Node** → **Pose** → **Blend Space**, then pick the asset on its **Blend Space** row |
| As a whole state | Drag the blend space into a state machine: a state named after it, the node already wired to its **Output Pose** |

### Pins and Settings

| Pin | Type | Default | What it does |
| --- | --- | --- | --- |
| **Blend Space** | Blend Space | The row's asset | Only while **Blend Space** is pinned: a Blend Space variable's getter chooses the space |
| **X** | Float | 0 | The point on the horizontal axis, in that axis's own units: `Speed` for `locomotion` |
| **Y** | Float | 0 | The point on the vertical axis. Both pins are always there; a one-axis space ignores **Y** |
| **Play Rate** | Float | 1 | A multiplier on the speed of the shared cycle |
| **Pose** (out) | Pose | | The mixed pose |

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend Space** | Empty | Which blend space. Pick it, or drag one onto the row. Pinnable. Empty is an error: `Blend Space has no asset assigned` |
| **Sync Group**, **Sync Role** | Empty, **Can Be Leader** | As on the Sequence Player; see [A Blend Space in a Group](#a-blend-space-in-a-group) |

Both axis pins stay on the node whatever the asset is: a node whose pins followed the asset would lose a wire every time someone edited the shared blend space.

### What It Does with X and Y

```mermaid
flowchart LR
    I["X and Y"] --> S["Smoothing"]
    S --> C["Clamp or wrap"]
    C --> W["Sample weights"]
    W --> P["Mixed pose"]
```

1. Smooths each value as the blend space's axis says (**Smoothing Time**, **Smoothing Type**), so a speed that jumps from 0 to 6 in one tick does not pop the blend.
2. Holds the point inside each axis's range, or wraps it round an axis with **Wrap Input**.
3. Finds the samples around that point and mixes them, at most three at once.

All of it is set on the asset, not on the node: see [Axis Settings](../../blend-spaces/index.md#axis-settings) and [How Samples Blend](../../blend-spaces/index.md#how-samples-blend).

| Pitfall | |
| --- | --- |
| **X** and **Y** take the axis's own units | An axis from 0 to 6 blocks per second wants a speed in blocks per second, not a fraction from 0 to 1 |
| Inputs outside the range are clamped | On an axis without **Wrap Input**, speed 9 on a 0 to 6 axis plays as 6 |
| The node starts again when its state is entered | The cycle goes back to its beginning and the smoothing forgets the old input, so the blend does not sweep across the space from a stale value |

### Play Rate and the Shared Cycle

All samples of a blend space play at the same fraction of their own length, and that fraction moves at a pace set by the mix: `walk_forward` (about 0.82 s) and `trot_forward` (about 0.9 s) stay at the same point of their cycles through the whole blend. Two Sequence Players under a plain **Blend** cannot do that. How the cycle's length is worked out: [Sync Between Samples](../../blend-spaces/index.md#sync-between-samples).

**Play Rate** speeds up that shared cycle, not the samples one by one: notifies, curves and travel speed up together and the feet stay in step.

| **Play Rate** | The cycle |
| --- | --- |
| 1 | The mix's own pace |
| 2 / 0.5 | Twice / half as fast |
| 0 | Stands still |
| Negative | Runs backwards, still looping |
| Anything, while it follows a sync group | Ignored |

Use it when the clips walk on the spot and the legs must keep up with how fast the entity really travels: wire the **Vanilla Player**'s `Rate` into it, as the built-in player does.

| In a state machine | |
| --- | --- |
| **Exit Time** | Measured on the shared cycle. A blend space always loops, so it never counts as finished: an exit time fires each time the cycle passes the point |
| **Playback Ratio** | The shared cycle's fraction, 0 to 1 |

### Choosing the Blend Space with a Variable

Pin **Blend Space** and wire a Blend Space variable's getter into it, as for a [clip pin](#choosing-the-clip-with-a-variable): a sneaking locomotion swapped for the walking one by a variable, without a second node.

| When | Then |
| --- | --- |
| The variable names another blend space | The new space starts its cycle from the beginning, with fresh smoothing |
| It is empty, or names a space that cannot be found | The rest pose |
| Only a getter can drive the pin | Anything else is an error |

### Example: Walking by Speed

In `my_anim`, with `Speed` written by the **Vanilla Player** (or by the Event Graph):

1. Drag `locomotion` onto the Main Anim Graph.
2. Drag `Speed` from the Blueprint tab next to it and wire **Value** into **X**.
3. Wire **Pose** into **Output Pose**.
4. In **Preview Values**, type `Speed` 2, 4, 6, then 0: the preview walks (`walk_forward`), trots (`trot_forward`), sprints (`sprint_forward`) and stands (`idle`).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The video from the Animation Blueprint overview, where <code>my_anim</code> is made: <code>locomotion</code> dropped on the graph, <code>Speed</code> wired into <b>X</b>, and from about 0:55 <b>Preview Values</b> → <code>Speed</code> 2, 4, 6 and 0.</figcaption>
</figure>

For direction as well, a two-axis space such as `locomotion_8way` takes `Direction` in **X** and `Speed` in **Y**, see [8-Way Locomotion](../../blend-spaces/index.md#_8-way-locomotion).

## Aim Offset

The **Aim Offset** node plays a blend space of additive aim poses and adds the result on top of its **Base** pose. Building the samples, the node's pins and settings, and the bow example are all on [Aim Offsets](../../blend-spaces/aim-offsets.md).

## Sync Groups and Markers

Two clips blended together only look right if they are in step: both left feet down at the same moment. A **Blend Space** keeps its own samples in step. A **sync group** does the same for separate players: two Sequence Players under a **Blend**, a player in each of two states during a crossfade, an upper-body layer and the legs.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/sync-group.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/sync-group.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/sync-group.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/sync-group.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Alpha fixed at 0.5 here. Out of step, the two leg swings cancel into shuffling; in the group <code>Feet</code>, the strides are whole.</figcaption>
</figure>

### Joining a Group

Type the same name into **Sync Group** on every player that should move together. Empty is no group.

| Who | |
| --- | --- |
| Can join | **Sequence Player**, **Blend Space**, **Aim Offset**. Montages never do |
| Where | Anywhere in the blueprint: the Main Anim Graph, inside states, in the blueprint's own layers. A name means one group for the whole blueprint |
| Across blueprints | A layer filled from another blueprint (see [Animation Layers](../layers.md)) joins the group of the same name in the blueprint that calls it: a weapon's upper body keeps step with the character's legs. A name the calling blueprint does not use stays a group of its own |
| Spelling | Exact: `Feet` and `feet` are two groups |
| Pinning | Not possible: groups are fixed when the blueprint is checked, so **Sync Group** has no **Pin** toggle |

### Leader and Followers

Every frame, one member of each group **leads** and the rest **follow**:

1. Of the members set to **Can Be Leader** that carry weight, the one with the most weight leads. The choice is made from the frame before, so a new leader takes over one frame after it starts counting most.
2. The leader plays on its own clock, with its own **Play Rate**, as if it were in no group.
3. The others follow it: always at its pace, and at its position only when they can match it by marker (below).

| **Sync Role** | Means |
| --- | --- |
| **Can Be Leader** | May lead when it carries the most weight. Under a **Blend** from walk to trot, the walk leads below alpha 0.5, the trot above |
| **Always Follower** | Never leads: for a player whose length should never set the pace, such as a short breathing layer or an upper-body clip over the legs |

| Situation | What happens |
| --- | --- |
| Every member is **Always Follower** | There is no leader, and each plays on its own clock, as if ungrouped |
| The group's first frame | No leader has been picked yet: everyone runs free for one frame |
| The leader loses the lead | The new leader keeps its own place, and the group carries on from there |

### How a Follower Follows

| A follower | Follows |
| --- | --- |
| Whose clip carries the leader's [sync markers](../../clips/sync-markers.md) | **By marker**: if the leader is 40 % of the way from `LeftFoot` to `RightFoot`, the follower is put 40 % of the way between its own `LeftFoot` and `RightFoot`, however differently the two clips are timed |
| Otherwise (no markers, or a blend space leads) | **By pace**: each frame it moves the same share of its own length as the leader moved of its own. It is never put at the leader's position: it keeps whatever offset it started with, from its own **Start Position** |

Pace is enough for players that start together and whose cycles have the same shape: they stay at the same fraction of their loops. It is not enough for a player that starts later (its state entered mid-stride stays that much behind for good), or for cycles of another shape (a walk whose left foot lands at 8 % and a run whose left foot lands at 15 %). Markers fix both: they put the marked moments together, whenever the follower joined. Adding markers, and exactly when a follower can use them: [Sync Markers](../../clips/sync-markers.md#how-a-group-uses-them).

| For a follower | By marker | By pace |
| --- | --- | --- |
| Direction | The leader's, backwards included, whatever its own **Play Rate** says | The same |
| Speed | Its own **Play Rate** is ignored | The same |
| Joining, or back after a frame out of step | Placed at the group's position rather than moved there, so nothing in between fires or travels | Carries on from where it is |
| Running ahead of a leader that slowed down | Waits where it is until the leader catches up, rather than stepping back over notifies it already fired | Keeps its offset |

### Notifies in a Group

| Whose notifies fire | |
| --- | --- |
| The leader's | Always |
| A follower's | Only notifies with **Trigger On Follower** on. Two footstep sounds per step become one |
| A follower playing the same clip as the leader | Counts as the leader |
| Every member, when a Blend Space leads | A blend space has no single clip to name as the leader's, so every member counts as leading |

See [Trigger Settings](../../clips/notifies.md#trigger-settings) and [Sync Groups](../../clips/notifies.md#sync-groups) in Notifies.

### A Blend Space in a Group

A **Blend Space** node can be a member like any player, for instance so that an upper-body layer keeps step with the legs.

| The blend space is | It |
| --- | --- |
| The leader | Runs its shared cycle at its own pace, times its **Play Rate**, and the group follows it. It offers no markers, so every other member follows by pace |
| A follower | Moves its shared cycle at the group's pace and ignores its own **Play Rate** |

When a Sequence Player leads, a following blend space's samples fire only the notifies that have **Trigger On Follower** on.

### Example: Walk and Trot in Step

`walk_forward` and `trot_forward` mixed by a **Blend**, with `Speed` into **Alpha**, turned into 0 to 1 by **Map Range** (**In Range Min** 2, **In Range Max** 4, see [Float Value](./index.md#float-value)):

```mermaid
flowchart LR
    W["Play walk_forward"] --> B["Blend"]
    T["Play trot_forward"] --> B
    S["Speed"] --> B
    B --> O(["Output Pose"])
```

| Node | **Sync Group** | **Sync Role** |
| --- | --- | --- |
| `Play walk_forward` | `Feet` | **Can Be Leader** |
| `Play trot_forward` | `Feet` | **Can Be Leader** |

| Alpha | Leader | Follower |
| --- | --- | --- |
| Below 0.5 | The walk, at its own pace | The trot, at the walk's pace |
| Above 0.5 | The trot | The walk |

Out of the box they follow by pace. Started together, they stay at the same fraction of their loops, and `es_player`'s moving clips all start their loop at the same point of the stride (the middle of the left foot's stance), so their strides line up. Their touchdowns do not quite meet, though: a trot's foot is down for a shorter part of each step. To put the touchdowns together, and to keep in step a player that joins mid-stride, mark both feet on editable copies of both clips (the frames are in [Example: Walk and Trot in Step](../../clips/sync-markers.md#example-walk-and-trot-in-step)) and play the copies instead: they then follow by marker.

::: tip Or use a blend space
For clips laid out by one number, a [blend space](../../blend-spaces/index.md) does this with no group at all. Sync groups are for players that are not in one space: across states, across layers, across a **Blend**.
:::

## Next

- [Blending, Additives and Cached Poses](./blending.md): mixing what the players produce.
- [State Machines](./state-machines.md): switching between players with rules.
- [Sync Markers](../../clips/sync-markers.md): marking the footfalls on a clip.
