# Body Shape

The **Body Shape** component sets the entity's own box: what Minecraft moves through the world, pushes and looks out of. It holds one box for standing and one for each stance, picked by what the body is doing, and where the eyes (and the camera) sit in each.

| | |
| --- | --- |
| Goes on | The object that carries **Character Movement**, or an object below it. The first Body Shape found there is the one used |
| Without **Character Movement** driving the body | Does nothing: the entity keeps its own box |
| Shape | Square from above: **Width** is the depth too. It does not turn with the body's facing. On a body whose up is turned, it stands along that up, see [Platforms, Gravity and Up](./platforms-and-gravity.md) |
| Size in the world | Its numbers times the entity's Minecraft **Scale** attribute |
| Defaults | A vanilla player's figures, so adding it changes nothing about a player |

A long body (a horse, a dragon) cannot have a long box: size it to the trunk and give the rest **Collider**s.

## Adding One

1. Select the object with **Character Movement** (on `my_character`, the root object).
2. **Add Component** → **Body Shape**.
3. Leave the boxes as they are for a player-sized body; change **Standing** for anything else.

<figure>
<img src="/assets/entitystudio/movement/body-shape-inspector.webp" alt="The Body Shape component in the Inspector: Standing, the four Boxes by Tag rows and the rows after them">
<figcaption><b>Body Shape</b> as added: a vanilla player's <b>Standing</b> box, the four <b>Boxes by Tag</b> rows, and the rows after them.</figcaption>
</figure>

## Every Row

| Row | Default | What it does |
| --- | --- | --- |
| **Standing** › **Width** | 0.6 | Blocks across, and deep. 0.05 to 16 |
| **Standing** › **Height** | 1.8 | Blocks from the feet to the top, the whole height. 0.05 to 16. The body needs this much room to wear the box: a lower row for a stance is how it fits under something lower |
| **Standing** › **Eye Height** | 1.62 | Where the eyes, and the camera, sit above the feet. 0 to 16 |
| **Boxes by Tag** | Four rows, see below | The boxes other than standing, each worn while the body's mover holds its tag |
| **Override Step Height** | Off | On: **Step Height** replaces the entity's own step height. Off, a body keeps stepping what it stepped before (a player 0.6) |
| **Step Height** | 0.6 | How high the body steps up without jumping, in blocks, while **Override Step Height** is on. 0 to 4 |
| **Collision Preset** | **Body** | What the box answers when an attack, a trace or an overlap asks the collision layer, and only when no live volume of the body (a hurt box) answers the same question. Walking is untouched by it. Presets are explained with colliders in the combat chapter |
| **Physics Collision** | On | Whether the box meets the world's rigid bodies: crates and ragdolls stop it, carry it and push it. Off, the two pass through each other: what a game does when the character's ragdoll takes over. See [Rigid Bodies](./rigid-bodies.md) |
| **Can Character Step Up On** | **No** | Whether a creature or player may step up onto any part of this body: its colliders, rigid bodies, ragdoll. **No**: no part can be stepped onto, as a character's body should be. **Yes** or **(Owner)**: each part as its own setting says. Only the step: a body that jumps onto it stands on it either way |
| **Dynamic Obstacle** | Off | Whether paths go round the body: the ground under it becomes an obstacle area that follows it |
| **Use Default Obstacle Area** | On | The obstacle's area is the Obstacle area. Off: **Obstacle Area Override** |
| **Obstacle Area Override** | Blank | The area used when the default is not. Blank: no obstacle |

The three navigation rows matter to creatures that find paths, which the AI chapter covers.

## Boxes by Tag

Each row is a box (**Width**, **Height**, **Eye Height**) and **While Holding**: the tag the mover must hold for the body to wear it.

