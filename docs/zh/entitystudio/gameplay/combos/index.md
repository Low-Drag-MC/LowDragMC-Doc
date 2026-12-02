# 连招

**连招**是一招接一招、一次按键接一次按键的一串动作：左键三下挥砍、一记重击收尾、松手放出的蓄力。在 ES 里，连招是一份 **Combo Graph**（连招图）资产，由一个技能从第一次按下一直播到最后一招。这一页讲它由哪些部分组成、连招图怎样挂在技能上、蒙太奇怎样给它定时、多人游戏里谁决定什么，以及每部分在哪一页讲。

<figure><img src="/assets/entitystudio/gameplay/combo-editor-my-light.webp" alt="打开了 my_light 的 Combo Graph 标签页：Graph 窗格上是绿色的 Entry 药丸形块和排成一行的方框 Light1、Light2、Light3，从 Entry 到 Light1 的接法标着 attack，Light1 到 Light2、Light2 到 Light3 的接法标着 attack [next]；Light2 被选中，带橙色边框；右边的 Details 窗格里是它的 Move 各行：Name Light2、Montage swing_back、Play Rate 1、Cancel Point Earliest（蒙太奇上 0.20 秒）、After Its Windows Nothing、Finisher 关、Root Motion Mix Mode Override All、Turn During Root Motion Character Movement's Setting，下面折叠着 Cost, Cooldown and Effects 和 Tags 两组"><figcaption><a href="./first-combo.html">第一个连招</a>里的 <code>my_light</code>：<b>Entry</b> 药丸形块、三个招式和它们之间的接法，选中的 <code>Light2</code> 的各行显示在 <b>Details</b> 里。</figcaption></figure>

## 组成部分

| 部分 | 在画布上 | 是什么 |
| --- | --- | --- |
| **Combo Graph** | 整个标签页 | 一种资产：资源面板 → **Gameplay Abilities**（技能系统）→ **Combo Graph**。通常一个角色的整套招式做一张，这样从一串接到另一串只是多一个箭头 |
| 招式 | 一个方框 | 要播的一个蒙太奇，带自己的名字、消耗、冷却、标签和效果。蒙太奇从头开始整段播放 |
| 接法 | 两个方框之间箭头上的圆形标记 | 「在离开的那一招的这个窗口里，这个输入接到那一招」。一个方框可以有很多根接法，按 **Order**（顺序）逐根尝试 |
| **Entry**（入口） | 药丸形块 | 一串从哪里开始。它的接法说明什么都没在播时，按键会出哪一招 |
| **Combo Window**（连招窗口） | 招式蒙太奇上的紫色窗口 | 蒙太奇上有名字的一段。指了它的接法，只有在它里面按下才会走 |
| **Combo Cancel Point**（接招点） | 招式蒙太奇上的紫色标记 | 下一招从这里开始。在它之前收下的按键会等它；在它之后收下的马上出下一招 |

```mermaid
flowchart LR
    E(["Entry"]) --> L1["Light1：swing"]
    L1 --> L2["Light2：swing_back"]
    L2 --> L3["Light3：swing"]
```

上面这张图就是[第一个连招](./first-combo.md)里的 `my_light`：左键（`input.attack`）从 **Entry** 出 `Light1`，在每次挥砍的 `next` 窗口里点一下，就接到后一招。

## 怎样挂在技能上

连招图自己什么都不做。技能在 **Details**（细节）→ **Triggers**（触发器）→ **Combo Graph** 里指定它，从此就由这一个技能播完整串。

```mermaid
flowchart LR
    P["第一次按下"] --> G["检查技能的门槛"]
    G --> A["技能开始"]
    A --> M["招式播放"]
    M --> N["下一次按键接上"]
    N --> M
    M --> O["最后一招播完"]
    O --> X["技能结束"]
```

| | 发生什么 |
| --- | --- |
| 第一次按下 | 启动技能，和按下任何授予的输入一样。技能自己的门槛（冷却、消耗、**Activation Required Tags**（激活所需标签）、阻止）在这里检查，整串只查一次 |
| 技能自己的图表 | 先从 **Event Activate Ability**（事件激活技能）运行；然后连招从 **Entry** 的接法指定的招式开始。连招技能通常让 **Event Activate Ability** 什么都不连：在那里播的蒙太奇会被第一招切掉，在那里调 **End Ability**（结束技能）会在任何招式播出之前就结束技能 |
| 第一招 | 开始时提交技能：支付技能自己的消耗、开始它的冷却，整串只一次。它的图表不需要 **Commit Ability**（提交技能） |
| 之后的每次按下 | 交给正在进行的连招，而不是重新启动技能。只由连招图判断：接法的窗口、它的 **Required Tags**（需要的标签）/ **Blocked Tags**（挡住的标签），以及下一招的冷却和 **Cost**（消耗） |
| 招式之间 | 技能不结束：下一个蒙太奇直接接手，仍在同一个技能下 |
| 结束 | 最后一招播完、没有排着的，技能就结束。或者被什么切断：盖上来的另一个蒙太奇、取消它的闪避、眩晕 |
| 每招要做的事 | 技能的图表收到四个入口：**Event On Combo Move Starting**（事件连招招式即将开始时）、**Event On Combo Move Started**（事件连招招式开始时）、**Event On Combo Move Notify**（事件连招招式通知时）、**Event On Combo Move Ended**（事件连招招式结束时）。其中 **Event On Combo Move Notify** 对应正在播的招式上的 **Montage Notify**（蒙太奇通知），伤害就放在这里 |

