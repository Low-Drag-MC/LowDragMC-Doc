# 即时移动效果

**即时移动效果**在身体的下一个 tick 写一次它的移动状态，然后就没了：传送、切换模式、冲量、新的重力、开始疾跑。这一页讲排入它的三个节点、各端什么时候运行它、七种效果，以及模式、重力和上方向的节点。

| | |
| --- | --- |
| 持续 | 一个 tick |
| 存在哪 | 玩家的游戏里这个 tick 的请求中（所以重放时会再应用一次），或者服务端的一个队列里 |
| 同时 | 最多 8 个等着下一个 tick，最多 32 个预定在之后的 tick |
| 种类 | 内置七种，在节点上选；别的模组可以添加更多 |

## 三个节点

都在 Add Node → **Movement**（移动）下。每个只有一个设置，**Instant Movement Effect**（即时移动效果）：选好种类，它的设置就变成节点的引脚。

<figure>
<img src="/assets/entitystudio/movement/instant-effect-node.webp" alt="一个 Schedule Instant Movement Effect As Authority 节点，Instant Movement Effect 一行选了 Teleport Effect：Target Location、Use Actor Rotation 和 Target Yaw 成了引脚，右边是 Next 和 Return Value">
<figcaption>选了 <b>Teleport Effect</b> 的 <b>Schedule Instant Movement Effect As Authority</b>：这个种类的设置变成了引脚（<b>Target Location</b>、<b>Use Actor Rotation</b>、<b>Target Yaw</b>），<b>Return Value</b> 在右边。</figcaption>
</figure>

| 节点 | 什么时候运行 | 在哪 | 用于 |
| --- | --- | --- | --- |
| **Queue Instant Movement Effect**（排入即时移动效果） | 身体的下一个 tick | 调用它的那一端 | 在两端以同样方式运行的脚本 |
| **Schedule Instant Movement Effect**（预定即时移动效果） | 几个 tick 之后：**Character Movement**（角色移动）上 **Event Scheduling Min Delay**（事件调度最小延迟）的时长，默认 0.3 秒，向上取整到整 tick | 调用它的那一端 | 两端各自的脚本预定同一个效果，让它们在同一个 tick 运行 |
| **Schedule Instant Movement Effect As Authority**（预定即时移动效果，权威端） | **Event Scheduling Min Delay** 之后，在服务端和操控身体的玩家的游戏里，同一个 tick | 只在服务端 | 服务端为玩家操控的身体决定的任何事：弹射台、击退、传送。没有纠正 |

| 返回 false 的情况 | |
| --- | --- |
| 没选种类，或者选的种类这一端不认识 | 也会记一次日志 |
| 这个副本不自己计算移动 | 另一个玩家看到的身体：它是按服务端的 tick 画出来的 |
| 这次运行响应的是由另一端决定的命中 | 客户端那份命中会把效果应用两次；命中归服务端 |
| 队列满了 | 下一个 tick 8 个，预定 32 个 |
| **As Authority**（权威端）在服务端以外的地方调用 | 也会记一次日志：`… ran in a script on a client and did nothing there` |

### 玩家的身体用哪一个

```mermaid
flowchart LR
    S["服务端决定"] --> A["Schedule As Authority"]
    A --> W["等大约 0.3 秒"]
    W --> B["服务端和玩家在同一个 tick 运行"]
```

| 调用 | **Queue** / **Schedule** | **Schedule … As Authority** |
| --- | --- | --- |
| 只在服务端 | 服务端应用它；一个来回之后，玩家的游戏被纠正过去（画面一跳） | 两端在同一个 tick 应用，大约从现在起 0.3 秒后。画面不跳 |
| 只在玩家的游戏里 | 玩家的猜测：服务端从没应用过，所以下一次纠正会把它收回 | 什么都不做；日志提示一次 |
| 由在两端都运行的脚本，在同一个 tick | 两端都 **Queue**：两端都应用，没有纠正。两端都 **Schedule**：两端在之后的同一个 tick 应用 | |
| 在另一个玩家看到的身体上 | 什么都不做 | 什么都不做 |

