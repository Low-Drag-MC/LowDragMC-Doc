# Bodies and Shapes

A `Body` is a rigid body in a `PhysicsWorld`. It has a type, a transform and velocities, but no size: its `Shape`s give it a surface and, through their density, its mass. A body can have any number of shapes.

```java
Body crate = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 4, 0));
Shape box = crate.createShape(new ShapeDef().density(500), Geometry.Box.of(0.5f, 0.5f, 0.5f));
```

## Body Types

| `BodyType` | Mass | Moved by | Use for |
| --- | --- | --- | --- |
| `STATIC` | None | Only `setTransform` | Ground, walls, anything that never moves. |
| `KINEMATIC` | None | The velocity you give it, or `setTargetTransform` | Lifts, doors, platforms, bodies following an animation. Pushes dynamic bodies, is never pushed. |
| `DYNAMIC` | From its shapes | Gravity, forces, contacts and joints | Everything that falls, tumbles or swings. |

::: warning A new BodyDef is static
`new BodyDef()` makes a static body at the origin. A body you expect to fall needs `.type(BodyType.DYNAMIC)`.
:::

`setType(BodyType)` changes the type of a live body. A body with a height field shape must stay static, and `setType` throws `IllegalStateException` for it.

## BodyDef

`BodyDef` starts from Box3D's defaults. It is reusable: creating a body reads it and keeps nothing.

| Field | Chained setter | Default | Meaning |
| --- | --- | --- | --- |
| `type` | `type(BodyType)` | `STATIC` | See above. |
| `positionX`, `positionY`, `positionZ` | `position(x, y, z)`, `position(Vector3dc)` | Origin | World position, `double`. |
| `rotationX` … `rotationW` | `rotation(x, y, z, w)`, `rotation(Quaternionfc)` | Identity | Must be a unit quaternion. |
| `linearVelocityX` … | `linearVelocity(x, y, z)` | `0` | m/s. |
| `angularVelocityX` … | `angularVelocity(x, y, z)` | `0` | rad/s. |
| `linearDamping`, `angularDamping` | `damping(linear, angular)` | `0` | Slows the body down over time. |
| `gravityScale` | `gravityScale(float)` | `1` | `0` floats, negative rises. |
| `fixedRotation` | `fixedRotation(boolean)` | `false` | The body never turns. |
| `bullet` | `bullet(boolean)` | `false` | Also swept against moving bodies. For small, fast bodies. |
| `enableSleep` | `enableSleep(boolean)` | `true` | `false` keeps the body and its island awake. |
| `awake` | `awake(boolean)` | `true` | Starts awake or asleep. |
| `enabled` | `enabled(boolean)` | `true` | Starts in the simulation or out of it. |
| `name` | `name(String)` | `null` | Read back with `Body.name()`. |
| `userData` | `userData(long)` | `0` | Read back with `Body.userData()`. |
| `sleepThreshold` | — | `0.05` m/s | Slower than this for a while, the body may sleep. |
| `safetyFactor` | — | `0.5` | Continuous collision margin, `0.01` to `0.5`. |
| `allowFastRotation` | — | `false` | Lets the body spin past Box3D's per-step limit: wheels. |
| `enableContactRecycling` | — | `true` | Faster, but reused contact points may cause ghost collisions. Turn it off for characters. |

## Moving a Body

### Velocity

```java
body.setLinearVelocity(0, 5, 0);                  // m/s
body.setAngularVelocity(0, 3.14f, 0);             // rad/s
Vector3f v = body.linearVelocity(new Vector3f());
Vector3f w = body.angularVelocity(new Vector3f());
Vector3f p = body.pointVelocity(x, y, z, new Vector3f()); // the velocity of the body's material at a world point
```

A step reports the velocities of every awake body, so reading them costs no call into Box3D.

### Forces and Impulses

| Method | Unit | Lasts |
| --- | --- | --- |
| `applyForceToCenter(fx, fy, fz)` | N | The next step |
| `applyForce(fx, fy, fz, px, py, pz)` | N, at a world point; also turns the body | The next step |
| `applyTorque(tx, ty, tz)` | N·m, world space | The next step |
| `applyLinearImpulseToCenter(ix, iy, iz)` | N·s | Applied at once |
| `applyLinearImpulse(ix, iy, iz, px, py, pz)` | N·s, at a world point | Applied at once |
| `applyAngularImpulse(ix, iy, iz)` | N·m·s, world space | Applied at once |

