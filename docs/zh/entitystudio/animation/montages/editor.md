# 蒙太奇编辑器

蒙太奇编辑器是组装蒙太奇的地方：哪些片段在哪个槽位上播放、分段在哪里、怎样混合，还有它自己的通知和曲线。这一页逐个讲每个面板和每一行；分段、混合和通知在运行时做什么，在它们各自的页面里。

## 制作蒙太奇

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 资源面板 → **Animation**（动画）→ **Montage**（蒙太奇），右键一个文件夹 → **Add a New Resource**（添加新资源），改名为 `swing`，双击它。
2. 新蒙太奇有一条槽位轨道 **DefaultSlot**，和一个位于 0 的分段 **Default**。
3. 如果预览是空的，把 **Basic Settings**（基本设置）里的 **Preview Subject**（预览主体）设成 **Prefab**（预制体）、`es:my_first_entity`。
4. 从资源面板 → **Animation Clip**（动画片段）把一个片段（这里是 `swing_right`）拖到时间轴的 **DefaultSlot** 行上。
5. 按 **Space** 在预览里播放。点 **Save**（保存），或按 **Ctrl+S**。

新蒙太奇一开始是这样：

| 设置 | 初始值 |
| --- | --- |
| **Name**（名称） | `Montage` |
| **Group**（组） | `DefaultGroup` |
| 槽位轨道 | 一条，**DefaultSlot**，空的 |
| 分段 | 一个，**Default**，位于 0，不通向任何分段 |
| **Blend In**（混入）、**Blend Out**（混出） | 各 0.25 秒，**Hermite Cubic**（埃尔米特三次），没有配置 |
| **Blend Out Trigger Time**（混出触发时间） | -1 |
| **Auto Blend Out**（自动混出） | 开 |

