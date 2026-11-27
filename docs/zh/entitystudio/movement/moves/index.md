# 脚本里的移动

身体的移动模式决定它怎么走、怎么下落、怎么游泳。脚本通过三条通道在这之上加上移动：**分层移动**在一段时间里移动身体，**即时移动效果**一次性改变它的状态，**修饰器**改变它移动所依据的数值。这一节讲这三种通道、怎样对身体正在做的事作出反应、怎样画一个你自己的移动，以及蒙太奇播放时它的位移怎样被弯曲或改写。

| 页面 | 内容 |
| --- | --- |
| [分层移动](./layered-moves.md) | **Queue Layered Move**（排入分层移动）、八个内置移动、移动怎样混合、怎样结束 |
| [即时移动效果](./instant-effects.md) | 传送、切换模式、冲量、重力和上方向，以及各端什么时候运行它们 |
| [修饰器](./modifiers.md) | 减速、速度上限、转向变慢、锁在一个平面上 |
| [标签和事件](./tags-and-events.md) | 身体持有的标签、查询它们的节点，以及它们变化时触发的事件 |
| [移动图表](./move-graphs.md) | 画一个你自己的分层移动或转向规则 |
| [Motion Warping](./motion-warping.md) | 把蒙太奇的位移弯向一个目标、缩放它，或由脚本写出它：突刺和冲刺 |

## 三条通道

| 通道 | 做什么 | 持续 | 常见用途 | 节点 |
| --- | --- | --- | --- | --- |
| **分层移动** | 每 tick 提议一个速度（和一个转向），和模式提议的混合 | 一段时长、一个 tick，或直到被取消 | 击飞、弹射、跳到一个点、推一把 | **Queue Layered Move** |
| **即时移动效果** | 在身体的下一个 tick 写一次它的状态 | 一个 tick | 传送、切换模式、冲量、新的重力或上方向、开始疾跑 | **Queue Instant Movement Effect**（排入即时移动效果）、**Schedule Instant Movement Effect**（预定即时移动效果）、**Queue Next Mode**（排入下一个模式） |
| **修饰器** | 改变模式移动所依据的数值，不移动身体 | 一段时长、一个 tick，或直到被取消 | 减速、速度上限、转向变慢、把身体留在一个平面上 | **Queue Movement Modifier**（排入移动修饰器） |

三种都存在身体的移动状态里：玩家自己的游戏预测它们，服务端检查它们，纠正时重放它们。所以没有「添加冲量」节点：直接写进速度的冲量，第一次纠正时就会丢掉。冲量要用即时移动效果 **Apply Velocity Effect**（施加速度效果），或者一个只持续一个 tick 的分层移动。

::: tip 选错通道，它会悄悄失败
写成分层移动的减速必须提议一个速度，于是它和模式对抗，身体一顿一顿的。写成即时移动效果，它只持续一个 tick。减速是修饰器。
:::

蒙太奇的位移也是一个分层移动：片段带根运动的蒙太奇，通过同一条通道移动身体。这段位移怎样和行走混合，见[蒙太奇的根运动](../../animation/montages/root-motion.md)；弯曲或改写它的窗口，见 [Motion Warping](./motion-warping.md)。

## 一个 tick

一个移动步进里，依次发生的事：

```mermaid
flowchart LR
    E["即时移动效果"] --> M["修饰器设定数值"]
    M --> R["规则选出模式"]
    R --> L["分层移动"]
    L --> O["模式提议"]
    O --> X["混合"]
    X --> F["结束速度"]
    F --> S["扫掠"]
```

