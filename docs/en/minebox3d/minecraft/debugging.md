# Debugging

MineBox3D has a few client commands to see what the physics sees, counters to measure it, and log entries for what went wrong. A failure stops one level's physics, never the game.

## Client commands

The `/minebox3d` commands are client commands. They run on your own client, need no permission, and work on any server as long as your client has MineBox3D. They act on the **client** level's physics only.

| Command | What it does |
| --- | --- |
| `/minebox3d debug` | Turns the wireframe view on or off |
| `/minebox3d spawn box\|sphere\|capsule [count]` | Throws `count` bodies from your eyes into the client's physics. `count` is 1 to 256, default 1 |
| `/minebox3d clear` | Removes the bodies `spawn` made, and nothing else |
| `/minebox3d stats` | Prints one line of numbers about the client level's physics |

`spawn` makes small dynamic bodies, a 0.6-block box or ball or a one-block capsule, thrown at 6 m/s. They exist only on your client: the server and other players never see them. Like any dynamic body they stream terrain in around them and bring proxies for the entities near them, so they are a quick way to try both.

`stats` prints, in order:

| Field | Meaning |
| --- | --- |
| `bodies (awake)`, `shapes`, `contacts` | Counts in the client level's world |
| `terrain sections (with collision)`, `colliders` | Sections read in, the ones with anything solid, and distinct block colliders |
| `entity proxies` | Proxies in the client's physics |
| `tick ms (last step ms)` | The last physics tick, terrain and proxies included, and its last Box3D step |
| `Box3D memory KB, worlds` | For the whole process: in singleplayer this includes the server's worlds |

When the client level has no physics yet, it says so. When the native library could not load, it says why.

## The debug view

`/minebox3d debug` draws the client level's physics as wireframes, after entities are drawn.

<figure>
<img src="/assets/minebox3d/images/debug-view.webp" alt="Wireframes over a Minecraft scene: green and grey body outlines, cyan entity proxies, and yellow-brown lines on the block faces the bodies touch">
<figcaption>The debug view: bodies in green (awake) or grey (asleep), kinematic and entity proxies in cyan, and the exposed block faces the bodies touch in yellow-brown.</figcaption>
</figure>

| Colour | What |
| --- | --- |
| Green | A dynamic body, awake |
| Grey | A dynamic body, asleep |
| Cyan | A kinematic body, or an entity proxy |
| Yellow-brown | Terrain: the edges of the exposed parts of block faces |

