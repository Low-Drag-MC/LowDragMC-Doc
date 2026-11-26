# 关节

关节约束两个刚体之间的相对运动，比如铰链、球窝、绳索、滑轨。你用一个 `JointDef` 子类描述它，再用 `world.createJoint(def)` 创建，得到对应的 `Joint` 子类。

```java
RevoluteJoint hinge = world.createJoint(new RevoluteJointDef()
        .bodies(post, door)
        .worldFrame(0, 1, 0, new Quaternionf().rotateX((float) -Math.PI / 2)) // 坐标系 z 轴朝上：竖直的铰链
        .limits(-1.5f, 0));
```

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/joints.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/joints.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/joints.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>七节胶囊用球关节连成链，末端挂着一个破拆球，荡过去撞进一面木箱墙。接着，一座用铰链关节连起木板的桥被落下的木箱压得下沉。</figcaption>
</figure>

## 关节类型

| `JointType` | 定义 | 作用 |
| --- | --- | --- |
| `REVOLUTE` | `RevoluteJointDef` | 铰链关节：刚体 B 绕两个坐标系共有的 z 轴转动。用于合页、门、肘部。 |
| `SPHERICAL` | `SphericalJointDef` | 球关节：刚体 B 绕共有的一点自由转动，限制在一个锥形和一个扭转范围内。用于肩、髋、锁链。 |
| `DISTANCE` | `DistanceJointDef` | 距离关节：让两个点保持一定距离，可以是刚性的，也可以像弹簧，带限位和马达。用于杆、绳、弹簧。 |
| `WELD` | `WeldJointDef` | 焊接关节：把两个刚体固定在一起，可以是刚性的，也可以像弹簧。 |
| `PRISMATIC` | `PrismaticJointDef` | 滑动关节：刚体 B 沿坐标系 A 的 x 轴滑动，不转动。用于活塞、推拉门。 |
| `WHEEL` | `WheelJointDef` | 车轮关节：车身（刚体 A）上的一个车轮（刚体 B），带旋转、悬挂和转向。 |
| `MOTOR` | `MotorJointDef` | 马达关节：把刚体 B 驱动到相对刚体 A 的某个位姿和速度。用于跟随动画的刚体。 |
| `FILTER` | `FilterJointDef` | 过滤关节：没有约束，只阻止两个刚体彼此碰撞。 |
| `PARALLEL` | `ParallelJointDef` | 平行关节：一个让坐标系 B 的 z 轴与坐标系 A 的 z 轴保持平行的弹簧。用于让刚体保持直立。 |
| `MOTION_LOCK` | `MotionLockJointDef` | 运动锁定关节：锁定刚体 B 沿坐标系 A 各轴的移动，并把它的转动限制为绕坐标系 A 的 z 轴。 |
| `MOVER` | `MoverJointDef` | 移动器关节：Box3D 动态角色移动器的驱动部分，在坐标系 B 的 xz 平面内驱动到某个速度，力有上限。实验性。 |
| `POGO` | `PogoJointDef` | 弹跳杆关节：Box3D 动态角色移动器的弹簧部分，把刚体撑离地面。实验性。 |
| `CONSTRAINT` | `ConstraintJointDef` | 约束关节：MineBox3D 的可配置关节，六个自由度各自可以自由、受限或锁定，并带驱动。 |

## 创建关节

### 坐标系

关节在两个坐标系之间度量，每个刚体上一个。每个坐标系是刚体自身空间中的一个位置和一个旋转，从刚体原点算起（不是质心，因为质心会随形状改变而移动）。每种关节用自己的方式解读这两个坐标系。例如，铰链关节绕两个坐标系共有的 z 轴转动，滑动关节沿坐标系 A 的 x 轴滑动。

放置关节的常用方式是 `worldFrame(x, y, z, rotation)`。它根据一个世界位姿和两个刚体当前的位置设置两个局部坐标系，使两个坐标系重合，关节从静止状态开始。请先设置刚体：在 `bodies` 之前调用 `worldFrame` 会抛出 `IllegalStateException`。

