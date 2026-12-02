# 根运动

蒙太奇可以按片段里录下的位移来移动身体：突刺正好向前冲动画里那么远，翻滚结束在翻滚落地的地方。这一页讲哪些蒙太奇会移动身体、由什么来移动、位移怎样和角色自己的移动和转向结合，以及它怎样结束。片段那一侧（导入时从片段里取出什么、**Enable Root Motion**（启用根运动）、**Force Root Lock**（强制锁定根骨骼））见[根运动](../clips/root-motion.md#在蒙太奇里)。

```mermaid
flowchart LR
    C["片段的位移"] --> M["蒙太奇，第一条槽位轨道"]
    M --> V["Character Movement"]
    V --> B["身体移动"]
```

## 需要什么

| | 需要 | 在哪 |
| --- | --- | --- |
| 片段的位移 | 导入时从片段里取出来（**Extract Root Motion**（提取根运动），默认开） | [导入设置](../clips/root-motion.md#导入设置) |
| **Enable Root Motion** | 在片段上开着 | [片段上](../clips/root-motion.md#片段上的设置) |
| 蒙太奇 | 片段在它的**第一条**槽位轨道上 | [蒙太奇编辑器](./editor.md#槽位行) |
| 蓝图的 **Root Motion Mode**（根运动模式） | 在玩家的游戏里为 **Root Motion from Montages Only**（仅来自蒙太奇的根运动，默认）或 **Root Motion from Everything**（来自所有动画的根运动）；服务端忽略它，见[下文](#根运动模式和服务端) | [根运动模式](../clips/root-motion.md#根运动模式) |
| 播放 | 按引用播放：每个节点都是这样；Java 必须传引用 | [播放蒙太奇](./playing.md#java-api) |

| 规则 | |
| --- | --- |
| 哪些蒙太奇有根运动 | 任何槽位上有任何一个区段的片段开着 **Enable Root Motion** 的蒙太奇。它播放时，在默认混合模式下，它掌控身体的移动 |
| 位移从哪来 | 只来自第一条槽位轨道。其他轨道上的根运动片段，位移留在它的姿势里 |
| 根骨骼从来不动的片段 | 开着 **Enable Root Motion** 时，它把身体固定在原地：姿态（stance）就是这样播放的 |
| 一次一个 | 一个带根运动的新蒙太奇，会停掉正在移动身体的那个，不管它是哪个组 |
| 混合权重 | 不作用于位移：从第一帧起，蒙太奇就按完整的位移移动身体，不管混合到哪了 |
| 蒙太奇的播放速率 | 跟着它：速率 2 时，用一半的时间走同样的距离 |

## 由什么移动身体

| 身体上有 | 蒙太奇的位移 |
| --- | --- |
| 移动组件（**Character Movement**（角色移动）） | 作为它自己步进里的一个移动交给它。墙、斜坡和台阶会挡住它，就像挡住走路一样，高度则由移动模式决定（见下）。在服务端和玩家之间，它和其余的移动一样保持同步 |
| 没有移动组件 | 直接移动动画蓝图组件所在的对象，在它父对象的空间里移动。在预制体里，实体本身留在原地 <!-- check: AnimationBlueprintComponent.applyRootMotion moves owner.transform().localPosition, so on a prefab with no mover the model object moves away from its entity (and its hitbox); confirm this is the intended no-mover behaviour --> |
| 以 **Skin** 方式穿着的预制体（由 Minecraft 移动它） | 没有 ES 的移动组件：模型对象在玩家里面被移动。在这种预制体上播放的蒙太奇，让 **Enable Root Motion** 保持关闭 |

| 移动模式 | 是否采用蒙太奇的高度 |
| --- | --- |
| 行走 | 不采用：每一步之后，身体被放回它下方的地面上（最多往下 0.4 格）；那里没有地面，它就开始下落 |
| 下落 | 不采用：重力照样往下拉，蒙太奇横向移动身体 |
| 飞行 | 采用：往上升的蒙太奇会把身体带上去。离开地面的蒙太奇，要在飞行模式下播放 |

## 混合模式

**Play Montage**（播放蒙太奇）和 **Play Montage And Wait**（播放蒙太奇并等待）上的 **Root Motion Mix Mode**（根运动混合模式）说明位移怎样和移动本来要做的事结合：

| Root Motion Mix Mode | 蒙太奇的位移 | 用于 |
| --- | --- | --- |
| **Override All**（全部覆盖，默认） | 替换移动提出的一切：速度和转向。下落时，以及蒙太奇在结尾混出时，它不管竖直速度，所以重力照样往下拉 | 攻击、翻滚、攀爬：由动画决定身体去哪。附加速度的移动（击退、风）在它播放期间被忽略，下落时和结尾混出期间除外 |
| **Override Except Vertical Velocity**（覆盖，竖直速度除外） | 只替换水平速度：重力、还在上升的跳跃、还在托着的升降台都保留。击退照样生效 | 在空中或平台上做的招式 |
| **Override Velocity**（覆盖速度） | 替换速度和转向，和 **Override All** 一样（不转向的片段会保持朝向）。和它不同的是，即使在下落中它也替换竖直速度：直到结尾的混出开始，重力都不会往下拉 | 在空中必须自己决定高度的招式。附加速度的移动在它播放期间被忽略 |
| **Additive Velocity**（叠加速度） | 加到移动提出的速度上 | 奔跑中的一推：玩家仍然能操控 |

在结尾混出的蒙太奇，会在混出开始时把高度交还给移动（**Blend Out**（混出）为 0，或者 **Auto Blend Out**（自动混出）关着时不会）。被打断的蒙太奇不需要这样：它的位移在切断时就结束了。

## 转向

片段带着身体走时，片段掌控朝向：会转的片段会转动身体（旋转攻击让它旋转），不转的片段让朝向保持不动，所以攻击途中摄像机没法操控角色。

| 设置 | 在哪 | 默认 | 让移动也能转动身体 |
| --- | --- | --- | --- |
| **Allow Turn During Root Motion**（根运动期间允许转向） | **Character Movement** 组件 | 关 | 开：移动自己的转向和片段的转向相加，对这个身体的每个蒙太奇都是 |
| **Turn During Root Motion**（根运动时转向） | **Play Montage**、**Play Montage And Wait**，每次播放单独设 | **Character Movement's Setting**（按角色移动的设置） | **Character Movement's Setting**：按角色移动说的。**Locked**（锁定）：这次播放永远不能。**Allowed**（允许）：这次播放总是可以 |

只影响来自动画的转向：在覆盖模式下，自己提出转向的移动照样覆盖。

## 分段、跳转和速率变化

位移从播放头所在的分段读取，从位移开始时它所在的位置算起，按这次播放的速率。每次变化都会从新的地方重新开始位移：

| 发生的事 | 位移 |
| --- | --- |
| 播放从一个 **Starting Section**（起始分段）开始 | 从那个分段开始：第一帧就已经带着那个分段的位移 |
| 链接通向另一个分段，或者循环 | 在新的分段重新开始 |
| **Montage Jump To Section**（跳转到分段） | 在跳转落到的地方重新开始 |
| 用 **Montage Set Position**（蒙太奇设置位置）挪进另一个分段 | 在播放头被放到的地方重新开始。在同一个分段里挪不会重新开始 |
| **Montage Set Play Rate**（设置播放速率） | 按新的速率重新开始，所以身体和动画保持同样的步调 |

一个闪避，如果它的向后翻滚是蒙太奇的第二个分段，就从进入那个分段的那一刻起带着身体向后走，不管它在时间轴上的哪个位置。

## 位移怎样结束

| 蒙太奇 | 它的位移 |
| --- | --- |
| 播到结尾并混出 | 在混出期间继续带着身体走，一直到蒙太奇的结尾 |
| 被打断（被停止、被另一个蒙太奇切掉、它的技能结束） | 在切断那一刻停止，画面则继续淡出：下一个移动步进就是移动自己的，包括按键 |
| 被另一个根运动蒙太奇替换 | 停止；新蒙太奇的位移开始 |
| 结束（不管哪种方式） | 身体停在片段停的地方：不会按最后一帧的速度继续滑 |

## 改变位移

蒙太奇（或它的片段）上的通知窗口，会在播放头处于其中时改变位移：**Root Motion Scale**（根运动缩放）把它乘上一个倍数，**Motion Warping**（运动扭曲）把它弯过去、让它结束在一个目标上，**Script Root Motion**（脚本根运动）让脚本改写它。它们作用于由移动组件带着走的位移。见[改变位移](../clips/root-motion.md#改变位移)。

## 根运动模式和服务端

| 蓝图的 **Root Motion Mode** | 在玩家的游戏里 | 在服务端上 |
| --- | --- | --- |
| **Root Motion from Montages Only**、**Root Motion from Everything** | 蒙太奇移动身体 | 蒙太奇移动身体 |
| **Ignore Root Motion**（忽略根运动）、**No Root Motion Extraction**（不提取根运动） | 蒙太奇不移动身体 | 蒙太奇**仍然**移动身体：服务端不运行图表，总是让蒙太奇带着身体走 |

::: warning 要让蒙太奇不移动身体，就关掉它片段的 Enable Root Motion
蓝图的模式只有在运行图表的地方才知道。在服务端上，片段开着 **Enable Root Motion** 的蒙太奇不管蓝图怎么说都会移动身体，玩家的游戏也会被纠正过去。
:::

## 多人游戏中

在服务端播放的蒙太奇，移动的是由服务端移动的身体；玩家的攻击要移动这个玩家的身体，只有当玩家的游戏在一个预测键下抢先播放、而服务端也在同一个键下播放它时才行。每种情况下由谁移动身体、服务端检查什么，以及为什么位移可能被收回：[多人游戏](./multiplayer.md#根运动)。

::: info es_player.glb 的片段是原地走的
它们没有位移：玩家是由 Minecraft 自己的移动来移动的。所以用 `swing_right` 做的 `swing` 蒙太奇不会移动任何人。开着 **Enable Root Motion** 时，它会在挥砍期间把一个带 Character Movement 的身体固定住；关着时，身体继续走，所以这样的挥砍要放在[上半身槽位](./slots-and-groups.md#上半身槽位)上。要看根运动，就用一个真正有位移的片段，比如其他模型里的翻滚或突刺。
:::

<!-- media: video, montage-root-motion, a roll or lunge montage from a model whose clip really travels (not es_player.glb): played in game with Override All, the body carried forward and stopped by a wall; then with Additive Velocity while holding W, the travel added to walking -->

## 坑

| 现象 | 原因 |
| --- | --- |
| 动画冲出去了，身体留在原地 | **Enable Root Motion** 关着；或者片段在第二条槽位轨道上；或者片段导入时 **Extract Root Motion** 是关的（它的位移还在姿势里） |
| 整个蒙太奇期间身体都被固定住 | 不位移的片段开着 **Enable Root Motion**：那是一个姿态。身体该走的话就关掉它 |
| 网格体走出去又弹回来 | 位移留在了姿势里：开着提取重新导入，或者在片段上打开 **Force Root Lock** |
| 玩家的突刺被拉回来 | 在玩家的游戏里播放了，服务端却没在同一个键下播放它，见[多人游戏](./multiplayer.md#根运动) |
| 日志说 `has root motion but was played without a reference` | 从 Java 播放时没带引用：动画照播，位移不应用 |
| 日志说 `the mover's layered move group is full` | 那个身体上同时有太多移动：蒙太奇的位移被丢掉 |
| 攻击途中身体跟着摄像机转 | **Allow Turn During Root Motion** 开着，或者这次播放设成了 **Allowed** |
| 一个长招式期间身体转不动 | 正常：片段掌控朝向。这次播放用 **Allowed** |
