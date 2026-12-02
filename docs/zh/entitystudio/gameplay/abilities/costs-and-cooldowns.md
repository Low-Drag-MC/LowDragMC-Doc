# 消耗与冷却

**消耗**是技能每次花掉的东西：体力、法力，任何属性里存的东西。**冷却**是它要过多久才能再次启动。两者都在技能的 **Details**（细节）里设置，都在技能启动前检查，也都只在图表调用 **Commit Ability**（提交技能）时才支付（带 **Combo Graph**（连招图）的技能会自己提交，见[下文](#连招技能)）。这一页讲检查与支付、消耗效果、冷却、测试开关，以及 `my_character` 上的两个例子：一次花体力的挥砍，和一个按 **V**、冷却两秒的闪避。

## 检查与支付

| 时机 | 消耗和冷却怎样 |
| --- | --- |
| 图表运行之前 | 只**检查**：身体付得起吗，冷却好了吗。任何一个不通过都会拒绝启动，见[启动前检查什么](./granting-and-activation.md#启动前检查什么) |
| **Event Activate Ability**（事件激活技能）运行时 | 还什么都没有。图表可以先看看情况，决定不发动，不花任何代价 |
| **Commit Ability** | 再检查一次，然后**支付**：应用消耗效果，开始冷却。返回 true |
| **Commit Ability** 返回 false | 现在正在冷却，或者身体已经付不起了（这期间它把体力花在了别的地方）。什么都没应用：结束技能 |
| 从未提交 | 从不支付，从不冷却 |

```mermaid
flowchart LR
    S["请求启动"] --> C["检查消耗和冷却"]
    C --> E["Event Activate Ability"]
    E --> M["Commit Ability"]
    M --> P["支付消耗，开始冷却"]
```

### 连招技能

带 **Combo Graph** 的技能在第一招开始时自己提交，玩家的游戏和服务端都一样：**Cost**（消耗）和冷却在第一次按下时检查，整套连招只付一次。它的图表不用调用 **Commit Ability**；仍然调用的（在 **Event Activate Ability** 里，或者在招式开始时）不会被扣两次，它的提交返回 true。如果在那一刻被拒绝（正在冷却，或者身体已经付不起），技能会在任何招式播放之前被取消。每个招式各自的消耗或冷却，写在招式自己的 **Cost** 和冷却行里，见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md#技能自己的消耗和冷却)。

### 节点

在技能图表的节点菜单的 **Ability**（技能）文件夹里。

| 节点 | 引脚 | 作用 | 返回 |
| --- | --- | --- | --- |
| **Commit Ability** | | 检查，然后支付消耗并开始冷却 | 是否成功 |
| **Commit Ability Cost**（提交技能消耗） | **Broadcast Commit Event**（广播提交事件） | 只支付消耗，冷却留到以后再开始，或者不开始：「出手命中时才扣法力」 | 身体已经付不起时为 false；什么都没花 |
| **Commit Ability Cooldown**（提交技能冷却） | **Broadcast Commit Event**、**Force Cooldown**（强制冷却） | 只开始冷却 | 已经在冷却时为 false，除非 **Force Cooldown** 在正在进行的冷却之上重新开始一次 |
| **Check Ability Cost**（检查技能消耗） | | 问身体现在付不付得起 | 是 / 否 |
| **Check Ability Cooldown**（检查技能冷却） | | 问技能的冷却是否已经结束 | 是 / 否 |
| **Get Cooldown Time Remaining**（获取冷却剩余时间） | | 冷却还剩几秒：冷却条就是按它画的 | 没在冷却时为 0，永不结束的冷却为 -1 |
| **Get Cooldown Duration**（获取冷却持续时间） | | 正在进行的冷却设定了多长：冷却条的长度 | 没在冷却时为 0 |

**Broadcast Commit Event** 在检查之前通知身体上的 **Wait For New Ability Commit**（等待新的技能提交）任务：身体付不起时，它们也会听到。**Event Commit Execute**（事件提交执行）在一次完整的 **Commit Ability** 成功之后运行，在两个只提交一部分的节点之后不运行。在玩家自己的游戏里，两个读取冷却的节点会算上它自己的猜测，所以技能一提交，冷却条就开始走。

## 消耗

| 行 | 存放什么 |
| --- | --- |
| **Cost** | 一个效果，以及交给它的数。在选择器下面，**This effect reads:**（这个效果读的参数：）一行列出这个效果要读什么，每个还没给的数标着 *没填——读作 0*，旁边有一个 **Fill In**（填写）按钮；**Fill In** 把它加进 **Parameters**（参数），你在那里设它的 **Value**（值） |
| **Additional Costs**（额外消耗） | 更多效果，每个都有自己的 **This effect reads:** 一行和 **Parameters**。全部都检查，全部一起支付 |

用效果而不是一个数，这样消耗可以扣任何属性、随等级缩放，也能被其他效果改变。一个从参数读数量的消耗效果可以给所有技能用：每个技能在 **Parameters** 里给出自己的数量。

### 身体付得起吗？

| 消耗效果 | 怎么检查 |
| --- | --- |
| 一个 **Add (Base)**（加（基础））修饰器 | 属性的当前值加上这个数量（按技能自己的 **Parameters**）不能低于零 |
| 其他修饰器（乘法、自定义数值） | 不检查：提交时应用，并被属性的 **Min**（最小值）钳制 |
| 修改身体没有的属性的修饰器 | 身体永远付不起，日志会说一次。在没有体力属性的身体上，用 `es:stamina_cost` 的技能永远启动不了 |

### 内置的消耗效果

| 效果 | 读 | 作用 | 需要 |
| --- | --- | --- | --- |
| `es:stamina_cost` | `data.cost`（没有默认值：不填时它什么都不扣，日志会说一次） | 立刻从 `es:stamina` 扣掉 `data.cost`，并让它的回复暂停 `es:stamina_regen_delay` 秒（每次支付都重新计时）。带资产标签 `effect.cost` | 身体的 **Attribute Sets**（属性集）里有 `es:stamina` 属性集，或它的副本 |
| `es:mana_cost` | `data.cost` | 对 `es:mana` 和 `es:mana_regen_delay` 做同样的事，也带同样的 `effect.cost` | `es:mana` 属性集 |

体力通过 `es:stamina_regen` 恢复，这是一个一直开着的效果：每四分之一秒，它给 `es:stamina` 加上 `es:stamina_regen` 的四分之一；被消耗暂停期间，它处于被抑制状态。把它放进技能集的 **Effects**（效果），身体就会一直带着它。属性集见[属性与属性集](../attributes.md#内置属性集)；所有内置效果见[内置效果与公式](../built-ins/effects.md#体力与法力)。

## 冷却

简单的办法：**Cooldown Seconds**（冷却秒数）和 **Cooldown Tags**（冷却标签）。提交时，内置效果 `es:cooldown` 被应用到身体上，持续这么多秒，带着你的标签。身体持有技能的某个冷却标签期间，技能不能启动。

| **Cooldown Seconds** | **Cooldown Tags** | **Custom Cooldown Effect**（自定义冷却效果） | 结果 |
| --- | --- | --- | --- |
| 0.5 | `cooldown.my.attack` | 空 | 0.5 秒，期间身体持有 `cooldown.my.attack`。通常就是这样 |
| 0 | 一个标签 | 空 | 内置效果自己的持续时间：1 秒 |
| 0.5 | 空 | 空 | 没有标签，所以什么都不会被当作在冷却：技能马上就能再启动。黄色的 **Cooldown Check**（冷却检查）一行会提示 |
| 任意 | 任意 | 你的效果 | 你的效果的持续时间，秒数作为 `data.duration` 交给它。它按你的效果授予的标签和 **Cooldown Tags** 冷却 |

| 规则 | |
| --- | --- |
| 标签就是冷却 | 不是效果，也不是秒数：任何拿走这个标签的东西（移除这个效果）都会结束冷却 |
| 共用标签就是共用冷却 | 两个都用 `cooldown.my.dash` 的技能，都要等最后运行的那一个 |
| 你自己的效果 | 用于这两行表达不了的情况：一个能被属性缩短的冷却、一个持续期间会做点什么的冷却。一个 **Has Duration**（有持续时间）效果，它的 **Duration Magnitude**（持续时间数值）读 `data.duration`，见[效果](../effects/index.md) |

## 测试开关

只用于测试，在聊天栏输入（需要管理员权限）。它们对每个身体生效，每个玩家的游戏都会得知。

| 命令 | 作用 |
| --- | --- |
| `/es ability ignorecooldowns true` | 冷却什么都挡不住。完整的提交仍然会开始冷却，所以调试器里仍能看到它在倒数；单独的 **Commit Ability Cooldown** 不开始冷却。连招招式的冷却既不检查，也不挂上 |
| `/es ability ignorecosts true` | 消耗什么都挡不住。完整的提交仍然会支付，所以体力照样下降，降到最小值为止；单独的 **Commit Ability Cost** 什么都不付。连招招式的 **Cost** 既不检查，也不扣 |
| `/es ability globalscale 0.5` | **Play Montage And Wait**（播放蒙太奇并等待）播放的蒙太奇和连招的招式以半速播放，**Wait Delay**（等待延迟）等两倍长（0 到 100，1 为正常）。用来慢慢看一个很快的技能。**Play Anim And Wait**（播放动画并等待）不受缩放 |
| `/es ability ignorecooldowns`（不带值） | 说出开关现在的状态 |

用 `false` 和 `1` 改回来：在你改回之前它们一直开着，换个世界也一样。调试器怎么显示它们、它们持续多久：[作弊开关](../debugging.md#作弊)。

## 例子 1：花体力的挥砍

`my_attack` 每挥一下花 4 点体力，冷却半秒。你需要 `my_character` 的 **Attribute Sets** 里有 `my_stamina`（30 点体力，每秒回 6 点，见[例子：你自己的体力](../attributes.md#例子：你自己的体力)），以及你的标签表 `my_tags` 里有 `cooldown.my.attack`（见[例子：`my_tags`](../tags.md#例子：my-tags)）。

<figure><img src="/assets/entitystudio/gameplay/costs-group.webp" alt="my_attack 的 Costs and Cooldown 分组：Cost 为 es:stamina_cost，下面是 This effect reads: data.cost [Cost]，modifies es:stamina；Parameters 有一行，Tag 为 data.cost，Value 为 4；Additional Costs 为空；Cooldown Seconds 为 0.5；Cooldown Tags 为 cooldown.my.attack；Custom Cooldown Effect 折叠着"><figcaption>第 1 步之后的 <b>Costs and Cooldown</b>：消耗和它的一个数，<code>cooldown.my.attack</code> 上的半秒冷却，没有黄色的 <b>Cooldown Check</b> 一行。</figcaption></figure>

1. 打开 `my_attack`。在 **Details** → **Costs and Cooldown**（消耗与冷却）里：
   - **Cost**：选 `es:stamina_cost`。**This effect reads:** 列出 `data.cost`，标着 *没填——读作 0*：点 **Fill In**。在新的 **Parameters** 行里，把 **Value** 设为 4。
   - **Cooldown Seconds** 填 0.5。**Cooldown Tags** → `cooldown.my.attack`。
2. 在图表里，在 **Event Activate Ability** 和 **Play Montage And Wait** 之间：

   | 节点 | 设置 / 连到 |
   | --- | --- |
   | **Event Activate Ability** | → **Commit Ability** |
   | **Commit Ability** | → **Branch**（分支），它的 **Condition**（条件）← Commit Ability 的结果 |
   | **Branch** **True**（真） | → **Play Montage And Wait**，和之前一样 |
   | **Branch** **False**（假） | → **End Ability**（结束技能） |

3. **Save**（保存）。
4. 打开 `my_kit`（来自[例子：把 `my_attack` 挪进技能集](./granting-and-activation.md#例子：把-my-attack-挪进技能集)）：**Effects** → **+** → `es:stamina_regen`。**Save**。在你的世界里运行 `/es reload`。

| 为什么 | |
| --- | --- |
| 先 **Commit Ability** | 没打中的挥砍照样花消耗、照样冷却。想只在打中时才付，就改成在 **Hit** 分支里、找到目标之后再提交 |
| **Branch** **False** → **End Ability** | 在提交时被拒绝（按下到提交之间体力被花掉了），这次运行也必须结束，否则它会一直在运行 |
| 0.5 秒冷却 | 0.3 秒的挥砍期间点击，本来就不会启动任何东西（正在运行的挥砍会得知这次按下）；冷却还会拒绝挥砍结束后 0.2 秒内的点击，所以每秒最多挥两下 |
| `es:stamina_regen` 放进 `my_kit` | 体力会自己恢复，一直如此，不用任何命令 |

在游戏里打开 **F3+E**：每挥一下从 `es:stamina` 扣 4。按冷却允许的最快速度点，每一下都会重新暂停回复（卡片的 **Effects** 显示 `es:stamina_regen … [dormant]` 和 `es:stamina_regen_pause`），所以体力只降不升：七下把它从 30 降到 2，第八下点了没反应（**Abilities**（技能）显示 `my_attack  — cannot afford the cost  [input.attack]`）。停一秒，它就以每秒 6 点回升。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/attack-cost.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/attack-cost.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/attack-cost.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/attack-cost.en.vtt" srclang="en" label="English">
</video>
<figcaption>打开 <b>F3 + E</b> 对着僵尸挥砍，画面旁边是你的卡片上的属性行、<b>Effects</b> 和 <b>Abilities</b>：<code>es:stamina</code> 依次是 30、26、22……2，两下之间回复处于 dormant（被抑制）；第八下点击没反应（<code>cannot afford the cost</code>）；最后一下过去一秒后，体力回升到 30。</figcaption>
</figure>

## 例子 2：有冷却的闪避

第 6 章按 **V** 的冲刺变成一个技能 `my_dodge`，冷却两秒。它的移动保持原样：蒙太奇 `dash` 和它的 **Script Root Motion**（脚本根运动）窗口，由 `my_controls` 的 **On Root Motion**（根运动时）入口在两端移动身体，见[例子：冲刺](../../movement/moves/motion-warping.md#例子：冲刺)。变的只是由谁来播放这个蒙太奇。

1. **清掉旧的启动方式。** 在 `my_controls` 里，删掉 `my_dash` 的 **Input Action**（输入动作）入口和 **Server RPC**（服务端 RPC）入口 `dash`。保留 **On Root Motion** 入口 `dash`：位移还是由它写入。来自[例子：冲刺时视野变宽](../../movement/camera/scripts-and-shakes.md#例子：冲刺时视野变宽)的冲刺时变宽的视野在那个入口里，会跟着一起删掉（想保留它，就把那个入口留下，只留它的视野节点；这样每次按下都会变宽，不管有没有被拒绝）。
2. **技能。** 新建一个 **Gameplay Ability**（Gameplay 技能）`my_dodge`。**Details**：**Asset Tags**（资产标签）`ability.dodge`；**Cooldown Seconds** 2；**Cooldown Tags** `cooldown.my.dash`。图表：

   | 节点 | 设置 / 连到 |
   | --- | --- |
   | **Event Activate Ability** | → **Commit Ability** |
   | **Commit Ability** | → 按它的结果 **Branch** |
   | **Branch** **True** | → **Play Montage And Wait**：**Montage To Play**（要播放的蒙太奇）选 `dash`，其余保持原样 |
   | **On Completed**（完成时）、**On Interrupted**（被打断时）、**On Cancelled**（取消时） | 各自 → **End Ability** |
   | **Branch** **False** | → **End Ability** |

   **Save**。
3. **按键。** 打开输入动作 `my_dash`：**Input Tags**（输入标签）→ **+** → `input.dodge`。**Save**。它在 `my_keys` 里仍然绑在 **V** 上。
4. **授予。** `my_kit` → **Abilities** → **+**：**Ability** 选 `my_dodge`，**Input Tags** 填 `input.dodge`。**Save**，然后在你的世界里运行 `/es reload`。

| 为什么没有延迟 | |
| --- | --- |
| **Local Predicted**（本地预测，默认） | 按下时，在玩家的游戏里立刻启动 `my_dodge`，并询问服务端 |
| **Play Montage And Wait** | 在技能自己的预测键下播放 `dash`，玩家的游戏和服务端都播：服务端的播放会和玩家的对上，不会再播一次。和第 6 章不同，不需要 **Server RPC**，也不用手动传键 |
| 两端都有 **On Root Motion** | 每一端每个 tick 写入同样的位移，所以服务端认可玩家去到的位置 |
| 两端都提交 | 玩家的游戏立刻开始自己那份冷却，所以冲刺之后、两秒之内的按键在那里就被拒绝了，不用问服务端。冲刺过程中按键不会启动任何东西：它交给正在运行的冲刺 |

| 为什么 | |
| --- | --- |
| `ability.dodge` | 内置的眩晕类效果会阻止并取消闪避：被眩晕时，**V** 没反应 |
| 它自己的冷却标签 | `cooldown.my.dash` 只属于闪避：挥砍不会推迟它，闪避也不会推迟挥砍 |
| `input.dodge` 加在 `my_dash` 上，而不是用内置的 **Dodge**（闪避） | `my_dash` 已经绑在 **V** 上了。内置的 **Dodge**（`es_dodge`）也带 `input.dodge`：喜欢的话，改绑它也行 |

在游戏里：**V** 立刻冲出两格半到三格，你的游戏和服务端每个 tick 都走同样的半格，没有任何回拉。两秒内再按，什么都不发生；打开 **F3 + E** 时，卡片的 **Abilities** 列表显示 `my_dodge  — on cooldown  cooldown 1.40/2s  [input.dodge]` 在倒数，**Effects** 下有 `es:cooldown` 和它的 `grants cooldown.my.dash`（`/es debugger` 的 **Ability System**（技能系统）标签页显示的一样）。之后，**V** 又能冲刺了。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/dash-cooldown.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/dash-cooldown.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/dash-cooldown.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/dash-cooldown.en.vtt" srclang="en" label="English">
</video>
<figcaption>打开 <b>F3 + E</b> 按 <b>V</b>，画面旁边是卡片的 <b>Effects</b> 和 <b>Abilities</b>：身体冲刺时显示 <code>my_dodge  ▶ running  cooldown 1.95/2s</code>；一秒后再按 <b>V</b>，<code>— on cooldown</code> 倒数期间身体一动不动；倒数结束后，<b>V</b> 又能冲刺。</figcaption>
</figure>

## 坑

| 现象 | 原因 |
| --- | --- |
| 消耗从来没扣过 | 图表从没走到 **Commit Ability**（带 **Combo Graph** 的技能会自己提交） |
| 技能从不启动，日志说身体没有对应的属性集 | 消耗花的是 `es:stamina`，而身体的 **Attribute Sets** 里没有体力属性集 |
| 什么都不扣 | 没给 `data.cost`：在 **Cost** 下点 **Fill In**，再设 **Value** |
| 体力从不恢复 | 身体上没有 `es:stamina_regen`：把它放进技能集的 **Effects** |
| 冷却从来挡不住它 | 有 **Cooldown Seconds** 却没有 **Cooldown Tags**：黄色那一行会提示 |
| 两个技能互相等 | 它们共用一个冷却标签 |
| 提交被拒绝后，运行一直留着 | **Branch** **False** 没连到 **End Ability** |
| 冲刺播了两次，或者被拉回来 | 旧的 `my_dash` 入口或 **Server RPC** `dash` 还在 `my_controls` 里，在技能之外又播了一次蒙太奇 |
| **V** 完全没反应 | `my_dash` 没有 `input.dodge`，或者 `my_kit` 的授予用的是别的标签：必须完全匹配 |
