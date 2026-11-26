# 物理 API

物理 API 把 Box3D 引擎绑定到 Java。它与 Minecraft 无关：你创建一个 `PhysicsWorld`，加入刚体、形状和关节，推进它，再读出每样东西到了哪里。[Minecraft 接入](../minecraft/index.md)建立在它之上，把 level 的地形和实体流送进这样的世界。

所有类都在 `com.lowdragmc.minebox3d.physics` 中。向量和旋转使用 JOML 类型：`Vector3d`、`Vector3f`、`Quaternionf`。

## API 的组成

```mermaid
flowchart LR
    WD["WorldDef"] --> W["PhysicsWorld"]
    BD["BodyDef"] --> B["Body"]
    SD["ShapeDef + Geometry"] --> S["Shape"]
    JD["JointDef"] --> J["Joint"]
    W --> B
    B --> S
    W --> J
    J -.->|连接两个| B
    W --> Q["查询"]
    Q --> R["CastResult, CastHits, Overlaps"]
    W --> E["WorldEvents"]
    W --> V["VoxelGrid"]
```

| 对象 | 职责 |
| --- | --- |
| `PhysicsWorld` | 一个 Box3D 世界。拥有其中的刚体、关节和地形，负责步进、回答查询和收集事件。 |
| `Body` | 一个刚体：静态、运动学或动态。持有它的形状以及它参与的关节。 |
| `Shape` | 刚体上的一个碰撞体，由一个 `Geometry`（球体、胶囊体、盒体、凸包、网格或高度场）构成。 |
| `Joint` | 两个刚体之间的约束。共有 13 种。 |
| `WorldEvents` | 一帧内各步收集到的接触、撞击、传感器重叠和关节报告。 |
| `VoxelGrid` | 切成 16 × 16 × 16 区块段的方块地形。见[地形](../minecraft/terrain.md)。 |

每个 `*Def` 类都是可复用的定义。新建的定义带有 Box3D 自己的默认值；创建对象时只读取它，不保留任何东西。

## 最小示例

一个地面盒体，一个下落的木箱，推进一秒：

```java
try (PhysicsWorld world = PhysicsWorld.create(new WorldDef().gravity(0, -10, 0))) {
    Body ground = world.createBody(new BodyDef()); // 静态，位于原点
    ground.createShape(new ShapeDef(), Geometry.Box.of(10, 0.5f, 10));

    Body crate = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 4, 0));
    crate.createShape(new ShapeDef().density(500).friction(0.6f), Geometry.Box.of(0.5f, 0.5f, 0.5f));

    for (int tick = 0; tick < 20; tick++) {
        world.beginInterpolationFrame();
        for (int i = 0; i < 3; i++) {
            world.step(1 / 60f, 4); // 三步、每步 1/60 秒，构成一个 20 Hz 的 tick
        }
    }
    Vector3d at = crate.position(new Vector3d()); // y 约为 1：静止在地面上
}
```

## 创建与关闭世界

`PhysicsWorld.create(WorldDef)` 创建一个世界。`PhysicsWorld` 实现了 `AutoCloseable`：`close()` 销毁世界及其中的一切（刚体、形状、关节、刚体对表和体素网格）。指向已关闭世界的句柄会报告 `isValid() == false`，调用它们会抛出 `IllegalStateException`。

