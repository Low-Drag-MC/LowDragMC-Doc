# Getting Started

This page adds MineBox3D to a mod, drops a crate into the world on the server, and draws it on the client.

## Players

Put the MineBox3D jar in the `mods` folder, next to the mod that uses it. One jar serves every supported platform: Windows x64, Linux x64 and arm64, and macOS on Apple silicon and Intel. It needs nothing else installed.

To check that physics works in a world, open chat and run the client commands:

```text
/minebox3d spawn box 20
/minebox3d debug
/minebox3d clear
```

`spawn` throws bodies from your eyes into the client's own physics, `debug` toggles the wireframe view and `clear` removes them. These bodies exist only on your client. More in [Debugging](minecraft/debugging.md).

## Add the dependency

MineBox3D is published to the LowDragMC Maven repository.

```groovy
repositories {
    maven { url = 'https://maven.firstdark.dev/snapshots' }
}

dependencies {
    implementation "com.lowdragmc.minebox3d:minebox3d-1.21.1:0.4.0"
}
```

Declare the dependency in your `neoforge.mods.toml`, so the game refuses to start without it instead of failing later:

```toml
[[dependencies.yourmod]]
modId = "minebox3d"
type = "required"
versionRange = "[0.4.0,)"
ordering = "NONE"
side = "BOTH"
```

To ship MineBox3D inside your own jar instead, use NeoForge's Jar-in-Jar:

```groovy
dependencies {
    jarJar(implementation("com.lowdragmc.minebox3d:minebox3d-1.21.1")) {
        version {
            strictly '[0.4.0,)'
            prefer '0.4.0'
        }
    }
}
```

::: warning Both sides need it
The server sends its synced bodies to clients over MineBox3D's own network channel. A client without MineBox3D still connects, but sees no synced bodies. A client whose MineBox3D speaks a different version of that channel is refused when it connects, so keep server and client on the same MineBox3D release.
:::

## A first body

Bodies live in a level's `LevelPhysics`, one per level on each side. On the server it steps at the end of every level tick: three steps of 1/60 s, four substeps each. A dynamic body brings the blocks around it into the simulation by itself.

```java
import com.lowdragmc.minebox3d.mc.LevelBodies;
import com.lowdragmc.minebox3d.mc.LevelPhysics;
import com.lowdragmc.minebox3d.physics.Body;
import com.lowdragmc.minebox3d.physics.BodyDef;
import com.lowdragmc.minebox3d.physics.BodyType;
import com.lowdragmc.minebox3d.physics.Geometry;
import com.lowdragmc.minebox3d.physics.ShapeDef;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.phys.Vec3;

public final class Crates {
    /** A crate dropped at {@code at}; call on the server thread. */
    public static Body drop(ServerLevel level, Vec3 at) {
        LevelPhysics physics = LevelPhysics.of(level);
        if (physics == null) {
            return null; // no native library on this platform
        }
        Body crate = physics.createBody(new BodyDef()
                .type(BodyType.DYNAMIC)
                .position(at.x, at.y, at.z));
        crate.createShape(new ShapeDef().density(400).friction(0.6f), Geometry.Box.of(0.4f, 0.4f, 0.4f));
        LevelBodies.setSynced(crate, true); // sent to the clients near it
        return crate;
    }
}
```

Units are Minecraft's: one block is one metre, mass is in kilograms, time in seconds. `Geometry.Box.of` takes half extents, so this crate is 0.8 blocks wide. Gravity is `(0, -32, 0)`, the acceleration vanilla entities fall with.

The body stays until you call `crate.destroy()` or its level unloads.

::: warning Threads
`LevelPhysics.of` and every call on its bodies belong to the level's thread: the server thread for a `ServerLevel`, the render thread for the client's level. Any other thread throws `WrongThreadException`. See [Threading](physics/threading.md).
:::

## Draw it

MineBox3D does not draw bodies; how a crate looks is up to your mod. On the client a synced body arrives as a **replica**: a kinematic body in the client level's `LevelPhysics`, moved to where the server says, a tick at a time. Draw it between ticks with `renderPosition` and `renderRotation`:

```java
import com.lowdragmc.minebox3d.mc.LevelPhysics;
import com.lowdragmc.minebox3d.mc.sync.SyncedBodies;
import com.lowdragmc.minebox3d.physics.Body;
import net.minecraft.client.Minecraft;
import net.neoforged.neoforge.client.event.RenderLevelStageEvent;
import org.joml.Quaternionf;
import org.joml.Vector3d;

static void onRenderLevel(RenderLevelStageEvent event) {
    Minecraft minecraft = Minecraft.getInstance();
    if (event.getStage() != RenderLevelStageEvent.Stage.AFTER_ENTITIES || minecraft.level == null) {
        return;
    }
    LevelPhysics physics = LevelPhysics.existing(minecraft.level);
    if (physics == null) {
        return;
    }
    float partial = event.getPartialTick().getGameTimeDeltaPartialTick(false);
    var camera = event.getCamera().getPosition();
    var pose = event.getPoseStack();
    Vector3d position = new Vector3d();
    Quaternionf rotation = new Quaternionf();
    for (Body body : physics.world().bodies()) {
        if (!SyncedBodies.isReplica(body)) {
            continue;
        }
        body.renderPosition(partial, position);
        body.renderRotation(partial, rotation);
        pose.pushPose();
        pose.translate(position.x - camera.x, position.y - camera.y, position.z - camera.z);
        pose.mulPose(rotation);
        // draw the crate here: a block model, an entity model, a mesh...
        pose.popPose();
    }
}
```

Register it with `NeoForge.EVENT_BUS.addListener(...)` on the client only. A replica's shapes are the server body's shapes, so `body.shapes()` tells a renderer what it is drawing. A mod usually keeps its own id → look table, keyed by `SyncedBodies.networkId(body)`.

## When the native library is missing

On a platform without a native library, or if loading it fails, `LevelPhysics.of` returns `null` and MineBox3D does nothing else. Code that uses it should carry on without physics. `NativeLibrary.failure()` says why loading failed, and the log has a line about it at startup.

## Next

- [Physics API](physics/index.md) for everything a body, shape or joint can do.
- [Terrain](minecraft/terrain.md) for how blocks become collision, and [Entities](minecraft/entities.md) for how entities and bodies meet.
- [Sync](minecraft/sync.md) for what a client sees of the server's bodies.
