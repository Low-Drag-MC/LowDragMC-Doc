# 动画蓝图编辑器

动画蓝图编辑器的每个面板、每一行设置，以及怎么在它的图表上搭东西。

## 打开蓝图

| 想要 | 做法 |
| --- | --- |
| 新建一个 | 资源面板 → **Animation** → **Animation Blueprint**，右键一个文件夹 → **Add a New Resource** |
| 打开它 | 双击它。它作为一个标签开在 Scene 旁边；双击已经打开的蓝图什么也不做 |
| 改名、复制、删除 | 在资源面板里右键它，见[资源面板](../../assets-and-import/resources-panel.md#操作资产) |

新蓝图没有变量，**Event Graph**（事件图表）是空的，**Main Anim Graph**（主动画图表）里只有 **Output Pose**（输出姿势）。在你给它一个 **Preview Subject**（预览主体）之前，预览是空的。

## 面板

<figure>
<img src="/assets/entitystudio/animation/abp-editor-numbered.webp" alt="动画蓝图编辑器，各个面板标了号">
<figcaption>动画蓝图编辑器。</figcaption>
</figure>

| # | 面板 | 装着 |
| --- | --- | --- |
| 1 | **Preview**（预览） | 蓝图在一个模型上运行，边改边看 |
| 2 | **Blueprint**（蓝图）标签 | 蓝图的大纲：**Basic Settings**（基本设置）、**Preview Values**（预览值）、各张图表、**Animation Layers**（动画层）、**Variables**（变量）。旁边的 **Skeleton**（骨架）标签列出骨架的骨骼和混合配置 |
| 3 | 图表标签 | **Main Anim Graph**、**Event Graph**，以及每个打开的层一个标签 |
| 4 | **Inspector**（检视面板） | Blueprint 标签里选中的东西 |

每个面板都是一个标签：把标签拖到蓝图编辑器里的别处就能停靠在那里，比如把事件图表放到主动画图表旁边。面板不能拖出这个蓝图自己的编辑器。

整个编辑器的标签上显示蓝图的名字，有没保存的改动时带一个 `*`。

## 预览

预览在一个它自己的小世界里，把蓝图放在 **Preview Subject** 上播放，图表实时跟着它：变量来自 **Preview Values**。

### 画面上方的工具栏

| 控件 | 作用 |
| --- | --- |
| **Persp** / **Ortho** | 透视或正交相机 |
| **RM: Reset**（根运动：重置） | 预览怎么处理根运动，见下 |
| **View**（视图） | **Floor**（地面）：骨架原点处的一块地面，画成网格；**Foot Placement**（脚部放置）节点会站在它上面。关掉后，脚找不到地面，姿势就是动画做出来的原样。**Display Info**（显示信息）：角落里的一组读数：三角形、顶点、网格体、骨骼、粒子，以及姿势要花多少毫秒 |
| **Gizmos**（辅助图形） | 画哪些辅助形状：**Anim Dynamics**（动画动力学）的链、**Rigid Body**（刚体）的刚体、IK 目标之类。每一种都有 **Visible**（可见）和 **Show All**（全部显示） |

| 根运动选项 | 预览 |
| --- | --- |
| **RM: Ignore**（根运动：忽略） | 一切都在原地播 |
| **RM: Reset**（默认） | 让根运动移动模型，按画面下方的重新开始按钮时把它放回起点 |
| **RM: Loop**（根运动：循环） | 让它移动，并一直走下去 |

左下角的小坐标轴显示相机朝哪看：X 红、Y 绿、Z 蓝。点一个轴的末端，就沿那个轴看；点中间，在透视和正交之间切换。**F** 让模型充满画面。

相机的操作和场景里一样：拖动绕模型转，滚轮缩放，按住右键再用 **W A S D** 飞行。见[场景视图](../../editor/scene-view.md#移动视角)。

### 画面下方的工具栏

| 控件 | 作用 |
| --- | --- |
| 重新开始（第一个按钮） | 从头开始：每个片段播放器回到开头，每个状态机回到 **Entry**（入口）。在播还是暂停保持原样 |
| 播放 / 暂停（第二个按钮） | 暂停整个蓝图，或者继续播放（**Space**） |
| **x1.0** | 播放速度：**x0.1**、**x0.25**、**x0.5**、**x1.0**、**x2.0**、**x5.0**、**x10.0** |

没有逐帧步进：图表没有可以一步步走的时间轴。

### 预览里运行什么

| 运行 | 不运行 |
| --- | --- |
| 动画图表，以及它的片段经过的通知 | **Java Updates**（Java 更新）：它们写的变量停在默认值 |
| **Event Initialize Animation**（事件初始化动画）、**Event Update**（事件更新） | **Begin Play**（开始运行） |
| 事件图表里的读取 | **Get Owning Movement**（获取所属 Mover）什么也找不到：预览里没有移动组件 |

所以在预览里，用 [Preview Values](#预览值) 来驱动变量。每次更新都从移动组件读 `Speed` 的事件图表，在这里会把它设成 0；照[例子](./event-graph.md#例子：速度、方向和下落)那样加个判断。

## Blueprint 标签

| 行 | 单击 | 双击 | 右键 |
| --- | --- | --- | --- |
| **Basic Settings** | 检视面板里显示它的设置 | | **Add Variable**（添加变量） |
| **Preview Values** | 检视面板里显示预览的变量 | | **Add Variable** |
| **Main Anim Graph** | | 把它的标签提到前面，回到最顶层 | **Add Variable** |
| **Event Graph** | | 把它的标签提到前面 | **Add Variable** |
| **Animation Layers** | 折叠这一组 | | **Add Animation Layer**（添加动画层） |
| 一个层，`UpperBody  (In Pose)` | 检视面板里显示它的 **Name**（名称）和 **Input Poses**（输入姿势） | 打开它的标签 | **Open Layer**（打开层）、**Rename Layer**（重命名层）、**Delete Layer**（删除层） |
| **Variables** | 折叠这一组 | | **Add Variable** |
| 一个变量，`Speed  float` | 检视面板里显示它的设置 | 在前面那张图表的中间放一个它的 **Get**（获取） | **Rename Variable**（重命名变量）、**Delete Variable**（删除变量） |

**Animation Layers** 和 **Variables** 末尾的 **+** 加一个，和菜单一样。在这个标签的空白处右键也能加变量。

| 变量行上显示 | 表示 |
| --- | --- |
| 一个纸张图标 | 普通变量 |
| 一个链接图标 | 由 Java 更新写入：鼠标停在上面看是哪个。它不能改名、改类型或删除，见 [Java 更新](./java-updates.md) |
| 右边的类型 | 它的类型，比如 `float`、`int`、`bool`、`Vector3` |

从这个标签把变量拖到图表上就能读它，见[在画布上操作](#在画布上操作)。变量的完整说明见[变量](./variables.md)，层见[动画层](./layers.md)。

## 基本设置

蓝图自己的设置。在 Blueprint 标签里点 **Basic Settings**。

<figure>
<img src="/assets/entitystudio/animation/abp-basic-settings.webp" alt="my_anim 的 Basic Settings：Preview Subject 为 Prefab es:my_first_entity，还有 Target Skeleton、Root Motion Mode，以及带 Vanilla Player 的 Java Updates">
<figcaption><code>my_anim</code> 的 <b>Basic Settings</b>。</figcaption>
</figure>

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Preview Subject** | **None**（无） | 预览显示什么：**None**、**Source Model**（源模型）或 **Prefab**（预制体） |
| ↳ **Model**（模型） | | 选 **Source Model** 时：一个导入的模型文件，按导入时的样子：每个网格体、它的骨架、它的材质 |
| ↳ **Prefab** | | 选 **Prefab** 时：一个预制体 id，比如 `es:my_first_entity`，按你搭好的样子，带着它的材质和骨骼上的道具。只列出有骨架可以摆姿势的预制体 |
| **Target Skeleton**（目标骨架） | 空 | 蓝图是为哪副骨架做的：预览在它上面播，混合配置的名字从它上面读。空表示用 Preview Subject 带来的骨架 |
| **Root Motion Mode**（根运动模式） | **Root Motion from Montages Only**（仅来自蒙太奇的根运动） | 哪些片段用根运动移动身体，见[根运动模式](#根运动模式) |
| **Java Updates** | 无 | 在事件图表之前按顺序写变量的 Java 代码。见 [Java 更新](./java-updates.md) |
| **Problems**（问题） | | 选中的 Java 更新有什么问题。没有问题时是空的 |

把 **Preview Subject** 换成另一种时，之前选的会被清掉：要重新选模型或预制体。

::: tip 用 Target Skeleton 加混合配置
导入生成的骨架是只读的。要加混合配置，把骨架复制到你自己的文件夹里，在那里加，然后把 **Target Skeleton** 指向这份副本：这些配置就会出现在这个蓝图的列表和预览里。在游戏里，用的骨架是组件指定的那副，见[组件](./component.md)。
:::

### 根运动模式

根运动是片段带着的位移：往前走的走路动画、滚完离原地一格的翻滚。**Root Motion Mode** 选择哪些片段可以用它移动身体：默认（**Root Motion from Montages Only**）是蒙太奇可以，图表播放的片段把位移留在姿势里。每种模式、每种模式在服务端上做什么、什么时候用：[根运动模式](../clips/root-motion.md#根运动模式)。

## 预览值

在 Blueprint 标签里点 **Preview Values**：每个变量一行，直接设进正在运行的预览。改一下 **Speed**，看混合怎么变。

| 行 | 用于 |
| --- | --- |
| 一个数字、一个勾选框、X / Y / Z | 数值类变量 |
| 一个资产选择器 | 存资产（比如一个片段）的变量：预览播的就是它 |
| 没有 | 存只有游戏里才有的东西（比如一个实体或一个移动组件）的变量 |

这里的东西都不保存，也不会改变量的默认值。内置蓝图的 Preview Values 也能改。

## Skeleton 标签

蓝图是为哪副骨架做的：**Target Skeleton**，或者 Preview Subject 带来的那副。两个都没有时，它会这么告诉你。

| 部分 | 显示 |
| --- | --- |
| 最上面一行 | 是哪副骨架 |
| **25 Bones**（25 根骨骼） | 骨骼树，带一个筛选框：匹配的骨骼连同它们的父骨骼一起显示 |
| **2 Blend Profiles**（2 个混合配置） | 骨架的混合配置，每个标着它的类型（**Time Factor**（时间系数）、**Weight Factor**（权重系数）或 **Blend Mask**（混合遮罩））和它列了几根骨骼 |

| 想要 | 做法 |
| --- | --- |
| 在节点里用一根骨骼 | 把骨骼拖到图表检视面板里节点的骨骼列表上 |
| 用一个混合配置 | 把配置拖到 **Blend Mask** 或混合配置那一行上 |
| 复制名字 | 右键 → **Copy Bone Name**（复制骨骼名称）/ **Copy Profile Name**（复制配置名称） |
| 看一个配置覆盖了哪些骨骼 | 点它：骨骼行会按它的权重着色 |

把骨骼或配置放到空白画布上什么也不会发生：要放到需要它的那一行上。

## 图表标签

| 标签 | 是 |
| --- | --- |
| **Main Anim Graph** | 姿势图表，最后到 **Output Pose**。见[动画图表](./anim-graph/index.md) |
| **Event Graph** | 设置变量的脚本，从 **Event Update** 开始。见[事件图表](./event-graph.md) |
| 一个层的名字 | 一个动画层自己的姿势图表。用它的 **×** 关掉；双击层那一行再打开 |

### 每张图表上方的工具栏

| 左 | 中 | 右 |
| --- | --- | --- |
| **Save**（保存）、**Undo**（撤销）、**Redo**（重做） | 你在哪：`root` › `State Machine` › … | **Snap to Grid**（对齐到网格）、**Align to Nearby Elements**（与附近元素对齐）、**Fit View**（适应视图） |

| 控件 | 作用 |
| --- | --- |
| **Save** | 保存整个蓝图，在哪个标签里按都一样。只在有东西要保存时亮着。**Ctrl+S** 也一样 |
| **Undo** / **Redo** | 这张图表的历史：**Ctrl+Z**、**Ctrl+Y** 或 **Ctrl+Shift+Z**。每个标签各有各的 |
| 路径 | 显示你进到了多深：在一个状态机里、一个状态里、一条过渡规则里。点其中一步回到那里 |
| **Snap to Grid** | 移动节点时让它落在网格上。默认开 |
| **Align to Nearby Elements** | 用参考线把正在移动的节点和周围的节点对齐。拖动时按住 **Alt** 忽略参考线。默认开 |
| **Fit View** | 缩放并平移，让所有节点都在视野里 |

这三个是工具栏右端的小方块；鼠标停上去看名字。两个开关按图表的种类分别记住。

### 图表自己的面板

每张图表上浮着两个小面板：

| 面板 | 角落 | 显示 |
| --- | --- | --- |
| **Inspector** | 右上 | 选中的节点、状态或过渡的设置 |
| **Preview** | 右下 | 整张图表的缩略图。在里面点或拖来移动视图。在状态机里面时隐藏 |

用标题栏上的箭头折叠面板，拖标题栏移动它，拖边缘改大小。屏幕小的时候它们可能挡住 **Output Pose**，折叠起来就有地方了。

::: info 两个检视面板
编辑器右边的 **Inspector** 面板显示你在 Blueprint 标签里点的东西：一个变量、一个层、Basic Settings。浮在图表上的 **Inspector** 面板显示那张图表里选中的节点。
:::

### 诊断栏

有问题时，图表底部会出现一栏。它显示第一条消息，以及一共有几条；点它看全部。

<figure>
<img src="/assets/entitystudio/animation/abp-diagnostics.webp" alt="在主动画图表下展开的诊断栏：一条错误，Sequence Player has no clip assigned；一条警告，pose input b is not connected">
<figcaption>一个 Blend 节点，A 上是没有片段的 <b>Sequence Player</b>，B 上什么都没有：红色的错误，黄色的警告。点这一栏展开列表。</figcaption>
</figure>

| 颜色 | 表示 |
| --- | --- |
| 红色，`Error: …` | 必须修：蓝图不会播放 |
| 黄色，`Warning: …` | 能播，但有东西不起作用，比如一个输入给的是绑定姿势 |

每条消息显示在它的节点所在的那张图表的标签里；主动画图表还会说层的标签里有几个错误。每次改动都会重新检查蓝图；没有编译这一步。姿势图表的每条消息、它的意思和怎么处理：[图表报错时](./anim-graph/index.md#图表报错时)。

## 在画布上操作

| 想要 | 做法 |
| --- | --- |
| 加节点 | 右键空白画布 → **Add Node**（添加节点），输入文字搜索，双击它。它会放在你右键的位置 |
| 加一个已经连好的节点 | 从一个引脚拖出来，在空白画布上松手：列表里只显示能接这个引脚的节点 |
| 加状态机 | 右键 → **Add State Machine**（添加状态机，只在姿势图表里） |
| 播放一个片段 | 从资源面板把片段拖到图表上：得到播放它的 **Sequence Player**（序列播放器） |
| 播放一个混合空间 | 把混合空间拖到图表上：得到它的 **Blend Space**（混合空间）节点 |
| 运行一个控制绑定 | 把 Control Rig 资产拖到图表上：得到它的 **Control Rig**（控制绑定）节点 |
| 读一个变量 | 从 Blueprint 标签把它拖到图表上：一个 **Get** 节点。在事件图表里会弹出菜单问你要 **Get Speed**（获取 Speed）还是 **Set Speed**（设置 Speed） |
| 连接 | 从一个引脚拖到另一个引脚 |
| 断开 | 点一根连线，按 **Delete**；或者右键节点 → **Disconnect All Wires**（断开所有连线） |
| 选中 | 点一个节点；在空白画布上拖一个框；**Ctrl+click** 加选或减选；**Ctrl+A** 全选 |
| 移动 | 拖一个节点，或一组选中的节点 |
| 平移 | 用右键或中键拖 |
| 缩放 | 滚轮 |
| 进到里面 | 双击 **State Machine**（状态机）节点、一个状态或一个过渡，见[状态机](./anim-graph/state-machines.md) |
| 删除 | **Delete**，或者右键 → **Delete**（删除） |
| 复制、剪切、粘贴、创建副本 | **Ctrl+C**、**Ctrl+X**、**Ctrl+V**（粘贴到鼠标处）、**Ctrl+D** |

复制粘贴只在同一张图表里有效：每个标签，以及你进到的每一层（一个状态、一条过渡规则），各有自己的剪贴板，所以在一处复制的东西不能粘贴到另一处。

**Output Pose** 和 **Event Update** 不能删除：每张图表恰好有一个。

::: warning 有些添加不在撤销列表里
把变量或资产拖到图表上生成的节点，或者用 **Add State Machine**（或状态机里的 **Add State**（添加状态））生成的节点，本身不是一个撤销步骤。紧接着按 **Undo** 会把它之前的那次改动也撤掉。改成删除这个节点。
:::

### 右键菜单

<figure>
<img src="/assets/entitystudio/animation/abp-canvas-menu.webp" alt="空的动画图表上的右键菜单">
<figcaption>在空白图表上右键。</figcaption>
</figure>

| 菜单项 | 作用 |
| --- | --- |
| **Add Node** | 打开节点列表，带搜索框 |
| **Create Sticky Note**（创建便签） | 画布上的一张便签，用来写注释 |
| **Create Placemat**（创建底板） | 垫在节点后面的一个彩色框，用来分组。有选中的节点时围住它们 |
| **Auto Layout**（自动布局） | 排列选中的节点，或整张图表：**Layered (Sugiyama)**（分层）、**Grid**（网格）、**Force Directed**（力导向） |
| **Wire Style**（连线样式） | 连线怎么画：**Default**（默认）、**Curved**（曲线）、**Octilinear (45°)**（八向，45°）、**Orthogonal**（直角）、**Straight**（直线） |
| **Add State Machine** | 一个新的状态机节点（只在姿势图表里） |

选中节点时，菜单会加上对所有选中节点都适用的项：**Copy**（复制）、**Cut**（剪切）、**Paste**（粘贴）、**Duplicate**（创建副本）、**Delete**、**Rename**（重命名）、**Frame Selection**（聚焦选中，缩放到它们）、**Color...**（颜色...）、**Disconnect All Wires**、**Toggle Collapse**（折叠 / 展开）和 **Create Subgraph from Selection**（用选中内容创建子图表）。在事件图表里，最后一项会做出一个函数，见[函数](./event-graph.md#函数)。

内置蓝图的图表没有右键菜单：它们是只读的。

### 快捷键

| 按键 | 作用 |
| --- | --- |
| **Ctrl+S** | 保存 |
| **Ctrl+Z** / **Ctrl+Y** 或 **Ctrl+Shift+Z** | 撤销 / 重做 |
| **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D** | 复制 / 剪切 / 粘贴 / 创建副本 |
| **Ctrl+A** | 全选 |
| **Delete** | 删除选中的东西 |
| **Alt**（拖动节点时） | 忽略对齐参考线 |

这些跟着编辑器的按键设置走，见[设置、布局与快捷键](../../editor/settings-and-shortcuts.md#默认快捷键)。

## 检视面板

右边的面板显示 Blueprint 标签里选中的东西：

| 选中 | 行 |
| --- | --- |
| **Basic Settings** | 见[基本设置](#基本设置) |
| **Preview Values** | 见[预览值](#预览值) |
| 一个变量 | **Name**、**Type**（类型）、**Written By**（写入者）、**Scope**（作用域）、**Replicate**（复制）、它的默认值。见[变量](./variables.md#变量设置) |
| 一个层 | **Name**、**Input Poses**。见[动画层](./layers.md) |
| 一行图表 | 暂时什么都没有 |

## 保存与关闭

在任何一张图表的标签里按 **Save**（或 **Ctrl+S**），都会写入整个蓝图：图表、变量、层和设置一起。游戏里用它的实体会自己拿到新版本。

有没保存的改动时关闭编辑器，会先问你：保存，还是不保存直接关。

## 下一步

- [变量](./variables.md)：声明和设置图表之间共用的数值。
- [事件图表](./event-graph.md)：从实体里给它们填值。
