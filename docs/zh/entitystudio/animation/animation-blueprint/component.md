# 动画蓝图组件

蓝图通过 **Animation Blueprint**（动画蓝图）组件在预制体上播放：它指定蓝图、它摆姿势的骨架，以及它怎么运行。这一页逐行讲它的每一行设置、怎么把蓝图放到预制体上、普通的 **Animation**（动画）组件，以及脚本能在这两个组件上调用的函数。

## 把蓝图放到预制体上

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-wear.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-wear.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.en.vtt" srclang="en" label="English">
</video>
</figure>

[第一个实体](../../getting-started/first-entity.md)里的 `my_first_entity` 用一个 **Animation** 组件播一个片段。要改成用 `my_anim`，并在游戏里跟着你走：

1. 在 `my_anim` 里，**Basic Settings**（基本设置）→ **Java Updates**（Java 更新）→ **+** → **Vanilla Player**（原版玩家），然后保存。这个预制体按 **Skin**（皮肤）穿，所以是 Minecraft 在移动它：这个更新按那个移动写入 `Speed`。见 [Java 更新](./java-updates.md#用在按-skin-穿着的预制体上)。
2. 打开 `my_first_entity`。在 `es_player` 上移除 **Animation** 组件（**⋯ → Remove Component**）：一个对象只能有一个动画来源。
3. **Add Component → Animation Blueprint**。从资源面板把 `my_anim` 拖到 **Blueprint**（蓝图）上。
4. 从资源面板 → **Skeleton**（骨架）页的 **cache** 文件夹，把 `es_player` 骨架拖到 **Skeleton** 上：蓝图在这副骨架上播放。
5. 把层级里的 `root` 那一行拖到 **Root Bone**（根骨骼）上，拖到那一行右边的值框里：它下面的骨骼会按名字和骨架的关节对上。
6. 保存，用 **Play as Player**（作为玩家玩）试一试。

第 4 步和第 5 步顺序随意：两个都设好时骨骼就会对上。

::: warning 没有 Skeleton 就没有动画
**Skeleton** 是必填的。没有它，什么都不会播，模型停在绑定姿势：图表的每个节点移动哪个关节，是由骨架决定的。导入的模型自带的 **Animation** 组件已经填好了它；手动添加的 **Animation Blueprint** 没有。
:::

## 每一行

<figure>
<img src="/assets/entitystudio/animation/abp-component-inspector.webp" alt="检视面板里 es_player 的 Animation Blueprint 组件">
<figcaption><code>es_player</code> 上的 <b>Animation Blueprint</b> 组件。</figcaption>
</figure>

在检视面板里，骨架的几行在前，蓝图的几行在后。

### 骨架

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Root Bone** | 由导入设置；手动添加时为空 | 骨架骨骼的最顶层对象。设好后，它下面的对象会按名字和骨架的关节对上；这些对象之后就跟着姿势走，放在某根骨骼下的东西也跟着它动 |
| **Physics Asset**（物理资产） | 无；导入时生成了物理资产就由导入设置 | 骨架的物理刚体和关节。没有自己物理资产的 **Rigid Body**（刚体）节点会模拟这一个 |
| **Disable Rigid Body Anim Node**（禁用刚体动画节点） | 关 | 开：这个实体的 **Rigid Body** 节点直接把动画传过去，什么都不模拟。用于衣服应该保持不动的角色，或人群里的角色 |
| **Kinematic Bones Update Type**（运动学骨骼更新类型） | **Skip Simulating Bones**（跳过模拟中的骨骼） | 有些刚体在模拟时，其余的是跟着动画走（**Skip Simulating Bones**），还是待在原地（**Skip All Bones**（跳过所有骨骼）） |
| **Update Joints From Animation**（关节跟随动画） | 关 | 开：每 tick，驱动朝某个位置拉的关节会瞄准动画给它的角度。驱动开着的布娃娃就会保持动画的姿势 |
| **Ignore Radial Impulse**（忽略径向冲量） | 关 | 径向冲量（爆炸的冲击）不影响这个身体 |
| **Ignore Radial Force**（忽略径向力） | 关 | 径向力不影响这个身体 |
| **Collision Preset**（碰撞预设） | **Ragdoll**（布娃娃） | 它在世界里的物理刚体（布娃娃、被一击甩出去的手臂）是什么、会撞到什么。**Ragdoll**：生物和玩家能穿过它们。**Physics Actor**（物理 Actor）：它们会挡住生物和玩家，能被站在上面、被推动，但从不被自己的实体推动 |
| **Can Character Step Up On**（可被迈上） | **(Owner)**（拥有者决定） | 走进这些刚体的生物或玩家会不会迈上去。**(Owner)**：按它的实体的身体形状说的来；角色的身体形状说不能，所以它的布娃娃会被推开，不会被爬上去。另外还有 **Yes**（能）、**No**（不能） |

普通的 **Animation** 组件上也有这些行，完全一样。物理资产和布娃娃在物理那一章讲。<!-- link: Physics chapter, when it exists -->

::: info Collision Preset 只管物理
目前攻击和追踪都会穿过布娃娃，不管它是什么预设。
:::

### 蓝图

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Blueprint** | 无 | 它运行的动画蓝图。实体运行时换掉它，新蓝图会用它自己的变量从默认值开始 |
| **Skeleton** | 无 | 蓝图在哪副骨架上播放。必填，见上 |
| **Layer Overlay**（层覆盖） | 空 | 填充这个蓝图动画层的蓝图。每个层由实现它的覆盖层填充；两个都实现了同一个层时，列表里靠下的那个填充它。改它从不会让蓝图重新开始。见[动画层](./layers.md#用另一个蓝图填充层) |
| **Speed**（速度） | 1 | 让一切播得更快或更慢：图表、蒙太奇，以及事件图表的 **Delta Time**（增量时间）。2 是两倍速，0 冻住它 |

### 性能与服务端

| 行 | 默认 | 作用 | 要注意 |
| --- | --- | --- | --- |
| **Server Pose Evaluation**（服务端姿势求值） | **Never**（从不） | 蒙太奇播放时服务端要不要给这个实体摆姿势。**Never**：服务端照样推进蒙太奇、触发它们的通知、按根运动移动身体，只是没有姿势。**While a Montage Plays**（播放蒙太奇时）：在服务端把蒙太奇叠在绑定姿势上，这样骨骼上的对象（一把剑、一个受击盒）就在动画放的位置上，可以做命中检测 | 服务端不运行蒙太奇下面的动画图表：混入和混出期间，服务端的姿势和玩家看到的不一样；中间那段是对得上的。蒙太奇播放期间，服务端每个实体每 tick 要多算一个姿势 |
| **Update Rate Optimization**（更新频率优化） | 关 | 实体在屏幕上越小，它的姿势算得越少，中间的帧用混合补上。用于人群 | 驱动玩法的动画别开它：根运动走的距离不变，但步子更粗，通知最多可能晚两帧。在编辑器的预览里从不生效。见[更新频率优化](./debugging-and-performance.md#更新频率优化) |
| **Pose Graph on Worker**（姿势图表在工作线程运行） | 开 | 动画图表在工作线程上算，和游戏并行 | 只有用 Java 写的自定义节点会碰到它自己实体以外的东西时才关掉 |
| **Event Graph on Worker**（事件图表在工作线程运行） | 开 | 里面的一切都允许时，Java 更新和事件图表也在工作线程上运行 | 有些节点和 Java 更新无论如何都会让它留在主线程（**Vanilla Player** 就是），有些写入的东西需要把它关掉：见[工作线程](./index.md#工作线程) |

这些设置各花多少、省多少：[调试与性能](./debugging-and-performance.md#性能)。

### 蓝图覆盖

蓝图标成 **Exposed**（公开）的每个变量一行：这个预制体自己的值，配上它类型对应的编辑控件。空着的行用蓝图的默认值。蓝图什么都没公开时，这个标题是隐藏的。见[变量](./variables.md#蓝图覆盖)。

## Animation 组件

普通的 **Animation** 组件播一个片段，没有图表。导入的模型带的就是它，这样模型马上就能动。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| 骨架的几行 | | 和上面一样：**Root Bone**、**Physics Asset**…… |
| **Clip**（片段） | 由导入设置：模型的第一个片段 | 它播的片段。循不循环是片段自己的设置 |
| **Skeleton** | 由导入设置 | 它在哪副骨架上播放 |
| **Speed** | 1 | 片段播多快 |

| | **Animation** | **Animation Blueprint** |
| --- | --- | --- |
| 播放 | 一个片段 | 一整张图表：混合、状态机、层 |
| 蒙太奇 | 不能 | 能，通过 **Slot**（槽位）节点 |
| 带名字的通知 | 没人听得到：没有事件图表 | 事件图表的 **On Animation Notify**（动画通知时） |
| 对实体有反应 | 没有 | 有 |
| 用来 | 道具、旗子、门、待机的装饰物、第一次试 | 角色、生物、boss：任何要有反应的东西 |

一个对象只能有其中一个。要换，就移除 **Animation** 组件，加上 **Animation Blueprint**，再照[上面的步骤](#把蓝图放到预制体上)设好它的 **Skeleton** 和 **Root Bone**。

## 脚本函数

脚本（以及蓝图自己的事件图表）能在 **Animation Blueprint** 组件上调用的函数。在 **Add Node**（添加节点）里按名字搜。

### 蒙太奇

蒙太奇函数（**Montage Play**（播放蒙太奇）、**Montage Stop**（停止蒙太奇）、**Montage Jump To Section**（蒙太奇跳到分段）、**Montage Set Next Section**（蒙太奇设置下一分段）、**Montage Is Playing**（蒙太奇是否在播放）、**Montage Is Active**（蒙太奇是否活动）、**Is Any Montage Playing**（是否有蒙太奇在播放）、播放速率和位置的读取与设置、**Montage Get Current Section**（蒙太奇获取当前分段）、**Is Montage Window Open**（蒙太奇窗口是否打开））连同每个引脚都列在[播放蒙太奇](../montages/playing.md#组件函数)里。

### 其他

| 函数 | 接收 | 作用 |
| --- | --- | --- |
| **Save Pose Snapshot**（保存姿势快照） | 一个名字 | 把此刻画出来的姿势存在这个名字下，给蓝图的 **Pose Snapshot**（姿势快照）节点用：一个爬起来的身体从它布娃娃躺着的样子混出来。用同一个名字再存一次会替换它 |
| **Reset Anim Instance Dynamics**（重置动画实例动力学） | **Teleport Physics**（传送物理）或 **Reset Physics**（重置物理） | 手动移动身体之后，在下一次更新时重置它的 **Rigid Body** 节点。**Teleport Physics** 让刚体保持当前悬着的样子一起带过去；**Reset Physics** 把它们放回动画的姿势，静止 |

骨架的物理（布娃娃、冲量、约束）有它自己的函数，两个组件上都有；见物理那一章。<!-- link: Physics chapter, when it exists -->

### Animation 组件上的

| 函数 | 作用 |
| --- | --- |
| **Play**（播放） | 从当前位置播放片段 |
| **Pause**（暂停） | 停在当前位置 |
| **Stop**（停止） | 停下并回到开头 |
| **Is Playing**（是否在播放） | 它是不是在往前走 |
| **Get Position**（获取位置） | 播放头在哪，单位秒 |
| **Set Position**（设置位置） | 移动播放头；开着触发通知（默认开）时，跳过的通知会触发。往回跳什么都不触发 |
| **Set Animation**（设置动画） | 换上另一个片段，停在它的开头，速度为 1 |
| **Play Animation**（播放动画） | 换上一个片段并从头播放；再给同一个片段会从头重新开始 |

脚本也能读取和设置它的 **Speed**。

## 下一步

- [调试与性能](./debugging-and-performance.md)：在游戏里观察一个实体上的蓝图运行。
