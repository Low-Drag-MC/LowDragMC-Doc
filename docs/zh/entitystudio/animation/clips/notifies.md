# 通知

**通知**是片段或蒙太奇时间轴上的一个标记，播放到它时触发：脚着地时的脚步声、一团扬尘、给事件图表的一个事件。**通知状态**则覆盖一段时间，有开始、在其中每次更新时的 tick，和结束：贯穿整个挥砍的剑光拖尾、一个「可以被打中」的窗口。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-add.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-add.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-add.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-add.en.vtt" srclang="en" label="English">
</video>
</figure>

| | 点 | 窗口（通知状态） |
| --- | --- | --- |
| 在时间轴上 | 一条短竖线加一个小方块 | 一条彩色的条，两端可以拖动 |
| 触发 | 播放头经过时触发一次 | 进入时 **Begin**（开始），在里面每次更新时 **Tick**，离开时 **End**（结束） |
| 最短 | | 1/30 秒 |
| 从哪添加 | **Add Notify...**（添加通知...） | **Add Notify State...**（添加通知状态...） |

通知是点还是窗口，由它的类型决定，而不是由长度决定：**Play Sound**（播放音效）不能拉长成窗口。

放在片段上的通知，不管片段在哪播放都会触发：单独播放、在动画图表里、在混合空间里、在蒙太奇里。放在蒙太奇上的通知，只在那个蒙太奇播放时触发。这一页讲片段上的通知；蒙太奇编辑器的通知行用法一样，蒙太奇特有的内容见[蒙太奇的通知和曲线](../montages/notifies-and-curves.md)。

## 添加通知

