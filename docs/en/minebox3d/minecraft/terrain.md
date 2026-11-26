# Terrain

Every block's collision boxes are collision in the level's physics. They are streamed in around the bodies that need them and out again, and a block change reaches them before the next step. You do not build or update terrain yourself.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/terrain.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/terrain.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/terrain.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>Lanes of stone, blue ice and slime, with a crate pushed and a ball dropped on each. Then bodies tumbling down a staircase, and the <code>/minebox3d debug</code> view of the block faces they touch.</figcaption>
</figure>

## Blocks as voxel terrain

Terrain is not turned into a triangle mesh. MineBox3D ships a fork of Box3D with a **voxel shape**: a grid of 1×1×1 cells, each holding a collider id. Each world has one `VoxelGrid`, reachable as `physics.terrain().grid()`.

```mermaid
flowchart LR
    A["BlockState.getCollisionShape"] --> B["Collider:<br/>up to 64 boxes in the cell<br/>+ a surface material"]
    B --> C["Cell of a 16³ section"]
    C --> D["Exposed parts of box faces"]
    D --> E["Contacts with bodies"]
```

- **One collider per kind of block.** A collider is the block's collision boxes cut to its cell, plus a surface material. Colliders are shared by content: every stone block is the same id.
- **Sections of 16³.** The grid is cut into Minecraft's chunk sections. Each section with anything solid in it is a static body of its own, made and removed by the grid.
- **Only exposed faces collide.** A contact sees only the parts of box faces that no neighbouring box covers. Edges where the surface carries on flat are marked flat. So a floor of blocks is one flat surface, and a crate slides across the seam between two blocks, or between two sections, without catching on it.
- **Inside a block is outside.** A body that ends up inside a block, because a block was placed on it or something pushed it in, is pushed out through the nearest open face.
- **A change is one cell.** Changing a block writes one collider id and rebuilds nothing.

The boxes are Minecraft's own, so shapes are block-exact:

| Block | Collision |
| --- | --- |
| Stairs | Two boxes, as Minecraft gives them. A ball bounces down them step by step, not down a ramp |
| Bottom slab | Top at half a block |
| Fences and walls | 1.5 blocks tall. The upper half belongs to the cell above |
| Anvils, cauldrons, hoppers | Their real boxes. A ball can land inside a cauldron |
| Flowers, tall grass, air | Nothing |

### Modded blocks

There is no separate registry for physics collision. A block collides with bodies as its `getCollisionShape` says, so a modded block with a correct collision shape works as it is.

- Shapes that Minecraft caches per block state are read once per state. Blocks marked `dynamicShape` are read at the block itself: bamboo's random offset, an opening shulker box, a moving piston.
- Shapes are read with no entity in the collision context. Scaffolding has the shape you stand on. Powder snow has no collision.
- A shape of more than 64 boxes in one cell uses its bounding box instead, with one warning in the log.
- A shape Box3D refuses falls back to its bounds, and then to no collision, with a warning. A world holds at most 65,535 distinct colliders.

`physics.terrain().colliders()` is the `BlockColliders` that does this. `collider(level, pos)` and `colliderCount()` are there for inspection; it is not an extension point.

## On-demand streaming

Terrain is loaded only where a body needs it. A body needs terrain when `LevelBodies.needsTerrain(body)` is true: by default every dynamic body, and no kinematic or static body. Set it per body with `LevelBodies.setNeedsTerrain(body, true)`, or `null` to go back to the default.

For each body that needs terrain, every update of the `TerrainStreamer`:

1. **Now.** The sections its bounds overlap, grown by `margin`, are loaded at once, before the step that could drop it through them.
2. **Soon.** The sections it is heading into, its bounds pushed `lookaheadSeconds` along its velocity, are queued. At most `loadBudget` queued sections load per tick.
3. **No longer.** A section no body has wanted for `keepTicks` updates is removed.

A section can only be read once its chunk is loaded. Until then there is nothing there to collide with, and it is asked for again while it is wanted. A body so large or so fast that its box spans more than 4096 sections gets no terrain that tick.

Each side streams its own terrain. A client streams terrain around its own client-side bodies. Replicas of server bodies and entity proxies need none, so a client that only shows synced bodies loads little or no terrain.

### Keeping an area in

`terrain().request(box, ticks)` keeps the sections overlapping an `AABB` in for the next `ticks` updates. Sections not in yet are queued under `loadBudget`, so they arrive over the next ticks, not at once.

```java
TerrainStreamer terrain = physics.terrain();
// an arena a ray or a spawn is about to need, kept in for ten seconds
terrain.request(new AABB(x - 16, y - 4, z - 16, x + 16, y + 12, z + 16), 200);
```

Request an area when something other than a body needs terrain there: a ray or shape cast where no body is yet, a burst of bodies about to be spawned, or the debug view on a client. Queries only see the sections that are loaded.

### Streaming settings

