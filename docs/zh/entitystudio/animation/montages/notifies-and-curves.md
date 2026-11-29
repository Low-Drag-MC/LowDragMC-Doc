# 通知与曲线

蒙太奇有自己的通知轨道和曲线，加在它片段里的那些之上，还能带片段带不了的通知类型：回调播放这个蒙太奇的那一方的通知，以及在准确的帧上起作用的**分支点**。这一页讲蒙太奇特有的部分；怎样添加和编辑通知与曲线，以及每种常用通知类型，在片段的页面里：[通知](../clips/notifies.md)和[曲线与变形目标](../clips/curves.md)。

## Notifies 行

蒙太奇编辑器的 **Notifies**（通知）行和片段的用法一样：标题上的 **+** 加一条轨道，右键轨道有 **Add Notify...**（添加通知...）和 **Add Notify State...**（添加通知状态...），拖动来移动，**Delete** 删除。见[添加通知](../clips/notifies.md#添加通知)和[管理轨道](../clips/notifies.md#管理轨道)。

| 在蒙太奇上 | |
| --- | --- |
| 时间 | 从蒙太奇开头算起的秒数，不是从片段开头 |
| 添加菜单 | 还列出下面的蒙太奇专用类型 |
| **Bone**（骨骼）字段 | 接受从 **Skeleton**（骨架）标签拖来的骨骼 |
| 吸附 | 吸附到帧、区段边缘、分段标记和蒙太奇的曲线关键帧 |
| **Trigger Settings**（触发设置） | 还多一个 **Branching Point**（分支点），见[分支点](#分支点) |
| 超出结尾 | 区段变短时，超出蒙太奇结尾的通知会被拉回来；窗口整体往回移 |

## 哪些通知会触发

| 蒙太奇播放时触发的通知 | |
| --- | --- |
| 蒙太奇自己 **Notifies** 行上的 | 会，按蒙太奇的时间 |
| 它区段的片段里的 | 会，在播放经过它们时，前提是那个槽位的 **Slot**（槽位）节点在上一帧被用到了 |
| 动画图表没用到的槽位上的 | 那个槽位的片段里的通知，在那一端的游戏里不触发（在玩家的游戏里；服务端不运行图表，会为每条槽位轨道触发它们）。蒙太奇自己那一行照样触发 |
| 处在同步组里的片段 | 不适用：蒙太奇的通知总是算作领导者的，不管 **Trigger On Follower**（在跟随者上触发）开没开 |

所以打在 `walk_forward` 上的脚步声，在蒙太奇里播放 `walk_forward` 时也会响；而不管蓝图怎样设置槽位都必须触发的伤害窗口，应该放在蒙太奇自己那一行上。

## 蒙太奇专用通知

只在蒙太奇编辑器的通知菜单里提供：它们关乎蒙太奇被播放这件事，而单独一个片段不涉及这个。

| 类型 | 种类 | 设置 | 作用 |
| --- | --- | --- | --- |
| **Montage Notify**（蒙太奇通知） | 点 | **Name**（名称） | 在启动这次播放的 **Play Montage**（播放蒙太奇）节点上触发 **On Notify Begin**（通知开始时），以及每一个 **On Montage Notify Begin**（蒙太奇通知开始时）入口 |
| **Montage Notify Window**（蒙太奇通知窗口） | 窗口 | **Name** | 同上，但有结束：打开时 **On Notify Begin**，关闭时 **On Notify End**（通知结束时） |
| **GameplayCue (Burst)**（一次性 Gameplay 提示） | 点 | **Gameplay Cue**（Gameplay 提示） | 在那一刻在身体上播放这个提示 |
| **GameplayCue (Looping)**（持续 Gameplay 提示） | 窗口 | **Gameplay Cue** | 窗口打开时加上提示，关闭时去掉，不管它是怎样关闭的 |
| **Combo Cancel Point**（接招点） | 点 | **Name** | 连招招式在这里接下一招，见[连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md) |
| **Interruptible Window**（可被打断窗口） | 窗口 | **Interruptible By**（可被谁打断） | 技能什么时候可以打断这一招，见[打断与缓冲](../../../../en/entitystudio/gameplay/combos/cancels-and-buffering.md) |

### Montage Notify 和 Montage Notify Window

| | |
| --- | --- |
| **Name** | 添加时为空。**On Notify Begin** / **On Notify End** 报告的 **Notify Name**（通知名称）就是它，蒙太奇事件的 **Notify**（通知）过滤器按它匹配，条上显示的也是它。给它起个名字：空名字永远不算打开的窗口 |
| 谁能收到 | 启动这次播放的那个 **Play Montage** 或 **Play Montage And Wait**（播放蒙太奇并等待），而且只有那一个：同时进行的两次挥砍各自收到自己的。还有身体上每一个 **On Montage Notify Begin / End** 事件入口，见[蒙太奇事件](./events.md) |
| 什么时候 | 总是[分支点](#分支点)：在它们准确的帧上，在蒙太奇的步进之内。它们没有 **Branching Point** 这一行 |
| **Is Montage Window Open**（蒙太奇窗口是否打开） | 身体上任何一个蒙太奇里有这个名字的 **Montage Notify Window** 打开着时为真。两次播放各开着一个同名窗口时分开计算：先关的那个不会关掉另一个。**Montage Notify**（一个点）从来不算打开 |
| 关闭 | 任何离开的方式都会关：播放头离开它（**Reached End**（已到达结尾）为真）、跳出去、蒙太奇在它里面被打断或结束（立刻关闭） |
| **Attack Window**（攻击窗口） | 按它的 **Name**，被同样的入口收到，就像它是一个 Montage Notify Window，也算进 **Is Montage Window Open** |

没有用 Play Montage 启动的蒙太奇（用 **Montage Play** 函数播放的、复制过来的播放）上的 Montage Notify，照样会到达 **On Montage Notify Begin** 入口；只是没有节点可以回调。

### GameplayCue (Burst) 和 GameplayCue (Looping)

| | |
| --- | --- |
| **Gameplay Cue** | 提示的标签。条上对点类型显示 `<tag> (Burst)` |
| 在谁身上播放 | 蒙太奇驱动动画的那个身体，以这个身体为发起者。蒙太奇是某个技能正在播放的那个时，提示会拿到那个技能的等级 |
| 在哪 | 在每个播放这个蒙太奇的游戏里，只在那一端：不会为它通过网络发送任何东西。在什么都不画的服务端上，提示什么都不播 |

Gameplay 提示，以及说明一个提示标签是什么样子、什么声音的资产，见[Gameplay 提示](../../../../en/entitystudio/gameplay/cues.md#from-a-montage)。<!-- check: point this at the zh chapter 7 page once it is translated -->

### Combo Cancel Point 和 Interruptible Window

两者都是给连招招式和技能用的，而不是给蒙太奇自己用：

| 通知 | 简单说 | 详见 |
| --- | --- | --- |
| **Combo Cancel Point** | 播放这个蒙太奇的连招招式在这里接下一招。蒙太奇上有好几个时，招式按 **Name** 选；不指定名字的招式在最早的那个接 | [连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md) |
| **Interruptible Window** | **Interruptible By** 列的是技能标签（`ability.dodge` 放行它下面的所有技能）。蒙太奇上一旦有了它，要打断这一招的技能在列出它的窗口之外都会被拒绝；一个都没有的蒙太奇，什么来打断都会被打断 | [打断与缓冲](../../../../en/entitystudio/gameplay/combos/cancels-and-buffering.md) |

<!-- check: point the links in this section at the zh chapter 7 pages once they are translated -->

其他战斗窗口（**Attack Window**、**Tag Window**（标签窗口）、**Input Lock Window**（锁输入窗口）、**Turn Window**（转向窗口）、**Combo Window**（连招窗口）、**Motion Warping**（运动扭曲）、**Root Motion Scale**（根运动缩放）……）也可以放在蒙太奇上；见[战斗和玩法窗口](../clips/notifies.md#战斗与玩法窗口)。**Combo Window**、**Input Lock Window** 和 **Turn Window** 怎么给连招定时，见[连招用的蒙太奇](../../../../en/entitystudio/gameplay/combos/montages-for-combos.md)。

## 分支点

普通的（排队的）通知在更新期间被记下来，更新之后和其他所有东西一起触发。**分支点**则在蒙太奇的步进内部、在它准确的位置上触发：它的处理程序做了什么（跳到某个分段、改下一分段、停止蒙太奇），这一步剩下的部分看到的就是什么。

| | 排队（默认） | 分支点 |
| --- | --- | --- |
| 触发于 | 更新之后 | 它准确的帧上，在蒙太奇的步进之内 |
| 能改变蒙太奇这一帧往哪走 | 不能 | 能 |
| 放在哪 | 片段和蒙太奇 | 只能放在蒙太奇自己的通知轨道上 |
| 哪些 | **Branching Point** 关着的任何通知 | **Montage Notify**、**Montage Notify Window** 总是；蒙太奇那一行上 **Branching Point** 开着的任何其他通知 |
| 用于 | 只做响应的东西：声音、特效、变量 | 分段跳转、连招窗口、准时停止蒙太奇 |

**Branching Point** 在通知的 **Trigger Settings** 里，只在蒙太奇编辑器里有：“在蒙太奇步进内部于其精确帧上触发，而不是排队到更新末尾——这样它就能在同一帧停止蒙太奇或改变其走向。”

::: warning
分支点不经过 **Trigger Weight Threshold**（触发权重阈值）、**Trigger Chance**（触发几率）、**Trigger On Dedicated Server**（在专用服务端上触发）或 **Trigger On Follower** 的过滤：只要蒙太奇的播放头到了它，它就触发。**Fire In Editor**（在编辑器中触发）仍然有效。
:::
<!-- check: branching points skip all four Trigger Settings filters (MontageInstance sends them straight to NotifyDispatcher.point/begin, never through NotifyQueue.add), yet the Inspector still shows the rows for them. Confirm this is intended before publishing the warning. -->

| 为什么重要 | |
| --- | --- |
| 在分段结尾处关闭的连招窗口 | 作为分支点，它的结束在蒙太奇读取这个分段的链接之前触发，所以在里面重新链接的处理程序，在这个边界上就生效 |
| 在准确的帧上停止 | 从分支点调用的 **Montage Stop**（停止蒙太奇），在蒙太奇越过它之前就起作用 |
| 很长的一帧 | 排队的通知在整个步进之后才触发；一个 0.1 秒、同时越过了窗口开头和分段结尾的步进，会把它们一起触发，已经来不及改道了 |

## 分段边界上的通知

| 通知位于 | 触发于 |
| --- | --- |
| 0 | 这次播放的第一个步进 |
| 蒙太奇的最末尾 | 蒙太奇到达结尾时 |
| 分段边界 | 作为前一个分段的结尾。在边界上结束的窗口，在蒙太奇读取链接之前关闭 |
| 链接会跳回去的那个分段的开头（循环） | 每一圈 |
| 播放开始的位置、跳转落到的位置，或 **Montage Set Position**（设置位置）放置播放头的位置 | 下一个步进。旧位置和新位置之间的通知不触发 |

## 混合期间的通知

| 蒙太奇正在 | 它的通知 |
| --- | --- |
| 混入 | 从第一帧开始触发。用来检查的权重，取步进前后两者中较大的 |
| 满权重 | 触发 |
| 在结尾混出（没被打断） | 随播放头前进继续触发；打开的窗口保持打开，直到播放头离开它们或蒙太奇结束 |
| 被打断（被停止、被另一个蒙太奇挤掉、它的技能结束） | 从切断那一刻起都不触发，即使姿势还在淡出。**Montage Notify Window** 和其他分支窗口立刻关闭，**Reached End** 为假；排队的窗口（**Notify State**（通知状态）、**Timed Photon FX**（定时 Photon 特效））在下一次更新时关闭 |
| 被它的组件冻结（**Speed**（速度）为 0） | 窗口保持打开并继续 tick；不触发新的 |
| 播放速率为 0（**Montage Set Play Rate**（设置播放速率）为 0），或者被 Java 暂停 | **Montage Notify Window** 和其他分支窗口保持打开。其他窗口（**Notify State**、**Timed Photon FX**）在下一次更新时关闭，蒙太奇再往前走时重新打开 <!-- check: MontageInstance.advance keeps queued windows alive only on a zero-length step (deltaSeconds == 0); at rate 0 or paused nothing is collected, so NotifyDispatcher ends them. Confirm, this reads like a bug (a hit-stop at rate 0 restarts a sword trail) --> |
| 倒着播 | 点在播放头经过时触发；窗口在它的结尾打开、在它的开头关闭 |
| 在其他玩家的游戏里被服务端纠正 | 往前挪：中间的通知会触发，**Montage Notify** 点除外。往回挪：都不会再次触发 |

通知的 **Trigger Weight Threshold** 是拿蒙太奇的混合权重来检查的：阈值为 0.5 的脚步声，在蒙太奇进来不到一半时就不再触发。见[权重](../clips/notifies.md#权重)。

<figure>
<img src="/assets/entitystudio/animation/montage-notify-rows.webp" alt="编辑器里的 combo 蒙太奇：分段 Hit1、Hit2、Hit3 在 swing_right、swing_left、swing_right 上方；Notifies 行上有蒙太奇通知窗口 Window1 和 Window2，以及 0.75 秒处一个 GameplayCue (Burst) 点，它被选中，检视面板里是它的 Gameplay Cue；Curves 行上展开了 WeaponTrail 曲线">
<figcaption><code>combo</code> 蒙太奇：<b>Notifies</b> 行上的 <code>Window1</code> 和 <code>Window2</code>，第三击处的一个 <b>GameplayCue (Burst)</b>（选中），以及 <b>Curves</b>（曲线）行上的一条 <code>WeaponTrail</code> 曲线。</figcaption>
</figure>

## 蒙太奇通知在哪里触发

蒙太奇在服务端和每个玩家的游戏里都会推进，所以它的通知在两边都会触发。

| 通知 | 服务端 | 每个播放它的玩家的游戏 |
| --- | --- | --- |
| **Montage Notify**、**Montage Notify Window** | 会：在那里监听的脚本能收到 | 会 |
| **Script**（脚本）、**Script State**（脚本状态） | 会（在专用服务端上，只有 **Trigger On Dedicated Server** 开着时才会，默认开） | 会 |
| **Play Sound**（播放音效）、**Play Photon FX**（播放 Photon 特效）、**Timed Photon FX** | 什么都不做 | 会 |
| **Notify**、**Notify State**（由事件图表收到） | 谁都收不到：服务端不运行事件图表 | 会 |
| **GameplayCue** | 什么都不播 | 会，只在那一端 |
| 战斗窗口 | 在那里决定 | 按每个窗口自己说的 |

在任何必须只发生一次的事情（伤害、生成）前面放一个 **Switch Has Authority**（按权威端切换），否则它会在每一端都发生。在服务端上对骨骼做命中检测（剑的攻击窗口），需要组件上的 **Server Pose Evaluation**（服务端姿势求值）→ **While a Montage Plays**（播放蒙太奇时）：默认服务端没有姿势，见[组件](../animation-blueprint/component.md#性能与服务端)。没有东西去画的身体（第一人称下玩家自己的身体）照样推进它的蒙太奇、触发它们的通知，只是按游戏 tick 而不是按帧。

## 蒙太奇上的曲线

蒙太奇有自己的曲线，在蒙太奇编辑器时间轴的 **Curves** 行上：**+** 加一条空曲线，在它的曲线里双击打关键帧。编辑方式和片段上的完全一样，读取它们的也是同样的读取方。见[给片段加曲线](../clips/curves.md#给片段加曲线)和[读取曲线](../clips/curves.md#读取曲线)。

| | |
| --- | --- |
| 时间 | 蒙太奇自己的：一条曲线可以从一个区段跨到下一个，也能穿过区段之间的空隙 |
| 权重 | 按蒙太奇的权重加进去，和蒙太奇的姿势一样。一个槽位上的几个蒙太奇加起来权重超过 1 时，每个都除以总和 |
| 蒙太奇曲线和区段片段里的同名曲线 | 蒙太奇的替换片段的：片段的那条被跳过 |
| 蒙太奇曲线和下面图表里的曲线 | 按各自的权重加在一起，和任意两条曲线一样。见[曲线怎样混合](../clips/curves.md#曲线怎么混合) |
| 混合配置 | 不适用：曲线没有骨骼，它跟着蒙太奇自己的权重 |
| 在服务端上 | 不读：曲线存在于运行图表的地方，也就是玩家的游戏里 |

| 用蒙太奇曲线来 | 因为 |
| --- | --- |
| 做一个跨越整个招式的值：`WeaponTrail` 从第一次挥砍开始到最后一次挥砍结束 | 它按蒙太奇的时间走，跨越区段 |
| 只在这个蒙太奇里覆盖某个片段的曲线：`swing_right` 播放时把 `FootIK` 设为 0 | 同名的会替换片段的 |
| 在招式中驱动一个变形目标 | 名字和变形目标相同的曲线会驱动它，见[变形目标](../clips/curves.md#变形目标) |

## 下一步

- [蒙太奇事件](./events.md)：收到蒙太奇通知的入口。
- [分段](./sections.md)：分支点通常拿来做什么。
