# 技能编辑器

双击一个 **Gameplay Ability**（Gameplay 技能），它会在自己的编辑器里打开：图表说明技能做什么；**Details**（细节）面板说明技能是什么、什么时候可以启动、阻止什么、消耗什么、在哪运行。这一页讲布局和 **Details** 的每一行。

## 打开一个

1. 资源面板 → **Gameplay Abilities**（技能系统）→ **Gameplay Ability**，选你自己的文件夹（**global**，或你加的文件夹）。
2. 在空白处右键 → **Add a New Resource**（添加新资源）。右键新资产 → **Rename**（重命名），给它起名：名字就是技能的 id。
3. 双击它。

## 布局

<figure><img src="/assets/entitystudio/gameplay/ability-editor-layout.webp" alt="my_attack 在自己的标签页里打开，有未保存的修改后标题为 my_attack *：左边是 Ability Graph 面板，约占四分之三宽度，里面有 Event Activate Ability、Play Montage And Wait 和它的三个 End Ability 节点、线追踪和给它提供输入的节点，以及应用 my_damage 和 my_poison 的节点；右边是 Details 面板，六个分组都折叠着"><figcaption><code>my_attack</code> 在它的标签页里：左边是图表，右边是 <b>Details</b>，有未保存的修改后标签页上带 <code>*</code>。</figcaption></figure>

| 部分 | |
| --- | --- |
| 标签页 | 技能的名字；有未保存的修改时带 `*`。有未保存的修改时关闭它，会先问你：保存，还是不保存直接关 |
| **Ability Graph**（技能图表），左边 | 图表，约占四分之三宽度。新技能一开始里面就有 **Event Activate Ability**（事件激活技能）。见[技能图表](./ability-graph.md) |
| **Details**，右边 | 技能自己的设置，不管选中哪个节点，显示的都是技能的。拖动两个面板之间的边框可以调整大小 |
| **Save**（保存） | 在图表上方的栏里。同时写入图表和 **Details**：哪边有修改都会让它亮起 |

