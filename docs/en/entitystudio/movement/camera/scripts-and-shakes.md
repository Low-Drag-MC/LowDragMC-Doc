# Scripts, Shakes and Cuts

Scripts can read and change every row of a Camera and a Spring Arm while the game runs: widen the view on a dash, pull the arm in while aiming, switch to another camera. Shakes, fades and blended cuts belong to sequences. Java can do all of it. This page covers the nodes, where they have to run, what only a sequence does, and the Java API.

## Camera and Spring Arm Nodes

<figure>
<img src="/assets/entitystudio/movement/camera-script-nodes.webp" alt="A Script's Add Node list with the Camera folder open: Get and Set entries from Get Perspective to Set Hurt Tilt, then Get Target Arm Length to Set Lag Max Distance; the two Follow View Rotation pairs name their component">
<figcaption>Add Node → <b>Camera</b>: a <b>Get</b> and a <b>Set</b> for every row, the Camera's first, then the Spring Arm's.</figcaption>
</figure>

Every row has a **Get** and a **Set** node, in the node menu under **Camera**: **Set Field Of View**, **Get Target Arm Length**, and so on.

| Pin | |
| --- | --- |
| **Target** | The Camera or Spring Arm component, or an object: the first one of that kind at or below it. Unwired: the script's own object, the same way |
| The value | Set: the new value, with the same editor as the Inspector's row. Get: the value now |

::: warning Two cameras, one unwired Target
Unwired, the Target is the first Camera at or below the script's object, in Hierarchy order. On `my_character`, whose script sits on the root, that is `fp_camera` under the head, not `follow_camera`: `es_player` comes first in the tree. Wire the Target from a **Find Object** with the camera object's name.
:::

Most nodes are named as the Inspector names the row. Three are not:

| Inspector row | Node |
| --- | --- |
| **Film Width** | **Get / Set Sensor Width** |
| **Film Height** | **Get / Set Sensor Height** |
| **Minecraft's Hands** | **Get / Set Vanilla Hands** |

Both components have a **Follow View Rotation**, so its entries name theirs: **Set Follow View Rotation (Camera Component)**, **Set Follow View Rotation (Spring Arm Component)**.

| Component | Rows with nodes |
| --- | --- |
| Camera | Perspective, Anchor, Field Of View, Focal Length, Sensor Width, Sensor Height, Constrain Aspect Ratio, Aperture, Focus Distance, First Person Field Of View, Vanilla Hands, Roll, Pitch Min, Pitch Max, Follow View Rotation, Hurt Tilt |
| Spring Arm | Target Arm Length, Socket Offset, Target Offset, Do Collision Test, Follow View Rotation, Inherit Yaw, Inherit Pitch, Inherit Roll, Rotation Lag, Position Lag, Lag Max Distance |

A change takes effect on the next frame, all at once: there is no easing between the old value and the new.

## Where to Change It

A change is made on the copy of the prefab the script runs on, and nothing about a camera is sent anywhere. Only the player's own game draws their view, so the change has to run there.

| The script runs from | Changes what the player sees |
| --- | --- |
| An **Input Action** entry | Yes: it runs on the game of the player steering the body |
| A **Client RPC** (the server calls it with **Call Client RPC**) | Yes: it runs on the game of the body's player |
| A **Multicast RPC** | Yes, and also on every other game that sees the body, each changing its own copy |
| **Begin Play**, **Tick** | Yes: these run on the server and on every game, each on its own copy |
| A **Server RPC**, anything reacting to a hit or a server event | No: only the server's copy changes, and the server draws nothing |

<!-- check: link the scripting chapter's RPC page (Server RPC, Client RPC, Multicast RPC) once it exists -->

## Example: A Wider View on a Dash

The dash of [Layered Moves](../moves/layered-moves.md) starts from the `my_dash` action's entry, on the player's own game. Add to the same entry:

| Node | Pins |
| --- | --- |
| **Input Action** `my_dash` | Out of **Started** |
| **Find Object** | **Path** `follow_camera` |
| **Set Field Of View** | **Target** ← Find Object's result, **Field Of View** 90 |
| **Delay** | **Duration** 0.2 |
| **Set Field Of View** | **Target** ← the same Find Object, **Field Of View** 0 |

