# 地形

每个方块的碰撞箱都会成为 level 物理中的碰撞。它们在需要地形的刚体周围流送进来，用完再移出；方块一改动，下一步之前就会生效。你不需要自己构建或更新地形。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/terrain.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/terrain.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/terrain.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>Stone、Blue Ice 和 Slime Block 铺成的几条跑道，每条上都推一个木箱、丢一个球。接着一批刚体翻滚着落下一段楼梯，最后是 <code>/minebox3d debug</code> 视图里它们碰到的方块面。</figcaption>
</figure>

## 方块作为体素地形

地形不会被转换成三角网格。MineBox3D 自带一个 Box3D 分支，其中加入了**体素形状**：由 1×1×1 的格子组成的网格，每个格子存一个碰撞体编号。每个世界有一个 `VoxelGrid`，通过 `physics.terrain().grid()` 获取。

```mermaid
flowchart LR
    A["BlockState.getCollisionShape"] --> B["碰撞体：<br/>格子内最多 64 个盒子<br/>+ 一个表面材质"]
    B --> C["16³ 区块段中的一个格子"]
    C --> D["盒子各面的外露部分"]
    D --> E["与刚体的接触"]
```

- **每种方块一个碰撞体。** 碰撞体是方块的碰撞箱裁剪到所在格子后的结果，再加上一个表面材质。碰撞体按内容共享：所有 Stone 方块都是同一个编号。
- **16³ 的区块段。** 网格按 Minecraft 的区块段切分。每个含有固体内容的区块段都是一个独立的静态刚体，由网格创建和移除。
- **只有外露面参与碰撞。** 接触只看到盒子面上没有被相邻盒子盖住的部分。表面平整延续的棱会标记为平坦。所以一片方块铺成的地板就是一个平整的表面，木箱滑过两个方块之间或两个区块段之间的接缝时不会被卡住。
- **方块内部视为外部。** 刚体如果最后处在方块内部，比如方块放在了它身上，或者被别的东西推了进去，会从最近的开放面被推出去。
- **一次改动只涉及一个格子。** 改动方块只写入一个碰撞体编号，不重建任何东西。

盒子都来自 Minecraft 本身，所以形状与方块完全一致：

| 方块 | 碰撞 |
| --- | --- |
| Stairs | 两个盒子，与 Minecraft 给出的一致。球会一级一级弹下去，而不是沿斜坡滚下 |
| 下半 Slab | 顶面在半格高处 |
| Fence 和 Wall | 1.5 格高，上半部分属于上方的格子 |
| Anvil、Cauldron、Hopper | 它们真实的盒子。球可以落进 Cauldron 里 |
| 花、Tall Grass、Air | 无 |

### 模组方块

物理碰撞没有单独的注册表。方块按它的 `getCollisionShape` 与刚体碰撞，所以碰撞形状正确的模组方块直接就能用。

- Minecraft 按方块状态缓存的形状，每个状态只读取一次。标记了 `dynamicShape` 的方块在方块所在位置读取，例如 Bamboo 的随机偏移、正在打开的 Shulker Box、移动中的 Piston。
- 读取形状时，碰撞上下文里没有实体。所以 Scaffolding 用的是可以站在上面的形状，Powder Snow 没有碰撞。
- 一个格子内超过 64 个盒子的形状改用它的包围盒，并在日志里记一条警告。
- Box3D 拒绝的形状先退回到它的包围盒，仍不行就不产生碰撞，并记录警告。一个世界最多容纳 65,535 种不同的碰撞体。

`physics.terrain().colliders()` 是完成这些工作的 `BlockColliders`。`collider(level, pos)` 和 `colliderCount()` 用于检查，它不是扩展点。

## 按需流送

地形只在有刚体需要的地方加载。`LevelBodies.needsTerrain(body)` 为 true 时，刚体需要地形：默认每个动态刚体都需要，运动学和静态刚体都不需要。用 `LevelBodies.setNeedsTerrain(body, true)` 按刚体设置，传 `null` 恢复默认。

对每个需要地形的刚体，`TerrainStreamer` 每次更新时：

1. **现在。** 刚体包围盒向外扩大 `margin` 后覆盖的区块段立即加载，赶在可能让它穿过去的那一步之前。
2. **稍后。** 刚体即将进入的区块段排队等待加载，也就是把包围盒沿速度方向推出 `lookaheadSeconds` 后覆盖的区块段。每 tick 最多加载 `loadBudget` 个排队的区块段。
3. **不再需要。** 连续 `keepTicks` 次更新都没有刚体需要的区块段会被移除。

区块段要等所在区块加载后才能读取。在那之前那里没有任何可碰撞的东西；只要还有刚体需要，就会再次请求。如果刚体太大或太快，包围盒跨越超过 4096 个区块段，这个 tick 就不给它地形。

每一端各自流送地形。客户端在它自己的客户端刚体周围流送地形。服务端刚体的副本和实体代理都不需要地形，所以只显示同步刚体的客户端几乎不加载地形。

### 保持一块区域加载

`terrain().request(box, ticks)` 让与一个 `AABB` 重叠的区块段在接下来的 `ticks` 次更新中保持加载。还没加载的区块段按 `loadBudget` 排队，所以会在接下来几个 tick 里陆续到达，而不是一次全部加载。

```java
TerrainStreamer terrain = physics.terrain();
// 射线检测或生成刚体即将用到的一片场地，保持十秒
terrain.request(new AABB(x - 16, y - 4, z - 16, x + 16, y + 12, z + 16), 200);
```

当刚体以外的东西需要某处的地形时，就请求那块区域：在还没有刚体的地方做射线或形状投射、即将一次生成一批刚体，或者在客户端使用调试视图。查询只能看到已加载的区块段。

