# Movement Modes

A **movement mode** is one way a body moves, with its own physics: walking on a floor, falling under gravity, swimming. Character Movement has six, and **rules** (the **Transitions** in the Inspector) that move a body between them. This page covers each mode, the ten rules and the order they are asked in, and how a script changes the mode.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/modes-tour.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/modes-tour.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/modes-tour.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/modes-tour.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>All six modes in one walk, with <b>F3 + E</b> on: the card at the right reads the mode as it changes. Off a ledge, up a ladder, into a pool and out at its bank, creative flight up to a tower, and off the tower on an elytra.</figcaption>
</figure>

## The Six Modes

| Mode | Id | The body is | In Minecraft | Reads | Tags it gives |
| --- | --- | --- | --- | --- | --- |
| **Walking** | `es:walking` | On the ground | Walking, sprinting, sneaking | **Character Movement Settings**, **Stance Settings** | `mover.is_on_ground` |
| **Falling** | `es:falling` | In the air, under gravity | A jump, a fall, levitation | **Character Movement Settings**, **Falling Settings**, **Stance Settings** | `mover.is_in_air`, `mover.is_falling`, `mover.skip_vertical_anim_root_motion` |
| **Swimming** | `es:swimming` | In water or lava | Swimming | **Character Movement Settings**, **Swimming Settings** | `mover.is_swimming` |
| **Climbing** | `es:climbing` | Inside a ladder, a vine or scaffolding | Climbing | **Character Movement Settings**, **Climbing Settings** | `mover.is_climbing` |
| **Flying** | `es:flying` | Flying under its own power, no gravity | Creative flight | **Character Movement Settings**, **Flight Settings** | `mover.is_in_air`, `mover.is_flying` |
| **Gliding** | `es:gliding` | On an open elytra | Elytra flight | **Character Movement Settings** (only **Turn Rate**), and five rows of its own | `mover.is_in_air`, `mover.is_gliding`, `mover.skip_vertical_anim_root_motion` |

The numbers each reads are on [Settings](./settings.md); **Planar Constraint** holds whatever mode runs. What the tags mean, and which nodes read them, is on [Tags and Events](../moves/tags-and-events.md).

<figure>
<img src="/assets/entitystudio/movement/mode-groups.webp" alt="The Gliding group in the Inspector, and the Transitions group open on Walking > Leave Ground">
<figcaption>The <b>Gliding</b> group with its five numbers and its <b>Gameplay Tags</b>; below it, <b>Transitions</b> with <b>Walking &gt; Leave Ground</b> unfolded.</figcaption>
</figure>

Each mode is a group in the Inspector, titled by its name. Every group has **Gameplay Tags**: the tags the mode gives the body while it runs.

### Walking

