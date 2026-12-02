# 效果组件

效果除了改数值以外做的一切，都是组件：它给的标签、它要求的条件、它让身体免疫什么、它解除什么、它阻止的技能、它给的推力、它造成的伤害类型。这一页讲怎么添加组件、全部十五种组件及其每一行，以及 `my_damage` 上的击退。

## 添加一个

**Components**（组件，折叠）→ **+** 添加一行。它的第一行是 **Kind**（类型），一个列出十五种组件的下拉框；新行一开始是 **Grant Tags to Target Actor**（向目标 Actor 授予标签）。**Kind** 下面只显示这一种组件会读的行。切换类型时，为旧类型填的内容会保留，以防你再切回去；另一种类型的行只是不使用。

一个效果可以带任意多个组件，同一种带好几个也行。它们按列表显示的顺序起作用；拖动一行可以调整顺序。

<figure><img src="/assets/entitystudio/gameplay/component-kinds.webp" alt="效果的 Components 分组里新加了一行，它的 Kind 列表展开着，列出十五种组件，从 Grant Tags to Target Actor 到 Damage Type"><figcaption><b>Components</b> → <b>+</b>，以及新行的 <b>Kind</b> 列表。列表一次显示五项，可以滚动；这里画出了完整的列表。</figcaption></figure>

## 十五种组件

