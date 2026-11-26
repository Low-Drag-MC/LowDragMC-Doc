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
3. Right-click it → **Rename**, name it `my_character`.
4. Double-click it to open it.

A variant is `my_first_entity` plus its own changes: everything on this page changes `my_character` only, and `my_first_entity` stays the Skin version you already have. See [Variants](../prefabs/nested-prefabs.md#variants).

<!-- check: verify before recording: on the variant, adding components to the root and changing the root's Worn As both work; if not, do this page on my_first_entity itself -->

## 2. Add the Movement Components

<!-- media: video, first-character-components, editor, about 30 s: Create Prefab Variant on my_first_entity and rename it my_character; open it and select the root object; Add Component, type movement, double-click Character Movement; type body, double-click Body Shape; type player input, double-click Player Input; the Inspector now shows Character Movement, Body Shape, Player Input, Input Context (its Input Context row reading Default Controls) and Controller -->

1. Select the root object: the top row of the Hierarchy.
2. **Add Component**, type `movement`, double-click **Character Movement** (in **Movement**).
3. **Add Component**, type `body`, double-click **Body Shape** (in **Movement**).
4. **Add Component**, type `player input`, double-click **Player Input** (in **Control**).

**Player Input** brings two more with it: the Inspector now lists five components on the root.

| Component | What it is here | Starts as |
| --- | --- | --- |
| **Character Movement** | Moves the body, in place of Minecraft's movement | A vanilla player: **Walk Speed** 4.317 blocks a second and **Jump Speed** 8.4 (**Character Movement Settings**), **Sprint Multiplier** 1.3 and **Sneak Multiplier** 0.3 (**Stance Settings**). Every number is on [Settings](./character-movement/settings.md) |
| **Body Shape** | The body's box, one per stance | A vanilla player's: **Standing** 0.6 wide and 1.8 high, **Eye Height** 1.62; under **Boxes by Tag**, 1.5 high crouching, 0.6 high swimming, gliding and prone. See [Body Shape](./character-movement/body-shape.md) |
| **Player Input** | Lets the player at the keyboard steer this body | **Orient To Movement (Third Person)** on: in third person the body turns to face the way it walks. See [Turning](./character-movement/turning.md) |
| **Input Context** | Which keys are live while the prefab is worn | **Default Controls**: W A S D, Space, Shift and Ctrl, through Minecraft's own key mappings. See [Input Contexts](./input/input-contexts.md) |
| **Controller** | Where the body is aimed, and the locks that stop it walking or looking | Nothing to set. See [Input](./input/index.md) |

::: warning Player Input alone moves nothing
**Player Input** knows no keys, and **Default Controls** only says which key feeds which action. What an action means is up to a script: with no **Input Action** entry listening, the body is asked for nothing and stands still. The next step writes those entries.
:::

## 3. Write the Controls

<!-- media: video, first-character-script, script editor, about 45 s: Resources, Scripts, Script, Add a New Resource, name my_controls, double-click; right-click the canvas, Add Node, type input action, double-click Input Action; in the Inspector pick Move on its Input Action row; Add Node, Set Movement Input; in the Inspector tick Move under Fields, the title becomes Set Character Input (Move); wire Triggered into it and Value into Move; the other four entries fast-forwarded; Save -->

1. **Resources** → **Scripts** → **Script**. Right-click empty space → **Add a New Resource**, name it `my_controls`, and double-click it: it opens as a tab of its own, empty.
2. Right-click the canvas → **Add Node**, type `input action`, double-click **Input Action** (in **Input**). Select the node; in the Inspector, click its **Input Action** row and pick **Move** (`es_move`). The node's **Value** pin becomes a two-number vector: X forward, Y to the side.
3. Right-click → **Add Node** → **Set Movement Input** (also in **Input**). It is titled **Set Character Input**: it writes the part of the request every character has. Select it; in the Inspector, leave **Input** on **Character Input**, and under **Fields** tick **Move**. It is now **Set Character Input (Move)**, with a **Move** pin.
4. Wire the entry's **Triggered** into **Set Character Input (Move)**, and its **Value** into **Move**.
5. Make the other four the same way, one **Input Action** and one **Set Movement Input** each:

| # | **Input Action** | Wire from | **Fields** ticked | The node reads |
| --- | --- | --- | --- | --- |
| 1 | **Move** (`es_move`) | **Triggered**, and **Value** into **Move** | **Move** | **Set Character Input (Move)** |
| 2 | **Jump** (`es_jump`) | **Triggered** | **Jump** | **Set Character Input (Jump)** |
| 3 | **Sprint** (`es_sprint`) | **Triggered** | **Sprint** | **Set Character Input (Sprint)** |
| 4 | **Sneak** (`es_sneak`) | **Triggered** | **Crouch**, **Descend** | **Set Character Input (Crouch, Descend)** |
| 5 | **Toggle Flight** (`es_toggle_fly`) | **Triggered** | **Toggle Flight** | **Set Character Input (Toggle Flight)** |

6. **Save**.

<!-- media: still, first-character-script-done, the finished my_controls: the five Input Action entries in a column, each wired from Triggered into its Set Character Input node, the Move entry's Value wired into Move -->

| Why | |
| --- | --- |
| **Triggered** | Fires every frame the action is on: while W is held, while Space is held. **Toggle Flight** comes with a trigger of its own, two presses within 0.3 s, so its **Triggered** fires once, on the second press |
| No wire into **Jump**, **Sprint** and the rest | A button field's pin starts ticked. The node runs only while its key is down, and that presses the button for the tick |
| No entry for letting go | The request is built from nothing every tick: a key nobody pressed this tick is up, a push nobody made is zero |
| **Crouch** and **Descend** on one key | **Crouch** crouches on the ground; **Descend** goes down while swimming or flying, as **Jump** goes up there |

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

Left on **Auto**, **Play as Player** would wear this prefab as Replace too, because it has **Player Input**, but `/es mount` without a way named wears an Auto prefab as Additive. Setting **Replace** makes both agree. The other ways, and what each changes, are on [Vanilla or ES Movement](./vanilla-and-es-movement.md).

## 6. Play It

<!-- media: video, first-character-play, editor Game view, Play as Player with Worn As As the Prefab Says, about 35 s: walk; sprint; jump up a one-block step; crouch-walk to the edge of a ledge and stop there; Runtime Settings, Game Mode Creative; double-tap Space and take off; hold Shift and come down until the feet touch and the flight ends -->

1. Click the **Game** tab. Set the mode to **Play as Player** (it is marked **(Recommended)**: the prefab has **Player Input**) and **Worn As** to **As the Prefab Says**.
2. Press **Play** and click into the picture.

| Do | Key | What happens |
| --- | --- | --- |
| Walk | **W A S D** | The body walks the way the camera looks |
| Sprint | **Ctrl**, or tap **W** twice | Faster, ×1.3. It goes on after you let go of Ctrl, and ends when you stop, run head-on into a wall, or are too hungry: as in Minecraft |
| Jump | **Space** | Up a one-block step |
| Crouch | **Shift** | Slower, lower. Crouch-walk to the edge of a drop and you stop at it |
| See yourself | **F5** | In third person the body turns to face the way it walks |

3. Open **Runtime Settings** (beside the Hierarchy) → **Player** → **Game Mode** → **Creative**.

| Do | Key | What happens |
| --- | --- | --- |
| Fly | Tap **Space** twice | **Toggle Flight**: the body takes off |
| Up / down | Hold **Space** / **Shift** | **Jump** goes up, **Descend** goes down |
| Land | Come down onto the ground | Touching down ends the flight, as in Minecraft |

4. Press **Stop**. The game mode goes back as it was.

::: tip `my_anim` keeps working
`my_anim`'s **Vanilla Player** Java Update reads where the body went each tick and Minecraft's sneaking, swimming, sprinting and flying flags, and ES writes those flags back every tick, so the blueprint animates the same as it did worn as Skin. To read ES's movement directly instead (speed, direction, **Is Falling**), see [Example: Speed, Direction and Falling](../animation/animation-blueprint/event-graph.md#example-speed-direction-and-falling).
:::

<!-- check: verify before recording: my_anim with the Vanilla Player Java Update animates walk, sprint, crouch, jump and flight on my_character worn as Replace -->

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
