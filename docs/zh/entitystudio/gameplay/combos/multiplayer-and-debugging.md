# 多人游戏与调试

玩家的连招是预测的：玩家的游戏立刻选出并播放每一个下一招，服务端跟在后面，把每次按键再判断一遍。这一页讲每一端做什么、服务端的规则以及它给玩家领先留的余量、服务端拒绝时会发生什么、由服务端运行的连招（生物的、AI 的）、怎样在调试器里看连招、日志行，以及一张现象表。

## 谁做什么

```mermaid
flowchart LR
    K["按键"] --> J["玩家的游戏判断"]
    J --> P["下一招立刻播放"]
    J --> T["告诉服务端"]
    T --> H["服务端先拿着"]
    H --> R["服务端再判断一遍"]
    R --> Y["同一根接法：同一招"]
    R --> N["拒绝：收回"]
```

| 哪一端 | 做什么 |
| --- | --- |
| 玩家的游戏 | 用[下一招怎么选](./choosing-the-next-move.md)里的规则，按自己的播放头判断每次按键。它接受的按键在一个新的预测键下播放：立刻播，排着的则在接招点播。它马上告诉服务端：哪个输入（松开时还有按了多久）、是在哪一招里按的、那一招的播放头在哪、走了哪根接法 |
| 玩家的游戏，排着的按键 | 立刻告诉服务端一次，等排着的那一招真正开始时再告诉一次 |
| 服务端，对玩家的连招 | 从不自己判断按键：它按玩家按下的顺序接过这些按键，每一个都重新判断一遍，见下文 |
| 服务端，对没人操控的身体 | 每次按键都自己判断：没有预测，也不用等什么 |
| 其他玩家的游戏 | 播放服务端播放的蒙太奇，和任何技能蒙太奇一样。它们不持有任何招式的标签 |

