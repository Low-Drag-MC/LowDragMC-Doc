# 属性与属性集

属性是身体的一个数值：它的生命值、护甲、体力。这一页讲属性是什么、它的两个值是怎样算出来的、元属性和属性集是什么，然后逐个列出 ES 的标准属性（只要意思对得上，就该用它们），以及怎样加你自己的属性。例子会给 `my_character` 多加十颗心，再给它一条自己的体力条。

## 属性是什么

有 **Ability System**（技能系统）的身体，把它的数值存成属性。每个属性有一个 ID（`es:health`）、一个值，以及这个值的规则：下限、上限、要不要告诉玩家的游戏。

为什么用有名字的属性，而不是脚本里的变量：

| 因为 | 所以 |
| --- | --- |
| 所有东西读的都是同一个数 | 每一下伤害都按目标的 `es:armor` 减免，消耗检查 `es:stamina`，Boss 栏显示 `es:health`，Minecraft 的护甲栏显示 `es:armor`。它们谁都不认识你的脚本 |
| 只有效果能改它 | 每一次改动都有一个能在调试器里看到的来源，结束时被准确地收回，按固定的规则和其他改动叠加，还能在玩家自己的游戏里预测 |
| ID 是共用的 | 一个针对 `es:move_speed` 写的效果，能让任何有这个属性的身体变慢，你的也好，其他模组的也好 |

```mermaid
flowchart LR
    E["效果"] --> A["属性"]
    A --> F["公式"]
    A --> C["消耗检查"]
    A --> H["血条和 HUD"]
    A --> M["Minecraft"]
    A --> S["脚本"]
```

属性是一起工作的三部分之一：**效果**改变属性，并给身体加上**标签**；技能、AI 和其他效果按标签做决定，从属性里取数值。眩晕是一个给出 `state.cc.stunned` 标签的效果；减速是一个降低 `es:move_speed` 的效果。标签：[Gameplay 标签](./tags.md)。效果：[效果](./effects/index.md)。

## 基础值与当前值

每个属性都有两个值：

| 值 | 是 | 由谁改变 |
| --- | --- | --- |
| **Base**（基础值） | 永久性的改动留下的值 | 即时效果（一击、一次治疗、一次消耗），以及持续效果的周期跳 |
| **Current**（当前值） | 基础值再经过身体上持续效果加在它上面的所有修饰器之后的值。玩法读的是它 | 持续效果的到来和离开：十秒的护甲增益在持续期间加上去，结束时准确地把那么多减回来 |

只有一个数的话，分不清身体是受了伤还是挨了减益；有两个就分得清，而且增益永远不用记住它之前的值是多少。一场战斗中的 `es:attack_power`：

| 时刻 | 基础值 | 当前值 | 为什么 |
| --- | --- | --- | --- |
| 身体加载 | 1 | 1 | 属性集的起始数值 |
| 一瓶力量药水：一个持续效果，**Add (Base)**（「加（基础）」）5，持续 10 秒 | 1 | 6 | 在持续期间保持在当前值上 |
| 升了一级：一个即时效果，**Add (Base)** 2 | 3 | 8 | 即时：基础值本身变了，永久地 |
| 药水结束 | 3 | 3 | 它的 5 被拿走；升级的 2 留下 |

会被消耗的池子（生命值、体力、法力、韧性）由即时效果改变，所以它的基础值和当前值通常相同。会被增益的数值（护甲、速度、攻击力）由持续效果改变，所以变的是它的当前值，基础值不动。

效果里改属性的每一行（一个**修饰器**）都有一个 **Operation**（运算）。一个属性上的所有修饰器合起来是：

```
current = ((base + Add (Base)) × Multiply (Additive) ÷ Divide (Additive) × Multiply (Compound)) + Add (Final)
```

| **Operation** | 算作 | 两个，1.5 和 1.5（或 +5 和 +5） |
| --- | --- | --- |
| **Add (Base)** | 加到基础值上，在任何乘法之前 | +5 和 +5 加起来是 +10 |
| **Multiply (Additive)**（「乘（叠加）」） | 小数部分相加的乘数：**Magnitude**（数值）就是乘数本身，+50% 填 1.5 | ×2.0，不是 ×2.25 |
| **Divide (Additive)**（「除（叠加）」） | 同上，做除法 | ÷2.0 |
| **Multiply (Compound)**（「乘（复合）」） | 和同类的其他乘数相乘的乘数 | ×2.25 |
| **Add (Final)**（「加（最终）」） | 在所有乘法之后再加：不受任何百分比缩放 | +10 |
| **Override**（覆盖） | 直接就是这个值：属性上的第一个覆盖胜出，其他的都不算 | |

基础值 10，加上 **Add (Base)** 5、**Multiply (Additive)** 1.5 和 **Add (Final)** 2：(10 + 5) × 1.5 + 2 = 24.5。

| 效果的种类 | 修饰器做什么 |
| --- | --- |
| **Instant**（即时） | 针对基础值算出来，结果成为新的基础值。`es:damage` 上的 **Add (Base)** 6 是一下 6 点的伤害；`es:stamina` 上的 **Add (Base)** −4 永久扣掉 4 |
| **Has Duration**（有持续时间）、**Infinite**（无限） | 在效果持续期间保持在当前值上。这里的 **Add (Base)** 不改基础值：它在公式里基础值那一步加进去 |
| 持续的、带 **Period**（周期）的 | 每一跳都像即时效果那样作用在基础值上 |

修饰器的每一行都在[修饰器与数值](./effects/modifiers.md)里。

## 元属性

元属性不是身体拥有的东西，而是在一次效果应用内部使用的工作数值。标准里有两个：`es:damage` 和 `es:healing`，都在 `es:combat` 里。

