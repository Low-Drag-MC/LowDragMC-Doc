# 蒙太奇

**蒙太奇**是叠在动画图表当前内容之上播放的一次性动作：一次挥剑、喝一瓶药水、一次受击反应、一次翻滚。它自己混入、播放、再混出，所以图表不需要为每个动作都准备一个状态。这一页说明蒙太奇是什么、什么时候用它、各部分怎样配合；每一部分都有自己的页面。

```mermaid
flowchart LR
    L["移动动画"] --> S["Slot: DefaultSlot"]
    M["蒙太奇：swing"] -.-> S
    S --> O["Output Pose"]
```

图表里要有一个 **Slot**（槽位）节点，作为蒙太奇可以接管的地方。这个槽位里什么都没播放时，姿势直接穿过；有蒙太奇在播放时，它按自己的混合权重盖住这个姿势。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-in-game.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-in-game.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-in-game.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-in-game.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_first_entity</code> 以 Skin 方式穿着、正在走路，在它身上播放三次 <code>swing</code>（Blend In 0.05 秒，Blend Out 0.15 秒）。在 <code>DefaultSlot</code> 上，整个身体都去挥砍，腿也为此停下；在 <b>Layered Blend Per Bone</b>（按骨骼分层混合）下面的 <code>UpperBody</code> 槽位上，腿继续走。</figcaption>
</figure>

## 蒙太奇由什么组成

