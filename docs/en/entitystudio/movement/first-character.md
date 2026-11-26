# Your First Character

Your own model, moved by ES: on this page `my_first_entity` becomes `my_character`, a character that walks, sprints, jumps, crouches, and flies in creative, with movement worked out by ES instead of Minecraft.

**You need:** `my_first_entity` from [Your First Entity](../getting-started/first-entity.md). If you gave it the blueprint `my_anim` in the Animation chapter, it comes along.

| Step | You add | It does |
| --- | --- | --- |
| [1](#_1-make-a-variant) | A variant, `my_character` | Leaves `my_first_entity` as it is, worn as Skin |
| [2](#_2-add-the-movement-components) | **Character Movement**, **Body Shape**, **Player Input** | The movement, the body's box, and a body the player can steer |
| [3](#_3-write-the-controls) | A script, `my_controls` | What each key means |
| [4](#_4-put-the-script-on-the-character) | A **Script** component | Runs `my_controls` on the character |
| [5](#_5-wear-it-as-replace) | **Worn As** **Replace** | The prefab moves you, not Minecraft |
| [6](#_6-play-it) | | Walk, sprint, jump, crouch, fly |
| [7](#_7-wear-it-in-your-world) | | The same in your own world |

## 1. Make a Variant

1. Run `/es editor`. In **Resources**, on the **Assets** tab, open `ldlib2/assets/es/prefabs`.
2. Right-click `my_first_entity.esprefab` → **Create Prefab Variant**. The new file, `my_first_entity_variant`, is selected.
3. Right-click it → **Rename**, and type `my_character.esprefab`: the field holds the whole file name, so keep the `.esprefab`.
4. Double-click it to open it. Asked whether to open it in a new window, answer **Reject**: it opens in place of the prefab open now.

A variant is `my_first_entity` plus its own changes: everything on this page changes `my_character` only, and `my_first_entity` stays the Skin version you already have. See [Variants](../prefabs/nested-prefabs.md#variants).

## 2. Add the Movement Components

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-components.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-components.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-components.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-components.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Steps 1 and 2: <code>my_first_entity</code> made into the variant <code>my_character</code>, and <b>Character Movement</b>, <b>Body Shape</b> and <b>Player Input</b> added to its root.</figcaption>
</figure>

1. Select the root object: the top row of the Hierarchy.
2. **Add Component**, type `movement`, double-click **Character Movement** (in **Movement**).
3. **Add Component**, type `body`, double-click **Body Shape** (in **Movement**).
4. **Add Component**, type `player input`, double-click **Player Input** (in **Control**).

**Player Input** brings two more with it: the Inspector now lists five components on the root.

| Component | What it is here | Starts as |
| --- | --- | --- |
| **Character Movement** | Moves the body, in place of Minecraft's movement | A vanilla player: **Walk Speed** 4.317 blocks a second and **Jump Speed** 8.4 (**Character Movement Settings**), **Sprint Multiplier** 1.3 and **Sneak Multiplier** 0.3 (**Stance Settings**). Every number is on [Settings](./character-movement/settings.md) |
| **Body Shape** | The body's box, one per stance | A vanilla player's: **Standing** 0.6 wide and 1.8 high, **Eye Height** 1.62; under **Boxes by Tag**, 1.5 high crouching, 0.6 high swimming flat, gliding and prone. See [Body Shape](./character-movement/body-shape.md) |
| **Player Input** | Lets the player at the keyboard steer this body | **Orient To Movement (Third Person)** on: in third person the body turns to face the way it walks. See [Turning](./character-movement/turning.md) |
| **Input Context** | Which keys are live while the prefab is worn | **Default Controls**: W A S D, Space, Shift and Ctrl, through Minecraft's own key mappings. See [Input Contexts](./input/input-contexts.md) |
| **Controller** | Where the body is aimed, and the locks that stop it walking or looking | Nothing to set. See [Input](./input/index.md) |

::: warning Player Input alone moves nothing
**Player Input** knows no keys, and **Default Controls** only says which key feeds which action. What an action means is up to a script: with no **Input Action** entry listening, the body is asked for nothing and stands still. The next step writes those entries.
:::

## 3. Write the Controls

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-script.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-script.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-script.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-script.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_controls</code>: the <b>Move</b> entry and its <b>Set Movement Input (Character Input: Move)</b> made by hand, the other four added at once, then <b>Save</b>.</figcaption>
</figure>

1. **Resources** → **Scripts** → **Script**. In the **global** folder, right-click empty space → **Add a New Resource**, then right-click the new script → **Rename**, and name it `my_controls`. Double-click it: it opens as a tab of its own, empty.
2. Right-click the canvas → **Add Node**, type `input action`, double-click **Input Action** (in **Input**). Open the graph's **Inspector** panel (its title is at the top right of the canvas) and select the node. Under **Options**, click the **Input Action** row and pick **Move** (`es_move`, in the **registered** folder); the node's own **Input Action** row does the same. The node is now titled **Input Action: Move**, and its **Value** pin is a two-number vector: X forward, Y to the left.
3. Right-click → **Add Node** → **Set Movement Input** (also in **Input**). It is titled **Set Movement Input (Character Input)**: it writes the part of the request every character has. Select it; in the graph's **Inspector** panel, leave **Input** on **Character Input**, and under **Fields** tick **Move**. It is now **Set Movement Input (Character Input: Move)**, with a **Move** pin.
4. Wire the entry's **Triggered** into **Set Movement Input (Character Input: Move)**, and its **Value** into **Move**.
5. Make the other four the same way, one **Input Action** and one **Set Movement Input** each:

| # | **Input Action** | Wire from | **Fields** ticked | The node reads |
| --- | --- | --- | --- | --- |
| 1 | **Move** (`es_move`) | **Triggered**, and **Value** into **Move** | **Move** | **Set Movement Input (Character Input: Move)** |
| 2 | **Jump** (`es_jump`) | **Triggered** | **Jump** | **Set Movement Input (Character Input: Jump)** |
| 3 | **Sprint** (`es_sprint`) | **Triggered** | **Sprint** | **Set Movement Input (Character Input: Sprint)** |
| 4 | **Sneak** (`es_sneak`) | **Triggered** | **Crouch**, **Descend** | **Set Movement Input (Character Input: Crouch, Descend)** |
| 5 | **Toggle Flight** (`es_toggle_fly`) | **Triggered** | **Toggle Flight** | **Set Movement Input (Character Input: Toggle Flight)** |

6. **Save**.

<figure>
<img src="/assets/entitystudio/movement/first-character-script-done.webp" alt="The finished my_controls: five Input Action entries in a column, each Triggered wired into its Set Movement Input node, Move's Value into Move">
<figcaption>The finished <code>my_controls</code>: each entry's <b>Triggered</b> into its <b>Set Movement Input</b>, and <b>Move</b>'s <b>Value</b> into <b>Move</b>.</figcaption>
</figure>

| Why | |
| --- | --- |
| **Triggered** | Fires every frame the action is on: while W is held, while Space is held. **Toggle Flight** comes with a trigger of its own, two presses within 0.3 s, so its **Triggered** fires once, on the second press |
| No wire into **Jump**, **Sprint** and the rest | A button field's pin starts ticked. The node runs only while its key is down, and that presses the button for the tick |
| No entry for letting go | The request is built from nothing every tick: a key nobody pressed this tick is up, a push nobody made is zero |
| **Crouch** and **Descend** on one key | **Crouch** crouches on the ground; **Descend** goes down while swimming or flying, as **Jump** goes up there. A flying body never crouches, so in flight Shift only takes it down |

Every entry and field is on [Input in Scripts](./input/input-in-scripts.md).

## 4. Put the Script on the Character

1. Click the **Scene** tab to go back to `my_character`, and select the root object.
2. **Add Component**, type `script`, double-click **Script** (in **Control**).
3. Drag `my_controls` from Resources onto its **Script** row.

**Input Action** entries run only in a script on a prefab that has **Player Input**, on the game of the player steering it.

## 5. Wear It as Replace

1. With the root object selected, set **Worn As** to **Replace**.
2. **File → Save**.

| **Worn As** | Your own model | What moves you |
| --- | --- | --- |
| **Skin**, as `my_first_entity` is worn | Hidden | Minecraft. The prefab's **Character Movement** does nothing |
| **Replace** | Hidden | The prefab's **Character Movement** |

Left on **Auto**, the prefab would be worn as Replace anyway, by **Play as Player** and by `/es mount` without a way named alike, because it has **Player Input** (an Auto prefab without one is worn as Additive). Setting **Replace** says so outright, whatever components it gets later. The other ways, and what each changes, are on [Vanilla or ES Movement](./vanilla-and-es-movement.md).

## 6. Play It

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-play.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-play.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-play.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> played in the Game view, on <b>This World</b> by a one-block step: a walk, a sprint, up the step, and from the side a crouch-walk that stops at the edge; then <b>Creative</b>, Space twice to take off, and Shift to come down without crouching until the feet touch. The body here wears a blueprint with a clip for each thing the legs do; <code>my_anim</code> plays its walk for all of them (see the tip below).</figcaption>
</figure>

1. Click the **Game** tab. Set the mode to **Play as Player** (it is marked **(Recommended)**: the prefab has **Player Input**) and **Worn As** to **As the Prefab Says**. For a step to jump up and a drop to crouch to, stand by some in your world and set the stage to **This World**: the sandbox is a copy of the world you are in, and you start where you stand. See [Stages](../editor/simulation.md#stages).
2. Press **Play** and click into the picture.

| Do | Key | What happens |
| --- | --- | --- |
| Walk | **W A S D** | The body walks the way the camera looks |
| Sprint | **Ctrl**, or tap **W** twice | Faster, ×1.3. It goes on after you let go of Ctrl, and ends when you stop, run head-on into a wall, or are too hungry: as in Minecraft |
| Jump | **Space** | Up a one-block step |
| Crouch | **Shift** | Slower, lower. Crouch-walk to the edge of a drop and you stop at it |
| See yourself | **F5** | In third person the body turns to face the way it walks |

3. Press **Esc**, and set the game mode list at the left of the Game view's bar to **Creative** (the same setting as **Runtime Settings**, beside the Hierarchy → **Player** → **Game Mode**). Click into the picture again.

| Do | Key | What happens |
| --- | --- | --- |
| Fly | Tap **Space** twice | **Toggle Flight**: the body takes off |
| Up / down | Hold **Space** / **Shift** | **Jump** goes up, **Descend** goes down |
| Land | Come down onto the ground | Touching down ends the flight, as in Minecraft |

4. Press **Stop**. The game mode goes back as it was.

::: tip `my_anim` keeps working
`my_anim`'s **Vanilla Player** Java Update reads where the body went each tick and Minecraft's sneaking, swimming, sprinting and flying flags, and ES writes those flags back every tick, so the blueprint animates the same as it did worn as Skin. `my_anim` itself only stands and walks by `Speed`: crouching, jumping and flying play that same walk until its graph also switches on `Base`, which already says which of them the body is doing, see [Base](../animation/animation-blueprint/java-updates.md#base). To read ES's movement directly instead (speed, direction, **Is Falling**), see [Example: Speed, Direction and Falling](../animation/animation-blueprint/event-graph.md#example-speed-direction-and-falling).
:::

| Something is off | Look at |
| --- | --- |
| Nothing moves, Minecraft walks you as usual | **Worn As** in the Game tab's bar: on **Skin** or **Additive**, Minecraft moves you |
| You cannot move at all | The **Script** component has no script, or an entry has no **Set Movement Input** after it, or its **Fields** are not ticked |
| Your own model shows through the prefab | You are wearing it **Additive**: pick **Replace** |
| No flight in creative | No entry for **Toggle Flight**, or the game mode is not **Creative** |
| You cannot go down while flying or swimming | **Descend** is not ticked on the **Sneak** entry |

## 7. Wear It in Your World

1. **File → Exit**.
2. Run:

```mcfunction
/es mount @s body es:my_character replace
```

The last word can be left out: the root's **Worn As** says **Replace**. To go back to your own model and Minecraft's movement:

```mcfunction
/es unmount @s body
```

`/es status` lists what you wear, and the mover moving you. See [Putting Prefabs into the World](../prefabs/in-the-world.md).

## What You Just Used

| You did | It was | Read more |
| --- | --- | --- |
| Added **Character Movement** | ES's movement: six modes and the rules between them | [Character Movement](./character-movement/index.md) |
| Kept its numbers | A vanilla player's walk, jump and sprint | [Settings](./character-movement/settings.md) |
| Added **Body Shape** | The body's box, per stance | [Body Shape](./character-movement/body-shape.md) |
| Added **Player Input** | A body the keyboard steers, with **Input Context** and **Controller** | [Input](./input/index.md) |
| Used **Default Controls** | The built-in keys and actions | [Input Contexts](./input/input-contexts.md), [Input Actions](./input/input-actions.md) |
| Wrote five **Input Action** entries with **Set Movement Input** | The request: what the body is asked to do each tick | [Input in Scripts](./input/input-in-scripts.md) |
| Sprinted, crouched, flew | Stances and flight | [Jumps and Stances](./character-movement/stances-and-jumps.md) |
| Wore it **Replace** | ES moving the player | [Vanilla or ES Movement](./vanilla-and-es-movement.md) |
| `/es mount`, `/es unmount` | Wearing a prefab in the world | [Putting Prefabs into the World](../prefabs/in-the-world.md#wearing) |

## Next

| Read | For |
| --- | --- |
| [Vanilla or ES Movement](./vanilla-and-es-movement.md) | What stays as in Minecraft now that ES moves you, and what does not |
| [Spring Arm](./camera/spring-arm.md#making-a-shoulder-camera) | A camera over the shoulder for `my_character` |
| [Input](./input/index.md) | Keys and actions of your own |
