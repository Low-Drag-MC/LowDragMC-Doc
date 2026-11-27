# 动画

每一帧，ES 都会为每个有动画的模型算出一个**姿势**：每根骨骼在哪里。姿势可以来自一个片段，也可以来自一张图表：它按实体在做什么混合许多片段，在上面叠播一次性的动作，再直接调整骨骼：头转向目标、脚踩在不平的地面上、头发甩动。

```mermaid
flowchart LR
    C["片段"] --> G["动画图表"]
    E["事件图表"] --> V["变量"]
    V --> G
    M["蒙太奇"] --> S["槽位"]
    G --> S
    S --> K["骨骼控制"]
    K --> O["输出姿势"]
    O --> R["渲染器"]
```

| 部分 | 是 | 读 |
| --- | --- | --- |
| 片段 | 一段录好的动作：`idle`、`walk_forward`、`swing_right` | [动画片段](./clips/index.md) |
| 动画蓝图 | 一种带两张图表的资产：事件图表算出数值，动画图表把它们变成姿势 | [动画蓝图](./animation-blueprint/index.md) |
| 变量 | 两者之间的数值：速度、方向、是不是在下落 | [变量](./animation-blueprint/variables.md) |
| 状态机 | 待机、移动、跳跃这样的状态，以及什么时候从一个转到另一个 | [状态机](./animation-blueprint/anim-graph/state-machines.md) |
| 混合空间 | 沿一个或两个数值排开的片段，按数值所在的位置混合 | [混合空间](./blend-spaces/index.md) |
| 蒙太奇 | 一次性的动作，通过槽位叠在上面播放，然后混出 | [蒙太奇](./montages/index.md) |
| 通知 | 片段时间轴上的一个标记：一个声音、一个特效、一个事件 | [通知](./clips/notifies.md) |
| 骨骼控制 | 直接移动骨骼的节点：IK、注视、物理 | [骨骼控制](./animation-blueprint/anim-graph/skeletal-controls.md) |
| 曲线 | 沿片段变化的一个带名字的数：驱动节点的强度和变形目标 | [曲线与变形目标](./clips/curves.md) |

## 两个组件

| 组件 | 播放 | 用来 |
| --- | --- | --- |
| **Animation**（动画） | 一个片段，片段设了循环就循环 | 道具、待机的装饰物、第一次试 |
| **Animation Blueprint**（动画蓝图） | 一个动画蓝图资产 | 任何要有反应的东西：角色、生物、boss |

一个对象只能有其中一个：两个都会给骨架摆姿势。把它放在骨骼上面的那个对象上，就像[第一个实体](../getting-started/first-entity.md)里的 `es_player`。两个组件的完整说明见[动画蓝图组件](./animation-blueprint/component.md)。

## 什么用什么

