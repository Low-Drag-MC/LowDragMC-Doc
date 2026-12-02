# 修饰器与数值

修饰器是效果里的一行：改哪个属性、怎么合并、改多少。「改多少」就是**数值**，它可以是一个普通的数、随效果等级增长的数、从两个身体之一读出来的数，或者应用方传进来的数。这一页讲修饰器的每一行、六种运算、数值的四种形式，以及技能或脚本怎么把数交给效果。

## 一行修饰器

**Modifiers**（修饰器）→ **+** 添加一行。

| 行 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- |
| **Attribute**（属性） | 空 | 这一行改哪个属性。一个搜索框，搜的是内置属性集和你自己的 **Attribute Set**（属性集）资产声明的所有属性。每个结果显示成 `es:health — starts at 20.0`（起始值 20.0）；一次打击用的临时数则显示 `es:damage — meta`（元属性）。也可以把属性集资产拖到这个字段上；集里有好几个属性时会问你要哪个 | 为空：这一行什么也不做，保存时被丢掉。身体从没被给过的属性会被悄悄跳过（没有 `es:stamina` 属性集的身体上的一行 `es:stamina`） |
| **Operation**（运算） | **Add (Base)**（加·基础） | 这一行怎么和同一属性上的其他所有修饰器合并。见[运算](#运算) | 乘法和除法填的是倍数：+50% 是 1.5，不是 0.5 |
| **Magnitude From**（数值来源） | **Scalable Float**（可缩放浮点） | 数从哪里来。下面只显示所选形式会读的那些行。见[四种形式](#四种形式) | 为别的形式填过的行会保留，但不使用 |
| **Only When**（仅当，折叠） | 空 | 两个标签列表，**Source Has**（来源拥有）和 **Target Has**（目标拥有）：两个都满足时这一行才算数。见[仅当](#仅当) | 只有「全部都有」：没有「全都没有」，也不能写查询 |

各行按列表顺序应用；拖动一行可以调整顺序。即时效果（或周期效果的一跳）一行接一行地改基础值，所以这时顺序会影响结果：基础值 10，先 +5 再 ×2 得 30，先 ×2 再 +5 得 25。持续效果的各行全都进入下面那一个公式，那里只有 **Override**（覆盖）的顺序有影响。

<figure><img src="/assets/entitystudio/gameplay/magnitude-from.webp" alt="my_damage 的修饰器行：Attribute 为 es:damage — meta，Operation 为 Add (Base)，Magnitude From 列表展开着，里面是 Scalable Float、Attribute Based、Custom Calculation 和 Parameter"><figcaption><code>my_damage</code> 的修饰器：<b>Attribute</b> 为 <code>es:damage — meta</code>，<b>Magnitude From</b> 列表展开着，显示四种形式。</figcaption></figure>

## 运算

一行做什么，取决于效果是挂着它（没有周期的持续效果），还是执行它（即时效果，或周期效果的一跳）：

| **Operation** | 由持续效果挂着时 | 由即时效果或周期的一跳执行时 | 用途 |
| --- | --- | --- | --- |
| **Add (Base)** | 在所有乘法之前加上 | 加到基础值上 | 伤害、固定加成。最普通的一种 |
| **Multiply (Additive)**（乘·叠加） | 相乘；有多个时先把各自超出 1 的部分加起来：1.5 和 1.5 得 ×2.0 | 乘基础值：1.5 就是 ×1.5 | 不该滚雪球的百分比增益 |
| **Divide (Additive)**（除·叠加） | 相除；有多个时先把超出 1 的部分加起来：1.5 和 1.5 就是除以 2.0 | 除基础值。0 让这一行什么也不做 | 百分比减少 |
| **Override** | 这个属性上的第一个覆盖直接胜出；其他修饰器全被忽略 | 把基础值设成这个数 | 开关：`es:vanilla_fall_damage` 0 |
| **Multiply (Compound)**（乘·复合） | 相乘；有多个时彼此相乘：1.5 和 1.5 得 ×2.25 | 乘基础值 | 应该互相叠乘的百分比 |
| **Add (Final)**（加·最终） | 在所有乘法之后加上，所以没有百分比会放大它 | 加到基础值上 | 不能被百分比放大的固定加成 |

在持续效果下，属性的当前值是

```
current = ((base + Add (Base)) × Multiply (Additive) ÷ Divide (Additive) × Multiply (Compound)) + Add (Final)
```

除非上面有 **Override**，那样的话答案就是第一个覆盖。基础值本身从哪来、`es:max_health` 这类上限怎么起作用，见[属性与属性集](../attributes.md#属性集编辑器)。

::: warning 先挂上的覆盖胜出，不是最大的那个
两个效果覆盖同一个属性时：先挂上的那个说了算，直到它撤掉为止。确保同一时间只有一个效果覆盖某个属性。
:::

::: tip 百分比落在哪里
基础值 10，一个 Add (Base) 5，一个 Multiply (Additive) 1.5，当前值是 (10 + 5) × 1.5 = 22.5。同样的 5 换成 **Add (Final)**，得 10 × 1.5 + 5 = 20。
:::

## 四种形式

效果里的每个数值（不只是修饰器的）都取这几种形式之一：**Duration Magnitude**（持续时间数值）、**Max Duration Magnitude**（最长持续时间数值）、击退的 **Strength**（力度）、击飞的 **Height**（高度）、作用域修饰器的数。**Period**（周期）、**Chance**（概率）和授予技能的 **Level**（等级）永远是第一种形式。

| **Magnitude From** | 这个数是 | 各行 |
| --- | --- | --- |
| **Scalable Float**（默认） | 一个数；曲线有关键帧时按效果的等级缩放 | **Magnitude**（数值）、**Level Curve**（等级曲线） |
| **Attribute Based**（基于属性） | 从应用方或承受方的某个属性读出来 | **Coefficient**（系数）、**Coefficient Level Curve**（系数等级曲线）、**Capture Attribute**（捕获属性）、**Capture From**（捕获来源）、**Capture Value**（捕获值）、**Snapshot**（快照）、**Pre Add**（前加值）、**Pre Add Level Curve**（前加值等级曲线）、**Post Add**（后加值）、**Post Add Level Curve**（后加值等级曲线）、**Attribute Curve**（属性曲线） |
| **Custom Calculation**（自定义计算） | 由某个模组在 Java 里注册的代码算出来 | **Custom Calculation** |
| **Parameter**（来自参数） | 由应用效果的一方传进来，挂在一个 `data.*` 标签下 | **Parameter**（参数）、**Coefficient**、**Default When Unset**（没填时用默认值）、**Default**（默认值） |

### 可缩放浮点

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Magnitude** | 0（持续时间的是 5） | 这个数 |
| **Level Curve**（折叠） | 没有关键帧 | 让这个数随效果的等级缩放：这个数 × 曲线在该等级的值。没有关键帧：每个等级都是同一个数 |
| → **Interpolation**（插值） | **Linear**（线性） | 两个关键帧之间：**Step**（步进）保持较低那个关键帧的值，**Linear** 走直线，**Cubic**（三次）沿每个关键帧的切线走。没有任何关键帧带切线时切到 **Cubic**，会给它们全部加上自动切线 |
| → **Keys**（关键帧） | 空 | 你设的每个等级一行：**Level**（不低于 0）和 **Multiplier**（倍率）。低于第一个关键帧、高于最后一个关键帧的等级，读这两个关键帧的值。保存时按等级排序；同一等级的两行只保留第一行 |
| → **In Tangent**（入切线）、**Out Tangent**（出切线） | 0 | 只在 **Cubic** 下有：进入和离开这个关键帧时的斜率，单位是每级的倍率 |

效果的等级由应用方说了算：脚本节点的 **Level** 引脚、技能节点的 **Gameplay Effect Level**（Gameplay 效果等级）引脚、`/es effect apply` 可选的等级。它们默认都是 1。

例子：1 级值 6、3 级值 9 的一击：**Magnitude** 6，**Keys** (1, 1) 和 (3, 1.5)，**Linear**。2 级得 6 × 1.25 = 7.5。

### 基于属性

```
number = Coefficient × (Pre Add + attribute) + Post Add
```

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Coefficient** | 1 | 属性（加上 **Pre Add**）乘以多少 |
| **Coefficient Level Curve**（折叠） | 没有关键帧 | 系数按等级变化的曲线 |
| **Capture Attribute** | 空 | 读哪个属性。为空读作 0 |
| **Capture From** | **Source**（来源） | **Source**：应用效果的一方。**Target**（目标）：身上有这个效果的一方。「随攻击方的力量缩放」和「被受害者的护甲减免」是同一行指向两个方向 |
| **Capture Value** | **Magnitude** | **Magnitude**：当前值。**Base Value**（基础值）：不算任何增益。**Bonus Magnitude**（加成数值）：当前值减基础值，只算增益 |
| **Snapshot** | 关 | 关：持续效果在身上期间，每个 tick 重新读一次属性，跟着它变。开：只读一次，读的是效果生成那一刻应用方的样子。投出去的矛对投掷者做快照；施法者被治好后会变弱的毒则不做快照 |
| **Pre Add** | 0 | 乘系数之前加到属性上 |
| **Pre Add Level Curve**（折叠） | 没有关键帧 | **Pre Add** 按等级变化的曲线 |
| **Post Add** | 0 | 乘系数之后再加 |
| **Post Add Level Curve**（折叠） | 没有关键帧 | **Post Add** 按等级变化的曲线 |
| **Attribute Curve**（折叠） | 没有关键帧 | 可选：拿属性的值到这条曲线里查，用查到的结果代替它，然后再算 **Pre Add** 和系数。**Keys** 是 **Attribute Value**（属性值）→ **Reads As**（当作）：把护甲变成收益递减的减免 |

例子：值攻击方两倍攻击力的一击：**Attribute** `es:damage`，**Add (Base)**，**Attribute Based**，**Coefficient** 2，**Capture Attribute** `es:attack_power`，**Capture From** **Source**。

### 来自参数

由应用方把数填进来，挂在一个标签下。这样一个伤害效果就能用于游戏里的所有攻击，每次攻击各传各的量。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Parameter** | 空 | 数挂在哪个标签下，和选其他标签一样选：`data.damage`、`data.cost`、`data.duration`。意思合适时用[标准名称](#标准名称) |
| **Coefficient** | 1 | 传进来的数乘以多少。−1 表示扣掉：消耗传一个正的 `data.cost`，它改体力的那一行用 −1，`es:stamina_cost` 就是这样。标准参数永远是正的量；正负由效果决定 |
| **Default When Unset** | 关 | 没人传时，这一行有没有自己的数 |
| **Default** | 0 | 只在 **Default When Unset** 打开时显示：没人传时读到的值，在乘系数之前。比如一个持续一秒的眩晕，除非攻击另外指定 |
| **Parameter Name**（参数名称） | | 只在 Java 作者按普通名字命名的数上显示；不能编辑 |

::: warning 没人传就读作 0
没人传、又没开 **Default When Unset** 时，这一行读作 0，日志说一次（`nothing set the magnitude 'data.damage' this effect asked for; using 0`）。`/es effect apply` 从不传参数，所以读参数的效果在那里什么也不做，除非它有默认值。
:::

### 自定义计算

一个下拉框，列出各模组在 Java 里注册的计算。ES 自带一个 `es:knockup_flight_time`：被 `data.knockup` 格（没传时 1.5）抛起的身体在空中停留多久，内置的 `es:knockup` 用它作持续时间。没人注册的名字读作 0，日志说一次。自己写一个要用 Java：见[Java 中的标签、属性与效果](../java/effects.md#自定义数值)。

## 仅当

每一行上折叠着的 **Only When** 分组，决定这一行到底算不算数。

| 行 | 这一行只在以下情况算数 |
| --- | --- |
| **Source Has** | 应用效果的一方在应用时持有这里的每一个标签。问的是效果生成时应用方的标签，连同这次应用自己带着的标签（对技能应用的效果来说，就是技能自己的 **Asset Tags**（资产标签）），之后不再问 |
| **Target Has** | 身上有这个效果的一方持有这里的每一个标签，随标签变化而跟进：在持续效果上，最后一个标签到来的那一刻这一行开始算数，任何一个离开就立刻停止。周期效果每一跳都问一次。「这件护甲只在格挡时有用」就是它 |

两个都为空：总是算数。标签按父级匹配：**Target Has** `state.cc` 在身体持有 `state.cc.stunned` 时也算数。

::: tip 用 Only When，还是让整个效果被抑制
**Target Has** 开关的是一行。要随标签变化开关效果挂着的一切（连同它的标签、阻止和授予的技能），用 **Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签）组件：见[效果组件](./components.md#应用-维持此效果所需的标签)。
:::

## 参数

参数是效果在某个 `data.*` 标签下读、由应用方来填的数。效果编辑器的第一个分组 **Parameters It Reads**（读的参数）列出效果要的每一个参数，从它的修饰器、持续时间、公式，以及它把数传下去的那些效果里收集而来。用上伤害公式的 `my_damage`（[执行计算](./calculations.md#例子：攻击决定伤害)）显示：

| 行 | 显示 |
| --- | --- |
| 标题 | `This effect reads:`（这个效果读的参数：） |
| 标签 | `data.damage [Damage]`（`[伤害]`） |
| 在哪读 | `calculation Damage Formula`（计算 伤害公式） |
| 没人传时 | `unset: the attacker's Attack Power`（没填：用攻击方的攻击力） |

什么都不读的效果显示 `This effect reads no parameters - whoever applies it has nothing to pass.`（这个效果不读参数——应用它的一方不用传数。）

| 行 | 含义 |
| --- | --- |
| 标签和它的短名 | 鼠标悬停可以看标签的说明 |
| 在哪读 | `modifies es:damage`（修改 es:damage）、`duration`（持续时间）、`knockback strength`（击退力度）、`calculation …`（计算 …）、`follow-up effect …`（后续效果 …） |
| 没人传时 | 没人传时它值多少：`unset: reads as 0, logged once`（没填：读作 0，日志里提示一次）、`unset: reads as 1.0`（一个 **Default**），或者公式退而使用的值 |

### 标准名称

名字属于读它的效果：谁应用这个效果，谁就去填它要的东西。ES 声明了下面这些，每个内置效果都读其中之一：

| 参数 | 含义 | 谁读 |
| --- | --- | --- |
| `data.damage` | 一击的伤害，或持续伤害一跳的伤害 | `es:damage` 和伤害公式（没传：攻击方的攻击力）；`es:burning`、`es:poison`（没传：1） |
| `data.healing` | 治疗多少 | `es:healing`（没传：0，写日志） |
| `data.duration` | 多久，单位秒 | `es:cooldown`、`es:timed_state`、除 `es:knockup` 以外的各种控制、各种防御状态、`es:burning`、`es:poison`、`es:poise_broken`（不过 ES 自己的破韧不传它）。技能或连招招式的 **Cooldown Seconds**（冷却秒数）就是以它传进来的 |
| `data.cost` | 消耗扣多少 | `es:stamina_cost`、`es:mana_cost`（没传：0，写日志） |
| `data.knockback` | 推得多狠，用 Minecraft 的击退单位（它的近战一击是 0.4） | `es:knockback`（没传：0.4） |
| `data.knockup` | 抛多高，单位格 | `es:knockup`（没传：1.5） |
| `data.poise_damage` | 一击削掉多少韧性 | `es:poise_damage`（没传：10） |

| 规则 | |
| --- | --- |
| 复用标准名称 | 你自己的伤害效果读 `data.damage`，你自己的消耗读 `data.cost`，你自己的计时状态读 `data.duration`。这样攻击窗口、连招招式或脚本填它的方式和填内置效果一模一样，把一个效果换成另一个也不用改别的 |
| 你自己的数 | 只在没有标准名称能表达它时才用：放在你自己的名字下，`data.<你的模组>.<名字>`。命名规则见 [Gameplay 标签](../tags.md) |
| 正的量 | 标准参数是一个量：`data.cost` 10、`data.poise_damage` 30。效果用 **Coefficient** −1 把它扣掉 |
| 给每个参数一个默认值 | 在你自己的效果里，给每个有合理取值的参数打开 **Default When Unset**，就像内置效果那样。这样 `/es effect apply`，以及忘了传参的应用方，也能得到一个能用的效果 |

### 数从哪里来

| 应用方 | 在哪里填数 | 页面 |
| --- | --- | --- |
| 技能的消耗 | 技能 **Details**（细节）里的 **Cost**（消耗）和 **Additional Costs**（额外消耗） | [消耗与冷却](../abilities/costs-and-cooldowns.md#消耗) |
| 技能或连招招式的冷却 | **Cooldown Seconds**，以 `data.duration` 交给冷却效果 | [消耗与冷却](../abilities/costs-and-cooldowns.md#冷却)，[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md) |
| 技能集的常驻效果 | **Ability Set**（技能集）的 **Effects**（效果）各行 | [授予与激活](../abilities/granting-and-activation.md#技能集) |
| 攻击窗口 | 它在 **On Hit**（命中时）下的 **Effects** 各行 | 战斗章 <!-- check: link the combat chapter's attack windows page once it exists --> |
| 连招招式 | 它的 **Cost** 和 **Start Effects**（开始时效果）各行，在招式开始时应用到出招的身体上 | [冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md) |
| 脚本 | 在规格上用 **Set Effect Parameter**（设置效果参数） | [在脚本里应用效果](./applying.md#先构建规格) |
| `/es effect apply` | 没有地方：它什么都不传 | [调试玩法框架](../debugging.md#授予、启动、应用) |

| 规则 | |
| --- | --- |
| 每个效果只拿自己的数 | 一行的 **Parameters**（参数）只给那一行的效果。一击既造成伤害又下毒：给 `es:damage` 的是 `data.damage` 6，给 `es:poison` 的是 `data.damage` 1：谁也看不到对方的数 |
| **Hit Parameters**（命中参数）不是效果参数 | 攻击窗口的 **Hit Parameters** 是这次命中带着的数，给响应命中的脚本用（**Get Hit Parameter**（获取命中参数）：「这一击把受害者打飞 8 格」）。没有效果会读它们；效果的数填在它自己那一行里 |
| 后续效果 | 把自己的数传下去的效果（开了 **Copy Data From Original Spec**（从原始规格复制数据）的 **Apply Additional Effects**（应用附加效果）、它的 **On Complete**（结束时）列表、溢出效果），会在自己的 **Parameters It Reads** 里列出那些效果读的参数，标为 `follow-up effect …` |

每个指定要应用某个效果的行（上面的消耗、技能集、攻击窗口和连招招式各行）都是同一个样子：

| 部分 | 作用 |
| --- | --- |
| 效果选择器 | 哪个效果 |
| 读数 | 那个效果读什么，和上面一样。它需要、但不在下面列表里的数，显示 **Not filled in - reads as 0**（没填——读作 0）和一个 **Fill In**（填写）按钮 |
| **Fill In** | 为那个标签添加一行，值为 0。再填上数 |
| **Parameters** | **Tag**（标签）/ **Value**（值）各行：交给这个效果、并且只交给这个效果的数 |
| 未读警告 | 效果从来不读的标签下的数，显示 `data.x - this effect does not read it`（data.x——这个效果不读它）：它什么也不做 |

## 常用做法

| 你想要 | **Duration**（持续时间） | 修饰器 |
| --- | --- | --- |
| 十秒 +10 护甲 | **Has Duration**（有持续时间），**Magnitude** 10 | `es:armor` **Add (Base)** 10。持续期间，Minecraft 的护甲栏多显示五个图标 |
| 五秒内跑快 30% | **Has Duration**，**Magnitude** 5 | `es:move_speed` **Multiply (Compound)** 1.3 |
| 随攻击方攻击力缩放的一击 | **Instant**（即时） | `es:damage` **Add (Base)**，**Attribute Based**，**Coefficient** 2，**Capture Attribute** `es:attack_power`，**Capture From** **Source** |
| 大小由调用方决定的一击 | **Instant** | `es:damage` **Add (Base)**，**Parameter** `data.damage`。或者用内置的 `es:damage`，它读 `data.damage`，没人传时退回攻击方的攻击力 |
| 治疗 4 | **Instant** | `es:healing` **Add (Base)** 4。或者给内置的 `es:healing` 传 `data.healing` 4 |
| 三秒内慢 30% | **Has Duration**，**Magnitude** 3 | `es:move_speed` **Multiply (Compound)** 0.7，带资产标签 `effect.debuff`，这样净化能移除它。目前还没有内置的减速 |
| 挂着期间关掉摔落伤害 | **Infinite**（无限） | `es:vanilla_fall_damage` **Override** 0（`my_no_fall`） |

`es:damage` 和 `es:healing` 是元属性：为一次打击设的一个数，立刻变成身体上真正的受伤或治疗。之后这次受伤和其他每一击走同一条路：身体的护甲、抗性提升和保护附魔减免它，它的 `es:damage_taken`（受到伤害倍率）缩放它。僵尸身上 6 点的 `es:damage`，经过僵尸的 2 点护甲后扣掉 5.904。见[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。

::: warning 元属性需要即时效果或周期
没有周期的持续效果把各行挂在当前值上，从不执行它们，所以那里的一行 `es:damage` 一点伤害也不造成。编辑器会在这一行下面用红字提示：`Changes nothing: a meta attribute`（不起作用：这是元属性）。把伤害放在 **Instant** 效果上，或者给持续效果一个 **Period**。
:::

## 坑

| 现象 | 原因 |
| --- | --- |
| 这一行什么也没改 | 身体没有这个属性（它的属性集不在 **Attribute Sets**（属性集）里）；或者 **Only When** 不满足；或者它是没有周期的持续效果上的元属性 |
| 两个 +50% 增益得 ×2.0，不是 ×2.25 | 两行 **Multiply (Additive)** 会把超出 1 的部分相加。要叠乘就用 **Multiply (Compound)** |
| 50% 增益反而把值减半了 | **Multiply** 0.5 就是 ×0.5。+50% 是 1.5 |
| 伤害效果打出 0 | 它读的参数没人传。检查 **Parameters It Reads** 和应用方的 **Parameters**，或者打开 **Default When Unset** |
| 属性停在另一个效果留下的值上 | 更早的 **Override** 还在身上 |
| 读应用方属性的增益，随应用方变化而漂移 | **Snapshot** 关着。打开它，在效果生成时把值冻住 |

Java 里：[Java 中的标签、属性与效果](../java/effects.md#修饰器与数值)。
