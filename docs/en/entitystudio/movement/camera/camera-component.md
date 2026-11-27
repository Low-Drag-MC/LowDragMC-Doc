# Camera

The **Camera** component is the lens a player looks through while looking through the body: where it sits, which way it points, how wide it sees, and what the picture looks like. This page says where the lens ends up in each setup, then goes through every row.

## Where the Lens Is

Where the lens sits depends on two things: whether a [Spring Arm](./spring-arm.md) holds it, and the perspective the player is in.

| | Third person | First person |
| --- | --- | --- |
| On an arm (a Spring Arm on its object or an object above it) | At the end of the arm, then moved and tilted by the Camera object's own **Position** and **Rotation** | On the arm's pivot, at the eyes, looking along the arm's aim |
| No arm, **Anchor** **Eyes** | At the eyes, moved by the object's offset in the body, then pulled back 4 blocks by Minecraft itself, see [No Arm in Third Person](#no-arm-in-third-person) | At the eyes, moved by the object's offset in the body. Left where it was made, this is Minecraft's own camera, crouching included |
| No arm, **Anchor** **Object** | Exactly where the object is drawn, then pulled back by Minecraft | Exactly where the object is drawn: on a head bone, wherever the animation puts the head |

With no arm, the lens looks where the player looks (**Follow View Rotation** on), or down its object's −Z (off).

## Every Row

<figure>
<img src="/assets/entitystudio/movement/camera-rows.webp" alt="The Camera component of follow_camera in the Inspector at its defaults, Perspective Any to Hurt Tilt 1">
<figcaption>The <b>Camera</b> of <code>follow_camera</code>, every row at its default.</figcaption>
</figure>

Grouped here by what they do. Every row can also be read and set from a script, see [Scripts, Shakes and Cuts](./scripts-and-shakes.md#camera-and-spring-arm-nodes).

### Which View It Is For

| Row | Default | What it does |
| --- | --- | --- |
| **Perspective** | **Any** | Which perspective this camera is looked through in: **Any**, **First Person**, **Third Person** (the back and the front view). A body can wear one for each, on two objects: the one made for the player's current perspective is used, else one set to **Any**. See [Which Camera Is Used](./index.md#which-camera-is-used) |

### Where It Sits, With No Arm

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Anchor** | **Eyes** | **Eyes**: at Minecraft's eye height, moved by where this object sits in the body. **Object**: exactly where this object is in the body, so a camera on a head bone follows the head as it is animated | On a bone, **Eyes** adds the bone's whole height in the body to the eye height, and the camera ends up far above the head. Use **Object** there. Not read on an arm |
| **Follow View Rotation** | On | On: looks where the player looks. Off: looks down its object's −Z, turned with the body: a fixed shot | Not read on an arm: the arm does the following, and the lens turns with the arm's end. To tilt a camera on an arm, rotate the Camera's object |

A camera anchored to its object can lean out of the body's box in a swing or a lunge. It is kept on the eyes' side of the level: swept from the eyes, it stops a tenth of a block short of a wall.

### The Lens

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Field Of View** | 0 | 0–170 | The vertical angle the camera sees, in degrees. 0: the player's own field of view setting, left alone |
| **Focal Length** | 0 | 0–1000 | The lens's focal length, in millimetres. 0 leaves the angle to **Field Of View**. Set, the angle comes from it and **Film Height**, as with a real lens: longer is narrower. On the default film, 35 is about 23°, 12 about 60° |
| **Film Width** | 24.89 | 1–100 | The film's width, in millimetres. Only read with **Constrain Aspect Ratio** on |
| **Film Height** | 14 | 1–100 | The film's height, in millimetres: what **Focal Length** is measured against, and how much a lens blurs |
| **Constrain Aspect Ratio** | Off | | On: the picture keeps the film's shape whatever the window's: black bars above and below a narrower window, at the sides of a wider one. What is framed between the bars is the same in every window |

### Depth of Field

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Aperture** | 0 | 0–32 | The lens's f-number. 0: the whole picture is sharp. Set, what is nearer or further than **Focus Distance** blurs, the more the smaller the number: 1.4 isolates a face, 8 keeps most of a room sharp |
| **Focus Distance** | 5 | 0.05–512 | How far in front of the lens the picture is sharp, in blocks. Only read while **Aperture** is above 0 |

### First Person

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **First Person Field Of View** | 0 | 0–170 | The angle of what is drawn in front of everything in first person: Minecraft's hands and held items, and whatever the prefab draws in the [first-person layer](./first-and-third-person.md#what-is-drawn). 0 is Minecraft's own 70. Kept apart from **Field Of View**, as Minecraft keeps it: the hands do not widen with the player's setting or with sprinting |
| **Minecraft's Hands** | **Hands And Items** | | What Minecraft still draws of its own hands in first person: **Hands And Items**, **Items Only**, **None**. See [Hands and Items](./first-and-third-person.md#hands-and-items) |

### The View

| Row | Default | Range | What it does |
| --- | --- | --- | --- |
| **Roll** | 0 | −180–180 | How far the view leans, in degrees, on top of where the lens points. Positive leans it right, tipping the horizon counterclockwise. For a banking vehicle, a hit reaction |
| **Pitch Min** | −90 | −90–90 | How far up the view may be aimed. Minecraft's pitch: negative is up, −90 straight up. See [Pitch Limits](#pitch-limits) |
| **Pitch Max** | 90 | −90–90 | How far down. 90 is straight down |
| **Hurt Tilt** | 1 | 0–4 | How much of Minecraft's hurt tilt the view shows when the body is struck, by anything (a blow, a fall), on top of the player's own **Damage Tilt** option. 1 is Minecraft's, 0 none, above 1 harder |

## Which Rows Apply When

| Row | On an arm, third person | On an arm, first person | No arm, third person | No arm, first person |
| --- | --- | --- | --- | --- |
| **Perspective** | ✔ | ✔ | ✔ | ✔ |
| **Anchor** | | | ✔ | ✔ |
| **Follow View Rotation** | | | ✔ | ✔ |
| The object's own Position and Rotation | ✔ (from the arm's end) | | ✔ (offset from the eyes; Rotation only with Follow View Rotation off) | ✔ (the same) |
| The lens rows, depth of field | ✔ | ✔ | ✔ | ✔ |
| **First Person Field Of View**, **Minecraft's Hands** | | ✔ | | ✔ |
| **Roll**, **Hurt Tilt** | ✔ | ✔ | ✔ | ✔ |
| **Pitch Min**, **Pitch Max** | ✔ | ✔ | ✔ | ✔ |

