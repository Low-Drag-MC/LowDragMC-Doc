# 取消与缓冲

闪避、格挡和受击反应都是独立的技能，不是连招图里的招式。它们切断一串连招，和一个技能切断另一个技能是一样的；什么时候可以切，由正在播放的那一招的蒙太奇说了算。这一页讲一次按键可以在哪两种队列里等、**Interruptible Window**（可被打断窗口）、**Buffer When Outside a Window**（窗口外被挡住时缓冲）、`my_character` 上的闪避取消、为什么出伤时按下的闪避会赢过已经排着的挥砍、怎样保护冲刺不被攻击打断，以及其他所有会让连招提前结束的东西。

## 两种队列

| | 连招内部 | 技能之间 |
| --- | --- | --- |
| 等的是什么 | 下一招的按键，在正在播放的招式的接招点之前按下 | 另一个技能（闪避）的按键，因为正在播放的招式暂时还不能被切断而被拒绝 |
| 等什么 | 招式的 **Combo Cancel Point**（接招点），下一招从那里开始 | 招式蒙太奇上放它进来的 **Interruptible Window** |
| 等多久 | 一直等到接招点：没有时间限制 | 另一个技能的 **Buffer When Outside a Window**，0 到 5 秒 |
| 能等几个 | 只有第一次按键；等待期间再按什么也不做 | 每个身体一个：新的等待中的按键替换旧的 |
| 在哪设置 | 不用设置：每个连招都是这样工作的，见[下一招怎么选](./choosing-the-next-move.md) | 蒙太奇上的 **Interruptible Window**，以及另一个技能的 **Cancel Abilities With Tag**（取消带标签的技能）和 **Buffer When Outside a Window** |

## 切断一招

让闪避切断挥砍，要在两边各设一项：

| 哪一边 | 行 | 说明 |
| --- | --- | --- |
| 负责切断的技能（`my_dodge`） | **Cancel Abilities With Tag**（在 **Details**（细节）→ **Other Abilities**（其他技能）里） | 它开始时结束哪些正在运行的技能，按它们的 **Asset Tags**（资产标签）算：`ability.attack` 会结束 `my_combo` |
| 被切断的招式（它的蒙太奇） | **Interruptible Window**，以及 **Interruptible By**（可被谁打断） | 什么时候可以结束它、哪些技能可以，按那些技能的 **Asset Tags** 算 |

| 正在播放的招式的蒙太奇上 | 会取消它的技能 |
| --- | --- |
| 没有 **Interruptible Window** | 什么时候按都能开始，并切断这一招 |
| 有一些 | 只有播放头处在某个窗口里、并且这个窗口的 **Interruptible By** 列出了它的某个 **Asset Tags** 时才能开始。在窗口外会被拒绝；设了缓冲的话就等着 |
| 有一个 **Interruptible By** 为空的窗口 | 在这个窗口的整段里都被拒绝，在其他窗口之外也一样：那里什么都切不断这一招。它在时间轴上的条显示 `Nobody`（无人） |
| 有窗口，但没有一个列出受击反应 | 每个会取消它的受击反应技能都被拒绝：这一招挨什么打都不退缩 |

| 规则 | |
| --- | --- |
| 父标签也算 | **Interruptible By** 填 `ability.dodge`，放进来的是 `ability.dodge` 和它下面的每个标签：`ability.dodge.roll` 也算 |
| 只在蒙太奇上 | **Interruptible Window** 只在蒙太奇编辑器里提供，并且只从蒙太奇自己的 **Notifies**（通知）行读取 |
| 哪个蒙太奇 | 身体为正在驱动它动画的那个技能所播放的蒙太奇：在连招里，就是正在播放的招式的那个 |
| 管的是谁 | 只管正在开始、并且它的 **Cancel Abilities With Tag** 会结束正在播放的那个技能的技能。什么都不取消的技能不会被询问；效果的 **Cancel Abilities with Tags**（按标签取消技能，比如眩晕）、招式自己的 **Cancel Abilities with Tag**（取消带这些标签的技能）、`/es ability cancel` 也都不会 |
| 被拒绝时 | 调试器的 **Abilities**（技能）行显示 `what it would cancel is outside the windows that let it`；在 Java 里是 `ability.activate_fail.interrupt_window` |

