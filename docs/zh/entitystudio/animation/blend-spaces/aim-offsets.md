# 瞄准偏移

**瞄准偏移**让上半身朝角色看的方向倾，叠在它正在做的任何事上：走路、潜行、骑乘。这一页用 `es_player.glb` 的 `bow_aim_*` 片段为弓做一个瞄准偏移，然后讲 **Aim Offset**（瞄准偏移）节点的每个设置。

瞄准偏移不是单独的资产类型。它就是一个普通的[混合空间](./index.md)，样本是 **Mesh space rotation**（网格体空间旋转）叠加片段，在动画图表里通过 **Aim Offset** 节点播放。

```mermaid
flowchart LR
    B["基础姿势"] --> A["Aim Offset"]
    S["瞄准姿势的混合空间"] --> A
    P["AimPitch"] --> A
    A --> O(["倾斜后的姿势"])
```

| 部分 | 是什么 |
| --- | --- |
| 样本 | 存着一个**差值**的片段：「每根骨骼离开水平瞄准转了多少」。见[叠加片段](../clips/additive.md) |
| 混合空间 | 把这些差值按角度排开：一端向上，另一端向下 |
| **Aim Offset** 节点 | 按视线角度在空间里选点，把结果叠加到 **Base**（基础）姿势上，在角色自己的坐标系里 |

