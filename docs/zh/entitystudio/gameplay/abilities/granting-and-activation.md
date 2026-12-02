# 授予与激活

技能在被**授予**给一个身体之前什么都不做；授予之后，在有东西**启动**它之前也什么都不做。这一页讲给身体技能的每种方式（**Ability System**（技能系统）组件的行、**Ability Sets**（技能集）、效果、脚本），启动技能的每种方式（来自输入动作的输入标签、输入 ID、触发器、脚本、命令），启动前检查什么，以及 Gameplay 事件。例子把 `my_attack` 挪进一个技能集 `my_kit`。

```mermaid
flowchart LR
    R["Abilities 行或技能集"] --> G["身体上的授予"]
    K["带输入标签的按键"] --> S["启动"]
    T["触发器"] --> S
    N["脚本或命令"] --> S
    G --> S
    S --> C["逐项检查"]
    C --> E["图表运行"]
```

## 授予的方式

| 方式 | 在哪 | 什么时候授予 | 什么时候收回 |
| --- | --- | --- | --- |
| **Ability System** 的 **Abilities**（技能）行 | 预制体上的这个组件 | 身体加载时，等级 1 | 随身体一起 |
| **Ability System** 的 **Ability Sets** 里的一个 **Ability Set** | 一个许多预制体共用的资产，带着随它一起的效果 | 身体加载时，等级 1 | 随身体一起 |
| 带 **Grant Gameplay Abilities**（授予 Gameplay 技能）组件的效果 | 效果，见[效果组件](../effects/components.md)。每行有自己的 **Input ID**（输入 ID）和 **Input Tags**（输入标签），和授予行一样：按键只能通过它们启动技能 | 效果在身上期间 | 按它的移除策略 |
| 脚本里的 **Give Ability**（授予技能） | 任何脚本，在服务端 | 节点运行时 | **Clear Ability**（清除技能） |
| `/es ability grant <targets> <ability>` | 聊天栏 | 立刻，用于测试 | 不能用命令收回 |

授予只由服务端进行；玩家的游戏会得知它自己身体上的授予。脚本在玩家的游戏里运行 **Give Ability**，什么都不做。

### Ability System 的行

**Ability System** 组件（Add Component（添加组件）→ **Gameplay** → **Ability System**）有两行与技能有关。两者都是不能调整顺序的列表。

| 行 | 每一项 | 作用 |
| --- | --- | --- |
| **Abilities** | 一个 **Grant**（授予）：**Ability**（技能）、**Input ID**、**Input Tags** | 身体加载时授予这个技能 |
| **Ability Sets** | 一个 **Ability Set** 资产 | 授予这个集里的每一行，然后应用它的效果 |

