# 执行计算

修饰器把一个属性改一个数。伤害需要的更多：攻击方的力量，或者攻击传进来的数，重击的加成，公式判定没打中时干脆什么都没有。这就是计算，从效果的 **Executions**（执行计算）分组运行。目标的护甲不归公式管：护甲在之后减免公式的结果，就像它减免每一击一样。这一页讲 **Executions** 这一行、四个内置公式、用图表画出来的你自己的公式，以及让 `my_attack` 决定 `my_damage` 值多少。

## 计算什么时候运行

| | |
| --- | --- |
| 在哪些效果上 | 会执行的效果：**Instant**（即时）效果在挂上时，周期效果在每一跳。没有周期的持续效果从不运行它的 **Executions** |
| 按什么顺序 | 先是效果的 **Modifiers**（修饰器），然后按列表顺序运行每一行 **Executions**。公式能看到修饰器刚刚做了什么 |
| 在哪里 | 只在服务端。预测的效果不运行它的公式；服务端那次应用才运行 |
| 做什么 | 从两个身体、效果和它的参数读数，用对属性的改动作答，几乎总是 `es:damage`。它自己什么也不改：答案走的是和修饰器一样的路 |
| 层数 | 它的结果乘以效果的层数，除非公式声明自己已经处理了层数 |

## Executions 这一行

**Executions**（折叠）→ **+**。

