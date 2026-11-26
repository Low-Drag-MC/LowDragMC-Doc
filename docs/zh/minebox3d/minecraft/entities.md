# 实体

Minecraft 实体和 level 里的刚体会相互作用。实体会推动它走进的刚体，撞上实体的刚体也会按质量把实体推回去。实体会被刚体挡住，能迈上刚体，也能站在刚体上被带着走。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/entities.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/entities.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/entities.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>Powered Rail 上的 Minecart 冲开三摞木箱。</figcaption>
</figure>

```mermaid
flowchart LR
    E["Minecraft 实体"] -- "EntityProxies：<br/>每 tick 驱动的代理刚体" --> P["代理"]
    P -- "推动" --> B["动态刚体"]
    B -- "推回：<br/>EntityPushedByBodyEvent" --> E
    E -- "Entity.move：被挡住、迈上、<br/>按质量推动（EntityCollisions）" --> B
    B -- "带动站在上面的实体<br/>（EntityBases）" --> E
```

| 部分 | 类 | 作用 |
| --- | --- | --- |
| 代理 | `EntityProxies` | 刚体附近的实体变成世界里的刚体 |
| 形状 | `EntityShapes` | 代理的形状和质量，以及哪些实体没有代理 |
| 移动 | `EntityCollisions` | 实体自身的移动被刚体挡住、迈上刚体、推动刚体 |
| 底座 | `EntityBases` | 站在刚体上的实体随刚体移动 |
| 权威 | `EntityAuthority` | 实体的位置以谁为准：它的客户端还是服务端 |

## 实体作为代理刚体

每个 tick 执行各步之前，会被实体推动的刚体附近的每个实体都会得到一个**代理**：一个与实体形状相同的运动学刚体。“附近”指在刚体包围盒外 `reach`（两格）以内。默认每个动态刚体都会被实体推动，所以田野里的一个木箱会为它周围的 Sheep 带来代理。

- **驱动，而不是摆放。** 代理通过速度被驱动到这个 tick 各步结束时实体将在的位置。所以玩家走进木箱时，木箱会被推开，而不是和玩家重叠。玩家的代理则移到玩家当前的位置，因为玩家由它的客户端移动。
- **传送就是跳跃。** 一个 tick 内移动超过 `teleportDistance`（两格）的实体，代理会直接放到新位置，所以 `/tp` 不会把路上的东西都甩飞。
- **不需要时就移除。** 实体被移除、换了 level，或连续 `keepTicks`（20 tick）远离所有刚体时，代理就会移除。
- **原地调整大小。** 实体改变大小时（潜行或长大），代理保留，只换上新的形状和质量。
- **只和刚体碰撞。** 代理既不与地形碰撞，也不互相碰撞。实体与方块之间的碰撞由 Minecraft 自己处理。

`physics.entities().proxyOf(entity)` 返回实体的代理（如果有）。`EntityProxies.entityOf(body)` 返回代理所代表的实体，对其他刚体返回 `null`。

::: tip 得知与实体的碰撞
代理形状打开了命中事件，所以刚体撞到实体的速度超过世界的命中阈值时，`world().events().contactHits()` 也会列出这些命中。用 `EntityProxies.entityOf(shape.body())` 判断哪些命中是实体。代理不请求接触开始和结束事件；要知道你的刚体何时碰到实体，就在你自己刚体的形状上打开这些事件。见[查询与事件](../physics/queries-and-events.md)。
:::

### 形状与质量

`EntityShapes` 决定代理是什么样子。默认它就是实体的碰撞箱，立在实体的位置上；实体的质量是碰撞箱体积乘以 `entityDensity`。默认密度为 110 kg/m³，这样玩家大约 70 kg。

| 实体 | 默认 |
| --- | --- |
| 大多数实体 | 碰撞箱，质量按体积计算 |
| Painting、Item Frame、Leash Knot | 无限质量：任何刚体都推不动 |
| 没有 AI 的生物 | 无限质量：它们从不移动，推力只会越积越多 |
| Marker、Interaction、Display | 无限质量 |
| 部件实体（Ender Dragon 的各个部件） | 没有代理，除非有提供器给出 |
| 旁观者 | 没有代理 |