延迟是不纠正的代价。用一段引出效果的动画把它藏起来（弹射前先蹲一下），或者把 **Event Scheduling Min Delay** 调到比你的玩家的来回时间更长。即使这样还是晚到的效果，会靠一次重放放进去，仍然没有纠正。

::: warning 客户端和服务端都预定服务端的效果，会运行两次
**As Authority** 自己就会把效果发给玩家的游戏。如果脚本又在玩家的游戏里预定了同一个效果，那里就会应用两次。
:::

## 种类

### Teleport Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Target Location**（目标位置） | 0, 0, 0 | 去哪，世界位置 |
| **Use Actor Rotation**（使用 Actor 朝向） | 开 | 保持身体现在的面向。关则转到 **Target Yaw**（目标偏航） |
| **Target Yaw** | 0 | **Use Actor Rotation** 关时，之后的面向，度。只是偏航：俯仰和翻滚保持不变 |

途中不做追踪，所以它会穿过墙到达那里。它不会停在墙里面：实心的位置会被抬到空处，否则传送被拒绝。

### Jump Impulse Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Upwards Speed**（向上速度） | 8.4 | 沿身体的上方向，格/秒。8.4 是普通跳跃；0 什么都不做 |
| **Air Mode**（空中模式） | 空 | 跳起的身体进入的模式。空：身体自己的空中模式。只有要把这个身体送到别的模式时才填 |

它替换身体沿上方向的速度，而不是加上去，所以已经在下落的身体和站着的身体得到同样的跳跃。要在身体正在做的事上再加，用开着 **Additive Velocity**（叠加速度）的 **Apply Velocity Effect**（施加速度效果）。

### Apply Velocity Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Velocity To Apply**（要施加的速度） | 0, 0, 0 | 格/秒，世界轴向 |
| **Additive Velocity** | 关 | 加到身体已有的速度上。关则替换它 |
| **Force Movement Mode**（强制移动模式） | 空 | 先切换到的模式，从列表里选。空则不动模式 |

ES 用它代替「添加冲量」节点。从地面弹射时要指定一个模式：身体还在行走时，地面摩擦会在同一个 tick 吃掉向上的冲量；指定下落，弹射才是弹射。

### Change Mode Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Desired Mode Name**（目标模式名称） | 空 | 要进入的模式。空，或者身体没有的模式，什么都不做 |
| **Should Reenter**（重新进入） | 关 | 即使身体已经在这个模式里，也再进入一次，重新运行它的进入：一个记着世界某些情况的模式，就是这样被告知再看一遍 |

和 **Queue Next Mode**（排入下一个模式）一样，见下文。

### Set Gravity Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Override Gravity**（覆盖重力） | **Off**（关） | 开则使用 **Gravity Acceleration**（重力加速度）；关则回到世界的重力 |
| **Gravity Acceleration** | 0, 0, 0 | 格/秒²，世界轴向，身体下落的方向。开着覆盖时为零，就是没有重力 |

身体的上方向会转成背离它的重力，除非上方向也被覆盖了。身体的碰撞箱随上方向绕着脚转动；转过的碰撞箱放不下的地方（一个从它正在走的墙上被立起来的身体），身体会被移到最近放得下的位置，在墙边。**Set Up Direction Effect**（设置上方向效果）也一样。

### Set Up Direction Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Override Up Direction**（覆盖上方向） | **Off** | 开则使用 **Up Direction**（上方向）；关则回到它的重力所对应的上方向 |
| **Up Direction** | 0, 1, 0 | 哪边是上，世界轴向，长度任意。零没有方向，会关掉覆盖 |

让身体转到墙上走，就是用它做的：上方向变了会带来哪些变化（摄像机、鼠标、俯仰限制），见[平台、重力和上方向](../character-movement/platforms-and-gravity.md)。

::: warning 两个覆盖默认都是关的
选了 **Set Gravity Effect**（设置重力效果）或 **Set Up Direction Effect** 再填一个向量还不够：还要勾上 **Override Gravity** / **Override Up Direction**，否则这个效果会把世界的放回去。
:::

### Set Sprinting Effect

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Sprinting**（疾跑） | 关 | 开则开始疾跑；关则停止 |

开始了也照样受疾跑规则管：没有东西推着身体往前，疾跑就会再停下。

## Queue Next Mode

