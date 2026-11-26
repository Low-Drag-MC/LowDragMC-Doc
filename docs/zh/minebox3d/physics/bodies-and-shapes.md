# 刚体与形状

`Body` 是 `PhysicsWorld` 中的一个刚体。它有类型、变换和速度，但没有大小：它的 `Shape` 给它一个表面，并通过各自的密度给它质量。一个刚体可以有任意数量的形状。

```java
Body crate = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 4, 0));
Shape box = crate.createShape(new ShapeDef().density(500), Geometry.Box.of(0.5f, 0.5f, 0.5f));
```

## 刚体类型

| `BodyType` | 质量 | 由什么移动 | 用途 |
| --- | --- | --- | --- |
| `STATIC` | 无 | 只有 `setTransform` | 地面、墙，以及任何从不移动的东西。 |
| `KINEMATIC` | 无 | 你给它的速度，或 `setTargetTransform` | 升降台、门、平台，以及跟随动画的刚体。会推动动态刚体，自己从不被推动。 |
| `DYNAMIC` | 来自它的形状 | 重力、力、接触和关节 | 一切会下落、翻滚或摆动的东西。 |

::: warning 新建的 BodyDef 是静态的
`new BodyDef()` 在原点创建一个静态刚体。想让刚体下落，需要 `.type(BodyType.DYNAMIC)`。
:::

`setType(BodyType)` 修改已有刚体的类型。带有高度场形状的刚体必须保持静态，对它调用 `setType` 会抛出 `IllegalStateException`。

## BodyDef

`BodyDef` 以 Box3D 的默认值开始。它可以复用：创建刚体时只读取它，不保留任何东西。

| 字段 | 链式 setter | 默认值 | 含义 |
| --- | --- | --- | --- |
| `type` | `type(BodyType)` | `STATIC` | 见上文。 |
| `positionX`、`positionY`、`positionZ` | `position(x, y, z)`、`position(Vector3dc)` | 原点 | 世界位置，`double`。 |
| `rotationX` … `rotationW` | `rotation(x, y, z, w)`、`rotation(Quaternionfc)` | 单位旋转 | 必须是单位四元数。 |
| `linearVelocityX` … | `linearVelocity(x, y, z)` | `0` | m/s。 |
| `angularVelocityX` … | `angularVelocity(x, y, z)` | `0` | rad/s。 |
| `linearDamping`、`angularDamping` | `damping(linear, angular)` | `0` | 让刚体随时间减速。 |
| `gravityScale` | `gravityScale(float)` | `1` | `0` 时悬浮，负数时上升。 |
| `fixedRotation` | `fixedRotation(boolean)` | `false` | 刚体从不转动。 |
| `bullet` | `bullet(boolean)` | `false` | 也对运动的刚体做扫掠检测。用于小而快的刚体。 |
| `enableSleep` | `enableSleep(boolean)` | `true` | `false` 让刚体和它所在的岛（island）保持醒着。 |
| `awake` | `awake(boolean)` | `true` | 开始时醒着还是休眠。 |
| `enabled` | `enabled(boolean)` | `true` | 开始时是否参与模拟。 |
| `name` | `name(String)` | `null` | 用 `Body.name()` 读回。 |
| `userData` | `userData(long)` | `0` | 用 `Body.userData()` 读回。 |
| `sleepThreshold` | — | `0.05` m/s | 速度低于此值持续一段时间后，刚体可以休眠。 |
| `safetyFactor` | — | `0.5` | 连续碰撞的余量，`0.01` 到 `0.5`。 |
| `allowFastRotation` | — | `false` | 允许刚体的转速超过 Box3D 每步的上限，用于车轮。 |
| `enableContactRecycling` | — | `true` | 更快，但复用的接触点可能造成幽灵碰撞。角色请关掉它。 |

## 移动刚体

### 速度

```java
body.setLinearVelocity(0, 5, 0);                  // m/s
body.setAngularVelocity(0, 3.14f, 0);             // rad/s
Vector3f v = body.linearVelocity(new Vector3f());
Vector3f w = body.angularVelocity(new Vector3f());
Vector3f p = body.pointVelocity(x, y, z, new Vector3f()); // 刚体上位于某个世界坐标点的那一点的速度
```

