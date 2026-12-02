# 效果

**Gameplay Effect**（Gameplay 效果）是发生在身体上、能事先写清楚的任何事：一次剑击、一次中毒、十秒的护甲、一次眩晕、一段冷却、挥一下要花的体力。改变身体的属性只有这一条路；身体得到标签、技能被阻止、被推开，通常也是靠它。这一节先讲效果是什么，再讲它由什么组成、持续多久、还能做什么、伤害背后的公式，以及脚本怎么把效果放到身体上。

| 页面 | 内容 |
| --- | --- |
| [修饰器与数值](./modifiers.md) | **Modifiers**（修饰器）的各行、六种运算、数值的四种算法，以及应用方传进来的参数 |
| [持续时间、周期与堆叠](./duration-and-stacking.md) | **Timing**（时间）和 **Stacking**（堆叠）：持续多久、多久一次、第二次应用会怎样。毒刃的例子 |
| [效果组件](./components.md) | 除了数值，效果还能带的十五种规则：标签、免疫、解除、概率、击退、伤害类型…… |
| [执行计算](./calculations.md) | **Executions**（执行计算）：内置的伤害公式，以及你自己的公式 |
| [在脚本里应用效果](./applying.md) | 什么地方用哪个节点、规格、移除和读取效果、事件，以及对没有技能系统的身体能做到什么 |

自己做效果之前，先看看 ES 自带的 29 个（[内置效果与公式](../built-ins/effects.md)），以及它们该怎么搭配使用（[使用标准](../built-ins/recommended-usage.md)）。

## 效果是什么

效果是一个**模板**。资产写的是该发生什么：持续多久、哪些属性改多少、身体持有哪些标签、哪些技能被阻止或打断。应用它，就是按这个模板，为某一个身体、在某一刻、由某一个应用方复制出一份，再把这一份放到身体上。即时效果做完就结束，什么也不留下；持续效果作为**生效的效果**留在身体上，直到时间用完或被什么移除。

同一个资产可以被任何人应用任意多次，应用到任意多个身体上：一个 `es:stun` 就够游戏里所有的眩晕用。

### 效果、属性和标签

身体上有三样东西一起工作。效果是动手的那一方；属性和标签是它作用的对象，也是其他一切读取的东西。

```mermaid
flowchart LR
    E["效果"] --> A["属性"]
    E --> T["标签"]
    E --> B["阻止技能"]
    T --> R["技能、AI、效果据此判断"]
    A --> R
```

| 部分 | 是什么 | 效果对它做什么 | 例子 |
| --- | --- | --- | --- |
| [属性](../attributes.md) | 身体的数值 | 通过 **Modifiers** 和 **Executions** 改变它们 | `es:damage` 6 是一次 6 点的打击，之后再由身体的护甲减免；`es:armor` +10，持续十秒 |
| [标签](../tags.md) | 标明身体此刻状态的名字 | 效果在身上期间把标签给身体（**Grant Tags to Target Actor**（向目标 Actor 授予标签））；自己也带着说明它是什么的标签（资产标签） | `es:stun` 给 `state.cc.stunned`，它自己是一个 `effect.debuff` |
| [技能](../abilities/index.md) | 身体能做的事 | 按标签阻止或打断技能，也能授予新技能 | `es:stun` 阻止所有带 `ability.attack` 标签的技能 |

规则针对的是标签，不是效果。技能写的是「持有 `state.cc` 时不行」，而不是「`es:stun` 在身上时不行」；净化移除的是「所有 `effect.debuff`」，而不是一张效果清单。所以一个新的眩晕，不管是你做的还是别的模组做的，只要用的是标准标签，现有的每个免疫都能挡住它，现有的每个净化都能移除它。这就是为什么推荐从内置效果和标准标签名入手：见[使用标准](../built-ins/recommended-usage.md)。

### 一次应用：规格

真正落到身体上的是一个**规格**：效果资产，加上这一次应用的全部信息。

| 规格的组成 | 由谁设 | 用途 |
| --- | --- | --- |
| 效果 | 应用方 | 做什么 |
| 等级 | 应用方（默认 1） | 随等级增长的数值 |
| 来源 | 应用方：谁、哪个技能、哪次命中 | 「随攻击方的攻击力缩放」、击杀归属、读取命中的公式 |
| 参数 | 应用方，每个挂在一个 `data.*` 标签下 | 效果留给应用方去填的数 |
| 附加的标签 | 应用方 | 这一次应用额外给出的标签，或额外算作的标签 |

