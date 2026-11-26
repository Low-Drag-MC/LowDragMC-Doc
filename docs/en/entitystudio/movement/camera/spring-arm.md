# Spring Arm

The **Spring Arm** is the arm a third-person camera hangs on: it starts at the body's eyes, points where the player looks, reaches back behind the body, and pulls in rather than let the camera go through a wall. A **Camera** on a child of its object sits at its end. This page builds the shoulder camera for `my_character`, then goes through how the arm is placed, every row, walls, lag and the usual setups.

## Making a Shoulder Camera

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/spring-arm-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/spring-arm-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-setup.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-setup.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The steps below: <code>camera_boom</code> with a <b>Spring Arm</b>, <code>follow_camera</code> with a <b>Camera</b> under it, the preview pinned, then the arm's numbers, the preview following each.</figcaption>
</figure>

On `my_character`, the character [made at the start of this chapter](../first-character.md):

1. In the Hierarchy, right-click the root object (the top row) → **Add Child Object**, and rename it `camera_boom`. Leave its **Position** at 0: the arm then starts where Minecraft's own camera does, at the eyes.
2. Select `camera_boom`, then **Add Component → Spring Arm**.
3. Right-click `camera_boom` → **Add Child Object**, rename it `follow_camera`, and give it **Add Component → Camera**. Selected, it brings up the [Camera Preview](./in-the-editor.md#camera-preview) in a corner of the Scene. Click the preview's pin to keep it up while you select the arm.
4. Back on `camera_boom`, set the Spring Arm's rows:

   | Row | Value | Why |
   | --- | --- | --- |
   | **Target Arm Length** | 3 | A little closer than Minecraft's 4 |
   | **Socket Offset** | (0.6, 0.3, 0) | The end moves 0.6 to the right and 0.3 up: the body is off to the left of the picture |
   | **Rotation Lag** | 10 | The camera trails the mouse slightly. Leave it at 0 if you aim precisely, see [Lag](#lag) |

5. Save, then **Play as Player**. Press **F5** for third person.

::: warning Give the arm an object of its own
Everything under the arm's object hangs at the arm's end. A Spring Arm put on the root object carries the whole model off to the end of the arm. The editor does not stop you.
:::

## How the Arm Is Placed

Every frame, on the game of the player looking through the body, in this order:

```mermaid
flowchart LR
    E[Eyes] --> P[Pivot]
    P --> A[Aim]
    A --> R[Reach back]
    R --> W[Wall test]
    W --> N[End]
    N --> C[Camera]
```

| Step | Made of | In first person |
| --- | --- | --- |
| Eyes | Where Minecraft puts its own camera: the body's eye height, which comes down when it crouches | The same |
| Pivot | The eyes, moved by the arm object's **Position** (turned with the body) and by **Target Offset** (not turned). **Position Lag** eases it | The same: this is where the first-person lens is |
| Aim | Where the player looks, or with **Follow View Rotation** off, where the arm's object points. Each axis can be held by the **Inherit** switches. **Rotation Lag** eases it. In **F5**'s front view, the aim is turned round to look back at the body | The same: the first-person view looks along the aim |
| Reach back | From the pivot, back along the aim by **Target Arm Length**, then across by **Socket Offset**, both times the body's scale | Skipped: the arm folds onto its pivot |
| Wall test | With **Do Collision Test** on, the arm is shortened to where the level is in the way | Skipped |
| End | Where the arm ends up | The pivot |
| Camera | A Camera on a child hangs here, moved and tilted by its own object's **Position** and **Rotation** | The Camera sits on the pivot, looking along the aim; its object's own Position and Rotation do not apply |

## Every Row

<figure>
<img src="/assets/entitystudio/movement/spring-arm-rows.webp" alt="The Spring Arm component of camera_boom in the Inspector: Target Arm Length 3, Socket Offset 0.6, 0.3, 0, Target Offset 0, 0, 0, the five switches on, Rotation Lag 10, Position Lag 0, Lag Max Distance 0">
<figcaption>The <b>Spring Arm</b> of <code>camera_boom</code> with the shoulder camera's values: <b>Target Arm Length</b> 3, <b>Socket Offset</b> (0.6, 0.3, 0), <b>Rotation Lag</b> 10.</figcaption>
</figure>

| Row | Default | Range | What it does | In first person |
| --- | --- | --- | --- | --- |
| **Target Arm Length** | 4 | 0–16 | How far back the arm reaches, in blocks, times the body's scale (a body scaled up reaches further, as Minecraft's own camera does). 4 is Minecraft's third person | Not used |
| **Socket Offset** | (0, 0, 0) | −8–8 each | Where the end sits, in blocks, in the arm's own space: X to the right, Y up, Z further back. It turns with the arm, and the wall test reaches to it. Times the body's scale, as **Target Arm Length** is, so a scaled body keeps the same framing. The over-the-shoulder offset | Not used |
| **Target Offset** | (0, 0, 0) | −8–8 each | Moves where the arm starts, in blocks, without turning with anything: Y is the body's up. Raise the pivot above the head for a high view | Used: moves the first-person lens too |
| **Do Collision Test** | On | | Shortens the arm rather than let the camera go through a wall, as Minecraft's camera does. Off: full length whatever is in the way | Not used |
| **Follow View Rotation** | On | | On: the arm points where the player looks, and the arm object's own rotation is ignored. Off: the arm points down its object's −Z, turned with the body: a fixed angle | Used |
| **Inherit Yaw** | On | | Off: the arm's turn left and right is held at the arm object's own rotation in the prefab, fixed in the world. Neither the view nor the body turns it | Used |
| **Inherit Pitch** | On | | Off: the arm's up-and-down angle is held at the arm object's own. Off while following the view is the top-down camera that swings round with the player | Used |
| **Inherit Roll** | On | | Off: the arm's lean is held at the arm object's own. The view never leans, so while following it, off is how to lean the arm: by the object's **Rotation** Z | Used |
| **Rotation Lag** | 0 | 0–100 | How fast the arm catches up with where the body is looking, per second. 0: at once, welded to the view as Minecraft's camera is. See [Lag](#lag) | Used: the first-person view lags too |
| **Position Lag** | 0 | 0–100 | How fast the pivot catches up with where the body is, per second. 0: at once | Used |
| **Lag Max Distance** | 0 | 0–16 | How far the pivot may fall behind, in blocks. 0: no limit. Only with **Position Lag** set | Used |

## Rules

| Rule | |
| --- | --- |
| A camera hangs on the nearest arm | A Camera uses the running Spring Arm on its own object or the nearest one above it |
| No camera, no view | An arm with no Camera on its object or below it changes nothing about the view. Its children still hang at its end |
| The camera goes on a child | On the arm's own object it works too, but the lens then sits exactly at the end, looking along the arm: it cannot be moved or tilted from there |
| The pivot starts at the eyes | Not at the object. Leaving `camera_boom` at Position 0 is Minecraft's own pivot; moving it moves the pivot, turned with the body, in both perspectives |
| First person folds it | The lens sits on the pivot; the aim, **Target Offset** and both lags still apply. Use **Socket Offset**, not the object's Position, for the shoulder, or the first-person view moves off the eyes too |
| The front view | **F5**'s third view turns the arm round to look back at the body, as Minecraft does with its own camera |
| Bodies follow the view, not the camera | **W** walks toward where the player looks. With the camera's turn held (**Inherit Yaw** off, or a fixed angle), **W** is no longer "up the screen" |

## Walls

| | |
| --- | --- |
| What is tested | The line from the pivot to where the end wants to be, socket offset included, swept the way Minecraft sweeps its own camera: eight rays from the corners of a box a fifth of a block across |
| What stops it | Blocks, by what they look like. Water and other fluids do not, and neither do entities |
| Where it stops | At the nearest hit, measured from the pivot |
| With lag | The test starts from the lagged pivot, so a lagging arm still shortens against the wall it is really behind |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/spring-arm-collision.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/spring-arm-collision.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-collision.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-collision.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The shoulder camera in the game, rows changed on the running copy. The back a block and a half from a wall: the arm holds the camera just behind the head as the view turns. <b>Do Collision Test</b> off: the camera is inside the wall. On again, a walk away, then a flick of the view with <b>Rotation Lag</b> 0, and with 10.</figcaption>
</figure>

## Lag

Both lags close a share of the gap every second, so they ease in rather than move at a fixed speed, and the frame rate does not change how fast they catch up.

| | **Rotation Lag** | **Position Lag** |
| --- | --- | --- |
| What trails | Where the arm points, behind where the player looks | The pivot, behind where the body is |
| Reads as | A heavy, smooth camera | Weight: starting, stopping and landing leave the camera behind for a moment |
| Values | Higher is snappier; around 1 is noticeably heavy | Around 10 is a firm follow, 2 is very loose |
| Turning the camera | Lags | Does not lag: the pivot lags, not the camera |
| Left behind | Turns the short way round | A jump of more than 16 blocks in one frame (a teleport, a respawn, a portal) snaps the pivot to the body |
| Bounded by | | **Lag Max Distance** |

::: warning Rotation Lag and aiming
The game aims from the body, not from the camera. While **Rotation Lag** is catching up, the crosshair and what a click hits point slightly apart. Keep it at 0 for a game about precise aim, or small enough to catch up quickly.
:::

## Recipes

| You want | Set | Notes |
| --- | --- | --- |
| Over the shoulder | **Target Arm Length** 3, **Socket Offset** X 0.6, Y 0.3 | The example above. A negative X is the left shoulder |
| A wider view of the body | **Target Arm Length** 6–8 | Walls pull it in all the more often |
| A high view looking down | **Target Offset** Y 1–2 | The pivot rises without turning with anything |
| Top-down, turning with the player | **Inherit Pitch** off, then tilt `camera_boom` with its **Rotation** X (about −45 to −60), **Target Arm Length** 8–10 | The pitch stays at the object's, the yaw follows the view; in first person the view is held at that pitch too. Watch the Camera Preview while you set the angle <!-- check: sign of Rotation X that tilts the arm down (CameraComponent.lensInTree reads the object's −Z as the look; Rx(−45°) tilts −Z down by the code), confirm in the editor --> |
| One fixed direction in the world | **Follow View Rotation** off and **Inherit Yaw** off; turn `camera_boom` to the angle you want | The camera no longer turns with the mouse or the body. See the last rule above about **W** |
| A camera locked behind the body | **Follow View Rotation** off | Points down `camera_boom`'s −Z and turns with the body, not with the mouse |
| A smooth, weighty follow | **Position Lag** 8–10, **Lag Max Distance** 2 | **Rotation Lag** too if aim does not matter |
| A camera that stays on the eyes in third person | **Target Arm Length** 0 | A Camera with no arm is pulled back by Minecraft in third person, see [Camera](./camera-component.md#no-arm-in-third-person) |

## On Other Games and the Server

The arm is placed live only on the game of the player looking through the body. Everywhere else (the server, other players' games) the end of the arm is where it would be in third person for the body's own view, with no lag and no wall test. That matters only for what you hang under the arm besides the camera: a drone model under `camera_boom` is seen by other players at the unswept end, through walls if the arm reaches into one.

## Next

- [Camera](./camera-component.md): the lens at the end of the arm.
- [In the Editor](./in-the-editor.md): the arm's gizmo, the Camera Preview and the Spring Arm's debugger.
