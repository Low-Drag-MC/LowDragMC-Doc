# Targeting

How an ability decides whom its effect lands on. A line, an area search or the player's own aim each turns into **Target Data**, and the ability hands that to the node that applies the effect.

```mermaid
flowchart LR
  L[Line Trace By Channel] --> H[Ability Target Data From Hit Result]
  H --> D[Target Data]
  P[Perform Targeting Request] --> D
  W[Wait Target Data] --> D
  D --> A[Apply Gameplay Effect To Target]
```

## Ways to Pick Targets

| Way | Picks | Nodes | Use it for |
| --- | --- | --- | --- |
| A line | The first thing a line from the eyes meets | **Line Trace By Channel** → **Ability Target Data From Hit Result** | One target straight ahead. [Your First Ability](./first-ability.md) uses it |
| A targeting preset | Every body an area or a sweep finds, filtered and sorted | **Perform Targeting Request** | A sweep that hits everything in front, a blast around the body, the nearest foe |
| A target actor | Whatever the player aims at and confirms | **Wait Target Data** | A spell placed on the ground, a target picked before the cast |
| An attack window | What the blade's path meets during the swing | On the montage, no graph | Melee that follows the weapon. Covered in the combat chapter |

Target Data goes into the **Target Data** pin of the ability's own **Apply Gameplay Effect To Target** or **Apply Gameplay Effect Spec To Target**, the ones in the **Ability** folder of **Add Node**. They reach every body in it, vanilla mobs included (on the server), and they do not leave the caster out: if the caster is in the Target Data, the effect lands on the caster too. The two nodes and their look-alikes are on [Applying Effects in Scripts](./effects/applying.md).

## Targeting Presets

A targeting preset is a list of steps: select bodies, filter them, sort them.

Make one in the **Resources** panel: **Gameplay Abilities** → **Targeting Presets**, your folder, right-click empty space → **Add a New Resource**, and **Rename** it. It is saved as `<name>.es_targeting_preset.nbt`. Double-click it to open it in a tab of its own, with **Save**. AI uses the same presets to pick targets.

<figure><img src="/assets/entitystudio/gameplay/targeting-preset.webp" alt="my_sweep open in its tab: Tasks with Select: AOE open (Shape Sphere, Channel es:attack, Source Offset 0 1 1.5, Relative Offset on, Ignore Source Actor on, Radius 1.5) and Filter: Alive below it; under the list the menu the + opens, with the ten kinds of step from Select: AOE to Sort: By Angle"><figcaption><code>my_sweep</code> from the example below, and the menu <b>+</b> opens: every kind of step.</figcaption></figure>

The tab has one list, **Tasks**. **+** asks which kind of step to add, and the rows can be dragged into another order. The steps run top to bottom over one list of results. Nothing enforces an order, so put them as select, then filter, then sort: a filter placed before any selection has nothing to filter.

| Kind | Step |
| --- | --- |
| Select | **Select: AOE**, **Select: Trace**, **Select: Source Actor** |
| Filter | **Filter: Actor Type**, **Filter: Tags**, **Filter: Allegiance**, **Filter: Alive**, **Filter: Line Of Sight** |
| Sort | **Sort: By Distance**, **Sort: By Angle** |

How a search runs:

- It starts where the body stands: its feet.
- An area is turned the way the body faces, not the way the camera looks.
- Each side runs its own search: the player's game while it predicts, and the server. Results are not sent from one to the other.
- A body is found once, however many of its volumes the area touches.
- A step of a kind this game does not have (from a mod that is not installed) is kept in the file and skipped.

### Select: AOE

Everything in an area at the body.