```mermaid
flowchart TD
    P["按下 V"] --> C["会取消这一招吗？"]
    C --> S["不会：开始"]
    C --> W["会：窗口放它进来吗？"]
    W --> Y["放：开始，这一招被切断"]
    W --> B["不放：有缓冲吗？"]
    B --> R["0：拒绝"]
    B --> Q["等窗口打开"]
```

## 窗口外被挡住时缓冲

在负责切断的那个技能上：**Details** → **Other Abilities** → **Buffer When Outside a Window**。

| 规则 | |
| --- | --- |
| 默认 | 0：窗口外的按键直接被拒绝 |
| 范围 | 0 到 5 秒 |
| 什么会等 | 只有因为在窗口外而被拒绝的按键。因为冷却、消耗、标签或别的原因被拒绝的，就此作罢 |
| 等待期间 | 如果在给定的秒数内有一个放它进来的窗口打开，它在那一刻开始；否则被丢掉 |
| 一次一个 | 一个身体只留一个等待中的按键。新的一个（不管是哪个技能的）会顶替它 |
| 终于开始时 | 所有检查重新问一遍：等完之后发现自己在冷却、或者被某个标签挡住的按键，会被丢掉 |
| 在玩家的身体上 | 两端都等：玩家的游戏立刻告诉服务端它在等，两端各自在自己的播放头到达窗口时开始它，用同一个预测键 |

## 例子：闪避取消

**V** 上的 `my_dodge` 在轻击的收招段切断挥砍；出伤时按下的 **V** 会在收招开始时出来。

**你需要：**

