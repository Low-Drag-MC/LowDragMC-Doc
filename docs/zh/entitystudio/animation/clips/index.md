# 动画片段

**动画片段**是一副骨架录下来的一段动作：每根骨骼随时间变化的关键帧，旁边还有通知、曲线和同步标记。这一页讲片段里有什么、片段从哪来、导入生成的只读片段和你编辑的副本，以及片段 **Basic Settings**（基本设置）里的每一行。

`es_player.glb` 带有 104 个片段（`idle`、`walk_forward`、`swing_right`、`bow_aim_right`……）。这一章的例子用的就是它们。

## 片段里有什么

```mermaid
flowchart LR
    K["骨骼关键帧"] --> C["片段"]
    T["位移"] --> C
    N["通知"] --> C
    V["曲线"] --> C
    S["同步标记"] --> C
    B["设置"] --> C
```

| 部分 | 是什么 | 在哪编辑 | 详见 |
| --- | --- | --- | --- |
| 骨骼关键帧 | 每根骨骼的位置、旋转和缩放关键帧，按骨骼的名字找到骨骼 | 建模软件，或[在序列中编辑](./clip-editor.md#在序列中编辑)；叠在上面的修补用[修正](./clip-editor.md#叠加层轨道) | [片段编辑器](./clip-editor.md) |
| 位移 | 根关节的移动，导入模型时从姿势里提出来 | 不能编辑：它来自导入 | [根运动](./root-motion.md) |
| 通知 | 某一时刻或某一段时间里的事件：脚步声、剑的拖尾、攻击窗口 | 时间轴上的 **Notifies**（通知）行 | [通知](./notifies.md) |
| 曲线 | 随时间变化的命名数值：`FootIK`、`Lean`、一个表情形状 | 时间轴上的 **Curves**（曲线）行 | [曲线与变形目标](./curves.md) |
| 同步标记 | 命名的时刻，比如 `LeftFoot`，别的片段按它对齐 | 时间轴上的 **Sync Markers**（同步标记）行 | [同步标记](./sync-markers.md) |
| 设置 | 循环、根运动、叠加、时长 | **Basic Settings** | [基本设置](#基本设置) |

片段不属于任何模型。播放时它按名字找骨骼，所以只要骨骼名字相同，一个片段在哪副骨架上都能播。骨架里没有的骨骼名会被跳过。在动画蓝图里，蓝图放到实体上时，游戏日志会列出被跳过的名字（`clip walk_forward: joint not in skeleton: …`）。

## 片段从哪来

| 你 | 得到 | 能编辑 |
| --- | --- | --- |
| 把模型作为 **Source Model**（源模型）导入 | 文件里的每个片段，放在模型的 **cache** 文件夹里 | 不能：只读，见[下文](#只读片段和副本) |
| 把模型作为 **Separate Assets**（独立资产）导入，或把文件拖到 **Animation Clip**（动画片段）页上 | 你勾选的片段，写进你选的文件夹 | 能 |
| 在片段编辑器里按 **Create Editable Copy**（创建可编辑副本），或右键片段 → **Create Editable Copy**（片段能编辑时两处都写 **Duplicate**（创建副本）） | 一个片段的副本，存在你选的文件里 | 能 |
| 在 **Animation Clip** 页上按 **+** | 一个空片段，名字就是它的文件名（`new_res`，然后 `new_res_1`……）：没有关键帧，长 1/60 秒，循环 | 能 |
| 在序列编辑器里用 **Bake to a New Clip...**（烘焙为新片段……）烘焙一个序列 | 一个片段，记下身体在序列里做的动作 | 能 |

<!-- check: link the Sequence chapter's baking section once it exists -->

决定一个模型所有片段的导入设置都在源模型上：**Clips Loop**（片段循环）、**Extract Root Motion**（提取根运动）、**Extract Vertical Root Motion**（提取竖直根运动）、**Extract Root Motion Turn**（提取根运动转向）、**Bake Helper Joints**（烘焙辅助关节），见[导入模型](../../assets-and-import/importing-models.md#设置)。改其中任何一个，模型都会重新导入，它的片段也会重建。

片段在资源面板 → **Animation**（动画）→ **Animation Clip** 里。双击一个，就在[片段编辑器](./clip-editor.md)里打开。一个片段只开在一个标签页里：再打开一次，会把它的标签页切到前面。

## 片段在哪播放

| 播放者 | 怎么播 | 它的 **Loop**（循环） |
| --- | --- | --- |
| **Animation** 组件 | 单独播放，对象一出现就从头开始 | 到结尾回到开头，或停在最后一帧 |
| 动画图表里的 **Sequence Player**（序列播放器） | 作为一个姿势里的一个节点。见[播放片段与混合空间](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md) | 节点自己的 **Loop**：**Use Clip's Setting**（使用片段设置，默认）跟着片段；**Loop** 和 **Once**（单次）覆盖它 |
| 混合空间 | 作为一个样本，和相邻的样本混合。见[混合空间](../blend-spaces/index.md) | 不管：样本总是一起循环 |
| 蒙太奇 | 作为槽位轨道上的一个区段。见[蒙太奇](../montages/index.md) | 不管：区段的 **Loop Count**（循环次数）决定它播几次 |
| 片段编辑器 | 在 **Preview Subject**（预览主体）上 | 回到开头，或停在结尾 |

**Animation** 组件，以及运行图表的 **Animation Blueprint** 组件，都在[组件](../animation-blueprint/component.md)里讲。

## 只读片段和副本

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/clip-copy.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/clip-copy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.en.vtt" srclang="en" label="English">
</video>
</figure>

源模型的片段放在它的 **cache** 文件夹里，模型每次重新导入，这个文件夹都会被删掉重建。所以它们是只读的：可以打开、播放、查看每个关键帧，但不能改。片段编辑器工具栏上的状态显示黄色的 **Read-only (imported)**（只读（导入的））。

要改一个，先复制一份：

1. 在片段编辑器里按 **Create Editable Copy**。或者在资源面板里右键片段 → **Create Editable Copy**。
2. 选文件夹和名字。对话框从你的资源库文件夹（**global**）开始，名字就是片段自己的名字；cache 里的文件夹不显示。
3. 如果已经有同名文件，它会问：**A file of that name already exists. Overwrite it?**（同名文件已存在。要覆盖吗？）
4. 副本在自己的标签页里打开。只读的原片段照样开着。

| 副本 | |
| --- | --- |
| 带着 | 关键帧、位移、通知、曲线、同步标记和设置 |
| 从片段编辑器复制 | 标签页里此刻的样子：包括没保存的改动和修正行 |
| 从资源面板右键复制 | 原片段保存时的样子。原片段的修正会并进副本的关键帧，所以副本没有修正行 |
| 跟着原片段变 | 不会。重新导入模型只改原片段 |

::: warning 副本不能放进 cache
存在 cache 下的副本，下次模型导入时就会消失。对话框会拒绝：**Clips cannot be saved under cache/.**（片段不能保存到 cache/ 下。）你自己建的、恰好叫 `cache` 的文件夹没问题：只拒绝导入用的那个 cache。
:::

在只读片段上：

| 能做 | 不能做 |
| --- | --- |
| 播放、拖动播放头，选中通知、关键帧和标记并查看它们的设置 | 移动、添加或删除任何东西：拖动、**Key**（设置关键帧）、**+** 按钮和右键菜单都不起作用，或者根本没有 |
| 改 **Basic Settings** 里的预览行（它们记在资源库旁边，不在片段里） | 改片段自己的行：它们显示成普通的值 |
| 选中骨骼，查看它的姿势 | 给它摆姿势：**Inspector**（检视面板）显示 **This clip is read-only. Create an editable copy to pose it.**（此片段为只读。要摆姿势，请创建可编辑副本。） |
| 用 **Edit in Sequence**（在序列中编辑）：它会先把片段复制到你的资源库里 | **Save**（保存，灰掉） |

## 基本设置

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/clip-basic-settings.webp" alt="walk_forward 可编辑副本的 Basic Settings 标签：Name、Loop、Enable Root Motion、Force Root Lock、Additive、Base Pose、Base Animation、Base Frame、Duration、Contents，Preview Subject 设为 Source Model、Model 为 es_player，Preview Skeleton、Reset to Auto、Frame Rate 30 和 Snap to Frames，每一行的右端都有一个放大镜">
<figcaption><code>walk_forward</code> 可编辑副本的 Basic Settings，在 <code>es_player</code> 源模型上预览。</figcaption>
</figure>

前面几行属于片段，和它一起保存。从 **Preview Subject** 往下的行只改编辑器怎么显示它。

| 设置 | 默认 | 作用 | 详见 |
| --- | --- | --- | --- |
| **Name**（名称） | 模型文件里的名字 | 片段自己的名字，存在片段里面。资源面板和标签页显示的是文件名 | |
| **Loop** | 开（导入设置 **Clips Loop**） | 播放到结尾时是否回到开头。动画图表里的播放器节点可以只在那一处覆盖它 | [片段在哪播放](#片段在哪播放) |
| **Enable Root Motion**（启用根运动） | 关 | 播放这个片段的蒙太奇按片段的位移移动实体，并在播放期间接管它的移动。**Root Motion from Everything**（来自所有动画的根运动）下的动画图表也按它移动实体 | [根运动](./root-motion.md#片段上的设置) |
| **Force Root Lock**（强制锁定根骨骼） | 关 | 不管片段在哪播放，都把根骨骼定在第一帧的位置 | [根运动](./root-motion.md#片段上的设置) |
| **Additive**（叠加） | **Not additive**（非叠加） | 片段的姿势是不是要叠加到另一个姿势上的差值 | [叠加片段](./additive.md) |
| **Base Pose**（基础姿势） | **Skeleton reference pose**（骨架参考姿势） | 叠加片段的差值从什么量起 | [基础姿势](./additive.md#base-pose（基础姿势）) |
| **Base Animation**（基础动画） | 空 | 其中两种基础姿势要读的另一个片段。选一个片段，或把片段拖到这一行上 | [基础姿势](./additive.md#base-pose（基础姿势）) |
| **Base Frame**（基础帧） | 0 | 其中两种基础姿势要读的帧 | [基础姿势](./additive.md#base-pose（基础姿势）) |
| **Duration**（时长） | 最后一个关键帧的时间 | 秒。调大会让片段在最后一个关键帧之后多出一段。调到比最后一个关键帧还小没有效果：片段在哪结束由关键帧决定。要缩短片段，就删关键帧 | [时长](#时长) |
| **Contents**（内容） | | 只读：片段有多少关节、关键帧和通知，比如 `25 joints, 442 keys, 0 notifies` | |
| **Preview Subject** | 打开时自动推断 | 预览把片段放在什么上面显示：**None**（无）、**Source Model**（导入的整个文件：所有网格体、它的骨架、它的材质）或 **Prefab**（预制体，即你组装好的角色，带着它的材质和骨骼上的道具）。下面的 **Model**（模型）或 **Prefab** 行选具体哪一个 | [预览主体](#预览主体) |
| **Preview Skeleton**（预览骨架） | 空 | 留空就用主体自己的骨架。片段是给另一副骨架做的、不是模型带的那副时才设置：姿势会按名字套到模型的骨骼上 | |
| **Preview Subject** · **Reset to Auto**（重置为自动） | | 按打开片段时的方式重新填好上面两行 | [预览主体](#预览主体) |
| **Frame Rate**（帧率） | 30 | 标尺怎么数帧，以及吸附落在哪，1 到 240。片段里的时间以秒存储，所以它不改片段里的任何东西 | |
| **Snap to Frames**（吸附到帧） | 开 | 拖动落在整帧上。和时间轴播放控制栏上的勾选框是同一个设置。拖动时按住 **Ctrl** 可以临时忽略它一次 | |

右端有放大镜的行，都有内容相同的提示：把鼠标悬停在放大镜上就能看到。

在只读片段上，**Name**、**Duration**、**Loop**、**Enable Root Motion** 和 **Force Root Lock** 显示成普通的值，下面是 **Contents** 和预览行，预览行仍然能改。四个叠加相关的行不显示。

对片段自己那几行的每次改动都是一步撤销。**Frame Rate** 和 **Snap to Frames** 在标签页关闭前一直有效。

### 时长

片段在两者中较晚的那个时间结束：**Duration**，或时间轴上的最后一样东西（骨骼关键帧、通知的结尾、曲线关键帧、修正关键帧、同步标记）。

| 你 | 片段 |
| --- | --- |
| 把 **Duration** 调到最后一个关键帧之后 | 被补长：每根骨骼保持最后一个关键帧，直到新的结尾。循环片段会在那里停一下再回到开头 |
| 调到最后一个关键帧之前 | 长度和关键帧一致不变。这一行会弹回真实长度 |
| 把关键帧、通知或标记拖过结尾（标尺上的白线） | 变长到够着它。拖回来，片段又会缩短，最短到 **Duration** |
| 删掉最后几个关键帧 | 缩短到新的最后一个关键帧；如果 **Duration** 更晚，就缩到 **Duration** |

::: warning 拖过结尾的通知会让片段变长
拖动不会停在片段的结尾。一个脚步通知放到白线外一点点，循环的走路就会在每一轮结尾多出一段停顿。在结尾附近挪过东西之后，看一眼播放控制栏读数里的长度（`0.000 / 1.033s`）。
:::

### 预览主体

片段按名字找骨骼，不属于任何模型，所以编辑器得自己选一个东西来显示它。打开一个没有保存 **Preview Subject** 的片段时，会这样推断：

1. 导入它的那个源模型，前提是它还在那个模型的 cache 里。
2. 否则，在导入过的模型里找骨架认得这个片段骨骼名最多的那个，至少要认得一半。没有网格体的模型（只有动画的文件）不算。
3. 否则为 **None**：自己手动选一个。

推断出来的总是 **Source Model**，不会是预制体：一个角色最后做成了哪个预制体，是你自己的选择。推断不会把标签页标成未保存；手动选会。

::: info 预览设置不是动画的一部分
**Preview Subject** 和 **Preview Skeleton** 会和片段一起保存，好让编辑器下次用同样的方式显示它，但游戏里没有任何东西读它们。只读片段的这两项改为记在资源库旁边。
:::

::: warning 模型和骨架对不上
手动选的 **Preview Subject** 和 **Preview Skeleton** 是否匹配，没有任何检查。网格体按名字跟随骨骼，所以骨架里缺的每根骨骼，它的顶点都会缩成一个点。模型看起来被压扁了，就按 **Reset to Auto**。
:::

给另一副骨架做的片段，在预览里看起来是坏的。[骨架树](./clip-editor.md#骨架树)能看出来：大多数骨骼名是灰色的。

## 重命名、移动和删除

| 要 | 做法 | 结果 |
| --- | --- | --- |
| 重命名或移动片段 | 在资源面板里操作，和别的资产一样 | 整个文件一起带走：它的修正、预览行和与序列的关联都跟着走。打开着的标签页会跟过去 |
| 删除片段 | 在资源面板里操作，和别的资产一样 | 会先问你。用到这个片段的 Sequence Player 改播绑定姿势，游戏日志会说缺了哪个片段（`clip not found: …`） |
| 改片段里面的名字 | 它的 **Name** 行 | 只改片段自己的名字；用到它的东西都按文件找它 |

## 接下来读什么

| 页面 | 讲什么 |
| --- | --- |
| [片段编辑器](./clip-editor.md) | 各个面板、预览、时间轴、给骨骼打关键帧、修正、在序列中编辑 |
| [根运动](./root-motion.md) | 片段带的位移，以及它移动谁 |
| [叠加片段](./additive.md) | 存差值的片段，以及差值从什么量起 |
| [通知](./notifies.md) | 每种通知类型和它的设置 |
| [曲线与变形目标](./curves.md) | 片段上随时间变化的命名数值 |
| [同步标记](./sync-markers.md) | 对齐长度不同的片段 |
