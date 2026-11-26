# MineBox3D

<VersionBadge version="0.4.0" label="Documents" icon="tag" />

MineBox3D 给 Minecraft 带来刚体物理。它把 Erin Catto 的 3D 物理引擎 [Box3D](https://github.com/erincatto/box3d) 绑定到 Java，并把世界里的方块和实体按需送进、移出模拟。模组可以用它创建会下落、滚动、堆叠、铰接，并且和玩家看到的世界发生碰撞的刚体。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/hero.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/hero.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/hero.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>360 个方块、球和胶囊落到 Stairs、Slab、Fence、Wall、Anvil 和 Cauldron 上。在服务端模拟，同步到客户端。</figcaption>
</figure>

MineBox3D 是一个库：它自己不添加方块、物品或实体。模组用它创建刚体，并自己决定怎么画。这些视频里的刚体由一个只为录制而写的小渲染器绘制。

## 能做什么

- **在 Java 里用 Box3D。** 刚体、形状、关节、查询和事件都通过 Java API 使用；参数在进入原生代码前就会检查，Box3D 自身的断言失败会变成异常。
- **世界就是地形。** 每个方块真实的碰撞盒通过一种新增到 Box3D 的体素形状参与碰撞：Stairs、Slab、Fence 和 Wall 的碰撞与方块完全一致，方块之间没有接缝，方块一改动立刻生效。Ice 很滑，Slime Block 会弹。
- **只加载需要的地形。** 16×16×16 的区块段只在运动的刚体周围加载，用完再卸载；刚体所在区块卸载时，刚体会被停放，直到区块回来。
- **实体参与模拟。** 刚体附近的实体变成会推动刚体的运动学刚体；刚体按质量把实体推回去；实体可以站在刚体上、随刚体移动、迈上刚体。
- **服务端权威的同步。** 标记为同步的刚体在服务端模拟，并出现在附近的客户端上，帧间平滑插值。可选客户端预测和回滚。
- **Minecraft 坐标。** 位置是双精度的，一直到世界边界都能保留方块内的小数部分。
- **快。** 一个线程上每 tick 能跑几千个刚体，一次方块改动约一微秒。见[性能](performance.md)。

## 结构

```mermaid
flowchart TD
    A["你的模组"] --> B["LevelPhysics<br/>每个 level、每一端一个"]
    A --> P["PhysicsWorld<br/>私有世界"]
    B --> T["TerrainStreamer<br/>方块变成体素段"]
    B --> E["EntityProxies<br/>实体变成运动学刚体"]
    B --> S["SyncedBodies<br/>服务端刚体同步到客户端"]
    B --> P
    T --> P
    E --> P
    P --> N["JNI 桥"]
    N --> X["Box3D<br/>带体素形状"]
```

| 层 | 包 | 内容 |
|---|---|---|
| 物理 API | `com.lowdragmc.minebox3d.physics` | `PhysicsWorld`、`Body`、`Shape`、关节、查询、事件。不依赖 Minecraft 类，可以直接在 JUnit 里用。 |
| Minecraft 接入 | `com.lowdragmc.minebox3d.mc` | 每个 level 的 `LevelPhysics`、地形流送、实体代理、同步、回滚。 |
| 原生库 | jar 里的 `natives/minebox3d/<os>-<arch>/` | Box3D 和 JNI 桥，每个平台一个库，启动时加载。 |

## 运行要求

| 项目 | 要求 |
|---|---|
| Minecraft | 1.21.1 |
| 加载器 | NeoForge 21.1.217 或更高 |
| Java | 21 |
| 平台 | Windows x64；Linux x64 与 arm64（glibc 2.28 或更高）；macOS 11 或更高，Apple 芯片与 Intel |

在其他平台上模组照常加载，但 `LevelPhysics.of` 返回 `null`，不会模拟任何东西；见[快速开始](getting-started.md#原生库缺失时)。

## 章节

- [快速开始](getting-started.md)：添加依赖，在 level 里创建第一个刚体。
- [物理 API](physics/index.md)：世界、[刚体与形状](physics/bodies-and-shapes.md)、[关节](physics/joints.md)、[查询与事件](physics/queries-and-events.md)、[多线程](physics/threading.md)。
- [Minecraft 接入](minecraft/index.md)：[地形](minecraft/terrain.md)、[实体](minecraft/entities.md)、[同步](minecraft/sync.md)、[调试](minecraft/debugging.md)。
- [性能](performance.md)：基准测试和运行方法。

## 许可

MineBox3D 以 MIT 许可发布。原生库包含 Box3D（MIT，© Erin Catto）以及 Box3D 自带的 MIT 许可代码，它们的许可声明以 `THIRD_PARTY_NOTICES_minebox3d.md` 随 jar 一起发布。
