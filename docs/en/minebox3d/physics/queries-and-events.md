# Queries and Events

Queries ask a world what is where: what a ray hits, what a moving shape meets, what overlaps a volume. Events tell you what happened during the steps: shapes that began or stopped touching, hard impacts, sensor overlaps, joints under too much load.

Both run on the thread that may use the world. Box3D calls no Java code during a step: events are copied out after it and read when you are ready.

## Which World

Every query and event on this page is a method of a `PhysicsWorld`, called `world` in the examples. Where it comes from depends on what you are doing:

| You are | `world` is |
| --- | --- |
| Simulating on your own, outside Minecraft or in a test | The world you made, `PhysicsWorld.create(def)`. See [Creating and Closing a World](./index.md#creating-and-closing-a-world). |
| Asking about a Minecraft level | The level's physics world on this side, `LevelPhysics.of(level).world()`. See [Minecraft Integration](../minecraft/index.md). |

```java
// on the level's thread: the server thread for a ServerLevel, the render thread on a client
LevelPhysics physics = LevelPhysics.of(player.level()); // null where the native library could not load
if (physics != null) {
    PhysicsWorld world = physics.world();
    Vec3 eye = player.getEyePosition(), look = player.getLookAngle();
    CastResult hit = new CastResult();
    if (world.castRayClosest(eye.x, eye.y, eye.z, (float) look.x * 20, (float) look.y * 20, (float) look.z * 20,
            QueryFilter.ALL, hit)) {
        // a body, a block or an entity's proxy, 20 m along the look
    }
}
```

A level's world holds only what MineBox3D has put in it:

- **Each side has its own.** The server's holds the bodies the server made. A client's holds the replicas of the synced bodies it was sent, and the client's own bodies.
- **Blocks only where terrain is loaded:** around bodies that need terrain, and where `terrain().request` asked. A ray far from every body passes through the blocks. See [Terrain](../minecraft/terrain.md#on-demand-streaming). For blocks alone, use Minecraft's `level.clip`.
- **Entities only near bodies,** as proxies. See [Entities](../minecraft/entities.md). `QueryFilter.only(~CollisionCategories.ENTITY)` leaves them out.

## Result Objects

Queries write into result objects that you create once and pass in again. They grow to fit and then allocate nothing.

| Class | Filled by | Holds |
| --- | --- | --- |
| `CastResult` | `castRayClosest`, `castShapeClosest`, `Body.castRay`, `Body.castShape`, `Shape.castShape` | The closest hit, if any. |
| `CastHits` | `castRay`, `castShape` | Every hit, closest first, one per shape. |
| `Overlaps` | `overlapShape`, `overlapAABB`, `Shape.sensorOverlaps` | The shapes found. |
| `BoxSweep` | `sweepBox` | Where a swept box first touched, or how to get out of what it started in. |
| `MoverPlanes` | `collideMover` | The collision planes around a capsule. |
| `ContactPoints` | `Body.contactPoints` | Where a body touches things. |

- Results are read by index: `hits.normal(i, out)`, `hits.shape(i)`. An index out of range throws `IndexOutOfBoundsException`. So do the accessors of a `CastResult` without a hit; check the returned `boolean` or `hasHit()` first.
- A result is valid until it is filled again. Keep one per use, and do not share one between threads.
- `shape(i)` is `null` on voxel terrain, which has no `Shape`, and for a shape destroyed since. On terrain, `isTerrain(i)` is true and `cell(i, out)` gives the block cell.
- `CastHit` is an immutable record of one hit. `CastResult.toHit()` and `CastHits.toHit(i)` copy a hit into one. The allocating overloads, which return a `CastHit` or `null`, are the convenient form for code that does not run every tick.

## Query Filter

Every world query takes a `QueryFilter(categoryBits, maskBits)`. It sees a shape when the shape's category is in the query's mask and the query's category is in the shape's mask. This is the shape side of the same rule as [collision filtering](./bodies-and-shapes.md#collision-filtering).

| Filter | Sees |
| --- | --- |
| `QueryFilter.ALL` | Every shape, except one whose category or mask is zero. |
| `QueryFilter.only(maskBits)` | Shapes in one of the categories of `maskBits`. |
| `new QueryFilter(categoryBits, maskBits)` | A query that is itself in `categoryBits`, for shapes whose mask leaves some categories out. |

Ray casts, shape casts and overlap queries include sensor shapes. Disabled bodies are not seen.

## Ray Casts

```java
CastResult hit = new CastResult(); // keep it and pass it in again
// from the eye, 20 m along the look direction: the translation is the whole ray, not a unit vector
if (world.castRayClosest(eye.x, eye.y, eye.z, look.x * 20, look.y * 20, look.z * 20, QueryFilter.ALL, hit)) {
    Vector3d point = hit.point(new Vector3d());
    Vector3f normal = hit.normal(new Vector3f());
    Body body = hit.body(); // null on voxel terrain
}
```

- The ray goes from the origin (`double`) along the translation (`float`). `fraction()` is how far along, 0 to 1.
- `castRayClosest` ignores a shape the ray starts inside or on.
- `castRay(…, CastHits out)` finds every shape along the ray, closest first, one hit per shape. It returns the count. A section of voxel terrain counts as one shape.

```java
CastHits hits = new CastHits();
int count = world.castRay(ox, oy, oz, tx, ty, tz, QueryFilter.ALL, hits);
for (int i = 0; i < count; i++) {
    if (hits.isTerrain(i)) {
        // a block at (hits.cellX(i), hits.cellY(i), hits.cellZ(i))
    }
}
```

## Shape Casts

A shape cast moves a convex `Geometry` along a translation and reports what it meets.

```java
Geometry ball = new Geometry.Sphere(0, 0, 0, 0.25f);
CastResult hit = new CastResult();
boolean met = world.castShapeClosest(ball, x, y, z, new Quaternionf(), 0, -5, 0, QueryFilter.ALL, hit);
```

- The query shape is placed at `(x, y, z)`, turned by the rotation, and moved by the translation. An overload without the rotation casts it unturned.
- Only spheres, capsules, boxes and hulls can be cast. A mesh or a height field throws `IllegalArgumentException`.
- Unlike a ray, a shape that already touches something at the start hits it at fraction 0.
- The cast stops up to a linear slop (5 mm) short of the surface. For exact contact, use [`sweepBox`](#box-sweeps).
- Voxel terrain is hit only on the open side of a block face.
- `castShape(…, CastHits out)` reports every shape met, closest first, one hit per shape.
- The overload with a `long tag` passes through the bodies whose `ignoredTag` is that tag; see [Body Tags](./bodies-and-shapes.md#body-tags).

## Overlaps

```java
Overlaps found = new Overlaps();
int count = world.overlapShape(new Geometry.Sphere(0, 0, 0, 3), x, y, z, QueryFilter.ALL, found);
for (int i = 0; i < count; i++) {
    Body body = found.body(i); // null for voxel terrain
    if (body != null && body.type() == BodyType.DYNAMIC) {
        // ...
    }
}
```

| Method | Precision |
| --- | --- |
| `overlapShape(geometry, x, y, z, [rotation,] filter, out)` | Exact. Convex geometry only. Voxel terrain counts as its sections. |
| `overlapAABB(minX, minY, minZ, maxX, maxY, maxZ, filter, out)` | Box3D's broad phase: the shapes whose bounds may overlap the box. Cheap, but a shape found may not touch the box at all. Use it to find candidates for a precise query. |

`overlapAABB` throws `IllegalArgumentException` when a minimum is above its maximum. Broad-phase bounds are fattened and kept in `float`, so far from the origin they are coarse.

## Box Sweeps

`sweepBox` sweeps a turned box exactly, for a character mover that keeps its box touching what it stands on.

```java
BoxSweep sweep = new BoxSweep();
boolean hit = world.sweepBox(
        x, y, z, new Quaternionf(), // the box's middle and rotation
        0.3f, 0.9f, 0.3f,           // half sizes
        dx, dy, dz,                 // the move
        QueryFilter.ALL,
        true,                       // ignoreExits: a shape the box starts in and moves out of is not met
        null,                       // ignore: a body not met at all, such as the platform carrying the box
        sweep);
if (hit) {
    double fraction = sweep.fraction();
    Vector3f normal = sweep.normal(new Vector3f()); // out of the shape, towards the box
}
```

Unlike `castShapeClosest`, the box stops where it touches, not a slop short. Touching is not a hit unless the box moves into the surface. A box that starts inside a shape reports `startPenetrating()`, with `normal` and `depth()` telling the shortest way out. Each shape is measured in its body's frame, so the result is as exact far from the origin as near it.

::: warning What a sweep meets
`sweepBox` meets boxes, hulls, spheres, capsules, meshes and height fields. It does not meet voxel terrain or sensors.
:::

An overload with a `long tag` before the result passes through bodies whose `ignoredTag` is that tag.

## Character Mover Planes

`collideMover` returns the collision planes around a capsule, Box3D's character mover query:

```java
MoverPlanes planes = new MoverPlanes();
// a capsule at (x, y, z) with ends 0.3 m and 1.5 m above it, radius 0.3 m
int count = world.collideMover(x, y, z, 0, 0.3f, 0, 0, 1.5f, 0, 0.3f, QueryFilter.ALL, planes);
Vector3f normal = new Vector3f();
for (int i = 0; i < count; i++) {
    planes.normal(i, normal);
    float offset = planes.offset(i); // along the normal, relative to (x, y, z)
}
```

The capsule's ends are relative to the origin. Each plane has a normal, an offset and a point, both relative to the origin, plus the shape or terrain cell it comes from. Turning the planes into a move is up to your code.

## Queries on One Body or Shape

| Method | Answers |
| --- | --- |
| `body.castRay(ox, oy, oz, tx, ty, tz, filter, out)` | The closest of this body's shapes along a ray. |
| `body.castShape(geometry, x, y, z, rotation, tx, ty, tz, filter, out)` | The closest hit of a cast against this body's shapes. |
| `body.overlaps(geometry, x, y, z, rotation, filter)` | Whether the geometry overlaps one of this body's shapes. |
| `body.closestPoint(x, y, z, out)` | The closest point of the body's convex shapes to a world point. Returns the distance, `0` inside, `Float.POSITIVE_INFINITY` without a convex shape. |
| `shape.closestPoint(x, y, z, out)` | The same for one shape. |
| `shape.castShape(geometry, x, y, z, rotation, tx, ty, tz, canEncroach, out)` | A cast against this shape only. A sensor is hit like any shape. |

With `canEncroach`, `Shape.castShape` moves the way Box3D moves a box among bodies: a shape touching this one hits it only if it moves in. A sphere or capsule may not encroach on a mesh or height field; that throws `IllegalArgumentException`.

## World Events

`world.events()` returns the `WorldEvents` of the current frame:

| List | Entry | When |
| --- | --- | --- |
| `contactBegins()` | `ContactBegin(shapeA, shapeB, shapeIdA, shapeIdB)` | Two shapes began touching. |
| `contactEnds()` | `ContactEnd(…)` | Two shapes stopped touching, or one of them was destroyed. |
| `contactHits()` | `ContactHit(…)` | Two shapes met faster than the world's hit threshold. |
| `sensorBegins()` | `SensorBegin(sensor, visitor, sensorId, visitorId)` | A shape began overlapping a sensor. |
| `sensorEnds()` | `SensorEnd(…)` | A shape stopped overlapping a sensor, or one of them was destroyed. |
| `jointEvents()` | `JointEvent(joint, jointId)` | A joint passed its force or torque threshold, once per step. See [Joint Events](./joints.md#joint-events). |

The world also keeps:

| Method | Returns |
| --- | --- |
| `movedBodies()` | A copy of the list of bodies that moved since the frame began. |
| `bodiesThatFellAsleep()` | The bodies that fell asleep in any step of the frame and are still asleep. |

### Reading Events

Events gather over every step since `beginInterpolationFrame()`. Read them after the frame's steps:

```java
world.beginInterpolationFrame();
for (int i = 0; i < 3; i++) {
    world.step(1 / 60f, 4);
}
for (WorldEvents.ContactHit hit : world.events().contactHits()) {
    if (hit.approachSpeed() > 5) {
        // a hard impact at (hit.x(), hit.y(), hit.z())
    }
}
```

::: warning The lists are live
The lists are views that the next `beginInterpolationFrame()` empties. Copy what you keep, for example with `List.copyOf`. A world that never begins a frame keeps the events of its last step only.
:::

Shapes are looked up when the events are copied. A shape destroyed between steps is still named in the end events Box3D reports for it after the next step. A `null` shape with an id is voxel terrain.

### Turning Events On

All events are off by default. Box3D reports a pair when either of its shapes asks.

| Event | Switch | Also |
| --- | --- | --- |
| Contact begin and end | `ShapeDef.enableContactEvents`, `Shape.enableContactEvents` | |
| Hits | `ShapeDef.enableHitEvents`, `Shape.enableHitEvents`, `Body.enableHitEvents` | Faster than `WorldDef.hitEventThreshold`, 1 m/s by default. Change it with `world.setHitEventThreshold`. |
| Sensor begin and end | `ShapeDef.enableSensorEvents` | On both the sensor and the visiting shape. |
| Joint events | `JointDef.thresholds(force, torque)` | |

### Contact Hits

A `ContactHit` carries where the shapes met (`x`, `y`, `z`), the normal from A to B, the `approachSpeed` in m/s, and both surfaces' `userMaterialId` as `materialA` and `materialB`. When one side is voxel terrain, `terrainSide` says which (`1` is A, `2` is B, `0` neither), `onTerrain()` is true, and `cellX`, `cellY`, `cellZ` name the block.

### Sensor Events

```java
for (WorldEvents.SensorBegin begin : world.events().sensorBegins()) {
    if (begin.sensor() == zone && begin.visitor() != null) {
        Body entered = begin.visitor().body();
    }
}
```

A sensor notices only spheres, capsules, boxes and hulls that have `enableSensorEvents` on. `Shape.sensorOverlaps(Overlaps)` lists what is inside a sensor as of the last step. See [Sensors](./bodies-and-shapes.md#sensors).

## Contact Points

`body.contactPoints(ContactPoints out)` lists where the body touches things as of the last step:

| Accessor | Meaning |
| --- | --- |
| `normal(i, out)` | From the other shape into this body. |
| `separation(i)` | Negative when overlapping. |
| `normalImpulse(i)` | The impulse of the last sub-step, N·s. |
| `totalNormalImpulse(i)` | The impulse of the whole last step, every sub-step and the bounce, N·s. |
| `normalVelocity(i)` | How fast the bodies came together along the normal, m/s, negative approaching. Only kept when one of the two shapes has hit events on; `0` otherwise. |
| `anchor(i, out)` | The point on this body, relative to its centre of mass. |
| `otherShape(i)`, `otherShapeId(i)`, `isTerrain(i)`, `cell(i, out)` | What it touches. |

## Explosions

`explode(x, y, z, radius, falloff, impulsePerArea)` pushes every sphere, capsule, box and hull of a dynamic body within `radius + falloff` outwards. The impulse is `impulsePerArea` (N·s/m²) times the area the shape shows the centre, fading to zero across `falloff`. A negative `impulsePerArea` pulls inwards.

```java
world.explode(x, y, z, 4, 2, 800);              // every category
world.explode(x, y, z, 4, 2, 800, DEBRIS_BITS); // only shapes in these categories
```

Each shape's `ShapeDef.explosionScale` scales its share; `0` leaves it out. The explosion wakes what it pushes. Meshes, height fields and terrain are not pushed.

## Profiling

```java
Profile profile = world.profile(new Profile()); // the last step, per phase, ms
float solving = profile.solve;

int[] counters = new int[6];
float stepMs = world.counters(counters); // [bodies, shapes, contacts, joints, islands, awake contacts]
int awake = world.awakeBodyCount();
```

`Profile` has a field per phase of the step: `step`, `pairs`, `collide`, `solve`, `refit`, `sensors` and more. For measured numbers, see [Performance](../performance.md).

## Related Pages

- [Bodies and Shapes](./bodies-and-shapes.md)
- [Joints](./joints.md)
- [Threading](./threading.md)
- [Physics API](./index.md)