| **Grant** 的行 | 默认 | 作用 |
| --- | --- | --- |
| **Ability** | 空 | 授予的 **Gameplay Ability**（Gameplay 技能） |
| **Input ID** | -1 | **Press Input ID**（按下输入 ID）和 **Release Input ID**（松开输入 ID）用来指名的数字，-1 到 255。-1 表示没有。没有哪个按键会自己按下一个输入 ID |
| **Input Tags** | 空 | 启动它的输入标签，比如 `input.attack`：带着其中一个标签的输入动作被按下时，启动这个技能。见[输入标签](#输入标签) |

同一个技能写在两行里，就是两份授予。每份各自启动，所以同时绑到两份上的一个键会启动它两次。

### 技能集

**Ability Set** 是一组一起走的授予和效果：一个角色的全套本事、一把武器的招式。资源面板 → **Gameplay Abilities**（技能系统）→ **Ability Set**；它在自己的标签页里打开，带 **Save**（保存）。

| 行 | 每一项 | 作用 |
| --- | --- | --- |
| **Abilities** | 一个 **Grant**，同上 | 按这个顺序授予，每个都是等级 1。几行可以共用一个输入：按下它，会启动其中每一个没在运行的 |
| **Effects**（效果） | 一个 **Effect**（效果）、它的 **This effect reads:**（这个效果读的参数：）一行（效果不读任何参数时没有这一行）和它的 **Parameters**（参数） | 在技能之后应用到身体上，等级 1，随集一起移除。比如回复效果 `es:stamina_regen`、一个被动、一条应该一直成立的规则。即时效果只发生一次，不会被收回 |

**Ability System** 自己没有放效果的行：身体应该一直带着的东西，放进技能集的 **Effects**。

### 在脚本里

这些节点在节点菜单的 **Abilities** 文件夹里。它们只在服务端起作用；在玩家的游戏里会被跳过。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Give Ability** | **Ability Class**（技能类）、**Level**（等级）、**Input ID**（-1） | 授予技能。返回这份授予的句柄，没授予时为 0 |
| **Give Ability And Activate Once**（授予技能并激活一次） | 同上 | 授予、启动，并在那次运行结束时收回授予：一张卷轴、一座神龛的祝福。如果现在启动不了，就根本不授予。**Local Only**（仅本地）的技能会被拒绝 |
| **Clear Ability** | **Handle**（句柄） | 收回授予。还在进行的运行会被结束，而不是取消 |
| **Clear All Abilities**（清除所有技能） | | 身体上的每份授予 |
| **Clear All Abilities With Input ID**（清除所有带输入 ID 的技能） | **Input ID** | 带这个输入 ID 的每份授予 |

## 例子：把 `my_attack` 挪进技能集

[第一个技能](../first-ability.md)把 `my_attack` 授予在 **Ability System** 自己的 **Abilities** 行上。本章接下来会给 `my_character` 更多技能，以及一些它应该一直带着的效果，所以把它们都放进一个集 `my_kit`。

<figure><img src="/assets/entitystudio/gameplay/ability-set.webp" alt="my_kit 在自己的标签页里打开，已保存：Abilities 有一个 Grant 行，Ability 为 my_attack，Input ID 为 -1，Input Tags 为 input.attack；Effects 有一行，Effect 为 my_no_fall，Parameters 列表为空"><figcaption>第 4 步之后的 <code>my_kit</code>：一份授予和一个效果。<code>my_no_fall</code> 不读参数，所以它下面没有列出参数的那一行，<b>Parameters</b> 也一直是空的。</figcaption></figure>

1. 资源面板 → **Gameplay Abilities** → **Ability Set**，你的文件夹 → 在空白处右键 → **Add a New Resource**（添加新资源），重命名为 `my_kit`，双击它。
2. **Abilities** → **+**。在新的 **Grant** 里：**Ability** 选 `my_attack`，**Input Tags** 填 `input.attack`。**Input ID** 保持 -1。
3. **Effects** → **+**。**Effect** 选 `my_no_fall`，它来自[例子：不受摔落伤害](../vanilla-health-and-damage.md#例子：不受摔落伤害)。它不读参数，所以 **Parameters** 保持为空。
4. **Save**。
5. 打开 `my_character`，选中根对象，在它的 **Ability System** 里：**Ability Sets** → **+** → `my_kit`。然后在 **Abilities** 里删掉 `my_attack` 那一行。保存预制体，在世界里运行 `/es reload`。

| 为什么 | |
| --- | --- |
| 用集，而不是加更多组件行 | 身体应该一直带着的效果只能放进集里。一个集还能被多个预制体共用，改一处就行 |
| `my_no_fall` 放进 **Effects** | 身体一加载它就在，不用 `/es effect apply` |
| 删掉旧的行 | 两个都留着，就是 `my_attack` 的两份授予：左键一点会同时开始两次运行，`/es ability list @s` 也会列出它两次 |

在世界里，第三人称下左键照样挥砍，**F3 + E** 从你加载起就在 **Effects** 下列出 `my_no_fall`（有它时摔下来不掉血；要看它起作用，以 **Skin** 方式穿上 `my_character`，见[例子：不受摔落伤害](../vanilla-health-and-damage.md#例子：不受摔落伤害)）。`/es ability list @s` 只列出 `my_attack` 一次，用它的短名：`my_attack (LOCAL_PREDICTED - CLIENT_OR_SERVER)`。<!-- check: verify in game what two grants of my_attack on one key look like (the second run's Play Montage And Wait, Stop All Montages on, should cut the first run's swing short before its Hit, so one swing and one hit show) -->

[消耗与冷却](./costs-and-cooldowns.md#例子-1：花体力的挥砍)会往 `my_kit` 里加上 `es:stamina_regen` 和一个闪避。

## 启动的方式

| 方式 | 由什么启动 | 典型用途 |
| --- | --- | --- |
| [输入标签](#输入标签) | 带着这个标签的输入动作在玩家的游戏里开始触发 | 玩家按下的一切。推荐 |
| [输入 ID](#输入-id) | 脚本里的 **Press Input ID** | 由你自己的脚本处理的按键 |
| [触发器](#触发器) | 一个 Gameplay 事件，或者身体获得一个标签 | 反应：死亡、受击反应、「眩晕期间」 |
| [按名字或标签](#在脚本里按名字或标签启动) | **Try Activate Ability By Class**（按类尝试激活技能）、**Try Activate Abilities By Tag**（按标签尝试激活技能）、**Try Activate Ability**（尝试激活技能） | AI、由脚本决定时机 |
| 连招图 | 它的招式接收的按键 | 一个技能上的一串招式，见[连招](../combos/index.md) |
| `/es ability activate <targets> <ability>` | 聊天栏 | 测试。连招技能会被拒绝，并有一行说明它要从按键开始：见[连招](../combos/index.md#怎样挂在技能上) |

不管怎样启动，技能都在它的 **Net Execution Policy**（网络执行策略）说的地方运行，见[在哪运行：Net Execution Policy](./index.md#在哪运行：net-execution-policy)。在服务端启动时，玩家身体上的 **Local Predicted**（本地预测）技能会交给那个玩家的游戏去运行。

### 输入标签

输入章里的按键就是这样传到技能的。**Input Action**（输入动作）有一行 **Input Tags**（见[输入标签](../../movement/input/input-actions.md#input-tags)）；授予也有 **Input Tags**。两边有同一个标签时，按键就启动这个技能。

```mermaid
flowchart LR
    K["左键"] --> X["输入上下文 my_combat"]
    X --> A["动作 es_attack"]
    A --> T["标签 input.attack"]
    T --> S["技能系统"]
    S --> G["带 input.attack 的授予"]
    G --> M["my_attack 启动"]
```

| 步骤 | 在哪 | 发生什么 |
| --- | --- | --- |
| 动作开始触发 | 玩家的游戏 | 同一帧里，它的标签在玩家操控的那个身体的技能系统上按下 |
| **Input Tags** 里正好有这个标签的授予 | 玩家的游戏 | 没在运行：启动它。**Local Predicted** 的技能立刻在玩家的游戏里运行；**Server Initiated**（服务端发起）或 **Server Only**（仅服务端）的会向服务端请求。已经在运行：它会得知这次按下（**Wait Input Press**（等待输入按下）能听到），不会开始新的运行，不管它的 **Instancing Policy**（实例化策略）是什么 |
| 动作停止触发 | 玩家的游戏 | 标签松开：正在运行的授予会得知（**Wait Input Release**（等待输入松开）能听到）。松开从不启动任何东西 |

| 规则 | |
| --- | --- |
| 必须完全匹配 | `input.attack.heavy` 不会启动 `input.attack` 上的授予，反过来也不会 |
| `state.ability_input_blocked` | 身体持有它时，按下既不启动也不通知任何东西。松开仍然会告诉正在运行的授予，这样不会有东西一直等着一个已经松开的键 |
| `input.confirm` 和 `input.cancel` | 有东西在等确认或取消时（**Wait Confirm Cancel**（等待确认或取消）、瞄准 Actor），它们交给那个东西，而不是启动技能 |
| 没有玩家时 | AI 或脚本用 **Press Input Tag**（按下输入标签）和 **Release Input Tag**（松开输入标签）按下一个标签；**Is Input Tag Held**（输入标签是否按着）问它是否按着 |
| 两个动作，一个标签 | 两者按下的是同一个标签；最后一个停下时，它才松开 |

八个内置战斗动作已经带着各自的标签：**Attack**（攻击，`es_attack`）`input.attack`、**Heavy Attack**（重攻击）`input.attack.heavy`、**Skill**（技能）`input.skill`、**Dodge**（闪避）`input.dodge`、**Block**（格挡）`input.block`、**Interact**（交互）`input.interact`、**Confirm**（确认）`input.confirm`、**Cancel**（取消）`input.cancel`。默认都没有绑到按键上：在你自己的上下文里绑定它们，就像[例子：第三人称下的左键](../../movement/input/input-contexts.md#例子：第三人称下的左键)里 `my_combat` 把左键绑到 **Attack** 那样。或者给你自己的动作加一个标签，就像[例子 2：有冷却的闪避](./costs-and-cooldowns.md#例子-2：有冷却的闪避)里闪避对 `my_dash` 做的那样。

### 输入 ID

授予的 **Input ID** 是一个数字。没有按键会按下它：脚本用这个数字调用 **Press Input ID** 和 **Release Input ID**，带这个 id 的每份授予就会被启动或得到通知，和输入标签一样。除非你自己的脚本已经在处理这个键，否则用输入标签。

### 触发器

有 **Ability Triggers**（技能触发器）行的技能，会在某一行指名的事情发生时自己启动。不需要任何东西知道这个技能存在：授予它就够了。

| **Trigger Source**（触发来源） | 什么时候启动 | 由什么结束 | 标签 |
| --- | --- | --- | --- |
| **Gameplay Event**（Gameplay 事件，默认） | 带 **Trigger Tag**（触发标签）的 Gameplay 事件发给身体时 | 它自己的图表 | 连同它之下的标签一起匹配：事件 `event.hit.critical` 会启动由 `event.hit` 触发的技能 |
| **Owned Tag Added**（获得标签时） | 身体获得这个标签时 | 它自己的图表：失去标签不会结束它 | |
| **Owned Tag Present**（拥有标签期间） | 身体获得这个标签时 | 身体失去这个标签时被取消 | |

| 在图表里 | |
| --- | --- |
| 入口 | 图表里有 **Event Activate Ability From Event**（事件从事件激活技能）时用它，带着 **Event Data**（事件数据）；否则用 **Event Activate Ability**（事件激活技能） |
| 事件 | **Get Triggering Event Data**（获取触发事件数据）。标签触发器会交出一个以这个标签命名的事件，发起者和目标都是这个身体，**Event Magnitude**（事件数值）是这个标签的计数 |
| 最后的决定权 | 先于一切问 **Should Ability Respond To Event**（技能是否响应事件）入口，见[入口与应答](./ability-graph.md#入口与应答) |

::: warning 触发器在哪触发，取决于 Net Execution Policy
**Local Predicted** 或 **Local Only** 的技能，只会在操控身体的那一端被它的触发器启动：对玩家来说，是他自己的游戏。**Server Initiated** 和 **Server Only** 的只在服务端。所以只由服务端发出的事件（比如 `event.death` 或 `event.kill`）永远不会启动玩家身体上的 **Local Predicted** 技能：把那个技能设成 **Server Initiated** 或 **Server Only**。
:::

### 在脚本里按名字或标签启动

在节点菜单的 **Abilities** 文件夹里，任何脚本都能用。

| 节点 | 引脚 | 启动 |
| --- | --- | --- |
| **Try Activate Ability By Class** | **Ability To Activate**（要激活的技能）、**Allow Remote Activation**（允许远程激活，开） | 那个技能的授予。被授予了两次的身体，启动第一份授予 |
| **Try Activate Abilities By Tag** | **Gameplay Tag Container**（Gameplay 标签容器）、**Allow Remote Activation**（开） | 每份 **Asset Tags**（资产标签）带着所有这些标签、并且标签要求此刻满足的授予：`ability.attack` 会启动当前能启动的攻击 |
| **Try Activate Ability** | **Handle**、**Allow Remote Activation**（开） | **Give Ability** 返回的那份授予 |

每个节点都返回它是否启动了，或者是否已经发给了运行它的那一端。**Allow Remote Activation** 关掉时，在另一端运行的技能会被拒绝，而不是发过去。按名字启动会跳过 **Source**（来源）和 **Target**（目标）标签那几行，那些只有事件才会填。

## 启动前检查什么

图表运行之前，按这个顺序逐项检查。第一个不通过的就拒绝启动，图表里什么都不运行。

| # | 检查 | 什么时候拒绝 | 调试器里的说法 |
| --- | --- | --- | --- |
| 1 | 技能系统 | 它被关掉了 | `its ability system is switched off` |
| 2 | 副本 | 这是另一个玩家那边的身体副本，它从不运行技能 | `not this copy's to run` |
| 3 | **Net Security Policy**（网络安全策略） | 玩家的游戏发来请求，而策略拒绝这样做 | `only the server runs it` |
| 4 | 被抑制 | **Set User Ability Activation Inhibited**（设置用户技能激活被抑制）是开着的 | `the user's ability activation is inhibited` |
| 5 | 死亡 | 身体持有 `state.dead`，而技能没有 `ability.death` 标签 | `the body is dead` |
| 6 | 冷却 | 身体持有它的某个冷却标签 | `on cooldown` |
| 7 | 消耗 | 它付不起某个消耗 | `cannot afford the cost` |
| 8 | 标签 | 按这个顺序：它的 **Asset Tags** 被某个正在运行的技能或某个效果阻止；身体持有 **Activation Blocked Tags**（激活阻止标签）里的标签；事件的来源或目标持有被阻止的标签；缺少某个所需标签 | `blocked by another ability`、`blocked by an effect`、`tag requirements not met`…… |
| 9 | 输入 | 它的 **Input ID** 被封锁了 | `its input is blocked` |
| 10 | 可被打断窗口 | 它要取消的东西不在允许它的可被打断窗口里，见[取消与缓冲](../combos/cancels-and-buffering.md) | `what it would cancel is outside the windows that let it` |
| 11 | **Can Activate Ability**（技能能否激活） | 图表自己的 **Can Activate Ability** 入口回答 false | `its Can Activate Ability said no` |

| 另外 | |
| --- | --- |
| 由事件启动 | 在所有这些之前，先问 **Should Ability Respond To Event** |
| **Instanced Per Actor**（按 Actor 实例化），已经在运行 | 检查之后被拒绝，除非 **Retrigger Instanced Ability**（重新触发实例化技能）开着：那样会结束正在运行的那个，然后重新开始。这里说的是由触发器、脚本或命令启动：对正在运行的授予按键不算启动，见[输入标签](#输入标签) |
| 在玩家的身体上 | 玩家的游戏先检查，然后服务端用它知道的情况再检查一遍。服务端拒绝会撤销玩家的那次运行 |

想知道技能为什么不启动，对这个身体打开 `/es debugger`：它的 **Abilities** 列表会给出每个现在不能启动的技能的第一个原因。见[调试玩法框架](../debugging.md#_4-技能)。

## Gameplay 事件

**Gameplay 事件**是发给身体的一条消息：一个说明发生了什么的标签，以及相关的数据。它会启动由它的标签触发的技能，并唤醒正在等它的 **Wait Gameplay Event**（等待 Gameplay 事件）任务。

| **Event Data** 字段 | 存放 |
| --- | --- |
| **Event Tag**（事件标签） | 发生了什么 |
| **Instigator**（发起者） | 谁引起的 |
| **Target** | 发生在谁身上 |
| **Event Magnitude** | 一个数：多重、多远、多少 |
| **Instigator Tags**（发起者标签） | 起因是什么：一次攻击自己的标签 |
| **Target Tags**（目标标签） | 事件发生在其身上的一方当时持有什么 |
| **Context Handle**（上下文句柄） | 它从哪来，包括那次命中 |
| **Target Data**（目标数据） | 谁、在哪 |
| **Optional Object**（可选对象）、**Optional Object 2**（可选对象 2） | 发送者想交过去的任何其他东西 |

用 **Make Gameplay Event Data**（构建 Gameplay 事件数据）构建一个，用 **Break Gameplay Event Data**（拆分 Gameplay 事件数据）读一个。

| 发送 | |
| --- | --- |
| **Send Gameplay Event To Actor**（向 Actor 发送 Gameplay 事件；节点菜单 → **Abilities**） | **Actor**（未连线时：这个脚本的身体）、**Event Tag**、**Payload**（载荷）。任何脚本都能用。没有技能系统的身体什么都听不到，日志会说一次 |
| **Send Gameplay Event**（发送 Gameplay 事件） | 技能自己的节点：发给技能所在的身体。一个技能就是这样启动自己身体上另一个技能的 |
| 空的 **Instigator** 或 **Target** | 会被填上：发起者填发送者的身体，目标填收到事件的身体 |
| 顺序 | 先启动事件触发的技能，再通知正在等待的任务 |

| ES 自己发出的事件 | 发给 | 什么时候 |
| --- | --- | --- |
| `event.death` | 死去的身体，如果它有技能系统 | 它死亡时。**Instigator** 是击杀者，**Event Magnitude** 是致命一击的伤害 |
| `event.kill` | 击杀者，如果它有技能系统 | 它杀死了另一个身体，不管对方有没有技能系统：原版僵尸也算。**Target** 是死去的身体，**Event Magnitude** 是致命一击的伤害 |
| `event.poise.broken` | 这个身体 | 它的韧性被打破时 |

这些都在服务端发出。没有技能系统的身体死亡时（比如原版僵尸），它自己没有 `event.death`，但击杀者照样会收到 `event.kill`，不管杀死它的是一击还是效果造成的伤害。`event.hit.taken` 和其他 `event.hit.*` 标签只由写了它们的攻击窗口发出，在战斗一章讲。

## 坑

指定的标签之下的子标签算不算数，各处不同：**Input Tags** 不算，**Gameplay Event** 触发器算，**Wait Gameplay Event** 默认不算。见[标签上的条件](../tags.md#按标签写的条件)里的警告。

| 现象 | 原因 |
| --- | --- |
| 按键没反应 | 没有哪份授予正好带这个输入标签；动作没带标签；绑定这个键的上下文没生效（`my_combat` 只在第三人称下生效）；身体持有 `state.ability_input_blocked`；或者某项检查拒绝了它，看调试器 |
| `/es ability list` 列出技能两次 | 它被授予了两次：**Abilities** 行上一次、集里一次，或者在两个集里：按一下会启动两份授予 |
| 触发的技能在玩家身上从不启动 | 它是 **Local Predicted**，而事件只在服务端发出；或者这个标签是玩家的游戏永远看不到的 |
| **Give Ability** 什么都不做 | 它在玩家的游戏里运行了：授予归服务端管 |
| 死亡技能从不启动 | 它没有 `ability.death` 标签（死了的身体不启动别的技能），或者它在玩家身上是 **Local Predicted** |