| 什么 | 来自 |
| --- | --- |
| **V** 上的 `my_dodge`，用 **Play Montage And Wait**（播放蒙太奇并等待）播放 `dash` | [例子 2：有冷却的闪避](../abilities/costs-and-cooldowns.md#例子-2：有冷却的闪避) |
| 运行 `my_light` 的 `my_combo`，**Asset Tags** 为 `ability.attack`；蒙太奇 `swing` 和 `swing_back`，各在 0.2 秒处有一个 **Combo Cancel Point** | [第一个连招](./first-combo.md) |
| 可选：重击终结招的蒙太奇 `heavy` | [终结招、按住与蓄力](./finishers-and-charges.md) |

如果你做过[例子 4：出手段里不能闪避](./cooldowns-costs-and-tags.md#例子-4：出手段里不能闪避)，先把 `state.committed` 从 `my_dodge` 的 **Activation Blocked Tags**（激活阻止标签）里拿掉（招式的 **Committed Tags**（出手段标签）可以留着）。因为标签造成的拒绝是最终结果：它还在的话，出伤时按的 **V** 会被丢掉，而不是等到收招。

1. **窗口**。打开 `swing`。在 **Notifies** 行上，右键一条轨道 → **Add Notify State...**（添加通知状态...）→ **Interruptible Window**，从 0.2 秒（接招点）到结尾 0.3 秒。在 **Inspector**（检视面板）里：**Interruptible By** → **+** → `ability.dodge`。**Save**（保存）。`swing_back` 也一样；`heavy` 则从它的接招点到结尾。
2. **闪避**。打开 `my_dodge`。**Details** → **Other Abilities**：

| 行 | 设为 |
| --- | --- |
| **Cancel Abilities With Tag** | `ability.attack` |
| **Buffer When Outside a Window** | 0.3 |
| **Block Abilities With Tag**（阻止带标签的技能） | `ability.attack` |

3. **Save**，然后在你的世界里 `/es reload`。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-dodge-cancel.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-dodge-cancel.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-dodge-cancel.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-dodge-cancel.en.vtt" srclang="en" label="English">
</video>
<figcaption>挥砍后段按 V，立刻冲刺；出伤时按 V，会等到收招（卡片上 my_dodge 那一行说明了原因）；Light2 排着时按 V，冲刺占了接招点，Light2 不会出；冲刺中点击什么也不做。最后是 swing 在编辑器里的 Interruptible Window。</figcaption>
</figure>

| 为什么 | |
| --- | --- |
| 窗口从接招点开始 | 这是收招段：这一击已经打中了。从接招点开始，也让等待中的闪避恰好在排着的挥砍要开始的那一刻进来，见[等待中的闪避赢过排着的挥砍](#等待中的闪避赢过排着的挥砍) |
| **Interruptible By** 填 `ability.dodge` | 这是 `my_dodge` 的 **Asset Tags**。你自己的、会取消 `ability.attack` 的受击反应技能，现在在整段挥砍里都会被拒绝 |
| **Cancel Abilities With Tag** 填 `ability.attack` | 没有它，挥砍的窗口根本不会被询问：`dash` 随时都会从挥砍手里抢走身体，照样结束连招 |
| **Buffer When Outside a Window** 填 0.3 | 一次挥砍是 0.3 秒：出伤时任何时候按的 **V** 都会留到收招。在 `heavy` 里，比它的窗口早 0.3 秒以上按的 **V** 会被丢掉 |
| **Block Abilities With Tag** 填 `ability.attack` | 反过来的情况，见[保护冲刺不被攻击打断](#保护冲刺不被攻击打断) |

| 你做 | 结果 |
| --- | --- |
| 左键，0.2 秒后按 **V** | 立刻冲刺；挥砍被切断，`my_combo` 结束 |
| 左键，0.2 秒前按 **V** | 这一击照样打中；到 0.2 秒时冲刺出来 |
| 左键两次（第二次排入 `Light2`），然后在 0.2 秒前按 **V** | 到 0.2 秒时冲刺出来，`Light2` 不会出 |
| `my_dodge` 冷却中，在挥砍里按 **V** | 什么也没有：冷却造成的拒绝是最终的，不会等 |
| 什么都没在播放时按 **V** | 冲刺，和以前一样 |
| 冲刺中按左键 | 什么也没有：`my_dodge` 运行时阻止 `ability.attack`。冲刺结束后的第一下点击才会挥出 |

<!-- check: verify in game, in a dedicated-server world: a V pressed in the first 0.2 s of a swing starts the dash at 0.2 s on the player's game and on the server alike, with nothing pulled back; with Light2 queued, Light2 never starts on either side -->

## 等待中的闪避赢过排着的挥砍

在一招的接招点，按这个顺序：

| # | 在接招点 |
| --- | --- |
| 1 | 放掉这一招的 **Committed Tags** |
| 2 | 尝试一个正在等待、而这里打开的 **Interruptible Window** 正好放它进来的按键：闪避开始，它的 **Cancel Abilities With Tag** 结束连招 |
| 3 | 如果连招还在继续，排着的下一招开始 |

所以玩家按闪避，就能收回一下已经排入的挥砍：闪避先走，排着的挥砍随着被闪避结束的连招一起作废。

| 时间 | 左键、左键、**V** |
| --- | --- |
| 0.00 秒 | `Light1` 开始 |
| 0.08 秒 | 在 `next` 里、接招点之前点击：`Light2` 排入，等到 0.2 秒 |
| 0.12 秒 | **V**：被拒绝（窗口 0.2 秒才开），开始等待 |
| 0.15 秒 | `Hit`：这一击打中 |
| 0.20 秒 | 接招点：等着的闪避先走，切断 `my_combo`；`Light2` 不会出 |

窗口如果比接招点开得晚，接招点就归排着的挥砍：`Light2` 开始，而闪避只要时间还没用完，就继续等 `Light2` 蒙太奇上的窗口。

## 保护冲刺不被攻击打断

反过来的情况，挥砍的窗口管不着：冲刺中按左键会开始 `my_combo`，它的第一个蒙太奇从 `dash` 手里抢走身体，闪避半途就结束了。**Interruptible Window** 只管会取消别的技能的技能；`my_combo` 什么都不取消，它只是播放一个蒙太奇。

| 修法 | 效果 |
| --- | --- |
| `my_dodge` 的 **Block Abilities With Tag** 填 `ability.attack`（例子里的做法） | 闪避运行期间不会有攻击开始。冲刺中的点击会丢掉 |
| `my_combo` 的 **Cancel Abilities With Tag** 填 `ability.dodge`，并在 `dash` 接近结尾处放一个 **Interruptible Window**，**Interruptible By** 填 `ability.attack` | 攻击只能在那个窗口里切断冲刺；`my_combo` 再设一个 **Buffer When Outside a Window**，冲刺中的点击就会在窗口打开时出来 |

## 控制和其他打断

| 什么 | 连招会怎样 |
| --- | --- |
| `es:stun`、`es:stagger`、`es:knockdown`、`es:knockup` | 取消带 `ability.attack` 标签的、正在运行的技能（也就是 `my_combo`），并在持续期间阻止新的开始。不受 **Interruptible Window** 限制。身上有 `state.super_armor` 的身体（比如来自招式的 **Owned Tags**（持有标签））会把它们全部拒绝，招式照常播放。见[控制](../built-ins/recommended-usage.md#控制) |
| **Cancel Abilities With Tag** 匹配 `ability.attack` 的技能 | 受正在播放的招式的 **Interruptible Window** 限制，和闪避一样 |
| 带 **Move Ends It After**（之后按移动收招）的 **Input Lock Window**（锁输入窗口） | 窗口过后第一次请求移动就结束 `my_combo`：从收招里走出来 |
| 身体上播放了另一个蒙太奇（由另一个技能、一个脚本播放） | 连招立刻结束，因为招式的蒙太奇被切掉了 |
| `/es ability cancel @s my_combo` | 被取消 |
| `my_combo` 自己的图表里的 **End Ability**（结束技能）或 **Cancel Ability**（取消技能） | 结束这一串；正在播放的招式的蒙太奇被停止 |
| 招式的 **Cancel Abilities with Tag** 写了 `ability.attack` | 永远不会取消连招自己这一次运行 |

不管怎么被切断，正在播放的那一招都会收到通知：先是 **Event On Combo Move Ended**（事件连招招式结束时），**Interrupted**（被打断）为 true，然后是技能的 **Event On End Ability**（事件结束技能时）。它的 **Owned Tags** 和 **Committed Tags** 都会交还。

挥砍中执行 `/es effect apply @s stun`，会在下一个 tick 结束 `my_combo`，玩家的游戏和服务端都一样：挥砍混出，眩晕持续的那一秒里左键什么也不做，之后的第一下点击开始 `Light1`。

## 坑

| 现象 | 原因 |
| --- | --- |
| **V** 随时都能切断挥砍，出伤时也行 | 那一招的蒙太奇上没有 **Interruptible Window**（一个都没有的蒙太奇随时可以被切断），或者 `my_dodge` 的 **Cancel Abilities With Tag** 里没有 `ability.attack`（那样它的 `dash` 只是直接顶替挥砍，不会询问任何窗口） |
| **V** 从来切不断挥砍，收招时也不行 | 蒙太奇上没有一个窗口列出 `ability.dodge`（打错了字、写成了别的标签） |
| 出伤时按的 **V** 丢了 | **Buffer When Outside a Window** 是 0，或者太短、等不到窗口；或者闪避因为别的原因被拒绝了（冷却、**Activation Blocked Tags** 里有 `state.committed`） |
| 排着的挥砍先出，闪避在它之后才来 | 窗口比招式的接招点开得晚 |
| 挥砍中受击反应从不播放 | 挥砍的窗口没有列出它。这本来是给霸体招式用的；在允许它的地方，把它的标签加进 **Interruptible By** |
| 眩晕不等窗口 | 效果不受 **Interruptible Window** 限制 |
| 左键切断了冲刺 | 没有东西保护它：见[保护冲刺不被攻击打断](#保护冲刺不被攻击打断) |
| 另一个技能等待中的按键被丢了 | 一个更新的等待中按键（不管是哪个技能的）顶替了它 |
