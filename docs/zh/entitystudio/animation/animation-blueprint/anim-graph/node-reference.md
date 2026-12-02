# 动画图表节点参考

动画图表的所有节点，按 **Add Node**（添加节点）的分组排列，列出每个引脚和设置：包括 **Add Node** 里有的节点，加上随图表一起出现的 **Output Pose**（输出姿势）、**Result**（结果）和 **Entry**（入口），以及从右键菜单添加的 **State Machine**（状态机）。图表怎么运行、引脚、同步组和共用的 **Alpha** 设置，请先读[动画图表](./index.md)。

| 分组 | 节点 |
| --- | --- |
| [姿势](#姿势) | [Output Pose](#output-pose) · [Sequence Player](#sequence-player) · [Blend Space](#blend-space) · [Blend](#blend) · [Blend Poses by Bool](#blend-poses-by-bool) · [Blend Poses by Int](#blend-poses-by-int) · [Layered Blend Per Bone](#layered-blend-per-bone) · [Save Cached Pose](#save-cached-pose) · [Use Cached Pose](#use-cached-pose) · [Slot](#slot) · [Apply Additive](#apply-additive) · [Apply Mesh Space Additive](#apply-mesh-space-additive) · [Make Dynamic Additive](#make-dynamic-additive) · [Aim Offset](#aim-offset) · [Pose Snapshot](#pose-snapshot) · [Linked Anim Layer](#linked-anim-layer) · [Input Pose](#input-pose) · [State Machine](#state-machine) |
| [姿势 › 骨骼控制](#pose-skeletal-controls) | [Modify Bone](#modify-bone) · [Two Bone IK](#two-bone-ik) · [Leg IK](#leg-ik) · [Foot Placement](#foot-placement) · [FABRIK](#fabrik) · [CCDIK](#ccdik) · [Spline IK](#spline-ik) · [Look At](#look-at) · [Apply Limits](#apply-limits) · [Observe Bone](#observe-bone) · [Orientation Warping](#orientation-warping) · [Stride Warping](#stride-warping) · [Anim Dynamics](#anim-dynamics) · [Rigid Body](#rigid-body) |
| [姿势 › 控制绑定](#pose-control-rig) | [Control Rig](#control-rig) |
| [变量](#变量) | [Get Float Variable](#get-float-variable) · [Get Vector Variable](#get-vector-variable) · [Get Bool Variable](#get-bool-variable) · [Get Reference Variable](#get-reference-variable) |
| [数学](#数学) | [Add](#add) · [Subtract](#subtract) · [Multiply](#multiply) · [Divide](#divide) · [Clamp](#clamp) · [Absolute](#absolute) · [Square Root](#square-root) · [Sin (deg)](#sin) · [Cos (deg)](#cos) · [Atan2 (deg)](#atan2) · [Wrap Degrees](#wrap-degrees) |
| [向量](#向量) | [Make Vector](#make-vector) · [Break Vector](#break-vector) · [Vector +](#vector-add) · [Vector -](#vector-subtract) · [Vector × Scale](#vector-scale) · [Dot Product](#dot-product) · [Vector Length](#vector-length) · [Normalize](#normalize) |
| [比较](#比较) | [Greater](#greater) · [Less](#less) · [Greater Equal](#greater-equal) · [Less Equal](#less-equal) · [Equal](#equal) · [Not Equal](#not-equal) |
| [逻辑](#逻辑) | [AND](#and) · [OR](#or) · [NOT](#not) · [Select](#select) |
| [函数](#函数) | [Call Function](#call-function) |
| [规则](#规则) | [Result](#result) · [State Time](#state-time) · [Playback Ratio](#playback-ratio) |
| [状态](#状态) | [Entry](#entry) |

| 在哪 | **Add Node** 提供哪些分组 |
| --- | --- |
| 主动画图表、状态的图表 | Pose（含子组 Skeletal Controls 和 Control Rig）、Variables、Math、Vector、Compare、Logic、Functions |
| 动画层的图表 | 同上，再加 **Input Pose**（输入姿势） |
| 过渡规则 | Variables、Math、Vector、Compare、Logic、Functions、Rule |
| 状态机 | 没有：状态从右键菜单添加，**Entry** 从一开始就在 |

选中节点后，设置在图表的 **Inspector**（检视面板）里。「可做成引脚」表示这个设置能变成引脚，见[设置做成引脚](./index.md#把设置做成引脚)。

<figure>
<img src="/assets/entitystudio/animation/add-node-library.webp" alt="什么都没输入的 Add Node：Constants、Contexts 和 Nodes">
<figcaption>什么都没输入的 <b>Add Node</b>：打开 <b>Nodes</b> 看各个分组，或者输入文字搜索。</figcaption>
</figure>


## 姿势

### Output Pose

这个图表给出的姿势。

每个动画图表正好有一个，随图表一起创建；不能从 **Add Node** 添加，也不能删除。图表从这里开始拉取：这个节点向连进来的东西要姿势，那个节点再向自己的输入要，只有真正被拉到的分支才会做事。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Result**（输入） | 姿势 | 这一帧完成的姿势 |

没有设置。

### Sequence Player

播放一个片段：几乎每个图表的末梢。把片段拖到图表上就会生成一个。

它有自己的播放头：在帧与帧之间记住自己的位置，每帧前进「帧时间 × **Play Rate**（播放速率）」，经过片段的通知时触发它们。同一个片段上的两个 Sequence Player 是两个独立的播放头。标题是 `Play <clip>`。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Clip**（输入，做成引脚时） | 片段 | 该行的片段 | 哪个片段，来自一个片段变量 |
| **Loop**（输入，做成引脚时） | 布尔 | 该行原来的设置：**Loop** 为开，**Once** 为关，**Use Clip's Setting** 时取片段自己的 **Loop** | 开就循环，关就播一次 |
| **Start Position**（输入，做成引脚时） | 浮点 | 该行的值 | 从片段的第几秒开始 |
| **Play Rate**（输入） | 浮点 | 1 | 时间的倍数。1 是片段本来的速度，0.5 是一半，负数是倒着播 |
| **Pose**（输出） | 姿势 | | 片段在播放头处的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Clip**（片段） | 无 | 哪个片段。可做成引脚 |
| **Loop**（循环） | **Use Clip's Setting**（使用片段设置） | **Use Clip's Setting**、**Loop**（播到结尾从头再来）或 **Once**（单次：停在最后一帧，靠 Exit Time 离开的状态要的就是这个）。可做成引脚 |
| **Start Position**（起始位置） | 0 | 每次开始时从片段的第几秒开始。用来错开同一个待机动画的两份拷贝，免得一群角色同时呼吸。可做成引脚 |
| **Sync Group**（同步组） | 空 | 它在哪个同步组里播放，见[同步组](./playing-clips-and-blend-spaces.md#同步组与标记) |
| **Sync Role**（同步角色） | **Can Be Leader**（可作为主导者） | **Can Be Leader** 或 **Always Follower**（始终为跟随者） |

::: warning
没有片段是错误：`Sequence Player has no clip assigned`。
:::

### Blend Space

对混合空间采样：由一个或两个数字定位，从几个姿势里混出一个。把混合空间拖到图表上就会生成一个。

运动动画就是这样搭起来的。资产把片段排在一张网格上（比如速度对方向）；这个节点读取你给的点，混合相邻的片段，同时让它们的播放头保持同步，这是手动连线的 Blend 做不到的。标题是 `Blend Space: <asset>`。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Blend Space**（输入，做成引脚时） | 混合空间 | 该行的资产 | 哪个混合空间，来自一个变量 |
| **X**（输入） | 浮点 | 0 | 资产网格的水平轴 |
| **Y**（输入） | 浮点 | 0 | 竖直轴，用于双轴混合空间。单轴混合空间忽略它 |
| **Play Rate**（输入） | 浮点 | 1 | 混合后循环速度的倍数 |
| **Pose**（输出） | 姿势 | | 混合后的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Blend Space**（混合空间） | 无 | 哪个混合空间。可做成引脚 |
| **Sync Group**、**Sync Role** | 空、**Can Be Leader** | 和 Sequence Player 一样 |

更多见[播放片段和混合空间](./playing-clips-and-blend-spaces.md#混合空间)和[混合空间](../../blend-spaces/index.md)。

### Blend

混合两个姿势。**Alpha** 为 0 时全是 **A**，为 1 时全是 **B**；alpha 也可以是一个按时间淡入淡出的开关，或者一条具名曲线。

它是混合器，不是开关：alpha 可以一直停在 0.3。没有权重的一边不会更新，所以它的时间会冻住，直到它重新有权重。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **A**（输入） | 姿势 | | alpha 为 0 时的姿势 |
| **B**（输入） | 姿势 | | alpha 为 1 时的姿势 |
| **Alpha**（输入，**Float Value**） | 浮点 | 0 | 在两者之间走多远，0 到 1 |
| **Enabled**（输入，**Bool Value**） | 布尔 | 开 | 开就淡入到 **B**，关就淡回 **A**，用 **Blend Settings**（混合设置）里的时间 |
| **Always Update Children**（输入，做成引脚时） | 布尔 | | 见下 |
| **Pose**（输出） | 姿势 | | 混合结果 |

选 **Anim Curve Value**（动画曲线值）时没有 alpha 引脚。

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Settings**（设置）› **Alpha Input Type**（Alpha 输入类型）及其各行 | **Float Value**（浮点值） | 由什么驱动 alpha，见 [Alpha](./index.md#alpha) |
| **Option**（选项）› **Reset Child On Activation**（激活时重置子节点） | 关 | 从无权重回来的姿势从头开始，而不是从停下的地方接着来 |
| **Option** › **Always Update Children**（总是更新子节点） | 关 | 没有权重的姿势在看不见时继续播放，这样它回来时就在本来该在的位置。可做成引脚 |

::: warning
两个步调不一致的片段混在一起，看起来像瘸了腿。[Blend Space](#blend-space) 或[同步组](./playing-clips-and-blend-spaces.md#同步组与标记)能让两个行走循环踩在同一只脚上。
:::

### Blend Poses by Bool

按真或假在两个姿势之间选，并用自己的混合时间淡入到选中的那个。

和普通的 Blend 的区别在于记忆：它为每个姿势保存一个权重，并把权重往选中的那个移动，所以切换是淡入淡出而不是硬切；淡到一半又选回来时，从当前位置接着淡。权重已经归零的姿势不会被计算。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **True Blend Time**（输入） | 浮点 | 0.1 | 淡入到 **True**（真）用几秒。一开始就是引脚 |
| **False Blend Time**（输入） | 浮点 | 0.1 | 淡入到 **False**（假）用几秒 |
| **True**（输入） | 姿势 | | **Active**（激活）开着时显示 |
| **False**（输入） | 姿势 | | **Active** 关着时显示 |
| **Active**（输入） | 布尔 | 关 | 显示哪一个 |
| **Pose**（输出） | 姿势 | | 淡入淡出的结果 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **True Blend Time**（真时混合时间）、**False Blend Time**（假时混合时间） | 0.1 | 没做成引脚时，同引脚 |
| **Blend Type**（混合类型）› **Blend Type** | **Hermite Cubic**（埃尔米特三次） | 淡入淡出的形状，列表见[混合模式](./state-machines.md#混合模式) |
| **Blend Type** › **Custom Blend Curve**（自定义混合曲线） | 直线 | **Custom**（自定义）淡入淡出所走的形状 |
| **Blend Type** › **Blend Profile**（混合配置） | （无） | 骨架上的一个混合配置，让一些骨骼比别的淡得快 |
| **Blend Type** › **Separate Profile For False**（false 用单独的混合配置） | 关 | 淡入到 **False** 时用它自己的配置 |
| **Blend Type** › **Blend Profile For False**（false 混合配置） | （无） | 那个配置，只在上一行开着时读取 |
| **Option** › **Child Update Mode**（子节点更新模式） | **Default**（默认） | 没显示的姿势做什么，见[子节点更新模式](./blending.md#子节点更新模式) |

### Blend Poses by Int

同样的东西，用一个数字在几个姿势之间选。

**Blend Time N** 是淡入到第 N 个姿势要多久。一次淡入淡出还没结束时又选了别的，就会有三个或更多姿势同时在淡入淡出。超出范围的 **Index**（索引）取最近的那个姿势。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Blend Time 0** … **N**（输入） | 浮点 | 各 0.1 | 淡入到每个姿势用几秒。一开始就是引脚 |
| **Pose 0** … **N**（输入） | 姿势 | | 各个姿势 |
| **Index**（输入） | 整数 | 0 | 显示哪个姿势 |
| **Pose**（输出） | 姿势 | | 淡入淡出的结果 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Pose Count**（姿势数量） | 2 | 显示多少个姿势引脚，1 到 32 |
| **Blend Time 0** … **N** | 0.1 | 没做成引脚时，同引脚 |
| **Blend Type**、**Custom Blend Curve**、**Blend Profile** | **Hermite Cubic**、直线、（无） | 和 Blend Poses by Bool 一样 |
| **Option** › **Child Update Mode** | **Default** | 没显示的姿势做什么 |

### Layered Blend Per Bone

按骨骼用不同的权重混合姿势：脊柱和手臂用一个姿势，腿保持基础姿势。

上半身动画就是这样叠在走路上播放的。每根骨骼的权重来自一个骨骼列表（分支过滤器），或骨架上的一个混合遮罩。每加一层就多一对 **Blend N** 和 **Weight N**。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Base**（输入） | 姿势 | | 一切都退回到的那个姿势 |
| **Blend N**（输入） | 姿势 | | 第 N 层的骨骼所取的姿势 |
| **Weight N**（输入） | 浮点 | 1 | 第 N 层每根骨骼权重的总倍数，0 到 1 |
| **Pose**（输出） | 姿势 | | 分层后的结果 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Blend Mode**（混合模式） | **Branch Filter**（分支过滤器） | **Branch Filter**：每层列出骨骼。**Blend Mask**（混合遮罩）：每层指定骨架上的一个混合遮罩 |
| **Layers**（层） | 一个 | 各层，1 到 8：**+** 添加，**−** 删除，拖动调整顺序。每层是 **Layer N Bones**，每行一个 **Bone**（骨骼）和一个 **Depth**（深度）；或者是 **Layer N Mask** |
| **Curve Blend Option**（曲线混合方式） | **Override**（覆盖） | 基础和各层的曲线怎么合在一起：默认层的值取代基础的。见[按骨骼分层混合](./blending.md#按骨骼分层混合) |

完整说明见 [Layered Blend Per Bone](./blending.md#按骨骼分层混合)。

### Save Cached Pose

把一个分支算一次，存到一个名字下。

用于多处都要用的姿势。一个姿势输出只能连一个输入（连第二根线是错误），所以没有它的话，每个地方都得把分支重新搭一遍，而每份拷贝里的 Sequence Player 都是各自的播放头，会彼此走散。标题是 `Save Cached Pose: <name>`。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Pose**（输入） | 姿势 | 要保存的分支 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Cache Name**（缓存名称） | `Cache` | **Use Cached Pose** 要找的名字 |

::: warning
它没有输出，独立放着。名字在图表里必须唯一，而且只在保存它的那个图表里看得到。见[缓存姿势](./blending.md#缓存姿势)。
:::

### Use Cached Pose

读回一个 **Save Cached Pose** 在这一帧存下的姿势。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Pose**（输出） | 姿势 | 缓存的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Cache Name** | `Cache` | 读哪个缓存 |

::: warning
这个图表里没有任何 **Save Cached Pose** 保存的名字是编译错误，而不会给出一个姿势：`unknown cached pose: '…'`。见[缓存姿势](./blending.md#缓存姿势)。
:::

### Slot

蒙太奇接管的地方。在这个槽位里有东西播放之前，姿势直接穿过。

攻击、受击反应和表情动作都是蒙太奇，而蒙太奇是播放到槽位里的。分支上没有 Slot 节点，蒙太奇就无处显示。标题是 `Slot: <name>`。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Source**（输入） | 姿势 | 这里没有东西播放时显示的姿势 |
| **Pose**（输出） | 姿势 | Source，或盖在它上面的蒙太奇 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Slot Name**（槽位名称） | `DefaultSlot` | 哪个槽位。蒙太奇写的是同一个名字 |

见[槽位和组](../../montages/slots-and-groups.md)。

### Apply Additive

在局部空间里把一个差值姿势加到另一个姿势上。

叠加姿势不是姿势，而是一个**差值**：一层呼吸、一次倾身、一下后坐。它的「什么都没有」是零旋转和零移动，所以未连线的 **Additive**（叠加）引脚什么都不改变。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Base**（输入） | 姿势 | | 被加上去的那个姿势 |
| **Additive**（输入） | 姿势 | | 要加的差值：一个叠加片段，或一个 Make Dynamic Additive |
| **Alpha**（输入） | 浮点 | 1 | 加多少，0 到 1 |
| **Pose**（输出） | 姿势 | | 结果 |

没有设置。alpha 极小时叠加分支不会更新，所以它的时间会冻住。见[叠加动画](./blending.md#叠加动画)。

### Apply Mesh Space Additive

同样的东西，但在网格体空间里：差值按角色的坐标系应用，而不是按每根骨骼的父骨骼。

当叠加必须一直指向某处、不管下面的身体怎么动时用它：瞄准保持在目标上，而局部空间的版本会被脊柱带着转开。引脚同 [Apply Additive](#apply-additive)。它的叠加片段必须是 **Mesh space rotation**（网格体空间旋转）类型的。

### Make Dynamic Additive

把两个姿势变成它们之间的差值。

用于制作片段时还不知道基础姿势的叠加：用你想要的姿势减去角色现在的姿势，把结果交给一个 Apply Additive。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Base**（输入） | 姿势 | 用来比较的姿势 |
| **Source**（输入） | 姿势 | 你想要的姿势 |
| **Additive**（输出） | 姿势 | Source 减 Base |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Mesh Space**（网格体空间） | 关 | 做出网格体空间的旋转差值，给 **Apply Mesh Space Additive** 用 |

### Aim Offset

让上半身朝角色看的方向倾。

它是一个用两个数字采样、再作为网格体空间叠加应用的混合空间，所以能叠在走路上而不动腿。资产就是一个普通的混合空间；用在这里才让它成为瞄准偏移。标题是 `Aim Offset: <asset>`。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Blend Space**（输入，做成引脚时） | 混合空间 | 该行的资产 | 哪个混合空间，来自一个变量 |
| **Base**（输入） | 姿势 | | 要倾的姿势 |
| **X**（输入） | 浮点 | 0 | 混合空间的水平轴，用它自己的单位：在 `bow_aim` 这种单轴混合空间上是俯仰，在双轴的上是偏航（视线偏离身体朝向多远） |
| **Y**（输入） | 浮点 | 0 | 它的竖直轴：双轴混合空间上是俯仰。单轴混合空间忽略它 |
| **Alpha**（输入） | 浮点 | 1 | 倾多少，0 到 1 |
| **Pose**（输出） | 姿势 | | 倾过的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Blend Space** | 无 | 一个由 **Mesh space rotation** 叠加片段组成的混合空间。可做成引脚。为空是编译错误 |
| **Sync Group**、**Sync Role** | 空、**Can Be Leader** | 和 Sequence Player 一样 |

它没有 **Play Rate**：它的样本是各个角度上的姿势，不是循环。这里放一个由普通片段组成的混合空间，会在蓝图加载时报告到游戏日志里。怎么做一个：[瞄准偏移](../../blend-spaces/aim-offsets.md)。

### Pose Snapshot

脚本用 **Save Pose Snapshot**（保存姿势快照）按名字存下的姿势。

一个作为布娃娃躺下后爬起来的身体，就是从这里混出去的：在物理松手时保存姿势，再从这个节点混合到起身片段。没有保存过的名字给出绑定姿势。标题是 `Pose Snapshot: <name>`。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Pose**（输出） | 姿势 | 保存的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Snapshot Name**（快照名称） | 空 | 姿势保存时用的名字 |

### Linked Anim Layer

调用一个动画层：武器或坐骑就是这样替换角色图表的一部分，而不用去改它。标题是 `Linked Anim Layer: <layer>`。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| 层的每个 **Input Pose** 一个（输入） | 姿势 | 交给层的姿势，名字按层的声明。选好层之前是 `In Pose` |
| **Pose**（输出） | 姿势 | 层做出的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Layer**（层） | 空 | 运行蓝图的哪个动画层 |

见[动画层](../layers.md)。

### Input Pose

在层里面，调用方交进来的姿势。只在动画层的图表里提供。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| 以输入命名（输出） | 姿势 | Linked Anim Layer 传给这个输入的姿势 |

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Input Pose** | 层的第一个输入 | 读层的 **Input Poses**（输入姿势）里的哪一个 |

### State Machine

不在 **Add Node** 里：在图表上右键 → **Add State Machine**（添加状态机）。一个装着状态和状态间过渡的节点；双击进入。改名之前叫 `State Machine`。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Pose**（输出） | 姿势 | 当前状态的姿势，或状态间的交叉淡化 |

见[状态机](./state-machines.md)。

## 姿势 › 骨骼控制 {#pose-skeletal-controls}

在片段混合之后直接移动骨骼的节点。所有节点都有下面这些引脚和设置，只有 **Observe Bone** 没有 alpha（它什么都不写）。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Source**（输入） | 姿势 | 要调整的姿势 |
| **Alpha** 或 **Enabled**（输入） | 浮点或布尔 | 强度，按 **Alpha Input Type**；选 **Anim Curve Value** 时没有引脚 |
| **Pose**（输出） | 姿势 | 调整后的姿势 |

| 设置分组 | 说明 |
| --- | --- |
| **Alpha** | **Alpha Input Type** 及其各行，见 [Alpha](./index.md#alpha) |
| **Performance**（性能）› **LOD Threshold**（LOD 阈值） | 这个控制节点还会运行的最后一个屏幕尺寸档位；-1（默认）表示所有档位 |

每个节点自己的设置在[骨骼控制](./skeletal-controls.md)（Modify Bone、Look At、Apply Limits、Observe Bone）、[IK](./ik.md)、[脚部与扭曲](./feet-and-warping.md)（Foot Placement、Stride Warping 和 Orientation Warping）和[物理节点](./physics-nodes.md)（Anim Dynamics、Rigid Body）里。下面是它们的用途和它们自己的引脚。

### Modify Bone

设置一根骨骼的平移、旋转和缩放，或在原值上叠加。三个通道各有自己的模式和空间；每个模式一开始都是 **Ignore**（忽略），所以新节点在打开某个通道之前什么都不动。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Translation**（平移） | 向量 | 平移，按它的模式使用 |
| **Rotation**（旋转） | 向量 | 用角度表示的旋转，单位是度，按它的模式使用 |
| **Scale**（缩放） | 向量 | 缩放，按它的模式使用 |

### Two Bone IK

弯曲一条由两根骨骼组成的肢体，让它的末端够到一个点。**IK Bone**（IK 骨骼）是肢体的末端（手或脚）；它上面两级父骨骼就是这条肢体。关节目标决定肘部或膝盖朝哪边弯。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Effector Location**（执行器位置） | 向量 | 肢体末端要够到的位置 |
| **Joint Target Location**（关节目标位置） | 向量 | 肘部或膝盖弯向的一个点 |

### Leg IK

弯曲每条腿，让脚够到它的 IK 脚部骨骼。每条腿的目标都是姿势里已有的一根骨骼（通常是前面的 **Foot Placement** 移动过的那根），所以它没有自己的引脚。腿在检视面板里是一个列表，每条腿一行。

### Foot Placement

把脚踩在脚下的地面上，并相应降低骨盆。它读取姿势、地面和角色，写入 IK 脚部骨骼和骨盆；它后面的 **Leg IK** 把腿弯过去接上。没有自己的引脚；脚是一个列表，每只脚一行。

### FABRIK

把任意长度的骨骼链拉到一个点上。骨骼链在检视面板里指定的两根骨骼之间，不管中间有多少根，每根骨骼都保持自己的长度。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Effector Location** | 向量 | 骨骼链末端要够到的位置 |

### CCDIK

逐个关节地把骨骼链转向一个点：每个关节依次旋转，让链的末端指向目标，如此反复，直到足够接近或迭代次数用完。每个关节的角度限制能防止尾巴或触手折回到自己身上。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Effector Location** | 向量 | 骨骼链末端要够到的位置 |

### Spline IK

让骨骼链沿着一条由控制点塑形的曲线弯曲，每个控制点都是相对绑定姿势的偏移。没有自己的引脚：形状是设定出来的，而不是瞄准出来的。

### Look At

转动一根骨骼去面对一个点：头跟着目标，炮塔追踪目标。哪根轴指过去、能转多远、怎么缓动过去，都在检视面板里。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Look At Location**（注视位置） | 向量 | 要看的点 |

### Apply Limits

把每根骨骼限制在各自的角度范围内。放在别的控制节点之后，它让那些节点做的事不超出关节能做的范围。没有自己的引脚。

### Observe Bone

显示一根骨骼在图表这个位置的变换，什么都不改。读数在检视面板里，从实时预览读取，视口里会标出这根骨骼。它没有 alpha：它什么都不写。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Source**（输入） | 姿势 | 要查看的姿势 |
| **Pose**（输出） | 姿势 | 同一个姿势，没有改动 |

### Orientation Warping

把下半身转到移动方向上，再把脊柱转回来，这样一个向前跑的片段就能往各个方向横移，胸口仍朝着角色看的方向。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Orientation Angle**（朝向角度） | 浮点 | 0 | 扭曲的角度，Manual 模式下读取 |
| **Locomotion Angle**（运动角度） | 浮点 | 0 | 用角度表示的移动方向 |
| **Locomotion Direction**（运动方向） | 向量 | 0, 0, 0 | 用向量表示的移动方向 |
| **Manual Root Motion Velocity**（手动根运动速度） | 向量 | 0, 0, 0 | 那个选项开着时，用来代替图表的根运动速度 |
| **Current Clip**（当前片段） | 片段 | | 在播放头之前提前读取根运动的那个片段，给 **Target Time**（目标时间）用。可选。一开始就是引脚 |
| **Clip Time**（片段时间） | 浮点 | 0 | 播放头在那个片段里的位置 |
| **Target Time** | 浮点 | 0.8 | 提前多少秒读取片段的根运动。一开始就是引脚 |

它读哪些引脚取决于它的模式：见 [Orientation Warping](./feet-and-warping.md#朝向扭曲)。

### Stride Warping

让脚走过身体走过的地面，节奏还是片段制作时的节奏：走路放快时步子变长，而不是脚打滑。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Stride Direction**（步幅方向） | 向量 | 0, 0, -1 | 步子朝哪边：骨架的前方 |
| **Stride Scale**（步幅缩放） | 浮点 | 1 | 每一步长多少或短多少，Manual 模式下 |
| **Locomotion Speed**（运动速度） | 浮点 | 0 | 身体移动多快，Graph 模式下：除以片段自己的速度 |

### Anim Dynamics

在一条骨骼链上跑物理模拟：头发、裙子、刀鞘、丝带。骨骼链跟着身体走，在身体后面摆动。它的刚体、限制和力都在节点自己身上设置。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Source**（输入） | 姿势 | | 骨骼链挂在上面的那个姿势 |
| **Alpha**（输入） | 浮点 | 1 | 模拟结果用多少，0 到 1。按 **Alpha Input Type**，也可以是 **Enabled**（布尔），或者没有引脚 |
| **Pose**（输出） | 姿势 | | 骨骼链经过模拟的姿势 |

它有上面那些共用的 **Alpha** 和 **Performance** 设置。

::: tip
骨骼链炸开时，通常要的是更小的步长，而不是更软的弹簧：同一个角弹簧放在短骨骼上，比放在长骨骼上硬得多。
:::

### Rigid Body

在姿势上模拟一个物理资产的刚体：头发、衣服和挂饰。设为 Simulated 的刚体会摆动，其余的跟着动画，只有被模拟的骨骼会写回去。节点自己没有指定资产时，模拟 Animation Blueprint 组件上的那个。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **External Force**（外力） | 向量 | 作用在每个被模拟刚体上的力，世界空间。一开始就是引脚 |
| **Override Physics Asset**（覆盖物理资产，做成引脚时） | 物理资产 | 节点自己的物理资产 |

## 姿势 › 控制绑定 {#pose-control-rig}

### Control Rig

在姿势上运行一个控制绑定：姿势写进绑定的骨骼，绑定按自己的规则移动它们，再把结果输出。把控制绑定资产拖到图表上就会生成一个。

骨骼按名字和骨架对应；骨架里没有的骨骼不参与。alpha 为 0 时，以及超过 LOD 阈值时，绑定完全不运行，所以它模拟的东西在这期间静止不动。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Source**（输入） | 姿势 | 进入绑定的姿势 |
| **Control Rig**（输入，做成引脚时） | 控制绑定 | 哪个绑定，来自一个变量 |
| 每个勾上的变量或控制器一个（输入） | 浮点、布尔或向量 | 以它命名；每个都从它本来的值开始 |
| **Alpha** 或 **Enabled**（输入） | | 和骨骼控制节点一样 |
| **Pose**（输出） | 姿势 | 绑定的结果 |

| 设置分组 | 说明 |
| --- | --- |
| **Control Rig**（控制绑定） | 哪个绑定。可做成引脚 |
| **Settings**、**Pins**（引脚）、**Curves**（曲线）、**Event Queue**（事件队列）、alpha 和性能 | 见[控制绑定节点](./control-rig-node.md) |

## 变量

四个节点都读取蓝图的一个变量，变量名写在 **Variable**（变量）一行里。节点标题是 `Get <name>`，它唯一的输出 **Value**（值）取变量自己的类型。从 Blueprint 标签拖一个变量过来，就会生成对应的那个。在动画图表和过渡规则里提供。

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Variable** | 空 | 哪个变量。蓝图里没有的名字是错误，而不会悄悄变成 0 |

### Get Float Variable

读取一个数值变量：浮点或整数。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Value**（输出） | 浮点；`int` 变量则是整数 | 变量现在的值 |

### Get Vector Variable

读取一个由三个数字组成的变量。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Value**（输出） | 向量 | 变量现在的值 |

### Get Bool Variable

读取一个真或假的变量。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Value**（输出） | 布尔 | 变量现在的值 |

### Get Reference Variable

读取一个装着资产或对象、而不是数字的变量：比如一个片段、一个混合空间。

它的引脚就是变量自己的类型，所以正好能插进接收这种类型的引脚：**Clip** 做成引脚的 Sequence Player 接收一个片段变量，图表运行时改这个变量，就改了它播放的内容。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Value**（输出） | 变量的类型 | 变量现在装着的资产 |

## 数学

值节点，在动画图表和过渡规则里提供。未连线的输入保存填在里面的值。角度单位是度。

### Add

**A** + **B**。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **A**、**B**（输入） | 浮点 | 0 |
| **Out**（输出） | 浮点 | |

### Subtract

**A** − **B**。引脚同 [Add](#add)。

### Multiply

**A** × **B**。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **A**、**B**（输入） | 浮点 | 1 |
| **Out**（输出） | 浮点 | |

### Divide

**A** / **B**。除以 0 得到 0，而不是报错。引脚同 [Multiply](#multiply)。

### Clamp

**Value**，限制在 **Min**（最小值）和 **Max**（最大值）之间。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Value**（输入） | 浮点 | 0 | 被限制的数 |
| **Min**（输入） | 浮点 | 0 | 下限 |
| **Max**（输入） | 浮点 | 1 | 上限 |
| **Out**（输出） | 浮点 | | 限制后的数 |

::: tip
它常常是伪装起来的条件：`x − Clamp(x, −k, k)` 在 `x` 位于区间内时为 0，在区间外时是超出的部分。
:::

### Absolute

一个数的大小，丢掉正负号。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **In**（输入） | 浮点 | 0 |
| **Out**（输出） | 浮点 | |

### Square Root {#square-root}

平方根。负的 **In** 得到 0。引脚同 [Absolute](#absolute)。

### Sin (deg) {#sin}

以度为单位的角的正弦。引脚同 [Absolute](#absolute)。

### Cos (deg) {#cos}

以度为单位的角的余弦。引脚同 [Absolute](#absolute)。

### Atan2 (deg) {#atan2}

正弦边为 **A**、余弦边为 **B** 的那个角，单位是度：`atan2(A, B)`，也就是 Sin 和 Cos 合起来的反函数。对一个从 +Z 量起的方向 (x, z)，把 x 连进 **A**，z 连进 **B**。

用两个输入而不是一个，是为了知道方向在哪个象限：单个比值分不清东北和西南，身体转反了 180° 就是常见的症状。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **A**、**B**（输入） | 浮点 | 0 |
| **Out**（输出） | 浮点 | |

### Wrap Degrees

把角度折进 −180 到 180：走最短的那一圈。

每个转向规则都需要这个节点。`350 − 10` 作为数字是 340，但作为朝向是「向左转 20°」；没有它，往短的方向转一小下，会变成往长的方向转大半圈。引脚同 [Absolute](#absolute)。

## 向量

三个数字上的值节点：一个位置、一个方向、一组角度。向量引脚从不接收数字：用 **Make Vector**（构建向量）造一个。

### Make Vector

三个数字变成一个向量。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **X**、**Y**、**Z**（输入） | 浮点 | 0 |
| **Value**（输出） | 向量 | |

### Break Vector

一个向量拆成三个数字。

| 引脚 | 类型 |
| --- | --- |
| **Value**（输入） | 向量 |
| **X**、**Y**、**Z**（输出） | 浮点 |

### Vector + {#vector-add}

**A** + **B**，逐个分量相加。

| 引脚 | 类型 |
| --- | --- |
| **A**、**B**（输入） | 向量 |
| **Value**（输出） | 向量 |

### Vector - {#vector-subtract}

**A** − **B**，逐个分量相减。引脚同 [Vector +](#vector-add)。

### Vector × Scale {#vector-scale}

向量乘以一个数：方向不变，长度改变。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Value**（输入） | 向量 | | 方向 |
| **Scale**（输入） | 浮点 | 1 | 要变成多长 |
| **Value**（输出） | 向量 | | 缩放后的向量 |

### Dot Product

**A** 有多少指向 **B** 的方向。两个长度都是 1 的向量，结果就是它们夹角的余弦：同向为 1，垂直为 0，反向为 −1。「身体是不是朝着面向的方向移动」就是这个节点加一个比较。

| 引脚 | 类型 |
| --- | --- |
| **A**、**B**（输入） | 向量 |
| **Value**（输出） | 浮点 |

### Vector Length

向量有多长。

| 引脚 | 类型 |
| --- | --- |
| **Value**（输入） | 向量 |
| **Value**（输出） | 浮点 |

### Normalize

方向不变，长度正好是 1。零向量保持为零。

| 引脚 | 类型 |
| --- | --- |
| **Value**（输入） | 向量 |
| **Value**（输出） | 向量 |

## 比较

两个数字进，真或假出。过渡规则的常见形状：`Speed` 连进 **A**，在 **B** 里填一个阈值。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **A**、**B**（输入） | 浮点 | 0 |
| **Out**（输出） | 布尔 | |

### Greater

**A** > **B** 时为真。

### Less

**A** < **B** 时为真。

### Greater Equal

**A** ≥ **B** 时为真。

### Less Equal

**A** ≤ **B** 时为真。

### Equal

**A** 等于 **B** 时为真。

::: warning
小数之间的完全相等几乎从不成立。改为把差值和一个很小的数比较：`Absolute(A − B) < 0.01`。
:::

### Not Equal

**A** 不等于 **B** 时为真。

## 逻辑

### AND

两个都为真时为真。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **A**、**B**（输入） | 布尔 | 关 |
| **Out**（输出） | 布尔 | |

### OR

任意一个为真时为真。引脚同 [AND](#and)。

### NOT

把真和假反过来。

| 引脚 | 类型 | 默认 |
| --- | --- | --- |
| **In**（输入） | 布尔 | 关 |
| **Out**（输出） | 布尔 | |

### Select

**Cond** ? **True** : **False**：取一个数或另一个数。

不管条件怎样，两边都会被计算：这里没有分支，Select 只是在两个已经算好的数之间选一个。

| 引脚 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| **Cond**（输入） | 布尔 | 关 | 取哪一边 |
| **True**（输入） | 浮点 | 0 | 条件成立时的值 |
| **False**（输入） | 浮点 | 0 | 条件不成立时的值 |
| **Out**（输出） | 浮点 | | 选中的值 |

## 函数

### Call Function

调用一个按名字注册的函数，并长出那个函数需要的引脚。

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| **Function**（函数） | 空 | 函数名。标题是 `Call <name>` |

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **arg0**、**arg1**…（输入） | 浮点或向量 | 函数的输入，按它的签名 |
| **Value**（输出） | 浮点或向量 | 它的结果 |

ES 注册了这些：

| **Function** | 输入 | 得到 |
| --- | --- | --- |
| `es.lerp` | 三个数：from、to、t | from + (to − from) × t，t 限制在 0 到 1 之间 |
| `es.distance` | 两个向量 | 两点之间的距离 |
| `es.yaw_between` | 两个向量 | 从第一个方向到第二个方向、绕竖直轴的带符号角度，单位是度 |
| `es.cross` | 两个向量 | 它们的叉积，一个向量 |
| `es.flatten` | 一个向量 | 同一个向量，但高度（Y）设为 0：跳跃不该算进去时的水平速度 |

别的模组可以注册更多。没人注册过的名字会得到一个没有引脚的节点，图表的错误里会列出存在的名字。

## 规则

只在过渡的规则图表里。见[状态机](./state-machines.md#规则)。

### Result

过渡是否触发。每个规则图表正好有一个，随图表一起创建；不能添加或删除。

在源状态是状态机当前状态的每一帧，都会询问这个规则。为真就交给目标状态。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Can Enter**（输入） | 布尔 | 为真就走这个过渡。未连线：没有规则，所以只有 **Exit Time**（退出时间）能触发它 |

选中它会显示过渡的设置：**Blend Duration**（混合时长）、**Has Exit Time**（有退出时间）、**Exit Time**、**Priority**（优先级）、**Disabled**（禁用）、**Min Time Before Re-entry**（重新进入前的最短时间）、三个通知、**Blend Profile**。这和选中过渡的箭头一样，箭头还多一个 **Blend Mode**。见[过渡设置](./state-machines.md#过渡设置)。

### State Time

源状态已经激活了多少秒。进入它的那一帧是 0。

表达「不要马上」的常用办法：一个条件和 `State Time > 0.2` 做 AND，就不会在进入状态的那一帧触发，大多数一帧闪烁的 bug 都是这个形状。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Seconds**（输出） | 浮点 | 在这个状态里的时间 |

### Playback Ratio

源状态的动画在它的片段里播到哪了：开头是 0，结尾是 1。

它读的是状态自己的播放器，所以「攻击播完没有」就是拿它和一个数比较，而不用另外掐一个和片段长度对齐的秒表。状态里有几个播放器时，取权重最大的那个。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Ratio**（输出） | 浮点 | 0 到 1。循环片段每循环一次回到 0 |

## 状态

### Entry

状态机开始的地方。每个状态机一个，随它一起创建；不能添加或删除。从它拖到状态机应该开始的那个状态上。

| 引脚 | 类型 | 说明 |
| --- | --- | --- |
| **Out**（输出） | 过渡 | 连到起始状态。只能有一条：拖到另一个状态上就把它移过去 |
