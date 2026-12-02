# 动画图表

**Main Anim Graph**（主动画图表）每一帧都把蓝图的变量变成一个姿势。这一页讲这张图表怎么工作：姿势怎么在里面流动，引脚和连线传的是什么，怎么搭图表，哪些设置能做成引脚，共用的 **Alpha** 设置，怎么读变量，以及图表下方的提示栏在告诉你什么。节点本身各有自己的页面：

| 页面 | 内容 |
| --- | --- |
| [播放片段和混合空间](./playing-clips-and-blend-spaces.md) | **Sequence Player**（序列播放器）、**Blend Space**（混合空间）、同步组 |
| [混合、叠加和缓存姿势](./blending.md) | **Blend**（混合）、**Blend Poses by Bool / Int**（按布尔 / 整数混合姿势）、**Layered Blend Per Bone**（按骨骼分层混合）、叠加节点、缓存姿势、**Pose Snapshot**（姿势快照） |
| [状态机](./state-machines.md) | 状态、过渡和它们的规则 |
| [骨骼控制](./skeletal-controls.md) | 直接移动骨骼的节点：它们共有的部分，**Modify Bone**（修改骨骼）、**Look At**（注视）、**Apply Limits**（应用限制）、**Observe Bone**（观察骨骼） |
| [IK](./ik.md) | **Two Bone IK**（双骨骼 IK）、**Leg IK**（腿部 IK）、**FABRIK**、**CCDIK**、**Spline IK**（样条 IK） |
| [脚部与扭曲](./feet-and-warping.md) | **Foot Placement**（脚部放置）、**Stride Warping**（步幅扭曲）、**Orientation Warping**（朝向扭曲） |
| [物理节点](./physics-nodes.md) | **Anim Dynamics**（动画动力学）、**Rigid Body**（刚体） |
| [控制绑定节点](./control-rig-node.md) | 在姿势上运行一个控制绑定 |
| [节点参考](./node-reference.md) | 所有节点、引脚和设置，列在一处 |

## 姿势怎么流动

姿势就是每根骨骼在哪里。播放器节点用片段做出姿势，其他节点把它们混合或调整，图表最后到 **Output Pose**（输出姿势）。

```mermaid
flowchart LR
    SP["Get Speed"] --> BS["Blend Space"]
    BS --> SL["Slot"]
    SL --> LA["Look At"]
    LA --> OP(["Output Pose"])
```

图表是**拉取**的，不是从左往右运行：**Output Pose** 向连进它的节点要一个姿势，那个节点再向连进它的节点要，就这样一路往回到播放器。只有被拉到的部分才会干活。每一帧有两遍：

| 一遍 | 方向 | 发生什么 |
| --- | --- | --- |
| 更新 | 从 **Output Pose** 往回到播放器 | 每个节点给它的输入分一个**权重**：它们在最终姿势里占多少。值引脚（数字、开关）在这一遍算出来。播放器按这个权重移动播放头、触发片段的通知、加上片段的曲线和根运动 |
| 求值 | 从播放器到 **Output Pose** | 每个节点用输入的姿势搭出自己的姿势 |

### 权重决定谁运行

一条分支的权重就是它在最终姿势里的份额：它是唯一的东西时是 1；**Blend** 的 alpha 为 0.3 时，**A** 那一边是 0.7；交叉淡化到一半时，两个状态各是 0.5。

| 分支的权重 | 结果 |
| --- | --- |
| 全部或部分权重 | 更新并求值：它会动，也会显示出来 |
| 低于 0.0001 | 跳过：不更新，所以它的播放头**冻结**在原地；也不求值。连进 **Alpha** 为 0 的 Blend 的播放器不花一点开销 |

