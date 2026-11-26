# Case: A Complete Playable Character

`my_character` as this chapter leaves it: one prefab that walks, sprints, jumps and double-jumps, crouches, crawls, swims, climbs, flies and glides, behind a shoulder camera, with its own body in first person and a dash on **V**; and `my_anim`, which switches its animation by what the movement is doing. This page puts the chapter together: what is on the prefab, why each setting is set the way it is, and how the animation hooks up to the movement. Each part links to the page that builds it.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/case-final.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/case-final.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/case-final.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/case-final.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> behind its shoulder camera, in survival with an elytra on, each state of <code>my_anim</code>'s machine in turn: a walk and a sprint (Ground), up a step and a ledge (In Air), a ladder (Climb), the pool (Swim), twelve blocks up a scaffolding tower, the double jump off its top and the glide (Glide), a crouch under a beam 1.5 high (Crouch), a crawl through a gap one block high (Prone), and the dash on <b>V</b>.</figcaption>
</figure>

## What It Does

| Does | Key | Made by | Built on |
| --- | --- | --- | --- |
| Walk, sprint | **W A S D**, **Ctrl** or **W** twice | **Default Controls**, `my_controls`'s first entries | [Your First Character](./first-character.md) |
| Jump, double jump | **Space**, **Space** again in the air | **Air Jumps** 1 | [Double Jump](./character-movement/stances-and-jumps.md#double-jump) |
| Crouch | Hold **Shift** | **Crouch** in `my_controls` | [Crouch](./character-movement/stances-and-jumps.md#crouch) |
| Prone | Hold **C** | `my_prone` in `my_keys`, **Prone** in `my_controls` | [Prone](./character-movement/stances-and-jumps.md#example-prone-to-crawl-through-a-gap) |
| Swim | **Space** up, **Shift** down | **Jump** and **Descend** | [Up and Down in Water](./character-movement/stances-and-jumps.md#up-and-down-in-water) |
| Climb | Walk into a ladder or vine; **Space** in scaffolding | **Climbing** mode | [On a Ladder](./character-movement/stances-and-jumps.md#on-a-ladder) |
| Fly | **Space** twice, in creative | **Toggle Flight** | [Flight](./character-movement/stances-and-jumps.md#flight) |
| Glide | **Space** in the air once the air jump is spent, wearing an elytra | **Gliding** mode | [Gliding](./character-movement/modes.md#gliding) |
| Dash | **V** | The montage `dash`, played on both sides | [Example: a Dash](./moves/motion-warping.md#example-a-dash) |
| Shoulder camera | **F5** | `camera_boom` and `follow_camera` | [Making a Shoulder Camera](./camera/spring-arm.md#making-a-shoulder-camera) |
| Its own body in first person | **F5** back to the eyes | `fp_camera`, the renderers' **Perspective** | [Seeing Your Own Body](./camera/first-and-third-person.md#seeing-your-own-body) |
| Animation for each of these | | `my_anim`'s state machine, below | [The Animation](#the-animation) |

## The Prefab

```
my_character                (a variant of my_first_entity, Worn As: Replace)
└ root object          Character Movement, Body Shape, Player Input, Controller,
   │                   Input Context (Default Controls), Input Context (my_keys), Script (my_controls)
   ├ es_player         Animation Blueprint (my_anim)
   │  ├ body           Skinned Mesh Renderer   First Person: World, Hidden In First Person: head
   │  ├ arms_slim      Skinned Mesh Renderer   First Person: World
   │  └ root
   │     └ … head
   │          └ fp_camera   Camera   Perspective: First Person, Anchor: Object
   └ camera_boom       Spring Arm
      └ follow_camera  Camera   Perspective: Any
```

The rest of the chapter's examples add to the same prefab without changing anything here: the left click in third person (`my_combat`, [Input Contexts](./input/input-contexts.md#example-the-left-click-in-third-person)), the slow while aiming ([Modifiers](./moves/modifiers.md#example-slow-while-aiming)), dust on landing ([Tags and Events](./moves/tags-and-events.md#example-dust-on-landing)), the lunge and its **Motion Warping** component ([Motion Warping](./moves/motion-warping.md#example-a-lunge-onto-a-villager)).

## The Movement, Setting by Setting

### Character Movement

| Setting | Value | Why |
| --- | --- | --- |
| The settings bundles | As they come | A vanilla player's numbers: a walk of 4.317 blocks a second, a jump that clears one block, a sprint ×1.3. The world is built for them: steps, doors and ladders fit, and the body moves as a player expects. See [Settings](./character-movement/settings.md) |
| **Air Jumps** | 1 | The double jump. It also decides when the elytra opens: with an air jump left, **Space** in the air jumps; the press after the last one opens the elytra. See [Double Jump](./character-movement/stances-and-jumps.md#double-jump) |
| **Handle Jump** | On (default) | **Air Jumps** works only with it on |
| **Turn Rate** (Character Movement Settings) | 720 | The [third-person action](./character-movement/turning.md#three-feels) feel: behind the shoulder, the body swings to a new heading in a quarter of a second. Gliding tilts the body toward the look at the same rate |
| **Walking** → **Turn Generator** | **Turn Rate** (default) | **Leashed To Look** would keep the body within its leash of where the camera looks: walking toward the camera, it would travel backward at an angle instead of turning round to face the way it goes |

### Body Shape

Every row is left as it comes. Each box is there for something the world asks of the body:

| Row | Box | Why |
| --- | --- | --- |
| **Standing** | 0.6 wide, 1.8 high, eyes at 1.62 | Player-sized: one-block steps, two-high doorways |
| `mover.is_gliding` | 0.6 high | A glide fits through a one-high opening, as an elytra does in Minecraft |
| `mover.stance.is_swimming` | 0.6 high | Swimming flat fits a one-high tunnel under water |
| `mover.stance.is_prone` | 0.6 high | The gap one block high in the video |
| `mover.stance.is_crouching` | 1.5 high, eyes at 1.27 | The low beam in the video: 1.5 high, too low to stand under |
| The order | Gliding, swimming, prone, crouching | The first row whose tag the body holds wins: a body holding the crouch while it swims flat wears the swimming box |

A box grows back only where it fits: let go of **C** inside the gap, and the body keeps crawling until it is out. See [Body Shape](./character-movement/body-shape.md) and [Let Go Under a Ceiling](./character-movement/stances-and-jumps.md#let-go-under-a-ceiling).

### Player Input

| Row | Value | Why |
| --- | --- | --- |
| **Orient To Movement (Third Person)** | On (default) | Behind the shoulder the body faces the way it runs: the camera turns freely round it, and the walk plays forward |
| **Orient To Movement (First Person)** | Off (default) | In first person the body faces where the eyes look as it moves, so the legs seen when looking down stay under the camera. Stepping sideways it walks sideways: why the ground state plays an 8-way blend space |
| **Finish Turns** | On (default) | A tap of a key turns the body all the way round, not part of the way |

See [Turning](./character-movement/turning.md).

### Keys

| Context | **Live In** | Binds | Why |
| --- | --- | --- | --- |
| **Default Controls** | **Any** | **W A S D**, **Space**, **Shift**, **Ctrl** to the built-in actions | Minecraft's own key mappings: the player can rebind them in Controls |
| `my_keys` | **Any** | Raw keys: **C** to `my_prone`, **V** to `my_dash` (and the right button and **G**, for other pages' examples) | Prone and the dash work in both views. **V** is free in Minecraft's defaults, and **C** does nothing there alone, see [Your Own Keys](./input/input-contexts.md#your-own-keys) |

| Action | Trigger | Why |
| --- | --- | --- |
| `my_prone` | **Hold**, 0.3 s | A tap of **C** does nothing; held, the body stays down; let go, it gets up |
| `my_dash` | **Pressed** | One dash per press, not one per frame the key is down |

See [Example: `my_prone` and `my_dash`](./input/input-actions.md#example-my-prone-and-my-dash).

### The Script

`my_controls`, on the root's **Script** component:

| Entry | Writes or does | Why |
| --- | --- | --- |
| **Move**, **Jump**, **Sprint**, **Toggle Flight** | **Set Movement Input** with that field | The request: the body asked to walk, jump, sprint, fly. See [Your First Character](./first-character.md#_3-write-the-controls) |
| **Sneak** | **Crouch** and **Descend** | One key for both: on the ground it crouches; swimming or flying it goes down. A flying body never crouches |
| `my_prone` | **Prone** | Wins over **Crouch** when both are held |
| `my_dash` | **Play Montage** `dash`, then **Call Server RPC** `dash` with the prediction **Key** | The player's game plays the dash at once; the server plays the same montage under the same key: no delay, no pull-back |
| **Server RPC** `dash` | **Play Montage** `dash` with that **Prediction Key** | The server's half of the dash |
| **On Root Motion** (`dash`) | **Set Root Motion**, 10 blocks a second forward | `es_player.glb`'s clips run on the spot: the script writes the travel, on both sides |

The dash in full, the montage and why each number: [Example: a Dash](./moves/motion-warping.md#example-a-dash).

### Camera and First Person

| Part | Setting | Why |
| --- | --- | --- |
| `camera_boom` | **Spring Arm**: **Target Arm Length** 3, **Socket Offset** (0.6, 0.3, 0), **Rotation Lag** 10 | A little closer than Minecraft's 4; the body off to the left so the way ahead is clear; a camera that trails the mouse slightly. On an object of its own, so the model does not hang at the arm's end |
| `follow_camera` | **Camera**, **Perspective** **Any** | Looked through behind the body. In first person `fp_camera`, made for that view, comes first |
| `fp_camera` | **Camera** under `head`: **First Person**, **Anchor** **Object**, **Minecraft's Hands** **Items Only** | The view follows the head as the animation moves it; Minecraft draws the held item, not its own arm |
| `body`, `arms_slim` | **Perspective** → **First Person** **World**; `head` in **Hidden In First Person** | The body is seen when looking down; the head does not fill the camera |

See [Spring Arm](./camera/spring-arm.md) and [First and Third Person](./camera/first-and-third-person.md).

## The Animation

`my_anim` gets a state machine, `Movement`, that picks the animation by what the movement is doing: on the ground, in the air, crouching, prone, swimming, climbing, flying, gliding. This section covers only how it hooks up to the movement. How state machines, blend spaces and the Event Graph work is in the animation chapter, linked at each step.

```mermaid
flowchart LR
    CM["Character Movement"] --> EG["Event Graph reads"]
    EG --> V["Variables"]
    V --> SM["State machine Movement"]
    SM --> SL["Slot DefaultSlot"]
    SL --> OP["Output Pose"]
```

### What It Reads

`my_character` is moved by ES, so `my_anim` asks its movement, as [Reading the Entity](../animation/animation-blueprint/event-graph.md#reading-the-entity) teaches: in the Event Graph, **Event Update** → **Branch** on **Not Null** of **Get Owning Movement**, then on **True** one **Set** per variable, in a row. The same **Get Owning Movement** feeds the **Target** of every read. A transition's rule reads the blueprint's variables, not the entity, so each answer the machine needs goes into one.

| Variable | Type | Set from | Read by |
| --- | --- | --- | --- |
| `Speed` | Float | **Get Ground Speed** | Every blend space's speed axis |
| `Direction` | Float | **Calculate Direction**, from **Get Velocity** and **Get Actor Yaw** | Every blend space's direction axis |
| `ClimbSpeed` | Float | **Get Velocity** → **Break Vector** → **Y** | The `climb` blend space |
| `Falling` | Bool | **Is Falling** | In Air |
| `Crouching` | Bool | **Is Crouching** | Crouch |
| `Prone` | Bool | **Has Gameplay Tag**, `mover.stance.is_prone` | Prone |
| `Swimming` | Bool | **Is Swimming** | Swim |
| `Stroke` | Bool | **Has Gameplay Tag**, `mover.stance.is_swimming` | Inside Swim: flat or upright |
| `Climbing` | Bool | **Is Climbing** | Climb |
| `Flying` | Bool | **Is Flying** | Fly |
| `Gliding` | Bool | **Is Gliding** | Glide |

| Why | |
| --- | --- |
| Reads, not mode names | Every Bool here is a tag of the movement, as [Ask for the State, Not the Mode](../animation/animation-blueprint/event-graph.md#movement-reads) says: a mode a mod adds that carries the same tag animates without a change |
| **Is Falling**, not **Is Airborne** | **Is Airborne** is true while flying and gliding too, and those have states of their own |
| **Has Gameplay Tag** for prone and the stroke | They have no node of their own. `mover.stance.is_swimming` is the flat stroke; **Is Swimming** is the mode, true treading water as well, see [Swimming Flat](./character-movement/stances-and-jumps.md#swimming-flat) |
| `ClimbSpeed` from the velocity | Up, down or holding still on a ladder is the same mode; only the vertical speed tells them apart. Going up it reads 4, the **Climb Lift**; sliding down, at most −3, the **Climb Slide Speed** |
| The **Branch** | In the editor's preview there is no movement: the variables keep their **Preview Values** |

`my_anim` keeps its **Vanilla Player** Java Update: `my_first_entity`, worn as Skin, shares the blueprint, and Minecraft moves it. There **Get Owning Movement** finds nothing, the Bool variables stay false, and the machine stays in Ground on **Vanilla Player**'s `Speed` and `Direction`. On `my_character` the Event Graph runs after the update and writes `Speed` and `Direction` over it. See [Java Updates](../animation/animation-blueprint/java-updates.md).

### The State Machine

<figure>
<img src="/assets/entitystudio/movement/case-state-machine.webp" alt="Inside the state machine Movement: Ground in the middle, outlined as the state playing, with Entry pointing at it from the left; round it In Air above, Prone below, Fly, Crouch on the left, Glide, Climb, Swim on the right, each joined to Ground by one line carrying two transition markers">
<figcaption>Inside <code>Movement</code> (the path at the top reads <b>root</b> › <b>Movement</b>): every state is joined to Ground, one marker each way. The editor's preview has no movement, so the machine rests in Ground, outlined green.</figcaption>
</figure>

In the Main Anim Graph: **Add State Machine**, named `Movement`, its **Pose** into a **Slot** (`DefaultSlot`), the Slot into **Output Pose**. Inside, eight states. Each plays one thing:

| State | Plays | Wired |
| --- | --- | --- |
| Ground | `locomotion_8way` | **X** ← `Direction`, **Y** ← `Speed` |
| In Air | `jump_air` | Sequence Player, **Loop**: **Loop** |
| Crouch | `sneak_8way` | **X** ← `Direction`, **Y** ← `Speed` |
| Prone | `crawl` | **X** ← `Direction`, **Y** ← `Speed` |
| Swim | **Blend Poses by Bool**: **True** `swim_forward`, **False** `swim_idle` | **Active** ← `Stroke` |
| Climb | `climb` | **X** ← `ClimbSpeed` |
| Fly | `fly` | **X** ← `Direction`, **Y** ← `Speed` |
| Glide | `glide` | Sequence Player, **Loop**: **Loop** |

Entry points at Ground. Every other state has two transitions, both to and from Ground:

| Transition | Rule | **Blend Duration** | **Priority** |
| --- | --- | --- | --- |
| Ground → Fly | `Flying` | 0.2 | 0 |
| Ground → Swim | `Swimming` | 0.2 | 1 |
| Ground → Glide | `Gliding` | 0.2 | 2 |
| Ground → Climb | `Climbing` | 0.2 | 3 |
| Ground → In Air | `Falling` | 0.1 | 4 |
| Ground → Prone | `Prone` | 0.2 | 5 |
| Ground → Crouch | `Crouching` | 0.2 | 6 |
| Each of them → Ground | **NOT** its variable | The same as its way in | |

| Why | |
| --- | --- |
| A hub, every state through Ground | Fourteen transitions, instead of up to fifty-six for one between every pair of states. Going from one state to another (In Air to Glide, Climb to In Air) passes Ground for one update: the machine takes one transition per update. It never shows: the second crossfade starts from whatever is showing, see [Turning Back Mid-Crossfade](../animation/animation-blueprint/anim-graph/state-machines.md#turning-back-mid-crossfade) |
| **Priority** on Ground's ways out | Asked lowest first, the first true one wins. The modes come before the stances: a body treading water with **Shift** held is swimming and crouching at once, and should swim. In Air comes after the modes that are also off the ground |
| In Air at 0.1 | A jump should show at once; the other changes settle over the default 0.2 |
| A state per thing the body does, a blend space per state | Each state plays only what fits it: the sneak walks in Crouch, the crawls in Prone. Speed and direction are mixed inside the blend space, not by more states |
| The Slot after the machine | The `dash` montage plays on `DefaultSlot`, over whichever state the machine is in. See [Slots and Groups](../animation/montages/slots-and-groups.md#the-slot-node) |

Building a machine, states and rules: [State Machines](../animation/animation-blueprint/anim-graph/state-machines.md). **Blend Poses by Bool**: [Blending](../animation/animation-blueprint/anim-graph/blending.md#blend-poses-by-bool). For a take-off and a landing instead of the one In Air loop, put the states of [Example: A Jump](../animation/animation-blueprint/anim-graph/state-machines.md#example-a-jump) in its place.

### The Blend Spaces

Each made as [8-Way Locomotion](../animation/blend-spaces/index.md#_8-way-locomotion) makes `locomotion_8way`: **Direction** across (−180 to 180, **Wrap Input** on), **Speed** up, the still clip on every point of the 0 row.

| Blend space | Still, at speed 0 | Moving | At speed | Why that speed |
| --- | --- | --- | --- | --- |
| `locomotion_8way` | `idle` | `walk_*` 2, `trot_*` 4, `run_*` (`sprint_forward` ahead) 6 | 0 to 6 | As the animation chapter built it: a walk (4.3) is mostly trot, a sprint (5.6) mostly run |
| `sneak_8way` | `sneak_idle` | The eight `sneak_*` | 1.3 | **Walk Speed** × **Sneak Multiplier** |
| `crawl` | `crawl_idle` | `crawl_forward`, `crawl_left`, `crawl_right`, `crawl_backward` | 0.65 | **Walk Speed** × **Prone Speed Multiplier** |
| `fly` | `fly_hover` | `fly_forward`, `fly_left`, `fly_right`, `fly_backward` | 10.9 | **Flight Speed**. A sprinting flight (21.8) is held at the edge of the axis |

`climb` has one axis, **Climb Speed**, from −3 to 3: `climb_down` at −3, `climb_idle` at 0, `climb_up` at 3. Climbing reads 4, past the end of the axis, so it plays `climb_up` in full.

## How It Behaves

| You do | The body | The machine |
| --- | --- | --- |
| Walk, sprint | Walking | Ground, along the speed axis |
| Jump, fall off an edge | Falling | In Air, back to Ground on landing |
| The air jump | Falling still | In Air: no new state |
| **Space** once the air jump is spent, with an elytra | Gliding | In Air → Ground → Glide, in two updates |
| Walk into the water | Swimming, upright | Swim, `swim_idle`; `swim_forward` while it sprints with its head under |
| Into a ladder | Climbing | Climb, `climb_up` as it rises |
| Hold **Shift** under the beam | Crouching | Crouch |
| Hold **C** at the gap, still crouching | Prone | Crouch → Ground → Prone |
| Let go of **C** inside the gap | Still prone: no room to stand | Prone, until it is out |
| **V** | The dash montage | Unchanged: the Slot shows the dash over it |
| Crouch, then jump | Falling, still crouching | Crouch: a crouching jump keeps the crouch, as Minecraft draws it. For In Air instead, add Crouch → In Air on `Falling` |

<!-- check: not seen in game for this page: Fly (creative flight), Swim's swim_forward (the flat stroke), a crouching jump, and letting go of C inside the gap; the rest is in the video above -->


## Pitfalls

| Symptom | Cause |
| --- | --- |
| Every state but Ground is dead on `my_character` | It is worn as Skin, so **Get Owning Movement** finds nothing; or the **Set** nodes hang off the **Branch**'s **False** |
| `my_first_entity` never crouches or swims | As intended: worn as Skin, it has no ES movement. Its own states would switch on **Vanilla Player**'s `Base`, see [Base](../animation/animation-blueprint/java-updates.md#base) |
| Swimming plays the crouch | **Crouch** comes before **Swim** in Ground's **Priority** |
| The dash moves the body but its run pose does not show | No **Slot** between the machine and **Output Pose** |
| In first person, stepping sideways plays the forward walk | Ground plays a forward-only blend space such as `locomotion`: in first person the body faces the view, so it needs the side walks of `locomotion_8way` |
| The glide never opens | No elytra worn, or the air jump is not spent yet: the first press in the air is the jump |
| A quick double jump in creative flies instead | Two presses of **Space** within 0.3 s are also **Toggle Flight**, see [Flight](./character-movement/stances-and-jumps.md#flight) |

## Next

| Read | For |
| --- | --- |
| [Movement in Java](./java/movement.md) | Every call behind these nodes, and modes and moves of your own |
| [Input in Java](./java/input.md) | Actions, contexts and inputs registered by a mod |