造成伤害的效果，把这一击值多少写进 `es:damage`。效果这次应用一结束，ES 就把里面的数变成对身体的一次真正的命中（通过 Minecraft：闪红、受击音效、击杀归属、到 0 时死亡），然后清空它。`es:healing` 也一样，只是往上加。所以每一下伤害在落下之前，都会经过同一个点：公式可以在这里把它算出来，修饰器还能在这里加上去或缩放它；而生命值只会通过真正的命中往下掉。

| | 元属性 |
| --- | --- |
| 存着一个数 | 只在一次应用期间；其余时间都是 0 |
| 由谁写入 | 即时效果、周期效果的每一跳、公式。内置效果 `es:damage`、`es:burning` 和 `es:poison` 写 `es:damage`；`es:healing` 写 `es:healing` |
| 一次应用里写好几次 | 先合起来算，再变成一次命中：+10 然后 ×0.5 是一下 5 点的命中，而不是先 10 再 5 |
| 没有周期的持续效果 | 对它不起作用：持有期间什么都不会变成命中 |
| 发给玩家、存档 | 从不 |
| 显示 | 只有不为 0 时，才在 **F3 + E** 和调试器里显示，红色，标着 `[meta]` |

| 例子 | 做法 |
| --- | --- |
| 一下 5 点的伤害 | 一个即时效果，修饰器 `es:damage` **Add (Base)** 5。身体的护甲照样会减掉它那份；给效果加一个 **Damage Type**（伤害类型）组件，指定一个护甲不减免的类型（`minecraft:magic`），护甲就不减 |
| 一次 6 点的治疗 | 内置效果 `es:healing`，参数 `data.healing` 6 |
| 由公式算出的伤害 | 一个写 `es:damage` 的公式，比如内置的 **Damage Formula**（伤害公式），它取攻击传进来的数值，或者攻击者的攻击力：[执行计算]() |

