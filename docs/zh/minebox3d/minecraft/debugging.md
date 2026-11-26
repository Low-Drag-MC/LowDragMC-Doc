# 调试

MineBox3D 提供几条客户端命令，让你看到物理看到的东西；提供计数器，用来测量开销；出错时会在日志里留下记录。出错只会停止一个 level 的物理，不会让游戏停下。

## 客户端命令

`/minebox3d` 命令是客户端命令。它们在你自己的客户端上运行，不需要权限，只要你的客户端装了 MineBox3D，在任何服务器上都能用。它们只作用于**客户端** level 的物理。

| 命令 | 作用 |
| --- | --- |
| `/minebox3d debug` | 打开或关闭线框视图 |
| `/minebox3d spawn box\|sphere\|capsule [count]` | 从你的眼睛位置向客户端物理中扔出 `count` 个刚体。`count` 为 1 到 256，默认 1 |
| `/minebox3d clear` | 移除 `spawn` 创建的刚体，不动其他任何东西 |
| `/minebox3d stats` | 输出一行关于客户端 level 物理的数字 |

`spawn` 创建小的动态刚体：0.6 格的盒子或球，或一格长的胶囊，以 6 m/s 的速度扔出。它们只存在于你的客户端，服务端和其他玩家永远看不到。和其他动态刚体一样，它们会在周围流送地形，并为附近的实体带来代理，所以用来快速试一试这两项功能很方便。

`stats` 依次输出：

| 字段 | 含义 |
| --- | --- |
| `bodies (awake)`、`shapes`、`contacts` | 客户端 level 的物理世界中的数量 |
| `terrain sections (with collision)`、`colliders` | 已读入的区块段数、其中含有固体内容的区块段数，以及不同方块碰撞体的数量 |
| `entity proxies` | 客户端物理中的代理数 |
| `tick ms (last step ms)` | 上一个物理 tick 的耗时（包括地形和代理），以及其中最后一次 Box3D 步的耗时 |
| `Box3D memory KB, worlds` | 整个进程的数据：单人游戏中包括服务端的世界 |

客户端 level 还没有物理时，它会说明这一点。原生库无法加载时，它会说明原因。

## 调试视图

`/minebox3d debug` 在实体绘制完之后，把客户端 level 的物理画成线框。

<figure>
<img src="/assets/minebox3d/images/debug-view.webp" alt="Minecraft 场景上叠加的线框：绿色和灰色的刚体轮廓、青色的实体代理，以及刚体接触的方块面上的黄褐色线条">
<figcaption>调试视图：刚体为绿色（醒着）或灰色（睡眠），运动学刚体和实体代理为青色，刚体接触的方块外露面为黄褐色。</figcaption>
</figure>

| 颜色 | 内容 |
| --- | --- |
| 绿色 | 醒着的动态刚体 |
| 灰色 | 睡眠中的动态刚体 |
| 青色 | 运动学刚体，或实体代理 |
| 黄褐色 | 地形：方块面外露部分的边 |

