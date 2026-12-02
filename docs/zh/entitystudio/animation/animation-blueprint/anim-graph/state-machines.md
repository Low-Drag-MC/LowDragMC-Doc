# 状态机

**状态机**把动画分成几个**状态**（站着、移动、跳跃），并规定什么时候从一个状态去另一个。只有当前状态在播放，切换时短暂的交叉淡化除外。这一页讲状态机本身、它的状态、每个过渡设置、规则、退出时间、过渡重叠时会发生什么，以及两个完整的例子。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/state-machine.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/state-machine.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/state-machine.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/state-machine.en.vtt" srclang="en" label="English">
</video>
</figure>

```mermaid
flowchart LR
    En(["Entry"]) --> I["Idle"]
    I --> M["Move"]
    M --> I
```

| 部分 | 是什么 |
| --- | --- |
| **State**（状态） | 它自己的一个小动画图表，通常是一个片段或一个混合空间，结尾是它自己的 **Output Pose**（输出姿势） |
| **Transition**（过渡） | 从一个状态指向另一个状态的箭头，带一条**规则**和一些设置：什么时候可以触发，交叉淡化是什么样 |
| **Entry**（入口） | 状态机从哪开始：它指向的状态就是第一个状态 |

## 状态机节点

在动画图表上右键 → **Add State Machine**（添加状态机）。节点名叫 `State Machine`；它有一个输出 **Pose**（姿势）：当前状态的姿势，或状态之间的交叉淡化。双击进入内部。

| 检视面板的行 | 是什么 |
| --- | --- |
| **Name**（名称） | 状态机的名字，显示在节点上和图表顶部的路径里 |
| **Color**（颜色）、**Min Width**（最小宽度） | 节点在动画图表里的样子 |

图表顶部的路径显示你在哪：主动画图表、状态机、状态。点路径里的一段就能回到上层。

状态的图表就是普通的动画图表，所以一个状态里可以再放一个状态机：一个「Ground」状态，里面有自己的 Idle、Walk 和 Turn。位于零权重分支上的状态机不更新：它停在原来的状态里，直到分支回来。

## 状态

### 添加、连接、删除

在状态机内部，图表是方框和箭头：

| 想要 | 做法 |
| --- | --- |
| 添加状态 | 在空白处右键 → **Add State**（添加状态）。它名叫 `State`，还什么都不播 |
| 添加一个会播东西的状态 | 从资源面板把片段或混合空间拖到状态机上：得到一个以它命名、已经在播放它的状态 |
| 设置起点 | 从 **Entry** 的边框拖到一个状态上。再拖一次就是移动起点 |
| 添加过渡 | 从一个状态深色的外框（鼠标放上去会亮绿色）拖到另一个状态 |
| 移动状态 | 拖它颜色较浅的内部 |
| 打开状态 | 双击它：里面是它的动画图表 |
| 选中状态或过渡 | 点它：它的设置显示在图表的 **Inspector**（检视面板）里 |
| 打开过渡的规则 | 双击它的圆形标记，或右键它 → **Edit Transition Rule**（编辑过渡规则） |
| 重命名状态 | 右键它 → **Rename State**（重命名状态），或改它的 **Name** 行 |
| 删除 | 右键状态 → **Delete State**（删除状态），它的过渡会一起删掉；或右键标记 → **Delete Transition**（删除过渡） |

状态不能有指向自己的过渡，也没有东西能指向 **Entry**。两个状态之间不管有几个过渡，都共用一条线；每个过渡是这条线上的一个圆形标记，指向它去的方向，两个方向的标记分在线的两侧。

### 状态设置

选中一个状态：

| 行 | 默认 | 是什么 |
| --- | --- | --- |
| **Name** | `State` | 状态的名字：显示在方框上、调试器里和 **F3+E** 上 |
| **Color** | | 设过之后填满状态框；没设，框保持灰色。每个状态都画成同样大小 |
| **Notifies**（通知）› **Entered Notify**（进入通知） | 空 | 状态机进入这个状态时触发的通知名 |
| **Notifies** › **Left Notify**（离开通知） | 空 | 状态机离开这个状态去另一个状态时触发 |
| **Notifies** › **Fully Blended Notify**（完全混入通知） | 空 | 进入这个状态的交叉淡化结束时触发 |

