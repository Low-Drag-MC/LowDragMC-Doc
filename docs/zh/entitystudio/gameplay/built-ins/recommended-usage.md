# 使用标准

ES 自带一套标准：一套标签名、一组现成的效果，以及它们用到的属性。这一页是用它搭建战斗游戏日常部分的推荐做法（冷却、消耗、控制、伤害、推开、韧性、回复、输入），每一项都给出该用的资产和数值，并在 `my_character` 上举一个简短的例子。

照着标准做，各自做的东西才能拼到一起。用 `es:stun` 做的眩晕，和别人的眩晕一样：被同一种免疫拒绝，被同一种净化移除，挡住同样的技能。标了 `ability.attack` 的技能会被每一种眩晕挡住，包括你从没见过的模组里的眩晕。你自己另起一个标签做的眩晕，这些都对不上。

## 各部分怎么配合

| 部分 | 是什么 | 例子 |
| --- | --- | --- |
| 标签 | 一个名字，也是一个标记：身体处于什么状态、技能是什么、效果是什么 | `state.cc.stunned`、`ability.attack`、`effect.debuff` |
| 效果 | 一个模板，挂到身体上就会做事：改属性、给身体加标签、阻止或打断技能 | `es:stun`、`es:damage`、`es:cooldown` |
| 属性 | 身体上的一个数 | `es:health`、`es:attack_power`、`es:armor` |

效果通过属性改数值，通过标签改状态。技能、AI 和别的效果都靠查标签来做决定。

```mermaid
flowchart LR
    S["技能或攻击"] --> E["带参数的效果"]
    E --> A["属性改变"]
    E --> T["身体得到标签"]
    T --> R["技能、AI、效果读标签"]
```

每一部分单独的介绍见 [Gameplay 标签](../tags.md)、[属性与属性集](../attributes.md)和[效果](../effects/index.md)。

### 效果是模板

效果资产写的是做什么：持续多久、改哪些属性、给哪些标签、阻止或打断哪些技能。应用它，就是把一份副本挂到身体上。即时效果做完自己的事，什么也不留下。

### 参数

应用方可以给这份副本传数，每个数放在一个 `data.*` 标签下：`data.damage` 7、`data.duration` 0.8。效果里某个数值的 **Magnitude From**（数值来源）设为 **Parameter**（来自参数）并填上这个标签，就用传进来的数。于是一个效果资产能用在很多地方：这一击伤害 3、那一击伤害 8，这次眩晕 0.5 秒、那次 2 秒。

| 规则 | |
| --- | --- |
| 没传 | 每个内置效果的每个参数都有默认值：`es:stun` 不给 `data.duration` 就持续 1 秒。你自己的效果，打开 **Default When Unset**（没填时用默认值）就能给一个默认值。没有默认值时，没传的参数读作 0，日志里提示一次 |
| **Coefficient**（系数） | 乘到传进来的数上。消耗或一次命中传正数；把它扣掉的那一行用 −1 |
| 各给各的 | 一个效果那一行的数只给那个效果。一击同时造成伤害和中毒：给 `es:damage` 传 `data.damage` 6，给 `es:poison` 传 `data.damage` 1（每一跳），两者互相看不到对方的数 |
| **Hit Parameters**（命中参数） | 攻击窗口还有第二个列表 **Hit Parameters**，给脚本用 **Get Hit Parameter**（获取命中参数）读（「这一击把对方打飞 8 格」）。任何效果都不读它们 |
| 读了什么 | 打开效果：最上面的 **Parameters It Reads**（读的参数）列出每个参数、在哪里用到、没传时是多少 |

### 在哪里给参数

每个指定要应用哪个效果的地方都是同一个样子：选效果，下面一个 **Parameters**（参数）列表，一行一个 **Tag**（标签）→ **Value**（值）。选好效果后，它下面的读数会列出它读什么、每个有没有默认值、哪些还没填（**Fill In**（填写）会加一行）。