`terrain().settings()` holds one set of settings per world.

| Setting | Default | Meaning |
| --- | --- | --- |
| `margin(float)` | `1.0` | Blocks added around a body's bounds before choosing its sections |
| `lookaheadSeconds(float)` | `0.5` | How far ahead along its velocity a body's sections are prepared |
| `loadBudget(int)` | `32` | Queued sections loaded per tick, beyond the ones bodies already touch |
| `keepTicks(int)` | `40` | Updates a section stays after the last body that wanted it has gone |
| `chunkCheckTicks(int)` | `20` | How often sections whose chunk went without an unload event are dropped; `0` never |

```java
physics.terrain().settings().lookaheadSeconds(1.0f).loadBudget(64); // fast projectiles
```

::: warning The level's thread
`TerrainStreamer` reads chunks, so `update()` and the streaming run on the level's thread. Block changes may come from any thread; they are queued and taken in at the next update.
:::

### Parked bodies

A body that needs terrain and is over a chunk that is not loaded is **parked**: taken out of the simulation, like an entity in a chunk that does not tick, so it does not fall through the missing ground. Every dynamic body jointed to it, joint by joint, is parked with it, so a cart never leaves half of itself behind. When the chunks are back, the bodies carry on from where they were.

- When a chunk unloads, the bodies over it are parked first, and then its sections are removed.
- A body made over a chunk that is not loaded waits parked until the chunk loads.
- `physics.terrain().isParked(body)` and `body.isParked()` say whether it is parked. A parked body's `isEnabled()` is `false`.
- Parking does not touch your own `setEnabled`. A body you disabled stays disabled when it is let back.
- A body that does not need terrain is never parked. `setNeedsTerrain(body, false)` lets a parked body go at the next update.

## Block changes

Every block change in a loaded chunk reaches the terrain, on both sides: players, pistons, explosions, commands, `/fill`, and a client applying the server's updates. MineBox3D hooks `LevelChunk.setBlockState`; NeoForge's block events would see only the changes players make.

- The change is applied at the start of the next physics tick, before any step.
- Bodies touching or resting on a changed cell are woken. A crate on a block that is removed falls.
- When a taller shape such as a fence or wall comes or goes, the cells around it are updated too.
- A block placed into a body pushes the body out through the nearest open face.
- A change in a section that is not loaded is not needed: the section is read fresh when it loads.

Changing a block costs about a microsecond of physics time. See [Performance](../performance.md#terrain-changes).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/edits.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/edits.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/edits.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>A pile of crates on a wooden floor that is removed row by row, a <code>PhysicsWorld.explode</code> in the pile, and a wall of blocks placed through the scattered crates.</figcaption>
</figure>

## Surface materials

Each block gives the bodies on it a surface: friction and restitution, from `TerrainMaterials`. Friction comes from Minecraft's slipperiness, `friction = max(0, 1.5 × (1 − slipperiness))`, so an ordinary block keeps Box3D's usual `0.6`.

| Block | Slipperiness | Box3D friction | Restitution |
| --- | --- | --- | --- |
| Most blocks | `0.6` | `0.6` | `0` |
| Ice, packed ice | `0.98` | `0.03` | `0` |
| Blue ice | `0.989` | about `0.017` | `0` |
| Slime block | `0.8` | `0.3` | `0.8`, so bodies bounce |

Give your own blocks, or vanilla ones, a different surface with `TerrainMaterials.register(block, provider)`. The provider fills a `SurfaceMaterial` that already holds the defaults above:

```java
// in your mod's constructor or common setup, before any level loads
TerrainMaterials.register(Blocks.HONEY_BLOCK, (level, pos, state, out) -> out.friction = 1.5f);
TerrainMaterials.register(MyBlocks.CONVEYOR.get(), (level, pos, state, out) -> out.tangentVelocityX = 3); // m/s along +x
```

A `SurfaceMaterial` also has `rollingResistance`, `userMaterialId` and combine modes; see [Bodies and Shapes](../physics/bodies-and-shapes.md).

::: warning One answer per block state
For every block whose shape Minecraft caches, the provider is asked once per block state in each world, and the answer is reused for every block of that state. Make it depend on the state only, not on the position. Register before levels load: a state already read keeps its surface in worlds that are open.
:::

`register` replaces any provider the block had, including MineBox3D's own for the slime block. A provider of your own for slime must set its restitution itself.

To know which block a body hit, enable hit events on the body's shapes. A `ContactHit` on terrain has `onTerrain()` true, and `cellX`, `cellY`, `cellZ` name the block. See [Queries and Events](../physics/queries-and-events.md).

## Related

- [Entities](./entities.md): entities do not need terrain streamed for them. Minecraft's own collision handles them.
- [Debugging](./debugging.md): the debug view draws the exposed faces in yellow-brown.
- [Physics API](../physics/index.md): queries against terrain, and the voxel grid itself.
