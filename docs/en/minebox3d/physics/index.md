# Physics API

The physics API binds the Box3D engine to Java. It knows nothing of Minecraft: you create a `PhysicsWorld`, add bodies, shapes and joints, step it, and read where everything went. The [Minecraft integration](../minecraft/index.md) is built on it and streams a level's terrain and entities into such a world.

All classes are in `com.lowdragmc.minebox3d.physics`. Vectors and rotations are JOML types: `Vector3d`, `Vector3f`, `Quaternionf`.

## How the API Fits Together

```mermaid
flowchart LR
    WD["WorldDef"] --> W["PhysicsWorld"]
    BD["BodyDef"] --> B["Body"]
    SD["ShapeDef + Geometry"] --> S["Shape"]
    JD["JointDef"] --> J["Joint"]
    W --> B
    B --> S
    W --> J
    J -.->|joins two| B
    W --> Q["Queries"]
    Q --> R["CastResult, CastHits, Overlaps"]
    W --> E["WorldEvents"]
    W --> V["VoxelGrid"]
```

| Object | Role |
| --- | --- |
| `PhysicsWorld` | One Box3D world. Owns the bodies, joints and terrain in it, steps, answers queries and collects events. |
| `Body` | A rigid body: static, kinematic or dynamic. Holds its shapes and the joints it is in. |
| `Shape` | A collider on a body, made of a `Geometry` (sphere, capsule, box, hull, mesh or height field). |
| `Joint` | A constraint between two bodies. There are 13 types. |
| `WorldEvents` | Contacts, hits, sensor overlaps and joint reports gathered from the steps of a frame. |
| `VoxelGrid` | Block terrain cut into 16 × 16 × 16 sections. See [Terrain](../minecraft/terrain.md). |

Every `*Def` class is a reusable definition. A new one holds Box3D's own defaults, and creating an object reads it and keeps nothing.

## Minimal Example

A ground box, a falling crate, and one second of stepping:

```java
try (PhysicsWorld world = PhysicsWorld.create(new WorldDef().gravity(0, -10, 0))) {
    Body ground = world.createBody(new BodyDef()); // static, at the origin
    ground.createShape(new ShapeDef(), Geometry.Box.of(10, 0.5f, 10));

    Body crate = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 4, 0));
    crate.createShape(new ShapeDef().density(500).friction(0.6f), Geometry.Box.of(0.5f, 0.5f, 0.5f));

    for (int tick = 0; tick < 20; tick++) {
        world.beginInterpolationFrame();
        for (int i = 0; i < 3; i++) {
            world.step(1 / 60f, 4); // three steps of 1/60 s make one 20 Hz tick
        }
    }
    Vector3d at = crate.position(new Vector3d()); // y is about 1: resting on the ground
}
```

## Creating and Closing a World

`PhysicsWorld.create(WorldDef)` makes a world. `PhysicsWorld` is `AutoCloseable`: `close()` destroys the world and everything in it (bodies, shapes, joints, pair tables and voxel grids). Handles into a closed world report `isValid() == false`, and calling them throws `IllegalStateException`.