**Queue Next Mode** 在身体的下一个 tick 让它进入一个模式：一个节点里的 **Change Mode Effect**（切换模式效果）。

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Desired Mode Name** | 空 | 模式，从列表里选 |
| **Should Reenter** | 关 | 即使身体已经在这个模式里，也再进入一次 |
| **Return Value**（返回值） | | 是否已排入 |

| | |
| --- | --- |
| 是请求，不是锁定 | 之后模式的规则照样运行。站在地上时被送进下落的身体，一个 tick 后就回到行走 |
| 飞行 | 这样进入飞行的身体会一直飞着，不需要创造模式的权限，直到有东西要求换一个模式 |
| 会上升的蒙太奇 | 夹在两个这样的节点之间播放：开始前进入飞行，结束后进入下落。行走模式下，蒙太奇的高度不被采用，见[蒙太奇的根运动](../../animation/montages/root-motion.md#由什么移动身体) |
| 端 | 同 **Queue Instant Movement Effect**：在调用它的那一端 |

**Set Movement Input**（设置移动输入）的 **Suggested Movement Mode**（建议移动模式）字段还要更弱：它只是跟着移动请求一起走的建议，见[脚本里的输入](../input/input-in-scripts.md)。

## 重力和上方向

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Set Gravity Override**（设置重力覆盖） | **Override Gravity**、**Gravity Acceleration** | 同 **Set Gravity Effect**，在这个副本上排入，在它的下一个 tick 生效 |
| **Set Up Direction Override**（设置上方向覆盖） | **Override Up Direction**、**Up Direction**（默认 0, 1, 0） | 同 **Set Up Direction Effect**，在这个副本上排入，在它的下一个 tick 生效 |
| **Get Gravity Acceleration**（获取重力加速度） | | 身体受到的重力，格/秒²：覆盖的（包括零）或世界的。有执行引脚 |
| **Get Up Direction**（获取上方向） | | 身体的上方向，长度一格。有执行引脚 |

这两个设置节点只改它们运行所在的副本。要在两端同一个 tick 转动玩家操控的身体，改用带这个效果的 **Schedule Instant Movement Effect As Authority**。

## 例子：回到出生点

命令方块、陷阱或服务端的脚本决定让一个玩家回到出生点。

1. 在脚本里，在服务端上（**Server RPC**（服务端 RPC）入口、只有服务端听得到的入口，或者 **Switch Has Authority**（按权威端切换）后面）：**Schedule Instant Movement Effect As Authority**。
2. **Instant Movement Effect** → **Teleport Effect**（传送效果）。
3. **Target Location**：出生点，比如 (0, 64, 0)。**Use Actor Rotation** 保持开着。

大约 0.3 秒后，玩家就在那里了，服务端和玩家自己的游戏在同一个 tick。如果改用 **Queue Instant Movement Effect**，玩家在服务端上立刻被移过去，而在自己的游戏里要晚一个来回才一下跳过去。

<!-- check: verify in game: a teleport scheduled as authority moves the player without a correction (the debugger's correction count stays still) -->

让身体转到墙上的例子，见[平台、重力和上方向](../character-movement/platforms-and-gravity.md)。

## 坑

| 现象 | 原因 |
| --- | --- |
| 跳跃效果什么都不做 | **Jump Impulse Effect**（跳跃冲量效果）的 **Upwards Speed** 设成了 0 |
| 重力或上方向不变 | **Override Gravity** / **Override Up Direction** 没勾 |
| 效果之后玩家被拉回去 | 只在玩家的游戏里排入（**Input Action**（输入动作）入口）。改在服务端排入，最好用 **As Authority** |
| 效果之后过一会儿玩家往前一跳 | 在服务端用 **Queue** 排入：改用 **Schedule … As Authority** |
| 效果在玩家的游戏里发生了两次 | 服务端用了 **As Authority**，玩家的游戏里又为同一件事预定了一次 |
| 从地面向上的冲量哪都去不了 | 身体还在行走：在 **Force Movement Mode** 里指定下落 |
| 切换的模式留不住 | 模式的规则把身体切走了，这是对的：在地上的身体就是在走 |
| 客户端上，命中的脚本里什么都没发生 | 在那里被拒绝了：服务端那份命中会应用它 |
