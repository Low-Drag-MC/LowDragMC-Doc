# 曲线与变形目标

**曲线**是一个有名字的数值，在片段或蒙太奇的时间里变化，和骨骼关键帧放在一起：身体转身转到了哪、左脚是否踩实、嘴张得多大。片段混合时，它们的曲线也一起混合，所以不管正在播什么，图表读到的都是一个值。**变形目标**是网格体的第二个形状，按权重混合进来；同名的曲线驱动它。

```mermaid
flowchart LR
    C["片段曲线"] --> B["混合后的值"]
    M["蒙太奇曲线"] --> B
    B --> G["Get Curve Value"]
    B --> A["骨骼控制的 Alpha"]
    B --> R["控制绑定"]
    B --> T["变形目标"]
```

| 一条曲线 | |
| --- | --- |
| 是 | 片段或蒙太奇时间轴上的一个名字和一些关键帧 |
| 靠什么找到 | 只靠名字。两个片段里同名的曲线提供同一个值 |
| 谁读它 | 事件图表、节点强度、控制绑定节点、变形目标：见[读取曲线](#读取曲线) |
| 不是 | 变量。叫 `Speed` 的曲线不会碰变量 `Speed` |

## 给片段加曲线

<figure>
<img src="/assets/entitystudio/animation/clip-curves.webp" alt="片段编辑器打开 walk_forward 的可编辑副本，Curves 下有一条新曲线">
<figcaption>加到 <code>walk_forward</code> 可编辑副本上的一条曲线。</figcaption>
</figure>

1. 打开一个可编辑的片段。随模型导入的片段是只读的：先 **Create Editable Copy**（创建可编辑副本），见[只读片段和副本](./index.md#只读片段和副本)。
2. 在时间轴的 **Curves**（曲线）组上按 **+**。会添加一条叫 `Curve` 的空曲线（名字被占用时是 `Curve 1`、`Curve 2`……）。
3. 选中它的行。在 **Inspector**（检视面板）里输入它真正的 **Name**（名称）。
4. 用行标题上的开关展开这一行：行里会出现一张曲线图。
5. 在曲线图里双击，就在那个时间、那个数值上加一个关键帧。**Save**（保存）。

行标题上显示曲线在播放头处的值。

| 一条曲线 | |
| --- | --- |
| 在第一个关键帧之前、最后一个之后 | 保持那个关键帧的值。只有一个关键帧的曲线，整个片段都是这个值 |
| 没有关键帧 | 不会存进保存的片段：读出来是 0，和一个谁都没有的名字一样 |
| 有关键帧在片段结尾之后 | 让片段变长到够着它，见[时长](./index.md#时长) |
| 在只读片段上 | 能展开、能看，不能改 |

从文件导入的片段不带曲线：`es_player.glb` 的片段一条都没有。曲线是在这里加的。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-curve-keys.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-curve-keys.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-curve-keys.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-curve-keys.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>trot_forward</code> 副本上的一条曲线 <code>Lean</code>：四个关键帧，然后 <b>Interpolation</b> 设为 <b>Cubic</b>。行标题显示播放头处的值。</figcaption>
</figure>

### 在曲线图上操作

| 要 | 做法 |
| --- | --- |
| 加关键帧 | 在曲线图空白处双击：在那个时间和数值上加一个关键帧。**Snap to Frames**（吸附到帧）开着时吸附到帧；按住 **Ctrl** 不吸附 |
| 选中 | 点一个关键帧。**Shift** 或 **Ctrl** + 点击加选或减选一个。在空白处拖出方框 |
| 移动 | 拖动关键帧；选中的会一起移动。左右是改时间，上下是改数值。关键帧不能越过相邻的关键帧 |
| 精确放置 | 只选中一个关键帧：在检视面板里改 **Time**（时间）和 **Value**（值）。已经有别的关键帧在这个时间，就会被拒绝 |
| 删除 | **Delete**，或右键关键帧 → **Delete Key**（删除关键帧） |
| 复制粘贴 | **Ctrl+C**、**Ctrl+V**。也能粘到别的片段的曲线里 |
| 调整 Cubic 曲线的形状 | 只选中一个关键帧：它的两个切线控制柄会出现。拖动它们 |
| 缩放数值 | **Alt** + 鼠标滚轮。不按 Alt 的滚轮交给时间轴 |
| 从收起行的轨道上展开它 | 双击轨道：行展开，并选中最近的那个关键帧 |
| 移除曲线 | 行标题上的移除按钮，或右键轨道 → **Remove Curve**（移除曲线） |
| 撤销 | **Ctrl+Z** |

右键关键帧会弹出它的菜单：**Delete Key**；**Interpolation**（插值，整条曲线的，和检视面板里的是同一个）；曲线是 Cubic 时还有 **Tangents**（切线）› **Flat**（水平，关键帧两边没有斜率）或 **Auto**（自动，按相邻两个关键帧算斜率）。每一项都是一步撤销。

几个像素以内的别的关键帧、通知、播放头、0 和片段结尾也会吸附：把曲线关键帧对齐到它上面的脚步通知，拖一下就行。

### Interpolation（插值）

整条曲线共用一个设置：选中它的行，在检视面板里选 **Interpolation**。新曲线是 **Linear**（线性）。

| Interpolation | 两个关键帧之间 |
| --- | --- |
| **Step**（步进） | 保持前一个关键帧的值，直到下一个关键帧：用作开 / 关标记 |
| **Linear** | 一条直线：从时间轴上读两个数时自然想到的样子 |
| **Cubic**（三次） | 一条平滑曲线，形状由每个关键帧的切线控制柄决定 |

切到 **Cubic** 时，会按相邻的斜率生成切线，所以曲线保持形状；切走时切线会保留，所以切回来时不是重新猜一遍。

### 检视面板

| 选中 | 显示 |
| --- | --- |
| 曲线的行 | **Name**、**Interpolation** |
| 一个关键帧 | **Time**、**Value**、**Interpolation** |

**Name** 就是这条曲线。每个读取者都靠它找到曲线，两个片段的曲线也靠它混合在一起。这个片段里已经有别的曲线用了的名字会被拒绝，不会合并。

## 蒙太奇上的曲线

蒙太奇有自己的曲线，在蒙太奇编辑器时间轴的 **Curves** 组里，编辑方法和片段上完全一样，读取者也一样。它们怎么按蒙太奇自己的时间运行、怎么和区段里片段的曲线合在一起，见[蒙太奇的通知和曲线](../montages/notifies-and-curves.md)。

## 曲线怎么混合

每一帧，每条曲线的值都是：所有正在播放的东西上这条曲线的值，乘以各自所占的分量，再加起来。

| 播放中 | 曲线 `FootIK` | 读到 |
| --- | --- | --- |
| 只有 `walk_forward`，打成 1 | 1 | 1 |
| `walk_forward`（1）和 `trot_forward`（1），各占一半 | 0.5 × 1 + 0.5 × 1 | 1 |
| `walk_forward`（1）和 `idle`（没有这条曲线），各占一半 | 0.5 × 1 | **0.5** |
| 没有任何东西带这条曲线 | | 0 |

::: warning 只有一边有的曲线会减半
没有这条曲线的片段贡献的是 0，而不是「不表态」。在 50/50 的混合里，另一个片段的 1 读出来是 0.5。混合里的每个片段都要打这条曲线，即使它一直是 0 或 1。
:::

| 另外 | |
| --- | --- |
| 叠加片段 | 在 Apply 节点下，它们的曲线和骨骼一样，作为相对于基础姿势的差值叠加：片段的值减去基础里同名曲线的值。见[叠加片段](./additive.md#差值怎么算出来)。叠加蒙太奇也按相对基础的差值叠加 |
| **Layered Blend Per Bone**（按骨骼分层混合） | 由它的 **Curve Blend Option**（曲线混合方式）决定基础和各层的曲线怎么合并。默认情况下，两边都播的曲线取层的值，而不是相加。见[按骨骼分层混合](../animation-blueprint/anim-graph/blending.md#按骨骼分层混合) |
| 动画层 | 链接层的曲线会加进调用它的图表 |
| 游戏运行时才选定的片段 | 变量传给播放器的片段，只能带蓝图里已有某个片段带着的曲线；图表里没有任何片段带的名字会被丢掉 |
| 控制绑定节点 | 能改曲线，也能写新曲线：在它之后读曲线的，读到的是绑定给的值 |

## 读取曲线

| 读取者 | 在哪 | 读到 |
| --- | --- | --- |
| **Get Curve Value**（获取曲线值） | 事件图表 | 按名字取值。读的是上一次更新混合出的值：晚一次更新 |
| **Alpha Input Type**（Alpha 输入类型）› **Anim Curve Value**（动画曲线值） | 任何骨骼控制 | 流进这个节点的姿势上的曲线，本次更新的。见 [Alpha](../animation-blueprint/anim-graph/index.md#动画曲线值) |
| **Alpha Input Type** › **Anim Curve Value** | **Blend**（混合）节点 | 上一次更新结束时的曲线 |
| **Twist Offset Curve Name**（扭转偏移曲线名称） | Leg IK，每条腿 | 膝盖往外或往里转的度数。见[腿部 IK](../animation-blueprint/anim-graph/ik.md#腿部-ik) |
| **Speed Curve Name**（速度曲线名称）、**Disable Lock Curve Name**（禁用锁定曲线名称）、**Disable Leg Curve Name**（禁用腿部曲线名称）、**Disable Pelvis Curve Name**（禁用骨盆曲线名称） | Foot Placement | 脚的速度；为 1 时关掉某一部分。见[脚部放置](../animation-blueprint/anim-graph/feet-and-warping.md#脚部放置) |
| **Curves to Variables**（曲线到变量）、**Transfer Input Curves**（传入曲线） | 控制绑定节点 | 传进绑定的变量和曲线。见[控制绑定节点](../animation-blueprint/anim-graph/control-rig-node.md#曲线) |
| 变形目标 | 渲染器 | 和变形目标同名的曲线驱动它。见[变形目标](#变形目标) |

没有任何正在播放的东西带的名字，在哪里读都是 0。打错字不会报错：它只是一条永远为 0 的曲线。

### 在事件图表里

**Get Curve Value** 接收一个 **Curve Name**（曲线名称），给出数值。事件图表的更多内容见[事件图表](../animation-blueprint/event-graph.md)。

```mermaid
flowchart LR
    E["Event Update"] --> S["设置 Lean"]
    G["Get Curve Value：Lean"] --> S
```

1. 在 `my_anim` 的事件图表里加一个 **Get Curve Value**；在它的 **Curve Name** 里输入 `Lean`。
2. 把它连到 Float 变量 `Lean` 的 **Set**（设置）节点上，由 **Event Update**（事件更新）驱动。
3. 在动画图表的任何地方使用 `Lean`。

### 作为节点强度

曲线最快的用法完全不需要事件图表：一个 **Alpha Input Type** 为 **Anim Curve Value** 的骨骼控制节点。

**例子：挥砍时头停止跟踪**

`head` 上的 [Look At](../animation-blueprint/anim-graph/skeletal-controls.md#注视) 要在 `swing` 蒙太奇播放时松开。

1. 打开 `swing` 蒙太奇，在它的 **Curves** 组上加一条曲线 `LookOff`，方法和片段上一样：**Step**，开头为 0，挥砍开始处为 1，结束处为 0。
2. 在 Look At 上：**Alpha Input Type** 设为 **Anim Curve Value**，**Alpha Curve Name**（Alpha 曲线名称）设为 `LookOff`。
3. 在 **Alpha Scale Bias Clamp**（Alpha 缩放偏差钳制）里：**Map Range**（映射范围）开，**In Range Min**（输入范围最小值）0，**In Range Max**（输入范围最大值）1，**Out Range Min**（输出范围最小值）1，**Out Range Max**（输出范围最大值）0：`LookOff` 为 0 时（以及没有东西播放它时）alpha 为 1，为 1 时 alpha 为 0。
4. **Interp Result**（插值结果）开，**Interp Speed Increasing**（增大时插值速度）10，**Interp Speed Decreasing**（减小时插值速度）10，这样头会平滑地松开和回来，而不是突然跳变。

Look At 必须在 Slot 之后：蒙太奇的曲线只能到达它的姿势流经的节点。

## 变形目标

**变形目标**（也叫混合形状、形态键）是网格体的第二个形状，比如微笑或眨眼，按 0 到 1 的权重混合进来。

### 导入

只要 `.glb` 或 `.gltf` 文件里有变形目标，它们就会随网格体一起导入；没有相关设置。

| 文件里的 | 变成 |
| --- | --- |
| 形状名（导出工具写的 `targetNames`） | 变形目标的名字。没有名字的形状叫 `morph_0`、`morph_1`…… |
| 什么都不动的形状 | 丢掉，导入报告里有说明 |
| 没有位置变化的形状 | 跳过，有说明 |
| 带动画的形状权重（glTF 的 `weights` 通道） | **不导入**：报告会说这个通道不支持 |

::: warning 带动画的权重不会导入
文件里给脸做了动画的片段，导进来时这部分动画会没有。用和变形目标同名的曲线把这些形状重新打一遍关键帧。
:::

`es_player.glb` 没有变形目标：方块模型很少需要它们。

### 设置权重

| 方式 | 怎么做 | 是否保存并同步给其他玩家 |
| --- | --- | --- |
| 用动画 | 一条**和变形目标同名**的曲线。带动画蓝图组件的对象，以及它下面的每个渲染器，都会接收它 | 不：角色的每份副本都运行同样的动画，自己算出来 |
| 手动 | 渲染器的检视面板里，每个变形目标有一个滑块，0 到 1 | 是 |
| 用脚本 | 渲染器上的 **Set Morph Weight**（设置变形目标权重），或者对象上的，作用于它和它下面的每个渲染器 | 是 |

渲染器的滑块来自网格体的形状，不是来自已设置的值：中性表情也照样列出每个形状。

### 谁说了算

| 设置了 | 画出来的 |
| --- | --- |
| 只有曲线驱动这个形状 | 曲线的值 |
| 滑块或 **Set Morph Weight** 也给了它一个值 | 那个值，压过曲线 |
| 那个值又设回 0 | 又是曲线（**Remove Zero Weight**（移除零权重）开着时，这是默认） |
| **Clear Morph Weights**（清除变形目标权重） | 每个形状都回到它的曲线，或回到 0 |

曲线驱动一个形状时，它的滑块提示会说明：有同名的动画曲线在驱动它，在这里设置的值会覆盖它，设为 0 则交还给曲线。

### 脚本成员

在脚本节点菜单的 **Morph Targets**（变形目标）下：

| 成员 | 引脚 | 作用 |
| --- | --- | --- |
| **Set Morph Weight** | **Target**（目标）、**Morph**（变形目标）、**Weight**（权重）、**Remove Zero Weight**（默认开） | 设置渲染器朝指定形状推进多少，0 到 1，覆盖同名曲线。**Remove Zero Weight** 关闭时，会把形状保持在 0，压过曲线。网格体没有的名字会被保留，等渲染器画出带这个形状的网格体时生效 |
| **Get Morph Weight**（获取变形目标权重） | **Body**（身体）、**Morph** → 数值 | **Set Morph Weight** 留在这个形状上的值：由它自己或它下面第一个设置过的渲染器来回答。从来不是曲线的值；什么都没设时为 0 |
| **Clear Morph Weights** | **Target** | 忘掉所有脚本设置的权重：回到中性表情，曲线照常驱动它们驱动的东西 |

<!-- media: still, morph-sliders, a Skinned Mesh Renderer's Inspector on a model with morph targets (not es_player): one slider per shape, one of them with the curve-driven tooltip showing while the animation runs -->

## 曲线字段和曲线资产

片段和蒙太奇的曲线是随时间变化的值，在动画播放时读取。设置里还会出现另一种曲线：**曲线字段**，一个直接画在检视面板里的形状，比如形状设为 **Custom**（自定义）的混合的 **Custom Curve**（自定义曲线）。

| | 片段和蒙太奇曲线 | 曲线字段 |
| --- | --- | --- |
| 存的是 | 随片段时间变化的值 | 一个形状，通常是在 0 到 1 的范围里从 0 到 1 |
| 靠什么找到 | 名字 | 不用找：它属于那个设置 |
| 在哪编辑 | 时间轴上 | 检视面板里，或曲线编辑器窗口里 |
| 插值 | 每条曲线一个：Step、Linear、Cubic | 每个关键帧一个，带切线模式 |
| 例子 | `FootIK`、`Lean`、变形目标的权重 | 过渡的 **Blend Curve**（混合曲线）、蒙太奇混合的 **Custom Curve**、骨骼控制的 Bool **Custom Curve**、Spline IK 的扭转 **Custom Curve** |

### 编辑曲线字段

| 要 | 做法 |
| --- | --- |
| 加关键帧 | 在曲线图上 **Shift** + 点击 |
| 移动关键帧 | 拖动它 |
| 删除 | 选中，然后 **Delete** |
| 关键帧的插值 | 右键关键帧，或选中时按 **1** 到 **5** |
| 适配视图 | **F** |
| 复制进一个预设或保存过的曲线 | **Load**（载入） |
| 在资源库里存一份 | **Save** |
| 复制进资源库里的曲线 | 从 **Resources**（资源面板）把它拖到这一行上 |
| 完整编辑器 | 双击曲线图，或按曲线编辑器按钮：在单独的窗口里编辑这同一条曲线 |

每次操作、载入或拖入都是一步撤销。从资源库载入的曲线是复制进来的：之后改资源库里的曲线不会改到它。

### 曲线编辑器

完整编辑器在单独的窗口里（从曲线字段打开）和在曲线资产的标签页里是一样的。

| 要 | 做法 |
| --- | --- |
| 选中 | 点关键帧。**Shift** + 点击加选，**Alt** + 点击减选，**Ctrl** + 点击切换；在空白处拖出方框。**Ctrl+A** 全选，**Ctrl+D** 全不选，**Ctrl+I** 反选 |
| 加关键帧 | 在曲线上中键点击（可以直接拖动它），按 **Enter** 在鼠标所在的时间加，或右键 → **Add Key**（添加关键帧） |
| 移动 | 拖动关键帧或切线控制柄。拖动时按住 **Shift**，锁定到最先移动的那个轴 |
| 平移 | 右键拖动，或 **Alt** + 中键拖动 |
| 缩放 | **Alt** + 右键拖动 |
| 适配 | **F** |
| 剪切、复制、粘贴 | **Ctrl+X**、**Ctrl+C**、**Ctrl+V**。**Ctrl+Shift+V** 粘贴并合并；**Alt+V** 相对粘贴 |
| 把选中的关键帧吸附到帧 | **Ctrl+H**（**Smart Snap**（智能吸附）） |
| 删除 | **Delete** |
| 清除选择 | **Esc** |

| 键 | 插值 |
| --- | --- |
| **1** | 三次，自动切线 |
| **2** | 三次，自己调的平切线 |
| **3** | 三次，断开的切线：入切线和出切线分别移动 |
| **4** | 线性 |
| **5** | 常量 |
| **6** | 把切线拉平 |
| **Ctrl+W** | 开关加权切线 |

工具栏上也有这些，另外还有：

| 工具栏 | 作用 |
| --- | --- |
| **Time** / **Value** | 选中关键帧的时间和值；各不相同时显示 **Multiple Values**（多个值） |
| 轴吸附 | **Both**（两轴）、**X Only**（仅 X）、**Y Only**（仅 Y） |
| 时间吸附 | 移动的关键帧落在帧上，帧率自己选（或 **Custom...**（自定义…）） |
| 数值吸附 | 移动和添加的关键帧落在水平网格线上；**Grid Spacing**（网格间距）为 **Automatic**（自动）或 **Custom...** |
| **Flatten**（拉平）、**Straighten**（拉直）、**Weighted Tangents**（加权切线） | 作用于选中的关键帧 |
| **Curves** › **Pre-Infinity**（前无限）、**Post-Infinity**（后无限） | 曲线在第一个关键帧之前、最后一个之后怎么走：**Cycle**（循环）、**Cycle with Offset**（带偏移循环）、**Oscillate (Ping Pong)**（往复（乒乓））、**Linear**、**Constant**（常量） |
| **Filter...**（过滤器…） | 对选中的关键帧做 **Bake**（烘焙）、**Simplify**（精简）、**Smart Reduce**（智能精简）或 **Smart Snap**；没选中时作用于所有关键帧 |
| **View**（视图） | **Frame**（取景）、**Fit**（适配）、**Tangent Visibility**（切线可见性，可选 **All Tangents**（所有切线）、**User Tangents**（用户切线）、**Selected Keys**（选中的关键帧）、**No Tangents**（不显示切线））、**Auto Frame Curves**（自动取景曲线）、**Curve Tool Tips**（曲线工具提示）、**Value Indicators**（数值指示线） |

### 曲线资产

**Curves** 资产是一个保存下来的曲线形状，放在资源库里，用来复制进曲线字段。游戏运行时没有任何东西读它。

| 要 | 做法 |
| --- | --- |
| 找到它们 | 资源面板 → **Curves** |
| 新建一个 | 在那一页上按 **+**：一条没有关键帧的新曲线 |
| 编辑一个 | 双击它：在单独的标签页里用曲线编辑器打开。**Save** 写入；有未保存的更改时关闭会先问 |
| 从字段存一个 | 在任意曲线字段上按 **Save** |
| 使用一个 | 在曲线字段上按 **Load**，或把它拖到字段那一行上：形状会复制进来 |

内置预设是只读的：**Linear**、**Linear Down**、**Smooth**、**Smooth Down**、**Ease In**、**Ease Out**、**Sinusoidal**、**Quadratic In Out**、**Cubic In Out**、**Quartic In Out**、**Quintic In Out**、**Circular In**、**Circular Out**、**Circular In Out**、**Exp In**、**Exp Out**、**Exp In Out**、**Bump**、**Dip**。打开一个，用 **Create Editable Copy**（创建可编辑副本）从它开始改。

::: info 复制，从不链接
载入了资源库曲线的字段保留自己的一份副本。之后编辑资源库里的曲线，不会改到任何载入过它的东西；删掉它也不会弄坏任何东西。
:::

<figure>
<img src="/assets/entitystudio/animation/curve-asset-editor.webp" alt="内置的 Bump 曲线在单独的标签页里打开：曲线编辑器工具栏上方是 Save、Create Editable Copy 和 Read-only (built-in)，下面是一条从 0 升到 1 再落回的凸起">
<figcaption>内置的 <b>Bump</b> 在单独的标签页里打开。它是只读的：用 <b>Create Editable Copy</b> 来改。</figcaption>
</figure>