**Parameters**（参数）让一个资产能用在很多地方。数值设成 **Magnitude From**（数值来源）**Parameter**（来自参数）的效果，从规格里读这个数：这一击传 `data.damage` 3，那一击传 8；这次眩晕传 `data.duration` 0.5，那次传 2。内置效果全都这样读数值，每个都有没人传时用的默认值（不带 `data.duration` 的眩晕持续一秒）。每个效果只拿到给它自己的数；效果编辑器的 **Parameters It Reads**（读的参数）列出它要哪些。各行和标准名称见[参数](./modifiers.md#参数)，在脚本里构建规格见[先构建规格](./applying.md#先构建规格)。

凡是指定要应用某个效果的地方（攻击窗口、连招招式的 **Start Effects**（开始时效果，见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md)）、技能的 **Cost**（消耗）、技能集的 **Effects**（效果）），那一行都有一个 **Parameters** 列表，正是为此准备的。

## 三种效果

效果最上面的 **Duration**（持续时间）一行决定它是哪一种，也决定它的 **Modifiers** 怎么作用于属性的两个数：基础值和当前值（见[属性与属性集](../attributes.md)）。

| **Duration** | 它的修饰器做什么 | 持续 | 典型用途 | 内置例子 |
| --- | --- | --- | --- | --- |
| **Instant**（即时，默认） | 把属性的**基础值**改一次。身体上什么也不留 | 一瞬间 | 一次打击（`my_damage`）、一瓶药水、一次资源花费 | `es:damage`、`es:healing`、`es:stamina_cost`、`es:knockback`、`es:cleanse` |
| **Has Duration**（有持续时间） | 效果在身上期间叠在**当前值**上，随效果一起撤掉。基础值始终不变 | **Duration Magnitude**（持续时间数值）秒 | 十秒的护甲、一次眩晕 | `es:stun`、`es:cooldown`、`es:invulnerable` |
| **Infinite**（无限） | 和 Has Duration 一样 | 直到被什么撤掉 | 被动加成（`my_more_hearts`） | 只配合周期出现：各种回复 |

设了 **Period**（周期）的持续效果（**Has Duration** 或 **Infinite**）是**周期**效果，工作方式不同：它的修饰器根本不挂着，而是每个周期像即时效果那样改一次基础值，一遍又一遍。这就是持续伤害（`my_poison`、`es:poison`、`es:burning`）或回复（`es:stamina_regen`：**Infinite**，周期 0.25 秒）。见[持续时间、周期与堆叠](./duration-and-stacking.md)。

| 种类 | 一句话 |
| --- | --- |
| 即时 | 发生一次，什么也不留 |
| 持续 | 在身上期间一直挂着某些东西（数值、标签、阻止） |
| 周期 | 在身上期间每个周期再发生一次 |