### 状态通知

每个通知是一个名字，送到事件图表的 **On Animation Notify**（动画通知时），和片段上的通知一样（见[通知](../../clips/notifies.md)）。不要通知就把那一行留空。

| 通知 | 何时触发 | 说明 |
| --- | --- | --- |
| **Entered Notify** | 采用进入这个状态的过渡时，在那个过渡的 **Start Notify**（开始通知）之前 | 状态机起始的那个状态也会触发，在它的第一次更新时 |
| **Left Notify** | 采用离开的过渡时，就在下一个状态的 **Entered Notify** 之前 | 这个状态还在淡出 |
| **Fully Blended Notify** | 进入这个状态的交叉淡化结束时，就在过渡的 **End Notify**（结束通知）之后。0 秒的过渡会立刻触发 | 起始状态从不触发，因为它不是淡入进来的 |

在 Land 的 **Entered Notify** 上播着地声；用 **Fully Blended Notify** 在滑铲完全接管之后开始扬尘特效。

### 入口

**Entry** 是随状态机一起建好的一个药丸形小块；它不能添加，也不能删除。它唯一的箭头说明状态机每次开始时从哪个状态开始：蓝图开始时，以及状态机所在的分支被重置时。

::: warning 新状态机在 Entry 指向某处之前会让蓝图停下
在 **Entry** 连到一个状态之前，图表下方的提示栏显示错误 `Entry is not connected to a state`，蓝图不播放。在下面的例子里，从第 1 步到第 4 步都是这样。
:::

## 过渡

过渡规定状态机**什么时候**可以离开一个状态（它的规则和退出时间），以及**怎么**离开（交叉淡化）。点它的标记来设置：

<figure>
<img src="/assets/entitystudio/animation/transition-settings.webp" alt="一个过渡的设置：Blend Duration、Has Exit Time、Blend Mode、Priority、Rules 和 Notifies">
<figcaption>一个过渡的设置。</figcaption>
</figure>

### 过渡设置

面板以两个状态为标题：`Idle → Move`。

