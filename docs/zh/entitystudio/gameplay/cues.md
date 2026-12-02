# Gameplay 提示

Gameplay 提示是一次命中、一次治疗或一次中毒里，玩家看得到、听得到的那部分：火花、一团烟、声音。效果、技能、脚本和蒙太奇通过指名一个 `cue.*` 标签来播放提示。**Gameplay Cue**（Gameplay 提示）资产说明这个标签是什么样子、什么声音。提示不改变游戏里的任何东西：它们画在玩家的游戏里和编辑器里，服务端从不播放它们。

```mermaid
flowchart LR
  E[效果：Gameplay 提示] --> T[提示标签]
  A[技能：提示节点] --> T
  S[脚本：提示节点] --> T
  N[蒙太奇：提示通知] --> T
  T --> C[Gameplay 提示资产]
  C --> F[身体上的特效和声音]
```

## 四个时刻

每一个提示事件都是四个时刻之一。提示会收到哪几个，取决于是什么在播放它。

| 时刻 | 什么时候 | 为谁播放 |
| --- | --- | --- |
| **On Active**（上身时） | 提示开始：持续效果生效或恢复，**Add GameplayCue** 运行 | 只为看到它上身的玩家 |
| **While Active**（在身上期间） | 紧接在 On Active 之后；提示还在时有玩家进入视野，也会再为他发一次 | 每个看得到这个身体的玩家 |
| **Executed**（执行时） | 一次性的：即时效果生效，周期效果跳一下，**Execute GameplayCue** 运行 | 每个看得到这个身体的玩家 |
| **Removed**（移除时） | 提示结束：效果结束或被抑制，**Remove GameplayCue** 运行 | 每个看得到这个身体的玩家 |

| 什么在播放它 | 发出的时刻 |
| --- | --- |
| **Instant**（即时）效果 | Executed |
| **Has Duration**（有持续时间）或 **Infinite**（无限）效果 | 生效时发 On Active 和 While Active，结束时发 Removed。被抑制时发 Removed，恢复时再发一次 On Active 和 While Active |
| 同样的效果，带 **Period**（周期） | 上面这些，外加每一跳都发 Executed |
| 一层堆叠落到已有的效果上 | 再发一次 On Active 和 While Active，除非效果的 **Suppress Stacking Cues**（堆叠时不重播提示）开着 |

持续效果在身上期间，身体持有它的提示标签。**Is Gameplay Cue Active**（Gameplay 提示是否激活）和每一种标签条件都能读到它们。效果见[效果](./effects/index.md)，周期和堆叠见[持续时间、周期与堆叠](./effects/duration-and-stacking.md)。

## Gameplay 提示资产

<figure><img src="/assets/entitystudio/gameplay/cue-editor.webp" alt="my_hit_cue 在它的标签页里打开，状态 Saved：Gameplay Cue Tag 为 cue.hit，Style 为 Burst，Is Override 开；Burst Effects 展开，有一行 Particles，FX 为 photon:ares_wither_queen/hit，还有一行 Sounds，Sound 为 minecraft:entity.player.attack.strong，旁边是试听用的 Play 按钮；没有其他分组，因为 Burst 提示没有"><figcaption>下面例子里的 <code>my_hit_cue</code>：<b>Burst</b>，<b>Burst Effects</b> 里有一个特效和一个声音。</figcaption></figure>

在 **Resources**（资源面板）里做一个：**Gameplay Abilities**（技能系统）→ **Gameplay Cues**（Gameplay 提示），选你的文件夹，右键空白处 → **Add a New Resource**（添加新资源），再 **Rename**（重命名）它。它保存为 `<name>.es_gameplay_cue.nbt`。双击它，就在自己的标签页里打开，和效果一样，有 **Save**（保存）和 **Saved**（已保存）/ **Unsaved changes**（有未保存的更改）那一行。不保存就关掉标签页，改动会丢失。保存后的提示在运行中的游戏里马上就能播放，不用重启。

提示资产是按它的标签找到的，从不按文件名：没有东西会指名这个文件。资产必须在它播放所在的那个预制体的资源库里。

### 最上面几行

| 行 | 默认 | 做什么 |
| --- | --- | --- |
| **Gameplay Cue Tag**（Gameplay 提示标签） | 空 | 这个资产应答的标签。没有自己资产应答的子标签，它也会应答：`cue.hit` 资产也会为 `cue.hit.blocked` 播放，除非存在一个 `cue.hit.blocked` 资产。为空：它永远不会播放 |
| **Style**（类型） | **Burst**（一次性） | **Burst**：每次 Executed 时播放它的 **Burst Effects**（一次性表现），什么都不保留。**Looping**（持续）：只要提示还在，每个身体一份，从另外四个分组里播放 |
| **Is Override**（覆盖父级） | 开 | 开：这个资产应答一个子标签时，父标签的资产不再一起播放。关：这个播完后，接着播下一个父级的资产 |

