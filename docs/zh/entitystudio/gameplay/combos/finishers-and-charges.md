# 终结招、按住与蓄力

给 `my_character` 的一串连招加一下重击：先放在它自己的键 **R** 上，结束这一串并冷却三秒；然后改成按住左键出；再改成在 **R** 上蓄力、松手出。过程中会用到 **Finisher**（终结招）、招式的冷却、**Held**（按住着）和 **Release**（松开）两种时机、**Min Held**（至少按住）以及 **Immediate**（立刻接）。

**你需要：**

| 什么 | 来自 |
| --- | --- |
| `my_light`（`Light1`、`Light2`、`Light3`），指向它的 `my_combo`，以及在 `input.attack` 上授予 `my_combo` 的 `my_kit` | [第一个连招](./first-combo.md) |
| 标签表 `my_tags` | [例子：`my_tags`](../tags.md#例子：my-tags) |
| 输入上下文 `my_combat`，在第三人称下生效 | [例子：第三人称下的左键](../../movement/input/input-contexts.md#例子：第三人称下的左键) |

| 步骤 | 你加的 | 作用 |
| --- | --- | --- |
| [1](#_1-把-heavy-attack-放到-r-上) | `my_combat` 里的 **R** → **Heavy Attack**（重攻击） | **R** 按下 `input.attack.heavy` |
| [2](#_2-声明冷却标签) | `my_tags` 里的 `cooldown.my.heavy` | 重击靠它冷却的标签 |
| [3](#_3-做-heavy-蒙太奇) | 一个蒙太奇 `heavy` | 一次过肩投掷、它的出伤点、它的接招点 |
| [4](#_4-添加重击招式) | 一个招式 `Heavy`，以及通往它的四根接法 | 什么都没播时按 **R**，或者在挥砍的 `next` 里按 **R** |
| [5](#_5-让授予听得到-r) | `my_combo` 的授予上加 `input.attack.heavy` | 连招听得到 **R** |
| [6](#_6-玩一下) | | |

然后是两种变体：[按住左键](#变体：按住左键出重击)，以及[蓄力](#变体：在-r-上蓄力出重击)。

## 1. 把 Heavy Attack 放到 R 上

1. 打开输入上下文 `my_combat`。
2. **Bindings**（绑定）→ **+**：**Key Source**（按键来源）选 **Raw Key**（原始按键），**Key**（按键）填 `key.keyboard.r`，**Action**（动作）选 **Heavy Attack**（`es_attack_heavy`）。不加触发器。
3. **Save**（保存）。

| 为什么 | |
| --- | --- |
| **Heavy Attack** | 一个内置动作，已经带着 `input.attack.heavy`，见[内置动作](../../movement/input/input-actions.md#内置动作) |
| **R** | Minecraft 默认按键里没用到，`my_keys` 也没用它 |
| `my_combat` | 和左键一样在第三人称下生效：第一人称下 **R** 什么也不做 |
| 不加触发器 | 这样按键按着多久，动作就触发多久，它的标签也一直按着。下面的按住和蓄力都需要这一点：**Pressed**（按下）或 **Tap**（轻按）触发器会让每次按下都只是一闪 |

## 2. 声明冷却标签

打开 `my_tags`，**Tags**（标签）→ **+**：**Tag**（标签）填 `cooldown.my.heavy`，**Comment**（注释）填 `Held while Heavy cools down`。**Save**。

## 3. 做 `heavy` 蒙太奇

<figure><img src="/assets/entitystudio/gameplay/combo-heavy-montage.webp" alt="编辑器里的 heavy 蒙太奇，播放头在 1.333 秒中的 0.900：预览里 es_player 身体前倾，右臂挥到身前，正在投掷；时间轴上 trident_throw_right 占满 DefaultSlot 行，Notifies 行上粉色的 Montage Notify Hit 在播放头下的 0.9 秒处，紫色的 Combo Cancel Point 在 1.0 秒处"><figcaption>第 3 步之后的 <code>heavy</code>，播放头在 0.9 秒的 <code>Hit</code> 上：手臂正挥过来。接招点紧跟着在 1.0 秒。</figcaption></figure>

1. 资源面板（**Resources**）→ **Animation**（动画）→ **Montage**（蒙太奇），你的文件夹 → **Add a New Resource**，改名为 `heavy`，双击打开。
2. 把片段 `trident_throw_right`（资源面板 → **Animation Clip**（动画片段））拖到 **DefaultSlot** 行上：1.33 秒，右臂从头顶上方挥向前方。如果 `swing` 是在 `UpperBody` 上播放的，点 **DefaultSlot** 的表头，把它的 **Slot Name**（槽位名称）也设成 `UpperBody`。在 **Basic Settings**（基本设置）里，**Group**（组）保持 `DefaultGroup`，混合保持原样。
3. 拖到 0.9 秒，手臂向前挥的地方：手臂在 0.45 秒前收回、停在那里，大约从 0.85 秒到 1.05 秒向前投出。在 **Notifies**（通知）行上的这个位置右键 → **Add Notify...**（添加通知...）→ **Montage Notify**（蒙太奇通知），**Name**（名称）填 `Hit`，**Time**（时间）填 0.9。
4. 在轨道的 1.0 秒处右键 → **Add Notify...** → **Combo Cancel Point**（接招点）。它的 **Name** 留空。
5. **Save**。

| 为什么 | |
| --- | --- |
| `trident_throw_right` | `es_player` 没有拿剑的片段。和 0.3 秒的挥砍放在一起，过肩投掷看起来是一记又大又重、出手就收不住的攻击：身体下沉、手臂后收，将近一秒才挥出来 |
| `Hit` | `my_combo` 的图表已经在正在播放的招式的每个 **Montage Notify** 上造成 `my_damage`：重击不用改技能就能打出伤害。要打得更重，在 **Event On Combo Move Notify**（事件连招招式通知时）的 **Move**（招式）上做 **Branch**（分支），给 `Heavy` 传一个更大的 `data.damage`，就像[第一个连招](./first-combo.md)对 `Light3` 建议的那样 |
| 1.0 秒的接招点 | 没有自己接法的终结招后面不会接任何东西，所以它只标出投掷的收招从哪里开始：招式作为 **Committed Tags**（出手段标签）持有的标签在那里放掉，以后你从 `Heavy` 加出去的接法也会在那里接 |
| 和 `swing` 同一个槽位和组 | 招式的蒙太奇必须切掉前一个，而只有在同一个组里才会切 |

## 4. 添加重击招式

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-build.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-build.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-build.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-build.en.vtt" srclang="en" label="English">
</video>
<figcaption>第 1 到 4 步：把 <code>heavy</code> 拖到那一串下面，改名为 <code>Heavy</code>；<b>Finisher</b>，用 <code>cooldown.my.heavy</code> 冷却三秒（选上标签时黄色警告消失）；从 <b>Entry</b> 和 <code>Light1</code> 出来的接法手动设置，<code>Light2</code> 和 <code>Light3</code> 的快进跳过；保存。</figcaption>
</figure>

1. 打开 `my_light`。把蒙太奇 `heavy` 从资源面板拖到画布上。把新出现的方框改名为 `Heavy`。
2. 选中 `Heavy`，在 **Details**（细节）里：

   | 组 | 行 | 设为 |
   | --- | --- | --- |
   | **Move**（招式） | **Finisher** | 开 |
   | **Cost, Cooldown and Effects**（消耗、冷却与效果） | **Cooldown Seconds**（冷却秒数） | 3 |
   | **Cost, Cooldown and Effects** | **Cooldown Tags**（冷却标签） | `cooldown.my.heavy` |

3. 画四根通往 `Heavy` 的接法，分别从 **Entry**（入口）药丸形块和每个轻击招式出发，并这样设置：

   | 接法 | **Input**（输入） | **Timing**（时机） | **Window**（窗口） |
   | --- | --- | --- | --- |
   | Entry → Heavy | `input.attack.heavy` | **Press**（按下） | （**Entry** 出来的接法没有窗口） |
   | Light1 → Heavy | `input.attack.heavy` | **Press** | `next` |
   | Light2 → Heavy | `input.attack.heavy` | **Press** | `next` |
   | Light3 → Heavy | `input.attack.heavy` | **Press** | `next` |

4. **Save**。

<figure><img src="/assets/entitystudio/gameplay/combo-heavy-graph.webp" alt="加了 Heavy 的 my_light：Light1、Light2、Light3 排成一行，由标着 attack 和 attack [next] 的接法连起来；Heavy 在它们下面，从 Entry 有一根标着 heavy 的接法通到它，每个轻击招式各有一根标着 heavy [next] 的接法通到它；选中 Heavy，它的 Details 里 Name 为 Heavy、Montage 为 heavy、Cancel Point 为 Earliest（蒙太奇上 1.00 秒）、After Its Windows 为 Nothing、Finisher 已勾选；Cost, Cooldown and Effects 下 Cost 为空、Cooldown Seconds 为 3、Cooldown Tags 为 cooldown.my.heavy"><figcaption>第 4 步之后的 <code>my_light</code>，选中 <code>Heavy</code>：<b>Finisher</b> 开，<b>Cooldown Seconds</b> 3，<b>Cooldown Tags</b> <code>cooldown.my.heavy</code>，接招点从 <code>heavy</code> 上读到，在 1.00 秒。</figcaption></figure>

| 为什么 | |
| --- | --- |
| **Finisher** | `Heavy` 播放时，左键什么都不开始：投掷结束之前，这一串就算结束了。没有它，投掷中的点击会在它的接招点开始 `Light1` |
| **Cooldown Seconds** 3、**Cooldown Tags** | `Heavy` 开始时，内置的 `es:cooldown` 加到身上，持有 `cooldown.my.heavy` 3 秒。持有期间，没有接法能通往 `Heavy` |
| **Cost**（消耗）留空 | 这一组的第一行：重击免费。填上的话，走通往 `Heavy` 的接法之前会检查它，`Heavy` 开始时在冷却之后付，见[冷却、消耗与标签](./cooldowns-costs-and-tags.md) |
| Entry → Heavy | 什么都没播时按 **R**，技能从 `Heavy` 开始 |
| 每个轻击招式各一根、在 `next` 里的接法 | 在挥砍的 `next` 里按 **R**，会在那一下挥砍的接招点接上 `Heavy`。**R** 成了每一下挥砍自己的键之一，所以在 `next` 之外按它什么也不做；其他选择见[重击键在哪里有效](#重击键在哪里有效) |
| `Light3` 也接 | `Light3` 在左键上没有接法，但现在在 **R** 上有一根：第三下挥砍之后，这一串可以以重击收尾 |

## 5. 让授予听得到 R

1. 打开 `my_kit`。在 `my_combo` 的 **Grant**（授予）行上，**Input Tags**（输入标签）→ **+** → `input.attack.heavy`。现在它列着 `input.attack` 和 `input.attack.heavy`。
2. **Save**，然后在世界里 `/es reload`。

连招只听得到它的授予列出的键。没有这一行，**R** 什么也碰不到，即使图上有用它的接法。

## 6. 玩一下

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-finisher.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-finisher.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-finisher.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-finisher.en.vtt" srclang="en" label="English">
</video>
<figcaption>单按 R 就投掷，Effects 下出现 es:cooldown；再按 R 没反应。三秒后，点、点、R：右、左、投掷，投掷结束之前点击都没反应。</figcaption>
</figure>

| 你做 | 结果 |
| --- | --- |
| 什么都没播时按 **R** | `Heavy`：手臂挥过来，到 `Hit` 时僵尸挨的一下和挥砍一样，隔着它的 2 点护甲打掉 5.904。投掷播完时技能结束 |
| 3 秒内再按 **R** | 什么也没有。**F3 + E** 在 **Effects**（效果）下列出 `es:cooldown`，授予 `cooldown.my.heavy` |
| 点一下，然后在挥砍里按 **R** | `Light1`，然后在 `Light1` 的接招点接 `Heavy`（如果你在接招点之后才按，就立刻接） |
| 点、点、点、**R** | `Light1`、`Light2`、`Light3`，然后 `Heavy` |
| 在挥砍的前 0.05 秒按 **R** | 什么也没有：还在 `next` 之前，而 **R** 现在是挥砍自己的键 |
| 点一下，然后在上次重击后 3 秒内按 **R** | 挥砍播完，后面什么都不接：它通往 `Heavy` 的接法被跳过，**R** 也不会落到 **Entry** 去 |
| 投掷中点击 | 什么也没有：`Heavy` 是 **Finisher**。它结束后，点击开始 `Light1` |
| 点击和 **R** 都在挥砍的 `next` 里、接招点之前 | 谁先来算谁。第二次按键丢掉：只有第一次排入的按键算数 |

重击的霸体，以及一招在播放期间还能持有的其他东西：[冷却、消耗与标签](./cooldowns-costs-and-tags.md)。

## 终结招做了什么

| 这一招播放期间 | **Finisher** 关 | **Finisher** 开 |
| --- | --- | --- |
| 按下不是它自己的键 | 在这一招的接招点，走 **Entry** 上对应这个键的接法 | 什么也没有 |
| 窗口过后按它自己的键，**After Its Windows**（窗口过了再按）为 **Back to Entry**（回入口） | 走 **Entry** 上对应这个键的接法 | 什么也没有 |
| 同上，但为 **Itself (Loop)**（自身（循环）） | 再出一次这一招 | 再出一次这一招 |
| 它自己的接法 | 照常走 | 照常走 |
| 它结束之后 | | 每个键又都能用了，从 **Entry** 开始 |

终结招收住的是这一串，不是它后面的招式：给 `Heavy` 一根它自己的接法（在 `heavy` 的某个窗口里点击，接一下追斩），这根接法照样有效。

## 重击键在哪里有效

你在 **R** 上画哪些接法，决定了它在哪里有效。规则见[下一招怎么选](./choosing-the-next-move.md)。

| `input.attack.heavy` 上的接法 | 什么都没播时按 **R** | `Light1` 或 `Light2` 期间按 **R** | `Light3` 期间按 **R** |
| --- | --- | --- | --- |
| 只有 Entry → Heavy | `Heavy` | 在挥砍里任何时候按，都会在挥砍的接招点出 `Heavy`：**R** 不是这一下挥砍自己的键，所以它从 **Entry** 开始另一串 | 一样。如果 `Light3` 是 **Finisher**，就什么也没有 |
| Entry → Heavy，再加上每个轻击招式各一根在 `next` 里的接法（本页的做法） | `Heavy` | `Heavy`，但只有在 `next` 里按才行 | 在 `next` 里按出 `Heavy`，不管是不是 **Finisher** |
| 只有 `next` 里的 Light3 → Heavy | 什么也没有 | 什么也没有 | 在 `next` 里按出 `Heavy`：重击只会给完整的一串收尾 |

## 变体：按住左键出重击

不按 **R**，而是按住第三下左键：点一下，这一串像以前一样循环；按住，就以重击收尾。

1. 打开 `swing`。在 **Notifies** 行上用 **Add Notify State...**（添加通知状态...）→ **Combo Window**（连招窗口）加第二个连招窗口：**Window Name**（窗口名）填 `late`，**Time** 填 0.2，**Duration**（持续时间）填 0.1，一直到结尾。**Save**。
2. 在 `my_light` 里，再画一根从 `Light3` 到 `Heavy` 的接法：**Input** 填 `input.attack`，**Timing** 选 **Held**，**Window** 选 `late`。标记显示 `attack held [late]`。**Save**。

| 为什么 | |
| --- | --- |
| **Held** | `late` 打开时左键还按着就走这根接法，不需要新的按下：就是开始 `Light3` 的那一下点击，一直按着没松 |
| 从 0.2 秒开始的窗口 | 普通的点击早就松开了：它不能算按住。如果用 **Whole Move**（整招），任何按住两个 tick 的点击都会走这根接法 |
| `swing` 上的 `late` | `Light3` 播的是 `swing`。`Light1` 也播它，但从 `Light1` 出去的接法没有一根指向 `late`，所以在那里它什么也不做 |
| 点一下照样循环 | **Held** 接法不是 **Press** 接法：左键仍然不是 `Light3` 自己的键，所以 `Light3` 期间的点击会像以前一样，在它的接招点开始 `Light1` |

| 时间 | 正在播放 | 左键 | 结果 |
| --- | --- | --- | --- |
| 0.00 | 没有 | 按下，0.08 松开 | `Light1` |
| 0.10 | `Light1` 的 0.10 | 按下，0.18 松开 | `Light2` 排入，在 0.20 开始 |
| 0.30 | `Light2` 的 0.10 | 按下，一直按着 | `Light3` 排入，在 0.40 开始 |
| 0.60 | `Light3` 的 0.20 | 还按着 | 在接招点 `late` 打开时键还按着：立刻出 `Heavy` |
| 改成 0.45 | `Light3` 的 0.05 | 松开 | `late` 打开时没有按住：`Light3` 播完，技能结束 |

`Heavy` 的冷却在这里同样算数：距上次重击不到 3 秒时按住，什么也不会发生。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-hold.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-hold.en.vtt" srclang="en" label="English">
</video>
<figcaption>快速点击会循环；第三下按住不放，第三下挥砍到 0.2 秒时接上投掷。</figcaption>
</figure>

## 变体：在 R 上蓄力出重击

什么都没播时按 **R**，举起手臂并保持；半秒后松开出重击，更早松开出一下轻击。

```mermaid
flowchart LR
    E(["入口"]) --> C["Charge"]
    C --> H["Heavy：按住 0.5 秒"]
    C --> L["Light1：任何松开"]
```

1. **蒙太奇**。新建一个蒙太奇 `charge`：把 `trident_aim_right` 拖到槽位行上（和 `swing` 同一个槽位）。选中 **Default** 分段标记，把它的 **Next Section**（下一分段）设为 `Default`：标记上显示 `Default (loop)`。不加 **Montage Notify**，也不加 **Combo Cancel Point**。**Save**。
2. **招式**。在 `my_light` 里，把 `charge` 拖到画布上，改名为 `Charge`。打开 **Finisher**。
3. **进来的接法**。右键 Entry → Heavy 的标记 → **Delete Way On**（删除接法）。画 Entry → Charge：**Input** 填 `input.attack.heavy`，**Timing** 选 **Press**。
4. **出去的接法**，按这个顺序画：

   | **Order**（顺序） | 接法 | **Input** | **Timing** | **Min Held** | **Immediate** |
   | --- | --- | --- | --- | --- | --- |
   | 1 | Charge → Heavy | `input.attack.heavy` | **Release** | 0.5 | 开 |
   | 2 | Charge → Light1 | `input.attack.heavy` | **Release** | 0 | 开 |

5. **Save**，然后 `/es reload`。

标记显示 `heavy released after 0.5s` 和 `heavy released`。从轻击招式通往 `Heavy` 的接法保留。

| 为什么 | |
| --- | --- |
| 循环的分段 | **R** 按着多久，`Charge` 就举着手臂多久。除了出去的接法，或者有东西切断连招，没有什么能结束这个循环 |
| **Release** | **R** 抬起时走。**Min Held** 从 **R** 按下的那一刻算起，也就是 `Charge` 开始的时候 |
| Heavy 在前 | 一招的松开接法按 **Order** 依次试：**Min Held** 最长的放最前，否则 0 秒那根会接走每一次松开 |
| 通往 `Light1` 的 0 秒接法 | 每次松开都会离开蓄力。没有它，不到 0.5 秒的松开会让 `Charge` 在键已经抬起的情况下继续循环 |
| **Immediate** | 没有 **Combo Cancel Point** 时，松开要等到蒙太奇结束，而循环只在一圈结束时才到那里：`trident_aim_right` 长 2.5 秒，所以按了 1 秒后松开 **R**，投掷要再过 1.5 秒才出。**Immediate** 让它在松开时就接 |
| `Charge` 上的 **Finisher** | 蓄力中的左键是另一串的按键：它会在蓄力的接招点（也就是蒙太奇结尾）从 **Entry** 开始 `Light1`。作为终结招，这下点击什么也不做 |
| 轻击招式通往 `Heavy` 的接法保留 | 一串中途按 **R** 仍然是即时重击；只有什么都没播时按 **R** 才蓄力 |

| 你做 | 结果 |
| --- | --- |
| 按住 **R**，一秒后松开 | 手臂抬起并保持；松开时，投掷 |
| 点一下 **R** | 手臂开始抬起；松开时，`Light1` |
| 距上次重击不到 3 秒时按住 **R**，一秒后松开 | `Light1`：冷却期间通往 `Heavy` 的接法被跳过，走了下一根松开接法 |
| 点一下，然后在 `next` 里按 **R** | 在挥砍的接招点出 `Heavy`，不蓄力：这是轻击招式自己的接法 |

::: info 一串中途按 R，从入口出
删掉轻击招式通往 `Heavy` 的接法，挥砍中按 **R** 就会开始另一串：`Charge`，排入到挥砍的接招点。按键还在排着时就松开的快速 **R**，会留给 `Charge`：它在接招点开始，并立刻接住这次松开，按住时长就是 **R** 实际按下的时长。点一下就出 `Light1`。
:::

要在 `Heavy` 冷却期间完全拒绝蓄力，给 Entry → Charge 这根接法的 **Blocked Tags**（挡住的标签）填 `cooldown.my.heavy`：那 3 秒里 **R** 就什么也不做。

在玩家的身体上，由玩家的游戏用它自己量到的按住时长判断松开，服务端照这个时长采信。见[多人游戏与调试](./multiplayer-and-debugging.md)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-charge.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-charge.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-charge.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-charge.en.vtt" srclang="en" label="English">
</video>
<figcaption>按住 R 一秒，投掷；点一下 R，一下右挥；Heavy 冷却期间再按住 R，还是一下右挥。每次松开都在玩家的游戏里立刻接上，在服务端晚一个 tick。</figcaption>
</figure>

## 坑

| 现象 | 原因 |
| --- | --- |
| **R** 完全没反应 | `my_kit` 的授予没有列出 `input.attack.heavy`；绑定不在 `my_combat` 里，或者你在第一人称；**Entry** 在 **R** 上没有接法 |
| 挥砍中按 **R** 没反应 | 按在 `next` 之前，或者 `Heavy` 在冷却中，或者身体付不起 `Heavy` 的 **Cost**，或者已经有别的按键排着了 |
| **R** 在什么都没播时有效，在一串里却从来无效 | 轻击招式出来的接法指了一个它们的蒙太奇上没有的窗口：这样的接法永远不会走，而 **R** 作为挥砍自己的键，也不会落到 **Entry** 去 |
| 重击中点击又开始了一串 | `Heavy` 上的 **Finisher** 没开 |
| 重击和挥砍一样疼 | 正常：每一招都跑同一条 `Hit` 链。在 **Move** 上做 **Branch**，给更强的效果 |
| 按住点击从来出不了重击 | `swing` 上的 `late` 没保存，或者没起名；接法的 **Timing** 不是 **Held**；绑定带了 **Pressed** 触发器；`late` 打开期间身体持有 `state.ability_input_blocked`（被挡住的输入会挡住按住，和挡住按下一样） |
| 普通点击就出了重击 | **Held** 接法的 **Window** 是 **Whole Move**，或者 `late` 开得太早 |
| 蓄力永远不结束 | 没有 **Min Held** 为 0 的松开接法 |
| 每次松开都出 `Light1` | `Light1` 那根接法在 **Order** 里排第一，或者 `Heavy` 在冷却中 |