| Setting | Default | What it does |
| --- | --- | --- |
| **Shape** | **Sphere** | **Box**, **Cylinder**, **Sphere** or **Capsule** at the body; or **Source Component**, one of the body's own volumes where it is now |
| **Channel** | `es:attack` | Whoever answers this channel is found: by default, whatever an attack can hit. Used when **Object Types** and **Profile** are empty |
| **Profile** | Empty | Ask as this collision profile instead of a channel |
| **Object Types** | None | Find whoever is one of these object types, whatever they answer. When any are listed they win over **Profile** and **Channel** |
| **Source Offset** | 0, 0, 0 | Moves the area from the body: in the world, or in the body's own frame with **Relative Offset** |
| **Rotation Offset** | 0, 0, 0 | Turns the area further, in degrees, after it is turned the way the body faces |
| **Relative Offset** | Off | **Source Offset** in the body's own frame: +Z forward, +Y up. Two blocks in front stays in front however it faces |
| **Ignore Source Actor** | On | Leave the body out, its box and every volume on it |
| **Ignore Instigator** | Off | Leave the instigator out. In an ability, the body is the instigator too |
| **Half Extent** | 0, 0, 0 | **Box**: half its size on each axis. **Cylinder**: X is the radius, Y half the height |
| **Radius** | 3 | **Sphere** and **Capsule**, blocks |
| **Half Height** | 0 | **Capsule**: half its whole height, caps included |
| **Source Volume** | Empty | **Source Component**: the name of the object the volume is on. Its first volume is used |

::: warning A fresh AOE finds what is around the body, not the body
A new step is a sphere of radius 3 blocks, centred on the feet, leaving the body itself out. Switched to **Box** or **Cylinder**, it finds nothing until you set **Half Extent**; turn **Ignore Source Actor** off and it finds the body that searches too. A preset saved before these defaults keeps what it saved.
:::

A body found by an area has no point of impact: its hit is where it stands, its feet. A cue played from such a hit plays there.

### Select: Trace

Everything along a line or a sweep, aimed where the body looks.

| Setting | Default | What it does |
| --- | --- | --- |
| **Trace Type** | **Line** | **Line**, or a **Sphere**, **Capsule** or **Box** swept along the aim. Capsule and box turn to the aim, then by **Swept Rotation** |
| **Channel** | `es:vanilla_aim` | Whoever answers this channel is met. Used when **Profile** is empty. `es:vanilla_aim` is stopped by blocks and creatures; `es:visibility` passes through creatures |
| **Profile** | Empty | Ask as this collision profile instead |
| **Swept Radius** | 0.1 | **Sphere** and **Capsule**, blocks |
| **Capsule Half Height** | 0.1 | Half the capsule's whole height, caps included |
| **Box Half Extent** | 0.1, 0.1, 0.1 | **Box**: half its size on each axis |
| **Swept Rotation** | 0, 0, 0 | Turns a capsule or box further, in degrees |
| **Trace Length** | 5 | How far, in blocks |
| **Source Offset** | 0, 0, 0 | Moves the start from the body, in the world's axes |
| **Explicit Direction** | 0, 0, 0 | Trace this way instead. Zero: a living body's look, otherwise its facing |
| **Multi Trace** | On | Every body on the way, nearest first. Off: only the one that stopped it |
| **Ignore Source Actor** | On | Leave the body out |
| **Ignore Instigator** | Off | Leave the instigator out |

::: warning A fresh Trace starts at the feet
A new step reaches 5 blocks, asks `es:vanilla_aim` (stopped by blocks and creatures, as the line trace node is) and leaves the body out, but it starts where the body stands. To aim from a player's eyes, set **Source Offset** 0, 1.6, 0; for a melee reach, **Trace Length** 3. A preset saved before these defaults keeps what it saved.
:::

### Select: Source Actor

Adds the body itself: the self-cast, the heal that lands on its caster. It has no settings.

### Filters

| Step | Settings | Drops |
| --- | --- | --- |
| **Filter: Actor Type** | **Required Types**, **Ignored Types**: entity type ids such as `minecraft:zombie` | Every type in **Ignored Types**, and, when **Required Types** lists any, every type not in it. Ignoring wins. Both empty keep everyone |
| **Filter: Tags** | **Required Tags**, **Ignored Tags** | A body missing any required tag, or holding any ignored one. A body without an **Ability System** holds no tags, so it fails every required tag |
| **Filter: Allegiance** | **Keep**: **Not Allied** (default) or **Allied** | **Not Allied** keeps the foes, **Allied** only the friends. Friends are friends on ES teams, or by Minecraft's own rules: one scoreboard team, a tamed animal and its owner. The body that searches is never kept |
| **Filter: Alive** | None | The dead, the dying, bodies that have left the world, spectators |
| **Filter: Line Of Sight** | None | A body a block hides: a line from the searching body's eyes to the middle of the body meets a block. Only blocks count |

