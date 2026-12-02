# The Anim Graph

The **Main Anim Graph** turns the blueprint's variables into one pose, every frame. This page is how that graph works: how a pose travels through it, what its pins and wires carry, how you build it, which settings can become pins, the shared **Alpha** settings, reading variables, and what the bar under the graph tells you. The nodes themselves have pages of their own:

| Page | Covers |
| --- | --- |
| [Playing Clips and Blend Spaces](./playing-clips-and-blend-spaces.md) | **Sequence Player**, **Blend Space**, sync groups |
| [Blending, Additives and Cached Poses](./blending.md) | **Blend**, **Blend Poses by Bool / Int**, **Layered Blend Per Bone**, the additive nodes, cached poses, **Pose Snapshot** |
| [State Machines](./state-machines.md) | States, transitions and their rules |
| [Skeletal Controls](./skeletal-controls.md) | Nodes that move bones directly: what they share, **Modify Bone**, **Look At**, **Apply Limits**, **Observe Bone** |
| [IK](./ik.md) | **Two Bone IK**, **Leg IK**, **FABRIK**, **CCDIK**, **Spline IK** |
| [Feet and Warping](./feet-and-warping.md) | **Foot Placement**, **Stride Warping**, **Orientation Warping** |
| [Physics Nodes](./physics-nodes.md) | **Anim Dynamics**, **Rigid Body** |
| [The Control Rig Node](./control-rig-node.md) | Running a Control Rig on the pose |
| [Node Reference](./node-reference.md) | Every node, pin and setting in one list |

## How a Pose Flows

A pose is where every bone is. Player nodes make poses from clips, other nodes mix or adjust them, and the graph ends at **Output Pose**.

```mermaid
flowchart LR
    SP["Get Speed"] --> BS["Blend Space"]
    BS --> SL["Slot"]
    SL --> LA["Look At"]
    LA --> OP(["Output Pose"])
```

The graph is **pulled**, not run from left to right: **Output Pose** asks whatever is wired into it for a pose, that node asks the ones wired into it, and so on back to the players. Only what is reached does any work. Each frame has two passes:

| Pass | Direction | What happens |
| --- | --- | --- |
| Update | From **Output Pose** back to the players | Each node hands its inputs a **weight**: how much they count in the final pose. Value pins (numbers, switches) are worked out here. Players move their playheads, fire their clips' notifies and add their curves and root motion at that weight |
| Evaluate | From the players to **Output Pose** | Each node builds its pose from its inputs' poses |

### Weight Decides What Runs

A branch's weight is its share of the final pose: 1 when it is all there is, 0.7 for the **A** side of a **Blend** at alpha 0.3, 0.5 for each state halfway through a crossfade.

| A branch at | Is |
| --- | --- |
| Full or part weight | Updated and evaluated: it moves and it shows |
| Below 0.0001 | Skipped: not updated, so its playheads **freeze** where they are, and not evaluated. A player feeding a Blend whose **Alpha** is 0 costs nothing |

| Carried at the branch's weight | So |
| --- | --- |
| Notifies | A clip at 30 % of the pose fires its notifies with weight 0.3; a notify's **Trigger Weight Threshold** can refuse low weights. See [Notifies and Blending](../../clips/notifies.md#notifies-and-blending) |
| Curves | 30 % of the pose gives 30 % of its curve values. See [Curves](../../clips/curves.md) |
| Root motion | 30 % of its travel. See [Root Motion](../../clips/root-motion.md) |

A frozen branch picks up where it stopped when it gets weight again. Some events start a branch **again** instead (playheads back to their start, blend spaces' cycles and smoothing forgotten, blend lists' fades forgotten):

