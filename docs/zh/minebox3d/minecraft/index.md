# Minecraft 接入

`com.lowdragmc.minebox3d.mc` 包给每个 Minecraft level 配上一个 Box3D 世界。它把 level 的方块和实体流送进这个世界，随 level 的 tick 推进它，并把服务端的刚体复制到能看到它们的客户端。

```mermaid
flowchart TD
    L["level<br/>（服务端或客户端）"] --> LP["LevelPhysics<br/>每个 level、每一端一个"]
    LP --> W["PhysicsWorld<br/>刚体、关节、查询"]
    LP --> T["TerrainStreamer<br/>方块变成体素区块段"]
    LP --> E["EntityProxies<br/>实体变成运动学刚体"]
    LP --> S["SyncedBodies<br/>服务端刚体同步到客户端"]
    LP --> R["LevelRewind<br/>回滚并重新运行"]
    T --> W
    E --> W
    S --> W
```

| 对象 | 获取方式 | 作用 | 页面 |
| --- | --- | --- | --- |
| `LevelPhysics` | `LevelPhysics.of(level)` | level 在这一端的物理，每 tick 推进一次 | 本页 |
| `PhysicsWorld` | `physics.world()` | Box3D 世界：刚体、形状、关节、查询、事件 | [物理 API](../physics/index.md) |
| `TerrainStreamer` | `physics.terrain()` | 把刚体周围的方块放进世界 | [地形](./terrain.md) |
| `EntityProxies` | `physics.entities()` | 把刚体附近的实体放进世界 | [实体](./entities.md) |
| `SyncedBodies` | `physics.sync()` | 把同步刚体发给客户端，并在客户端持有副本 | [同步](./sync.md) |
| `LevelRewind` | `physics.rewind()` | 把刚体回滚，重新模拟过去的 tick | [同步](./sync.md#回滚与重新模拟) |

## LevelPhysics

每个 level 在每一端都有自己的 `LevelPhysics`。单人游戏里，集成服务端的 level 和客户端的 level 各有一个。在服务端创建的刚体不会出现在客户端，除非你[同步它](./sync.md)。

| 调用 | 返回 |
| --- | --- |
| `LevelPhysics.of(level)` | level 的物理。第一次调用时创建；原生库缺失时为 `null` |
| `LevelPhysics.existing(level)` | 已经有代码创建过时返回 level 的物理，否则返回 `null`。从不创建 |
| `LevelPhysics.all()` | 当前存在的每个 level 自己的物理，两端都算 |
| `LevelPhysics.create(level, def)` | level 上的一个[私有物理](#私有物理) |

在有代码调用 `of` 之前，level 没有物理，也不会推进任何东西，所以没有刚体的 level 没有开销。在客户端，第一个到达的同步刚体会创建客户端 level 的物理。

Box3D 无法在当前平台加载时，`of` 返回 `null`。检查这种情况，并在没有物理的情况下继续运行。见[快速开始](../getting-started.md#原生库缺失时)。

::: warning level 的线程
`of`、`create` 和 `addTickListener` 只能在 level 的线程上调用：`ServerLevel` 是服务端线程，客户端的 level 是渲染线程。在其他地方调用会抛出 `WrongThreadException`。

level 自己的物理世界是绑定到这个线程的 `OWNER_THREAD` 世界。对它及其中刚体、形状、关节的每次调用也都属于这个线程。`existing` 和 `all` 只是查找，在任何线程都能用，但它们返回的对象遵守同样的规则。见[多线程](../physics/threading.md)。
:::

## 最小示例

在服务端创建一个木箱，它会落到下方真实的方块上，每个能看到它的玩家都会得到一份副本。

```java
import com.lowdragmc.minebox3d.mc.LevelBodies;
import com.lowdragmc.minebox3d.mc.LevelPhysics;
import com.lowdragmc.minebox3d.physics.Body;
import com.lowdragmc.minebox3d.physics.BodyDef;
import com.lowdragmc.minebox3d.physics.BodyType;
import com.lowdragmc.minebox3d.physics.Geometry;
import com.lowdragmc.minebox3d.physics.ShapeDef;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.phys.Vec3;
import org.jetbrains.annotations.Nullable;

public final class Crates {
    public static final String NAME = "mymod:crate";

    /** 在 {@code at} 处丢下一个一格大小的木箱。在服务端线程上调用。 */
    @Nullable
    public static Body drop(ServerLevel level, Vec3 at) {
        LevelPhysics physics = LevelPhysics.of(level);
        if (physics == null) {
            return null; // Box3D 无法在这个平台上加载
        }
        Body crate = physics.createBody(new BodyDef()
                .type(BodyType.DYNAMIC)
                .position(at.x, at.y, at.z)
                .name(NAME));
        crate.createShape(new ShapeDef().density(500), Geometry.Box.of(0.5f, 0.5f, 0.5f));
        LevelBodies.setSynced(crate, true);
        return crate;
    }
}
```

在命令里调用 `Crates.drop(source.getLevel(), source.getPosition().add(0, 5, 0))`，就会在玩家上方五格处丢下一个木箱。不需要做别的事：

1. 动态刚体默认需要地形，所以下一个 tick 会把它周围的 16³ 区块段流送进来。它以 `-32` 格/秒² 的加速度下落，落在那里真实存在的方块上，包括 Stairs 和 Slab。见[地形](./terrain.md)。
2. 离它两格以内的实体会得到代理刚体。玩家走进木箱会推动它，木箱也会推回去。见[实体](./entities.md)。
3. `setSynced` 把它发给所有客户端已加载其所在区块的玩家。这些客户端各持有一个运动学副本，跟随服务端的木箱移动。副本保留了名字，客户端可以据此认出木箱。见[同步](./sync.md)。

MineBox3D 不绘制刚体。快速开始中的[把它画出来](../getting-started.md#把它画出来)给出了一个绘制副本的渲染器。

## 一个 tick 里发生什么

服务端在每个 level tick 的末尾推进该 level 的物理，这时 level 的实体已经移动完毕（`LevelTickEvent.Post`）。客户端在客户端 tick 的末尾推进其 level 的物理（`ClientTickEvent.Post`），游戏暂停时不推进。

```mermaid
flowchart TD
    A["level tick 结束<br/>（实体已移动）"] --> B["地形：应用方块改动，<br/>流送区块段，停放刚体"]
    B --> C["创建、驱动、移除实体代理"]
    C --> D["执行上个 tick 以来请求的回滚"]
    D --> E["仅客户端：把副本驱动到<br/>服务端的下一个状态"]
    E --> F["TickListener.beforeSteps"]
    F --> G["stepsPerTick × PhysicsWorld.step<br/>（默认 3 × 1/60 秒）"]
    G --> H["刚体推动实体<br/>（EntityPushedByBodyEvent）"]
    H --> I["TickListener.afterSteps"]
    I --> J["记录回滚历史，带动站在刚体上的实体"]
    J --> K["仅服务端：发送同步刚体"]
```

`tick()` 就是 `prepare()`（从地形到副本）加上 `step()`（各步和推动），监听器和其余工作安排在它们前后。每个 tick 还会开始一个新的插值帧，所以 `world().events()` 和 `world().movedBodies()` 包含这个 tick 各步产生的全部结果。

level 的 tick 被冻结时（`/tick freeze`），不读取、不推进，也不通知任何监听器。`/tick step` 会运行这些步。同步刚体照常发送，所以冻结期间进入的玩家仍能看到它们。

### TickListener

`TickListener` 在各步的前后运行你的代码，运行在 level 的线程上。用 `addTickListener` 添加，用 `removeTickListener` 移除。监听器按添加顺序收到通知。

```java
physics.addTickListener(new LevelPhysics.TickListener() {
    @Override
    public void beforeSteps(LevelPhysics p) {
        // level 已经读完，接下来执行各步。这个 tick 向上施加 40 N：
        balloon.applyLinearImpulseToCenter(0, 40f / 20f, 0);
    }

    @Override
    public void afterSteps(LevelPhysics p) {
        // 各步已完成，还没有发送任何东西：在这里读取 p.world().events()
    }
});
```

| 方法 | 时机 |
| --- | --- |
| `beforeSteps(physics)` | 地形、代理和副本处理完之后，第一步之前 |
| `afterSteps(physics)` | 最后一步之后，带动站在刚体上的实体和发送任何东西之前 |
| `beforeResimTick(physics, tick)` | 一个过去的 tick 正在被[重新模拟](./sync.md#回滚与重新模拟)：再给一次那个 tick 的输入 |
| `afterResimTick(physics, tick)` | 那个过去 tick 的各步已完成 |

::: warning 力只持续一步
Box3D 每步之后都会清空力，而一个 tick 有三步。在 `beforeSteps` 里施加的力只作用于第一步。要让推力持续整个 tick，就施加对应的冲量（力 × 1/20 秒），或者设置速度或运动学目标。
:::

抛出异常的监听器会被移除，日志里记一条。物理和其他监听器继续运行。只有 `tick()` 会通知监听器。用 `prepare()` 和 `step()` 推进的私有物理不会通知它们。

## 设置

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| `settings().stepsPerTick(int)` | `3` | 每个 Minecraft tick 的 Box3D 步数。Box3D 按 60 Hz 调校，而一个 tick 是 1/20 秒 |
| `settings().subSteps(int)` | `4` | 每步的子步数 |
| 重力 | `(0, LevelPhysics.GRAVITY, 0)`，`-32` | 单位是格/秒²，与 Minecraft 实体自己的每 tick² 0.08 格相同。用 `world().setGravity(x, y, z)` 修改 |

```java
physics.settings().stepsPerTick(6).subSteps(4); // 120 Hz，适合高速或高刚度的装置
```

两端各有自己的设置，所以服务端和客户端要分别设置。地形和实体代理有各自的设置：见[地形](./terrain.md#流送设置)和[实体](./entities.md#代理设置)。`ticks()` 是到目前为止推进过的 tick 数，`lastTickMillis()` 是上一个 tick 的耗时。

## 创建刚体

`physics.createBody(def)` 就是 `physics.world().createBody(def)`。刚体、形状和关节属于[物理 API](../physics/bodies-and-shapes.md)。放进 level 后，不同之处在于每个刚体对 level 有什么需求。`LevelBodies` 按刚体记录这些需求：

| 标志 | 默认值 | 页面 |
| --- | --- | --- |
| `needsTerrain` | 动态刚体 | [地形](./terrain.md#按需流送) |
| `pushedByEntities` | 动态刚体 | [实体](./entities.md#levelbodies-标志) |
| `synced` | 关闭 | [同步](./sync.md) |
| 忽略的实体 | 无 | [实体](./entities.md#每个刚体忽略一个实体) |

运动学刚体和静态刚体不会带来地形和代理，除非你打开它们。

## 私有物理

`LevelPhysics.create(level, def)` 在 level 上创建一个你自己的物理，用于布娃娃自己的模拟、编辑器预览或测试。level 的地形和实体会像进入 level 自己的物理那样进入它。除此之外没有别的东西推进它，关闭也由你负责。

```java
LevelPhysics preview = LevelPhysics.create(level, new WorldDef().gravity(0, LevelPhysics.GRAVITY, 0));
if (preview != null) {
    // 照常调用 preview.createBody(...)
    preview.tick();  // 每个游戏 tick 调用一次，在 level 的线程上
    // ...
    preview.close(); // 用完之后
}
```

它和 level 自己的物理有这些区别：

- 重力由 `WorldDef` 决定。普通的 `new WorldDef()` 使用 Box3D 的默认值 `-10`。
- 它的刚体遇到实体会像遇到墙一样停下，不会推动实体。用 `preview.entities().settings().pushEntities(true)` 打开推动。
- 实体自身的移动不会碰到它的刚体，站在上面的东西也不会被带动。这些只属于 level 自己的物理。
- 它从不同步。
- 除非设置了 `preview.entities().settings().strength(...)`，它的实体代理没有[力上限](./entities.md#力上限)。

要在工作线程上推进它，用 `new WorldDef().threadMode(ThreadMode.EXCLUSIVE)` 创建。`prepare()` 要读取方块和实体，所以在 level 的线程上调用；`step()` 可以在任何线程调用。两者都放在 `preview.world().use()` 里执行。

::: warning 记得关闭
level 卸载时仍开着的私有物理会在那时被关闭，日志里留下一条警告。不再需要时请自己关闭它：每个私有物理占用一个世界槽位，MineBox3D 构建的 Box3D 共有 1,024 个。
:::

## 在 tick 之间绘制

刚体每 tick 移动一次，但帧来得更快。每个 tick 在执行各步之前开始一个新的插值帧。`body.renderPosition(partial, out)` 和 `body.renderRotation(partial, out)` 在 tick 开始时刚体所在的位置（`partial = 0`）和它现在的位置（`1`）之间插值。像 Minecraft 绘制实体那样传入这一帧的 partial tick：在 `RenderLevelStageEvent` 中是 `event.getPartialTick().getGameTimeDeltaPartialTick(false)`。

[回滚](./sync.md#回滚与重新模拟)移动了一个正在被绘制的刚体时，位置差会在六帧（0.3 秒）内逐渐消失，而不是直接跳过去。差距超过 2.5 格时直接跳。

## 生命周期

| 事件 | 关闭什么 |
| --- | --- |
| level 卸载 | 它自己的物理，以及仍在它上面开着的每个私有物理（附带警告） |
| 服务端停止 | 每个服务端 level 的物理 |
| 客户端离开世界或服务器 | 每个客户端 level 的物理 |

关闭会销毁世界中的所有刚体、关节、代理和地形区块段。此后 `body.isValid()` 为 `false`，所以 level 没了之后不要再持有 `Body` 引用。

::: warning 刚体不会保存
MineBox3D 不保存任何东西。level 重新加载后没有任何刚体。如果你的刚体需要在重启后保留，把需要的信息存进你自己的数据（BlockEntity、`SavedData`），之后再重新创建它们。
:::

## 碰撞类别

Box3D 默认的形状属于所有类别，也接受所有类别。所以用普通 `ShapeDef` 创建的形状不用设置任何过滤器，就会与地形和实体代理碰撞。`CollisionCategories` 给出了地形和代理所属的类别，让你的形状可以把它们排除在外：

| 常量 | 位 | 含义 |
| --- | --- | --- |
| `CollisionCategories.TERRAIN` | `1L << 1` | 地形流送器产生的方块碰撞 |
| `CollisionCategories.ENTITY` | `1L << 2` | 实体代理 |

```java
ShapeDef ghost = new ShapeDef().density(200);
ghost.filter.maskBits = ~CollisionCategories.ENTITY; // 实体能穿过它，地面仍然托得住它

long sparks = CollisionCategories.register(ResourceLocation.fromNamespaceAndPath("mymod", "sparks"));
```

屏蔽了 `ENTITY` 的形状也不会被实体自身的移动碰到。第 0 到 7 位归 MineBox3D 使用。`register` 分配其余 56 位，并且在进程的整个生命周期内，同一个 id 总是得到同一位。过滤器本身见[刚体与形状](../physics/bodies-and-shapes.md)。

::: tip 位按进程分配，类别按 id 同步
一个 id 第一次被请求时才分配到位，所以客户端和服务端可能给同一个 id 分配不同的位：两端请求的顺序不同，或者某个模组只在一端请求过。副本的过滤器会连同服务端的 id 一起发送，客户端再换成自己给同一类别分配的位。所以什么时候注册、在哪一端注册都可以。
:::

## 本章内容

- [地形](./terrain.md)：方块作为体素地形、按需流送、方块改动和表面材质。
- [实体](./entities.md)：实体作为代理刚体、刚体推动实体、站在刚体上，以及谁推动谁。
- [同步](./sync.md)：服务端刚体在客户端的副本、预测和回滚。
- [调试](./debugging.md)：客户端命令、调试视图、计数器和日志。

底层引擎见[物理 API](../physics/index.md)。开销见[性能](../performance.md)。
