# 同步

服务端负责模拟，客户端负责显示。标记为同步的刚体会复制到每个能看到它的客户端，成为一个**副本**：客户端 level 物理里的一个运动学刚体，一个 tick 一个 tick 地被驱动到服务端给出的位置。玩家可以站在副本上、迈上副本、推动副本，这些操作会告诉服务端。

```mermaid
sequenceDiagram
    participant S as 服务端 LevelPhysics
    participant C as 客户端 LevelPhysics
    participant M as 你的客户端代码
    S->>S: tick：执行各步
    S->>C: BodySyncPayload：新刚体、变化的状态、移除
    C->>M: 每个新副本触发 SyncedBodyEvent.Added
    C->>C: 下一个 tick：把每个副本驱动到它的下一个状态
    M->>C: 用 renderPosition / renderRotation 绘制
    C->>S: 玩家站在刚体上的位置、它施加的推力
```

## 同步一个刚体

```java
LevelBodies.setSynced(crate, true);
```

只有服务端 level 自己物理里的刚体会被同步。同步默认关闭；`setSynced(body, false)` 或销毁刚体，会把它从所有客户端移除。私有物理从不同步，在客户端创建的刚体也从不发往任何地方。

[最小示例](./index.md#最小示例)创建了一个同步的木箱，[把它画出来](../getting-started.md#把它画出来)绘制了它的副本。

## 谁收到什么

每个服务端 tick 结束时，在各步之后，每个同步刚体会发给所在 level 中的部分玩家。玩家的客户端要满足：

- 运行着 MineBox3D 且 Box3D 已加载，因此有同步通道；并且
- 拥有刚体位置所在的区块：从这个区块到达客户端开始，直到它离开玩家视野为止。

每个这样的客户端，每个 level 每 tick 最多收到一个 payload，里面只有对它来说发生了变化的内容：

| 部分 | 时机 |
| --- | --- |
| 生成 | 这个刚体对该客户端是新的：发送它的形状、名字、质量和状态 |
| 状态 | 刚体移动、转动或速度变化。静止的刚体什么都不发 |
| 移除 | 刚体被销毁、取消同步，或离开了客户端的视野 |
| 参数调整 | 动态刚体的阻尼、重力缩放或固定旋转发生变化 |

刚体的形状、类型或质量变化时，会移除它的副本，然后重新发送。

副本携带的内容：

| 会复制 | 不会复制 |
| --- | --- |
| `name()`、`userData()`、`tag()`、`ignoredTag()` | 关节 |
| 球、胶囊、盒子和凸包形状，以及它们的过滤器、传感器标志、摩擦、恢复系数、滚动阻力和 `StepUpOn` | 网格和高度场形状。带有这类形状的同步刚体会在日志里警告一次 |
| 位置、旋转、线速度和角速度 | 附加数据（attachment），以及你的模组在刚体上保存的其他任何东西 |
| 对动态刚体：它的质量和质心 | 事件：接触、命中、传感器 |

::: tip 区分你的刚体
客户端只能靠 `name` 和 `userData` 知道这个刚体在你的模组里代表什么。创建刚体时给它起 `"mymod:crate"` 这样的名字，或设置一个 `userData` id，然后在客户端按它来查找。
:::

发给客户端的内容按连接分别记录。在同一维度重生的玩家保留他的副本。切换维度或退出登录的玩家，下次看到这些刚体时会重新收到全部内容。

## 客户端上的副本

刚体到达客户端时，会在客户端 level 的物理中创建副本。如果客户端 level 的 `LevelPhysics` 还不存在，这时会创建它。

- **运动学，从不睡眠。** 副本是被移动的，而不是被模拟的，并且从不进入睡眠，所以它会正好停在服务端刚体停下的位置。
- **短队列。** 服务端发来的状态在一个最多三项的队列里等待，更旧的会被丢弃。每个客户端 tick 取出一个，在这个 tick 内把副本驱动过去。网络抖动和两端 tick 不同步，会让某个 tick 有两个状态、某个 tick 一个也没有，但副本不会因此先停下再猛冲。
- **惯性滑行。** 没有等待中的状态时，副本按服务端的速度继续移动最多两个 tick，旋转保持不变，然后停住。
- **直接跳过去。** 副本离下一个状态超过八格时，直接跳到那里，而不是驱动过去。
- **自给自足。** 副本不需要地形，也不带来实体代理；在本地模拟的副本除外（见[客户端预测](#客户端预测)）。

所以副本比服务端落后一到三个 tick，再加上网络延迟。像其他刚体一样，用 `renderPosition` 和 `renderRotation` 绘制它。

::: warning 把副本当作只读
副本跟随服务端。移动副本会被下一个状态覆盖；你销毁的副本，要等服务端重新发送那个刚体时才会再创建。请改动服务端的刚体。
:::

### 读取副本

副本自己的 `linearVelocity` 是它当前被驱动的速度，会落后于网络。要知道服务端给出的值，询问 `SyncedBodies`：

| 调用 | 端 | 结果 |
| --- | --- | --- |
| `SyncedBodies.isReplica(body)` | 客户端 | 刚体是否是副本 |
| `SyncedBodies.networkId(body)` | 两端 | 刚体在网络上的编号：服务端上是同步刚体的编号，客户端上是副本的编号；其他刚体为 `-1` |
| `SyncedBodies.serverVelocity(replica, out)` | 客户端 | 截至最近取出的状态，服务端刚体的速度，m/s |
| `SyncedBodies.serverAngularVelocity(replica, out)` | 客户端 | 同上，角速度，rad/s |
| `SyncedBodies.serverPointVelocity(replica, x, y, z, out)` | 客户端 | 服务端刚体在世界中某一点的速度 |
| `SyncedBodies.serverMass(replica, out)` | 客户端 | 服务端刚体的质量（如果它会被实体推动）；否则返回 `false` |
| `SyncedBodies.isDynamicOnServer(body)` | 客户端 | 服务端是否在模拟这个刚体 |
| `physics.sync().replica(id)`、`replicas()` | 客户端 | 按编号取一个副本，或取全部副本 |
| `physics.sync().serverBody(id)` | 服务端 | 对应编号的同步刚体 |
| `physics.sync().knows(player, id)` | 服务端 | 该玩家的客户端是否已经收到这个刚体 |

对于不是副本的刚体，`server…` 系列调用和 `isDynamicOnServer` 返回零或 `false`，而不是抛出异常。

## SyncedBodyEvent

`SyncedBodyEvent` 告诉你副本何时出现、何时消失。它在 `NeoForge.EVENT_BUS` 上触发，运行在客户端线程上。

| 事件 | 时机 |
| --- | --- |
| `SyncedBodyEvent.Added` | 创建了一个副本：玩家开始看到这个刚体，或者刚体被重新发送 |
| `SyncedBodyEvent.Removed` | 一个副本即将消失：刚体被销毁或取消同步、玩家不再看到它，或者它正在被重新发送 |

`getReplica()` 是副本；`getNetworkId()` 是它的编号，在该 level 的所有客户端上都相同；`getLevel()` 是客户端 level。`Removed` 在副本被销毁前触发，所以这时仍可读取它。

```java
private static final Int2ObjectMap<Body> CRATES = new Int2ObjectOpenHashMap<>();

@SubscribeEvent
public static void onReplicaAdded(SyncedBodyEvent.Added event) {
    if (Crates.NAME.equals(event.getReplica().name())) {
        CRATES.put(event.getNetworkId(), event.getReplica());
    }
}

@SubscribeEvent
public static void onReplicaRemoved(SyncedBodyEvent.Removed event) {
    CRATES.remove(event.getNetworkId());
}
```

形状变化的刚体会以同一个编号先移除再添加，所以这样的映射表始终正确。

## 同步刚体上的玩家

和 Minecraft 一样，服务端相信客户端报告的玩家位置。客户端看到的刚体会晚几个 tick，所以 MineBox3D 在两个方向上都用刚体自己的坐标系发送刚体上的位置：

- **站立。** 客户端在它所站的副本上带动自己的玩家，以及玩家操控的载具。每次发送移动数据包之前，它会告诉服务端自己站在那个刚体的哪个位置。服务端在 Minecraft 检查这次移动之前，把它放到自己那个刚体的同一点上，所以速度、飞行和潜行检查都按客户端看到的情况进行。与客户端自己的移动相差太远的点不会被采纳。
- **推动。** 服务端不会用刚体检查玩家的移动，所以客户端对副本算出的推力会告诉服务端，由服务端施加。每 tick 最多接受八次推动，每次都必须在玩家三格以内，速度最高 20 m/s。
- **其他实体。** 服务端告诉每个客户端，其他站在同步刚体上的实体站在哪里，客户端让它们留在自己的副本上。
- **进入时。** 传送、重生或加入之后，客户端会让自己的玩家保持不动，直到服务端表示周围的刚体已经发送完毕，最多等 100 tick。否则，如果甲板所在的区块比甲板早一个 tick 到达，玩家就会掉下去。

## 客户端预测

默认情况下，客户端只显示服务端的刚体。预测让客户端改为自己模拟玩家周围的刚体，这样玩家对它们做的事会立即显示出来。这需要两端各有一个模组配合。

```mermaid
flowchart TD
    A["服务端：SyncedBodies.setPrediction<br/>每个玩家运行了哪一帧、在哪里"] --> B["预测中玩家附近的刚体<br/>每 tick 发送，附带帧编号"]
    C["客户端：sync().setPredictor<br/>在哪里预测、它自己的刚体"] --> D["中心附近的副本<br/>在本地模拟，而不是驱动"]
    B --> E["LevelRewind.know：<br/>服务端状态与该客户端运行结果对比"]
    D --> E
    E -->|"0.1 格和 4° 以内"| F["无需处理"]
    E -->|"偏差更大"| G["放到服务端的位置，重新运行此后的 tick"]
```

**在服务端**，在通用设置阶段用 `SyncedBodies.setPrediction(prediction)` 设置一个 `Prediction`。同一时间只能有一个模组设置。

| `Prediction` 方法 | 返回 |
| --- | --- |
| `frameOf(player)` | 服务端这个 tick 为该玩家运行的输入帧在客户端那边的编号，或 `BodySyncPayload.NO_FRAME` |
| `centreOf(player)` | 该玩家的客户端当前进行预测的位置，或 `null` |
| `ownBodyOf(player)` | 客户端当作自己刚体来预测的刚体，或 `null`（默认） |

在预测中玩家的中心十格以内，每个同步刚体每 tick 都会发送，不管有没有移动，以便它的客户端逐个检查。

**在客户端**，`physics.sync().setPredictor(predictor)` 在客户端 level 的物理上设置一个 `Predictor`；传 `null` 停止预测。

| `Predictor` 方法 | 返回 |
| --- | --- |
| `centre()` | 在本地模拟刚体的中心位置；`null` 表示当前不在任何地方模拟 |
| `localTickOf(frame)` | 运行那一帧的客户端物理 tick，或 `Long.MIN_VALUE` |
| `isOwn(tag, name)` | 某个同步刚体是否是客户端自己的。不会为它创建副本 |
| `simulates(tag, name)` | 中心附近的副本是否在本地模拟。默认 `true`；对其他玩家预测的刚体返回 `false` |
| `ownBody()` | 客户端自己的刚体，用来和服务端发来的它的状态对比 |

设置了预测器时：

- `centre()` 八格以内的副本会变成动态刚体，在本地模拟，使用服务端的质量和最近的速度。前提是服务端在模拟它，并且客户端拥有它接触的所有东西和固定它的所有关节。在本地模拟期间，它和其他动态刚体一样需要地形，开始模拟的那个 tick 就会加载它周围的方块。`SyncedBodies.isSimulated(replica)` 说明哪些副本在本地模拟。
- 这类刚体的每个服务端状态，都会和该客户端在对应 tick 时它所在的位置比较。偏差超过 0.1 格或 4° 时，刚体被放到服务端给出的位置，此后的 tick 重新模拟。
- 重新运行的 tick 只涉及中心附近的刚体。刚体绘制的位置会在六帧内过渡到它的实际位置。

## 回滚与重新模拟

`LevelRewind` 通过 `physics.rewind()` 获取。它把 level 的刚体回滚，并重新模拟过去的 tick。预测会用到它，模组也可以在任一端直接使用。它在 level 的线程上运行。

- **观察。** `watch(key, centre)` 在每个 tick 结束时记录某一点 `BUBBLE_RADIUS`（8 格）以内的刚体，保留 `HISTORY_TICKS`（20 tick）。`unwatch(key)` 停止观察。没有观察任何东西时，不做任何记录。
- **重新运行。** `resimulate(from)` 把记录的刚体恢复到 tick `from - 1` 结束时的状态，再从 `from` 运行到最后一个记录的 tick。`requestResimulation(from)` 请求在下一个 tick 开始时这样做，早于任何东西获得新的目标。`canResimulateFrom(from)` 说明这些 tick 是否还保留着。
- **修正。** `know(tick, body, x, y, z, qx, qy, qz, qw, vx, vy, vz, wx, wy, wz)` 给出某个刚体在某个 tick 结束时的真实状态。如果它与记录的偏差超过 `POSITION_THRESHOLD`（0.1 格）或 `ROTATION_THRESHOLD_DEGREES`（4°），刚体会被放到那里，并请求从下一个 tick 开始重新运行。

重新运行期间，世界里的其他刚体会被移出模拟，结束后再恢复原样。运动学刚体沿记录的路径驱动。重新运行产生的接触、命中和关节事件会被丢弃。每个重新运行的 tick 都会通知 tick 监听器的 `beforeResimTick` 和 `afterResimTick`，模组可以借此再给一次那个 tick 的输入：

```java
LevelRewind rewind = physics.rewind();
rewind.watch("mymod:arena", () -> arenaCentre);

// 稍后：tick 120 的输入迟到了
physics.addTickListener(new LevelPhysics.TickListener() {
    @Override
    public void beforeResimTick(LevelPhysics p, long tick) {
        if (tick == 120) {
            crate.applyLinearImpulseToCenter(0, 200, -150);
        }
    }
});
rewind.requestResimulation(120);
```

记录本身是 `com.lowdragmc.minebox3d.physics` 里的 `RewindHistory`：每个刚体在每个 tick 结束时的位置、旋转、速度和睡眠状态，存放在一个环形缓冲区里。`rewind.history()` 是 level 的记录。你也可以用 `new RewindHistory(ticks)` 创建自己的记录，用 `record`、`restore`、`position` 和 `rotation` 实现自己的回滚。关节和接触不会被记录，所以重新运行时会重新建立它们。

## 限制

- **没有 MineBox3D 的客户端什么都收不到。** 同步通道是可选的，所以原版客户端，或 Box3D 加载失败的客户端，仍然可以加入。它看不到任何刚体，它的玩家也会穿过刚体，因为服务端相信它报告的位置。
- **两端版本相同。** 同步 payload 带有协议版本。客户端的 MineBox3D 使用不同版本时，连接会被拒绝，所以服务端和客户端请运行同一个 MineBox3D 版本。
- **只同步 level 自己的物理。** 私有物理从不同步，客户端的刚体也不会发往服务端。
- **不同步关节。** 客户端能看到刚体在哪里，但看不到是什么连着它们。如果客户端的效果需要关节，请自己在客户端创建。
- **带宽。** 每个运动中的同步刚体，每个玩家每 tick 都要发一个状态。只同步玩家会看到和碰到的刚体，只在客户端好看的效果就留在客户端。

## 相关页面

- [实体](./entities.md)：玩家和其他实体怎样与刚体相遇。
- [调试](./debugging.md)：副本在调试视图中显示为青色。
- [多线程](../physics/threading.md)：为什么上面的每个调用都在 level 的线程上运行。