### 流送设置

`terrain().settings()` 每个世界一套设置。

| 设置 | 默认值 | 含义 |
| --- | --- | --- |
| `margin(float)` | `1.0` | 选择区块段之前，在刚体包围盒四周扩出的格数 |
| `lookaheadSeconds(float)` | `0.5` | 沿速度方向提前多远为刚体准备区块段 |
| `loadBudget(int)` | `32` | 每 tick 加载的排队区块段数，不算刚体已经接触的区块段 |
| `keepTicks(int)` | `40` | 最后一个需要它的刚体离开后，区块段还保留几次更新 |
| `chunkCheckTicks(int)` | `20` | 区块已经消失却没有收到卸载事件时，多久清理一次它的区块段；`0` 表示从不清理 |

```java
physics.terrain().settings().lookaheadSeconds(1.0f).loadBudget(64); // 高速弹射物
```

::: warning level 的线程
`TerrainStreamer` 要读取区块，所以 `update()` 和流送都在 level 的线程上运行。方块改动可以来自任何线程，它们先进入队列，在下一次更新时处理。
:::

### 停放的刚体

需要地形、但位于未加载区块上方的刚体会被**停放**：它被移出模拟，就像处在不 tick 的区块里的实体一样，这样它不会从缺失的地面掉下去。通过关节一个接一个连到它的所有动态刚体会和它一起停放，所以一辆车永远不会把自己的一半留在后面。区块回来后，这些刚体从原来的状态继续。

- 区块卸载时，先停放它上方的刚体，再移除它的区块段。
- 在未加载区块上方创建的刚体会一直停放，直到区块加载。
- `physics.terrain().isParked(body)` 和 `body.isParked()` 表示刚体是否被停放。停放中刚体的 `isEnabled()` 为 `false`。
- 停放不会改动你自己设置的 `setEnabled`。被你禁用的刚体解除停放后仍然是禁用的。
- 不需要地形的刚体从不停放。`setNeedsTerrain(body, false)` 会在下一次更新时放开停放中的刚体。

## 方块改动

已加载区块里的每次方块改动，在两端都会反映到地形上：玩家、Piston、爆炸、命令、`/fill`，以及客户端应用服务端发来的更新。MineBox3D 挂钩了 `LevelChunk.setBlockState`；NeoForge 的方块事件只能看到玩家做的改动。

- 改动在下一个物理 tick 开始时应用，早于任何一步。
- 接触或停在被改动格子上的刚体会被唤醒。方块被移除后，上面的木箱会掉下去。
- Fence 或 Wall 这类更高的形状出现或消失时，周围的格子也会更新。
- 放进刚体里的方块会把刚体从最近的开放面推出去。
- 未加载区块段里的改动不需要处理：区块段加载时会重新读取。

改动一个方块大约花一微秒的物理时间。见[性能](../performance.md#地形改动)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/edits.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/edits.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/edits.zh.vtt" srclang="zh" label="中文" default>
</video>
<figcaption>木地板上堆着一堆木箱，地板被一排一排移除；接着在木箱堆里执行一次 <code>PhysicsWorld.explode</code>；最后在散落的木箱之间放下一堵方块墙。</figcaption>
</figure>

## 表面材质

每个方块给其上的刚体一种表面，即来自 `TerrainMaterials` 的摩擦和恢复系数。摩擦由 Minecraft 的滑度换算：`friction = max(0, 1.5 × (1 − slipperiness))`，所以普通方块保持 Box3D 常用的 `0.6`。

| 方块 | 滑度 | Box3D 摩擦 | 恢复系数 |
| --- | --- | --- | --- |
| 大多数方块 | `0.6` | `0.6` | `0` |
| Ice、Packed Ice | `0.98` | `0.03` | `0` |
| Blue Ice | `0.989` | 约 `0.017` | `0` |
| Slime Block | `0.8` | `0.3` | `0.8`，刚体会弹起来 |

用 `TerrainMaterials.register(block, provider)` 给你自己的方块或原版方块设置不同的表面。提供器（provider）填写的 `SurfaceMaterial` 已经带有上面的默认值：

```java
// 在模组构造函数或通用设置阶段调用，早于任何 level 加载
TerrainMaterials.register(Blocks.HONEY_BLOCK, (level, pos, state, out) -> out.friction = 1.5f);
TerrainMaterials.register(MyBlocks.CONVEYOR.get(), (level, pos, state, out) -> out.tangentVelocityX = 3); // 沿 +x 方向，单位 m/s
```

`SurfaceMaterial` 还有 `rollingResistance`、`userMaterialId` 和组合模式；见[刚体与形状](../physics/bodies-and-shapes.md)。

::: warning 每个方块状态只有一个答案
对于 Minecraft 会缓存其形状的方块，每个世界里每个方块状态只询问一次提供器，答案会复用到这个状态的所有方块上。所以答案只能取决于状态，不能取决于位置。请在 level 加载前注册：已经读取过的状态，在已打开的世界里会保留原来的表面。
:::

`register` 会替换该方块原有的提供器，包括 MineBox3D 自己给 Slime Block 设置的那个。如果你给 Slime Block 写自己的提供器，需要自己设置恢复系数。

要知道刚体撞到了哪个方块，给刚体的形状打开命中事件。撞到地形的 `ContactHit` 中 `onTerrain()` 为 true，`cellX`、`cellY`、`cellZ` 指出是哪个方块。见[查询与事件](../physics/queries-and-events.md)。

## 相关页面

- [实体](./entities.md)：不需要为实体流送地形，Minecraft 自己的碰撞会处理它们。
- [调试](./debugging.md)：调试视图用黄褐色画出外露面。
- [物理 API](../physics/index.md)：针对地形的查询，以及体素网格本身。