## Field of View

| | |
| --- | --- |
| 0 | Not a value but "no opinion": the field of view is the player's, from their settings. Minecraft's own changes still happen: wider while sprinting, narrower underwater |
| Above 0 | This angle, whatever the player set. It also replaces Minecraft's sprint widening and underwater narrowing, since it replaces the number those make |
| With **Focal Length** set | The angle is the lens's, and **Field Of View** is not read |
| A change | Instant. A script setting it jumps to the new angle |

Use it for a scope, a fixed-angle level, a vehicle. Leave it at 0 for an ordinary character: the field of view is a setting the player owns.

### Black Bars

With **Constrain Aspect Ratio** on, the level is drawn across the whole window and the bars laid over it, so what shows between them is what the film frames. The bars are part of the picture: the hotbar and the rest of the HUD are drawn over them.

| Film | Shape |
| --- | --- |
| 24.89 × 14 (the default) | 16:9 |
| 33.46 × 14 | 2.39:1, widescreen |
| 14 × 14 | Square |

## Depth of Field

A blur over the finished picture: what is off the **Focus Distance** blurs by how far off it is, how wide the lens is open (**Aperture**) and how long the lens is. A longer **Focal Length**, or a narrower **Field Of View**, blurs more at the same Aperture. Minecraft's hands and the HUD are drawn after it and stay sharp.

::: info Shader packs and Fabulous graphics
Under a shader pack, and with **Fabulous!** graphics, the blur is handed to Photon's own depth of field effect instead: it still works, but coarser.
:::

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/camera-lens.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/camera-lens.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/camera-lens.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/camera-lens.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>follow_camera</code>'s lens changed row by row on the running copy, in the game behind the shoulder camera: <b>Field Of View</b> 40, then <b>Focal Length</b> 50, then <b>Constrain Aspect Ratio</b> with <b>Film Width</b> 33.46 (the bars), then <b>Aperture</b> 2.8 and <b>Focus Distance</b> 3: the course 20 to 40 blocks behind blurs, the head stays sharp.</figcaption>
</figure>

## Pitch Limits

**Pitch Min** and **Pitch Max** limit how far up and down the view may be aimed: a vehicle or a mounted gun that may not look straight up.

| | |
| --- | --- |
| Applied to | Turns the prefab makes itself: **Add Control Rotation**, which is what a mouse bound in an input context drives. See [Input in Scripts](../input/input-in-scripts.md) |
| Not applied to | The mouse left to Minecraft (no input context binds it): Minecraft turns the view and these do nothing. **Set Control Rotation**, which points the view outright |
| Wider than ±90 | Does nothing: Minecraft holds the view to ±90 itself |
| Which camera's | The camera in charge in the player's current perspective, so a first-person camera can limit differently from the third-person one |

## No Arm in Third Person

A Camera with no Spring Arm keeps Minecraft's own third person: the view is pulled back 4 blocks (times the body's scale) along the lens and swept against walls by Minecraft, and the front view turned round, as with no prefab at all. Other mods that change that distance still work. A camera added only for its field of view or roll leaves **F5** as it was.

To keep a third-person camera on the eyes instead, hang it on a Spring Arm of **Target Arm Length** 0.

## Hurt Tilt

Minecraft tilts the view of whoever is struck, scaled by the player's **Damage Tilt** option. **Hurt Tilt** scales it once more, for the camera in charge in the player's current perspective: 0 for a boss rider who should not wobble, 2 for a game where hits should be felt. A body with no camera keeps Minecraft's whole tilt.

## Next

- [First and Third Person](./first-and-third-person.md): a camera for each perspective, and what the body draws in each.
- [In the Editor](./in-the-editor.md): seeing what the camera sees before you play.