| **Kind** | 各行 | 作用 | 何时 |
| --- | --- | --- | --- |
| [Grant Tags to Target Actor](#向目标-actor-授予标签) | **Tags**（标签） | 身体持有这些标签 | 未被抑制时 |
| [Tags This Effect Has (Asset Tags)](#此效果拥有的标签（资产标签）)（此效果拥有的标签·资产标签） | **Tags** | 说明这个效果是什么，供查询、解除和免疫使用 | 一直；不给任何人 |
| [Require Tags to Apply/Continue This Effect](#应用-维持此效果所需的标签)（应用/维持此效果所需的标签） | **Require (Application)**（需要·应用时）、**Block (Application)**（阻止·应用时）、**Application Query**（应用查询）、**Require (Ongoing)**（需要·持续中）、**Block (Ongoing)**（阻止·持续中）、**Ongoing Query**（持续查询）、**Remove When**（移除条件） | 只挂到标签合适的身体上；随标签变化被抑制或撤掉 | 挂上时；标签变化时 |
| [Block Abilities with Tags](#按标签阻止技能)（按标签阻止技能） | **Tags**、**Except**（除外） | 匹配的技能不能启动 | 未被抑制时 |
| [Cancel Abilities with Tags](#按标签取消技能)（按标签取消技能） | **Tags**、**Except** | 取消匹配的、正在运行的技能 | 每次应用 |
| [Immunity to Other Effects](#免疫其他效果)（免疫其他效果） | **Effect Queries**（效果查询） | 挡掉匹配的效果 | 未被抑制时 |
| [Remove Other Effects](#移除其他效果)（移除其他效果） | **Effect Queries** | 撤掉身体上匹配的效果 | 每次应用 |
| [Chance To Apply This Effect](#此效果的应用概率)（此效果的应用概率） | **Chance**（概率） | 只在一部分时候挂得上 | 挂上时 |
| [Apply Additional Effects](#应用附加效果)（应用附加效果） | **Copy Data From Original Spec**（从原始规格复制数据）、**On Application Gameplay Effects**（应用时的效果）、**On Complete Always / Normal / Prematurely**（结束时：总是 / 正常到期 / 提前移除） | 更多效果，和它一起挂上，以及在它撤掉时挂上 | 每次应用；撤掉时 |
| [Grant Gameplay Abilities](#授予-gameplay-技能)（授予 Gameplay 技能） | **Abilities Granted**（授予的技能） | 身体拥有这些技能 | 未被抑制时 |
| [Knock Back Target](#击退目标)（击退目标） | **Strength**（力度） | 把身体朝远离应用方的方向推开 | 每次应用 |
| [Knock Up Target](#击飞目标)（击飞目标） | **Height**（高度） | 把身体笔直往上抛 | 每次应用 |
| [UI Data](#ui-数据)（UI 数据） | **Text**（文本）、**Description**（描述）、**Icon**（图标） | 给增益栏显示的名字、说明和图标 | 由脚本读取 |
| [Apply Vanilla Mob Effect](#应用原版状态效果)（应用原版状态效果） | **Mob Effect**（状态效果）、**Amplifier**（效果等级） | 同时给上 Minecraft 自己的药水效果 | 未被抑制时 |
| [Damage Type](#伤害类型)（伤害类型） | **Damage Type** | 效果的伤害按哪种 Minecraft 伤害类型造成 | 每次造成伤害时 |

「未被抑制时」指效果在身上、并且没有被抑制。被抑制的效果（见 [Require Tags to Apply/Continue This Effect](#应用-维持此效果所需的标签)）以上这些一样也不持有。「每次应用」指效果每次挂上时：即时效果、持续效果，以及每新叠的一层。

就这十五种，没有别的了。模组在 Java 里写的组件不能存进效果资产，也不能在这里选：见[Java 中的标签、属性与效果](../java/effects.md#组件)。

## 组件与标准

大多数组件都要填标签，而标签正是你的效果和其他所有人的效果碰面的地方。用标准名称，围绕它们已经建好的规则就同样适用于你的效果：

| 组件 | 用 | 这样 |
| --- | --- | --- |
| **Grant Tags to Target Actor** | 标准状态：控制用 `state.cc.*`，让身体不动用 `state.movement_stopped`，`state.burning`、`state.poisoned`…… | 问这个状态的技能、AI 和其他效果都能看到你的 |
| **Tags This Effect Has (Asset Tags)** | `effect.debuff` 或 `effect.buff`，伤害类型 `effect.damage.*`，`effect.remove_on_death` | 净化、驱散、免疫和死亡都能找到它 |
| **Block Abilities with Tags**、**Cancel Abilities with Tags** | 技能分类 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry`；**Except** `ability.behavior.usable_while_cc` | 它挡住的技能和内置控制挡住的一样，并放过解控技 |
| **Require Tags to Apply/Continue This Effect** | 在你自己的控制效果上，**Block (Application)** 填 `state.cc_immune` 和 `state.super_armor` | 免控和霸体对它起作用，和对内置控制一样。霸体本身只拒绝内置控制 |

用这种方法做的一个完整控制效果见[使用标准](../built-ins/recommended-usage.md#自己的控制)；所有标准标签见[内置标签](../built-ins/tags.md)。

## 向目标 Actor 授予标签

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Tags** | 空 | 效果未被抑制期间身体持有的标签。**+** 添加一行 `new.tag`；点它来选标签 |

这是给身体一个状态的常用办法：眩晕授予 `state.cc.stunned`，所有问这个标签的东西（技能的 **Activation Blocked Tags**（激活阻止标签）、修饰器的 **Only When**（仅当））都会作出反应，而不需要知道这个眩晕的存在。效果被抑制或撤掉时，标签也随之撤掉。一个效果对每个标签只持有一次，不管它有多少层；两个独立的效果授予同一个标签，就持有两次，直到两个都没了标签才撤掉。

| 要给身体 | 授予 | ES 拿它做什么 |
| --- | --- | --- |
| 一种控制 | `state.cc` 下的标签（`state.cc.stunned`……；你自己的写成 `state.cc.<你的模组>.<名字>`） | `es:cc_immune` 挡掉任何授予这类标签的效果 |
| 不能移动 | `state.movement_stopped` | 让使用 **Character Movement**（角色移动）的身体停下自己的移动 |
| 不受伤害 | `state.invulnerable` | 每一击都被拒绝（虚空和 `/kill` 除外）；不被推、不被抛、不被削韧 |
| 不会被打得踉跄 | `state.super_armor` | 内置控制都挂不上（`es:stun`、`es:stagger`、`es:knockdown`、`es:knockup`、`es:root`、`es:silence`、`es:knockback`），**Knock Back Target**（击退目标）、**Knock Up Target**（击飞目标）、生物的攻击和箭都推不动身体（爆炸照样能）。每个效果的其余部分照样挂上，包括它的伤害和削韧 |
| 不受控制 | `state.cc_immune` | 内置控制挂不上 |
| 一种状态 | `state.burning`、`state.poisoned`、`state.guard.broken`…… | 本身什么也不做：留给你的规则去问 |
| 你自己的状态 | `state.<你的模组>.<名字>` | 什么也不做：留给你的规则去问 |

在没有技能系统的身体（原版僵尸）上，这些标签记在 ES 为这个身体保存的记录里：它身上的 ES 效果看得到它们，`state.invulnerable` 会拒绝打它的攻击，`state.super_armor` 会挡住推它的力；除此之外谁也看不到。

## 此效果拥有的标签（资产标签）

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Tags** | 空 | 效果是什么：`effect.debuff`、`effect.damage.poison`。不给任何人 |

别的规则靠资产标签找到效果，而不用叫出它的名字：

| 谁读 | 例子 |
| --- | --- |
| [Remove Other Effects](#移除其他效果) 和 [Immunity to Other Effects](#免疫其他效果) | 内置的 `es:cleanse` 移除所有带 `effect.debuff` 标签的效果 |
| 各个移除节点和 **Get Active Effects With All Tags**（获取带全部标签的生效效果） | **Remove Active Effects With Tags**（移除带标签的生效效果）`effect.debuff`。见[在脚本里应用效果](./applying.md#移除) |
| 效果事件的 **Asset Tag**（资产标签）过滤 | 只对毒响应的 **On Gameplay Effect Applied To Self**（Gameplay 效果应用到自身时） |

标准资产标签：

| 资产标签 | 放在哪 | 谁读 |
| --- | --- | --- |
| `effect.debuff` | 一切对身体不利的：控制、持续伤害、破防 | `es:cleanse` 全部移除 |
| `effect.buff` | 一切对它有利的：`es:invulnerable`、`es:super_armor`、`es:cc_immune` 都带着 | 你的驱散（**Remove Other Effects**，`any(effect.buff)`） |
| `effect.damage` | 每个伤害效果；`es:damage` 带着 | 你自己的免疫和移除 |
| `effect.damage.physical`、`.fire`、`.frost`、`.lightning`、`.poison`、`.magic` | 伤害是什么性质的；`es:burning` 带 `.fire`，`es:poison` 带 `.poison` | 免疫和减伤：免疫火焰的效果挡掉 `any(effect.damage.fire)` |
| `effect.damage.unblockable` | 格挡应该放过的伤害 | 你的格挡逻辑 |
| `effect.damage.vanilla`、`effect.healing.vanilla` | 永远不要手动加：在有技能系统的身体上，每当 **Incoming Damage Effect**（受到伤害效果）或 **Incoming Healing Effect**（受到治疗效果）为一次不是由效果或脚本造成的伤害或治疗运行时，ES 都会把它们加上（[三行设置](../vanilla-health-and-damage.md#三行设置)） | 免疫「Minecraft 做的一切」：`any(effect.damage.vanilla)` |
| `effect.healing` | 每个治疗；`es:healing` 带着 | 你自己的规则 |
| `effect.cost` | 每个消耗效果；`es:stamina_cost` 和 `es:mana_cost` 带着 | 你自己的规则 |
| `effect.cooldown` | 冷却效果；`es:cooldown` 带着 | 移除所有 `effect.cooldown`，就能一次结束所有冷却 |
| `effect.remove_on_death` | 一切不该比身体活得更久的东西；每个内置控制、燃烧、中毒和破韧都带着 | 身体死亡时 ES 会移除它，即使 **Clear On Death**（死亡时清理技能和效果）关着 |

## 应用/维持此效果所需的标签

三类要求，问的都是身上有这个效果的身体：

| 行 | 默认 | 作用 | 何时检查 |
| --- | --- | --- | --- |
| **Require (Application)** | 空 | 身体必须持有这些标签，效果才挂得上 | 一次，挂上时 |
| **Block (Application)** | 空 | 持有这些标签就挂不上 | 一次，挂上时 |
| **Application Query** | 空 | 身体还必须匹配的一个标签查询，比如 `allOf(any(state.armed), none(state.stunned))`。为空则什么也不问 | 一次，挂上时 |
| **Require (Ongoing)** | 空 | 身体必须一直持有的标签。不满足时效果**被抑制**，而不是被移除 | 每当其中某个标签到来或离开时 |
| **Block (Ongoing)** | 空 | 持有期间让效果被抑制的标签 | 每当其中某个到来或离开时 |
| **Ongoing Query** | 空 | 身体必须一直匹配的查询，否则被抑制 | 每当它涉及的某个标签到来或离开时 |
| **Remove When** | 空 | 一旦匹配就永久撤掉效果的查询 | 每当它涉及的某个标签到来或离开时 |

标签按父级匹配：**Require (Application)** 填 `state`，持有 `state.armed` 就满足。

| 被抑制（持续条件不满足） | 被移除（**Remove When** 匹配） |
| --- | --- |
| 留在身体上；计时照走；层数保留 | 没了 |
| 它的修饰器、授予的标签、阻止、药水效果和授予的技能都不起作用；周期的跳动被跳过 | 它挂着的一切都撤掉；**On Complete Prematurely**（结束时·提前移除）里的效果触发 |
| 要求再次满足时恢复（之后周期按 **Period Inhibition Policy**（周期抑制策略）走，见[被抑制的效果](./duration-and-stacking.md#被抑制的效果)） | 必须重新应用 |
| 「眩晕期间暂停」 | 「被药水治好」 |

::: warning 持续条件和 Remove When 很容易弄反
弄混了，就会得到一个再也回不来的增益，或者一个永远去不掉的增益。**F3+E** 会给被抑制的效果标上 `[dormant]`。
:::

挂上时 **Remove When** 就已经匹配的效果会被拒绝，就像应用要求没满足一样。按标签移除归服务端；客户端的副本只会被抑制和恢复。

## 按标签阻止技能

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Tags** | 空 | 效果未被抑制期间，**Asset Tags**（资产标签）匹配其中任何一个的技能（按父级：`ability.attack` 会阻止 `ability.attack.heavy`）不能启动 |
| **Except** | 空 | 带其中任何一个标签的技能照样放行。内置控制放行 `ability.behavior.usable_while_cc`，所以眩晕时仍然能用净化 |

已经在运行的不会被停下；那是下一种组件的事。阻止在玩家的客户端上也起作用，所以客户端不会启动服务端会拒绝的技能。**Except** 只管这个组件自己的阻止：另一个效果阻止同样的标签又没有这个例外，照样会挡住技能。

::: warning 没有资产标签的技能永远不会被阻止
眩晕阻止 `ability.attack`；**Asset Tags** 里没有这个标签的攻击技能，眩晕时照样能启动。见[技能编辑器](../abilities/ability-editor.md)。
:::

按标准技能分类来阻止，而不是按你自己的技能名，这样每个按标准打了标签的技能都会响应你的效果：

| 阻止或取消 | 挡住 |
| --- | --- |
| `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry` | 所有动作：内置的眩晕、硬直、击倒和击飞挡住的就是这些 |
| `ability.skill` | 只挡技能：`es:silence` 挡住的就是它 |
| `ability.block`、`ability.parry` | 防御：`es:guard_broken` 挡住的就是这些 |
| **Except** `ability.behavior.usable_while_cc` | 放过解控技，和内置控制一样 |

不要阻止整个 `ability` 根：受击反应（`ability.reaction`）和死亡技能（`ability.death`）仍然应该能运行。

## 按标签取消技能

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Tags** | 空 | 效果每次挂上时，资产标签匹配其中任何一个的正在运行的技能都会被取消 |
| **Except** | 空 | 带其中任何一个标签的正在运行的技能不受影响 |

只在服务端。它对即时效果也起作用：即时的硬直照样能打断。「眩晕时不能施法」是阻止；「眩晕会打断你正在施的法」是取消。内置控制两样都带。

## 免疫其他效果

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Effect Queries** | 空 | 这个效果未被抑制期间，任何一个查询匹配的外来效果都会被挡掉 |

它防的是别的效果，不是它自己：「十秒内免疫中毒」就是一个带这个组件、持续十秒的效果。被抑制的免疫，或者正在撤掉的免疫，什么也保护不了。被挡掉的效果会运行身体的 **On Gameplay Effect Blocked By Immunity**（Gameplay 效果被免疫阻挡时）。内置的 `es:cc_immune` 挡掉任何授予 `state.cc` 标签的效果。

### 效果查询

每一行查询有六个部分。填了的每个部分都必须匹配；留空的部分什么也不问。所有部分都为空的查询不会被保存。

| 行 | 问的是另一个效果的 |
| --- | --- |
| **Owning Tag Query**（所属标签查询） | 资产标签和它授予的标签，包括它自己的和它这次应用附加的 |
| **Effect Tag Query**（效果标签查询） | 资产标签，包括它自己的和它这次应用附加的 |
| **Source Spec Tag Query**（来源规格标签查询） | 它这次应用对自己的说明：它的资产标签，以及它从应用它的东西那里带来的标签（技能自己的 **Asset Tags**） |
| **Source Aggregate Tag Query**（来源汇总标签查询） | 应用方在应用时自己持有的标签，连同上面那些 |
| **Modifying Attribute**（修改的属性） | 它有没有修改这个属性的修饰器 |
| **Effect Definition**（效果定义） | 它是不是这个效果资产 |

四个查询用文本输入，写法是标签查询的语法（`any(…)`、`all(…)`、`none(…)`、`anyOf(…)`……；见[标签条件](../tags.md#按标签写的条件)）。例子：

| 你想要 | 查询行 |
| --- | --- |
| 所有减益 | **Effect Tag Query** `any(effect.debuff)` |
| 所有控制，不管是谁的（`es:cc_immune` 问的就是这个） | **Owning Tag Query** `any(state.cc)` |
| 所有会眩晕的 | **Owning Tag Query** `any(state.cc.stunned)` |
| 火焰伤害 | **Effect Tag Query** `any(effect.damage.fire)` |
| Minecraft 自己造成的伤害（摔落、岩浆、箭） | **Effect Tag Query** `any(effect.damage.vanilla)` |
| 所有减速的 | **Modifying Attribute** `es:move_speed` |
| 某一个特定的效果 | **Effect Definition** `my_poison` |
| 只针对来自技能的毒 | 同一行里 **Effect Tag Query** `any(effect.damage.poison)` 加上 **Source Spec Tag Query** `any(ability.skill)` |

## 移除其他效果

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Effect Queries** | 空 | 每次这个效果挂上时，身体上任何一个查询匹配的效果都会撤掉，连同它所有的层。查询的写法见[上面](#效果查询) |

解除、驱散、替换另一个姿态的姿态。它永远不会撤掉自己所在的效果，所以移除「所有姿态」的姿态会把自己留下。只在服务端。通常是 **Instant**（即时）效果：解药就是带这个组件、**Effect Tag Query** 为 `any(effect.damage.poison)` 的 `Instant` 效果。

| 你想要 | 查询行 |
| --- | --- |
| 净化（`es:cleanse` 做的事） | **Effect Tag Query** `any(effect.debuff)` |
| 驱散 | **Effect Tag Query** `any(effect.buff)` |
| 结束所有冷却 | **Effect Tag Query** `any(effect.cooldown)` |
| 解除所有控制，别的不动 | **Owning Tag Query** `any(state.cc)` |

## 此效果的应用概率

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Chance** | 1 | 0 是从不，1 是总是，0.25 是四次一次。清空输入框会变成 1 |
| **Level Curve**（等级曲线，折叠） | 没有关键帧 | 按效果等级变化的概率：打得越重，越容易眩晕 |

在效果挂上时掷骰，在身体的免疫之后、效果的任何部分生效之前：没掷中就像从没应用过一样。服务端掷骰；预测这次应用的客户端自己也掷一次，然后被服务端的结果取代。

## 应用附加效果

由这个效果带来的更多效果：顺带点燃的火焰攻击，消退时留下减速的冰冻。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Copy Data From Original Spec** | 关 | 关：**On Application Gameplay Effects** 应用的效果，按这次应用的等级和来源重新生成。开：直接由这次应用生成，包括它的参数 |
| **On Application Gameplay Effects** | 空 | 这个效果每次应用（包括叠一层）时一起应用。各行如下 |
| → **Effect**（效果） | 空 | 效果，从库里选 |
| → **Required Source Tags**（所需来源标签） | 空 | 只在应用方持有这些标签时才应用。为空：总是 |
| → **Removal Policy**（移除策略） | **Granted Effect Controls Own Lifetime**（按应用的效果自身时长） | **Granted Effect Controls Own Lifetime**：它该持续多久就持续多久。**Remove Granted Effect On End**（结束时移除应用的效果）：这个效果撤掉时，身体上所有那种效果也一起撤掉，不管是谁应用的 |
| → **Stack Count To Remove**（移除堆叠层数） | −1 | 选 **Remove Granted Effect On End** 时显示：撤掉几层。−1：全部 |
| **On Complete Always**（结束时·总是） | 空 | 这个效果撤掉时应用，不管它是怎么结束的 |
| **On Complete Normal**（结束时·正常到期） | 空 | 它自然到期时应用：「冰冻消退时，他们被减速」 |
| **On Complete Prematurely** | 空 | 它被提前撤掉、解除或移除时应用：「提前被打破的冰冻会碎裂」 |

三个 **On Complete** 列表会把这个效果的参数带给它们应用的效果，并且只在持续效果上有意义：即时效果从不撤掉。这些效果在应用这个效果的一方的资源库里查找，所以被打中的身体是原版生物时，它们照样存在。

## 授予 Gameplay 技能

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Abilities Granted** | 空 | 这个效果未被抑制期间身体拥有的技能，每个一行 |
| → **Ability**（技能） | 空 | 技能，从库里选 |
| → **Level**（等级） | 1 | 授予时的等级，以及一条按这个效果的等级变化的 **Level Curve**。向下取整到整数级 |
| → **Input ID**（输入 ID） | −1 | 它响应的输入 id，和 **Give Ability**（授予技能）的一样；−1 表示没有 |
| → **Input Tags**（输入标签） | 空 | 启动它的按键：`input.attack` 这样的输入标签，精确匹配，和技能集那一行列的一样。带着其中一个标签的输入动作被按下时，技能没在运行就启动它，在运行就告诉它「按下了」；松开时告诉它「松开了」。连招技能只听这里列出的标签的按下。为空：没有按键能这样启动它 |
| → **Removal Policy** | **Cancel Ability Immediately**（立即取消技能） | 效果被抑制或撤掉时。**Cancel Ability Immediately**：立刻拿走，正在运行就结束它。**Remove Ability On End**（结束时移除技能）：等它停止运行再拿走，所以施到一半的法能施完。**Do Nothing**（什么也不做）：永久保留 |

只在服务端，从不为预测而授予；玩家的客户端像得知其他授予一样得知这次授予。效果授予的技能可以通过 **Input Tags** 由按键启动，也可以由触发器、脚本或 **Press Input ID**（按下输入 ID）启动。在被授予的技能里，**Remove Granted By Effect**（移除授予它的效果）会撤掉这个效果。见[授予与激活](../abilities/granting-and-activation.md)。

## 击退目标

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Strength** | **Scalable Float**（可缩放浮点），**Magnitude**（数值）0.4 | 把身体朝远离应用效果一方的方向推多狠，用 Minecraft 的击退单位：0.4 是原版近战的一击。0 或更小什么也不推。[四种形式](./modifiers.md#四种形式)都可以：**Parameter**（来自参数）`data.knockback` 让每次攻击给自己的数 |

效果每挂上一次就推一次，在服务端执行。效果的伤害本身从不推人；应该推人的一击要带这个组件。身体的击退抗性和它的 `es:vanilla_knockback` 会缩放推力（[原版生命值与伤害](../vanilla-health-and-damage.md)）。持有 `state.invulnerable` 的身体，或 Minecraft 保护起来不受伤害的身体（创造模式的玩家），推不动。霸体（`state.super_armor`）的身体也推不动，但这时效果的其余部分（包括它的伤害）照样挂上。对原版生物也有效。

内置的 `es:knockback` 就是读 `data.knockback`（没传时 0.4）的这个组件：和伤害效果一起应用，不用自己做效果就能让每一击都带上推力。它还带着 **Block (Application)** `state.super_armor`、`state.invulnerable`，所以在这样的身体上它根本挂不上。

## 击飞目标

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Height** | **Scalable Float**，**Magnitude** 1.5 | 把身体笔直往上抛多高，单位格。它落回起跳的地方；在空中的时间和从那个高度落下一样长。0 或更小什么也不抛 |

效果每挂上一次就抛一次，在服务端执行。原版生物在飞行期间会借用一个 Mover（[脚本里的移动](../../movement/moves/index.md#没有-character-movement-的身体)）。霸体（`state.super_armor`）的身体不会被抛起，但效果的其余部分（包括它的伤害）照样挂上。

::: warning 抛不起来的身体上，它会拒绝整个效果
在持有 `state.invulnerable` 的身体上，或 Minecraft 保护起来不受伤害的身体（创造模式的玩家）上，效果根本挂不上：连它的伤害和标签也一样。如果其余部分无论如何都要挂上，就把击飞单独放在一个效果里。
:::

## UI 数据

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Text** | 空 | 效果的名字：一个语言键，或者普通文本 |
| **Description** | 空 | 它做什么，写法同上 |
| **Icon** | 空 | 一张纹理，以资源路径表示 |

ES 自己哪里都不显示这些。它们是给你自己的增益栏用的：**Get Gameplay Effect UI Data**（获取 Gameplay 效果 UI 数据）读取它们，这样 HUD 就能为身体上的任何效果显示正确的名字和图标（[在脚本里应用效果](./applying.md#读取和修改生效的效果)）。

## 应用原版状态效果

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Mob Effect** | 空 | Minecraft 的状态效果，原版的或别的模组的：一个搜索框，按名字或 id（`minecraft:glowing`、`minecraft:slowness`）搜所有已注册的 |
| **Amplifier** | 0 | 它的等级，和 Minecraft 一样从 0 数起（0 是缓慢 I）。0 到 255 |

持续效果在未被抑制期间给上这个状态效果，时长就是它剩下的时间，**Infinite**（无限）的效果则永久给上；在它被抑制或撤掉时收回。于是粒子、牛奶和别的模组的检查都和它保持一致。多个效果给同一个状态效果时，身体持有其中最高的等级，直到最后一个放手为止。**Instant** 效果只能给即时的状态效果（瞬间治疗），给不了任何持续的。对原版生物也有效。

## 伤害类型

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Damage Type** | 空 | 这个效果的伤害按哪种 Minecraft 伤害类型造成，周期效果的每一跳也算：手动输入一个已注册的 id，比如 `minecraft:magic` 或 `es:burning` |

伤害类型自己的标签决定 Minecraft 怎么处理这一击：护甲减不减免它（`minecraft:bypasses_armor`）、抗火能不能拒绝它（`minecraft:is_fire`）、死亡消息。应用方仍然是攻击者，击杀和生物的仇恨都算在它头上。

| **Damage Type** | 效果的伤害 |
| --- | --- |
| 空 | 按应用方自己那种攻击造成：玩家的或生物的，会被护甲减免。两者都不是时（身体给自己挂的效果，或者没人应用的效果），用 `es:generic`，同样会被护甲减免 |
| `minecraft:magic` | 穿透护甲 |
| `es:poison` | 穿透护甲；`es:poison` 每一跳用的就是它 |
| `es:burning` | 穿透护甲，而且抗火会拒绝它；`es:burning` 每一跳用的就是它 |

没注册的 id 当作空处理，日志说一次。不管是什么类型，效果的伤害都从不推人；一击还要经过的其他一切，见[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)。

## 例子：每一击都带击退

[第一个技能](../first-ability.md)里的 `my_damage` 只会伤人：僵尸在原地闪红。给它加一下推力。

1. 打开 `my_damage`。
2. **Components** → **+** → **Kind** 选 **Knock Back Target**。**Strength** 保持 **Scalable Float**，**Magnitude** 0.4。
3. **Save**（保存）。

砍一只僵尸：它被朝远离你的方向推开大约两格，和原版剑砍的推力一样。改动从下一刀起生效，不用 `/es reload`。这里要用一只没有 `NoAI` 的僵尸：没有 AI 的生物完全不会被推动。

| 为什么 | |
| --- | --- |
| 放在 `my_damage` 上，而不是单独的效果上 | 每次造成这个伤害的命中都会推，不管是谁应用的 |
| 0.4 | 原版近战的一击。0.8 推得远一倍 |
| 不用 **Knock Up Target** | 它在抛不起来的身体上会拒绝整个效果，连伤害一起 |
| 霸体 | 霸体的身体会吃下这一刀的伤害，但不会被推开。标准的推法（伤害旁边再应用一个 `es:knockback`）也是这样：见[击退与击飞](../built-ins/recommended-usage.md#击退与击飞) |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/knockback.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/knockback.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/knockback.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/knockback.en.vtt" srclang="en" label="English">
</video>
<figcaption>对一只僵尸砍两次同样的一刀（它的行走速度设成了 0，所以每一刀把它留在哪儿它就待在哪儿）：<code>my_damage</code> 还是原样时，它闪红、原地不动；加上 <b>Knock Back Target</b> 并保存后，它被推回大约两格。</figcaption>
</figure>

## 坑

| 现象 | 原因 |
| --- | --- |
| 效果从来挂不上 | **Require (Application)** 不满足；**Remove When** 已经匹配；**Chance** 为 0；身体上有免疫；**Knock Up Target** 放在了抛不起来的身体上 |
| 增益不起作用了，却还在列表里 | 它被抑制了：**Require (Ongoing)** 或 **Block (Ongoing)**。**F3+E** 会把它标成 `[dormant]` |
| 眩晕挡不住某个技能 | 那个技能没有匹配的 **Asset Tags**，或者带着 **Except** 里的标签 |
| 解除什么也没移除 | 它的查询问错了东西：资产标签要用 **Effect Tag Query** 问，授予的标签要用 **Owning Tag Query** 问 |
| 效果被抑制后，授予的标签、阻止或技能还留着 | 不会留着：效果被抑制时它们就撤掉了。检查是不是另一个效果也持有同样的东西 |
| 授予的技能没法用按键启动 | 它那一行的 **Input Tags** 为空，或者填的标签没有任何输入动作带着（精确匹配） |
| `es:cleanse` 移除不了你的减益 | 它没有 `effect.debuff` 资产标签 |
| 你的控制挂到了持有 `state.cc_immune` 的身体上 | 这个标签本身只挡住会问它的效果：加上 **Block (Application)** `state.cc_immune`。（`es:cc_immune` 自己还会挡掉任何授予 `state.cc` 标签的效果，所以把你的控制标签授予在 `state.cc` 下面） |
| 你的控制挂到了霸体的身体上 | 霸体本身只拒绝内置控制：给你的控制加上 **Block (Application)** `state.super_armor` |
| 带你的效果的一击无视护甲，或者被抗火拒绝 | 它的 **Damage Type** 填了一种穿透护甲的类型，或者一种火焰类型。为空时按应用方自己的攻击造成 |
| 你的减益留在了尸体上 | 它没有 `effect.remove_on_death` 资产标签，而 **Clear On Death** 关着 |
