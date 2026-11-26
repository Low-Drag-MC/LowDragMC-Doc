# 查询与事件

查询向世界询问哪里有什么：射线碰到了什么，移动的形状会遇到什么，什么与一个体积重叠。事件告诉你步进期间发生了什么：开始或停止接触的形状、剧烈的撞击、传感器重叠，以及受力过大的关节。

两者都运行在可以使用该世界的线程上。步进期间 Box3D 不调用任何 Java 代码：事件在步进之后被复制出来，等你准备好时再读取。

## 在哪个世界里查询

本页的查询和事件都是 `PhysicsWorld` 的方法，示例里叫 `world`。它从哪里来，取决于你在做什么：

| 你在 | `world` 是 |
| --- | --- |
| 自己做模拟：不在 Minecraft 里，或者在测试中 | 你自己创建的世界 `PhysicsWorld.create(def)`。见[创建与关闭世界](./index.md#创建与关闭世界)。 |
| 查询一个 Minecraft level | 这个 level 在这一端的物理世界 `LevelPhysics.of(level).world()`。见 [Minecraft 接入](../minecraft/index.md)。 |

```java
// 在 level 的线程上：ServerLevel 是服务端线程，客户端是渲染线程
LevelPhysics physics = LevelPhysics.of(player.level()); // 原生库无法加载时为 null
if (physics != null) {
    PhysicsWorld world = physics.world();
    Vec3 eye = player.getEyePosition(), look = player.getLookAngle();
    CastResult hit = new CastResult();
    if (world.castRayClosest(eye.x, eye.y, eye.z, (float) look.x * 20, (float) look.y * 20, (float) look.z * 20,
            QueryFilter.ALL, hit)) {
        // 视线方向 20 m 内的刚体、方块或实体代理
    }
}
```

level 的物理世界里只有 MineBox3D 放进去的东西：

- **两端各有一个。** 服务端的里面是服务端创建的刚体；客户端的里面是它收到的同步刚体的副本，以及客户端自己创建的刚体。
- **只有加载了地形的地方才有方块**：需要地形的刚体周围，以及 `terrain().request` 请求过的地方。离所有刚体都很远的射线会直接穿过方块。见[地形](../minecraft/terrain.md#按需流送)。只想查方块，请用 Minecraft 的 `level.clip`。
- **只有刚体附近才有实体**，以代理的形式存在。见[实体](../minecraft/entities.md)。用 `QueryFilter.only(~CollisionCategories.ENTITY)` 可以把它们排除。

## 结果对象

查询把结果写进结果对象。结果对象创建一次，之后反复传入。它们会按需扩容，此后不再分配内存。

| 类 | 由谁填充 | 内容 |
| --- | --- | --- |
| `CastResult` | `castRayClosest`、`castShapeClosest`、`Body.castRay`、`Body.castShape`、`Shape.castShape` | 最近的命中（如果有）。 |
| `CastHits` | `castRay`、`castShape` | 所有命中，最近的在前，每个形状一个。 |
| `Overlaps` | `overlapShape`、`overlapAABB`、`Shape.sensorOverlaps` | 找到的形状。 |
| `BoxSweep` | `sweepBox` | 扫掠的盒体第一次接触的位置，或者盒体怎样从起始时所在的形状中出来。 |
| `MoverPlanes` | `collideMover` | 胶囊体周围的碰撞平面。 |
| `ContactPoints` | `Body.contactPoints` | 刚体与其他东西接触的位置。 |

- 结果按索引读取：`hits.normal(i, out)`、`hits.shape(i)`。索引越界会抛出 `IndexOutOfBoundsException`。没有命中的 `CastResult` 的访问方法也会抛出；请先检查返回的 `boolean` 或 `hasHit()`。
- 结果在下一次被填充之前有效。每种用途各留一个，不要在线程之间共享。
- 命中体素地形时 `shape(i)` 为 `null`，因为地形没有 `Shape`；命中的形状之后被销毁时也是如此。命中地形时，`isTerrain(i)` 为 true，`cell(i, out)` 给出方块所在的格子。
- `CastHit` 是表示一次命中的不可变 record。`CastResult.toHit()` 和 `CastHits.toHit(i)` 把一次命中复制成 `CastHit`。返回 `CastHit` 或 `null` 的重载会分配内存，适合不是每 tick 都运行的代码。

## 查询过滤

每个世界查询都接收一个 `QueryFilter(categoryBits, maskBits)`。形状的类别在查询的掩码中，并且查询的类别在形状的掩码中时，查询才能看到这个形状。这与[碰撞过滤](./bodies-and-shapes.md#碰撞过滤)是同一条规则，只是作用在查询和形状之间。

| 过滤 | 能看到 |
| --- | --- |
| `QueryFilter.ALL` | 所有形状，类别或掩码为零的形状除外。 |
| `QueryFilter.only(maskBits)` | 属于 `maskBits` 中某个类别的形状。 |
| `new QueryFilter(categoryBits, maskBits)` | 查询本身属于 `categoryBits`，用于掩码排除了某些类别的形状。 |

射线检测、形状投射和重叠检测都包括传感器形状。被禁用的刚体不会被看到。

## 射线检测

```java
CastResult hit = new CastResult(); // 保留它，之后再次传入
// 从眼睛出发，沿视线方向 20 m：平移量是整条射线，不是单位向量
if (world.castRayClosest(eye.x, eye.y, eye.z, look.x * 20, look.y * 20, look.z * 20, QueryFilter.ALL, hit)) {
    Vector3d point = hit.point(new Vector3d());
    Vector3f normal = hit.normal(new Vector3f());
    Body body = hit.body(); // 在体素地形上为 null
}
```

- 射线从原点（`double`）出发，沿平移量（`float`）前进。`fraction()` 表示命中点在射线上的位置比例，0 到 1。
- `castRayClosest` 会忽略射线起点所在的形状，包括起点在形状表面上的情况。
- `castRay(…, CastHits out)` 找出射线经过的所有形状，最近的在前，每个形状一个命中，并返回命中数。体素地形的一个区块段算作一个形状。

```java
CastHits hits = new CastHits();
int count = world.castRay(ox, oy, oz, tx, ty, tz, QueryFilter.ALL, hits);
for (int i = 0; i < count; i++) {
    if (hits.isTerrain(i)) {
        // 位于 (hits.cellX(i), hits.cellY(i), hits.cellZ(i)) 的方块
    }
}
```

## 形状投射

形状投射让一个凸 `Geometry` 沿平移量移动，并报告它遇到的东西。

```java
Geometry ball = new Geometry.Sphere(0, 0, 0, 0.25f);
CastResult hit = new CastResult();
boolean met = world.castShapeClosest(ball, x, y, z, new Quaternionf(), 0, -5, 0, QueryFilter.ALL, hit);
```

- 查询形状放在 `(x, y, z)`，按旋转转动，再沿平移量移动。没有旋转参数的重载不转动它。
- 只有球体、胶囊体、盒体和凸包能投射。网格或高度场会抛出 `IllegalArgumentException`。
- 与射线不同，起始时已经接触某物的形状会在比例 0 处命中它。
- 投射会停在离表面最多一个线性容差（linear slop，5 mm）的地方。需要精确接触时，请使用 [`sweepBox`](#盒体扫掠)。
- 体素地形只在方块面朝向空处的那一侧被命中。
- `castShape(…, CastHits out)` 报告遇到的每个形状，最近的在前，每个形状一个命中。
- 带 `long tag` 参数的重载会穿过 `ignoredTag` 等于该标签的刚体；见[刚体标签](./bodies-and-shapes.md#刚体标签)。

## 重叠检测

```java
Overlaps found = new Overlaps();
int count = world.overlapShape(new Geometry.Sphere(0, 0, 0, 3), x, y, z, QueryFilter.ALL, found);
for (int i = 0; i < count; i++) {
    Body body = found.body(i); // 体素地形为 null
    if (body != null && body.type() == BodyType.DYNAMIC) {
        // ...
    }
}
```

| 方法 | 精度 |
| --- | --- |
| `overlapShape(geometry, x, y, z, [rotation,] filter, out)` | 精确。只支持凸几何体。体素地形按区块段计。 |
| `overlapAABB(minX, minY, minZ, maxX, maxY, maxZ, filter, out)` | Box3D 的粗检测阶段（broad phase）：包围盒可能与这个盒子重叠的形状。开销小，但找到的形状可能根本没有碰到这个盒子。用它为精确查询找候选。 |

`overlapAABB` 在某个最小值大于对应的最大值时抛出 `IllegalArgumentException`。粗检测的包围盒是放大过的，并以 `float` 保存，所以离原点越远越粗略。

## 盒体扫掠

`sweepBox` 精确地扫掠一个带旋转的盒体，用于让盒体始终贴着脚下物体的角色移动器。

```java
BoxSweep sweep = new BoxSweep();
boolean hit = world.sweepBox(
        x, y, z, new Quaternionf(), // 盒体的中心和旋转
        0.3f, 0.9f, 0.3f,           // 半边长
        dx, dy, dz,                 // 移动量
        QueryFilter.ALL,
        true,                       // ignoreExits：盒体起始时位于其中、并向外移出的形状不算遇到
        null,                       // ignore：完全不会遇到的刚体，例如载着盒体的平台
        sweep);
if (hit) {
    double fraction = sweep.fraction();
    Vector3f normal = sweep.normal(new Vector3f()); // 从形状指向盒体
}
```

与 `castShapeClosest` 不同，盒体停在接触的位置，而不是差一个容差的地方。仅仅接触不算命中，除非盒体朝表面里移动。起始时位于形状内部的盒体会报告 `startPenetrating()`，`normal` 和 `depth()` 给出出来的最短路径。每个形状都在它所属刚体的坐标系中计算，所以离原点很远时，结果和原点附近一样精确。

::: warning 扫掠能遇到什么
`sweepBox` 能遇到盒体、凸包、球体、胶囊体、网格和高度场。它遇不到体素地形和传感器。
:::

在结果参数之前带 `long tag` 参数的重载会穿过 `ignoredTag` 等于该标签的刚体。

## 角色移动器平面

`collideMover` 返回胶囊体周围的碰撞平面，这是 Box3D 的角色移动器查询：

```java
MoverPlanes planes = new MoverPlanes();
// 位于 (x, y, z) 的胶囊体，两端分别在其上方 0.3 m 和 1.5 m，半径 0.3 m
int count = world.collideMover(x, y, z, 0, 0.3f, 0, 0, 1.5f, 0, 0.3f, QueryFilter.ALL, planes);
Vector3f normal = new Vector3f();
for (int i = 0; i < count; i++) {
    planes.normal(i, normal);
    float offset = planes.offset(i); // 沿法线方向，相对 (x, y, z)
}
```

胶囊体的两端相对原点给出。每个平面有一条法线、一个偏移量和一个点，偏移量和点都相对原点，另外还记录它来自哪个形状或地形格子。怎样把这些平面变成一次移动，由你的代码决定。

## 针对单个刚体或形状的查询

| 方法 | 回答 |
| --- | --- |
| `body.castRay(ox, oy, oz, tx, ty, tz, filter, out)` | 沿射线最近的、属于这个刚体的形状。 |
| `body.castShape(geometry, x, y, z, rotation, tx, ty, tz, filter, out)` | 对这个刚体的形状做投射，返回最近的命中。 |
| `body.overlaps(geometry, x, y, z, rotation, filter)` | 几何体是否与这个刚体的某个形状重叠。 |
| `body.closestPoint(x, y, z, out)` | 刚体的凸形状上离某个世界坐标点最近的点。返回距离，在内部时为 `0`，没有凸形状时为 `Float.POSITIVE_INFINITY`。 |
| `shape.closestPoint(x, y, z, out)` | 同上，针对一个形状。 |
| `shape.castShape(geometry, x, y, z, rotation, tx, ty, tz, canEncroach, out)` | 只对这个形状投射。传感器也会像普通形状一样被命中。 |

开启 `canEncroach` 时，`Shape.castShape` 按 Box3D 在刚体之间移动盒体的方式移动：已经接触这个形状的投射形状，只有向它里面移动时才会命中它。对网格或高度场，球体和胶囊体不能使用这种方式，否则抛出 `IllegalArgumentException`。

## 世界事件

`world.events()` 返回当前帧的 `WorldEvents`：

| 列表 | 条目 | 何时出现 |
| --- | --- | --- |
| `contactBegins()` | `ContactBegin(shapeA, shapeB, shapeIdA, shapeIdB)` | 两个形状开始接触。 |
| `contactEnds()` | `ContactEnd(…)` | 两个形状停止接触，或其中一个被销毁。 |
| `contactHits()` | `ContactHit(…)` | 两个形状相遇的速度超过世界的撞击阈值。 |
| `sensorBegins()` | `SensorBegin(sensor, visitor, sensorId, visitorId)` | 一个形状开始与传感器重叠。 |
| `sensorEnds()` | `SensorEnd(…)` | 一个形状停止与传感器重叠，或其中一个被销毁。 |
| `jointEvents()` | `JointEvent(joint, jointId)` | 关节超过了它的力或力矩阈值，每步一次。见[关节事件](./joints.md#关节事件)。 |

世界还保存：

| 方法 | 返回 |
| --- | --- |
| `movedBodies()` | 自帧开始以来移动过的刚体列表的副本。 |
| `bodiesThatFellAsleep()` | 在这一帧的任一步中进入休眠、并且仍在休眠的刚体。 |

### 读取事件

事件从 `beginInterpolationFrame()` 起在每一步中累积。请在这一帧的各步之后读取：

```java
world.beginInterpolationFrame();
for (int i = 0; i < 3; i++) {
    world.step(1 / 60f, 4);
}
for (WorldEvents.ContactHit hit : world.events().contactHits()) {
    if (hit.approachSpeed() > 5) {
        // 在 (hit.x(), hit.y(), hit.z()) 处的一次剧烈撞击
    }
}
```

::: warning 列表是实时的
这些列表是视图，下一次 `beginInterpolationFrame()` 会清空它们。要保留的内容请复制出来，例如用 `List.copyOf`。从不开始新帧的世界只保留最后一步的事件。
:::

形状在复制事件时查找。在两步之间被销毁的形状，仍会出现在下一步之后 Box3D 为它报告的结束事件中。形状为 `null` 但带有 id 的，是体素地形。

### 开启事件

所有事件默认关闭。一对形状中只要有一个要求报告，Box3D 就会报告这一对。

| 事件 | 开关 | 补充 |
| --- | --- | --- |
| 接触开始和结束 | `ShapeDef.enableContactEvents`、`Shape.enableContactEvents` | |
| 撞击 | `ShapeDef.enableHitEvents`、`Shape.enableHitEvents`、`Body.enableHitEvents` | 速度要超过 `WorldDef.hitEventThreshold`，默认 1 m/s。用 `world.setHitEventThreshold` 修改。 |
| 传感器开始和结束 | `ShapeDef.enableSensorEvents` | 传感器和来访的形状都要开启。 |
| 关节事件 | `JointDef.thresholds(force, torque)` | |

### 接触撞击

`ContactHit` 带有两个形状相遇的位置（`x`、`y`、`z`）、从 A 指向 B 的法线、以 m/s 为单位的 `approachSpeed`，以及两个表面的 `userMaterialId`，分别为 `materialA` 和 `materialB`。一方是体素地形时，`terrainSide` 指出是哪一方（`1` 是 A，`2` 是 B，`0` 表示都不是），`onTerrain()` 为 true，`cellX`、`cellY`、`cellZ` 指明是哪个方块。

### 传感器事件

```java
for (WorldEvents.SensorBegin begin : world.events().sensorBegins()) {
    if (begin.sensor() == zone && begin.visitor() != null) {
        Body entered = begin.visitor().body();
    }
}
```

传感器只察觉开启了 `enableSensorEvents` 的球体、胶囊体、盒体和凸包。`Shape.sensorOverlaps(Overlaps)` 列出截至上一步位于传感器内的形状。见[传感器](./bodies-and-shapes.md#传感器)。

## 接触点

`body.contactPoints(ContactPoints out)` 列出截至上一步刚体与其他东西接触的位置：

| 访问方法 | 含义 |
| --- | --- |
| `normal(i, out)` | 从另一个形状指向这个刚体。 |
| `separation(i)` | 重叠时为负。 |
| `normalImpulse(i)` | 上一个子步的冲量，N·s。 |
| `totalNormalImpulse(i)` | 整个上一步的冲量，包括每个子步和反弹，N·s。 |
| `normalVelocity(i)` | 两个刚体沿法线相互靠近的速度，m/s，靠近时为负。只有两个形状之一开启了撞击事件时才会保存；否则为 `0`。 |
| `anchor(i, out)` | 这个刚体上的点，相对它的质心。 |
| `otherShape(i)`、`otherShapeId(i)`、`isTerrain(i)`、`cell(i, out)` | 它接触的是什么。 |

## 爆炸

`explode(x, y, z, radius, falloff, impulsePerArea)` 把 `radius + falloff` 范围内所有动态刚体的球体、胶囊体、盒体和凸包向外推。冲量等于 `impulsePerArea`（N·s/m²）乘以形状朝向爆炸中心的面积，并在 `falloff` 范围内逐渐衰减到零。`impulsePerArea` 为负时向内拉。

```java
world.explode(x, y, z, 4, 2, 800);              // 所有类别
world.explode(x, y, z, 4, 2, 800, DEBRIS_BITS); // 只影响这些类别中的形状
```

每个形状的 `ShapeDef.explosionScale` 缩放它分到的冲量；`0` 表示不受影响。爆炸会唤醒它推动的东西。网格、高度场和地形不会被推动。

## 性能分析

```java
Profile profile = world.profile(new Profile()); // 上一步各阶段的耗时，ms
float solving = profile.solve;

int[] counters = new int[6];
float stepMs = world.counters(counters); // [刚体, 形状, 接触, 关节, 岛, 醒着的接触]
int awake = world.awakeBodyCount();
```

`Profile` 为步进的每个阶段各有一个字段：`step`、`pairs`、`collide`、`solve`、`refit`、`sensors` 等。实测数据见[性能](../performance.md)。

## 相关页面

- [刚体与形状](./bodies-and-shapes.md)
- [关节](./joints.md)
- [多线程](./threading.md)
- [物理 API](./index.md)
