# The Anim Graph

The **Main Anim Graph** turns the blueprint's variables into one pose, every frame. This page is how that graph works: how a pose travels through it, what its pins and wires are, the two player nodes in full, sync groups, settings you can turn into pins, the shared **Alpha** settings, and the smaller tools (cached poses, slots, snapshots). Every node is listed with its pins in the [node reference](./nodes.md).

## How a Pose Flows

A pose is where every bone is. Player nodes make poses from clips, other nodes mix or adjust them, and the graph ends at **Output Pose**.

```mermaid
flowchart LR
    BS["Blend Space"] --> SL["Slot"]
    SL --> LA["Look At"]
    LA --> OP(["Output Pose"])
    SP["Speed"] --> BS
```

The graph is **pulled**, not run from left to right. Each frame has two passes:

| Pass | Direction | What happens |
| --- | --- | --- |
| Update | From **Output Pose** back to the players | Each node hands its inputs a **weight**: how much they count in the final pose. Players move their playheads, fire their clips' notifies and add their root motion and curves at that weight. Value pins (numbers, switches) are worked out here |
| Evaluate | From the players to **Output Pose** | Each node builds its pose from its inputs' poses |

Weight decides what does any work at all:

| A branch at | Is |
| --- | --- |
| Full or part weight | Updated and evaluated: it moves and it shows |
| (Almost) zero weight | Skipped: not updated, so its playheads **freeze** where they are, and not evaluated. A player feeding a Blend whose **Alpha** is 0 costs nothing |

| Rule | Why |
| --- | --- |
| Exactly one **Output Pose** per graph. It is made with the graph and cannot be deleted | It is the graph's answer |
| A state's own graph, a layer's graph, each has its own **Output Pose** | Each is a graph of its own, see [State Machines](./state-machines.md) and [Animation Layers](./layers.md) |
| A pose input left unwired uses the skeleton's rest pose, and the graph warns | A missing branch shows as a character in its bind pose, not as an error you cannot see |
| Nodes not connected to **Output Pose** do nothing, and the graph warns (`unreachable node`) | Only what is pulled runs |