### 每种类型播放什么

编辑器只显示所选 **Style** 的分组：**Burst** 显示 **Burst Effects**，**Looping** 显示另外四个。隐藏分组里的行会保留，切回来时还在。只有所选类型的分组才会播放。

| 分组 | 类型 | 播放 |
| --- | --- | --- |
| **Burst Effects** | Burst | 每次 Executed 时播一次。On Active、While Active 和 Removed 时什么都不播 |
| **Application Effects**（上身表现） | Looping | 提示上身时（On Active）播一次，只为看到它上身的玩家 |
| **Looping Effects**（持续表现） | Looping | 从 While Active 一直播到 Removed。不管有多少效果在播放这个提示，都只起一份。Removed 时，它的特效自然消散，声音按各自那一行的设置淡出 |
| **Recurring Effects**（执行表现） | Looping | 提示在身上期间，每次 Executed 时播放：周期效果的每一跳 |
| **Removal Effects**（移除表现） | Looping | 提示移除时（Removed）播一次 |

::: warning 持续效果上的 Burst 提示什么也不播
没有 **Period** 的 **Has Duration** 或 **Infinite** 效果从不发 Executed。它上面指名的 **Burst** 提示会一直不出声，效果编辑器会在那一行提示下面用黄字写明：*什么都不播：持续效果上的一次性表现*。给效果一个周期，或者把提示改成 **Looping**，并填它的 **Application Effects** 或 **Looping Effects**。
:::

两个效果播放同一个 Looping 提示时，它会一直保持到最后一个效果移除：Removal 只在最后播一次。

每个分组都有一个 **Particles**（粒子）列表和一个 **Sounds**（声音）列表。按 **+** 加一行。没选特效或没选声音的行会被跳过。

### 粒子行

| 行 | 默认 | 做什么 |
| --- | --- | --- |
| **FX**（特效） | 无 | 要播放的 Photon 特效。输入可以搜索 |
| **Bone**（骨骼） | 空 | 播在身体的什么位置，按骨骼名，手动输入。为空：就是身体本身。提示播在命中点或某个位置上时不用它 |
| **Attached**（附着） | 关 | 生成后跟着身体或骨骼走。关：留在生成的位置。播在命中点或某个位置上的提示从不跟随 |
| **Offset**（偏移） | 0, 0, 0 | 从生成的位置挪开，在那个位置自己的坐标系里 |
| **Rotation**（旋转） | 0, 0, 0 | 欧拉角（度），X Y Z，叠加在生成位置的朝向上 |
| **Scale**（缩放） | 1, 1, 1 | 它的大小 |
| **Chance To Play**（播放概率） | 1 | 0 到 1：每次播放的可能性有多大 |
| **Locally Controlled Source**（本地控制判定对象） | **Instigator**（发起者） | 下面的策略问的是谁的操控：**Instigator**，引发效果的一方；或者 **Target**（目标），播放所在的身体 |
| **Locally Controlled Policy**（本地控制策略） | **Always**（总是） | **Always**；**Local Only**（仅本地控制者），只在操控来源的那个玩家的游戏里播（只给那个玩家看的一闪）；**Not Local**（除本地控制者），在其他所有人的游戏里播 |

### 声音行

| 行 | 默认 | 做什么 |
| --- | --- | --- |
| **Sound**（声音） | `minecraft:ui.button.click` | 游戏注册过的一个声音，按 ID。输入可以搜索。旁边的 **Play**（播放）按钮按这一行的 **Volume** 和 **Pitch** 播放它 |
| **Bone** | 空 | 和粒子一样 |
| **Attached** | 关 | 播放期间跟着身体或骨骼走。播在命中点的声音不管怎样都留在命中点 |
| **Volume**（音量） | 1 | 0 到 4。1 是注册时的音量 |
| **Pitch**（音调） | 1 | 0.5 到 2 |
| **Looping Fade Out Duration**（持续声音淡出时长） | 0.5 | 仅 **Looping Effects**：提示移除时，声音淡出要多少秒。0 立刻停止 |
| **Looping Fade Volume Level**（持续声音淡出音量） | 0 | 仅 **Looping Effects**：停止之前淡到的音量 |
| **Chance To Play** | 1 | 和粒子一样 |
| **Locally Controlled Source** / **Policy** | **Instigator** / **Always** | 和粒子一样 |

