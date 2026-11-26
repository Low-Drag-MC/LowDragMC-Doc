# MineBox3D

<VersionBadge version="0.4.0" label="Documents" icon="tag" />

MineBox3D puts rigid-body physics into Minecraft. It binds [Box3D](https://github.com/erincatto/box3d), Erin Catto's 3D physics engine, to Java, and streams the world's blocks and entities in and out of the simulation, so a mod can create bodies that fall, roll, stack, hinge and collide with the world the player sees.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/hero.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/hero.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/hero.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>360 boxes, balls and capsules raining onto stairs, slabs, fences, walls, an anvil and a cauldron. Simulated on the server and synced to the client.</figcaption>
</figure>

MineBox3D is a library: it adds no blocks, items or entities of its own. A mod uses it to make bodies, and decides how to draw them. The bodies in these videos are drawn by a small renderer that only exists for the recordings.

## What it does

- **Box3D from Java.** Bodies, shapes, joints, queries and events through a Java API that checks its arguments before they reach native code and turns Box3D's failed checks into exceptions.
- **The world as terrain.** Each block's real collision boxes, through a voxel shape added to Box3D: block-exact stairs, slabs, fences and walls, no seams between blocks, and a block change applied at once. Ice is slippery and slime is bouncy.
- **Only the terrain that is needed.** Sections of 16×16×16 blocks are streamed in around moving bodies and out again; a body whose chunk unloads is parked until the chunk returns.
- **Entities take part.** Entities near bodies become kinematic bodies that push them; bodies push entities back by mass; entities stand on, ride and step onto bodies.
- **Server-authoritative sync.** A body marked synced is simulated on the server and appears on the clients near it, smoothly interpolated. Optional client prediction and rewind are available.
- **Minecraft coordinates.** Positions are double precision, so bodies keep their fraction of a block out to the world border.
- **Fast.** Thousands of bodies a tick on one thread, block edits in about a microsecond. See [Performance](performance.md).

## How it fits together

```mermaid
flowchart TD
    A["Your mod"] --> B["LevelPhysics<br/>one per level, per side"]
    A --> P["PhysicsWorld<br/>a private world"]
    B --> T["TerrainStreamer<br/>blocks as voxel sections"]
    B --> E["EntityProxies<br/>entities as kinematic bodies"]
    B --> S["SyncedBodies<br/>server bodies on the clients"]
    B --> P
    T --> P
    E --> P
    P --> N["JNI bridge"]
    N --> X["Box3D<br/>with the voxel shape"]
```

| Layer | Package | What it is |
|---|---|---|
| Physics API | `com.lowdragmc.minebox3d.physics` | `PhysicsWorld`, `Body`, `Shape`, joints, queries, events. No Minecraft classes: usable in plain JUnit. |
| Minecraft integration | `com.lowdragmc.minebox3d.mc` | `LevelPhysics` per level, terrain streaming, entity proxies, sync, rewind. |
| Native | `natives/minebox3d/<os>-<arch>/` in the jar | Box3D and the JNI bridge, one library per platform, loaded at startup. |

## Requirements

| Requirement | Supported |
|---|---|
| Minecraft | 1.21.1 |
| Loader | NeoForge 21.1.217 or later |
| Java | 21 |
| Platforms | Windows x64; Linux x64 and arm64 (glibc 2.28 or later); macOS 11 or later on Apple silicon and Intel |

On any other platform the mod still loads, but `LevelPhysics.of` returns `null` and nothing is simulated; see [Getting Started](getting-started.md#when-the-native-library-is-missing).

## Sections

- [Getting Started](getting-started.md): add the dependency and make a first body in a level.
- [Physics API](physics/index.md): worlds, [bodies and shapes](physics/bodies-and-shapes.md), [joints](physics/joints.md), [queries and events](physics/queries-and-events.md), [threading](physics/threading.md).
- [Minecraft Integration](minecraft/index.md): [terrain](minecraft/terrain.md), [entities](minecraft/entities.md), [sync](minecraft/sync.md), [debugging](minecraft/debugging.md).
- [Performance](performance.md): benchmarks and how to run them.

## License

MineBox3D is MIT licensed. The native library contains Box3D (MIT, © Erin Catto) and the MIT-licensed code Box3D bundles. Their notices ship in the jar as `THIRD_PARTY_NOTICES_minebox3d.md`.
