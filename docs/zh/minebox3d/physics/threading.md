# 多线程

Box3D 同一时间只允许一个线程进入一个世界。不同的世界可以同时由不同的线程使用。MineBox3D 在每次调用时都强制执行第一条规则：不能使用某个世界的线程会立即得到 `WrongThreadException`，而且每次都会，不只是在两个线程碰巧撞上的时候。错误使用世界的模组会在它自己的代码里、在第一次尝试时就失败。

## 线程模式

`WorldDef.threadMode` 决定世界如何共享。它在创建世界时确定。

| `ThreadMode` | 谁可以调用 | 用于 |
| --- | --- | --- |
| `OWNER_THREAD`（默认） | 创建世界的线程，直到 `transferTo` 把世界交给别的线程。 | 只在一个线程上使用的世界：level 的物理、编辑器预览。 |
| `EXCLUSIVE` | 任意线程，但同一时间只能有一个，从 `use()` 开始，到关闭它返回的对象为止。 | 在线程池上步进的世界，每一帧使用的线程可能不同。 |

### 所有者线程

调用 `PhysicsWorld.create` 的线程拥有这个世界。只有所有者能把它交给另一个线程：

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef()); // 归当前线程所有
Thread physics = new Thread(() -> {
    // 在这里构建、步进并关闭世界
});
world.transferTo(physics); // 从现在起只有 `physics` 能使用它
physics.start();
```

`transferTo` 之后，原所有者的调用会抛出 `WrongThreadException`。`world.owner()` 返回所有者。

### 独占模式

`EXCLUSIVE` 世界没有所有者。线程用 `use()` 取得它，关闭返回的 `PhysicsWorld.Use` 时释放它：

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef().threadMode(ThreadMode.EXCLUSIVE));
try (PhysicsWorld.Use use = world.use()) {
    // 构建场景
}

// 之后，在运行这段代码的任意一个线程池线程上
try (PhysicsWorld.Use use = world.use()) {
    world.beginInterpolationFrame();
    world.step(1 / 60f, 4);
}
```

- `use()` 从不等待。如果另一个线程正持有这个世界，它会抛出 `WrongThreadException`。
- `tryUse()` 在这种情况下返回 `null`，不抛出异常。
- 持有世界的线程可以嵌套使用 `use()`。最外层的那个关闭后，世界才重新空闲。
- 没有持有世界时调用会抛出 `WrongThreadException`。
- `owner()` 返回持有世界的线程，世界空闲时返回 `null`。

`use()` 和 `tryUse()` 对 `OWNER_THREAD` 世界同样有效：只有所有者能取得世界，关闭 `Use` 不做任何事。所以用 `use()` 写的代码在两种模式下都能工作。

::: warning 关闭独占世界
`close()` 和其他调用一样受线程限制。请在 `use()` 内关闭 `EXCLUSIVE` 世界：
`try (PhysicsWorld.Use use = world.use()) { world.close(); }`
:::

## 何时抛出异常

| 情况 | 结果 |
| --- | --- |
| 当前不能使用该世界的线程发起的任何调用 | `WrongThreadException` |
| 对另一个线程持有的 `EXCLUSIVE` 世界调用 `use()` | `WrongThreadException`，立即抛出 |
| 在 `use()` 会抛出异常的情况下调用 `tryUse()` | `null` |
| 在没有持有世界的线程上关闭 `Use` | `WrongThreadException` |
| 从所有者以外的线程调用 `transferTo` | `WrongThreadException` |
| 对 `EXCLUSIVE` 世界调用 `transferTo` | `IllegalStateException` |
| 在已关闭的世界上，或在已销毁的刚体、形状、关节上调用 | `IllegalStateException` |

线程最先检查。被拒绝的调用什么也没做；被拒绝的 `close()` 不会关闭世界。

这些规则涵盖世界中的一切：刚体、形状、关节、刚体对表、批处理和体素网格。`WrongThreadException` 就是 `java.lang.WrongThreadException`。

::: warning 不检查线程的读取
为了速度，少数读取只查看 Java 端的副本，跳过线程检查：`Body.position`、`Body.rotation`、`Body.renderPosition`、`Body.renderRotation`、`world.bodies()`、`world.movedBodies()`、`world.events()`，以及 `world.body(id)` 这类查找。它们仍然要遵守规则。世界步进时从另一个线程读取，会读到只更新了一半或已经过时的值。
:::

## 在多个线程上运行多个世界

不同的世界可以同时在不同的线程上步进。要并行运行许多小世界，把它们设为 `EXCLUSIVE`，并在线程池上各自在 `use()` 内步进：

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
    step.get(); // 等待这一帧完成
}
```

如果两个任务同时进入同一个世界，第二个会抛出异常，而不会破坏世界。使用的先后顺序由你的调度器决定，例如“先更新地形，再步进”。

`MeshData` 和 `HeightFieldData` 不绑定到某个世界。同一个实例可以供不同线程上的世界中的形状使用。

## 大型世界的工作线程

`WorldDef.workerCount` 让 Box3D 把一个世界的步进分给它自己的多个线程。

| `workerCount` | 效果 |
| --- | --- |
| `0` 或 `1`（默认 `0`） | 只用步进线程。 |
| `2` 到 `32` | Box3D 在这个世界第一次步进时为它启动 `workerCount - 1` 个线程，步进线程也参与工作。 |

```java
PhysicsWorld world = PhysicsWorld.create(new WorldDef().workerCount(4));
```

- 只有醒着的刚体达到数百个的大型世界才值得这样做。小世界，例如只有一个布娃娃的世界，工作线程越多，步进反而越慢。
- 每个 `workerCount` 大于 1 的世界都有自己的线程。不要为许多小世界调高它，而应像上文那样让它们并行运行。
- 工作线程在步进期间忙等，在两步之间休眠。
- 在工作线程上失败的断言只会记入日志。它不会抛出 `Box3DException`，也不会让世界进入故障状态。

`workerCount` 不改变线程规则：你仍然只从一个线程调用世界。实测的步进耗时见[性能](../performance.md)。

## 关闭与垃圾回收

原生对象有两种释放方式。

| 对象 | 显式释放 | 如果被丢弃 |
| --- | --- | --- |
| `PhysicsWorld` | 在可以使用该世界的线程上调用 `close()` | 被垃圾回收后释放，并留下一条警告 |
| `MeshData`、`HeightFieldData` | 在任意线程上调用 `close()` | 被垃圾回收、并且没有形状使用它时释放，并留下一条警告 |
| `Body`、`Shape`、`Joint`、`BodyPairTable`、`VoxelGrid` | `destroy()` 或 `close()` | 随所在的世界一起释放 |

没有 `close()` 就被丢弃的世界，会在垃圾回收器发现它不可达之后，由 MineBox3D 的清理线程释放。日志里会出现 `PhysicsWorld <id> was garbage collected without close(); freeing it now`。在那之前，这个世界一直占着 1,024 个世界槽位中的一个，以及它全部的原生内存。垃圾回收可能来得很晚，也可能永远不来，所以请把清理线程当作安全网，自己关闭世界，最好使用 try-with-resources。

::: warning 网格和高度场数据
还有形状在使用数据时，`MeshData.close()` 和 `HeightFieldData.close()` 只做个标记。最后一个形状消失时才释放数据。形状会让它的数据保持可达，所以清理线程永远不会释放存活形状仍在读取的数据。
:::

## 相关页面

- [物理 API](./index.md)
- [查询与事件](./queries-and-events.md)
- [性能](../performance.md)