| 蒙太奇有 | 是什么 | 页面 |
| --- | --- | --- |
| 槽位轨道 | 它播放到的每个槽位一行片段：`DefaultSlot`、一个上半身槽位…… | [蒙太奇编辑器](./editor.md#槽位轨道和区段) |
| 区段 | 槽位轨道上首尾相接的片段。每个区段以某个速率，把一个片段里的一段窗口播放若干次 | [区段设置](./editor.md#区段设置) |
| 分段 | 沿着时间轴的命名点。每个分段说明它之后播放哪个分段：连招、循环、结尾 | [分段](./sections.md) |
| Blend In（混入）、Blend Out（混出） | 它怎样在图表的姿势上淡入、再淡出，带一种曲线形状，可选一个按骨骼的配置 | [混入与混出](./blending.md) |
| 通知和曲线 | 它自己的，加在片段里那些之上；还有几种只有蒙太奇能带 | [通知与曲线](./notifies-and-curves.md) |
| Group（组）和 Tags（标签） | 哪些蒙太奇会互相停止，以及这是哪一类蒙太奇 | [槽位与组](./slots-and-groups.md) |

蒙太奇是你在编辑器里做的资产，也可以用 Java 做。它没有长度设置：最远的那个区段到哪，它就有多长。

## 用蒙太奇还是动画图表？

| 你想要 | 用 | 为什么 |
| --- | --- | --- |
| 走、跑、下落：身体正在做什么，每帧根据变量决定 | 动画图表里的状态机或混合空间 | 图表一直跟着变量走 |
| 由一条命令开始、自己结束的动作：攻击、喝药、挥手 | 蒙太奇 | 从脚本或技能启动，它自己结束，自己交还控制 |
| 由几个阶段组成、播放中可以操控的招式：三连击，瞄准、蓄住、放出 | 带[分段](./sections.md)的蒙太奇 | 分段可以在播放中循环、串联和改道 |
| 只有上半身做、腿继续走的事 | [上半身槽位](./slots-and-groups.md#上半身槽位)上的蒙太奇 | 这个槽位放在 Layered Blend Per Bone 下面 |
| 叠在正在播放的任何动画上的一下退缩 | [叠加蒙太奇](./additive-and-dynamic.md#叠加蒙太奇) | 叠加在上面，而不是替换 |
| 在动画的准确时刻发生的玩法：伤害窗口、输入窗口 | 带通知的蒙太奇 | 蒙太奇在服务端也运行；图表不会 |
| 带着身体移动的招式：突刺、闪避翻滚 | 片段带根运动的蒙太奇 | 蒙太奇默认会移动身体；图表里的片段不会。见[根运动](./root-motion.md) |
| 只循环一个片段，别的都不要：旗子、门 | **Animation**（动画）组件 | 没有图表、没有槽位、没有蒙太奇。见[组件](../animation-blueprint/component.md#animation-组件) |

::: info 蒙太奇在动画蓝图组件上播放
只有 **Animation Blueprint**（动画蓝图）组件能播放蒙太奇。普通的 **Animation** 组件没有槽位，不能播放。
:::

## 整个流程

```mermaid
flowchart LR
    A["蒙太奇资产"] --> P["播放：脚本、技能、Java"]
    P --> C["动画蓝图组件"]
    C --> S["Slot 节点"]
    S --> O["屏幕上的姿势"]
    C --> E["事件和通知"]
```

1. **做蒙太奇。** 资源面板 → **Animation** → **Montage**（蒙太奇）→ **Add a New Resource**（添加新资源），命名为 `swing`，把 `swing_right` 拖到它的 **DefaultSlot** 行上。见[制作蒙太奇](./editor.md#制作蒙太奇)。
2. **给图表一个槽位。** 在 `my_anim` 里，在移动动画之后、**Output Pose**（输出姿势）之前放一个 **Slot** 节点，**Slot Name**（槽位名称）设为 `DefaultSlot`。见[Slot 节点](./slots-and-groups.md#slot-节点)。
3. **播放它。** 在脚本里用 **Play Montage**（播放蒙太奇），在技能里用 **Play Montage And Wait**（播放蒙太奇并等待），或者用 Java。见[播放蒙太奇](./playing.md)。
4. **响应它。** 用 **Play Montage** 节点自己的输出、蒙太奇事件，或蒙太奇上的通知。见[蒙太奇事件](./events.md)和[通知与曲线](./notifies-and-curves.md)。
5. **多人游戏中**，决定由哪一端播放它。见[多人游戏](./multiplayer.md)。

## 本节用到的词

| 词 | 意思 |
| --- | --- |
| 播放（play） | 蒙太奇的一次运行。把 `swing` 播放两次就是两次播放，每次有自己的 **Instance Id**（实例 ID） |
| 权重（weight） | 蒙太奇此刻盖住了槽位姿势的多少：开始时从 0 上升，混入完成后为 1，结束时回到 0 |
| 混入、混出 | 权重在 **Blend In** 时间内上升、在 **Blend Out** 时间内下降 |
| 活动（active） | 已经开始、还没开始混出；暂停的、停在最后一帧的也算。已经开始混出的蒙太奇不再响应操控它的调用，见[组件函数](./playing.md#组件函数) |
| 被打断（interrupted） | 不是因为播到结尾而结束：被停止、被另一个蒙太奇顶掉、技能结束 |
| 分段（section） | 蒙太奇里有名字的一段，以及通向它之后播放的那一段的链接 |
| 槽位（slot） | 把蒙太奇的轨道和图表里某个 **Slot** 节点对上的名字 |
| 组（group） | 同一组的蒙太奇，新的一个开始时会停掉其他的 |

## 本节内容

| 页面 | 内容 |
| --- | --- |
| [蒙太奇编辑器](./editor.md) | 每个面板、预览、时间轴、槽位轨道、区段、**Basic Settings**（基本设置） |
| [分段](./sections.md) | 创建分段，链、循环、分支，**Montage Jump To Section**（跳转到分段）和 **Montage Set Next Section**（设置下一分段），一个三连击例子 |
| [槽位与组](./slots-and-groups.md) | **Slot** 节点、槽位名称、同时播放多个蒙太奇、上半身槽位、组和标签 |
| [混入与混出](./blending.md) | 混合时间和形状、混合配置、蒙太奇怎样结束、打断、停止 |
| [叠加蒙太奇与动态蒙太奇](./additive-and-dynamic.md) | 叠加在上面的蒙太奇；不做资产、把单个片段当蒙太奇播放 |
| [通知与曲线](./notifies-and-curves.md) | 蒙太奇专用的通知、分支点、混合期间的通知、蒙太奇上的曲线 |
| [播放蒙太奇](./playing.md) | **Play Montage**、**Play Montage And Wait**、组件函数、Java API |
| [蒙太奇事件](./events.md) | 开始、混入完成、分段切换、开始混出、结束、通知开始和结束 |
| [根运动](./root-motion.md) | 会移动身体的蒙太奇：混合模式、转向、由谁来移动 |
| [多人游戏](./multiplayer.md) | 谁播放蒙太奇、其他人怎样看到它、预测键 |
