# Performance

MineBox3D's cost is mostly Box3D's: a step is native code, and the Java side adds a few percent. This page measures a level's typical work: many bodies moving at once, terrain edits, and queries.

| Workload | Cost |
|---|---|
| 2,000 bodies tumbling onto terrain | **6.0 ms** a tick on one thread, 12% of the 50 ms tick |
| One block edit | **0.8 µs** |
| A closest-hit ray cast | **0.83 µs** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/scale.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/scale.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/scale.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>2,000 bodies poured into an 18×18 arena on a server, with the server's physics time per tick in the corner. This pile is denser than the benchmark below, so every body touches more neighbours: 13–17 ms a tick once all are in.</figcaption>
</figure>

## Bodies per tick

Boxes, balls and capsules in equal numbers are dropped in layers over a 96×96 block terrain of rolling hills with slabs and stairs. They fall, hit the ground, roll down the slopes and pile up. Each tick is what a level runs by default: three steps of 1/60 s, four substeps each. The time is the tick's wall time from Java, averaged over 15 s of game time, landing and settling included.

<figure>
<img class="only-light" src="/assets/minebox3d/bench/tick-time-light.svg" alt="Time per Minecraft tick against the number of dynamic bodies, for one, two and four threads">
<img class="only-dark" src="/assets/minebox3d/bench/tick-time-dark.svg" alt="Time per Minecraft tick against the number of dynamic bodies, for one, two and four threads">
<figcaption>Mean time per tick. The cost grows a little faster than the body count, because a bigger pile has more contacts per body.</figcaption>
</figure>

| Bodies | 1 thread | 2 threads | 4 threads | 8 threads | Awake (mean) |
|---:|---:|---:|---:|---:|---:|
| 500 | 1.3 / 3.7 | 0.8 / 2.0 | 0.6 / 1.3 | 1.0 / 1.9 | 347 |
| 1,000 | 2.9 / 7.8 | 1.7 / 4.2 | 1.2 / 2.6 | 1.5 / 2.7 | 742 |
| 2,000 | 6.0 / 15.2 | 3.4 / 8.3 | 2.2 / 4.8 | 2.6 / 5.2 | 1,421 |
| 4,000 | 16.2 / 33.6 | 8.6 / 17.1 | 4.8 / 9.3 | 5.4 / 8.9 | 3,349 |
| 8,000 | 42.9 / 86.3 | 22.4 / 38.2 | 17.6 / 26.5 | 17.1 / 25.9 | 7,761 |

Each cell is the mean / p95 time per tick, in milliseconds. p95 is the slowest twentieth of the ticks: the moments of impact, when every body touches something new.

What this means for a mod:

- **A level's own physics runs on the level's thread**, the first column. A few thousand moving bodies fit easily in a tick; bodies at rest fall asleep and cost almost nothing.
- **Worker threads are for a large private world.** `WorldDef.workerCount` gives one world Box3D's own threads (see [Threading](physics/threading.md)); `LevelPhysics.create(level, def)` takes such a `WorldDef`. Past four threads there is little left to gain at these sizes, and small worlds get slower from the hand-off.
- **The binding is cheap.** Box3D's own step time is 93–97% of the tick on one thread; the rest is reading back the moved bodies for interpolation and events.

## Terrain changes

Terrain is a voxel shape: a section of 16×16×16 blocks is a grid of collider ids, and a block edit changes one cell. Nothing is rebuilt. For comparison, the same section rebuilt as a triangle mesh, one quad per exposed block face and no merging, goes through Box3D's mesh builder.

<figure>
<img class="only-light" src="/assets/minebox3d/bench/terrain-edits-light.svg" alt="Cost of a block edit, a section replacement and a triangle mesh rebuild, on a log scale">
<img class="only-dark" src="/assets/minebox3d/bench/terrain-edits-dark.svg" alt="Cost of a block edit, a section replacement and a triangle mesh rebuild, on a log scale">
<figcaption>Median of 400 runs, log scale.</figcaption>
</figure>

| Terrain change | Median | p95 |
|---|---:|---:|
| Edit one block | 0.8 µs | 3.1 µs |
| Replace a 16×16×16 section | 6.3 µs | 12.1 µs |
| Rebuild it as a triangle mesh (2,156 triangles) | 596 µs | 919 µs |

The grid's share of an explosion that changes a few hundred blocks is a fraction of a millisecond, and putting a newly streamed section into it takes microseconds; reading the section's blocks from the chunk is the larger part. A mesh terrain would also need the seams between sections fixed, which a voxel shape does not have.

## Queries and calls

| Operation | Cost |
|---|---|
| Closest-hit ray cast, 48 m down through terrain with 2,000 bodies on it | 0.83 µs |
| `setTargetTransform` on 1,000 kinematic bodies, one call each | 71 µs (71 ns a body) |

Each call into native code costs tens of nanoseconds, so there is no need to batch calls for speed. `BodyBatch` exists to drive many kinematic bodies with one validated array, not to save time.

## Run it yourself

The benchmark is part of the MineBox3D repository:

```text
./gradlew bench -PbenchCpu="<your CPU>"
python docs/bench/charts.py build/bench/results.json docs/bench
```

The first command writes `build/bench/results.json`; the second draws these charts and writes the tables to `results.md`. `-Pbench=quick` runs a short version. The numbers on this page come from an AMD Ryzen 9 9900X (12 cores, 24 threads) on Windows 11 with OpenJDK 21.

::: info In a real level
A level's tick also streams terrain around moving bodies, moves entity proxies and builds sync payloads. These scale with how many bodies move to new ground or near entities, not with the pile size. `LevelPhysics.lastTickMillis()` gives the whole tick's time on either side, and `/minebox3d stats` shows it for the client's level.
:::
