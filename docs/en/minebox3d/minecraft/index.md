# Minecraft Integration

The `com.lowdragmc.minebox3d.mc` package puts a Box3D world into every Minecraft level. It streams the level's blocks and entities into that world, steps it with the level's tick, and copies the server's bodies to the clients that can see them.

```mermaid
flowchart TD
    L["Level<br/>(server or client)"] --> LP["LevelPhysics<br/>one per level, per side"]
    LP --> W["PhysicsWorld<br/>bodies, joints, queries"]
    LP --> T["TerrainStreamer<br/>blocks as voxel sections"]
    LP --> E["EntityProxies<br/>entities as kinematic bodies"]
    LP --> S["SyncedBodies<br/>server bodies on the clients"]
    LP --> R["LevelRewind<br/>roll back and run again"]
    T --> W
    E --> W
    S --> W
```

| Object | Get it with | What it does | Page |
| --- | --- | --- | --- |
| `LevelPhysics` | `LevelPhysics.of(level)` | The level's physics on this side; steps it every tick | This page |
| `PhysicsWorld` | `physics.world()` | The Box3D world: bodies, shapes, joints, queries, events | [Physics API](../physics/index.md) |
| `TerrainStreamer` | `physics.terrain()` | Puts the blocks around bodies into the world | [Terrain](./terrain.md) |
| `EntityProxies` | `physics.entities()` | Puts the entities near bodies into the world | [Entities](./entities.md) |
| `SyncedBodies` | `physics.sync()` | Sends synced bodies to clients; holds the replicas there | [Sync](./sync.md) |
| `LevelRewind` | `physics.rewind()` | Rolls bodies back and simulates past ticks again | [Sync](./sync.md#rewind-and-resimulation) |

## LevelPhysics

Every level has its own `LevelPhysics` on each side. In singleplayer the integrated server's level and the client's level have one each. A body made on the server does not appear on the client unless you [sync it](./sync.md).

| Call | Returns |
| --- | --- |
| `LevelPhysics.of(level)` | The level's physics. Made on the first call; `null` when the native library is missing |
| `LevelPhysics.existing(level)` | The level's physics if something already made it, else `null`. Never makes one |
| `LevelPhysics.all()` | Every level's own physics that exists now, both sides |
| `LevelPhysics.create(level, def)` | A [private physics](#private-physics) on the level |

A level has no physics until something calls `of`. Nothing is stepped before that, so a level without bodies costs nothing. On the client, the first synced body that arrives makes the client level's physics.

`of` returns `null` when Box3D could not load on this platform. Check for it and carry on without physics. See [Getting Started](../getting-started.md#when-the-native-library-is-missing).

::: warning The level's thread
`of`, `create` and `addTickListener` run only on the level's thread: the server thread for a `ServerLevel`, the render thread for the client's level. Anywhere else they throw `WrongThreadException`.

The level's own world is an `OWNER_THREAD` world bound to that thread. Every call on it and on its bodies, shapes and joints belongs there too. `existing` and `all` are plain lookups and work anywhere, but what they return follows the same rule. See [Threading](../physics/threading.md).
:::

## A minimal example

A crate made on the server falls onto the real blocks below it, and every player who can see it gets a copy.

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
import org.jetbrains.annotations.Nullable;

public final class Crates {
    public static final String NAME = "mymod:crate";

    /** A one-block crate dropped at {@code at}. On the server thread. */
    @Nullable
    public static Body drop(ServerLevel level, Vec3 at) {
        LevelPhysics physics = LevelPhysics.of(level);
        if (physics == null) {
            return null; // Box3D could not load on this platform
        }
        Body crate = physics.createBody(new BodyDef()
                .type(BodyType.DYNAMIC)
                .position(at.x, at.y, at.z)
                .name(NAME));
        crate.createShape(new ShapeDef().density(500), Geometry.Box.of(0.5f, 0.5f, 0.5f));
        LevelBodies.setSynced(crate, true);
        return crate;
    }
}
```

From a command, `Crates.drop(source.getLevel(), source.getPosition().add(0, 5, 0))` drops one five blocks above the player. Nothing else is needed:

1. A dynamic body needs terrain by default, so the next tick streams in the 16³ sections around it. It falls at `-32` blocks/s² and lands on the blocks, stairs and slabs that are really there. See [Terrain](./terrain.md).
2. Entities within two blocks of it get proxy bodies. A player walking into it pushes it, and it pushes back. See [Entities](./entities.md).
3. `setSynced` sends it to every player whose client has its chunk. Each of those clients holds a kinematic replica that follows the server's crate. The replica keeps the name, so the client can tell crates apart. See [Sync](./sync.md).

MineBox3D does not draw bodies. [Draw it](../getting-started.md#draw-it) in Getting Started shows a renderer for the replicas.

## What a tick does

The server steps each level's physics at the end of that level's tick, after its entities have moved (`LevelTickEvent.Post`). The client steps its level's physics at the end of the client tick (`ClientTickEvent.Post`), and not while the game is paused.

```mermaid
flowchart TD
    A["Level tick ends<br/>(entities have moved)"] --> B["Terrain: block changes applied,<br/>sections streamed, bodies parked"]
    B --> C["Entity proxies made, driven, removed"]
    C --> D["A rewind asked for since the last tick runs"]
    D --> E["Client only: replicas driven<br/>to the server's next state"]
    E --> F["TickListener.beforeSteps"]
    F --> G["stepsPerTick × PhysicsWorld.step<br/>(3 × 1/60 s by default)"]
    G --> H["Bodies push entities<br/>(EntityPushedByBodyEvent)"]
    H --> I["TickListener.afterSteps"]
    I --> J["Rewind records, entities on bodies carried"]
    J --> K["Server only: synced bodies sent"]
```

`tick()` is `prepare()` (terrain to replicas) followed by `step()` (the steps and the pushes), with the listeners and the rest around them. Each tick also starts a new interpolation frame, so `world().events()` and `world().movedBodies()` hold everything the tick's steps did.

While the level's tick is frozen (`/tick freeze`), nothing is read or stepped and no listener is told. `/tick step` runs the steps. Synced bodies are still sent, so a player who arrives during a freeze still sees them.

### TickListener

A `TickListener` runs your code on either side of the steps, on the level's thread. Add it with `addTickListener` and remove it with `removeTickListener`. Listeners are told in the order they were added.

```java
physics.addTickListener(new LevelPhysics.TickListener() {
    @Override
    public void beforeSteps(LevelPhysics p) {
        // the level has been read; the steps are next. 40 N upwards for this tick:
        balloon.applyLinearImpulseToCenter(0, 40f / 20f, 0);
    }

    @Override
    public void afterSteps(LevelPhysics p) {
        // the steps are done, nothing sent yet: read p.world().events() here
    }
});
```

| Method | When |
| --- | --- |
| `beforeSteps(physics)` | After terrain, proxies and replicas, before the first step |
| `afterSteps(physics)` | After the last step, before entities on bodies are carried and before anything is sent |
| `beforeResimTick(physics, tick)` | A past tick is being [simulated again](./sync.md#rewind-and-resimulation): give that tick's inputs again |
| `afterResimTick(physics, tick)` | That past tick's steps are done |

::: warning Forces last one step
Box3D clears forces after every step, and a tick is three steps. A force applied in `beforeSteps` acts on the first step only. For a push that lasts the tick, apply its impulse (force × 1/20 s), or set a velocity or a kinematic target.
:::

A listener that throws is removed, with one entry in the log. The physics and the other listeners go on. Listeners are told by `tick()` only. A private physics stepped with `prepare()` and `step()` does not tell them.

## Settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `settings().stepsPerTick(int)` | `3` | Box3D steps per Minecraft tick. Box3D is tuned for 60 Hz and a tick is 1/20 s |
| `settings().subSteps(int)` | `4` | Sub-steps per step |
| Gravity | `(0, LevelPhysics.GRAVITY, 0)`, `-32` | Blocks/s². Minecraft's own 0.08 blocks per tick² for entities. Change it with `world().setGravity(x, y, z)` |

```java
physics.settings().stepsPerTick(6).subSteps(4); // 120 Hz, for fast or stiff contraptions
```

Each side has its own settings, so set the server's and the client's separately. The terrain and the entity proxies have settings of their own: see [Terrain](./terrain.md#streaming-settings) and [Entities](./entities.md#proxy-settings). `ticks()` counts the ticks stepped so far, and `lastTickMillis()` is how long the last one took.

## Creating bodies

`physics.createBody(def)` is `physics.world().createBody(def)`. Bodies, shapes and joints are the [Physics API](../physics/bodies-and-shapes.md). What changes in a level is what each body asks of it. `LevelBodies` keeps that per body:

| Flag | Default | Page |
| --- | --- | --- |
| `needsTerrain` | Dynamic bodies | [Terrain](./terrain.md#on-demand-streaming) |
| `pushedByEntities` | Dynamic bodies | [Entities](./entities.md#levelbodies-flags) |
| `synced` | Off | [Sync](./sync.md) |
| Ignored entity | None | [Entities](./entities.md#one-ignored-entity-per-body) |

A kinematic or static body brings no terrain and no proxies unless you turn them on.

## Private physics

`LevelPhysics.create(level, def)` makes a physics of your own on the level: a ragdoll's own simulation, an editor preview, a test. The level's terrain and entities come into it as they do into the level's own. Nothing else steps it, and you close it.

```java
LevelPhysics preview = LevelPhysics.create(level, new WorldDef().gravity(0, LevelPhysics.GRAVITY, 0));
if (preview != null) {
    // preview.createBody(...) as usual
    preview.tick();  // once per game tick, on the level's thread
    // ...
    preview.close(); // when you are done with it
}
```

It differs from the level's own in these ways:

- Its gravity is whatever the `WorldDef` says. A plain `new WorldDef()` has Box3D's default, `-10`.
- Its bodies stop against entities as against walls, and do not push them. Turn pushing on with `preview.entities().settings().pushEntities(true)`.
- Entities' own moves do not meet its bodies, and nothing standing on them is carried. That is the level's own physics only.
- It is never synced.
- Its entity proxies are not [force-capped](./entities.md#the-force-cap) unless you set `preview.entities().settings().strength(...)`.

To step it on a worker thread, create it with `new WorldDef().threadMode(ThreadMode.EXCLUSIVE)`. Call `prepare()` on the level's thread, because it reads blocks and entities. Call `step()` on any thread. Do each inside `preview.world().use()`.

::: warning Close it
A private physics still open when its level unloads is closed then, with a warning in the log. Close it yourself when you no longer need it: each one holds one of the 1,024 world slots MineBox3D builds Box3D with.
:::

## Drawing between ticks

Bodies move once per tick, but frames come faster. Each tick begins a new interpolation frame before its steps. `body.renderPosition(partial, out)` and `body.renderRotation(partial, out)` blend from where the body was when the tick began (`partial = 0`) to where it is now (`1`). Pass the frame's partial tick, as Minecraft does for entities: `event.getPartialTick().getGameTimeDeltaPartialTick(false)` in a `RenderLevelStageEvent`.

When a [rewind](./sync.md#rewind-and-resimulation) moves a body that is being drawn, the gap fades out over six frames (0.3 s) rather than jumping. Past 2.5 blocks it jumps.

## Lifetime

| Event | What closes |
| --- | --- |
| The level unloads | Its own physics, and every private physics still open on it (with a warning) |
| The server stops | Every server level's physics |
| The client leaves a world or server | Every client level's physics |

Closing destroys every body, joint, proxy and terrain section in the world. `body.isValid()` is then `false`, so do not keep `Body` references past their level.

::: warning Bodies are not saved
MineBox3D saves nothing. A level that loads again starts with no bodies. If your bodies should outlive a restart, save what you need in your own data (a block entity, `SavedData`) and make them again.
:::

## Collision categories

Box3D's default shape is in every category and accepts every category. So a shape made with a plain `ShapeDef` collides with terrain and entity proxies without any filter. `CollisionCategories` names what terrain and proxies are, so your shapes can leave them out:

| Constant | Bit | What it is |
| --- | --- | --- |
| `CollisionCategories.TERRAIN` | `1L << 1` | Block collision from the terrain streamer |
| `CollisionCategories.ENTITY` | `1L << 2` | Entity proxies |

```java
ShapeDef ghost = new ShapeDef().density(200);
ghost.filter.maskBits = ~CollisionCategories.ENTITY; // entities walk through it; the ground still holds it

long sparks = CollisionCategories.register(ResourceLocation.fromNamespaceAndPath("mymod", "sparks"));
```

A shape that masks out `ENTITY` is also not met by entities' own moves. Bits 0 to 7 are MineBox3D's. `register` hands out the other 56, and gives the same id the same bit for the life of the process. Filters themselves are in [Bodies and Shapes](../physics/bodies-and-shapes.md).

::: tip Bits are per process, categories cross by id
A bit is handed out when an id is first asked for, so the client and the server may give the same id different bits: they asked in another order, or a mod on one side asked at all. A replica's filter is sent with the server's ids and put in the client's bits for the same categories, so register whenever suits you, on either side.
:::

## In this section

- [Terrain](./terrain.md): blocks as voxel terrain, on-demand streaming, block changes and surface materials.
- [Entities](./entities.md): entities as proxy bodies, bodies pushing entities, standing on bodies, and who moves whom.
- [Sync](./sync.md): server bodies on the clients, replicas, prediction and rewind.
- [Debugging](./debugging.md): the client commands, the debug view, counters and logs.

The engine underneath is the [Physics API](../physics/index.md). For costs, see [Performance](../performance.md).