All of them wake the body. Box3D clears forces and torques after every step. For a steady push, apply the force again before each step.

### Teleporting and Correcting

```java
body.setTransform(x, y, z, rotation);          // teleport and wake
body.setTransform(x, y, z, rotation, false);   // teleport, leave it asleep
body.correctTransform(x, y, z, rotation, true); // drawn as motion since the frame began
```

`setTransform` is a teleport. It wakes the body unless it is static, and the render interpolation jumps with it. Pass `wake = false` for a body moved only by teleport that nothing has to react to, such as a query volume: queries meet sleeping bodies too.

::: warning
A resting body that a non-waking teleport moves into stays asleep until something else wakes it.
:::

The rotation is normalised. A rotation of zero length throws `IllegalArgumentException`.

`toWorld(x, y, z, out)` and `toLocal(x, y, z, out)` convert points between the body's space and the world. `worldCenter(out)` gives the centre of mass in the world.

### Kinematic Bodies

`setTargetTransform(x, y, z, rotation, timeStep)` drives a kinematic body to a pose by velocity, so it pushes what it meets on the way. `timeStep` is the time it has to get there, usually one tick:

```java
// once per tick, before the tick's steps
lift.setTargetTransform(x, y + 0.1, z, new Quaternionf(), 1 / 20f);
```

`position()` changes when the world steps, as for a dynamic body, and the body is drawn moving.

::: warning
A sleeping body whose move would be slower than its sleep threshold stays asleep where it is. `setTransform` on a kinematic body is a teleport and pushes nothing.
:::

`BodyBatch` drives many kinematic bodies of one world in one call, for example a ragdoll's bones following an animation:

```java
BodyBatch batch = new BodyBatch(bones); // fixed set of bodies, one world
double[] transforms = new double[batch.size() * BodyBatch.TRANSFORM];
// per body: [px, py, pz, qx, qy, qz, qw]
batch.setTargetTransforms(transforms, 1 / 20f);
```

Every value is checked before any body is driven. A destroyed body in the batch makes `setTargetTransforms` throw `IllegalStateException`. Reading positions needs no batch: `Body.position` does not call into Box3D.

## Sleep and Enable

| Method | Meaning |
| --- | --- |
| `isAwake()`, `setAwake(boolean)` | Wakes the body or puts it to sleep, together with its whole island. |
| `enableSleep(boolean)` | `false` keeps the body and its island awake. |
| `setSleepThreshold(float)` | m/s: slower than this for a while, the body may sleep. |
| `setEnabled(boolean)`, `isEnabled()` | A disabled body is out of the simulation: it does not move, collide or show up in queries. |

Joints do not wake their bodies when you change a joint property. Call `Joint.wakeBodies()` after changing a motor or target on a sleeping body.

## Fixed Rotation

