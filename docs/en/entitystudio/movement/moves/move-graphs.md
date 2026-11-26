# Move Graphs

A **move graph** is a layered move you draw yourself, for the moves the [built-ins](./layered-moves.md#the-built-in-moves) do not make: a hop that rises and glides, a charge that speeds up, a knock-up that hangs at the top. The same kind of graph can also decide how fast a walking body turns. This page covers making one, every node it has, every number it can read, how it runs, and what it cannot do.

| | |
| --- | --- |
| Is | A graph of values, worked out once per tick: it reads the tick and answers with a velocity and a turn |
| Has no | Run pins, delays, entries, effects. It cannot look at blocks or entities: it sees the world only through the [readings](#readings) |
| Runs | On the server and on the steering player's game alike, and again on every correction's replay: the same tick must give the same answer |
| Used by | **Queue Layered Move** (pick it as the **Move**), and Walking's **Turn Generator** → **Graph** |

## Two Uses

| | As a layered move | As a turn generator |
| --- | --- | --- |
| Picked in | **Queue Layered Move** → **Move** | **Character Movement** → the Walking mode's group → **Turn Generator** → **Graph** → **Turn Graph** |
| Its parameters | Become pins on the node, by their variable names | Become rows under **Turn Graph**, per prefab |
| What is read | Everything the **Proposed Move** node answers, and its settings | Only **Turn Yaw**, **Turn Pitch** and **Turn Roll**: how fast to turn. The velocity and the settings are ignored |
| State between ticks | Yes, see [Variables](#variables) | None: a state variable reads 0 every tick, and what **Set State** answers is dropped |
| Extra readings | | **Target Yaw**, **Target Pitch**, **Target Roll**: where the body has been asked to face |
| A graph that cannot be found or does not compile | The move is not queued; the log says why | The body does not turn at all, rather than falling back to the **Turn Rate** |

Only the Walking mode has a **Turn Generator**; see [Turning](../character-movement/turning.md).

## Making One

1. Resources → **Scripts** → **Move Graph**. Right-click empty space → **Add a New Resource**, name it `my_hop`.
2. Double-click it. It opens in the graph editor, with the **Proposed Move** node already placed.
3. Declare variables in the **Blackboard** panel; right-click the canvas to add nodes.
4. **Save**.

<figure>
<img src="/assets/entitystudio/movement/move-graph-my-hop.webp" alt="The my_hop move graph: Movement Vector (Reading Forward) and Get speed into Vector × Scale; Movement Value (Reading Elapsed) into Multiply by 12, subtracted from 6, into Make Vector's Y; both into Vector +, into the Velocity of the selected Proposed Move, whose rows read Preferred Mode Falling, Mix Mode Override All, Duration 0.5">
<figcaption><code>my_hop</code> (the <a href="#example-a-hop">example below</a>): forward at <code>speed</code> above, the rise below, both summed into the <b>Proposed Move</b>'s <b>Velocity</b>. The node's own rows hold its settings: <b>Preferred Mode</b> <b>Falling</b>, <b>Mix Mode</b> <b>Override All</b>, <b>Duration</b> 0.5.</figcaption>
</figure>

The **Proposed Move** node cannot be deleted, and a second one cannot be added: a graph answers once. Nothing nests in a move graph (no subgraphs), and dropping another move graph onto the canvas does nothing.

## The Proposed Move Node

What the graph answers with, every tick.

| Input | Default | What it does |
| --- | --- | --- |
| **Velocity** | (unwired: 0, 0, 0) | Blocks per second, world axes (on a body whose up was turned, +Y is the body's up). Under an override, unwired means "stand still", not "no opinion" |
| **Turn Yaw** | 0 | How fast to turn about the up axis, degrees **per second**: a rate, not an angle. Positive turns right |
| **Turn Pitch** | 0 | Degrees per second of pitch, for a body that tips |
| **Turn Roll** | 0 | Degrees per second of roll, for a body that banks |
| **Contributed** | On | Off: this tick the move proposes nothing at all, which is not the same as proposing zero. For a move that stays queued but stands aside for a while |

| Setting | Default | What it does |
| --- | --- | --- |
| **Preferred Mode** | **No mode requested** | Puts the body in this mode when the move starts, before that mode is asked for the move's first tick, and only then: a body that lands during the move walks. Pick one or type an id |
| **Mix Mode** | **Additive Velocity** | How the answer combines with the mode's, see [Mix Modes](./layered-moves.md#mix-modes) |
| **Priority** | 0 | Which of two overriding moves wins: higher, then the one running longer |
| **Duration** | 0 | Seconds. **0 is exactly one tick**; below zero, until cancelled or **Is Finished** |
| **Finish Velocity** | **Maintain** | What the body keeps when the move ends: **Maintain**, **Set** (to **Settle X / Y / Z**) or **Clamp** (its speed to **Settle Clamp**) |
| **Settle X**, **Settle Y**, **Settle Z** | 0 | The velocity **Set** ends at, blocks per second |
| **Settle Clamp** | 0 | The speed **Clamp** caps at, blocks per second |

On a built-in move the same settings are pins of the same names, with **Settle X / Y / Z** as one vector pin, **Settle Velocity**.

### The Turn Under Each Mix Mode

A graph always proposes a turn, even zero:

| **Mix Mode** | The graph's turn |
| --- | --- |
| **Additive Velocity** | Is added to the mode's own turning. Zero changes nothing |
| **Override Velocity**, **Override Except Vertical Velocity**, **Override All** | Replaces the mode's turning. Zero holds the facing for as long as the move runs |

## Readings

**Movement Value** (a number) and **Movement Vector** (three numbers) read one value of the tick, picked in their **Reading** setting; it searches as you type. This is the only way a graph learns anything.

| Reading | Kind | What it is |
| --- | --- | --- |
| **Elapsed** | Number | Seconds the move has run. 0 on its first tick; 0 in a turn graph |
| **Duration** | Number | The move's **Duration** |
| **Remaining This Slice** | Number | The part of this step the move still covers: **Delta Seconds**, or less on its last tick. Not the seconds left: that is **Time Left** |
| **Time Left** | Number | Seconds until the move ends: its **Duration** less **Elapsed**, never below 0. −1 for a move that runs until cancelled |
| **Delta Seconds** | Number | Seconds this step covers. Usually a tick (0.05), but a mode change splits a tick in two: divide by this, not by 0.05 |
| **Horizontal Speed** | Number | The body's speed along the ground, blocks per second |
| **Velocity** | Vector | The body's velocity, blocks per second (the default of **Movement Vector**) |
| **Yaw**, **Pitch**, **Roll** | Number | Which way the body faces, degrees |
| **Forward** | Vector | The body's facing, levelled, one block long. "Go where I point" is this times a speed |
| **Move Intent** | Vector | What the controls asked: a direction and strength (length 0 to 1), or a velocity, see the next row |
| **Move Input Type** | Number | 0: **Move Intent** is a direction and strength. 1: it is a velocity in blocks per second |
| **Control Yaw**, **Control Pitch** | Number | Where the controller looks; the body's own facing when nothing steers it |
| **Orientation Intent** | Vector | Where the body is asked to face; zero when nothing asks |
| **Move Flags** | Number | The pressed buttons as bits: 1 jump, 2 crouch, 4 sprint, 8 descend, 16 prone, 32 look, 64 toggle flight, 128 tapped. Easier read as the **Character** readings below |
| **Gravity** | Number | How hard gravity pulls the body, blocks per second squared |
| **Ground Friction** | Number | How slippery the ground is: 0.6 ordinary, 0.98 ice |
| **In Fluid** | Number | 1 in water or lava, else 0 |
| **Fluid Height** | Number | How deep the fluid is around the body, blocks; 0 when dry |
| **Step Height** | Number | How high the body may step without jumping |
| **Speed Factor** | Number | The body's speed multiplier from its attributes and effects (Speed, Slowness); 1 for none |
| **Max Walk Speed** | Number | **Walk Speed** of the body's movement settings, after modifiers; 0 on a body without them |
| **Acceleration**, **Braking** | Number | The same settings' **Acceleration** and **Braking** |
| **Jump Velocity** | Number | The same settings' **Jump Speed** |
| **Turn Rate** | Number | The same settings' **Turn Rate** |
| **Target Yaw**, **Target Pitch**, **Target Roll** | Number | Turn graphs only: where the body has been asked to face. 0 in a layered move |

After these come the values the body's movement keeps, named by the part that keeps them: **Character · Grounded**, **Character · Crouching**, **Character · Sprinting**, **Character · Prone**, **Character · Flying**, **Character · Air Ticks** and more, then what the controls asked this tick, named by the input they came in: **Character Input · Forward**, **Character Input · Strafe**, **Character Input · Yaw** and more. A true/false value reads as 1 or 0. A body without legs (no **Character Movement**) reads 0 for them. A mod that adds such values adds readings too.

## Variables

Declare variables in the editor's **Blackboard** panel. Four types can be declared: a number, a whole number, true/false, and a vector; nothing else can be wired in a move graph. <!-- check: the type names the Blackboard's type picker shows for float, int, bool and vector --> A variable is one of two things, decided by whether something writes it:

| | A parameter | A state variable |
| --- | --- | --- |
| Is | A variable no **Set State** or **Initial State** node names | One that a **Set State** or **Initial State** node names |
| Set by | **Queue Layered Move**: one pin per parameter, named as the variable, starting at its default. In a turn graph, a row under **Turn Graph** | The graph itself |
| Changes | Never, while the move runs | Every tick, to what **Set State** answers |
| Read with | **Get Float Variable**, **Get Bool Variable**, **Get Vector Variable** | The same: they read this tick's value |
| Sent, saved, replayed | With the move | With the move: a correction restores it |

A whole-number parameter shows as a number pin that takes decimals: the graph works in decimals underneath.

| Node | Setting | Input | What it does |
| --- | --- | --- | --- |
| **Set State** | **Variable** | **Value** | The variable's value as of the **next** tick. Written every tick: unwired, it is set to 0, not left alone |
| **Set State (Vector)** | **Variable** | **Value** | The same, for a vector variable |
| **Initial State** | **Variable** | **Value** | The variable's value on the move's first tick. Read on that tick, so it can see the body ("start at the speed it already had"). Without one, the variable starts at its declared default |
| **Initial State (Vector)** | **Variable** | **Value** | The same, for a vector variable |

The only memory a graph has is **Set State**: "keep this for the next tick" is an answer, not a write, so a replay gives the same answer.

### Is Finished

**Is Finished** has one input, **Finished**. The move ends on the tick it is true, whatever its **Duration**. It is asked before the move runs that tick, so the tick it answers true is one the move does not take part in. Leave it out, or unwired, and **Duration** decides. Use it for a move whose end is not a clock: a knock-up that stops when the body lands (**Character · Grounded** is 1), a charge that ends when it slows.

## The Other Nodes

| Group | Nodes |
| --- | --- |
| Numbers | **Add**, **Subtract**, **Multiply**, **Divide**, **Clamp**, **Absolute**, **Square Root**, **Sin (deg)**, **Cos (deg)**, **Atan2 (deg)**, **Wrap Degrees** |
| Comparing and logic | **Greater**, **Less**, **Greater Equal**, **Less Equal**, **Equal**, **Not Equal**, **AND**, **OR**, **NOT**, **Select** (one of two values by a condition) |
| Vectors | **Make Vector**, **Break Vector**, **Vector +**, **Vector -**, **Vector × Scale**, **Dot Product**, **Vector Length**, **Normalize** |
| Functions | **Call Function**: type the function's name in its **Function** row in the Inspector, and its pins (`arg0`, `arg1`…) appear: `es.lerp` (a, b, t), `es.distance` (two points), `es.yaw_between` (two directions, signed degrees), `es.cross`, `es.flatten` (a vector with its height removed) |

## How It Runs

```mermaid
flowchart LR
    F["Is Finished?"] --> I["First tick: Initial State"]
    I --> P["Proposed Move"]
    P --> S["Set State for next tick"]
    P --> M["Mixed like any move"]
```

Once queued, the move is an ordinary layered move: it mixes, ends, is cancelled by tag, is sent to every player and saved, exactly as a built-in. A side that does not have the graph (a server missing the asset) treats the move as finished at once.

## Example: a Hop

`my_hop` throws the body forward and up, peaking 1.5 blocks high after 0.5 s, then lets it fall.

1. Make the move graph `my_hop` and declare a number variable `speed`, default 6.
2. **Movement Vector**, **Reading** **Forward** → **Vector × Scale**, scaled by **Get Float Variable** `speed`.
3. **Movement Value**, **Reading** **Elapsed** → **Multiply** by 12 → **Subtract** it from 6 → **Make Vector** with X 0, that as Y, Z 0.
4. **Vector +** of the two → **Proposed Move** → **Velocity**.
5. On **Proposed Move**: **Preferred Mode** **Falling** (`es:falling`), **Mix Mode** **Override All**, **Duration** 0.5. **Save**.

| Over the 0.5 s | |
| --- | --- |
| Forward | 6 blocks a second: 3 blocks |
| Up | 6 blocks a second at the start, slowing to 0: 1.5 blocks |
| Facing | Held: under **Override All** the graph's turn (0) replaces the mode's |
| After | **Maintain**: the body falls on from the peak, still moving forward, until it lands |

**Preferred Mode** matters: in walking, a body is put back on its floor after every step, and the hop would never leave the ground.

To try it, queue it on the server: an action of your own → **Call Server RPC** `hop` → in the **Server RPC** entry `hop`, **Queue Layered Move** with **Move** `my_hop`. The node grows a `speed` pin, at 6.

<figure>
<img src="/assets/entitystudio/movement/move-graph-queue-pins.webp" alt="A Queue Layered Move node with Move set to my_hop: its pins are Body, speed with 6 in it, and Gameplay Tags; there is no Mix Mode or Duration pin">
<figcaption><b>Move</b> set to <code>my_hop</code>: one pin of its own, <code>speed</code>, at its default 6. No <b>Mix Mode</b> or <b>Duration</b> pin: the graph's <b>Proposed Move</b> carries those.</figcaption>
</figure>

<!-- check: verify in game: my_hop queued on a body in walking rises 1.5 blocks and carries 3 blocks forward -->

Queued from a key, the player sees the hop start a round trip late (see [Not for a Player's Own Dash](./layered-moves.md#not-for-a-player-s-own-dash)); on a mob, queued by its own server-side script, it runs at once.

### A Turn Graph

A turn graph answers how fast to turn toward **Target Yaw**. One that snaps to the asked direction no faster than 360 degrees per second:

1. **Movement Value** **Target Yaw** − **Movement Value** **Yaw** → **Wrap Degrees**: the turn still to make.
2. **Divide** by **Movement Value** **Delta Seconds** → **Clamp** between −360 and 360 → **Proposed Move** → **Turn Yaw**.
3. **Character Movement** → the Walking group → **Turn Generator** → **Graph** → **Turn Graph**: pick it.

Declare a number variable `rate` and use it in place of 360, and it becomes a row under **Turn Graph**, tuned per prefab. <!-- check: verify in game: the turn graph above turns the body toward its movement at the clamped rate, and the sign of Target Yaw minus Yaw turns it the right way -->

## Compile Errors

A graph that does not compile is still saved and can be opened and fixed. The editor checks it on every edit, as the game will: the diagnostics bar under the canvas lists the errors, and the node at fault is drawn with a red edge and a `!` badge on its corner that shows the message when the pointer is over it (yellow for a warning). In the game, the log names them too: `[es] the movement graph '…' did not compile: …`; a script queueing it says so once.

| Error | Means |
| --- | --- |
| `this graph has no Proposed Move node, so it answers nothing` | The node is missing (an old or hand-built file) |
| `more than one Proposed Move node` | Two were placed in another way: keep one |
| `this Set State writes '…', which this graph does not declare` | **Variable** names nothing declared. The message lists the state variables |
| `'…' is written by more than one Set State node, and only one of them could take effect` | Two **Set State** (or two **Initial State**) nodes for one variable |
| `nothing about a moving body is called '…'` | A reading that does not exist (renamed or from a mod not loaded). The message lists them all |
| `this graph asks for the movement mode '…', which is not one of the modes it declares` | **Preferred Mode** typed wrong |
| `'…' takes a number but a vector is wired into it — use Break Vector, or Length` | A vector into a number input |
| `'…' takes a vector but a number is wired into it — use Make Vector` | A number into a vector input |
| `unknown function: '…'` | **Call Function** names a function that does not exist. The message lists the ones that do |
| `unknown variable: '…'` | A getter for a variable that was deleted |
| `expression cycle` | A value feeds itself. Memory goes through **Set State** |

## Limits

| Not there | Instead |
| --- | --- |
| Run pins, delays, events | Everything is worked out every tick; carry state with **Set State** |
| Reading blocks, entities, the time of day, chance | Not possible: the graph sees only the readings. Pass what the script knows in as a parameter when queueing |
| Curves | Shape motion with maths on **Elapsed** |
| Text, objects, montages as values | Only numbers, true/false and vectors |
| Pin names and tooltips | Parameter pins show the variable's own name and have no tooltip: name variables the way you want the pin to read |
| Turn generators outside Walking | Only the Walking mode has one |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The move does nothing visible | **Duration** 0 (one tick), or **Contributed** off |
| The body freezes in place | An override with **Velocity** unwired: that proposes a stop |
| The body stops turning while the move runs | An override: the graph's turn (0 unless wired) replaces the mode's |
| An upward move never leaves the ground | Walking keeps the body on its floor: set **Preferred Mode** to **Falling** |
| A value seems to run 20 times too fast or slow | A per-second value multiplied by the wrong thing: rates are per second, steps are rate × **Delta Seconds** |
| A **Set State** variable resets to 0 | Its **Value** is unwired somewhere in its chain: unwired writes 0 |
| A pin on **Queue Layered Move** disappeared, or the log says the graph `no longer declares` it | The variable was renamed, deleted, or became state. Pick the move again on the node |
| A turn graph turns the body not at all | It cannot be found or does not compile (its editor's diagnostics bar says why), or it answers only a velocity |
