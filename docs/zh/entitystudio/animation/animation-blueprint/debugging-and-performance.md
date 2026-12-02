# 调试与性能

怎么在动画蓝图运行时观察它，在它的编辑器里，以及在游戏里的实体上；还有每一项会改变它开销的设置。调试器窗口本身在[调试器](../../editor/debugger.md)里讲；这一页讲它显示的动画部分。

## 在哪里看

| 在哪 | 看什么 | 用来 |
| --- | --- | --- |
| 蓝图编辑器的预览 | 蓝图在它的 **Preview Subject**（预览主体）上，由 **Preview Values**（预览值）驱动 | 搭建和调整：改一个值，看图表怎么反应 |
| 调试器：`/es debugger`，或仿真时的 **Runtime**（运行时） | 世界里的一个实体：蓝图的图表，只读，由这个实体点亮 | 在真实游戏里弄清「这个生物为什么这么做？」 |
| **F3 + E** | 叠在游戏画面上的文字，显示你自己这个实体和你看着的那个 | 什么都不想打开，快速看一眼 |
| **Observe Bone**（观察骨骼）节点 | 一根骨骼在图表某一点上的位置 | 调 IK 和其他骨骼控制 |

蓝图编辑器只跟着它自己的预览：它不会连到世界里的实体上。要看一个正在运行的实体的图表，在调试器里打开它的 **Animation Blueprint**（动画蓝图）组件：同样的图表会出现在那里，由那个实体点亮。

## 在蓝图编辑器里

预览一直处在被观察的状态：它的图表随着播放亮起来，不用打开任何开关。