`setFixedRotation(true)`, or `BodyDef.fixedRotation`, stops a body from turning at all. Its inverse inertia is zero and its angular velocity stays zero. To keep a body upright but free to turn about one axis, or to lock its movement along an axis, use a [motion lock joint](./joints.md#motion-lock).

## Mass

A dynamic body's mass, centre of mass and inertia come from its shapes' densities.

```java
float kg = body.mass();
MassData data = body.massData(new MassData());

// a limb weighed by the model rather than by its shapes
MassData limb = new MassData().set(8, 0, 0.2f, 0).inertiaOf(0.05f);
body.setMassData(limb);

body.applyMassFromShapes(); // back to the shapes' densities
```

`setMassData` lasts until a shape change that updates the mass, a type change, or `applyMassFromShapes()`. The inertia must be symmetric and positive semi-definite; anything else throws `IllegalArgumentException`.

## User Data and Attachments

| Data | Set | Read |
| --- | --- | --- |
| A name | `BodyDef.name(String)` | `body.name()` |
| A number | `BodyDef.userData(long)` | `body.userData()` |
| Any objects, one per class | `body.attach(Class, value)` | `body.attachment(Class)` |

Attachments let several mods keep their own data on the same body, keyed by class. `Shape` and `Joint` have them too.

```java
record Owner(UUID player) {}

body.attach(Owner.class, new Owner(playerId));
Owner owner = body.attachment(Owner.class); // null if nothing is attached
body.attach(Owner.class, null);             // removes it
```

## Destroying a Body

`body.destroy()` destroys the body with its shapes and joints. Afterwards `isValid()` is false and calls on it throw `IllegalStateException`. Closing the world destroys every body in it.

`world.bodies()` is a live view: do not create or destroy bodies while iterating it. `world.forEachBody(action)` iterates a snapshot, and the action may create and destroy bodies.

## Shapes

`body.createShape(ShapeDef, Geometry)` adds a shape. The geometry is in the body's own space.

### ShapeDef

| Field | Chained setter | Default | Meaning |
| --- | --- | --- | --- |
| `density` | `density(float)` | `1000` | kg/m³, the density of water. |
| `baseMaterial.friction` | `friction(float)` | `0.6` | Coulomb friction. |
| `baseMaterial.restitution` | `restitution(float)` | `0` | Bounce, usually 0 to 1. |
| `baseMaterial` | — | Box3D's | The whole `SurfaceMaterial`. |
| `materials` | — | `null` | Per-triangle materials for meshes and height fields. |
| `filter` | `filter(categoryBits, maskBits, groupIndex)` | All bits | See [Collision Filtering](#collision-filtering). |
| `sensor` | `sensor(boolean)` | `false` | Overlap events only, no collision response. Fixed when made. |
| `enableContactEvents` | `enableContactEvents(boolean)` | `false` | Report touches beginning and ending. |
| `enableHitEvents` | `enableHitEvents(boolean)` | `false` | Report fast impacts. |
| `enableSensorEvents` | `enableSensorEvents(boolean)` | `false` | On a sensor: report. On another shape: be noticed by sensors. |
| `enableCustomFiltering` | — | `false` | Needed for `BodyPairTable` and body tags. |
| `explosionScale` | — | `1` | How strongly `explode` pushes this shape; `0` not at all. |
| `updateBodyMass` | — | `true` | Recompute the body's mass when the shape is added. |
| `name` | `name(String)` | `null` | |

::: warning
With `updateBodyMass = false`, call `applyMassFromShapes()` or `setMassData` before the next step. Otherwise Box3D's check fails in the step and the world [faults](./index.md#faulted-worlds).
:::

### Surface Material

`SurfaceMaterial` describes how a surface behaves in contact.

| Field | Default | Meaning |
| --- | --- | --- |
| `friction` | `0.6` | Coulomb friction. |
| `restitution` | `0` | Bounce. |
| `rollingResistance` | `0` | 0 to 1. Spheres and capsules only. |
| `tangentVelocityX/Y/Z` | `0` | A conveyor belt's speed, in the shape's space, along the contact surface. |
| `userMaterialId` | `0` | Passed through to query results and events. Box3D does not read it. |
| `frictionCombine`, `restitutionCombine` | `null` | How two surfaces' values make one. |

Two surfaces without a combine mode use Box3D's rule: friction is `√(a·b)`, restitution the larger. If either surface has a mode, the later of the two in `AVERAGE`, `MIN`, `MULTIPLY`, `MAX` wins, and a surface without one counts as `AVERAGE`.

```java
SurfaceMaterial ice = new SurfaceMaterial()
        .friction(0.02f)
        .combine(SurfaceMaterial.Combine.MIN, null); // the slipperier surface wins
ShapeDef def = new ShapeDef();
def.baseMaterial = ice;
```

::: warning
MineBox3D keeps the top byte of `userMaterialId`. An id that uses it is refused with `IllegalArgumentException`; keep ids within `SurfaceMaterial.USER_MATERIAL_BITS`.
:::

### Changing a Live Shape

| Method | Note |
| --- | --- |
| `setGeometry(next, updateBodyMass)` | Same shape, id, filter and material; its contacts are rebuilt and the body woken. Not into a height field. |
| `setDensity(density, updateBodyMass)` | |
| `setFriction`, `setRestitution`, `setSurfaceMaterial` | |
| `setMeshMaterial(index, material)` | One of a mesh's or height field's materials. |
| `setFilter(filter, invokeContacts)` | Almost as costly as making the shape again. |
| `enableContactEvents`, `enableHitEvents`, `enableSensorEvents` | |
| `destroy(updateBodyMass)` | |

`Body.enableHitEvents(boolean)` sets the hit switch on every shape of the body at once.

## Geometry

`Geometry` is a sealed interface with six records. Each is in the body's own space.

| Geometry | Made with | Notes |
| --- | --- | --- |
| `Sphere` | `new Geometry.Sphere(cx, cy, cz, radius)` | |
| `Capsule` | `new Geometry.Capsule(ax, ay, az, bx, by, bz, radius)` | The segment from `a` to `b`, swept by a sphere. Ends closer than 5 mm make a `Sphere`. |
| `Box` | `Geometry.Box.of(hx, hy, hz)`, `Geometry.Box.of(hx, hy, hz, cx, cy, cz)` | Half extents. The full constructor adds a rotation `qx, qy, qz, qw`. |
| `Hull` | `Geometry.Hull.of(x0, y0, z0, x1, …)` | A convex hull of at least four points not in one plane. |
| `Mesh` | `Geometry.Mesh.of(MeshData)`, `new Geometry.Mesh(data, sx, sy, sz)` | Triangles, scaled per axis. Static bodies. |
| `HeightField` | `new Geometry.HeightField(HeightFieldData)` | A grid of heights. Static bodies only. |

Spheres, capsules, boxes and hulls are convex. They have mass, and they are what queries take as a query shape. Meshes and height fields have no mass.

### Hull

`Geometry.Hull` keeps Box3D's hull of the points you give, not the points themselves: points inside it are dropped, and a hull of more than `Hull.MAX_VERTICES` (128) vertices is simplified. Points that make no hull, such as four in one plane, throw `IllegalArgumentException`. Do not change the array that `points()` returns.

### Mesh and MeshData

`MeshData` holds the triangles and Box3D's tree over them, built once. It is not tied to a world: one `MeshData` can back shapes in many worlds.

```java
float[] vertices = {-5, 0, -5,  5, 0, -5,  5, 0, 5,  -5, 0, 5};
int[] indices = {0, 2, 1,  0, 3, 2}; // counter-clockwise seen from outside
try (MeshData data = MeshData.create(vertices, indices, true)) {
    floor.createShape(new ShapeDef(), Geometry.Mesh.of(data));
} // the shape keeps the native data alive until the shape is gone
```

- `identifyEdges = true` lets Box3D find the shared edges, so bodies sliding over a flat surface made of several triangles do not catch on the edges inside it.
- `MeshData.create(vertices, indices, materialIndices, identifyEdges)` gives each triangle an index into `ShapeDef.materials`.
- A mesh is meant for static bodies. Box3D also accepts it on a kinematic body. It adds no mass.

::: warning MeshData lifetime
Box3D keeps only a pointer to the mesh from every shape made of it. `MeshData` counts those shapes: `close()` with shapes still alive only marks it, and the last shape to go frees it. A `MeshData` that is closed with no shapes is freed at once; using it for a new shape then throws `IllegalStateException`. Mesh data dropped without `close()` is freed when garbage collected, with a warning.
:::

### Height Field and HeightFieldData

```java
int n = 65;
float[] heights = new float[n * n]; // index z * countX + x
// fill heights ...
try (HeightFieldData data = HeightFieldData.create(heights, n, n, null, 1, 1, 1, 0, 32)) {
    Body field = world.createBody(new BodyDef().position(-32, 0, -32)); // the first point
    field.createShape(new ShapeDef(), new Geometry.HeightField(data));
}
```

| Parameter | Meaning |
| --- | --- |
| `heights` | `countX * countZ` values, unscaled. |
| `countX`, `countZ` | Points along x and z, at least 2 each, at most 4096 × 4096 in total. |
| `materials` | One per cell, `(countX - 1) * (countZ - 1)`, into `ShapeDef.materials`; `HeightFieldData.HOLE` leaves the cell out. `null` for none. |
| `scaleX`, `scaleY`, `scaleZ` | Spacing of the points and scale of the heights. Positive. |
| `minHeight`, `maxHeight` | Heights are clamped to this range and quantised within it. |

`HeightFieldData.create(heights, countX, countZ)` uses no materials, a scale of 1 and the heights' own range. Two height fields meant to line up should share one range.

Height fields go on static bodies only. Creating one on another body type throws `Box3DException`. `HeightFieldData` has the same lifetime rules as `MeshData`.

### Which Pairs Collide

A box is a hull to Box3D. Only pairs with at least one dynamic body collide: static and kinematic bodies never collide with each other.

| | Sphere | Capsule | Box, Hull | Mesh | Height field | Voxel terrain |
| --- | --- | --- | --- | --- | --- | --- |
| Sphere | Yes | Yes | Yes | Yes | Yes | Yes |
| Capsule | Yes | Yes | Yes | Yes | Yes | Yes |
| Box, Hull | Yes | Yes | Yes | Yes | Yes | Yes |
| Mesh | Yes | Yes | Yes | No | No | No |
| Height field | Yes | Yes | Yes | No | No | No |

Voxel terrain is the block terrain of a `VoxelGrid`; see [Terrain](../minecraft/terrain.md).

## Collision Filtering

Every shape has a `Filter`:

| Field | Default | Meaning |
| --- | --- | --- |
| `categoryBits` | All bits | What the shape is. Normally one bit. |
| `maskBits` | All bits | What it accepts collisions with. |
| `groupIndex` | `0` | Shapes sharing a non-zero group: negative never collide, positive always do. The group wins over the bits. |

Two shapes collide when each one's category is in the other's mask. A new `ShapeDef` is in every category and accepts every category, so shapes collide with everything until you narrow the bits.

```java
long debrisBit = 1L << 20; // in a level's world, use CollisionCategories.register instead

// debris collides with everything except other debris
ShapeDef debris = new ShapeDef().filter(debrisBit, ~debrisBit, 0);

// the limbs of one ragdoll never collide with each other;
// ragdollId is 1, 2, 3 … one per ragdoll
ShapeDef limb = new ShapeDef().filter(-1L, -1L, -ragdollId);
```

::: info Bits in a level's world
In a private world, every bit is yours. In a level's world, bits 0 to 7 are MineBox3D's: terrain and entity proxies have categories there. Get bits for your own categories from `CollisionCategories.register`; see [Minecraft integration](../minecraft/index.md).
:::

Queries use the same bits through a `QueryFilter`; see [Queries and Events](./queries-and-events.md#query-filter).

For finer control between particular bodies:

| Tool | Scope |
| --- | --- |
| [`FilterJoint`](./joints.md#filter-and-parallel) | One pair of bodies never collides. |
| `BodyPairTable` | Any pairs among a fixed set of bodies, changeable at run time. |
| `Body.setTag`, `Body.setIgnoredTag` | A body never meets the bodies carrying one tag. |

### BodyPairTable

A `BodyPairTable` says which pairs among a set of bodies never collide, such as a physics asset's disabled pairs. Box3D asks it from its own threads and the bridge answers in C, so it costs nothing in Java.

```java
ShapeDef def = new ShapeDef();
def.enableCustomFiltering = true; // only these shapes are asked about
// ... create the bodies with shapes made from def

BodyPairTable table = new BodyPairTable(pelvis, thigh, shin); // every pair collides to begin with
table.setCollides(0, 1, false); // pelvis and thigh: both ways round
table.apply();                  // hands the changes to Box3D
```

- Only shapes made with `ShapeDef.enableCustomFiltering` are asked about. One shape of a pair is enough.
- A body can be in one table at most.
- `apply()` also reaches pairs already touching: the affected bodies lose their contacts and find them again at the next step.
- `destroy()` removes the table. Closing the world removes it too.

### Body Tags

`setIgnoredTag(tag)` makes a body never meet the bodies whose `setTag(tag)` is that tag: no contact, and a [box sweep](./queries-and-events.md#box-sweeps) made with that tag passes through it. Like the pair table, it works only for pairs where one shape has `enableCustomFiltering`. A tag of `0` means none.

::: info
MineBox3D tags entity proxies with bit 62 set. Keep bit 62 clear in your own tags.
:::

## Sensors

A sensor shape reports what overlaps it and never pushes anything.

```java
Shape zone = trigger.createShape(
        new ShapeDef().sensor(true).enableSensorEvents(true), Geometry.Box.of(2, 2, 2));
player.createShape(new ShapeDef().enableSensorEvents(true), Geometry.Box.of(0.3f, 0.9f, 0.3f));

Overlaps inside = new Overlaps();
int count = zone.sensorOverlaps(inside); // as of the last step
```

- Both the sensor and the visiting shape need `enableSensorEvents`.
- Only spheres, capsules, boxes and hulls are noticed, and not shapes on the sensor's own body.
- The visitor must pass the sensor's filter.
- Begin and end events arrive in `world.events()`; see [Sensor events](./queries-and-events.md#sensor-events).

::: info
Ray casts, shape casts and overlap queries see sensor shapes like any other shape. Give sensors their own category and leave it out of the query's mask if you do not want them.
:::

## Related Pages

- [Joints](./joints.md)
- [Queries and Events](./queries-and-events.md)
- [Physics API](./index.md)