新的声音行一开始是点击声，所以保存前记得换掉。

除了 **Play** 按钮，提示编辑器里没有预览：到游戏里去试提示。

### 在哪里播放

每个特效和声音按这个顺序选位置：

1. **在命中点**。播放它的效果是通过一次被阻挡的命中（追踪、攻击）生效的：它播在撞击点，朝向背离表面。
2. **在给它的位置上**。**Make Gameplay Cue Parameters From Hit Result**（从命中结果构建 Gameplay 提示参数）会给出一个。
3. **在身体上**，在 **Bone** 处；**Bone** 为空时，就在身体本身（它站的地方，它的脚下）。

### 哪个资产应答

| 情况 | 播放什么 |
| --- | --- |
| 有一个对应这个标签本身的资产 | 就是它 |
| 这个标签没有，它的父标签有一个 | 父标签的：`cue.hit` 资产会为 `cue.hit.spark` 播放 |
| 这个标签有一个，它的父标签也有一个 | 这个标签的。它的 **Is Override** 关着时，接着播父标签的 |
| 两个资产标签相同 | 资源库先列出的那个。保存一个标签已经被别的资产应答的资产时，会弹出 **Cue Tag Already Answered**（提示标签已被应答）提示，说出另一个是谁，游戏日志会说播放的是哪个。一个标签只留一个资产 |
| 同一个标签有一个从 Java 注册的提示 | Java 的那个。见[Java 中的技能与提示](./java/abilities.md#注册一个) |
| 这个标签和它的所有父标签都没有资产 | 什么都不播，也不记日志 |

## 播放提示的四种方式

### 从效果

效果的 **Gameplay Cues**（Gameplay 提示）分组：

| 行 | 默认 | 做什么 |
| --- | --- | --- |
| **Cues**（提示列表） | 空 | 每个提示一行。每一行在效果发出的时刻播放它的 **Cue Tags**，见[四个时刻](#四个时刻) |
| → **Cue Tags**（提示标签） | 空 | 要播放的标签，按约定是 `cue.something` |
| → **Magnitude Attribute**（数值属性）、**Min Level**（最低等级）、**Max Level**（最高等级） | 空、0、0 | 交给提示的数值（这一击造成了多少、从 0 到 1 缩放后的等级）。**Gameplay Cue** 资产不读它们；只有用 Java 写的提示才读 |
| **Require Modifier Success To Trigger Cues**（修饰器成功才触发提示） | 开 | 一次执行只有在它做的某件事生效了时，才播放它的提示：打在没有这个属性的身体上，什么都不播。没有东西要执行的效果总是播放 |
| **Suppress Stacking Cues** | 关 | 关：第二次应用堆叠到这个效果上时，会再播一次 On Active 和 While Active。开：只有第一次播 |

::: warning 没有技能系统的身体上，效果不播提示
原版僵尸没有 **Ability System**（技能系统）：效果照样能伤到它，但它们的提示一个都不会在它身上播放。僵尸身上的火花必须来自攻击者的技能，就像[第一个例子](#例子：刀刃落处的火花)那样。见[原版生命值与伤害](./vanilla-health-and-damage.md#es-的伤害)。
:::

### 从技能

在技能图表的 **Gameplay Cues** 文件夹里。它们播放在技能自己的身体上。

| 节点 | 引脚 | 时刻 |
| --- | --- | --- |
| **Execute GameplayCue On Owner**（在拥有者上执行 Gameplay 提示） | **Gameplay Cue Tag**、**Effect Context**（效果上下文；未连线时：这个技能在它的身体上） | Executed |
| **Execute GameplayCueWithParams On Owner**（在拥有者上带参数执行 Gameplay 提示） | **Gameplay Cue Tag**、**Gameplay Cue Parameters**（Gameplay 提示参数） | Executed，带技能的等级 |
| **Add GameplayCue To Owner**（给拥有者添加 Gameplay 提示） | **Gameplay Cue Tag**、**Effect Context**、**Remove On Ability End**（技能结束时移除，默认开） | On Active 和 While Active，直到被移除 |
| **Add GameplayCueWithParams To Owner**（给拥有者带参数添加 Gameplay 提示） | **Gameplay Cue Tag**、**Gameplay Cue Parameters**、**Remove On Ability End**（开） | 同上，带给的参数和技能的等级 |
| **Remove GameplayCue From Owner**（从拥有者移除 Gameplay 提示） | **Gameplay Cue Tag** | Removed |

在玩家自己的游戏里，预测的技能播放的提示会马上播。服务端把它发给其他所有人，玩家的游戏不会把服务端那一份再播一次。预测的技能怎样运行，见[技能](./abilities/index.md#两端：预测与裁定)。

### 从任何脚本

| 节点 | 做什么 |
| --- | --- |
| **Execute GameplayCue On Actor (Burst)**（「在 Actor 上执行 Gameplay 提示（Burst）」） | 在 **Target**（目标；未连线时：脚本自己的身体）上播放一次 Executed，带上给的 **Parameters**（参数） |
| **Add GameplayCue On Actor (Looping)**（「在 Actor 上添加 Gameplay 提示（Looping）」） | 把提示加到 **Target** 上，直到被拿掉 |
| **Remove GameplayCue On Actor (Looping)**（「从 Actor 上移除 Gameplay 提示（Looping）」） | 把它拿掉 |
| **Make Gameplay Cue Parameters From Hit Result** | 让提示播在一次命中落下的地方的参数，朝向背离表面。把追踪的 **Blocking Hit**（阻挡命中）接给它 |
| **Is Gameplay Cue Active** | 身体是否持有这个提示的标签，不管来自效果还是来自 Add |

**Target** 是一个 ES 对象，所以这些节点碰不到原版生物。在有 **Ability System** 的身体上，只有脚本在服务端运行时它们才会播放，服务端再把提示发给每个玩家。在玩家的游戏里它们什么也不做，每个节点在日志里提示一次。在没有技能系统的身体上，它们只在运行脚本的那个游戏里播放，别处都不播。

### 从蒙太奇

**GameplayCue (Burst)**（「Gameplay 提示（Burst）」）和 **GameplayCue (Looping)**（「Gameplay 提示（Looping）」）通知会在蒙太奇驱动的身体上播放提示。每个播放这个蒙太奇的游戏都自己播放提示，什么都不发送。见[GameplayCue (Burst) 和 GameplayCue (Looping)](../animation/montages/notifies-and-curves.md#gameplaycue-burst-和-gameplaycue-looping)。

## 例子：刀刃落处的火花

你左键上的技能已经会追踪一条线、伤害它打中的东西了：`my_combo`，在每个招式的 `Hit` 处（[第一个连招](./combos/first-combo.md#_4-做技能)）；如果你跳过了连招一节，就是 `my_attack`（[第一个技能](./first-ability.md)）。两者的这条链是一样的。现在给这一击加上火花和声音。

1. **Resources** → **Gameplay Abilities** → **Gameplay Cues**：在你的文件夹里 **Add a New Resource**，改名为 `my_hit_cue`，双击它。
2. **Gameplay Cue Tag**：`cue.hit`（在选择器里的 `cue` 下面，显示为 `cue.hit [Hit]`）。**Style**：**Burst**。
3. **Burst Effects** → **Particles** → **+**。**FX**：输入 `hit`，选 `photon:ares_wither_queen/hit`，也就是动画一章 [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip) 里的命中爆裂特效。
4. **Burst Effects** → **Sounds** → **+**。**Sound**：`minecraft:entity.player.attack.strong`。按 **Play** 听一下。
5. **Save**。
6. 打开那个技能（`my_combo`）。从追踪连进去的最后一个节点（应用 `my_poison` 的那个；如果没有毒，就是应用 `my_damage` 的那个）接着往下：

   | 节点 | 设置 / 连到 |
   | --- | --- |
   | **Branch**（分支） | 接在 **Line Trace By Channel**（按通道线条追踪）的 **Hit**（命中）上。**True**（真）→ Execute GameplayCueWithParams On Owner |
   | **Make Gameplay Cue Parameters From Hit Result** | **Hit Result**（命中结果）← 追踪的 **Blocking Hit** |
   | **Execute GameplayCueWithParams On Owner** | **Gameplay Cue Tag** 设 `cue.hit`；**Gameplay Cue Parameters** ← 上面那个节点 |

7. **Save**。

到游戏里对僵尸挥一下：爆裂特效和声音在线碰到它的地方炸开。对着墙挥，火花出在墙上，因为追踪会停在方块上。对着空处挥什么都不播：没有 **Branch** 的话，没打中时提示会播在你自己脚下，因为没打中的追踪不给参数任何位置。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/hit-spark.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/hit-spark.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/hit-spark.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/hit-spark.en.vtt" srclang="en" label="English">
</video>
<figcaption>编辑器里的第 1 到 5 步：做出 <code>my_hit_cue</code>，<code>cue.hit</code>，<b>Burst</b>，命中爆裂特效和重击音效，<b>Save</b>。然后在游戏里，第 6 步做完后：线碰到僵尸的地方炸开特效，碰到墙时出在墙上，对着空气挥则什么都没有。</figcaption>
</figure>

提示由攻击者的技能播放，播在攻击者的身体上，位置是命中给出的那个点。这就是它能出现在僵尸身上的原因：效果的提示会在僵尸身上播放，而僵尸没有 **Ability System**，一个都不播。

## 例子：每咬一口冒一下

`my_poison`（[例子：淬毒的刀刃](./effects/duration-and-stacking.md#例子：毒刃)）每秒咬一口。每一口也可以播放 `my_hit_cue`。

1. 打开 `my_poison`。**Gameplay Cues** → **Cues** → **+**。**Cue Tags**：`cue.hit`。**Save**。
2. 给自己下毒：`/es effect apply @s my_poison`。每咬一口，都会在你脚下播放爆裂特效和声音。开着 **F3 + E** 时，**Effects** 一行会倒数到下一跳的时间。
3. 对僵尸挥一下：第一个例子里的火花照样在刀刃落下的地方播放，但之后的毒咬在僵尸身上什么都不播：毒每咬一口，它只闪一下红。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/poison-cue.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/poison-cue.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/poison-cue.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/poison-cue.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>/es effect apply @s my_poison</code>：它咬的五口，每一口都在你脚下炸开一下，<b>F3 + E</b> 的 <b>Effects</b> 一行在倒数。然后对僵尸挥两下：刀刃落下的地方是第一个例子的火花，之后的毒咬在僵尸身上什么都不播，它只是闪红。</figcaption>
</figure>

毒是周期性的，所以每一口都发 Executed，**Burst** 提示应答它。在你自己身上，这一口没有命中点可播，所以播在身体上，也就是脚下。在僵尸身上，这一口照样作为伤害生效，但僵尸没有 **Ability System**，不播任何提示。

## 做法

| 想要 | 做法 |
| --- | --- |
| 打中什么都出火花，原版生物也算 | 从技能里：**Make Gameplay Cue Parameters From Hit Result** → **Execute GameplayCueWithParams On Owner**，和第一个例子一样 |
| 身体中毒期间一直冒烟 | 一个 **Looping** 提示，烟放在 **Looping Effects** 里，**Attached** 开着；毒的 **Cue Tags** 指名它。只在有 **Ability System** 的身体上显示 |
| 增益开始时一闪，结束时冒一下 | 一个 **Looping** 提示：**Application Effects** 和 **Removal Effects** |
| 技能运行期间一直发光 | **Add GameplayCue To Owner**，开着 **Remove On Ability End** |
| 只有出手的那个玩家看得到的一闪 | **Locally Controlled Policy** 设 **Local Only**，**Locally Controlled Source** 设 **Instigator** |
| 每次挥砍都有呼的一声 | 在蒙太奇上放一个 **GameplayCue (Burst)** 通知，见[GameplayCue (Burst) 和 GameplayCue (Looping)](../animation/montages/notifies-and-curves.md#gameplaycue-burst-和-gameplaycue-looping) |
| 五次里出一次火花 | **Chance To Play** 0.2 |

## 坑

| 症状 | 原因 |
| --- | --- |
| 僵尸身上什么都不播 | 效果的提示不会在没有 **Ability System** 的身体上播放。从攻击者的技能里播放提示 |
| 持续效果什么都不播 | 没有 **Period** 的效果上用了 **Burst** 提示：见[每种类型播放什么](#每种类型播放什么) |
| 完全什么都不播 | 没有资产应答这个标签，资产的 **Gameplay Cue Tag** 是空的，或者资产不在预制体的资源库里。没人应答的提示不会记日志 |
| 播放的资产和预期的不一样 | 两个资产标签相同，或者这个标签自己的资产缺了，由父标签的资产应答 |
| **Execute GameplayCue On Actor** 节点什么也不做 | 它在玩家的游戏里、为一个有 **Ability System** 的身体运行了（日志会说）：在服务端运行它 |
| 提示播在攻击者脚下 | 播放时既没有命中也没有位置：没打中的追踪，或者没带参数的 **Execute GameplayCue On Owner** |
| 一次命中出了两个火花 | 技能播放了提示，效果也指名了它，而目标有 **Ability System**。留一个 |
| **Magnitude Attribute** 改了没用 | **Gameplay Cue** 资产不读它 |

提示没有调试器视图，也没有命令。要确认一个提示有没有触发，先给它一个响亮的声音。