这一击之后怎样经过 Minecraft，见[原版生命值与伤害](./vanilla-health-and-damage.md#es-的伤害)。

## 属性集

属性按集分组。一个属性集是一张属性声明的列表：ID、起始值、下限、上限、要不要发给玩家。身体拥有的属性，正好就是它 **Ability System** 的 **Attribute Sets**（属性集）里列出的那些属性集里的属性，没有别的。

| 规则 | |
| --- | --- |
| 没有属性集，就没有属性 | 作用在身体没有的属性上的修饰器，会被悄悄跳过；读它得到 0 |
| ID 是全局的 | 两个属性集都声明 `es:health`，声明的就是同一个属性。同时拿到两者的身体只有一个 `es:health`，按列表里靠上的那个属性集的声明来 |
| 起点由属性集给 | 每个属性从它所在属性集的 **Base** 开始（再乘以它的等级曲线）。从那以后，由效果来改变它 |
| 声明的两种方式 | 一个 **Attribute Set**（属性集）资产（[属性集编辑器](#属性集编辑器)），或者 Java（[声明一个属性集](./java/effects.md#声明属性集)）。ES 自己的属性集是用 Java 写的 |

## 标准属性

ES 自带一套标准：六个属性集，里面的属性有固定的 ID 和固定的意思。**只要意思对得上，就用它们**。内置效果（伤害、治疗、消耗、回复、韧性）、内置公式、血条、Boss 栏，以及 Minecraft 自己的规则，读写的都是这些 ID，不会是别的。换个名字的你自己的体力（`my:stamina`）和它们一个都配合不了：内置的体力消耗花不了它，内置的回复补不了它，其他模组的「吸取体力」效果也永远碰不到它。

### 内置属性集

| 属性集 | 默认给 | 包含 | 给谁 |
| --- | --- | --- | --- |
| `es:vitals` | 是 | 生命值和最大生命值 | 每个身体 |
| `es:combat` | 是 | 攻击力、护甲、护甲韧性、击退抗性、攻击速度、移动速度、跳跃高度、受到伤害倍率；以及元属性 `es:damage` 和 `es:healing` | 每个要战斗或移动的身体。没有它，ES 的效果就伤害不了、也治疗不了这个身体 |
| `es:vanilla` | 是 | 11 个调节项，决定 Minecraft 自己的规则生效多少 | 每个身体。在有效果改动它们之前，全都是「和 Minecraft 一样」 |
| `es:stamina` | 否 | 体力、它的上限、回复速度和回复延迟 | 要消耗体力的身体：闪避、格挡、疾跑 |
| `es:mana` | 否 | 法力，同样四个 | 要施法的身体 |
| `es:poise` | 否 | 韧性，同样四个 | 会被削到破韧的身体 |

用 **Ability System** → **Attribute Sets** → **+** 加属性集。它们在 **Attribute Set** 页只读的 **registered** 文件夹里，见[内置资产](./built-ins/index.md#属性集)。

下面几张表里，**默认 / 最小 / 最大**是起始值、下限和上限；「无」表示没有限制，`≤ es:max_…` 表示上限是另一个属性。提到某个 Minecraft 属性的行会驱动那个属性，见[关联到 Minecraft](#关联到-minecraft)。

### 生命值：`es:vitals`

| 属性 | 默认 / 最小 / 最大 | 是什么，谁在用 | 例子 |
| --- | --- | --- | --- |
| `es:max_health` | 20 / 1 / 无 | 身体最多能有多少生命值。它就是 Minecraft 的最大生命值：两边的基础值双向保持一致，效果加上去的显示为更多的心。Boss 栏和血条读取它 | 「生命 +10」的装备：一个持续效果，在 `es:max_health` 上 **Add (Base)** 10 |
| `es:health` | 20 / 0 / ≤ `es:max_health` | 生命值；0 就是死亡。它就是 Minecraft 的生命值，每个 tick 读回来一次，所以药水、食物和其他模组也会改变它 | 不要直接改它：伤害走 `es:damage`，治疗走 `es:healing`，见[生命值](./vanilla-health-and-damage.md#生命值) |

### 战斗与移动：`es:combat`

| 属性 | 默认 / 最小 / 最大 | 是什么，谁在用 | 例子 |
| --- | --- | --- | --- |
| `es:attack_power` | 1 / 0 / 无 | 攻击力。没有传 `data.damage` 时，**Damage Formula** 用攻击者的攻击力（取效果生成那一刻的值）。效果加上去的部分也会加到 Minecraft 的攻击伤害上。手持武器的伤害不在里面 | 攻击增益：一个持续效果，**Add (Base)** 5；之后每一下不传 `data.damage` 的伤害都重 5 点 |
| `es:armor` | 0 / 0 / 无 | 身体的全部护甲，和 Minecraft 护甲栏显示的是同一个数：它穿的、它这个种类自带的（僵尸的 2 点）、其他模组的，再加上属性集的 **Base**，以及效果加上或拿走的。身体受到的每一下伤害，都会按 Minecraft 的护甲曲线被它减免一次；**Damage Formula** 不减它，**Vanilla Armour Formula**（原版护甲公式）会读它。拿走护甲的效果，也会从身体穿的护甲里拿，最低到 0 | 多 8 点护甲的怪物：一份 `es:combat` 的副本，**Base** 设 8，放在 `es:combat` 上面，或者替换它。一下伤害怎样穿过护甲：[算一遍](./vanilla-health-and-damage.md#算一遍)。你自己的公式再减它，就算了两次：读[护甲与 `es:armor`](./vanilla-health-and-damage.md#护甲与-es-armor) |
| `es:armor_toughness` | 0 / 0 / 无 | Minecraft 的第二个护甲数值，护甲扛大伤害的能力。和 `es:armor` 一样是全部：包括身体穿的，和 Minecraft 用的是同一个数。护甲曲线和 **Vanilla Armour Formula** 会读它 | |
| `es:knockback_resistance` | 0 / 0 / 1 | 0 是正常被推，1 是完全推不动。它只通过 Minecraft 的击退抗性作用到身体上，每一种推力都用它，内置的 `es:knockback` 也不例外：效果加上去的算数，属性集的 **Base** 不算。身体持有 `state.super_armor` 期间，ES 会自己把 Minecraft 的击退抗性保持在 1 | 什么都推不动的 boss：一个 **Infinite** 效果，**Override** 1。或者把 `es:vanilla_knockback` 调到 0 |
| `es:attack_speed` | 4 / 0 / 无 | 每秒攻击次数，Minecraft 的单位。效果加上去的部分会加到 Minecraft 的攻击速度上（玩家的攻击冷却）。ES 里没有东西读它 | |
| `es:move_speed` | 1 / 0 / 无 | 身体移动快慢的倍率：1 是它本来的速度，0.7 慢 30%，1.2 快 20%。由 **Character Movement**（角色移动）移动的身体：缩放行走、游泳、飞行和攀爬梯子的最高速度，以及达到这些速度的快慢，但不包括跳跃；寻路按缩放后的速度规划。由 Minecraft 移动的身体：乘到 Minecraft 的移动速度上。整个值都算，属性集的 **Base** 也算 | 「减速 30%」：一个持续效果，**Multiply (Compound)** 0.7 |
| `es:jump_height_scale` | 1 / 0 / 无 | 身体跳多高的倍率：2 跳两倍高，0 跳不起来。**Character Movement**：起跳速度，寻路也会去找现在够得着的台子。由 Minecraft 移动的身体：Minecraft 的跳跃力度（Minecraft 自己的寻路不理会它）。按跳到的高度换算，而不是直接乘速度 | 「轻身」：一个持续效果，**Multiply (Compound)** 1.5 |
| `es:damage_taken` | 1 / 0 / 无 | 身体受到的每一下伤害的倍率，效果的、脚本的或 Minecraft 的都算：1.5 多受 50%，0.5 受一半，0 不受。在护甲、抗性提升和附魔之后，伤害吸收（金心）和 **Incoming Damage Effect**（受到伤害效果）之前生效。不包括虚空和 `/kill`。见[每一下伤害，同一条路](./vanilla-health-and-damage.md#每一下伤害，同一条路) | 「易伤」：一个持续效果，**Multiply (Compound)** 1.3。减伤：**Multiply (Compound)** 0.7 |
| `es:damage` | 元属性 | 正在应用的这一击值多少，见[元属性](#元属性)。由内置效果 `es:damage`、`es:burning` 和 `es:poison` 写入 | 一下 5 点的伤害：一个即时效果，在 `es:damage` 上 **Add (Base)** 5 |
| `es:healing` | 元属性 | 正在应用的这次治疗值多少。由内置效果 `es:healing` 写入 | 吸血：一个作用在攻击者身上的即时效果，在 `es:healing` 上 **Add (Base)** |

### 体力：`es:stamina`

| 属性 | 默认 / 最小 / 最大 | 是什么，谁在用 | 例子 |
| --- | --- | --- | --- |
| `es:max_stamina` | 20 / 1 / 无 | 最多能有多少体力 | 「耐力」：一个 **Infinite** 效果，**Add (Base)** 10 |
| `es:stamina` | 20 / 0 / ≤ `es:max_stamina` | 体力。ES 自己一点都不花：它是给消耗用的。内置的 `es:stamina_cost` 从它上面扣掉 `data.cost`；**Cost**（消耗）花它的技能，启动之前会对照它检查 | 消耗 5 的闪避：技能的 **Cost** 是 `es:stamina_cost`，参数 `data.cost` 5 |
| `es:stamina_regen` | 4 / 0 / 无 | 每秒回复多少体力，只在效果 `es:stamina_regen` 在身体上时才回。ES 自己不会把这个效果放到任何身体上 | 「回气」：一个持续效果，**Multiply (Compound)** 1.5 |
| `es:stamina_regen_delay` | 1 / 0 / 无 | 体力被花掉之后，要等多少秒才开始回来：也就是 `es:stamina_regen_pause` 持有多久 | 让恢复变慢的重甲：一个持续效果，**Add (Base)** 1 |

### 法力：`es:mana`

| 属性 | 默认 / 最小 / 最大 | 是什么，谁在用 | 例子 |
| --- | --- | --- | --- |
| `es:max_mana` | 100 / 1 / 无 | 最多能有多少法力 | |
| `es:mana` | 100 / 0 / ≤ `es:max_mana` | 法力。ES 自己一点都不花：内置的 `es:mana_cost` 从它上面扣掉 `data.cost`，**Cost** 花它的技能会对照它检查 | 消耗 30 的火球：**Cost** `es:mana_cost`，`data.cost` 30 |
| `es:mana_regen` | 5 / 0 / 无 | 每秒回复多少法力，只在效果 `es:mana_regen` 在身体上时才回 | |
| `es:mana_regen_delay` | 1 / 0 / 无 | 法力被花掉之后要等多少秒：也就是 `es:mana_regen_pause` 持有多久 | |

### 韧性：`es:poise`

| 属性 | 默认 / 最小 / 最大 | 是什么，谁在用 | 例子 |
| --- | --- | --- | --- |
| `es:max_poise` | 100 / 0 / 无 | 最多能有多少韧性；破韧结束时，韧性回到这个值 | 要多挨几下才破韧的精英怪：一份 `es:poise` 的副本，两行的 **Base** 都设 200，替换 `es:poise` |
| `es:poise` | 100 / 0 / ≤ `es:max_poise` | 剩下的韧性。内置的 `es:poise_damage` 削它（`data.poise_damage`，没传时是 10）；一下伤害本身不削它。不管它是怎样从上面降到 0 的，身体都会破韧：ES 把 **Ability System** 的 **Poise Break Effect**（破韧效果）应用到它身上（没有另外指定时是 `es:poise_broken`：3 秒的 `state.poise_broken`），并给它发 `event.poise.broken`。破韧本身什么也不阻止；它结束时韧性回满。如果破韧效果没能生效（被某个免疫拒绝了），就不算破韧：韧性立刻回满 | 重击：在攻击窗口里，`es:damage` 效果旁边再放一个 `es:poise_damage`，`data.poise_damage` 30 |
| `es:poise_regen` | 20 / 0 / 无 | 每秒回复多少韧性，只在效果 `es:poise_regen` 在身体上时才回。破韧期间不回 | |
| `es:poise_regen_delay` | 3 / 0 / 无 | 最后一次被削之后，要等多少秒才开始回：也就是 `es:poise_regen_pause` 持有多久 | |

破韧之后该发生什么（一次硬直、一个让终结招出手的空档）由你决定：一个由 `event.poise.broken` 触发的技能。韧性效果的每一条规则：[内置效果与公式](./built-ins/effects.md#韧性)。

### Minecraft 的规则：`es:vanilla`

每一个都是「Minecraft 的这条规则在这具身体上生效多少」：1 和 Minecraft 一样，0 完全不生效。只有 `es:vanilla_hurt_sound` 会发给玩家的游戏。每一个设成 0 时会怎样，以及例子：[`es:vanilla` 调节项](./vanilla-health-and-damage.md#es-vanilla-调节项)。

| 属性 | 默认 / 最小 / 最大 | 缩放 |
| --- | --- | --- |
| `es:vanilla_armor` | 1 / 0 / 无 | 护甲和护甲韧性从一下伤害里减掉多少：身体的全部护甲，也就是 `es:armor` |
| `es:vanilla_protection` | 1 / 0 / 无 | 保护类附魔减掉多少 |
| `es:vanilla_resistance` | 1 / 0 / 无 | 抗性提升状态效果减掉多少 |
| `es:vanilla_absorption` | 1 / 0 / 无 | 伤害吸收（金心）挡下多少 |
| `es:vanilla_shield` | 1 / 0 / 无 | 举起的盾牌挡下多少 |
| `es:vanilla_knockback` | 1 / 0 / 无 | 推力让身体移动多远，Minecraft 的和效果的都算 |
| `es:vanilla_fall_damage` | 1 / 0 / 无 | 摔落伤害 |
| `es:vanilla_healing` | 1 / 0 / 无 | Minecraft 给的每一次治疗 |
| `es:vanilla_damage_taken` | 1 / 0 / 无 | 每一下不是效果或脚本造成的伤害（Minecraft 的、其他模组的），在护甲之前。不包括 ES 自己的伤害；也不包括虚空和 `/kill` |
| `es:vanilla_hurt_cooldown_ticks` | 20 / 0 / 无 | 一下伤害之后的这么多 tick 里，下一下 Minecraft 的伤害或 **Apply Damage**（应用伤害）只按它比上一下大出的部分算。效果的伤害既不等它，也不会开启它 |
| `es:vanilla_hurt_sound` | 1 / 0 / 无 | 受击音效有多响 |

### 用哪一个

| 你想要 | 用 | 而不是 |
| --- | --- | --- |
| 更多的心 | 想要一段时间：一个作用在 `es:max_health` 上的持续效果；想要永久：在你的 `es:vitals` 副本里把 **Base** 调高，已经开始的身体会在下次加载时拿到，见[生命值](./vanilla-health-and-damage.md#生命值) | |
| 造成伤害 | 内置效果 `es:damage`，或者 `es:damage` 上的修饰器 | `es:health` 上的修饰器：没有闪红，没有受击音效，还会跳过护甲和[这条路](./vanilla-health-and-damage.md#每一下伤害，同一条路)上的其余部分 |
| 治疗 | 内置效果 `es:healing`，带 `data.healing` | `es:health` 上的修饰器 |
| 减速或加速 | 一个持续效果，在 `es:move_speed` 上 **Multiply (Compound)** | 你自己的速度数值：**Character Movement**、寻路和 Minecraft 都不读它 |
| 跳得更高，或者跳不起来 | `es:jump_height_scale` | |
| 体力或法力 | `es:stamina` 或 `es:mana` 属性集，配合内置的消耗和回复 | `my:stamina`：内置的东西都不认识它 |
| 一条硬直槽 | `es:poise` 属性集、`es:poise_damage`、`event.poise.broken` | 脚本里的一个计数器 |
| 你做的怪物身上的护甲 | `es:armor`：属性集的 **Base** 或一个持续效果。每一下伤害都被它减免一次 | 在你自己的公式里再减一次，同时把 `es:vanilla_armor` 留在 1：会算两次 |
| 一个什么都推不动的身体 | 通过效果把 `es:vanilla_knockback` 设成 0，或者把 `es:knockback_resistance` 设成 1 | |
| 让每一下伤害都更痛或更轻 | `es:damage_taken` | `es:vanilla_damage_taken`，它不管 ES 自己的伤害 |
| 让 Minecraft 的伤害更痛或更轻 | `es:vanilla_damage_taken` | 它不缩放 ES 自己的伤害 |
| 怒气、弹药、专注，任何标准里没有的东西 | 你自己的属性，见[你自己的属性](#你自己的属性) | |

### 做法

标准为放在属性上的那几部分推荐的做法，简要版。每一个都在[使用标准](./built-ins/recommended-usage.md)里用 `my_character` 完整做了一遍（[消耗](./built-ins/recommended-usage.md#消耗)、[韧性](./built-ins/recommended-usage.md#韧性)、[回复](./built-ins/recommended-usage.md#回复)）；这里提到的每个内置效果都在[内置效果与公式](./built-ins/effects.md)里。

| 做法 | 怎么做 |
| --- | --- |
| 打开体力、法力或韧性 | 把 `es:stamina`、`es:mana` 或 `es:poise` 加到身体的 **Attribute Sets** 里。没有这个属性集的身体，没有东西可花、可削：它身上的消耗永远付不起，`es:poise_damage` 对它也不起作用 |
| 花体力或法力 | 技能的 **Cost** 是 `es:stamina_cost` 或 `es:mana_cost`，在它的 **Parameters**（参数）里填 `data.cost`。技能启动前，ES 检查身体至少有这么多；到 **Commit Ability**（提交技能）时扣掉，回复则等 `es:stamina_regen_delay` / `es:mana_regen_delay` 秒。见[消耗与冷却](./abilities/costs-and-cooldowns.md#消耗) |
| 回复 | 把 `es:stamina_regen`、`es:mana_regen` 或 `es:poise_regen` 放进某个技能集的 **Effects**（效果）里：身体只要还有这个技能集，就一直带着它。它是一个 **Infinite** 效果，每四分之一秒加上回复速度属性的四分之一，直到上限为止；身体持有 `state.regen_paused.stamina` / `.mana` / `.poise` 时它就暂停（韧性还有 `state.poise_broken`）。见[授予与激活](./abilities/granting-and-activation.md#技能集) |
| 用你自己的效果暂停回复 | 把 `es:stamina_regen_pause`（或者法力、韧性的那个）加到它的 **Apply Additional Effects**（应用附加效果）里。内置的消耗和 `es:poise_damage` 已经这样做了 |
| 回复更快或更慢 | 一个作用在回复速度属性上的持续效果：「回复快 50%」就是在 `es:stamina_regen` 上 **Multiply (Compound)** 1.5 |
| 削韧 | 在伤害效果旁边放 `es:poise_damage`，`data.poise_damage` 是削多少。处于 `state.invulnerable` 的身体不会被削；处于 `state.super_armor` 的会：霸体挡的是反应，不是削韧 |
| 回应破韧 | 一个由 `event.poise.broken` 触发的技能，播放硬直，或者打开终结招的窗口 |

### 标准里还没有的

| 缺的 | 在那之前 |
| --- | --- |
| 生命回复速度和回复效果 | Minecraft 自己的回血照样会治疗，按 `es:vanilla_healing` 缩放。或者用你自己的一个带 **Period** 的 **Infinite** 效果，每一跳写 `es:healing` |
| 内置的减速效果 | 你自己的一个持续效果，在 `es:move_speed` 上 **Multiply (Compound)** 一个小于 1 的数 |

## 你自己的属性

用于标准里没有的数值。ID 是全局的，而且没有东西检查它是怎么写的，所以请遵守这些规矩：

| 规矩 | 例子 |
| --- | --- |
| `namespace:name`，小写，单词之间用 `_` 连接 | `my:focus` |
| 命名空间是你的：你的模组 ID，或者你的项目的。新 ID 永远不要用 `es:`：ES 以后可能会加同一个名字 | `mymod:rage`，而不是 `es:rage` |
| 池子和它的上限，按标准的方式配对：在名字前加 `max_`，并把这个值的 **Max Attribute**（上限属性）设成它 | `my:max_focus`、`my:focus` |
| 回复照标准的做法：每秒的速度，和以秒计的延迟 | `my:focus_regen`、`my:focus_regen_delay` |
| 倍率要在名字里说明，1 表示不变 | `my:cast_speed_scale` |
| 意思相同时，用标准的 ID | 体力是 `es:stamina`，不是 `my:stamina` |
| 只有在想给某个 `es:` ID 换一套起始数值时，才在你自己的属性集里声明它，并且要把你的属性集放在 ES 的上面，或者把 ES 的拿掉 | 一份 **Base** 为 200 的 `es:poise` 副本 |

做法：一个写着你自己那些行的 **Attribute Set** 资产（[属性集编辑器](#属性集编辑器)），加到身体的 **Attribute Sets** 里。从此每个属性字段都会提供它。

你自己的池子，只要有了同样的三个效果，就能像标准的那样工作。复制体力的那几个，把它们指向你的属性：

| 复制自 | 改什么 |
| --- | --- |
| `es:stamina_cost` | 它的修饰器的 **Attribute**（属性）：`my:focus`。它的附加效果：你复制的那个暂停效果 |
| `es:stamina_regen_pause` | 它的 **Duration Magnitude**（持续时间数值）读 `my:focus_regen_delay`；它授予的标签换成你自己的一个，按[Gameplay 标签](./tags.md)说的方式起名 |
| `es:stamina_regen` | 它的修饰器的 **Attribute**：`my:focus`，它的数值读 `my:focus_regen`；身体持有你的暂停标签时它暂停 |

<!-- check: verify in the editor that copies of es:stamina_cost, es:stamina_regen_pause and es:stamina_regen show these rows (modifier Attribute, Attribute Based magnitude on the target's rate, Duration Magnitude reading the delay, Grant Tags to Target Actor, Require Tags to Apply/Continue This Effect, Apply Additional Effects) and that the copies regenerate my:focus -->

你自己的消耗也可以从头做：一个 **Instant** 效果，一个作用在 `my:focus` 上的修饰器，**Operation** 设 **Add (Base)**，**Magnitude From**（数值来源）设 **Parameter**（来自参数）`data.cost`，**Coefficient**（系数）−1（[参数](./effects/modifiers.md#来自参数)）；其余部分见[别的资源](./built-ins/recommended-usage.md#别的资源)。

## 属性集编辑器

<figure><img src="/assets/entitystudio/gameplay/attribute-set-editor.webp" alt="my_stamina 在它的标签页里打开，已保存：Attributes 列表有四行，es:max_stamina 的 Base 30、Min 1，es:stamina 的 Base 30、Min 0、Max Attribute 为 es:max_stamina，es:stamina_regen 的 Base 6、Min 0，es:stamina_regen_delay 的 Base 1、Min 0，每行的 Level Curve 都折叠在 Base 下面"><figcaption>本页最后那个例子里的 <code>my_stamina</code>：四行，每行都展开了，<b>Level Curve</b> 折叠在 <b>Base</b> 下面。<b>Max Attribute</b> 字段里的提示 <code>starts at 20.0</code>，是内置 <code>es:stamina</code> 属性集给 <code>es:max_stamina</code> 的值，不是这个属性集的 30。</figcaption></figure>

**Resources**（资源面板）→ **Gameplay Abilities**（技能系统）→ **Attribute Set**。像其他资产一样做一个（在你的文件夹里 **Add a New Resource**（添加新资源），**Rename**（重命名），双击），或者从内置的开始：ES 的属性集在只读的 **registered** 文件夹里；打开一个再点 **Create Editable Copy**（创建可编辑副本），或者右键它 → **Copy**（复制）（见[从内置的开始](./built-ins/index.md#以内置资产为起点)）。资产的 ID 就是它的文件名。标签页上有 **Save**（保存）和一个状态，和输入动作的一样，见[做一个](../movement/input/input-actions.md#做一个)。

属性集就是一张列表 **Attributes**（属性），每个属性一行：

| 行 | 默认 | 做什么 | 坑 |
| --- | --- | --- | --- |
| **Id**（ID） | 空 | 各处用来称呼这个属性的名字，形如 `es:health`：命名空间、冒号、名字。保存为小写 | ID 是全局的：见[你自己的属性](#你自己的属性) |
| **Base**（基础值） | 0 | 新身体的起始值。展开它的 **Level Curve**（等级曲线），可以按身体的等级缩放它：基础值乘以曲线在 **Attribute Level**（属性等级）处的值 | 没有关键帧的曲线不缩放 |
| **Min**（最小值） | 空白：没有下限 | 基础值和当前值能降到的最低值 | 自由文本：打错了就当作空白，也就是没有下限 |
| **Max**（最大值） | 空白：没有上限 | 它们能升到的最高值 | 不要上限就留空，不要填一个很大的数。和 **Min** 一样是自由文本 |
| **Max Attribute** | 无 | 以另一个属性作为上限：`es:stamina` 永远不超过 `es:max_stamina`。那个属性降下来时，这个也跟着降，连基础值一起；那个升上去时，这个不动 | |
| **Initial Only**（仅初始设置） | 关 | 开：等级曲线只在身体开始时设置它，之后身体升级时不再设置（升级时不回满的生命值） | 只有带等级曲线时才有意义 |
| **Meta**（元属性） | 关 | 只存在于一次效果应用内部的工作值，就像 `es:damage` 和 `es:healing`（[元属性](#元属性)）。从不发送，从不保存；每次用完都会清空 | 勾上它会关掉 **Replicate**。在元属性上持有修饰器的持续效果（没有周期时）什么也不做 |
| **Replicate**（复制） | 开 | 发给玩家的游戏，包括拥有者的。关：只有服务端有真实值，每个游戏按起始值和它知道的效果自己算 | 生命值需要它；只有服务端读的数值不需要 |
| **Owner Only**（只发给拥有者） | 关 | 开着 **Replicate** 时：只发给拥有这个身体的玩家的游戏，其他游戏自己算。用于只有那个玩家的屏幕上显示的数值：法力、弹药 | **Replicate** 关掉时它也会关掉 |

复选框 **Meta**、**Replicate** 和 **Owner Only** 在保存时会像上表说的那样互相关掉，但在资产重新打开之前，界面上仍显示你勾的样子。

| 选属性 | |
| --- | --- |
| 任意属性字段 | 一个搜索框：输入名字的一部分，项目里的每个属性都会列出来，带着声明它的属性集和它的起始值。还没有东西声明的 ID 会按输入的样子保留，所以可以先写效果，再做属性集 |
| 拖属性集 | 从资源面板把属性集拖到任意属性字段上，就会填进去。有好几个属性的属性集会弹出一个菜单，问你选哪个 |

## 给身体属性集

**Ability System** 的两行：

| 行 | 默认 | 做什么 |
| --- | --- | --- |
| **Attribute Sets** | `es:vitals`、`es:combat`、`es:vanilla` | 身体加载时得到的属性集，按这个顺序。**+** 加一个；拖动一行来调整顺序 |
| **Attribute Level** | 1（1 到 10000） | 属性起始的等级：每条 **Level Curve** 都在这里取值。节点 **Init Attribute Set Defaults**（初始化属性集默认值）会按另一个等级重新设置它们，比如升了一级 |

身体找不到的属性集会被跳过，日志提示一次。

::: warning 列表里靠上的属性集胜出
两个属性集声明同一个 ID：身体采用列表里靠上的那个，用它的基础值和上下限；两者声明得不一样时，日志会说是哪个属性集决定的。把 `es:vitals` 复制成 `my_vitals`，改掉数值，加在 `es:vitals` 下面，什么都不会变：要把它拖到 `es:vitals` 上面，或者移除 `es:vitals`。如果一个属性集的 ID 没有别的属性集声明，比如 `es:stamina` 的副本，放在哪里都行。
:::

## 关联到 Minecraft

在活体身上，有些属性会驱动 Minecraft 自己的属性：

| ES 属性 | Minecraft 的 | 什么会作用到 Minecraft |
| --- | --- | --- |
| `es:max_health` | 最大生命值 | 它的基础值就是 Minecraft 的基础值，双向保持一致；效果加在它上面。见[生命值](./vanilla-health-and-damage.md#生命值) |
| `es:health` | 生命值 | 同一个数，每个 tick 读回来一次 |
| `es:move_speed` | 移动速度 | 当前值，作为 Minecraft 移动速度的倍率。它也缩放 **Character Movement** 的速度 |
| `es:jump_height_scale` | 跳跃力度 | 跳到这么多倍的高度。它也缩放 **Character Movement** 的跳跃 |
| `es:armor` | 护甲 | 整个数，双向：身体穿的和它种类自带的会进到 `es:armor`，属性集的 **Base** 和效果加上或拿走的会传到 Minecraft |
| `es:armor_toughness` | 护甲韧性 | 同上 |
| `es:attack_power` | 攻击伤害 | 效果加上去的部分：当前值减去基础值 |
| `es:knockback_resistance` | 击退抗性 | 同上 |
| `es:attack_speed` | 攻击速度 | 同上 |

护甲和护甲韧性在两边都是同一个数：护甲栏显示的是 `es:armor`，包括属性集里 10 点的 `es:armor` 基础值；一个拿走 4 点护甲的效果作用在穿铁甲的玩家身上，就从他穿的护甲里拿走。最后三个只推送效果加上去的部分，作为 Minecraft 属性上一个单独的修饰器：剑、药水和其他模组照样在上面叠加，属性集自己的 **Base** 只留在 ES 这边。属性集里为 1 的 `es:knockback_resistance` 基础值挡不住推力。Minecraft 照常给自己这边设上限：护甲 30，护甲韧性 20，击退抗性 1，最大生命值 1024。

反过来，在有技能系统的身体上，Minecraft 的数值不会回到这三个属性里：剑的伤害不在 `es:attack_power` 里。在没有技能系统的身体上（被你的效果打中的僵尸），ES 从 Minecraft 读取它的护甲、护甲韧性、攻击伤害、击退抗性和生命值；你应用到它身上的持续效果，会在持续期间改变 Minecraft 自己的属性（护甲、护甲韧性、攻击伤害、击退抗性、速度、跳跃、最大生命值、攻击速度），见[哪些身体能受伤](./vanilla-health-and-damage.md#哪些身体能受伤)。

## 两端

| | |
| --- | --- |
| 服务端 | 保存真实值 |
| 复制的属性 | 每个看得到这个身体的游戏都会收到它的基础值和当前值。同时也收到效果列表的游戏（**Replication Mode**（复制模式）为 **Full**（完整）时是所有游戏，为 **Mixed**（混合）时是拥有者的游戏）会根据效果自己算出当前值；其他游戏显示收到的值 |
| 不复制的（**Replicate** 关着的，以及除 `es:vanilla_hurt_sound` 以外的 `es:vanilla_*` 调节项） | 每个游戏按起始值和它知道的效果自己算 |
| 元属性 | 从不发送 |
| 在预测的技能里 | 玩家的游戏可以提前把效果应用到自己的身体上；它改动的属性马上变，如果服务端拒绝，再变回去 |
| 存档 | 从不：重新加载后，身体从它的属性集的数值重新开始。见[不存档](./vanilla-health-and-damage.md#不存档) |

## 在脚本里

| 节点 | 文件夹 | 引脚 | 做什么 |
| --- | --- | --- | --- |
| **Get Float Attribute**（获取浮点属性） | **Attributes**（属性） | **Attribute** | 当前值。身体没有的属性得 0。玩家的游戏读的是发给它的值 |
| **Get Float Attribute Base**（获取浮点属性基础值） | **Attributes** | **Attribute** | 基础值 |
| **Init Attribute Set Defaults** | **Attributes** | **Level**（等级）、**Initial Init**（初次初始化） | 把每个带等级曲线的基础值设成它在 **Level** 处的值：比如升了一级。**Initial Init** 连 **Initial Only** 的那些也设，就像身体重新开始。只在服务端 |
| **Wait For Attribute Changed**（等待属性已变化） | **Ability Async**（技能异步），任何脚本 | **Target Actor**（目标 Actor，默认自身）、**Attribute**、**Only Trigger Once**（仅触发一次） | 当前值每变一次就触发一次，带着 **Attribute**、**New Value**（新数值）和 **Old Value**（旧数值）。HUD 上的条就是用它来听的 |

没有设置属性的节点：属性由效果改变，这样改动才能预测、堆叠、移除和显示。要直接设定一个值，就应用一个带 **Override** 修饰器的效果。在技能里，任务 **Wait For Attribute Change**（等待属性变化）和它的几个变体可以等一个值，见[技能任务](./abilities/tasks.md#属性)。在 HUD 上显示属性，在 UI 一章里讲。在聊天栏里，`/es attr @s` 会列出身体的每个属性，基础值不同时也一并列出。

## 例子：多十颗心

效果在身上期间，`my_character` 多出第二排心。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/more-hearts.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/more-hearts.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.en.vtt" srclang="en" label="English">
</video>
<figcaption>生存模式，开着 <b>F3 + E</b>：应用 <code>my_more_hearts</code>，多出一排空心，<code>es:max_health  40  (base 20)</code> 下面是 <code>add_base 20  ← my_more_hearts</code>；瞬间治疗填满其中四颗（28 点生命值）；移除后又只剩一排，生命值被削到 20。</figcaption>
</figure>

1. 一个新的 Gameplay 效果 `my_more_hearts`：**Duration**（持续时间）设 **Infinite**；**Modifiers**（修饰器）→ **+**：**Attribute** `es:max_health`，**Operation** **Add (Base)**，**Magnitude** 20。**Save**。
2. 在你的世界里：

```mcfunction
/es effect apply @s my_more_hearts
```

3. 多出一排心，是空的：效果提高的是你最多能有多少，而不是你现在有多少，回血时它们会填满。**F3 + E**：`es:max_health  40  (base 20)`，下面是 `add_base 20  ← my_more_hearts`。
4. 把它拿掉：

```mcfunction
/es effect remove @s my_more_hearts
```

回到一排；超过 20 的生命值被削到 20。

| 为什么 | |
| --- | --- |
| 用效果，而不是给属性集更高的 `es:max_health` | 心跟着效果来、跟着效果走。属性集里新的 **Base** 是永久的，而且已经开始的身体，要等它的技能系统再次加载时才会拿到，见[生命值](./vanilla-health-and-damage.md#生命值) |
| **Infinite** | 持有到被移除，然后准确地收回。**Instant** 的会永久提高基础值 |
| **Add (Base)** 20 | 持续期间在当前值上加 20；基础值仍然是 20 |
| `es:max_health`，标准 ID | Minecraft 的心、Boss 栏和血条都跟着它 |

## 例子：你自己的体力

`my_character` 得到标准的体力，池子更大，回复更快。

1. **Resources** → **Gameplay Abilities** → **Attribute Set** → **registered**：双击 `es:stamina`。它以只读方式打开。
2. **Create Editable Copy**：在对话框里把 **Copy to**（复制到）设成你的文件夹，**Name**（名称）设成 `my_stamina`，确认。关掉只读的标签页，在你的文件夹里双击 `my_stamina`。
3. 改三行 **Base**，然后 **Save**：

| **Id** | **Base** |
| --- | --- |
| `es:max_stamina` | 30 |
| `es:stamina` | 30 |
| `es:stamina_regen` | 6 |
| `es:stamina_regen_delay` | 1（保持原样） |

4. 在 `my_character` 的根对象上：**Ability System** → **Attribute Sets** → **+** → `my_stamina`。**File → Save**，然后在你的世界里 `/es reload`。

**F3 + E** 多列出四个属性：`es:max_stamina  30`、`es:stamina  30`、`es:stamina_regen  6`、`es:stamina_regen_delay  1`。

<!-- check: verify in the editor that Create Editable Copy on the registered es:stamina set shows the Copy Resource To dialog (Copy to, Name) and puts the copy in the folder picked -->

| 为什么 | |
| --- | --- |
| `es:stamina` 的副本 | ID 还是标准的，所以内置的体力消耗和回复效果都能配合它 |
| **Attribute Sets** 里什么都不用删 | `es:stamina` 默认不给：身体上没有别的属性集声明这些 ID |
| 它还不会回满 | 只有回复效果在身体上时，体力才会回来。[消耗与冷却](./abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)会把它加上，并让挥砍花 4 点 |

## 坑

| 症状 | 原因 |
| --- | --- |
| 内置属性集的副本改了新数值，什么都没变 | 内置的在 **Attribute Sets** 里排在它上面：把副本拖到它上面，或者移除内置的。日志会说是哪个属性集决定的 |
| 作用在 `es:stamina` 上的效果什么也不做 | 身体没有声明 `es:stamina` 的属性集：加上 `es:stamina` 或你的副本。作用在身体没有的属性上的修饰器，会被悄悄跳过 |
| **Cost** 是 `es:stamina_cost` 的技能从不启动 | 身体没有 `es:stamina` 属性集，所以永远付不起：日志提示一次，失败原因是 `ability.activate_fail.cost` |
| 体力从不回来 | 没有东西把 `es:stamina_regen` 放到身体上：把它加到某个技能集的 **Effects** 里 |
| 内置的消耗或回复不理你的体力 | 你的属性是 `my:stamina`，不是 `es:stamina`：用标准 ID，或者照[你自己的属性](#你自己的属性)说的那样复制那三个效果 |
| **Min** 或 **Max** 好像没起作用 | 字段里打错了字，被当作没有限制 |
| 值超过了上限 | **Max Attribute** 设在了上限那个属性上，而不是设在被它限制的值上 |
| 护甲算了两次 | 你自己的公式减了 `es:armor`，而身体的 `es:vanilla_armor` 还是 1：[护甲与 `es:armor`](./vanilla-health-and-damage.md#护甲与-es-armor) |
| 属性集里 `es:knockback_resistance` 是 1，身体还是被推 | 只有效果加上去的部分会推送给 Minecraft（[关联到 Minecraft](#关联到-minecraft)）：通过效果给它，或者把 `es:vanilla_knockback` 调到 0 |
| 新的 `es:max_health` **Base** 还没在玩家身上显示 | 已经开始的身体，要等它的技能系统再次加载时才会拿到 |
| 一个带持续时间的 `es:damage` 增益什么也不做 | `es:damage` 是元属性：要从即时效果或周期的一跳里改它 |
| 另一个玩家的游戏显示的数不一样 | 这个属性的 **Replicate** 关着，或者 **Owner Only** 开着 |
| 重新加载后，属性回到起始数值 | 它们不存档 |

Java 中见：[Java 中的标签、属性与效果](./java/effects.md)。