| Starts a branch again | See |
| --- | --- |
| The entity's graph being created | |
| Entering its state in a state machine | [State Machines](./state-machines.md) |
| A **Blend** with **Reset Child On Activation**, or a blend list with **Reset Child On Activate**, bringing it back from no weight | [Blending](./blending.md#blend) |
| A pinned **Clip** or **Blend Space** switching to another asset | [Playing Clips and Blend Spaces](./playing-clips-and-blend-spaces.md#choosing-the-clip-with-a-variable) |

### Rules of the Graph

| Rule | Why |
| --- | --- |
| Exactly one **Output Pose** per graph. It is made with the graph and cannot be deleted | It is the graph's answer |
| A state's graph and a layer's graph each have their own **Output Pose** | Each is a graph of its own, see [State Machines](./state-machines.md) and [Animation Layers](../layers.md) |
| A pose input left unwired uses the skeleton's rest pose, and the bar under the graph warns | A missing branch shows as a character in its rest pose, not as an error you cannot see. **Output Pose** itself may stay empty while you build: no warning |
| A pose output feeds **one** input. Wiring it to a second is an error | Each input would need its own copy of the branch, with its own playheads. Share a branch with a [cached pose](./blending.md#cached-poses) |
| A pose wire may not loop back on itself (`pose cycle`) | A pose cannot be made from itself |
| Nodes not connected to **Output Pose** do nothing, and the bar warns (`unreachable: nothing connects this node to Output Pose, so it never runs`) | Only what is pulled runs |

## Pins and Wires

Pins on the left of a node are inputs, pins on the right are outputs. Two kinds of thing flow along wires: **poses** and **values**.

| Pin type | Colour | Carries | Connects to |
| --- | --- | --- | --- |
| **Pose** | White | A whole pose | Pose pins only |
| Float | Teal | A number | Float and Int pins |
| Int | Blue | A whole number: **Index** on Blend Poses by Int | Float and Int pins. A number wired into an Int pin loses its fraction: 1.7 into **Index** picks pose 1 |
| Bool | Lilac | True or false: **Active**, **Enabled**, **Can Enter** | Bool pins |
| Vector | Yellow | Three numbers: a location, a direction, angles | Vector pins. Never a number: use **Make Vector** / **Break Vector** |
| An asset (Clip, Blend Space, Control Rig…) | | Which asset to use | The pinned setting of that kind, from a [Get Reference Variable](#reading-variables) only |

| A pin | |
| --- | --- |
| Input, unwired | Holds a value you type into the pin itself: `1` in **Play Rate**, `0.1` in a blend time |
| Input, wired | Takes the value from the wire every update. An input takes one wire |
| Value output | Can feed as many inputs as you like |
| Pose output | Feeds one input, see the rules above |

While the preview runs, pose wires show what flows through them: a wire carrying weight thickens and carries moving highlights, a dead branch stays thin and still. Player nodes get a bar along their bottom edge showing their playhead. See [Debugging and Performance](../debugging-and-performance.md).

<figure>
<img src="/assets/entitystudio/animation/anim-graph-live-wires.webp" alt="my_anim's Main Anim Graph while the preview walks: Get Speed into Divide by 6 into the Alpha of a Blend of walk_forward (A) and trot_forward (B); the Blend into True of a Blend Poses by Bool whose Active is ticked; idle into False; the Blend Poses by Bool into Output Pose. The wires carrying the pose are thick and glowing, walk_forward's a little thicker than trot_forward's; idle's wire is thin; the two players show green playhead bars and idle none">
<figcaption>With <code>Speed</code> 2 the Blend's <b>Alpha</b> is 2 / 6, a third: <code>walk_forward</code>'s wire is a little thicker than <code>trot_forward</code>'s, both players show a playhead bar, and <code>idle</code> on the branch not taken has a thin wire and no bar.</figcaption>
</figure>

## Building the Graph

Canvas mechanics (selecting, moving, copying, the right-click menu, shortcuts) are on [The Animation Blueprint Editor](../editor.md#working-on-the-canvas). What is particular to the Anim Graph:

| To | Do | You get |
| --- | --- | --- |
| Play a clip | Drag it from Resources onto the graph | A **Sequence Player**, titled `Play walk_forward` |
| Play a blend space | Drag it onto the graph | A **Blend Space** node, titled `Blend Space: locomotion` |
| Run a Control Rig | Drag it onto the graph | A **Control Rig** node |
| Read a variable | Drag it from the Blueprint tab onto the graph, or double-click it there | A getter, titled `Get Speed` |
| Make a state | Drag a clip or a blend space into a state machine | A state named after it, its player already wired |
| Add any node | Right-click → **Add Node**, or drag from a pin and let go on empty graph | The node, at the mouse; from a pin, already wired |
| Change a node's settings | Select it | Its settings in the graph's **Inspector** panel, top right |

**Add Node** groups the nodes the way the [node reference](./node-reference.md) does:

| Group | Holds |
| --- | --- |
| **Pose** | Players, blends, slots, cached poses, additives, layers |
| **Pose › Skeletal Controls** | Nodes that move bones directly: IK, Look At, Modify Bone, warping, physics |
| **Pose › Control Rig** | The **Control Rig** node |
| **Variables** | **Get Float / Vector / Bool / Reference Variable** |
| **Math**, **Vector**, **Compare**, **Logic** | Value nodes for the pins |
| **Functions** | **Call Function** |

A **State Machine** is not in **Add Node**: right-click empty graph → **Add State Machine**, see [State Machines](./state-machines.md#the-state-machine-node).

Highlight a node in **Add Node** and a panel beside the list describes it: what it does, its pins (**Ports**) and its settings (**Options**). Nodes without a description keep the panel closed.

<figure style="max-width: 640px">
<img src="/assets/entitystudio/animation/add-node-description.webp" alt="Add Node with blend space typed and Blend Space highlighted; beside it the description panel: Blend Space, Pose, a summary of what the node does, its Ports X, Y and Play Rate, and its Options Sync Group and Sync Role">
<figcaption><b>Add Node</b> with <code>blend space</code> typed: the panel beside the list describes the highlighted <b>Blend Space</b>, its ports and its options.</figcaption>
</figure>

### The Inspector and the Title

Every setting of an Anim Graph node lives in the graph's **Inspector**, not on the node. So the node's title names the setting that matters most, and a graph of a dozen players still reads:

| Node | Title |
| --- | --- |
| Sequence Player | `Play walk_forward` |
| Blend Space | `Blend Space: locomotion` |
| Aim Offset | `Aim Offset: bow_aim` |
| Slot | `Slot: DefaultSlot` |
| Save / Use Cached Pose | `Save Cached Pose: Locomotion` |
| Pose Snapshot | `Pose Snapshot: GetUp` |
| Get Float Variable | `Get Speed` |

The title follows the setting as you change it. Every node's Inspector also starts with **Color** (a tint for the node, with **Reset Color**) and **Min Width**: they change how the node looks, nothing else.

There is no compile button: every change is checked at once, and problems show in the bar under the graph. See [When the Graph Complains](#when-the-graph-complains).

## Settings as Pins

Some settings can become input pins, so the graph decides them while it runs. Such a setting has a small toggle at the right of its row in the Inspector, **Pin**:

| Toggle | The setting |
| --- | --- |
| Off | Is set in the Inspector, fixed |
| On | Becomes an input pin on the node, of the setting's own type. The row hides its editor and keeps the toggle. The pin starts with the value the row had, so pinning to try it loses nothing |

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
| **Sequence Player** | **Clip** | A Clip pin, fed by a Clip variable's getter. See [Choosing the Clip with a Variable](./playing-clips-and-blend-spaces.md#choosing-the-clip-with-a-variable) |
| | **Loop** | A Bool pin: on loops, off plays once. **Use Clip's Setting** has no pin form |
| | **Start Position** | A Float pin, read when the player starts or starts again |
| **Blend Space**, **Aim Offset** | **Blend Space** | A Blend Space pin, fed by a Blend Space variable's getter |
| **Blend Poses by Bool** | **True Blend Time**, **False Blend Time** | Float pins, **pinned from the start** |
| **Blend Poses by Int** | **Blend Time 0** … **N** | Float pins, pinned from the start |
| **Blend** | **Always Update Children** | A Bool pin |
| Skeletal controls, **Rigid Body**, **Control Rig** | Listed with each node | See [Settings That Can Be Pins](./skeletal-controls.md#settings-that-can-be-pins) |

| Where the pins go | |
| --- | --- |
| Sequence Player, Blend Space, Aim Offset, Blend Poses by Bool / Int | Pinned settings come first on the node, in the Inspector's order |
| Blend, skeletal controls | After the node's own pins |

::: tip
An unpinned setting is cheaper to read and easier to see. Pin a setting only when something in the graph has to change it: a weapon's clip from a variable, a blend time that depends on speed.
:::

::: info Not every row can be a pin
A setting that decides the node's shape (how many poses a blend list has, which bones a layer takes) or is fixed when the blueprint is checked (a sync group's name) has no **Pin** toggle.
:::

## Alpha

A **Blend** and every skeletal control have an **alpha**: how much of their effect to use, from 0 to 1.

| Node | Alpha 0 | Alpha 1 | Settings under |
| --- | --- | --- | --- |
| **Blend** | All of **A** | All of **B** | **Settings** |
| A skeletal control | The pose passes through untouched | The control's full effect | **Alpha** |

**Alpha Input Type** chooses what drives it, and changes the node's pin to match:

| **Alpha Input Type** | Pin on the node | Reads | Rows shown | Use it for |
| --- | --- | --- | --- | --- |
| **Float Value** (default) | **Alpha**, Float. Unwired: 0 on a Blend, 1 on a skeletal control | The number on the pin | **Alpha Scale Bias**, **Alpha Scale Bias Clamp** | A strength the graph works out |
| **Bool Value** | **Enabled**, Bool, on when unwired | A switch | **Blend Settings** | "Is the hand on the rail": on or off, faded instead of snapped |
| **Anim Curve Value** | None | A named curve of the clips playing | **Alpha Curve Name**, **Alpha Scale Bias Clamp** | A strength the animation itself carries, with no wiring |

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/alpha-input-type.webp" alt="A Look At selected: the Alpha category open, its Alpha Input Type list showing Float Value, Bool Value and Anim Curve Value">
<figcaption><b>Alpha Input Type</b>, here in a skeletal control's <b>Alpha</b> category; on a <b>Blend</b> it is under <b>Settings</b>.</figcaption>
</figure>

Only the chosen type's rows are shown. Whatever the type and whatever the rows say, the alpha the node finally uses is held between 0 and 1.

### Float Value

The **Alpha** pin's value goes through two groups of rows, in this order:

```mermaid
flowchart LR
    P["Alpha pin"] --> M["Map Range"]
    M --> S["Scale, Bias"]
    S --> C["Clamp Result"]
    C --> I["Interp Result"]
    I --> B["Alpha Scale Bias"]
    B --> N["Node"]
```

**Alpha Scale Bias Clamp** does nothing until you switch its stages on:

| Row | Default | What it does |
| --- | --- | --- |
| **Map Range** | Off | First remaps the value from the in range to the out range, without clamping: a value outside the in range lands outside the out range |
| **In Range Min**, **In Range Max** | 0, 1 | The input range. A curve keyed 0 to 100 that should read as 0 to 1: 0 and 100. An empty range (min = max) gives 1 for anything at or past the max and 0 for the rest |
| **Out Range Min**, **Out Range Max** | 0, 1 | What the in range's ends become |
| **Scale** | 1 | Multiplies the value, after the range mapping |
| **Bias** | 0 | Added after the scale |
| **Clamp Result** | Off | Keeps the value between **Clamp Min** and **Clamp Max** |
| **Clamp Min**, **Clamp Max** | 0, 1 | The floor and ceiling, when **Clamp Result** is on |
| **Interp Result** | Off | Eases the value toward its target instead of jumping, at one speed going up and another coming down. The first frame takes the value as it is |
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

::: tip Speed into a Blend
`Speed` from 0 to 6 into a Blend's **Alpha**: **Map Range** on, **In Range Min** 2, **In Range Max** 4, **Out Range Min** 0, **Out Range Max** 1. Below 2 it is all A, above 4 all B, in between a mix: the remap itself goes past 0 and 1, but the Blend holds its alpha between them.
:::

### Bool Value

The **Enabled** pin is a switch; **Blend Settings** turn it into a fade:

| Row | Default | What it does |
| --- | --- | --- |
| **Blend In Time** | 0 | Seconds from off to full when **Enabled** turns on. 0 snaps |
| **Blend Out Time** | 0 | Seconds from full to off when **Enabled** turns off. 0 snaps |
| **Blend Option** | **Hermite Cubic** | The shape of the fade: the same list as a transition's [Blend Mode](./state-machines.md#blend-mode) |
| **Custom Curve** | Straight line | The shape a **Custom** fade follows, read only when **Blend Option** is **Custom**. Left to right the fade's progress, bottom to top the strength. Edited like any curve field, see [Editing a Curve Field](../../clips/curves.md#editing-a-curve-field) |

The very first frame always snaps: a node that starts enabled starts at full strength, instead of every new entity fading its IK in.

### Anim Curve Value

**Alpha Curve Name** names a curve keyed on clips (see [Curves](../../clips/curves.md)), such as `FootIK`: 1 while a foot is planted, 0 while it swings. The value read is the mix of that curve over everything playing, weighted like the pose. It then goes through **Alpha Scale Bias Clamp** (the rows above), not through **Alpha Scale Bias**.

| On | The curve is read |
| --- | --- |
| A skeletal control | Off the pose flowing into it, this frame |
| A Blend | As the previous update left it: a frame behind. Its own inputs have not produced this frame's curves yet when it decides |

::: warning
A curve name nothing produces reads 0: a skeletal control stays off, a Blend shows all of **A**. Check the spelling against the clip's **Curves** row.
:::

## Reading Variables

Drag a variable from the Blueprint tab onto the graph (or double-click it there) for its getter:

| Getter | For variables that are |
| --- | --- |
| **Get Float Variable** | Numbers: `float` and `int` |
| **Get Bool Variable** | True or false |
| **Get Vector Variable** | Three numbers |
| **Get Reference Variable** | An asset or an object: a Clip, a Blend Space |

| A getter | |
| --- | --- |
| Title | The variable's name: `Get Speed` |
| Output | One pin, **Value**, whose type follows the variable: an `int` variable gives an Int pin, a Clip variable a Clip pin |
| **Variable** row (Inspector) | Which variable. A name the blueprint does not have is an error (`unknown variable: 'Speed'`), never a silent zero |
| Where | The Anim Graph, state graphs, layers and transition rules. A pose graph only reads: variables are written by the Event Graph, Java Updates and scripts |

The **Get Reference Variable** getter is the only thing that can feed an asset pin (a pinned **Clip** or **Blend Space**): a getter of a variable of another type, or any other node, is an error. Types, defaults and who writes what: [Variables](../variables.md).

## Slots

The **Slot** node, where a montage appears in the graph, has its home in the montage section: [Slots and Groups](../../montages/slots-and-groups.md).

## When the Graph Complains

The bar under the graph lists problems as you edit: errors in red (the blueprint does not play until they are fixed), warnings in yellow (it plays, but something is off). Click the bar to see them all; see [The Diagnostics Bar](../editor.md#the-diagnostics-bar).

### Errors

| Message | Means | Do |
| --- | --- | --- |
| `Sequence Player has no clip assigned` | **Clip** is empty | Pick a clip |
| `Blend Space has no asset assigned` | **Blend Space** is empty | Pick one |
| `Aim Offset has no blend space assigned` | The same on an Aim Offset | See [Aim Offsets](../../blend-spaces/aim-offsets.md) |
| `unknown variable: '…'` | A getter names a variable the blueprint does not have | Fix the **Variable** row, or add the variable |
| `'…' takes a vector but a number is wired into it — use Make Vector` | A number into a vector pin | Use **Make Vector** |
| `… can only be driven by a variable of that asset type …` | Something other than a getter is wired into an asset pin | Wire a **Get Reference Variable**, or unpin the setting |
| `'…' is a …, and … needs an asset variable` | The getter in an asset pin reads a number or another kind of variable | Use a variable of that asset type |
| `pose output feeds more than one input (…)` | One pose output wired to two inputs | Keep one wire; share with a [cached pose](./blending.md#cached-poses) |
| `pose cycle` | A pose wire loops back to where it came from | Break the loop |
| `more than one Output Pose node` / `graph has no Output Pose node` | The graph's answer is missing or doubled | Every graph has exactly one |
| `Entry is not connected to a state` | A state machine whose **Entry** points at no state yet: what a new machine wired to **Output Pose** shows until its first state is linked | Drag from **Entry** to the starting state, see [Entry](./state-machines.md#entry) |
| `unknown cached pose: '…'`, `duplicate cached pose name: '…'`, `Save Cached Pose has no name` | A cached pose name problem | See [Cached Poses](./blending.md#cached-poses) |
| `Layered Blend Per Bone needs at least one layer` | A layered blend with no layers | Add one |
| `… error(s) inside this blueprint's animation layers — open the layer's tab to see them` | Shown on the Main Anim Graph: the errors themselves sit in a layer's own tab | Open that layer's tab |

### Warnings

| Message | Means | Do |
| --- | --- | --- |
| `pose input '…' is not connected (bind pose substituted)` | A pose pin is empty | Wire it, or remove the node |
| `unreachable: nothing connects this node to Output Pose, so it never runs` | The node is not connected to **Output Pose**. The message is attached to the node it is about | Connect it, or delete it |
| `transition has no rule and no exit time: it will never fire` | A transition with nothing to make it fire | See [Exit Time](./state-machines.md#exit-time) |
| `blend type is Custom but its curve was never drawn, so the blend is linear` | A blend list set to **Custom** with no curve | Draw the curve, or pick another **Blend Type** |
| `layer … has no branch filter (layer has no effect)`, `… has no blend mask …` | A **Layered Blend Per Bone** layer that takes no bones | See [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) |
| `another Slot node already plays slot '…'` | Two **Slot** nodes for one slot: where both are in the pose, a montage on it counts twice | Keep one, see [Where to Put the Slot](../../montages/slots-and-groups.md#where-to-put-the-slot) |

### Checked against the Rig

Names of bones and blend profiles travel through the graph as plain text. The editor checks them against the blueprint's preview rig and adds warnings to the same bar; the bone field in the Inspector turns red too:

| Message | Means |
| --- | --- |
| `… names a bone this rig does not have: … — the node does nothing until it names one the rig has` | A skeletal control's bone is misspelled, or from another rig |
| `Layer … names a bone this rig does not have: …` / `… names a blend mask this rig does not have: …` | A **Layered Blend Per Bone** layer |
| `Clip '…' animates NOTHING on this rig: none of its … bones exist here (…)` | The clip was made for another skeleton: the character stands in its rest pose |
| `Clip '…' animates … bones this rig does not have (…); those channels are dropped.` | Part of the clip is lost on this rig |

### In the Game Log

Problems that depend on assets found only when the blueprint is put on an entity go to the game log, as warnings naming the blueprint:

| Message | Means |
| --- | --- |
| `clip not found: …` / `blend space not found: …` | An asset the graph names is not in the library: that player gives the rest pose |
| `blend space '…': clip not found: …` | A sample's clip is missing: the sample keeps its place but adds nothing |
| `clip …: joint not in skeleton: …` | A clip track for a bone the entity's skeleton does not have |
| `clip … feeds an additive input but is not marked additive …` and other additive kind mismatches | See [When the Kinds Do Not Match](../../clips/additive.md#when-the-kinds-do-not-match) |
| `blend profile not on this skeleton: …` | A blend profile named on a node or transition is not on this rig: a transition or blend list fades the whole skeleton at once, a mask layer takes no bones |

## Next

- [Playing Clips and Blend Spaces](./playing-clips-and-blend-spaces.md): the players in full, and sync groups.
- [Blending, Additives and Cached Poses](./blending.md): mixing what they produce.
- [State Machines](./state-machines.md): switching between them by rules.