<figure><img src="/assets/entitystudio/gameplay/executions-row.webp" alt="my_damage 的 Executions 分组展开着：一行，Calculation 为 Damage Formula (es:damage_execution) — built in，Passed-In Tags 为空，Scoped Modifiers 和 Conditional Effects 折叠着"><figcaption><a href="#例子：攻击决定伤害">例子：攻击决定伤害</a>做完之后的 <code>my_damage</code>：一行 <b>Executions</b>，用的是 <b>Damage Formula</b>。</figcaption></figure>

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Calculation**（计算） | 空 | 哪个公式。一个按公式 id 搜索的框，先列出内置公式（`Damage Formula (es:damage_execution)  — built in`，即「内置」），再列出每个 **Calculation** 资产（标为 `— calculation asset`，即「计算资产」）。为空（`<none>`）：这一行只应用它的 **Conditional Effects**（条件效果），而且总是应用 |
| **Passed-In Tags**（传入标签） | 空 | 这一行交给它的公式的标签。一个效果可以用不同的「口味」把同一个公式跑两次。画出来的公式只有在它的 Details 里打开 **Receives Execution Tags**（接收执行行的标签）才看得到它们 |
| **Scoped Modifiers**（作用域修饰器，折叠） | 空 | 只在这个公式运行期间存在的调整。见[作用域修饰器](#作用域修饰器) |
| **Conditional Effects**（折叠） | 空 | 公式说命中了时应用的效果。见[条件效果](#条件效果) |

没有东西对应的公式名（库里没有的计算、没装的模组）什么也不做：日志说一次，这一行的条件效果也一并跳过。

## 内置公式

| 名字 | Id | 计算 | 写入 |
| --- | --- | --- | --- |
| **Damage Formula**（伤害公式） | `es:damage_execution` | `max(0, raw × multiplier)`。raw 是参数 `data.damage`，没传时是攻击方在效果生成时的 `es:attack_power`。multiplier 是作用域值 `multiplier`，没设时为 1。不算护甲：目标的护甲在之后减免结果。结果为 0 时关掉这一行的条件效果 | `es:damage` |
| **Vanilla Armour Formula**（原版护甲公式） | `es:vanilla_armor_execution` | Minecraft 自己的护甲曲线，输入是 `data.damage`（或攻击方的攻击力）× `multiplier`、目标的 `es:armor` 和 `es:armor_toughness`。和 Minecraft 里一样，重击之下护甲也总能保留五分之一的值。只用于 `es:vanilla_armor` 为 0 的目标：用在别的目标上，护甲会算两次 | `es:damage` |
| **Vanilla Damage Pass-Through**（原版受伤转入） | `es:incoming_damage_execution` | `data.damage`（没传时 0）× `multiplier`，不算护甲。身体的 **Incoming Damage Effect**（受到伤害效果）那一行为空时，做的就是这件事 | `es:damage` |
| **Vanilla Healing Pass-Through**（原版治疗转入） | `es:incoming_healing_execution` | `data.healing`（没传时 0），原样不变 | `es:healing` |

它们在 **Calculation** 页的 **registered** 文件夹里；双击一个就能看它的说明。你自己同名的 **Calculation** 资产不会替换内置公式。两个转入公式，就是[原版生命值与伤害](../vanilla-health-and-damage.md)在那两行为空时，让每一击和 Minecraft 的每次治疗经过的公式；内置效果 `es:damage` 是一个运行伤害公式的即时效果（[内置效果与公式](../built-ins/effects.md)）。

::: warning 没有 data.damage 的伤害公式
没传时，raw 是攻击方的 `es:attack_power`，在带默认属性集的身体上是 1：经过僵尸自己的 2 点护甲后是 0.94。传 `data.damage`，或者提高攻击方的攻击力。
:::

公式的结果是目标防御之前的这一击。在每个身体上，不管有没有技能系统，之后护甲、抗性提升和保护附魔都会减免它，`es:damage_taken`（受到伤害倍率）会缩放它，只算一次，和其他任何一击一样：见[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。你自己的公式如果也减护甲，护甲就会算两次，除非目标的 `es:vanilla_armor` 为 0：见[护甲与 `es:armor`](../vanilla-health-and-damage.md#护甲与-es-armor)。

### 用哪种伤害

| 你想要 | 用 |
| --- | --- |
| 普通的一击：一个量，之后由护甲减免 | 内置效果 `es:damage` 加 `data.damage`。不用自己做效果或公式：这就是标准伤害 |
| 同上，再加上你自己的作用域修饰器或条件效果 | 你自己的 **Instant** 效果，带一行用 **Damage Formula** 的 **Executions**，读 `data.damage`（就像下面的 `my_damage`） |
| 用你自己的规则扣护甲（固定的「伤害 − 护甲」、做成公式的 Minecraft 曲线） | 你自己的效果，用一个读 `es:armor`（目标的全部护甲）的公式，或者用 **Vanilla Armour Formula**；并且它打中的身体上 `es:vanilla_armor` 为 0 |
| 护甲碰不到的伤害（持续伤害的跳伤、真实伤害） | 一个带 **Damage Type**（伤害类型）组件的效果，填一个跳过护甲的伤害类型（`minecraft:magic`、`es:poison`），就像 `es:burning` 和 `es:poison` 那样。光靠公式跳不过护甲 |

不管选哪种，都给效果加上资产标签 `effect.damage`；有伤害类型的话，再加上它下面对应的那个（`effect.damage.fire`、`effect.damage.magic`……），这样免疫和减伤才能找到它：见[此效果拥有的标签（资产标签）](./components.md#此效果拥有的标签（资产标签）)。

## 作用域修饰器

作用域修饰器只为公式的这一次运行改一个数。身体真正的属性从不改变，监听它的东西也什么都收不到。每一行是两种形态合在一起；**Is Temporary**（是临时量）开关决定哪些行算数。

| 行 | 默认 | 形态 | 作用 |
| --- | --- | --- | --- |
| **Is Temporary** | 关 | | 开：公式回读的一个具名的数。关：对公式捕获的某个属性的调整 |
| **Name**（名称） | 空 | 临时量 | 公式怎么称呼这个数。在公式声明的名字里搜索；每个结果都写着 `— the formula reads this`（公式会读取它）或 `— the formula does NOT read this`（公式「不」读取它） |
| **Attribute**（属性） | 空 | 属性 | 哪个捕获的属性。公式的 **Not Adjustable By Effects**（不许效果调整的属性）不会出现在列表里 |
| **Side**（所属方） | **Source**（来源） | 属性 | **Source**：应用方的。**Target**（目标）：承受方的 |
| **Capture Value**（捕获值） | **Magnitude**（数值） | 属性 | 调整哪种读数。必须和公式读它的方式一致：读当前护甲的公式，不受作用于基础护甲的修饰器影响 |
| **Snapshot**（快照） | 关 | 属性 | 应用方的属性是否按效果生成那一刻的样子读 |
| **Operator**（运算符） | **Add (Base)**（加·基础） | 两者 | 调整怎么合并，即[六种运算](./modifiers.md#运算) |
| **Magnitude From**（数值来源） | **Scalable Float**（可缩放浮点） | 两者 | 调整多少，[四种形式](./modifiers.md#四种形式)都可以 |

| 你想要 | 各行 |
| --- | --- |
| 没传 `data.damage` 时，这一击强 5 点 | **Attribute** `es:attack_power`，**Side** **Source**，**Capture Value** **Magnitude**，**Operator** **Add (Base)**，**Magnitude** 5 |
| 值双倍的重击 | **Is Temporary** 开，**Name** `multiplier`，**Operator** **Override**（覆盖），**Magnitude** 2 |
| 由攻击决定的暴击倍数 | 同上，但 **Magnitude From** 选 **Parameter**（来自参数）`data.crit` |

没人设过的临时量，从它运算符的中性值开始：乘法和除法是 1，其余是 0。所以 **Override** 2 和 **Multiply (Compound)**（乘·复合） 2 都得 2。

**Name** 列表给出的是公式声明的名字：**Calculation** 资产在它的 **Temporary Names**（临时名字）里声明，内置公式由它自己声明。伤害公式、原版护甲公式和原版受伤转入都声明了 `multiplier`，所以在用它们的行上，它显示 `— the formula reads this`。

作用于目标 `es:armor` 的作用域修饰器，在伤害公式下什么也不改，因为伤害公式不读护甲。它只在捕获护甲的公式上才起作用，比如原版护甲公式。

## 条件效果

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Effect**（效果） | 空 | 公式之后、在公式说命中了时，应用到同一个身体上的效果 |
| **Required Source Tags**（所需来源标签） | 空 | 只在应用方持有这些标签时才应用。为空：总是 |

「顺便点燃他们」应该放在这里，而不是放进 **Apply Additional Effects**（应用附加效果）：公式说什么也没发生的一击（伤害公式的 0、你自己的公式判定的闪避）不会点燃任何人。之后挡住这一击的护甲不会被问到：条件效果照样跟上。没有 **Calculation** 的行每次都应用它的条件效果。这些效果在应用这个效果的一方的资源库里查找，所以目标是原版生物时，它们照样存在。

## 你自己的计算

**Calculation** 资产是用图表画出来的公式。

1. **Resources**（资源）→ **Gameplay Abilities**（技能系统）→ **Calculation** → **Add a New Resource**（添加新资源），起个名字。
2. 双击它。它分两栏打开：左边是图表，里面已经有 **Event Calculate**（事件计算）；右边是 **Details**（细节）。
3. 从 **Event Calculate** 开始画公式。图表标题栏里的 **Save**（保存）会把两栏一起保存；有东西要保存时，标签页的标题显示 `*`。
4. 在效果的 **Executions** 行里，把它选为 **Calculation**。

<figure><img src="/assets/entitystudio/gameplay/calculation-editor.webp" alt="新的 Calculation 资产 my_pierce 在它的标签页里打开：左边是 Calculation Graph 栏，里面有 Event Calculate（Next、Level、Stacks）；右边是 Details 栏，有 Attributes 分组（Attributes It Reads、Receives Execution Tags）和 Scoped Modifiers 分组（Not Adjustable By Effects、Temporary Names）"><figcaption>一个新的 <b>Calculation</b>，为下面的例子命名为 <code>my_pierce</code>：图表里已经有 <b>Event Calculate</b>，右边是 <b>Details</b> 的两个分组。</figcaption></figure>

### 事件计算

公式从这里开始。它的输出是 **Level**（等级），即效果的等级；以及 **Stacks**（堆叠数），即它有几层。

::: warning 它当场一口气跑完
效果正挂到一半，图表一返回就读结果。**Delay**（延迟）、应用节点、蒙太奇节点：都能放进图表，但都不起作用。没有 **Event Calculate** 的公式什么也不答，日志会说明。
:::

### 计算节点

在 **Add Node**（添加节点）的 **Calculation** 文件夹里。脚本库的其余部分（数学、分支、变量）也都在。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Capture Attribute**（捕获属性） | **Attribute**、**Side**（**Target**）、**Calculation**（**Magnitude**）、**Snapshot**（开） | 从两个身体之一读一个数，已经算进这次运行的作用域修饰器。**Calculation**：**Magnitude** 当前值、**Base Value**（基础值）、**Bonus Magnitude**（加成数值，只算增益）。**Snapshot** 只对来源有意义：按效果生成那一刻的样子读 |
| **Get Parameter**（获取参数） | **Data Tag**（数据标签）、**Default If Not Found**（未找到时的默认值） | 应用方挂在某个标签下传的数，或者默认值。没传时不写日志 |
| **Get Scoped Value**（获取作用域值） | **Name**、**Fallback**（回退值） | 效果那一行设的临时量，或者回退值 |
| **Has Scoped Value**（是否有作用域值） | **Name** | 那一行到底有没有设这个临时量 |
| **Has Captured Tag**（是否有捕获的标签） | **Side**（**Target**）、**Tag**（标签） | 攻击方（**Source**）、承受方（**Target**）或这一行的 **Passed-In Tags**（选 **Passed In**，即「传入」）是否持有某个标签 |
| **Get Effect Context**（获取效果上下文） | | 效果从哪来：谁应用的、哪个技能、哪次命中。用 **Effects**（效果）文件夹的 **Effect Context …** 节点读它（**Effect Context Get Hit Result**（效果上下文获取命中结果）……）：爆头就是在命中上做一个分支 |
| **Add Output Modifier**（添加输出修饰器） | **Attribute**、**Op**（运算，**Add (Base)**）、**Magnitude** | 答案：对一个属性基础值的改动，几乎总是 `es:damage`。调用多次时，数量相加 |
| **Set Trigger Conditional Effects**（设置触发条件效果） | **Should Trigger**（是否触发，开） | 关：这一行的 **Conditional Effects** 不跟上。用于你的公式判定什么也没发生的一击：闪避、它自己的格挡 |
| **Mark Stack Count Handled Manually**（标记堆叠数为手动处理） | | 引擎不再把结果乘以 **Stacks**：给用自己的方式使用层数的公式 |
| **Mark Gameplay Cues Handled Manually**（标记 Gameplay 提示为手动处理） | | 这次运行不播放效果的提示 |

### 细节

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Attributes**（属性）→ **Attributes It Reads**（读取的属性） | 空 | 公式可以读哪些属性、读谁的。每个 **Capture**（捕获）行有 **Capture Attribute** 和 **Capture From**（捕获来源；新行从 `es:armor`、**Target** 开始）。怎么读（当前值、基础值还是加成，快照还是实时）在读它的 **Capture Attribute** 节点上设 |
| **Attributes** → **Receives Execution Tags** | 关 | 效果那一行的 **Passed-In Tags** 是否传到这个公式。关：选 **Passed In** 的 **Has Captured Tag** 永远为假 |
| **Scoped Modifiers** → **Not Adjustable By Effects** | 空 | 在指定这个公式的行上，效果不能用作用域修饰器调整的属性，每行一个 **Capture Attribute**，不分哪一方。只有编辑器读它：它们不会出现在 **Attribute** 列表里 |
| **Scoped Modifiers** → **Temporary Names** | 空 | 这个公式读的临时名字，会出现在效果的作用域修饰器的 **Name** 列表里 |

::: warning 空列表什么都允许
**Attributes It Reads** 为空时，公式可以读任何属性。加了一行之后，就只能读列出的属性（按属性和所属方）；其余的读作 0，日志会说明。
:::

### 例子：你自己的公式

`my_pierce`：伤害正好等于攻击传进来的数，不退回攻击力，也没有倍数。

| 节点 | 设置 / 连到 |
| --- | --- |
| **Event Calculate** | → **Add Output Modifier** |
| **Get Parameter** | **Data Tag** `data.damage`，**Default If Not Found** 0 |
| **Add Output Modifier** | **Attribute** `es:damage`，**Op** **Add (Base)**，**Magnitude** ← **Get Parameter** |

在效果的某一行里，把 **Calculation** 选成 `my_pierce` 而不是伤害公式，效果就造成 `data.damage` 那么多伤害。它的 **Parameters It Reads**（读的参数）列出 `data.damage`，读取处是 `calculation my_pierce`。护甲照样减免它，就像减免每一击一样。要让它穿透，给同一个效果 **Components**（组件）→ **+** → **Kind**（类型）选 **Damage Type**，**Damage Type** 填 `minecraft:magic`，一种护甲不减免的伤害类型：这样 `data.damage` 6 就从僵尸身上扣掉 6。<!-- check: verify in game: an effect running my_pierce with data.damage 6 and Damage Type minecraft:magic takes 6 off a zombie -->

## 例子：攻击决定伤害

`my_damage` 不管被谁拿来打，都是 6。让它走伤害公式，由攻击传入这个数：这样一个效果就能同时用于轻击和重击。

1. 打开 `my_damage`。删掉它的 **Modifiers** 行（`es:damage` 那一行）：现在由公式写伤害。
2. **Executions** → **+** → **Calculation**：输入 `damage`，选 **Damage Formula**。趁效果还开着，**Components** → **+** → **Kind** 选 **Tags This Effect Has (Asset Tags)**（此效果拥有的标签·资产标签），**Tags**（标签）填 `effect.damage`，这是伤害效果的标准标记。**Save**。**Parameters It Reads** 现在列出 `data.damage`，没传时：攻击方的攻击力。
3. 打开 `my_attack`。在图表应用 `my_damage` 的地方，中间插入一个规格，让攻击能传它的伤害：

| 节点 | 设置 / 连到 |
| --- | --- |
| **Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格），在 **Ability**（技能）文件夹 | **Effect** `my_damage` |
| **Set Effect Parameter**（设置效果参数），在 **Effects** 文件夹 | **Spec**（规格）← 那个规格；**Data Tag** `data.damage`；**Magnitude** 6。它的执行输入接原来连进旧应用节点的那根线 |
| **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格），在 **Ability** 文件夹 | **Effect Spec Handle**（效果规格句柄）← **Set Effect Parameter** 的输出；**Target Data**（目标数据）← 和之前一样的目标数据。它的执行输出接到原来旧应用节点后面的东西 |

4. 删掉原来应用 `my_damage` 的 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果），然后 **Save**。

僵尸每刀照样掉 5.904：攻击的 6，经过僵尸自己的 2 点护甲。第四刀它就死了（不算 `my_poison`，它还会加上自己的跳伤）。现在这个数来自攻击：重击传 12，同一个效果就造成 11.808。

| 为什么 | |
| --- | --- |
| 用公式，而不是修饰器 | 公式读攻击传进来的数，没传时退回攻击方的攻击力，还会接受作用域修饰器设的 `multiplier`；修饰器的数是写死在效果里的 |
| 由技能传 `data.damage` | 没有它，公式就退回攻击力 1：在僵尸身上是 0.94 |
| 先规格，再 **Set Effect Parameter** | 普通的应用节点不传参数。规格把这个数带给效果 |
| **Ability** 文件夹的规格节点 | 它们接受目标数据，能作用到僵尸；而且 **Make Outgoing Gameplay Effect Spec** 会运行技能的 **Edit Spec Values**（编辑规格值），并带上技能的标签。见[在脚本里应用效果](./applying.md) |
| 击退和毒不用改 | **Knock Back Target**（击退目标）留在 `my_damage` 上；`my_poison` 保留它自己的应用节点 |
| 用 `my_damage`，不用内置的 `es:damage` | `es:damage` 是同一个公式读同一个 `data.damage`：在 **Make Outgoing Gameplay Effect Spec** 里选它，造成的也是 5.904。这里保留 `my_damage`，是因为它还带着推力。只用内置效果的话，推力就是在旁边再应用一个 `es:knockback`，见[使用标准](../built-ins/recommended-usage.md#伤害与治疗) |

## 坑

| 现象 | 原因 |
| --- | --- |
| 这一击几乎没伤害 | 没传 `data.damage`：攻击力 1，经过僵尸的护甲后是 0.94 |
| 这一击伤害是 0 | 画出来的公式没有 **Event Calculate**；或者它读了一个不在它那份（非空的）**Attributes It Reads** 里的属性 |
| 这一击比公式的结果小 | 护甲、抗性提升和保护附魔会减免每一击，`es:damage_taken` 会缩放它：[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路) |
| 护甲算了两次 | 你的公式减了 `es:armor`，而目标的 `es:vanilla_armor` 不是 0 |
| 公式从不运行 | 效果是没有周期的持续效果；或者 **Calculation** 的名字什么也对不上（日志说一次） |
| 一击的「顺带」效果，在你的公式判定没打中时也触发了 | 公式从来没把 **Set Trigger Conditional Effects** 设成关。伤害公式在结果为 0 时会替你这么做 |
| 三层时伤害变成三倍，而本不该这样 | 引擎会把公式的结果乘以层数。调用 **Mark Stack Count Handled Manually** |
| 公式里的 **Delay** 什么也不做 | 公式不能等待 |
| 永远看不到 Passed-In Tags | 公式 **Details** 里的 **Receives Execution Tags** 关着 |

Java 里：用 `Executions.register` 注册的公式；见[Java 中的标签、属性与效果](../java/effects.md#公式)。
