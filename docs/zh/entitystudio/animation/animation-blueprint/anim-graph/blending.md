# 混合、叠加和缓存姿势

[播放片段和混合空间](./playing-clips-and-blend-spaces.md)里的播放器产出姿势；这一页的节点把它们组合起来。它们按权重或选择混合两个或更多姿势，让一部分骨骼用和其他骨骼不同的姿势，把一个姿势的差值叠加到另一个上，以及在几个地方共用同一个分支。权重怎样在图表里传递，见[动画图表](./index.md#权重决定谁运行)。

| 节点 | 作用 | 用途 |
| --- | --- | --- |
| [Blend](#混合)（混合） | 按每帧由你驱动的权重混合 **A** 和 **B** | 渐变：疲惫的行走和精神的行走 |
| [Blend Poses by Bool](#按布尔混合姿势)（按布尔混合姿势） | 在两个姿势中选一个，按它自己的时间淡入 | 拿没拿武器，在不在水里 |
| [Blend Poses by Int](#按整数混合姿势)（按整数混合姿势） | 按一个数字在几个姿势中选一个 | 姿态、移动模式 |
| [Layered Blend Per Bone](#按骨骼分层混合)（按骨骼分层混合） | 让一部分骨骼用另一个姿势 | 上半身做和腿不一样的事 |
| [Apply Additive](#应用叠加)（应用叠加） | 把一个差值叠加到姿势上 | 呼吸、倾斜、后坐 |
| [Apply Mesh Space Additive](#应用网格体空间叠加)（应用网格体空间叠加） | 同上，但在角色自己的坐标系里 | 瞄准姿势 |
| [Make Dynamic Additive](#构建动态叠加)（构建动态叠加） | 在游戏运行时用两个姿势做出差值 | 没有片段带着的差值 |
| [Save / Use Cached Pose](#缓存姿势)（保存 / 使用缓存姿势） | 把一个分支算一次，在几个地方读取 | 一个运动动画喂给两个输入 |
| [Pose Snapshot](#姿势快照)（姿势快照） | 脚本按名字存下的姿势 | 从布娃娃倒下的地方站起来 |

按速度或方向排布的片段用[混合空间](./playing-clips-and-blend-spaces.md#混合空间)混合；带有何时切换规则的几个阶段，用[状态机](./state-machines.md)。

## 混合姿势

### 混合

混合两个姿势：**Alpha** 为 0 是全部 **A**，为 1 是全部 **B**，为 0.3 是 70% A 加 30% B。它是混合器，不是开关：alpha 每帧都由你决定，可以一直停在 0.3。

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **A**、**B** | Pose | | 两个姿势 |
| **Alpha** | Float | 0 | 偏向 **B** 多少。换成别的 **Alpha Input Type**（Alpha 输入类型）时，它会变成 **Enabled**（启用；Bool，开），或者消失 |
| **Always Update Children**（总是更新子节点） | Bool | 关 | 只在这个设置做成引脚时才有 |
| **Pose**（输出） | Pose | | 混合结果 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Settings**（设置）› **Alpha Input Type** | **Float Value**（浮点值） | 由什么驱动 alpha：**Alpha** 引脚；淡入淡出的开关，即 **Bool Value**（布尔值）；或正在播放的片段的一条曲线，即 **Anim Curve Value**（动画曲线值）。每种都有自己的几行，见 [Alpha](./index.md#alpha) |
| **Option**（选项）› **Reset Child On Activation**（激活时重置子节点） | 关 | 从零权重回来的一侧从头开始，而不是从停下的地方接着播 |
| **Option** › **Always Update Children** | 关 | 没有权重的一侧在看不见的地方继续播放，所以回来时正好在它本该在的位置。可以做成引脚 |

| Alpha | **A** | **B** |
| --- | --- | --- |
| 0 | 按 Blend 的全部权重更新 | 不更新：它的时间冻结 |
| 中间值 | 按它的份额，1 − alpha | 按它的份额，alpha |
| 1 | 不更新 | 按全部权重 |

不管连进来的是什么，alpha 都限制在 0 到 1 之间。

::: tip 把速度接进 Blend
要按 `Speed`（0 到 6）而不是 0 到 1 的数来混合，就打开 **Alpha Scale Bias Clamp**（Alpha 缩放偏差钳制）下的 **Map Range**（映射范围）：见[浮点值](./index.md#浮点值)下的提示。
:::

::: warning
- 用 Blend 混合的两个行走循环会渐渐错开步调，看起来像瘸了腿。把两个播放器放进同一个[同步组](./playing-clips-and-blend-spaces.md#同步组与标记)，或者改用[混合空间](./playing-clips-and-blend-spaces.md#混合空间)。
- 开着 **Always Update Children** 时，藏起来的一侧仍算在播放一点点：它的片段的通知可能会触发。
:::

### 按布尔混合姿势

按一个真或假在两个姿势之间选择，并在它自己的混合时间里淡入到选中的那个。

<figure>
<img src="/assets/entitystudio/animation/blend-by-bool.webp" alt="选中的 Blend Poses by Bool 节点，带着它的混合时间、Blend Type 和 Option 分组">
<figcaption>选中的 <b>Blend Poses by Bool</b>。</figcaption>
</figure>

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **True Blend Time**（真时混合时间） | Float | 0.1 | 淡入到 **True**（真）用的秒数 |
| **False Blend Time**（假时混合时间） | Float | 0.1 | 淡入到 **False**（假）用的秒数 |
| **True**、**False** | Pose | | 两个姿势 |
| **Active**（激活） | Bool | 关 | 显示哪一个 |
| **Pose**（输出） | Pose | | 淡入淡出后的结果 |

两个混合时间一开始就是引脚：给它们连线，或者直接在引脚里输入数值。在检视面板里关掉混合时间的 **Pin**（引脚）开关，它就变回普通设置。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Blend Type**（混合类型）› **Blend Type** | **Hermite Cubic**（埃尔米特三次） | 淡入淡出的形状：列表见[混合模式](./state-machines.md#混合模式)。**Custom**（自定义）沿下面的曲线走 |
| **Blend Type** › **Custom Blend Curve**（自定义混合曲线） | 直线 | **Custom** 淡入淡出沿着的形状：从左到右是淡入淡出的进度，从下到上是选中姿势的权重。编辑方法和其他曲线字段一样，见[编辑曲线字段](../../clips/curves.md#编辑曲线字段)和[自定义曲线](./state-machines.md#自定义曲线) |
| **Blend Type** › **Blend Profile**（混合配置） | (none) | 骨架上的一个混合配置，让一部分骨骼比其他骨骼淡入得快。见[混合配置](#混合配置) |
| **Blend Type** › **Separate Profile For False**（false 用单独的混合配置） | 关 | 淡入到 **False** 时用它自己的配置，**Blend Profile** 仍用于淡入到 **True** |
| **Blend Type** › **Blend Profile For False**（false 混合配置） | (none) | 淡入到 **False** 时用的配置。只在上一行开着时才读；不管开没开都会显示 |
| **Option**（选项）› **Child Update Mode**（子节点更新模式） | **Default**（默认） | 没显示的姿势做什么，见[子节点更新模式](#子节点更新模式) |

### 按整数混合姿势

同样的东西，只是由一个数字在几个姿势之间选。

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Blend Time 0** … **N**（混合时间 0 … N） | Float | 每个 0.1 | 淡入到各个姿势用的秒数。一开始就是引脚 |
| **Pose 0** … **N**（姿势 0 … N） | Pose | | 各个姿势 |
| **Index**（索引） | Int | 0 | 显示哪个姿势。小于 0 时用姿势 0；超过最后一个时用最后一个。小数部分会被舍去 |
| **Pose**（输出） | Pose | | 淡入淡出后的结果 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Pose Count**（姿势数量） | 2 | 有几个姿势，1 到 32。引脚跟着变 |
| **Blend Time 0** … **N** | 0.1 | 没做成引脚时，和引脚一样 |
| **Blend Type**、**Custom Blend Curve**、**Blend Profile** | **Hermite Cubic**、直线、(none) | 和 [Blend Poses by Bool](#按布尔混合姿势) 上一样 |
| **Option** › **Child Update Mode** | **Default** | 没显示的姿势做什么 |

例子：一个 Int 变量 `Mode` 选择实体怎么移动。**Pose Count** 设为 3：**Pose 0** 是混合空间 `locomotion`，**Pose 1** 是 `swim_forward`，**Pose 2** 是 `fly_hover`，**Blend Time 1** 设为 0.4，让入水比其他切换慢。内置玩家也是这样搭的，只是规模大得多：它的 `Base` 变量在 23 个姿势中选择，见[Java 更新](../java-updates.md#base)。

### 混合列表怎样淡入淡出

按布尔混合姿势和按整数混合姿势（即**混合列表**）淡入淡出的方式一样：

| 方面 | 行为 |
| --- | --- |
| 它会记住 | 每个姿势都有自己的权重，选中的那个向 1 靠近，其余的向 0 靠近。切换是淡入淡出，不是硬切 |
| 淡入淡出到一半又被选中 | 从它当前所在处开始淡入淡出。一次淡入淡出还没结束又换了，就会有三个或更多姿势同时淡入淡出，各自从当前所在处开始 |
| 淡入淡出的时间 | 选中姿势的混合时间，按它还要走多远来缩放：从零权重开始就用全部时间；从一半开始就用一半 |
| 第一次选择 | 直接切过去：之前没有可以淡出的东西 |
| 混合时间为 0 | 硬切。小于 0 按 0 算 |
| 零权重的姿势 | 完全不计算 |

#### 子节点更新模式

| **Child Update Mode** | 没显示的姿势 | 用途 |
| --- | --- | --- |
| **Default** | 停下，回来时从停下的地方接着播 | 大多数情况 |
| **Reset Child On Activate**（激活时重置子节点） | 在零权重时被选中，就从头开始 | 应该总是从头开始的姿势：拔武器、着地、受击反应。内置玩家的混合列表都用它 |
| **Always Tick Children**（始终每 tick 更新子节点） | 在看不见的地方继续播放 | 藏起来时也必须跟时间保持同步的循环 |

::: warning
在 **Always Tick Children** 下，没显示的姿势仍算在播放一点点：它的片段的通知可能会触发。
:::

#### 混合配置

**混合配置**是骨架上的一张表，给一部分骨骼它们自己的速度：腿比手臂先到位。**Blend Profile** 行列出预览骨架上为淡入淡出做的配置，即 **Time Factor**（时间系数）和 **Weight Factor**（权重系数）两种，数字的含义见[混合配置](./state-machines.md#混合配置)；也可以从 **Skeleton**（骨架）标签把一个配置拖到这一行上。**Blend Mask**（混合遮罩）配置在这里既不列出也不接受：它是给[按骨骼分层混合](#混合遮罩)用的。

用的是被选中那个姿势的配置，每次选择时决定：**Blend Profile For False** 就是这样让淡入到 **False** 有自己的配置。配置在骨架编辑器里做。

### 用哪个

| 你有 | 用 |
| --- | --- |
| 一个应该连续混合的数字 | **Blend** |
| 一个应该在一段时间内淡入淡出的是 / 否 | **Blend Poses by Bool** |
| 在几个姿势中选一个 | **Blend Poses by Int** |
| 按速度或方向排布的片段 | **Blend Space**（混合空间） |
| 带有何时切换规则的几个阶段：起跳、空中、着地 | [状态机](./state-machines.md) |

## 按骨骼分层混合

按每根骨骼不同的权重混合姿势：腿继续走，手臂或脊柱做别的事，比如 `es_player.glb` 里的 `hold_right`。

<figure>
<img src="/assets/entitystudio/animation/layered-blend.webp" alt="选中的 Layered Blend Per Bone 节点：检视面板里的 Layer 0 Bones 和 Branch Filter">
<figcaption>选中的 <b>Layered Blend Per Bone</b>：<b>Layer 0 Bones</b>（层 0 骨骼）和 <b>Branch Filter</b>（分支过滤器）模式。</figcaption>
</figure>

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Base**（基础） | Pose | | 其他一切都回落到的姿势 |
| **Blend N**（混合 N） | Pose | | 第 N 层的骨骼采用的姿势 |
| **Weight N**（权重 N） | Float | 1 | 第 N 层占多少，0 到 1，作用于它的所有骨骼。限制在 0 到 1 之间 |
| **Pose**（输出） | Pose | | 结果 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Layers**（层） | 一层 | 各层，每层一行：**+** 添加一层（以及一对 **Blend N** / **Weight N**），**−** 移除选中的那一层，拖动一行的把手可以调整顺序。连线跟着各自的层走。1 到 8 层；最后一层不能移除 |
| **Blend Mode**（混合模式） | **Branch Filter** | **Branch Filter**：每层在节点上列出骨骼。**Blend Mask**：每层指定骨架上的一个混合遮罩 |
| **Curve Blend Option**（曲线混合方式） | **Override**（覆盖） | 基础和各层播放的曲线怎么合在一起。**Override**：播放某条曲线的层把它设成自己的值，有几层都播时最后一层说了算；没有层播放的曲线保留基础的。**Do Not Override**（不覆盖）：基础的曲线保留，层只补上它之前谁都没播的曲线。**Blend By Weight**（按权重混合）：基础加上每层乘它的权重，所以两边都播的曲线会相加。**Normalize By Weight**（按权重归一化）：同上，再除以权重之和。**Use Base Pose**（使用基础姿势）：只用基础的曲线。**Use Max Value**（取最大值）/ **Use Min Value**（取最小值）：取它们播放的最大 / 最小值。经 **Use Cached Pose**（使用缓存姿势）或 **Linked Anim Layer**（链接动画层）进来的曲线不在这里合并：它已经算过一次了 |

切换 **Blend Mode** 时，骨骼列表和遮罩都会保留，所以改主意不会丢东西。每层的那一行只显示当前模式要读的内容。

### 分支过滤器

在 **Branch Filter** 模式下，每层是一个列表 **Layer N Bones**，每根骨骼一行：

| 行里的字段 | 是什么 |
| --- | --- |
| **Bone**（骨骼） | 骨架上的一根骨骼。输入它的名字，或者从 **Skeleton** 标签把一根骨骼拖到这一行上（替换它），或拖到这一层的标题上（添加一行）。预览骨架上没有的名字会变红 |
| **Depth**（深度） | 这根骨骼和它下面的一切怎样加入，-1 到 64。新行从 0 开始 |

| **Depth** | 这根骨骼 | 它的子骨骼 | 它的孙骨骼 | 更下面 |
| --- | --- | --- | --- | --- |
| `0` 或 `1` | 全部 | 全部 | 全部 | 全部 |
| `2` | 1/2 | 全部 | 全部 | 全部 |
| `3` | 1/3 | 2/3 | 全部 | 全部 |
| `-1` | 重新排除 | 排除 | 排除 | 排除 |

各行**从上到下**应用，每一行都在上面几行的结果上累加，并限制在 0 到 1 之间。所以顺序很重要：

| 行 | 结果 |
| --- | --- |
| `spine` 0，然后 `neck` -1 | 不含头部的上半身 |
| `neck` -1，然后 `spine` 0 | 整个上半身，包括头部：排除在先，后面的加入又把头部放了回来 |

把排除行放在它要切掉的那一行后面。拖动一行的把手可以调整顺序。

`es_player` 的骨架，供参考：

```mermaid
flowchart LR
    R["root"] --> H["hips"]
    H --> S["spine"]
    S --> C["chest"]
    C --> N["neck、head"]
    C --> AL["shoulder_l 到 grip_l"]
    C --> AR["shoulder_r 到 grip_r"]
    C --> K["wing_l、wing_r"]
    H --> L["upper_leg_l、_r 到 foot"]
```

### 混合遮罩

在 **Blend Mask** 模式下，每层指定一个**混合遮罩**：骨架上一个设成 **Blend Mask** 模式、每根骨骼带一个权重的混合配置。遮罩没列出的骨骼得到 0。

| 用 | 什么时候 |
| --- | --- |
| 分支过滤器 | 一次性的，只在这个节点上 |
| 混合遮罩 | 在几个地方用同一组骨骼，或者权重不是简单的渐变：手臂 0.6，手 1 |

在这一层的 **Layer N Mask**（层 N 遮罩）行选遮罩，或者从 **Skeleton** 标签把它拖到这一行上。这里只列出、也只接受遮罩：过渡配置放在这里，会让它没列出的每根骨骼都得到全部权重，替换掉整个骨架。遮罩在骨架编辑器里做，见[骨架](../../../assets-and-import/model-assets.md#骨架)。

### 各层怎样合并

```mermaid
flowchart LR
    B["Base"] --> L0["层 0"]
    L0 --> L1["层 1"]
    L1 --> O(["Pose"])
```

1. 结果从 **Base** 开始。
2. 各层按顺序，以每根骨骼的权重 × **Weight N** 接管自己的骨骼。两层重叠的地方，后面的层说了算。
3. 每根骨骼都相对于它的父骨骼混合：分层的上半身跟着下面髋部正在做的动作走。这个节点上没有在角色自己的坐标系里混合的选项。

| 更新时的权重 | |
| --- | --- |
| **Base** | 节点的全部权重，即使各层盖住了每一根骨骼：它的通知会触发，曲线也全额计入，除非被层的曲线取代（见 **Curve Blend Option**） |
| 第 N 层 | **Weight N**，而不是看它盖住了多少骨骼。低于 0.0001 时完全不更新 |

::: warning
图表下方的提示栏会对没有骨骼或没有遮罩的层发出警告（`layer has no effect`），并按层列出骨架上没有的骨骼或遮罩。
:::

### 例子：边走边拿着物品

```mermaid
flowchart LR
    W["Blend Space: locomotion"] --> X["Layered Blend Per Bone"]
    H["Play hold_right"] --> X
    X --> O(["Output Pose"])
```

`locomotion` 接 **Base**，`hold_right` 接 **Blend 0**。**Layer 0 Bones** 决定的是：

| Layer 0 Bones | 结果 |
| --- | --- |
| `shoulder_r`，Depth 0 | 只有右臂拿着；腿、身体和左臂在走 |
| `spine`，Depth 2 | 整个上半身采用 `hold_right`：`spine` 上一半，从 `chest` 往上全部 |
| `spine` Depth 0，然后 `neck` Depth -1 | 上半身，但头部保留行走本身的动作 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/layered-blend-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/layered-blend-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/layered-blend-hold.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/layered-blend-hold.en.vtt" srclang="en" label="English">
</video>
<figcaption>预览以 <code>Speed</code> 2 行走时，在图表检视面板里节点的 <b>Layer 0 Bones</b> 中依次输入表格里的三行。第二个骨骼行来自第一行下面的 <b>+</b>。</figcaption>
</figure>

要只在拿着东西时才抬起手臂，就用一个 Bool `HoldingItem` 通过 **Select**（选择）驱动 **Weight 0**：**True** 为 1，**False** 为 0；或者在 **Blend 0** 分支上放一个 **Blend Poses by Bool**，按时间淡入淡出。只应该动上半身的蒙太奇，要在 **Blend 0** 分支上再放一个 **Slot**（槽位）：见[槽位和组](../../montages/slots-and-groups.md)。

## 叠加动画

**叠加**姿势存的不是姿势，而是差值，比如「向左倾斜 10°」或「吸气」。把它叠加到任何姿势上，都会让那个姿势移动同样的量。它的「什么都没有」就是不旋转、不移动，所以 alpha 为 0 的叠加，或空着的 **Additive**（叠加）引脚，什么都不改变。

叠加姿势来自打开了 **Additive** 设置的片段（怎么做，以及每种 **Base Pose**（基础姿势）的含义：[叠加片段](../../clips/additive.md)），或者来自 [Make Dynamic Additive](#构建动态叠加) 节点。

| 喂给 **Additive** 引脚的 | 结果 |
| --- | --- |
| 播放叠加片段的序列播放器 | 那个片段的差值，随片段播放而变化 |
| 采样都是叠加的混合空间 | 混合后的差值 |
| Make Dynamic Additive | 由两个姿势做出的差值 |

### 应用叠加

把叠加姿势加到基础姿势上，每根骨骼都相对于它的父骨骼。

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Base** | Pose | | 被叠加的姿势 |
| **Additive** | Pose | | **Local space**（局部空间）类的差值 |
| **Alpha** | Float | 1 | 用多少差值，0 到 1。限制在 0 到 1 之间 |
| **Pose**（输出） | Pose | | 结果 |

| 分支 | 更新时的权重 |
| --- | --- |
| **Base** | 节点的全部权重：它就是姿势本身，不是姿势的一份 |
| **Additive** | 节点的权重 × **Alpha**。低于 0.0001 时不更新：它的时间冻结，已经淡出的后坐不花任何开销 |

**Alpha** 默认是 1，不像 Blend 默认是 0：alpha 上什么都没连的叠加，本意就是开着的。

::: warning 淡出的一次性动作会接着播，而不是重新开始
**Alpha** 为 0 时，叠加分支冻结在原处。提高 alpha 带回来的一次性动作（畏缩、后坐）会从停下的地方接着播，常常就是它的最后一帧。要每次都从头播的一次性动作，就把它作为叠加蒙太奇来播：见[叠加和动态蒙太奇](../../montages/additive-and-dynamic.md)。
:::

### 应用网格体空间叠加

引脚和规则都一样，只是差值在角色自己的坐标系里叠加，而不是在每根骨骼的父骨骼坐标系里。叠加必须一直指向某处、不管下面的身体在做什么时，就用它：瞄准会保持在目标上，而局部空间的版本会被脊柱带着转开。它的叠加必须是 **Mesh space rotation**（网格体空间旋转）类的。

**Aim Offset**（瞄准偏移）节点就是一个连进这种节点的混合空间：见[瞄准偏移](../../blend-spaces/aim-offsets.md)。

### 构建动态叠加

在游戏运行时用两个普通姿势做出叠加：**Source** 减 **Base**。用于没有片段能带着的差值，因为其中一边是角色此刻正在做的动作。

| 引脚 | 类型 | 是什么 |
| --- | --- | --- |
| **Base** | Pose | 作为起点去量的姿势 |
| **Source**（源） | Pose | 你想要的姿势 |
| **Additive**（输出） | Pose | 差值：把它连到应用节点的 **Additive** 引脚上 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Mesh Space**（网格体空间） | 关 | 关：**Local space** 类差值，给 **Apply Additive** 用。开：**Mesh space rotation** 类差值，给 **Apply Mesh Space Additive** 用 |

两个输入都按节点的全部权重更新：哪个都不是结果的一份，它们是拿来比较的两样东西。所以两个都会触发通知，也都会加上曲线。

### 例子：走路时叠上呼吸

`idle` 在呼吸。它相对于自己第一帧的差值只有这个动作，不含底下的站立姿势，所以可以叠在任何别的姿势上。有两种做法：

| 用叠加片段 | 用 Make Dynamic Additive |
| --- | --- |
| 给 `idle` 做一个可编辑副本 `idle_breath`。**Additive** 设为 **Local space**，**Base Pose** 设为 **Frame of this animation**（本动画的帧），**Base Frame**（基础帧）设为 0。用一个序列播放器播放它，接到 **Additive** | **Source**：一个播放 `idle` 的序列播放器。**Base**：另一个播放 `idle` 的，**Play Rate**（播放速率）为 0，让它停在第一帧。把输出的 **Additive** 连到应用节点 |
| 多一个资产；每帧不多算什么 | 不用额外资产；每帧要算两个播放器 |

```mermaid
flowchart LR
    L["Blend Space: locomotion"] --> A["Apply Additive"]
    S["Play idle"] --> D["Make Dynamic Additive"]
    Z["Play idle，速率 0"] --> D
    D --> A
    A --> O(["Output Pose"])
```

不管哪种做法，`locomotion` 都接到 **Apply Additive** 的 **Base**，**Alpha** 设为 0.5，就在行走上叠加半个呼吸。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/additive-breathing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/additive-breathing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/additive-breathing.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/additive-breathing.en.vtt" srclang="en" label="English">
</video>
<figcaption>Make Dynamic Additive 的版本，以 <code>Speed</code> 2 行走，从侧面看。Apply Additive 的 <b>Alpha</b> 依次输入 0、0.5、1：上半身在步伐之上带出 <code>idle</code> 缓慢的起伏。</figcaption>
</figure>

::: warning 叠加种类弄混了
蓝图放到实体上时，ES 会检查喂给 **Additive** 引脚的一切（片段、混合空间的采样、Make Dynamic Additive 的 **Mesh Space**），它不是叠加的、或不是应用节点要的那一类时，就在游戏日志里写一条警告。这些消息和各自的含义：[种类对不上时](../../clips/additive.md#类型对不上时)。运行时通过变量选的片段和混合空间不检查。
:::

## 缓存姿势

**Save Cached Pose**（保存缓存姿势）每帧把一个分支算一次，以一个名字存起来；**Use Cached Pose**（使用缓存姿势）把它读回来，要读几次都行。这是在几个地方用同一个分支的唯一办法：一个姿势输出只能喂给一个输入。

| 节点 | 引脚 | 设置 | 标题 |
| --- | --- | --- | --- |
| **Save Cached Pose** | **Pose** 输入。没有输出：它独立存在 | **Cache Name**（缓存名称），默认 `Cache` | `Save Cached Pose: Locomotion` |
| **Use Cached Pose** | **Pose** 输出 | **Cache Name**：要读的名字，默认 `Cache` | `Use Cached Pose: Locomotion` |

```mermaid
flowchart LR
    SM["Locomotion 状态机"] --> SV["Save Cached Pose"]
    U1["Use Cached Pose"] --> LB["Layered Blend Per Bone"]
    U2["Use Cached Pose"] --> BL["Blend"]
    H["Play hold_right"] --> BL
    BL --> LB
```

这里一个运动状态机同时喂给腿（分层混合的 **Base**）和上半身的一半（和 `hold_right` 一起进一个 **Blend**，再接到 **Blend 0**）。没有缓存的话，就得把它搭两遍，成为两个状态机，各有各的状态和播放头，还会渐渐错开。

| 怎么运行 | |
| --- | --- |
| 更新 | 每帧一次，在图表其他部分之前，按上一帧它所有读取者中最大的权重 |
| 计算 | 每帧一次，在第一个读取者要它的时候 |
| 通知、曲线、根运动 | 按那个最大权重算一次，不管有多少读取者 |
| 上一帧没人读的缓存 | 这一帧不更新：读取者出现时（它的状态被进入），缓存的分支显示它停下的地方，从下一帧起才开始动 |

| 作用范围 | |
| --- | --- |
| 一个名字只在保存它的图表里可见 | 主动画图表、某个状态的图表，或某个层的图表。状态里的 Use Cached Pose 读不到主动画图表里保存的缓存 |
| 在动画层里 | 缓存的分支不能包含层的 **Input Pose**（输入姿势） |

::: warning
- `Save Cached Pose has no name`：**Cache Name** 是空的。
- `duplicate cached pose name: '…'`：同一个图表里有两个同名的 Save Cached Pose 节点。
- `unknown cached pose: '…'`：这个图表里没有这个名字的 Save Cached Pose。名字必须完全一致。
- `cached pose cycle through '…'`：缓存直接或通过另一个缓存读取了它自己。
:::

## 姿势快照

**Pose Snapshot**（姿势快照）给出游戏运行时以一个名字存下的姿势：身体作为布娃娃躺下后站起来时，就是从它混合出去的。

| 引脚 | 类型 | 是什么 |
| --- | --- | --- |
| **Pose**（输出） | Pose | 存下的姿势 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Snapshot Name**（快照名称） | 空 | 姿势存下时用的名字。节点以它为标题：`Pose Snapshot: GetUp` |

姿势由脚本在动画蓝图组件上调用 **Save Pose Snapshot**（保存姿势快照）并给一个名字来保存（见[脚本函数](../component.md#其他)）：

| | |
| --- | --- |
| 存下什么 | 那一刻画出来的姿势，包括物理 |
| 用同一个名字再存一次 | 替换掉原来的 |
| 没存过的名字 | 节点给出绑定姿势 |

从布娃娃站起来：物理放手时，脚本用 `GetUp` 调用 **Save Pose Snapshot**。然后图表在一个单独的状态里显示 **Pose Snapshot: GetUp**，再从它交叉淡化到起身片段，让身体从躺着的地方起来。布娃娃本身在物理一章里讲。

<!-- check: link the Physics chapter's ragdoll page once it exists -->

## 瞄准偏移

让上半身朝角色看的方向倾斜，有单独一页：[瞄准偏移](../../blend-spaces/aim-offsets.md)。

## 动画层

图表里留给另一个蓝图来填的空位（不改角色的图表就把武器的上半身换进去）有单独一页：[动画层](../layers.md)。

## 下一步

- [状态机](./state-machines.md)：按规则在姿势之间切换。
- [骨骼控制](./skeletal-controls.md)：混合之后调整单根骨骼。