| | |
| --- | --- |
| Speed | **Walk Speed**, times the stance (**Sprint Multiplier**, **Sneak Multiplier**, **Prone Speed Multiplier**), times the block the feet are in or stand on (soul sand and honey: 0.4; a mod's block, its own factor; Soul Speed takes soul sand's back toward 1), times the body's own speed attribute (the Speed and Slowness effects) |
| Getting there | **Acceleration** toward that speed, **Braking** with nothing asked. Both are scaled by the ground's grip: on ice about a quarter, so the body slides |
| On the floor | A small downward press keeps it there. After every move, a floor within **Floor Sweep Distance** below is where it is put back: a drop that shallow is stepped down, not fallen |
| Up a step | As high as the body's step height: 0.6 for a player, see [Body Shape](./body-shape.md) |
| Root motion | A montage's travel moves it along the floor; its height is not taken. A montage that must rise is played in **Flying**, see [Root Motion](../../animation/montages/root-motion.md) |
| Leaves | Walking off an edge: **Air Mode**, keeping the velocity of a platform it walked off. A jump: **Air Mode**. Its rules, [below](#which-mode-asks-which) |
| Its own row | **Turn Generator**, the only mode with one: how fast the body turns, see [Turning](./turning.md) |

### Falling

| | |
| --- | --- |
| Gravity | The body's own: 32 blocks a second each second for a player and most mobs. Never faster than **Terminal Velocity** |
| Take-off | On the tick a body leaves the ground going up, gravity does not pull yet, as in Minecraft. That is why a jump of 8.4 clears a one-block step |
| Steering | **Air Control**, a share of **Acceleration** and **Braking**, toward **Walk Speed** times the stance, as Walking's (with the block underfoot and the speed attribute): a sprint jump keeps the sprint's pace |
| Slow Falling | Caps the pull on the way down, as Minecraft's does |
| Levitation | Lifts the body toward Minecraft's levitation speed in place of gravity |
| Lands | Into **Ground Mode** on the next tick. While a move or modifier carries `mover.disable_landing`, it rests on the floor in the air mode instead |

### Swimming

| | |
| --- | --- |
| Enters | When water or lava overlaps the body to **Swim Depth** or more, measured up from the bottom of its box (**Enter Fluid**) |
| Across | Toward **Swim Speed**. In lava, **Lava Factor** times everything about swimming. Faster under Dolphin's Grace and the water-efficiency attribute (Depth Strider), and about twice as fast sprinting under water, as in Minecraft |
| Up and down | **Jump** rises and **Descend** sinks, at **Swim Up/Down Speed**. With neither held it sinks at **Sink Speed** |
| Upright or flat | Upright, wading or treading water, in its standing box. It lies flat, in the swimming box and pose, only while it sprints with its head under water, as a player does. See [Swimming Flat](./stances-and-jumps.md#swimming-flat) |
| Drag | **Water Drag** pulls the velocity toward what was asked, harder the faster the body goes: entering fast is not entering slowly |
| The bank | Pushed against something with room 0.6 higher and out of the water, it is lifted at **Out of Water Speed**: out onto a bank level with the water |
| A shallow pool | Standing on the bottom it is still swimming; **Is Grounded** is true |
| Leaves | Once it is less deep in the fluid than **Stop Swimming Depth** (**Leave Fluid**): **Air Mode**. The default, −0.5, keeps it swimming with its feet up to half a block out of the fluid, falling meanwhile as in the air, so a body bobbing at the surface does not flip in and out. Standing on something out of the fluid, it leaves at once |

### Climbing

| | |
| --- | --- |
| Enters | When its feet are inside a ladder, a vine, scaffolding or any block Minecraft counts as climbable, an open trapdoor over a ladder included (**Enter Climbable**). Standing beside one is not climbing. Not while levitating |
| Sideways | Toward **Climb Speed**, at **Acceleration** and **Braking** |
| Up | Pushed into the climbable (walking at the ladder) or holding **Jump**: its vertical speed is set to **Climb Lift** after each move, so a tick of gravity comes off before it moves again. At the defaults the climb is about 2.4 blocks a second, not 4 |
| Down | Gravity, never faster than **Climb Slide Speed**: a ladder is safe from any height |
| Crouch | Holds the body still on a ladder or a vine. On scaffolding it lets the body down |
| Fall damage | None: holding on clears the fall |
| Leaves | Once its feet are out of the block (**Leave Climbable**): **Air Mode** |

### Flying

| | |
| --- | --- |
| Enters | When flight is allowed (creative mode, or anything else that lets a player fly) and the body has switched it on with **Toggle Flight** (**Enter Flight**). On every other mode this rule is asked before any rule but the mode's own check, so flight wins over water, a ladder and an elytra |
| Level | Toward **Flight Speed**, or that times **Flight Sprint Multiplier** while sprinting, closing in at **Flight Drag** |
| Up and down | **Jump** and **Descend** at **Flight Climb Speed**, closing in at **Flight Vertical Drag**. No gravity |
| Stance | Never crouched or prone: **Crouch** and **Prone** are ignored while flying, so the Shift that descends does not also crouch |
| Leaves | Touching down: **Ground Mode**. **Toggle Flight** again, or flight no longer allowed: **Ground Mode** on a floor, else **Air Mode** (**Leave Flight**) |
| Put there by the game | A body put in Flying by **Queue Next Mode**, **Starting Mode** or a move's preferred mode stays there without permission, resting on a floor too, until something asks for another mode |
| Fall damage | None while flying |

A body with no **Toggle Flight** wired in its script cannot fly: Minecraft's own double tap is off for a body ES moves. See [Jumps and Stances](./stances-and-jumps.md).

### Gliding

| | |
| --- | --- |
| Enters | When the body's elytra is open (**Enter Glide**). The movement opens it, by Minecraft's rules: **Jump** pressed in the air with an elytra that can fly on, not flying, not climbing, not in water, not levitating, not riding. With **Air Jumps** left the press is an air jump, and the press after the last one opens the elytra. It stays open until the body touches down, flies, levitates or loses the elytra. Minecraft still spends its durability |
| Steering | The look alone, as Minecraft's elytra: the movement keys do nothing. A montage's **Turn Window** still decides the turn while it is open, as on the ground |
| The flight | Minecraft's elytra, term for term: gravity scaled by how level the body is (a quarter of it in level flight, all of it in a dive), sinking turned into speed, speed spent on climbing, the velocity swung toward the look |
| Pitch | The body really tilts with the look, turned at **Turn Rate**: the only shipped mode that tilts it. It is levelled again on the way out |
| Fireworks | Boost it, as a push from the world: not with **Pushed By The World** off |
| Fall damage | None while sinking slower than 10 blocks a second; diving into the ground hurts |
| Leaves | Once the elytra is closed (**Leave Glide**): **Ground Mode** on a floor, else **Air Mode**. Into water it swims; surfacing with the elytra still open, it glides again |

Its own rows:

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Glide Drag** | 0.2 | 0–20 | Horizontal drag, per second. 0.2 is Minecraft's 0.99 kept each tick |
| **Glide Vertical Drag** | 0.4 | 0–20 | Vertical drag, per second. 0.4 is Minecraft's 0.98 |
| **Dive Conversion** | 0.1 | 0–1 | The share of the sink rate turned into speed along the look each tick, while descending. What makes a dive pick up speed; 0 makes a glide a slowed fall |
| **Climb Conversion** | 0.04 | 0–1 | The share of the speed spent on height each tick while looking up, 3.2 times as much going up as is taken from the run: pulling up out of a dive |
| **Glide Steering** | 0.1 | 0–1 | The share of the gap between the velocity and the look closed each tick, without changing the speed: why an elytra turns like an aircraft |

These numbers are on the mode, not in a settings bundle, so no modifier changes them.

## The Rules

A rule says "the body should be in that mode now". The running mode's rules are asked before it moves, in order; the first that names a different mode the body has wins, and the body switches and moves in the new mode the same tick. A rule that names the running mode is no match, and the next is asked.

Where a rule is placed is its priority: on every mode it is on, **Enter Flight** comes first, or right after the mode's own check, so a creative player who flies into water keeps flying.

### The Ten Rules

| Rule | Goes to | When |
| --- | --- | --- |
| **Leave Ground** | **Air Mode** | The body is not standing on anything. Asked by Walking before it moves |
| **Enter Flight** | Flying | Flight is allowed and switched on with **Toggle Flight** |
| **Enter Fluid** | **Swimming Mode** | Water or lava overlaps the body to **Swim Depth** or more |
| **Enter Glide** | Gliding | The elytra is open |
| **Levitation** | **Air Mode** | The body has the Levitation effect, standing on a floor or not |
| **Enter Climbable** | Climbing | Its feet are inside a climbable block, and it is not levitating |
| **Leave Fluid** | **Air Mode** | The body is less deep in the fluid than **Stop Swimming Depth**, or stands on something out of it |
| **Leave Climbable** | **Air Mode** | Its feet are not in a climbable block |
| **Leave Glide** | **Ground Mode** or **Air Mode** | The elytra is closed. The ground mode when it stands on something |
| **Leave Flight** | **Ground Mode** or **Air Mode** | Flight is no longer allowed, or switched off. Not for a body the game put in Flying |

**Ground Mode**, **Air Mode** and **Swimming Mode** are rows of **Character Movement Settings** (Walking, Falling and Swimming by default), so a mover whose walk is a mode of a mod's own can reuse every rule. See [Settings](./settings.md#character-movement-settings).

### Which Mode Asks Which

| Mode | Its rules, in the order asked |
| --- | --- |
| **Walking** | **Leave Ground**, **Enter Flight**, **Enter Fluid**, **Enter Glide**, **Levitation**, **Enter Climbable** |
| **Falling** | **Enter Flight**, **Enter Fluid**, **Enter Glide**, **Enter Climbable** |
| **Swimming** | **Leave Fluid**, **Enter Flight** |
| **Climbing** | **Leave Climbable**, **Enter Flight**, **Enter Fluid**, **Enter Glide**, **Levitation** |
| **Flying** | **Leave Flight** |
| **Gliding** | **Leave Glide**, **Enter Flight**, **Enter Fluid** |

Read as Minecraft's own order: creative flight beats everything; water beats an elytra; an elytra beats a ladder; levitation lifts a body off the floor or a ladder, but not out of water, flight or a glide. The first rule of Walking, Swimming, Climbing, Flying and Gliding is the mode's own check that the body may be in it at all, which keeps a suggested mode honest (see [below](#from-a-script)).

In the Inspector the rules are under **Transitions**, folded, one group per rule on each mode: **Walking > Leave Ground**, **Falling > Enter Fluid** and so on. The same rule on two modes is two groups, each with its own switches.

### Allow Mode Reentry and First Sub Step Only

Every rule has two switches, both off by default.

| Row | Off | On |
| --- | --- | --- |
| **Allow Mode Reentry** | A rule naming the running mode does not match, and the next rule is asked | It fires: the mode is left and entered again, which is how a mode is told to start over |
| **First Sub Step Only** | The rule is asked every time the mode is asked within the tick | Asked only on the tick's first pass. A mode reached part way through the tick, by another rule or a mode handing over, does not ask it |

None of the shipped rules names the mode it is on, so **Allow Mode Reentry** changes nothing on them unless you point **Ground Mode**, **Air Mode** or **Swimming Mode** somewhere else. Both are mostly for rules a mod adds in Java.

### Changes the Modes Make Themselves

Not every change is a rule. A mode that finds out for itself hands over:

| Mode | Hands over when | To |
| --- | --- | --- |
| Walking | It walks off an edge | **Air Mode** |
| Walking | It jumps | **Air Mode** |
| Falling | It lands | **Ground Mode** |
| Swimming | After the move, the **Leave Fluid** test holds | **Air Mode** |
| Climbing | It leaves the climbable during the move | **Air Mode** |
| Flying | It touches down, or flight was switched off | **Ground Mode**, or **Air Mode** off the floor |
| Gliding | The elytra closed | **Ground Mode**, or **Air Mode** off the floor |

A body changes mode at most 8 times in one tick.

## From a Script

| Node or pin | Does | Read |
| --- | --- | --- |
| **Queue Next Mode** | Puts the body in a mode on its next tick. A request: the mode's rules still run after, so a body sent to Falling while standing walks again a tick later | [Queue Next Mode](../moves/instant-effects.md#queue-next-mode) |
| **Change Mode Effect** | The same, as an instant effect, for the scheduling nodes | [Change Mode Effect](../moves/instant-effects.md#change-mode-effect) |
| **Suggested Movement Mode** on **Set Movement Input** | A suggestion that rides the tick's request. Not taken when the mode's own rules would send the body straight back (Flying without permission), nor for a mode the body does not have, which the log says once | [Input in Scripts](../input/input-in-scripts.md) |
| **Force Movement Mode** on **Apply Velocity Effect** and the **Launch** move | A mode to switch to first, so a launch from the ground is not eaten by walking's friction | [Apply Velocity Effect](../moves/instant-effects.md#apply-velocity-effect), [Launch](../moves/layered-moves.md#launch) |
| **Air Mode** on **Jump Impulse Effect** | Where the jumping body goes; empty, its own **Air Mode** | [Jump Impulse Effect](../moves/instant-effects.md#jump-impulse-effect) |

Every one of these is a dropdown of the modes, by name, as **Starting Mode** is. Reading the mode is **Get Movement Mode Name** and **Is Movement Mode**; asking for a tag is better, see [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads).

Which side has to call them for a body a player steers is on [Which Side Queues It](../moves/index.md#which-side-queues-it).

## A Mode's Gameplay Tags

::: warning Changing a mode's tags changes what it does
The tags are not labels only. The movement reads them:

| Tag | Read by |
| --- | --- |
| `mover.is_on_ground` | The jump: a body jumps only from a mode carrying it. **Air Jumps** after walking off an edge. **Is On Ground**, AI navigation |
| `mover.is_falling` | **Air Jumps** after walking off an edge, **Is Falling**, AI navigation |
| `mover.is_gliding` | The body's box and pose while gliding (the **Body Shape** row), **Is Gliding** |
| `mover.is_swimming` | **Is Swimming**, AI navigation. Not the box: lying flat in the water is the stance tag `mover.stance.is_swimming`, see [Swimming Flat](./stances-and-jumps.md#swimming-flat) |
| `mover.skip_vertical_anim_root_motion` | A montage's travel leaves the height to gravity |
| `mover.is_in_air`, `mover.is_flying`, `mover.is_climbing` | **Is Airborne**, **Is Flying**, **Is Climbing**, AI navigation |

Take `mover.is_on_ground` off Walking and the body can no longer jump. Add a tag of your own to a mode to let scripts and blueprints ask for it.
:::

## Not in the Editor

The editor does not add or remove modes or rules: a body has the six modes and their rules. A mod adds a mode, a rule or a kind of mover in Java, see [Adding to Movement](../java/movement.md#adding-to-movement). Ground slope limits and ground friction are not settings: the slope is Minecraft's collision, and the friction is the block underfoot.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The body cannot jump | **Gameplay Tags** of Walking lost `mover.is_on_ground`, or see [Jumps and Stances](./stances-and-jumps.md) |
| **Queue Next Mode** to Falling seems to do nothing | The body stood on a floor: Falling landed it the next tick. To keep it in the air, carry `mover.disable_landing` on a modifier or move |
| A body stays flying after landing | It was put in Flying by the game (**Queue Next Mode**, **Starting Mode**): queue another mode to end it |
| A creative player in water flies, not swims | **Enter Flight** comes first. Switching flight off (**Toggle Flight**) lets **Enter Fluid** take it |
| An animation state machine misses Flying or Gliding as "in the air" | It asks for Falling by name. Ask **Is Airborne** |
