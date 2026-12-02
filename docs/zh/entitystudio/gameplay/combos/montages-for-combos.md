# 连招用的蒙太奇

连招图说明哪招接哪招；每个招式的蒙太奇说明什么时候接。这一页讲一个蒙太奇要成为好用的连招招式需要什么、**Combo Window**（连招窗口）和 **Combo Cancel Point**（接招点）的每个设置、伤害放在哪里，以及其他窗口（**Input Lock Window**（锁输入窗口）、**Turn Window**（转向窗口）、**Interruptible Window**（可被打断窗口）、攻击窗口）在连招里怎样表现。

<figure><img src="/assets/entitystudio/gameplay/combo-montage-track.webp" alt="编辑器里的 swing 蒙太奇：左边的 Basic Settings 里有 Name swing、Group DefaultGroup、Blend In Time 0.05 和 Blend Out Time 0.1；时间轴的 Notifies 行上，轨道 1 是 0.15 秒处粉色的 Montage Notify Hit 和 0.2 秒处紫色的 Combo Cancel Point，轨道 2 是从 0.05 秒到结尾的紫色 Combo Window next，轨道 3 是从 0.2 秒到结尾的绿色 Interruptible Window ability.dodge"><figcaption>这一节做完后的 <code>swing</code>：第一条轨道上是 <code>Hit</code> 和接招点，第二条是 <code>next</code>，第三条是给闪避用的 <b>Interruptible Window</b>；左边是 <b>Blend In</b> 0.05 和 <b>Blend Out</b> 0.1。</figcaption></figure>

## 每个招式的蒙太奇需要什么