| **While Holding** | Width | Height | Eye Height | Worn while |
| --- | --- | --- | --- | --- |
| `mover.is_gliding` | 0.6 | 0.6 | 0.4 | Gliding |
| `mover.stance.is_swimming` | 0.6 | 0.6 | 0.4 | Swimming flat: sprinting under water, see [Swimming Flat](./stances-and-jumps.md#swimming-flat). Wading or treading water, the body keeps its standing box |
| `mover.stance.is_prone` | 0.6 | 0.6 | 0.4 | Prone |
| `mover.stance.is_crouching` | 0.6 | 1.5 | 1.27 | Crouching |

| Rule | |
| --- | --- |
| The first row wins | The first row, top down, whose tag the mover holds is the box. A crouching body swimming flat wears the swimming box. Drag a row's grip to reorder |
| None held | **Standing** |
| Only the movement's own tags count | A mode's tags, the crouch, prone and swimming stroke the legs hold, and the tags of a running modifier or layered move. A tag added from outside the movement does not count, so the server and the player's game always reach the same box. See [Tags and Events](../moves/tags-and-events.md#the-tags) |
| A new row | **+** adds a copy of **Standing** with no tag. A row with no tag is never worn |
| Growing needs room | Shrinking always happens at once. A bigger box is worn only once it fits: a body crouched under a low ceiling stays crouched, at crouching speed and holding the crouch tag, until there is room to stand. See [Let Go Under a Ceiling](./stances-and-jumps.md#let-go-under-a-ceiling) |
| A body that never crouches | Remove the crouch row: it keeps its standing box while it crouches |
| A mode another mod adds | Add a row for that mode's tag |

The pose the body is drawn in follows the stance separately: crouching draws Minecraft's crouch, prone and swimming flat its swimming pose, gliding its elytra pose. Sleeping and dying keep Minecraft's own box and pose.

For the prone box at work, ducking through a one-block hole, see [Jumps and Stances](./stances-and-jumps.md).

## The Gizmo

The Scene draws the box. Its entry in the Scene's **Gizmos** menu is **Body Shape**, with **Visible** and **Show All**, see [Gizmos](../../editor/scene-view.md#gizmos).

| Selected | Drawn |
| --- | --- |
| The object with the Body Shape | The box in white and a red square at **Eye Height**: the colours **F3 + B** uses in the game |
| A row of **Boxes by Tag**, with the list unfolded | That row's box in white and red, the standing box faint grey behind it |
| Another object, with **Show All** on | The standing box, faint grey |

It is drawn at the prefab's origin, where the entity stands, whichever object the Body Shape is on: the same place the game puts the box.

<figure>
<img src="/assets/entitystudio/movement/body-shape-gizmo.webp" alt="The crouch row of Boxes by Tag picked: the Scene draws its 1.5-high box in white with the red eye square, the standing box faint behind">
<figcaption>The crouch row picked, by a click on the row beside its fields: its 1.5-high box in white with the eye square in red at 1.27, the 1.8-high standing box faint grey behind.</figcaption>
</figure>

In the game, **F3 + B** draws the entity's hitbox, which is this box: watch it shrink as the body crouches.

## Step Height

With **Override Step Height** off, the body steps what the entity steps by itself: a player 0.6. On, the body steps **Step Height**, through Minecraft's Step Height attribute, which reaches the player's game too, so both step alike. Switching the component off gives the entity its own step height back.

## From a Script

| Node | Pins | What it does |
| --- | --- | --- |
| **Set Body Size** | **Tag**, **Width**, **Height**, **Eye Height** | Resizes one box: the row for **Tag**, or **Standing** with no tag |
| **Set Body Width**, **Set Body Height**, **Set Eye Height** | **Tag** and the one number | The same, for one number |
| **Get Body Width**, **Get Body Height**, **Get Eye Height** | **Tag** | The box as set, without the body's scale. 0 for a tag with no row |
| **Get Scaled Body Width**, **Get Scaled Body Height**, **Get Scaled Eye Height** | **Tag** | The box on this body, its **Scale** included |
| **Get / Set Collision Profile Name** | A preset's id, such as `es:body` | The **Collision Preset**. A blank name changes nothing |
| **Get / Set Step Height**, **Get / Set Override Step Height**, **Get / Set Physics Collision**, **Get / Set Can Character Step Up On** | The value | The rows of the same names |

<!-- check: the property nodes' names (Set Step Height, Set Override Step Height, Set Physics Collision, Set Can Character Step Up On) as the node menu shows them -->

| Rule | |
| --- | --- |
| At once, without asking for room | A box the body is wearing changes the moment it is set: grown under a ceiling, the body can end up in the ceiling |
| Rows are the Inspector's | A **Tag** with no row changes nothing |
| Held to the rows' ranges | Sizes 0.05 to 16, eyes 0 to 16, step 0 to 4. A number that is not one (a division by zero) is refused |
| Set it on every copy | Nothing about the box is sent: each copy works out its own. Set it from **Begin Play** or an event every copy hears, never behind **Switch Has Authority**, or the player's game moves in a box the server does not have |

**Physics Collision** set from a script changes only the side the script runs on.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The box does not change when the body crouches | No crouch row; the Body Shape is not on Character Movement's object or below it; the prefab is worn as **Skin**, so Minecraft moves the body |
| The body will not stand up | No room above: it stays crouched or prone, at that speed, and stands as soon as there is room |
| A crouch row never shows while swimming flat | An earlier row (`mover.stance.is_swimming`) wins: rows are read top down |
| The swimming box never shows in water | The body is wading or treading water: it lies flat only sprinting with its head under |
| The box is low in any deep water, the body drawn upright | The row names the mode's tag, `mover.is_swimming`. Pick `mover.stance.is_swimming` |
| A tag added from a script does not change the box | Only the movement's own tags count |
| After **Set Body Size** the player rubber-bands | It ran on the server only. Set it on every copy |
| Adding a Body Shape did not change how high the body steps | **Override Step Height** is off |
| A long creature's box sticks out sideways | The box is square: size it to the trunk, colliders for the rest |