| 想要 | 做法 |
| --- | --- |
| 驱动变量 | Blueprint 标签里的 **Preview Values**：改 **Speed**，看走路变成小跑。那里的东西都不保存。见[预览值](./editor.md#预览值) |
| 看某一刻 | 在画面下方暂停（**Space**）。图表保持当时显示的样子 |
| 放慢 | 画面下方的速度按钮：**x0.1**、**x0.25**、**x0.5** |
| 从头开始 | 画面下方的重新开始：每个播放器回到开头，每个状态机回到 **Entry**（入口） |
| 看开销 | **View**（视图）→ **Display Info**（显示信息）：角落里显示 `anim 0.123 ms`，这个预览自己的姿势耗时 |

预览里不能逐帧步进。**Java Updates**（Java 更新）不在那里运行，所以它们写的变量停在默认值：见[预览里运行什么](./editor.md#预览里运行什么)。

## 看懂运行中的图表

编辑器的预览和调试器里出现的是同样的标记。

| 你看到 | 在 | 表示 |
| --- | --- | --- |
| 一根又亮又粗的连线，上面有点在流动 | 姿势连线 | 姿势正从它流过。越粗越亮，这个分支在最终姿势里的权重越大 |
| 一根细的普通连线 | 姿势连线 | 没有权重：这一帧跳过这个分支，它的播放头停在原处 |
| 点停着不动 | 姿势连线 | 预览暂停了 |
| 底边上一条在填充的进度条 | **Sequence Player**（序列播放器）、**Blend Space**（混合空间） | 播放头在片段里从头到尾的位置。没有进度条：这一帧这个播放器没运行 |
| 绿色描边，权重越大越亮 | 状态 | 这个状态在姿势里。交叉淡化时两个一起发光 |
| 状态上方的 `73% · 1.2s` | 状态 | 它在所属状态机的姿势里占的份额，以及它当上当前状态多久了 |
| 状态上方的 `27%` | 状态 | 一个正在淡出的状态：只显示份额 |
| 一个亮绿色的过渡，上面有一个点在跑 | 过渡 | 一次正在进行的交叉淡化；点表示进行到哪了 |
| **Inspector**（检视面板）里的 **Observed**（观察值）› **Translation**（位移）、**Rotation**（旋转）、**Scale**（缩放） | **Observe Bone** | 那根骨骼在图表那一点上的位置。见 [Observe Bone](./anim-graph/skeletal-controls.md#观察骨骼) |

只有姿势连线会亮。数字、真假和向量连线照常显示，**Event Graph**（事件图表）上什么都不会亮：要看它们的结果，就把它们当变量来读，在 **Preview Values** 里，或者在调试器的 **Live**（实时）列表里。

在图表里两处被调用的层会作为两份副本运行。它的标签显示这一帧权重更大的那份。

状态机的标记，包括叠在交叉淡化上的交叉淡化，在[状态机](./anim-graph/state-machines.md#看它运行)里有完整的说明。

## 在实体上：调试器

1. 打开调试器：在游戏里输入 `/es debugger`，或者在[仿真](../../editor/simulation.md)时打开 **Runtime** 标签。
2. 把身体一路展开到带着蓝图的那个对象，比如 `es_player`。
3. 双击它的 **Animation Blueprint** 组件。它的标签就打开了。

<figure>
<img src="/assets/entitystudio/animation/abp-debugger-window.webp" alt="调试器窗口：层级一直展开到玩家穿着的 my_first_entity 的 Animation Blueprint 组件；它的标签里先是 Pose Source，然后是 Live 列表（Blueprint my_anim、State machines Locomotion Moving 100%、Variables 里 Speed 4.32），旁边是点亮的主动画图表：Locomotion、Linked Anim Layer UpperBody、Slot DefaultSlot、Output Pose">
<figcaption>玩家穿着 <code>my_first_entity</code> 在走路：它的 <b>Animation Blueprint</b> 标签。穿在身上时，最上面一行以玩家的名字开头。<b>Control Rig</b> 是折叠的：这个蓝图里没有控制绑定。</figcaption>
</figure>

标签最上面一行是组件所在的位置（`my_first_entity #37 › body › Root › es_player`），下面是 `this client's copy`：动画在每个玩家的游戏里算，从不在服务端上算，所以调试器显示的是你这个游戏里的那份。标签里有三个部分，每个都能在标题下折叠。

| 部分 | 显示 |
| --- | --- |
| **Pose Source**（姿势源） | 有没有东西在摆姿势，姿势有没有传到骨骼上 |
| **Animation Blueprint** | 左边是实时的值，右边是蓝图的图表 |
| **Control Rig**（控制绑定） | 每个 **Control Rig** 节点的绑定，见[下面](#控制绑定) |

### 姿势源

| 行 | 表示 |
| --- | --- |
| `25 joints, 25 bound to objects` | 骨架的关节数，以及其中多少个在移动层级里的对象。绑定的少时显示蓝色：有关节没有对应的对象，有时是故意的（辅助关节），有时是对象改了名、对不上了 |
| `pose #545` | 每做一个姿势就加一。游戏暂停时也继续计数（姿势照样在做，只是时间不走）；它停着不动，说明没有东西在给它摆姿势：这个实体没被画出来 |
| `no skeleton — nothing to pose`（红色） | 组件没有 **Skeleton**（骨架）：模型停在绑定姿势。见[组件](./component.md#把蓝图放到预制体上) |
| **Physics**（物理）几行 | 只在有物理资产时出现：什么在模拟、什么跟着动画。和物理资产一起讲 <!-- link: Physics chapter, when it exists --> |

### 动画蓝图

左边是 **Live**：这一刻的值。右边是蓝图的各张图表，作为标签：**Main Anim Graph**（主动画图表）、**Event Graph**，以及每个层一个标签。

| 图表 | |
| --- | --- |
| 只读 | 什么都不能移动、连线或输入 |
| 点亮 | 按[看懂运行中的图表](#看懂运行中的图表)里说的那样，由这个实体点亮 |
| 进入 | 双击状态机、状态或过渡的规则进到里面，和编辑器里一样 |
| **Inspector** | 折叠着，给图表留出地方：点一下它的箭头就展开，只读。**Observe Bone** 的读数就在那里 |
| 保持最新 | 再次保存蓝图会重新打开图表；实体重新生成后会继续跟着它 |

**Live** 列表，从上到下：

| 行 | 例子 | 表示 |
| --- | --- | --- |
| `Blueprint` | `Blueprint  my_anim` | 列表显示的是哪个蓝图：组件播放的那个，或者列表上方选的覆盖层（`Blueprint  bow_anim`），见[选择覆盖层](#选择覆盖层) |
| 没在运行（红色） | `not running — its assets have not all resolved here` | 蓝图、骨架或某个片段在这个游戏里还没加载，或者加载失败了：模型处在绑定姿势。编译不过的蓝图会在日志里说明原因 |
| **State machines**（状态机） | `Locomotion  Walk 73% · 1.2s  ← Idle 27%` | 这一帧运行了的每个状态机：它的当前状态、那个状态的份额和在里面待了多久，然后 `←` 后面是每个还在淡出的状态和它的份额。交叉淡化进行时显示蓝色 |
| | | 没有权重的分支上的状态机不列出来：它是冻住的，列出来描述的也是已经过去的一刻 |
| **Montages**（蒙太奇） | `swing  Default  0.42s  ×1  w 1.00` | 每个正在播的蒙太奇：它的分段、位置、播放速率和权重。作为蒙太奇播放的片段显示为 `hurt on` 加上它的槽位 |
| | `[blending out]` / `[paused]` | 正在结束，或者被停住了 |
| **Rigid bodies**（刚体） | `… (the body's)  3/12 simulated · 2 steps 0.08 ms` | 每个 **Rigid Body**（刚体）节点：物理资产（用组件自己的那个时显示 `the body's`）、有多少刚体在模拟、这一帧用了几步、花了多少时间。`[not running]`：没有权重传到它；`deferred`：它的 **Simulation Timing**（模拟时机）是 **Deferred**（延迟） |
| **Variables**（变量） | `Speed  4.32` | 每个变量此刻在蓝图里的值：事件图表和 Java 更新写进去的。资产显示短名字 |

::: tip 和 Get Anim Variable 不是一回事
这里的 **Variables** 是动画图表这一帧读到的值。脚本的 **Get Anim Variable**（获取动画变量）读的是脚本设的值，不是事件图表算出来的。两者不一样时，说明事件图表盖掉了脚本的值。
:::

#### 选择覆盖层

组件的 **Layer Overlay**（层覆盖）里有蓝图时，列表上方会出现一个选择器：**This blueprint**（本蓝图），然后是每个覆盖层的名字，比如 `bow_anim`。选一个覆盖层，**Live** 第一行会显示它的名字（`Blueprint  bow_anim`），下面是它自己的变量和状态机，右边是它自己的图表。它的 **Main Anim Graph** 标签保持暗着：覆盖层只运行它的层。见[动画层](./layers.md#观察层的运行)。

<figure>
<img src="/assets/entitystudio/animation/abp-debugger-overlay.webp" alt="Live 列表上方选了 bow_anim 的调试器：列表显示 Blueprint bow_anim；UpperBody 标签里 bow_anim 的层亮着，Input Pose 和 Play bow_aim_right 接到 Layered Blend Per Bone，再接到 Output Pose">
<figcaption><b>Layer Overlay</b> 里的 <code>bow_anim</code>，在 <b>Live</b> 列表上方选中：它自己的那几行，以及它亮着的 <b>UpperBody</b> 标签。（它的 <b>Main Anim Graph</b> 标签保持暗着。）</figcaption>
</figure>

#### 没有图表时

如果蓝图的图表不在这个游戏的库里（用 Java 写的蓝图，或者只带编译后形式发布的蓝图），右边会显示 `no graph to show — …`。**Live** 列表照样能用。

### 控制绑定

蓝图里每个 **Control Rig** 节点一项。有好几个时，列表上方的选择器决定右边显示哪一个。

| 行 | 表示 |
| --- | --- |
| 绑定的名字，然后是 `43 elements: 25 bones, 6 controls…` | 绑定由什么组成 |
| `weight 0.50 · has: …` | 节点的 alpha，以及绑定能运行的事件。小于 1 时显示蓝色 |
| `stopped: it broke while running…`（红色） | 绑定出错了，在重新开始之前一直停着 |
| `214 instructions · 4.1 µs a frame` | 它一帧花多少，下面列出它最慢的三个节点 |
| **Variables**、**Controls**（控制器）、**Said**（输出消息） | 它的变量（`in`、`out` 或 `its own`）、它的控制器的当前值，以及它给出的消息 |

右边是绑定的图表，只读，下面是它运行的步骤；这一部分在视野里时，可以让绑定在某个节点之后停下，再从那里单步。你看着它的时候，绑定也会在世界里画出它的控制器。见[控制绑定节点](./anim-graph/control-rig-node.md)。<!-- check: link the Control Rig chapter's debugging page once it exists -->

### 调试器不显示什么

| 不显示 | 改用 |
| --- | --- |
| 之前的时刻：没有录制，也不能拖动回看 | 冻住世界，见[定格某一刻](#定格某一刻) |
| 曲线的值 | 在事件图表里把 **Get Curve Value**（获取曲线值）存进一个变量：它会显示在 **Variables** 下面。见[读取实体](./event-graph.md#读取实体) |
| 触发了哪些通知 | 让通知的事件设一个变量，比如 `LastStep`。见[通知事件](./event-graph.md#通知事件) |
| 服务端的那份 | 没什么可显示的：服务端不运行事件图表，也不运行动画图表。它播的蒙太奇会传到你这份上，显示在 **Montages** 那几行里 |
| 亮起的数值连线和事件图表 | **Variables** 那几行 |
| 覆盖层的层里的 **Control Rig** 节点 | **Control Rig** 部分只列出底层蓝图自己的节点 |

## F3 + E

按住 **F3** 再按 **E**。对你自己这个实体和准星下的那个，**Animation Blueprint** 组件的卡片显示的行和调试器的 **Pose Source** 与 **Live** 列表一样：状态机、蒙太奇、刚体、每个变量。每个控制绑定用几行概括。没有图表，也不列出覆盖层。见 [F3 + E](../../editor/debugger.md#f3-e)。

<figure>
<img src="/assets/entitystudio/animation/abp-f3e.webp" alt="作为 my_first_entity 走路时叠在游戏上的 F3 + E：卡片上写着 You: Dev、Animation Blueprint、Pose、Blueprint my_anim、State machines Locomotion Moving 100% 2.5s，以及 Variables 里 Speed 4.32">
<figcaption>作为 <code>my_first_entity</code> 走路时的 <b>F3 + E</b>：它的 <b>Animation Blueprint</b> 组件的卡片。</figcaption>
</figure>

## 定格某一刻

| 在哪 | 冻住 | 单步 |
| --- | --- | --- |
| 蓝图编辑器 | 在预览下方暂停 | 没有；用 **x0.1** 看慢动作 |
| 仿真 | 游戏视图里的 **Pause** | **Frame Skip**（单步）：一个 tick。见[游戏视图](../../editor/simulation.md#游戏视图) |
| 你自己的世界 | `/tick freeze`：除了玩家和他们骑着的东西，所有身体都停住 | `/tick step` |
| 放慢的仿真 | **Runtime Settings**（运行时设置）→ **Speed**（速度）：×0.25、×0.5 | |

冻住的世界会让动画一起停下：你读的时候，调试器的图表和那几行都保持在那一刻。

## 常见问题

| 你看到 | 看哪里 | 通常是 |
| --- | --- | --- |
| 模型停在绑定姿势 | **Pose Source**，以及 **Live** 的第一行 | 没有 **Skeleton**、有资产没加载，或者蓝图编译不过（日志里写着 `failed to compile`） |
| 有些骨骼不动 | `… joints, … bound to objects` | **Root Bone**（根骨骼）下面的对象改了名或者不见了 |
| 状态机停在一个状态里 | 它的 **State machines** 那一行，然后看它的规则读的变量 | 某个变量从没被设过：在按 **Skin**（皮肤）穿着的预制体上，`Speed` 需要 **Vanilla Player**（原版玩家）Java 更新 |
| 脚本设的变量不起作用 | **Variables** | 事件图表也设了同一个名字，而且它说了算：它在后面运行 |
| 变量在游戏里是对的，在预览里是 0 | | Java 更新不在预览里运行。用 **Preview Values** |
| 覆盖层什么都没改变 | 选择器，以及日志 | 它的层的名字或输入姿势对不上。见[没有东西填充时](./layers.md#没有东西填充时) |
| 什么都不动，`pose #` 在计数 | **State machines**、**Montages** | 对它来说时间没在走：游戏暂停了、世界冻住了，或者组件的 **Speed** 是 0 |
| `pose #` 停着不动 | | 没有东西在画这个实体：看不见的实体不做动画工作 |
| 某个状态里的片段从来不显示 | 接进这个状态的连线，以及它的进度条 | 这个状态从来没拿到权重：检查进入它的过渡 |

## 性能

动画蓝图在每个玩家的游戏里花时间，为那个游戏画的每个实体，每一帧都花。服务端几乎不花什么：它推进蒙太奇，只在 **Server Pose Evaluation**（服务端姿势求值）要求时才摆姿势。

### 什么花多少

| 部分 | 什么时候花 | 什么让它更贵 | 怎么更省 |
| --- | --- | --- | --- |
| **Event Graph** 和 **Java Updates** | 每个实体，每次更新 | 节点多、调用重 | **Event Graph on Worker**（事件图表在工作线程运行） |
| 动画图表的分支 | 只有有权重的分支：权重为 0 的分支被跳过，播放头冻住 | 同时混合很多片段 | 让混合停在 0 或 1，别一直悬在中间 |
| 混合空间 | 同时最多采样它的三个片段（一维空间是两个） | | |
| 状态机 | 当前状态，以及正在进行的交叉淡化还占着的每个状态 | 一个叠一个开始的交叉淡化 | 更短的 **Blend Duration**（混合时长） |
| 同一个分支用在好几处 | 接到几处就算几次 | | [缓存姿势](./anim-graph/blending.md#缓存姿势)：只算一次 |
| 骨骼控制 | 每个都要算出骨架里每根骨骼在哪，然后求解 | 好几个连在一起 | **Alpha** 为 0 时跳过它；**LOD Threshold**（LOD 阈值） |
| 动画层 | 层的实现，加上每个连了线的输入姿势，哪怕实现从来不读它 | 输入连了却没用 | 不用的输入就别连：它是绑定姿势，几乎不花什么 |

### 组件的设置

会改变一个实体开销的设置（**Update Rate Optimization**（更新频率优化）、**Pose Graph on Worker**（姿势图表在工作线程运行）、**Event Graph on Worker**、**Server Pose Evaluation**、**Disable Rigid Body Anim Node**（禁用刚体动画节点））都是 **Animation Blueprint** 组件上的行，每一行省了什么、要注意什么都写在那里：见[性能与服务端](./component.md#性能与服务端)和[骨架](./component.md#骨架)。**Update Rate Optimization** 在[下面](#更新频率优化)有完整说明；两个工作线程开关见[工作线程](./index.md#工作线程)。

在 Java 里，其中四个可以在实体运行时改：`AnimationBlueprintComponent` 上的 `setUpdateRateOptimization(boolean)`、`setParallelPoseGraph(boolean)` 和 `setParallelEventGraph(boolean)` 从下一帧起生效，`setServerPoseEvaluation(ServerPoseEvaluation)` 从下一个 tick 起生效。比如一个刚刚成为玩家对手的 boss，可以把它的 **Update Rate Optimization** 关掉。

### 更新频率优化

开着它时，实体在屏幕上越小，它的姿势算得越少。在中间那些帧，显示的姿势会朝最后算出的那个混合过去，所以动起来还是平滑的。

| 大小档 | 实体站着时在屏幕上的高度 | 算的频率 | 中间的帧 |
| --- | --- | --- | --- |
| 0 | 大约整个屏幕那么高 | 每一帧 | |
| 1 | 大约三分之二屏幕高或更高 | 每 2 帧一次 | 混合 |
| 2 | 更小 | 每 3 帧一次 | 混合 |

<!-- check: at the default field of view a player-sized entity falls into bracket 2 once it is about 2 blocks from the camera (thresholds 0.24 / 0.12 squared screen radius, ESUpdateRate.DEFAULT_THRESHOLDS); confirm in game before adding the number -->

| 规则 | |
| --- | --- |
| 第一帧，以及它进入视野的那一帧 | 总是完整地算 |
| 人群 | 错开：不同的实体在不同的帧跳过，工作不会扎堆 |
| 跳过的帧 | 事件图表和 Java 更新也不运行；蒙太奇不往前走 |
| 跳过的时间 | 交给下一个运行的帧：不会有东西慢动作走路。**Event Update**（事件更新）的 **Delta Time**（增量时间）会把它算进去 |
| 通知 | 一个都不会丢；每个都在下一个运行的帧触发 |
| 骨骼控制 | 它们的 **LOD Threshold** 和大小档比较。这个设置关着时，每个实体都在 0 档 |
| 在编辑器的预览里 | 从不生效 |

::: warning 这些时候别开它
- **动画驱动玩法时。** 根运动走的距离不变，但步子更粗：一次着地、一次迈上台阶可能会不一样。
- **有事必须在某一帧准时发生时。** 通知最多可能晚两帧触发：脚步声没问题，命中窗口不行。
- **实体总是离得很近时**，比如按 **Skin** 穿着的预制体：第三人称下，你自己的角色也会被降频。
- **片段之间对某个关节意见不一时**（比如辅助关节），在混合的那些帧上，每次换片段都会看到它甩出去又甩回来。
:::

### 工作线程

什么在哪里运行、什么会让事件图表留在主线程（比如任何带 **Vanilla Player** 的蓝图）、日志会说什么，以及怎么在工作线程上单步调试 Java：[工作线程](./index.md#工作线程)。

### 每个节点的开销

| 节点 | 开销 | 怎么调低 |
| --- | --- | --- |
| 每个骨骼控制 | 算出整副骨架的骨骼位置，然后求解 | **Alpha** 为 0（输入之后什么都不做）；**LOD Threshold**。见[共用设置](./anim-graph/skeletal-controls.md#共用设置) |
| **FABRIK**、**CCDIK** | 在骨骼链上来回迭代，直到够到目标 | **Max Iterations**（最大迭代次数，10），更大的 **Precision**（精度） |
| **Leg IK**（腿部 IK） | 两节骨骼的腿一步；更长的腿要迭代 | **Max Iterations**（12） |
| **Foot Placement**（脚部放置） | 每帧在每只脚下探测地面，每只脚探五列方块 | 关掉 **Trace Settings**（追踪设置）› **Enabled**（启用）：不探测，地面就是角色站着的那个平面。见 [Foot Placement](./anim-graph/feet-and-warping.md#脚部放置) |
| **Anim Dynamics**（动画动力学） | 一个小模拟，每秒步进 **Substep Rate**（子步频率）次 | **Num Solver Iterations Pre Update**（更新前求解器迭代次数）；关掉 **Do Update**（执行更新）；和每个骨骼控制节点一样，**Alpha** 为 0 和 **LOD Threshold** 都能让它停下。见[高级](./anim-graph/physics-nodes.md#高级) |
| **Rigid Body** | 每个节点、每个实体一个模拟：它的刚体，以及收集在它们周围的世界 | **Simulation Timing** 设成 **Deferred**（慢一帧）；关掉 **Enable World Geometry**（启用世界几何）；关掉 **Allow CCD**（允许 CCD）。见 [Rigid Body](./anim-graph/physics-nodes.md#刚体) |
| **Control Rig** | 每帧运行绑定的图表 | **Alpha** 为 0 和 **LOD Threshold** 能让它完全停下；别把 **Construction**（构造）放进它的 **Event Queue**（事件队列），放在那里它每帧都会重建绑定。见[事件队列](./anim-graph/control-rig-node.md#事件队列) |

::: tip 慢机器上的 Rigid Body 节点
每个玩家都可以在自己的游戏里关掉所有 **Rigid Body** 节点：在客户端配置 `config/es-client.toml` 的 `[physics]` 下设 `rigidBodyNodes = false`。立刻生效；头发和布料就按动画的样子垂着。
:::

### 人群：共用什么

一百个播放 `my_anim` 的实体，花的不是一百个蓝图的开销。

| 在同一副骨架上播放同一个蓝图的所有实体共用 | 每个实体自己的 |
| --- | --- |
| 编译后的图表，连同它的片段、混合空间和骨骼映射 | 播放头、状态机的位置、变量 |
| 事件图表的结构 | 它自己那次事件图表和每个 Java 更新的运行 |
| 覆盖层编译后的图表，所有穿着它的实体共用 | 覆盖层的实例：它自己的变量和它自己那次事件图表的运行 |
| | 姿势，以及只在 **Update Rate Optimization** 下混合期间才有的第二个姿势 |

| 什么时候 | 开销 |
| --- | --- |
| 第一个实体播放某个蓝图 | 编译它。预制体很大时那一帧可能会卡一下：[预加载](../../assets-and-import/loading.md)能把这件事提前 |
| 有实体在播放时再次保存蓝图 | 整个人群编译一次，不是每个实体一次 |
| 第一个实体穿上某个覆盖层 | 在游戏自己的线程上编译这个覆盖层 |

### 不看就不花调试开销

点亮图表需要每帧记下每个节点的权重。只有编辑器的预览，以及在调试器里 **Animation Blueprint** 标签在最前面的那个实体，才会记录；标签被挡到后面时就关掉。**F3 + E** 读的时候不需要它。调试器里显示的控制绑定，只在它在视野里的时候逐节点计时。

### 测量

| 工具 | 告诉你 |
| --- | --- |
| 蓝图编辑器里的 **View** → **Display Info** | `anim … ms`：预览自己的姿势耗时。旁边的帧率是整个游戏的 |
| 调试器的 **Rigid bodies** 那几行 | 这一帧每个 **Rigid Body** 节点的步数和毫秒数 |
| 调试器的 **Control Rig** 部分 | 每个绑定一帧花多少微秒，以及它最慢的三个节点 |
| `/es spikes <ms>` | 记下每个比这个慢的帧，以及其中多少是 ES 花的；`/es spikes` 把它们读出来，`/es spikes off` 停止。60 fps 下先用 50 作阈值比较合适 |

<!-- check: link the Performance page once the wiki has one (dev-assets wiki plan, sections/02-editor.md) -->

### 人群检查清单

1. 人群的预制体打开 **Update Rate Optimization**；玩家和 boss 关掉。
2. 远处没人注意的骨骼控制（脚部放置、注视、小的 IK）设一个 **LOD Threshold**：设为 1 时，它们只在大约占屏幕三分之二高度或更高的实体上运行。
3. **Rigid Body** 节点的 **Simulation Timing** 设成 **Deferred**，**Enable World Geometry** 只在必须碰到方块的地方开。
4. 让混合停在 0 或 1，这样闲着的分支会被跳过。
5. 保持 **Event Graph on Worker** 开着；检查日志里有没有 `stays on the render thread`。选了 **Vanilla Player** 的蓝图无论如何都会留在主线程上，日志里也没有说明。
6. 在人群出现之前预加载预制体。

## 下一步

- [动画蓝图组件](./component.md)：组件的每一行。
- [调试器](../../editor/debugger.md)：窗口、它的层级、其他组件的调试器。