每一步都会报告所有醒着的刚体的速度，所以读取速度不需要调用 Box3D。

### 力与冲量

| 方法 | 单位 | 持续时间 |
| --- | --- | --- |
| `applyForceToCenter(fx, fy, fz)` | N | 下一步 |
| `applyForce(fx, fy, fz, px, py, pz)` | N，作用在一个世界坐标点上；也会让刚体转动 | 下一步 |
| `applyTorque(tx, ty, tz)` | N·m，世界空间 | 下一步 |
| `applyLinearImpulseToCenter(ix, iy, iz)` | N·s | 立即生效 |
| `applyLinearImpulse(ix, iy, iz, px, py, pz)` | N·s，作用在一个世界坐标点上 | 立即生效 |
| `applyAngularImpulse(ix, iy, iz)` | N·m·s，世界空间 | 立即生效 |

它们都会唤醒刚体。Box3D 在每一步之后清除力和力矩。要持续推动，请在每一步之前重新施加力。

### 传送与修正

```java
body.setTransform(x, y, z, rotation);          // 传送并唤醒
body.setTransform(x, y, z, rotation, false);   // 传送，保持休眠
body.correctTransform(x, y, z, rotation, true); // 绘制成从帧起点开始的运动
```

`setTransform` 是传送。除非刚体是静态的，否则它会唤醒刚体，渲染插值也跟着跳过去。如果刚体只靠传送移动，而且不需要别的东西对它作出反应，例如一个查询用的体积，就传入 `wake = false`：查询同样能碰到休眠的刚体。

::: warning
用不唤醒的传送把刚体移进一个静止的刚体时，那个静止的刚体会一直休眠，直到别的东西唤醒它。
:::

旋转会被归一化。长度为零的旋转会抛出 `IllegalArgumentException`。

`toWorld(x, y, z, out)` 和 `toLocal(x, y, z, out)` 在刚体空间和世界之间转换点。`worldCenter(out)` 给出质心在世界中的位置。

### 运动学刚体

`setTargetTransform(x, y, z, rotation, timeStep)` 通过速度把运动学刚体驱动到一个位姿，所以它会推动路上碰到的东西。`timeStep` 是它到达目标可用的时间，通常是一个 tick：

```java
// 每 tick 一次，在这个 tick 的各步之前
lift.setTargetTransform(x, y + 0.1, z, new Quaternionf(), 1 / 20f);
```

和动态刚体一样，`position()` 在世界步进时改变，刚体也会被绘制成在运动。

::: warning
休眠的刚体如果这次移动的速度低于它的休眠阈值，就会在原地继续休眠。对运动学刚体调用 `setTransform` 是传送，不会推动任何东西。
:::

`BodyBatch` 在一次调用中驱动同一个世界里的许多运动学刚体，例如跟随动画的布娃娃骨骼：

```java
BodyBatch batch = new BodyBatch(bones); // 固定的一组刚体，同属一个世界
double[] transforms = new double[batch.size() * BodyBatch.TRANSFORM];
// 每个刚体：[px, py, pz, qx, qy, qz, qw]
batch.setTargetTransforms(transforms, 1 / 20f);
```

驱动任何刚体之前，所有值都会先经过检查。批处理里有已销毁的刚体时，`setTargetTransforms` 会抛出 `IllegalStateException`。读取位置不需要批处理：`Body.position` 不调用 Box3D。

## 休眠与启用

| 方法 | 含义 |
| --- | --- |
| `isAwake()`、`setAwake(boolean)` | 唤醒刚体或让它休眠，连同它所在的整个岛。 |
| `enableSleep(boolean)` | `false` 让刚体和它所在的岛保持醒着。 |
| `setSleepThreshold(float)` | m/s：速度低于此值持续一段时间后，刚体可以休眠。 |
| `setEnabled(boolean)`、`isEnabled()` | 禁用的刚体退出模拟：不移动、不碰撞，也不出现在查询中。 |

修改关节属性时，关节不会唤醒它的刚体。在休眠的刚体上修改马达或目标后，请调用 `Joint.wakeBodies()`。