| 蒙太奇需要 | 用于 | 没有它 |
| --- | --- | --- |
| 一条槽位轨道，放在身体的动画蓝图会播的槽位上 | 被看见 | 招式照播、通知照常触发，但什么都不显示。见[蒙太奇不显示时](../../animation/montages/slots-and-groups.md#蒙太奇不显示时) |
| 它的接法指定的每个窗口，都有一个对应的 [**Combo Window**](#连招窗口) | 按键什么时候算数 | 指了蒙太奇上没有的窗口的接法永远不会走：它的 **Window**（窗口）行会用红字说明：`Not on the montage - never taken`（蒙太奇上没有这个窗口——永远接不上） |
| 一个 [**Combo Cancel Point**](#接招点) | 下一招从哪里开始 | 下一招要等这一招播完 |
| 打中处的一个 **Montage Notify**（蒙太奇通知） | 伤害，通过 **Event On Combo Move Notify**（事件连招招式通知时） | 没有东西告诉技能什么时候打。另一种做法是攻击窗口 |
| 短片段配短的 **Blend In**（混入）和 **Blend Out**（混出） | 快速挥砍能完整显示出来 | 0.3 秒的挥砍配默认各 0.25 秒的混合，几乎看不出来 |
| 和其他招式的蒙太奇同一个 **Group**（组） | 每一招都切掉前一招 | 前一招的蒙太奇会和新的一起继续播 |

可选的，看招式需要：给闪避和格挡用的 **Interruptible Window**、**Input Lock Window**、**Turn Window**、攻击窗口。见[连招里的其他窗口](#连招里的其他窗口)。

## 招式怎样播它的蒙太奇

| | |
| --- | --- |
| 从哪里 | 总是从开头（0 秒）整段播。招式不能从某个分段开始 |
| 速度 | 招式的 **Play Rate**（播放速率），设了 `/es ability globalscale` 时再乘上它。蒙太奇上的每个时间（窗口、接招点、通知）都是蒙太奇时间：**Play Rate** 0.8 时，0.2 秒的接招点出现在招式开始后 0.25 秒 |
| 停掉什么 | 和开着 **Stop All Montages**（停止所有蒙太奇）的 **Play Montage And Wait**（播放蒙太奇并等待）一样：它所在组的每个蒙太奇，包括前一招的，都在新蒙太奇的 **Blend In** 时间里混出。见[组](../../animation/montages/slots-and-groups.md#组) |
| 根运动 | 按招式的 **Root Motion Mix Mode**（根运动混合模式）和 **Turn During Root Motion**（根运动时转向），它们就是 **Play Montage And Wait** 上同名的引脚。见[根运动](../../animation/montages/root-motion.md) |
| 被另一个蒙太奇切掉 | 停掉这一个的蒙太奇（比如同一组里闪避的蒙太奇）会马上结束连招：在切的那一刻，而不是等姿势淡出之后 |
| 播完 | 到了结尾、没有排着的：连招和技能都结束 |
| 两个招式、一个蒙太奇 | 没问题：`Light1` 和 `Light3` 都播 `swing`。两个要在不同点接的招式，指定不同的接招点，见[多个接招点](#多个接招点) |

### 招式里的分段

一个招式是一整个蒙太奇；连招图从不看它的分段。招式播放时，蒙太奇照常按自己的分段链接走。

| 蒙太奇 | 在连招里 |
| --- | --- |
| 一个分段，或一条普通的链 | 一路播完；招式在链的末尾结束 |
| 在结尾之前就不再往下接的分段 | 播放在那里结束，招式也一样。在等一个播放没走到的接招点的按键，会在播放结束时接上 |
| 循环的分段 | 招式永远播不完。只有开着 **Immediate**（立刻接）的接法、或被什么切断才会结束：一直循环到松开键的蓄力，见[终结招、按住与蓄力](./finishers-and-charges.md) |
| 一个蒙太奇里用三个分段做的三次挥砍 | 不是三个招式。拆成三个蒙太奇，一招一个。用脚本驱动的一串分段，见动画章的[例子：三连击](../../animation/montages/sections.md#例子：三连击)；连招图在此之上还提供每招的窗口、冷却、别的键和预测 |

## 连招窗口

蒙太奇上有名字的一段。**Window** 指了它的接法，只有播放头在它里面时的按键才会走。

**添加**：在蒙太奇的 **Notifies**（通知）行上，右键轨道 → **Add Notify State...**（添加通知状态...）→ **Combo Window**，然后在 **Inspector**（检视面板）里设置它的 **Window Name**（窗口名）。拖动两端调整范围。它画成紫色，标着它的名字。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Window Name** | 空 | 接法靠这个名字指定这个窗口。在条上打字也能给它起名。没有名字的窗口不会提供给任何接法 |
| **Tag**（标签） | 无 | 播放头在窗口里时身体持有的标签，给任何来问的东西用。对连招本身没有作用 |
| **Count**（计数） | 1 | 标签持有几层，1 到 64 |
| **Time**（时间）、**Duration**（持续时间） | 你放的位置，1/30 秒 | 窗口从哪里开始、持续多久，按蒙太奇秒数算 |

| 规则 | |
| --- | --- |
| 只认蒙太奇自己的行 | 连招从蒙太奇自己的 **Notifies** 行读窗口。片段的通知菜单里没有 **Combo Window**；已经在片段里的，对连招不起作用 |
| 一个名字、几个窗口 | 一个蒙太奇可以把同一个名字开两次；在其中任何一个里按都算 |
| 不同名字、不同接法 | `light` 放在挥砍的后半段，给下一个轻击；`heavy` 放得更晚，给重击：每根接法指定自己的窗口 |
| 接法的列表 | 接法的 **Window** 列表显示 **Whole Move**（整招），以及接法离开的那一招的蒙太奇上每个有名字的窗口 |
| 蒙太奇上没有的窗口 | 窗口改名或删掉后，接法仍保留那个名字，它的 **Window** 行用红字显示 `Not on the montage - never taken`。它永远不会走，这一招自己的键也永远到不了 **After Its Windows**（窗口过了再按）：这个窗口算作永远不关 |
| 窗口之前的按键 | 丢掉，不会存到窗口打开时。把窗口开早一点 |
| 每个窗口都关了之后 | 一个招式对某个键的接法的窗口全关了、接招点也过了之后，按那个键就照这一招的 **After Its Windows** 办。见[下一招怎么选](./choosing-the-next-move.md) |

在蒙太奇编辑器的预览里，播放头在窗口里时，窗口会亮起来。

## 接招点

下一招开始处的一个标记。播放头经过它时它什么都不做；连招读的是它的位置。

**添加**：右键 **Notifies** 轨道 → **Add Notify...**（添加通知...）→ **Combo Cancel Point**。只用于蒙太奇：片段上不提供。画成一个紫色小点；按住 **Ctrl** 或把鼠标停在上面，可以看到它的名字。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Name**（名字） | 空 | 有好几个接招点的蒙太奇上，招式在 **Cancel Point**（接招点）行里按这个名字选这个标记。在标记上打字也能起名。没有招式需要区分它时留空 |
| **Time** | 你放的位置 | 蒙太奇秒数 |

| 给下一招的按键，收下于 | 下一招开始于 |
| --- | --- |
| 接招点之前 | 接招点，在它准确的那一帧（在蒙太奇的步进之内，不会晚一个 tick） |
| 接招点或之后 | 马上 |
| 开着 **Immediate** 的接法上 | 马上，不管播放头在哪 |
| 蒙太奇上没有接招点 | 蒙太奇结尾：招式先播完 |

把它放在打中之后：下一招会在接招点切掉这一招，切掉之后的通知永远不会触发。把它放在结尾之前，否则这一串中间会有停顿：接招点到结尾之间的时间，就是下一招省下的时间。

### 接招点上发生什么

有招式在等时，按这个顺序：

| # | | 页面 |
| --- | --- | --- |
| 1 | 正在播的招式放掉它的 **Committed Tags**（出手段标签） | [冷却、消耗与标签](./cooldowns-costs-and-tags.md) |
| 2 | 在等这里打开的窗口的技能先开始：打中期间缓冲的闪避 | [取消与缓冲](./cancels-and-buffering.md) |
| 3 | 等着的招式开始，除非第 2 步结束了连招 | |

招式的 **Committed Tags** 从它开始一直持有到它的接招点（蒙太奇上没有接招点时，持有到结尾）。接招点在 0 时就不持有。

### 多个接招点

| 蒙太奇上 | 招式的 **Cancel Point** |
| --- | --- |
| 一个标记，没有名字 | **Earliest**（最早的那个；默认）选它 |
| 好几个标记 | **Earliest** 选第一个；选一个名字，就是那个名字中最早的标记 |
| 蒙太奇上没有的名字 | 招式播完。招式的那一行用红字说明：`Not on the montage - plays out`（蒙太奇上没有这个标记——播完才接） |

两个招式共用一个蒙太奇、却要在不同的点接时用它：轻击串里早早接下去的快速 `swing`，和作为起手、晚一点才接的同一个 `swing`。

招式的 **Cancel Point** 行显示它的标记在哪：`0.20 s (on the montage)`（`0.20 秒（蒙太奇上）`），或 `Plays out (the montage marks none)`（`播完（蒙太奇上没有接招点）`）。见[连招图编辑器](./combo-editor.md)。

## 伤害：蒙太奇通知

在打中的地方放一个 **Montage Notify**（Add Notify... → **Montage Notify**），**Name** 比如 `Hit`。技能的图表在 **Event On Combo Move Notify** 上收到它：

| 引脚 | 内容 |
| --- | --- |
| **Move**（招式） | 正在播的招式的名字：`Light2` |
| **Notify Name**（通知名称） | 通知的 **Name**：`Hit` |

| 规则 | |
| --- | --- |
| 哪些通知 | 正在播的招式的每个 **Montage Notify**，以及 **Montage Notify Window**（蒙太奇通知窗口）打开时 |
| 在哪 | 运行连招的每一端：玩家的游戏和服务端。对没有技能系统的身体造成的伤害来自服务端那次运行，和[第一个技能](../first-ability.md#_6-做出技能)里一样 |
| 接招点之后 | 被下一招切掉的通知永远不会触发。把打中放在接招点之前 |
| 一个蒙太奇上有好几个 | 按 **Notify Name** 做 **Branch**（分支） |
| 每招伤害不同 | 按 **Move** 做 **Branch** |

沿着刀刃扫过的轨迹打中、而不是从眼睛拉一条线，是攻击窗口的事，它在连招招式里和在任何蒙太奇里一样工作（在战斗一章里讲）。<!-- check: link the combat chapter's attack window page once it exists -->

## 混合

| 设置 | 连招里 0.3 秒的挥砍 | 为什么 |
| --- | --- | --- |
| **Blend In** **Time** | 0.05 | 前一招在这段时间里淡出。太长的话，两次挥砍会糊在一起 |
| **Blend Out** **Time** | 0.1 | 一串的最后一招在这段时间里淡回待机。用默认的 **Blend Out Trigger Time**（混出触发时间），它在结尾前 0.1 秒开始 |

**Blend In** + **Blend Out** 不超过蒙太奇的长度，快招要短得多。见[短蒙太奇](../../animation/montages/blending.md#短蒙太奇)。

## 连招里的其他窗口

这些窗口在连招招式上和在任何蒙太奇上一样工作。变的是「招式」和「技能」指什么：招式就是这个蒙太奇，技能则是整串。

| 窗口 | 设置（默认值） | 在连招里 |
| --- | --- | --- |
| **Interruptible Window** | **Interruptible By**（可被谁打断）：空（条上显示 `Nobody` / `无人`）。只用于蒙太奇，画成绿色 | 说明别的技能什么时候可以切断这一招。蒙太奇上一旦有了它，**Cancel Abilities With Tag**（取消带标签的技能）指了连招技能资产标签的技能，在列出它的窗口之外都会被拒绝；如果它会缓冲，就等着。一个都没有的蒙太奇，什么来取消都会被切断。不问窗口的：什么都不取消的技能（如果它在同一组里播蒙太奇，它自己的蒙太奇照样会切断这一招），以及内置的控制效果。见[取消与缓冲](./cancels-and-buffering.md) |
| **Input Lock Window** | **Locked**（锁住）：**Move**、**Velocity**、**Jump**、**Crouch**；**Move Ends It After**（之后按移动收招）：关；**Steered By**（对谁生效）：**Anyone**（所有人） | 打击期间让身体不动。**Move Ends It After** 结束播放这个蒙太奇的技能：这里就是整串。见下文，以及[蒙太奇里的窗口](../../movement/input/input-in-scripts.md#蒙太奇里的窗口)里的每一行 |
| **Turn Window** | **Turn**（转向）：**Locked**（不能转）；**Rate**（转速）：360；**Warp Target**（扭曲目标）；**Steered By**：**Anyone** | **Locked** 让朝向在打击期间保持不变；在招式开头放一段 **Control Rotation**（跟控制旋转），就能用鼠标瞄准每次挥砍。在蒙太奇的根运动下，开着的 Turn Window 照样会让身体转向；不在窗口里时，由招式自己的 **Turn During Root Motion** 决定。见[转向](../../movement/character-movement/turning.md) |
| 攻击窗口 | （战斗章） | 打中刀刃扫过的东西，每招各自设置。在连招里和在别处一样 |
| **Tag Window**（标签窗口） | **Tag**、**Count** | 一段时间内持有的一个标签，接法的 **Required Tags**（需要的标签）或别的技能可以要求它 |

### 锁输入与下一招

| **Input Lock Window** | 在连招里 |
| --- | --- |
| 在接招点结束，有招式在等 | 下一招在接招点开始，窗口是被切断的、不是走完的：**Move Ends It After** 不会结束这一串 |
| 结束时没有在等的，开着 **Move Ends It After** | 之后的第一个移动键会结束技能：从收招里走开，就结束这一串。下一次点击从 **Entry**（入口）重新开始 |
| 锁住 **Move** | 打击期间身体不能走。如果招式的下一次挥砍要靠移动键瞄准，或者玩家可以在两击之间挪步，就只锁 **Jump** 和 **Crouch** |

## 一个连招招式的全貌

这一节各页做完之后的 `swing`：

| 时间 | **Notifies** 行上 | 在哪加的 |
| --- | --- | --- |
| 0.05 – 0.3 秒 | **Combo Window** `next` | [第一个连招](./first-combo.md#_2-标出窗口) |
| 0.15 秒 | **Montage Notify** `Hit` | [第一个技能](../first-ability.md#_5-在-swing-上标出这一击) |
| 0.2 秒 | **Combo Cancel Point** | [第一个连招](./first-combo.md#_2-标出窗口) |
| 0.2 – 0.3 秒 | **Combo Window** `late`，如果你做了按住出的重击 | [变体：按住左键出重击](./finishers-and-charges.md#变体：按住左键出重击) |
| 0.2 – 0.3 秒 | **Interruptible Window**，**Interruptible By** `ability.dodge` | [例子：闪避取消](./cancels-and-buffering.md#例子：闪避取消) |

**Blend In** 0.05，**Blend Out** 0.1，**Group** `DefaultGroup`。

## 坑

| 现象 | 原因 |
| --- | --- |
| 接法从不走 | 它的 **Window** 指了蒙太奇上没有的窗口：改名了、删了（那一行有红字说明），或者放在了片段里，而不是蒙太奇自己的行上 |
| 下一招要等到结尾 | 没有 **Combo Cancel Point**，或招式的 **Cancel Point** 指了蒙太奇上没有的标记（招式那一行有红字） |
| 挥砍早期的按键没反应 | 它在窗口打开之前就来了。还没打开的窗口不会留住按键 |
| 被提前切掉的招式永远打不中 | **Montage Notify** 在接招点之后 |
| 两次挥砍同时显示 | 招式的蒙太奇在不同的组里，所以新的不会停掉旧的 |
| 玩家在两击之间走动时，这一串结束了 | 有开着 **Move Ends It After** 的 **Input Lock Window**，在点击到来之前就结束了 |
| 闪避永远出不了挥砍 | 蒙太奇上有 **Interruptible Window**，但没有一个列出闪避的资产标签 |
| 闪避任何时候都能切断挥砍 | 闪避的 **Cancel Abilities With Tag** 没指连招技能的资产标签，所以不问任何窗口，它的蒙太奇直接切掉挥砍；或者蒙太奇上根本没有 **Interruptible Window** |
| 蓄力永远放不出去 | 招式的蒙太奇在循环，而出去的接法没有 **Immediate** |
