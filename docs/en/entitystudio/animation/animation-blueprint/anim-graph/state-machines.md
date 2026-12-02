# State Machines

A **state machine** splits animation into **states** (standing, moving, jumping) and says when to go from one to another. Only the current state plays, apart from a short crossfade while it changes. This page covers the machine, its states, every transition setting, rules, exit time, what happens when transitions overlap, and two worked examples.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/state-machine.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/state-machine.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/state-machine.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/state-machine.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

```mermaid
flowchart LR
    En(["Entry"]) --> I["Idle"]
    I --> M["Move"]
    M --> I
```

| Part | Is |
| --- | --- |
| **State** | A small Anim Graph of its own, usually one clip or one blend space, ending in its own **Output Pose** |
| **Transition** | An arrow from one state to another, with a **rule** and settings: when it may fire and how the crossfade looks |
| **Entry** | Where the machine starts: the state it points at is the first one |

## The State Machine Node

Right-click an Anim Graph → **Add State Machine**. The node is named `State Machine`; it has one output, **Pose**: the current state's pose, or the crossfade between states. Double-click it to go inside.

| Inspector row | Is |
| --- | --- |
| **Name** | The machine's name, shown on the node and in the path at the top of the graph |
| **Color**, **Min Width** | How the node looks in the Anim Graph |

The path at the top of the graph shows where you are: the Main Anim Graph, the machine, the state. Click a part of it to go back up.

A state's graph is an ordinary Anim Graph, so a state can hold another state machine: a "Ground" state with its own Idle, Walk and Turn inside. A machine on a branch that has no weight is not updated: it stays in the state it was in until the branch comes back.

## States

### Adding, Linking, Deleting

Inside a machine, the graph is boxes and arrows:

| To | Do |
| --- | --- |
| Add a state | Right-click empty space → **Add State**. It is named `State` and plays nothing yet |
| Add a state that plays something | Drag a clip or a blend space from Resources onto the machine: a state named after it, already playing it |
| Set the start | Drag from **Entry**'s frame to a state. Doing it again moves the start |
| Add a transition | Drag from a state's dark outer frame (it lights green under the mouse) to another state |
| Move a state | Drag its lighter inside |
| Open a state | Double-click it: inside is its Anim Graph |
| Select a state or a transition | Click it: its settings appear in the graph's **Inspector** panel |
| Open a transition's rule | Double-click its round marker, or right-click it → **Edit Transition Rule** |
| Rename a state | Right-click it → **Rename State**, or its **Name** row |
| Delete | Right-click a state → **Delete State** (its transitions go with it), or a marker → **Delete Transition** |

A state cannot have a transition to itself, and nothing can point at **Entry**. Two states share one line however many transitions run between them; each transition is a round marker on that line, pointing the way it goes, the two directions on opposite sides.

### State Settings

Select a state:

| Row | Default | Is |
| --- | --- | --- |
| **Name** | `State` | The state's name: shown on the box, in the debugger and on **F3+E** |
| **Color** | | Fills the state's box once set; left unset, the box stays grey. Every state is drawn at one size |
| **Notifies** › **Entered Notify** | blank | A notify name fired when the machine goes into this state |
| **Notifies** › **Left Notify** | blank | Fired when the machine leaves this state for another |
| **Notifies** › **Fully Blended Notify** | blank | Fired when the crossfade into this state has finished |

### State Notifies

Each notify is a name delivered to the Event Graph's **On Animation Notify**, the same as a notify on a clip (see [Notifies](../../clips/notifies.md)). Leave a row blank for none.

| Notify | Fires | Notes |
| --- | --- | --- |
| **Entered Notify** | As the transition into the state is taken, before that transition's **Start Notify** | Also for the state the machine starts in, on its first update |
| **Left Notify** | As the transition out is taken, just before the next state's **Entered Notify** | The state is still fading out |
| **Fully Blended Notify** | When the crossfade into the state has finished, just after the transition's **End Notify**. At once for a transition of 0 seconds | Never for the starting state, which was not faded into |