| 步骤 | |
| --- | --- |
| 即时移动效果 | 这个 tick 排入的一切，在任何东西移动之前应用 |
| 修饰器 | 这个 tick 的数值（行走速度、加速度、转向速率……）由作者设定的数值和每个正在运行的修饰器算出来 |
| 规则 | 模式的过渡规则为这个 tick 选出模式 |
| 分层移动 | 每个正在运行的移动提议自己的那部分，再合在一起，见[移动怎样混合](./layered-moves.md#移动怎样混合) |
| 模式 | 模式提议它自己的移动。有分层移动用 **Override All**（全部覆盖）覆盖一切时跳过 |
| 混合 | 分层移动合起来的结果加到模式的提议上，或者替换它 |
| 结束速度 | 在这个 tick 结束的移动，留下它被要求留下的速度 |
| 扫掠 | 身体移动：被墙挡住、走上台阶、被它站着的东西带着走 |

## 由哪一端排入

玩家自己的游戏让身体跑在服务端前面，服务端再检查它。下面每个节点都说明它可以在哪里运行，以及只有一端运行它时会怎样。这一节每一页背后都是这条规则。

| 节点 | 运行在 | 只在服务端调用，对玩家操控的身体 | 只在玩家的游戏里调用 |
| --- | --- | --- | --- |
| **Queue Layered Move** | 只在服务端 | 服务端移动身体；一个来回之后，玩家被纠正过去 | 什么都不做；日志提示一次 |
| **Queue Movement Modifier**、**Cancel Modifier From Handle**（按句柄取消修饰器） | 只在服务端 | 生效；玩家被纠正过去 | 什么都不做；日志提示一次 |
| **Cancel Movement Effects**（取消移动效果） | 只在服务端 | 结束所有分层移动；玩家被纠正 | 什么都不做；日志提示一次 |
| **Schedule Instant Movement Effect As Authority**（预定即时移动效果，权威端） | 只在服务端 | 在服务端和玩家的游戏里同一个 tick 运行，大约 0.3 秒之后。没有纠正 | 什么都不做；日志提示一次 |
| **Queue Instant Movement Effect**、**Schedule Instant Movement Effect** | 调用它的那一端 | 在服务端运行；玩家被纠正过去 | 玩家的猜测：服务端从没运行过它，所以下一次纠正会把它收回 |
| **Queue Next Mode**、**Set Gravity Override**（设置重力覆盖）、**Set Up Direction Override**（设置上方向覆盖） | 调用它的那一端 | 同上 | 同上 |
| **Cancel Features With Tag**（取消带标签的移动功能） | 调用它的那一端 | 结束那里带着这个标签的东西；玩家被纠正 | 被收回，除非服务端也做同样的事 |
| **Add Gameplay Tag**（添加 Gameplay 标签）、**Remove Gameplay Tag**（移除 Gameplay 标签） | 只在那个副本上 | 从不发送到任何地方，见[标签和事件](./tags-and-events.md#添加的标签) | 从不发送到任何地方 |

「在调用它的那一端」运行的节点，在不自己计算移动的副本上（另一个玩家看到的身体）什么都不做；在响应由另一端决定的命中时也拒绝运行：命中归服务端，客户端那份命中会把效果应用两次。

::: warning 在 Input Action 入口里排入，服务端那边什么都不会发生
**Input Action**（输入动作）入口只在玩家自己的游戏里运行。在那里调用 **Queue Layered Move** 或 **Queue Movement Modifier** 什么都不做，上面那些只在服务端运行的节点也一样；每个都会在日志里提示一次（`… ran in a script on a client and did nothing there`）。用 **Call Server RPC**（调用服务端 RPC）把按键发上去，在 **Server RPC**（服务端 RPC）入口里排入，就像[修饰器](./modifiers.md#例子：瞄准时减速)那一页的做法。
:::

按键自己会发上去的只有移动请求：**Set Movement Input**（设置移动输入），见[脚本里的输入](../input/input-in-scripts.md)。脚本排入的其他一切，都留在排入它的那一端。

```mermaid
flowchart LR
    K["玩家的游戏里按键"] --> P["服务端 RPC"]
    P --> Q["服务端排入移动"]
    Q --> S["发送状态"]
    S --> C["玩家被纠正过去"]
```

服务端排入的移动，要晚一个来回才以纠正的形式到达操控这个身体的玩家。对玩家没要求的击飞来说，这是对的。对玩家自己的冲刺来说，就会觉得慢：玩家自己的移动是一个蒙太奇，由玩家的游戏在一个预测键下抢先播放，见[例子：冲刺](./motion-warping.md#例子：冲刺)。

## 用哪一个

| 你想要 | 用 | 页面 |
| --- | --- | --- |
| 玩家的冲刺、闪避或突刺 | 在玩家的游戏里抢先播放的蒙太奇，位移来自根运动或 **Script Root Motion**（脚本根运动）窗口 | [例子：冲刺](./motion-warping.md#例子：冲刺) |
| 落在目标上的突刺 | **Motion Warping**（运动扭曲）窗口和一个扭曲目标 | [Motion Warping](./motion-warping.md) |
| 命中造成的击飞或击退 | 在服务端的 **On Hit**（命中时）里用 **Queue Layered Move**，选 **Jump To**（跳到）、**Linear Velocity**（线性速度）或 **Launch**（发射） | [分层移动](./layered-moves.md#例子：命中时击飞) |
| 由服务端决定、玩家立刻感受到的弹射台或一推 | **Schedule Instant Movement Effect As Authority** 配 **Apply Velocity Effect** | [即时移动效果](./instant-effects.md) |
| 传送 | **Teleport Effect**（传送效果） | [即时移动效果](./instant-effects.md#teleport-effect) |
| 让身体进入一个模式 | **Queue Next Mode** | [即时移动效果](./instant-effects.md#queue-next-mode) |
| 减速、加速 | **Scaled Speed Modifier**（速度缩放修饰器） | [修饰器](./modifiers.md) |
| 地形带来的速度上限 | **Speed Cap Modifier**（速度上限修饰器） | [修饰器](./modifiers.md#speed-cap-modifier) |
| 身体着地时扬起尘土 | `mover.is_on_ground` 上的 **On Mover Tag Added**（移动标签添加时） | [标签和事件](./tags-and-events.md#例子：着地扬尘) |
| 内置移动都做不出的移动 | 一个移动图表 | [移动图表](./move-graphs.md) |
| 把一个点周围的所有东西推开或拉近 | **Radial Force**（径向力）组件 | [下文](#radial-force) |
| 由动画带着走的移动 | 带根运动的蒙太奇 | [蒙太奇的根运动](../../animation/montages/root-motion.md) |

## Radial Force

**Radial Force** 组件在 Add Component → **Movement**（移动）下。它把所在对象周围一定半径内的每个身体推开或拉近：启用期间持续地推，或者用 **Fire Impulse**（触发冲量）一次推一下。

<figure>
<img src="/assets/entitystudio/movement/radial-force-rows.webp" alt="检视面板里的 Radial Force 组件，全是默认值：Radius 2、Inner Radius 0、Falloff Constant、Force Strength 10、Impulse Strength 10，Ignore Owning Actor 和 Ignore Instigator 勾着，Affects Non Living 没勾">
<figcaption>刚添加的 <b>Radial Force</b>，每一行都是默认值。</figcaption>
</figure>

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Radius**（半径） | 2 | 能推到多远，单位格（0 到 256） |
| **Inner Radius**（内半径） | 0 | 比这更靠近中心的东西不会被推。带内半径的吸引，会让身体停在中间那片平静的「风眼」里，而不是穿过中心再飞出去 |
| **Falloff**（衰减） | **Constant**（常量） | **Constant**：边缘和中心一样强。**Linear**（线性）：到边缘减弱到零 |
| **Force Strength**（力强度） | 10 | 启用期间持续的推力，格/秒²，方向背离中心。小于零就是吸引。它会让速度不断增加，直到和阻碍身体的东西相互抵消 |
| **Impulse Strength**（冲量强度） | 10 | **Fire Impulse** 给的一推，格/秒，作为速度的变化量 |
| **Ignore Owning Actor**（忽略所属 Actor） | 开 | 不推这个预制体所在的身体 |
| **Ignore Instigator**（忽略发起者） | 开 | 不推这个预制体为之生成的那个，即生成时的 **Instigator**（发起者） |
| **Affects Non Living**（影响非生物） | 关 | 也推掉落物和箭。关：只推活的身体。正在模拟的刚体不管哪样都会被推 |

| | |
| --- | --- |
| **Fire Impulse** | 立刻对范围内的所有东西推一下。返回它推到的身体；在客户端上什么都不返回 |
| 在哪推 | 只在服务端。客户端上的预制体副本什么都不推，可以随便画特效 |
| 带 **Character Movement**（角色移动）的身体，包括玩家 | 通过它自己的移动来推，按服务端的预定安排，让玩家的游戏在同一个 tick 运行：没有纠正 |
| 其他实体 | 按 Minecraft 的方式推，和命中的击退一样 |
| 重量 | 不考虑：大型生物和小型生物受到同样的推力 |

::: tip 只炸一次
组件启用期间每个 tick 都在推。要做爆炸，把 **Force Strength** 设成 0，在预制体脚本的 **Begin Play**（开始运行）里调用一次 **Fire Impulse**。
:::

## 没有 Character Movement 的身体

原版生物没有 ES 的移动。**Queue Layered Move** 落到这样一个身体上时（比如击飞一只僵尸），ES 在这次移动期间借给它一个 **Temporary Mover**（临时 Mover）：一个带 **Character Movement** 的内置小预制体，不会画出来。它挂着期间，生物自己的寻路推不动任何东西；一旦没有分层移动了（或者 20 tick 内一直没有移动到来），它就被摘掉，身体交还给 Minecraft。你永远不用自己添加它。

即时移动效果和修饰器不会借到 Mover：在没有 **Character Movement** 的身体上，它们什么都不做。

## 下一步

从[分层移动](./layered-moves.md)开始：那里的混合规则，其他每一页都会提到。