MineBox3D builds Box3D with 1,024 world slots per process. `create` throws `Box3DException` when all of them are taken. A world dropped without `close()` is freed once it is garbage collected, with a warning in the log, and holds its slot until then. Close worlds yourself; see [Threading](./threading.md#closing-and-garbage-collection).

::: warning One thread at a time
A world belongs to the thread that created it, unless its `WorldDef.threadMode` says otherwise. Every call from another thread throws `WrongThreadException`. This includes `close()`. See [Threading](./threading.md).
:::

### Units

MineBox3D keeps Box3D's units: one block is one metre.

| Quantity | Unit |
| --- | --- |
| Length, position | m (one block) |
| Mass | kg |
| Time | s |
| Angle | radians |
| Force, torque | N, N·m |
| Impulse | N·s |

World positions are `double`, because Minecraft coordinates reach 30 million. Box3D is built in double precision, so bodies far from the origin collide as exactly as near it. Offsets in a body's own space, velocities and forces are `float`.

## Stepping

`step(timeStep, subStepCount)` advances the world by `timeStep` seconds, solved in `subStepCount` sub-steps. Keep the time step fixed. By default the [Minecraft integration](../minecraft/index.md) steps each level three times per tick with `step(1 / 60f, 4)`, and the examples on these pages do the same.

`timeStep` must be zero or more and `subStepCount` at least 1. Anything else throws `IllegalArgumentException`.

Box3D calls no Java code during a step. Contacts, sensor overlaps and joint reports are copied out after each step, and you read them from `world.events()`. See [Queries and Events](./queries-and-events.md#world-events).

## World Settings

`WorldDef` is Box3D's `b3WorldDef`. These are the settings most worlds touch:

| Field | Chained setter | Default | Meaning |
| --- | --- | --- | --- |
| `gravityX`, `gravityY`, `gravityZ` | `gravity(x, y, z)` | `(0, -10, 0)` | m/s². Box3D has no up vector of its own. |
| `enableSleep` | `enableSleep(boolean)` | `true` | Bodies at rest fall asleep and cost nothing until woken. |
| `enableContinuous` | `enableContinuous(boolean)` | `true` | Fast dynamic bodies are swept against static ones, so they do not tunnel through. |
| `workerCount` | `workerCount(int)` | `0` | Threads that step this world, the stepping thread included. `0` and `1` mean the stepping thread alone. |
| `threadMode` | `threadMode(ThreadMode)` | `OWNER_THREAD` | How the world is shared between threads. Fixed when the world is made. |

`workerCount` above 1 starts Box3D threads for this one world. It pays off only for a large world. Read [Worker Threads](./threading.md#worker-threads-for-one-big-world) before you raise it.

Other `WorldDef` fields, without chained setters:

| Field | Default | Meaning |
| --- | --- | --- |
| `restitutionThreshold` | `1` m/s | Slower collisions do not bounce. |
| `hitEventThreshold` | `1` m/s | Slower collisions raise no hit events. |
| `contactHertz`, `contactDampingRatio`, `contactSpeed` | `30`, `10`, `3` m/s | How hard contacts push overlapping shapes apart. |
| `maximumLinearSpeed` | `400` m/s | No body moves faster. |
| `staticBodyCapacity`, `dynamicBodyCapacity`, … | `0` | Initial capacities, to avoid growing at run time. |

Several settings can change on a live world: `setGravity`, `enableSleeping`, `enableContinuous`, `setRestitutionThreshold`, `setHitEventThreshold`, `setMaximumLinearSpeed` and `setContactTuning(hertz, dampingRatio, contactSpeed)`.

## Render Interpolation

A body keeps two transforms: where it was when the current frame began, and where it is now. You draw between the two.

1. Call `beginInterpolationFrame()` once per frame you draw between. In Minecraft that is one tick.
2. Step as many times as the frame needs.
3. When rendering, read `renderPosition(partial, out)` and `renderRotation(partial, out)`. `partial = 0` is the start of the frame, `1` is now.

```java
// each tick, on the world's thread
world.beginInterpolationFrame();
for (int i = 0; i < 3; i++) {
    world.step(1 / 60f, 4);
}

// each rendered frame, with Minecraft's partial tick
Vector3d pos = body.renderPosition(partialTick, new Vector3d());
Quaternionf rot = body.renderRotation(partialTick, new Quaternionf());
```

- `position(out)` and `rotation(out)` give where the body is now. They do not call into Box3D.
- A body that did not move in the frame draws still, instead of replaying its last motion.
- `Body.setTransform` is a teleport: the start of the frame jumps with it. `Body.correctTransform` is drawn as motion from where the frame began.
- `movedBodies()`, `bodiesThatFellAsleep()` and `events()` collect what all the frame's steps did. A world that never begins a frame keeps the events of its last step only, and its bodies never update the start of their frame.

## Errors

| What went wrong | What is thrown |
| --- | --- |
| An argument Box3D cannot take: NaN, a negative radius, a rotation that is not a unit quaternion, a minimum above its maximum | `IllegalArgumentException`, before anything reaches Box3D |
| A call from a thread that may not use the world now | `WrongThreadException` |
| A call on a closed world, or on a destroyed body, shape or joint | `IllegalStateException` |
| A Box3D assertion failed during the call, or Box3D could not do it (no free world slot, out of memory, a height field on a dynamic body) | `Box3DException` |
| The native library could not be loaded | `IllegalStateException` from `PhysicsWorld.create` and every definition's constructor |

Box3D's own reaction to a failed assertion is a debugger break, which in a game means the process exits without a stack trace. MineBox3D catches the assertion, lets Box3D finish the call, and throws `Box3DException` with Box3D's condition and source line. Since the Java side checks arguments first, a `Box3DException` means a check is missing or the world was already in a bad state. It is not a recoverable error.

### Faulted Worlds

A `Box3DException` thrown by `step` faults the world. `isFaulted()` turns true, and every later `step` throws `IllegalStateException` with the original exception as its cause.

```java
try {
    world.step(1 / 60f, 4);
} catch (Box3DException e) {
    LOGGER.error("physics failed and stopped", e); // world.isFaulted() is now true
    world.close();
}
```

In a faulted world, destroying a body, shape, joint or pair table only lets go of it on the Java side. Box3D frees them when the world is closed. Queries still reach what was let go, so close a faulted world soon.

::: warning Worker threads
With `workerCount` above 1, an assertion that fails on one of Box3D's own threads is only logged. It does not throw and does not fault the world.
:::

## Loading the Native Library

The MineBox3D mod loads the library when it starts. If loading fails, the mod logs the reason and physics stays disabled. Every definition constructor and `PhysicsWorld.create` also call `NativeLibrary.load()`, so plain Java code such as a JUnit test needs no extra step.

`com.lowdragmc.minebox3d.natives.NativeLibrary`:

| Method | Meaning |
| --- | --- |
| `load()` | Loads the library once per process. After a failure, it throws `IllegalStateException` with the cause every time it is called. |
| `tryLoad()` | Same, but returns `false` instead of throwing. |
| `isLoaded()` | Whether the library is loaded. |
| `failure()` | Why loading failed, or `null`. |
| `platform()` | `<os>-<arch>` as the jar names its folders, for example `windows-x86_64`. |
| `loadedFrom()` | The file that was loaded, or `null`. |

Guard optional physics features with `tryLoad()`:

```java
if (!NativeLibrary.tryLoad()) {
    LOGGER.warn("no physics on {}", NativeLibrary.platform(), NativeLibrary.failure());
    return;
}
```

The release jar carries the library for `windows-x86_64`, `linux-x86_64`, `linux-aarch64`, `macos-x86_64` and `macos-aarch64`. On first use it is copied to `<java.io.tmpdir>/minebox3d/<hash>/` and loaded from there. To load another build, set the system property `minebox3d.native.path` to the library file.

## In This Section

- [Bodies and Shapes](./bodies-and-shapes.md): body types, moving bodies, mass, shapes, geometry, filtering and sensors.
- [Joints](./joints.md): every joint type, the constraint joint and its batch, joint events.
- [Queries and Events](./queries-and-events.md): ray and shape casts, overlaps, box sweeps, character mover planes, world events, explosions and profiling.
- [Threading](./threading.md): thread modes, many worlds on many threads, worker threads, cleanup.

Related pages: [MineBox3D](../index.md), [Getting Started](../getting-started.md), [Minecraft integration](../minecraft/index.md), [Performance](../performance.md).