这是技能的 **Net Execution Policy**（网络执行策略）在起作用：默认的 **Local Predicted**（本地预测）是唯一一种由玩家的游戏判断按键的策略。见[两端：预测与裁定](../abilities/index.md#两端：预测与裁定)。

## 服务端的判断

对玩家的游戏发来的每次按键，依次问：

| # | 服务端问 | 不是的话 |
| --- | --- | --- |
| 1 | 它是在服务端正在播放的这一招里按的吗？ | 是在服务端还没接到的一招里按的：等服务端接到那一招。是在服务端从来没去过的一招（它拒绝过的那一招）里按的：拒绝 |
| 2 | 服务端自己的播放头离得够近吗？玩家的播放头会比服务端的领先，大约是消息在路上花的时间 | 领先超过 0.25 秒：服务端把这次按键最多拿住 1 秒，等自己的播放追上来，然后拒绝它。这期间玩家的游戏发来的任何别的东西（另一个技能、一次结束、一条蒙太奇消息、一次输入）都会让拿着的按键立刻得到答复：它们是在那之前按的 |
| 3 | 用同样的规则，在玩家的游戏给出的播放头位置上，用服务端身体持有的标签、冷却和属性，它们会走同一根接法吗？ | 拒绝。通常是因为玩家的游戏还没收到的冷却或标签；服务端身体付不起某一招的 **Cost**（消耗）是另一个原因 |
| 4 | 对指定了窗口的接法：服务端自己的播放没有越过那个窗口的结尾 0.25 秒以上吗？ | 拒绝：这次按键对服务端来说来得太晚了 |
| 5 | 它拿着的这个玩家的按键少于 8 个吗？ | 第 9 个被拒绝 |

通过的按键用玩家的预测键接下去，所以服务端的这一招会被认作玩家的游戏已经在播的那一招。如果玩家的游戏是立刻接的（在接招点之后按、**Immediate**（立刻接）接法），服务端也立刻接；否则在服务端自己的接招点接，或者在玩家的游戏说它已经开始这一招时接，看哪个先到。

| 另外 | |
| --- | --- |
| 在服务端播完、后面没有排着东西的招式 | 服务端结束连招之前再多等最多 0.25 秒：玩家的游戏在结尾前刚按下的一次按键可能还在路上。这期间调试器显示 ` (played out)`；在单人世界里，只显示一到三个 tick |
| 0.25 秒 | 和服务端给玩家在 **Interruptible Window**（可被打断窗口）里开始技能的余量是同一个：两者共用一个设置（在 Java 里是 `AbilitySystemSettings.interruptWindowSlackSeconds`） |
| 标签、冷却和消耗 | 按服务端身体持有的来判断。招式的冷却和 **Cost** 在两端都会加上，所以玩家的游戏会自己拒绝冷却中的招式或付不起的招式，不用去问 |

## 服务端拒绝时

| 那次按键当时 | 在玩家的游戏里 |
| --- | --- |
| 还排着，等接招点 | 被丢掉。这一招继续播，后面什么都不接 |
| 已经播了：玩家的游戏已经接到了下一招 | 连招在玩家的游戏里结束。在那一招的预测键下做的事都被收回：蒙太奇淡出，这一招的 **Cost**、冷却和 **Start Effects**（开始时效果）都被收回。服务端也会拒绝在它之后按下的每一次按键 |

不管哪种，这一串都结束了：下一次按键从 **Entry**（入口）开始新的一串。

## 每一端自己留着的东西

| 东西 | 在哪 |
| --- | --- |
| 招式的 **Owned Tags**（持有标签）和 **Committed Tags**（出手段标签） | 在运行连招的每一端各自持有：玩家的游戏和服务端。不发送；其他玩家的游戏从不持有它们 |
| 招式的 **Cost**、冷却和 **Start Effects** | 在这一招的预测键下加上：玩家那边是立刻做出的预测，服务端那边是真的。被拒绝时随这一招一起收回 |
| 技能自己的 **Cost** 和 **Cooldown**（冷却） | 整串只付一次，在第一招开始时，用开始这一串的那次按键：玩家那边是立刻做出的预测，服务端那边是真的。服务端拒绝这次开始时，随之一起收回 |
| **Event On Combo Move Starting**（事件连招招式即将开始时） | 在这一招的预测键之外运行，每一端都运行。每一招要做的事放在 **Event On Combo Move Started**（事件连招招式开始时）或 **Event On Combo Move Notify**（事件连招招式通知时）里；即将开始只留给这一招怎么播（**Set Combo Move Turn**（设置连招招式转向）） |
| **Event On Combo Move Notify** | 在每个播放这一招的一端，**Montage Notify**（蒙太奇通知）触发时收到。伤害通过 **Ability**（技能）文件夹里的 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果）来应用：它只在服务端才能打到没有技能系统的身体，和[第一个技能](../first-ability.md)里一样 |
| 技能的 **Activation Owned Tags**（激活时拥有的标签） | 和任何技能一样：两端都持有，并发给所有人 |

## 由服务端运行的连招

生物、放置的 NPC，或者带连招技能的 boss：没有谁的游戏跑在服务端前面，所以服务端就是操控它的那一端，每次按键都自己判断。

| 驱动方式 | 做什么 | 说明 |
| --- | --- | --- |
| **Press Input Tag**（按下输入 Tag）、**Release Input Tag**（松开输入 Tag） | 和按键做的一样：按下这个标签会开始连招，或者交给正在运行的连招；松开会带着按了多久交给它 | 授予的 **Input Tags**（输入标签）必须列出这个标签。**Held**（按住着）接法在标签按着期间看得到它：可以用 **Is Input Tag Held**（输入 Tag 是否按着）查 |
| 用 **Send Gameplay Event To Actor**（向 Actor 发送 Gameplay 事件）发一个 **Press**（按下）接法接受的标签 | 一次按下，由这个标签或它上级标签上的接法接住 | **Release**（松开）和 **Held** 接法从不响应事件。图表响应哪些事件，跟着图表最后一次保存的样子走：改了它的输入之后不用重新授予 |
| **Try Activate Combo At**（尝试从某招激活连招） | 引脚 **Ability Tags**（技能标签）和 **Move**（招式）。从指定的招式开始连招，或者让正在运行的连招现在就接到它 | 图里没有的招式、冷却中的招式、身体付不起 **Cost** 的招式会被拒绝。开始时仍然会问技能的门槛。返回是否成功 |
| **Get Combo Move**（获取连招当前招式） | 引脚 **Ability Tags**。正在播放的招式的名字，或者空 | **Ability Tags** 为空：身体上的任何连招 |

| 玩家身体上的策略 | 玩家的游戏里的按键 |
| --- | --- |
| **Local Predicted**（默认） | 在那里判断，如上 |
| **Server Initiated**（服务端发起）、**Server Only**（仅服务端） | 开始不了它：日志会说一次。在服务端按下标签（服务端脚本里的 **Press Input Tag**），或者在那里发事件 |
| **Local Only**（仅本地） | 只在玩家的游戏里判断和播放；服务端从不运行它 |

| 限制 | |
| --- | --- |
| 在玩家的预测连招上用 **Try Activate Combo At** | 可以从某一招开始它（在那个玩家的游戏里，那里可以开始它），但不能让正在运行的连招跳转：服务端永远不会知道这次跳转。它返回 false |
| `/es ability activate` | 拒绝连招技能，因为它会在没有按键、从 **Entry** 也拿不到任何东西的情况下开始：`'…' is a combo ability and was not started on …: a combo ability starts from a press — use its key, or Try Activate Combo At` |
| 状态树 | 没有连招任务：在任务的图表里用 **Try Activate Combo At** |

## 观察连招

**F3 + E**，或者 `/es debugger` → 这个身体 → **Ability System**（技能系统）：**Abilities**（技能）一块显示正在运行的连招和它的任务行。这些是服务端的读数，每秒更新五次。

| 行 | 含义 |
| --- | --- |
| `my_combo  ▶ running  [input.attack]` | 连招技能正在运行：一串，从第一招到结束。方括号里是它的授予列出的输入标签（[终结招、按住与蓄力](./finishers-and-charges.md)加上 **R** 之后是 `[input.attack]  [input.attack.heavy]`） |
| `      run 1`、`      run 2` | 只在技能同时运行不止一份时出现：每份运行的任务列在它自己的那一行下面。只有一份运行时没有这一行 |
| `        Combo: Light2 @ 0.15` | 这份运行在等的任务：正在播放的招式，以及它的蒙太奇在服务端的播放头位置，单位是秒 |
| `        Combo: Light2 @ 0.15 → Light3` | 有一次按键排着：`Light3` 在 `Light2` 的接招点开始 |
| `        Combo: Light3 @ 0.30 (played out)` | 这一招在服务端播完了；它把连招再留最多 0.25 秒，等玩家晚到的按键。在单人世界里这一行只显示一到三个 tick |
| `my_dodge  — what it would cancel is outside the windows that let it  [input.dodge]` | 闪避被挥砍的 **Interruptible Window** 拒绝了。设了 **Buffer When Outside a Window**（窗口外被挡住时缓冲）时，按键等待期间这一行一直在 |

<figure><img src="/assets/entitystudio/gameplay/combo-debugger-task-line.webp" alt="一串进行到一半时的 F3 + E 卡片：Effects 下，es:cooldown 3 秒中剩 1.35 秒，授予 cooldown.my.heavy；Abilities 下，my_combo 正在运行，带着 [input.attack] 和 [input.attack.heavy]，下面是任务行 Combo: Light2 @ 0.15 → Light3，还有 my_dodge [input.dodge]"><figcaption>一串进行到一半，刚出过一次重击：任务行带着一次排着的按键，Effects 下是重击的冷却。</figcaption></figure>

| 别处 | 显示 |
| --- | --- |
| **Effects**（效果） | 招式的冷却，显示为 `es:cooldown`，下面一行是 `grants cooldown.my.heavy`；持续性的 **Start Effects** |
| **Tags**（标签） | 招式的 **Owned Tags** 和 **Committed Tags**，在服务端持有期间显示，标着 `[server only]`：`Heavy` 播放时是 `state.super_armor  [server only]` |
| `/es attr @s` | 一串运行期间，`my_combo` 显示为 `[waiting]` |
| 蒙太奇编辑器 | 预览的播放头经过 **Combo Window**（连招窗口）时，窗口会亮起 |
| `/es ability globalscale 0.5` | 一串里的每一招都以半速播放，和每个 **Play Montage And Wait**（播放蒙太奇并等待）的蒙太奇一样，方便慢慢看：窗口和接招点仍在蒙太奇上相同的时间出现。**Play Anim And Wait**（播放动画并等待）不受影响。`/es ability globalscale 1` 恢复 |

| 没有的 | 代替的办法 |
| --- | --- |
| 玩家自己预测的那一串 | 调试器显示的是服务端的：它读到的播放头比玩家屏幕上的落后 |
| 在连招编辑器画布上高亮正在播放的招式 | 看任务行 |
| 连招编辑器里的播放按钮 | 到游戏里试 |

## 日志

每一行都以 `[es]` 开头，每次游戏会话只写一次。

| 行 | 含义 |
| --- | --- |
| `the ability '…' names the combo graph '…', which its library does not have; it does nothing` | **Combo Graph**（连招图）指向一个不存在的图：技能在开始时被取消 |
| `the ability '…' names the combo graph '…', which this library does not have; nothing presses it` | 同一个问题，在技能被授予时发现：不会有事件到达它 |
| `the combo ability '…' was started with no press and no move — started by a press its graph takes, or at a move with Try Activate Combo At; it does nothing` | 被脚本按名字或按标签开始，没有按键：用按键，或者用 **Try Activate Combo At** |
| `the combo of '…' was asked to start at '…', which its graph has no move called` | **Try Activate Combo At** 给了一个图里没有的名字：名字要完全一致 |
| `the combo of '…' could not play the montage '…' of its move '…'; the combo ends` | 这一招没有蒙太奇，或者蒙太奇不在资源库里，或者身体没有可以播放它的 **Animation Blueprint**（动画蓝图） |
| `the combo ability '…' runs on the server, so an input tag pressed on a client cannot start it — run it locally predicted, or press the tag on the server` | 玩家身上 **Server Initiated** 或 **Server Only** 的连招，被按键按下 |
| `the combo ability '…' is started where its player is, so an input tag pressed on the server cannot start it — press the tag on the player's client` | 在服务端对玩家的 **Local Predicted** 连招用了 **Press Input Tag** |

其他玩法日志行见[调试玩法框架](../debugging.md#日志)。

## 现象

| 现象 | 看哪里 | 可能的原因 |
| --- | --- | --- |
| 第一下点击没反应 | **Abilities** 行；授予的 **Input Tags** | 授予没有列出 `input.attack`；**Entry** 在这个输入上没有接法，或者它通往的招式在冷却中、付不起、或者 **Required Tags**（需要的标签）不满足；技能的某个门槛拒绝了它，包括技能自己的冷却或 **Cost**（原因写在那一行上） |
| 第二下点击没反应 | 接法的 **Window**（窗口）；蒙太奇 | 在窗口打开之前点的（这次按键不会保留）；接法指了一个蒙太奇上没有的窗口，它永远不会打开（接法的 **Window** 行下面会标红）；**Combo Window** 放在了片段上，而图不读片段 |
| 下一下挥砍要等上一下播完 | 招式的 **Cancel Point**（接招点） | 蒙太奇上没有 **Combo Cancel Point**（`Plays out (the montage marks none)`），或者指了一个蒙太奇上没有的接招点（标红） |
| 连按会把这一串打断 | 窗口 | 只有第一次排入的按键算数；自己的键在没有窗口接、而窗口又还没过的时候按，什么也不做；见[下一招怎么选](./choosing-the-next-move.md) |
| 一下挥砍开始了，又马上淡出，这一串结束 | 服务端那边 | 服务端拒绝了这次按键：只有它知道的冷却或标签，或者玩家的游戏比某个窗口领先了 0.25 秒以上。连接卡、窗口又短时常见 |
| 最后一下挥砍在服务端比屏幕上晚一点结束 | | 服务端为晚到的按键等的那 0.25 秒 |
| 没有伤害 | 技能的图表 | 伤害挂在 **Play Montage And Wait** 的 **On Notify Begin**（通知开始时）上：连招没有这个，要用 **Event On Combo Move Notify**；通知不是 **Montage Notify**，或者它的名字和图表检查的不一样 |
| 挥砍互相打架，或者这一串从来开始不了 | **Event Activate Ability**（事件激活技能） | 它播放了蒙太奇，或者走到了 **End Ability**（结束技能） |
| 其他玩家看不到招式的标签 | | **Owned Tags** 和 **Committed Tags** 不发送 |
| 生物的连招用 **Press Input Tag** 从来开始不了 | 授予 | 它的 **Input Tags** 没有列出这个标签；或者脚本是在玩家的游戏里运行的，而不是在服务端 |