| | 例子 | 种类 | 它的修饰器 |
| --- | --- | --- | --- |
| 一次打击 | `my_damage`（[第一个技能](../first-ability.md#_4-做出伤害)） | **Instant** | `es:damage` **Add (Base)**（加·基础） 6 |
| 永远不摔伤 | `my_no_fall`（[原版生命值与伤害](../vanilla-health-and-damage.md#例子：不受摔落伤害)） | **Infinite** | `es:vanilla_fall_damage` **Override**（覆盖） 0 |
| 多十颗心 | `my_more_hearts`（[属性与属性集](../attributes.md#例子：多十颗心)） | **Infinite** | `es:max_health` **Add (Base)** 20 |
| 毒刃 | `my_poison`（[持续时间、周期与堆叠](./duration-and-stacking.md#例子：毒刃)） | **Has Duration** 4.5 秒，**Period** 1 秒 | `es:damage` **Add (Base)** 1，每秒一次 |

::: info 没有「设置属性」节点
脚本只能通过应用效果来改属性。读属性的节点在[属性与属性集](../attributes.md#在脚本里)；应用效果的节点在[在脚本里应用效果](./applying.md)。
:::

## 效果挂上时会发生什么

```mermaid
flowchart LR
    A["应用"] --> I["免疫"]
    I --> C["组件放行"]
    C --> X["即时：执行"]
    C --> S["持续：叠上或新建"]
    S --> W["正常或被抑制"]
    X --> D["已应用"]
    W --> D
```

| 步骤 | 发生什么 | 在这里能拦下它的 |
| --- | --- | --- |
| 免疫 | 身体上每个未被抑制、带 **Immunity to Other Effects**（免疫其他效果）组件的效果，都会被问一次要不要挡掉这个效果 | 一个免疫。身体的 **On Gameplay Effect Blocked By Immunity**（Gameplay 效果被免疫阻挡时）会运行 |
| 组件放行 | 每个组件都可以拒绝：**Require Tags to Apply/Continue This Effect**（应用/维持此效果所需的标签）检查身体的标签，**Chance To Apply This Effect**（此效果的应用概率）掷骰子，**Knock Up Target**（击飞目标）拒绝抛不起来的身体 | 其中任何一个 |
| 即时：执行 | 即时效果改基础值、运行公式、播放提示，然后就结束了。身体上什么也不留 | |
| 持续：叠上或新建 | 会堆叠的持续效果，如果身上已经有一份，就叠到那一份上（见[堆叠](./duration-and-stacking.md#堆叠)）；否则作为新的生效效果挂上 | 已到上限、又拒绝溢出的堆叠 |
| 正常或被抑制 | 挂上时是正常状态：它的修饰器、标签和阻止开始起作用。如果身体不满足它的 **Require (Ongoing)**（需要·持续中）标签，它就以被抑制的状态挂上：在身上、照样倒计时，但什么也不做，直到标签允许为止 | |
| 已应用 | 每个「应用时」起作用的组件运行（击退、取消技能、移除其他效果、附加效果），然后是身体的 **On Gameplay Effect Applied To Self**（Gameplay 效果应用到自身时） | |

## 做一个

<figure><img src="/assets/entitystudio/gameplay/effect-editor.webp" alt="新效果 my_effect 在自己的标签页里打开，所有分组都折叠着，编号 1 到 7：Parameters It Reads、Timing、Modifiers、Stacking、Gameplay Cues、Components、Executions；顶部框出了 Save 和状态 Saved"><figcaption>标签页里的新效果，所有分组都折叠着：编号对应下面的<a href="#七个分组">七个分组</a>。顶部框出的是 <b>Save</b> 和状态。</figcaption></figure>

1. **Resources**（资源）→ **Gameplay Abilities**（技能系统）→ **Gameplay Effect**，选你自己的文件夹。
2. 在空白处右键 → **Add a New Resource**（添加新资源）。右键新资产 → **Rename**（重命名）。名字就是效果的 id：`my_damage.es_effect.nbt` 就是 `my_damage`。
3. 双击它。它在单独的标签页里打开，和输入动作一样。
4. 设好各行，然后 **Save**（保存）。

| 标签页的部分 | |
| --- | --- |
| **Save** | 写入资产。按下之前，改动只存在于这个标签页里，状态显示 **Unsaved changes**（有未保存的更改） |
| 状态 | **Saved**（已保存）、**Unsaved changes** 或 **Read-only (built-in)**（只读·内置） |
| **Create Editable Copy**（创建可编辑副本） | 只在内置效果上有：问你要一个能写入的文件夹和一个名字，把副本放进去，并在单独的标签页里打开副本，可以直接编辑 |

内置效果（`es:damage`、`es:stun`、`es:poison`……）在同一页的 **registered** 文件夹里，以只读方式打开。你自己的同名文件不会替换内置效果：复制一份，起个自己的名字，然后用副本。见[从内置的开始](../built-ins/index.md#以内置资产为起点)和[内置效果与公式](../built-ins/effects.md)。

### 七个分组

| # | 分组 | 一开始展开 | 内容 | 页面 |
| --- | --- | --- | --- | --- |
| 1 | **Parameters It Reads** | 是 | 不用编辑：一份读数，列出这个效果希望应用方传入的每个数、在哪里读、没人传时值多少 | [参数](./modifiers.md#参数) |
| 2 | **Timing** | 是 | **Duration**，以及它下面的持续时间、周期和它们的各行 | [持续时间、周期与堆叠](./duration-and-stacking.md) |
| 3 | **Modifiers** | 是 | 它改的每个属性一行 | [修饰器与数值](./modifiers.md) |
| 4 | **Stacking** | 否 | 第二次应用会怎样 | [堆叠](./duration-and-stacking.md#堆叠) |
| 5 | **Gameplay Cues**（Gameplay 提示） | 否 | 效果挂上、每跳一次和撤掉时播放哪些提示标签 | [Gameplay 提示](../cues.md#从效果) |
| 6 | **Components**（组件） | 否 | 所有不是数值的规则 | [效果组件](./components.md) |
| 7 | **Executions** | 否 | 在修饰器之后运行的公式 | [执行计算](./calculations.md) |

只填了一半的行（没有 **Attribute**（属性）的修饰器、既没有公式也没有效果的执行计算、没有标签的提示行）在保存效果时会被丢掉。

## 谁能应用效果

属性归服务端管，所以应用效果也归服务端。

| 应用节点在哪里运行 | 结果 |
| --- | --- |
| 服务端 | 应用 |
| 在技能里，在发起这个技能的玩家的客户端上 | 作为预测立刻应用，对象是玩家自己的身体或带技能系统的目标；服务端那次运行才真正应用。见[技能](../abilities/index.md) |
| 客户端上的其他任何地方（**Input Action**（输入动作）入口、客户端的 **Tick**（每 tick）） | 什么也不发生。日志会说一次（`… ran on a client outside a prediction window and did nothing`） |

即使在预测的技能里，也有三件事只归服务端：周期效果的每一跳、公式（**Executions**），以及应用到没有技能系统的身体（比如原版僵尸）上的任何东西。服务端不认可的预测会被撤回。

## 下一步

从[修饰器与数值](./modifiers.md)开始：其他页面上的每个数，都是按那里讲的方式算出来的。
