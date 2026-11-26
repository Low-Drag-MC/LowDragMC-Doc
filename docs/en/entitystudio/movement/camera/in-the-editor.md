# The Camera in the Editor

You can see a prefab's camera before playing: the Scene draws where the arm and the lens will be, and the **Camera Preview** shows what the lens sees. While playing, the debugger says which camera is in charge and what the arm is doing. This page covers all three.

## Gizmos

The Scene's **Gizmos** menu has an entry for each, with its **Visible** and **Show All** switches (see [Scene View](../../editor/scene-view.md#gizmos)). Both are drawn by default for the selected object.

| Entry | Draws |
| --- | --- |
| **Cameras** | The lens: a small box with a nose pointing the way it looks. Selected, also its frustum, at the game's field of view and in the shape of the game window. And what it hangs from: its Spring Arm, or with no arm, Minecraft's own: from the object up to the eyes, then 4 blocks back |
| **Spring Arms** | The arm: from its object up to the eyes it starts from (a cross: the pivot, which is also where a first-person camera on it sits), then back to its end (a smaller cross: where everything under the object hangs) |

The selected one is drawn in yellow, the others in blue. With **Show All** on, clicking a lens or a pivot selects its object.

Both are drawn where the game would put them for a body standing still at the prefab's origin, facing the way the model faces, looking level (or as near level as the camera's [pitch limits](./camera-component.md#pitch-limits) allow). The body's eyes are at its **Body Shape**'s standing eye height, or a player's 1.62 without one.

## Camera Preview

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/camera-preview-overlay.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/camera-preview-overlay.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/camera-preview-overlay.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/camera-preview-overlay.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>follow_camera</code>'s preview moved to the top-left corner, sized and pinned; then <code>fp_camera</code>'s comes up beside it, made for <b>First Person</b>, its footer giving the first-person layer's angle.</figcaption>
</figure>

Select an object with a running **Camera**, and a small window in a corner of the Scene shows what that camera sees in the game. It follows every edit as you make it: the arm's length and offsets, the Camera object's own position and tilt, the roll, the field of view.

| Part | What it shows |
| --- | --- |
| The picture | The game's view for a body standing still at the origin, on a checker floor, in the shape of the game window (black around it where the frame is another shape). The body is drawn as the game draws it in that perspective, each renderer's **Perspective** settings included |
| **Third Person** / **First Person** | For a camera set to **Any**, a button that switches the picture between the two. A camera made for one perspective shows only the word |
| The field of view | `FOV 70° (the player's)` for a camera at 0, else `FOV 90°`. In first person, the first-person layer's angle beside it: `· first-person layer 70°` |
| In place of the picture | `First Person: looked through fp_camera, not this camera`: another camera of the prefab is the one the game uses in this perspective, so this one is never seen there |

In first person, the picture is drawn as the game draws it: what is set to **World** in the level, then what is set to **First-Person Layer** in front of it at the camera's **First Person Field Of View**, with the bones in **Hidden In First Person** shrunk away.

### The Window

| To | Do |
| --- | --- |
| Move it | Drag its title bar (the object's name). It keeps to the nearest corner when the Scene is resized |
| Size it | Drag its edges |
| Fold it to its title | The arrow at the left of the title bar, or double-click the title bar |
| Keep it up while you select something else | The pin at the right of the title bar: lit green while pinned. Click again to let it go |
| Turn previews off | **View → Camera Preview** in the Scene's bar. On by default |

Where you left it and how big are remembered for the next camera you select. The first time, it comes up in the bottom-right corner. The pin is not remembered.

### What the Preview Cannot Show

| | |
| --- | --- |
| The front view | Only third person from behind, and first person |
| **Constrain Aspect Ratio**, depth of field | Neither the bars nor the blur: try them in the game |
| Walls, lag, the mouse | The body stands still and looks level; there is no level to hit |
| Much of a first-person view | Looking level from the eyes, the picture passes over the checker floor, which ends 2 blocks from the body: it is mostly the dark backdrop |
| **Focal Length** in the caption | The picture follows **Focal Length**, but the caption still gives **Field Of View**'s angle (`FOV 70° (the player's)` with Field Of View 0) |
| Effects in first person | Shown whatever their **Perspective** says |
| Minecraft's hands | Not drawn in the first-person picture |

::: warning The camera gizmo is always the third-person one
The **Cameras** gizmo draws every camera where it would be in third person, whatever its **Perspective**. A first-person camera on the head with no arm is drawn 4 blocks behind the head, at the end of Minecraft's own pull-back. Look at it through the Camera Preview, which does show it in first person.
:::

## Trying It in the Game

**Play as Player** (see [Simulation](../../editor/simulation.md#play-as-player)), then **F5** through the three views. To tune a running camera:

| Way | |
| --- | --- |
| The **Runtime** tab | Unfold your body, select `camera_boom` or `follow_camera`, and change its rows. Pick **This Client** at the top of Runtime: the camera is placed on your game, and the server's copy changes nothing you see. The change is lost when the simulation stops |
| Save while it runs | Change the prefab in the Scene and save: the running copy is rebuilt from it at once. See [Changing the Prefab While It Runs](../../editor/simulation.md#changing-the-prefab-while-it-runs) |

<!-- check: verify that changing a running Spring Arm or Camera in the Runtime tab (This Client) changes the view at once -->

## Debugger

The **Camera** and **Spring Arm** components each have a debugger: in the **Runtime** tab (double-click the component), in the `/es debugger` window, and as a line on **F3 + E**. See [Debugger](../../editor/debugger.md). Only the game looking through the body has a view: on anybody else's body, both say `not looked through here — only the client looking through it has a view`, and **F3 + E** says nothing.

<figure><img src="/assets/entitystudio/movement/camera-debugger.webp" alt="Two tabs of the debugger window, one above the other, in third person with the back to a wall. Camera of follow_camera: View, in charge, view target Dev, third person on the arm body > Root > camera_boom; Point of view at -31.15, -57.76, 15.94, yaw -180.0 pitch 15.0 roll -0.0, fov the player's (70); Limits, view pitch 15.0 within [-90.0, 90.0]. Spring Arm of camera_boom: Reach 3.07 → 1.79 blocked; Aim yaw 180.0 pitch 15.0 (rotation lag 10/s); Pivot on the body"><figcaption>The debugger's <b>Camera</b> tab on <code>follow_camera</code> and <b>Spring Arm</b> tab on <code>camera_boom</code>, the back a block and a half from a wall: the arm wanted 3.07 (its 3 with the socket offset) and the wall held it at 1.79.</figcaption></figure>

### The Camera Section

| Line | Means |
| --- | --- |
| `in charge  view target …` | This camera placed the frame, for that body. `(handed the view, or spectated)` when the body is not yours |
| `third person  on the arm camera_boom` | The perspective, and what the lens hangs on. `(folded)` in first person. With no arm: `no arm — at the eyes`, `no arm — on its object`, or `vanilla's own third person pulls it back` |
| **Point of view** | Where the frame was drawn from and its yaw, pitch and roll |
| `fov 90  (the camera's)` / `fov the player's (70)` | The field of view's row, or the player's own setting |
| **Limits** | The view's pitch `within` the camera's limits, or `held at` one; the roll on top of the aim; for a camera with no arm, `follows the view` or `a fixed shot — looks down its object's -Z` |
| `ignored: another camera on this body is in charge — …` | Shown in red: a second camera for the same perspective. Only the first is used |
| `for first person: not used in this perspective` | A camera for the other perspective, waiting for **F5** |
| `for any perspective: this one has its own camera — …` | A camera set to **Any**, while this perspective has one of its own |

### The Spring Arm Section

| Line | Means |
| --- | --- |
| **Reach** `3.00  clear` | How far it wanted to reach, in blocks, and that nothing was in the way |
| **Reach** `3.00 → 1.10  blocked` | The level held it short, at 1.10 |
| **Reach** `(collision test off)`, `folded — first person` | No wall test; or folded onto its pivot |
| **Aim** `yaw … pitch …` | Where it was told to point. With **Rotation Lag**, `→ …  catching up` while it trails |
| **Pivot** `on the body` | Where it starts. With **Position Lag**, `0.42 behind the body`, and `held at the max …` when **Lag Max Distance** holds it |
| `the camera in charge does not hang off this arm — it is not placed` | The view comes from another camera, so this arm is not placed |

On **F3 + E**, the camera gives one line (`in charge  third person on its arm  fov the player's 70`), and the arm its **Reach** line.