::: tip
One pose output can feed several inputs, but each input then works the branch out again, with its own playheads. To use one branch in several places, use a [cached pose](#cached-poses).
:::

## Pins and Wires

Pins on the left of a node are inputs, pins on the right are outputs. Two kinds of thing flow along wires: **poses** and **values**.

| Pin type | Colour | Carries | Connects to |
| --- | --- | --- | --- |
| **Pose** | White | A whole pose | Pose pins only |
| Float | Teal | A number | Float and Int pins |
| Int | Blue | A whole number: **Index** on Blend Poses by Int | Float and Int pins |
| Bool | Lilac | True or false: **Active**, **Enabled**, **Can Enter** | Bool pins |
| Vector | Yellow | Three numbers: a location, a direction, angles | Vector pins. Never a number: use **Make Vector** / **Break Vector** |
| Asset (Clip, Blend Space, Control Rig, Physics Asset) | | Which asset to use | A pinned setting of that kind, from a [Get Reference Variable](#reading-variables) |

| Value pin | Does |
| --- | --- |
| Unwired | Holds a value you type into the pin itself: `1` in **Play Rate**, `0.1` in a blend time. There is no separate constant node |
| Wired | Takes the value from the wire every update |

While the preview runs, pose wires show what flows through them: a wire carrying weight thickens and carries moving highlights, a dead branch stays thin. Player nodes get a bar along their bottom edge showing their playhead. See [Debugging and Performance](../debugging-and-performance.md).

## Building the Graph

| To | Do |
| --- | --- |
| Add a node | Right-click empty graph → **Add Node**, type to search, double-click a row. The node lands where you clicked |
| Add a state machine | Right-click → **Add State Machine**, see [State Machines](./state-machines.md) |
| Play a clip | Drag it from Resources onto the graph: a **Sequence Player** playing it |
| Play a blend space | Drag it onto the graph: a **Blend Space** node |
| Run a Control Rig | Drag it onto the graph: a **Control Rig** node |
| Read a variable | Drag it from the Blueprint tab onto the graph, or double-click it there: a getter |
| Connect | Drag from a pin's dot to another pin's dot. Let go on empty graph instead, and **Add Node** opens |
| Change a node's settings | Select it: its settings are in the graph's **Inspector** panel, at the graph's top right |

**Add Node** groups the nodes the way the [node reference](./nodes.md) does:

| Group | Holds |
| --- | --- |
| **Pose** | Players, blends, slots, cached poses, additives, layers |
| **Pose › Skeletal Controls** | Nodes that move bones directly: IK, Look At, Modify Bone, physics |
| **Pose › Control Rig** | The **Control Rig** node |
| **Variables** | **Get Float / Vector / Bool / Reference Variable** |
| **Math**, **Vector**, **Compare**, **Logic** | Value nodes for the pins |
| **Functions** | **Call Function** |

Every setting of an Anim Graph node lives in the **Inspector**, not on the node. The node's title says the one that matters most, so a graph of a dozen players still reads:

| Node | Title |
| --- | --- |
| Sequence Player | `Play walk_forward` |
| Blend Space | `Blend Space: locomotion` |
| Slot | `Slot: DefaultSlot` |
| Save / Use Cached Pose | `Save Cached Pose: Locomotion` |
| Get Float Variable | `Get Speed` |

Every node's Inspector also starts with **Color** (a tint for the node, with **Reset Color**) and **Min Width**. They change how the node looks, nothing else.

There is no compile button: every change is checked at once, and problems show in the bar under the graph. See [When the Graph Complains](#when-the-graph-complains).

## Sequence Player

Plays one clip: the leaf of nearly every graph.

<figure>
<img src="/assets/entitystudio/animation/anim-graph-sequence-player.webp" alt="A Sequence Player playing walk_forward selected, its settings in the graph Inspector panel">
<figcaption>A Sequence Player selected: its settings are in the graph's <b>Inspector</b> panel, each with a pin toggle on the right.</figcaption>
</figure>

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **Play Rate** | Float | 1 | A multiplier on time: 1 is the clip's own speed, 0.5 half, 2 double. Negative plays it backwards |
| **Pose** (out) | Pose | | The clip's pose at the playhead |

| Setting | Default | What it does |
| --- | --- | --- |
| **Clip** | none | Which clip. Pick it, or drag a clip onto the row. Can be [a pin](#settings-as-pins) |
| **Loop** | **Use Clip's Setting** | **Use Clip's Setting**: loop if the clip's own **Loop** is on. **Loop**: always start again at the end. **Once**: stop on the last frame and stay there. Can be a pin |
| **Start Position** | 0 | Seconds into the clip where the playhead starts, each time the player starts or restarts. Can be a pin |
| **syncGroup** | blank | The [sync group](#sync-groups-and-markers) it plays in. Blank: none |
| **syncRole** | **Can Be Leader** | Its role in that group: **Can Be Leader** or **Always Follower** |

What a Sequence Player does each frame:

| It | Notes |
| --- | --- |
| Keeps its own playhead | Two Sequence Players on the same clip are two separate playheads |
| Advances by the frame time × **Play Rate** | Only while it has weight. A frozen branch keeps its place |
| Fires the clip's notifies as the playhead passes them | Only while it carries weight, see [Notifies](../notifies.md) |
| Adds its share of root motion and curves | By its weight: a walk at 30 % of the pose gives 30 % of its curve values |
| Restarts at **Start Position** | When its state is entered fresh, when a blend resets it, or when a pinned **Clip** changes |

::: tip Desynchronise a crowd
Two copies of the same `idle` in a crowd breathe in unison. Give each a different **Start Position**, or pin it and feed a variable.
:::

::: warning
- **Loop** set to **Once** is what a state that leaves on **Exit Time** wants: the clip ends and stays on its last frame. A looping clip passes its exit point again every loop. See [Exit Time](./state-machines.md#exit-time).
- A Sequence Player with no clip is an error (`Sequence Player has no clip assigned`). A clip that cannot be found when the entity loads plays the rest pose, and the game log says which.
- An additive clip played by a Sequence Player gives a difference, not a pose: it belongs under an **Apply Additive**. See [Additive Animation](../blending.md#additive-animation).
:::

## Blend Space

Samples a [blend space](../blend-spaces.md): one pose mixed out of several clips, placed by one or two numbers. This is how locomotion is built.

| Pin | Type | Default | Is |
| --- | --- | --- | --- |
| **X** | Float | 0 | The blend space's horizontal axis: `Speed` for `locomotion` |
| **Y** | Float | 0 | Its vertical axis. A one-axis blend space ignores it |
| **Play Rate** | Float | 1 | A multiplier on how fast the mixed cycle plays |
| **Pose** (out) | Pose | | The mixed pose |

| Setting | Default | What it does |
| --- | --- | --- |
| **Blend Space** | none | Which blend space. Pick it, or drag one onto the row. Can be [a pin](#settings-as-pins) |
| **syncGroup**, **syncRole** | blank, **Can Be Leader** | As on the Sequence Player |

What it does with **X** and **Y**:

1. Smooths each value as the blend space's **Smoothing Time** says, so a speed that jumps from 0 to 6 does not pop the blend.
2. Holds the point inside the axes' range, or wraps it round an axis with **Wrap Input**.
3. Mixes the samples nearest that point.

All the samples play at the same fraction of their own cycle, and that fraction moves at the mixed rate: a 1.2-second walk and a 0.7-second sprint stay foot to foot through the whole blend. Two Sequence Players under a plain **Blend** cannot do that.

**Play Rate** speeds up that shared cycle, so notifies, root motion and curves speed up with it and the feet stay in step. Use it when the clips walk on the spot and the legs need to keep up with how fast the entity really travels.

::: warning
A Blend Space node with no blend space is an error (`Blend Space has no asset assigned`). Both **X** and **Y** are always on the node, even for a one-axis blend space.
:::

## Sync Groups and Markers

Two clips blended together only look right if they are in step: both left feet down at the same moment. A **Blend Space** keeps its own samples in step. A **sync group** does the same for separate players: two Sequence Players under a **Blend**, a player in each of two states during a crossfade.

Players with the same **syncGroup** name share one position. Every frame:

1. Of the players in the group set to **Can Be Leader**, the one carrying the most weight is the **leader**. It plays on its own clock, as an ungrouped player would.
2. The others **follow**: they are moved to where the leader says they should be, never by their own **Play Rate**.

| A follower | Follows |
| --- | --- |
| Whose clip has the leader's sync markers | **By marker**: if the leader is 40 % of the way from `LeftFoot` to `RightFoot`, the follower is put 40 % of the way between its own `LeftFoot` and `RightFoot` |
| Whose clip lacks one of those markers, or under a leader with no single clip (a Blend Space) | **By fraction**: at the same fraction of its own cycle as the leader |

| Role | Means |
| --- | --- |
| **Can Be Leader** | May lead when it carries the most weight |
| **Always Follower** | Never leads. For a player whose length should never set the pace: a short additive, a breathing layer |

What changes for a follower:

| | |
| --- | --- |
| Direction | Goes the way the leader goes, backwards included |
| Notifies | Only the leader's fire, unless a notify has **Trigger On Follower** on. Two footstep sounds per step become one |
| Joining or coming back | A player that joins the group, or was out of step for a frame, is placed at the group's position rather than stepped there: nothing between fires or travels |

### Sync Markers

A **sync marker** is a named point on a clip's timeline, such as `LeftFoot` where the left foot lands. Add them in the clip editor's **Sync Markers** row: right-click the row → **Add sync marker at…**, then give it a **Name**. Markers are matched by name only, so use the same names in every clip of a set. See [Clips](../clips.md).

Fraction sync is enough when two cycles have the same shape. When they do not (a walk whose left foot lands at 8 % and a run whose left foot lands at 15 %), markers are what put the footfalls together.

### Example

`walk_forward` and `trot_forward` mixed by a **Blend**, with `Speed` wired into **Alpha** and remapped by [Map Range](#float-value) from 2–4 to 0–1:

| Node | **syncGroup** | **syncRole** |
| --- | --- | --- |
| `Play walk_forward` | `Feet` | **Can Be Leader** |
| `Play trot_forward` | `Feet` | **Can Be Leader** |

Below Alpha 0.5 the walk leads and the trot follows it; above, the other way round. Add `LeftFoot` and `RightFoot` markers to editable copies of both clips and they follow by marker.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/sync-group.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/sync-group.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/sync-group.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/sync-group.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Alpha fixed at 0.5 here. Out of step, the two leg swings cancel into shuffling; in the group <code>Feet</code>, the strides are whole.</figcaption>
</figure>

::: info
A sync group is a name the whole blueprint shares: players in different states, or in a state machine and outside it, are in one group if they say the same name. It cannot be [pinned](#settings-as-pins): groups are fixed when the graph is built.
:::

## Settings as Pins

Some settings can become input pins, so the graph decides them while it runs. Such a setting has a small toggle at the right of its row in the Inspector, **Pin**:

| Toggle | The setting |
| --- | --- |
| Off | Is set in the Inspector, fixed |
| On | Becomes an input pin on the node, of the setting's own type. The row hides its editor. The pin starts with the value the row had, so pinning to try it loses nothing |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/anim-graph-pin-setting.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/anim-graph-pin-setting.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/anim-graph-pin-setting.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/anim-graph-pin-setting.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The <b>Pin</b> toggles of a Sequence Player's <b>Clip</b> and <b>Start Position</b>, switched on and off again. A pinned Clip is fed by a Clip variable's getter, like any input.</figcaption>
</figure>

| Node | Settings that can be pins | As |
| --- | --- | --- |
| **Sequence Player** | **Clip** | A Clip pin: wire a Clip variable's getter. Changing the variable while the graph runs changes what plays, from **Start Position** |
| | **Loop** | A Bool pin: on loops, off plays once. **Use Clip's Setting** has no pin form; the pin starts on if the row said **Loop** |
| | **Start Position** | A Float pin, read when the player starts or restarts |
| **Blend Space**, **Aim Offset** | **Blend Space** | A Blend Space pin |
| **Blend Poses by Bool** | **True Blend Time**, **False Blend Time** | Float pins, **pinned from the start** |
| **Blend Poses by Int** | **Blend Time 0** … **N** | Float pins, pinned from the start |
| **Blend** | **Always Update Children** | A Bool pin |
| Skeletal controls | Settings marked so in their own lists, such as Look At's clamp and interpolation, Spline IK's roll and twist | See [Skeletal Controls](../skeletal-controls.md) |
| **Orientation Warping** | **Current Clip**, **Target Time** | Pinned from the start |
| **Rigid Body** | **External Force** (pinned from the start), **Override Physics Asset** and others | |
| **Control Rig** | **Control Rig** | A Control Rig pin |

On a Sequence Player, Blend Space or Aim Offset, pinned settings come first on the node, in the Inspector's order. On a Blend, a blend list or a skeletal control, they come after the node's own pins.

::: tip
An unpinned setting is cheaper to read and easier to see. Pin a setting only when something in the graph has to change it: a weapon's clip from a variable, a blend time that depends on speed.
:::

## Alpha

**Blend** and every skeletal control have an **alpha**: how much of their effect to use, from 0 to 1. On a skeletal control, 0 passes the pose through untouched and 1 applies the control fully. On a Blend, 0 is all **A** and 1 is all **B**. The settings are the same on both: under **Settings** on a Blend, under **Alpha** on a skeletal control.

**Alpha Input Type** chooses what drives it. It also changes the node's pin:

| **Alpha Input Type** | Pin on the node | Reads | Use it for |
| --- | --- | --- | --- |
| **Float Value** (default) | **Alpha**, Float. Unwired: 0 on a Blend, 1 on a skeletal control | The number on the pin, through **Alpha Scale Bias Clamp**, then **Alpha Scale Bias** | A strength the graph works out |
| **Bool Value** | **Enabled**, Bool, on when unwired | A switch, faded in and out over **Blend Settings** | "Is the hand on the rail": on or off, without a snap |
| **Anim Curve Value** | none | A named curve of the clips playing, through **Alpha Scale Bias Clamp** | A strength the animation itself carries, with no wiring |

Only the chosen type's rows are shown under it. Whatever the type, the alpha the node finally uses is held between 0 and 1.

### Float Value

The **Alpha** pin's value goes through two groups of rows, in this order:

```mermaid
flowchart LR
    P["Alpha pin"] --> C["Alpha Scale Bias Clamp"]
    C --> S["Alpha Scale Bias"]
    S --> N["Node"]
```

**Alpha Scale Bias Clamp**, a remap that does nothing until you switch its stages on:

| Row | Default | What it does |
| --- | --- | --- |
| **Map Range** | Off | First remaps the value from the in range to the out range, without clamping: a value outside the in range lands outside the out range |
| **In Range Min**, **In Range Max** | 0, 1 | The input range. A curve keyed 0 to 100 that should read as 0 to 1: 0 and 100. An empty range (min = max) gives 1 for anything at or past the max and 0 for the rest |
| **Out Range Min**, **Out Range Max** | 0, 1 | What the in range's ends become |
| **Scale** | 1 | Multiplies the value, after the range mapping |
| **Bias** | 0 | Added after the scale |
| **Clamp Result** | Off | Keeps the value between **Clamp Min** and **Clamp Max** |
| **Clamp Min**, **Clamp Max** | 0, 1 | The floor and ceiling, when **Clamp Result** is on |
| **Interp Result** | Off | Eases the value toward its target instead of jumping, at one speed going up and another coming down |
| **Interp Speed Increasing** | 10 | How fast the value climbs, as a share of the remaining gap per second: 10 closes most of the gap in a tenth of a second. 0 arrives at once |
| **Interp Speed Decreasing** | 10 | The same, on the way down |

**Alpha Scale Bias**, the last step:

| Row | Default | What it does |
| --- | --- | --- |
| **Scale** | 1 | Multiplies the value. -1 flips it |
| **Bias** | 0 | Added after the scale. The result is held between 0 and 1 |

::: tip Invert a pin
**Alpha Scale Bias** with **Scale** -1 and **Bias** 1 turns 0 into 1 and 1 into 0: "IK on while NOT swinging" without a NOT node.
:::

::: tip Fade in slowly, drop off at once
**Interp Result** on, **Interp Speed Increasing** 5, **Interp Speed Decreasing** 0: the control eases in over a few frames and switches off on the frame the alpha falls.
:::

### Bool Value

The **Enabled** pin is a switch; **Blend Settings** turn it into a fade:

| Row | Default | What it does |
| --- | --- | --- |
| **Blend In Time** | 0 | Seconds from off to full when **Enabled** turns on. 0 snaps |
| **Blend Out Time** | 0 | Seconds from full to off when **Enabled** turns off. 0 snaps |
| **Blend Option** | **Hermite Cubic** | The shape of the fade: the same list as a transition's [Blend Mode](./state-machines.md#blend-mode) |
| **Custom Curve** | Straight line | The shape a **Custom** fade follows, read only when **Blend Option** is **Custom** |

The very first frame always snaps: a node that starts enabled starts at full strength, instead of every new entity fading its IK in.

### Anim Curve Value

**Alpha Curve Name** names a curve keyed on clips in the clip editor (see [Curves](../curves.md)), such as `FootIK`: 1 while a foot is planted, 0 while it swings. The value read is the mix of that curve over everything playing, weighted like the pose. It then goes through **Alpha Scale Bias Clamp** (the rows above), not through **Alpha Scale Bias**.

| On | The curve is read |
| --- | --- |
| A skeletal control | Off the pose flowing into it, this frame |
| A Blend | As the previous update left it: a frame behind |

::: warning
A curve name nothing produces reads 0: a skeletal control stays off, a Blend shows all of **A**. Check the spelling against the clip's **Curves** row.
:::

## Cached Poses

**Save Cached Pose** works out a branch once per frame and keeps it under a name; **Use Cached Pose** reads it back, as many times as you need.

```mermaid
flowchart LR
    SM["Locomotion state machine"] --> SV["Save Cached Pose: Locomotion"]
    U1["Use Cached Pose: Locomotion"] --> LB["Layered Blend Per Bone"]
    U2["Use Cached Pose: Locomotion"] --> AA["Apply Additive"]
```

| Node | Pins | Setting |
| --- | --- | --- |
| **Save Cached Pose** | **Pose** in, no output | **Cache Name**, default `Cache` |
| **Use Cached Pose** | **Pose** out | **Cache Name**: the name to read |

| Without a cache | With one |
| --- | --- |
| One branch wired into three inputs is worked out three times | Worked out once a frame |
| A Sequence Player in it is three playheads, drifting apart | One playhead |

The cached branch is updated once a frame, at the largest weight any of its readers has.

::: warning
- A Save Cached Pose stands on its own: it has no output. Read it with Use Cached Pose (`Save Cached Pose has no pose output — read it with Use Cached Pose`).
- A name is seen only in the graph it was saved in: the Main Anim Graph, one state's graph or one layer. A Use Cached Pose inside a state cannot read a cache saved in the Main Anim Graph (`unknown cached pose`).
- Two Save Cached Pose nodes with the same name, or a cache that reads itself, are errors.
:::

## Slots

A **Slot** is where a [montage](../montages.md) appears. The pose wired into **Source** passes straight through until a montage plays in this slot; then the montage takes over and blends back out when it ends.

| Pin | Is |
| --- | --- |
| **Source** | The pose to show while no montage plays here |
| **Pose** (out) | Source, or the montage over it |

| Setting | Default | Is |
| --- | --- | --- |
| **Slot Name** | `DefaultSlot` | Which slot. The montage names the same one |

::: warning
A montage that plays into a slot the graph has no Slot node for shows nothing. That is the most common reason a montage "does not play".
:::

Put the Slot after the locomotion and before the skeletal controls, so feet still land on the ground during a swing. More in [Montages and Slots](../montages.md).

## Pose Snapshot

**Pose Snapshot** gives back a pose saved under a name while the game runs: what a body getting up after lying as a ragdoll blends out of.

| Pin | Setting |
| --- | --- |
| **Pose** (out) | **Snapshot Name**: the name it was saved under |

The pose is saved by a script with **Save Pose Snapshot** on the Animation Blueprint component: save it as physics lets go, then blend from this node to the get-up clip. Saving under the same name again replaces it. A name nothing was saved under gives the rest pose.

## Make Dynamic Additive

Turns two ordinary poses into the difference between them, **Source** minus **Base**, while the game runs. For an additive whose base is not known when the clip was made: a hit reaction recorded on the idle, minus the idle, laid over a run.

| Pin | Is |
| --- | --- |
| **Base** | The pose to measure from |
| **Source** | The pose you want |
| **Additive** (out) | The difference, for an **Apply Additive** |

| Setting | Default | Is |
| --- | --- | --- |
| **Mesh Space** | Off | On, the difference is a mesh-space rotation one, for **Apply Mesh Space Additive** |

Both inputs are updated at the node's full weight. See [Additive Animation](../blending.md#additive-animation).

## Reading Variables

Drag a variable from the Blueprint tab onto the graph (or double-click it there) for its getter:

| Getter | For variables that are |
| --- | --- |
| **Get Float Variable** | Numbers: Float and Int |
| **Get Bool Variable** | True or false |
| **Get Vector Variable** | Three numbers |
| **Get Reference Variable** | An asset or an object: a Clip, a Blend Space |

A getter is titled with the variable, `Get Speed`, and has one output, **Value**, whose type follows the variable: an Int variable gives a number pin, a Clip variable a Clip pin. The variable is the **Variable** row in the Inspector; a name the blueprint does not have is an error (`unknown variable`), never a silent zero.

Getters work in the Anim Graph and in transition rules. Variables are written by the Event Graph and Java Updates: see [Variables](./variables.md).

## When the Graph Complains

The bar under the graph lists problems as you edit. The ones you will meet most:

| Message | Means | Do |
| --- | --- | --- |
| `pose input '…' is not connected (bind pose substituted)` | A pose pin is empty | Wire it, or remove the node |
| `unreachable node: …` | The node is not connected to Output Pose | Connect it, or delete it |
| `Sequence Player has no clip assigned` | **Clip** is empty | Pick a clip |
| `Blend Space has no asset assigned` | **Blend Space** is empty | Pick one |
| `unknown variable: '…'` | A getter names a variable the blueprint does not have | Fix the **Variable** row, or add the variable |
| `'…' takes a vector but a number is wired into it — use Make Vector` | A number into a vector pin | Use **Make Vector** |
| `transition has no rule and no exit time: it will never fire` | A transition with nothing to make it fire | See [State Machines](./state-machines.md#exit-time) |
| `unknown cached pose: '…'` | No Save Cached Pose of that name in this graph | See [Cached Poses](#cached-poses) |

Problems that depend on the model (a bone the rig does not have, a clip made for another skeleton) are checked against the blueprint's preview rig and listed in the same bar. Problems found when the blueprint is put on an entity in the game, such as a clip that cannot be found, go to the game log.

## Next

- [Anim Graph node reference](./nodes.md): every node, pin and setting.
- [State Machines](./state-machines.md): states, transitions and rules.
- [Blending, Layers and Additives](../blending.md): the mixing nodes in depth.