这个节点的内部，就是一个 [Blend Space](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#混合空间) 节点接进一个 [Apply Mesh Space Additive](../animation-blueprint/anim-graph/blending.md#应用网格体空间叠加)。你可以手动搭这一对；Aim Offset 节点把同样的东西装进一个框里，还会检查它的样本类型对不对。

## 为什么用网格体空间旋转

姿势里的每根骨骼都是相对于它的父骨骼存储的：前臂相对于上臂，上臂相对于胸口。这样量出来的差值（「肩膀相对胸口往上转 30°」）在下面的胸口倾斜时意思就变了：在脊椎会摇摆的走路上，弓也会跟着摇摆。

**Mesh space rotation** 叠加则在角色自己的坐标系里量每个转动：「把肩膀转到对整个角色而言朝上 30° 的方向」。这样叠加，不管下面的脊椎在做什么，瞄准都一直指着该指的地方。

| 叠加类型 | 怎么叠加 | 用在 |
| --- | --- | --- |
| **Local space**（局部空间） | 逐根骨骼，各自相对于父骨骼 | 呼吸、倾身、后坐：应该跟着身体一起动的动作。用 **Apply Additive**（应用叠加） |
| **Mesh space rotation** | 在角色自己的坐标系里 | 瞄准姿势。用 **Aim Offset** 节点或 **Apply Mesh Space Additive**（应用网格体空间叠加） |

## 弓的片段

`es_player.glb` 有六个拉弓姿势。`_right` 和 `_left` 指的是**持弓的那只手**，不是方向：

| 片段 | 弓在 | 瞄准 |
| --- | --- | --- |
| `bow_aim_up_right` | 右手 | 向上 |
| `bow_aim_right` | 右手 | 水平 |
| `bow_aim_down_right` | 右手 | 向下 |
| `bow_aim_up_left` | 左手 | 向上 |
| `bow_aim_left` | 左手 | 水平 |
| `bow_aim_down_left` | 左手 | 向下 |

它们只覆盖上下，所以一只手的瞄准偏移是沿俯仰的单轴空间。下面的步骤搭的是右手的；左手一样，换成 `_left` 片段。

## 把样本设成叠加

导入的片段是只读的。对 `bow_aim_up_right`、`bow_aim_right` 和 `bow_aim_down_right` 中的每一个，在资源面板里右键它 → **Create Editable Copy**（创建可编辑副本）；或者打开它，按工具栏上的 **Create Editable Copy**，见[只读片段和副本](../clips/index.md#只读片段和副本)。给副本起能和原片段区分开的名字，比如 `bow_aim_up_add`、`bow_aim_level_add` 和 `bow_aim_down_add`。

在每个副本的 **Basic Settings**（基本设置）里：

| 设置 | 值 | 为什么 |
| --- | --- | --- |
| **Additive**（叠加） | **Mesh space rotation** | 片段现在存的是每根骨骼在角色坐标系里转了多少 |
| **Base Pose**（基础姿势） | **Animation frame**（动画帧） | 转动从另一个片段的某一帧量起 |
| **Base Animation**（基础动画） | `bow_aim_right`（导入的那个） | 水平瞄准。从它量起，水平副本什么都不加，向上和向下的副本正好加上它们离开水平转了多少 |
| **Base Frame**（基础帧） | 0 | 它的第一个关键帧 |

每个副本都 **Save**（保存）。

<figure style="max-width: 720px">
<img src="/assets/entitystudio/animation/aim-offset-additive-settings.webp" alt="副本 bow_aim_up_add 的 Basic Settings：Additive 为 Mesh space rotation，Base Pose 为 Animation frame，Base Animation 为 bow_aim_right，Base Frame 为 0；旁边是片段编辑器的预览，角色正向上拉弓">
<figcaption><code>bow_aim_up_add</code> 的四个叠加行，旁边是它的预览。片段编辑器显示的是片段的完整姿势，不是差值：见<a href="../clips/additive.html#差值怎么算出来">差值怎么算出来</a>。</figcaption>
</figure>

| Base Pose | 能用在瞄准偏移上吗？ |
| --- | --- |
| 水平姿势的 **Animation frame** | 能，这是常规选择：水平什么都不加，所以 0 处的点就是原封不动的基础姿势 |
| **Frame of this animation**（本动画的帧） | 不能：每个副本都和自己的帧比较，所以静止不动的姿势什么都不加 |
| **Skeleton reference pose**（骨架参考姿势） | 每个样本都变成「从绑定姿势量起的完整拉弓姿势」，再叠加到已经拿着弓的基础上：弓被拉了两遍 |
| **Scaled animation**（缩放的动画） | 用于相对一个会动的基础来量的、会动的样本。绑定姿势用不着 |

每种基础姿势是什么意思，以及 **Base Frame** 数的是什么，见[叠加片段](../clips/additive.md)。

## 排开它们

新建一个混合空间 `bow_aim`（资源面板 → **Animation**（动画）→ **Blend Space**（混合空间），右键 → **Add a New Resource**（添加新资源）），保持 **Two Dimensional**（二维）关闭。把它的 **Preview Subject**（预览主体）设为 **Prefab**（预制体）、`es:my_first_entity`。

| 设置 | 值 |
| --- | --- |
| **Horizontal Axis**（水平轴）→ **Name**（名称） | `Pitch` |
| **Minimum**（最小值）、**Maximum**（最大值） | -60、60 |
| **Grid Divisions**（网格分段） | 2（线在 -60、0 和 60） |
| **Wrap Input**（环绕输入） | 关：向上看和向下看不是同一个地方 |
| **Smoothing Time**（平滑时间） | 0，或者 0.1 左右，去掉鼠标乱抖带来的抖动 |

把三个副本拖到网格上：

| 样本 | Pitch |
| --- | --- |
| `bow_aim_up_add` | -60 |
| `bow_aim_level_add` | 0 |
| `bow_aim_down_add` | 60 |

俯仰按 Minecraft 的算法：**向上看是负**，向下看是正。样本之间是线性混合：在 -30 时，瞄准是一半向上副本、一半水平副本。

每个轴设置（平滑、钳制、网格）都和任何混合空间一样，见[轴设置](./index.md#轴设置)。

### 两个轴

如果片段还能左右转，瞄准偏移就是二维的：**X** 是偏航（视线离开身体面向的方向转了多少），**Y** 是俯仰。常见的网格是九个姿势：

| Pitch ↓ / Yaw → | -90 | 0 | 90 |
| --- | --- | --- | --- |
| -60（上） | 左上 | 上 | 右上 |
| 0 | 左 | 水平（什么都不加） | 右 |
| 60（下） | 左下 | 下 | 右下 |

`es_player.glb` 没有向左和向右的瞄准；这需要你自己的片段，用同样的方法设成叠加，全都从水平姿势量起。

| 轴 | 设置 |
| --- | --- |
| 偏航 | **Minimum** -90，**Maximum** 90，**Grid Divisions** 2。不开 **Wrap Input**：视线在边缘被钳住，而不是甩到另一边 |
| 俯仰 | **Minimum** -60，**Maximum** 60，**Grid Divisions** 2 |

## 预览

<figure>
<img src="/assets/entitystudio/animation/aim-offset-blendspace.webp" alt="bow_aim 混合空间编辑器：一个 Pitch 轴，从 -60 到 60，bow_aim_up_add、bow_aim_level_add 和 bow_aim_down_add 分别在 -60、0 和 60，预览点在 -45，预览角色正向上拉弓">
<figcaption><code>bow_aim</code>，预览点在 -45：大部分是向上副本，叠在 <code>bow_aim_right</code> 上，所以弓是朝上拉的。</figcaption>
</figure>

单独一个叠加样本是差值，不是姿势：直接显示出来，角色会缩成一团。所以混合空间里有叠加样本时，编辑器会像 Aim Offset 节点那样，把它们叠在一个基础上播放：

| 第一个叠加样本的 **Base Pose** | 预览把样本叠在什么上播放 |
| --- | --- |
| **Animation frame** 或 **Scaled animation** | 它的 **Base Animation**，当作普通片段播放：这里是 `bow_aim_right` |
| **Skeleton reference pose** 或 **Frame of this animation** | 骨架的绑定姿势 |

把十字从网格的一端拖到另一端：弓应该从上扫到下，身体其余部分保持不动。

::: info 预览做了哪些假设
- 不管样本是哪种叠加，预览总是在角色的坐标系里叠加它们，和 Aim Offset 节点一样。
- 它只从第一个叠加样本读取基础。每个样本都要从同一个基础量起，就像上面的步骤那样。
- 只要有一个叠加样本，整个预览就切换到这种模式：叠加片段和普通片段要放在不同的混合空间里。
:::

## Aim Offset 节点

<figure style="max-width: 760px">
<img src="/assets/entitystudio/animation/aim-offset-node.webp" alt="一个标题为 Aim Offset: bow_aim 的 Aim Offset 节点，Play bow_aim_right 接进 Base，Get AimPitch 接进 X，Alpha 保持为 1，它的 Pose 接进 Output Pose">
<figcaption>以 <code>bow_aim_right</code> 的水平持弓作为基础，<code>AimPitch</code> 接进 <b>X</b>。</figcaption>
</figure>

从 **Add Node**（添加节点）→ **Pose**（姿势）→ **Aim Offset** 添加它，然后在图表的 **Inspector**（检视面板）里，在它的 **Blend Space** 行上选 `bow_aim`（或者从资源面板把 `bow_aim` 拖到这一行上）。节点的标题会变成 `Aim Offset: bow_aim`。

从资源面板把混合空间拖到图表上，得到的是普通的 **Blend Space** 节点，不是 Aim Offset：Aim Offset 要从 **Add Node** 添加。

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Blend Space** | Blend Space | 那一行的资产 | 只在这个设置被做成引脚时才有，见下文 |
| **Base** | Pose | | 要倾斜的姿势：水平持弓 |
| **X** | Float | 0 | 混合空间水平轴上的点，用它的单位：`bow_aim` 是俯仰，两轴空间是偏航 |
| **Y** | Float | 0 | 竖直轴，两轴空间上是俯仰。单轴空间不管它 |
| **Alpha** | Float | 1 | 倾斜多少：0 不倾，1 全部。限制在 0 到 1 之间 |
| 输出 **Pose** | Pose | | 加上了倾斜的基础 |

| 设置 | 默认 | 作用 | 注意 |
| --- | --- | --- | --- |
| **Blend Space** | 空 | 瞄准姿势的混合空间 | 为空是编译错误：整个蓝图停止编译，角色落回绑定姿势 |
| **Blend Space** › **Pin**（引脚） | 关 | 把 **Blend Space** 做成输入引脚，由 Blend Space 变量的获取节点提供。改变量时，新的空间从头开始 | 通过变量选的空间不会检查样本类型对不对 |
| **Sync Group**（同步组） | 空 | 给它样本的循环用的[同步组](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#同步组与标记) | 留空：瞄准姿势不是需要保持步调的循环 |
| **Sync Role**（同步角色） | **Can Be Leader**（可作为主导者） | 它在那个组里的角色 | |

它没有 **Play Rate**（播放速率）：它的样本是各个角度上的姿势，不是循环，所以它的循环总是按样本自己的节奏走。

| Alpha | 那么 |
| --- | --- |
| 1 | 完全倾斜 |
| 0 到 1 之间 | 部分倾斜：瞄准只指到一部分 |
| 0（低于 0.0001） | 基础直接通过，样本连更新都不会更新 |

::: tip 只在瞄准时倾斜
给 **Alpha** 接一个权重，而不是让它一直是 1：倾斜就会随弓出现和消失。在 **Vanilla Player**（原版玩家）的变量里，上半身动作（比如拉弓）进行时 `UpperWeight` 为 1，之后渐渐回到 0。
:::

### 它报错时

| 消息 | 在哪 | 意思 |
| --- | --- | --- |
| `Aim Offset has no blend space assigned` | 图表下面的提示条 | **Blend Space** 为空。这是编译错误：整个蓝图停止编译，角色落回绑定姿势 |
| `clip … feeds an additive input but is not marked additive …` | 游戏日志，蓝图放到实体上时 | 有个样本是普通片段：它的完整姿势会叠加到基础上，角色缩成一团 |
| `clip … is a local-space additive but feeds an Apply Mesh Space Additive` | 游戏日志 | 有个样本是 **Local space**：把它设成 **Mesh space rotation** |

这些检查的完整列表见[类型对不上时](../clips/additive.md#类型对不上时)。

## 给它角度

| 在 | `AimPitch` 来自 |
| --- | --- |
| 玩家，或由 Minecraft 移动的生物 | **Vanilla Player** Java 更新：蓝图有同名的 Float 变量时，它会写入 `AimPitch`，即视角的俯仰度数，向下为正，钳制在 -60..60。见[Java 更新](../animation-blueprint/java-updates.md) |
| 由 ES 移动的实体 | 事件图表：**Get Owning Movement**（获取所属 Mover）→ **Get Control Pitch**（获取控制俯仰）写进 Float 变量 `AimPitch`。同样是度数，向下为正。它不钳制，但轴会钳制它：超过 60 都按 60 播放。见[事件图表](../animation-blueprint/event-graph.md) |

对于两轴瞄准偏移，**X** 要的是视线相对身体的偏航，向右为正：

| 步骤 | 在哪 |
| --- | --- |
| **Get Control Yaw**（获取控制偏航）和 **Get Actor Yaw**（获取 Actor 偏航）写进两个 Float 变量 `ControlYaw` 和 `ActorYaw` | 事件图表 |
| `ControlYaw` **Subtract**（减）`ActorYaw`，再用 **Wrap Degrees**（角度回绕）把它限定到 -180..180，接进 **X** | 动画图表 |

没有 **Wrap Degrees** 的话，身体面向 350°、看向 10° 时，读到的是 -340 而不是 20，会被钳到错误的那一边。

## 放进图表

在 `my_anim` 里，**Java Updates**（Java 更新）中选了 **Vanilla Player**（这样 `Speed` 和 `AimPitch` 会被写入）：

```mermaid
flowchart LR
    L["Blend Space: locomotion"] --> LB["Layered Blend Per Bone"]
    BA["播放 bow_aim_right"] --> AO["Aim Offset: bow_aim"]
    P["获取 AimPitch"] --> AO
    AO --> LB
    LB --> O(["Output Pose"])
```

1. 腿：`locomotion`，`Speed` 接进 **X**，接进一个 **Layered Blend Per Bone**（按骨骼分层混合）的 **Base**。
2. 手臂：一个播放 `bow_aim_right` 的 Sequence Player，接进 **Aim Offset** `bow_aim` 的 **Base**，`AimPitch` 接进 **X**。
3. Aim Offset 的 **Pose** 接进分层混合的 **Blend 0**（混合 0）。**Layer 0 Bones**（第 0 层骨骼）：`spine`，**Depth**（深度）0，这样整个上半身采用瞄准的姿势，腿继续走。
4. 分层混合接进 **Output Pose**（输出姿势）。在 **Preview Values**（预览值）里设 `AimPitch`，看弓跟着动。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/aim-offset-in-graph.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/aim-offset-in-graph.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/aim-offset-in-graph.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/aim-offset-in-graph.en.vtt" srclang="en" label="English">
</video>
<figcaption>上面的图表放在 <code>my_anim</code> 里，以 <code>Speed</code> 2 走路。<b>Preview Values</b> → <code>AimPitch</code> 依次输入 -60、-30、0、30、60 再回来：腿一直在走，手臂把弓上下拉动。</figcaption>
</figure>

| 为什么这样排 | |
| --- | --- |
| Aim Offset 在上半身的分支上 | 倾斜只加在弓的姿势所在的地方。如果放在分层混合之后，它会把倾斜加到上半身正在做的任何事上，不管有没有弓 |
| `bow_aim_right` 作为 Aim Offset 的基础 | 样本是从它量起的，所以 0 处的点正好给出这个姿势，向上和向下的副本从它转开 |

要只在玩家拉弓时才拉弓，就用 `UpperWeight` 驱动分层混合的 **Weight 0**（权重 0），并且只在 `UpperAction` 为 0（「拉弓瞄准，右手」）时取它：`Equal`（`UpperAction`, 0）接进一个 **Select**（选择）的 **Cond**（条件），`UpperWeight` 接进 **True**，0 接进 **False**，再把 **Select** 接进 **Weight 0**。分层混合的细节见 [Layered Blend Per Bone](../animation-blueprint/anim-graph/blending.md#按骨骼分层混合)。

## 不用叠加

六个弓的片段都是完整姿势，所以不用瞄准偏移也能用：把一只手的三个片段放进一个沿 `Pitch` 的普通单轴混合空间，在上半身的分支上用普通的 **Blend Space** 节点播放。内置玩家就是这么做的：它自己的混合空间 `bow_aim_right` 和 `bow_aim_left`（在资源面板的 **built-in**（内置）下；注意它们和片段同名）把完整姿势放在 -60、0 和 60，输入的是 `AimPitch`。

| 方式 | 适合 | 代价 |
| --- | --- | --- |
| 由完整姿势组成的普通混合空间 | 一种固定的姿态：站着或走着拉弓，上半身总是一样 | 每种要瞄准的姿态（潜行、骑乘）都要一套自己的姿势 |
| 由叠加片段组成的瞄准偏移 | 把同一个瞄准叠在任何上半身上：走路、潜行、骑乘、后坐 | 三个带叠加设置的可编辑副本 |

## 常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 角色缩成一团，或拉弓姿势叠了两遍 | 有样本不是叠加的，或者是从 **Skeleton reference pose** 量起的 | 把 **Additive** 设为 **Mesh space rotation**，**Base Pose** 设为水平姿势的 **Animation frame** |
| 瞄准的上下方向反了 | 样本放反了两端：向上看时俯仰是负的 | 向上副本放在 -60，向下副本放在 60 |
| 瞄准跟着脊椎摇摆 | 样本是 **Local space** 叠加 | 用 **Mesh space rotation** |
| 0 处的点不是单纯的基础姿势 | 水平副本不是从接进 **Base** 的那个片段量起的 | 所有样本都从接进 **Base** 的同一个片段量起 |
| 整个角色回到绑定姿势 | Aim Offset 没有 **Blend Space**：整个蓝图编译不过 | 选一个；图表下面的提示条会说明 |
| 没拿弓也在倾斜 | Aim Offset 放在了分层混合之后，或者它的 **Alpha** 一直是 1 | 把它放到上半身的分支上，或者驱动 **Alpha** |