The view jumps to 90° for a fifth of a second, then back to the player's own. While it is 90, Minecraft's own sprint widening is replaced, not added to.

<!-- check: link to the page that finally builds the my_dash entry (layered-moves.md or another movement/moves page), and verify in game that a Delay inside an Input Action entry resumes and resets the field of view -->

## More Recipes

| You want | Do |
| --- | --- |
| Zoom while a key is held | An action with a **Down** trigger: **Started** → **Set Field Of View** 30; **Completed** and **Canceled** → **Set Field Of View** 0 |
| Pull the arm in while aiming | **Set Target Arm Length** 1.5 when aiming starts, back to 3 when it ends |
| Swap shoulders | **Set Socket Offset** with X −0.6, and back to 0.6 |
| Lean the view when hit | The hit is on the server: **Call Client RPC**, and in that **Client RPC** **Set Roll** 8 → **Delay** 0.15 → **Set Roll** 0 |
| Switch to another camera | **Set Enabled** off on the Camera in charge: the next one in line takes over at once, a cut. On again to come back |
| Lock the camera behind the body for a moment | **Set Follow View Rotation** off on the arm (it then points down `camera_boom`'s −Z, turning with the body), then on again |

## What Only a Sequence Does

| | Sequences | Scripts |
| --- | --- | --- |
| Cut to another camera, blending in and out | **Camera Cuts** | No: switching cameras is always a cut |
| Shake the camera, timed with the action | **Camera Shakes** | No node |
| Fade the screen to a colour | **Fade** | No node |
| Hide the HUD while a shot has the view | **Hide HUD**, on the camera cuts | No node |
| A post effect over the picture | **Post Effect** | No node |

A script can play a sequence, so a shake or a cut can still be started from one. See the Sequences chapter. <!-- link: Sequences chapter, when it exists -->

`/es shake` plays the built-in impact shake on your own view; `/es shake 2.5` plays it two and a half times as hard. It needs operator rights, as every `/es` command does.

## Java

### The Camera in Charge

Both components are plain fields, read every frame: set one and the next frame shows it. On the player's game only.

```java
import com.lowdragmc.entitystudio.client.camera.ESCameraDriver;
import com.lowdragmc.entitystudio.runtime.camera.CameraComponent;
import com.lowdragmc.entitystudio.runtime.camera.SpringArmComponent;

// client side: the camera of whatever this player looks through, in their perspective
Entity body = Minecraft.getInstance().getCameraEntity();
CameraComponent camera = CameraComponent.inCharge(body, ESCameraDriver.perspective());
if (camera != null) {
    camera.fov = 90f; // 0 gives the player's own back
    SpringArmComponent arm = camera.arm();
    if (arm != null) {
        arm.targetArmLength = 1.5f;
    }
}
```

| Member | |
| --- | --- |
| `CameraComponent.inCharge(Entity body, ViewPerspective perspective)` | The camera `body` is looked through with in that perspective, by the rules of [Which Camera Is Used](./index.md#which-camera-is-used); `null` for none |
| `ESCameraDriver.perspective()` | The perspective this game looks through: **F5**'s |
| `ESCameraDriver.placedCamera()`, `placedArm()` | The camera and arm the last frame was placed from, or `null` |
| `CameraComponent.arm()` | The Spring Arm the lens hangs on, or `null` |
| Camera fields | `perspective`, `anchor`, `fov`, `focalLength`, `sensorWidth`, `sensorHeight`, `constrainAspectRatio`, `aperture`, `focusDistance`, `firstPersonFov`, `vanillaHands`, `roll`, `pitchMin`, `pitchMax`, `followViewRotation`, `hurtTilt` |
| Spring Arm fields | `targetArmLength`, `socketOffset`, `targetOffset` (`Vector3f`), `doCollisionTest`, `followViewRotation`, `inheritYaw`, `inheritPitch`, `inheritRoll`, `rotationLagSpeed`, `positionLagSpeed`, `lagMaxDistance` |

### Looking Through Another Body

```java
ESCameraDriver.viewThrough(securityCamera); // client side: look through that entity
// ...
ESCameraDriver.restoreView();               // back to the player's own eyes
```

`viewThrough(@Nullable Entity entity)` hands the view to `entity` at once: no blend. The prefab it wears decides the view, its Camera and Spring Arm included; with none, it is Minecraft's view from its eyes. The crosshair and what a click hits follow the view. `null` (or `restoreView()`) goes back to the player.

### Shakes

```java
import com.lowdragmc.entitystudio.runtime.camera.CameraShake;
import com.lowdragmc.entitystudio.runtime.camera.CameraShakes;

// server side: a heavy landing shakes everyone within 12 blocks, fully within 4
CameraShake thud = CameraShake.builder()
        .duration(0.6f)
        .blend(0.02f, 0.4f)
        .frequency(18f)
        .position(0f, 0.08f, 0f)
        .rotation(2.5f, 0.5f, 1f)
        .build();
CameraShakes.playAt(serverLevel, landedAt, thud, 4f, 12f, 1f);
```

| Builder | Default | |
| --- | --- | --- |
| `duration(float seconds)` | 0.5 | How long. A shake with no length is not played |
| `blend(float in, float out)` | 0.05, 0.2 | Seconds to come up to strength, and to die away at the end |
| `frequency(float perSecond)` | 20 | How fast it shakes |
| `pattern(CameraShake.Pattern)` | `NOISE` | `NOISE`: smooth and never the same twice, a rumble. `WAVE`: even swings, an engine |
| `position(float right, float up, float forward)` | 0 | How far, in blocks, along the view's own axes |
| `rotation(float pitch, float yaw, float roll)` | 0 | How far, in degrees |
| `fov(float degrees)` | 0 | How far the field of view opens and closes |

`CameraShake.IMPACT` is the built-in jolt `/es shake` plays (0.45 s).

| To play | |
| --- | --- |
| `CameraShakes.play(ServerPlayer player, CameraShake shake, float scale)` | From the server, on one player's view. A `scale` of 0 or less sends nothing |
| `CameraShakes.playAt(ServerLevel level, Vec3 at, CameraShake shake, float innerRadius, float outerRadius, float scale)` | From the server, on every player near `at`: full within `innerRadius`, fading to nothing at `outerRadius` |
| `ViewOverlays.shake(CameraShake shake, float scale)` | On the player's own game, directly |

A shake is laid over whatever the player looks through, the prefab's camera or Minecraft's, and runs on the game's ticks: it holds while the game is paused.

### Moving the View on Top

`ViewOverlays.add(Overlay)` lays your own offset over the view every frame, after the camera has placed it; `remove(Overlay)` takes it off. An overlay returns `false` once it is over, and is then dropped.

```java
import com.lowdragmc.entitystudio.client.camera.ViewOverlays;

// client side: a recoil kick, the view nudged up and easing back over a quarter second
long start = Util.getMillis();
ViewOverlays.add((partialTicks, dest) -> {
    float t = (Util.getMillis() - start) / 1000f;
    if (t > 0.25f) {
        return false;
    }
    dest.turn(0f, -3f * (1f - t / 0.25f), 0f); // negative pitch is up
    return true;
});
```

| `ViewOffset` | |
| --- | --- |
| `move(float right, float up, float forward)` | Blocks, along the view's own axes |
| `turn(float yaw, float pitch, float roll)` | Degrees: yaw to the right, pitch down, roll leaning right |
| `fov` | Degrees added to the field of view |
| `fovTowards(float target, float weight)` | Moves the field of view toward `target` by `weight` (0 to 1): what to ease a zoom with. Of several overlays, the highest weight wins |

### The Screen

```java
import com.lowdragmc.entitystudio.client.camera.ViewScreen;

// client side: fade to black and hide the HUD, then give both back
ViewScreen.fade(this, 1f, 0x000000);
ViewScreen.hideHud(this, true);
// ...
ViewScreen.release(this);
```

| Member | |
| --- | --- |
| `fade(Object by, float amount, int color)` | Covers the screen with `color` (`0xRRGGBB`) by `amount`, 0 to 1, until `by` changes or releases it. An `amount` of 0 takes it away. Drawn over the HUD too; several are drawn over each other |
| `hideHud(Object by, boolean hidden)` | Hides the HUD, other mods' layers included, while anyone holds it hidden |
| `release(Object by)` | Gives back everything `by` asked for |

`ESCameraDriver`, `ViewOverlays` and `ViewScreen` are client classes: call them from client code only. `CameraShakes` is called on the server.
