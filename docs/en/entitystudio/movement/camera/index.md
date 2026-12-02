# Camera

What a player sees while looking through a body is decided by two components on the prefab it wears: a **Camera**, the lens, and a **Spring Arm**, the arm that holds the lens behind the body. This page says what each setup gives you, which camera is used when a body carries several, and where each part is explained.

## Three Setups

| The prefab has | First person | Third person (**F5**) | Use it for |
| --- | --- | --- | --- |
| No **Camera** | Minecraft's own view | Minecraft's own view | Anything that is happy with the vanilla camera |
| A **Camera** only | At the eyes (or exactly on its object, see [Anchor](./camera-component.md#where-the-lens-is)) | Minecraft's own pull-back: 4 blocks behind, along the lens | Changing the lens only: field of view, roll, letterbox, depth of field. **F5** behaves as before |
| A **Spring Arm**, with a **Camera** on a child of its object | The arm folds away: the lens sits where the arm starts, at the eyes | At the end of the arm: your own follow camera, with its length, shoulder offset, lag and wall test | Characters: an over-the-shoulder view, a top-down view, a heavy follow camera |

Both components are in **Add Component → Rendering**. An object has at most one of each.

## How a Shoulder Camera Is Built

```mermaid
flowchart LR
    B[Body eyes] --> A[camera_boom: Spring Arm]
    A --> E[Arm end]
    E --> C[follow_camera: Camera]
```

<figure>
<img src="/assets/entitystudio/movement/camera-hierarchy.webp" alt="The Hierarchy of my_character: Root, es_player, + camera_boom and follow_camera under it, selected. In the Scene, a line from the body's feet up to a cross at its eyes, then back over its right shoulder to the camera's box and frame, drawn in yellow">
<figcaption><code>camera_boom</code> under the root, <code>follow_camera</code> under it, selected (the <code>+</code> marks an object the variant adds). The Scene draws the arm: from the object up to the eyes, then back to its end, where the camera's frame is.</figcaption>
</figure>

| Object | Component | What it does |
| --- | --- | --- |
| `camera_boom`, a child of the root object | **Spring Arm** | Starts at the body's eyes, points where the player looks, reaches back, and pulls in when a wall is in the way. Everything under its object hangs at its end |
| `follow_camera`, a child of `camera_boom` | **Camera** | The lens, at the end of the arm. Its own Position and Rotation move and tilt the lens from there |

The steps are on [Spring Arm](./spring-arm.md#making-a-shoulder-camera). For a body seen from inside, with a second camera on its head, see [First and Third Person](./first-and-third-person.md).

## Which Camera Is Used

The camera follows whatever the player is looking through: their own body almost always, the player they spectate, or a body a cutscene hands the view to. Of the cameras that body wears:

| Rule | |
| --- | --- |
| Only running ones count | A camera that is switched off, or on an object that is switched off, is skipped. Switching cameras on and off is one way to change shots |
| Made for this perspective first | A camera whose **Perspective** is the player's current one (**First Person** or **Third Person**) wins over one set to **Any**. **Any** serves the perspective that has no camera of its own |
| Several prefabs worn | The one worn to move the body (**Replace** or **Moves Only**) is asked first, then the others in the order they were put on |
| In one prefab | The first in Hierarchy order |
| Two for the same perspective | The first wins and the second is ignored. Nothing but the [debugger](./in-the-editor.md#debugger) says so |
| None at all | The view is Minecraft's |

A camera works however the prefab is worn: on a **Skin**, where Minecraft moves the body, the Spring Arm follows the view all the same.

::: info Only on the player's own game
A camera is never sent over the network. Each player's game places its own view from the body it looks through, and the server has no view at all. Changing a camera from a script changes only the copy that script runs on, see [Scripts, Shakes and Cuts](./scripts-and-shakes.md#where-to-change-it).
:::

## Where It Is Explained

| You want | Read |
| --- | --- |
| A follow camera, over the shoulder, top-down, with lag | [Spring Arm](./spring-arm.md) |
| Field of view, zoom by focal length, black bars, depth of field, roll, pitch limits | [Camera](./camera-component.md) |
| A body you can see from inside, its own first-person camera, hands and items | [First and Third Person](./first-and-third-person.md) |
| To see the camera before playing, and check it while playing | [In the Editor](./in-the-editor.md) |
| To change the camera from a script, shake it, or cut to another | [Scripts, Shakes and Cuts](./scripts-and-shakes.md) |

## Not in ES

| | |
| --- | --- |
| A free orbit camera | No: the arm always follows where the player looks, or where its object points |
| A crosshair for the shoulder view, aiming from the middle of the screen | Only for abilities: with a camera that turns with the view, the target actors **Wait Target Data** puts up aim at what is under the crosshair, see [Wait Target Data](../../gameplay/targeting.md#wait-target-data). Minecraft's own clicks still aim from the body's eyes |
| **F5** skipping first person for a prefab with no first-person camera | No: **F5** always goes through all three views |
| Blending from one camera to another outside a sequence | No: switching cameras is a cut. Blends are a sequence's [Camera Cuts](./scripts-and-shakes.md#what-only-a-sequence-does) |