| 设置 | 默认 | 作用 | 用途 / 坑 |
| --- | --- | --- | --- |
| **Blend Duration**（混合时长） | 0.2 | 交叉淡化用的秒数。0 是硬切 | 反应用短的（0.1），回到待机用长一点的（0.3） |
| **Has Exit Time**（有退出时间） | 关 | 还要求源状态的动画走过 **Exit Time** | 「挥完之后才行」，而不是挥到一半。见[退出时间](#退出时间) |
| **Exit Time**（退出时间） | 0.9 | 退出点在源动画的什么位置，0 到 1 | 只在 **Has Exit Time** 开着时读取 |
| **Blend Mode**（混合模式） | **Hermite Cubic**（埃尔米特三次） | 交叉淡化的形状，见[混合模式](#混合模式) | **Custom**（自定义）会在下面加一行 **Blend Curve**（混合曲线） |
| **Blend Profile**（混合配置） | (none) | 让一部分骨骼比其他骨骼过渡得快，见[混合配置](#混合配置) | |
| **Priority**（优先级） | 0 | 一个状态的几个出口过渡在同一帧都能触发时，先试数字**最小**的 | 见[优先级](#优先级) |
| **Rules**（规则）› **Disabled**（禁用） | 关 | 不删除过渡，只把它关掉 | 画成灰色 |
| **Rules** › **Min Time Before Re-entry**（重新进入前的最短时间） | -1（关） | 目标状态上次进入后，必须过多少秒才能采用这个过渡 | 防止两个状态每帧来回互换 |
| **Notifies** › **Start Notify** | 空 | 采用这个过渡时触发的通知名 | |
| **Notifies** › **End Notify** | 空 | 它的交叉淡化结束时触发 | 如果另一个过渡先插进来就不触发 |
| **Notifies** › **Interrupt Notify**（打断通知） | 空 | 这个交叉淡化还在进行时采用了另一个过渡，就触发 | |

新建的过渡没有规则，**Has Exit Time** 也是关的，所以它永远不会触发；提示栏会一直这样说（`transition has no rule and no exit time: it will never fire`），直到你给它规则或退出时间之一。

### 混合模式

交叉淡化的形状：目标状态的份额在 **Blend Duration** 内怎样从 0 长到 1。下拉列表把每种形状画成一条小曲线。按布尔和按整数混合姿势上的 **Blend Type**（混合类型），以及开关驱动的 alpha 的 **Blend Option**（混合选项），都是同一个列表。

| Blend Mode | 形状 |
| --- | --- |
| **Linear**（线性） | 一条直线：均匀的交叉淡化 |
| **Cubic**（三次） | 缓入缓出；和 Hermite Cubic 是同一条曲线 |
| **Hermite Cubic** | 默认。缓入缓出：开始时柔和，中间最快，结束时柔和地停住 |
| **Sinusoidal**（正弦） | 半个正弦波：缓入缓出，和 Hermite Cubic 非常接近 |
| **Quadratic In Out**（二次缓入缓出） | 缓入缓出（2 次方） |
| **Cubic In Out**（三次缓入缓出） | 缓入缓出（3 次方）：两端比 2 次方更慢，中间更快 |
| **Quartic In Out**（四次缓入缓出） | 4 次方：更强 |
| **Quintic In Out**（五次缓入缓出） | 5 次方，最强：开始附近停住，中间很快换过去，结束附近停住 |
| **Circular In**（圆形缓入） | 开始慢、逐渐加快，到最后非常急 |
| **Circular Out**（圆形缓出） | 一下子就进来，然后慢慢停下 |
| **Circular In Out**（圆形缓入缓出） | 前半段圆形缓入，后半段圆形缓出 |
| **Exponential In**（指数缓入） | 一开始几乎没有，到最后才冲进来 |
| **Exponential Out**（指数缓出） | 一下子冲进来，然后慢慢挪到终点 |
| **Exponential In Out**（指数缓入缓出） | 停住，从中间冲过去，停住 |
| **Custom** | 沿你画的 **Blend Curve** 走 |

::: tip
**Exponential Out** 适合反应（受击马上显示出来）；**Exponential In** 适合只应在最后才让位的姿势。大多数过渡用默认就好。
:::

#### 自定义曲线

选 **Custom** 时，**Blend Mode** 下面会出现一行 **Blend Curve**。从左到右是交叉淡化的进度，从下到上是目标状态显示多少；曲线从第一个关键帧读到最后一个，并限制在 0 到 1 之间。编辑方法和其他曲线字段一样（**Shift**+点击添加关键帧，**Load**（加载）从预设开始，**Save**（保存）存下来给别的过渡用）：见[编辑曲线字段](../../clips/curves.md#编辑曲线字段)。

曲线一开始是一条直线，所以在你画点什么之前，**Custom** 什么都不改变。曲线从没画过，或者所有关键帧都在同一时间（混合会停在一个值上，而不是在混合）时，提示栏会警告。从 **Custom** 切走再切回来，曲线还在。

### 混合配置

**混合配置**是骨架上的一张表，给一部分骨骼它们自己的速度：腿比手臂先到位。列表显示蓝图预览骨架上为过渡做的配置；也可以从 **Skeleton**（骨架）标签把一个配置拖到这一行上。**(none)** 让整个骨架同时交叉淡化。

同样的配置用于每个能用配置的混合：这里的过渡、[混合列表](./blending.md#混合配置)（按布尔 / 整数混合姿势），以及蒙太奇的[混入和混出](../../montages/blending.md#混合配置)。骨骼上的数字在这三处含义都一样：

| 配置模式 | 骨骼上的数字表示 |
| --- | --- |
| **Time Factor**（时间系数） | 它占混合时间的比例：0.5 用一半时间到位，形状不变。0 立刻到位。1 或更大就是混合本身的时间：配置能让骨骼早到，不能让它晚到 |
| **Weight Factor**（权重系数） | 每一刻它在混合中所占份额的倍数：设为 2 时这根骨骼过去的程度是两倍，所以混合到一半时它就已经完全到位 |
| **Blend Mask**（混合遮罩） | 不是时间表：是给[按骨骼分层混合](./blending.md#混合遮罩)用的每根骨骼的权重。混合不提供它 |

配置没列出的骨骼用整个时长过渡，和没有配置时一样。混合配置在骨架编辑器里做，见[骨架](../../../assets-and-import/model-assets.md#骨架)。

::: warning
- **Blend Duration** 为 0 的过渡上的配置不起作用：硬切没有交叉淡化（提示栏会警告）。
- **Blend Mask** 配置是给按骨骼分层混合用的，不是给过渡用的：过渡会忽略它，提示栏也会这样说。
:::

### 优先级

当前状态有几个出口过渡时，按 **Priority** 的顺序尝试，数字最小的先；优先级相同的，按创建的先后。第一个能触发的触发，其余的这一帧不再问。

给必须胜出的过渡更小的数字：Land → Jump Start（`Falling`，优先级 0）排在 Land → Locomotion（退出时间，优先级 1）前面，这样着地时总能再跳。

### 规则组

| 设置 | 详细 |
| --- | --- |
| **Disabled** | 这个过渡完全不算在状态机里：不管它的规则多么成立，都什么都不发生。它画成灰色（共用的那条线只在上面所有过渡都关掉时才变灰）。用来试试状态机少了一条路径的样子，或者先停放一个没做完的过渡：删掉它会连同它的规则图表一起删掉 |
| **Min Time Before Re-entry** | **目标**状态上次进入后经过的秒数，按状态机自己的时钟计算。负数（默认）表示关。它关心的是状态机最近去过哪里，而不是这个过渡本身：它防止的是两个规则都成立的状态每帧来回互换。从没进入过的状态永远不会被拦住，所以它不会让状态机启动不了。在规则之前检查 |

### 通知组

送到事件图表里 **On Animation Notify** 的名字，和片段的通知一样。留空就什么都不触发。

| 通知 | 何时触发 | 什么时候不触发 |
| --- | --- | --- |
| **Start Notify** | 采用过渡的那一刻；硬切也会触发 | |
| **End Notify** | 交叉淡化结束时，这比状态切换要晚。硬切（时长 0）会同时触发 Start 和 End | 这个交叉淡化结束前又采用了另一个过渡：改为触发它的 **Interrupt Notify** |
| **Interrupt Notify** | 这个交叉淡化还是正在进行的最新一个时，采用了另一个过渡 | 这个交叉淡化先结束了 |

在姿势里几乎没有权重的状态机（没人看得见的分支）会丢掉它的通知。

## 规则

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/transition-rule.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/transition-rule.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.en.vtt" srclang="en" label="English">
</video>
</figure>

规则是过渡里的一个小图表，结尾是 **Result**（结果）。双击标记打开它。连到 **Result** 的 **Can Enter**（可进入）上的东西说了算：为真，过渡就可以触发。

| 节点 | 给出 | **Add Node**（添加节点）里的分组 |
| --- | --- | --- |
| **Result** | **Can Enter**：答案。随规则一起建好，不能删除 | |
| **State Time**（状态时间） | **Seconds**（秒）：源状态已经激活了多久；进入的那一帧为 0 | **Rule**（规则） |
| **Playback Ratio**（播放比例） | **Ratio**（比例）：源状态播到了它动画的哪里，0 到 1 | **Rule** |
| **Get Float / Bool / Vector / Reference Variable**（获取浮点 / 布尔 / 向量 / 引用变量） | 蓝图的变量。从 Blueprint 标签拖一个过来 | **Variables**（变量） |
| **Greater**（大于）、**Less**（小于）、**Greater Equal**（大于等于）、**Less Equal**（小于等于）、**Equal**（等于）、**Not Equal**（不等于） | 比较两个数 | **Compare**（比较） |
| **AND**、**OR**、**NOT**、**Select**（选择） | 把它们组合起来 | **Logic**（逻辑） |
| **Add**（加）、**Clamp**（钳制）、**Absolute**（绝对值）… | 算术 | **Math**（数学）、**Vector**（向量）、**Functions**（函数） |

每个节点见[节点参考](./node-reference.md)。

| 规则 | 图表 |
| --- | --- |
| 开始移动 | `Speed` → **Greater** 的 **A**，在 **B** 里输入 `0.1` → **Can Enter** |
| 停下 | `Speed` → **Less** 的 **A**，**B** 里输入 `0.1` |
| 不在第一帧 | **State Time** → **Greater**（B `0.2`），再和条件 **AND** 起来 |
| 攻击大部分已经播完 | **Playback Ratio** → **Greater Equal**（B `0.8`） |
| 已着地 | `Falling` → **NOT** → **Can Enter** |

只要源状态是状态机的当前状态，规则就每帧都会被问一次，包括进入这个状态的交叉淡化还在进行时。

::: warning
- **Can Enter** 不连线，过渡就**没有规则**：只有它的退出时间能触发它。在未连线的引脚上输入的值不会被读取。<!-- check: whether an unwired Can Enter shows an editable box at all; AnimGraphCompiler.compileRule treats any unwired Result as "no rule" -->
- 用 **Equal** 比较小数几乎永远不成立；改用 **Less** / **Greater** 跟一个阈值比较。
:::

## 退出时间

**Has Exit Time** 让过渡等源状态的动画走到某一点：**Exit Time** × 它的长度（0.9 = 走过 90%）。

| 规则 | Has Exit Time | 何时触发 |
| --- | --- | --- |
| 已连线 | 关 | 规则为真的任何一帧 |
| 已连线 | 开 | 动画到达退出点之后，规则为真的一帧。循环的动画只算走过这一点的那一帧，见下 |
| 未连线 | 开 | 动画走过退出点的那一帧：「播到结尾，然后接着走」 |
| 未连线 | 关 | 永远不（提示栏会警告） |

### 看哪个动画

一个状态可以放好几个播放器：Blend 下的两个序列播放器、一个混合空间、另一个状态机。退出时间和 **Playback Ratio** 读的是**最相关的播放器**：状态图表里（也包括嵌套的状态机里）所有序列播放器和混合空间中，上一次更新时权重最大的那个。对混合空间，算的是它的共享循环。

完全没有播放器的状态永远走不过退出点。

### 走过退出点

「走过」是指播放头在这一帧的更新中越过了那个点：

| 动画 | 算作到达退出点 |
| --- | --- |
| 循环 | 每个循环走过它的那一帧，在每个循环的同一点 |
| 只播一次：**Loop**（循环）设为 **Once**（单次），或片段本身不循环 | 从走过它的那一帧起：之后每一帧都算，包括停在最后一帧。走过的那一帧规则为假，之后规则成立时过渡照样能触发 |

这个点按「已经播了多少」来量。倒着播的序列播放器（**Play Rate**（播放速率）小于 0）从片段结尾开始，所以 **Exit Time** 0.9 是在片段开头附近到达的。混合空间的循环总是绕回开头，所以算作循环。

::: warning
开着 **Has Exit Time**、动画又是循环的时，规则必须恰好在某一圈走过退出点的那一帧为真；那一帧为假，下次机会就是下一圈。想在每圈过了某一点之后的任何一帧都能触发，就关掉 **Has Exit Time**，改在规则里检查时间：**Playback Ratio** ≥ 0.9 **AND** 条件。
:::

状态机在一个状态还在淡出时又回到它（见下）也是一样：这个状态不会重新开始，它的播放头可能已经过了退出点。如果它的动画只播一次，停在退出点之后也算数，所以这个状态不会永远停在最后一帧。

### 检查顺序

每帧，在当前状态的图表播完这一帧之后，按 **Priority** 从小到大尝试它的每个出口过渡：

1. 指向状态机当前所在状态的过渡：跳过。
2. **Min Time Before Re-entry** 还没到：跳过。
3. **Has Exit Time** 开着，而动画没到达退出点（循环的：这一帧没走过）：跳过。
4. 没有规则：**Has Exit Time** 开着就触发，否则跳过。
5. 规则为真：触发。

采用第一个触发的过渡；禁用的过渡根本不在状态机里。

## 过渡触发时

采用一个过渡时，按这个顺序：

| 步骤 | 发生什么 |
| --- | --- |
| 1 | 如果还有交叉淡化在进行，触发它的 **Interrupt Notify** |
| 2 | 离开的状态触发 **Left Notify**；进入的状态触发 **Entered Notify** |
| 3 | 进入的状态重新开始：它的播放器回到各自的 **Start Position**（起始位置）。除非它因为交叉淡化还留有权重（你是在掉头回到它）：那它就从当前位置接着播 |
| 4 | 过渡的 **Start Notify** 触发 |
| 5 | 交叉淡化开始。状态机现在已经**在**新状态里：从此问的是新状态的过渡 |

交叉淡化结束时：先是 **End Notify**，然后是新状态的 **Fully Blended Notify**。**Blend Duration** 为 0 时，这些全在一次更新里发生。

### 交叉淡化中途掉头

一个过渡可以在之前的交叉淡化还在进行时触发。状态机不会等：新的交叉淡化从那一刻正在进行的交叉淡化所显示的样子开始，它们会叠起来。

| 时间 | 采用 | 姿势 |
| --- | --- | --- |
| 0.0 秒 | Idle → Move，**Blend Duration** 0.4 | Idle |
| 0.2 秒 | Move → Idle，**Blend Duration** 0.4（`Speed` 又降下来了） | 一半 Idle，一半 Move；现在淡回 Idle |
| 0.4 秒 | | Idle |

0.2 秒时发生的事：

- Idle → Move 触发它的 **Interrupt Notify**；它的 **End Notify** 永远不会触发。
- Idle 还有一半权重，所以它**不**重新开始：从原来的位置接着播。
- 回去的交叉淡化会短掉 Idle 已有的那部分：这里是 0.2 秒而不是 0.4 秒。用 **Hermite Cubic** 时，剩余时间按曲线的形状算；用其他模式时按剩余的份额算。
- 最新的交叉淡化结束时，所有更早的也一起结束。

正在进行的交叉淡化所涉及的每个状态都会继续播放，每帧一次，按它的份额。

## 看它运行

预览运行时（或在[调试器](../../../editor/debugger.md)里调试一个正在运行的实体时），状态机会显示它在做什么：

| 你看到 | 表示 |
| --- | --- |
| 状态上的绿色轮廓，权重越大越亮 | 这个状态在姿势里；交叉淡化时有两个在发光 |
| 状态上方的 `73% · 1.2s` | 它在状态机姿势里的份额；当前状态还会显示它已经激活了多久 |
| 状态上方的 `27%` | 正在淡出的状态：只有份额 |
| 一条亮绿色的线，有个点沿着它移动 | 一个往那个方向进行的交叉淡化；点表示它走到了哪 |
| 变灰的标记 | **Disabled** 的过渡 |
| 状态里播放器节点下面有一条在填充的条 | 那个播放器的播放头在哪 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/state-machine-debug.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/state-machine-debug.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/state-machine-debug.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/state-machine-debug.en.vtt" srclang="en" label="English">
</video>
<figcaption>这一页开头搭的状态机，在 <b>Preview Values</b>（预览值）里改变 <b>Speed</b>。</figcaption>
</figure>

调试器和 **F3+E** 见[调试与性能](../debugging-and-performance.md)。

## 例子：待机和移动

两个状态和两个过渡，用在 `my_anim` 上，它有一个 Float 变量 `Speed`。

1. 在主动画图表里右键 → **Add State Machine**；把它的 **Pose** 连到 **Output Pose**。双击它。
2. 从资源面板 → **Animation Clip**（动画片段）把 `idle` 拖到状态机上：得到一个以片段命名、播放它的状态。把它改名为 `Idle`。
3. 把混合空间 `locomotion` 拖进来，把那个状态改名为 `Move`。双击它，从 Blueprint 标签把 `Speed` 拖进它的图表，连到 Blend Space 的 **X**。用顶部的路径回到上层。
4. 从 **Entry** 拖到 `Idle`。
5. 从 Idle 的边框拖到 Move，再从 Move 的边框拖到 Idle。
6. 双击 Idle → Move 的标记：`Speed` → **Greater**（B `0.1`）→ **Can Enter**。双击 Move → Idle：`Speed` → **Less**（B `0.1`）。
7. 在 **Preview Values** 里调高 **Speed**：状态机过渡到 Move；调低，回到 Idle。

| 过渡 | 规则 | 设置 |
| --- | --- | --- |
| Idle → Move | `Speed > 0.1` | **Blend Duration** 0.2 |
| Move → Idle | `Speed < 0.1` | **Blend Duration** 0.3：慢一点停下来更好看 |

::: tip
如果 `Speed` 在 0.1 附近徘徊，状态机会在两个状态之间闪烁。给规则留个间隔（开始用 `> 0.2`，停下用 `< 0.1`），或者在两个过渡上都把 **Min Time Before Re-entry** 设为 0.2。
:::

## 例子：跳跃

`es_player.glb` 里的 `jump_start`、`jump_air` 和 `jump_land` 组成一次跳跃：地面状态之后的三个状态。地面状态 `Locomotion` 播放混合空间 `locomotion`（速度 0 时是待机），所以一个状态就包括了站着和移动。

<figure>
<img src="/assets/entitystudio/animation/state-machine-jump.webp" alt="跳跃状态机：Entry 进入 Locomotion，Locomotion 到 Jump Start，Jump Start 到 In Air，In Air 到 Land，Land 回到 Locomotion，以及 Land 到 Jump Start；右边选中了 Land 到 Locomotion 的过渡：Blend Duration 0.25、Has Exit Time 开、Exit Time 0.9、Priority 1">
<figcaption>做好的状态机，选中了 <b>Land → Locomotion</b>（它的标记上有个圈）。右边是它在图表检视面板里的设置。</figcaption>
</figure>

```mermaid
flowchart LR
    En(["Entry"]) --> G["Locomotion"]
    G --> S["Jump Start"]
    S --> A["In Air"]
    A --> L["Land"]
    L --> G
    L --> S
```

| 状态 | 播放 | 设置 |
| --- | --- | --- |
| Locomotion | `locomotion`，**X** = `Speed` | |
| Jump Start | `jump_start` | 序列播放器 **Loop**：**Once** |
| In Air | `jump_air` | 循环 |
| Land | `jump_land` | 序列播放器 **Loop**：**Once**；状态的 **Entered Notify**：`land`，用来播着地声 |

| 过渡 | 规则 | Has Exit Time | 其他设置 |
| --- | --- | --- | --- |
| Locomotion → Jump Start | `Falling` | 关 | **Blend Duration** 0.1 |
| Jump Start → In Air | 无 | 开，**Exit Time** 0.9 | 起跳播完，然后空中循环接手 |
| In Air → Land | `Falling` → **NOT** | 关 | **Blend Duration** 0.1 |
| Land → Jump Start | `Falling` | 关 | **Priority** 0：再跳总是胜出 |
| Land → Locomotion | 无 | 开，**Exit Time** 0.9 | **Priority** 1，**Blend Duration** 0.25 |

`Falling` 是一个 Bool 变量，事件图表每次更新时根据实体移动的 **Is Falling**（是否在下落）设置它，见[事件图表](../event-graph.md)。

为什么这样搭：

- Jump Start 和 Land 播 **Once**，所以它们的退出点只在 90% 处走过一次，它们的过渡不用规则就能离开。循环的起跳每个循环都会走过退出点，永远不像播完了。
- Land → Jump Start 的 **Priority** 更小，所以着地过程中按下的跳跃，会在着地的退出时间把状态机送回 Locomotion 之前被采用。
- Land 还在淡入时采用的跳跃，从那一刻显示的样子开始交叉淡化：不会突变。

::: tip 很矮的小跳
如果实体在 `jump_start` 播到 90% 之前就着地了，它会一直停在 Jump Start 直到那时。添加一个 Jump Start → Land，规则用 `Falling` → **NOT**，来应付很矮的小跳。
:::

## 下一步

- [动画图表节点参考](./node-reference.md)：状态的图表里能放的每个节点。
- [混合空间](../../blend-spaces/index.md)：Move 状态通常播的东西。
- [通知](../../clips/notifies.md)：接收状态和过渡的通知。