- **这是客户端的物理。** 你看到的是客户端自己的刚体、它的实体代理，以及同步服务端刚体的副本。副本是运动学刚体，所以是青色；被[预测器](./sync.md#客户端预测)在本地模拟的副本是绿色或灰色。没有同步的服务端刚体不会出现。
- **地形就是接触看到的样子。** 线条勾出外露面的轮廓。表面平整延续的棱不画，所以平坦的地板只显示外轮廓，而不是一格一格的网格。只画距离相机 24 格以内的线条，每 10 帧刷新一次。
- **只显示已加载的地形。** 地形只在客户端物理加载了它的地方显示，也就是需要地形的客户端刚体周围。副本和代理不需要地形，所以周围只有同步刚体时，显示的地形很少。要查看某块区域，可以 `spawn` 一个刚体，或在客户端物理上调用 `terrain().request(...)`。
- **有些形状显示不完整。** 凸包只把顶点画成小十字。网格、高度场和静态刚体不画。

## 计数器与性能剖析

服务端的物理没有命令可用。请在代码里、在 level 的线程上读取：

| 调用 | 结果 |
| --- | --- |
| `physics.lastTickMillis()` | 上一个 tick 的墙钟时间，包括地形和代理 |
| `physics.ticks()` | 到目前为止推进过的 tick 数 |
| `world().counters(int[6])` | 填入 `[bodies, shapes, contacts, joints, islands, awake contacts]`，并返回上一步的耗时，单位 ms |
| `world().awakeBodyCount()` | 当前醒着的刚体数 |
| `world().profile(new Profile())` | 上一步在每个阶段花费的时间，ms |
| `terrain().sectionCount()` | 已读入的区块段数，包括空的 |
| `terrain().loadedLastTick()`、`cellsChangedLastTick()` | 上一次更新完成的流送工作量 |
| `entities().proxyCount()` | 当前的实体代理数 |
| `rewind().resimulations()` | 物理重新运行 tick 的次数 |

`Profile` 用公共字段保存 Box3D 各阶段的耗时。`step` 是整个步；时间通常花在 `pairs`（宽相）、`collide`（窄相）和 `solve`（求解器）上。它只描述上一步，而一个 tick 有三步。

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

这些数字通常是多少、由什么决定，见[性能](../performance.md)。

## 日志

Box3D 自己的警告写入游戏日志，前缀为 `Box3D:`。它们可能来自任何线程，会先被收集起来，在每个服务端 level tick 和每个客户端 tick 结束时写出。

MineBox3D 自己的日志条目：

| 条目 | 含义 |
| --- | --- |
| `the physics of <dimension> failed and stopped` | 一个 tick 抛出了异常。[该 level 的物理已停止](#tick-抛出异常时) |
| `a tick listener of the physics of <dimension> failed and was taken off` | 一个 `TickListener` 抛出异常并被移除。物理继续运行 |
| `a private physics of <dimension> was still open when the level unloaded; closing it` | 某个模组忘了关闭它的[私有物理](./index.md#私有物理) |
| `a block collision shape has N boxes, more than 64: using its bounds` | 方块的形状太精细，一个格子放不下。只记录一次 |
| `a block collision shape was refused (...)` | Box3D 不接受某个方块的形状。改用它的包围盒，或不产生碰撞 |
| `a synced body (<name>) has a <kind> shape, which is not sent to clients` | 同步刚体带有网格或高度场形状。每个刚体只记录一次 |
| `could not build the replica of synced body N` | 客户端无法用收到的数据创建副本 |

## tick 抛出异常时

level 的物理 tick 整个包在一层异常保护里。其中任何东西抛出异常，该 level 的物理就会**停止**。这包括 MineBox3D、Box3D，以及 tick 调用的你的代码：`EntityShapes` 或 `TerrainMaterials` 的提供器、`EntityPushedByBodyEvent` 监听器。tick 监听器是例外，见下面的说明。

- 记录一条错误日志，附带异常：`the physics of <dimension> failed and stopped`。
- 从此 `physics.isStopped()` 为 `true`。它不再推进，地形和代理不再更新，也不再向客户端发送任何东西，所以副本会惯性滑行片刻，然后停住。
- 实体的移动不再与它的刚体相遇。
- level 本身继续 tick，其他 level 的物理照常运行。

已停止的物理不会重启：在 level 卸载之前，`LevelPhysics.of` 一直返回它。你也可以自己调用 `close()` 关闭它，这会释放槽位，下一次 `of` 会创建一个全新的空物理；旧物理里的刚体全都没了。

这样可以避免一个 bug 让 level 的 tick 每次都失败。这也意味着物理里的错误只会在日志里出现一次，而不是导致崩溃：刚体冻住不动时，请检查日志。

::: warning 哪些情况不会让它停止
抛出异常的 `TickListener` 只会被移除，并记录它自己的日志条目。在错误的线程上调用，会在调用方的代码里抛出 `WrongThreadException`，而不是在 tick 里。某一步没有通过 Box3D 自己的内部检查时，世界会进入故障状态（`world().isFaulted()`），遇到它的那个 tick 会像上面那样停止物理。见[多线程](../physics/threading.md)。
:::

## 缺少 Box3D 时

如果原生库无法加载，`LevelPhysics.of` 在任何地方都返回 `null`，不模拟任何东西。`/minebox3d stats` 会输出原因，代码可以通过 `NativeLibrary.isLoaded()` 和 `NativeLibrary.failure()` 得到它。见[快速开始](../getting-started.md#原生库缺失时)。

## 相关页面

- [地形](./terrain.md)：黄褐色线条是什么。
- [实体](./entities.md)：青色的代理是什么。
- [同步](./sync.md)：为什么服务端刚体显示为青色的副本。
