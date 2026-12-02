# 冷却、消耗与标签

连招有两套设置行：技能自己的，在技能的 **Details**（细节）里，整串只算一次；每个招式的，在连招编辑器的 **Details** 里，这一招每次开始都算一次。这一页讲招式的冷却、它的 **Cost**（消耗）、它的 **Start Effects**（开始时效果）、招式的三个标签行、技能自己的消耗和冷却、一招开始时这一切发生的顺序，以及 `my_character` 上的例子。

## 哪一行什么时候算

| 行 | 在哪 | 怎么算 |
| --- | --- | --- |
| **Cost**、**Additional Costs**（额外消耗） | 技能（**Costs and Cooldown**（消耗与冷却）） | 在第一次按键、也就是开始这一串的那一下时检查。第一招开始时付一次：连招会替技能本身提交 |
| **Cooldown Seconds**（冷却秒数）、**Cooldown Tags**（冷却标签）、**Custom Cooldown Effect**（自定义冷却效果） | 技能 | 一样：第一次按键时检查，第一招开始时开始冷却 |
| **Activation Required Tags**（激活所需标签）、**Activation Blocked Tags**（激活阻止标签） | 技能（**Activation**（激活）） | 只在第一次按键时 |
| **Activation Owned Tags**（激活时拥有的标签） | 技能（**Tags**（标签）） | 从第一招持有到这一串结束 |
| **Cancel Abilities With Tag**（取消带标签的技能） | 技能（**Other Abilities**（其他技能）） | 这一串开始时一次 |
| **Block Abilities With Tag**（阻止带标签的技能） | 技能 | 整串期间。这一串里后来的按键不算开始，所以阻止自己 **Asset Tags**（资产标签）的连招照样能接下去 |
| **Cost** | 招式（**Cost, Cooldown and Effects**（消耗、冷却与效果）） | 每次按键时，对每一根通往这一招的接法都要问。这一招每次开始时付，在它的冷却之后 |
| **Cooldown Seconds**、**Cooldown Tags**、**Custom Cooldown Effect** | 招式 | 每次按键时，对每一根通往这一招的接法都要问。这一招每次开始时加到身上 |
| **Start Effects** | 招式 | 这一招每次开始时加到身上。从不检查 |
| **Cancel Abilities with Tag**（取消带这些标签的技能） | 招式（**Tags**） | 这一招每次开始时 |
| **Owned Tags**（持有标签） | 招式 | 这一招播放期间 |
| **Committed Tags**（出手段标签） | 招式 | 从这一招开始的那一刻到它的接招点 |
| **Required Tags**（需要的标签）、**Blocked Tags**（挡住的标签） | 一根接法 | 每次可能走这根接法的按键时，对照做连招的那个身体持有的标签 |

后来的按键靠什么判断，全都在图上：接法的窗口和标签，以及下一招的冷却和消耗。技能自己的门槛在第一次按键时已经判断过了。见[连招](./index.md)。

## 一招开始时

