# 内置效果与公式

ES 自带的每个效果和公式：各自做什么、读哪些参数以及它们的默认值、给哪些标签、阻止什么以及被什么拒绝，再加一个常见用法的例子。它们就是标准：做自己的效果之前先用它们，这样你的眩晕、中毒和冷却就和别人的遵循同样的规则。它们怎么组合成冷却、消耗、控制等等，见[使用标准](./recommended-usage.md)。

它们在 **Gameplay Effect**（Gameplay 效果）和 **Calculation**（计算）的 **registered** 文件夹里。要改，就复制一份（[内置资产](./index.md#以内置资产为起点)）。

## 怎么看这些表

| 列 | 意思 |
| --- | --- |
| **做什么** | 对应用到的身体做什么 |
| **读的参数（没填时）** | 它读的参数，以及应用方没传时每个参数取多少。参数是应用效果的一方以 `data.*` 标签传的数字：攻击窗口的 **Effects**（效果）行、连招招式的 **Start Effects**（开始时效果）、技能的 **Cost**（消耗）、技能集的 **Effects**、脚本里的 **Set Effect Parameter**（设置效果参数）。见[参数](../effects/modifiers.md#参数) |
| **持续** | **Instant**（即时）、一段时间，或 **Infinite**（无限）；以及再应用一次会怎样 |
| **给出** | 效果在身上时身体带的标签 |
| **资产标签** | 效果是什么，用于净化、免疫和按标签移除。不给任何身体 |
| **规则** | 它阻止或打断什么，以及被什么拒绝 |

`/es effect apply` 不传参数，所以这样应用的效果全部读默认值；没有默认值的读 0。

29 个效果一览：

| 分组 | 效果 |
| --- | --- |
| [伤害、治疗与冷却](#伤害、治疗与冷却) | `es:damage`、`es:healing`、`es:cooldown`、`es:timed_state` |
| [控制](#控制) | `es:stun`、`es:stagger`、`es:knockdown`、`es:knockup`、`es:root`、`es:silence`，以及推开用的 `es:knockback` |
| [燃烧与中毒](#燃烧与中毒) | `es:burning`、`es:poison` |
| [防御状态与净化](#防御状态与净化) | `es:invulnerable`、`es:super_armor`、`es:cc_immune`、`es:guard_broken`、`es:cleanse` |
| [韧性](#韧性) | `es:poise_damage`、`es:poise_broken`、`es:poise_refill`、`es:poise_regen`、`es:poise_regen_pause` |
| [体力与法力](#体力与法力) | `es:stamina_cost`、`es:stamina_regen`、`es:stamina_regen_pause`、`es:mana_cost`、`es:mana_regen`、`es:mana_regen_pause` |

<figure><img src="/assets/entitystudio/gameplay/builtin-poison.webp" alt="从 registered 文件夹打开的 es:poison，标签页标题为 Poison，Create Editable Copy 旁边是 Read-only (built-in)：Parameters It Reads 列出 data.damage（没填：读作 1）和 data.duration（没填：读作 6）；Timing 里 Duration 为 Has Duration，从 data.duration 读，Period 1，Execute On Application 开；一个修饰器，es:damage，Add (Base)，来自参数 data.damage，默认值 1；Stacking 为 Aggregate by Target，Stack Limit 1；Components 的第一个是 Damage Type es:poison"><figcaption>从 <b>registered</b> 文件夹以只读方式打开的 <code>es:poison</code>：它读的参数、时间设置、唯一的修饰器、堆叠设置，以及它的第一个组件 <b>Damage Type</b>（伤害类型）。</figcaption></figure>

## 伤害、治疗与冷却

| 效果 | 做什么 | 读的参数（没填时） | 持续 | 给出 | 资产标签 |
| --- | --- | --- | --- | --- | --- |
| `es:damage` | 运行[伤害公式](#公式)：造成一下值 `max(0, damage × multiplier)` 的伤害，落到目标身上时再被目标的护甲减免 | `data.damage`（攻击者的 `es:attack_power`） | 即时 | | `effect.damage` |
| `es:healing` | 通过元属性 `es:healing`，给目标恢复 `data.healing` 的生命值 | `data.healing`（**没有**：治疗 0，日志提示一次） | 即时 | | `effect.healing` |
| `es:cooldown` | 技能或连招招式的 **Cooldown Seconds**（冷却秒数）和 **Cooldown Tags**（冷却标签）挂上的就是它：在这些秒数内带着冷却标签 | `data.duration`（1 秒） | 一段时间。每次使用都是单独的一份：从不堆叠 | 挂上它的那一方的冷却标签 | `effect.cooldown` |
| `es:timed_state` | 在一段时间内带着应用方给这一次应用加上的标签，别的什么也不做 | `data.duration`（1 秒） | 一段时间。每次应用都是单独的一份 | 只有用 **Add Granted Tag**（添加授予标签）加上的标签 | |

| 效果 | 规则 |
| --- | --- |
| `es:damage` | 结果为 0 算作未命中：它公式那一行的条件效果不会跟着挂上。它不推人：在旁边再列上 `es:knockback`。公式不减护甲。这一下伤害和所有伤害走同一条路：目标的全部护甲（`es:armor`，也就是 Minecraft 显示的那个数）按 Minecraft 的曲线减一次，然后是抗性提升、保护和 `es:damage_taken`，见[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。没有 **Damage Type** 时，按应用方的攻击（玩家的、生物的）造成，或者是 `es:generic` |
| `es:cooldown` | **Custom Cooldown Effect**（自定义冷却效果）为空、并且设了 **Cooldown Seconds** 或 **Cooldown Tags** 时，自动替你用它。复制它做成你自己的冷却效果时，不能让它堆叠（**Stack**（堆叠方式）选 **None**（无）），否则不同技能的冷却会合并成一个 |
| `es:timed_state` | 需要脚本或 Java：攻击窗口、连招招式、**Cost** 或技能集只能给效果传数字，传不了标签 |

| 效果 | 例子 |
| --- | --- |
| `es:damage` | 攻击窗口的 **Effects**：`es:damage`，`data.damage` 8。不传参数时，这一击就是攻击者的攻击力 |
| `es:healing` | 治疗技能对自己的身体应用 `es:healing`，`data.healing` 为 6 |
| `es:cooldown` | 不用手动选：火球技能把 **Cooldown Seconds** 设为 5，**Cooldown Tags** 设为 `cooldown.skill.fireball` |
| `es:timed_state` | 技能里给自己两秒的 `state.casting`：**Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格）选 `es:timed_state` → **Add Granted Tag** 填 `state.casting` → **Set Effect Parameter** 把 `data.duration` 设为 2 → **Apply Gameplay Effect Spec To Owner**（对拥有者应用 Gameplay 效果规格） |

::: warning 不传参数就没什么用的两个效果
不传 `data.damage` 的 `es:damage` 按攻击者的 `es:attack_power` 打，没东西提高它的话是 1：经过僵尸自带的 2 点护甲，就是 0.94。不传 `data.healing` 的 `es:healing` 治疗 0，所以 `/es effect apply @s healing` 什么也治不了。把数传进去（**Fill In**（填写）会加上这一行），或者复制这个效果，给它的数值设一个 **Default**（默认值），见[修饰器与数值](../effects/modifiers.md#来自参数)。
:::

伤害和治疗怎么作用到 Minecraft 的生命值上，见[原版生命值与伤害](../vanilla-health-and-damage.md)；技能上的冷却见[消耗与冷却](../abilities/costs-and-cooldowns.md#冷却)；连招招式上的见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md)。

## 控制

| 效果 | 做什么 | 读的参数（没填时） | 给出 | 规则 |
| --- | --- | --- | --- | --- |
| `es:stun` | 不能移动，不能行动 | `data.duration`（1 秒） | `state.cc.stunned`、`state.movement_stopped` | 阻止并打断行动 |
| `es:stagger` | 挨打后的硬直 | `data.duration`（0.5 秒） | `state.cc.staggered`、`state.movement_stopped` | 阻止并打断行动 |
| `es:knockdown` | 被击倒在地 | `data.duration`（1.5 秒） | `state.cc.knocked_down`、`state.movement_stopped` | 阻止并打断行动 |
| `es:knockup` | 被竖直抛起 `data.knockup` 格，落回起飞的地方。在空中被控的时间正好是飞行时间，按高度算出 | `data.knockup`（1.5 格） | `state.cc.airborne`、`state.movement_stopped` | 阻止并打断行动。被 `state.invulnerable` 拒绝，也被 Minecraft 不让受伤的身体（创造模式的玩家）拒绝：这时它完全不生效 |
| `es:root` | 不能移动；仍能行动 | `data.duration`（2 秒） | `state.cc.rooted`、`state.movement_stopped` | 什么也不阻止 |
| `es:silence` | 不能用技能；能移动和攻击 | `data.duration`（3 秒） | `state.cc.silenced` | 只阻止并打断 `ability.skill` |

「行动」指 **Asset Tags**（资产标签）在 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block` 或 `ability.parry` 下面的技能。**阻止**是说效果在身上时它们不能启动；**打断**是说效果落上时，已经在运行的会被取消。子标签也算：标了 `ability.attack.heavy` 的技能也是攻击。

六个控制效果共有的规则：

| 规则 | |
| --- | --- |
| 持续 | 一段时间。再应用一次就重新计时；时间不累加（**Aggregate by Target**（按目标聚合），**Stack Limit**（堆叠上限）1） |
| `state.super_armor`、`state.cc_immune` | 身体带着其中任何一个都会拒绝，不管是谁给的：`es:super_armor`、`es:cc_immune`、标签窗口、你自己的效果、脚本加的标签。在控制落上时检查：已经在身上的不受影响 |
| 豁免 | 标了 `ability.behavior.usable_while_cc` 的技能既不被阻止也不被打断：比如解控技。受击反应（`ability.reaction`）和死亡技能（`ability.death`）不算行动，所以永远不会被停下 |
| 资产标签 | `effect.debuff`（所以 `es:cleanse` 能清掉它）和 `effect.remove_on_death`（所以死亡时会移除） |
| `state.movement_stopped` | 在 **Character Movement**（角色移动）下压住身体自己的移动输入（走、跳、潜行……）。推动、抛起和重力仍然会让它移动 |

| 效果 | 做什么 | 读的参数（没填时） | 持续 | 资产标签 | 被谁拒绝 |
| --- | --- | --- | --- | --- | --- |
| `es:knockback` | 把目标从应用者那里推开，和 **Knock Back Target**（击退目标）组件一样。不带硬直 | `data.knockback`（0.4，Minecraft 自己的近战力度） | 即时 | `effect.debuff` | `state.super_armor`、`state.invulnerable` |

`es:knockback` 不给 `state.cc` 标签，所以 `state.cc_immune` 挡不住它。它的推力和所有 ES 的推力一样，按目标的 `es:vanilla_knockback` 和 Minecraft 的击退抗性缩放。

| 效果 | 例子 |
| --- | --- |
| `es:stun` | 攻击窗口的 **Effects**：`es:stun`，`data.duration` 1.5 |
| `es:stagger` | 每一击都带硬直：在攻击窗口里加 `es:stagger`，不传参数，0.5 秒 |
| `es:knockdown` | 连招的最后一击：`es:knockdown`，`data.duration` 2 |
| `es:knockup` | 挑飞技：`es:knockup`，`data.knockup` 3。只该打中空中身体的追击，检查目标有没有 `state.cc.airborne` |
| `es:root` | 缠绕的藤蔓：`es:root`，`data.duration` 3 |
| `es:silence` | 封印弹：`es:silence`，`data.duration` 4 |
| `es:knockback` | 重击推得更远：`es:knockback`，`data.knockback` 1.2。既要推开又要硬直，就在同一个窗口里再加 `es:stagger` |

::: info 霸体挡得住内置控制，挡不住你自己的
`state.super_armor` 拒绝上面全部六个控制和 `es:knockback`，任何效果里的 **Knock Back Target** 和 **Knock Up Target**（击飞目标）也推不动这个身体。你自己的控制、力或移动，要自己检查这个标签：给你自己的控制加上同样的拒绝，在 **Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签）的 **Block (Application)**（应用时阻止）里填 `state.super_armor`。
:::

::: warning 没标签的技能无视控制
**Asset Tags** 里五个标签一个都没有的技能，眩晕时照样启动、照样运行。给每个技能标上它是什么。
:::

::: info 在原版生物上，或 Minecraft 移动的身体上
`state.movement_stopped` 只压得住 **Character Movement**。僵尸（没有 **Ability System**（技能系统），也没有 **Character Movement**）会被眩晕，但没有东西拦得住它自己走路和攻击；原版玩家也照样能走，只是技能被阻止。在僵尸身上，只看得到 `es:knockback` 和 `es:knockup` 的推动。
:::

## 燃烧与中毒

| 效果 | 做什么 | 读的参数（没填时） | 持续 | 给出 | 资产标签 |
| --- | --- | --- | --- | --- | --- |
| `es:burning` | 落上时造成 `data.damage` 的伤害，之后每秒一次 | `data.damage` 每跳（1）；`data.duration`（4 秒） | 一段时间，每秒一跳。再应用一次就重新计时；每跳伤害不叠加 | `state.burning` | `effect.debuff`、`effect.damage.fire`、`effect.remove_on_death` |
| `es:poison` | 同上 | `data.damage` 每跳（1）；`data.duration`（6 秒） | 同上 | `state.poisoned` | `effect.debuff`、`effect.damage.poison`、`effect.remove_on_death` |

| 行为 | |
| --- | --- |
| 每一跳 | 落上时一跳，之后每秒一跳，最后一跳正好在结束时：用 `/es effect apply` 应用时，`es:burning` 跳 5 次，`es:poison` 跳 7 次。正好在最后一刻该跳的那一下，会在效果移除之前打出，见[持续时间、周期与堆叠](../effects/duration-and-stacking.md#计时怎么走) |
| 伤害类型 | 不管是谁应用的，每一跳都以伤害类型 `es:burning` 或 `es:poison` 造成，直接写进 `es:damage`：不经过公式，所以不看攻击力。两种类型都不被护甲减免；抗性提升、保护和 `es:damage_taken` 仍然算，见[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。两种都不推动身体 |
| 火 | `es:burning` 不会让身体着火。但它算火焰：有抗火的身体，以及永远不会着火的身体（烈焰人），都不受它伤害 |
| 是谁伤的 | 每一跳都算应用效果的那一方造成的伤害：身体闪红、发出受伤音效，并反过来对付攻击者。每一跳不等 Minecraft 的受击保护时间，也不触发它：同一时刻的一击照样全额打中 |
| 只免疫一种 | 免疫火或毒，是按资产标签判断的：**Immunity to Other Effects**（免疫其他效果），**Effect Tag Query**（效果标签查询）填 `any(effect.damage.fire)` |

| 效果 | 例子 |
| --- | --- |
| `es:burning` | 火焰剑：在同一个攻击窗口里，`es:damage` 带 `data.damage` 6，`es:burning` 带 `data.damage` 1 和 `data.duration` 5。每个效果只拿到自己那一行的数 |
| `es:poison` | 毒刃：`es:poison`，`data.damage` 2，`data.duration` 8 |

## 防御状态与净化

| 效果 | 做什么 | 读的参数（没填时） | 给出 | 资产标签 | 规则 |
| --- | --- | --- | --- | --- | --- |
| `es:invulnerable` | 不受伤害，效果也推不动、抛不起它 | `data.duration`（1 秒） | `state.invulnerable` | `effect.buff` | 拒绝每一下伤害，包括效果的伤害，虚空和 `/kill` 除外。`es:knockback`、`es:knockup`、**Knock Back Target**、**Knock Up Target** 和 `es:poise_damage` 对这个身体都不起作用 |
| `es:super_armor` | 照常受伤害，但控制落不上，攻击也推不动它 | `data.duration`（1 秒） | `state.super_armor` | `effect.buff` | 六个控制和 `es:knockback` 都拒绝带这个标签的身体；任何效果里的 **Knock Back Target** 和 **Knock Up Target** 都推不动它，但那个效果的其余部分照样生效（[击退目标](../effects/components.md#击退目标)）。它的击退抗性保持满值，所以生物或玩家的攻击、箭、冲击附魔的弓，以及脚本的 **Apply Damage**（应用伤害）或 **Knock Back**（击退）也推不动它；爆炸仍然能推动它。韧性照样会被削 |
| `es:cc_immune` | 控制落不上 | `data.duration`（2 秒） | `state.cc_immune` | `effect.buff` | 内置控制都拒绝带这个标签的身体。这个效果还会挡下所有会给出 `state.cc` 标签的效果，包括别的模组的控制 |
| `es:guard_broken` | 一段时间内不能格挡或弹反 | `data.duration`（1.5 秒） | `state.guard.broken` | `effect.debuff` | 阻止并打断 `ability.block` 和 `ability.parry`，`usable_while_cc` 也不例外。不被 `state.cc_immune` 拒绝（它不是控制），死亡时也不移除 |
| `es:cleanse` | 移除资产标签里有 `effect.debuff` 的每个效果，所有堆叠层：控制、燃烧、中毒、`es:guard_broken`、`es:poise_broken`，以及你自己的减益 | | | | 即时 |

四个持续的效果再应用一次就重新计时；时间不累加。

| 效果 | 例子 |
| --- | --- |
| `es:invulnerable` | boss 登场时三秒无敌：它对自己应用 `es:invulnerable`，`data.duration` 3。闪避的无敌帧，更常用它蒙太奇里给出 `state.invulnerable` 的标签窗口来做 |
| `es:super_armor` | 大招出手时的霸体：连招招式的 **Start Effects**（[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md)）里放 `es:super_armor`，`data.duration` 0.8。在一个蒙太奇里，用给出 `state.super_armor` 的标签窗口也一样 |
| `es:cc_immune` | 起身后一秒免控，防止连续眩晕：对自己应用 `es:cc_immune`，`data.duration` 1 |
| `es:guard_broken` | 破防重击：攻击窗口打开 **Also When Blocked**（被格挡时也触发），`es:guard_broken`，`data.duration` 2 |
| `es:cleanse` | 解控技（资产标签 `ability.skill` 和 `ability.behavior.usable_while_cc`）对自己的身体应用 `es:cleanse` |

## 韧性

韧性是第二条槽，只决定身体什么时候破韧。身体要有 `es:poise` 属性集：没有的话就没东西可削。

```mermaid
flowchart LR
  D[es:poise_damage] --> P[es:poise 下降]
  P --> Z[降到 0]
  Z --> B[es:poise_broken 和 event.poise.broken]
  B --> R[结束时 es:poise_refill]
```

| 效果 | 做什么 | 读的参数（没填时） | 持续 | 给出 | 规则 |
| --- | --- | --- | --- | --- | --- |
| `es:poise_damage` | 从 `es:poise` 削掉 `data.poise_damage`，然后挂上 `es:poise_regen_pause` | `data.poise_damage`（10） | 即时 | | 被 `state.invulnerable` 拒绝，也被已经处于 `state.poise_broken` 的身体拒绝。霸体挡不住它 |
| `es:poise_broken` | `es:poise` 降到 0 时由 ES 挂上，除非身体的 **Ability System** 指定了别的 **Poise Break Effect**（破韧效果）。只是一个状态：不让任何东西停下，也不打断任何东西 | `data.duration`（3 秒）。ES 应用它时不传参数，所以破韧持续 3 秒；要更长，就用一个改了持续时间的副本，填为 **Poise Break Effect** | 一段时间。它移除时，不管是怎么移除的，都会挂上 `es:poise_refill` | `state.poise_broken` | 资产标签 `effect.debuff`、`effect.remove_on_death` |
| `es:poise_refill` | 把 `es:poise` 设为身体的 `es:max_poise` | | 即时 | | 在 `es:poise_broken` 结束时由它挂上 |
| `es:poise_regen` | 每 0.25 秒回复身体 `es:poise_regen` 的四分之一，回到 `es:max_poise` 为止 | | 无限；每个身体一份 | | 带着 `state.regen_paused.poise` 或 `state.poise_broken` 时被抑制 |
| `es:poise_regen_pause` | 暂停韧性回复 | | 身体的 `es:poise_regen_delay`（3 秒）；再应用一次就重新计时 | `state.regen_paused.poise` | 由 `es:poise_damage` 挂上 |

`es:poise` 降到 0 时，**Ability System** 自己挂上它 **Poise Break Effect** 那一行指定的效果（没选别的就是 `es:poise_broken`，持续默认的 3 秒），并给身体发出 `event.poise.broken`，把韧性削到 0 的那一方作为发起者。破韧期间，韧性既不会被削，也不会回复。破韧之后做什么（硬直、给处决留出空档），由你自己的一个被 `event.poise.broken` 触发的技能决定（[触发器](../abilities/granting-and-activation.md#触发器)）。挂不上的破韧（被免疫拒绝、身体已经因为别的原因带着 `state.poise_broken`，或者 **Poise Break Effect** 不在资源库里）不算破韧：韧性立刻回满，也不发事件。

::: tip 更长的破韧
复制 `es:poise_broken`（[内置资产](./index.md#以内置资产为起点)），给副本换一个 **Duration Magnitude**（持续时间数值），再把它选为身体的 **Poise Break Effect**。保留副本给出的东西和结束时挂上的东西：`state.poise_broken` 和 `es:poise_refill`。没有回满的话，破韧结束后韧性一直是 0，再也不会破韧。
:::

| 效果 | 例子 |
| --- | --- |
| `es:poise_damage` | 重击削韧：在攻击窗口里，除了 `es:damage` 再加 `es:poise_damage`，`data.poise_damage` 30。光有伤害不会削韧 |
| `es:poise_broken` | 破韧时硬直：由 `event.poise.broken` 触发的技能播放自己的硬直动作，并打开处决窗口 |
| `es:poise_regen` | 精英敌人的技能集在 **Effects** 里列上它：一段时间不挨打，韧性就会回来 |
| `es:poise_regen_pause` | 不用手动选：`es:poise_damage` 会挂上它 |

## 体力与法力

| 效果 | 做什么 | 读的参数（没填时） | 规则 |
| --- | --- | --- | --- |
| `es:stamina_cost` | 立即从 `es:stamina` 扣掉 `data.cost`，然后挂上 `es:stamina_regen_pause` | `data.cost`（**没有**：什么也不扣，日志提示一次） | 即时。作为技能或连招招式的 **Cost** 时，会先按同样的 `data.cost` 检查：付不起的身体不会启动技能，也没有接法能接到这个招式 |
| `es:mana_cost` | 立即从 `es:mana` 扣掉 `data.cost`，然后挂上 `es:mana_regen_pause` | `data.cost`（**没有**） | 同上 |

两个都带资产标签 `effect.cost`，所以查询消耗时能找到它们；给你自己的消耗效果也加上这个标签。

| 效果 | 做什么 | 持续 | 给出 | 规则 |
| --- | --- | --- | --- | --- |
| `es:stamina_regen` | 每 0.25 秒回复身体 `es:stamina_regen` 的四分之一，回到 `es:max_stamina` 为止 | 无限；每个身体一份，不管挂上多少次 | | 带着 `state.regen_paused.stamina` 时被抑制 |
| `es:stamina_regen_pause` | 暂停体力回复 | 身体的 `es:stamina_regen_delay`（1 秒）；再应用一次就重新计时 | `state.regen_paused.stamina` | 由 `es:stamina_cost` 挂上 |
| `es:mana_regen` | 对 `es:mana` 也一样，按 `es:mana_regen`，回到 `es:max_mana` 为止 | 无限；每个身体一份 | | 带着 `state.regen_paused.mana` 时被抑制 |
| `es:mana_regen_pause` | 暂停法力回复 | 身体的 `es:mana_regen_delay`（1 秒）；再应用一次就重新计时 | `state.regen_paused.mana` | 由 `es:mana_cost` 挂上 |

回复和暂停效果不读参数：速率和延迟都是身体的属性，所以加快回复的增益改的是属性（`es:stamina_regen` **Multiply (Compound)**（乘（复合））1.5）。

| | |
| --- | --- |
| 需要 | 身体上有 `es:stamina` 或 `es:mana` 属性集。花身体没有的属性的消耗永远付不起，日志提示一次 |
| 没有 `data.cost` | 什么也不扣，日志提示一次 `[es] nothing set the magnitude 'data.cost' this effect asked for; using 0`。在技能的 **Cost** 那一行用 **Fill In** 把它填上 |
| 不会自动 | `es:stamina_regen` 或 `es:mana_regen` 不在身体上，就什么也不回复：ES 从不自动挂上它们。把它放进技能集的 **Effects**，它就跟着技能集一起加上 |
| 你自己的消耗 | 把 `es:stamina_regen_pause` 加到你的效果的 **Apply Additional Effects**（应用附加效果）→ **On Application Gameplay Effects**（应用时的效果）里，这样它会像 `es:stamina_cost` 一样暂停回复 |

| 效果 | 例子 |
| --- | --- |
| `es:stamina_cost` | 疾跑技能：**Cost** 选 `es:stamina_cost`，`data.cost` 5。在[例子 1：消耗体力的一刀](../abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)里，`my_attack` 每挥一刀扣 4 |
| `es:mana_cost` | 火球：**Cost** 选 `es:mana_cost`，`data.cost` 30 |
| `es:stamina_regen` | 玩家的技能集在 **Effects** 里列上它：体力就会自己回来。[例子 1：消耗体力的一刀](../abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)里的 `my_kit` 就是这样做的 |
| `es:stamina_regen_pause` | 你自己做的、消耗体力的冲刺效果，把它作为附加效果挂上 |
| `es:mana_regen` | 法师的技能集在 **Effects** 里列上它 |
| `es:mana_regen_pause` | 不用手动选：`es:mana_cost` 会挂上它 |

## 公式

四个内置公式在 **Gameplay Abilities**（技能系统）→ **Calculation** 的 **registered** 文件夹里。在效果的 **Executions**（执行计算）→ **Calculation** 里选一个（[执行计算](../effects/calculations.md)）。双击一个可以看它的说明。它们不能复制，也不能替换。

| 公式 | Id | 算出 | 读 |
| --- | --- | --- | --- |
| **Damage Formula**（伤害公式） | `es:damage_execution` | `max(0, raw × multiplier)`，写进 `es:damage`，不算护甲 | `data.damage` |
| **Vanilla Armour Formula**（原版护甲公式） | `es:vanilla_armor_execution` | 对 `raw × multiplier` 套用 Minecraft 的护甲曲线，写进 `es:damage` | `data.damage` |
| **Vanilla Damage Pass-Through**（原版受伤转入） | `es:incoming_damage_execution` | `data.damage × multiplier`，写进 `es:damage`，不算护甲 | `data.damage`（0） |
| **Vanilla Healing Pass-Through**（原版治疗转入） | `es:incoming_healing_execution` | `data.healing`，写进 `es:healing` | `data.healing`（0） |

| 项 | 是 |
| --- | --- |
| raw（原始伤害） | `data.damage`；没传时，是效果创建那一刻攻击者的 `es:attack_power` |
| multiplier（倍率） | 局部值 `multiplier`，由效果执行计算那一行上的 **Scoped Modifier**（作用域修饰器）设定（爆头、暴击）；没有东西设定时为 1 |
| armour（护甲） | 只有原版护甲公式读：目标此刻的 `es:armor` 和 `es:armor_toughness`，也就是它的全部护甲 |

| 公式 | 细节 |
| --- | --- |
| **Damage Formula** | 攻击决定的数，什么也不减。护甲在这一下落到身上时减一次，和任何伤害一样（[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)）：打在僵尸身上的 6，经过它自带的 2 点护甲是 5.904。结果为 0 算未命中：执行计算那一行的 **Conditional Effects**（条件效果）不会挂上。`es:damage` 运行的就是它 |
| **Vanilla Armour Formula** | Minecraft 1.21.1 的曲线，用目标的 `es:armor` 和 `es:armor_toughness`：`ratio = clamp(armour − damage ÷ (2 + toughness ÷ 4), armour × 0.2, 20) ÷ 25`，然后 `damage × (1 − ratio)`。只用于 `es:vanilla_armor` 为 0 的目标，这时 Minecraft 自己的护甲那一步关了，由这个公式代替；用在其他目标上，护甲会算两次（[护甲与 `es:armor`](../vanilla-health-and-damage.md#护甲与-es-armor)）。不计穿甲类附魔。结果为 0 时同样不挂上条件效果 |
| **Vanilla Damage Pass-Through** | 保持这一下伤害到达目标的 **Incoming Damage Effect**（受到伤害效果）时的数值。空的 **Incoming Damage Effect** 就是这样做的，见[原版生命值与伤害](../vanilla-health-and-damage.md#三行设置) |
| **Vanilla Healing Pass-Through** | 保持治疗量。空的 **Incoming Healing Effect**（受到治疗效果）就是这样做的 |
