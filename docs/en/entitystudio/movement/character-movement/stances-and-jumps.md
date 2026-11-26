# Jumps and Stances

What each movement button does to a body Character Movement moves: jump and double jump, crouch, prone, sprint, creative flight, and up and down in water and on ladders. For each: the button, the settings, how the body's box changes, and what an Animation Blueprint reads.

The buttons are fields of **Set Movement Input**, written from a script's **Input Action** entries, see [Input in Scripts](../input/input-in-scripts.md). `my_character` from [Your First Character](../first-character.md) already writes all but **Prone**.

| Button | `my_character`'s key | Does | Settings | Box | The animation reads |
| --- | --- | --- | --- | --- | --- |
| **Jump** | Space | Jumps from the ground; up in water and in flight; climbs a ladder; opens an elytra in the air | **Jump Speed**, **Handle Jump**, **Air Jumps** | Unchanged | **Is Falling**, **Is Airborne** |
| **Crouch** | Shift | Walks slowly, lower; a player's body stops at edges | **Sneak Multiplier** | Crouch row: 1.5 high | **Is Crouching** |
| **Prone** | None yet: [the example](#example-prone-to-crawl-through-a-gap) binds C | Crawls, lower still; wins over **Crouch** | **Prone Speed Multiplier** | Prone row: 0.6 high | **Has Gameplay Tag** `mover.stance.is_prone` |
| **Sprint** | Ctrl, or W twice | Runs, by Minecraft's sprint rules | **Sprint Multiplier**, **Flight Sprint Multiplier** | Unchanged | **Is Sprinting**, **Get Ground Speed** |
| **Descend** | Shift | Down in water and in flight | **Swim Up/Down Speed**, **Flight Climb Speed** | | |
| **Toggle Flight** | Space twice | Flight on or off, where the game allows it | **Flight Settings** | | **Is Flying** |

The boxes are the **Body Shape**'s rows, see [Body Shape](./body-shape.md). The reads are on [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads); `es_player.glb` has clips for each (`jump_start`, `jump_air`, `jump_land`, `sneak_*`, `crawl_*`, `swim_*`, `climb_*`, `fly_*`, `glide`).

## Jump

**Jump** is held, not pressed: the movement takes the moment it goes down. Held through a landing, it does not jump again; let go and press again (in Minecraft, holding the key jumps again on every landing). With **Handle Jump** on and the body on the ground (its mode carries `mover.is_on_ground`), that moment is a jump:

| | |
| --- | --- |
| Mode | Into **Air Mode** (Falling) |
| Speed up | Set to **Jump Speed** as Minecraft scales a jump (see [How High](#how-high)), replacing what the body had that way, so a jump is the same whenever it is pressed |
| Speed across | Kept: a running jump goes somewhere. The velocity of a platform it leaves is added. A sprinting jump is also pushed 4 blocks a second along the way the body faces, as in Minecraft, and air control steers it toward the sprint's pace, not the walk's. Jumps carry further than Minecraft's, see [How Far](#how-far) |
| First tick | Gravity does not pull yet, as in Minecraft: why 8.4 clears a one-block step |
| Besides | On a player, a jump costs food (more for a sprinting jump) and counts in the Jump statistic. Other mods hear it as any jump |

### How High

Under normal gravity, stepped a tick at a time as the movement does it:

| **Jump Speed** | Rises about | Clears |
| --- | --- | --- |
| 6 | 0.72 blocks | A slab |
| 8.4 (default) | 1.32 blocks | One block |
| 10 | 1.82 blocks | One block and a half |
| 11 | 2.17 blocks | Two blocks |
| 12 | 2.56 blocks | Two blocks and a half |


The height goes roughly with the square of the speed: twice the height takes about 1.4 times the speed.

What else changes it while the game runs:

| Source | Effect on the speed the body leaves the ground at |
| --- | --- |
| A **Scaled Speed Modifier**'s **Jump Scale**, the body's `es:jump_height_scale` attribute | Scale the jump |
| Minecraft's jump strength attribute | Multiplies it by the attribute against its base value |
| The block it jumps from | Honey halves it; a mod's block by its own jump factor |
| Jump Boost | Adds 2 blocks a second per level: Jump Boost I leaves the ground at 10.4, between the 10 and 11 rows above |

The jumps in the air of a double jump keep the speed of the jump that started them. AI navigation plans its climbs with the same jump, Jump Boost included, but not the block it stands on now.

### How Far

In the air the body keeps steering toward the pace it walks or sprints at, so its jumps carry further than a Minecraft player's. With the default settings, on flat ground:

| Jump | Carries the body | In Minecraft |
| --- | --- | --- |
| A walking jump | 2.59 blocks | 2.04 |
| A sprinting jump | 4.00 blocks | 3.63 |
| Sprinting jumps one after another | 4.00 each | Growing to 4.28 |
| Walking off a ledge 3 blocks high | 2.16 blocks out | 1.49 |

### Double Jump

Set **Air Jumps** on Character Movement to 1. Then:

| | |
| --- | --- |
| From the ground | The first press jumps as usual |
| In the air | The next press jumps again at **Jump Speed**, replacing the fall. Pressed at the top of the first jump, the two rise about 2.6 blocks together |
| Walked off an edge | The jump in the air is there to use too |
| Out of jumps | Pressing does nothing until the body stands again, unless it wears an elytra: then the press after the last jump opens it, see [Gliding](./modes.md#gliding) |
| Higher numbers | 2 is a triple jump, up to 8 |

It needs **Handle Jump** on. Both sides make the jumps from the same request, so a player's double jump is predicted with no delay.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/double-jump.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/double-jump.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/double-jump.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/double-jump.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><b>Air Jumps</b> 1: one jump falls short of a platform two blocks high, a second press at the top clears it, and walking off its far edge leaves the jump in the air to use.</figcaption>
</figure>

### When Jump Does Something Else

| The body is | **Jump** |
| --- | --- |
| Swimming | Rises at **Swim Up/Down Speed** while held. No jump: the body is not on the ground, even standing on the bottom |
| Flying | Rises at **Flight Climb Speed** while held |
| Climbing | Climbs while held, as pushing into the ladder does |
| In the air, wearing an elytra, with no air jumps left | Opens the elytra: the body glides, see [Gliding](./modes.md#gliding) |
| In the air with no jumps left | Nothing |

These go on with **Handle Jump** off; only the jump itself stops, and with no air jumps to spend, a press in the air opens an elytra at once. Turn **Handle Jump** off for a body whose jump is a montage or an ability of its own.

## Crouch

| | |
| --- | --- |
| Speed | **Walk Speed** × **Sneak Multiplier**: 1.3 blocks a second |
| Box | The **Body Shape**'s crouch row: 1.5 high, eyes at 1.27. The camera comes down with the eyes |
| Under a ceiling | Let go of **Crouch** with no room to stand up, and the body stays crouched until it has: the crouch box, the crouch speed, **Is Crouching** true, as a player in Minecraft. See [Let Go Under a Ceiling](#let-go-under-a-ceiling) |
| At an edge | A player's body does not walk off an edge while crouching, as in Minecraft. Other bodies do |
| On a ladder or vine | Holds the body still. On scaffolding, it lets the body down |
| In the air | Still a crouch: a pose, not tied to the ground |
| Flying | Never: **Crouch** is ignored while the body flies |
| A sprint | Goes on: crouching does not end a sprint, and the two multiply. A sprint cannot start while crouching |

Minecraft's own flags follow: the body is shown sneaking to every player, and what reads sneaking (a name tag, scaffolding) sees it.

## Prone

**Prone** lies the body down: slower and lower than a crouch, and it wins over **Crouch** when both are held.

| | |
| --- | --- |
| Speed | **Walk Speed** × **Prone Speed Multiplier**: 0.65 blocks a second |
| Box | The **Body Shape**'s prone row: 0.6 high, eyes at 0.4. Through a gap one block high |
| Pose | Minecraft's swimming pose, out of water: the crawl |
| A sprint | Cannot start while prone; one already going goes on |
| Flying | Never: **Prone** is ignored while the body flies |
| The animation | No ready-made node: **Has Gameplay Tag** `mover.stance.is_prone`. With the **Vanilla Player** Java Update, a prone body is its **Crawl** state (`Base` 9), see [Java Updates](../../animation/animation-blueprint/java-updates.md#vanilla-player) |

**Default Controls** binds nothing to it. Add a key of your own:

### Example: Prone to Crawl Through a Gap

1. **The action and the key.** The action `my_prone` (a **Hold** of 0.3 s, so a tap of C does nothing and holding it keeps the body down) is made on [Input Actions](../input/input-actions.md#example-my-prone-and-my-dash), and bound to C in the context `my_keys` on [Your Own Keys](../input/input-contexts.md#your-own-keys).
2. **The script.** In `my_controls`, an **Input Action** entry for `my_prone`: **Triggered** → **Set Movement Input** with **Prone** ticked, which then reads **Set Movement Input (Character Input: Prone)**.
3. **The box.** Nothing to do: the **Body Shape**'s prone row is 0.6 high by default, see [Body Shape](./body-shape.md).
4. **The animation.** `es_player.glb` has the `crawl_*` clips (`crawl_idle`, `crawl_forward`, `crawl_left`, `crawl_right`, `crawl_backward`, and `crawl_enter` / `crawl_exit`). Switch to them on **Has Gameplay Tag** `mover.stance.is_prone`, see [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads).

Save, **Play as Player**, and hold C at the one-block gap on the show ground.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/prone.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/prone.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/prone.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/prone.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>With <b>F3 + B</b> showing the box: C held, the box drops to 0.6 and the body crawls under a beam one block high; let go of C beneath it, and it crawls on until it is out the other side.</figcaption>
</figure>

### Let Go Under a Ceiling

A body whose key comes up where it has no room to stand takes the largest stance that fits, as a player in Minecraft is kept crawling in a low tunnel. Box, speed and tag change together:

| Let go of | Room above | The body |
| --- | --- | --- |
| **Prone** or **Crouch** | Enough to stand | Stands |
| **Prone** | Less than the standing box, enough for the crouch box | Crouches: crouch box and speed, **Is Crouching** true |
| **Prone** | Less than the crouch box | Stays prone: prone box, crawling speed, `mover.stance.is_prone` |
| **Crouch** | Less than the standing box | Stays crouched |

The boxes are the **Body Shape**'s rows (Minecraft's own for each pose on a body with no Body Shape). The room is checked inside the movement, so the player's game and the server agree. <!-- check: seen in game since the fix: let go of Prone under a one-block beam, the body keeps crawling and the prone tag; let go under a 1.5-high ceiling, it crouches -->

## Sprint

**Sprint** follows Minecraft's sprint rules: it is a state that starts and then holds, not a key held.

| Starts | |
| --- | --- |
| **Sprint** held | While pushing forward (at least most of a full push), not crouching or prone, not using an item, not blind, not gliding, and fed (food above 6, or allowed to fly). In water only when fully under it |
| Forward twice | The forward push let go and pressed again within 6 ticks, on the ground or under water, from keys a person taps |

| Ends | Does not end |
| --- | --- |
| Pushing forward stops | Letting go of **Sprint** |
| Food runs down to 6 or below | Crouching, or going prone |
| Running head-on into a wall (brushing along one does not) | Jumping |
| Wading: in water but not under it, unless swimming | |
| Leaving the water while swimming | |
| A sprinting attack, as in Minecraft | |

| While | Speed |
| --- | --- |
| Walking | **Walk Speed** × **Sprint Multiplier**: 5.6 blocks a second |
| Flying | **Flight Speed** × **Flight Sprint Multiplier**: 21.8 |
| Under water | About twice **Swim Speed**, as Minecraft's fast swimming |

**Is Sprinting** is true only while the body is also asked to move: the key held standing still is no sprint. **Run Particles** kicks up dust by how fast the body actually goes, see [Run Particles](./component.md#run-particles-and-run-particle-speed). How the rules compare with a body Minecraft moves is on [Vanilla or ES Movement](../vanilla-and-es-movement.md).

## Flight

**Toggle Flight** switches creative flight on or off. It flips once per press, however long it is held, and only where the game allows flight: creative mode, or anything else that lets a player fly. In survival the body does not fly, and a double tap there is not saved up: switched to creative, it does not take off until asked again. Flight taken away mid-air ends it.

| | |
| --- | --- |
| Up | **Jump** held, at **Flight Climb Speed** |
| Down | **Descend** held, at the same speed |
| Level | Toward **Flight Speed**, twice that sprinting |
| Coasting | **Flight Drag** and **Flight Vertical Drag**: it slows to a stop rather than stopping dead |
| Ends | Touching down, **Toggle Flight** again, or the game no longer allowing it |

Minecraft's own double tap of jump, and its fly-up and fly-down keys, are off for a body ES moves: a script that does not write **Toggle Flight**, **Jump** and **Descend** cannot fly. `my_character` writes all three; **Default Controls** puts **Toggle Flight** on a double tap of Space.

A body put in Flying by the game (**Queue Next Mode**, **Starting Mode**) flies with no permission and no toggle, until something asks for another mode. See [Flying](./modes.md#flying).

::: info Shift is Crouch and Descend
`my_character` writes **Crouch** and **Descend** from the same key. Flying, only **Descend** counts: a flying body never crouches. In water both do, as in Minecraft: a body treading water with Shift held sinks and crouches. An animation should ask for the mode first (**Is Swimming**, **Is Flying**) and the stance second.
:::

## Up and Down in Water

| Held | In water |
| --- | --- |
| **Jump** | Rises at **Swim Up/Down Speed** (2 blocks a second) |
| **Descend** | Sinks at the same speed |
| Neither | Sinks slowly at **Sink Speed** (0.6) |
| Pushing at a bank | Near the surface, with room above, the body is lifted out at **Out of Water Speed** |

A body that does not write **Jump** and **Descend** cannot swim up: it sinks.

### Swimming Flat

In **Swimming** the body stays upright, wading or treading water, in its standing box. It lies flat only for the stroke, as a player does:

| | |
| --- | --- |
| Starts | Sprinting with the head under water |
| Holds | While the sprint goes on and the body is in water, at the surface too |
| Ends | The sprint ends, or the body leaves the water. Never in lava, never in flight |
| Box and pose | The **Body Shape** row for `mover.stance.is_swimming`: 0.6 high by default. Minecraft's swimming pose and swimming flag follow |
| The animation | **Has Gameplay Tag** `mover.stance.is_swimming` (shown as **Swimming Stroke**). **Is Swimming** is the mode: true wading as well |

A sprint carried in from land does not become a stroke: wading ends it at the surface.

## On a Ladder

| Do | On a ladder or vine |
| --- | --- |
| Push into it, or hold **Jump** | Climbs, about 2.4 blocks a second at the defaults |
| Hold **Crouch** | Holds on: no sliding. On scaffolding, goes down |
| Nothing | Slides down, never faster than **Climb Slide Speed** |
| Walk out of its block | Lets go, into the air mode |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The body never jumps | **Handle Jump** off, **Jump Speed** 0, the script does not write **Jump**, or Walking's **Gameplay Tags** lost `mover.is_on_ground` |
| A jump does not clear one block | **Jump Speed** below about 8, a **Scaled Speed Modifier** with a low **Jump Scale**, or the body jumps from honey |
| The body swims upright | It is wading or treading water: it lies flat only sprinting with its head under, see [Swimming Flat](#swimming-flat) |
| No double jump | **Air Jumps** is 0, or **Handle Jump** is off |
| The body will not swim up | The script writes neither **Jump** nor **Descend** in water |
| No flying in creative | The script does not write **Toggle Flight** |
| A sprint will not start | Crouching or prone, using an item, hungry, blind, gliding, or not pushing forward enough |
| Prone does nothing to the box | No **Body Shape** row for `mover.stance.is_prone`, or a row above it in the list that the body also holds |
| A crouching mob walks off an edge | Edge holding is for a player's body only |
