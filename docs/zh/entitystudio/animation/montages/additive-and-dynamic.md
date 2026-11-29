# 叠加蒙太奇与动态蒙太奇

普通蒙太奇的两种变体。**叠加蒙太奇**把自己的动作加在图表正在播放的内容之上，而不是替换它：奔跑时的一下退缩。**动态蒙太奇**是不做蒙太奇资产、直接当蒙太奇播放的单个片段：技能的 **Play Anim And Wait**（播放动画并等待）做的就是这个。

## 叠加蒙太奇

当播放头下的片段是**叠加**片段时，蒙太奇就是叠加的：这种片段的姿势是相对某个基础姿势的差值，而不是姿势本身。蒙太奇本身没有设置表明这一点；由片段的 **Additive**（叠加）设置决定。见[叠加片段](../clips/additive.md)。

| | 普通蒙太奇 | 叠加蒙太奇 |
| --- | --- | --- |
| 槽位的 **Source**（源）分支 | 被蒙太奇的权重盖住，满权重时不更新 | 保持满权重，继续播放 |
| 蒙太奇的姿势 | 按它的权重替换源姿势 | 它的差值按它的权重加到结果上 |
| 退缩下面的奔跑 | 退缩播放期间停住 | 继续跑，退缩叠在上面 |
| 在槽位里的顺序 | 先混合 | 槽位里所有普通蒙太奇混合完之后再加上去 |

| 片段的 **Additive** | 怎样叠加 |
| --- | --- |
| **Local space**（局部空间） | 每根骨骼的差值在它父骨骼的空间里加上去：退缩跟着下面的骨骼一起动 |
| **Mesh space rotation**（网格体空间旋转） | 旋转差值在模型的空间里加上去：不管下面的脊柱怎么动，倾斜在世界里始终是同样的倾斜 |

### 例子：走路时的退缩

`es_player.glb` 里的 `hurt` 是普通片段。把它做成叠加的，受击时播放一次，可以叠在任何动作上：

