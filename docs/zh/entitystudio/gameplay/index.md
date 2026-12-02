# 玩法框架

身体的数值和行动是怎样保存的：它的生命值和体力、它所处的状态、它会的技能，以及其中一个技能打中东西时会发生什么。给预制体加上 **Ability System**（技能系统）组件，身体就有了 ES 的属性、效果和技能；没有这个组件的身体（比如原版僵尸）照样能受到 ES 的效果，但没有自己的技能。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/overview.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/overview.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/overview.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/overview.en.vtt" srclang="en" label="English">
</video>
<figcaption>本章做完时的 <code>my_character</code>，左键用的是连招 <code>my_combo</code>：一下火花加一次击退，三连击时毒一层层叠上去，一串接一串直到体力耗尽，冲刺和它的冷却，一刀砍中两只僵尸。</figcaption>
</figure>

## 什么在哪里

```mermaid
flowchart LR
    subgraph ASC["技能系统"]
        T["标签"]
        A["属性"]
        E["生效的效果"]
        G["授予的技能"]
    end
    G --> R["技能运行"]
    TG["瞄准"] --> R
    R --> AP["应用效果"]
    AP --> E
    E --> A
    E --> T
    T --> G
    AP --> C["提示"]
    R --> C
```

| 部分 | 是 | 详见 |
| --- | --- | --- |
| **Ability System** | 为一个身体存放下面所有东西的组件。里面有什么由服务端决定 | [技能系统](#技能系统) |
| 标签 | 某件事对身体成立期间，身体持有的、用点分隔的名字：`state.cc.stunned`、`cooldown.my.attack` | [Gameplay 标签](./tags.md) |
| 属性 | 身体的数值：`es:health`、`es:attack_power`、`es:stamina` | [属性与属性集](./attributes.md) |
| 生效的效果 | 此刻在身体上的效果：一跳一跳的毒、十秒的护甲增益、一个冷却 | [效果](./effects/index.md) |
| 授予的技能 | 身体能做的事：一次挥砍、一次冲刺、一次治疗。由按键、事件或脚本启动 | [技能](./abilities/index.md) |
| 瞄准 | 技能打中谁：一条线、一片区域、玩家选的一个点 | [瞄准](./targeting.md) |
| 提示 | 玩家看到和听到的那部分：打中处的火花、中毒的身体上冒的烟 | [Gameplay 提示](./cues.md) |

## 各个部分

### 技能系统

每个预制体一个（**Add Component**（添加组件）→ **Gameplay** → **Ability System**），通常放在根对象上。身体加载时，会得到这个组件列出的东西：属性集、技能、技能集。规则对身体提的每个问题（「它被眩晕了吗？」「它付得起吗？」「护甲有多少？」）都是在问这个组件，其他玩法部件也都通过它工作：攻击窗口通过攻击者的技能系统应用效果，**Boss Bar**（Boss 栏）读取它保存的生命值，`es:move_speed` 缩放 **Character Movement**（角色移动）。

它的九行，以及各自在哪里讲：

| 行 | 默认 | 是什么 | 详见 |
| --- | --- | --- | --- |
| **Attribute Sets**（属性集） | `es:vitals`、`es:combat`、`es:vanilla` | 身体有哪几组数值 | [属性与属性集](./attributes.md#给身体属性集) |
| **Attribute Level**（属性等级） | 1 | 这些数值起始的等级 | [属性与属性集](./attributes.md#给身体属性集) |
| **Abilities**（技能） | 空 | 给身体的技能，每个都带着启动它的输入 | [授予与激活](./abilities/granting-and-activation.md#ability-system-的行) |
| **Ability Sets**（技能集） | 空 | 现成的一组组技能和常驻效果 | [授予与激活](./abilities/granting-and-activation.md#技能集) |
| **Incoming Damage Effect**（受到伤害效果） | 空 | 身体受到的每一击都要过一遍的效果，ES 自己的和 Minecraft 的都算，在护甲之后 | [原版生命值与伤害](./vanilla-health-and-damage.md#三行设置) |
| **Incoming Healing Effect**（受到治疗效果） | 空 | 同上，用于 Minecraft 给的每一次治疗 | [原版生命值与伤害](./vanilla-health-and-damage.md#三行设置) |
| **Poise Break Effect**（破韧效果） | `es:poise_broken` | 身体的韧性被削到 0 时应用到它身上的效果：决定一次破韧持续多久 | [使用标准](./built-ins/recommended-usage.md#韧性) |
| **Clear On Death**（死亡时清理技能和效果） | 关 | 死亡时是否取消所有技能、移除所有效果 | [原版生命值与伤害](./vanilla-health-and-damage.md#死亡) |
| **Replication Mode**（复制模式） | **Full**（完整） | 身体的效果列表有多少会发给玩家的游戏 | [在脚本里应用效果](./effects/applying.md#复制模式) |

### Gameplay 标签

标签是一个用点分隔的小写名字：`state.cc.stunned`。它的层级是单向的：持有 `state.cc.stunned` 的身体也持有 `state` 和 `state.cc`，但持有 `state` 的身体并不持有 `state.cc.stunned`。规则针对标签来写，从不针对某个效果或技能的名字：「身体持有 `state.cc` 时，带 `ability.attack` 标签的技能不能启动」这条规则，对以后任何人加的任何眩晕都照样成立。标签只要有东西提到它就存在了；标签表只是给它一条注释，并让它出现在选择器里。见[Gameplay 标签](./tags.md)。

### 属性

每个属性都有一个**基础值**和一个**当前值**。基础值是永久性的改动留下的值；当前值是基础值再经过身体上各个效果加在它上面的所有修饰器之后的值。十秒的护甲增益改变的是当前值，结束时干干净净地撤掉；一次命中则永久改变生命值的基础值。属性按集分组，身体拥有给它的那些属性集里的属性。见[属性与属性集](./attributes.md)。

### 效果

效果是改变属性的唯一途径，也是给标签的常用途径。分三种：

| **Duration**（持续时间） | 做什么 | 用于 |
| --- | --- | --- |
| **Instant**（即时） | 改一次基础值，然后就结束 | 一击、药水的治疗、付出的消耗 |
| **Has Duration**（有持续时间） | 在若干秒里把它的改动保持在当前值上，然后放开 | 十秒的护甲增益、一次眩晕 |
| **Infinite**（无限） | 同上，直到有东西移除它 | 被动加成、常驻的回复 |

带 **Period**（周期）的持续效果则改为每个周期改一次基础值，就像即时效果那样：每秒咬一口的毒。见[效果](./effects/index.md)。

### 技能

技能是一张有开始、有结束的图表：播放蒙太奇，等刀刃落下的那一刻，找出前面是谁，给他们应用一个伤害效果。启动之前，会先检查它的冷却、消耗和标签；图表里的 **Commit Ability**（提交技能）节点负责付出消耗并开始冷却（连招技能在它的第一个招式开始时自己提交）。走到图表末尾并不会结束技能：**End Ability**（结束技能）才会。见[技能](./abilities/index.md)。

### 提示

提示是一次命中里只给眼睛和耳朵的那部分：粒子和声音，按 `cue.*` 标签播放。服务端从不播放它们，由每个玩家的游戏来播。见[Gameplay 提示](./cues.md)。

### 瞄准

技能的效果落到谁身上。沿视线追踪的一条线、前方的一片区域，或者玩家选定并确认的一个点：最后都变成**目标数据**，交给技能的 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果）。见[瞄准](./targeting.md)。

## 没有技能系统的身体

原版的僵尸、牛，或者别的模组的 boss，都没有技能系统，却仍然是一击最常打中的东西。ES 让效果也能作用到它们身上：

| 在没有技能系统的身体上 | |
| --- | --- |
| 即时效果 | 会生效。效果计算时从 Minecraft 读取它的护甲、生命值和攻击伤害，这一击也会经过它的护甲 |
| 持续效果和周期效果 | 也会生效：ES 在服务端替这个身体保存它们、让它们按时跳，它们对护甲、速度、攻击、最大生命值和其他关联属性的改动，在持续期间会作用到 Minecraft 自己的属性上 |
| 提示 | 在它身上一个都不播 |
| 发给玩家、存档 | 都不会 |
| 控制效果（眩晕） | 持有它们的标签，但什么也停不下来：生物照样按 Minecraft 的 AI 行动 |

这样的一击怎样被减免，以及其他差别，见[原版生命值与伤害](./vanilla-health-and-damage.md#各种身体)。

## 两端

世界运行在服务端上，单人游戏也一样；每个玩家的游戏是一个客户端。生命值、效果、标签，以及哪些技能可以运行，都由服务端决定。由玩家自己的按键启动的技能是**预测**的：它马上在玩家的游戏里启动，不等服务端。

```mermaid
flowchart LR
    K["按下按键"] --> P["玩家的游戏运行技能"]
    P --> U["请求发上去"]
    U --> S["服务端检查，运行同一张图表"]
    S --> Y["同意：两边的运行都算数"]
    S --> N["拒绝：撤销玩家这边的运行"]
```

| 谁 | 做什么 |
| --- | --- |
| 玩家的游戏 | 按键按下的那一刻，用一个新的预测键启动技能，并发出请求。它的蒙太奇、提示、标签，以及它应用到自己身体上（或一个有技能系统的身体上）的效果，都马上显示出来 |
| 服务端 | 再检查一次冷却、消耗和标签，用同一个键运行同一张图表。它做的才算数 |
| 被拒绝 | 玩家的游戏在这个键下做过的一切都被收回：效果和标签被移除，蒙太奇在 0.25 秒内淡出，这次运行结束 |
| 其他每个玩家的游戏 | 通过动画蓝图看到蒙太奇，效果和标签则按 **Replication Mode** 发来的内容看到 |
| 没有玩家操控的身体（生物） | 它的技能在服务端运行，服务端就算是操控的那一端 |

每个作者都会碰到的两条规矩：

| 规矩 | 因为 |
| --- | --- |
| 原版生物身上的效果只由服务端应用 | 对一个没有技能系统的身体，玩家的游戏做的任何事都没法收回 |
| 属性只通过效果改变 | 没有「设置属性」节点。效果可以预测、移除、堆叠、显示；直接写值就做不到 |

预测本身在多人游戏那一章里讲。每个技能怎样选择在哪里运行，见[技能](./abilities/index.md)。

## 点一下，一步一步看

第三人称下左键一点，挥向一只僵尸。下表跟着 `my_attack` 走：[第一个技能](./first-ability.md)里的那一下挥砍，加上[消耗与冷却](./abilities/costs-and-cooldowns.md)给它的消耗和冷却，以及[Gameplay 提示](./cues.md)里的火花：

| # | 发生什么 | 在哪 | 详见 |
| --- | --- | --- | --- |
| 1 | `my_combat` 把左键绑到 **Attack**（攻击，`es_attack`），它带着输入标签 `input.attack` | 玩家的游戏 | [输入上下文](../movement/input/input-contexts.md#例子：第三人称下的左键) |
| 2 | 技能系统找到 **Input Tags**（输入标签）里有 `input.attack` 的那个授予：`my_attack` 马上启动，请求发往服务端 | 玩家的游戏，然后是服务端 | [授予与激活](./abilities/granting-and-activation.md#输入标签) |
| 3 | 检查冷却、体力和标签；**Commit Ability** 扣掉体力，开始半秒的冷却 | 两端 | [消耗与冷却](./abilities/costs-and-cooldowns.md#检查与支付) |
| 4 | **Play Montage And Wait**（播放蒙太奇并等待）播放 `swing`，两端用同一个预测键 | 两端 | [技能任务](./abilities/tasks.md#蒙太奇) |
| 5 | 到 `Hit` 通知时，找出身体前方的目标 | 两端，各找各的 | [瞄准](./targeting.md#选目标的几种方式) |
| 6 | 把 `my_damage` 应用到僵尸身上 | 只在服务端 | [效果](./effects/index.md#谁能应用效果) |
| 7 | `es:damage` 变成 Minecraft 自己的受伤：僵尸闪红、掉生命值、转身冲你来 | 服务端 | [原版生命值与伤害](./vanilla-health-and-damage.md#es-的伤害) |
| 8 | `cue.hit` 在打中的地方溅出火花 | 你的游戏马上播；其他人等服务端通知 | [Gameplay 提示](./cues.md#例子：刀刃落处的火花) |
| 9 | 蒙太奇结束；**End Ability** 结束这次运行 | 两端 | [技能图表](./abilities/ability-graph.md#结束) |

从[第一个连招](./combos/first-combo.md)起，左键改为启动 `my_combo`：一个技能播完一整串挥砍，由连招图挑出每一个下一招。第 2、3 步每一串只发生一次：连招在它的第一个招式开始时，自己付出技能的消耗和冷却。每个招式也可以有自己的消耗和冷却，在那一招开始时付出。第 5 到 8 步在每个招式的 `Hit` 处都会发生。见[连招](./combos/index.md)。

## 去哪里看

| 你想要 | 读 |
| --- | --- |
| 一下会伤人的挥砍，从头做到尾 | [第一个技能](./first-ability.md) |
| 知道哪些还和 Minecraft 一样：护甲、药水、摔落伤害、死亡 | [原版生命值与伤害](./vanilla-health-and-damage.md) |
| 你自己的标签，带注释 | [Gameplay 标签](./tags.md) |
| 更多的心、一条体力条、你自己的数值 | [属性与属性集](./attributes.md) |
| 伤害、增益、毒、眩晕 | [效果](./effects/index.md) |
| 一个按键上的技能，带消耗和冷却 | [技能](./abilities/index.md) |
| 一个键上的三连击、一记重的终结招、一个能打断这一串的闪避 | [连招](./combos/index.md) |
| 命中时的火花、声音、烟 | [Gameplay 提示](./cues.md) |
| 一下打中前方所有东西的挥砍 | [瞄准](./targeting.md) |
| ES 自带的眩晕、毒、回复和标签 | [内置资产](./built-ins/index.md) |
| 冷却、消耗、眩晕、伤害、击退、韧性、回复和输入的推荐做法 | [使用标准](./built-ins/recommended-usage.md) |
| 看清技能为什么启动不了、身体上有哪些效果 | [调试玩法框架](./debugging.md) |
| 全部用 Java 来做 | [Java 中的标签、属性与效果](./java/effects.md)、[Java 中的技能与提示](./java/abilities.md)、[Java 中的连招](./java/combos.md) |

## 本章内容

| 部分 | 讲什么 |
| --- | --- |
| [第一个技能](./first-ability.md) | `my_character` 得到生命值，以及一下能打伤僵尸的左键挥砍：组件、效果、技能、授予 |
| [原版生命值与伤害](./vanilla-health-and-damage.md) | 身体有了技能系统之后变了什么：命中、治疗、死亡，以及调节 Minecraft 自己规则的调节项 |
| [Gameplay 标签](./tags.md) | 标签名、标签表、选择器、按标签写的条件、标签节点 |
| [属性与属性集](./attributes.md) | 基础值和当前值、属性集编辑器、ES 自带的属性集、哪些会作用到 Minecraft |
| [效果](./effects/index.md) | 修饰器和数值，持续时间、周期和堆叠，效果组件，公式，在脚本里应用效果 |
| [技能](./abilities/index.md) | 技能编辑器，授予和启动，消耗和冷却，图表的节点，任务 |
| [连招](./combos/index.md) | 连招图：一个技能上的一串招式，连招编辑器，下一招怎样选，终结招和蓄力，蒙太奇的窗口，取消和缓冲，多人游戏 |
| [Gameplay 提示](./cues.md) | 提示资产，以及播放提示的四种方式 |
| [瞄准](./targeting.md) | 追踪、瞄准预设、玩家瞄准 |
| [内置资产](./built-ins/index.md) | ES 自带的效果、公式和标签，怎样复制一个，以及把它们配合起来用的推荐做法 |
| [调试玩法框架](./debugging.md) | **F3 + E**、`/es debugger`、`/es` 命令、日志、常见症状 |
| [Java 中的标签、属性与效果](./java/effects.md)、[Java 中的技能与提示](./java/abilities.md)、[Java 中的连招](./java/combos.md) | 节点背后的每一个调用 |

| 你是 | 读 |
| --- | --- |
| 在编辑器里做内容 | 从[第一个技能](./first-ability.md)开始，按顺序读。每一页都在 `my_character` 上接着做 |
| 模组开发者 | 这一页、[效果](./effects/index.md)、[技能](./abilities/index.md)和[连招](./combos/index.md)，然后是三页 Java |
