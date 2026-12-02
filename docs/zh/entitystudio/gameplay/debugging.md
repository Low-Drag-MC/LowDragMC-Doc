# 调试玩法框架

游戏运行时，怎么看一个身体的 **Ability System**（技能系统）里有什么：它的属性以及正在改变属性的东西，它身上的效果以及还剩多久，它的技能以及某个技能为什么启动不了，它的标签。然后是读取和修改这些东西的命令、日志里的提示，以及一张常见现象表。调试器本身见[调试器](../editor/debugger.md)。

## 去哪里看

| 工具 | 显示 | 用于 |
| --- | --- | --- |
| **F3 + E** | 屏幕左侧卡片上技能系统的那几行，你自己的和准星对着的身体的 | 玩的时候看一眼 |
| `/es debugger`，或仿真时的 **Runtime**（运行时） | 同样的内容，在调试器的 **Ability System** 标签页里 | 在游戏旁边盯着一个身体仔细看 |
| `/es attr <targets>` | 每个身体一行聊天消息：属性、技能、效果、标签 | 快速列一下，可以一次列好几个身体 |
| `/es tags <targets>` | 它带的标签，按层分 | 查标签条件为什么通过或不通过 |
| `/es ability …`、`/es effect …` | 列表，以及授予、启动、取消、应用和移除的作弊命令 | 不连任何线就试一个技能或效果 |
| 游戏日志 | 以 `[es]` 开头的行 | 填的名字不存在，或节点用在了不起作用的地方 |

**F3 + E** 和调试器显示的是**服务端**的读数，每秒刷新五次。它们需要单人世界或管理员权限；没有的话，这一部分显示 `the server will not say: debugging needs a singleplayer world or operator permission`。

## F3 + E

按住 **F3** 再按 **E**。你自己这个身体（`You: …`）和准星对着的身体（`Looking at: …`）都会出现卡片：每个身体的 **Ability System** 那几行在左边的卡片上，移动在右边的卡片上。再按一次隐藏。F3 调试界面打开时不画，隐藏界面（**F1**）时也不画。

<figure><img src="/assets/entitystudio/gameplay/gas-f3e.webp" alt="穿着 my_character、开着 F3 + E，/es effect apply @s my_poison 之后片刻：左边的卡片 You: Dev，先是 Player Input、Input Context、Controller 和 Script 几行，然后是 Ability System — body › Root：Attributes 从 es:armor 到 es:vanilla_shield，其中 es:health 18、es:stamina 30，es:vanilla_fall_damage 下面是 override 0 ← my_no_fall；Effects 有 my_no_fall、es:stamina_regen tick in 0.25s、my_poison 2.65s left of 4.50s tick in 0.15s，下面是 grants state.poisoned 和 es:damage add_base 1；Abilities 有 my_combo [input.attack] [input.attack.heavy] 和 my_dodge [input.dodge]；Tags 有 cue.hit、mover.is_on_ground 和 state.poisoned (from effects)"><figcaption><code>/es effect apply @s my_poison</code> 之后片刻的左边卡片：挨了两跳之后 <code>es:health 18</code>，<code>my_poison  2.65s left of 4.50s  tick in 0.15s</code> 以及它授予和修改的东西，还有它给的标签（<code>state.poisoned</code>，以及它的提示给的 <code>cue.hit</code>）。</figcaption></figure>

这些行和下面调试器里的一样。

## 打开调试器

1. `/es debugger`，或者[仿真](../editor/simulation.md)时的 **Runtime** 标签。
2. 把你的身体一路展开到带 **Ability System** 的那个对象（在 `my_character` 上是根对象）。
3. 双击 **Ability System**。