- **It is the client's physics.** You see your client's own bodies, its entity proxies, and the replicas of synced server bodies. Replicas are kinematic, so they are cyan; one a [predictor](./sync.md#client-prediction) simulates is green or grey. Server bodies that are not synced do not appear.
- **Terrain is what contacts see.** The lines outline the exposed faces. Edges where the surface carries on flat are left out, so a flat floor shows as its outline, not as a grid of blocks. Lines are drawn within 24 blocks of the camera and refreshed every 10 frames.
- **Only loaded terrain.** Terrain shows only where the client's physics has loaded it: around client bodies that need terrain. Replicas and proxies need none, so with only synced bodies around little terrain shows. `spawn` a body, or call `terrain().request(...)` on the client's physics, to see an area.
- **Some shapes are partial.** Hulls show their vertices as small crosses. Meshes, height fields and static bodies are not drawn.

## Counters and the profile

The server's physics has no command. Read it from code, on the level's thread:

| Call | Answer |
| --- | --- |
| `physics.lastTickMillis()` | Wall time of the last tick, terrain and proxies included |
| `physics.ticks()` | Ticks stepped so far |
| `world().counters(int[6])` | Fills `[bodies, shapes, contacts, joints, islands, awake contacts]` and returns the last step's time in ms |
| `world().awakeBodyCount()` | Bodies awake now |
| `world().profile(new Profile())` | How long the last step spent in each phase, ms |
| `terrain().sectionCount()` | Sections read in, empty ones included |
| `terrain().loadedLastTick()`, `cellsChangedLastTick()` | Streaming work done by the last update |
| `entities().proxyCount()` | Entity proxies now |
| `rewind().resimulations()` | How many times the physics has run ticks again |

`Profile` holds Box3D's per-phase timings as public fields. `step` is the whole step; `pairs` (broad phase), `collide` (narrow phase) and `solve` (the solver) are where time usually goes. It describes the last step only, and a tick is three of them.

```java
LevelPhysics physics = LevelPhysics.existing(level);
if (physics != null && !physics.isStopped()) {
    int[] counts = new int[6];
    float stepMillis = physics.world().counters(counts);
    Profile profile = physics.world().profile(new Profile());
    LOGGER.info("{}: {} bodies, {} contacts, tick {} ms, last step {} ms (collide {}, solve {})",
            level.dimension().location(), counts[0], counts[2],
            physics.lastTickMillis(), stepMillis, profile.collide, profile.solve);
}
```

See [Performance](../performance.md) for what these numbers usually are, and what drives them.

## Logs

Box3D's own warnings go to the game log, prefixed `Box3D:`. They are collected from any thread and written at the end of each server level tick and each client tick.

MineBox3D's own entries:

| Entry | Meaning |
| --- | --- |
| `the physics of <dimension> failed and stopped` | A tick threw. [That level's physics has stopped](#when-a-tick-throws) |
| `a tick listener of the physics of <dimension> failed and was taken off` | A `TickListener` threw and was removed. The physics goes on |
| `a private physics of <dimension> was still open when the level unloaded; closing it` | A mod forgot to close its [private physics](./index.md#private-physics) |
| `a block collision shape has N boxes, more than 64: using its bounds` | A block's shape is too detailed for one cell. Logged once |
| `a block collision shape was refused (...)` | Box3D would not take a block's shape. It uses its bounds, or no collision |
| `a synced body (<name>) has a <kind> shape, which is not sent to clients` | A synced body has a mesh or height-field shape. Logged once per body |
| `could not build the replica of synced body N` | A client could not make a replica from what it was sent |

## When a tick throws

A level's physics tick runs inside one guard. If anything in it throws, that level's physics **stops**. That includes MineBox3D, Box3D, and your code that the tick calls: an `EntityShapes` or `TerrainMaterials` provider, an `EntityPushedByBodyEvent` listener. Tick listeners are the exception; see the note below.

- One error entry is logged, with the exception: `the physics of <dimension> failed and stopped`.
- `physics.isStopped()` is `true` from then on. It is not stepped, terrain and proxies are not updated, and nothing more is sent to clients, so replicas coast a moment and hold still.
- Entities' moves no longer meet its bodies.
- The level itself keeps ticking, and other levels' physics carry on.

Nothing restarts a stopped physics: `LevelPhysics.of` keeps returning it until its level unloads. Closing it yourself with `close()` also frees the slot, and the next `of` makes a fresh, empty one; every body in the old one is gone.

This keeps a bug from failing the level's tick every tick. It also means a mistake in physics shows up once, in the log, rather than as a crash: check the log when bodies freeze.

::: warning What does not stop it
A `TickListener` that throws is only removed, with its own log entry. A call from the wrong thread throws `WrongThreadException` in the calling code, not in the tick. A step that fails one of Box3D's own internal checks faults the world (`world().isFaulted()`), and the tick that hit it stops the physics as above. See [Threading](../physics/threading.md).
:::

## When Box3D is missing

If the native library could not load, `LevelPhysics.of` returns `null` everywhere and nothing is simulated. `/minebox3d stats` prints the reason, and `NativeLibrary.isLoaded()` and `NativeLibrary.failure()` give it to code. See [Getting Started](../getting-started.md#when-the-native-library-is-missing).

## Related

- [Terrain](./terrain.md): what the yellow-brown lines are.
- [Entities](./entities.md): what the cyan proxies are.
- [Sync](./sync.md): why server bodies show as cyan replicas.