| 在哪里 | 应用到 | 什么时候 |
| --- | --- | --- |
| 攻击窗口的 **Effects**（效果），在蒙太奇里 | 它打中的身体 | 每次命中。见战斗章 <!-- check: link the combat chapter's attack window page once it exists --> |
| 连招招式的 **Cost**（消耗）和 **Start Effects**（开始时效果） | 做这个招式的身体 | 招式开始时。见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md) |
| 技能的 **Cost** 和 **Additional Costs**（额外消耗） | 使用这个技能的身体 | 技能提交时；连招技能在第一招开始时提交。见[消耗与冷却](../abilities/costs-and-cooldowns.md) |
| 技能集的 **Effects** | 得到这个技能集的身体 | 给技能集时；拿走技能集时撤掉。见[技能集](../abilities/granting-and-activation.md#技能集) |
| 脚本 | 应用节点指定的那个身体 | **Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格），然后 **Set Effect Parameter**（设置效果参数），然后一个 **Apply Gameplay Effect Spec To …**（对……应用 Gameplay 效果规格）节点。见[先构建规格](../effects/applying.md#先构建规格) |

`/es effect apply` 不传参数：一切都读默认值，或者 0。

### 标准参数名

| 参数 | 意思 | 谁读 |
| --- | --- | --- |
| `data.damage` | 一击的伤害，或一跳的伤害 | `es:damage`（基础伤害）、`es:burning` 和 `es:poison`（每一跳） |
| `data.healing` | 治疗多少 | `es:healing` |
| `data.duration` | 持续多久，单位秒 | `es:cooldown`、`es:timed_state`、除 `es:knockup` 外的每种控制、防御状态、`es:burning`、`es:poison`、`es:poise_broken`。技能的 **Cooldown Seconds**（冷却秒数）也放在它下面传进来 |
| `data.cost` | 一次消耗扣多少。没填就什么也不扣 | `es:stamina_cost`、`es:mana_cost`，以及你自己的消耗效果 |
| `data.knockback` | 推得多猛，用 Minecraft 的击退单位（它的近战一击是 0.4） | `es:knockback` |
| `data.knockup` | 抛多高，单位格 | `es:knockup` |
| `data.poise_damage` | 一击削掉多少韧性 | `es:poise_damage` |

意思对得上时就用这些名字，这样任何内置效果、任何人的效果都能直接换进来。只有你自己的效果读的数，放在你自己的名字下：`data.<你的模组>.<名字>`，命名规则见 [Gameplay 标签](../tags.md)。

## 做法一览

| 你想要 | 用 | 给它 |
| --- | --- | --- |
| [冷却](#冷却) | 技能的 **Cooldown Seconds** 和 **Cooldown Tags**（冷却标签） | 秒数，以及它自己的一个 `cooldown.*` 标签 |
| [消耗](#消耗) | **Cost** 选 `es:stamina_cost` 或 `es:mana_cost` | `data.cost` |
| [眩晕和其他控制](#控制) | `es:stun`、`es:stagger`、`es:knockdown`、`es:knockup`、`es:root`、`es:silence` | `data.duration`（`es:knockup` 用 `data.knockup`） |
| [伤害](#伤害与治疗) | `es:damage` | `data.damage` |
| [治疗](#伤害与治疗) | `es:healing` | `data.healing` |
| [推开](#击退与击飞) | `es:knockback` | `data.knockback` |
| [抛向空中](#击退与击飞) | `es:knockup` | `data.knockup` |
| [韧性](#韧性) | `es:poise` 属性集和 `es:poise_damage` | `data.poise_damage` |
| [体力、法力、韧性回复](#回复) | 技能集 **Effects** 里的 `es:stamina_regen`、`es:mana_regen`、`es:poise_regen` | 什么都不用 |
| [按键启动技能](#输入) | 一个内置输入动作，或你自己的动作上的 **Input Tags**（输入 Tags） | 授予时填同一个 `input.*` 标签 |

每个内置效果读什么、给什么，全在[内置效果与公式](./effects.md)。

## 冷却

身体持有技能的冷却标签期间，这个技能就在冷却中。冷却效果在持续期间把这个标签给身体；时间一到，效果和标签一起消失。

### 常规做法

在技能的 **Details**（细节）→ **Costs and Cooldown**（消耗与冷却）里（连招招式是 **Cost, Cooldown and Effects**（消耗、冷却与效果），见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md)），只填：

| 行 | 设为 |
| --- | --- |
| **Cooldown Seconds** | 多久 |
| **Cooldown Tags** | 这个技能自己的一个标签：`cooldown.skill.fireball`，或 `cooldown.<你的模组>.<技能>` |
| **Custom Cooldown Effect**（自定义冷却效果） | 保持折叠，留空 |

提交时，ES 把内置的 `es:cooldown` 挂到身体上：秒数作为它的 `data.duration` 传进去，这些标签在它持续期间一直被持有。

::: warning 标签必须填
只填秒数、不填标签，什么都不会冷却：没有东西标记身体正在冷却。这几行下面黄色的 **Cooldown Check**（冷却检查）那一行会提示这一点。
:::

| 规则 | |
| --- | --- |
| 每个技能一个自己的标签 | 它们各冷各的。共用一个标签的技能共用一个冷却：喝了一种药水，所有药水都要等 |
| 每次使用一份自己的副本 | `es:cooldown` 不堆叠：每次使用都挂上单独的一份，带着自己的秒数和标签 |
| 剩余时间 | 找持有这个技能冷却标签的那一份。在图表里用 **Get Cooldown Time Remaining**（获取冷却剩余时间）。调试器把每一份列在单独一行，下面是它持有的标签 |
| 什么时候开始 | 技能**提交**时，和支付消耗同时。开始运行图表不算提交：在 **Commit Ability**（提交技能）之前被打断的技能既不冷却也不支付。**Commit Ability Cooldown**（提交技能冷却）只开始冷却。连招技能在第一招开始时自己提交，整套连招只提交一次；连招招式在招式开始时进入冷却 |
| 清掉所有冷却 | `es:cooldown` 带着资产标签 `effect.cooldown`。移除带这个标签的效果，所有冷却就一起结束 |

### 自己的冷却效果

**Custom Cooldown Effect**（折叠着）用于秒数和标签说不清的情况：会被某个属性缩短的冷却、充能、冷却期间还要做的别的事、随技能等级变长的时长。秒数和标签照样交给它：秒数作为 `data.duration`，标签作为它持有的标签。

::: warning 别让你的冷却效果堆叠
把它的 **Stack**（堆叠方式）保持为 **None**（无）。会堆叠的冷却效果会把不同技能的冷却合并成一份，最新那个的标签和时间会替换掉其他的。
:::

### 在 `my_character` 上

`my_attack` 的 **Cooldown Seconds** 是 0.5，**Cooldown Tags** 是 `cooldown.my.attack`；`my_dodge` 是 2 和 `cooldown.my.dash`，都是[消耗与冷却](../abilities/costs-and-cooldowns.md)里设好的。`my_combo` 在[你的第一个连招](../combos/first-combo.md)里接管了左键，它自己没有冷却；它的重击终结招按 `cooldown.my.heavy` 冷却，这个冷却设在招式上（[终结技、按住与蓄力](../combos/finishers-and-charges.md#_4-添加重击招式)）。每个都只用自己的标签，所以挥砍从不会拖慢闪避。

想试试一次清掉所有冷却，做一个效果 `my_refresh`：

1. **Gameplay Effect**（Gameplay 效果）→ **Add a New Resource**（添加新资源），命名为 `my_refresh`。**Duration**（持续时间）保持 **Instant**（即时）。
2. **Components**（组件）→ **+** → **Kind**（类型）选 **Remove Other Effects**（移除其他效果）。**Effect Queries**（效果查询）→ **+**：**Effect Tag Query**（效果标签查询）填 `any(effect.cooldown)`。
3. **Save**（保存）。

按 **V** 闪避，然后马上 `/es effect apply @s my_refresh`。**V** 立刻又能闪避：那份冷却没了。<!-- check: verify in game: my_refresh removes the es:cooldown copy and V dodges again within the two seconds -->

## 消耗

### 常规做法

| 资源 | **Cost** | **Parameters** | 身体需要 |
| --- | --- | --- | --- |
| 体力 | `es:stamina_cost` | `data.cost` = 多少 | **Attribute Sets**（属性集）里有 `es:stamina` 属性集（或它的副本） |
| 法力 | `es:mana_cost` | `data.cost` = 多少 | `es:mana` 属性集（或它的副本） |

每个技能都选同一个效果，各给各的量：这里 10，那里 20。两者都立即扣掉这个量，并让回复暂停一会儿（它们会挂上 `es:stamina_regen_pause` 或 `es:mana_regen_pause`），见[回复](#回复)。

| 规则 | |
| --- | --- |
| 付不付得起 | 技能开始前用同样的数检查。每个消耗效果单独对照当前值检查；几个消耗不加在一起算。付不起的身体不会开始这个技能，原因是 `ability.activate_fail.cost`（只有 Java 能通过 `onAbilityFailed` 收到） |
| 连招 | 连招技能自己的 **Cost** 在第一次按下时检查，在第一招开始时支付一次。招式自己的 **Cost** 在走一条接法去往它之前检查，在招式开始时支付 |
| **Additional Costs** | 更多消耗效果，各带自己的 **Parameters**：同时扣体力和一次充能 |
| 没有 `data.cost` | 什么也不扣，日志里提示一次。读数里标着 *没填——读作 0* |
| 没有这个属性 | 身体从没得到过的属性上的消耗（没有体力属性集的身体上用 `es:stamina_cost`）永远付不起：技能永远不会开始，日志里提示一次 |

### 别的资源

充能、弹药、怒气：自己做一个消耗效果。

| 部分 | 设为 |
| --- | --- |
| **Duration** | **Instant** |
| **Modifiers**（修饰器） | 这个资源的属性，**Add (Base)**（加（基础）），**Magnitude From** 选 **Parameter**，**Parameter**（参数）填 `data.cost`，**Coefficient** −1 |
| **Components** | **Tags This Effect Has (Asset Tags)**（此效果拥有的标签（资产标签））填 `effect.cost` |
| 如果这个资源会回复 | **Apply Additional Effects**（应用附加效果）→ **On Application Gameplay Effects**（应用时的效果）：你的暂停效果，就像 `es:stamina_cost` 会挂上 `es:stamina_regen_pause` 那样 |

### 在 `my_character` 上

`my_attack` 的 **Cost** 是 `es:stamina_cost`，`data.cost` 为 4，`my_stamina` 有 30 点体力：挥七下，第八下被拒绝，直到体力回来。完整步骤见[例 1：消耗体力的挥砍](../abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)。`my_combo` 从[你的第一个连招](../combos/first-combo.md)起就在左键上，它可以用自己的 **Cost** 每套连招付一次同样的消耗（在第一招开始时支付），也可以用每个招式的 **Cost** 每挥一下付一次：见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md#例子-1：每串扣体力)。

## 控制

### 六种控制

| 效果 | 给的标签 | 持续（默认） | 让身体站住不动 | 阻止并打断 |
| --- | --- | --- | --- | --- |
| `es:stun` | `state.cc.stunned` | `data.duration`（1 秒） | 是 | 攻击、技能、闪避、格挡、弹反 |
| `es:stagger` | `state.cc.staggered` | `data.duration`（0.5 秒） | 是 | 同上 |
| `es:knockdown` | `state.cc.knocked_down` | `data.duration`（1.5 秒） | 是 | 同上 |
| `es:knockup` | `state.cc.airborne` | 被抛起 `data.knockup` 格的那段飞行时间（1.5） | 是 | 同上 |
| `es:root` | `state.cc.rooted` | `data.duration`（2 秒） | 是 | 什么都不挡：技能照样能用 |
| `es:silence` | `state.cc.silenced` | `data.duration`（3 秒） | 否 | 只挡技能（`ability.skill`）；走路和攻击照样能用 |

「让身体站住不动」指这个效果还会给 `state.movement_stopped`。「攻击、技能……」指 **Asset Tags**（资产标签）在 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block` 或 `ability.parry` 之下的技能。

| 规则 | |
| --- | --- |
| 不受影响 | 受击反应和死亡技能。标了 `ability.behavior.usable_while_cc` 的技能，比如解控技 |
| 再挨一次 | 重新计时。时间不累加 |
| 给你的技能打标签 | **Asset Tags** 里这五个标签一个都没有的技能，永远不会被挡住：给每个技能标上它是什么 |
| 由 Minecraft 移动的身体 | `state.movement_stopped` 只拦得住 ES 的 **Character Movement**（角色移动）。没有它的生物、或原版玩家，被眩晕或定身时照样能走；只有它的技能被挡住 |
| 死亡 | 身体死亡时所有控制都会移除 |

### 什么能挡住控制

| 身体持有 | 来自 | 效果 |
| --- | --- | --- |
| `state.cc_immune` | `es:cc_immune`、你自己的效果，或直接加上的标签 | 内置控制都挂不上。`es:cc_immune` 本身还会拒绝每个给 `state.cc` 标签的效果，包括其他模组的控制 |
| `state.super_armor` | `es:super_armor`，或蒙太奇里的标签窗口 | 照样受到伤害，韧性也照样被削，但内置控制都挂不上，`es:knockback` 也挂不上。任何效果的 **Knock Back Target**（击退目标）和 **Knock Up Target**（击飞目标）都让它留在原地，它的击退抗性保持满值：攻击、箭、脚本的推都推不动它。爆炸照样能推。你自己的控制和力要自己检查这个标签 |
| `state.invulnerable` | `es:invulnerable`，或标签窗口 | 每次命中都被拒绝（虚空和 `/kill` 除外）；效果推不动它、抛不起它，它的韧性也不会被削 |

| 同样属于标准 | 做什么 |
| --- | --- |
| `es:guard_broken` | 在 `data.duration`（1.5 秒）内身体不能格挡或弹反；正在进行的格挡会被打断。给 `state.guard.broken` |
| `es:cleanse` | 移除所有带 `effect.debuff` 的效果：控制、燃烧、中毒、破防、破韧 |

### 自己的控制

标准里还没有的控制（冰冻、睡眠），只要照内置控制的样子做，就能符合上面所有规则：

| 部分 | 设为 |
| --- | --- |
| **Grant Tags to Target Actor**（向目标 Actor 授予标签） | `state.cc` 下的一个标签：`state.cc.<你的模组>.<名字>`。如果它让身体站住不动，再加 `state.movement_stopped` |
| **Tags This Effect Has (Asset Tags)** | `effect.debuff` 和 `effect.remove_on_death` |
| **Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签） | **Block (Application)**（阻止（应用时））填 `state.cc_immune`、`state.super_armor` |
| **Block Abilities with Tags**（按标签阻止技能）和 **Cancel Abilities with Tags**（按标签取消技能） | **Tags**（标签）填 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry`；**Except**（除外）填 `ability.behavior.usable_while_cc` |
| **Timing**（时间） | **Has Duration**（有持续时间），**Duration Magnitude**（持续时间数值）来自 **Parameter** `data.duration`，带一个默认值 |
| **Stacking**（堆叠） | **Aggregate by Target**（按目标聚合），**Stack Limit**（堆叠上限）1 |

这样一来，`es:cc_immune` 和霸体会拒绝它，`es:cleanse` 会移除它，死亡会把它拿掉，任何问「身体是否处于 `state.cc` 之下？」的东西都能看到它。这些组件见[效果组件](../effects/components.md)。

### 在 `my_character` 上

`my_combo`（在左键上）和之前的 `my_attack` 一样带着 `ability.attack`，`my_dodge` 带着 `ability.dodge`，所以眩晕能把两者都挡住。

| 做 | 看到 |
| --- | --- |
| `/es effect apply @s stun` | 一秒内身体不走，左键什么也挥不出，**V** 也不闪避 |
| `/es effect apply @s cc_immune`，然后两秒内 `/es effect apply @s stun` | 聊天栏显示 `failed to apply 'es:stun' to …`：眩晕被拒绝了 |

<!-- check: verify in game: during es:stun my_dodge does not start on V, and es:stun is refused while es:cc_immune holds -->

更长的眩晕由应用方的 `data.duration` 决定：在技能里，**Make Outgoing Gameplay Effect Spec** 选 `es:stun`，**Set Effect Parameter** 设 `data.duration` 为 2，再 **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格）。

## 伤害与治疗

### 常规做法

`es:damage` 加 `data.damage`：

```
伤害 = （data.damage，没填时用攻击方的 es:attack_power）× 倍率，最低 0
```

然后这一击和其他每一击走同一条路，不管是谁造成的（[每一击，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)）：目标的护甲按 Minecraft 的曲线减免一次，然后是抗性提升和保护，然后乘上 `es:damage_taken`，然后交给目标的 **Incoming Damage Effect**（受到伤害效果），剩下的从伤害吸收的心和生命值里扣。

| 规则 | |
| --- | --- |
| 0 就是没打中 | 公式结果为 0 时，效果的条件效果不会跟着发生。被护甲挡掉的一击不算没打中 |
| 经过 Minecraft | 这个数写进元属性 `es:damage`，不直接写进生命值。效果一结束，它就变成一次真正的 Minecraft 受伤（受击闪红、受伤事件、击杀归属），然后回到 0。它既不等 Minecraft 的受击保护时间，也不会开始一段受击保护。`es:healing` 对治疗也一样 |
| 伤害类型 | 效果上没有 **Damage Type**（伤害类型）组件时，按应用方自己的攻击造成（玩家的、生物的）；效果自己挂到身体上，或者没有活着的应用方时，按 `es:generic`。这三种情况护甲都算。**Damage Type** 是 `minecraft:magic` 的一击，护甲不减免 |
| 不推人 | 效果的伤害从不推人，这和 Minecraft 自己的攻击不同。要推就加 `es:knockback`，见[击退与击飞](#击退与击飞) |
| 治疗 | `es:healing` 加 `data.healing`。没填就治疗 0，日志提示一次 |
| 只有一份护甲 | `es:armor` 是身体的全部护甲：穿戴的、它这种生物自带的、其他模组和属性集的 **Base**（基础值）给的，以及效果加的。Minecraft 显示的也是同一个数。效果扣护甲时，也会从穿戴的护甲里扣，最低到 0。见[护甲与 `es:armor`](../vanilla-health-and-damage.md#护甲与-es-armor) |
| 受到的伤害更多或更少 | 目标上的 `es:damage_taken`（默认 1）在护甲之后乘到每一击上：1.5 表示易伤，0.5 表示只受一半。`es:vanilla_damage_taken` 只算 Minecraft 和其他模组的伤害，在护甲之前 |

### 自己写伤害

不用公式，就用修饰器直接写 `es:damage`：**Attribute**（属性）选 `es:damage`，**Add (Base)**，数值随意。`es:burning` 和 `es:poison` 每一跳都是这么做的。这一击照样走完整条路：护甲、`es:damage_taken`、**Incoming Damage Effect**。直接改 `es:health` 的修饰器不算一击：它绕过上面这些，也绕过无敌。

::: warning 只能是即时效果，或周期效果的一跳
元属性只有被即时效果、或周期效果的一跳写入时才起作用。没有 **Period**（周期）的持续效果一直挂着 `es:damage`，什么伤害也不造成。
:::

### 伤害类型

一击有两种「类型」。效果的资产标签说明它是什么构成的，效果之间的免疫和减伤就能按它来查：

| 资产标签 | 用途 |
| --- | --- |
| `effect.damage` | 每个伤害效果（`es:damage` 带着它；你的也给它带上） |
| `effect.damage.physical`、`.fire`、`.frost`、`.lightning`、`.poison`、`.magic` | 它是什么构成的。`es:burning` 带 `.fire`，`es:poison` 带 `.poison` |
| `effect.damage.unblockable` | 你的格挡逻辑应该放过的伤害 |
| `effect.damage.vanilla`、`effect.healing.vanilla` | 受伤或治疗不是来自 ES 时（摔落、岩浆、僵尸的一拳、其他模组），由 **Incoming Damage Effect** 或 **Incoming Healing Effect**（受到治疗效果）在那一次应用上带着，不管那一行指定的是哪个效果。ES 效果或脚本造成的一击上从来没有 |

比如十秒的火焰免疫，就是一个 **Has Duration** 的效果，带 **Immunity to Other Effects**（免疫其他效果），**Effect Tag Query** 填 `any(effect.damage.fire)`。

Minecraft 的伤害类型是这次受伤本身是什么：它决定护甲、抗火、击退和死亡消息。用 **Damage Type** 组件在效果上指定一个。ES 加了三个：

| 伤害类型 | 谁用 | 护甲减免它 | 推人 | 说明 |
| --- | --- | --- | --- | --- |
| `es:generic` | 没有 **Damage Type** 的效果，自己挂到身体上，或者没有活着的应用方时（陷阱） | 是 | 否 | Minecraft 普通的死亡消息 |
| `es:poison` | `es:poison` 的每一跳 | 否 | 否 | |
| `es:burning` | `es:burning` 的每一跳 | 否 | 否 | 算作火焰：有抗火的身体、以及永远不会着火的身体，不受伤害 |

没有 **Damage Type** 时，玩家应用的效果按玩家的攻击造成，生物应用的按生物的攻击造成。

### 在 `my_character` 上

左键的一击经过 `my_damage`，[执行计算](#example-the-attack-decides-the-damage)把它设成用 `data.damage` 6 运行伤害公式：在 `my_combo` 里每个招式的 `Hit` 上（[你的第一个连招](../combos/first-combo.md#_4-做技能)），和之前在 `my_attack` 里一样。内置的 `es:damage` 就是同一个公式，所以按标准做法不需要你自己的效果。在那个图表里应用命中的地方：

| 节点 | 设置 / 连到 |
| --- | --- |
| **Make Outgoing Gameplay Effect Spec**（**Ability**（技能）文件夹） | **Effect**（效果）填 `es:damage` |
| **Set Effect Parameter** | **Spec**（规格）← 规格；**Data Tag**（数据标签）填 `data.damage`；**Magnitude**（数值）填 6 |
| **Apply Gameplay Effect Spec To Target**（**Ability** 文件夹） | **Effect Spec Handle**（效果规格句柄）← **Set Effect Parameter**；**Target Data**（目标数据）← 这次命中的目标数据 |

僵尸每挨一击掉 5.904（6 经过它自带的 2 点护甲），和用 `my_damage` 时一样。`my_damage` 带的那一下推，这时改成 `es:knockback`，用同样的方式在旁边一起应用。

## 击退与击飞

| 效果 | 做什么 | 读 | 被谁拒绝 |
| --- | --- | --- | --- |
| `es:knockback` | 把目标推离应用它的那一方。即时 | `data.knockback`（0.4，Minecraft 的近战一击） | `state.super_armor`、`state.invulnerable` |
| `es:knockup` | 把目标笔直往上抛；它落回升起的地方。在空中时持有 `state.cc.airborne`，一直到飞行结束（时长按高度算出） | `data.knockup`（1.5 格） | `state.cc_immune`、`state.super_armor`、`state.invulnerable`，以及 Minecraft 不让受伤的身体（创造模式的玩家） |

| 规则 | |
| --- | --- |
| 伤害不推人 | 在伤害旁边列上 `es:knockback`。重击：`es:damage` 给 `data.damage` 8，`es:knockback` 给 `data.knockback` 1.2 |
| 不带硬直 | `es:knockback` 只推。又要推又要硬直，就再加 `es:stagger` |
| 抗性 | 目标的击退抗性和它的 `es:vanilla_knockback` 会缩放这一推，和对 Minecraft 的推一样 |
| 追打被抛起的身体 | 只该打中空中身体的后续招式，要求目标身上有 `state.cc.airborne` |
| Minecraft 自己的攻击 | 近战、箭和爆炸保持平常的推力。在霸体的身体上，凡是算击退抗性的（近战、箭、冲击弓、脚本的 **Apply Damage**（应用伤害）或 **Knock Back**（击退））都推不动它；爆炸照样能推 |

### 在你自己的效果里

推和抛是两个组件：**Knock Back Target**，用 **Strength**（力度）；**Knock Up Target**，用 **Height**（高度）。任何效果都能带它们，数值可以是固定数、参数（`data.knockback`、`data.knockup`）或属性。每个都在效果生效时推一次或抛一次：放在持续效果上，也只在那一刻，不会在整个持续期间一直推。

::: info 霸体和你自己的推
在霸体的身体上，**Knock Back Target** 不推，**Knock Up Target** 不抛，而效果的其余部分（包括伤害）照常生效。`es:knockback` 会被整个拒绝，因为它还带着 **Require Tags to Apply/Continue This Effect**，**Block (Application)** 填了 `state.super_armor`、`state.invulnerable`：想让你自己的效果整个都不生效，就加上同样的一行。你自己的力或移动（脚本的弹射、排入的移动）不会去查：自己检查 `state.super_armor`。
:::

### 在 `my_character` 上

`my_damage` 已经用 0.4 的 **Knock Back Target** 推人了（[例子：每一击都击退](../effects/components.md#例子：每一击都带击退)）。换成标准写法，推就是在 `es:damage` 旁边应用的 `es:knockback`，给 `data.knockback` 0.4，重击给 1.2。

想感受一下击飞，在生存模式下：`/es effect apply @s knockup`。身体被抛起 1.5 格，落回原处；打开 **F3+E**，它的标签里会显示 `state.cc.airborne`，直到落地。<!-- check: verify in game: /es effect apply @s knockup throws a survival player 1.5 blocks and F3+E shows state.cc.airborne for the flight -->

## 韧性

韧性是可选的：另一条槽，只决定身体什么时候破韧。

| 步骤 | 发生什么 |
| --- | --- |
| 给身体韧性 | 把 `es:poise` 加到它的 **Ability System**（技能系统）的 **Attribute Sets** 里。没有它，削韧什么也不做 |
| 削韧 | 在伤害旁边列上 `es:poise_damage`，带 `data.poise_damage`（没填时 10）。光有伤害不削韧 |
| 降到 0 | ES 把 **Ability System** 的 **Poise Break Effect**（破韧效果）挂到身体上，没另选就是 `es:poise_broken`（3 秒的 `state.poise_broken`：ES 不给它传参数，所以破韧持续 3 秒），并给身体发 `event.poise.broken`，发起者是打破它的那一方 |
| 破韧期间 | 不会再被削，也不回复。破韧本身不挡任何东西，也不打断任何东西 |
| 破韧结束 | 韧性回满到 `es:max_poise`，不管破韧是怎么结束的 |
| 随时间回复 | 只有身上有 `es:poise_regen` 时才会：距上次被削过了 `es:poise_regen_delay` 秒（3）后，每秒回 `es:poise_regen`（20），回到上限为止 |

| 规则 | |
| --- | --- |
| 破韧做什么 | 由你决定：做一个由 `event.poise.broken` 触发的技能，播放硬直，或者打开终结技的窗口（[触发器](../abilities/granting-and-activation.md#触发器)） |
| 无敌 | 完全不被削 |
| 霸体 | 照样被削：霸体挡的是控制，不是削韧 |
| 更长的破韧 | 复制 `es:poise_broken`，给副本一个更长的 **Duration Magnitude**，在身体的 **Ability System** 上把它选为 **Poise Break Effect**。副本仍然必须给 `state.poise_broken`，并在结束时挂上 `es:poise_refill`，否则韧性停在 0，再也不会破韧 |
| 挂不上的破韧 | 破韧效果被拒绝时（对减益的免疫，或者别处已经给了 `state.poise_broken`），就不算破韧：韧性立刻回满，也不发事件 |

### 在 `my_character` 上

1. 把 `es:poise` 加到 `my_character` 的 **Attribute Sets** 里，保存，再穿一次。
2. 打开 **F3+E**，运行 `/es effect apply @s poise_damage` 十次。每次从 `es:poise` 扣 10（命令不传参数，所以每次都用默认的 10）。
3. 第十次时 `es:poise` 降到 0：**Effects** 显示 `es:poise_broken` 从 3 秒开始倒数，身体持有 `state.poise_broken`。结束后 `es:poise` 回到 100。

<!-- check: verify in game: ten /es effect apply @s poise_damage break my_character's poise, es:poise_broken shows for 3 s, and es:poise refills to 100 -->

除非身上有 `es:poise_regen`，否则这十次之间什么也回不来：要回复，就把它放进 `my_kit` 的 **Effects**。

## 回复

| 规则 | |
| --- | --- |
| 先有属性 | 体力、法力和韧性是可选的属性集（`es:stamina`、`es:mana`、`es:poise`），默认都不给。把它们加到用得上的身体的 **Attribute Sets** 里 |
| 一个一直挂着的效果 | `es:stamina_regen`、`es:mana_regen`、`es:poise_regen`：每 0.25 秒回身体回复速度的四分之一，回到上限为止。每个身体只有一份，不管挂上几次 |
| 不会自动挂上 | ES 从不给身体挂回复。把它放进技能集的 **Effects**：身体拥有这个技能集时就带着它，失去技能集时一起失去。也可以从脚本或 Java 应用它 |
| 暂停 | `es:stamina_cost` 和 `es:mana_cost` 让回复暂停 `es:stamina_regen_delay` / `es:mana_regen_delay` 秒（都是 1）；`es:poise_damage` 暂停 `es:poise_regen_delay` 秒（3）。你自己的体力消耗在 **Apply Additional Effects** 里加上 `es:stamina_regen_pause` |
| 改速度 | 回复速度是一个属性：「体力回复加快 50%」的增益，就是一个持续效果，对 `es:stamina_regen` 做 **Multiply (Compound)**（乘（复合））1.5 |

| 内置速度 | 默认 | 延迟 | 默认 |
| --- | --- | --- | --- |
| `es:stamina_regen` | 每秒 4 | `es:stamina_regen_delay` | 1 秒 |
| `es:mana_regen` | 每秒 5 | `es:mana_regen_delay` | 1 秒 |
| `es:poise_regen` | 每秒 20 | `es:poise_regen_delay` | 3 秒 |

生命回复还不在标准里：没有内置的属性或效果。

### 在 `my_character` 上

`my_kit` 的 **Effects** 里有 `es:stamina_regen`，`my_stamina`（`es:stamina` 的副本）把速度设为每秒 6，所以最后一次挥砍一秒后体力就开始回来。见[例 1：消耗体力的挥砍](../abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)。

## 死亡

| 规则 | |
| --- | --- |
| `effect.remove_on_death` | 带这个资产标签的效果在身体死亡时移除。内置控制、燃烧、中毒和破韧都带着它 |
| **Clear On Death**（死亡时清理技能和效果） | 在身体的 **Ability System** 上：死亡时，取消所有正在运行的技能（标了 `ability.behavior.survives_death` 的除外），移除所有效果，然后才开始死亡技能。默认关闭：只移除上面那些效果 |
| 死后 | 死了的身体只能启动标了 `ability.death` 的技能：死亡动画、遗言 |

更多见[原版生命值与伤害](../vanilla-health-and-damage.md#死亡)。

## 输入

一个按键经过三步到达技能：

```mermaid
flowchart LR
    K["按键"] --> C["输入上下文"]
    C --> A["输入动作"]
    A --> T["输入标签"]
    T --> G["填了同一标签的授予"]
```

| 步骤 | 在哪里 |
| --- | --- |
| 哪个键对应哪个动作 | 一个 **Input Context**（输入上下文），由你的游戏绑定 |
| 动作按下哪些标签 | 动作的 **Input Tags** |
| 哪个技能来响应 | **Input Tags** 里有这个标签的授予：技能集 **Abilities**（技能）里的一行，或 **Ability System** 的 **Abilities** 里的一行（每一行是一个技能、一个 **Input ID**（输入 ID）和 **Input Tags**），或者某个效果授予的技能（**Grant Gameplay Abilities**（授予 Gameplay 技能），它的每一行也有 **Input Tags**） |

### 八个内置动作

| 动作 | 标签 |
| --- | --- |
| **Attack**（攻击），`es_attack` | `input.attack` |
| **Heavy Attack**（重攻击），`es_attack_heavy` | `input.attack.heavy` |
| **Skill**（技能），`es_skill` | `input.skill`（有几个技能键时：`input.skill.1`、`input.skill.2`……） |
| **Dodge**（闪避），`es_dodge` | `input.dodge` |
| **Block**（格挡），`es_block` | `input.block` |
| **Interact**（交互），`es_interact` | `input.interact` |
| **Confirm**（确认），`es_confirm` | `input.confirm` |
| **Cancel**（取消），`es_cancel` | `input.cancel` |

它们都没有绑键：在你自己的输入上下文里绑。或者给你自己的动作加上 **Input Tags**。

| 规则 | |
| --- | --- |
| 按下 | 没在运行的技能开始；正在运行的会被告知这次按下 |
| 松开 | 正在运行的技能会被告知；**Wait Input Release**（等待输入松开）能听到。松开从不启动任何东西 |
| 完全匹配 | `input.attack.heavy` 不会启动授予在 `input.attack` 上的技能 |
| 按在正在运行的技能上 | 不会让它重新开始。要「再按一次就重来」，就用一个 Gameplay 事件启动它，并在 **Instanced Per Actor**（按 Actor 实例化）的技能上打开 **Retrigger Instanced Ability**（重新触发实例化技能） |
| 连招技能 | 授予的那一行必须列出它的连招图用到的每个输入标签：连招只听得到这些。见[怎样选下一招](../combos/choosing-the-next-move.md#按键与-gameplay-事件) |
| 连招的 **Timing**（时机） | **Press**（按下），默认；**Release**（松开），带 **Min Held**（至少按住）秒数；**Held**（按住着）：窗口打开时键还按着，按住键就能把连招接下去 |
| 按住多久来选 | 普通技能按 **Wait Input Release** 的 **Time Held**（按住时间）分支。连招招式列出几条 **Release** 接法，各带自己的 **Min Held**，最长的放最前面 |
| 确认和取消 | 有东西在等确认时（选一个点），`input.confirm` 确认，`input.cancel` 取消，而不是启动技能 |
| 其他来源 | AI 和脚本用 **Press Input Tag**（按下输入 Tag）和 **Release Input Tag**（松开输入 Tag）。Gameplay 事件照样能推进连招，算作一次按下：它走填了它自己的标签、或它上级标签的接法。**Press Input ID**（按下输入 ID）对 **Input ID** 授予照样有效 |
| 每个键只走一条路 | 带标签的动作，就别再为同一个键发事件或按输入 id，否则技能会听到两次 |

### 在 `my_character` 上

`my_combat` 把左键绑到 **Attack**，它按下 `input.attack`；把 **R** 绑到 **Heavy Attack**，它按下 `input.attack.heavy`。`my_kit` 在这两个标签上授予 `my_combo`（[你的第一个连招](../combos/first-combo.md#_5-授予它)、[终结技、按住与蓄力](../combos/finishers-and-charges.md#_5-让授予听得到-r)），之前它在 `input.attack` 上授予的是 `my_attack`。**V** 上的 `my_dash` 带 `input.dodge`，`my_kit` 在同一个标签上授予 `my_dodge`。见[输入标签](../abilities/granting-and-activation.md#输入标签)。

## 标准里还没有的

| 缺的 | 替代做法 |
| --- | --- |
| 减速（`es:slow`） | 你自己的一个持续效果：`es:move_speed` **Multiply (Compound)** 0.7，慢 30%，**Tags This Effect Has (Asset Tags)** 填 `effect.debuff` |
| 冰冻 | `state.frozen` 只是一个名字。照[上面](#自己的控制)做一个你自己的控制 |
| 生命回复 | 还没有属性或效果 |
| 睡眠、恐惧、嘲讽 | 暂时没有计划 |

## 已知限制

| 限制 | |
| --- | --- |
| 由 Minecraft 移动的身体照样能走 | `state.movement_stopped` 只拦得住 ES 的 **Character Movement**：没有它的生物、或原版玩家，被眩晕或定身时照样能走；只有它的技能被挡住 |