Play a landing sound on **Entered Notify** of Land; start a dust effect once a slide has fully taken over with **Fully Blended Notify**.

### Entry

**Entry** is a small pill made with the machine; it cannot be added or deleted. Its single arrow says which state the machine starts in, every time it starts: when the blueprint starts, and when the machine's branch is reset.

::: warning A new machine stops the blueprint until Entry points somewhere
Until **Entry** is linked to a state, the bar shows the error `Entry is not connected to a state`, and the blueprint does not play. In the example below that is the case from step 1 until step 4.
:::

## Transitions

A transition says **when** the machine may leave a state (its rule and exit time) and **how** (the crossfade). Click its marker to set it:

<figure>
<img src="/assets/entitystudio/animation/transition-settings.webp" alt="A transition's settings: Blend Duration, Has Exit Time, Blend Mode, Priority, Rules and Notifies">
<figcaption>A transition's settings.</figcaption>
</figure>

### Transition Settings

The panel is titled with the two states, `Idle → Move`.

| Setting | Default | What it does | Use it for / Pitfall |
| --- | --- | --- | --- |
| **Blend Duration** | 0.2 | Seconds the crossfade takes. 0 is a cut | Short (0.1) for reactions, longer (0.3) for settling into idle |
| **Has Exit Time** | Off | Also require the source state's animation to pass **Exit Time** | "Only after the swing", not mid-swing. See [Exit Time](#exit-time) |
| **Exit Time** | 0.9 | How far through the source animation the exit point is, 0 to 1 | Read only with **Has Exit Time** on |
| **Blend Mode** | **Hermite Cubic** | The shape of the crossfade, see [Blend Mode](#blend-mode) | **Custom** adds **Blend Curve** under it |
| **Blend Profile** | (none) | Lets some bones cross faster than others, see [Blend Profile](#blend-profile) | |
| **Priority** | 0 | When several transitions out of a state could fire on the same frame, the **lowest** number is tried first | See [Priority](#priority) |
| **Rules** › **Disabled** | Off | Switches the transition off without deleting it | Drawn greyed out |
| **Rules** › **Min Time Before Re-entry** | -1 (off) | Seconds that must pass after the target state was last entered before this transition may be taken | Stops two states trading places every frame |
| **Notifies** › **Start Notify** | blank | A notify name fired when the transition is taken | |
| **Notifies** › **End Notify** | blank | Fired when its crossfade has finished | Not if another transition cuts in first |
| **Notifies** › **Interrupt Notify** | blank | Fired when another transition is taken while this crossfade is still running | |

A new transition has no rule and **Has Exit Time** off, so it never fires; the bar under the graph says so (`transition has no rule and no exit time: it will never fire`) until you give it one or the other.

### Blend Mode

The shape of the crossfade: how the target state's share grows from 0 to 1 over **Blend Duration**. The dropdown draws each shape as a small curve. The same list is **Blend Type** on Blend Poses by Bool and by Int, and **Blend Option** for a switch-driven alpha.

| Blend Mode | Shape |
| --- | --- |
| **Linear** | A straight line: an even crossfade |
| **Cubic** | Eases in and out; the same curve as Hermite Cubic |
| **Hermite Cubic** | The default. Eases in and out: starts gently, fastest in the middle, settles gently |
| **Sinusoidal** | Half a sine wave: eases in and out, very close to Hermite Cubic |
| **Quadratic In Out** | Eases in and out (power 2) |
| **Cubic In Out** | Eases in and out (power 3): slower ends, quicker middle than power 2 |
| **Quartic In Out** | Power 4: stronger still |
| **Quintic In Out** | Power 5, the strongest: holds near the start, swaps over quickly in the middle, holds near the end |
| **Circular In** | Starts slowly and speeds up, sharply at the very end |
| **Circular Out** | Jumps in at once and slows to a stop |
| **Circular In Out** | Circular in for the first half, circular out for the second |
| **Exponential In** | Almost nothing at first, then rushes in at the end |
| **Exponential Out** | Rushes in at once, then creeps to the end |
| **Exponential In Out** | Holds, rushes through the middle, holds |
| **Custom** | Follows the **Blend Curve** you draw |

::: tip
**Exponential Out** suits a reaction (the hit shows at once); **Exponential In** suits a pose that should only give way at the end. Most transitions are fine on the default.
:::

#### Custom Curve

With **Custom**, a **Blend Curve** row appears under **Blend Mode**. Left to right is the crossfade's progress, bottom to top how much of the target state shows; the curve is read from its first key to its last and held between 0 and 1. It is edited like any curve field (**Shift**+click adds a key, **Load** starts from a preset, **Save** keeps it for other transitions): see [Editing a Curve Field](../../clips/curves.md#editing-a-curve-field).

The curve starts as a straight line, so **Custom** changes nothing until you draw something. The bar under the graph warns when it was never drawn, or when all its keys are at one time (the blend would hold at one value instead of blending). Switching away from **Custom** and back keeps the curve.

### Blend Profile

A **blend profile** is a table on the skeleton giving some bones their own speed: the legs arrive before the arms. The list shows the profiles of the blueprint's preview rig that are made for transitions; you can also drag one from the **Skeleton** tab onto the row. **(none)** crossfades the whole skeleton at once.

The same profiles serve every blend that can take one: a transition here, a [blend list](./blending.md#blend-profiles) (Blend Poses by Bool / Int) and a montage's [Blend In and Blend Out](../../montages/blending.md#blend-profiles). What a bone's number means is the same in all three:

| Profile mode | A bone's number means |
| --- | --- |
| **Time Factor** | Its share of the blend's time: 0.5 arrives in half the time, with the same shape. 0 arrives at once. 1 or more is the blend's own timing: a profile can make a bone arrive earlier, never later |
| **Weight Factor** | A multiplier on its share of the blend at each moment: at 2 the bone is twice as far across, so it has fully arrived once the blend is half way |
| **Blend Mask** | Not a timing table: a weight per bone for [Layered Blend Per Bone](./blending.md#blend-masks). Not offered for blends |

Bones the profile does not list cross with the whole duration, as with no profile. Blend profiles are made in the skeleton's editor, see [Skeletons](../../../assets-and-import/model-assets.md#skeletons).

::: warning
- A profile on a transition with **Blend Duration** 0 changes nothing: a cut has no crossfade (the bar warns).
- A **Blend Mask** profile is for Layered Blend Per Bone, not transitions: a transition ignores it and the bar says so.
:::

### Priority

When the current state has several transitions out, they are tried in order of **Priority**, lowest number first; transitions of equal priority, in the order they were made. The first one that can fire fires, and the rest are not asked this frame.

Give the transition that must win the lower number: Land → Jump Start (`Falling`, priority 0) before Land → Locomotion (exit time, priority 1), so a landing can always jump again.

### Rules Group

| Setting | Details |
| --- | --- |
| **Disabled** | The transition is left out of the machine entirely: however true its rule, nothing happens. It is drawn greyed out (the shared line greys only when every transition on it is off). For trying a machine without one path, or parking an unfinished transition: deleting it would take its rule graph with it |
| **Min Time Before Re-entry** | Seconds since the **target** state was last entered, measured on the machine's own clock. Negative (the default) is off. It is about where the machine has recently been, not about this transition: what it stops is two states whose rules are both true trading places every frame. A state never entered is never blocked, so it cannot stop a machine from starting. Checked before the rule |

### Notifies Group

Names delivered to **On Animation Notify** in the Event Graph, like a clip's notifies. Blank fires nothing.

| Notify | Fires | Never fires when |
| --- | --- | --- |
| **Start Notify** | The moment the transition is taken; a cut fires it too | |
| **End Notify** | When the crossfade has finished, which is later than the state change. A cut (duration 0) fires Start and End together | Another transition was taken before this crossfade finished: its **Interrupt Notify** fires instead |
| **Interrupt Notify** | When another transition is taken while this crossfade is still the newest one running | This crossfade finished first |

A machine with almost no weight in the pose (a branch nobody can see) drops its notifies.

## Rules

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/transition-rule.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/transition-rule.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

A rule is a small graph inside the transition, ending in **Result**. Double-click the marker to open it. Whatever is wired into **Result**'s **Can Enter** decides: true, the transition may fire.

| Node | Gives | Group in **Add Node** |
| --- | --- | --- |
| **Result** | **Can Enter**: the answer. Made with the rule, cannot be deleted | |
| **State Time** | **Seconds** the source state has been active; 0 on the frame it was entered | **Rule** |
| **Playback Ratio** | **Ratio**: how far through its animation the source state is, 0 to 1 | **Rule** |
| **Get Float / Bool / Vector / Reference Variable** | The blueprint's variables. Drag one from the Blueprint tab | **Variables** |
| **Greater**, **Less**, **Greater Equal**, **Less Equal**, **Equal**, **Not Equal** | A comparison of two numbers | **Compare** |
| **AND**, **OR**, **NOT**, **Select** | Combining them | **Logic** |
| **Add**, **Clamp**, **Absolute**… | Arithmetic | **Math**, **Vector**, **Functions** |

See the [node reference](./node-reference.md) for each.

| Rule | Graph |
| --- | --- |
| Start moving | `Speed` → **Greater** **A**, `0.1` typed in **B** → **Can Enter** |
| Stop | `Speed` → **Less** **A**, `0.1` in **B** |
| Not on the first frame | **State Time** → **Greater** (B `0.2`), and that **AND** the condition |
| Most of the attack has played | **Playback Ratio** → **Greater Equal** (B `0.8`) |
| Landed | `Falling` → **NOT** → **Can Enter** |

The rule is asked every frame its source state is the machine's current state, including while the crossfade into that state is still running.

::: warning
- Leave **Can Enter** unwired and the transition has **no rule**: only its exit time can fire it. A value typed on the unwired pin is not read. <!-- check: whether an unwired Can Enter shows an editable box at all; AnimGraphCompiler.compileRule treats any unwired Result as "no rule" -->
- Comparing decimals with **Equal** almost never holds; use **Less** / **Greater** against a threshold.
:::

## Exit Time

**Has Exit Time** makes a transition wait for the source state's animation to reach a point: **Exit Time** × its length (0.9 = 90 % through).

| Rule | Has Exit Time | Fires |
| --- | --- | --- |
| Wired | Off | On any frame the rule is true |
| Wired | On | Once the animation has reached the exit point, on a frame the rule is true. For a looping animation, only the frame it passes the point, see below |
| Not wired | On | On the frame the animation passes the exit point: "play to the end, then move on" |
| Not wired | Off | Never (the bar warns) |

### Which Animation

A state can hold several players: two Sequence Players under a Blend, a Blend Space, another state machine. Exit time and **Playback Ratio** read the **most relevant player**: of every Sequence Player and Blend Space in the state's graph (inside nested machines too), the one that carried the most weight on the last update. For a Blend Space, its shared cycle counts.

A state with no player at all never passes its exit point.

### Passing the Exit Point

"Passes" means the playhead crossed the point during this frame's update:

| The animation | Counts as at the exit point |
| --- | --- |
| Loops | On the frame each loop passes it, at the same point of each loop |
| Plays once (**Loop** set to **Once**, or the clip does not loop) | From the frame it passes it on: every frame after, its last frame included. A rule false on the crossing frame can still fire the transition later |

The point is measured in time played. A Sequence Player running backwards (**Play Rate** below 0) starts at the clip's end, so an **Exit Time** of 0.9 is reached near the clip's start. A Blend Space's cycle always wraps round, so it counts as looping.

::: warning
With **Has Exit Time** on and a looping animation, the rule must be true on the very frame a loop passes the exit point; if it is false then, the next chance is the next loop. To fire on any frame past a point of the loop, turn **Has Exit Time** off and test the time in the rule instead: **Playback Ratio** ≥ 0.9 **AND** the condition.
:::

The same goes for a state the machine comes back to while it is still fading out (see below): it is not restarted, and its playhead may already be past the exit point. If its animation plays once, standing past the point counts, so the state does not hold its last frame for ever.

### Order of Checks

Each frame, after the current state's graph has played its frame, every transition out of it is tried, lowest **Priority** first:

1. A transition into the state the machine is already in: skipped.
2. **Min Time Before Re-entry** not yet elapsed: skipped.
3. **Has Exit Time** on and the animation not at the exit point (a looping one: not passed this frame): skipped.
4. No rule: fires if **Has Exit Time** is on, otherwise skipped.
5. The rule is true: fires.

The first transition that fires is taken; disabled transitions are not in the machine at all.

## When a Transition Fires

Taking a transition, in this order:

| Step | What happens |
| --- | --- |
| 1 | If a crossfade is still running, its **Interrupt Notify** fires |
| 2 | The state left fires **Left Notify**; the state entered fires **Entered Notify** |
| 3 | The state entered is restarted: its players go back to their **Start Position**. Unless it still had weight from a crossfade (you are turning back to it): then it keeps playing where it is |
| 4 | The transition's **Start Notify** fires |
| 5 | The crossfade begins. The machine is now **in** the new state: its transitions are the ones asked from now on |

When the crossfade finishes: **End Notify**, then the new state's **Fully Blended Notify**. With **Blend Duration** 0 all of it happens in one update.

### Turning Back Mid-Crossfade

A transition can fire while an earlier crossfade is still running. The machine does not wait: the new crossfade starts from whatever the running ones are showing at that moment, and they stack.

| Time | Taken | The pose |
| --- | --- | --- |
| 0.0 s | Idle → Move, **Blend Duration** 0.4 | Idle |
| 0.2 s | Move → Idle, **Blend Duration** 0.4 (`Speed` dropped again) | Half Idle, half Move; now fading back to Idle |
| 0.4 s | | Idle |

What happens at 0.2 s:

- Idle → Move fires its **Interrupt Notify**; its **End Notify** never fires.
- Idle still has half the weight, so it is **not** restarted: it carries on from where it was.
- The crossfade back is shorter by what Idle already has: here 0.2 s instead of 0.4 s. With **Hermite Cubic** the remaining time follows the curve's shape, with other modes the remaining share.
- When the newest crossfade finishes, every older one finishes with it.

Every state a running crossfade holds keeps playing, once a frame, at its share.

## Watching It Run

While the preview runs (or while a live entity is debugged from the [Debugger](../../../editor/debugger.md)), the machine shows what it is doing:

| You see | Means |
| --- | --- |
| A green outline on a state, brighter with more weight | The state is in the pose; two glow during a crossfade |
| `73% · 1.2s` above a state | Its share of the machine's pose, and for the current state how long it has been active |
| `27%` above a state | A state fading out: its share only |
| A line lit green with a dot travelling along it | A crossfade running that way; the dot is how far it has got |
| A greyed marker | A **Disabled** transition |
| A bar filling under a player node, inside a state | Where that player's playhead is |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/state-machine-debug.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/state-machine-debug.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/state-machine-debug.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/state-machine-debug.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The machine built at the top of this page, with <b>Speed</b> changed in <b>Preview Values</b>.</figcaption>
</figure>

See [Debugging and Performance](../debugging-and-performance.md) for the debugger and **F3+E**.

## Example: Idle and Move

Two states and two transitions, on `my_anim` with its Float variable `Speed`.

1. In the Main Anim Graph, right-click → **Add State Machine**; wire its **Pose** into **Output Pose**. Double-click it.
2. Drag `idle` from Resources → **Animation Clip** onto the machine: a state named after the clip, playing it. Rename it `Idle`.
3. Drag the `locomotion` blend space in, and rename that state `Move`. Double-click it, drag `Speed` from the Blueprint tab into its graph and wire it into the Blend Space's **X**. Go back up with the path at the top.
4. Drag from **Entry** to `Idle`.
5. Drag from Idle's frame to Move, and from Move's frame to Idle.
6. Double-click the Idle → Move marker: `Speed` → **Greater** (B `0.1`) → **Can Enter**. Double-click Move → Idle: `Speed` → **Less** (B `0.1`).
7. In **Preview Values**, raise **Speed**: the machine crosses to Move; lower it, back to Idle.

| Transition | Rule | Settings |
| --- | --- | --- |
| Idle → Move | `Speed > 0.1` | **Blend Duration** 0.2 |
| Move → Idle | `Speed < 0.1` | **Blend Duration** 0.3: settling looks better slower |

::: tip
If `Speed` hovers around 0.1 the machine flickers between the two. Give the rules a gap (`> 0.2` to start, `< 0.1` to stop), or set **Min Time Before Re-entry** to 0.2 on both.
:::

## Example: A Jump

`jump_start`, `jump_air` and `jump_land` from `es_player.glb` make a jump: three states after the ground state. The ground state `Locomotion` plays the `locomotion` blend space (idle at speed 0), so one state covers standing and moving.

<figure>
<img src="/assets/entitystudio/animation/state-machine-jump.webp" alt="The jump machine: Entry into Locomotion, Locomotion to Jump Start, Jump Start to In Air, In Air to Land, Land back to Locomotion and Land to Jump Start; on the right, the Land to Locomotion transition selected: Blend Duration 0.25, Has Exit Time on, Exit Time 0.9, Priority 1">
<figcaption>The finished machine, with <b>Land → Locomotion</b> selected (its marker is ringed). Its settings, from the graph's Inspector panel, on the right.</figcaption>
</figure>

```mermaid
flowchart LR
    En(["Entry"]) --> G["Locomotion"]
    G --> S["Jump Start"]
    S --> A["In Air"]
    A --> L["Land"]
    L --> G
    L --> S
```

| State | Plays | Settings |
| --- | --- | --- |
| Locomotion | `locomotion`, **X** = `Speed` | |
| Jump Start | `jump_start` | Sequence Player **Loop**: **Once** |
| In Air | `jump_air` | Loops |
| Land | `jump_land` | Sequence Player **Loop**: **Once**; state **Entered Notify**: `land`, for a landing sound |

| Transition | Rule | Has Exit Time | Other settings |
| --- | --- | --- | --- |
| Locomotion → Jump Start | `Falling` | Off | **Blend Duration** 0.1 |
| Jump Start → In Air | none | On, **Exit Time** 0.9 | The take-off plays, then the air loop takes over |
| In Air → Land | `Falling` → **NOT** | Off | **Blend Duration** 0.1 |
| Land → Jump Start | `Falling` | Off | **Priority** 0: jumping again always wins |
| Land → Locomotion | none | On, **Exit Time** 0.9 | **Priority** 1, **Blend Duration** 0.25 |

`Falling` is a Bool variable the Event Graph sets each update from **Is Falling** on the entity's movement, see [Event Graph](../event-graph.md).

Why it is built this way:

- Jump Start and Land play **Once**, so their exit point is passed once, at 90 %, and their transitions leave without a rule. A looping take-off would pass it every loop and never look finished.
- Land → Jump Start has the lower **Priority**, so a jump pressed during the landing is taken before the landing's exit time sends the machine back to Locomotion.
- A jump taken while Land is still fading in starts its crossfade from whatever is showing at that moment: no pop.

::: tip Short hops
If the entity lands before `jump_start` has played to 90 %, it stays in Jump Start until then. Add Jump Start → Land with `Falling` → **NOT** to cover very short hops.
:::

## Next

- [Anim Graph node reference](./node-reference.md): every node a state's graph can hold.
- [Blend Spaces](../../blend-spaces/index.md): what a Move state usually plays.
- [Notifies](../../clips/notifies.md): receiving the state and transition notifies.