<figure><img src="/assets/entitystudio/gameplay/gas-debugger-swing.webp" alt="调试器窗口：Hierarchy 展开到 body · my_character、Root，选中 Ability System；它的标签页，服务端读数：Attributes 里 es:stamina 26；Effects 里 es:stamina_regen 为 dormant，es:stamina_regen_pause 0.80s left of 1s，授予 state.regen_paused.stamina；Abilities：my_combo ▶ running [input.attack] [input.attack.heavy]，下面一行任务 Combo: Light1 @ 0.20；my_dodge [input.dodge]；Tags 有 mover.is_on_ground 和 state.regen_paused.stamina (from effects)"><figcaption>点一下：<code>my_combo  ▶ running</code>，下面是它在等的连招 <code>Combo: Light1 @ 0.20</code>，也就是服务端上这一刀挥出了五分之一秒；扣完消耗后 <code>es:stamina 26</code>，<b>Effects</b>（效果）里回复暂停着。</figcaption></figure>

<figure><img src="/assets/entitystudio/gameplay/gas-debugger-poison.webp" alt="/es effect apply @s my_poison 之后的同一个标签页：es:health 19；Effects 里 my_poison 3.60s left of 4.50s tick in 0.10s，grants state.poisoned，es:damage add_base 1；Abilities 里 my_combo 和 my_dodge 空闲；Tags 有 cue.hit、mover.is_on_ground、state.poisoned (from effects)"><figcaption><code>/es effect apply @s my_poison</code> 之后：<code>my_poison  3.60s left of 4.50s  tick in 0.10s</code>，下面是它的几行，挨了第一跳之后 <code>es:health 19</code>。持续的修饰器，比如 <code>override 0 ← my_no_fall</code>，显示在它们的属性下面。</figcaption></figure>

## 技能系统这一部分

最多六块，每块只在有内容时才出现。有 **Ability System** 但上面什么都没有的身体显示 `an ability system with nothing on it`。

