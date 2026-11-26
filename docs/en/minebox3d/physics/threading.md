# Threading

Box3D allows one thread inside a world at a time. Different worlds may be used by different threads at the same time. MineBox3D enforces the first rule on every call: a thread that may not use a world gets a `WrongThreadException` at once, every time, not only when two threads happen to collide. A mod that uses a world wrongly fails in its own code, on the first try.

## Thread Modes

`WorldDef.threadMode` decides how a world is shared. It is fixed when the world is created.

| `ThreadMode` | Who may call | For |
| --- | --- | --- |
| `OWNER_THREAD` (default) | The thread that created the world, until `transferTo` hands it on. | Worlds that live on one thread: a level's physics, an editor preview. |
| `EXCLUSIVE` | Any thread, one at a time, between `use()` and closing what it returned. | Worlds stepped on a thread pool, where the thread changes from frame to frame. |

### Owner Thread

The thread that calls `PhysicsWorld.create` owns the world. Only the owner may hand it to another thread:

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef()); // owned by this thread
Thread physics = new Thread(() -> {
    // build, step and close the world here
});
world.transferTo(physics); // from now on only `physics` may use it
physics.start();
```

After `transferTo`, the old owner's calls throw `WrongThreadException`. `world.owner()` returns the owner.

### Exclusive

An `EXCLUSIVE` world has no owner. A thread takes it with `use()` and lets it go by closing the returned `PhysicsWorld.Use`:

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef().threadMode(ThreadMode.EXCLUSIVE));
try (PhysicsWorld.Use use = world.use()) {
    // build the scene
}

// later, on whichever pool thread runs this
try (PhysicsWorld.Use use = world.use()) {
    world.beginInterpolationFrame();
    world.step(1 / 60f, 4);
}
```

- `use()` never waits. If another thread holds the world, it throws `WrongThreadException`.
- `tryUse()` returns `null` instead of throwing.
- The holding thread may nest uses. The world is free again when the outermost one closes.
- A call without holding the world throws `WrongThreadException`.
- `owner()` returns the holding thread, or `null` while the world is free.

`use()` and `tryUse()` work on `OWNER_THREAD` worlds too: only the owner gets the world, and closing the `Use` does nothing. Code written with `use()` therefore works in both modes.

::: warning Closing an exclusive world
`close()` is a call like any other. Close an `EXCLUSIVE` world inside a `use()`:
`try (PhysicsWorld.Use use = world.use()) { world.close(); }`
:::

## What Throws When

| Situation | Result |
| --- | --- |
| Any call from a thread that may not use the world now | `WrongThreadException` |
| `use()` on an `EXCLUSIVE` world another thread holds | `WrongThreadException`, at once |
| `tryUse()` when `use()` would throw | `null` |
| Closing a `Use` on a thread that does not hold the world | `WrongThreadException` |
| `transferTo` from a thread other than the owner | `WrongThreadException` |
| `transferTo` on an `EXCLUSIVE` world | `IllegalStateException` |
| A call on a closed world, or on a destroyed body, shape or joint | `IllegalStateException` |

The thread is checked first. A refused call has done nothing; a refused `close()` leaves the world open.

These rules cover everything in a world: bodies, shapes, joints, pair tables, batches and voxel grids. `WrongThreadException` is `java.lang.WrongThreadException`.

::: warning Reads that are not checked
For speed, a few reads only look at Java-side copies and skip the thread check: `Body.position`, `Body.rotation`, `Body.renderPosition`, `Body.renderRotation`, `world.bodies()`, `world.movedBodies()`, `world.events()`, and lookups such as `world.body(id)`. They still follow the rule. Reading them on another thread while the world steps gives torn or stale values.
:::

## Many Worlds on Many Threads

Different worlds can step on different threads at the same time. To run many small worlds in parallel, make them `EXCLUSIVE` and step each one inside a `use()` on a pool:

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
List<Future<?>> steps = new ArrayList<>();
for (PhysicsWorld world : worlds) {
    steps.add(pool.submit(() -> {
        try (PhysicsWorld.Use use = world.use()) {
            world.beginInterpolationFrame();
            world.step(1 / 60f, 4);
        }
    }));
}
for (Future<?> step : steps) {
    step.get(); // wait for the frame
}
```

If two tasks ever reach the same world at once, the second throws instead of corrupting it. Your scheduler decides the order of uses, for example "update the terrain, then step".

`MeshData` and `HeightFieldData` are not tied to a world. One instance can back shapes in worlds on different threads.

## Worker Threads for One Big World

`WorldDef.workerCount` lets Box3D split one world's step across threads of its own.

| `workerCount` | Effect |
| --- | --- |
| `0` or `1` (default `0`) | The stepping thread alone. |
| `2` to `32` | Box3D starts `workerCount - 1` threads for this world at its first step, and the stepping thread works too. |

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef().workerCount(4));
```

- It pays off only for a large world with hundreds of awake bodies. A small world, such as one ragdoll, steps slower with more workers.
- Each world with `workerCount` above 1 gets its own threads. Do not raise it for many small worlds: run them in parallel instead, as above.
- The workers busy-wait during a step and sleep between steps.
- An assertion that fails on a worker thread is only logged. It does not throw `Box3DException` and does not fault the world.

`workerCount` does not change the thread rule: you still call the world from one thread. For measured step times, see [Performance](../performance.md).

## Closing and Garbage Collection

Native objects are freed in one of two ways.

| Object | Explicit | If dropped |
| --- | --- | --- |
| `PhysicsWorld` | `close()`, on a thread that may use the world | Freed once garbage collected, with a warning |
| `MeshData`, `HeightFieldData` | `close()`, on any thread | Freed once garbage collected and no shape uses it, with a warning |
| `Body`, `Shape`, `Joint`, `BodyPairTable`, `VoxelGrid` | `destroy()` or `close()` | Freed with their world |

A world dropped without `close()` is freed by MineBox3D's cleaner thread once the garbage collector finds it unreachable. The log then shows `PhysicsWorld <id> was garbage collected without close(); freeing it now`. Until that happens, the world holds one of the 1,024 world slots and all its native memory. Garbage collection may come late or never, so treat the cleaner as a safety net and close worlds yourself, preferably with try-with-resources.

::: warning Mesh and height-field data
`MeshData.close()` and `HeightFieldData.close()` with shapes still using the data only mark it. The last shape to go frees it. A shape keeps its data reachable, so the cleaner never frees data a live shape still reads.
:::

## Related Pages

- [Physics API](./index.md)
- [Queries and Events](./queries-and-events.md)
- [Performance](../performance.md)