| 按分支的权重带上的 | 所以 |
| --- | --- |
| 通知 | 占姿势 30 % 的片段以 0.3 的权重触发通知；通知的 **Trigger Weight Threshold**（触发权重阈值）可以拒绝太低的权重。见[通知和混合](../../clips/notifies.md#通知与混合) |
| 曲线 | 占姿势 30 % 就给出它曲线值的 30 %。见[曲线](../../clips/curves.md) |
| 根运动 | 给出它位移的 30 %。见[根运动](../../clips/root-motion.md) |

冻结的分支重新拿到权重时，从停下的地方接着走。有些事件则会让分支**重新开始**（播放头回到开头，混合空间的循环进度和平滑清零，混合列表正在进行的淡化清零）：

| 让分支重新开始的 | 见 |
| --- | --- |
| 实体的图表被创建 | |
| 进入它在状态机里的状态 | [状态机](./state-machines.md) |
| 开着 **Reset Child On Activation**（激活时重置子节点）的 **Blend**，或开着 **Reset Child On Activate**（激活时重置子节点）的混合列表，让它从零权重回来 | [混合](./blending.md#混合) |
| 做成引脚的 **Clip**（片段）或 **Blend Space** 换成了另一个资产 | [播放片段和混合空间](./playing-clips-and-blend-spaces.md#用变量选片段) |

### 图表的规则

| 规则 | 原因 |
| --- | --- |
| 每张图表正好一个 **Output Pose**。它随图表一起创建，不能删除 | 它就是这张图表给出的答案 |
| 状态的图表和层的图表各有自己的 **Output Pose** | 它们各自是一张独立的图表，见[状态机](./state-machines.md)和[动画层](../layers.md) |
| 没连线的姿势输入用骨架的绑定姿势，图表下方的提示栏会警告 | 缺了的分支显示成一个摆着绑定姿势的角色，而不是一个你看不见的错误。**Output Pose** 本身在你搭建时可以空着：不会警告 |
| 一个姿势输出只能连**一个**输入。连到第二个就是错误 | 否则每个输入都得有这条分支自己的一份副本，各带各的播放头。要共用一条分支，用[缓存姿势](./blending.md#缓存姿势) |
| 姿势连线不能绕回自己（`pose cycle`） | 姿势不能用它自己做出来 |
| 没连到 **Output Pose** 的节点什么也不做，提示栏会警告（`unreachable: nothing connects this node to Output Pose, so it never runs`） | 只有被拉取的才会运行 |

## 引脚和连线

节点左边的引脚是输入，右边的是输出。连线上流动的东西有两种：**姿势**和**值**。

| 引脚类型 | 颜色 | 传的是 | 能连到 |
| --- | --- | --- | --- |
| **Pose**（姿势） | 白色 | 一整个姿势 | 只能连姿势引脚 |
| Float（浮点） | 青绿色 | 一个数 | Float 和 Int 引脚 |
| Int（整数） | 蓝色 | 一个整数：Blend Poses by Int 上的 **Index**（索引） | Float 和 Int 引脚。数连进 Int 引脚会丢掉小数部分：1.7 连进 **Index** 选的是姿势 1 |
| Bool（布尔） | 淡紫色 | 真或假：**Active**（激活）、**Enabled**（启用）、**Can Enter**（可进入） | Bool 引脚 |
| Vector（向量） | 黄色 | 三个数：一个位置、一个方向、一组角度 | Vector 引脚。不能接数：用 **Make Vector**（构建向量）/ **Break Vector**（拆分向量） |
| 一个资产（Clip、Blend Space、Control Rig…） | | 用哪个资产 | 同类资产的做成引脚的设置，而且只能来自 [Get Reference Variable](#读取变量) |

| 一个引脚 | |
| --- | --- |
| 输入，未连线 | 存着你直接在引脚上填的值：**Play Rate**（播放速率）里的 `1`，混合时间里的 `0.1` |
| 输入，已连线 | 每次更新都从连线上取值。一个输入只接一根线 |
| 值输出 | 想连多少个输入都行 |
| 姿势输出 | 只连一个输入，见上面的规则 |

预览运行时，姿势连线会显示流过它的东西：带权重的连线会变粗，上面有移动的高光；没有权重的分支保持细细的、不动。播放器节点的底边会多一条显示播放头的进度条。见[调试与性能](../debugging-and-performance.md)。

<figure>
<img src="/assets/entitystudio/animation/anim-graph-live-wires.webp" alt="预览在走路时 my_anim 的主动画图表：Get Speed 连进除以 6，再连进一个 Blend 的 Alpha，这个 Blend 混合 walk_forward（A）和 trot_forward（B）；Blend 连进一个勾上了 Active 的 Blend Poses by Bool 的 True；idle 连进 False；Blend Poses by Bool 连进 Output Pose。传着姿势的连线又粗又发光，walk_forward 的比 trot_forward 的粗一点；idle 的连线很细；两个播放器显示绿色的播放头进度条，idle 没有">
<figcaption><code>Speed</code> 为 2 时，Blend 的 <b>Alpha</b> 是 2 / 6，即三分之一：<code>walk_forward</code> 的连线比 <code>trot_forward</code> 的粗一点，两个播放器都显示播放头进度条，没走到的那条分支上的 <code>idle</code> 连线很细，也没有进度条。</figcaption>
</figure>

## 搭建图表

画布上的操作（选中、移动、复制、右键菜单、快捷键）见[动画蓝图编辑器](../editor.md#在画布上操作)。动画图表特有的：

| 想要 | 做法 | 得到 |
| --- | --- | --- |
| 播放一个片段 | 从资源面板把它拖到图表上 | 一个 **Sequence Player**，标题是 `Play walk_forward` |
| 播放一个混合空间 | 把它拖到图表上 | 一个 **Blend Space** 节点，标题是 `Blend Space: locomotion` |
| 运行一个控制绑定 | 把它拖到图表上 | 一个 **Control Rig**（控制绑定）节点 |
| 读一个变量 | 从 Blueprint 标签把它拖到图表上，或在那里双击它 | 一个获取节点，标题是 `Get Speed` |
| 做一个状态 | 把片段或混合空间拖进状态机 | 一个以它命名的状态，里面的播放器已经连好 |
| 添加任意节点 | 右键 → **Add Node**（添加节点），或从一个引脚拖出、在图表空白处松开 | 节点出现在鼠标处；从引脚拖出的已经连好线 |
| 改节点的设置 | 选中它 | 它的设置出现在图表右上角的 **Inspector**（检视面板）里 |

**Add Node** 给节点分组的方式和[节点参考](./node-reference.md)一样：

| 分组 | 里面有 |
| --- | --- |
| **Pose** | 播放器、混合、槽位、缓存姿势、叠加、层 |
| **Pose › Skeletal Controls**（姿势 › 骨骼控制） | 直接移动骨骼的节点：IK、Look At、Modify Bone、扭曲、物理 |
| **Pose › Control Rig** | **Control Rig** 节点 |
| **Variables**（变量） | **Get Float / Vector / Bool / Reference Variable** |
| **Math**（数学）、**Vector**（向量）、**Compare**（比较）、**Logic**（逻辑） | 给引脚用的值节点 |
| **Functions**（函数） | **Call Function**（调用函数） |

**State Machine**（状态机）不在 **Add Node** 里：在图表空白处右键 → **Add State Machine**（添加状态机），见[状态机](./state-machines.md#状态机节点)。

在 **Add Node** 里高亮一个节点，列表旁边会出现一个面板介绍它：它做什么、它的引脚（**Ports**，端口）和它的设置（**Options**，选项）。没有介绍的节点不会打开这个面板。

<figure style="max-width: 640px">
<img src="/assets/entitystudio/animation/add-node-description.webp" alt="输入了 blend space 的 Add Node，高亮着 Blend Space；旁边是介绍面板：Blend Space、Pose、节点作用的概述、它的 Ports X、Y 和 Play Rate，以及它的 Options Sync Group 和 Sync Role">
<figcaption>在 <b>Add Node</b> 里输入 <code>blend space</code>：列表旁边的面板介绍高亮的 <b>Blend Space</b>、它的端口和选项。</figcaption>
</figure>

### 检视面板和标题

动画图表节点的每个设置都在图表的 **Inspector** 里，不在节点上。所以节点的标题写的是最要紧的那个设置，有十几个播放器的图表也照样看得清：

| 节点 | 标题 |
| --- | --- |
| Sequence Player | `Play walk_forward` |
| Blend Space | `Blend Space: locomotion` |
| Aim Offset | `Aim Offset: bow_aim` |
| Slot | `Slot: DefaultSlot` |
| Save / Use Cached Pose | `Save Cached Pose: Locomotion` |
| Pose Snapshot | `Pose Snapshot: GetUp` |
| Get Float Variable | `Get Speed` |

标题会随着你改设置而变。每个节点的检视面板开头还有 **Color**（颜色）和 **Min Width**（最小宽度）。**Color** 给节点着色，旁边有 **Reset Color**（重置颜色）。它们只改节点的样子，别的都不影响。

没有编译按钮：每次改动都会马上检查，问题显示在图表下方的提示栏里。见[图表报错时](#图表报错时)。

## 把设置做成引脚

有些设置可以变成输入引脚，让图表在运行时决定它们。这样的设置在检视面板那一行的右边有个小开关：**Pin**（引脚）。

| 开关 | 这个设置 |
| --- | --- |
| 关 | 在检视面板里设定，固定不变 |
| 开 | 变成节点上的一个输入引脚，类型就是这个设置自己的类型。那一行藏起编辑框，只留开关。引脚的初始值就是这一行原来的值，所以做成引脚试一试不会丢掉什么 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/anim-graph-pin-setting.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/anim-graph-pin-setting.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/anim-graph-pin-setting.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/anim-graph-pin-setting.en.vtt" srclang="en" label="English">
</video>
<figcaption>序列播放器的 <b>Clip</b> 和 <b>Start Position</b> 的 <b>Pin</b> 开关，打开后再关上。做成引脚的 Clip 和别的输入一样，由一个 Clip 变量的获取节点供值。</figcaption>
</figure>

| 节点 | 能做成引脚的设置 | 做成 |
| --- | --- | --- |
| **Sequence Player** | **Clip** | 一个 Clip 引脚，由 Clip 变量的获取节点供值。见[用变量选片段](./playing-clips-and-blend-spaces.md#用变量选片段) |
| | **Loop**（循环） | 一个 Bool 引脚：开就循环，关就只播一次。**Use Clip's Setting**（使用片段设置）没有引脚形式 |
| | **Start Position**（起始位置） | 一个 Float 引脚，在播放器开始或重新开始时读取 |
| **Blend Space**、**Aim Offset**（瞄准偏移） | **Blend Space** | 一个 Blend Space 引脚，由 Blend Space 变量的获取节点供值 |
| **Blend Poses by Bool** | **True Blend Time**（真时混合时间）、**False Blend Time**（假时混合时间） | Float 引脚，**一开始就是引脚** |
| **Blend Poses by Int** | **Blend Time 0** … **N**（混合时间 0 … N） | Float 引脚，一开始就是引脚 |
| **Blend** | **Always Update Children**（总是更新子节点） | 一个 Bool 引脚 |
| 骨骼控制节点、**Rigid Body**、**Control Rig** | 在各个节点下面列出 | 见[能做成引脚的设置](./skeletal-controls.md#能做成引脚的设置) |

| 引脚放在哪 | |
| --- | --- |
| Sequence Player、Blend Space、Aim Offset、Blend Poses by Bool / Int | 做成引脚的设置排在节点最前面，顺序和检视面板一样 |
| Blend、骨骼控制节点 | 排在节点自己的引脚后面 |

::: tip
没做成引脚的设置读起来更省，也更容易看清。只有图表里有东西必须改它时，才把设置做成引脚：比如武器的片段来自一个变量，混合时间取决于速度。
:::

::: info 不是每一行都能做成引脚
决定节点形状的设置（混合列表有几个姿势、一个层取哪些骨骼），或在检查蓝图时就定下来的设置（同步组的名字），没有 **Pin** 开关。
:::

## Alpha

**Blend** 和每个骨骼控制节点都有一个 **alpha**：它的效果用多少，从 0 到 1。

| 节点 | Alpha 0 | Alpha 1 | 设置在 |
| --- | --- | --- | --- |
| **Blend** | 全是 **A** | 全是 **B** | **Settings**（设置） |
| 骨骼控制节点 | 姿势原样通过 | 这个控制的完整效果 | **Alpha** |

**Alpha Input Type**（Alpha 输入类型）选由什么来驱动它，并相应地改掉节点上的引脚：

| **Alpha Input Type** | 节点上的引脚 | 读的是 | 显示的行 | 用来 |
| --- | --- | --- | --- | --- |
| **Float Value**（浮点值，默认） | **Alpha**，Float。未连线时：Blend 上是 0，骨骼控制节点上是 1 | 引脚上的数 | **Alpha Scale Bias**（Alpha 缩放偏差）、**Alpha Scale Bias Clamp**（Alpha 缩放偏差钳制） | 由图表算出来的强度 |
| **Bool Value**（布尔值） | **Enabled**，Bool，未连线时为开 | 一个开关 | **Blend Settings**（混合设置） | 「手是不是搭在栏杆上」：只有开和关，但淡入淡出，而不是一下子切换 |
| **Anim Curve Value**（动画曲线值） | 没有 | 正在播放的片段里一条有名字的曲线 | **Alpha Curve Name**（Alpha 曲线名称）、**Alpha Scale Bias Clamp** | 动画本身带着的强度，不用连线 |

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/alpha-input-type.webp" alt="选中一个 Look At：Alpha 分类展开，Alpha Input Type 列表里有 Float Value、Bool Value 和 Anim Curve Value">
<figcaption><b>Alpha Input Type</b>，这里是在骨骼控制节点的 <b>Alpha</b> 分类里；在 <b>Blend</b> 上它在 <b>Settings</b> 下面。</figcaption>
</figure>

只显示所选类型的行。不管是什么类型、那些行怎么设，节点最后用的 alpha 都会限制在 0 到 1 之间。

### 浮点值

**Alpha** 引脚的值按这个顺序经过两组行：

```mermaid
flowchart LR
    P["Alpha 引脚"] --> M["Map Range"]
    M --> S["Scale, Bias"]
    S --> C["Clamp Result"]
    C --> I["Interp Result"]
    I --> B["Alpha Scale Bias"]
    B --> N["节点"]
```

**Alpha Scale Bias Clamp** 在你打开它的各个阶段之前什么都不做：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Map Range**（映射范围） | 关 | 先把值从输入范围映射到输出范围，不做钳制：输入范围以外的值会落到输出范围以外 |
| **In Range Min**、**In Range Max**（输入范围最小值、最大值） | 0、1 | 输入范围。一条打成 0 到 100、要当成 0 到 1 来读的曲线：填 0 和 100。空范围（最小 = 最大）时，等于或超过最大值的都给 1，其余给 0 |
| **Out Range Min**、**Out Range Max**（输出范围最小值、最大值） | 0、1 | 输入范围的两端变成什么 |
| **Scale**（缩放） | 1 | 在范围映射之后，乘上这个数 |
| **Bias**（偏差） | 0 | 在缩放之后加上 |
| **Clamp Result**（钳制结果） | 关 | 把值保持在 **Clamp Min** 和 **Clamp Max** 之间 |
| **Clamp Min**、**Clamp Max**（钳制最小值、最大值） | 0、1 | **Clamp Result** 打开时的下限和上限 |
| **Interp Result**（插值结果） | 关 | 让值朝目标慢慢靠过去，而不是一下跳过去，上升和下降各用一个速度。第一帧直接取原值 |
| **Interp Speed Increasing**（增大时插值速度） | 10 | 值上升得多快，按每秒补上剩余差距的比例算：10 在十分之一秒内补上大部分差距。0 表示立刻到达 |
| **Interp Speed Decreasing**（减小时插值速度） | 10 | 同上，用于下降 |

**Alpha Scale Bias**，最后一步：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Scale** | 1 | 乘上这个数。-1 把它反过来 |
| **Bias** | 0 | 在缩放之后加上。结果限制在 0 到 1 之间 |

::: tip 反转一个引脚
**Alpha Scale Bias** 设 **Scale** -1、**Bias** 1，就把 0 变成 1、1 变成 0：不用 NOT 节点就能做到「不在挥动时才开 IK」。
:::

::: tip 慢慢淡入，立刻关掉
打开 **Interp Result**，**Interp Speed Increasing** 设 5，**Interp Speed Decreasing** 设 0：控制在几帧里慢慢生效，alpha 降下来的那一帧就关掉。
:::

::: tip 用速度驱动 Blend
`Speed` 从 0 到 6，连进 Blend 的 **Alpha**：打开 **Map Range**，**In Range Min** 2，**In Range Max** 4，**Out Range Min** 0，**Out Range Max** 1。低于 2 全是 A，高于 4 全是 B，中间是混合：映射本身会超出 0 和 1，但 Blend 会把 alpha 限制在它们之间。
:::

### 布尔值

**Enabled** 引脚是个开关；**Blend Settings** 把它变成淡入淡出：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Blend In Time**（混入时间） | 0 | **Enabled** 打开时，从关到满用多少秒。0 表示直接切换 |
| **Blend Out Time**（混出时间） | 0 | **Enabled** 关闭时，从满到关用多少秒。0 表示直接切换 |
| **Blend Option**（混合选项） | **Hermite Cubic**（埃尔米特三次） | 淡入淡出的形状：和过渡的 [Blend Mode](./state-machines.md#混合模式) 是同一个列表 |
| **Custom Curve**（自定义曲线） | 直线 | **Custom**（自定义）淡入淡出走的形状，只在 **Blend Option** 为 **Custom** 时才读。从左到右是淡化的进度，从下到上是强度。编辑方法和别的曲线字段一样，见[编辑曲线字段](../../clips/curves.md#编辑曲线字段) |

第一帧总是直接切换：一开始就启用的节点从满强度开始，而不是每个新实体都把它的 IK 淡入一遍。

### 动画曲线值

**Alpha Curve Name** 填一条打在片段上的曲线的名字（见[曲线](../../clips/curves.md)），比如 `FootIK`：脚着地时为 1，抬起摆动时为 0。读到的值是这条曲线在所有正在播放的东西上的混合，权重和姿势一样。然后它经过 **Alpha Scale Bias Clamp**（上面那些行），而不经过 **Alpha Scale Bias**。

| 在 | 曲线怎么读 |
| --- | --- |
| 骨骼控制节点上 | 从流进它的姿势上读，就是这一帧的 |
| Blend 上 | 读上一次更新留下的值：晚一帧。它做决定的时候，自己的输入还没产生这一帧的曲线 |

::: warning
没有任何东西产生的曲线名读出来是 0：骨骼控制保持关闭，Blend 全显示 **A**。对照片段的 **Curves**（曲线）一行检查拼写。
:::

## 读取变量

从 Blueprint 标签把一个变量拖到图表上（或在那里双击它），就得到它的获取节点：

| 获取节点 | 用于这样的变量 |
| --- | --- |
| **Get Float Variable**（获取浮点变量） | 数：`float` 和 `int` |
| **Get Bool Variable**（获取布尔变量） | 真或假 |
| **Get Vector Variable**（获取向量变量） | 三个数 |
| **Get Reference Variable**（获取引用变量） | 一个资产或对象：Clip、Blend Space |

| 一个获取节点 | |
| --- | --- |
| 标题 | 变量的名字：`Get Speed` |
| 输出 | 一个引脚 **Value**（值），类型跟着变量走：`int` 变量给 Int 引脚，Clip 变量给 Clip 引脚 |
| **Variable**（变量）行（检视面板） | 读哪个变量。蓝图里没有的名字是错误（`unknown variable: 'Speed'`），绝不会悄悄变成 0 |
| 在哪用 | 动画图表、状态的图表、层和过渡规则。姿势图表只读：变量由事件图表、Java 更新和脚本写入 |

**Get Reference Variable** 获取节点是唯一能给资产引脚（做成引脚的 **Clip** 或 **Blend Space**）供值的东西：别的类型变量的获取节点，或者任何其他节点，都是错误。类型、默认值，以及谁写什么：见[变量](../variables.md)。

## 槽位

**Slot**（槽位）节点是蒙太奇在图表里出现的地方，它的主页在蒙太奇那一节：[槽位和组](../../montages/slots-and-groups.md)。

## 图表报错时

你编辑时，图表下方的提示栏会列出问题：错误是红色的（修好之前蓝图不会播放），警告是黄色的（能播，但有地方不对）。点提示栏能看到全部；见[诊断栏](../editor.md#诊断栏)。

### 错误

| 消息 | 意思 | 怎么办 |
| --- | --- | --- |
| `Sequence Player has no clip assigned` | **Clip** 是空的 | 选一个片段 |
| `Blend Space has no asset assigned` | **Blend Space** 是空的 | 选一个 |
| `Aim Offset has no blend space assigned` | Aim Offset 上的同样问题 | 见[瞄准偏移](../../blend-spaces/aim-offsets.md) |
| `unknown variable: '…'` | 获取节点写了一个蓝图里没有的变量 | 改好 **Variable** 行，或者添加这个变量 |
| `'…' takes a vector but a number is wired into it — use Make Vector` | 一个数连进了向量引脚 | 用 **Make Vector** |
| `… can only be driven by a variable of that asset type …` | 连进资产引脚的不是获取节点 | 连一个 **Get Reference Variable**，或者把这个设置改回不做引脚 |
| `'…' is a …, and … needs an asset variable` | 资产引脚里的获取节点读的是数，或别的种类的变量 | 用那种资产类型的变量 |
| `pose output feeds more than one input (…)` | 一个姿势输出连到了两个输入 | 只留一根线；要共用就用[缓存姿势](./blending.md#缓存姿势) |
| `pose cycle` | 姿势连线绕回了它出发的地方 | 断开这个环 |
| `more than one Output Pose node` / `graph has no Output Pose node` | 图表的答案缺了或多了 | 每张图表正好要有一个 |
| `Entry is not connected to a state` | 状态机的 **Entry**（入口）还没指向任何状态：新状态机连到 **Output Pose** 后，在连上第一个状态之前都会显示这条 | 从 **Entry** 拖到起始状态，见[入口](./state-machines.md#入口) |
| `unknown cached pose: '…'`、`duplicate cached pose name: '…'`、`Save Cached Pose has no name` | 缓存姿势的名字有问题 | 见[缓存姿势](./blending.md#缓存姿势) |
| `Layered Blend Per Bone needs at least one layer` | 一个没有层的分层混合 | 加一个层 |
| `… error(s) inside this blueprint's animation layers — open the layer's tab to see them` | 显示在主动画图表上：错误本身在某个层自己的标签里 | 打开那个层的标签 |

### 警告

| 消息 | 意思 | 怎么办 |
| --- | --- | --- |
| `pose input '…' is not connected (bind pose substituted)` | 一个姿势引脚是空的 | 连上它，或者删掉这个节点 |
| `unreachable: nothing connects this node to Output Pose, so it never runs` | 这个节点没连到 **Output Pose**。消息就挂在它说的那个节点上 | 连上它，或者删掉它 |
| `transition has no rule and no exit time: it will never fire` | 一个没有任何东西能让它触发的过渡 | 见[退出时间](./state-machines.md#退出时间) |
| `blend type is Custom but its curve was never drawn, so the blend is linear` | 设成 **Custom** 却没画曲线的混合列表 | 画好曲线，或者换一种 **Blend Type**（混合类型） |
| `layer … has no branch filter (layer has no effect)`、`… has no blend mask …` | 一个不取任何骨骼的 **Layered Blend Per Bone** 层 | 见[按骨骼分层混合](./blending.md#按骨骼分层混合) |
| `another Slot node already plays slot '…'` | 同一个槽位有两个 **Slot** 节点：两个都在姿势里时，上面的蒙太奇会被算两遍 | 只留一个，见[Slot 放在哪](../../montages/slots-and-groups.md#slot-放在哪) |

### 对照骨架检查

骨骼名和混合配置名在图表里都是当作纯文本传的。编辑器会拿它们对照蓝图的预览骨架检查，把警告加到同一个提示栏里；检视面板里的骨骼字段也会变红：

| 消息 | 意思 |
| --- | --- |
| `… names a bone this rig does not have: … — the node does nothing until it names one the rig has` | 骨骼控制节点的骨骼名拼错了，或者是别的骨架的 |
| `Layer … names a bone this rig does not have: …` / `… names a blend mask this rig does not have: …` | 一个 **Layered Blend Per Bone** 层 |
| `Clip '…' animates NOTHING on this rig: none of its … bones exist here (…)` | 片段是给另一副骨架做的：角色摆着绑定姿势站着 |
| `Clip '…' animates … bones this rig does not have (…); those channels are dropped.` | 片段的一部分在这副骨架上丢掉了 |

### 在游戏日志里

有些问题取决于只有把蓝图放到实体上时才能找到的资产，它们会写进游戏日志，作为写明蓝图名字的警告：

| 消息 | 意思 |
| --- | --- |
| `clip not found: …` / `blend space not found: …` | 图表写的资产不在资产库里：那个播放器给出绑定姿势 |
| `blend space '…': clip not found: …` | 某个采样的片段找不到：这个采样还占着位置，但不贡献任何东西 |
| `clip …: joint not in skeleton: …` | 片段里有一条轨道对应的骨骼，实体的骨架里没有 |
| `clip … feeds an additive input but is not marked additive …` 以及其他叠加种类不匹配 | 见[种类不匹配时](../../clips/additive.md#类型对不上时) |
| `blend profile not on this skeleton: …` | 节点或过渡上写的混合配置不在这副骨架上：过渡或混合列表会让整副骨架一起淡化，遮罩层不取任何骨骼 |

## 下一步

- [播放片段和混合空间](./playing-clips-and-blend-spaces.md)：完整的播放器介绍，以及同步组。
- [混合、叠加和缓存姿势](./blending.md)：把它们产出的东西混在一起。
- [状态机](./state-machines.md)：按规则在它们之间切换。
