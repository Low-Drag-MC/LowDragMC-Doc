# Gameplay 标签

Gameplay 标签是一个用点分隔的名字，比如 `state.cc.stunned`，用来说明身体或资产的某件事，而且每条规则都能来问。这一页讲标签是干什么用的、它们怎样和属性、效果配合，ES 自带的标准名字以及怎样给自己的标签起名，标签表，标签选择器，按标签写的条件，以及读取和修改标签的节点。每一个标准标签的逐条说明在[内置标签](./built-ins/tags.md)里。

## 为什么要用标签

战斗里的大多数规则都是一个问题：身体现在能挥砍吗？这次眩晕能生效吗？毒还能接着跳吗？要是问「身体上有没有 `es:stun` 这个效果」，每条规则就都绑死在一个资产上，别人做的眩晕会从所有规则里漏过去。所以 ES 问的是一个名字：

- 任何让身体眩晕的东西，在眩晕持续期间都给它 `state.cc.stunned` 标签。
- 任何在意这件事的东西，都去问 `state.cc.stunned`，或者问 `state.cc`，表示任何一种控制。

两边都不需要知道对方。另一个模组的眩晕能挡住你的挥砍；你的免疫能挡住它的眩晕。这只有在大家都用同样的名字时才行得通，所以 ES 自带一套[标准](#标准)，这一章也请你使用它。

标签做四种事：

| 用途 | 例子 | 标签在哪 | 持续多久 |
| --- | --- | --- | --- |
| 身体现在是什么状态 | `state.cc.stunned`、`cooldown.my.attack`、`mover.is_in_air` | 在身体上，有计数 | 只要有效果、正在运行的技能、动画窗口或移动系统还持有它 |
| 资产是什么 | 挥砍上的 `ability.attack`，毒上的 `effect.debuff` | 在技能或效果上，在它的 **Asset Tags**（资产标签）里 | 资产怎么写就怎么算 |
| 发生了什么 | `event.death`、`event.hit.taken` | 发给某一个身体的 **Ability System**（技能系统）一次，带着是谁做的、有多少 | 从不持有：送到就没了 |
| 别的东西的名字 | `input.attack`（一个按键）、`data.damage`（一个数值）、`cue.hit`（一种画面）、`team.monsters`（一个阵营） | 在提到那个东西的任何地方 | |

持有的标签像一盏灯，只要有东西让它亮着就一直亮着。事件像一声铃，响一下就完：之后没有什么要摘掉的。

::: tip 用 `data.damage` 还是 `effect.damage`？
`data.damage` 是一个数值的名字：「多少伤害」，由应用效果的一方填上，由伤害公式读取。`effect.damage` 给效果分类：「这个效果会造成伤害」，供免疫、移除和查询按它找到效果。一个给数值起名，一个给资产分类。
:::

## 标签、属性与效果

三部分一起工作。效果是改动东西的那一方；标签和属性是被改动的东西。

| 部分 | 是 | 例子 | 由谁改变 | 由谁读取 |
| --- | --- | --- | --- | --- |
| 属性 | 身体的一个数值 | `es:health` 20，`es:armor` 4 | 只有效果 | 公式、消耗、血条、脚本 |
| 标签 | 身体持有的、或资产带着的一个名字 | `state.poisoned` | 授予它的效果、正在运行的技能、动画窗口、移动系统、脚本 | 技能、效果、AI、连招的接法、脚本 |
| 效果 | 应用到身体上的一个模板：改属性、授予标签、阻止或取消技能 | `es:stun`、`my_poison` | 由技能、攻击窗口、脚本、命令应用 | |

```mermaid
flowchart LR
    AP["应用效果"] --> AT["属性改变"]
    AP --> TG["身体持有标签"]
    TG --> AB["技能能否启动"]
    TG --> EF["效果能否生效"]
    TG --> AI["AI 和脚本做决定"]
    AB --> AP
```

效果通过属性改变数值，通过标签改变状态。技能、AI 和其他效果都按标签做决定。属性见[属性与属性集](./attributes.md)；效果见[效果](./effects/index.md)。

### 一次眩晕，从头到尾

由一击应用的内置 `es:stun`，能让你看到每一部分都在起作用。

| # | 发生什么 | 靠的是 |
| --- | --- | --- |
| 1 | 如果身体持有 `state.super_armor` 或 `state.cc_immune`，或者身上有 `es:cc_immune`，眩晕会被挡掉 | 眩晕自己的条件：**Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签），**Block (Application)**（「阻止（应用时）」）`state.super_armor`、`state.cc_immune`。`es:cc_immune` 的 **Immunity to Other Effects**（免疫其他效果）会拒绝任何授予 `state.cc` 下标签的效果 |
| 2 | 一秒内（或者给它的 `data.duration` 秒内），身体持有 `state.cc.stunned` 和 `state.movement_stopped` | **Grant Tags to Target Actor**（向目标 Actor 授予标签） |
| 3 | **Character Movement**（角色移动）扣下身体自己的移动输入：它站着不动，不过推力和重力照样能让它移动 | ES 读取 `state.movement_stopped` |
| 4 | **Asset Tags** 在 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block` 或 `ability.parry` 之下的技能不能启动；眩晕生效时，正在运行的这类技能被取消。同时带着 `ability.behavior.usable_while_cc` 的技能不受影响 | **Block Abilities with Tags**（按标签阻止技能）、**Cancel Abilities with Tags**（按标签取消技能），各自带 **Except**（除外）`ability.behavior.usable_while_cc` |
| 5 | 其他所有问 `state.cc` 或 `state.cc.stunned` 的东西都能看到它：你的技能的 **Activation Blocked Tags**（激活阻止标签）、AI 的条件、脚本 | 标签本身 |
| 6 | `es:cleanse` 会移除它，死亡也会 | 它的资产标签 `effect.debuff` 和 `effect.remove_on_death` |
| 7 | 再被眩晕一次，重新计时；时间不会累加 | 它的堆叠方式 |

眩晕从不提你的挥砍，你的挥砍也从不提眩晕。在[例子：被眩晕](./built-ins/index.md#例子：被眩晕)里亲自试一试。

## 标签是什么

| | |
| --- | --- |
| 名字 | 小写字母、数字、`_` 和 `-`，分成几段，用点连起来：`state.cc.stunned`。不能有空格，也不能有空段（两个点挨在一起，或者点在开头或结尾）。在标签表里打的大写字母，保存时会变成小写 |
| 父级 | `state.cc.stunned` 在 `state.cc` 之下，`state.cc` 又在 `state` 之下。持有 `state.cc.stunned` 的身体算作三个都持有：问 `state.cc` 的规则，任何一种控制都能满足它 |
| 只有单向 | 持有 `state` 的身体并不持有 `state.cc.stunned` |
| 精确检查 | 少数几种检查不看父级，只要标签本身：它们会写明（**Exact Match**（精确匹配）、`anyExact`，以及技能的 **Input Tags**（输入标签）） |
| 存在 | 从有东西提到它的那一刻起。在标签表里声明它只是给它一条注释、让它出现在选择器里：没声明的标签照样能匹配、计数和保存 |
| 计数 | 身体持有一个标签可以有好几次。两个效果都授予 `state.poisoned`，就持有两次；最后一个放开时它才消失 |

## 标准

ES 自带 131 个标准标签：一套共用的词汇，说明身体是什么状态、技能和效果是什么、发生了什么、按了什么。**用它们**。标准里有你要表达的意思的名字时，就用那个名字，这样你的资产才能和内置效果配合、彼此配合，也能和其他模组配合：

- 你的眩晕给 `state.cc.stunned`（或者干脆就是 `es:stun`）：每一种免控都能挡住它，每一种净化都能移除它，每一条「眩晕时不能……」的规则都对它成立。
- 你的挥砍带着 `ability.attack`：每一种内置控制都能挡住它，不管控制来自哪个模组。
- 你的减益带着 `effect.debuff`：`es:cleanse` 会把它和其他减益一起移除。

其中少数几个由框架本身读写（`state.dead`、`state.invulnerable`、`state.movement_stopped`……），内置效果会给出和检查更多，其余的只是名字：它们之所以是标准说的那个意思，是因为大家都这样用。每一个标签，连同谁给它、谁读它和一个例子，都在[内置标签](./built-ins/tags.md)里。

### 根

每个根说一类事。看根就知道一条规则讲的是什么：针对 `ability.*` 的规则讲的是技能是什么，针对 `state.*` 的讲的是身体此刻的状态。

| 根 | 说的是 | 种类 | 由谁放上 | ES 自己的，例如 |
| --- | --- | --- | --- | --- |
| `ability.*` | 技能是什么 | 标记 | 技能的 **Asset Tags** | `ability.attack`、`ability.dodge`、`ability.skill` |
| `state.*` | 身体此刻是什么状态 | 持有 | 效果、动画窗口、正在运行的技能的 **Activation Owned Tags**（激活时拥有的标签） | `state.dead`、`state.cc.stunned`、`state.poisoned` |
| `cooldown.*` | 身体正在冷却什么 | 持有 | 冷却效果，在它持续期间 | （你的：`cooldown.my.attack`） |
| `event.*` | 发生了什么 | 发送 | ES、攻击窗口、**Send Gameplay Event To Actor**（向 Actor 发送 Gameplay 事件） | `event.death`、`event.kill` |
| `input.*` | 按了哪个键：从不表示发生了什么 | 名字 | 输入动作的 **Input Tags** | `input.attack`、`input.dodge` |
| `effect.*` | 效果是什么 | 标记 | 效果的 **Tags This Effect Has (Asset Tags)**（「此效果拥有的标签（资产标签）」） | `effect.damage`、`effect.debuff`、`effect.remove_on_death` |
| `data.*` | 交给效果的一个数值的名字 | 名字 | 应用效果的一方：**Parameters**（参数）那几行 | `data.damage`、`data.duration` |
| `cue.*` | 要播放的画面和声音 | 名字 | 效果、技能、蒙太奇 | `cue.hit` |
| `team.*` | 一个阵营 | 名字 | **Set Team**（设置队伍）、**AI Controller**（AI控制器）的 **Team**（队伍） | `team.friendly`、`team.monsters` |
| `mover.*` | 移动系统说身体正在做什么 | 持有 | 移动系统自己：永远不要手动给 | `mover.is_in_air`、`mover.is_swimming` |

### 给自己的标签起名

标准里没有你要的意思时，就按下面的规矩自己做一个标签：

| # | 规矩 | 对 | 错 |
| --- | --- | --- | --- |
| 1 | 小写字母、数字、`_` 和 `-`，各段用点连起来。ES 会强制检查 | `state.cc.knocked_down` | `state..cc` |
| 2 | 用它所说的那类事的根开头 | 表示状态，用 `state.mymod.frenzy` | `mymod.frenzy` |
| 3 | 标准名字里不带模组名或角色名。你自己的标签，放在根之后紧跟着的、你自己的一段下面 | `cooldown.my.fireball`、`state.mymod.frenzy` | `cooldown.fireball`：下一个模组的火球会和你共用冷却 |
| 4 | 按根挑词：状态是一种状况（`blocking`、`stunned`、`dead`），事件是发生的事（`blocked`、`parried`、`death`），输入是一个动作（`attack`、`dodge`）。按下格挡键和挡下一击是两个名字 | `input.block` 按下，`state.guard.blocking` 举着，`event.guard.blocked` 挡下了一击 | 三件事共用一个标签 |
| 5 | 要细分一个标准名字，就放到它下面，而不是它旁边：问标准名字的东西照样能找到你的 | `cue.hit.blocked.mymod`、`state.committed.mymod.slash`、`ability.block.mymod.held`、`effect.debuff.mymod.bleed`、`input.skill.1` | `cue.mymod.block_hit`（问 `cue.hit.blocked` 的东西找不到它） |
| 6 | 标准里有名字的，就用标准的 | `state.cc.stunned` | `state.mymod.stunned` |

本章例子里的 `my` 就是你自己的那一段：`cooldown.my.attack`、`cooldown.my.dash`。这些是约定，不是 ES 会检查的规则：用别的方式起名的标签照样能用。第 6 章的 `my.aiming` 就是这样一个（[例子：`my_tags`](#例子：my-tags)）。

把你的标签声明在[标签表](#标签表)里，每个都写一条注释，这样它们出现在选择器里时会带着各自的意思。模组则在自己的语言文件里给它们一个简称和一段说明（[模组提供的简称](./built-ins/tags.md#模组的短名)）。

### 标准里还没有的

| 缺的 | 现在 |
| --- | --- |
| 冰冻 | `state.frozen` 只是一个名字：没有内置效果会给它。用你自己的效果给它，并标上 `effect.debuff`，这样净化能移除它 |
| 防御 | ES 没有内置的格挡或弹反。`state.guard.*`、`event.guard.*`、`event.attack.*`、`cue.hit.blocked` 和 `cue.hit.parried` 是你的防御该用的名字；`es:guard_broken` 是唯一一个内置的部件 |
| 作为事件的 AI 感官 | `event.ai.seen`、`.heard`、`.lost` 只是名字：ES 的 **AI Perception**（AI 感知）不会发送它们，由你的脚本来发 |
| 命中事件 | `event.hit.taken` 和 `event.hit.landed` 只在攻击窗口的 **Event To Target**（发给目标的事件）或 **Event To Attacker**（发给攻击者的事件）指名它们时才会发送 |
| 画面 | ES 没有为 `cue.hit` 或它的子标签自带任何提示资产：在你做出一个之前，什么都不会播放（[Gameplay 提示](./cues.md)） |
| 在图表里知道技能为什么失败 | `ability.activate_fail.*` 这些原因只有 Java 代码能拿到 |
| 消耗和伤害的种类 | `effect.damage.physical`、`.frost`、`.lightning`、`.magic` 和 `.unblockable` 不在任何内置效果上：它们是给你的效果用的。`effect.cost` 只在内置消耗 `es:stamina_cost` 和 `es:mana_cost` 上 |
| 阵营 | 默认不会把任何人放进 `team.friendly`、`team.monsters` 或 `team.neutral` |

## 标准的用法

用标准名字来做的常见事。每一条都链接到讲完整细节的那一页。

### 冷却

| 你想要 | 做法 | 为什么行得通 |
| --- | --- | --- |
| 一个冷却 | 在技能上（或连招招式上，见[连招](./combos/index.md)）：**Cooldown Seconds**（冷却秒数）0.5，**Cooldown Tags**（冷却标签）`cooldown.my.attack` | 技能提交时（连招招式则是招式开始时），ES 应用 `es:cooldown`，它在这么多秒里持有你的标签（秒数作为 `data.duration` 传给它）。身体持有技能的某个冷却标签时，技能不能启动 |
| 两个技能共用一个冷却 | 给两者同一个冷却标签 | 标签就是冷却，不管是哪个技能放上的 |
| 一次重置所有冷却 | **Remove Active Effects With Tags**（移除带标签的生效效果）`effect.cooldown` | `es:cooldown` 带着 `effect.cooldown`。你自己的 **Custom Cooldown Effect**（自定义冷却效果）只有在你给它标上这个时才算 |
| 剩余时间 | 在技能里用 **Get Cooldown Time Remaining**（获取冷却剩余时间）。调试器会列出每个冷却以及它持有的标签 | |

只有秒数、没有标签的冷却什么也不做。见[消耗与冷却](./abilities/costs-and-cooldowns.md#冷却)。

### 消耗

| 你想要 | 做法 | 为什么行得通 |
| --- | --- | --- |
| 体力或法力消耗 | **Cost**（消耗）`es:stamina_cost`（或 `es:mana_cost`），**Parameters** `data.cost` 4 | 它扣掉 4，并在 `es:stamina_regen_delay` 秒内持有 `state.regen_paused.stamina`：这期间 `es:stamina_regen` 什么都不加 |
| 知道身体付不起 | Java 会以 `ability.activate_fail.cost` 收到这次拒绝 | |
| 你自己的消耗：次数、弹药 | 一个即时效果，从那个属性上扣掉 `data.cost`（[修饰器与数值](./effects/modifiers.md)），标上 `effect.cost` | |
| 让你自己的体力消耗也暂停回复 | 把 `es:stamina_regen_pause` 放进它的 **Apply Additional Effects**（应用附加效果） | 给出 `state.regen_paused.stamina` 的就是它 |

见[消耗与冷却](./abilities/costs-and-cooldowns.md#消耗)。

### 控制

| 效果 | 持有 | 身体停止移动 | 阻止并取消这些标签下的技能 |
| --- | --- | --- | --- |
| `es:stun` | `state.cc.stunned` | 是 | `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry` |
| `es:stagger` | `state.cc.staggered` | 是 | 同上 |
| `es:knockdown` | `state.cc.knocked_down` | 是 | 同上 |
| `es:knockup` | `state.cc.airborne`，在被抛起期间 | 是 | 同上。不会作用到持有 `state.invulnerable` 的身体上 |
| `es:root` | `state.cc.rooted` | 是 | 无：被定身的身体照样能行动 |
| `es:silence` | `state.cc.silenced` | 否 | 只有 `ability.skill`：它能走，也能攻击 |

这六个都会被持有 `state.cc_immune` 或 `state.super_armor` 的身体拒绝，都会被 `es:cleanse` 和死亡移除，也都会放过带 `ability.behavior.usable_while_cc` 的技能。只标成反应（`ability.reaction.*`）或死亡（`ability.death`）的技能从不会被它们挡住。每个持续多久、还做什么：[内置效果与公式](./built-ins/effects.md)。

| 你想要 | 做法 |
| --- | --- |
| 让眩晕挡住一个技能 | 给技能标上它是什么：`ability.attack`、`ability.skill`……五个标签一个都没有的技能，被眩晕时照样能启动 |
| 一个眩晕时也能用的技能（挣脱） | **Asset Tags** `ability.skill` 和 `ability.behavior.usable_while_cc`：它仍然是技能，但每一种内置控制都会放过它 |
| 你的某个技能「被控制时不能施放」 | **Activation Blocked Tags** `state.cc`：每一种控制都算，其他模组的也算 |
| 起身后一小段免控时间 | 应用 `es:cc_immune`，`data.duration` 1 |
| 重击挥砍期间不做受击反应 | 挥砍的 **Block Abilities With Tag**（阻止带标签的技能）`ability.reaction` |

**你自己的控制**（比如催眠）应该和内置的表现一样。最快的办法是复制 `es:stun`（[从内置的开始](./built-ins/index.md#以内置资产为起点)），再改它授予的标签（`state.cc.mymod.asleep`）：副本保留上面的每一条规则。从头做的话，它需要[自己的控制](./built-ins/recommended-usage.md#自己的控制)里列出的组件：一个 `state.cc` 下的标签，资产标签 `effect.debuff` 和 `effect.remove_on_death`，**Block (Application)** `state.super_armor` 和 `state.cc_immune`，以及阻止并取消那五个技能标签、把 `ability.behavior.usable_while_cc` 作为例外。

### 防御与净化

| 你想要 | 做法 | 它做什么 |
| --- | --- | --- |
| 重击挥砍全程霸体 | 在挥砍上放一个 **Tag Window**（标签窗口）`state.super_armor`，或者应用 `es:super_armor` | 照样受到伤害，照样被削韧。内置的控制一个都不会生效（`es:stun`、`es:stagger`、`es:knockdown`、`es:knockup`、`es:root`、`es:silence`），`es:knockback` 也不会；任何效果上的 **Knock Back Target**（击退目标）和 **Knock Up Target**（击飞目标）都让身体留在原地，效果的其余部分照常生效。计算击退抗性的推力（生物的攻击、箭、脚本的 **Apply Damage**（应用伤害）或 **Knock Back**（击退））再也推不动它；爆炸仍然可以。在每个效果生效时检查：已经在身上的眩晕不会掉。你自己的控制和推力要自己检查这个标签 |
| 闪避时的无敌帧 | 在闪避蒙太奇上放一个 **Tag Window** `state.invulnerable`，或者应用 `es:invulnerable` | 每一下伤害都被拒绝（虚空和 `/kill` 除外）；效果的击退和击飞被拒绝；不会被削韧。控制照样生效：要挡控制，再加上 `state.cc_immune` |
| 免控 | 通过任何方式持有 `state.cc_immune`，或者应用 `es:cc_immune` | 每一种内置控制都被拒绝。`es:cc_immune` 还会拒绝其他任何授予 `state.cc` 下标签的效果 |
| 能破防的重击 | 攻击窗口的效果 `es:guard_broken`，`data.duration` 2 | 目标持有 `state.guard.broken`；`ability.block` 和 `ability.parry` 下的技能被阻止并取消 |
| 净化 | 应用 `es:cleanse` | 移除资产标签里有 `effect.debuff` 的每一个效果：内置的控制、燃烧、中毒、破防、破韧，以及你自己这样标记的每一个减益 |
| 驱散 | 没有内置的：一个即时效果，带 **Remove Other Effects**（移除其他效果），**Effect Tag Query**（效果标签查询）`any(effect.buff)` | `es:invulnerable`、`es:super_armor` 和 `es:cc_immune` 带着 `effect.buff` |

**Tag Window** 是动画时间轴上的一种窗口，播放头在窗口里时持有一个标签：[战斗与玩法窗口](../animation/clips/notifies.md#战斗与玩法窗口)。

### 伤害种类

| 你想要 | 做法 |
| --- | --- |
| 说明一击是什么 | 给你的每个伤害效果标上 `effect.damage`，或者它下面的一种：`effect.damage.fire`、`.frost`、`.lightning`、`.poison`、`.magic`、`.physical`。`es:damage` 带着 `effect.damage`；`es:burning` 带着 `effect.damage.fire`，`es:poison` 带着 `effect.damage.poison` |
| 免疫火 | 一个持续效果，带 **Immunity to Other Effects**，**Effect Tag Query** `any(effect.damage.fire)`。它也会拒绝 `es:burning` |
| 免疫 Minecraft 自己的伤害 | 同样的做法，用 `any(effect.damage.vanilla)`：每一下不是效果或脚本造成的伤害，都会运行身体的 **Incoming Damage Effect**（受到伤害效果），并加上这个标签，不管那一行填的是哪个效果（见[效果标签](./built-ins/tags.md#效果标签)） |
| 免疫所有伤害 | `any(effect.damage)`：`es:damage`、Minecraft 的伤害、燃烧、中毒，以及你标在它下面的每一个伤害效果 |
| 对燃烧中的目标伤害更高 | 在伤害效果上加第二行，它的 **Only When**（仅当）→ **Target Has**（目标拥有）是 `state.burning`（[修饰器与数值](./effects/modifiers.md#仅当)），或者在计算里用 **Has Captured Tag**（是否有捕获的标签） |

### 反应、死亡与破韧

事件能启动技能：**Ability Triggers**（技能触发器）里有一行指名这个事件的技能，会在身体收到这个事件时启动（[触发器](./abilities/granting-and-activation.md#触发器)）。

| 你想要 | 做法 |
| --- | --- |
| 被打中时做受击反应 | 攻击窗口的 **Event To Target** `event.hit.taken`。一个反应技能：**Asset Tags** `ability.reaction.hit`，**Ability Triggers** `event.hit.taken` |
| 打中之后的奖励 | **Event To Attacker** `event.hit.landed`；一个由它触发的被动技能 |
| 死亡动画 | 一个死亡技能：**Asset Tags** `ability.death`，**Ability Triggers** `event.death`，**Activation Owned Tags** `state.dying`，**Net Execution Policy**（网络执行策略）设成 **Server Initiated**（服务端发起）或 **Server Only**（仅服务端）。死了的身体不会再启动别的东西，并会一直留在世界里，直到 `state.dying` 消失（最多 30 秒） |
| 每次击杀回一次血 | 一个由 `event.kill` 触发的技能，用 `data.healing` 应用 `es:healing` |
| 破韧时硬直 | 一个由 `event.poise.broken` 触发的技能，对它自己的身体应用 `es:stagger`。ES 只会应用 **Ability System** 的 **Poise Break Effect**（破韧效果；没有另外指定时是 `es:poise_broken`，它持有 `state.poise_broken`）：它本身什么也不阻止 |
| 你自己的防御 | 格挡技能拥有 `state.guard.blocking`；一个 **Tag Window** `state.guard.parry_window` 覆盖它开头的那一小段。挡下一击时，用 **Send Gameplay Event To Actor** 给防御者发 `event.guard.blocked`，给攻击者发 `event.attack.blocked`；弹反就发 `event.guard.parried` 和 `event.attack.parried` |

死亡的完整说明：[原版生命值与伤害](./vanilla-health-and-damage.md#死亡)。

### 输入

| 你想要 | 做法 |
| --- | --- |
| 一个启动技能的按键 | 在你的输入上下文里把这个键绑到一个输入动作上。动作的 **Input Tags** 带着 `input.attack`（内置的 **Attack**（攻击）动作已经带了）。授予的那一行在它的 **Input Tags** 里列出 `input.attack` |
| 好几个技能键 | `input.skill` 下的 `input.skill.1`、`input.skill.2`……每个放在自己的动作和授予上。输入标签是精确匹配的：授予必须指名正好那个标签 |
| 过场动画期间按键不启动技能 | 让身体持有 `state.ability_input_blocked`：要在服务端加上，并开着 **Should Replicate**（是否复制），因为按键是在玩家自己的游戏里读取的。松开照样会传过去；由事件和脚本启动的技能照样能启动 |
| 瞄准时的确认和取消 | 绑定 `es_confirm` 和 `es_cancel`：在目标 Actor 等待期间，`input.confirm` 确认，`input.cancel` 取消，其他什么都不会启动 |
| 一个键，一条路 | 动作带着标签的按键，就不需要再有脚本去发事件或按下输入 ID：否则技能会听到两次 |

见[授予与激活](./abilities/granting-and-activation.md#输入标签)。

### 条件里的移动状态

移动系统自己的标签会映射到 **Ability System** 里，所以任何条件都能问它们。

| 你想要 | 做法 |
| --- | --- |
| 只能在空中用的攻击 | **Activation Required Tags**（激活所需标签）`mover.is_in_air` |
| 游泳时不能施放 | **Activation Blocked Tags** `mover.is_swimming` |
| 疾跑攻击 | **Activation Required Tags** `mover.is_sprinting` |
| 放大招时站着不动 | **Activation Owned Tags** `state.movement_stopped` |
| 空中连段期间不落地 | 一个带 `mover.disable_landing` 的分层移动或移动修饰器。不能用效果或 **Tag Window**：落地只读移动系统自己的标签（[添加的标签](../movement/moves/tags-and-events.md#添加的标签)） |

## 标签表

标签表声明标签：它们的名字，以及每个标签的一条注释。它在资源面板里有自己的一页 **Tags**（标签），不在 **Gameplay Abilities**（技能系统）下面。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/tag-table.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/tag-table.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/tag-table.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/tag-table.en.vtt" srclang="en" label="English">
</video>
<figcaption>做出 <code>my_tags</code>，填上三行（后两行快进），然后 <b>Save</b>。在 <code>my_attack</code> 里，新的一行 <b>Cooldown Tags</b> 的选择器里搜索 <code>my</code>：三个都在，各自带着注释和 <b>Declared by library</b>。</figcaption>
</figure>

1. **Resources**（资源面板）→ **Tags**，选你自己的文件夹（**global**，或者你加的一个）。
2. 右键空白处 → **Add a New Resource**（添加新资源）。右键它 → **Rename**（重命名）。
3. 双击它：它在自己的标签页里打开，顶上有 **Save**（保存）和它的状态（**Saved**（已保存）、**Unsaved changes**（有未保存的更改））。

| 行 | 做什么 | 坑 |
| --- | --- | --- |
| **Tags** | 表声明的每个标签一行；**+** 加一行。父级跟着子级一起声明：声明 `state.my.burning` 就声明了 `state.my` 和 `state` | |
| **Tag**（标签） | 名字，手动输入：标签就是在这里创建的 | 不合格式的名字（有空格、结尾有点）在你输入时就会被拒绝 |
| **Comment**（注释） | 这个标签是干什么用的。凡是提供这个标签的地方，都会显示在它旁边 | |
| **Redirects**（重定向） | 折叠着。旧名字，以及它们现在各自加载成什么 | 给一行改名会自动为你写一条 |
| **From**（从） | 旧名字，手动输入：已经没有东西声明它了 | |
| **To**（到） | 它加载成的标签，选出来 | |

| 规则 | |
| --- | --- |
| 保存 | 立刻声明表里的标签：不用重启。专用服务端启动时会读取每一张表 |
| 给标签改名 | 改它的 **Tag** 然后保存：会写一条从旧名字出发的重定向，所以提到旧名字的资产照样能用 |
| 空行或格式不对的行 | 保存时被略过 |
| 好几张表 | 都算数。按主题随你拆分 |
| ES 自己的标签 | 在 **Tags** 页里没有表：在选择器里浏览它们 |

按[给自己的标签起名](#给自己的标签起名)给各行起名，并写一条说明「持有这个标签意味着什么」的注释：下一个人在选择器里看到的就是这条注释。

## 标签选择器

每个标签字段打开的都是同一个选择器。

<figure><img src="/assets/entitystudio/gameplay/tag-picker.webp" alt="从值为 state.cc.stunned 的字段打开的 Gameplay Tags 选择器：树展开到 state.cc，选中 stunned [Stunned]，旁边的面板写着 state.cc.stunned [Stunned]、Cannot move or act.、Declared by es，下方是名字输入框和 Use"><figcaption>从值为 <code>state.cc.stunned</code> 的字段打开的选择器：树展开到它，这一行被选中，列表旁边是它的说明和 <b>Declared by es</b>，下方是名字输入框和 <b>Use</b>。</figcaption></figure>

| 部分 | |
| --- | --- |
| 树 | 每一个声明过的标签，按点折叠。父级也是一行，也可以选：`state.cc` 表示任何一种控制 |
| 一行 | 标签的最后一段，有简称时，方括号里是简称：`stunned [Stunned]` |
| **None**（无） | 第一行：清空字段 |
| 搜索 | 按名字或简称找标签。一个格式正确、但没人声明过的名字，会显示为 `my.thing (undeclared)` |
| 列表旁边的面板 | 完整的标签，它的说明或注释（没有时显示 **No comment.**（没有注释。）），以及 **Declared by**（声明于）：声明它的是谁。ES 自己的是 `es`，你的标签表里的是 `library`。在列表右边；选择器靠近屏幕右边缘时在左边 |
| 名字输入框 | 跟着选中的行变。要用一个还没有表声明的名字，就直接改写它；**Enter** 或 **Use**（选用）选定它 |
| 选定 | 双击一行，或者按 **Enter** |

在标签列表里（比如技能的 **Asset Tags**），**+** 会加上占位的 `new.tag`（接着是 `new.tag2`……）：点它，选你要的标签。留在列表里的占位也是一个真正的标签，所以要么选掉它，要么删掉它。

在输入新名字之前，先在选择器里搜索这个意思（「stun」「block」「cost」）：标准标签通常就在那里，还带着说明。

## 按标签写的条件

凡是规则问身体的标签的地方，都由同样的三部分组成：

| 部分 | 何时通过 | 为空时 |
| --- | --- | --- |
| 全部都有 | 身体持有列出的每一个标签（父级算数） | 什么都不要求 |
| 一个都没有 | 身体一个都不持有 | 什么都不禁止 |
| 查询 | 身体的标签匹配表达式 | 没有条件 |

| 在哪 | 谁的标签 | 全部都有 | 一个都没有 | 查询 |
| --- | --- | --- | --- | --- |
| 技能的 **Details**（细节） | 技能所在的身体 | **Activation Required Tags** | **Activation Blocked Tags** | |
| 同上，对由事件启动的技能 | 引发事件的一方，以发送时的状态为准 | **Source Required Tags**（来源所需标签） | **Source Blocked Tags**（来源阻止标签） | |
| | 事件发生在谁身上 | **Target Required Tags**（目标所需标签） | **Target Blocked Tags**（目标阻止标签） | |
| 效果的 **Require Tags to Apply/Continue This Effect** 组件，生效时 | 它落到的身体 | **Require (Application)**（「需要（应用时）」） | **Block (Application)** | **Application Query**（应用查询） |
| 同上，持续期间 | 它所在的身体 | **Require (Ongoing)**（「需要（持续中）」） | **Block (Ongoing)**（「阻止（持续中）」） | **Ongoing Query**（持续查询） |
| 连招图的一根接法（[连招](./combos/index.md)） | 做连招的身体 | **Required Tags**（需要的标签） | **Blocked Tags**（挡住的标签） | **Tag Query**（标签查询） |

查询是手动输入的。表达式解析不了时，字段会一直是红的。

| 形式 | 接收 | 身体……时为真 |
| --- | --- | --- |
| `any(a, b)` | 标签 | 至少持有其中一个（父级算数） |
| `all(a, b)` | 标签 | 每一个都持有 |
| `none(a, b)` | 标签 | 一个都不持有 |
| `anyExact(a, b)` | 标签 | 至少精确持有其中一个：它下面的标签不算 |
| `allExact(a, b)` | 标签 | 每一个都精确持有 |
| `anyOf(…)` | 表达式 | 让其中至少一个为真 |
| `allOf(…)` | 表达式 | 让每一个都为真 |
| `noneOf(…)` | 表达式 | 让其中一个都不为真 |

`allOf(any(state.aiming), none(state.cc, state.dead))`：正在瞄准，并且既没被控制，也没死。

问能表达你意思的最宽的标准名字：用 `state.cc`，而不是把六种控制一个个列出来，这样以后加的控制（某个模组自己放在 `state.cc` 下的）也能覆盖到。

::: warning 它下面的标签算不算？三种答案
技能的 **Input Tags** 是精确匹配的：带 `input.attack.heavy` 的动作不会启动一个在听 `input.attack` 的授予。技能的 **Ability Triggers** 按父级匹配：`event.hit.critical` 会启动由 `event.hit` 触发的技能。任务 **Wait Gameplay Event**（等待 Gameplay 事件）是精确匹配的，除非把它的 **Only Match Exact**（仅精确匹配）关掉。见[授予与激活](./abilities/granting-and-activation.md)和[技能任务](./abilities/tasks.md)。
:::

## 身体上的标签

身体的标签来自好几个地方。读取标签的每条规则、每个节点，都会把它们合在一起读。

| 来自 | 例如 | 其他玩家的游戏看不看得到 |
| --- | --- | --- |
| 效果的 **Grant Tags to Target Actor** 组件，在效果存在期间 | 毒给的 `state.poisoned` | 按 **Ability System** 的 **Replication Mode**（复制模式）：**Full**（完整）时，每个游戏根据发给它的效果自己算出来；**Mixed**（混合）时，其他人会被告知这个标签；**Minimal**（最小）时，其他人会被告知这个标签，拥有者不会 |
| 冷却 | `cooldown.my.attack` | 冷却就是一个效果：同上 |
| 正在运行的技能的 **Activation Owned Tags** | 挥砍运行期间的 `state.acting` | 告诉所有人 |
| 脚本里的 **Add Loose Gameplay Tag**（添加松散 Gameplay 标签） | | 开着 **Should Replicate**，在服务端添加：告诉所有人。不开：只有那个副本自己有 |
| 正在播放的动画上的 **Tag Window** | 闪避期间的 `state.invulnerable` | 从不发送：每个播放这段动画的游戏自己加上它 |
| ES 本身 | 死亡时的 `state.dead` | 告诉所有人 |
| 身体的移动：它的模式和姿态，它的分层移动和修饰器的 **Gameplay Tags**（Gameplay 标签） | `mover.is_in_air`、`my.aiming` | 从不发送：每一端的移动各自持有自己的。见[标签和事件](../movement/moves/tags-and-events.md) |

移动的标签也在这里，意味着技能和效果都能问它们：被 `mover.is_in_air` 阻止的技能，在跳到半空时启动不了。

要查看身体的标签：**F3 + E** 和 `/es debugger` 会连同计数列出它们；`/es tags <targets>` 会把它们打在聊天栏里。见[调试玩法框架](./debugging.md#_5-标签)。

## 节点

### 作用在技能系统上

在节点菜单的 **Tags** 文件夹里。**Target**（目标）未连线时，它们问的是脚本所在的身体。

| 节点 | 引脚 | 做什么 |
| --- | --- | --- |
| **Has Matching Gameplay Tag**（是否有匹配的 Gameplay 标签） | **Tag To Check**（要检查的标签） | 身体是否持有这个标签，或它下面的某个标签 |
| **Has Any Matching Gameplay Tags**（是否有任一匹配的 Gameplay 标签） | **Tag Container**（标签容器） | 是否至少持有其中一个 |
| **Has All Matching Gameplay Tags**（是否有全部匹配的 Gameplay 标签） | **Tag Container** | 是否每一个都持有 |
| **Get Gameplay Tag Count**（获取 Gameplay 标签计数） | **Gameplay Tag**（Gameplay 标签） | 持有这个标签多少次 |
| **Get Owned Gameplay Tags**（获取拥有的 Gameplay 标签） | | 它持有的每一个标签 |
| **Matches Gameplay Tag Query**（匹配 Gameplay 标签查询） | **Tag Query**（标签查询） | 它的标签是否匹配这个查询 |
| **Add Loose Gameplay Tag** | **Gameplay Tag**、**Count**（计数，默认 1）、**Should Replicate** | 多持有这个标签 **Count** 次，直到被移除同样多次。不开 **Should Replicate** 时只在这个副本上；开着时在服务端，并告诉所有人。被拒绝时返回 false |
| **Remove Loose Gameplay Tag**（移除松散 Gameplay 标签） | 同上 | 放开这个标签那么多次，不会低于零。**Should Replicate** 要和添加时一样 |
| **Add Loose Gameplay Tags**（添加多个松散 Gameplay 标签）、**Remove Loose Gameplay Tags**（移除多个松散 Gameplay 标签） | **Gameplay Tags**、**Should Replicate** | 对一组标签里的每一个都这样做，各一次 |

::: warning 复制的标签归服务端
在玩家的游戏里运行开着 **Should Replicate** 的 **Add Loose Gameplay Tag**，会被拒绝，日志提示一次。从 **Server RPC**（服务端 RPC）里添加它，或者关掉 **Should Replicate**，自己在两端各加一次。
:::

### 标签和标签集合

**Tags** 文件夹里还有三十一个节点，作用在标签值上，而不是身体上：

| 分组 | 节点 |
| --- | --- |
| 一个标签 | **Matches Tag**（匹配标签，带 **Exact Match**）、**Matches Any Tags**（匹配任一标签）、**Equal Gameplay Tag**（Gameplay 标签相等）、**Not Equal Gameplay Tag**（Gameplay 标签不相等）、**Is Gameplay Tag Valid**（Gameplay 标签是否有效）、**Get Tag Name**（获取标签名称）、**Make Literal Gameplay Tag**（构建字面量 Gameplay 标签）、**Get Tag Direct Parent**（获取标签直接父级）、**Get Tag Depth**（获取标签深度）、**Get Debug String From Gameplay Tag**（获取 Gameplay 标签的调试字符串） |
| 一组标签 | **Get Num Gameplay Tags In Container**（获取容器中的 Gameplay 标签数）、**Has Tag**（是否有标签）、**Has Any Tags**（是否有任一标签）、**Has All Tags**（是否有全部标签）（这三个都带 **Exact Match**）、**Filter**（筛选）、**Equal Gameplay Tag Container**（Gameplay 标签容器相等）、**Not Equal Gameplay Tag Container**（Gameplay 标签容器不相等）、**Add Gameplay Tag to Container**（向容器添加 Gameplay 标签）、**Remove Gameplay Tag from Container**（从容器移除 Gameplay 标签）、**Append Gameplay Tag Containers**（追加 Gameplay 标签容器）、**Make Literal Gameplay Tag Container**（构建字面量 Gameplay 标签容器）、**Make Gameplay Tag Container From Array**（从数组构建 Gameplay 标签容器）、**Make Gameplay Tag Container From Tag**（从标签构建 Gameplay 标签容器）、**Break Gameplay Tag Container**（拆分 Gameplay 标签容器）、**Get Debug String From Gameplay Tag Container**（获取 Gameplay 标签容器的调试字符串） |
| 查询 | **Is Tag Query Empty**（标签查询是否为空）、**Does Container Match Tag Query**（容器是否匹配标签查询）、**Make Gameplay Tag Query**（构建 Gameplay 标签查询）、**Make Gameplay Tag Query Match Any Tags**（「构建 Gameplay 标签查询（匹配任一标签）」）、**Make Gameplay Tag Query Match All Tags**（「构建 Gameplay 标签查询（匹配全部标签）」）、**Make Gameplay Tag Query Match No Tags**（「构建 Gameplay 标签查询（不匹配任何标签）」） |

### 听标签的变化

| 节点 | 在哪 | 做什么 |
| --- | --- | --- |
| **On Tag Changed**（标签变化时） | 脚本里的一个入口，在 **Ability System** 下 | 身体的某个标签计数每变动一次就运行一次。它的 **Tag**（标签）选项把它限定到一个标签上，而且是精确的：`state` 上的入口，会在 `state.cc.stunned` 来来去去时听到 `state` 自己的计数变动，却不会被告知 `state.cc.stunned` 本身。为空时听所有标签。输出 **Tag**、**Count**（计数）和 **Held**（持有；最后一个消失时为 false） |
| **Wait Gameplay Tag Add To Actor**（等待 Gameplay 标签添加到 Actor） | **Ability Async**（技能异步），任何脚本 | 身体得到这个标签时触发；**Only Trigger Once**（仅触发一次）让它在第一次之后就停 |
| **Wait Gameplay Tag Remove From Actor**（等待 Gameplay 标签从 Actor 移除） | **Ability Async** | 同上，在它失去这个标签时 |
| **Wait Gameplay Tag Count Changed On Actor**（等待 Actor 上的 Gameplay 标签计数变化） | **Ability Async** | 每次它的计数变动时 |
| **Wait Gameplay Tag Query On Actor**（等待 Actor 上的 Gameplay 标签查询） | **Ability Async** | 每次身体的标签开始（或者按 **Trigger Condition**（触发条件），停止）匹配一个查询时 |

在技能里，任务 **Wait Gameplay Tag Add**（等待 Gameplay 标签添加）、**Remove**、**Count Change** 和 **Query** 做同样的事，并随技能一起结束：见[技能任务](./abilities/tasks.md)。

## 例子：`my_tags`

本章其余部分要用的标签，每个都带一条注释声明出来。

1. 照[标签表](#标签表)里那样，做一张标签表 `my_tags`。
2. **Tags** → **+**，三次：

| **Tag** | **Comment** |
| --- | --- |
| `cooldown.my.attack` | my_attack 冷却期间持有 |
| `cooldown.my.dash` | my_dodge 冷却期间持有 |
| `my.aiming` | 按住右键瞄准期间持有（一个移动修饰器的标签） |

3. **Save**。
4. 打开任意一个标签字段，搜索 `my`：三个都会出来，选中一个，列表旁边就显示它的注释和 **Declared by library**。前两个会在[消耗与冷却](./abilities/costs-and-cooldowns.md)里填到技能的 **Cooldown Tags** 上。

两个冷却标签遵循标准：`cooldown` 根，然后是你自己的一段，然后是技能。连招一节还会再加一个：`cooldown.my.heavy`，给[终结招、按住与蓄力](./combos/finishers-and-charges.md#_2-声明冷却标签)里的重击终结招用。这一章用到的其他标签都是标准的：挥砍是 `ability.attack`，闪避是 `ability.dodge`，按键是 `input.attack`、`input.attack.heavy` 和 `input.dodge`，毒是 `state.poisoned` 和 `effect.debuff`。

`my.aiming` 是[例子：瞄准时减速](../movement/moves/modifiers.md#例子：瞄准时减速)让你声明的标签。它违反了[给自己的标签起名](#给自己的标签起名)的第 2 条和第 6 条：标准里表示它的词是 `state.aiming`。它照样能用，例子里保留它，是为了让两章对得上；在你自己的项目里，请给修饰器用 `state.aiming`。如果 `my.aiming` 已经在你的某张表里，那一行留在原处或者移到这里都行：在两张表里的同一个标签仍然是同一个标签。就算不在任何表里它也能用：声明一个标签只是加上注释、让它出现在选择器里。

## 坑

| 症状 | 原因 |
| --- | --- |
| 一个名字填不进 **Tag** | 格式不对：字母、数字、`_` 和 `-`，各段用单个点连起来 |
| 你的标签不在选择器里 | 表没保存。或者没有东西声明它：把它输进名字输入框再 **Use**，没声明照样能用 |
| 一条关于 `state.cc` 的规则漏掉了一次眩晕 | 不应该：父级算数。除非它是精确检查（**Exact Match**、`anyExact`、技能的 **Input Tags**） |
| 眩晕挡不住你的某个技能 | 它的 **Asset Tags** 里 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry` 一个都没有 |
| 你自己的控制作用到了持有 `state.cc_immune` 的身体上 | 只有 `es:cc_immune` 会按授予的标签挡掉它。要挡住来自其他来源的这个标签，你的效果需要 **Block (Application)** `state.cc_immune`，就像内置的那样 |
| `es:cleanse` 没移除你的减益 | 你的效果的资产标签里没有 `effect.debuff` |
| 无敌的身体还是被眩晕了 | `state.invulnerable` 拒绝的是伤害，不是控制。再加上 `state.cc_immune` |
| 一个效果或 **Tag Window** 给了 `mover.disable_landing`，却没能阻止落地 | 落地只读移动系统自己持有的标签：用分层移动或移动修饰器来给 |
| 一个键什么也没启动，尽管授予在听动作标签的父级 | **Input Tags** 是精确匹配的 |
| 死亡技能在玩家身上从不启动 | `event.death` 是在服务端发送的：**Local Predicted**（本地预测）的技能永远听不到它。改成 **Server Initiated** 或 **Server Only** |
| 脚本在玩家的游戏里加的标签，服务端看不到 | 松散标签只属于那个副本自己。要在服务端添加，开着 **Should Replicate** 让所有人都看到 |
| 身体或技能上有一个 `new.tag` | 列表的 **+** 加出来的占位没改 |
| 给标签改名后，提到它的资产不再匹配 | 改名后没保存表，所以没写下重定向 |

Java 中见：[Java 中的标签、属性与效果](./java/effects.md)。
