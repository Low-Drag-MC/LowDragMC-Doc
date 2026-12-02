# 第一个连招

左键三下，打出三击：右臂、左臂、右臂，每一击都伤到 `my_character` 面前的东西。这一页给蒙太奇加上给连招定时的窗口，用连招图 `my_light` 把三个招式串起来，再用新技能 `my_combo` 代替 `my_attack` 来播它。每个部分都在这一页之后的各页里讲。

**你需要：**

| 什么 | 来自 |
| --- | --- |
| `my_character`，带 **Ability System**（技能系统），第三人称下左键绑在 **Attack**（攻击）上（`my_combat`），以及把 `my_attack` 授予在 `input.attack` 上的技能集 `my_kit` | [第一个技能](../first-ability.md)、[例子：把 `my_attack` 挪进技能集](../abilities/granting-and-activation.md#例子：把-my-attack-挪进技能集) |
| 蒙太奇 `swing`（一个 `swing_right`，0.3 秒），带 0.15 秒处的 **Montage Notify**（蒙太奇通知）`Hit`，混合时间为 0.05 和 0.1 | [第一个技能](../first-ability.md#_5-在-swing-上标出这一击) |
| 效果各页做完之后的效果 `my_damage`：**Damage Formula**（伤害公式），由技能给出 `data.damage` 6，外加 **Knock Back Target**（击退目标）的击退；以及毒 `my_poison` | [例子：攻击决定伤害](../effects/calculations.md#例子：攻击决定伤害)、[例子：每次命中都击退](../effects/components.md#例子：每一击都带击退)、[例子：淬毒的刀刃](../effects/duration-and-stacking.md#例子：毒刃) |
| `my_anim` 里有一个 **Slot**（槽位）节点，对应 `swing` 所在的槽位 | [Slot 节点](../../animation/montages/slots-and-groups.md#slot-节点) |

| 步骤 | 你加上 | 它做什么 |
| --- | --- | --- |
| [1](#_1-做-swing-back) | 一个蒙太奇 `swing_back` | 第二击，用左臂 |
| [2](#_2-标出窗口) | 两个蒙太奇上各一个 **Combo Window**（连招窗口）和一个 **Combo Cancel Point**（接招点） | 点击什么时候算数，下一次挥砍从哪里开始 |
| [3](#_3-做连招图) | 一张连招图 `my_light` | 三个招式，以及从一招接到下一招的接法 |
| [4](#_4-做技能) | 一个技能 `my_combo` | 播 `my_light`，每个 `Hit` 都造成伤害 |
| [5](#_5-授予它) | 把 `my_combo` 放进 `my_kit`，代替 `my_attack` | 左键启动连招 |
| [6](#_6-试一试) | | 点三下，打三击 |

## 1. 做 `swing_back`

1. 资源面板 → **Animation**（动画）→ **Montage**（蒙太奇），你的文件夹 → 右键空白处 → **Add a New Resource**（添加新资源）。重命名为 `swing_back`，双击打开。
2. 把片段 `swing_left`（资源面板 → **Animation Clip**（动画片段））拖到 **DefaultSlot** 行上。如果 `swing` 在 `UpperBody` 上播放（来自[上半身槽位](../../animation/montages/slots-and-groups.md#上半身槽位)），点 **DefaultSlot** 的标题，把它的 **Slot Name**（槽位名称）也设成 `UpperBody`。
3. **Basic Settings**（基本设置）：**Name**（名称）`swing_back`；**Blend In**（混入）→ **Time**（时间）0.05；**Blend Out**（混出）→ **Time** 0.1。**Group**（组）保持 `DefaultGroup`，和 `swing` 一样。
4. 在 **Notifies**（通知）行上，在约 0.15 秒处右键轨道 → **Add Notify...**（添加通知...）→ **Montage Notify**。在 **Inspector**（检视面板）里，**Name** 填 `Hit`，**Time** 填 0.15。
5. **Save**（保存）。

| 为什么 | |
| --- | --- |
| 混合时间短 | `swing_left` 长 0.3 秒。用默认各 0.25 秒的混合，它永远到不了满权重，见[短蒙太奇](../../animation/montages/blending.md#短蒙太奇) |
| 和 `swing` 同一个槽位和组 | 每个招式的蒙太奇都要切掉前一个，而这只在同一个组里才会发生。放在蓝图不播的槽位上的蒙太奇，则根本显示不出来 |
| `Hit` | 打中的那一刻：`swing_left` 在 0.1 秒前抬起左臂，在片段剩下的时间里挥下来，和 `swing_right` 对右臂一样。技能会收到它，见第 4 步 |

## 2. 标出窗口

先在 `swing` 上做，再在 `swing_back` 上做。

1. 打开蒙太奇。在 **Notifies** 行上，在约 0.05 秒处右键轨道 → **Add Notify State...**（添加通知状态...）→ **Combo Window**。在 **Inspector** 里：**Window Name**（窗口名）`next`，**Time** 0.05，**Duration**（持续时间）0.25，让它一直开到蒙太奇结尾。
2. 在 0.2 秒处右键轨道 → **Add Notify...** → **Combo Cancel Point**。**Time** 0.2。**Name** 留空。
3. **Save**。

<figure><img src="/assets/entitystudio/gameplay/combo-montage-windows.webp" alt="编辑器里的 swing 蒙太奇：Notifies 行上，轨道 1 是 0.15 秒处粉色的 Montage Notify Hit 和 0.2 秒处紫色的 Combo Cancel Point，轨道 2 是紫色的 Combo Window 条 next，从 0.05 秒一直到这个 0.3 秒蒙太奇的结尾，处于选中状态；Inspector 里显示 Combo Window：Tag None、Count 1、Window Name next，然后是 Time 0.05 和 Duration 0.25"><figcaption>第 2 步之后的 <code>swing</code>：第一条轨道上是 <code>Hit</code>（粉色）和接招点（紫色），第二条轨道上是选中的窗口 <code>next</code>，它的 <b>Window Name</b> 显示在 <b>Inspector</b> 里。</figcaption></figure>

现在 `swing` 的每一段对点击的反应：

| 时间 | 蒙太奇上 | 在这里点击 |
| --- | --- | --- |
| 0 – 0.05 秒 | 窗口之前 | 丢掉：太早了。不会留到之后 |
| 0.05 – 0.2 秒 | `next` 开着；0.15 秒处是 `Hit` | 等接招点：下一次挥砍在 0.2 秒开始 |
| 0.2 – 0.3 秒 | `next` 开着，已过接招点 | 马上开始下一次挥砍 |
| 0.3 秒之后 | 挥砍结束了 | 连招已随它结束：这一下重新起手 |

| 为什么 | |
| --- | --- |
| 两个蒙太奇用同一个名字 `next` | 接法按 **Window Name** 指定窗口。两个蒙太奇用同一个名字，同样的接法设置放在哪一招后面都能用 |
| 窗口开得早 | 窗口之前的点击会被扔掉、不会存到之后，所以快速双击也要落在窗口里 |
| 接招点放在 `Hit` 之后 | 下一次挥砍会在接招点切掉这一次，切掉之后的通知永远不会触发。到 0.2 秒时，0.15 秒的那一击一定已经打出去了 |
| 接招点不起 **Name** | 名字是给有好几个接招点、不同招式各选一个的蒙太奇用的。不选的招式用最早的那个 |

两者的每个设置，以及连招招式上还能放的其他窗口，见[连招用的蒙太奇](./montages-for-combos.md)。

## 3. 做连招图

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-editor-build-my-light.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-editor-build-my-light.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-build-my-light.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-build-my-light.en.vtt" srclang="en" label="English">
</video>
<figcaption>第 1 到 7 步：新建并打开 <code>my_light</code>，拖入 <code>swing</code>、<code>swing_back</code> 和 <code>swing</code>（方框 <code>swing</code>、<code>swing_back</code>、<code>swing 2</code>），重命名，画出三根接法并设好它们的 <b>Input</b> 和 <b>Window</b>，保存。第二、第三次重命名和最后一根接法的各行做了快进。</figcaption>
</figure>

1. 资源面板 → **Gameplay Abilities**（技能系统）→ **Combo Graph**（连招图；这一组的最后一页），你的文件夹 → 右键空白处 → **Add a New Resource**。重命名为 `my_light`，双击打开。
2. 它在自己的标签页里打开：左边是 **Graph**（图）窗格，上面有一个 **Entry**（入口）药丸形块；右边是 **Details**（细节）窗格。
3. 从资源面板 → **Animation** → **Montage** 把蒙太奇 `swing` 拖到空画布上。出现一个名叫 `swing` 的方框，播放这个蒙太奇。把 `swing_back` 拖到它旁边，再拖一次 `swing`：得到方框 `swing_back` 和 `swing 2`。
4. 给三个方框改名：选中一个，在 **Details** → **Move**（招式）里设置它的 **Name**（或右键它 → **Rename Move**（重命名招式））。`swing` 改成 `Light1`，`swing_back` 改成 `Light2`，`swing 2` 改成 `Light3`。
5. 画出接法：从 **Entry** 药丸形块的边框拖到 `Light1`，从 `Light1` 的深色外框拖到 `Light2`，再从 `Light2` 的外框拖到 `Light3`。每根新接法都画成灰色、标着 `?`：它还不接任何输入。
6. 点每根接法的圆形标记，在 **Details** 里设置：

| 接法 | **Input**（输入） | **Timing**（时机） | **Window**（窗口） |
| --- | --- | --- | --- |
| Entry → Light1 | `input.attack` | **Press**（按下，新建时就是它） | （**Entry** 的接法没有窗口） |
| Light1 → Light2 | `input.attack` | **Press** | `next` |
| Light2 → Light3 | `input.attack` | **Press** | `next` |

7. **Save**（在图上方的栏里）。

现在标记上显示 `attack`、`attack [next]` 和 `attack [next]`：输入标签的最后一段，方括号里是窗口。

| 为什么 | |
| --- | --- |
| 一次挥砍一个招式，`swing` 用两次 | 一个招式是整段播放的一个蒙太奇。两个招式可以播同一个蒙太奇，靠名字区分 |
| **Window** `next` | 从接法离开的那一招的蒙太奇上的窗口里选。默认的 **Whole Move**（整招）会让挥砍中任何时候的点击都接上 |
| `Light3` 后面什么都不接 | 见[第三下之后](#第三下之后) |

招式和接法的每一行，见[连招图编辑器](./combo-editor.md)。

## 4. 做技能

<figure><img src="/assets/entitystudio/gameplay/combo-ability-graph.webp" alt="my_combo 的标签页：Event Activate Ability 单独在左上角，什么都没连；Event On Combo Move Notify 连进 Line Trace By Channel，它的 Start 和 End 来自 Get Host Entity、带 Eye Position 和 Look Direction 的 Entity Info、Vector Scale（缩放 5）和 Vector Add；追踪接着连进作用在 my_damage 的 Make Outgoing Gameplay Effect Spec 上的 Set Effect Parameter（data.damage，Magnitude 6），然后是 Apply Gameplay Effect Spec To Target，以及作用于 my_poison 的 Apply Gameplay Effect To Target，两者的目标都来自 Ability Target Data From Hit Result；Details 窗格里展开了 Triggers：空的 Ability Triggers 列表，以及 Combo Graph my_light"><figcaption>这一步之后的 <code>my_combo</code>：<b>Event Activate Ability</b> 单独放着，命中挂在 <b>Event On Combo Move Notify</b> 上，<b>Triggers</b> 下的 <b>Combo Graph</b> 是 <code>my_light</code>。</figcaption></figure>

1. 资源面板 → **Gameplay Abilities** → **Gameplay Ability**（Gameplay 技能），你的文件夹 → **Add a New Resource**。重命名为 `my_combo`，双击打开。
2. **Details** → **Tags**（标签）→ **Asset Tags**（资产标签）→ **+**，选 `ability.attack`。
3. **Details** → **Triggers**（触发器）→ **Combo Graph**：选 `my_light`，或者从资源面板把它拖到这一行上。
4. 在图表里，让 **Event Activate Ability**（事件激活技能）留在原处，什么都不连。加上命中：和效果各页做完之后 `my_attack` 的那条链一样（[第一个技能](../first-ability.md#_6-做出技能)的追踪、[例子：攻击决定伤害](../effects/calculations.md#例子：攻击决定伤害)的规格、[例子：淬毒的刀刃](../effects/duration-and-stacking.md#例子：毒刃)的毒），只是挂在连招的通知入口上而不是蒙太奇任务上，并且追踪距离是 5 格而不是 3 格：

| 节点（右键 → **Add Node**（添加节点）） | 设置 | 连线 |
| --- | --- | --- |
| **Event On Combo Move Notify**（事件连招招式通知时），在 **Ability**（技能）分类里 | | 连进 **Line Trace By Channel** |
| **Get Host Entity**（获取宿主实体） | | 连进 **Entity Info** |
| **Entity Info**（实体信息），用它的 **Eye Position**（眼睛位置）和 **Look Direction**（视线方向）两块 | | |
| **Vector Scale**（向量缩放） | **Look Direction** 乘以 5 | 连进 **Vector Add** |
| **Vector Add**（向量相加） | **Eye Position** + 缩放后的方向 | |
| **Line Trace By Channel**（按通道线条追踪） | **Start**（起点）← **Eye Position**，**End**（终点）← **Vector Add**。**Trace Channel**（追踪通道）保持 **Vanilla Aim**（原版瞄准） | 接着连进 **Set Effect Parameter** |
| **Ability Target Data From Hit Result**（从命中结果生成技能目标数据），在 **Target Data**（目标数据）分类里 | 它的输入 ← 追踪的 **Blocking Hit**（阻挡命中） | 连进下面两个应用节点的 **Target Data** |
| **Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格），在 **Ability** 分类里 | **Effect**（效果）`my_damage` | 连进 **Set Effect Parameter** 的 **Spec**（规格） |
| **Set Effect Parameter**（设置效果参数），在 **Effects**（效果）分类里 | **Data Tag**（数据标签）`data.damage`；**Magnitude**（数值）6 | 接着连进 **Apply Gameplay Effect Spec To Target** |
| **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格），在 **Ability** 分类里 | **Effect Spec Handle**（效果规格句柄）← **Set Effect Parameter** 的输出 | 接着连进 **Apply Gameplay Effect To Target** |
| **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果），在 **Ability** 分类里 | **Effect** `my_poison` | |

5. **Save**。

| 为什么 | |
| --- | --- |
| **Event Activate Ability** 什么都不连 | 它照样先运行；连招在它之后，从 **Entry** 的接法指定的招式开始。从这里播的蒙太奇会被 `Light1` 切掉，在这里调 **End Ability**（结束技能）则会在任何招式播出之前就结束技能 |
| 哪里都没有 **End Ability** | 连招自己会结束技能：一招播完时没有等着的点击，或者被什么切断时 |
| **Event On Combo Move Notify** | 不管正在播的是哪一招，它都对那一招的每个 **Montage Notify** 运行：`Light1`、`Light2`、`Light3` 里的 `Hit` 都一样。它的 **Move**（招式）引脚说明是哪一招，**Notify Name**（通知名称）说明是哪个通知。这里只有 `Hit` 一个；有好几个时，按 **Notify Name** 做 **Branch**（分支） |
| 追踪 5 格 | 每一击都会把僵尸往后推（`my_damage` 上的 **Knock Back Target**），而在快速的一串里，下一击 0.15 秒后就到，这时它还在飞。正前方 3 格的僵尸，到 `Light2` 那一击时已在 3.5 格外，到 `Light3` 那一击时将近 5 格：超出了 `my_attack` 的 3 格 |
| 规格上的 `data.damage` 6 | `my_damage` 运行 **Damage Formula**，它从 `data.damage` 读这一击有多重：不带它就应用的话，这一击就是攻击者的攻击力 1，打在护甲 2 的僵尸身上只剩 0.94 |
| 每招各有各的伤害 | 在追踪之前按 **Move** 做 **Branch**，给 `Light3` 传一个更大的 `data.damage` |
| **Asset Tags** `ability.attack` | 内置的眩晕类控制会停掉带 `ability.attack` 标签的技能：被眩晕时，这一串停下，点击也没反应 |
| 没有消耗，没有冷却 | 第一个连招用不着。每串或每次挥砍扣体力、给某一招加冷却，见[冷却、消耗与标签](./cooldowns-costs-and-tags.md) |

这个通知在玩家的游戏和服务端上都会运行，就像 `my_attack` 的 **On Notify Begin**（通知开始时）那样：僵尸受到的伤害来自服务端那次运行，每招一次。点三下就是对僵尸的三击，每击 5.904（6 点穿过它自己的 2 点护甲），每击还要再加上毒的一口。

## 5. 授予它

1. 打开 `my_kit`。在 **Abilities**（技能）里找到 `my_attack` 那条 **Grant**（授予）行：把 **Ability**（技能）设成 `my_combo`。**Input Tags**（输入标签）保持 `input.attack`。
2. **Save**。

| 为什么 | |
| --- | --- |
| 替换 `my_attack`，不要加在它旁边 | `input.attack` 上的两条授予会在一次点击时都启动：`my_attack` 的挥砍和连招的挥砍会互相切掉 |
| **Input Tags** `input.attack` | 连招只听得到授予列出的那些标签的按键。把连招图的接法用到的每个输入标签都列上：这里只有 `input.attack` |

`my_attack` 留在你的资源库里，不再使用。`my_kit` 的其他部分都不变：**V** 上的 `my_dodge` 和那些效果都还在。

## 6. 试一试

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-light-in-game.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-light-in-game.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-light-in-game.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-light-in-game.en.vtt" srclang="en" label="English">
</video>
<figcaption>点一下，然后快速点三下、再点第四下：每一击都打中，F3 + E 卡片上的 Abilities 各行跟着这一串变化，第四下又从 Light1 开始。</figcaption>
</figure>

1. **File → Exit**，然后运行 `/es reload`。
2. **F5** 切到第三人称，让一只僵尸在你正前方三格以内（`/es mount @e[type=zombie] hud es:health_bar additive` 可以显示它还剩多少血）。每一击会把它推后大约两格（`my_damage` 上的 **Knock Back Target**）：下一串之前再贴近它。
3. 点一下；然后快速点三下。

| 你做 | 发生什么 |
| --- | --- |
| 点一下 | `Light1`：右臂挥下；到 `Hit` 时僵尸掉 5.904（6 点穿过它的 2 点护甲），被推开，毒开始咬。技能随这次挥砍结束 |
| 快速点三下 | 右、左、右：`Light1`、`Light2`、`Light3`，每一击都打中。第二、第三击在前一次挥砍的接招点开始；如果你在接招点之后才点，就马上开始 |
| 点、等、再点 | 两次 `Light1`：第一次挥砍在第二下点击之前就结束了，所以这一串重新开始 |
| 在一次挥砍的前 0.05 秒里点两下 | 第二下丢掉：`next` 还没开 |
| 一直点 | `Light3` 之后又是 `Light1`，循环往复：见下文 |
| 点击时开着 **F3 + E** | **Abilities** 显示 `my_combo  ▶ running  [input.attack]`，下面是服务端那次运行的任务行，比如 `Combo: Light2 @ 0.15 → Light3`：正在播的招式、它的蒙太奇在服务端播到哪，以及一次点击正等着开始的招式。服务端的播放头比你的游戏落后大约一个 tick |

快速三下在 0.7 秒内打完：三次分明的挥砍，但很快。想让挥砍更有分量，就在 `my_light` 里调低每个招式的 **Play Rate**（播放速率）：0.8 时整串是 0.9 秒；窗口和接招点会跟着拉长。

### 第三下之后

`Light3` 没有自己的接法，**Entry** 也不出它。所以对 `Light3` 来说，`input.attack` 的点击不是它自己的键：它算作新一串的起手，**Entry** 到 `Light1` 的接法在 `Light3` 的接招点接上。一直点，这一串就会循环：右、左、右、右、左、右。

| 想要 | 做法 |
| --- | --- |
| 三下就停 | 选中 `Light3`，打开 **Finisher**（终结招）。现在它期间的点击什么都不做；它播完之后，下一次点击从 `Light1` 开始 |
| 一直循环 | 保持原样 |

背后的规则，以及有自己接法的招式的 **After Its Windows**（窗口过了再按），见[下一招怎么选](./choosing-the-next-move.md)。

| 哪里不对 | 看哪里 |
| --- | --- |
| 点击完全没反应 | `my_kit` 的那一行：**Ability** 不是 `my_combo`，或 **Input Tags** 不完全是 `input.attack`。**Entry** → `Light1` 的接法没有 **Input**（灰色，`?`）。你在第一人称下，那时 `my_combat` 不生效 |
| 没反应，日志说 `the ability 'my_combo' names the combo graph '…', which its library does not have` | `my_light` 没保存，或者选了之后又改了名：在 **Combo Graph** 里重新选它 |
| 永远只播 `Light1` | 点击是在挥砍结束之后才来的。或者接法的 **Window** 指了招式蒙太奇上没有的窗口（之后改过名，或第 2 步之后蒙太奇没保存）：这样的接法永远不会走，它的 **Window** 行会用红字说明：`Not on the montage - never taken`（蒙太奇上没有这个窗口——永远接不上） |
| 第一次挥砍播完之后第二次才开始 | 蒙太奇上没有 **Combo Cancel Point**，或者没保存：招式要先播完 |
| 挥砍在播，什么都没伤到 | 那条链挂在 **Event Activate Ability** 上，而不是 **Event On Combo Move Notify** 上；用的是 **Effects** 分类的应用节点，而不是 **Ability** 分类的；没有 **Set Effect Parameter** `data.damage`，所以这一击是攻击力 1，穿过僵尸的护甲只擦掉 0.94；`Hit` 放在接招点之后，下一次挥砍先把它切掉了；僵尸比追踪能到的地方还远 |
| 两次挥砍打架，或者一次卡顿 | `my_attack` 还在 `input.attack` 上授予着，和 `my_combo` 并排 |
| 某次挥砍看不到，但僵尸受伤了 | `swing_back` 在 `my_anim` 不播的槽位上 |
| `/es ability activate @s my_combo` 说它 `is a combo ability and was not started` | 这条命令不能启动连招：它不提供按键。请按键 |

::: info 闪避会切断这一串
挥砍中按 **V** 会冲刺，这一串就结束了；冲刺中点击会开始 `Light1`，它又切掉冲刺。每个技能的蒙太奇都会停掉另一个的。让它们轮流来，见[取消与缓冲](./cancels-and-buffering.md)。
:::

## 你刚才用到了什么

| 你做了 | 它是 | 了解更多 |
| --- | --- | --- |
| 在每个蒙太奇上放一个 **Combo Window** `next` | 点击什么时候对指了它的接法算数 | [连招用的蒙太奇](./montages-for-combos.md#连招窗口) |
| 在 0.2 秒放一个 **Combo Cancel Point** | 下一招从哪里开始 | [连招用的蒙太奇](./montages-for-combos.md#接招点) |
| 做了 `my_light`：三个招式、三根接法 | 一张连招图 | [连招图编辑器](./combo-editor.md) |
| 在两根接法上选了 **Window** `next` | 点击只在那个窗口里算数 | [下一招怎么选](./choosing-the-next-move.md) |
| 在 `my_combo` 的 **Combo Graph** 里指定 `my_light` | 一个技能播完整串 | [连招](./index.md#怎样挂在技能上) |
| 把命中挂在 **Event On Combo Move Notify** 上 | 正在播的那一招的 **Montage Notify** | [连招用的蒙太奇](./montages-for-combos.md#伤害：蒙太奇通知) |
| 把它授予在 `input.attack` 上 | 授予要列出连招图的接法用到的每个输入 | [授予与激活](../abilities/granting-and-activation.md#输入标签) |

## 下一步

| 阅读 | 了解 |
| --- | --- |
| [终结招、按住与蓄力](./finishers-and-charges.md) | 放在单独一个键上、结束这一串的重击，按住出的重击，以及蓄力 |
| [冷却、消耗与标签](./cooldowns-costs-and-tags.md) | 每次挥砍扣体力，给某一招加冷却 |
| [取消与缓冲](./cancels-and-buffering.md) | 从挥砍的收招里闪避出去，以及按早了的闪避会等到收招 |