每次一招开始时（包括第一招），按这个顺序。第一招之前，连招先提交技能：技能自己的消耗和冷却生效，见[技能自己的消耗和冷却](#技能自己的消耗和冷却)。

```mermaid
flowchart LR
    E["上一招结束"] --> C["取消带这些标签的技能"]
    C --> S["连招招式即将开始时"]
    S --> M["播放蒙太奇"]
    M --> T["持有标签和出手段标签"]
    T --> D["冷却效果"]
    D --> K["消耗"]
    K --> F["开始时效果"]
    F --> G["连招招式开始时"]
```

| 步骤 | 发生什么 |
| --- | --- |
| 上一招结束 | 它的 **Owned Tags**（以及它还持有的 **Committed Tags**）交还；技能的图表收到 **Event On Combo Move Ended**（事件连招招式结束时） |
| **Cancel Abilities with Tag** | **Asset Tags** 匹配的、正在运行的技能被取消。连招自己这一次运行不受影响 |
| **Event On Combo Move Starting**（事件连招招式即将开始时） | 技能的图表，在蒙太奇播放之前：只有在这里，**Set Combo Move Turn**（设置连招招式转向）才会被理会 |
| 蒙太奇播放 | 用这一招的 **Play Rate**（播放速率）、**Root Motion Mix Mode**（根运动混合模式）和 **Turn During Root Motion**（根运动时转向） |
| 标签 | 先 **Owned Tags**，再 **Committed Tags** |
| 冷却 | 这一招的冷却效果加到身上 |
| **Cost** | 这一招的消耗效果带着它的数值加到身上。走通往这一招的接法时已经检查过，这里不再问 |
| **Start Effects** | 每一行依次加到做这一招的身体上 |
| **Event On Combo Move Started**（事件连招招式开始时） | 技能的图表：放每一招各不相同、又不在招式自己设置里的东西 |

任何一步都可能结束连招（**Start Effects** 里某一行引发了取消这个技能的东西、**Event On Combo Move Starting** 里有 **End Ability**（结束技能））；那样它后面的步骤就都跳过。

## 招式的冷却

在招式的 **Details** → **Cost, Cooldown and Effects** 里、**Cost** 行下面，排法和技能的 **Costs and Cooldown** 一样：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Cooldown Seconds** | 0 | 冷却多久，作为 `data.duration` 交给冷却效果。0 表示用效果自己的时长（内置的 `es:cooldown` 是 1 秒） |
| **Cooldown Tags** | 空 | 冷却期间身体持有。身体持有其中任何一个时，没有接法能通往这一招 |
| **Cooldown Check**（冷却检查） | 隐藏 | 黄色的那一行，在永远不会有东西冷却时出现：填了秒数却没有标签 |
| **Custom Cooldown Effect** → **Effect**（效果） | 空，折叠 | 这一招自己的冷却效果。**Cooldown Seconds** 和 **Cooldown Tags** 照样交给它 |

**Custom Cooldown Effect** 留空、只填另外两行：ES 就会把内置的 `es:cooldown` 加到身上，和技能一样。这是标准做法：这一招用一个自己的 `cooldown.*` 标签，见[使用标准：冷却](../built-ins/recommended-usage.md#冷却)。你自己的冷却效果不能堆叠，见[自己的冷却效果](../built-ins/recommended-usage.md#自己的冷却效果)。

| 规则 | |
| --- | --- |
| 什么时候开始 | 这一招开始时，每次开始都是。招式没有提交这一步 |
| 挡住什么 | 每一根通往这一招的接法，包括 **Entry**（入口）出来的，以及 **Itself (Loop)**（自身（循环））。**Try Activate Combo At**（尝试从某招激活连招）拒绝从它开始 |
| 不挡什么 | 已经在播放的这一招、别的招式、技能本身 |
| 通往冷却中招式的接法 | 被跳过：这次按键按 **Order**（顺序）去试同一个输入的下一根接法。同一个键上两根接法，第一根到 `Heavy`、第二根到 `Light1`，就是「重击好了出重击，没好就出一下轻击」 |
| 共用的标签 | 就是共用的冷却：两招都用 `cooldown.my.heavy` 就会互相等，用同一个标签的技能也一样 |
| 在玩家的游戏里 | 在这一招的预测下加上，所以服务端拒绝的冷却会和这一招一起收回 |
| `/es ability ignorecooldowns true` | 招式的冷却既不检查也不加上，和技能自己的一样：调试器里一个都不会出现 |

## 招式的消耗

**Cost, Cooldown and Effects** 的第一行：一个效果、它的 **This effect reads:**（这个效果读的参数：）一行和它的 **Parameters**（参数），排法和技能的 **Cost** 一样（见[消耗与冷却](../abilities/costs-and-cooldowns.md#检查与支付)）。留空，这一招就是免费的。

| 规则 | |
| --- | --- |
| 什么时候检查 | 每次按键时，对每一根通往这一招的接法（包括 **Entry** 出来的）：用这些数值付不起的身体，不会被带到这一招 |
| 通往付不起的招式的接法 | 被跳过，和通往冷却中招式的接法一样：这次按键按 **Order** 去试同一个输入的下一根接法。没有别的接法时，这次按键什么也不做，正在播放的那一招播完 |
| 什么时候付 | 这一招开始时，每次开始都付，在它的冷却之后 |
| **Try Activate Combo At** | 拒绝从身体付不起的招式开始 |
| `/es ability ignorecosts true` | 招式的消耗既不检查也不付，和技能一样 |

标准的扣体力做法是 `es:stamina_cost` 加上 `data.cost`，见[使用标准：消耗](../built-ins/recommended-usage.md#消耗)。下面的例子 2 每下挥砍扣 4。

## 开始时效果

**Start Effects** 是一个列表：每一行是一个 **Effect**、它的 **This effect reads:** 一行和它的 **Parameters**，和技能集的 **Effects**（效果）行一样（见[技能集](../abilities/granting-and-activation.md#技能集)）。这一招开始时，每一行都加到做这一招的身体上。

| 用来做 | 例子 |
| --- | --- |
| 招式给自己身体的东西 | `es:super_armor`，`data.duration` 为 0.8：重击在抬手阶段不会被打出硬直，见[内置效果与公式](../built-ins/effects.md) |
| 招式留下的增益 | 你自己的一个持续效果：第三下挥砍让 `es:attack_power` 提高几秒 |

::: warning 这里的消耗从不检查
**Start Effects** 不管身体有多少都会加上。招式 **Start Effects** 里的 `es:stamina_cost` 会照样扣掉它的 `data.cost`，即使身体没有那么多：剩 2、消耗 4 时，`es:stamina` 变成 0（不会更低），这一串在 0 体力下照样接下去。招式要花的东西放在它的 **Cost** 里，那里会检查。
:::

## 招式上的标签

在招式的 **Details** → **Tags** 里：

| 行 | 持有或做什么 | 用来做 | 坑 |
| --- | --- | --- | --- |
| **Cancel Abilities with Tag** | 这一招开始时，取消带这些 **Asset Tags** 的、正在运行的技能 | 本身就是从别的东西里出来的招式：一个反击，结束它从中出手的那个格挡 | 不受另一个技能的 **Interruptible Window**（可被打断窗口）限制：那些只管正在开始的技能，不管招式。连招自己这一次运行永远不会被它取消 |
| **Owned Tags** | 这一招播放时持有，不管它怎么结束都会交还 | 重击全程的 `state.super_armor`；下一根接法的 **Required Tags** 要的标签；AI 盯着的标签 | 只在运行连招的副本上持有（玩家的游戏和服务端；生物则只有服务端），不会发给其他玩家的游戏 |
| **Committed Tags** | 从这一招开始的那一刻持有到它的接招点，在那里放掉，然后排着的下一招才开始 | `state.committed`：这一击的出手段，其他技能要等它过去 | 蒙太奇上没有 **Combo Cancel Point**（接招点）的招式会一直持有到结尾。接招点在 0 的招式从不持有 |

出手段标签在招式之间无缝交接：在接招点之前被切掉的招式（因为一根带 **Immediate**（立刻接）的接法），要等下一招持有了它自己的出手段标签，才交还自己的。等着这些标签的东西，永远看不到两招之间有一帧的空档。

技能的 **Activation Owned Tags** 是第三层，从第一招持有到这一串结束：整个连招用标准的 `state.acting`，一下挥砍用招式的 **Owned Tags**。

::: tip 等标签过去，其实是被拒绝
**Activation Blocked Tags** 里有 `state.committed` 的技能，在出手段期间会被拒绝，而不是等到它结束：这次按键就没了。要让出伤时按下的闪避在收招开始时出来，用 **Interruptible Window** 和 **Buffer When Outside a Window**（窗口外被挡住时缓冲），见[取消与缓冲](./cancels-and-buffering.md)。两者不能混用：标签造成的拒绝是最终的，从不等待。
:::

## 技能自己的消耗和冷却

技能的 **Cost** 和冷却与任何技能上的一样（见[消耗与冷却](../abilities/costs-and-cooldowns.md#检查与支付)），只是时机上有一点不同：技能每一串只开始一次。

| | 在连招技能上 |
| --- | --- |
| 检查 | 第一次按键时。付不起或在冷却中的身体不会开始这一串：这次按键什么也不做，调试器显示 `cannot afford the cost` 或 `on cooldown` |
| 支付 | 一次，在第一招开始时：连招替技能本身提交，冷却和消耗都在第一招的蒙太奇播放之前。技能的图表不需要 **Commit Ability**（提交技能） |
| 图表自己也提交 | 什么都不会付两次。**Event Activate Ability**（事件激活技能）里的 **Commit Ability**、**Commit Ability Cost**（提交技能消耗）或 **Commit Ability Cooldown**（提交技能冷却）付掉它那一部分，连招只付剩下的；这一串后面再提交，会通过，但不再多付任何东西 |
| 提交失败 | 在第一招开始之前，有东西拿走了第一次按键时还付得起的资源：技能结束，不播放任何招式 |
| 后来的按键 | 完全不对照技能的消耗或冷却检查。检查的是每一招自己的 **Cost** 和冷却 |
| 技能冷却 | 在这一串开始时开始，隔开的是一串和一串，不是一下和一下。两下挥砍之间的停顿要用招式的冷却 |

::: warning Event Activate Ability 里不要放蒙太奇和结束
技能自己的图表先运行，然后连招才开始。那里的 **End Ability** 会在任何招式播放之前就结束技能；那里的 **Play Montage And Wait**（播放蒙太奇并等待）会和第一招抢身体。
:::

## 例子 1：每串扣体力

[第一个连招](./first-combo.md)里的 `my_combo` 在一串开始时扣 4 点体力，后面跟着的三下挥砍免费。你需要 `my_character` 上有 `my_stamina` 和 `es:stamina_regen`，和[例子 1：花体力的挥砍](../abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)一样。

1. 打开 `my_combo`。**Details** → **Costs and Cooldown** → **Cost**：`es:stamina_cost`，点 **This effect reads:** 下面的 **Fill In**（填写），把新出现的 **Parameters** 行的 **Value**（值）设为 4。
2. **Save**（保存），然后在你的世界里 `/es reload`。图表什么都不用加：连招在 `Light1` 开始时付消耗。

| 你做 | `es:stamina` |
| --- | --- |
| 及时点三下左键：`Light1`、`Light2`、`Light3` | 第一下 30 → 26；第二、第三下不扣 |
| 一串接一串 | 每串的第一下扣 4 |
| 剩 2 点体力时点第一下 | 什么都不开始；**F3 + E** 显示 `my_combo  — cannot afford the cost` |

## 例子 2：每下挥砍扣体力，开始时把关

每下挥砍扣 4 点体力，没有 4 点就不出挥砍。技能的 **Cost** 给第一下把关并替它付；后面的挥砍用它们自己的 **Cost** 付。

1. 保留例子 1 在 `my_combo` 上的 **Cost**。
2. 打开 `my_light`。选中 `Light2`：**Cost, Cooldown and Effects** → **Cost**：`es:stamina_cost`，点 **This effect reads:** 下面的 **Fill In**，**Value** 设为 4。`Light3` 也一样。`Light1` 不用设：技能的消耗已经替它付了。
3. **Save**。

| 你做 | `es:stamina` |
| --- | --- |
| 从 30 开始打一串三连击 | 26、22、18 |
| 从 6 开始一串 | `Light1` 后剩 2。接 `Light2` 的点击什么也不做，因为 2 付不起它的 4：`Light1` 播完，这一串就到此为止 |
| 剩 2 或 0 时点第一下 | 什么都不开始：`my_combo  — cannot afford the cost` |

每次付款还会让回复暂停一秒（`es:stamina_regen_pause`），招式的消耗也算。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-stamina.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-stamina.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-stamina.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-stamina.en.vtt" srclang="en" label="English">
</video>
<figcaption>连着三串：30 到 26、22、18；然后 14、10、6；第三串在 <code>Light1</code> 上从 6 到 2，接 <code>Light2</code> 的点击什么也不做。剩 2 时卡片显示 <code>my_combo  — cannot afford the cost</code>。最后一次扣除一秒后，体力开始回升。</figcaption>
</figure>

## 例子 3：重击的冷却和霸体

[终结招、按住与蓄力](./finishers-and-charges.md)里的重击终结招 `Heavy`，**Cooldown Seconds** 为 3，**Cooldown Tags** 为 `cooldown.my.heavy`。如果还没加，把 `cooldown.my.heavy` 加进你的标签表 `my_tags`（见[例子：`my_tags`](../tags.md#例子：my-tags)）。

1. 打开 `my_light`，选中 `Heavy`。
2. **Tags** → **Owned Tags** → **+** → `state.super_armor`。
3. **Save**。

<figure><img src="/assets/entitystudio/gameplay/combo-move-heavy-rows.webp" alt="my_light 里选中 Heavy，它的 Details 中 Move 组折叠：Cost, Cooldown and Effects 里 Cost 为空、Cooldown Seconds 为 3、Cooldown Tags 为 cooldown.my.heavy、没有黄色的 Cooldown Check 行、Custom Cooldown Effect 折叠、Start Effects 列表为空；Tags 里 Cancel Abilities with Tag 列表为空、Owned Tags 为 state.super_armor、Committed Tags 列表为空"><figcaption>做完这个例子后的 <code>Heavy</code>：三秒冷却，期间持有 <code>cooldown.my.heavy</code>，所以没有 <b>Cooldown Check</b> 警告；播放期间持有 <code>state.super_armor</code>。</figcaption></figure>

| 在游戏里 | 结果 |
| --- | --- |
| 按重击键，`Heavy` 结束后 3 秒内再按一次 | 第二次什么也不做：身体持有 `cooldown.my.heavy` 期间，**Entry** 通往 `Heavy` 的接法被跳过。**F3 + E** 在 **Effects** 下显示 `es:cooldown`，下面一行是 `grants cooldown.my.heavy` |
| 左键，然后在挥砍的 `next` 窗口里按重击键，距上次重击不到 3 秒 | 挥砍播完，后面什么都不接：它通往 `Heavy` 的接法被跳过，而重击键是这一下挥砍自己的键之一，不会落到 **Entry** 去。如果挥砍在重击键上还有第二根接法、通往别的招式，就会改走那一根 |
| `Heavy` 期间来了 `es:stagger`、`es:stun`、`es:knockback` 或任何别的内置控制 | 被拒绝：这一招播放期间身体持有 `state.super_armor`，`Heavy` 照常继续。僵尸的攻击会掉血，但推不动。`Heavy` 结束后，它们又能挂上了。霸体只在控制到来时拒绝它，不会移除已有的：之前挂上的眩晕照样有效 |

| 招式期间的霸体 | 持有多久 | 谁看得到 |
| --- | --- | --- |
| **Owned Tags** 填 `state.super_armor` | 正好在这一招播放期间，不管这一招怎么结束都随之结束 | 服务端和玩家的游戏，其他玩家的游戏看不到 |
| **Start Effects** 填 `es:super_armor`，`data.duration` 为 0.8 | 从这一招开始算 0.8 秒，即使这一招提前被切掉 | 每个游戏，因为它是效果：在调试器的 **Effects** 下列出 |
| 蒙太奇上 `state.super_armor` 的 **Tag Window**（标签窗口） | 播放头在它里面期间：这一招的一部分 | 每个播放这个蒙太奇的游戏 |

## 例子 4：出手段里不能闪避

最简单的保护：挥砍处在出手段时，闪避被拒绝；收招时随便闪。

1. 在 `my_light` 里选中 `Light1`：**Tags** → **Committed Tags** → **+** → `state.committed`。`Light2` 和 `Light3` 也一样。
2. **Save**。打开 `my_dodge`：**Activation** → **Activation Blocked Tags** → **+** → `state.committed`。**Save**，`/es reload`。

| 你做 | 结果 |
| --- | --- |
| 在挥砍的前 0.2 秒、接招点之前按 **V** | 什么也没有：`my_dodge  — tag requirements not met`。这次按键不会保留 |
| 接招点之后按 **V** | 冲刺立刻播放并切断挥砍：连招结束 |

想让出手段期间的按键在收招时出来、而不是丢掉，就别用这个：照[取消与缓冲](./cancels-and-buffering.md)里的例子做，并且不要把 `state.committed` 放进 `my_dodge`。

## 坑

| 现象 | 原因 |
| --- | --- |
| 一串都开始不了 | **Event Activate Ability** 里有 **End Ability**，或者播放了蒙太奇；或者身体付不起技能的 **Cost** 或第一招的 |
| 体力快没时，这一串提前停下 | 身体付不起某一招的 **Cost**：通往它的接法被跳过 |
| 这一串中途体力变成 0，挥砍还在继续 | 消耗写在 **Start Effects** 里：从不检查。把它挪到招式的 **Cost** |
| 招式的冷却从来挡不住它 | 填了 **Cooldown Seconds** 却没有 **Cooldown Tags**：黄色的 **Cooldown Check** 行会提示 |
| 重击没出，出了一下轻击 | `Heavy` 在冷却中，于是走了同一个键上后面的一根接法 |
| 两招互相等 | 它们共用一个冷却标签 |
| 调试器里看不到招式的冷却 | 开着 `/es ability ignorecooldowns true`：招式的冷却根本不会加上 |
| 其他玩家看不到招式的标签 | **Owned Tags** 和 **Committed Tags** 只在运行连招的副本上持有 |
| 出伤时按下的闪避丢了 | 它被标签（**Activation Blocked Tags**）拒绝了，而这种拒绝从不等待。见[取消与缓冲](./cancels-and-buffering.md) |