| 你想要 | 用 |
| --- | --- |
| 待机、走、跑按速度混合 | [混合空间](./blend-spaces/index.md) |
| 往八个方向走 | [二维混合空间](./blend-spaces/index.md#八方向移动) |
| 分开的阶段：站、移动、跳、下落、着地 | [状态机](./animation-blueprint/anim-graph/state-machines.md) |
| 挥一剑、喝一口、受击反应，叠在其他动画上面 | [蒙太奇](./montages/index.md) |
| 上半身和腿做不同的事 | [Layered Blend Per Bone](./animation-blueprint/anim-graph/blending.md#按骨骼分层混合)（按骨骼分层混合） |
| 在任何姿势上加上下瞄准 | [瞄准偏移](./blend-spaces/aim-offsets.md) |
| 什么速度下脚都不打滑 | [同步组](./animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#同步组与标记)、[Stride Warping](./animation-blueprint/anim-graph/feet-and-warping.md#步幅扭曲)（步幅扭曲） |
| 头跟着目标转 | [Look At](./animation-blueprint/anim-graph/skeletal-controls.md#注视)（注视） |
| 脚踩在台阶和斜坡上 | [Foot Placement](./animation-blueprint/anim-graph/feet-and-warping.md#脚部放置)（脚部放置）、[Leg IK](./animation-blueprint/anim-graph/ik.md#腿部-ik)（腿部 IK） |
| 会甩动的头发或尾巴 | [Anim Dynamics](./animation-blueprint/anim-graph/physics-nodes.md#动画动力学)（动画动力学） |
| 布娃娃式的肢体、把胳膊打飞的一击 | [Rigid Body](./animation-blueprint/anim-graph/physics-nodes.md#刚体)（刚体） |
| 按你自己的规则摆骨骼 | [控制绑定节点](./animation-blueprint/anim-graph/control-rig-node.md) |
| 脚步声、一团尘土 | [通知](./clips/notifies.md) |
| 换枪或骑上坐骑时换掉图表的一部分 | [动画层](./animation-blueprint/layers.md) |

## 本章内容

本章按你要编辑的东西来排：每种资产类型一节，讲它身上能设的一切；动画蓝图那一节最后讲动画图表和它的节点。

**[动画片段](./clips/index.md)**：一段录好的动作，以及放在它时间轴上的一切。

| 页面 | 内容 |
| --- | --- |
| [动画片段](./clips/index.md) | 片段从哪来、只读片段和副本、Basic Settings（基本设置） |
| [片段编辑器](./clips/clip-editor.md) | 各个面板、预览、时间轴、给骨骼打关键帧、修正、Edit in Sequence（在序列中编辑） |
| [根运动](./clips/root-motion.md) | 片段里的哪些位移会被拿出来，以及谁来移动实体 |
| [叠加片段](./clips/additive.md) | 存着差值的片段，以及量差值用的基础姿势 |
| [通知](./clips/notifies.md) | 每种通知和它的设置，以及在哪里接收 |
| [曲线与变形目标](./clips/curves.md) | 片段上的曲线、谁读它们、变形目标 |
| [同步标记](./clips/sync-markers.md) | 让混合中的片段步伐一致的标记点 |

**[混合空间](./blend-spaces/index.md)**：沿一个或两个数值排开的片段。

| 页面 | 内容 |
| --- | --- |
| [混合空间](./blend-spaces/index.md) | 编辑器、轴、采样点、八方向移动 |
| [瞄准偏移](./blend-spaces/aim-offsets.md) | 叠在任何姿势上的叠加瞄准姿势、Aim Offset 节点 |

**[蒙太奇](./montages/index.md)**：叠在图表上播放的一次性动作。

| 页面 | 内容 |
| --- | --- |
| [蒙太奇](./montages/index.md) | 蒙太奇是什么、什么时候用、完整流程 |
| [蒙太奇编辑器](./montages/editor.md) | 各个面板、Basic Settings、槽位轨道和区段 |
| [分段](./montages/sections.md) | 串联、循环、分支、跳转，一个三连击的例子 |
| [槽位与组](./montages/slots-and-groups.md) | Slot 节点、上半身槽位、组、同时播几个蒙太奇 |
| [混入与混出](./montages/blending.md) | 混合时间和曲线形状、混合配置、蒙太奇怎么结束 |
| [叠加蒙太奇与动态蒙太奇](./montages/additive-and-dynamic.md) | 叠加在上面的蒙太奇；不用蒙太奇资产直接播片段 |
| [通知与曲线](./montages/notifies-and-curves.md) | 只有蒙太奇才有的通知、分支点、蒙太奇上的曲线 |
| [播放蒙太奇](./montages/playing.md) | Play Montage（播放蒙太奇）、Play Montage And Wait（播放蒙太奇并等待）、组件函数、Java |
| [蒙太奇事件](./montages/events.md) | 开始、开始混出、结束、被打断、通知开始和结束 |
| [根运动](./montages/root-motion.md) | 蒙太奇借角色的移动来移动身体 |
| [多人游戏](./montages/multiplayer.md) | 谁来播蒙太奇、其他玩家看到什么、预测 |

**[动画蓝图](./animation-blueprint/index.md)**：一个实体的全部动画逻辑。

| 页面 | 内容 |
| --- | --- |
| [概览](./animation-blueprint/index.md) | 运行什么、按什么顺序、在哪一端和哪个线程；你的第一个蓝图 |
| [编辑器](./animation-blueprint/editor.md) | 每个面板、Basic Settings、Preview Values（预览值）、画布 |
| [变量](./animation-blueprint/variables.md) | 类型、作用域、复制、默认值、覆盖 |
| [事件图表](./animation-blueprint/event-graph.md) | 每个事件、读取实体、辅助节点、函数 |
| [动画层](./animation-blueprint/layers.md) | 层、链接层、覆盖层 |
| [Java 更新](./animation-blueprint/java-updates.md) | Vanilla Player（原版玩家）和它写的每个变量 |
| [组件](./animation-blueprint/component.md) | Animation Blueprint 和 Animation 组件的每一行 |
| [调试与性能](./animation-blueprint/debugging-and-performance.md) | 观察蓝图运行，以及每个设置的开销 |

**[动画图表](./animation-blueprint/anim-graph/index.md)**：姿势，一个节点一个节点地讲。

| 页面 | 内容 |
| --- | --- |
| [工作原理](./animation-blueprint/anim-graph/index.md) | 姿势流、引脚和连线、作为引脚的设置、alpha、错误 |
| [播放片段和混合空间](./animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md) | Sequence Player、Blend Space、同步组 |
| [混合](./animation-blueprint/anim-graph/blending.md) | 混合节点、按骨骼混合、叠加、缓存姿势、快照 |
| [状态机](./animation-blueprint/anim-graph/state-machines.md) | 状态、每项过渡设置、规则、交叉淡化 |
| [骨骼控制](./animation-blueprint/anim-graph/skeletal-controls.md) | 所有移动骨骼的节点的共同点；Modify Bone、Look At、Apply Limits、Observe Bone |
| [IK](./animation-blueprint/anim-graph/ik.md) | Two Bone IK、Leg IK、FABRIK、CCDIK、Spline IK |
| [脚部与扭曲](./animation-blueprint/anim-graph/feet-and-warping.md) | Foot Placement、Stride Warping、Orientation Warping，几个腿部节点一起用 |
| [物理节点](./animation-blueprint/anim-graph/physics-nodes.md) | Anim Dynamics 和 Rigid Body |
| [控制绑定节点](./animation-blueprint/anim-graph/control-rig-node.md) | 在动画图表里运行控制绑定 |
| [节点参考](./animation-blueprint/anim-graph/node-reference.md) | 每个动画图表节点，以及它的引脚和设置 |

## 在哪里运行

事件图表和姿势在每个玩家的游戏里算，算的是这个玩家看得到的实体。服务端让蒙太奇保持同步，所以一剑的命中会在动画说的那一刻落下；服务端上有东西需要姿势时，它也能自己算：见[客户端和服务端](./animation-blueprint/index.md#客户端和服务端)。
