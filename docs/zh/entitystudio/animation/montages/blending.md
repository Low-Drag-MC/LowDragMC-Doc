# 混入与混出

蒙太奇从不会突然出现或消失：它在图表的姿势上淡入，结束或被停止时再淡出。这一页讲混合设置、按骨骼的混合配置、蒙太奇结束的每一种方式，以及打断会改变什么。

```mermaid
flowchart LR
    P["播放"] --> I["混入"]
    I --> F["满权重"]
    F --> O["混出"]
    O --> E["结束"]
```

## Blend In 和 Blend Out

**Basic Settings**（基本设置）里的 **Blend In**（混入）和 **Blend Out**（混出）是两组，每组都是同样的四行：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Time**（时间） | 0.25 | 混合用多少秒。0 就直接切入或切出 |
| **Blend Option**（混合选项） | **Hermite Cubic**（埃尔米特三次） | 混合的形状，每种都画在名字旁边。和过渡的 Blend Mode 提供的是同样十五种形状：**Linear**（线性）、**Cubic**（三次）、**Hermite Cubic**、**Sinusoidal**（正弦）、**Quadratic In Out**（二次缓入缓出）、**Cubic In Out**（三次缓入缓出）、**Quartic In Out**（四次缓入缓出）、**Quintic In Out**（五次缓入缓出）、**Circular In**（圆形缓入）、**Circular Out**（圆形缓出）、**Circular In Out**（圆形缓入缓出）、**Exponential In**（指数缓入）、**Exponential Out**（指数缓出）、**Exponential In Out**（指数缓入缓出）、**Custom**（自定义）。每种是什么样子，见 [Blend Mode](../animation-blueprint/anim-graph/state-machines.md#混合模式) |
| **Custom Curve**（自定义曲线） | 线性 | 只在选 **Custom** 时显示。从左到右是混合的进度，从下到上是蒙太奇进来了多少，限制在 0 到 1 之间。和其他曲线字段一样编辑，见[编辑曲线字段](../clips/curves.md#编辑曲线字段)。选了别的形状它也保留着，所以回到 Custom 时不会丢 |
| **Blend Profile**（混合配置） | **None**（无） | 骨架上一张按骨骼的表，按名字引用：它列出的骨骼比其余的混得更早或更重，于是握剑的手臂比腿先到位。只提供 **Time Factor**（时间系数）和 **Weight Factor**（权重系数）配置。见[混合配置](#混合配置) |

不管蒙太奇是自己结束还是被停止，混出的形状都一样；停止时可以另外指定时间。

| 形状 | 感觉 |
| --- | --- |
| **Hermite Cubic**（默认） | 缓入缓出：两头都柔和 |
| **Linear** | 自始至终匀速；能看出混合的开始和结束 |
| **Exponential Out**、**Circular Out** | 一开始快，然后稳住：适合要一下子到位的攻击 |
| **Exponential In**、**Circular In** | 一开始慢，然后变快：适合放手前多停留一会儿的收招 |

## 权重做什么

**权重**是蒙太奇盖住了它的槽位的多少：在 **Blend In** 期间从 0 升到 1，保持在 1，在 **Blend Out** 期间降到 0。

| 一个 1 秒的蒙太奇，混合 0.25 秒 | 权重 |
| --- | --- |
| 0 到 0.25 秒 | 按 **Blend In** 的形状上升 |
| 0.25 到 0.75 秒 | 1：槽位上只有这个蒙太奇。到达时触发 **On Montage Blended In**（蒙太奇混入完成时） |
| 0.75 到 1.0 秒 | 按 **Blend Out** 的形状下降。开始时触发 **On Montage Blending Out**（蒙太奇混出时） |
| 1.0 秒 | 0：没了。触发 **On Montage Ended**（蒙太奇结束时） |

| 读取权重的 | |
| --- | --- |
| 槽位里的姿势 | 蒙太奇按权重盖在源姿势上。见[槽位每帧做什么](./slots-and-groups.md#槽位每帧做什么) |
| 曲线 | 按权重加进去 |
| 通知 | 只要权重高于它们的 **Trigger Weight Threshold**（触发权重阈值，默认几乎为 0）就触发，从蒙太奇的第一帧开始。见[混合期间的通知](./notifies-and-curves.md#混合期间的通知) |
| 根运动 | **不**跟着权重：位移从第一帧起就整个应用，不管混合到哪了 |

## 短蒙太奇

用默认的 **Blend Out Trigger Time**（混出触发时间，-1），蒙太奇在结尾前 **Blend Out** 的时间处开始混出。如果那一刻来得比混入完成还早，它就永远到不了满权重：混出从混入到达的地方开始。

| `swing`（一个 `swing_right`，0.3 秒） | Blend In 0.25，Blend Out 0.25（默认） | Blend In 0.05，Blend Out 0.1 |
| --- | --- | --- |
| 混出开始于 | 0.05 秒 | 0.2 秒 |
| 那时的权重 | 约 0.1 | 1 |
| 屏幕上 | 手臂轻轻抽动一下 | 完整的挥砍 |

<!-- check: confirm in the preview that `swing` with the default 0.25 / 0.25 blends barely shows (MontageInstance.advance starts the auto blend out when 0.25 s remain) -->

::: tip 经验法则
让 **Blend In** + **Blend Out** 不超过蒙太奇的长度，快速招式要短得多。对于有几个分段的蒙太奇，混出从它结束时所在分段的结尾算起，而不是蒙太奇的结尾。
:::

## 蒙太奇怎样结束

蒙太奇沿着分段的链接一段接一段地播放。它在播到一个 **Next Section**（下一分段）为 **None** 的分段结尾时结束（见[分段](./sections.md)）。

| Auto Blend Out | Blend Out Trigger Time | 在结尾 |
| --- | --- | --- |
| 开 | -1 | 混出在结尾前 **Blend Out** 的时间处开始，正好和蒙太奇同时结束 |
| 开 | 0 或更大 | 混出在结尾前这么多秒处开始，持续 **Blend Out** 的时间。如果超出了结尾，淡出期间停在最后一帧 |
| 关 | 不用 | 蒙太奇以满权重停在最后一帧，直到有东西停止它 |

| 一个 1 秒的蒙太奇，**Blend Out** 0.25 | 混出的时间段 | 蒙太奇消失于 |
| --- | --- | --- |
| Trigger -1 | 0.75 到 1.0 秒 | 1.0 秒 |
| Trigger 0 | 1.0 到 1.25 秒，停在最后一帧 | 1.25 秒 |
| Trigger 0.5 | 0.5 到 0.75 秒 | 0.75 秒：最后四分之一永远不显示，它的通知也永远不触发 |
| **Auto Blend Out**（自动混出）关 | 自己永远不会 | 被停止时 |

::: warning 自己永远不结束的蒙太奇
**Auto Blend Out** 关掉时，蒙太奇只有被停止才结束，所以 **Play Montage**（播放蒙太奇）节点永远到不了 **On Completed**（完成时）：它收到的是 **On Interrupted**（被打断时）。停在最后一帧时，**Montage Is Playing**（蒙太奇是否在播放）回答假，**Montage Is Active**（蒙太奇是否活动）却回答真。
:::

倒着播时，蒙太奇在一个没有分段通向它的分段开头结束，混出方式一样。

## 蒙太奇结束的方式

| 什么让它结束 | 被打断 | 按什么混出 |
| --- | --- | --- |
| 播到一个不通向任何分段的分段结尾 | 否 | 它自己的 **Blend Out**，时机如上表 |
| **Montage Stop**（停止蒙太奇） | 是 | 它自己 **Blend Out** 的形状和配置，持续 **In Blend Out Time**（混出时间）秒（-1：它自己的时间） |
| 同组的另一个蒙太奇开始 | 是 | 新来者的 **Blend In**：它的时间、形状和配置。两者交叉淡化 |
| 另一个带根运动的蒙太奇开始 | 是 | 新来者的 **Blend In** |
| 播放它的技能结束或被取消，或者技能调用了 **Montage Stop** | 是 | 它自己的 **Blend Out**（或技能的 Montage Stop 要求的时间） |
| 服务端拒绝了玩家的游戏预测的技能 | 是 | 0.25 秒 |
| 在其他玩家的游戏里：服务端停止了它 | 是 | 服务端停止时用的时间 |
| 在其他玩家的游戏里：服务端的列表里已经完全没有这次播放 | 是 | 它自己的 **Blend Out** |
| **Animation Blueprint**（动画蓝图）组件被禁用，或者它的蓝图被重建 | 保持当时的状态 <!-- check: MontagePlayer.terminateAll ends plays with the interrupted flag as it stood, so a montage that was never stopped reports Interrupted false here (and Play Montage says On Completed); confirm this is intended --> | 不混出：每个蒙太奇立刻结束，触发 **On Montage Ended**，之前没有 **On Montage Blending Out** |

停止一个已经在混出的蒙太奇，只会缩短它的混合：第二次停止用更长的时间什么都不改变，也不会再报一次开始混出。

## 被打断还是没被打断

| | 播到结尾结束 | 被打断 |
| --- | --- | --- |
| **Play Montage** 报告 | **On Blend Out**（混出时），然后 **On Completed** | **On Interrupted** |
| **On Montage Blending Out**、**On Montage Ended** | **Interrupted**（被打断）为假 | **Interrupted** 为真 |
| 混出期间的通知、**Is Montage Window Open**（蒙太奇窗口是否打开） | 照样触发；打开的窗口保持打开 | 从切断那一刻起都不触发；窗口关闭。完整说明：[混合期间的通知](./notifies-and-curves.md#混合期间的通知) |
| 根运动 | 在混出期间继续带着身体走 | 在切断那一刻停止，画面则继续淡出。见[根运动](./root-motion.md#位移怎样结束) |
| 屏幕上 | 两种情况一样：姿势在混合期间淡出 | |

## 停止蒙太奇

| 调用 | 停止 |
| --- | --- |
| **Montage Stop**（组件） | 指定的蒙太奇，**Montage**（蒙太奇）为空时停止每一个正在播放的。见[组件函数](./playing.md#组件函数) |
| **Montage Stop**（技能） | 技能正在播放的那个蒙太奇，只在它仍是这个身体当前的蒙太奇时 |
| `MontagePlayer.stop` / `stopInstance`（Java） | 一个蒙太奇、所有蒙太奇，或按 id 停一次播放。见 [Java API](./playing.md#java-api) |

| **In Blend Out Time** | |
| --- | --- |
| -1（默认） | 蒙太奇自己的 **Blend Out** 时间 |
| 0 | 切断：下一次更新就没了 |
| 其他任意值 | 这么多秒，用蒙太奇自己 **Blend Out** 的形状 |

**Montage Stop** 只作用于还没开始混出的蒙太奇（见[正在混出的蒙太奇不算在播放](./playing.md#组件函数)）。它没法让一个正在混出的蒙太奇快点结束；同组的新来者可以重新给它定时，前提是新来者的 **Blend In** 比这个蒙太奇的混出时间短：这时权重从当前位置开始，在新来者的 **Blend In** 时间内淡出。

## 混合配置

**混合配置**是骨架上一张有名字的表，让某些骨骼有自己的混合：握剑的手臂比腿先到达挥砍姿势，或者最后才离开。配置在骨架编辑器里做，要在你自己的骨架上做（导入的骨架是只读的）。见[骨架](../../assets-and-import/model-assets.md#骨架)。

蒙太奇使用 **Time Factor** 和 **Weight Factor** 配置；骨骼的数值在两种配置里各代表什么（以及配置没列出的骨骼跟着蒙太奇一起混合），见 [Blend Profile](../animation-blueprint/anim-graph/state-machines.md#混合配置)。蒙太奇特有的，是一次混合用哪个配置：

| 用哪个配置 | |
| --- | --- |
| 混入时 | **Blend In** 组的 **Blend Profile** |
| 在结尾混出时，或 **Montage Stop** 时 | **Blend Out** 组的 |
| 被同组的另一个蒙太奇挤掉时 | 新来者的 **Blend In** 配置 |
| 一次混合结束之后 | 不用：满权重时每根骨骼都是蒙太奇的 |

**例子。** 在 `es_player` 骨架的一份副本上，加一个 **Time Factor** 配置 `RightArmFirst`，给 `shoulder_r` 和它下面的骨骼 0.4。用 `bow_aim_right` 做一个蒙太奇 `bow_draw`，**Blend In** 设 1 秒，把它的 **Preview Skeleton**（预览骨架）指向那份副本，再把它的 **Blend In** → **Blend Profile** 设成 `RightArmFirst`：右臂在混入进行到 40% 时就完全到位，身体其余部分在整整一秒里跟上。像拉弓这样保持住的姿势最能看出效果；在挥砍里，手臂在整个混合期间本来就一直在动，看不出它什么时候到位。在游戏里，**Animation Blueprint** 组件的 **Skeleton**（骨架）也必须是那份副本。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-blend-profile.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-blend-profile.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-blend-profile.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-blend-profile.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>bow_draw</code> 正在混入，以 x0.25 播放：<b>Blend Profile</b> 为 None 时，整个身体一起缓缓进入；用 <code>RightArmFirst</code> 时，右臂在混合进行到 40% 时就到位，其余部分随后跟上。</figcaption>
</figure>

::: warning 混合配置的坑
- **配置名是在蒙太奇所播放的骨架上查找的。** 列表里显示的是预览骨架的配置；没有这个名字的配置的骨架，会让每根骨骼一样混合，并在日志里说一次。在游戏里算数的，是 **Animation Blueprint** 组件的 **Skeleton**。
- **低于 1 的 Weight Factor 会造成跳变。** 它在混合期间让骨骼落后，但混合结束时配置就不用了，那根骨骼直接跳到满权重。要让骨骼有区别，用大于 1 的系数，或者用 **Time Factor**。
- **Time 为 0 的混合用不上配置**：切断没有交叉淡化。
- **只有姿势是按骨骼的。** 曲线、通知和 **On Montage Blended In** 那一刻都跟着蒙太奇自己的权重。
- 蒙太奇文件里写的混合遮罩，在播放时会被拒绝（记日志）：蒙太奇像没写遮罩那样混合。
:::

混合遮罩是故意不支持的：遮罩会让它没列出的骨骼完全没有权重，用遮罩混合的蒙太奇会把那些骨骼丢掉。

## 下一步

- [通知与曲线](./notifies-and-curves.md)：蒙太奇混合时会触发什么。
- [蒙太奇事件](./events.md)：上面这些时刻作为事件。