启动技能的那条授予，要在它的 **Input Tags**（输入标签）里列出连招图的接法用到的每个输入标签：`input.attack`，加入重击终结招之后还有 `input.attack.heavy`。连招只听得到授予列出的那些标签的按键。见[授予与激活](../abilities/granting-and-activation.md#输入标签)。

::: warning `/es ability activate` 不会启动连招
这条命令启动技能时没有按键，连招就没有可走的 **Entry** 接法。所以它会拒绝连招技能，提示 `is a combo ability and was not started`：`a combo ability starts from a press — use its key, or Try Activate Combo At`。请按键，或在脚本里用 **Try Activate Combo At**（尝试从某招激活连招）从指定名字的招式开始。
:::

闪避、格挡和受击反应仍是各自独立的技能。它们切断连招的方式，和任何技能切断另一个技能一样：它们的 **Cancel Abilities With Tag**（取消带标签的技能）写上连招技能的 **Asset Tags**（资产标签），蒙太奇上的 **Interruptible Window**（可被打断窗口）说明什么时候可以切。见[取消与缓冲](./cancels-and-buffering.md)。

## 谁定时机：蒙太奇

连招图说明哪招接哪招；蒙太奇说明什么时候接。每个招式播一个蒙太奇，时机就放在那个蒙太奇自己的 **Notifies**（通知）行上：

| 在招式的蒙太奇上 | 说明 | 页面 |
| --- | --- | --- |
| **Combo Window** | 按键什么时候对指了它的接法算数 | [连招用的蒙太奇](./montages-for-combos.md#连招窗口) |
| **Combo Cancel Point** | 下一招从哪里开始 | [连招用的蒙太奇](./montages-for-combos.md#接招点) |
| **Montage Notify** | 打中的那一刻：技能的图表以 **Event On Combo Move Notify** 收到它 | [连招用的蒙太奇](./montages-for-combos.md#伤害：蒙太奇通知) |
| **Interruptible Window** | 闪避或格挡什么时候可以切断这一招 | [取消与缓冲](./cancels-and-buffering.md) |
| **Input Lock Window**（锁输入窗口）、**Turn Window**（转向窗口） | 招式期间身体能不能走、跳或转身 | [连招用的蒙太奇](./montages-for-combos.md#连招里的其他窗口) |

蒙太奇的**分段**不属于连招图：一个招式就是一整个蒙太奇。带分段的蒙太奇，在它的招式正在播时，照它自己的分段链播。

一次 0.3 秒的挥砍，`next` 窗口从 0.05 秒到结尾，接招点在 0.2 秒：

| 点击时间 | 结果 |
| --- | --- |
| 0 – 0.05 秒 | 什么都不做：太早了，也不会留到之后 |
| 0.05 – 0.2 秒 | 等着；下一招在 0.2 秒开始 |
| 0.2 – 0.3 秒 | 马上出下一招 |
| 挥砍结束后 | 连招已经随这次挥砍结束：这一下从 **Entry** 重新起手 |

## 一次按键怎样过规则

每次按键都按三样东西判断：连招图、正在播的招式，以及它的蒙太奇播放头在哪。

```mermaid
flowchart TD
    P["按下"] --> M["有招式在播？"]
    M --> E["没有：Entry 的接法出一招"]
    M --> W["自己的接法，窗口开着"]
    M --> K["自己的键，没有窗口开着"]
    M --> X["别的键"]
    W --> C["接招点之前：等着"]
    W --> N["接招点之后，或立刻接：马上"]
    K --> D["窗口还没过：什么都不做"]
    K --> A["窗口已过：看「窗口过了再按」"]
    X --> F["Entry 的接法，在接招点"]
```

| 情况 | 发生什么 |
| --- | --- |
| 什么都没在播 | 按 **Order** 试 **Entry** 对这个输入的接法：第一根标签条件满足、目标招式不在冷却、身体又付得起它的 **Cost** 的接法，出它的招式。一根都没有：什么都不开始 |
| 正在播的招式有一根接法接这个输入，而且它的 **Window**（窗口）开着 | 在招式的接招点之前：等在那里，下一招在接招点开始。在接招点或之后：马上。开着 **Immediate**（立刻接）的接法，不管播放头在哪都马上接 |
| 是这一招自己的键之一（它自己的接法用的键，或 **Entry** 出它用的键），但现在没有接法能接 | 什么都不做，直到那些接法的每个窗口都关了、接招点也过了。之后看这一招的 **After Its Windows**（窗口过了再按）：**Nothing**（不算）、**Back to Entry**（回入口）或 **Itself (Loop)**（自身（循环）） |
| 别的键 | **Entry** 对这个键的接法，在正在播的招式的接招点开始：轻挥砍中按下重击，会等这次挥砍，然后接上。标了 **Finisher**（终结招）的招式不行 |
| 一次按键在等时又按一次 | 什么都不做：只有第一次排入接招点的按键算数 |
| 没有接法匹配 | 什么都不做；招式继续播，播完时没有排着的，连招就结束 |

上表说的是 **Press**（按下）。接法也可以在松开键时接（**Release**（松开），带 **Min Held**（至少按住）），或在键还按着时接（**Held**（按住着））。全部规则和时间线见[下一招怎么选](./choosing-the-next-move.md)。

::: info 输入标签要完全匹配
`input.attack.heavy` 走不了填着 `input.attack` 的接法。当作按下发来的 Gameplay 事件例外：填着它自己的标签、或它上级标签的接法，它都能走。
:::

## 谁决定什么

在玩家的身体上，连招是预测的，和任何 **Local Predicted**（本地预测）技能（默认）一样：什么都不等服务端。

```mermaid
flowchart LR
    K["点击"] --> J["玩家的游戏判断"]
    J --> P["下一招马上播"]
    J --> S["告诉服务端"]
    S --> R["服务端再判断一次"]
    R --> Y["同意：同一招"]
    R --> U["拒绝：招式收回"]
```

| 端 | 做什么 |
| --- | --- |
| 玩家的游戏 | 按自己的播放头判断每次按键，用新的预测键马上播下一招。告诉服务端：哪个输入、在哪一招的什么位置按的、走的是哪根接法 |
| 服务端 | 用同样的规则把这些按键再判断一次，判断点是玩家的游戏说的按下位置，但用的是服务端身体上的标签和冷却。玩家的播放头比服务端自己的领先时，允许 0.25 秒，而且必须选中同一根接法 |
| 服务端不同意 | 还在等接招点的按键被丢掉，招式继续播。玩家的游戏已经开始的招式被收回，连招结束 |
| 其他玩家的游戏 | 看到的是服务端播的蒙太奇 |
| 生物、放置的 NPC、服务端运行的连招 | 没有预测：每次按键都由服务端自己判断 |

细节、日志行和调试器见[多人游戏与调试](./multiplayer-and-debugging.md)。

## 连招图不做的事

| 它不做 | 改用 |
| --- | --- |
| 在接法上检查属性 | 接法只检查标签（**Required Tags**、**Blocked Tags**），外加下一招的冷却和 **Cost**。要检查什么，就给一个标签 |
| 从蒙太奇的某个分段开始一招 | 一个招式是一整个蒙太奇，从头播。每招做一个蒙太奇 |
| 在画布上显示正在播哪一招 | 看 **F3 + E** 或 `/es debugger` 里技能的任务行 |
| 预览一串 | 编辑器没有播放按钮：进游戏试 |

## 本节用到的词

| 词 | 意思 |
| --- | --- |
| 招式 | 连招图里的一个方框：一个蒙太奇，整段播放 |
| 接法 | 箭头上的标记：一个输入，从一招（或 **Entry**）接到另一招 |
| 一串 | 从 **Entry** 的一次起手开始、一招接一招：Light1、Light2、Light3 |
| 窗口 | 招式蒙太奇上的 **Combo Window**：按键什么时候对指了它的接法算数 |
| 接招点 | 招式蒙太奇上的 **Combo Cancel Point**：下一招从哪里开始 |
| 排着 | 在接招点之前收下、等着接招点的按键 |
| 自己的键 | 正在播的招式自己的接法用的键，或 **Entry** 出它用的键 |
| 终结招 | 直到它结束为止，除了它自己的接法什么都接不上的招式 |

## 本节内容

| 页面 | 内容 |
| --- | --- |
| [第一个连招](./first-combo.md) | 左键三连轻击，在 `my_character` 上一步步做 |
| [连招图编辑器](./combo-editor.md) | 标签页、画布、招式和接法的每一行 |
| [下一招怎么选](./choosing-the-next-move.md) | 按下、**Release** 和 **Held**、窗口、接招点、排入、**Immediate**、**Order**、**After Its Windows**、**Finisher**、别的键；时间线 |
| [终结招、按住与蓄力](./finishers-and-charges.md) | 单独一个键上的重击终结招、按住出的重击，以及松手放出的蓄力 |
| [连招用的蒙太奇](./montages-for-combos.md) | 每个招式的蒙太奇需要什么，以及连招里的其他窗口 |
| [冷却、消耗与标签](./cooldowns-costs-and-tags.md) | 每招的冷却和消耗、**Start Effects**（开始时效果）、招式持有和取消的标签；技能自己的消耗和冷却 |
| [取消与缓冲](./cancels-and-buffering.md) | 切断一串的闪避、一直留到收招的按键、控制效果 |
| [多人游戏与调试](./multiplayer-and-debugging.md) | 预测和服务端的判断、服务端运行的连招、调试器、日志、症状 |
| [Java 中的连招](../java/combos.md) | 在代码里构建和注册连招图、技能的钩子 |

刚开始？[第一个连招](./first-combo.md)从零做一个。它要用到[第一个技能](../first-ability.md)里 `my_attack` 的那些部件。