## 固定旋转

`setFixedRotation(true)` 或 `BodyDef.fixedRotation` 让刚体完全不能转动。它的逆惯量为零，角速度始终为零。如果要让刚体保持直立但仍能绕一个轴转动，或者锁定它沿某个轴的移动，请使用[运动锁定关节](./joints.md#运动锁定关节)（`MotionLockJoint`）。

## 质量

动态刚体的质量、质心和惯量来自它的形状的密度。

```java
float kg = body.mass();
MassData data = body.massData(new MassData());

// 一段肢体，质量按模型设定，而不是由形状算出
MassData limb = new MassData().set(8, 0, 0.2f, 0).inertiaOf(0.05f);
body.setMassData(limb);

body.applyMassFromShapes(); // 恢复为按形状的密度计算
```

`setMassData` 一直有效，直到出现会更新质量的形状改动、类型改动，或调用 `applyMassFromShapes()`。惯量必须是对称半正定的，否则抛出 `IllegalArgumentException`。

## 用户数据与附加数据

| 数据 | 设置 | 读取 |
| --- | --- | --- |
| 一个名字 | `BodyDef.name(String)` | `body.name()` |
| 一个数字 | `BodyDef.userData(long)` | `body.userData()` |
| 任意对象，每个类一个 | `body.attach(Class, value)` | `body.attachment(Class)` |

附加数据以类为键，让多个模组在同一个刚体上各自保存数据。`Shape` 和 `Joint` 也支持附加数据。

```java
record Owner(UUID player) {}

body.attach(Owner.class, new Owner(playerId));
Owner owner = body.attachment(Owner.class); // 没有附加时为 null
body.attach(Owner.class, null);             // 移除它
```

## 销毁刚体

`body.destroy()` 销毁刚体，连同它的形状和关节。之后 `isValid()` 为 false，对它的调用会抛出 `IllegalStateException`。关闭世界会销毁其中所有的刚体。

`world.bodies()` 是实时视图：遍历它时不要创建或销毁刚体。`world.forEachBody(action)` 遍历的是快照，action 里可以创建和销毁刚体。

## 形状

`body.createShape(ShapeDef, Geometry)` 添加一个形状。几何体位于刚体自身的空间中。

### ShapeDef

| 字段 | 链式 setter | 默认值 | 含义 |
| --- | --- | --- | --- |
| `density` | `density(float)` | `1000` | kg/m³，即水的密度。 |
| `baseMaterial.friction` | `friction(float)` | `0.6` | 库仑摩擦。 |
| `baseMaterial.restitution` | `restitution(float)` | `0` | 弹性，通常为 0 到 1。 |
| `baseMaterial` | — | Box3D 的默认值 | 完整的 `SurfaceMaterial`。 |
| `materials` | — | `null` | 网格和高度场的逐三角形材质。 |
| `filter` | `filter(categoryBits, maskBits, groupIndex)` | 所有位 | 见[碰撞过滤](#碰撞过滤)。 |
| `sensor` | `sensor(boolean)` | `false` | 只产生重叠事件，没有碰撞响应。创建时确定。 |
| `enableContactEvents` | `enableContactEvents(boolean)` | `false` | 报告接触的开始和结束。 |
| `enableHitEvents` | `enableHitEvents(boolean)` | `false` | 报告高速撞击。 |
| `enableSensorEvents` | `enableSensorEvents(boolean)` | `false` | 在传感器上：报告事件。在其他形状上：能被传感器察觉。 |
| `enableCustomFiltering` | — | `false` | `BodyPairTable` 和刚体标签需要它。 |
| `explosionScale` | — | `1` | `explode` 推动这个形状的力度；`0` 表示完全不推。 |
| `updateBodyMass` | — | `true` | 添加形状时重新计算刚体的质量。 |
| `name` | `name(String)` | `null` | |

::: warning
`updateBodyMass = false` 时，请在下一步之前调用 `applyMassFromShapes()` 或 `setMassData`。否则 Box3D 的检查会在步进中失败，世界会[进入故障状态](./index.md#故障世界)。
:::

### 表面材质

`SurfaceMaterial` 描述表面在接触中的表现。

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `friction` | `0.6` | 库仑摩擦。 |
| `restitution` | `0` | 弹性。 |
| `rollingResistance` | `0` | 0 到 1。只对球体和胶囊体有效。 |
| `tangentVelocityX/Y/Z` | `0` | 传送带的速度，在形状的空间中，沿接触面方向。 |
| `userMaterialId` | `0` | 原样传到查询结果和事件里。Box3D 不读取它。 |
| `frictionCombine`、`restitutionCombine` | `null` | 两个表面的值如何合成一个。 |

两个表面都没有合成模式时，使用 Box3D 的规则：摩擦取 `√(a·b)`，弹性取较大者。只要有一个表面设置了模式，就取两者中在 `AVERAGE`、`MIN`、`MULTIPLY`、`MAX` 里排得靠后的那个；没有设置模式的表面按 `AVERAGE` 计。

```java
SurfaceMaterial ice = new SurfaceMaterial()
        .friction(0.02f)
        .combine(SurfaceMaterial.Combine.MIN, null); // 更滑的表面说了算
ShapeDef def = new ShapeDef();
def.baseMaterial = ice;
```

::: warning
MineBox3D 占用 `userMaterialId` 的最高字节。用到最高字节的 id 会被拒绝，抛出 `IllegalArgumentException`；请把 id 控制在 `SurfaceMaterial.USER_MATERIAL_BITS` 之内。
:::

### 修改已有形状

| 方法 | 说明 |
| --- | --- |
| `setGeometry(next, updateBodyMass)` | 形状、id、过滤和材质不变；它的接触会重建，刚体会被唤醒。不能改成高度场。 |
| `setDensity(density, updateBodyMass)` | |
| `setFriction`、`setRestitution`、`setSurfaceMaterial` | |
| `setMeshMaterial(index, material)` | 网格或高度场的某一个材质。 |
| `setFilter(filter, invokeContacts)` | 开销几乎和重新创建形状一样。 |
| `enableContactEvents`、`enableHitEvents`、`enableSensorEvents` | |
| `destroy(updateBodyMass)` | |

`Body.enableHitEvents(boolean)` 一次设置刚体所有形状的撞击事件开关。

## 几何体

`Geometry` 是一个 sealed 接口，有六个 record。每个都位于刚体自身的空间中。

| 几何体 | 创建方式 | 说明 |
| --- | --- | --- |
| `Sphere` | `new Geometry.Sphere(cx, cy, cz, radius)` | |
| `Capsule` | `new Geometry.Capsule(ax, ay, az, bx, by, bz, radius)` | 一个球沿 `a` 到 `b` 的线段扫过的形状。两端相距不到 5 mm 时变成 `Sphere`。 |
| `Box` | `Geometry.Box.of(hx, hy, hz)`、`Geometry.Box.of(hx, hy, hz, cx, cy, cz)` | 半边长。完整的构造函数还接收一个旋转 `qx, qy, qz, qw`。 |
| `Hull` | `Geometry.Hull.of(x0, y0, z0, x1, …)` | 至少四个不共面的点构成的凸包。 |
| `Mesh` | `Geometry.Mesh.of(MeshData)`、`new Geometry.Mesh(data, sx, sy, sz)` | 三角形，可按轴缩放。用于静态刚体。 |
| `HeightField` | `new Geometry.HeightField(HeightFieldData)` | 由高度值组成的网格。只能用于静态刚体。 |

球体、胶囊体、盒体和凸包是凸形状。它们有质量，查询也只接受它们作为查询形状。网格和高度场没有质量。

### 凸包

`Geometry.Hull` 保存的是 Box3D 用你给的点算出的凸包，而不是这些点本身：凸包内部的点会被丢弃，顶点超过 `Hull.MAX_VERTICES`（128）个的凸包会被简化。构不成凸包的点（例如四个共面的点）会抛出 `IllegalArgumentException`。不要修改 `points()` 返回的数组。

### 网格与 MeshData

`MeshData` 保存三角形，以及 Box3D 在三角形上建好的树，只构建一次。它不绑定到某个世界：同一个 `MeshData` 可以供多个世界里的形状使用。

```java
float[] vertices = {-5, 0, -5,  5, 0, -5,  5, 0, 5,  -5, 0, 5};
int[] indices = {0, 2, 1,  0, 3, 2}; // 从外侧看为逆时针
try (MeshData data = MeshData.create(vertices, indices, true)) {
    floor.createShape(new ShapeDef(), Geometry.Mesh.of(data));
} // 形状存在期间，原生数据会一直保留
```

- `identifyEdges = true` 让 Box3D 找出共享的边，这样刚体在由多个三角形拼成的平面上滑动时，不会被平面内部的边卡住。
- `MeshData.create(vertices, indices, materialIndices, identifyEdges)` 给每个三角形一个指向 `ShapeDef.materials` 的索引。
- 网格用于静态刚体。Box3D 也允许把它放在运动学刚体上。它不增加质量。

::: warning MeshData 的生命周期
用网格创建的每个形状里，Box3D 只保存一个指向网格的指针。`MeshData` 会统计这些形状：还有形状存活时，`close()` 只做个标记，最后一个形状消失时才释放它。没有形状时关闭的 `MeshData` 会立即释放，之后再用它创建新形状会抛出 `IllegalStateException`。没有 `close()` 就被丢弃的网格数据会在垃圾回收时释放，并留下一条警告。
:::

### 高度场与 HeightFieldData

```java
int n = 65;
float[] heights = new float[n * n]; // 索引为 z * countX + x
// 填入高度……
try (HeightFieldData data = HeightFieldData.create(heights, n, n, null, 1, 1, 1, 0, 32)) {
    Body field = world.createBody(new BodyDef().position(-32, 0, -32)); // 第一个点的位置
    field.createShape(new ShapeDef(), new Geometry.HeightField(data));
}
```

| 参数 | 含义 |
| --- | --- |
| `heights` | `countX * countZ` 个值，未缩放。 |
| `countX`、`countZ` | 沿 x 和 z 的点数，各至少 2 个，总数最多 4096 × 4096。 |
| `materials` | 每个格子一个，共 `(countX - 1) * (countZ - 1)` 个，是指向 `ShapeDef.materials` 的索引；`HeightFieldData.HOLE` 表示去掉这个格子。不需要时传 `null`。 |
| `scaleX`、`scaleY`、`scaleZ` | 点的间距和高度的缩放。必须为正。 |
| `minHeight`、`maxHeight` | 高度会被限制在这个范围内，并在范围内量化。 |

`HeightFieldData.create(heights, countX, countZ)` 不使用材质，缩放为 1，范围取高度值自身的范围。要拼接对齐的两个高度场应使用同一个范围。

高度场只能放在静态刚体上。在其他类型的刚体上创建会抛出 `Box3DException`。`HeightFieldData` 的生命周期规则与 `MeshData` 相同。

### 哪些形状之间会碰撞

对 Box3D 来说，盒体就是凸包。只有至少含一个动态刚体的一对才会碰撞：静态刚体和运动学刚体彼此之间从不碰撞。

| | 球体 | 胶囊体 | 盒体、凸包 | 网格 | 高度场 | 体素地形 |
| --- | --- | --- | --- | --- | --- | --- |
| 球体 | 是 | 是 | 是 | 是 | 是 | 是 |
| 胶囊体 | 是 | 是 | 是 | 是 | 是 | 是 |
| 盒体、凸包 | 是 | 是 | 是 | 是 | 是 | 是 |
| 网格 | 是 | 是 | 是 | 否 | 否 | 否 |
| 高度场 | 是 | 是 | 是 | 否 | 否 | 否 |

体素地形是 `VoxelGrid` 中的方块地形；见[地形](../minecraft/terrain.md)。

## 碰撞过滤

每个形状都有一个 `Filter`：

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `categoryBits` | 所有位 | 形状属于什么。通常只占一位。 |
| `maskBits` | 所有位 | 它接受和什么碰撞。 |
| `groupIndex` | `0` | 共享同一个非零组的形状：负数时从不碰撞，正数时总是碰撞。组的优先级高于位。 |

两个形状的类别都在对方的掩码中时，它们才会碰撞。新建的 `ShapeDef` 属于所有类别，也接受所有类别，所以在你收窄这些位之前，形状会和一切碰撞。

```java
long debrisBit = 1L << 20; // 在 level 的物理世界里，请改用 CollisionCategories.register

// 碎片和一切碰撞，但不和别的碎片碰撞
ShapeDef debris = new ShapeDef().filter(debrisBit, ~debrisBit, 0);

// 同一个布娃娃的肢体彼此从不碰撞；
// ragdollId 为 1、2、3……每个布娃娃一个
ShapeDef limb = new ShapeDef().filter(-1L, -1L, -ragdollId);
```

::: info level 物理世界中的位
在私有世界里，所有位都归你使用。在 level 的物理世界里，第 0 到 7 位属于 MineBox3D：地形和实体代理的类别在其中。你自己的类别请通过 `CollisionCategories.register` 获取位；见 [Minecraft 接入](../minecraft/index.md)。
:::

查询通过 `QueryFilter` 使用同样的位；见[查询与事件](./queries-and-events.md#查询过滤)。

要在特定刚体之间做更精细的控制：

| 工具 | 范围 |
| --- | --- |
| [`FilterJoint`](./joints.md#过滤关节与平行关节) | 一对刚体从不碰撞。 |
| `BodyPairTable` | 一组固定刚体中的任意配对，可在运行时修改。 |
| `Body.setTag`、`Body.setIgnoredTag` | 一个刚体从不和带有某个标签的刚体相遇。 |

### BodyPairTable

`BodyPairTable` 指定一组刚体中哪些配对从不碰撞，例如物理资产中被禁用的配对。Box3D 在自己的线程上询问它，由桥接层在 C 代码里回答，所以在 Java 端没有开销。

```java
ShapeDef def = new ShapeDef();
def.enableCustomFiltering = true; // 只有这些形状会被询问
// ……用 def 创建的形状来创建刚体

BodyPairTable table = new BodyPairTable(pelvis, thigh, shin); // 一开始所有配对都会碰撞
table.setCollides(0, 1, false); // pelvis 和 thigh：双向生效
table.apply();                  // 把改动交给 Box3D
```

- 只有用 `ShapeDef.enableCustomFiltering` 创建的形状才会被询问。一对中有一个形状开启就够了。
- 一个刚体最多只能在一个表中。
- `apply()` 也会作用于已经接触的配对：受影响的刚体会失去它们的接触，并在下一步重新找到。
- `destroy()` 移除这个表。关闭世界也会移除它。

### 刚体标签

`setIgnoredTag(tag)` 让一个刚体从不和 `setTag(tag)` 设为该标签的刚体相遇：不产生接触，用该标签发起的[盒体扫掠](./queries-and-events.md#盒体扫掠)也会穿过它。和刚体对表一样，它只对其中一个形状开启了 `enableCustomFiltering` 的配对有效。标签为 `0` 表示没有标签。

::: info
MineBox3D 给实体代理的标签设置了第 62 位。你自己的标签请保持第 62 位为 0。
:::

## 传感器

传感器形状报告与它重叠的东西，但从不推动任何东西。

```java
Shape zone = trigger.createShape(
        new ShapeDef().sensor(true).enableSensorEvents(true), Geometry.Box.of(2, 2, 2));
player.createShape(new ShapeDef().enableSensorEvents(true), Geometry.Box.of(0.3f, 0.9f, 0.3f));

Overlaps inside = new Overlaps();
int count = zone.sensorOverlaps(inside); // 截至上一步
```

- 传感器和来访的形状都需要开启 `enableSensorEvents`。
- 只有球体、胶囊体、盒体和凸包会被察觉，传感器自己所在刚体上的形状除外。
- 来访者必须通过传感器的过滤。
- 开始和结束事件出现在 `world.events()` 中；见[传感器事件](./queries-and-events.md#传感器事件)。

::: info
射线检测、形状投射和重叠检测把传感器形状当作普通形状看待。如果不想查到传感器，就给传感器一个单独的类别，并把它排除在查询的掩码之外。
:::

## 相关页面

- [关节](./joints.md)
- [查询与事件](./queries-and-events.md)
- [物理 API](./index.md)