### Sorts

| Step | Settings | Order |
| --- | --- | --- |
| **Sort: By Distance** | **Ascending** (on); **Distance To Nearest Collider** (off); **Channel** (`es:vanilla_aim`) | Nearest first, by where each body stands. With **Distance To Nearest Collider**, by its nearest volume that blocks **Channel** |
| **Sort: By Angle** | **Ascending** (on) | Closest to where the body looks first |

**Ascending** off ranks largest first. Two sorts add up: each scores every result from 0 to 1 against its own largest, and the totals decide. **Sort: By Distance** then **Sort: By Angle** ranks by both.

## The Nodes

| Node | Where | Pins | Hands back |
| --- | --- | --- | --- |
| **Perform Targeting Request** | Ability graphs (a task) | **Targeting Preset**, **Use Async Targeting** | **On Target Ready**, with **Targets**, **Hit Results** and **Target Data** |
| **Perform Filtering Request** | Ability graphs (a task) | **Targeting Preset**, **In Targets**, **Use Async Targeting** | The same, for the preset's steps run over the bodies in **In Targets** |
| **Perform Targeting Async Action** | Any script | **Source Actor** (unwired: the script's body), **Targeting Preset**, **Use Async Targeting**, **Instigator** | **Targeted**, with the same three |
| **Perform Filtering Async Action** | Any script | The above, and **In Targets** | The same |
| **Execute Targeting Request** | Any script | **Source Actor**, **Targeting Preset**, **In Targets**, **Instigator** | The three, at once |

| Output | Holds |
| --- | --- |
| **Targets** | The bodies, in the preset's order |
| **Hit Results** | Where each was found |
| **Target Data** | The same as Target Data, one entry each: wire it into the effect |

With **Use Async Targeting** off, the answer comes before the node goes on. On, the search is spread over the next ticks and the answer comes later; an ability that ends first drops it. In an ability, the body is both the source and the instigator, so **Ignore Instigator** leaves it out as well. A preset the library does not have starts nothing and says so in the log once: `[es] Perform Targeting names a targeting preset the library cannot resolve: '…'`. Tasks in general are on [Ability Tasks](./abilities/tasks.md).

## Example: One Swing Hits Everything in Front

The left click's line hits only the zombie under the crosshair. A preset hits every one in front of the blade. The steps below change `my_combo` ([Your First Combo](./combos/first-combo.md#_4-make-the-ability)), the ability on the left click; in `my_attack`, which the recording below shows, they are the same but for the entry the trace hangs on.

1. **Resources** → **Gameplay Abilities** → **Targeting Presets**: in your folder, **Add a New Resource**, rename it `my_sweep`, double-click it.
2. **Tasks** → **+** → **Select: AOE**:

   | Setting | Value |
   | --- | --- |
   | **Shape** | **Sphere** |
   | **Radius** | 1.5 |
   | **Source Offset** | 0, 1, 1.5 |
   | **Relative Offset** | On |
   | **Ignore Source Actor** | On |

   **Channel** stays `es:attack`. The sphere has a radius of 1.5 blocks, centred a block up and a block and a half in front of the body.
3. **Tasks** → **+** → **Filter: Alive**.
4. **Save**.
5. Open `my_combo`. Replace the line trace with the preset:

   | Node | Settings / wired to |
   | --- | --- |
   | **Event On Combo Move Notify** (in `my_attack`: **On Notify Begin** of **Play Montage And Wait**) | → Perform Targeting Request, in place of Line Trace By Channel |
   | **Perform Targeting Request** | **Targeting Preset** `my_sweep`; **Use Async Targeting** off |
   | Its **On Target Ready** | → the nodes the trace led into: the `my_damage` spec's **Set Effect Parameter** and apply node, and the one that applies `my_poison`, as before |
   | Its **Target Data** | → their **Target Data**, in place of Ability Target Data From Hit Result |

   Delete **Line Trace By Channel**, the four nodes that fed it (**Get Host Entity**, **Entity Info**, **Vector Scale**, **Vector Add**) and **Ability Target Data From Hit Result**. The spark from [Example: a Spark Where the Blade Lands](./cues.md#example-a-spark-where-the-blade-lands) read the trace, through its **Branch** and **Make Gameplay Cue Parameters From Hit Result**; for one spark per body, put a **For Each** where the **Branch** was: the apply node before it into its **In**, **Hit Results** into its **List**, its **Item** into **Make Gameplay Cue Parameters From Hit Result**, its **Body** into **Execute GameplayCueWithParams On Owner**. Each spark then plays at that body's feet.
6. **Save**.

Stand two zombies side by side and swing in front of them: both lose health, where the line hurt only the one under the crosshair. "In front" is where the body faces, which on `my_character` is the way it last moved unless something turns it to the camera.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/sweep.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/sweep.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/sweep.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/sweep.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>With the line, a swing in front of two zombies hurts only the one under the crosshair. In the editor, <code>my_sweep</code>'s two steps, and <code>my_attack</code> with <b>Perform Targeting Request</b> in place of the trace and a <b>For Each</b> in place of the spark's <b>Branch</b>, saved. Back in the game, one swing and both bars drop.</figcaption>
</figure>

## Target Actors

A target actor lets the player aim and confirm before the ability goes on: a spell placed on the ground, a bolt at the body under the crosshair. **Wait Target Data** puts one up and waits.

### The Three That Ship

| Class (prefab) | Component | Hands back |
| --- | --- | --- |
| `es:single_line_trace_target_actor` | **Single Line Trace Target Actor** | One hit: what the aim line meets first, or the end of the line |
| `es:ground_trace_target_actor` | **Ground Trace Target Actor** | A spot on the ground under the aim, one with room for something of a given size when asked |
| `es:radius_target_actor` | **Radius Target Actor** | Every living body within **Radius** of **Start Location**, gathered on the server when confirmed |

For your own defaults or a reticle, make a prefab with one of these components on its root and pick that prefab as the class.

| Setting | On | Default | What it does |
| --- | --- | --- | --- |
| **Should Produce Target Data On Server** | All | Off (on for the radius) | The server does the targeting and the aiming player only confirms |
| **Start Location** | All | The world's origin | Where the aim starts. Set it on **Wait Target Data**, for example to the caster's transform |
| **Reticle Class** | All | Empty | A prefab with a **World Reticle** on its root, put up where the aim lands. Empty shows nothing |
| **Reticle AOE Scale** | All | 0, 0, 0 | How large an area the reticle marks; a reticle's script reads it |
| **Filter** | All | None | Which bodies count, made with **Make Filter Handle** (**No Self** leaves the caster out) |
| **Debug** | All | Off | Draws the traces and where they ended |
| **Max Range** | Line, ground | 9999.99 | How far the aim reaches from **Start Location**, blocks |
| **Trace Profile** | Line, ground | **Block All** | What the traces are asked as: stopped by everything |
| **Trace Affects Aim Pitch** | Line, ground | On | Whether what the camera found may tilt the aim up or down |
| **Collision Radius** | Ground | 0 | How wide the thing to place is. Above 0, it steps back toward the caster until a spot fits |
| **Collision Height** | Ground | 0 | How tall. More than twice the radius is a capsule, less a sphere |
| **Radius** | Radius | 0 | How far from **Start Location** a body is taken. 0 finds nobody |

**Start Location**, **Reticle AOE Scale** and **Filter** are set only on the node; the rest are on the component and become pins on **Wait Target Data** too.

### Wait Target Data

| Pin | What it does |
| --- | --- |
| **Task Instance Name** | A name to end or cancel it by |
| **Confirmation Type** | **Instant**: confirmed as it is put up. **User Confirmed**: the player confirms or cancels. **Custom**: the ability (or the actor) confirms; the first data ends the wait. **Custom Multi**: the same, again and again; only a cancel ends it |
| **Class** | The target actor class; its settings become pins below |
| **Valid Data** | Confirmed: the **Data** is the Target Data. Under **Custom Multi**, once per confirm |
| **Cancelled** | Cancelled, or under **Custom Multi** a pick that was refused |

The player confirms with an input action carrying `input.confirm` and cancels with one carrying `input.cancel`. The built-in **Confirm** (`es_confirm`) and **Cancel** (`es_cancel`) actions carry them but are bound to no key: bind them in a context of your own ([Input Contexts](../movement/input/input-contexts.md)). A script can do the same with **Input Confirm** / **Input Cancel** or **Target Confirm** / **Target Cancel**.

**Visualize Targeting** (**Class**, **Task Instance Name**, **Duration**, -1 for as long as the ability runs) puts a target actor up only to show the aim, never confirmed.

The **World Reticle** component makes a prefab a reticle. It goes on the prefab's root and shows only on the aiming player's game.

| Setting | Default | What it does |
| --- | --- | --- |
| **Face Owner Flat** | On | Turns to face the caster about the up axis only. Off: faces the caster fully, tipping with the slope |
| **Snap To Targeted Actor** | Off | Sits on the body aimed at rather than where the aim landed. Only the single line trace reads it |

::: warning What a player picks is not checked
The line and the ground target actors run on the aiming player's game, which sends its pick to the server. The server takes it as it is: a modified game could aim anywhere. Checking it needs Java ([Abilities and Cues in Java](./java/abilities.md)).
:::

::: warning Where the aim comes from
With a camera that turns with the player's view, such as a shoulder camera on a **Spring Arm** with **Follow View Rotation**, **Inherit Yaw** and **Inherit Pitch** on, the line and the ground target actors aim at what is under the crosshair: a line from the camera through the crosshair finds the point, and the aim goes from **Start Location** toward it, no further than **Max Range**. In first person, with no camera of your own, or with one that does not turn with the view (top-down, side-on, a fixed angle), the aim is a line from the player's eyes along their look. With **Should Produce Target Data On Server** on, the server aims from the camera the player's game last told it about, and so finds the same point.
:::

Target actors and reticles are on the aiming player's game only: other players do not see them.

## Target Data Nodes

In the **Target Data** folder.

| Group | Nodes |
| --- | --- |
| Make | **Ability Target Data From Hit Result**, **… From Hit Results**, **… From Actor**, **… From Actor Array**, **… From Locations**; **Make Targeting Location** |
| Combine and filter | **Append Target Data Handle**, **Filter Target Data** with **Make Filter Handle** (**Self Filter** Any / No Self / No Others, **Filter Actor**, **Required Actor Type**, **Reverse Filter**) |
| Read | **Get Data Count From Target Data**, **Get Actors From Target Data**, **Get All Actors From Target Data**, **Does Target Data Contain Actor**, **Target Data Has Actor**, **Target Data Has Hit Result**, **Get Hit Result From Target Data**, **Target Data Has Origin**, **Get Target Data Origin**, **Target Data Has End Point**, **Get Target Data End Point** |

An entry past the end reads as nothing.

## Debugging Targeting

| Tool | Shows |
| --- | --- |
| `/es collision targetinglog` | Every finished search in the game's log, step by step: what each step left. Again to stop |
| `/es collision tracetag es:targeting` | Draws only the targeting queries. Again to stop |
| `/es collision tracetagall` | Draws every collision query in the world, the targeting ones among them. Again to stop |
| A target actor's **Debug** | Its traces and where they ended |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The preset finds nobody | A **Box** or **Cylinder** with **Half Extent** still 0; a **Trace** from the feet that meets the ground first; a **Filter: Tags** with a required tag on vanilla mobs |
| The caster hurts itself | **Ignore Source Actor** turned off on the selection, or a preset saved before it was on by default: the Apply nodes do not leave the caster out |
| The sweep hits behind the player | The area turns with the body, not the camera, and the body faces where it last moved |
| Only the server's run seems to hit | Expected for vanilla mobs: effects on bodies without an **Ability System** land only on the server |
| **Wait Target Data** aims from the middle of the world | **Start Location** was never set |
| **User Confirmed** never confirms | Nothing presses `input.confirm`: `es_confirm` has no key until you bind one |
