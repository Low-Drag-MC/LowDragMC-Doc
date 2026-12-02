# 原版生命值与伤害

身体有了 **Ability System**（技能系统）之后有什么变化：每一下伤害，不管是谁造成的，都走同一条路；生命值、治疗和死亡怎么运作；以及 11 个 `es:vanilla_*` 调节项，决定 Minecraft 自己的规则在它身上还保留多少。这些东西的标准名字、各用来做什么，见[生命值与伤害的标准](#生命值与伤害的标准)。本页的例子去掉 `my_character` 的摔落伤害。

<figure><img src="/assets/entitystudio/gameplay/ability-system-rows.webp" alt="my_character 根对象的检视面板，展开的 Ability System 上九行标了编号：Attribute Sets 里有 Vitals、Combat 和 Vanilla Rules，Attribute Level 1，Abilities 里有 my_attack 绑在 input.attack 上的 Grant 行，Ability Sets，Incoming Damage Effect，Incoming Healing Effect，Poise Break Effect 为 Poise Broken，Clear On Death，Replication Mode 为 Full"><figcaption><code>my_character</code> 根对象上的 <b>Ability System</b>，是「第一个技能」做完时的样子，各行标了编号。</figcaption></figure>

| # | 行 | 详见 |
| --- | --- | --- |
| 1 | **Attribute Sets**（属性集） | [给身体属性集](./attributes.md#给身体属性集) |
| 2 | **Attribute Level**（属性等级） | [给身体属性集](./attributes.md#给身体属性集) |
| 3 | **Abilities**（技能） | [技能系统的各行](./abilities/granting-and-activation.md#ability-system-的行) |
| 4 | **Ability Sets**（技能集） | [技能集](./abilities/granting-and-activation.md#技能集) |
| 5、6 | **Incoming Damage Effect**（受到伤害效果）、**Incoming Healing Effect**（受到治疗效果） | 下文[三行设置](#三行设置) |
| 7 | **Poise Break Effect**（破韧效果），默认 `es:poise_broken`，显示为 **Poise Broken**（破韧） | [韧性](./built-ins/recommended-usage.md#韧性) |
| 8 | **Clear On Death**（死亡时清理技能和效果） | 下文[三行设置](#三行设置) |
| 9 | **Replication Mode**（复制模式） | [复制模式](./effects/applying.md#复制模式) |

## 哪些身体能受伤

生命值和死亡归 Minecraft 管：只有 Minecraft 允许，身体才会受伤。

| 身体 | 受伤吗 | 说明 |
| --- | --- | --- |
| 玩家，穿不穿预制体都一样 | 会 | |
| 穿着预制体的原版生物（`/es mount @e[type=zombie] body …`） | 会 | 用的是生物自己的生命值，现在由预制体的技能系统管 |
| `/es spawn alive <prefab>` | 会：一个活体，20 点生命值 | |
| 仿真里的 **Place (Living)**（放进去看·活体） | 会 | 预制体有技能系统或 AI 控制器时，它标着 **(Recommended)**（推荐），见[方式](../editor/simulation.md#方式) |
| 由 **Spawn Prefab**（生成预制体）节点或 **Spawn Actor**（生成 Actor）任务生成的预制体 | **Body**（身体）为 **Auto**（自动，默认）时：预制体里任何地方有技能系统就会 | **Living**（活体）和 **Non-living**（非活体）强制定为其中一种 |
| 不带 `alive` 的 `/es spawn <prefab>`；**Place (Prop)**（放进去看·道具）；**Body** 为 **Non-living** | 只受效果的伤害：Minecraft 的伤害和脚本的 **Apply Damage**（应用伤害）对它都没用 | 有技能系统时，效果的伤害按[同一条路](#每一下伤害，同一条路)扣它的 `es:health`；降到 0 也不会死 |

没有技能系统的活体（原版僵尸、没穿预制体的玩家）像任何 Minecraft 生物一样受伤，生命值到 0 就死。它没有调节项，也没有 **Incoming Damage Effect**，但你给它的持续效果照样算数：ES 替它保管这些效果，所以持续的护甲变化、`es:damage_taken`、`state.invulnerable` 和霸体在它身上都有用。

::: tip 僵尸不理 ES 生物
僵尸只追玩家、村民、铁傀儡和海龟。`/es spawn alive` 生成的身体不先打它，它就不会攻击。想看僵尸伤到东西，就穿着 `my_character` 让它打你。
:::

## 生命值与伤害的标准

ES 给生命值、伤害、治疗和死亡定的标准名字。照表里说的用：下面每个内置效果、公式、血条和规则都靠这些名字运作，别的模组照标准做的东西也一样。

| 名字 | 是什么 | 用来 |
| --- | --- | --- |
| `es:health` | 属性：生命值，0 就是死亡 | 读生命值。不要用来改它：写它的效果只是把数字改掉，不算一下伤害 |
| `es:max_health` | 属性：生命上限 | 用持续效果加减心数 |
| `es:damage`（效果） | 内置即时效果，运行 **Damage Formula**（伤害公式）：（`data.damage`，或攻击者的 `es:attack_power`）× 倍率，最低 0。之后目标的护甲像减任何伤害一样减它。资产标签 `effect.damage` | 造成伤害。传 `data.damage` |
| `es:damage`（属性） | 元属性：正在应用的这一下伤害值多少 | 用你自己的效果、不经过公式造成伤害：固定的一跳，像 `es:burning` 和 `es:poison` 那样 |
| `es:damage_taken` | `es:combat` 里的属性：护甲之后乘在每一下伤害上的倍率。默认 1，最低 0 | 对所有伤害的易伤（1.3：多 30%）或减伤（0.5） |
| `es:healing`（效果） | 内置即时效果，加 `data.healing` 的生命值（没传时为 0，日志提示一次）。资产标签 `effect.healing` | 治疗 |
| `es:healing`（属性） | 元属性：正在应用的这次治疗值多少 | 用你自己的效果治疗 |
| `data.damage`、`data.healing` | 参数标签 | 传给上面那些效果的数量。每一下伤害和 Minecraft 的治疗进入[三行设置](#三行设置)时，也以它们的形式传进去 |
| `effect.damage.fire`、`effect.damage.poison`…… | 效果标签，在 `effect.damage` 下面 | 说明效果造成的是哪种伤害，好让免疫或抗性按它判断。见[内置标签](./built-ins/tags.md) |
| `effect.damage.vanilla`、`effect.healing.vanilla` | 效果标签：不是效果或脚本造成的伤害或治疗，每次运行 **Incoming Damage Effect** 或 **Incoming Healing Effect** 时，ES 都给这次应用加上它，不管那一行填的是哪个效果 | 在筛选里区分 Minecraft 的伤害和 ES 的伤害；对 `effect.damage` 的免疫两种都挡 |
| `es:generic`、`es:poison`、`es:burning` | ES 加的 Minecraft 伤害类型。`es:generic`：没给伤害类型、又不是活体造成的伤害（身体伤到自己、道具、没有来源）；护甲会减它。`es:poison`、`es:burning`：内置的那两种持续伤害的每一跳；护甲不减，抗火挡下燃烧。三种都不推人 | 效果或 **Apply Damage** 的 **Damage Type**（伤害类型），见[伤害类型](./built-ins/recommended-usage.md#伤害类型) |
| `state.invulnerable` | 状态标签：任何伤害都打不进来。由内置的 `es:invulnerable` 给出 | 无敌时段，任何效果都能给 |
| `effect.remove_on_death`、`state.dead`、`state.dying`、`event.death`、`event.kill`、`ability.death`、`ability.behavior.survives_death` | 和死亡有关的标签 | 见下文[死亡](#死亡) |
| `es:vanilla_*` | 属性：11 个调节项 | Minecraft 自己的规则保留多少，见[`es:vanilla` 调节项](#es-vanilla-调节项) |

每个属性的详细说明：[标准属性](./attributes.md#标准属性)。每个内置效果：[内置效果与公式](./built-ins/effects.md)。推荐的伤害和治疗做法，完整走一遍：[伤害与治疗](./built-ins/recommended-usage.md#伤害与治疗)。

## 每一下伤害，同一条路

僵尸的一拳、一支箭、岩浆、摔落、效果的 `es:damage`、脚本的 **Apply Damage**：活体受到的每一下伤害，不管是谁造成的、身体有没有技能系统，都按同样的顺序走同样的步骤。护甲只算一次，在第 5 步，每种伤害都一样。

```mermaid
flowchart LR
    R["拒绝"] --> I["On Damage Incoming"]
    I --> V["x es:vanilla_damage_taken"]
    V --> S["盾牌"]
    S --> A["护甲和附魔"]
    A --> T["x es:damage_taken"]
    T --> E["Incoming Damage Effect"]
    E --> B["伤害吸收，然后生命值"]
```

| # | 步骤 | 由谁设定 | 不适用于 |
| --- | --- | --- | --- |
| 1 | **拒绝**：身体自己不受（创造模式的玩家、Minecraft 的 Invulnerable 标记、抗火对 `es:burning` 这类火焰伤害类型）；队伍关了友伤时队友的攻击；身上有 `state.invulnerable` 的身体。被拒绝的伤害完全不算数 | 标签：任何效果都能给（内置的 `es:invulnerable` 会给）；队伍：见[提示与队伍标签](./built-ins/tags.md#提示与阵营标签) | 虚空和 `/kill` 无视 `state.invulnerable`，就像它们无视创造模式一样 |
| 2 | **On Damage Incoming**（即将受到伤害时）：监听这个身体的图表可以改数值（**Set Damage**，设置伤害），或者 **Cancel**（取消）这一下。低于 0 的数按 0 算 | 脚本（战斗章） | |
| 3 | × `es:vanilla_damage_taken`，只对不是效果或脚本造成的伤害：Minecraft 自己的、别的模组的 | 这个调节项 | ES 的伤害；虚空、`/kill` |
| 4 | 举起的盾牌格挡 | `es:vanilla_shield` | |
| 5 | Minecraft 的护甲曲线，用身体唯一的护甲值 `es:armor` 和 `es:armor_toughness` 算；然后是抗性提升；然后是保护类附魔。每一项减免都按各自的调节项缩放 | `es:vanilla_armor`、`es:vanilla_resistance`、`es:vanilla_protection` | 跳过护甲的伤害类型（`es:poison`、`es:burning`、`minecraft:magic`……）跳过护甲这一项 |
| 6 | × `es:damage_taken` | 这个属性，身体本身的或持续效果给的 | 虚空、`/kill` |
| 7 | **Incoming Damage Effect**：数值以 `data.damage` 传进去，效果写进 `es:damage` 的数从此就是这一下伤害。留空则保持原样。低于 0 按 0 算 | 这一行，见[三行设置](#三行设置) | 没有技能系统的身体；虚空、`/kill` |
| 8 | 伤害吸收的心先吸收，然后扣生命值。`es:health` 跟着变，**On Any Damage**（受到任意伤害时）收到实际打进来的量，攻击者的 **On Instigated Any Damage**（造成任意伤害时）也一样 | `es:vanilla_absorption` | |

护甲曲线是 Minecraft 1.21.1 的：`damage × (1 − clamp(armour − damage ÷ (2 + toughness ÷ 4), armour ÷ 5, 20) ÷ 25)`。Minecraft 最多只算 30 点护甲和 20 点韧性。别的模组改伤害数值，在 ES 自己的第 3、6、7 步之前生效。对 Minecraft 的伤害和脚本的 **Apply Damage**，Minecraft 的受击保护时间排在盾牌之后：保护时间内再挨一下，只算比上一下多出来的部分（`es:vanilla_hurt_cooldown_ticks`）。效果的伤害无视受击保护，见[ES 的伤害](#es-的伤害)。

第 7 步让有技能系统的身体受到的每一下伤害，都成了应用在它身上的一个效果。所以效果的规则也适用：身体对 `effect.damage` 的免疫既挡 ES 的伤害，也挡 Minecraft 的伤害；不带筛选的 **Wait Gameplay Effect Applied**（等待 Gameplay 效果应用）在身体每挨一下时都会完成。不是效果或脚本造成的伤害，那一次应用带着 `effect.damage.vanilla`，不管那一行填的是哪个效果：按它筛选，就能区分 Minecraft 的伤害和 ES 的伤害。

### 各种身体

| | 有技能系统的身体 | 没有技能系统的活体（原版僵尸） | 道具：有技能系统的非活体 |
| --- | --- | --- | --- |
| 受谁伤害 | 所有伤害 | 所有伤害 | 只受效果伤害 |
| 步骤 | 全部八步 | 除了调节项和第 7 步都走：Minecraft 自己的规则完全生效 | 1（它自己的 Invulnerable 标记、免疫火焰的种类对火焰伤害、队友、`state.invulnerable`）、2、5（只有护甲曲线，按 `es:vanilla_armor` 缩放）、6、7，然后扣 `es:health`。没有盾牌、抗性提升、保护和伤害吸收 |
| `es:damage_taken`、护甲变化、`state.invulnerable` | 来自它的效果 | 来自 ES 替它保管的持续效果 | 来自它的效果 |
| 生命值到 0 | 死亡 | 死亡 | 什么也不发生 |

### 算一遍

同一击打在三个穿铁甲（15 点）的身体上。僵尸自己还有 2 点，一共 17。每个身体都带着一个把 `es:damage_taken` 提到 1.5 的持续效果。这一击是效果造成的 10 点，比如 `data.damage` 为 10 的 `es:damage`。

| 步骤 | 有技能系统的猪（`es:armor` 15） | 没有技能系统的僵尸（17） | 道具（`es:armor` 15） |
| --- | --- | --- | --- |
| 效果的数值 | 10 | 10 | 10 |
| 5：护甲曲线 | 15 点护甲对上 10 点伤害剩 10 点有效，减 40%：6 | 17 剩 12，减 48%：5.2 | 同猪：6 |
| 6：× `es:damage_taken` 1.5 | 9 | 7.8 | 9 |
| 7：**Incoming Damage Effect**，留空 | 9 | （没有） | 9 |
| 掉的生命值 | **9** | **7.8** | **9**（它的 `es:health`） |

同样的身体，换别的情况。「生物的 3」指僵尸值 3 点的一拳，不是效果或脚本造成的：

| 伤害，情况 | 猪 | 僵尸 | 道具 |
| --- | --- | --- | --- |
| 效果的 10，没有别的 | 6 | 5.2 | 6 |
| 生物的 3，没有别的 | 1.38 | 1.14 | （不受伤） |
| 脚本的 **Apply Damage** 10，没有别的 | 6 | 5.2 | （不受伤） |
| 效果的 10，有个持续效果减 8 点护甲 | 9.2 | 8.4 | 9.2 |
| 效果的 10，有个持续效果加 8 点护甲 | 2.8 | 2 | 2.8 |
| 生物的 3，`es:vanilla_damage_taken` 为 2（护甲前是 6） | 3.12 | （没有调节项） | （不受伤） |
| 效果的 10，`es:vanilla_damage_taken` 为 2 | 6：不是 Minecraft 的伤害 | （没有调节项） | 6 |
| 效果的 10，**Incoming Damage Effect** 把它减半 | 3 | （没有这一行） | 3 |
| 生物的 3，同一个减半效果（这次应用带 `effect.damage.vanilla`） | 0.69 | （没有这一行） | （不受伤） |
| 效果的 10，**On Damage Incoming** 把它翻倍（护甲前是 20） | 16 | 14.4 | 16 |
| 效果的 10，身体带着 `es:invulnerable`，或来自队友 | 0 | 0 | 0 |
| 生物的 3，和效果的 10 在同一个 tick | 1.38：效果没动受击保护时间 | 1.14 | （不受伤） |

## ES 的伤害

写 `es:damage` 的效果（比如 `my_damage`）也通过 Minecraft 造成伤害，伤害来源是攻击者：击杀归属、死亡消息、生物反过来打攻击者都正常。脚本的 **Apply Damage** 也一样。两者都走[上面那条路](#每一下伤害，同一条路)；它们特别的地方：

| | 效果的伤害 | 脚本的 **Apply Damage** |
| --- | --- | --- |
| 数值 | 效果写进 `es:damage` 的数：公式的结果，或修饰器的数值。进入这条路之前不减护甲 | **Base Damage**（基础伤害） |
| 伤害类型 | 效果的 **Damage Type** 组件。没有的话：按应用者自己的类型，玩家攻击或生物攻击；不是活体应用的（身体伤到自己、道具、没有来源）则是 `es:generic` | **Damage Type**。留空：同样的规则，按发起者算 |
| 受击保护时间 | 无视，也不改动：毒的每一跳不管多快都能打中，同一个 tick 里僵尸的一拳也照样整拳打中 | 和 Minecraft 的伤害一样受它限制。**Bypass Cooldown**（跳过冷却）可以无视它 |
| 击退 | 没有：效果的伤害从不推人。要推，就加 **Knock Back Target**（击退目标）组件或 `es:knockback` | 像近战攻击一样推人，除非它的伤害类型不推人（`es:generic`、`es:poison`、`es:burning`）；**Knockback**（击退）再额外加 |
| `es:vanilla_damage_taken` | 不乘 | 不乘 |
| 创造模式的玩家 | 不受伤 | 不受伤 |

持续效果和周期效果也能作用于没有技能系统的身体：ES 在服务端替它保管、替它 tick。它们对护甲、护甲韧性、攻击伤害、击退抗性、速度、跳跃、生命上限和攻击速度的改动，在结束前都会作用到 Minecraft 自己的属性上。见[在脚本里应用效果](./effects/applying.md#在没有技能系统的身体上)。

## 三行设置

**Ability System** 的其中三行和本页有关：

| 行 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- |
| **Incoming Damage Effect** | 空 | 身体受到的每一下伤害（效果的、脚本的、Minecraft 的）都要经过这个效果，在护甲和 `es:damage_taken` 之后、伤害吸收之前：伤害量以 `data.damage` 传进去，效果写进 `es:damage` 的数就是身体实际受到的。它的标签、条件效果和提示每一下都会触发。不是效果或脚本造成的伤害，那一次应用带 `effect.damage.vanilla`，不管填的是哪个效果。留空则伤害量不变。虚空和 `/kill` 跳过它 | 不写 `es:damage` 的效果让伤害量保持原样，日志提示一次。护甲已经减过了：在这里用减 `es:armor` 的公式，会把护甲算两次 |
| **Incoming Healing Effect** | 空 | 对 Minecraft 给的每次治疗也一样（效果的 `es:healing` 不经过它）：治疗量以 `data.healing` 传进去，效果写进 `es:healing` 的数就是身体实际恢复的。这次应用带 `effect.healing.vanilla`。留空则治疗量不变 | |
| **Clear On Death** | 关 | 开：死亡时取消所有正在运行的技能，移除所有效果。关：只移除标了 `effect.remove_on_death` 的效果 | 见[死亡](#死亡) |

## `es:vanilla` 调节项

属性集 `es:vanilla` 是标准的一部分，默认就给。ES 允许缩放的每条 Minecraft 规则，它里面各有一个属性。每个属性的意思都是「这条规则在这个身体上生效多少」：1 是和 Minecraft 一样，0 是完全不生效，其他值按比例缩放。都没有上限，也都不会低于 0。

| 属性 | 默认 | 缩放的是 | 为 0 时 | 例子 |
| --- | --- | --- | --- | --- |
| `es:vanilla_armor` | 1 | 护甲和护甲韧性合起来从伤害里减掉的部分：身体的全部护甲 `es:armor` | 护甲什么也不减 | 怪物自己的公式减 `es:armor` 时设为 0，护甲就只算一次：[护甲与 `es:armor`](#护甲与-es-armor) |
| `es:vanilla_protection` | 1 | 保护以及其他保护类附魔减掉的部分 | 附魔什么也不保护 | |
| `es:vanilla_resistance` | 1 | 抗性提升效果减掉的部分 | 抗性提升什么也不挡 | |
| `es:vanilla_absorption` | 1 | 伤害吸收的心吸收多少 | 伤害吸收的心什么也不吸收 | |
| `es:vanilla_hurt_cooldown_ticks` | 20 | 不是比例：挨打后的若干 tick，这段时间里下一下 Minecraft 伤害或 **Apply Damage** 只算多出来的部分，Minecraft 自己是 20。效果的伤害既不等它，也不触发它 | 每一下都打中，不管多快 | |
| `es:vanilla_damage_taken` | 1 | 不是效果或脚本造成的每一下伤害（Minecraft 的、别的模组的），在护甲之前。不包括 ES 自己的伤害，也不包括虚空和 `/kill` | 这些伤害没有效果 | 「对外界易伤」：一个持续效果，**Multiply (Compound)**（乘（复合））1.3，僵尸、箭和岩浆的伤害就多 30%。要对所有伤害易伤（包括 ES 的），用 `es:damage_taken` |
| `es:vanilla_shield` | 1 | 举起的盾牌挡多少 | 格挡被拒绝：盾牌不掉耐久，身体挨这一下 | |
| `es:vanilla_knockback` | 1 | 被推时身体移动多远，包括 ES 自己的 **Knock Back Target**。Minecraft 的击退抗性和它相乘 | 身体推不动 | 什么都推不动的 boss：一个 **Infinite**（无限）效果，**Override**（覆盖）0 |
| `es:vanilla_fall_damage` | 1 | 摔落伤害 | 没有摔落伤害 | 会飞的生物：一个 **Infinite** 效果，**Override** 0，见[例子](#例子：不受摔落伤害) |
| `es:vanilla_healing` | 1 | Minecraft 给的每次治疗：自然回复、药水、食物、`/effect` | 不再从 Minecraft 得到治疗 | 「无法自然回复」：一个持续效果，**Multiply (Compound)** 0。只有 Minecraft 的治疗停了：`es:healing` 照样能治疗 |
| `es:vanilla_hurt_sound` | 1 | 身体受伤音效的音量 | 挨打没声音 | |

| 规则 | |
| --- | --- |
| 改法 | 用效果改，和改任何属性一样：**Override** 0 关掉一条规则，**Multiply (Compound)** 0.5 让它减半。见[例子](#例子：不受摔落伤害) |
| 没有这个属性集的身体 | 完全和 Minecraft 一样 |
| 发给玩家 | 只发 `es:vanilla_hurt_sound`，因为受伤音效由玩家的客户端播放：不管 **Replication Mode** 是什么，每个玩家都收到它的值。另外十个只有服务端读 |
| 显示 | 在 **F3 + E** 和调试器里；只有服务端读的那十个标着 `[server only]` |
| 你自己的规则 | 模组可以用 Java 做自己的调节项，放在自己的属性集里，用自己的命名空间命名（`mymod:vanilla_drowning`）：[你自己的 Minecraft 行为](./java/effects.md#你自己的-minecraft-行为) |

## 护甲与 `es:armor`

一个身体只有一个护甲值。`es:armor` 就是全部护甲，也就是 Minecraft 在护甲栏上显示、实际使用的那个数：

| | `es:armor`（以及 `es:armor_toughness`） |
| --- | --- |
| 包含 | 身体穿的、它这个种类自带的（僵尸的 2 点）、别的模组给的，再加上属性集的 **Base**（基础值，`es:combat` 里是 0），以及它的效果加上或减去的 |
| 从伤害里减掉 | 按 Minecraft 的护甲曲线，在[第 5 步](#每一下伤害，同一条路)减一次，每种伤害都一样，再乘 `es:vanilla_armor`。**Damage Formula** 不减护甲 |
| 效果减护甲 | 穿着的护甲也会被减，最低到 0 |
| 超过 Minecraft 的上限 | Minecraft 最多只算 30 点护甲和 20 点韧性：`es:armor` 可以读到更高，但伤害只按 30 减 |
| 在没有技能系统的身体上 | 同一个数，从 Minecraft 读；ES 替身体保管的持续效果会加到上面，结束时再减回去 |

| 身体 | 推荐 |
| --- | --- |
| 任何身体，原样就好 | 什么都不用做。属性集、效果和穿着的护甲加起来是一个数，每一下伤害按它减一次 |
| 由你自己的公式减护甲的怪物（简单的「伤害 − 护甲」） | 把它的 `es:vanilla_armor` 设为 0（在它的技能集的 **Effects**（效果）里放一个 **Infinite** 效果，**Override** 0），公式读 `es:armor`，也就是全部护甲。不然护甲会算两次。**Vanilla Armour Formula**（原版护甲公式）就是把 Minecraft 自己的曲线做成了公式，用于同样的情况：[执行计算](./effects/calculations.md#内置公式) |
| 玩家 | `es:vanilla_armor` 保持 1。设为 0 的话，僵尸的拳和箭不跑公式，就没有东西减护甲了，除非 **Incoming Damage Effect** 减 `es:armor` |

`es:vanilla_armor` 为 0、公式算 `20 − es:armor` 时，[算一遍](#算一遍)里的猪和道具掉 7.5 点：公式的 5，乘上它们的 `es:damage_taken` 1.5。

## 生命值

| | |
| --- | --- |
| `es:health` | 就是 Minecraft 自己的生命值，每 tick 和每次受伤后读回来。药水、食物、`/effect`、别的模组：不管是什么改了 Minecraft 的生命值，`es:health` 都会显示 |
| `es:max_health` | Minecraft 的生命上限。效果加的部分会显示成更多的心，见[属性与属性集](./attributes.md#关联到-minecraft) |
| 改 `es:health` 的效果 | 直接设定生命值：不闪红、没有受伤音效。它跳过[整条路](#每一下伤害，同一条路)：护甲、`es:damage_taken`、**Incoming Damage Effect**、无敌、伤害吸收。降到 0 仍然是死亡，击杀算应用效果的那一方（不死图腾救不了：图腾只对伤害起作用，而这不算伤害，和 `/kill` 一样） |
| 改 `es:damage` 的效果 | 真正的一下伤害，如上。效果就是这样造成伤害的 |
| 创造模式的玩家 | 和任何伤害一样，`es:damage` 伤不了它；改 `es:health` 照样生效 |
| 第一次 | 身体第一次有技能系统时，生命值和生命上限设为属性集里的数（`es:vitals`：20/20）。之后由 Minecraft 保存它的生命值和生命上限，死后也一样 |
| 之后改了属性集的生命上限 | 已经开始的身体，要等技能系统下次加载（玩家重新进入、区块重新加载）才生效：生命上限按属性集的数变了多少就变多少，游戏过程中加上去的（升了级、永久改动）保留。生命值不变，但不超过新的上限 |

::: tip 暂时多几颗心，还是永久多几颗
作用于 `es:max_health` 的持续效果在持续期间加心，就像[例子：多十颗心](./attributes.md#例子：多十颗心)那样。在属性集里改 **Base**，会改变所有用这个属性集的身体，从它下次加载开始。
:::

## 治疗

| 步骤 | |
| --- | --- |
| 1 | Minecraft 的治疗（自然回复、药水、食物、`/effect`、别的模组）乘以 `es:vanilla_healing` |
| 2 | 结果以 `data.healing` 经过 **Incoming Healing Effect**，这次应用带 `effect.healing.vanilla`；效果写进 `es:healing` 的数就是治疗量。什么都没剩，就不治疗 |
| 写 `es:healing` 的效果 | 直接通过 Minecraft 治疗，不走这两步 |

标准里暂时还没有自己的生命回复：Minecraft 的自然回复照上面那样继续。见[标准里还没有的](./attributes.md#标准里还没有的)。

## 死亡

有技能系统的身体按 Minecraft 的规则死亡：生命值到 0。然后在服务端按这个顺序：

| # | 发生什么 | |
| --- | --- | --- |
| 1 | **Clear On Death** 开：取消所有正在运行的技能，移除所有效果。关（默认）：只移除标了 `effect.remove_on_death` 的效果 | 标了 `ability.behavior.survives_death` 的技能继续运行。内置的眩晕和其他控制效果都带 `effect.remove_on_death` |
| 2 | 身体得到 `state.dead` | 从此只有标了 `ability.death` 的技能能启动 |
| 3 | 给身体发出事件 `event.death`，击杀者是发起者，致命一击是数值 | 由它触发的死亡技能在这里启动，这时身体已经死了 |
| 4 | 击杀者有技能系统的话，给它发 `event.kill` | |

没有技能系统的身体（比如原版僵尸）没有第 1 到 3 步。第 4 步照样发生：它的击杀者的技能系统收到 `event.kill`，死去的身体是目标，致命一击是数值；效果扣掉它最后一点生命值时也一样。

死去的身体带着 `state.dying` 时，会留在世界里，而不是按 Minecraft 的规则一秒后消失：最多再留 30 秒。死亡技能用它留住身体播死亡动画。触发器和死亡技能见[授予与激活](./abilities/granting-and-activation.md#触发器)。

## 和 Minecraft 一样的部分

| | |
| --- | --- |
| 饥饿和自然回复 | 和 Minecraft 一样；回复按 `es:vanilla_healing` 缩放 |
| 药水和状态效果 | 抗性提升、生命恢复、伤害吸收、生命提升……都有效，前三个经过各自的调节项 |
| 穿着的护甲和附魔 | 算数，经过 `es:vanilla_armor` 和 `es:vanilla_protection` |
| 盾牌 | 能格挡，经过 `es:vanilla_shield` |
| 摔落伤害 | 会受，经过 `es:vanilla_fall_damage`；身体由 **Character Movement**（角色移动）移动的玩家（以 **Replace**（替换）方式穿着）也会受 |
| 创造模式 | 不受伤害 |
| 虚空、`/kill` | 照样杀死，即使有 `state.invulnerable`、`es:damage_taken` 为 0 或有 **Incoming Damage Effect** |
| 不死图腾 | 受到伤害时能救下身体；效果把 `es:health` 设为 0 时救不了 |
| 掉落物、经验、死亡消息 | 和任何死亡一样。被效果写到 0 生命值的身体算应用者的击杀：经验、只有玩家击杀才掉的掉落物、统计 |

## 不存档

身体的属性、效果和标签都不存档：离开世界或区块卸载后，身体回来时是属性集的初始值，没有效果，也没有标签。玩家的生命值能留下，是因为 Minecraft 保存了它。想一直有的效果要每次重新加上：放进技能集的 **Effects**，见[授予与激活](./abilities/granting-and-activation.md#技能集)。

## 血条

| 血条 | 显示 | 怎么做 |
| --- | --- | --- |
| 玩家自己的心 | 他们的生命值和生命上限，和平时一样 | 什么都不用做 |
| **Boss Bar**（Boss 栏）组件 | Minecraft 的 Boss 血条，显示在看得到这个身体的人的屏幕上，按它的生命值或任意属性填充 | 把组件加到预制体上 |
| `es:health_bar` | 头顶的血条，读 Minecraft 的生命值，任何身体都行 | `/es mount @e[type=zombie] hud es:health_bar additive`，见[血条](./built-ins/index.md#血条) |
| 你自己的 HUD | 任意属性：用 **Get Float Attribute**（获取浮点属性）和 **Wait For Attribute Changed**（等待属性已变化）读 | UI 章 |

## 例子：不受摔落伤害

`my_character` 从多高摔下来都不受伤。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/no-fall-damage.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/no-fall-damage.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/no-fall-damage.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/no-fall-damage.en.vtt" srclang="en" label="English">
</video>
<figcaption>以 <b>Skin</b>（皮肤）方式穿着 <code>my_character</code>，生存模式：从九格高的塔上掉下来掉三颗心；应用 <code>my_no_fall</code> 之后，卡片显示 <code>es:vanilla_fall_damage  0  (base 1)</code> 和 <code>override 0  ← my_no_fall</code>，同样摔下来一点血都不掉。</figcaption>
</figure>

1. **Resources**（资源面板）→ **Gameplay Abilities**（技能系统）→ **Gameplay Effect**（Gameplay 效果）：在你的文件夹里 **Add a New Resource**（添加新资源），重命名为 `my_no_fall`，双击它。
2. **Timing**（时间）→ **Duration**（持续时间）：**Infinite**。
3. **Modifiers**（修饰器）→ **+**：**Attribute**（属性）选 `es:vanilla_fall_damage`，**Operation**（运算）选 **Override**，**Magnitude**（数值）填 0。**Save**（保存）。
4. 在你的世界里，生存模式，穿着 `my_character`（以 **Replace** 方式，也就是[第一个角色](../movement/first-character.md)做完时的样子；或者以 **Skin** 方式：两种都会算摔落）：

```mcfunction
/es effect apply @s my_no_fall
```

聊天栏提示已经应用，用文件名称呼这个效果：`applied 'file(./ldlib2/assets/ldlib2/resources/global/my_no_fall.es_effect.nbt)' to …`。从高处走下去：落地一颗心都不掉，而之前同样九格要掉三颗心。**F3 + E** 显示 `es:vanilla_fall_damage  0  (base 1)  [server only]`，下面一行是 `override 0  ← my_no_fall`。

5. 要再去掉它：

```mcfunction
/es effect remove @s my_no_fall
```

| 为什么 | |
| --- | --- |
| `es:vanilla_fall_damage`，标准调节项 | 这个身体上 Minecraft 的摔落伤害只看它，不看别的数 |
| **Infinite** | 改动一直保持到被移除。**Instant**（即时）效果会把调节项的基础值永久设为 0，之后没有东西可以去掉 |
| **Override** 0 | 第一个覆盖决定数值，不管属性上还有什么。换成 **Multiply (Compound)** 0.5 就是摔落伤害减半 |
| `/es effect apply` | 在聊天栏里试一下：身体对自己应用这个效果，不传参数。实际游戏里用技能集的 **Effects**，身体每次加载时都会加上，见[例子：把 `my_attack` 移进技能集](./abilities/granting-and-activation.md#例子：把-my-attack-挪进技能集) |

离开世界再回来，这个效果就没了：[不存档](#不存档)。

## 坑

| 现象 | 原因 |
| --- | --- |
| 你的效果的 6 点伤害，打僵尸不到 6 | 护甲对每一下伤害都减一次，效果的也不例外：6 点对上僵尸自带的 2 点护甲是 5.904。不想让护甲减的伤害，给效果一个跳过护甲的 **Damage Type**：[ES 的伤害](#es-的伤害) |
| 怪物的护甲好像算了两次 | 你自己的公式减了 `es:armor`，Minecraft 的护甲那一步也还在跑。把它的 `es:vanilla_armor` 设为 0：[护甲与 `es:armor`](#护甲与-es-armor) |
| 玩家的钻石甲不再保护他 | 他的 `es:vanilla_armor` 为 0，也没有东西从 Minecraft 的伤害里减 `es:armor` |
| 作用于 `es:vanilla_damage_taken` 的「易伤」减益，对你的技能造成的伤害没用 | 这个调节项只缩放不是效果或脚本造成的伤害。用 `es:damage_taken`，它缩放每一下伤害 |
| 不带筛选的 **Wait Gameplay Effect Applied** 每挨一下都会完成 | 每一下伤害都会在身体上运行 **Incoming Damage Effect**。按 `effect.damage.vanilla` 筛出 Minecraft 的伤害，没有它的就是 ES 的 |
| 效果降低了 `es:health`，但没有闪红，不死图腾也救不了 | 它写的是 `es:health`。要造成伤害就写 `es:damage` |
| `es:max_health` 新改的 **Base** 还没在玩家身上生效 | 已经开始的身体要等技能系统再次加载才生效：[生命值](#生命值) |
| 创造模式的玩家对你的效果毫无反应 | `es:damage` 是伤害，创造模式的玩家不受伤害 |
| 快速连招的第二次 **Apply Damage** 丢了 | Minecraft 的受击保护时间：打开 **Bypass Cooldown**，或改用效果造成伤害，效果无视受击保护 |
| Knock Back Target 推不动某个身体 | 它的 `es:vanilla_knockback` 为 0、击退抗性为 1，或者它带着 `state.super_armor` |
| 给身体加的 `effect.damage` 免疫把摔落和箭也挡了 | Minecraft 的伤害运行的 **Incoming Damage Effect** 带 `effect.damage.vanilla`，而它在 `effect.damage` 下面：只写你真正想挡的那几种 |
| `/es spawn` 出来的身体永远不死 | 生成时没带 `alive`：Minecraft 伤不了它 |
| 身体重新加载后还有效果的加成，然后又没了 | 属性、效果和标签不存档：[不存档](#不存档) |