**提供器**（provider）可以为它认识的实体改变这些默认值。提供器按从新到旧的顺序询问，第一个给出答案的生效。

```java
EntityShapes.register(new EntityShapes.Provider() {
    @Override
    public List<Geometry> shapes(Entity entity) {
        if (entity instanceof Slime slime) {
            float r = slime.getBbWidth() / 2;
            return List.of(new Geometry.Sphere(0, r, 0, r)); // 在实体坐标系中：原点在它脚下
        }
        return null; // 不归我们管：交给下一个提供器，或使用碰撞箱
    }

    @Override
    public float mass(Entity entity) {
        return entity instanceof IronGolem ? 600 : Float.NaN; // NaN：交给下一个提供器，或按碰撞箱体积计算
    }
});

EntityShapes.exclude(entity -> entity instanceof ItemEntity); // 掉落物永远不会有代理
```

| 提供器方法 | 返回 |
| --- | --- |
| `shapes(entity)` | 形状；`null` 表示跳过；空列表表示没有代理 |
| `yawFollows()` | 形状是否随实体的偏航角转动。默认 `false`；形状不对称时返回 `true` |
| `mass(entity)` | 质量，单位 kg，大于 0；`Float.NaN` 表示跳过；`Float.POSITIVE_INFINITY` 表示任何刚体都推不动这个实体 |

::: warning 在启动时注册
提供器和排除规则只在模组初始化时注册一次。每当代理被创建或调整大小时，两端都会在 level 线程上询问它们，所以客户端和服务端要给出相同的答案。
:::

### 代理设置

