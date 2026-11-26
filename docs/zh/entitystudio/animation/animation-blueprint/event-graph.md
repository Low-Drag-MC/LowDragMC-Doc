# 事件图表

**事件图表**（Event Graph）是蓝图里负责思考的部分：每次算姿势之前，它读取实体在做什么（走多快、是不是在下落、朝哪看），写进变量给动画图表用。它是一张脚本图表，脚本有的节点它都有，另外还有几个专为动画做的。

```mermaid
flowchart LR
    U(["事件更新"]) --> B["分支"]
    M["获取所属 Mover"] --> NN["非空"]
    NN --> B
    B --> S["设置 Speed"]
    G["获取地面速度"] --> S
```

点它的标签，或者在 Blueprint 标签里双击 **Event Graph**，就能打开它。它一开始只有一个节点 **Event Update**（事件更新），这个节点不能删除。

## 事件

事件节点是一次运行开始的地方。用 **Add Node**（添加节点）搜索它的名字来添加。

| 事件 | 什么时候运行 | 输出引脚 |
| --- | --- | --- |
| **Event Update** | 每次更新，在算姿势之前。图表的核心 | **Delta Time**（增量时间）：距图表上次运行过去的秒数，乘以组件的 **Speed**（速度）。不是固定的 tick：离得远的实体，或受 Update Rate Optimization（更新频率优化）控制的实体，运行得少，拿到的数就大 |
| **Event Initialize Animation**（事件初始化动画） | 一次，在蓝图开始在实体上运行时，第一次更新之前。编辑器的预览里也会运行 | |
| **Event Linked Animation Layers Initialized**（事件链接动画层已初始化） | 一次，紧跟在 **Event Initialize Animation** 之后，在 **Layer Overlay**（层覆盖）的层第一次链接上时 | |
| **Begin Play**（开始运行） | 一次，紧跟在它们之后，第一次更新之前。只在游戏里，预览里从不运行；组件关掉再打开时会再运行一次 | |
| **Event Post Evaluate Animation**（事件动画求值后） | 每帧姿势算完之后，在主线程上。跳过姿势的那些帧不运行 | |
| **On Animation Notify**（动画通知时） | 正在播的片段经过一个带名字的通知时，见下 | **Name**（名称） |
| **On Anim Notify State Begin**（动画通知状态开始时） | 正在播的片段进入一个通知窗口时 | **Name**、**Total Duration**（总时长，秒） |
| **On Anim Notify State Tick**（动画通知状态每 tick） | 播放头在通知窗口里的每一帧 | **Name**、**Frame Delta**（帧增量，秒） |
| **On Anim Notify State End**（动画通知状态结束时） | 播放头离开通知窗口，或者动画在窗口里停下时 | **Name**、**Reached End**（已到达结尾）：播完了为 true，被过渡或停止打断为 false |
| **Event**（事件）→ 一个蒙太奇事件 | 这个蓝图上的蒙太奇开始、混入或混出、结束、换分段，或经过一个蒙太奇通知时 | 见[蒙太奇事件](#蒙太奇事件) |

事件图表只在每个玩家的游戏里运行，为它画的实体运行。服务端一点都不跑。见[客户端和服务端](./index.md#客户端和服务端)。

### 通知事件

这四个通知事件按名字接收放在片段时间轴上的 **Notify**（通知）和 **Notify State**（通知状态）。见[通知](../clips/notifies.md)。

| 设置 | 作用 |
| --- | --- |
| `notify`（在节点的设置里） | 要听哪个名字，必须完全一样：`footstep` 听不到 `Footstep` 或 `footstep_left`。留空就每个都听，**Name** 引脚告诉你触发的是哪个 |

| 也能听到 | 来自 |
| --- | --- |
| 状态的 **Entered Notify**（进入通知）、**Left Notify**（离开通知）、**Fully Blended Notify**（完全混入通知） | 状态机里的一个状态，见[状态机](./anim-graph/state-machines.md) |
| 过渡的 **Start Notify**（开始通知）、**End Notify**（结束通知）、**Interrupt Notify**（打断通知） | 状态机里的一个过渡 |

| 听不到 | 去了哪 |
| --- | --- |
| **Play Sound**（播放音效）、**Play Photon FX**（播放 Photon 特效）、**Script**（脚本）通知 | 自己做自己的事；从不到达事件图表 |
| 蒙太奇通知（**Montage Notify**（蒙太奇通知）、**Montage Notify Window**（蒙太奇通知窗口）） | 下面的蒙太奇事件 |

通知事件在主线程上、这一帧的姿势算完之后运行，所以脚本能做的事它们都能做。

### 蒙太奇事件

加一个 **Event** 节点，选一个蒙太奇事件（**On Montage Started**（蒙太奇开始时）、**On Montage Blending Out**（蒙太奇混出时）、**On Montage Ended**（蒙太奇结束时）、**On Montage Notify Begin**（蒙太奇通知开始时）等等）：它们能听到这个蓝图的组件上播放的每个蒙太奇，不管是谁播的。每个事件、它的输出、它的过滤条件和它们来的顺序：[蒙太奇事件](../montages/events.md)。

## 变量节点

| 节点 | 作用 | 引脚 |
| --- | --- | --- |
| **Get Variable**（获取变量） | 读一个变量 | 输出：它的值，类型是变量的类型 |
| **Set Variable**（设置变量） | 写一个变量。每次更新要做的就是这件事 | 输入：执行、值。输出：执行 |

从 Blueprint 标签把变量拖到图表上，选 **Get Speed**（获取 Speed）或 **Set Speed**（设置 Speed）。见[变量](./variables.md#读和设)。

对同一个变量，**Set** 之后的 **Get** 读到的是新值。动画图表读的是事件图表在这次更新结束时留下的值。

## 辅助节点

有两个节点会把一个值从这次更新记到下次更新。每个节点、每个实体各有自己的记忆。

### Interp To

让一个值缓缓靠近目标，这样变量是滑过去的，不是跳过去的：把原始速度接进去，用出来的值做混合，混合空间就会从走平滑过渡到跑。

| 引脚 | 默认 | 表示 |
| --- | --- | --- |
| **Target**（目标，输入） | 0 | 要去哪 |
| **Rate**（速率，输入） | 10 | 多快。每次更新走完剩余距离的 `Rate × Delta Time`，这个数到 1 时一次走完：越大越干脆 |
| 输出 | | 缓动后的值。从 0 开始 |

**Rate** 为 10、每秒 60 帧时，每帧走完差距的六分之一：四分之一秒走完大约十分之九。

### Previous Value

一个值在上一次更新时是多少：和现在的值比一比，就能在某样东西变化的那次更新做点事，比如实体离开地面的那一帧。

| 引脚 | 表示 |
| --- | --- |
| **Value**（值，输入） | 要记住的值 |
| 输出 | 它上次更新时的值。第一次更新时就是这个值本身 |

两个都只支持 `float`，而且就算那次更新下游没人用它们，也照样每次更新走一步：在空中待了两秒之后，**Previous Value**（上次的值）给的仍然是上一帧的值。

### 脚本节点

脚本图表有的一切在这里都能用：**Branch**（分支）、**Sequence**（序列）、**Select**（选择）、**Compare**（比较）、**Greater Than**（大于）、**Not Null**（非空）、数学和向量节点、等待、定时器、自定义事件、**Bind Event**（绑定事件）。见脚本那一章。<!-- link: Scripting chapter, when it exists -->

::: warning 等待和定时器会让图表留在主线程
等待、定时器、**Bind Event** 或 **Custom Script Event**（自定义脚本事件）会让整个事件图表都上不了工作线程。见[工作线程](./index.md#工作线程)。
:::

## 读取实体

蓝图通过实体的移动组件读取实体。每次读取都从 **Get Owning Movement**（获取所属 Mover）开始。

| 节点 | 给出 |
| --- | --- |
| **Get Owning Movement** | 这个蓝图所驱动动画的那个移动组件：预制体里它上方最近的那个，比如 **Character Movement**（角色移动），前提是它正在移动一个身体。否则什么都没有 |
| **Get Curve Value**（获取曲线值） | 正在播的动画里某条带名字的曲线在上次更新时的值；没东西播的曲线为 0。见[曲线](../clips/curves.md) |
| **Calculate Direction**（计算方向） | 速度相对某个朝向往哪个方向走，单位是度：见下 |

**Get Owning Movement** 什么也给不出的情况：

| 什么时候 | 所以 |
| --- | --- |
| 在编辑器的预览里 | 在那里用 **Preview Values**（预览值） |
| 在按 **Skin**（皮肤）穿着的预制体上 | 是 Minecraft 在移动穿戴者，不是 ES 的移动组件。用 **Vanilla Player**（原版玩家）Java 更新，见 [Java 更新](./java-updates.md) |
| 在没有移动组件的预制体上 | 和 Skin 一样 |

把它连到每个读取节点的 **Target**（目标）上。Target 没连、或者连上的是空的读取节点会被跳过，给出 0 或 false。所以每次更新都先接 **Not Null** → **Branch**：不然在没有移动组件的地方，事件图表每次更新都会把每个变量设成 0，Preview Values 也改不动它们。

### 移动读取

在任何移动组件上：

| 节点 | 给出 | 单位 |
| --- | --- | --- |
| **Get Velocity**（获取速度） | 身体移动得多快，世界空间，只算它自己的移动（不算它站着的那条船） | 格每秒，`Vector3` |
| **Get Ground Speed**（获取地面速度） | 它沿地面的速度：去掉沿它上方向那部分的速度。走还是跑就按它来选 | 格每秒 |
| **Get Max Speed**（获取最大速度） | 它的移动模式此刻允许的最快速度 | 格每秒 |
| **Get Actor Yaw**（获取 Actor 偏航） | 身体朝哪，按 Minecraft 量偏航的方式 | 度 |
| **Get Actor Pitch**（获取 Actor 俯仰）/ **Get Actor Roll**（获取 Actor 翻滚） | 它低头倾斜了多少 / 向右侧翻了多少 | 度 |
| **Get Angular Velocity Degrees**（获取角速度，度） | 它转得多快，以（俯仰、偏航、翻滚）的速率表示；向右转时偏航为正。原地转身的身体不为零 | 度每秒 |
| **Get Control Yaw**（获取控制偏航）/ **Get Control Pitch**（获取控制俯仰） | 它被要求看向哪里；没人操控它之前就是它自己的朝向。用于瞄准偏移 | 度 |
| **Get Movement Intent**（获取移动意图） | 它想往哪走，长度 0 到 1。往墙里走时是满的，被击退带着走时为零。每个玩家的游戏里都一样 | `Vector3` |
| **Get Movement Mode Name**（获取移动模式名称） | 它所在的模式，比如 `es:walking`；还没有模式时为空 | |
| **Is Movement Mode**（是否移动模式） | 它是不是在选的那个模式里：**Walking**（行走）、**Falling**（下落）、**Swimming**（游泳）、**Climbing**（攀爬）、**Flying**（飞行）、**Gliding**（滑翔） | true / false |
| **Has Gameplay Tag**（是否有 Gameplay 标签） | 它的移动组件带不带某个标签 | true / false |
| **Get Up Direction**（获取上方向） | 对这个身体来说哪边是上，长度一格。有执行引脚：要接在执行链里 | `Vector3` |
| **Get Gravity Acceleration**（获取重力加速度） | 它下落时受的重力。有执行引脚 | 格每秒²，`Vector3` |

在 **Character Movement** 上：

| 节点 | 为 true 的时候 |
| --- | --- |
| **Is Grounded**（是否着地） | 它的脚踩在能走的东西上，不管什么模式：脚下有地面的游泳也算 |
| **Is On Ground**（是否在地面上） | 它的模式让它在地面上，比如行走 |
| **Is Airborne**（是否在空中） | 它的模式让它在空中：下落、飞行和滑翔都算 |
| **Is Falling**（是否下落） | 它在下落 |
| **Is Swimming**（是否游泳）/ **Is Flying**（是否飞行）/ **Is Gliding**（是否滑翔）/ **Is Climbing**（是否攀爬） | 它在做那种移动 |
| **Is Crouching**（是否潜行） | 它在潜行。每个玩家的游戏里都一样 |
| **Is Sprinting**（是否疾跑） | 它在被要求移动的同时疾跑：站着不动按住疾跑键不算疾跑 |
| **Get Ground Normal**（获取地面法线） | 地面朝哪，长度一格；离开地面时为零 |

::: tip 问状态，别问模式
按「在空中」切换的状态机，应该读 **Is Falling** 或 **Is Airborne**，而不是 **Is Movement Mode** → **Falling**：这样以后加的另一个也在空中的模式也能用。
:::

### Calculate Direction

用于方向混合空间（`walk_forward`、`walk_left`、`walk_backward`……）：身体移动的方向和它朝向相比偏了多少。

| 引脚 | 默认 | 表示 |
| --- | --- | --- |
| **Velocity**（速度） | | 它怎么移动，世界空间：**Get Velocity**，或者用 **Get Movement Intent** 看它想做什么 |
| **Facing**（朝向） | | 它的偏航：**Get Actor Yaw** |
| **Dead Zone**（死区） | 0.01 | 速度低于它就算静止，结果为 0，这样正在停下的身体不会在几个方向之间闪 |
| **Up**（上） | 世界的 | 量朝向时绕的那个上方向：贴在墙上的身体用 **Get Up Direction** |
| 输出 | | 正前方 0，向左横移 −90，向右横移 +90，正后方 ±180 |

## 例子：速度、方向和下落

`my_anim` 的事件图表，用于由 **Character Movement** 移动的预制体。先声明三个变量：`Speed`（`float`）、`Direction`（`float`）、`Falling`（`bool`）。

```mermaid
flowchart LR
    U(["事件更新"]) --> B["分支"]
    OM["获取所属 Mover"] --> NN["非空"]
    NN --> B
    B --> S1["设置 Speed"]
    S1 --> S2["设置 Direction"]
    S2 --> S3["设置 Falling"]
    GS["获取地面速度"] --> S1
    GV["获取速度"] --> CD["计算方向"]
    AY["获取 Actor 偏航"] --> CD
    CD --> S2
    F["是否下落"] --> S3
```

| # | 节点 | 连自 | 连到 |
| --- | --- | --- | --- |
| 1 | **Get Owning Movement** | | **Not Null**，以及 4、5、6、8 的 **Target** |
| 2 | **Not Null** | 1 | **Branch** 的条件 |
| 3 | **Branch** | **Event Update** 的执行引脚 | True → 7 |
| 4 | **Get Ground Speed** | Target：1 | 7 的值 |
| 5 | **Get Velocity** | Target：1 | 9 的 **Velocity** |
| 6 | **Get Actor Yaw** | Target：1 | 9 的 **Facing** |
| 7 | **Set Speed** | 执行：3 的 True | 执行 → 10 |
| 8 | **Is Falling** | Target：1 | 11 的值 |
| 9 | **Calculate Direction** | 5、6 | 10 的值 |
| 10 | **Set Direction**（设置 Direction） | 执行：7 | 执行 → 11 |
| 11 | **Set Falling**（设置 Falling） | 执行：10 | |

<figure>
<img src="/assets/entitystudio/animation/abp-event-graph-example.webp" alt="做好的事件图表：Event Update 接到按 Get Owning Movement 的 Not Null 判断的 Branch，然后依次是 Set Speed、Set Direction 和 Set Falling，分别由 Get Ground Speed、由 Get Velocity 和 Get Actor Yaw 算出的 Calculate Direction，以及 Is Falling 提供值">
<figcaption>上表对应的图表。一个 <b>Get Owning Movement</b> 接到每个读取节点的 <b>Target</b>。</figcaption>
</figure>

然后动画图表按 `Speed` 混合 `locomotion`，按 `Direction` 混合一个方向混合空间，`Falling` 为 true 时状态机进入它的跳跃状态。在预览里，**Branch** 走 False 那一边，所以 **Preview Values** 仍然说了算。

要让速度缓一点，在 **Get Ground Speed** 和 **Set Speed** 之间放一个 **Interp To**（插值到），**Rate** 设为 8。

## 函数

选中一些节点，右键 → **Create Subgraph from Selection**（用选中内容创建子图表）：它们会变成一个节点，也就是一个函数，可以重复使用，也可以折叠起来。双击它进到里面；图表上方的路径能带你回来。变量、移动读取和每个节点在函数里面和外面一样能用。

## 调用组件

组件提供给脚本的每个函数都能在这里调用，在 **Add Node** 里按名字搜：**Animation Blueprint**（动画蓝图）组件自己身上的蒙太奇函数（**Montage Play**（播放蒙太奇）、**Montage Stop**（停止蒙太奇）、**Montage Is Playing**（蒙太奇是否在播放）等等），连同它们的引脚列在[播放蒙太奇](../montages/playing.md#组件函数)里；还有 **Save Pose Snapshot**（保存姿势快照）和 **Reset Anim Instance Dynamics**（重置动画实例动力学），见[组件](./component.md#其他)。用了其中任何一个，事件图表就会留在主线程上；上面那些移动读取不会。

## 线程安全

开着 **Event Graph on Worker**（事件图表在工作线程运行，默认开）时，事件图表在工作线程上运行，除非它的某个节点、或者选中的某个 Java 更新（比如 **Vanilla Player**）让它留在主线程上。什么安全、什么不安全、日志会说什么：[工作线程](./index.md#工作线程)。

## 下一步

- [动画图表](./anim-graph/index.md)：把变量变成姿势。
- [Java 更新](./java-updates.md)：用 Java 写的变量，给由 Minecraft 移动的预制体用。