| 颜色 | 意思 |
| --- | --- |
| 黄色 | 标题 |
| 白色 | 普通的值 |
| 浅蓝 | 有东西在作用于它：不在基础值的属性、正在运行的技能 |
| 灰色 | 不活跃：被抑制的效果、空闲技能启动不了的原因、条目下面的那些行 |
| 紫色 | `[server only]`，见[它显示不了什么](#它显示不了什么) |
| 红色 | 要注意：作弊、不为 0 的元属性、输入被挡住的技能、被阻止的标签 |

### 1. 作弊

任何一个[作弊命令](#作弊)开着时，用红色显示 `Cheats on the server:  cooldowns ignored  costs ignored  ability scale ×0.50`。它排在最前面，因为它会改变下面所有内容的含义。

### 2. 属性

| 行 | 意思 |
| --- | --- |
| `es:health  17` | 属性和它的当前值 |
| `es:max_health  40  (base 20)` | 当前值和基础值不同：有东西在作用于它（浅蓝）。基础值是即时效果留下的值；当前值是基础值经过所有修饰器之后的值 |
| `      add_base 20  ← my_more_hearts` | 它下面是每个修饰器，以及修饰器来自哪个效果。运算是 `add_base`、`multiply_additive`、`divide_additive`、`multiply_compound`、`add_final`、`override` 之一 |
| `← (no active effect)` | 修饰器的效果已经没了（红色）：出问题了 |
| `es:damage  6  [meta]` | 元属性。只在不为 0 时显示，而两次伤害之间它应该是 0 |
| `es:vanilla_armor  1  [server only]` | 不发给玩家客户端的属性：`es:vanilla_*` 调节项，除了 `es:vanilla_hurt_sound` |

整数就显示整数，否则显示两位小数：`es:stamina  25.50`。

### 3. 效果

标题说明谁有这份列表的副本，由 **Ability System** 的 **Replication Mode**（复制模式）决定：

| 标题 | 复制模式 |
| --- | --- |
| `Effects` | **Full**（完整）：每个玩家的客户端都有这份列表 |
| `Effects  [server and owner]` | **Mixed**（混合）：服务端和这个身体所属的玩家 |
| `Effects  [server only]` | **Minimal**（最小） |

| 部分 | 意思 |
| --- | --- |
| `my_poison` | 效果 |
| ` ×2` | 堆叠层数，多于一层时显示 |
| `  2.50s left of 4.50s` | 持续时间还剩多少。**Infinite**（无限）的效果目前显示 `0s left of 0s`（本来应该显示 `forever`）：它并不是快到期了 |
| `  tick in 0.50s` | 距离下一次周期 tick 的时间，有 **Period**（周期）的效果才显示 |
| `  level 2` | 它的等级，不是 1 时显示 |
| `  [dormant]` | 被抑制：它的条件不满足。这一行变灰 |
| `      grants state.poisoned` | 它下面是它给出的标签 |
| `      es:damage  add_base 1` | 它下面是它的每个修饰器 |

### 4. 技能

标题是 `Abilities  [server only]`。每个授予的技能一行：

| 部分 | 意思 |
| --- | --- |
| `my_attack` | 技能 |
| `  level 2` | 它的等级，不是 1 时显示 |
| `  ▶ running` / `▶ running ×2` | 正在运行；`×2` 表示同时运行两次（**Instanced Per Execution**（按执行实例化）的技能被触发器、脚本或命令再次启动；对正在运行的授予按键不会再启动） |
| `  — its input is blocked` | 身体带着 `state.ability_input_blocked`（红色） |
| `  — on cooldown` | 它没在运行，而这是它现在启动不了的第一个原因（灰色）。见下表 |
| `  cooldown 1.40/2s` | 冷却：剩余 / 总共。永不结束的冷却显示 `cooldown forever` |
| `  [input 3, held]` | 用 **Input ID**（输入 ID）3 授予，而且这个 id 正按着 |
| `  [input.attack]` | 用 **Input Tags**（输入标签）授予：它响应的每个输入标签 |
| `  ← my_buff` | 由这个效果授予 |
| `      run 1`、`      run 2` | 运行不止一次的技能下面，每次运行一行。只运行一次时没有单独的行：它的任务直接跟在技能下面 |
| `        PlayMontageAndWait. MontageToPlay: …  (Currently Playing): …` | 每次运行下面，是它在等的每个任务，按任务自己的描述显示：`WaitDelay. Time: 2.00. TimeLeft: 0.85`。连招技能的运行在等它的连招：`Combo: Light2 @ 0.14 → Light3`，见[观察连招](./combos/multiplayer-and-debugging.md#观察连招) |

| 原因 | 意思 |
| --- | --- |
| `on cooldown` | 带着它的冷却标签 |
| `cannot afford the cost` | **Cost**（消耗）或 **Additional Costs**（额外消耗）的效果付不起 |
| `blocked by another ability` | 某个正在运行的技能的 **Block Abilities With Tag**（阻止带标签的技能）匹配它的 **Asset Tags**（资产标签） |
| `blocked by an effect` | 某个效果的 **Block Abilities with Tags**（按标签阻止技能）匹配它们：比如眩晕 |
| `tag requirements not met` | 带着 **Activation Blocked Tags**（激活阻止标签）里的标签，或者缺少 **Activation Required Tags**（激活所需标签）里的标签 |
| `the body is dead` | 带着 `state.dead`，而技能没有标 `ability.death` |
| `its Can Activate Ability said no` | 它的图表里 **Can Activate Ability**（技能能否激活）回答了 false |
| `what it would cancel is outside the windows that let it` | 它的 **Cancel Abilities With Tag**（取消带标签的技能）会结束正在播放身体蒙太奇的那个技能，而那个蒙太奇的 **Interruptible Window**（可被打断窗口）此刻不允许它插进来。开了 **Buffer When Outside a Window**（窗口外被挡住时缓冲），这次按键会改为等待一个窗口。见[取消与缓冲](./combos/cancels-and-buffering.md) |
| `the user's ability activation is inhibited` | 有脚本调用了 **Set User Ability Activation Inhibited**（设置用户技能激活被抑制） |
| `its ability system is switched off` | 组件被关掉了 |

只显示找到的第一个原因。有哪些检查、按什么顺序，见[启动前检查什么](./abilities/granting-and-activation.md#启动前检查什么)。

### 5. 标签

身体带的每个标签，带了不止一次时加 ` ×3`。标着 `[server only]` 的标签在不发送的层里：脚本加的、没开 **Should Replicate**（是否复制）的标签，效果给的标签，以及移动的 `mover.*` 标签（两端各自算出来）。**Replication Mode** 为 **Full** 时，效果给的标签改为显示 `(from effects)`：每个玩家的客户端都有这些效果，会自己算出来。

### 6. 被阻止的技能标签

标题是 `Blocked ability tags  [server only]`。此刻带着这些标签的技能都不能启动，以及是谁阻止的：`ability.dodge  by an ability running` 或 `ability.attack (except ability.behavior.usable_while_cc)  by an effect`。控制效果会显示五行这样的内容。

### 它显示不了什么

::: info 读数的局限
- 它是服务端的。你自己客户端预测运行的技能不显示，你的客户端认为的冷却也不显示。
- 不管游戏是什么语言，这些行都是英文。
- 没有 Gameplay 提示的视图。
:::

## 命令

所有 `/es` 命令都需要管理员权限（等级 2）。它们的输出是服务端的视角，英文。

### 读取

| 命令 | 输出 |
| --- | --- |
| `/es attr <targets>` | 每个身体一行：`#<entity id> <name>`，然后是按 id 排序的每个属性，形如 `es:health=17.0`，基础值不同时加 `(base 20.0)`；每个技能带 `[ready]`、`[waiting]` 或 `[active]`（运行两次时是 `x2`）；每个效果带表示堆叠的 ` x2`、**Has Duration**（有持续时间）的效果还剩的秒数，以及 `[dormant]`；最后是 `tags [ … ]` |
| `/es tags <targets>` | `#<entity id> <name> local { … } replicated { … }`：每层里带的标签，带计数 |
| `/es ability list <targets>` | `granted abilities of <name>:`，然后每个技能一条，形如 `my_attack (LOCAL_PREDICTED - CLIENT_OR_SERVER)`，运行中时带 `**ACTIVE**` |
| `/es effect list <targets>` | `active gameplay effects on <name>:`，然后每个效果一条，形如 ` [<handle>] my_poison: Active (Stack: 1)` 或 `Inhibited` |

技能在 `/es attr` 里的三种状态：

| 状态 | 意思 |
| --- | --- |
| `[ready]` | 没在运行 |
| `[waiting]` | 正在运行，而且每次运行都在等某个任务或延迟：蒙太奇在播、在等冷却 |
| `[active]` | 正在运行，而且有某次运行什么都没在等。一直这样的话，说明它的图表走到了没有 **End Ability**（结束技能）的死路，这个技能永远不会自己结束 |

没有 **Ability System** 的身体回答 `#… …: no ability system`。

你自己资源库里的资产按短名字显示，比如 `my_attack`，和调试器、**F3 + E** 一样。`/es ability grant`、按名字的 `/es ability activate` 和 `/es effect apply` 的回答仍然显示它的完整引用，也就是它所在的文件：`applied 'file(./ldlib2/assets/ldlib2/resources/global/my_poison.es_effect.nbt)' to Dev [3]`。

### 授予、启动、应用

| 命令 | 作用 |
| --- | --- |
| `/es ability grant <targets> <ability>` | 以等级 1 授予，不绑输入。已经授予过会提示 |
| `/es ability activate <targets> <ability>` | 像按名字启动一样，从服务端启动它。没授予的话：为这一次运行授予它。输入的文字是某处已经用过的标签名时，改为启动带这个标签的已授予技能。连招技能会被拒绝，因为它要从按键开始：`'…' is a combo ability and was not started on Dev: a combo ability starts from a press — use its key, or Try Activate Combo At`。按标签启动时不包括连招技能；匹配到的全是连招时，同样被拒绝 |
| `/es ability cancel <targets> <text>` | 取消 id 里包含这段文字的每个正在运行的技能 |
| `/es effect apply <targets> <effect> [level]` | 由身体自己应用，按给的等级（默认 1）。**不传任何参数**：效果读的每个参数都取默认值或 0，聊天栏会提示 |
| `/es effect remove <targets> <effect or handle>` | 数字是 `/es effect list` 里的句柄；文字则移除 id 里包含它的每个效果，所有堆叠层一起 |

名字按你想的那样查找：有完全同名的就用它，没有就用包含你输入内容的最短 id。`/es effect apply @s poison` 找到 `es:poison`；`/es effect apply @s my_poison` 找到你自己的。

::: warning 带冒号的 id 要加引号
`/es effect apply @s es:poison` 不被接受：冒号会把这个词断开。输入 `poison`，或者加引号的 `"es:poison"`。**Tab** 会补全名字，并替你加上引号。
:::

### 作弊

| 命令 | 作用 |
| --- | --- |
| `/es ability ignorecooldowns <true/false>` | 冷却不再阻止技能启动。完整的 **Commit Ability**（提交技能）仍然会加上冷却；单独的 **Commit Ability Cooldown**（提交技能冷却）则不加。连招招式的冷却既不检查也不加 |
| `/es ability ignorecosts <true/false>` | 消耗不再阻止技能启动。完整的 **Commit Ability** 仍然会支付；单独的 **Commit Ability Cost**（提交技能消耗）什么也不付。连招招式的 **Cost** 既不检查也不支付 |
| `/es ability globalscale <0–100>` | 缩放 **Play Montage And Wait**（播放蒙太奇并等待）播放的蒙太奇和连招招式的播放速率，以及 **Wait Delay**（等待延迟）等的时间：0.5 就以半速播放，方便仔细看一刀。1 是正常。**Play Anim And Wait**（播放动画并等待）不受缩放：改为调低它的 **Play Rate**（播放速率） |
| `/es ability ignorecooldowns`（不带值） | 显示三个作弊的当前设置 |

它们是给测试用的。它们作用于世界里的每个身体，每个玩家的客户端都会收到通知；只要有一个开着，每个 **Ability System** 部分最上面都会有那行红字。用完记得改回来：它们不存档，离开世界也不会重置。单人游戏里它们一直保持到游戏关闭，所以你打开的下一个世界一开始就开着它们；专用服务端则保持到服务端停止。

## 日志

玩法框架的日志行以 `[es]` 开头。每条在一次游戏会话里只写一次，不管发生多少次，所以较早的一行，说的可能是现在仍然存在的问题。

| 行 | 意思 |
| --- | --- |
| `no attribute set called '…', in the registry or the library — this body has none of its attributes` | **Attribute Sets**（属性集）里填了一个不存在的属性集 |
| `no ability asset called '…' — this body was not granted it` | **Abilities**（技能）的某一行填了一个不存在的技能 |
| `no ability set asset called '…' — this body was not given it` | **Ability Sets**（技能集）里填了一个不存在的技能集 |
| `ability set '…' names an ability '…' the library does not have — that row was not granted` | 技能集的某一行 |
| `… names '…', which is not an effect in the library` | 应用节点填了一个不存在的效果 |
| `… was aimed at a …, which carries no Ability System component; it has no attributes to change` | **Effects** 文件夹里的 **Apply Gameplay Effect To Entity**（对实体应用 Gameplay 效果）收到了一个没有 **Ability System** 的身体：它什么也不应用。在技能里，用 **Ability**（技能）文件夹里的 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果），它接收目标数据 |
| `… ran on a client outside a prediction window and did nothing: attributes are the server's. Gate the graph on Has Authority.` | 在玩家的客户端上、技能之外的脚本里应用了效果：改到服务端应用 |
| `the cost '…' spends '…', which this body has no attribute set for — it can never pay it` | 身体没有 `es:stamina` 属性集，却有体力消耗 |
| `nothing set the magnitude '…' this effect asked for; using 0` | 效果读的参数没人传，也没有默认值：比如没传 `data.cost` 的 `es:stamina_cost` |
| `the cooldown effect '…' grants no tags and none were given beside it, …` | 填了 **Cooldown Seconds**（冷却秒数）却没填 **Cooldown Tags**（冷却标签）：没有东西在冷却 |
| `the ability '…' has no Activate Ability entry in its graph, so there is nothing to run — open the asset and add one` | 技能的图表里没有了 **Event Activate Ability**（事件激活技能） |
| `'…' declares a period that evaluated to …, so it cannot tick — …` | **Period** 算出来是 0 或更小 |
| `no effect asset called '…' — this body's incoming … is Minecraft's` | **Incoming Damage Effect**（受到伤害效果）或 **Incoming Healing Effect**（受到治疗效果）填了一个不存在的效果 |
| `Perform Targeting names a targeting preset the library cannot resolve: '…'` | 见[瞄准](./targeting.md) |

没有东西响应的提示、没人声明过的标签、作用于身体没有的属性的修饰器，都直接跳过，不写日志。

## 常见现象

| 现象 | 看哪里 | 可能的原因 |
| --- | --- | --- |
| 左键没反应 | **Abilities** 那块；`/es attr @s` | 没授予。授予时填的 **Input Tags** 和动作带的标签不完全一样（要 `input.attack`，不能是父标签或子标签）。第一人称：`my_combat` 只在第三人称下生效。被标签阻止、在冷却、或体力不够：原因就写在那一行上 |
| `my_attack` 列了两次 | **Abilities**；`/es ability list @s` | 授予了两次，**Abilities** 的一行和技能集各一次：点一下两份授予都启动。只留一个 |
| 技能运行中又启动了一次 | `▶ running ×2` | **Instanced Per Execution**，被触发器、脚本或命令再次启动（对正在运行的授予按键不会再启动）：给它的 **Block Abilities With Tag** 填上它自己的资产标签，见[两种实例](./abilities/ability-editor.md#两种实例) |
| 技能永远不结束 | `/es attr`：一直是 `[active]` | 图表在某条路径上走不到 **End Ability**：把 **On Completed**（完成时）、**On Interrupted**（被打断时）和 **On Cancelled**（取消时）都连上 |
| 僵尸不掉血 | 日志 | 用了 **Effects** 文件夹里的 **Apply Gameplay Effect To Entity**；追踪没打中（太短、通道不对）；效果不在资源库里 |
| 僵尸几乎不掉血 | 技能的图表 | `es:damage` 没给 `data.damage`，按攻击力 1 打：经过僵尸的 2 点护甲是 0.94。见[例子：由攻击决定伤害](./effects/calculations.md#例子：攻击决定伤害) |
| 冷却挡不住第二次按键 | **Abilities**：没有 `cooldown` | 填了 **Cooldown Seconds** 却没填 **Cooldown Tags** |
| 体力一直不回 | **Effects**：没有 `es:stamina_regen` | 身体上没有回复效果（把它放进技能集的 **Effects**），或者身体没有 `es:stamina` 属性集 |
| 在属性集里加了生命上限却没变化 | **Attributes**（属性）：`es:max_health` | 已经在世界里的身体，要等 **Ability System** 下次加载才会拿到属性集的改动：退出再进，或者重新穿上预制体。要在游戏中提高它，用效果，见[例子：多十颗心](./attributes.md#例子：多十颗心) |
| 打僵尸没有火花 | | 提示填在效果上，而僵尸没有 **Ability System**：改由技能播放，见[例子：刀刃落点的火花](./cues.md#例子：刀刃落处的火花) |
| 冲刺播了两次，或者玩家被拉回去 | `my_controls` | 第 6 章的 `my_dash` 入口和它的服务端 RPC `dash` 还在，和技能并存。删掉它们；保留 **On Root Motion**（根运动时）入口 |
| 被眩晕的身体还在攻击 | **Blocked ability tags**（被阻止的技能标签）；技能的 **Asset Tags** | 技能没有 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block`、`ability.parry` 中的任何一个 |
| 重新进入后数值回到默认 | | 属性、效果和标签不存档：见[不存档](./vanilla-health-and-damage.md#不存档) |
| 连招第二下点击没反应，或者一刀马上淡出 | 连招的任务行 | 见连招一节的[现象](./combos/multiplayer-and-debugging.md#现象) |