::: warning 0.3 秒的挥砍配 0.25 秒的混合
用默认的混合，`swing`（一个 0.3 秒的 `swing_right`）还没混入完就开始混出，几乎看不出来。短招式要把混合缩短：见[短蒙太奇](./blending.md#短蒙太奇)。
:::

蒙太奇从来不是导入的：每一个都是你自己做的，所以你做的每一个都能编辑。不是你项目里的文件的蒙太奇，比如某个模组用 Java 注册的，会以 **Read-only**（只读）方式打开。

## 面板

<figure>
<img src="/assets/entitystudio/animation/montage-timeline.webp" alt="swing 蒙太奇的编辑器，选中了 swing_right 区段，检视面板里是它的各行">
<figcaption><code>swing</code> 蒙太奇，选中了它的区段。</figcaption>
</figure>

| 面板 | 位置 | 内容 |
| --- | --- | --- |
| **Basic Settings** | 左边 | 蒙太奇自己的设置，见[基本设置](#基本设置) |
| **Skeleton**（骨架） | 左边，Basic Settings 旁边的一个标签 | 预览骨架的骨骼。点一根，它会在预览里画成白色；把一根拖到通知的 **Bone**（骨骼）字段上 |
| **Preview**（预览） | 中间上方 | 在预览模型上播放的蒙太奇，见[预览](#预览) |
| **Timeline**（时间轴） | 中间下方 | 分段、槽位轨道、通知和曲线，以及播放控制。见[时间轴](#时间轴) |
| **Inspector**（检视面板） | 右边 | 时间轴上选中的东西，见[检视面板](#检视面板) |

顶部的栏里有 **Save** 和状态：**Saved**（已保存）、**Unsaved changes**（有未保存的更改）或 **Read-only**。只有有东西要保存时，**Save** 才可以点。有东西要保存时，标签名后面会多一个 `*`，这时关闭它会先问你。每一处改动都会记进编辑器的撤销历史（**Ctrl+Z**）。

## 预览

预览播放蒙太奇的方式和世界里的角色一样：通过同一个蒙太奇播放器，在它自己的一张图表上，这张图表只有一个对应 **Preview Slot**（预览槽位）的 **Slot**（槽位）节点，然后就是输出。它不需要动画蓝图，一次只显示一个槽位。预览槽位上什么都没有、而另一个槽位有东西时，预览会切到那个槽位。

| 预览标题栏上的 | 作用 | 默认 |
| --- | --- | --- |
| **RM: Reset**（根运动：重置） | 模型跟着蒙太奇的根运动走，每次蒙太奇从头开始时回到原处 | 是 |
| **RM: Loop**（根运动：循环） | 模型跟着根运动走，并保留走过的距离 | |
| **RM: Ignore**（根运动：忽略） | 模型留在原地 | |
| **View**（视图）→ **Bones**（骨骼） | 在 Skeleton 标签里选中一根骨骼时，透过模型画出骨架，选中的那根为白色 | 开 |
| **View** → **FX Scrub**（拖动时播放特效） | 特效跟着播放头：拖动播放头时，按那一刻特效应有的进度重放它们 | 开 |
| **View** → **Clear FX On Loop**（循环时清除特效） | 每转一圈，上一圈留在空中的东西都会清掉 | 开 |
| **View** → **Display Info**（显示信息） | 在角落里显示三角形、骨骼、粒子数和预览自身的开销 | |

根运动和 **View** 的选择属于编辑器，不属于蒙太奇：它们不随蒙太奇保存，**View** 里的那些还和片段编辑器共用。没有保存预览主体的蒙太奇，打开时会借用它第一个片段导入时所带的模型。

| 预览 | 作用 |
| --- | --- |
| 分段链接 | 和游戏里一样跟着走：链接到自己的分段会循环，不链接任何分段的会结束。见[分段](./sections.md) |
| **Loop**（循环）开（播放控制栏上的循环开关） | 结束了的链从它结束时所在分段的开头重新开始，而不是从 0 开始，这样你可以反复看连招的第二段 |
| **Loop** 关 | 播放头停在链结束的地方：最后播放的那个分段的结尾，不一定是蒙太奇的结尾 |
| 播放时做改动 | 从同一位置重新开始播放，带上这处改动 |
| 通知 | 播放头经过时触发，前提是它们的 **Fire In Editor**（在编辑器中触发）开着。见[通知与曲线](./notifies-and-curves.md) |

## 基本设置

| 设置 | 默认 | 作用 | 用途 / 坑 |
| --- | --- | --- | --- |
| **Name** | `Montage` | 蒙太奇的名字：[蒙太奇事件](./events.md)按它报告，它们的 **By name**（按名称）过滤器也按它匹配。文件再次保存之后，指名某个蒙太奇的调用，比如 **Montage Stop**（停止蒙太奇）、**Montage Is Playing**（蒙太奇是否在播放），也靠它认出这个蒙太奇的一次播放 | 不是文件名：给文件改名不会改它。每个新蒙太奇在你改之前都叫 `Montage`：给每个都起自己的名字，见下面的警告 |
| **Group** | `DefaultGroup` | 播放一个蒙太奇会停止同组的所有蒙太奇。留空表示 `DefaultGroup` | 见[组](./slots-and-groups.md#组) |
| **Tags**（标签） | 无 | 这是哪一类蒙太奇，用 Gameplay 标签表示：`ability.attack.light`、`ability.dodge`。每行一个选择器；**+** 加一行 | 不是 Group：标签从不停止任何东西。见[标签](./slots-and-groups.md#标签) |
| **Blend In** | 0.25 秒，**Hermite Cubic** | 怎样淡入：**Time**（时间）、**Blend Option**（混合选项）、**Custom Curve**（自定义曲线）、**Blend Profile**（混合配置） | 见[混入与混出](./blending.md#blend-in-和-blend-out) |
| **Blend Out** | 0.25 秒，**Hermite Cubic** | 在结尾，或者按它自己的混合被停止时，怎样淡出 | |
| **Blend Out Trigger Time** | -1 | 在结尾前多少秒开始自动混出。-1 用 Blend Out 的时间，于是混合正好和蒙太奇一起结束 | 见[蒙太奇怎样结束](./blending.md#蒙太奇怎样结束) |
| **Auto Blend Out** | 开 | 播到一个不通向任何分段的分段结尾时混出。关掉的话，蒙太奇停在最后一帧，直到被停止 | 要一直保持某个姿势、直到脚本放手时关掉 |
| **Sync Group**（同步组） | 空 | 随蒙太奇保存，但蒙太奇播放时没有任何东西读它 <!-- check: Montage.syncGroup() has no runtime reader (SlotNode leaves sync groups out) and the row has no tooltip; confirm before documenting a use --> | 留空 |
| **Link Sections In Order**（按顺序链接分段） | **Create Default**（创建默认） | 把每个分段链接到时间上的下一个，最后一个不链接 | 手动加了分段之后，要一条简单的链。见[分段](./sections.md#一次链接全部分段) |
| **Unlink All Sections**（取消链接所有分段） | **Clear**（清除） | 取消所有分段的链接：每个都播到结尾然后混出 | 由几个独立招式组成、用 **Starting Section**（起始分段）挑选的蒙太奇 |
| **Preview Subject** | 无（打开时猜一个） | 预览显示什么：**None**（无）、一个 **Source Model**（源模型），或一个 **Prefab** | 随蒙太奇保存，游戏里从不读取 |
| **Preview Skeleton**（预览骨架） | 空 | 留空就用主体自己的骨架；蒙太奇的片段是给另一副骨架做的时候设置它。它也决定 **Blend Profile** 列表里提供哪些混合配置 | |
| **Preview Slot** | 第一个槽位 | 预览显示哪个槽位。其他槽位上的区段不显示 | 随蒙太奇保存，游戏里从不读取 |
| **Frame Rate**（帧率） | 30 | 标尺上的帧号和吸附所用的每秒帧数（1 到 240）。蒙太奇本身用秒记时间 | 编辑器的设置，不保存 |
| **Snap to Frames**（吸附到帧） | 开 | 拖动时落在帧边界上。和时间轴播放控制栏上的那个开关是同一个。拖动时按住 **Ctrl** 可以忽略一次 | 编辑器的设置，不保存 |

::: warning 给每个蒙太奇起自己的 Name
指名某个蒙太奇的调用，先按蒙太奇本身找它的播放，找不到再按它的 **Name** 找。两个都停在默认 `Montage` 的蒙太奇 Name 相同：这时对 `swing` 的 **Montage Stop** 可能停掉正在播放的 `combo`，对其中一个的 **Montage Is Playing** 也会替另一个回答。**By name** 事件过滤器同样会两个都匹配。
<!-- check: MontagePlayer.sameMontage falls back to the Name field, so two montages with the same Name are taken for each other; confirm this is intended -->
:::

## 检视面板

| 选中的 | 检视面板显示 |
| --- | --- |
| 什么都没选 | 蒙太奇的 **Name**、**Length**（长度：最远的区段结尾，以秒计）和 **Summary**（概要：槽位、区段、分段、长度），只读 |
| 一个区段 | 它的片段窗口、速率和循环次数，见[区段设置](#区段设置) |
| 一个槽位的标题 | **Slot Name**（槽位名称）和 **Preview Slot**，见[槽位行](#槽位行) |
| 一个分段标记 | **Name**、**Time**、**Next Section**（下一分段），见[分段设置](./sections.md#分段设置) |
| 一个通知 | 它这种类型的设置和触发设置，见[通知与曲线](./notifies-and-curves.md) |
| 一条曲线 | 曲线的名字和关键帧，见[曲线](../clips/curves.md) |

## 时间轴

| 行 | 内容 | 标题上的 **+** |
| --- | --- | --- |
| **Montage** | **Sections** 行，以及每条槽位轨道一行 | **New Slot**（新建槽位） |
| **Sections**（分段） | 分段标记，见[分段](./sections.md) | |
| 一个槽位行（**DefaultSlot**） | 那个槽位的区段，见下 | |
| **Notifies**（通知） | 蒙太奇自己的通知轨道，见[通知与曲线](./notifies-and-curves.md) | 加一条通知轨道 |
| **Curves**（曲线） | 蒙太奇自己的曲线 | 加一条空曲线：在它的曲线里双击打关键帧 |

播放控制栏上有播放按钮、**Loop**、预览速度（**x1.0**）、播放头的时间 / 总长度和帧号，以及 **Snap to Frames** 勾选框。右边的 **Fit**（适配）缩放到整个蒙太奇，**-** 和 **+** 缩小和放大。蒙太奇编辑器有焦点时，这些键可用：

| 键 | 作用 |
| --- | --- |
| **Space** | 播放 / 暂停 |
| **Home** / **End** | 到开头 / 到结尾 |
| **←** / **→**（或 **,** / **.**） | 后退 / 前进一帧 |
| **L** | 循环开 / 关（默认开） |
| **[** / **]** | 预览变慢 / 变快 |
| **Delete** | 删除时间轴上选中的东西 |
| **Ctrl+C**、**Ctrl+V** | 复制和粘贴分段标记或通知，粘贴在播放头处 |

在标尺上拖动来移动播放头。拖动的通知或标记会吸附到帧（**Snap to Frames** 开着时）、区段边缘、分段标记和蒙太奇的曲线关键帧。播放控制和片段编辑器的一样，见[片段编辑器](../clips/clip-editor.md)。

## 槽位轨道和区段

**槽位轨道**是一个槽位的一行片段。**区段**是它上面的一个片段。从资源面板 → **Animation Clip** 把一个片段拖到槽位行上：它就成了一个区段，内容是整个片段，播放一次，速率 1。

| 区段 | 规则 |
| --- | --- |
| 顺序 | 总是从 0 开始首尾相接，没有空隙。拖进来的片段放在松手位置之前结束的那个区段后面 |
| 移动 | 拖动一个块。拖过相邻的块时，两个互换 |
| 长度 | 不能拖：在检视面板里设置片段窗口、速率和循环次数 |
| 颜色 | 绿色。它的 **End Time**（结束时间）超出了片段，或者找不到它的片段时为橙色：片段变短了，或者被改名、删除了 |
| 悬停 | 显示片段，以及区段从哪开始、到哪结束 |
| 蒙太奇的长度 | 所有槽位上最远那个区段的结尾。区段变短时，超出它的分段和通知会被拉回来；通知窗口整体往回移，而不是被截断 |

点一个区段选中它。右键它会看到 **Delete Segment**（删除区段）和 **Reset Segment Length**（重置区段长度），在槽位自己的菜单上面。

### 区段设置

| 区段的行 | 默认 | 作用 |
| --- | --- | --- |
| **Animation** | 拖进来的片段 | 哪个片段。换一个会把窗口重置为整个新片段 |
| **Starting Position**（起始位置） | 只读 | 区段在轨道上的位置。由它前面的区段决定：拖动块来调整顺序 |
| **Start Time**（开始时间） | 0 | 区段从片段的哪里开始，以片段的秒计 |
| **End Time** | 片段的长度 | 在片段的哪里结束。缩短窗口会缩短区段；它不会让片段变快，那是 **Play Rate**（播放速率）的事。结束早于开始会被拒绝 |
| **Play Rate** | 1 | 每一秒轨道时间播放多少秒片段。2 以两倍速度、用一半的轨道时间播完；负速率倒着播这个窗口。接近 0 按 1 算 |
| **Loop Count**（循环次数） | 1 | 区段结束前，窗口播放几次（1 到 1000） |
| **Length on Track**（轨道上的长度） | 只读 | Loop Count × (End Time − Start Time) ÷ Play Rate（Play Rate 取绝对值），以轨道秒计，并把算式写出来。它后面的区段跟着它移动 |
| **Segment Length**（区段长度） | **Reset to Clip**（重置为片段长度） | 把 **Start Time** 和 **End Time** 放回整个片段。片段变了之后，用它修好橙色的块 |

| `swing_right`（0.3 秒）设成 | Length on Track |
| --- | --- |
| 默认 | 0.3 秒 |
| **Play Rate** 2 | 0.15 秒 |
| **Play Rate** -1 | 0.3 秒，挥砍倒着播 |
| **Start Time** 0.1，**End Time** 0.2 | 0.1 秒：只有出手那一下 |
| **Loop Count** 3 | 0.9 秒：连挥三下 |

::: tip 区段速率和蒙太奇速率是两回事
区段的 **Play Rate** 是资产的一部分：它会改变蒙太奇的长度。播放蒙太奇时用的速率，即 Play Montage 上的 **Play Rate** 和 **Montage Set Play Rate**（设置播放速率），会缩放整个蒙太奇，包括分段和通知，不改资产里的任何东西。
:::

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-segment-settings.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-segment-settings.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-segment-settings.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-segment-settings.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>swing_right</code> 区段：<b>Play Rate</b> 2 让它的块缩短一半，<b>Loop Count</b> 3 让它变成三倍长，<b>Start Time</b> 0.1 把它裁到出手那一下，<b>Reset to Clip</b> 放回整个片段。<code>swing_left</code> 拖到它后面，再拖过它：两个互换。</figcaption>
</figure>

### 槽位行

<figure>
<img src="/assets/entitystudio/animation/montage-slot-menu.webp" alt="右键 DefaultSlot 的标题：New Slot、Duplicate Slot、Preview Slot">
<figcaption>右键一个槽位的标题。蒙太奇有不止一个槽位时，那里还有 <b>Delete Slot</b>（删除槽位）。</figcaption>
</figure>

槽位行的标题显示槽位的名字，预览正在显示的那个后面有 **●**。

| 要 | 做法 |
| --- | --- |
| 加一个槽位 | **Montage** 行上的 **+**，或右键一个槽位 → **New Slot**。名字是 `Slot`，然后是 `Slot 2`…… |
| 改名 | 点它的标题，再改检视面板里的 **Slot Name**。空名字，或另一个槽位已有的名字，会被拒绝 |
| 在预览里显示它 | 右键 → **Preview Slot**，或在检视面板里勾上 **Preview Slot** |
| 连同区段复制一份 | 右键 → **Duplicate Slot**（复制槽位）：`<name> Copy`，在它下面 |
| 删掉它 | 右键 → **Delete Slot**。最后一个没有这一项：蒙太奇总要有一个槽位 |

槽位的名字必须和播放它的图表里某个 **Slot** 节点的 **Slot Name** 逐字一致。几条槽位轨道在运行时做什么，见[槽位与组](./slots-and-groups.md#一个蒙太奇里的多条槽位轨道)。

::: warning 根运动只来自第一条槽位轨道
只有最上面那条槽位轨道上的片段能移动身体。把带位移的片段放在第一行。见[根运动](./root-motion.md)。
:::

## Skeleton 标签

**Skeleton** 标签列出预览骨架的骨骼。没有预览模型时，它显示 **No preview model. Pick one in Basic Settings.**（没有预览模型，请在基本设置中选择一个。）

| 要 | 做法 |
| --- | --- |
| 看一根骨骼在哪 | 点它：**View** → **Bones** 开着时，骨架会透过模型画出来，这根是白色 |
| 填通知的 **Bone** 字段 | 把骨骼拖上去（**Drag a bone onto a notify's Bone field.**，把骨骼拖到通知的“骨骼”字段上。） |

## 保存与文件

| | |
| --- | --- |
| 保存 | 顶部栏上的 **Save**，或 **Ctrl+S**。如果文件写不进去，会显示 **Save failed**（保存失败），标签保持未保存 |
| 文件 | 你创建它的文件夹里的一个 `.es_montage.nbt` 文件 |
| 一起保存的 | **Basic Settings** 里除 **Frame Rate** 和 **Snap to Frames** 以外的一切；槽位轨道、分段、通知和曲线 |
| 游戏里用到的 | 除三个预览行以外的一切 |
| 用 Java 注册的蒙太奇 | 以 **Read-only** 打开：能看、能预览，不能改 |

修改一个已经在世界里播放的蒙太奇，不会改变正在进行的播放：每次播放都保留它开始时的那个蒙太奇。下一次播放才用保存后的版本。保存之后，指名蒙太奇的调用（**Montage Stop**、**Montage Is Playing**……）仍然能找到它正在进行的播放。

## 下一步

- [分段](./sections.md)：链、循环和连招。
- [槽位与组](./slots-and-groups.md)：把蒙太奇接进图表。