保存之前就被授予了这个技能的身体，保留它被授予时的版本。运行 `/es reload`（它按保存的文件重新构建每个穿着的预制体），让它拿到保存后的版本（见[改了预制体之后](../../prefabs/in-the-world.md#改了预制体之后)）。<!-- check: verify in game whether a saved ability reaches a body already granted it, or only after /es reload -->

## Details 面板

<figure><img src="/assets/entitystudio/gameplay/ability-details.webp" alt="my_attack 的 Details 面板分成两栏，所有分组都展开并编了号：左边是 1 Tags（Asset Tags 为 ability.attack）、2 Activation 和 3 Triggers；右边是 4 Other Abilities、5 Costs and Cooldown（Cost 为 es:stamina_cost，Parameters 为 data.cost 4，Cooldown Seconds 为 0.5，Cooldown Tags 为 cooldown.my.attack）和 6 Advanced"><figcaption><code>my_attack</code> 的 <b>Details</b>，带着消耗与冷却一页里设的消耗和冷却，所有分组都展开：1 到 3 在左边，4 到 6 在右边。</figcaption></figure>

六个分组，按这个顺序排列。鼠标停在分组标题或某一行的名字上，会显示它的说明。**Advanced**（高级）一开始是折叠的：大多数技能保持它的默认值就好。

| # | 分组 | 回答的问题 |
| --- | --- | --- |
| 1 | **Tags**（标签） | 技能是什么，以及它运行时身体持有什么 |
| 2 | **Activation**（激活） | 身体必须持有、或者不能持有哪些标签，它才能启动 |
| 3 | **Triggers**（触发器） | 不用谁点名就能启动它的东西 |
| 4 | **Other Abilities**（其他技能） | 它启动时打断什么，运行时挡住什么 |
| 5 | **Costs and Cooldown**（消耗与冷却） | 它花费什么，多久之后才能再启动 |
| 6 | **Advanced** | 它运行在什么上、在哪运行、玩家的游戏可以对它提什么请求 |

每个标签行都会打开标签选择器，见[Gameplay 标签](../tags.md)。

### Tags

| 行 | 默认 | 作用 | 适合 |
| --- | --- | --- | --- |
| **Asset Tags**（资产标签） | 空 | 技能「是」什么。其他技能的 **Cancel Abilities With Tag**（取消带标签的技能）和 **Block Abilities With Tag**（阻止带标签的技能），以及效果的 **Block Abilities with Tags**（按标签阻止技能）和 **Cancel Abilities with Tags**（按标签取消技能），匹配的都是它们。**Try Activate Abilities By Tag**（按标签尝试激活技能）也按它们找技能 | 攻击上放 `ability.attack`，闪避上放 `ability.dodge`。内置的眩晕类效果会阻止并取消带 `ability.attack`、`.skill`、`.dodge`、`.block` 和 `.parry` 之下标签的技能：这些都没有的技能，被眩晕时照样能启动，见[内置效果与公式](../built-ins/effects.md#控制)。死了的身体只会启动带 `ability.death` 的技能 |
| **Activation Owned Tags**（激活时拥有的标签） | 空 | 技能运行多久，身体就持有它们多久，不管技能怎样结束，都会收回 | 让一个技能挡住其他技能，而双方都不用知道对方：施法时持有 `state.casting`，每个在 **Activation Blocked Tags**（激活阻止标签）里写了 `state.casting` 的技能都会等它 |

### Activation

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Activation Required Tags**（激活所需标签） | 空 | 身体必须持有其中每一个，技能才能启动 |
| **Activation Blocked Tags** | 空 | 身体一个都不能持有。在 **Activation Required Tags** 之前检查 |

两者都只在技能启动时检查。运行到一半失去了所需标签，不会结束这次运行；要结束它，靠效果的 **Cancel Abilities with Tags**，或者 **Owned Tag Present**（拥有标签期间）的触发器。

### Triggers

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Ability Triggers**（技能触发器） | 空 | 不用谁点名就能启动技能的东西：每种途径一行，每行一个 **Trigger Tag**（触发标签）和一个 **Trigger Source**（触发来源）：**Gameplay Event**（Gameplay 事件）、**Owned Tag Added**（获得标签时）或 **Owned Tag Present**。一个事件匹配多行时，只启动一次。见[触发器](./granting-and-activation.md#触发器) |
| **Combo Graph**（连招图） | 无 | 随着按键一下下进来，技能一招接一招播放的招式，见[连招](../combos/index.md)。这样的技能在第一招开始时自己提交：它的 **Cost**（消耗）和冷却在第一次按下时检查，整套连招只付一次 |
| **Source Required Tags**（来源所需标签） | 空 | 由事件启动技能时，引发事件的一方必须持有所有这些标签：从事件的 **Instigator Tags**（发起者标签）读取 |
| **Source Blocked Tags**（来源阻止标签） | 空 | 同上，一个都不能有 |
| **Target Required Tags**（目标所需标签） | 空 | 由事件启动时，事件发生在其身上的一方必须持有所有这些标签：从事件的 **Target Tags**（目标标签）读取 |
| **Target Blocked Tags**（目标阻止标签） | 空 | 同上，一个都不能有 |

这四行来源和目标的设置只对由事件启动的情况有用。由按键、脚本或命令启动时，跳过它们。

::: warning 没有标签的触发器行会被丢掉
用 **+** 加了一行却没填 **Trigger Tag**，保存时它会被悄悄删掉。
:::

### Other Abilities

| 行 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- |
| **Cancel Abilities With Tag** | 空 | 这个技能启动时，已经在运行、**Asset Tags** 匹配的技能会被打断 | 正在启动的这次运行不受影响，但同一个技能的其他运行会和别的技能一样被取消：在这里写了自己标签的攻击，会打断自己的上一下挥砍 |
| **Buffer When Outside a Window**（窗口外被挡住时缓冲） | 0 | 秒，0 到 5：一次按键为了等它要取消的那个东西的可被打断窗口，最多等多久，见[取消与缓冲](../combos/cancels-and-buffering.md) | 只有这一种拒绝会等：因为冷却、消耗或标签被拒绝就是定局 |
| **Block Abilities With Tag** | 空 | 这个技能运行期间，**Asset Tags** 匹配的技能不能启动，包括这个技能自己 | 一直挡到运行结束。想在收招阶段让下一下挥砍进来，在图表里调用 **Set Should Block Other Abilities**（设置是否阻止其他技能）把它关掉，见[结束](./ability-graph.md#结束) |

取消针对的是已经在运行的，阻止针对的是接下来要启动的：攻击通常两个都要。

### Costs and Cooldown

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Cost** | 无 | 由 **Commit Ability**（提交技能）应用到身体上的效果（有 **Combo Graph** 时，在第一招开始时应用），比如 `es:stamina_cost`。它下面的 **This effect reads:**（这个效果读的参数：）一行列出这个效果要读的数，每个还没给的数旁边有一个 **Fill In**（填写）按钮；**Parameters**（参数）存放这些数：每个数一行，一个 **Tag**（标签）和一个 **Value**（值） |
| **Additional Costs**（额外消耗） | 空 | 更多消耗效果，每个都有自己的 **Effect**（效果）、**This effect reads:** 一行和 **Parameters**。所有消耗都在技能启动前检查，提交时一起支付 |
| **Cooldown Seconds**（冷却秒数） | 0 | 冷却持续多久，作为 `data.duration` 交给冷却效果。0 表示用冷却效果自己的持续时间 |
| **Cooldown Tags**（冷却标签） | 空 | 冷却持续多久，身体就持有它们多久。身体持有其中任何一个时，技能不能启动；两个技能用同一个标签，就共用一个冷却 |
| **Cooldown Check**（冷却检查） | 隐藏 | 一行黄字，只在永远不会有东西在冷却时显示：「没有冷却标签：冷却靠标签判断，只填秒数不会冷却。请在上面填一个冷却标签。」 |
| **Custom Cooldown Effect**（自定义冷却效果）→ **Effect** | 空，折叠 | 你自己的效果，它的持续时间就是冷却，用于上面两行表达不了的情况。**Cooldown Seconds** 和 **Cooldown Tags** 仍然会交给它。它的 **This effect reads:** 一行显示它读什么 |

检查和支付怎样进行、内置的消耗效果、冷却的细节：[消耗与冷却](./costs-and-cooldowns.md)。

### Advanced

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Instancing Policy**（实例化策略） | **Instanced Per Execution**（按执行实例化） | 每次启动运行在什么上。见[两种实例](#两种实例) |
| **Net Execution Policy**（网络执行策略） | **Local Predicted**（本地预测） | 哪些副本运行它：**Local Predicted**、**Local Only**（仅本地）、**Server Initiated**（服务端发起）、**Server Only**（仅服务端）。见[在哪运行：Net Execution Policy](./index.md#在哪运行：net-execution-policy) |
| **Net Security Policy**（网络安全策略） | **Client or Server**（客户端或服务端） | 玩家的游戏可以在服务端对它请求什么，见下表 |
| **Server Respects Remote Ability Cancellation**（服务端遵从远程技能取消） | 开 | 玩家的运行结束或取消时，服务端的运行也结束。关掉时，不管玩家的游戏做了什么，服务端的运行都按它自己的方式走完 |
| **Retrigger Instanced Ability**（重新触发实例化技能） | 关 | 只对 **Instanced Per Actor**（按 Actor 实例化）有用：在它运行时启动它（由触发器、脚本或命令；按键不算启动），会结束正在运行的那个并重新开始。关掉时，第二次启动被拒绝 |
| **Replicate Input Directly**（直接复制输入） | 关 | 运行期间，玩家的游戏把技能输入的每一次按下和松开都告诉服务端，让服务端的运行也能听到。关掉时，**Wait Input Press**（等待输入按下）和 **Wait Input Release**（等待输入松开）仍然会发送它们在等的东西 |

| **Net Security Policy** | 服务端拒绝 |
| --- | --- |
| **Client or Server** | 什么都不拒绝 |
| **Server Only Execution**（仅服务端执行） | 玩家的游戏请求启动它 |
| **Server Only Termination**（仅服务端终止） | 玩家的游戏请求结束或取消它 |
| **Server Only** | 两者都拒绝 |

## 两种实例

| **Instancing Policy** | 每次启动 | 变量 | 运行时再次启动（触发器、脚本、命令） |
| --- | --- | --- | --- |
| **Instanced Per Execution** | 一次全新的、属于它自己的运行 | 每次都从默认值开始 | 第二次运行在第一次旁边开始 |
| **Instanced Per Actor** | 授予时就建好的那唯一一个实例再运行一次 | 保留上一次运行的值 | 被拒绝，除非 **Retrigger Instanced Ability** 结束正在运行的那个、重新开始 |

::: tip 再按一次键不会启动任何东西
运行期间按下这份授予的输入不算启动：不管是哪种策略，正在运行的那次都会得知这次按下（**Wait Input Press** 能听到）。挥砍过程中点击，永远不会开始第二下挥砍。只有触发器、**Try Activate**（尝试激活）类节点或 `/es ability activate` 会让 **Instanced Per Execution** 的技能开始第二次运行；要阻止这种情况，把技能自己的资产标签写进 **Block Abilities With Tag**（`my_attack` 上就是 `ability.attack`），或者把它改成 **Instanced Per Actor**。
:::

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体被眩晕时，技能照样启动 | 它没有 `ability.attack`、`.skill`、`.dodge`、`.block` 或 `.parry` 之下的资产标签，而内置的眩晕类效果挡的正是这些 |
| 设了冷却，却什么都挡不住 | 有 **Cooldown Seconds** 却没有 **Cooldown Tags**：黄色的 **Cooldown Check** 一行会提示 |
| 一个技能运行过后，其他技能一直被挡着 | 它的运行从没走到 **End Ability**（结束技能）：它还在运行，还挡着别的技能，还持有 **Activation Owned Tags** |
| 由事件触发的技能在玩家身上从不启动 | 它是 **Local Predicted**，而事件只在服务端发出，见[触发器](./granting-and-activation.md#触发器) |
| 修改在游戏里看不到 | 没保存（标签页上有 `*`），或者身体被授予的是旧版本：`/es reload` |