1. 做叠加副本 `hurt_additive`（**Additive** 设 **Local space**，**Base Pose**（基础姿势）设 **Frame of this animation**（本动画的帧），**Base Frame**（基础帧）0），做法同[例子：走路时的退缩](../clips/additive.md#例子：走路时受击抖动)的第 1、2 步。
2. 做一个蒙太奇 `hurt_flinch`。把 `hurt_additive` 拖到 **DefaultSlot** 上。**Blend In**（混入）的 **Time**（时间）设 0.05，**Blend Out**（混出）的 **Time** 设 0.15。
3. 在角色走路时播放 `hurt_flinch`，比如从收到受击的脚本里播放：走路继续，身体在上面猛地往后一缩，一次。

同一个片段做成普通蒙太奇（`hurt` 放在 **DefaultSlot** 上），会在它播放期间让走路停住：槽位把整个姿势都交给了它。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-additive-flinch.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-additive-flinch.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-additive-flinch.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-additive-flinch.en.vtt" srclang="en" label="English">
</video>
<figcaption>走路中：<code>hurt</code> 作为 <code>DefaultSlot</code> 上的普通蒙太奇，在播放期间占据整个身体；用 <code>hurt_additive</code> 做的 <code>hurt_flinch</code> 叠在上面，腿继续走。</figcaption>
</figure>

### 规则

| 情况 | 结果 |
| --- | --- |
| 一条槽位轨道里混着叠加区段和普通区段 | 按播放头下的那个区段逐个决定：蒙太奇在播放中会在替换和叠加之间切换 |
| 同一个槽位上，叠加蒙太奇和普通蒙太奇并存 | 都播放。它们的权重加起来超过 1 时，每个都除以总和，叠加的那个也一样，所以退缩会被冲淡 |
| 叠加蒙太奇上的混合配置 | 按骨骼应用到加上去的差值上；这时不除以总和 |
| 它的根运动 | 没有：差值不带位移 |
| 它的通知 | 和任何蒙太奇的一样 |
| 它的曲线 | 按蒙太奇的权重加进去，取片段上打关键帧的值 <!-- check: SlotNode.contributeCurves samples an additive segment's curves as plain values, while clips/additive.md says an additive clip's curves become differences (that is the Apply Additive path); confirm which a montage should do --> |
| 找不到它的 **Base Animation**（基础动画）片段 | 改为相对骨架的绑定姿势计算差值，日志里说一次 |
| 在服务端上，**Server Pose Evaluation**（服务端姿势求值）设为 **While a Montage Plays**（播放蒙太奇时） | 差值加在骨架的绑定姿势上，因为那里没有图表的姿势 |

::: tip 叠加还是上半身槽位？
[上半身槽位](./slots-and-groups.md#上半身槽位)把一部分骨骼完全交给蒙太奇。叠加蒙太奇让每根骨骼都变一点，其余的动画照样活着。受击反应、后坐、呼吸：用叠加。挥剑：用上半身槽位。
:::

动画图表里的叠加（**Apply Additive**（应用叠加）、**Apply Mesh Space Additive**（应用网格体空间叠加）、**Make Dynamic Additive**（构建动态叠加）），见[混合](../animation-blueprint/anim-graph/blending.md#叠加动画)。

## 动态蒙太奇

**动态蒙太奇**是当蒙太奇播放的一个片段，按一份配方当场做出来：片段、槽位、两个混合时间，以及播放几次。不会做出或保存任何资产；每台播放它的机器都用自己那份片段做出同样的蒙太奇。

| 按配方做出的 | |
| --- | --- |
| 槽位轨道 | 一条，在指定的槽位上 |
| 区段 | 每完整播放一次就是一个片段；不到一次就播一部分；最后一次完整播放之后的零头，在结尾加上片段相应的那一部分 |
| 分段 | 一个，**Default**，位于 0 |
| **Blend In**、**Blend Out** | 给定的时间，**Hermite Cubic**（埃尔米特三次），没有混合配置 |
| **Auto Blend Out**（自动混出）、**Blend Out Trigger Time**（混出触发时间） | 开、-1 |
| **Group**（组） | 总是 `DefaultGroup`：播放一个会停掉 `DefaultGroup` 的蒙太奇 |
| 名字和引用 | 写出来的配方：`dynamic_montage(<slot>;<blend in>;<blend out>;<play count>;<clip>)`。蒙太奇事件报告的 **Montage**（蒙太奇）和 **Montage Ref**（蒙太奇引用）就是它 |
| 最长 | 一小时；放不下的播放次数在那里截断 |

| 用动态蒙太奇 | 用蒙太奇资产 |
| --- | --- |
| 一个片段，从技能里播放一次或几次 | 几个片段、分段、链接 |
| 不需要蒙太奇专用通知 | **Montage Notify**（蒙太奇通知）、战斗窗口、蒙太奇上的 Gameplay 提示 |
| | 混合形状或混合配置、单独的组、标签 |

### Play Anim And Wait

一个技能任务：它把一个片段当蒙太奇播放，并等它播完。和 **Play Montage And Wait**（播放蒙太奇并等待）一样，这个蒙太奇成为技能正在播放的那一个，所以技能自己的 **Montage Jump To Section**（跳转到分段）、**Montage Set Next Section Name**（设置下一分段名）和 **Montage Stop**（停止蒙太奇）都作用于它。它在技能系统所在的对象上播放：用那个对象的动画蓝图，没有的话用它下面的第一个。

| 输入 | 默认 | 作用 |
| --- | --- | --- |
| **Task Instance Name**（任务实例名） | 空 | 用来结束或取消这个任务的名字 |
| **Anim Sequence**（动画序列） | | 片段 |
| **Slot Name**（槽位名称） | 空 | 它在哪个槽位上播放。**必填**：留空的话什么都不播，日志说 `no slot named — name the Slot node it is to play on`，任务报 **On Cancelled**（被取消时） |
| **Blend In Time**（混入时间） | 0.25 | 秒 |
| **Blend Out Time**（混出时间） | 0.25 | 秒 |
| **In Play Rate**（播放速率） | 1 | 多快 |
| **Start Time Seconds**（开始时间，秒） | 0 | 从哪开始 |
| **Stop When Ability Ends**（技能结束时停止） | 开 | 如果技能先结束，而蒙太奇仍是技能的，就停止它 |
| **In Play Count**（播放次数） | 1 | 片段播放几次；2.5 就播两次半；要大于 0 |

| 输出 | 触发于 |
| --- | --- |
| **On Blend In**（混入完成时） | 混入完成 |
| **On Blend Out**（混出时） | 它在结尾开始混出 |
| **On Completed**（完成时） | 它播到结尾并混出完毕。任务结束 |
| **On Interrupted**（被打断时） | 有东西把它截短了，或者蒙太奇还是技能自己的时候技能被取消了。任务一直等到蒙太奇结束 |
| **On Cancelled** | 它没法播放（然后等到技能结束），或者任务按名字被取消了（蒙太奇继续播放） |

它没有通知输出：动态蒙太奇没有蒙太奇通知。片段自己的通知照常触发。

| 和 Play Montage And Wait 比 | |
| --- | --- |
| 被打断 | 报 **On Interrupted**，要等蒙太奇结束才离开；Play Montage And Wait 会立刻结束 |
| 开始混出之后被切断 | **On Interrupted** 和 **On Completed** 都不报 |
| 哪个蒙太奇算“它自己的” | 用同一个片段做的任何一个：同一个技能里较早的任务，可能停掉这个片段较新的一次播放 |
| 组、预测键、根运动混合 | 不能选：`DefaultGroup`、技能自己的键、**Override All**（全部覆盖） |

这个任务在技能里怎么用，见[技能任务](../../../../en/entitystudio/gameplay/abilities/tasks.md#montages)；技能本身见[技能](../../../../en/entitystudio/gameplay/abilities/index.md)。<!-- check: point these two links at the zh chapter 7 pages once they are translated -->

### 其他把片段当蒙太奇播放的地方

| | |
| --- | --- |
| 序列的动画轨道 | 把轨道上的每个片段，当作轨道槽位上的动态蒙太奇来播放，播放足够多次以填满那一段 |
| Java | `new DynamicMontage(clipRef, "DefaultSlot", 0.1f, 0.2f, 1f).ref()` 是一个引用，资产库会把它变成蒙太奇，就像对蒙太奇文件的引用那样。见 [Java API](./playing.md#java-api) |

### 坑

| 现象 | 原因 |
| --- | --- |
| 什么都不播，马上报 **On Cancelled** | **Slot Name** 为空、片段找不到或没有长度，或者播放次数小于等于 0。日志会说是哪个 |
| 在播放但什么都不显示 | 图表里没有指定槽位的 **Slot**（槽位）节点，见[槽位与组](./slots-and-groups.md#蒙太奇不显示时) |
| 它停掉了另一个蒙太奇 | 它在 `DefaultGroup` 里。给另一个蒙太奇单独一个组 |
| 按名字的事件过滤器从来匹配不上 | 它的名字是那串长长的配方文字，不是片段的名字。按标签过滤也不行（它没有标签）：让过滤器留空，比较 **Montage Ref** |