MineBox3D 构建 Box3D 时，每个进程有 1,024 个世界槽位。槽位全部占满时，`create` 抛出 `Box3DException`。没有调用 `close()` 就被丢弃的世界，会在被垃圾回收后释放，同时在日志里留下一条警告；在此之前它一直占着槽位。请自己关闭世界；见[多线程](./threading.md#关闭与垃圾回收)。

::: warning 同一时间只有一个线程
世界属于创建它的线程，除非它的 `WorldDef.threadMode` 另有规定。其他线程的每次调用都会抛出 `WrongThreadException`，`close()` 也不例外。见[多线程](./threading.md)。
:::

### 单位

MineBox3D 沿用 Box3D 的单位：一格就是一米。

| 物理量 | 单位 |
| --- | --- |
| 长度、位置 | m（一格） |
| 质量 | kg |
| 时间 | s |
| 角度 | 弧度 |
| 力、力矩 | N、N·m |
| 冲量 | N·s |

世界位置是 `double`，因为 Minecraft 的坐标可达三千万。Box3D 以双精度构建，所以远离原点的刚体和原点附近的刚体碰撞得一样精确。刚体自身空间中的偏移、速度和力是 `float`。

## 步进

`step(timeStep, subStepCount)` 让世界前进 `timeStep` 秒，分成 `subStepCount` 个子步求解。时间步长请保持固定。默认情况下，[Minecraft 接入](../minecraft/index.md)每 tick 用 `step(1 / 60f, 4)` 推进每个 level 三次，本章的示例也这样做。

`timeStep` 必须大于等于零，`subStepCount` 至少为 1，否则抛出 `IllegalArgumentException`。

步进期间 Box3D 不调用任何 Java 代码。接触、传感器重叠和关节报告在每步之后被复制出来，你从 `world.events()` 读取它们。见[查询与事件](./queries-and-events.md#世界事件)。

## 世界设置

`WorldDef` 对应 Box3D 的 `b3WorldDef`。下面是大多数世界会用到的设置：

| 字段 | 链式 setter | 默认值 | 含义 |
| --- | --- | --- | --- |
| `gravityX`、`gravityY`、`gravityZ` | `gravity(x, y, z)` | `(0, -10, 0)` | m/s²。Box3D 本身没有“向上”的方向。 |
| `enableSleep` | `enableSleep(boolean)` | `true` | 静止的刚体会进入休眠，被唤醒前没有任何开销。 |
| `enableContinuous` | `enableContinuous(boolean)` | `true` | 对高速的动态刚体做针对静态刚体的扫掠检测，防止它们穿过去。 |
| `workerCount` | `workerCount(int)` | `0` | 推进这个世界的线程数，包括调用步进的线程。`0` 和 `1` 表示只用步进线程。 |
| `threadMode` | `threadMode(ThreadMode)` | `OWNER_THREAD` | 世界在线程之间如何共享。创建世界时确定。 |

`workerCount` 大于 1 时，Box3D 会专门为这个世界启动线程。只有大型世界才值得这样做。调高之前请先阅读[大型世界的工作线程](./threading.md#大型世界的工作线程)。

其他 `WorldDef` 字段没有链式 setter：

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `restitutionThreshold` | `1` m/s | 低于此速度的碰撞不反弹。 |
| `hitEventThreshold` | `1` m/s | 低于此速度的碰撞不产生撞击事件。 |
| `contactHertz`、`contactDampingRatio`、`contactSpeed` | `30`、`10`、`3` m/s | 接触把重叠的形状推开的力度。 |
| `maximumLinearSpeed` | `400` m/s | 任何刚体都不会比这更快。 |
| `staticBodyCapacity`、`dynamicBodyCapacity`、… | `0` | 初始容量，避免运行时扩容。 |

有几项设置可以在运行中的世界上修改：`setGravity`、`enableSleeping`、`enableContinuous`、`setRestitutionThreshold`、`setHitEventThreshold`、`setMaximumLinearSpeed` 和 `setContactTuning(hertz, dampingRatio, contactSpeed)`。

## 渲染插值

刚体保存两个变换：当前帧开始时它在哪里，以及它现在在哪里。绘制时取两者之间的值。

1. 每个插值帧开始时调用一次 `beginInterpolationFrame()`。在 Minecraft 里，一帧就是一个 tick。
2. 按这一帧的需要步进任意次。
3. 渲染时读取 `renderPosition(partial, out)` 和 `renderRotation(partial, out)`。`partial = 0` 是帧的开始，`1` 是现在。

```java
// 每个 tick，在世界的线程上
world.beginInterpolationFrame();
for (int i = 0; i < 3; i++) {
    world.step(1 / 60f, 4);
}

// 每个渲染帧，传入 Minecraft 的 partial tick
Vector3d pos = body.renderPosition(partialTick, new Vector3d());
Quaternionf rot = body.renderRotation(partialTick, new Quaternionf());
```

- `position(out)` 和 `rotation(out)` 给出刚体现在的位置和旋转。它们不调用 Box3D。
- 一帧内没有移动的刚体会静止绘制，不会重放它上一次的运动。
- `Body.setTransform` 是传送：帧的起点也跟着跳过去。`Body.correctTransform` 则绘制成从帧起点开始的运动。
- `movedBodies()`、`bodiesThatFellAsleep()` 和 `events()` 收集这一帧所有步的结果。从不开始新帧的世界只保留最后一步的事件，其中的刚体也从不更新帧起点。

## 错误

| 出了什么问题 | 抛出什么 |
| --- | --- |
| Box3D 不能接受的参数：NaN、负半径、不是单位四元数的旋转、最小值大于最大值 | `IllegalArgumentException`，在任何数据到达 Box3D 之前抛出 |
| 调用来自当前不能使用该世界的线程 | `WrongThreadException` |
| 在已关闭的世界上，或在已销毁的刚体、形状、关节上调用 | `IllegalStateException` |
| 调用期间 Box3D 断言失败，或 Box3D 无法完成调用（没有空闲的世界槽位、内存不足、动态刚体上的高度场） | `Box3DException` |
| 原生库无法加载 | `PhysicsWorld.create` 和每个定义类的构造函数抛出 `IllegalStateException` |

Box3D 自己遇到断言失败时会触发调试器中断，在游戏里就是进程直接退出，没有堆栈跟踪。MineBox3D 会捕获断言，让 Box3D 完成这次调用，然后抛出 `Box3DException`，其中带有 Box3D 的断言条件和源代码行。Java 端会先检查参数，所以出现 `Box3DException` 意味着缺了某项检查，或者世界早已处于错误状态。这不是可恢复的错误。

### 故障世界

`step` 抛出的 `Box3DException` 会让世界进入故障状态。`isFaulted()` 变为 true，之后每次 `step` 都会抛出 `IllegalStateException`，原始异常作为它的 cause。

```java
try {
    world.step(1 / 60f, 4);
} catch (Box3DException e) {
    LOGGER.error("physics failed and stopped", e); // 此时 world.isFaulted() 为 true
    world.close();
}
```

在故障世界里，销毁刚体、形状、关节或刚体对表只会在 Java 端放开它们，Box3D 要到世界关闭时才释放。查询仍然能碰到这些被放开的对象，所以请尽快关闭故障世界。

::: warning 工作线程
`workerCount` 大于 1 时，在 Box3D 自己的线程上失败的断言只会记入日志。它不会抛出异常，也不会让世界进入故障状态。
:::

## 加载原生库

MineBox3D 模组启动时加载原生库。加载失败时，模组会在日志中记录原因，物理功能保持禁用。每个定义类的构造函数和 `PhysicsWorld.create` 也会调用 `NativeLibrary.load()`，所以 JUnit 测试这样的普通 Java 代码不需要额外步骤。

`com.lowdragmc.minebox3d.natives.NativeLibrary`：

| 方法 | 含义 |
| --- | --- |
| `load()` | 每个进程只加载一次。失败之后，每次调用都会抛出带有原因的 `IllegalStateException`。 |
| `tryLoad()` | 同上，但失败时返回 `false`，不抛出异常。 |
| `isLoaded()` | 原生库是否已加载。 |
| `failure()` | 加载失败的原因，或 `null`。 |
| `platform()` | jar 中文件夹所用的 `<os>-<arch>` 名称，例如 `windows-x86_64`。 |
| `loadedFrom()` | 实际加载的文件，或 `null`。 |

用 `tryLoad()` 保护可选的物理功能：

```java
if (!NativeLibrary.tryLoad()) {
    LOGGER.warn("no physics on {}", NativeLibrary.platform(), NativeLibrary.failure());
    return;
}
```

发布版 jar 带有 `windows-x86_64`、`linux-x86_64`、`linux-aarch64`、`macos-x86_64` 和 `macos-aarch64` 的原生库。第一次使用时，原生库被复制到 `<java.io.tmpdir>/minebox3d/<hash>/` 并从那里加载。要加载其他构建，把系统属性 `minebox3d.native.path` 设为该库文件。

## 本章内容

- [刚体与形状](./bodies-and-shapes.md)：刚体类型、移动刚体、质量、形状、几何体、过滤和传感器。
- [关节](./joints.md)：所有关节类型、约束关节及其批处理、关节事件。
- [查询与事件](./queries-and-events.md)：射线检测和形状投射、重叠检测、盒体扫掠、角色移动器平面、世界事件、爆炸和性能分析。
- [多线程](./threading.md)：线程模式、在多个线程上运行多个世界、工作线程、清理。

相关页面：[MineBox3D](../index.md)、[快速开始](../getting-started.md)、[Minecraft 接入](../minecraft/index.md)、[性能](../performance.md)。