`physics.entities().settings()` 每个世界一套。

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| `reach(float)` | `2.0` | 刚体包围盒外多少格以内的实体会得到代理 |
| `keepTicks(int)` | `20` | 实体离开所有刚体的范围后，代理还保留几次更新 |
| `teleportDistance(double)` | `2.0` | 一个 tick 内移动超过这个距离（单位：格）就算传送 |
| `pushEntities(boolean)` | `true`；私有物理中为 `false` | 刚体是否推动它撞到的实体 |
| `entityDensity(float)` | `110` | 碰撞箱的密度，kg/m³，用于没有提供器给出质量的实体 |
| `strength(float)` | `300`（`LevelPhysics.ENTITY_STRENGTH`）；私有物理中为 `0` | [力上限](#力上限)，单位是每千克实体质量多少牛顿（N/kg） |

## 刚体推动实体

tick 的各步结束后，每个撞上实体的刚体都会和该实体按一次非弹性碰撞结算。实体越轻，刚体保留的动量越多；其余动量在实体下一次移动前变成实体的速度变化。动量守恒，不会凭空产生能量。滑向玩家的轻木箱只会轻轻推玩家一下；一整块铁几乎不减速，会推着玩家往前走。

- 只有朝实体运动的刚体才会推它。实体走进一个静止的刚体时，不会被推回来。
- 无法让开的实体会被当作墙：站在地面上的实体不会被推进地里；被推过却几乎没动的实体（比如顶着墙或 Fence），在接下来一个 tick 里也按墙处理。
- 这只在服务端发生，并且只在 `pushEntities` 打开时发生。

### EntityPushedByBodyEvent

`EntityPushedByBodyEvent` 在 `NeoForge.EVENT_BUS` 上触发，运行在服务端的 level 线程上，每个实体每 tick 最多一次，就在推力加到实体的运动上之前。

| 方法 | 含义 |
| --- | --- |
| `getBody()` | 这个 tick 推得最用力的刚体。它之后可能已被销毁 |
| `getApproachSpeed()` | 刚体冲向实体的速度，m/s；取这个 tick 里最快的一次 |
| `getImpulse()` | 实体获得的动量，kg·m/s，是任何监听器修改之前的值 |
| `getVelocityChange()` / `setVelocityChange(Vec3)` | 加到实体速度上的量，m/s。Minecraft 的 motion 是它的二十分之一 |
| `setCanceled(true)` | 让实体留在原地 |

MineBox3D 本身不造成伤害。想让掉下来的木箱砸伤实体的模组，可以在这里实现：

```java
@SubscribeEvent
public static void onPushedByBody(EntityPushedByBodyEvent event) {
    if (event.getEntity() instanceof LivingEntity living && event.getApproachSpeed() > 10) {
        living.hurt(living.damageSources().generic(), event.getApproachSpeed() - 10);
    }
    if (event.getEntity() instanceof Player) {
        event.setVelocityChange(event.getVelocityChange().scale(0.5)); // 玩家只受一半的推力
    }
}
```

被取消的推动会被记住：下一个 tick 实体在那个方向上就是一堵墙。这样就不会每个 tick 都为一次不会发生的推动，把速度退还给刚体。

## 被刚体阻挡与站在刚体上

### 挡住、推动、推出

实体自身的移动 `Entity.move` 会像被方块挡住那样被 level 里的刚体挡住，并且和 Minecraft 一样每次处理一个轴。停在刚体上或贴着刚体侧面滑动的碰撞箱不会被它挡住。

- **哪些刚体。** level 自己物理里的刚体，形状接受 `ENTITY` 类别、不是传感器，并且没有[忽略该实体](#每个刚体忽略一个实体)。私有物理不影响 level 里的任何东西。
- **按质量推动。** 动态且会被实体推动的刚体，在实体走进它时会被推动，按沿移动方向的一次非弹性碰撞结算。5 kg 的木箱几乎能跟上玩家的步速；两吨重的铁块纹丝不动。其他刚体都是墙。
- **被卡住就是墙。** 另一侧被地形、静态刚体或运动学刚体顶住的刚体是一堵墙：推它只会挤压它。
- **重量。** 落到刚体上不会推动它，但站在一个能推动的刚体上的实体会用自身重量压它。架在支点上的木板，谁站在一端就会往那边倾斜。
- **被推出。** 实体推不动的刚体移动到实体身上时（比如运动学的门或上升的升降台），会沿最短的方向把实体推出去。
- **边缘与飞行。** 潜行的玩家会停在刚体的边缘；站在刚体上的玩家不会因为“飞行”被踢出。

### 按形状控制迈上

刚体的顶面也参与 Minecraft 的自动迈上。实体走向一个刚体时，如果刚体顶面在实体的跨步高度以内，并且平得足以站立（坡度约 45° 以内），实体就会迈上去。迈过刚体不会推动它。

每个形状可以用 `EntityCollisions.setStepUpOn(shape, value)` 说明能否被迈上：

| `StepUpOn` | 含义 |
| --- | --- |
| `YES` | 默认值。只要所有者允许，就可以迈上 |
| `NO` | 走进它会让实体停下；如果它能被推动，就推动它。落到它上面的实体仍然可以在上面行走 |
| `OWNER` | 由它的所有者决定 |

```java
Shape top = deck.createShape(new ShapeDef(), Geometry.Box.of(2, 0.25f, 2));
EntityCollisions.setStepUpOn(top, StepUpOn.NO);

// 模组对它所有刚体的统一回答；不是自己的刚体返回 null
EntityCollisions.registerStepUpOwner((body, mover) -> "mymod:ragdoll".equals(body.name()) ? Boolean.FALSE : null);
```

没有设为 `NO` 的形状仍会按注册顺序询问各个所有者；没有任何所有者表态时，就允许迈上。这个设置会随形状一起复制到客户端，因为客户端负责移动自己的玩家。

### 站在刚体上

移动结束时停在刚体顶面上的实体，会把那个刚体当作自己的**底座**（base）。

- 各步一结束，实体就被带到它在刚体上所站那一点的新位置，并随刚体绕竖直轴转过相同的角度。带动时会与方块和其他刚体碰撞，所以平台永远不会把它带进墙里。
- 起跳后最多 20 tick 内仍会被带动，所以在移动的甲板上起跳，会落回起跳的那一点。
- 走下刚体踏上方块，或在空中停留得更久时，实体会保留它所站那一点的速度，就像从行驶的车上跳下一样。落到另一个刚体上时，它得到两者的速度差。
- 实体被传送超过一格、坐进载具，或者它的底座被销毁、一下子移动超过八格时，实体会失去底座。
- 只有 level 自己的物理会带动实体。

`EntityBases.baseOf(entity)` 返回实体所站的刚体，或 `null`。`EntityBases.baseVelocity(entity, out)` 给出它在底座上所站那一点的速度，单位 m/s。如果模组要自己带动站在底座上的实体，就注册一个 `EntityBases.Carrier`，这时 MineBox3D 只负责记录底座。

::: warning 玩家以客户端为准
和 Minecraft 一样，服务端相信客户端报告的玩家位置。所以服务端不会用刚体检查玩家的移动，而是由客户端用它拥有的刚体检查：[同步](./sync.md)的副本和客户端刚体。玩家应该能撞到、迈上或站上的刚体，都要同步。没有同步的刚体在服务端仍会被玩家的代理推动，但玩家会直接穿过它。
:::

## EntityAuthority

`EntityAuthority` 决定实体的位置以谁为准。本页里所有对玩家区别对待的地方都会询问它。

| 问题 | 默认 | 为 false 时 |
| --- | --- | --- |
| `clientMoves(entity)` | 玩家，或玩家操控的东西 | 服务端让它在刚体之间扫掠移动，并维护它的底座。它的代理被驱动到它将要到达的位置 |
| `pushesBodies(entity)` | 是 | 刚体对它来说是墙和地板，它的重量也不压任何东西。刚体仍然会推它 |
| `pushesShowLate(entity)` | 与 `clientMoves` 相同 | 给它的推力要到它下一次移动时才体现在位置上 |

模组可以用提供器覆盖这些规则。提供器按注册顺序询问，第一个不返回 `null` 的决定结果。两端要给出相同的答案。

```java
EntityAuthority.register(new EntityAuthority.Provider() {
    @Override
    public Boolean clientMoves(Entity entity) {
        return null; // 沿用 Minecraft 的规则
    }

    @Override
    public Boolean pushesBodies(Entity entity) {
        return entity.getTags().contains("mymod:ghost") ? Boolean.FALSE : null;
    }
});
```

如果模组在服务端移动玩家，只让客户端做预测，就对这些玩家让 `clientMoves` 返回 `false`。这样的模组通常也让 `pushesBodies` 返回 `false`：在服务端被推动的刚体，会去往客户端无法预料的位置。

## 关闭实体的物理碰撞

`EntityShapes.setPhysicsCollision(entity, false)` 让实体完全不再与刚体互相阻挡：它的代理在下一次更新时移除，它的移动会穿过刚体，也不再被底座带动。游戏在布娃娃接管角色时，就会这样处理角色。`setPhysicsCollision(entity, true)` 重新打开，`hasPhysicsCollision(entity)` 读取当前状态。

::: warning 只作用于这一端
这个开关只在一端设置，也不会保存。请在 level 线程上设置。对玩家，要在服务端和它的客户端都设置，因为玩家由客户端移动。
:::

## 每个刚体忽略一个实体

`LevelBodies.setIgnoredEntity(body, entity)` 让一个刚体和一个实体永远不相遇。实体的代理不碰这个刚体，实体的移动会穿过它，它也永远不会成为这个实体的底座。其他实体照常与这个刚体相遇。它在客户端上的副本同样忽略这个实体。传 `null` 清除。

```java
// 布娃娃和它所属的 Zombie：Zombie 的碰撞箱会把布娃娃从自己身体里推出去
for (Body part : ragdollParts) {
    LevelBodies.setIgnoredEntity(part, zombie);
}
```

一个刚体最多忽略一个实体。`LevelBodies.ignores(body, entity)` 查询它是否忽略这个实体。

这是通过 Box3D 的刚体标签实现的：代理的标签是 `EntityShapes.tagOf(entity)`，即设置了第 62 位的实体 id，而刚体的忽略标签就设为这个值。如果你用 `Body.setTag` 给自己的刚体打标签，请保持第 62 位为 0。

## LevelBodies 标志

刚体需要 level 提供什么，记录在刚体自己身上。请在使用该世界的线程上读取和设置。

| 标志 | 默认值 | 效果 |
| --- | --- | --- |
| `needsTerrain` / `setNeedsTerrain(body, Boolean)` | 动态刚体 | 在它周围流送地形，它位于未加载区块上方时停放它。见[地形](./terrain.md#按需流送) |
| `pushedByEntities` / `setPushedByEntities(body, Boolean)` | 动态刚体 | 它附近的实体会得到代理，走进它的实体会推动它。关闭时，它对实体来说是一堵墙 |
| `synced` / `setSynced(body, boolean)` | 关闭 | 复制到能看到它的客户端。见[同步](./sync.md) |
| `setIgnoredEntity(body, Entity)` | 无 | 它永远不和那个实体相遇 |

对两个 `Boolean` 标志，传 `null` 恢复默认，默认值取决于刚体类型。运动学刚体默认不会被实体推动。运动学平台仍会把它移动时撞到的实体推出去，并带动站在上面的实体。

## 力上限

运动学代理是推不动的。当它被驱动着撞向一个无路可退的刚体时，比如顶着墙的木箱，或者在落地的玩家脚下翘起的木箱，它会挤压这个刚体，而 Box3D 会以每秒几十米的速度把刚体弹出来。

所以在代理即将扫过某个动态刚体附近的那个 tick，它会进入**力上限**模式：它变成动态刚体，具有实体的质量，由一个最大力为 `strength × mass` 的马达关节拉着跟随实体，并保持直立。这样，无法让开的刚体就能挡住它。在它最后一次接触刚体的几个 tick 之后，只要它已经追上实体，就变回运动学刚体。如果它落后实体四分之一格，而它要推的东西已经不在了，它会立即被放回实体的位置。

| 物理 | `strength` |
| --- | --- |
| level 自己的 | `LevelPhysics.ENTITY_STRENGTH`，300 N/kg：玩家约 21 kN，能在几厘米内跟上玩家，又会在木箱顶着墙时让步 |
| 私有 | `0`：始终是运动学刚体 |

```java
physics.entities().settings().strength(500); // 更强的实体；0 关闭力上限
```

移动时不推动任何刚体的实体（`EntityAuthority.pushesBodies` 为 `false`）永远不会进入力上限模式。它的代理每 tick 直接放到它所在的位置。

## 给自行移动实体的模组

有自己移动逻辑的模组，可以像 Minecraft 的移动那样与刚体相遇。下面这些 `EntityCollisions` 方法使用相同的过滤规则，跳过传感器和被忽略的刚体，在 level 线程以外调用时什么都不返回：

| 方法 | 用途 |
| --- | --- |
| `shapesNear(level, region, mover, out)` | 一个区域内会挡住实体的形状 |
| `sweep(level, geometry, x, y, z, rotation, tx, ty, tz, mover, out)` | Box3D 对盒子或凸包的投射，在接触前几毫米处停下 |
| `sweepBox(...)` | 对旋转后盒子的精确扫掠，正好停在接触处 |
| `anyBodyIn(level, box, mover)` | 是否有刚体接触或重叠一个盒子 |

## 相关页面

- [同步](./sync.md)：玩家怎样站在同步刚体上，以及服务端检查什么。
- [地形](./terrain.md)：刚体碰撞的另一半。
- [关节](../physics/joints.md)：力上限用到的马达关节和运动锁定关节。
