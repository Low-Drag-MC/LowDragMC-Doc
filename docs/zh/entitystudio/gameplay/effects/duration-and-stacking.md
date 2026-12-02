# 持续时间、周期与堆叠

效果在身体上待多久、待着的时候多久起一次作用，以及落到已经有它的身体上时会怎样。这一页讲 **Timing**（时间）和 **Stacking**（堆叠）两个分组的每一行、计时实际上怎么走、常见形态的做法，以及毒刃 `my_poison`。

## 时间

**Duration**（持续时间）下面显示哪些行，随它而变：**Instant**（即时）效果一行也没有，持续效果显示周期，只有 **Has Duration**（有持续时间）显示持续多久。

| 行 | 何时显示 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- | --- |
| **Duration** | 总是 | **Instant** | **Instant**、**Has Duration** 或 **Infinite**（无限）。见[三种效果](./index.md#三种效果) | |
| **Duration Magnitude**（持续时间数值） | **Has Duration** | **Scalable Float**（可缩放浮点），**Magnitude**（数值）5 | 持续多久，单位秒。[四种形式](./modifiers.md#四种形式)都可以：一个数、按等级的数、从属性读出的数、应用方传入的数（`data.duration`） | 没人传的 **Parameter**（来自参数）是 0：效果一挂上就结束。读标准的 `data.duration`，并打开 **Default When Unset**（没填时用默认值），每个内置效果都是这么做的 |
| **Max Duration Magnitude**（最长持续时间数值） | **Has Duration** | **Scalable Float**，**Magnitude** 0 | 最长能持续多久，单位秒，包括堆叠延长的部分。0 或更小：不限 | |
| **Period (seconds)**（周期·秒） | **Has Duration**、**Infinite** | 0 | 多久执行一次，下面还有一个 **Level Curve**（等级曲线）。0：从不执行，只挂着它的修饰器 | 曲线在某个等级把它变成 0：效果没法跳，日志说一次 |
| **Execute On Application**（应用时执行） | 周期大于 0 | 开 | 一挂上就执行一次，而不是先等完第一个周期；每当新叠的一层让周期重新开始时，也在下一个 tick 执行一次 | 关掉的话，毒在第一秒什么也不做 |
| **Period Inhibition Policy**（周期抑制策略） | 周期大于 0 | **Never Reset**（从不重置） | 效果从被抑制中恢复时，周期怎么办。见[被抑制的效果](#被抑制的效果) | |

### 挂着还是执行

| | 持续、没有周期 | 持续、有周期 |
| --- | --- | --- |
| 它的修饰器 | 效果在身上期间叠在当前值上；随效果一起撤掉 | 从不挂着。每个周期像即时效果那样改基础值 |
| `es:armor` **Add (Base)**（加·基础） 10 | 持续期间 +10，之后恢复 | 每个周期给基础值 +10，永久保留 |
| `es:damage` **Add (Base)** 1 | 什么也没有（见[修饰器与数值](./modifiers.md#常用做法)） | 每个周期 1 点伤害 |
| 它的公式（**Executions**（执行计算）） | 从不运行：公式只在效果执行时运行 | 每个周期运行 |
| 周期在哪里运行 | | 只在服务端。跳动从不预测 |

## 计时怎么走

两个计时都在服务端倒数，一次一个游戏 tick；客户端的副本从服务端开始计时的那一刻算起，所以增益在各处同时结束。每个 tick 里先算周期，再算持续时间。

下面的 `my_poison`：**Has Duration** 4.5，**Period**（周期）1，**Execute On Application** 开。

| 时间 | 发生什么 |
| --- | --- |
| 0 秒 | 挂上，立刻跳一次（**Execute On Application**） |
| 1 秒、2 秒、3 秒、4 秒 | 各跳一次 |
| 4.5 秒 | 持续时间用完；效果撤掉。一共五跳 |

恰好在持续时间用完那一刻到期的一跳仍然会跳，然后效果才撤掉。所以持续时间是周期的整数倍时，跳的次数比秒数多一次：5 秒、周期一秒、**Execute On Application** 开，会跳六次（0 秒到 5 秒）。内置的 `es:poison`（6 秒）跳七次，`es:burning`（4 秒）跳五次。`my_poison` 的 4.5 秒在 5 秒那一跳之前就停了：五次。

一个又长又慢的 tick 不会吞掉跳数：在它里面到期的每个周期都会执行。

### 被抑制的效果

**Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签）组件不再满足时，效果就被抑制（[效果组件](./components.md#应用-维持此效果所需的标签)）。被抑制期间它的修饰器、标签和阻止都不起作用，但两个计时都照走：一个十秒的增益被抑制了四秒，恢复时还剩六秒。被抑制期间到期的周期什么也不做。

| **Period Inhibition Policy** | 恢复时 |
| --- | --- |
| **Never Reset**（默认） | 跳动按原来的节奏继续 |
| **Reset Period**（重置周期） | 下一跳在恢复后整整一个周期 |
| **Execute and Reset Period**（执行并重置周期） | 在下一个游戏 tick 跳一次，然后再过整整一个周期 |

## 堆叠

**Stacking** 分组（折叠）决定同一个效果的第二次应用会怎样。**Stack**（堆叠方式）不是 **None**（无）时，它的各行才出现。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Stack** | **None** | **None**：每次应用都是单独的一个效果，有自己的计时；两次毒就跳两份。**Aggregate by Source**（按来源聚合）：每个应用方一份堆叠；两个弓箭手分别给目标下毒。**Aggregate by Target**（按目标聚合）：每个身体一份堆叠，不管是谁应用的 |
| **Stack Limit**（堆叠上限） | 0 | 最多几层。0：不限 |
| **On New Stack (Duration)**（新堆叠时·持续时间） | **Refresh on Successful Application**（成功应用时刷新） | **Refresh on Successful Application**：计时重新开始。**Never Refresh**（从不刷新）：在第一次应用本该结束的时候结束。**Extend Duration**（延长持续时间）：新一次应用的持续时间加到剩余时间上，最多到 **Max Duration Magnitude** |
| **On New Stack (Period)**（新堆叠时·周期） | **Reset on Successful Application**（成功应用时重置） | **Reset on Successful Application**：周期重新开始；开了 **Execute On Application** 的话，在下一个 tick 执行。**Never Reset**：保持原来的节奏 |
| **On Expiry**（到期时） | **Clear Entire Stack**（清除整个堆叠） | 计时用完时。**Clear Entire Stack**：全部撤掉。**Remove Single Stack and Refresh Duration**（移除一层堆叠并刷新持续时间）：掉一层，计时重新开始，于是层数一层一层地衰减。**Refresh Duration**（刷新持续时间）：计时重新开始，什么也不掉，于是一直持续到被什么移除为止 |
| **Stacks Scale Modifiers**（堆叠数缩放修饰器） | 开 | 开：一行 −2 护甲叠三层就是 −6，周期的一跳也狠三倍。关：层数只是个计数，这一行仍是 −2 |
| **Overflow**（溢出，折叠） | | 超过上限的应用怎么办。见[溢出](#溢出) |

::: warning 用 Reset on Successful Application，却没开 Execute On Application
每新叠一层，周期就重新开始。重新应用得比周期还快，效果就一次也不会跳。保持 **Execute On Application** 开着，或者选 **Never Reset**。
:::

### 新叠一层时会怎样

1. 层数变成旧的层数加上这次应用的层数（一层，除非应用方设了更多），不超过 **Stack Limit**。
2. 效果现在由最新的这次应用构成：它的等级、它的参数、它的应用方。最后由你叠上的燃烧，算你的。
3. 计时按 **On New Stack (Duration)** 走；周期按 **On New Stack (Period)** 走。
4. 按新的层数重新计算修饰器。
5. 效果的提示再播放一次，除非打开了 **Suppress Stacking Cues**（堆叠时不重播提示，见 [Gameplay 提示](../cues.md#从效果)）。
6. 应用时起作用的组件（击退、取消技能、附加效果）再起一次作用：叠一层也是一次应用。

### 层数怎么放大一行

打开 **Stacks Scale Modifiers** 时，一层值 `m` 的一行，`n` 层时值：

| **Operation**（运算） | `n` 层 | `m` 叠 3 层 |
| --- | --- | --- |
| **Add (Base)**、**Add (Final)**（加·最终） | `m × n` | 2 → 6 |
| **Multiply (Additive)**（乘·叠加）、**Divide (Additive)**（除·叠加） | `1 + (m − 1) × n` | 1.2 → 1.6 |
| **Multiply (Compound)**（乘·复合） | `m` 的 `n` 次方 | 1.2 → 1.728 |
| **Override**（覆盖） | `m`，不管层数多少 | 0 → 0 |

公式的结果（**Executions**）不管这一行怎么设都会乘以层数，除非公式自己声明已经处理过层数：见[执行计算](./calculations.md#你自己的计算)。

### 溢出

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Overflow Effects**（溢出效果） | 空 | 每当一次应用会让堆叠超过上限时（上限五层时的第六下），就应用这些效果，每个都拿到那次应用的参数。不管那次应用随后有没有被拒绝，它们都会触发 |
| **Deny Overflow Application**（拒绝溢出应用） | 关 | 关：到了上限，应用仍然挂上，按 **On New Stack (Duration)** 刷新计时，层数保持在上限。开：到了上限就被拒绝，什么也不改；没到上限时，只挂上放得下的那几层 |
| **Clear Stack On Overflow**（溢出时清空堆叠） | 关 | 只在开了 **Deny Overflow Application** 时显示：溢出的那次应用同时把整个堆叠撤掉 |

## 常用做法

| 你想要 | **Stack** | 其他行 |
| --- | --- | --- |
| 最多叠三层的毒 | **Aggregate by Target** | **Stack Limit** 3（`my_poison`，见下） |
| 再给一次就重新开始；永远不超过一份 | **Aggregate by Target** | **Stack Limit** 1，**On New Stack (Period)** **Never Reset**。内置的眩晕、中毒和燃烧就是这样做的 |
| 每个攻击者的流血各跳各的 | **Aggregate by Source** | |
| 算在最后应用它的人头上 | **Aggregate by Target** | **Stack Limit** 1：堆叠采用最新的那次应用，包括应用方 |
| 层数一层一层地掉 | **Aggregate by Target** | **On Expiry** **Remove Single Stack and Refresh Duration** |
| 每次命中加时间，最多二十秒 | **Aggregate by Target** | **Stack Limit** 1，**On New Stack (Duration)** **Extend Duration**，**Max Duration Magnitude** 20 |
| 叠到五层就爆发 | **Aggregate by Target** | **Stack Limit** 5，**Overflow Effects** 填你的爆发效果，**Deny Overflow Application** 开，**Clear Stack On Overflow** 开 |
| 只计数、不变强的标记 | **Aggregate by Target** | **Stacks Scale Modifiers** 关；用 **Get Active Gameplay Effect Stack Count**（获取生效 Gameplay 效果的堆叠层数）读层数（[在脚本里应用效果](./applying.md#读取和修改生效的效果)） |
| 每次应用都各自独立 | **None** | |
| 你自己的冷却效果 | **None** | 冷却永远不要堆叠：不同技能的冷却会合并成一份，只留下最新那个的标签和时间 |

### 照内置效果的做法

标准效果用的是几种固定的形态。做同类效果时，照着对应的那种做，这样你的效果和旁边的内置效果表现一致。

| 形态 | **Duration** | **Duration Magnitude** | 周期 | **Stack** | 内置效果 |
| --- | --- | --- | --- | --- | --- |
| 再给一次就重新开始的状态 | **Has Duration** | **Parameter** `data.duration`，带 **Default**（默认值） | 无 | **Aggregate by Target**，**Stack Limit** 1，**On New Stack (Period)** **Never Reset**，其余保持默认 | 各种控制、`es:invulnerable`、`es:super_armor`、`es:cc_immune`、`es:guard_broken`、`es:poise_broken` |
| 会重新开始的持续伤害 | **Has Duration** | **Parameter** `data.duration`，带 **Default** | 1 秒，**Execute On Application** 开 | 同上，再加一个 **Damage Type**（伤害类型）组件（[效果组件](./components.md#伤害类型)） | `es:burning`、`es:poison` |
| 每用一次一份 | **Has Duration** | **Parameter** `data.duration`，带 **Default** | 无 | **None** | `es:cooldown`、`es:timed_state` |
| 常驻的回复 | **Infinite** | | 0.25 秒，**Execute On Application** 关 | **Aggregate by Target**，**Stack Limit** 1 | `es:stamina_regen`、`es:mana_regen`、`es:poise_regen` |
| 时长由属性决定的暂停 | **Has Duration** | **Attribute Based**（基于属性），读目标的延迟属性 | 无 | 同各种状态 | `es:stamina_regen_pause`、`es:mana_regen_pause`、`es:poise_regen_pause` |
| 抛起飞多久就持续多久 | **Has Duration** | **Custom Calculation**（自定义计算）`es:knockup_flight_time` | 无 | 同各种状态 | `es:knockup` |

它们每一个连同数值都列在[内置效果与公式](../built-ins/effects.md)里。

## 例子：毒刃

`my_attack` 的每一刀还会让砍中的东西中毒：4.5 秒内每秒 1 点伤害，最多叠三层。

<figure><img src="/assets/entitystudio/gameplay/poison-effect.webp" alt="打开的 my_poison，Timing 和 Stacking 都展开着：Duration 为 Has Duration，Duration Magnitude 为 Scalable Float 4.5，Max Duration Magnitude 0，Period (seconds) 1，Execute On Application 开，Period Inhibition Policy 为 Never Reset；Stack 为 Aggregate by Target，Stack Limit 3，Refresh on Successful Application，Reset on Successful Application，Clear Entire Stack，Stacks Scale Modifiers 开"><figcaption><code>my_poison</code> 的 <b>Timing</b> 和 <b>Stacking</b>：4.5 秒，从挂上那一刻起每秒跳一次，按目标堆叠到 3 层，三个策略保持默认。</figcaption></figure>

1. **Resources**（资源）→ **Gameplay Abilities**（技能系统）→ **Gameplay Effect**（Gameplay 效果）→ **Add a New Resource**（添加新资源），命名为 `my_poison`。打开它。
2. **Timing**：**Duration** 选 **Has Duration**。**Duration Magnitude** 保持 **Scalable Float**，把它的 **Magnitude** 设成 4.5。**Period (seconds)** 设成 1。**Execute On Application** 保持开着。
3. **Modifiers**（修饰器）→ **+**：**Attribute**（属性）`es:damage`，**Operation** **Add (Base)**，**Magnitude** 1。
4. **Stacking**：**Stack** 选 **Aggregate by Target**，**Stack Limit** 3。其余不动。
5. **Components**（组件）→ **+**：新的一行是 **Grant Tags to Target Actor**（向目标 Actor 授予标签）；把它的 **Tags**（标签）设成 `state.poisoned`。再点 **+**，**Kind**（类型）选 **Tags This Effect Has (Asset Tags)**（此效果拥有的标签·资产标签），**Tags** 填 `effect.debuff`、`effect.damage.poison` 和 `effect.remove_on_death`。见[效果组件](./components.md)。
6. **Save**（保存）。
7. 打开 `my_attack`。在把 `my_damage` 应用到命中目标的那个节点后面，从 **Ability**（技能）文件夹再加一个 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果）：**Target Data**（目标数据）接同一个目标数据，**Effect**（效果）选 `my_poison`。**Save**。

| 为什么 | |
| --- | --- |
| 4.5 秒，不是 5 秒 | 五跳，在 0 秒到 4 秒。5 秒的话，用完那一刻到期的那一跳也会跳：六跳。见[计时怎么走](#计时怎么走) |
| `es:damage`，不是 `es:health` | 真正的受伤：身体闪红、发出受伤的声音，并且知道是谁伤了它。改 `es:health` 的一行只会设置生命值 |
| 不加 **Damage Type** | 每一跳都按你自己的攻击来算，所以目标的护甲会像减免刀伤一样减免它：1 点经过僵尸的 2 点护甲是 0.94。要穿透护甲，就像 `es:poison` 那样加一个 **Damage Type** 组件，填 `es:poison`（[效果组件](./components.md#伤害类型)） |
| **Aggregate by Target**，**Stack Limit** 3 | 三刀造成一个三层的效果，而不是三份毒；第四刀让它保持在三层，并让计时重新开始 |
| **Execute On Application** 配默认的 **Reset on Successful Application** | 每新叠一层，就在下一个 tick 按新的层数跳一次 |
| `state.poisoned` | 中毒身体的标准标签，也就是 `es:poison` 给的那个：所有问身体是否中毒的规则（技能的标签要求、修饰器的 **Only When**（仅当）、解药）都能同时认出你的和内置的。在原版生物身上，这个标签记在 ES 为它保存的记录里，只有 ES 的效果看得到 |
| `effect.debuff`、`effect.damage.poison`、`effect.remove_on_death` | 用标准的话说明这个效果是什么：内置的 `es:cleanse` 移除所有 `effect.debuff`，免疫毒的效果挡掉 `effect.damage.poison`，死亡会撤掉 `effect.remove_on_death`。`es:poison` 带的也是这三个 |
| **Ability** 文件夹的应用节点 | 它接受目标数据，能作用到僵尸。**Effects**（效果）文件夹的 **Apply Gameplay Effect To Entity**（对实体应用 Gameplay 效果）就不行：见[在脚本里应用效果](./applying.md) |

### 试一试

生存模式，夜里，面前一只僵尸：

| 操作 | 看到 |
| --- | --- |
| 砍一刀 | 刀的命中和第一跳同时发生；之后还有四跳，间隔一秒，每跳扣 0.94（1 点经过僵尸的 2 点护甲）并闪红 |
| 快速连砍三刀 | 每一刀都立刻跳一次，伤害等于当时的层数（1、2、3；经过僵尸护甲后是 0.94、1.92、2.94），第三刀之后的每一跳都是 3（2.94） |
| `/es effect apply @s my_poison` | 它咬你五口。**F3+E** 在 **Effects** 下显示它：`my_poison  2.65s left of 4.50s  tick in 0.15s`，下面一行是 `grants state.poisoned`。应用三次：`my_poison ×3` |

僵尸只有 20 点生命，三刀加上之后的跳伤，你还没看清它就死了。想看 3 层的跳伤持续下去，给它多一点血：

```
/summon minecraft:zombie ~ ~ ~3 {NoAI:1b,Health:60f,attributes:[{id:"minecraft:generic.max_health",base:60d}]}
```

僵尸身上没有毒雾，也没有其他提示：没有技能系统的身体不会为身上的效果播放提示。见[例子：每跳冒一团毒雾](../cues.md#例子：每咬一口冒一下)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/poison.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/poison.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/poison.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/poison.en.vtt" srclang="en" label="English">
</video>
<figcaption>两只没有 AI、显示血条的僵尸。左边那只砍一刀：5.904 和一跳 0.94 同时扣（血条上是 13.2），之后每秒一跳，降到 9.4（9.396）。60 点生命的那只快砍三刀：每刀 5.904，伴随 0.94、1.92 和 2.94 的跳伤，之后每秒 2.94，降到 24.7（24.728）。</figcaption>
</figure>

## 坑

| 现象 | 原因 |
| --- | --- |
| 跳的次数比持续的秒数多一次 | 持续时间是周期的整数倍：用完那一刻到期的一跳仍会跳。减去半个周期就少一跳 |
| 一跳的伤害比那一行的数小 | 目标的护甲减免了它：效果没有 **Damage Type**，或者填的类型会被护甲减免 |
| 毒在第一秒什么也不做 | **Execute On Application** 关着 |
| 快速重复应用的效果从来不跳 | **On New Stack (Period)** 是 **Reset on Successful Application**，而 **Execute On Application** 关着 |
| 想要重新开始，结果两次应用叠成了两倍效果 | **Stack** 是 **None**：每次应用都是单独的效果。用 **Aggregate by Target** 加 **Stack Limit** 1 |
| 效果永远不撤掉 | **On Expiry** 是 **Refresh Duration**，或者 **Duration** 是 **Infinite** |
| 效果一挂上就结束 | 它的 **Duration Magnitude** 读了一个没人传的参数 |
| 持续效果上的伤害什么也不做 | 它没有 **Period**：元属性需要周期。编辑器会给这一行标上 `Changes nothing: a meta attribute`（不起作用：这是元属性） |
| 客户端上，中毒身体的跳数看着不对 | 周期在服务端运行；看 **F3+E** 或 `/es debugger`，它们读的是服务端 |