1. 打开一个可编辑的片段或蒙太奇。随模型导入的片段是只读的：先 **Create Editable Copy**（创建可编辑副本），见[只读片段和副本](./index.md#只读片段和副本)。
2. 在时间轴上，**Notifies**（通知）组总是至少有一条轨道，名为 `1`。
3. 在要触发的位置右键轨道 → **Add Notify...** 加一个点，或 **Add Notify State...** 加一个窗口。
4. 从子菜单里选：

   | 项 | 生成 |
   | --- | --- |
   | **New Notify...**（新建通知...）/ **New Notify State...**（新建通知状态...） | 一个名为 `Notify` 的 **Notify**（通知）/ **Notify State**（通知状态）。在检视面板的 **Name**（名称）里输入它真正的名字 |
   | 这个片段或蒙太奇里已经用过的名字 | 再一个同名的通知，这样事件图表里处理这个名字的节点也会接到它 |
   | 一个类型（**Play Sound**、**Script**（脚本）……） | 一个这个类型的通知。只能用在蒙太奇上的类型只在蒙太奇编辑器里列出 |

5. 新通知会被选中，它的设置在右边的 **Inspector**（检视面板）里打开。
6. 拖动来移动它；拖动窗口的两端来调整长度。**Save**（保存）。

通知落在你右键的位置，**Snap to Frames**（吸附到帧）开着时落在帧上（右键时按住 **Ctrl** 可以随意放）。新窗口长 1/30 秒。每次添加是一步撤销。

在轨道的空白处双击更快：直接在那里加一个名为 `Notify` 的 **Notify**。

<figure>
<img src="/assets/entitystudio/animation/notify-menu.webp" alt="通知轨道上的 Add Notify 子菜单：New Notify、Notify、Script、Play Sound、Play Photon FX">
<figcaption>右键通知轨道 → <b>Add Notify...</b></figcaption>
</figure>

### 在轨道上操作

| 要 | 做法 |
| --- | --- |
| 选中 | 点它。**Ctrl** 或 **Shift** + 点击加选或减选一个。在轨道空白处拖出方框，可以跨轨道 |
| 移动 | 拖动。选中的会一起移动，所有轨道上的都一样 |
| 调整窗口长度 | 拖它的左端或右端 |
| 精确放置 | 在检视面板里输入 **Time**（时间），窗口还有 **Duration**（持续时间） |
| 吸附 | **Snap to Frames** 开着时，拖动落在帧上，几个像素以内的关键帧、通知、播放头、0 或结尾也会吸附。按住 **Ctrl** 自由拖动 |
| 删除 | **Delete**，或右键 → **Delete Selection**（删除所选） |
| 换类型 | 右键 → **Replace with Notify...**（替换为通知...）/ **Replace with Notify State...**（替换为通知状态...）。它保留位置、轨道、颜色和触发设置；两种类型都有名字时，名字会带过去；新类型自己的设置从默认值开始。点变成窗口时长 1/30 秒，窗口变成点时失去长度 |
| 复制粘贴 | **Ctrl+C**，然后 **Ctrl+V**：粘贴到播放头处，放进你上次操作的轨道，间距不变。类型、设置、长度和触发设置都会带过来。也能粘到别的片段里 |
| 看点的名字 | 按住 **Ctrl**，或鼠标悬停（名字和时间）。窗口的名字直接显示在条里 |
| 撤销 | **Ctrl+Z** |

在只读片段上，通知可以选中和查看，但不能移动、编辑或添加。

### 骨骼和控制柄

**Bone**（骨骼）字段（Play Sound、Photon 特效通知、几种战斗窗口都有）可以输入名字，也可以从 **Skeleton Tree**（骨架树）拖一根骨骼过来（在蒙太奇编辑器里是 **Skeleton**（骨架）面板）。预览的骨架里没有的名字会变红，但会保留：片段可能本来就是给别的骨架用的。

只选中一个 **Play Photon FX**（播放 Photon 特效）或 **Timed Photon FX**（定时 Photon 特效）通知，然后在预览左边选移动、旋转或缩放工具：通知所在的位置会出现一个控制柄。把它拖到手上：移动、旋转和缩放会写回 **Location Offset**（位置偏移）、**Rotation Offset**（旋转偏移）和 **Scale**（缩放），都在骨骼自己的坐标系里。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-fx-gizmo.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-fx-gizmo.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-fx-gizmo.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-fx-gizmo.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>hand_r</code> 上的一个 <b>Play Photon FX</b>（命中爆发特效，Scale 0.3）：选中它，选移动工具，把它的控制柄往上、再沿 Z 拖：<b>Location Offset</b> 跟着变，按播放时爆发特效出现在新位置。</figcaption>
</figure>

### 预览

| 在编辑器里 | |
| --- | --- |
| 通知触发 | 预览播放经过它们时，前提是它们的 **Fire In Editor**（在编辑器中触发）开着 |
| 它们的条 | 触发时亮成黄色 |
| 暂停时拖动播放头 | 什么都不触发 |
| 声音 | 通知的 **Preview Ignore Attenuation**（预览时忽略衰减）开着时，不管相机在哪，都不带方位、以满音量播放 |
| 脚本 | 运行，**Entity**（实体）引脚上什么都没有 |
| 暂停时的特效 | **FX Scrub**（拖动时播放特效）开着时（它在预览的 **View**（视图）菜单里，默认开），移动播放头会把每个特效重播到它在那个时刻应有的进度。在通知上固定一个 **Editor Seed**（编辑器种子），每次都能得到一样的粒子 |
| 循环时的特效 | **Clear FX On Loop**（循环时清除特效）开着时（默认），每一圈都会清掉上一圈留在空中的东西 |

## 管理轨道

通知轨道是用来把通知分开放的行：声音放一条，特效放一条，玩法窗口放第三条。轨道不改变通知什么时候触发，只有一点例外：同一时刻的两个通知，上面轨道的先触发。

| 要 | 做法 |
| --- | --- |
| 加一条轨道 | **Notifies** 标题上的 **+**：在最下面加一条新轨道，名字框直接打开 |
| 重命名 | 双击轨道的标题，或右键它 → **Rename Notify Track**（重命名通知轨道）。**Enter** 确认，**Esc** 恢复原来的名字 |
| 在这里插入一条 | 右键 → **Insert Notify Track**（插入通知轨道）：新轨道占这个位置，这条和下面的都往下移 |
| 删除 | 右键 → **Remove Notify Track**（移除通知轨道）。有通知的轨道显示 **Remove Notify Track (and its N notifies)**（移除通知轨道（及其中的 N 个通知）），会把它们一起删掉。最后一条轨道不能删 |
| 把通知移到另一条轨道 | 检视面板里它的 **Track**（轨道）行 |

新轨道按编号命名：`1`、`2`、`3`。

::: tip
**Track** 行从最上面的 1 开始数，和新轨道的命名一样：**Track** 1 就是第一条轨道，不管它被改成了什么名字。
:::

<figure>
<img src="/assets/entitystudio/animation/notify-track-menu.webp" alt="右键通知轨道标题：Rename、Insert 和 Remove Notify Track">
<figcaption>右键轨道的标题。</figcaption>
</figure>

## 类型

| 类型 | 种类 | 放在 | 作用 |
| --- | --- | --- | --- |
| **Notify** | 点 | 片段、蒙太奇 | 事件图表能听到的一个名字 |
| **Notify State** | 窗口 | 片段、蒙太奇 | 一个命名窗口，事件图表能听到它开始、tick 和结束 |
| **Play Sound** | 点 | 片段、蒙太奇 | 在身体或某根骨骼处播放声音 |
| **Play Photon FX** | 点 | 片段、蒙太奇 | 在某根骨骼处启动一个 Photon 特效，之后交给它自己的时间轴 |
| **Timed Photon FX** | 窗口 | 片段、蒙太奇 | 随窗口开始和停止的 Photon 特效，还能给特效的属性做动画 |
| **Script** | 点 | 片段、蒙太奇 | 运行脚本资产的 **Anim Notify**（动画通知）入口 |
| **Script State**（脚本状态） | 窗口 | 片段、蒙太奇 | 运行脚本资产的 **Anim Notify State Begin / Tick / End**（动画通知状态开始 / 每 tick / 结束）入口 |
| **Montage Notify**（蒙太奇通知）、**Montage Notify Window**（蒙太奇通知窗口） | 点、窗口 | 蒙太奇 | 回到播放这个蒙太奇的那一方。见[只用于蒙太奇的通知](#只用于蒙太奇的通知) |
| **GameplayCue (Burst)**（Gameplay 提示，一次性）、**GameplayCue (Looping)**（Gameplay 提示，持续） | 点、窗口 | 蒙太奇 | 播放一个 Gameplay 提示。见[只用于蒙太奇的通知](#只用于蒙太奇的通知) |
| 战斗和玩法窗口 | 大多是窗口 | 片段、蒙太奇 | 见[战斗与玩法窗口](#战斗与玩法窗口) |

每个通知还都有[触发设置](#触发设置)里那些共用的行。其他模组加的类型也出现在同样的菜单里。

::: info
类型没有安装的通知（来自缺失的模组）会原样保留，画成红色，永远不会触发。
:::

### Notify 和 Notify State

最简单的两种：一个名字，别的什么都没有。它们自己什么都不做；动画蓝图的事件图表听到这个名字时做点什么。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Name** | `Notify` | 事件图表听到的名字。**On Animation Notify**（动画通知时）对应 **Notify**，**On Anim Notify State Begin / Tick / End**（动画通知状态开始时 / 每 tick 更新时 / 结束时）对应 **Notify State**；它们的 `notify` 选项和这个名字完全一致，或者为空时运行 |

由蓝图决定的事都可以用它们：窗口开着时设一个变量、数步数、切换一个层。

::: warning
名字要完全一致，大小写也算：`FootDown` 和 `footdown` 是两个通知。

它们需要事件图表。由 **Animation**（动画）组件摆姿势的对象（循环播一个片段）上没有事件图表，**Notify** 谁也通知不到。其他类型在那里能用。
:::

### Play Sound

播放头经过时，播放一次游戏里注册过的声音。

| 设置 | 默认 | 作用 | 用在 / 注意 |
| --- | --- | --- | --- |
| **Sound**（音效） | `minecraft:ui.button.click` | 声音的 id。输入可以搜索所有注册过的声音 | 脚步声用 `minecraft:block.stone.step` |
| **Preview**（预览）→ **Play**（播放） | | 把选中的声音不带方位地播一次，听听看 | |
| **Volume Multiplier**（音量倍数） | 1 | 0 到 4 | |
| **Pitch Multiplier**（音调倍数） | 1 | 0.5 到 2 | |
| **Category**（分类） | `NEUTRAL` | 它听从游戏的哪个音量滑块：`NEUTRAL` 是友好生物，`HOSTILE` 是敌对生物，`PLAYERS` 是玩家，以此类推 | 怪物的吼叫：`HOSTILE` |
| **Follow**（跟随） | 关 | 开：声音播放时跟着骨骼（或身体）移动，实体被移除时停止。关：留在触发的地方 | 快速移动的东西上的长声音 |
| **Bone** | 空 | 在哪根骨骼处播放。为空，或姿势里没有这根骨骼：实体的中心 | 脚步声用 `foot_l` / `foot_r` |
| **Preview Ignore Attenuation** | 开 | 在编辑器的预览里，不管相机在哪都不带方位、以满音量播放 | 关掉时它被放进预览场景里，通常远得听不见 |

声音在每个玩家的游戏里播放，从不在服务端播放：游戏里播放了这段动画的每个玩家都会听到一次。

### Play Photon FX

播放头经过时，启动一次 Photon 特效。之后特效按它自己的时间轴播完：通知不会停止它。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-fx.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-fx.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-fx.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-fx.en.vtt" srclang="en" label="English">
</video>
<figcaption>在 <code>swing_right</code> 的副本上：0.1 秒处 <code>hand_r</code> 上的一个 <b>Play Photon FX</b> 命中爆发特效，Scale 0.3；然后挥砍期间 <code>hand_r</code> 上的一个 <b>Timed Photon FX</b> 剑光特效，Scale 0.5。</figcaption>
</figure>

::: tip 视频里的特效
这一页里的特效（命中爆发、剑光和拖尾）都在 [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip)（7 MB）里。把它解压到游戏目录的 `ldlib2` 文件夹里，让它的 `assets` 文件夹和那里的同名文件夹合在一起，它们就会出现在 **Photon FX**（Photon 特效）的搜索里：`ares_wither_queen/hit`、`hovl_sword_slash_2` 和 `ares_wither_queen/ghost_trail`。
:::

| 设置 | 默认 | 作用 | 用在 / 注意 |
| --- | --- | --- | --- |
| **Photon FX** | 空 | 特效的 id。输入可以搜索游戏能找到的所有 `.fx` | |
| **Bone** | 空 | 在哪根骨骼处生成。为空：身体 | 扬尘用 `foot_l` |
| **Location Offset** | 0, 0, 0 | 生成在哪，在骨骼自己的坐标系里 | 也可以拖控制柄，见[骨骼和控制柄](#骨骼和控制柄) |
| **Rotation Offset** | 0, 0, 0 | 度数，在骨骼的旋转之上再转 | |
| **Scale** | 1, 1, 1 | 它的大小 | |
| **Attached**（附着） | 开 | 开：播放时跟着骨骼。关：留在生成的地方 | 留在地上的尘土就关掉 |
| **Play Rate**（播放速率） | 1 | 0 到 10。1 正常，0.5 半速，0 冻结。粒子和特效自己的时间轴一起缩放 | 大于 1 要多花模拟多出那段时间的开销；1 不额外花费 |
| **Follow Animation Rate**（跟随动画速率） | 关 | 把 **Play Rate** 乘上蒙太奇自己的播放速率，这样半速播放的蒙太奇会带着特效一起慢下来 | 只有蒙太奇有速率可读：在图表里的片段上，它保持 **Play Rate** |
| **Editor Seed** | 0 | 编辑器预览里的随机种子。0 表示每次都用新的，和在世界里一样 | 固定一个，拖动播放头时就能看到同样的粒子 |

::: warning 循环特效
选中的特效里有自己会循环的发射器时，**Photon FX** 下面会有一行红字说明：从点通知触发时，它会一直播放，直到被停止或身体消失。要会结束的特效，就用 **Timed Photon FX**。
:::

### Timed Photon FX

一个窗口：窗口打开时特效开始，关闭时特效停止，不管窗口是怎么关闭的（播完、被过渡打断、蒙太奇被停止）。

| 设置 | 默认 | 作用 | 用在 / 注意 |
| --- | --- | --- | --- |
| **Photon FX**、**Bone**、**Location Offset**、**Rotation Offset**、**Scale**、**Play Rate**、**Follow Animation Rate**、**Editor Seed** | | 和 **Play Photon FX** 上一样 | **Follow Animation Rate** 也会跟随播放途中的速率变化 |
| **Attached** | Constant 1 | 特效接受多少骨骼的移动。**Constant**（常量）1 在整个窗口里都跟着它，**Constant** 0 生成后就留在原地。用 **Curve**（曲线）可以让它在窗口里变化：从左到右是窗口的进度，从下到上是跟随的程度。在两者之间时，特效位于被放开的位置和骨骼所在位置之间的某处 | 挥砍时一直贴着剑刃、之后被放开的剑光拖尾 |
| **Destroy At End**（结束时销毁） | 关 | 窗口关闭时：开，立刻移除所有粒子；关，停止发射，让空中的粒子自然消散 | 必须随姿态一起消失的光环就开着 |
| **Animated Properties**（动画属性） | 空 | 要在窗口里做动画的特效属性列表，见下文 | |

窗口不会拉伸特效：特效按自己的速度（**Play Rate**）运行，窗口只决定它什么时候开始和停止。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/timed-fx-attached.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/timed-fx-attached.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/timed-fx-attached.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/timed-fx-attached.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>swing_right</code> 副本上 <code>hand_r</code> 的一个 <b>Timed Photon FX</b> 拖尾，预览放慢到 <b>x0.25</b>，特效的 <b>Play Rate</b> 也设为 0.25 来跟上。<b>Attached</b> 为 1 时拖尾跟着手；改成在窗口一半处从 1 降到 0 的 <b>Curve</b>，拖尾被放开，留在空中，手臂继续挥动。拖尾是上面下载包里的 <code>ares_wither_queen/ghost_trail</code>。</figcaption>
</figure>

#### Animated Properties

每一行在整个窗口里给特效中某个对象的一个属性做动画。

| 行 | 作用 |
| --- | --- |
| **Object**（对象） | 特效里的一个对象，名字是作者在特效编辑器里起的。整个特效赖以放置的那个根不在其中 |
| **Property**（属性） | 它的变换（位置、旋转、缩放）或它的某个命名设置 |
| **Color**（颜色） | 只用于颜色属性：一个颜色或一个渐变，从窗口开始变到结束 |

数值属性会在时间轴上这个通知的轨道下面多出一行曲线（每个通道一条），从特效自己的值开始。像在任何曲线行上一样给它们打关键帧，见[曲线](./curves.md)。

### Script 和 Script State

运行一个脚本资产：通知的行为是一张你写一次、放到任何片段上都能用的图表。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Script** | 空 | 触发时进入的脚本资产 |
| **Name** | 空 | 告诉脚本入口它是以什么名字触发的，也是条上显示的文字。为空：脚本自己的名字 |

脚本用这些入口来响应：

| 入口 | 运行时机 | 引脚 |
| --- | --- | --- |
| **Anim Notify** | **Script** 通知触发时 | **Name**、**Entity** |
| **Anim Notify State Begin** | **Script State** 窗口打开时 | **Name**、**Entity**、**Total Duration**（总时长，片段时间的秒数） |
| **Anim Notify State Tick** | 在里面的每次更新 | **Name**、**Entity**、**Frame Delta**（帧增量，这次更新经过的片段时间） |
| **Anim Notify State End** | 关闭时 | **Name**、**Entity**、**Reached End**（已到达结尾；被打断时为 false） |

每个入口都有一个 `notify` 选项：要响应的名字，或者留空，响应所有指向这个脚本的通知。**Entity** 是正在播放动画的实体，在编辑器预览里为空。

::: warning
同一个脚本为每个播放这个片段的实体运行：别在它的变量里存每个实体自己的状态。

脚本通知在播放这段动画的每一端都会触发：对蒙太奇来说，就是服务端和每个玩家的游戏。必须只发生一次的事（比如伤害），前面放一个 **Switch Has Authority**（按权威端切换）。只是让东西显示出来的脚本，关掉 **Trigger On Dedicated Server**（在专用服务端上触发）。
:::

## 只用于蒙太奇的通知

**Montage Notify**、**Montage Notify Window**、**GameplayCue (Burst)** 和 **GameplayCue (Looping)** 只在蒙太奇编辑器的通知菜单里提供：它们针对的是正在播放的蒙太奇，单独的片段不是蒙太奇。它们的设置、谁能听到它们，以及每个蒙太奇通知都有的 **Branching Point**（分支点）设置，见[蒙太奇的通知和曲线](../montages/notifies-and-curves.md)。听它们的蒙太奇事件见[蒙太奇事件](../montages/events.md)。

**Combo Cancel Point**（接招点）和 **Interruptible Window**（可被打断窗口）也只用于蒙太奇：连招招式在蒙太奇的接招点上接下一招，见[连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md)；要打断这一招的技能得等可被打断窗口，见[打断与缓冲](../../../../en/entitystudio/gameplay/combos/cancels-and-buffering.md)。<!-- check: point these two links at the zh chapter 7 pages once they are translated -->

## 战斗与玩法窗口

这些驱动的是战斗和移动，而不是声音或画面。每种都有很多自己的设置，在战斗一章里完整讲，其中三个连招用的见[连招](../../../../en/entitystudio/gameplay/combos/index.md)。<!-- check: point this at the zh chapter 7 page once it is translated -->简单说：

| 类型 | 种类 | 放在 | 一句话 |
| --- | --- | --- | --- |
| **Attack Window**（攻击窗口） | 窗口 | 片段、蒙太奇 | 打开期间在世界里扫掠一个攻击体积；打中的东西接收窗口的效果和事件 |
| **Tag Window**（标签窗口） | 窗口 | 片段、蒙太奇 | 播放头在里面时，身体带着一个 Gameplay 标签 |
| **Collision Window**（碰撞窗口） | 窗口 | 片段、蒙太奇 | 在窗口期间打开预制体的某些体积：举起的盾、抓取体积 |
| **Input Lock Window**（锁输入窗口） | 窗口 | 片段、蒙太奇 | 在里面时身体不能走、跳或潜行；身体在它之后移动时可以结束这个招式 |
| **Turn Window**（转向窗口） | 窗口 | 片段、蒙太奇 | 身体在里面怎么转向：不转、转向移动方向、转向控制器看的方向，或转向一个扭曲目标 |
| **Combo Window**（连招窗口） | 窗口 | 蒙太奇 | 在里面按键就接到连招的下一个招式。连招只读蒙太奇自己 **Notifies** 行上的，所以片段的通知菜单里没有它（以前放在片段上的照样能读进来，对连招不起作用）。见[连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md) |
| **Combo Cancel Point** | 点 | 蒙太奇 | 连招招式在这里接下一招，见[连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md) |
| **Interruptible Window** | 窗口 | 蒙太奇 | 技能什么时候可以打断这一招，见[打断与缓冲](../../../../en/entitystudio/gameplay/combos/cancels-and-buffering.md) |
| **Input Context Window**（输入上下文窗口） | 窗口 | 片段、蒙太奇 | 在窗口期间给玩家的按键加一个输入上下文 |
| **Motion Warping**（运动扭曲） | 窗口 | 片段、蒙太奇 | 弯曲动画的位移，让它结束在一个命名的扭曲目标上 |
| **Root Motion Scale**（根运动缩放） | 窗口 | 片段、蒙太奇 | 按轴乘动画的位移：走两倍远的突刺 |
| **Script Root Motion**（脚本根运动） | 窗口 | 片段、蒙太奇 | 脚本的 **On Root Motion**（根运动时）入口改写每次更新的位移 |

## 触发设置

选中一个通知，检视面板从上到下显示：

1. 类型自己的设置，在类型名下面（就是上面那些表）。
2. **Notify Color**（通知颜色）、**Time**、**Duration**（只有窗口有）、**Track**。
3. **Trigger Settings**（触发设置），折叠着：什么时候可以触发。
4. **Advanced**（高级），折叠着：**Fire In Editor**。

<figure style="max-width: 400px">
<img src="/assets/entitystudio/animation/notify-inspector.webp" alt="选中通知时的 Inspector：Name、Notify Color、Time、Track，然后是展开的 Trigger Settings 和 Advanced">
<figcaption>选中一个普通的 <b>Notify</b>，<b>Trigger Settings</b> 和 <b>Advanced</b> 都展开了。</figcaption>
</figure>

| 设置 | 默认 | 作用 | 用在 / 注意 |
| --- | --- | --- | --- |
| **Notify Color** | 类型的颜色 | 条在时间轴上的颜色 | 给繁忙的蒙太奇按颜色分类 |
| **Time** | 你放的位置 | 从开头算起的秒数：片段的开头，或蒙太奇的开头 | |
| **Duration** | | 只有窗口有。秒，至少 1/30 | |
| **Track** | | 它在哪条通知轨道上，最上面是 1 | |
| **Trigger Weight Threshold**（触发权重阈值） | 0.0001 | 动画在最终姿势里所占的份额低于这个值时不触发 | 见[通知与混合](#通知与混合) |
| **Trigger Chance**（触发几率） | 1 | 0 从不，1 总是：每次经过时掷一次。只有点有；窗口没有这一行 | 0.3：只在部分挥砍上发出哼声 |
| **Trigger On Dedicated Server** | 开 | 关掉时在专用服务端上跳过，那里什么都不画、什么都不播 | 只让东西显示出来的 **Script** 就关掉。声音和特效本来就从不在服务端运行 |
| **Trigger On Follower**（在跟随者上触发） | 关 | 在同步组里，也从跟随主导者的片段触发。关：只有主导者的通知触发 | 见[同步组](#同步组) |
| **Branching Point** | 关 | 只在蒙太奇编辑器里有。在蒙太奇的步进内部、在它确切的那一帧触发，而不是和其他所有东西一起在更新之后触发，这样它能在同一帧停止蒙太奇或改变它的走向 | 见[分支点](#分支点) |
| **Fire In Editor** | 开 | 编辑器预览播放时也运行 | 关掉可以让很吵的声音或脚本不在预览里出现 |

每个设置的改动是一步撤销。同时选中多个通知时不显示设置：选一个。

每次经过都按下面的顺序检查触发设置，第一项不通过就丢掉：

1. 同步组跟随者的通知会被丢掉，除非开了 **Trigger On Follower**。
2. 在专用服务端上，关了 **Trigger On Dedicated Server** 的会被丢掉。
3. 所在片段的份额低于 **Trigger Weight Threshold** 的会被丢掉。
4. 点通知掷一次 **Trigger Chance**。窗口从不掷。

## 接收通知

| 通知 | 送到 | 在哪运行 |
| --- | --- | --- |
| **Notify** | 事件图表的 **On Animation Notify** | 每个玩家的游戏 |
| **Notify State** | 事件图表的 **On Anim Notify State Begin / Tick / End** | 每个玩家的游戏 |
| 状态或过渡的通知 | 事件图表的 **On Animation Notify**，见[状态通知](../animation-blueprint/anim-graph/state-machines.md#状态通知) | 每个玩家的游戏 |
| **Montage Notify**、**Montage Notify Window** | **Play Montage**（播放蒙太奇）节点的 **On Notify Begin**（通知开始时）/ **On Notify End**（通知结束时）；**On Montage Notify Begin / End**（蒙太奇通知开始时 / 结束时）入口。见[蒙太奇事件](../montages/events.md) | 蒙太奇在哪播放就在哪 |
| **Script**、**Script State** | 脚本资产的 **Anim Notify** 入口 | 动画在哪播放就在哪 |
| **Play Sound**、Photon 特效通知、**GameplayCue** | 没有：它们自己完成工作 | 每个玩家的游戏 |

### 在事件图表里

| 入口 | 运行时机 | 输出引脚 |
| --- | --- | --- |
| **On Animation Notify** | 经过一个 **Notify** 时 | **Name** |
| **On Anim Notify State Begin** | 播放头进入 **Notify State** 时 | **Name**、**Total Duration** |
| **On Anim Notify State Tick** | 在里面的每次更新 | **Name**、**Frame Delta** |
| **On Anim Notify State End** | 离开时，或动画在里面时停止 | **Name**、**Reached End** |

每个都有一个 `notify` 选项。设成一个名字，或者留空，对所有通知都运行，再按 **Name** 分支。需要几个就放几个。它们在本次更新的动画计算完成之后、在游戏线程上运行，从不在计算姿势的中途运行。

<figure style="max-width: 640px">
<img src="/assets/entitystudio/animation/notify-event-graph.webp" alt="事件图表里有三个入口：On Animation Notify 的 notify 设为 FootDown，On Anim Notify State Begin 和 End 都设为 Swing，旁边是 Event Update">
<figcaption>三个入口，各自的那一行里输入了它要等的名字。这一行显示为 <code>notify</code>。</figcaption>
</figure>

### 通知在哪触发

| 动画由谁播放 | 它的通知在哪触发 |
| --- | --- |
| 动画图表（播放器、混合空间、状态机） | 每个玩家的游戏；图表不在服务端运行 |
| 蒙太奇 | 服务端，以及播放它的每个玩家的游戏 |
| 编辑器预览 | 编辑器，限于开了 **Fire In Editor** 的通知 |

声音、特效和事件图表只存在于玩家的游戏里，所以不管怎么设置，这些通知在服务端都什么也不做。

## 通知与混合

每次更新，ES 记下播放头经过的每个通知，以及那一刻片段在姿势里所占的份额，筛选之后才按这个顺序触发它们：

```mermaid
flowchart LR
    A["点通知触发"] --> B["关闭的窗口结束"]
    B --> C["新窗口开始"]
    C --> D["开着的窗口 tick"]
```

在同一帧交接给另一个窗口的窗口（一次挥砍接下一次）会先关闭，下一个再打开。

| 当 | 那么 |
| --- | --- |
| 片段循环 | 每个通知每一圈触发一次 |
| 播放在窗口里暂停 | 窗口保持打开 |
| 倒着播放 | 播放头经过点通知时触发它们；窗口在它的开头结束 |
| 动画在窗口里被停止或打断 | 窗口立刻结束，**Reached End** 为 false |
| 两个播放器播放同一个片段 | 窗口只打开一次；点通知每个播放器各触发一次 |

### 权重

每个片段的通知都带着它在最终姿势里所占的份额：单独播放时是 1，交叉淡化到一半时是 0.5。低于通知的 **Trigger Weight Threshold** 就不触发。默认的 0.0001 意思是「只要片段有一点分量就触发」。

| 情况 | 触发什么 |
| --- | --- |
| 状态机从 `walk_forward` 交叉淡化到 `sprint_forward` | 两个片段的通知都触发，只要两者都还有分量 |
| `locomotion` 混合空间处在 `walk_forward` 和 `trot_forward` 之间 | 每个有分量的样本按自己的份额触发自己的通知 |
| 窗口所在的片段淡出到阈值以下 | 窗口在那里结束，**Reached End** 为 false |

::: tip 脚步声响两次
混合时，走路和小跑都会播放各自的脚步声。把脚步通知的 **Trigger Weight Threshold** 调到 0.5：只有那一刻分量最大的片段会播放脚步声。或者把这些片段放进同步组，见下文。
:::

### 同步组

在同步组里，默认**只有主导者的通知会触发**：走路和小跑在同一个组里时，你只听到一套脚步声；**Trigger On Follower** 让通知也能从跟随者触发。在这里谁算主导者（包括混合空间主导的情况），见[同步组里的通知](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#同步组里的通知)。

### 蒙太奇

片段作为蒙太奇的区段播放时，它的通知也会触发，用的是蒙太奇的权重而不是混合的权重，同步组在那里不适用。蒙太奇混入混出时它的通知怎么触发，以及在动画图表没用到的槽位上会怎样，见[蒙太奇的通知和曲线](../montages/notifies-and-curves.md)。

### 分支点

片段上的通知总是排入队列：在更新过程中记下，更新之后和其他所有东西一起触发。只有蒙太奇自己通知轨道上的通知才能是**分支点**：在蒙太奇的步进内部、在它确切的那一帧触发，这样处理它的节点就能在那一帧跳到某个分段或停止蒙太奇。见[蒙太奇的通知和曲线](../montages/notifies-and-curves.md)。

## 例子：`walk_forward` 上的脚步声

`walk_forward` 在第 6 帧放下右脚，在第 18 帧放下左脚。

1. 在 `es_player` 的 cache 里右键 `walk_forward` → **Create Editable Copy**（创建可编辑副本），然后打开副本。
2. 在第 6 帧右键通知轨道 `1` → **Add Notify...** → **Play Sound**。在 **Inspector** 里：**Sound** 设为 `minecraft:block.stone.step`，**Bone** 设为 `foot_r`。
3. 展开 **Trigger Settings**，把 **Trigger Weight Threshold** 设为 0.5：只有这个片段至少占姿势的一半时才播放脚步声，所以和小跑混合时不会播放两套脚步声。
4. 复制它（**Ctrl+C**），把播放头移到第 18 帧，**Ctrl+V**：副本保留所有设置。把它的 **Bone** 改成 `foot_l`。（或者用和第一个一样的方法加第二个，同样设好阈值。）
5. **Save**。播放预览：每只脚着地时都会响一声。在任何播放这个走路的地方用这个副本，比如在 `locomotion` 混合空间里替换 `walk_forward`。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-footsteps.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-footsteps.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-footsteps.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-footsteps.en.vtt" srclang="en" label="English">
</video>
<figcaption>第 6 帧 <code>foot_r</code> 上的一个 <b>Play Sound</b>，阈值设为 0.5，复制到第 18 帧并改到 <code>foot_l</code>。播放时，每只脚着地，对应的点就亮起来（视频没有声音）。</figcaption>
</figure>

## 接下来

- [蒙太奇的通知和曲线](../montages/notifies-and-curves.md)：只用于蒙太奇的类型、分支点、蒙太奇混合时的通知。
- [曲线与变形目标](./curves.md)：随时间变化的值，而不是时刻。
- [同步标记](./sync-markers.md)：什么都不触发的路标。