```java
// 位于 (4, 2, 0) 的铰链，绕世界 z 轴转动
new RevoluteJointDef().bodies(a, b).worldFrame(4, 2, 0);

// 同一个铰链改为绕世界 y 轴转动：坐标系的 z 轴朝上
new RevoluteJointDef().bodies(a, b).worldFrame(4, 2, 0, new Quaternionf().rotateX((float) -Math.PI / 2));
```

`localFrameA(x, y, z, rotation)` 和 `localFrameB(x, y, z, rotation)` 直接在各自刚体的空间中设置坐标系。两个坐标系不应重合时用它们，例如距离关节的两个锚点。

### 通用字段

每个 `JointDef` 都有这些字段，并带链式 setter：

| Setter | 默认值 | 含义 |
| --- | --- | --- |
| `bodies(a, b)` | — | 两个刚体。它们必须存活、互不相同，并且位于创建关节的世界中。 |
| `localFrameA`、`localFrameB`、`worldFrame` | 各刚体原点处的单位坐标系 | 见[坐标系](#坐标系)。 |
| `collideConnected(boolean)` | `false` | 两个刚体之间是否仍然碰撞。 |
| `thresholds(force, torque)` | `Float.MAX_VALUE` | 力（N）和力矩（N·m）的阈值，超过时关节会出现在[关节事件](#关节事件)中。Box3D 自己从不断开关节。 |
| `userData(long)` | `0` | 传给 Box3D。 |

字段 `constraintHertz`（60）和 `constraintDampingRatio`（2）决定关节纠正漂移的刚度。除非关节太软或抖动，否则不要改它们。

创建关节时，错误的值会抛出 `IllegalArgumentException`：缺少刚体、`bodies(a, a)`、两个刚体属于不同世界、旋转不是单位四元数、限位范围的下限高于上限。

### 修改已有关节

每种具体的关节都有各自参数的 getter 和 setter，例如 `RevoluteJoint.setMotorSpeed` 或 `SphericalJoint.setConeLimit`。所有关节共有以下方法：

| 方法 | 含义 |
| --- | --- |
| `setLocalFrameA`、`setLocalFrameB` | 移动一个坐标系。 |
| `setCollideConnected(boolean)` | |
| `setForceThreshold`、`setTorqueThreshold` | |
| `constraintForce(out)`、`constraintTorque(out)` | 关节在上一步施加的力和力矩，世界空间。 |
| `linearSeparation()`、`angularSeparation()` | 关节被拉开、超出允许范围的程度，单位为 m 和弧度。 |
| `wakeBodies()` | 唤醒两个刚体。 |
| `bodyA()`、`bodyB()`、`other(body)` | |

::: warning 修改不会唤醒刚体
关节属性改变时，Box3D 不会唤醒刚体。休眠的刚体拿到新的马达速度或目标后仍然休眠。修改之后请调用 `joint.wakeBodies()`。
:::

### 生命周期

`joint.destroy(wakeBodies)` 移除关节。关节也会随它的任一个刚体或世界一起消失。之后 `isValid()` 为 false，它的方法会抛出 `IllegalStateException`；再对它调用 `destroy` 不做任何事。`body.joints()` 列出刚体参与的关节。

## 铰链关节

铰链关节（`RevoluteJoint`）让刚体 B 绕两个坐标系共有的 z 轴转动。两个坐标系重合时角度为零。

| Setter | 含义 |
| --- | --- |
| `limits(lower, upper)` | 弧度。Box3D 会把两者都限制在 ±0.99π 以内。 |
| `motor(maxTorque, speed)` | N·m 和 rad/s。 |
| `spring(hertz, dampingRatio, targetAngle)` | 拉向 `targetAngle`，−π 到 π。 |

`RevoluteJoint.angle()` 读取当前角度。`motorTorque()` 读取马达在上一步施加的力矩。

一座沿 x 方向排开的木板吊桥，每块木板都与下一块绕世界 z 轴铰接：

```java
Body left = world.createBody(new BodyDef().position(0, 5, 0));
Body right = world.createBody(new BodyDef().position(10, 5, 0));
Body previous = left;
for (int i = 0; i < 10; i++) {
    double x = i + 0.5; // 木板中心，间隔一米
    Body plank = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(x, 5, 0));
    plank.createShape(new ShapeDef().density(600), Geometry.Box.of(0.5f, 0.05f, 0.75f));
    world.createJoint(new RevoluteJointDef().bodies(previous, plank).worldFrame(x - 0.5, 5, 0));
    previous = plank;
}
world.createJoint(new RevoluteJointDef().bodies(previous, right).worldFrame(10, 5, 0));
```

## 球关节

球关节（`SphericalJoint`）让刚体 B 绕它与刚体 A 共有的一点自由转动。摆动被限制在绕坐标系 A 的 z 轴的一个锥形内，绕坐标系 B 的 z 轴的扭转被限制在一个范围内。

| Setter | 含义 |
| --- | --- |
| `coneLimit(angle)` | 弧度，0 到 π/2：坐标系 B 的 z 轴偏离坐标系 A 的 z 轴的最大摆角。 |
| `twistLimits(lower, upper)` | 弧度。Box3D 会把两者都限制在 ±0.99π 以内。 |
| `spring(hertz, dampingRatio, target)` | 拉向坐标系 B 相对坐标系 A 的某个旋转。 |
| `motor(maxTorque, vx, vy, vz)` | 驱动 B 相对 A 的角速度，在坐标系 A 中表示。 |

`SphericalJoint.coneAngle()` 和 `twistAngle()` 读取当前角度。

一根从静态横梁垂下的七节胶囊链，末端挂着一个重球：

```java
Body previous = beam; // 位于 (0, 10, 0) 的静态刚体
for (int i = 0; i < 7; i++) {
    double y = 9.5 - i; // 链节中心，间隔一米
    Body link = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, y, 0));
    link.createShape(new ShapeDef().density(800), new Geometry.Capsule(0, -0.4f, 0, 0, 0.4f, 0, 0.1f));
    world.createJoint(new SphericalJointDef().bodies(previous, link).worldFrame(0, y + 0.5, 0));
    previous = link;
}
Body ball = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 2.5, 0));
ball.createShape(new ShapeDef().density(4000), new Geometry.Sphere(0, 0, 0, 0.5f));
world.createJoint(new SphericalJointDef().bodies(previous, ball).worldFrame(0, 3, 0));
```

要使用锥形限位，请转动坐标系，让它的 z 轴沿着肢体方向。这里它朝下：

```java
world.createJoint(new SphericalJointDef()
        .bodies(pivot, arm)
        .worldFrame(0, 5, 0, new Quaternionf().rotateX((float) Math.PI / 2)) // 坐标系 z 轴：世界 -y
        .coneLimit(0.6f)
        .twistLimits(-0.3f, 0.3f));
```

## 距离关节

距离关节（`DistanceJoint`）让两个坐标系的原点保持一定距离。使用默认坐标系时，这两点就是两个刚体的原点。不要用 `worldFrame(x, y, z)` 放置它：那会把两个锚点放在同一点上。

| 字段或 setter | 默认值 | 含义 |
| --- | --- | --- |
| `length(float)` | `1` | 静止长度，m。必须为正。 |
| `spring(hertz, dampingRatio)` | 关闭 | 没有弹簧时，关节是一根刚性杆。 |
| `limits(min, max)` | 关闭 | 长度范围，m。 |
| `lowerSpringForce`、`upperSpringForce` | 无限制 | 弹簧最多能拉（负值）和推多大的力，N。 |
| `enableMotor`、`maxMotorForce`、`motorSpeed` | 关闭 | 沿两点连线的马达，N 和 m/s。 |

::: info
只有启用弹簧时，限位和马达才起作用。刚性的距离关节会忽略它们。
:::

```java
// 一根两米长的杆，连接两个刚体的原点
DistanceJoint rod = world.createJoint(new DistanceJointDef().bodies(ceiling, lamp).length(2));

// 绳子：零赫兹的弹簧不产生拉力，所以只有限位起作用
DistanceJoint rope = world.createJoint(new DistanceJointDef()
        .bodies(ceiling, lamp)
        .localFrameA(0, -0.5f, 0, new Quaternionf()) // 在天花板刚体原点下方半米处
        .spring(0, 0)
        .limits(0.5f, 3));
float now = rope.currentLength();
```

## 焊接关节

焊接关节（`WeldJoint`）在位置和旋转上都把坐标系 B 固定在坐标系 A 上。零赫兹时，它的刚度是 Box3D 能做到的最大值。

```java
world.createJoint(new WeldJointDef().bodies(wall, sign).worldFrame(0, 5, 0));

// 位置是刚性的，旋转有弹性：
// springs(linearHertz, linearDampingRatio, angularHertz, angularDampingRatio)
world.createJoint(new WeldJointDef().bodies(wall, sign).worldFrame(0, 5, 0).springs(0, 0, 4, 0.5f));
```

::: info
Box3D 的求解器无法让一长串焊接在一起的刚体保持完全刚性。如果是一个刚性物体，请把它的所有形状放在同一个刚体上。
:::

## 滑动关节

滑动关节（`PrismaticJoint`）让刚体 B 沿坐标系 A 的 x 轴滑动，并且不相对刚体 A 转动。两个坐标系的原点重合时平移量为零。

| Setter | 含义 |
| --- | --- |
| `limits(lower, upper)` | 沿轴的距离，m。 |
| `motor(maxForce, speed)` | N 和 m/s。 |
| `spring(hertz, dampingRatio, targetTranslation)` | 拉向某个平移量。 |

```java
PrismaticJoint piston = world.createJoint(new PrismaticJointDef()
        .bodies(base, ram)
        .worldFrame(0, 1, 0, new Quaternionf().rotateZ((float) Math.PI / 2)) // 坐标系 x 轴朝上
        .limits(0, 1.5f)
        .motor(5000, 0.5f)); // 最大 5000 N，以 0.5 m/s 上升
float extended = piston.translation();
```

## 车轮关节

车轮关节（`WheelJoint`）中，刚体 A 是车身，刚体 B 是车轮。车轮绕坐标系 B 的 z 轴旋转，并沿坐标系 A 的 x 轴随悬挂移动。

| Setter 或字段 | 默认值 | 含义 |
| --- | --- | --- |
| `suspension(hertz, dampingRatio)` | 开启，1 Hz，0.7 | 悬挂弹簧。 |
| `enableSuspensionLimit`、`lowerSuspensionLimit`、`upperSuspensionLimit` | 关闭 | 沿坐标系 A 的 x 轴，m。 |
| `spinMotor(maxTorque, speed)` | 关闭 | N·m 和 rad/s。 |
| `enableSteering`、`targetSteeringAngle`、`maxSteeringTorque` | 关闭 | 绕悬挂轴转向。关闭时车轮朝向正前方。 |

```java
WheelJoint axle = world.createJoint(new WheelJointDef()
        .bodies(chassis, wheel)
        .worldFrame(wx, wy, wz, new Quaternionf().rotateZ((float) Math.PI / 2)) // x 朝上，z 沿车轴
        .suspension(4, 0.7f)
        .spinMotor(200, 10));
```

## 马达关节

马达关节（`MotorJoint`）用力有上限的弹簧，把刚体 B 驱动到坐标系 B 与坐标系 A 重合的位置。它也会把刚体 B 驱动到相对 A 的某个速度。移动坐标系 A 就能移动目标。

```java
MotorJoint follow = world.createJoint(new MotorJointDef()
        .bodies(anchor, puppet)
        .linearSpring(4, 1, 1.0e5f)    // 赫兹、阻尼比、最大力（N）
        .angularSpring(4, 1, 1.0e5f)); // 赫兹、阻尼比、最大力矩（N·m）

follow.setLocalFrameA(3, 0, 0, new Quaternionf()); // 新的目标
follow.wakeBodies();
```

::: warning
每个部分只有在最大力或最大力矩大于零时才起作用，弹簧还需要赫兹大于零。Box3D 的默认值全是零，所以不做任何设置的 `MotorJointDef` 什么也不做。
:::

## 过滤关节与平行关节

过滤关节（`FilterJoint`）没有约束。它只阻止两个刚体彼此碰撞，用于过滤位无法单独区分的一对刚体，例如同一个布娃娃上两段相互重叠的肢体。和其他关节一样，它也会让两个刚体处在同一个岛中，所以它们一起休眠、一起醒来。

```java
world.createJoint(new FilterJointDef().bodies(upperArm, torso));
```

平行关节（`ParallelJoint`）是一个弹簧，把坐标系 B 的 z 轴转回到与坐标系 A 的 z 轴平行。它让刚体保持直立，但不固定刚体的位置。

```java
// spring(hertz, dampingRatio, maxTorque)
world.createJoint(new ParallelJointDef().bodies(ground, post).spring(2, 1, 1.0e5f));
```

## 移动器关节与弹跳杆关节

移动器关节（`MoverJointDef`）和弹跳杆关节（`PogoJointDef`）组成 Box3D 的动态角色移动器。移动器关节把角色（刚体 B）驱动到坐标系 B 的 xz 平面内的某个速度，力不超过 `maxForce`，并且不让角色转动。弹跳杆关节是一个沿坐标系 B 的 y 轴的弹簧，让角色保持在坐标系 A 所标记的地面点上方 `restLength` 处。Box3D 把两者都标为实验性功能。

## 运动锁定关节

运动锁定关节（`MotionLockJoint`）可以锁定刚体 B 沿坐标系 A 任意轴的移动，也可以把它的转动限制为只绕坐标系 A 的 z 轴。相对静态刚体使用时，它能把刚体固定在一条线、一个平面或一个点上，或者让它保持直立。

```java
Quaternionf zUp = new Quaternionf().rotationX((float) -Math.PI / 2); // 坐标系 z 轴朝上
MotionLockJoint lock = world.createJoint(new MotionLockJointDef()
        .bodies(ground, crate) // ground：一个静态刚体
        .worldFrame(cx, cy, cz, zUp)
        .lockLinear(false, false, true) // 不能沿坐标系 z 轴移动：保持在这个高度
        .lockAngularXY(true));          // 只能绕竖直轴转动
```

`lock.lockLinear(axis, lock)`（axis 为 `0`、`1` 或 `2`）和 `lock.lockAngular(lock)` 可在运行时修改锁定。

| 你想要 | 使用 |
| --- | --- |
| 从不转动的刚体 | `Body.setFixedRotation(true)` 或 `BodyDef.fixedRotation`。不需要关节。 |
| 保持直立、但能绕一个轴转动的刚体 | 运动锁定关节，配合 `lockAngularXY(true)`。 |
| 被限制在一条线、一个平面或一个点上的刚体 | 运动锁定关节，配合 `lockLinear(…)`，相对一个静态刚体。 |
| 带一点弹性地回正、保持直立的刚体 | [平行关节](#过滤关节与平行关节)。 |

## 约束关节

约束关节（`ConstraintJoint`）是 MineBox3D 自己的关节类型，配置方式与 Unreal Engine 物理资产中的约束相同。刚体 A 是父刚体，刚体 B 是子刚体。六个自由度各自可以自由、受限或锁定，限位可以是硬的或软的，线性驱动和角驱动把子刚体拉向目标。

坐标轴遵循 Unreal 的约定：坐标系 B 的 x 轴是扭转轴，摆动 1 绕坐标系 A 的 z 轴转动，摆动 2 绕坐标系 A 的 y 轴转动。线性运动是坐标系 B 的锚点沿坐标系 A 各轴的运动。

### 设置

关节的行为由一个 `ConstraintJointSettings` 描述。新建的设置是一个球窝关节：三个线性轴为 `LOCKED`，三个角度为 `FREE`，π/4 的限位已备好、随时可以开启，没有驱动，质量调节开启。

| 字段 | 含义 |
| --- | --- |
| `linearMotionX/Y/Z`、`linearMotion(motion)` | 每个轴为 `ConstraintMotion.FREE`、`LIMITED` 或 `LOCKED`。 |
| `linearLimit`、`linearLimitResponse` | 锚点沿所有受限轴合起来能移动多远（球形、圆形或带状区域），m。 |
| `twistMotion`、`swing1Motion`、`swing2Motion`、`angularMotion(motion)` | 每个角度分别设置。 |
| `twistLimits(lower, upper)`、`twistLimit(angle)` | 扭转范围。Box3D 把它限制在 ±0.99π 以内。 |
| `swingLimits(swing1, swing2)` | 每个摆动的半角。Box3D 把每个都限制在 0.97π 以内。 |
| `swingLimitShape` | 两个摆动都受限时为 `ELLIPSE`（默认）或 `PYRAMID`。 |
| `twistLimitResponse`、`swingLimitResponse` | 一个 `ConstraintLimitResponse`：默认是硬限位；`soft(stiffness, damping)` 让越过限位的部分像弹簧；`restitution` 让刚体撞到硬限位时反弹。 |
| `parentInverseMassScale` | 0 到 1。`0` 表示子刚体从不带动父刚体。 |
| `massConditioning` | 为这个关节拉平两个刚体的惯量，让差异很大的刚体组成的链更稳定。默认开启。 |

一个只朝一个方向弯曲、绕坐标系 A 的 z 轴转动的铰链：

```java
ConstraintJointSettings elbow = new ConstraintJointSettings().swingLimits(1.4f, 0);
elbow.twistMotion = ConstraintMotion.LOCKED;
elbow.swing1Motion = ConstraintMotion.LIMITED;
elbow.swing2Motion = ConstraintMotion.LOCKED;

ConstraintJoint joint = world.createJoint(new ConstraintJointDef()
        .bodies(upperArm, forearm)
        .worldFrame(ex, ey, ez, frame)
        .settings(elbow));
```

`joint.setSettings(settings)` 一次替换全部设置，例如切换一套配置时。仍然约束同一个量的约束行会保留它们的冲量，所以重新调节驱动不会让刚体猛地一抖。`joint.settings(out)` 读取 Box3D 实际保存的设置：扭转范围已排好顺序，角度已限制，目标已归一化。

`joint.angles(out)` 读取当前的扭转、摆动 1 和摆动 2。`joint.linearOffset(out)` 读取坐标系 B 的锚点相对坐标系 A 锚点的偏移。

### 驱动

`ConstraintDrive` 按 `stiffness` 拉向目标位置，按 `damping` 拉向目标速度。

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `positionDrive`、`velocityDrive` | `false` | 驱动拉向哪些目标。 |
| `stiffness`、`damping` | `0` | 加速度模式下单位为 1/s² 和 1/s；否则为 N/m 和 N·s/m，或 N·m/rad 和 N·m·s/rad。 |
| `accelerationMode` | `true` | 数值按单位质量计算，所以轻的和重的刚体跟随得一样。 |
| `maxForce` | `0` | 每个轴上最大的力或力矩。`0` 表示没有上限，这一点与 Box3D 的马达不同。 |

`drive(stiffness, damping, maxForce)` 设置以上所有字段：`stiffness > 0` 时开启位置驱动，`damping > 0` 时开启速度驱动。

| 设置字段 | 驱动什么 |
| --- | --- |
| `linearDriveX/Y/Z` | 锚点沿坐标系 A 各轴的运动，拉向 `linearPositionTarget` 和 `linearVelocityTarget`。锁定轴上的驱动不起作用。 |
| `slerpDrive` | `angularDriveMode = SLERP`（默认）时：让坐标系 B 沿最短的转动路径转向 `angularOrientationTarget`。只要有任何一个角度被锁定，它就什么也不驱动。 |
| `twistDrive`、`swingDrive` | `angularDriveMode = TWIST_SWING` 时：绕坐标系 B 的 x 轴的扭转，以及两个摆动。 |

```java
ConstraintJointSettings pose = new ConstraintJointSettings();
pose.slerpDrive.drive(200, 30, 0); // 200 1/s²，30 1/s，力没有上限
ConstraintJoint shoulder = world.createJoint(new ConstraintJointDef()
        .bodies(torso, upperArm)
        .worldFrame(sx, sy, sz, frame)
        .settings(pose));

// 每 tick：从动画取得坐标系 B 相对坐标系 A 的旋转
shoulder.setDriveTargets(0, 0, 0, 0, 0, 0, animRotation, 0, 0, 0);
shoulder.wakeBodies();
```

`setDriveTargets(px, py, pz, vx, vy, vz, orientation, wx, wy, wz)` 只替换目标：坐标系 A 中的线性位置和速度、坐标系 B 相对坐标系 A 的朝向，以及角速度。

### ConstraintJointBatch

`ConstraintJointBatch` 在一次调用中设置同一个世界里许多约束关节的驱动目标，在另一次调用中读取它们的状态。用它可以每 tick 用动画驱动整个布娃娃。

```java
ConstraintJointBatch batch = new ConstraintJointBatch(joints);
float[] targets = new float[batch.size() * ConstraintJointBatch.TARGET];
for (int i = 0; i < batch.size(); i++) {
    int o = i * ConstraintJointBatch.TARGET; // [px py pz, vx vy vz, qx qy qz qw, wx wy wz]
    Quaternionfc q = animRotations[i];
    targets[o + 6] = q.x();
    targets[o + 7] = q.y();
    targets[o + 8] = q.z();
    targets[o + 9] = q.w();
}
batch.setTargets(targets, true); // true 表示唤醒刚体

float[] state = new float[batch.size() * ConstraintJointBatch.STATE];
batch.readState(state); // 每个关节：[扭转, 摆动 1, 摆动 2, 偏移 x y z, 线性分离量, 角分离量]
```

每个关节的朝向都必须是单位四元数，所以全零的数组会被拒绝。所有值在存入之前都会先检查：任何位置出现 NaN 都会抛出 `IllegalArgumentException`，并且不改动任何东西。关节集合在创建批处理时就固定了；其中有关节被销毁后，每次调用都会抛出 `IllegalStateException`。

`BodyBatch` 对运动学刚体做同样的事；见[运动学刚体](./bodies-and-shapes.md#运动学刚体)。

## 关节事件

Box3D 从不断开关节。关节的力或力矩超过阈值时，只要它的刚体醒着，Box3D 就会在 `world.events().jointEvents()` 中报告它，超过的每一步各报告一次。是否断开由你决定：

```java
world.createJoint(new SphericalJointDef()
        .bodies(beam, lamp)
        .worldFrame(0, 5, 0)
        .thresholds(2000, Float.MAX_VALUE)); // 超过 2000 N 时报告

// 在这一帧的各步之后
for (WorldEvents.JointEvent event : world.events().jointEvents()) {
    Joint joint = event.joint(); // 不是通过 API 创建的关节为 null
    if (joint != null && joint.isValid()) {
        joint.destroy(true); // 唤醒刚体，让它们落下
    }
}
```

同一个关节可能在这一帧的每一步各出现一次，所以要检查 `isValid()`。其他事件见[世界事件](./queries-and-events.md#世界事件)。

## 相关页面

- [刚体与形状](./bodies-and-shapes.md)
- [查询与事件](./queries-and-events.md)
- [物理 API](./index.md)
