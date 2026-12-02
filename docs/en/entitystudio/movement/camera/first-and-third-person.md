# First and Third Person

A Minecraft player changes perspective whenever they like, with **F5**. A prefab can be ready for both: a camera for each perspective, what each of its renderers draws in each, which keys are live in each, and how the body turns. This page gives `my_character` a first-person view of its own body, then goes through each of those parts.

## The Three Views

**F5** cycles through three views. ES groups them in two:

| **F5** | View | Counts as |
| --- | --- | --- |
| Start | Out of the eyes | **First Person** |
| Once | Behind the body | **Third Person** |
| Twice | In front, looking back at it | **Third Person** |

Every setting below that names a perspective (a camera's, a renderer's, an input context's) uses these two. The perspective is the player's own: it lives on their game only and never reaches the server. Spectating another player, you see their prefab as its settings say for your perspective.

## One Prefab, Both Perspectives

Nothing here is needed for a prefab used only in third person: left as they come, the renderers draw in third person and nothing in first person, as Minecraft does with a player's body. For both, `my_character` ends up like this:

```
my_character
└ root object          Character Movement, Body Shape, Player Input, Script
   ├ es_player         Animation Blueprint (my_anim)
   │  ├ body           Skinned Mesh Renderer   First Person: World, Hidden In First Person: head
   │  ├ arms_wide      Skinned Mesh Renderer   First Person: World
   │  └ root
   │     └ … neck
   │          └ head
   │             └ fp_camera   Camera   Perspective: First Person, Anchor: Object
   └ camera_boom       Spring Arm
      └ follow_camera  Camera   Perspective: Any
```

| Part | Only one of it | Per perspective |
| --- | --- | --- |
| Movement, input, body shape, animation | ✔: one Character Movement and one set of settings | Only which way the body faces as it moves, see [Movement and Input](#movement-and-input) |
| Camera | | One for each: `fp_camera` for first person; `follow_camera` serves the rest |
| What is drawn | | Each renderer says, in its **Perspective** group |

A completely different first-person model (a pair of arms with an animation of their own) is one more object under the root, with renderers set to draw only in first person: see [Three Common Setups](#three-common-setups).

## Seeing Your Own Body

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-person-body.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-person-body.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-person-body.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/first-person-body.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> after the steps below, in the game. First person, looking down: the shoulders, arms and legs are drawn, and the head is not in the way. Walking and strafing, the body keeps facing where the view looks. <b>F5</b>: the shoulder camera; <b>F5</b> again: the front view.</figcaption>
</figure>

On `my_character`, after the [shoulder camera](./spring-arm.md#making-a-shoulder-camera):

1. Unfold `es_player` → `root` down to `head`. Right-click `head` → **Add Child Object**, and rename it `fp_camera`.
2. Set its **Position** to (0, 0.25, −0.2): up to the eyes, and a little in front of the face, since the bone's −Z is the way the body faces. <!-- check: these are the first-person example's numbers on another player-sized model. In game (wiki recording move46) they work, but looking 65° down the view is mostly the top of the torso and the shoulders, close up, with the legs only past them; a camera further forward may read better. Confirm in the Camera Preview (First Person) -->
3. **Add Component → Camera**, and set:

   | Row | Value | Why |
   | --- | --- | --- |
   | **Perspective** | **First Person** | Looked through in first person only |
   | **Anchor** | **Object** | Exactly where `fp_camera` is, so the view follows the head as the animation moves it. **Eyes** would add the head's whole height to the eye height |
   | **Minecraft's Hands** | **Items Only** | Minecraft draws what you hold, but not its own arm: the body's arms are yours now |

4. Select `body`. In its **Skinned Mesh Renderer**, unfold **Perspective** and set **First Person** to **World**. Under **Hidden In First Person**, add an entry and drag the `head` row onto it. <!-- check: how a Hidden In First Person entry is filled in the Inspector (drag the head row onto the entry's value box, as Root Bone is filled) -->
5. Select `arms_wide` (or `arms_slim`) and set its **Perspective** → **First Person** to **World** as well. Each renderer has its own **Perspective**: one left at **Hide** is missing from the first-person view.
6. Save, **Play as Player**, and look down.

`follow_camera` stays on **Any**: in first person, `fp_camera` is made for that perspective and comes first; switch `fp_camera` off and the arm folds back onto the eyes.

<figure>
<img src="/assets/entitystudio/movement/first-person-setup.webp" alt="Two Inspectors side by side. Left: fp_camera at Position (0, 0.25, -0.2), its Camera with Perspective First Person, Anchor Object, Minecraft's Hands Items Only. Right: body, its Skinned Mesh Renderer with Perspective unfolded, Third Person Draw, First Person World, and Hidden In First Person listing head">
<figcaption>Left: <code>fp_camera</code> under <code>head</code>, its <b>Camera</b> on <b>First Person</b>, <b>Object</b>, <b>Items Only</b>. Right: <code>body</code>'s <b>Skinned Mesh Renderer</b>, <b>Perspective</b> → <b>First Person</b> <b>World</b>, and <code>head</code> in <b>Hidden In First Person</b>.</figcaption>
</figure>

## A Camera for Each Perspective

| Row | For a first-person camera |
| --- | --- |
| **Perspective** | **First Person**. The body's other camera can stay **Any**, or be **Third Person** |
| **Anchor** | **Object** on a bone. With no Spring Arm, the camera is on the eyes (**Eyes**) or exactly on its object (**Object**) |
| **Follow View Rotation** | On, the default: the position comes from the head, the direction from where the player looks |
| **First Person Field Of View** | The angle of the hands, the held items and the first-person layer. 0 is Minecraft's 70 |
| **Minecraft's Hands** | What Minecraft still draws of its hands, see [Hands and Items](#hands-and-items) |
| **Field Of View** | Separate: the angle of the world. Leave it at 0 for the player's own |

Put the head camera a little in front of the face, not in the middle of the head: from inside the head, looking down shows nothing but the top of the chest from inside the collar. Near a wall, a camera anchored to its object is held a tenth of a block short of it, so a head leaning forward in a swing does not look through it.

::: warning A camera on a bone needs the body drawn
A bone moves only while its body's pose is worked out, and a body nothing draws is not posed every frame. With every renderer of the body on **Hide** in first person, the head stays where it last was and the camera with it. Draw the body in first person (**World** or **First-Person Layer**), or anchor the camera to the eyes instead.
:::

<!-- check: verify in game that a head-bone camera freezes in first person when every renderer is Hide (ESComponentType.FrameVisibility.WHEN_DRAWN skips the frame update while nothing has drawn the body recently) -->

## What Is Drawn

Every component that draws something has a **Perspective** group, beside **Bounds & Culling**: **Skinned Mesh Renderer**, **Mesh Renderer**, **Item Renderer**, **Inventory Renderer**, **Block Renderer** and **World UI**. **Photon FX Player** has its own, shorter one.

| Row | Default | Choices |
| --- | --- | --- |
| **Third Person** | **Draw** | **Draw**, **Hide**. Third person is the player's own body from behind or in front, and every body as others see it. Hide it for something that exists only to be seen from inside, such as first-person arms |
| **First Person** | **Hide** | What it does while the player looks out of the body it is on. **Hide**: not drawn, as Minecraft draws nothing of the body you are in. **World**: drawn where it is, in the level. **First-Person Layer**: drawn where Minecraft draws its hands |

The settings are per component, not per object: a child object does not take its parent's. They change only what this player's game draws. Something hidden still animates, as long as anything else of the body is drawn.

### World or First-Person Layer

| | **World** | **First-Person Layer** |
| --- | --- | --- |
| Where | Where it really is, in the level: your feet when you look down | Where Minecraft draws its hands: after the level, in front of everything |
| Walls | Hidden behind them like anything else | Never: always in front, never through a wall |
| Angle | The world's field of view | The camera's **First Person Field Of View** |
| **F1** (hide the HUD) | Still drawn | Hidden, as Minecraft's hands are |
| Use it for | A body you see when you look down | Arms and held things that must not dip into a wall |

Drawn in the world, the body gets no round shadow and no fire on it. Under a shader pack, its shadow is drawn as the body is drawn in third person: what the others see casts it. Asleep in first person, the body is drawn as in third person, as Minecraft does.

### Hidden In First Person

A row of the **Skinned Mesh Renderer**: bones to shrink away while this mesh is drawn from inside its own body, in first person. Each takes the bones below it with it. The head of a body drawn for first person would otherwise fill the camera. Nothing changes in third person.

::: tip Always hide the head
Drawn with its head, the body is seen from inside it: the camera looks at the inside of the head and the chest.
:::

### Effects

**Photon FX Player**'s **Perspective** has **Third Person** (**Draw**, **Hide**) and **First Person** with only **Hide** and **World**: Photon draws every particle together, in the level, so an effect has no first-person layer. It is hidden in first person by default, as the body is. An effect set to **World** also counts as drawing the body, so the bone it hangs on keeps moving.

### Three Common Setups

| Setup | Renderers | Minecraft's Hands | Animation |
| --- | --- | --- | --- |
| As Minecraft: nothing of the body in first person | All left as they come (**First Person** **Hide**) | **Hands And Items** | The body's pose is not worked out in first person |
| The same body, seen from inside | The body's meshes **World** (or **First-Person Layer**), the head in **Hidden In First Person** | **Items Only** or **None** | The body's own blueprint, the same as in third person |
| A model of its own for first person | The body as Minecraft (**Hide**). A second model under the root, its renderers **Third Person** **Hide** and **First Person** **First-Person Layer** | **None**, or **Items Only** | The arms' own Animation Blueprint |

## Hands and Items

**Minecraft's Hands**, on the camera in charge, says what Minecraft still draws in first person:

| Choice | Minecraft draws | Use it with |
| --- | --- | --- |
| **Hands And Items** | Its arm and what is held, as with no prefab | A body not drawn in first person |
| **Items Only** | What is held, moving as Minecraft moves it while eating, drinking, drawing a bow or blocking. Not its arm | A body you see, with Minecraft's item motions |
| **None** | Nothing | A body that draws its own hands and items |

### Items in the Model's Hands

An **Inventory Renderer** on an object under each hand's grip bone (`grip_r`, `grip_l` in `es_player`) draws what the wearer holds:

| Row | Value | Why |
| --- | --- | --- |
| **Slot** | **Right Hand** / **Left Hand** | Whatever that hand holds: the main or the off hand, as the body is handed. A left-handed player's main item is drawn in the left hand, as Minecraft does |
| **Display Context** | **Held (Automatic)** | Drawn the way Minecraft draws an item held in that hand, the left one mirrored |
| **Perspective** → **First Person** | **Hide**, or **First-Person Layer** | **Hide** when Minecraft draws the items (**Items Only**). **First-Person Layer** with Minecraft's Hands **None**, to see the items in the model's hands, following the hand and the animation |

A held item on a model's hand is drawn the way it is held, in both perspectives: Minecraft's own first-person item motions (eating, the bow drawn back) exist only for the items Minecraft draws itself. To move the model's arms to match, read what the item is doing in the body's Animation Blueprint or a script (node menu → **Items**):

| Function | Answers |
| --- | --- |
| **Is Using Item** | Whether the body is using an item: eating, drinking, drawing a bow or crossbow, holding up a shield or a spyglass |
| **Get Item Use Arm** | Which arm holds the item in use |
| **Get Item Use Animation** | How it is held: eating, drinking, a bow, a raised shield…; **None** when nothing is in use |
| **Get Item Use Ticks**, **Get Item Use Progress** | How long it has been in use, and how far along (a bow's draw, food eaten), 0 to 1 |
| **Is Swinging**, **Get Swinging Arm**, **Get Swing Progress** | Minecraft's arm swing |
| **Get Attack Strength** | How charged the next attack is, 0 to 1 |
| **Get Arm Pose** | How an arm holds what is in its hand, by Minecraft's rules for a player |
| **Is Crossbow Loaded** | Whether the crossbow in an arm's hand is loaded |

## Movement and Input

There is one Character Movement and one set of settings for both perspectives. What follows the perspective:

| Where | Setting | Default | What it does |
| --- | --- | --- | --- |
| **Player Input** | **Orient To Movement (Third Person)** | On | In third person, the body faces the way it travels |
| **Player Input** | **Orient To Movement (First Person)** | Off | In first person, the body faces where the eyes look as it moves, so a body or arms seen from inside stay in front of the camera when stepping sideways. See [Turning](../character-movement/turning.md) |
| **Input Context** | **Live In** | **Any** | The perspectives the context's keys are live in. A context that is not live binds nothing and stops nothing of Minecraft's: a left click bound in a **Third Person** context is Minecraft's again in first person. The server has no perspective and takes only **Any**. See [Input Contexts](../input/input-contexts.md) |
| **Input Action** entry | **Perspective** pin | | The perspective the action fired in, for one handler that does different things in each |
| Script | **Get View Perspective**, **Switch On View Perspective** | | The current perspective. The switch has a way out for each view (**First Person**, **Third Person Back**, **Third Person Front**) and **None**, for a side with no camera: a server |
| **HUD** | **Perspective** | **Any** | Where it shows: a helmet's visor only in first person |

Pressing **F5** changes which contexts are live: an action held down at that moment ends, with **Canceled** or **Completed**.

## Not in ES

| | |
| --- | --- |
| **F5** skipping first person | No: a prefab with no first-person camera is still looked through in first person, at the eyes |
| A crosshair for the shoulder view | Only for abilities: with a camera that turns with the view, the target actors **Wait Target Data** puts up aim at what is under the crosshair, see [Wait Target Data](../../gameplay/targeting.md#wait-target-data). Minecraft's own clicks still aim from the body's eyes, not from the middle of a shoulder camera's picture |
| A first-person layer for effects | No: effects are **Hide** or **World** |

## Next

- [In the Editor](./in-the-editor.md): checking each perspective's camera before playing.
