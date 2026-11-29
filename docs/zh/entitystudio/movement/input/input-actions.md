# 输入动作

**Input Action**（输入动作）是玩家能做的一件事，名字和具体按键无关：移动、跳跃、匍匐。脚本监听的是动作，从来不是按键；[输入上下文](./input-contexts.md)说明哪个键输入给哪个动作。这一页讲怎么做一个动作、它的每一行、十四个内置动作，以及本章其余部分要用的两个动作 `my_prone` 和 `my_dash`。

## 做一个

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/input-action-new.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/input-action-new.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/input-action-new.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/input-action-new.en.vtt" srclang="en" label="English">
</video>
<figcaption>在 <b>global</b> 文件夹里做出 <code>my_prone</code>，给它一个 0.3 秒的 <b>Hold</b> 触发器，然后保存。</figcaption>
</figure>

1. **Resources**（资源）→ **Input**（输入）→ **Input Action**，选你自己的文件夹（**global**，或你加的文件夹）。
2. 在空白处右键 → **Add a New Resource**（添加新资源）。右键新资产 → **Rename**（重命名），给它起名。
3. 双击它。它会在单独的标签页里打开。
4. 设置它的各行（见下），然后 **Save**（保存）。

<figure>
<img src="/assets/entitystudio/movement/input-action-editor.webp" alt="在标签页里打开并已保存的 my_prone：Digital (Bool)，一个 Hold 触发器，Hold Time 为 0.3，没有修饰器，没有输入标签">
<figcaption>标签页里已保存的 <code>my_prone</code>：一个 <b>Hold</b> 触发器，<b>Hold Time</b> 0.3。</figcaption>
</figure>

| 标签页的部分 | |
| --- | --- |
| **Save** | 写入资产。按下之前，改动只存在于这个标签页里；标题显示 `*`，状态显示 **Unsaved changes**（有未保存的更改）。有没保存的改动时关闭标签页，会先问你 |
| 状态 | **Saved**（已保存）、**Unsaved changes** 或 **Read-only (built-in)**（只读·内置） |
| **Create Editable Copy**（创建可编辑副本） | 只在内置资产上有：问你要一个文件夹和名字，把副本放进那个文件夹 |

内置动作在同一页的 **registered** 文件夹里。它们以只读方式打开：各行能展开，但不能编辑，**Save** 一直不可用。要改一个，就 **Create Editable Copy**，然后在所有地方改用副本：指定了内置动作的上下文和入口仍然用内置的那个。

保存的改动会立刻传到正在运行的游戏，不用重新加载世界。保存时按到一半的按住会重新开始。

## 每一行

| 行 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- |
| **Value Type**（值类型） | **Digital (Bool)**（数字·布尔） | 动作的值是什么形状。决定它的脚本入口上 **Value**（值）引脚的类型。见 [Value Type](#value-type) | 入口连好线之后再改，入口的 **Value** 引脚会换类型，原来的连线可能就接不上了 <!-- check: whether an existing Input Action entry redefines its Value pin when the action's Value Type changes after it was placed --> |
| **Accumulation**（累积方式） | **Take Highest Absolute Value**（取最大绝对值） | 绑到这个动作上的多个键的值怎么合起来。见 [Accumulation](#accumulation) | 由两个相反的键组成的移动如果不改它，赢的不是最后按下的键，而是值更大的那个 |
| **Triggers**（触发器） | 空 | 不管动作是怎么绑的，它什么时候触发。它们在每条绑定自己的触发器之后运行，只能让条件更严：这里放一个 **Down**（持续按下），不会让绑定上带 **Hold**（按住）的键提前触发。**+** 加的是一个 **Pressed**（按下） | 见[触发器与输入修饰器](./triggers-and-modifiers.md) |
| **Modifiers**（修饰器） | 空 | 在每条绑定自己的修饰器之后，加工合起来的值。顺序有影响。**+** 加的是一个 **Negate**（取反） | **+** 加的 **Negate** 会把三个轴都取反；不想要的轴取消勾选 |
| **Input Tags**（输入标签） | 空 | 这个动作代表哪些技能输入标签。见 [Input Tags](#input-tags) | 为空时：除非经过脚本，没有技能能听到这个动作 |

### Value Type

| **Value Type** | **Value** 引脚 | 一个键给出什么 | 用于 |
| --- | --- | --- | --- |
| **Digital (Bool)** | 布尔：值不为零时为 true | 按着时是 1 | 一个按钮：跳跃、匍匐、冲刺 |
| **Axis 1D (Float)**（一维轴·浮点） | 浮点数 | 按着时是 1；轴给的是它的移动量 | 一个轴：一个键和它相反的键（其中一个取反）、一个鼠标轴 |
| **Axis 2D (Vector 2D)**（二维轴·2D 向量） | 2D 向量 | 1，在 X 上 | 两个轴：四个键组成的 **Move**（移动）、鼠标的 **Look**（环顾） |
| **Axis 3D (Vector)**（三维轴·向量） | 向量 | 1，在 X 上 | 三个轴，比如带上下的飞行移动 |

每个键只给一个数，放在 X 上。键的值，以及每个修饰器之后的值，都会按动作的类型截掉多出来的部分：Digital 或 1D 动作只留 X，2D 动作留 X 和 Y。所以把一个键挪到 Y 上的 **Swizzle**（交换轴）在 1D 动作上什么也给不出；而 2D 动作要让一个键落到 Y 上，就一定要用它。

Digital 动作仍然带着键或轴动了多少，所以触发器的 **Actuation Threshold**（驱动阈值）可以拿来和它比较。

### Accumulation

| **Accumulation** | 动作上有多个键时 | 用于 |
| --- | --- | --- |
| **Take Highest Absolute Value** | 每个轴上，离零最远的值胜出 | 一个动作绑两个键（空格和一个鼠标按键都能跳）：两个都按着仍然只算一次按下 |
| **Cumulative**（累加） | 每个轴分别相加 | 一个动作上的相反键：**Move** 上 W 给 +1、S 给 −1，所以两个都按着是 0，身体停下 |

### Input Tags

选 `input.attack` 这样的标签。动作开始触发时，玩家操控的那个身体的技能系统会得知每个标签按下了：用这个输入标签授予的技能会启动，已经在运行的会听到这次按下。动作停止触发时，不管是 **Completed**（已完成）还是回到 **Ongoing**（持续中），技能系统都会得知这个标签松开了。两个动作带同一个标签时只按下一次，最后一个停下时才松开。

下面的八个战斗动作自带各自的标签。技能怎么响应输入标签，见[授予与激活](../../../../en/entitystudio/gameplay/abilities/granting-and-activation.md#input-tags)。<!-- check: point this at the zh chapter 7 page once it is translated -->

## 内置动作

除非表里另有说明，它们都是 **Digital (Bool)**、**Take Highest Absolute Value**，没有修饰器，没有触发器。

| 动作 | Id | 不同之处 | 输入标签 | 在 **Default Controls**（默认操作）里 |
| --- | --- | --- | --- | --- |
| **Move** | `es_move` | **Axis 2D (Vector 2D)**，**Cumulative**。X 向前，Y 向左 | | W、S、A、D |
| **Look** | `es_look` | **Axis 2D (Vector 2D)**，**Cumulative**。X 左右转，Y 上下转 | | 未绑定 |
| **Jump**（跳跃） | `es_jump` | | | 空格 |
| **Sneak**（潜行） | `es_sneak` | | | Shift |
| **Sprint**（疾跑） | `es_sprint` | | | Ctrl |
| **Toggle Flight**（切换飞行） | `es_toggle_fly` | 触发器 **Repeated Press**（连续按下）：0.3 秒内按两次，也就是 Minecraft 起飞用的双击 | | 空格 |
| **Attack**（攻击） | `es_attack` | | `input.attack` | 未绑定 |
| **Heavy Attack**（重攻击） | `es_attack_heavy` | | `input.attack.heavy` | 未绑定 |
| **Skill**（技能） | `es_skill` | | `input.skill` | 未绑定 |
| **Dodge**（闪避） | `es_dodge` | | `input.dodge` | 未绑定 |
| **Block**（格挡） | `es_block` | | `input.block` | 未绑定 |
| **Interact**（交互） | `es_interact` | | `input.interact` | 未绑定 |
| **Confirm**（确认） | `es_confirm` | | `input.confirm` | 未绑定 |
| **Cancel**（取消） | `es_cancel` | | `input.cancel` | 未绑定 |

资源面板、资产行、标签页标题、**Input Action** 入口的标题（**Input Action: Jump**）和调试器的 **Player Input**（玩家输入）一栏显示的是名字；Java 和调试器的 **Input Context**（输入上下文）一栏用的是 id。

| 为什么 | |
| --- | --- |
| **Look** 不绑 | 绑鼠标会把视角从 Minecraft 手里拿走，而另外两个轴只报告视角转了多少。没有适合所有人的默认：见[自己转动视角](./input-in-scripts.md#自己转动视角) |
| 战斗动作不绑 | 用哪个键战斗由你的游戏决定，写在你自己的上下文里。它们没有触发器，所以键按着多久它们就按着多久：正在运行的格挡能听到键松开。轻按或按住放在绑定上 |
| **Jump** 和 **Toggle Flight** 共用空格 | 一个要键一直按着（看状态），另一个要按两下（看按下的那一刻），和 Minecraft 一样。会跳但不能飞的身体只绑第一个 |

## 例子：`my_prone` 和 `my_dash`

本章其余部分用到你自己的两个动作：

| 动作 | **Value Type** | **Triggers** | 绑到 | 用在 |
| --- | --- | --- | --- | --- |
| `my_prone` | **Digital (Bool)** | **Hold**，**Hold Time**（按住时间）0.3，**One Shot**（单次）关 | `my_keys` 里的原始按键 C | 趴下并爬过一格高的缝，见[跳跃与姿态](../character-movement/stances-and-jumps.md) |
| `my_dash` | **Digital (Bool)** | **Pressed** | `my_keys` 里的原始按键 V | 冲刺，见[例子：冲刺](../moves/motion-warping.md#例子：冲刺) |

1. 按[做一个](#做一个)做出 `my_prone`：**Triggers** → **+** → 展开新行的 **Type**（类型），选 **Hold** → **Hold Time** 填 0.3。**Save**。
2. 用同样的方法做 `my_dash`：**Triggers** → **+** 加的就是 **Pressed**，正是它要的。**Save**。
3. 在你的上下文 `my_keys` 里把两个都绑上：见[你自己的按键](./input-contexts.md#你自己的按键)。
4. 在 `my_controls` 里给 `my_prone` 加一个 **Input Action** 入口：**Triggered**（已触发）→ 勾上 **Prone**（匍匐）的 **Set Movement Input**（设置移动输入）。

| 为什么 | |
| --- | --- |
| `my_prone` 上的 **Hold** 0.3 | 轻按 C 什么也不做；按住 0.3 秒动作才触发，并且 C 一直按着时每帧都在触发，所以身体一直趴着。松开后入口不再要求：它就站起来 |
| **One Shot** 关 | 开着的话，动作只触发一帧，身体又会站起来 |
| `my_dash` 上的 **Pressed** | **Triggered** 只发出一次，在 V 按下的那一帧。没有触发器的话，V 按着的每一帧都会发出，冲刺就会一遍又一遍地播 |
| 触发器放在动作上，不放在绑定上 | 以后再绑第二个键，它也一样是按住或按下 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 入口从不运行 | 没有生效的上下文绑了这个动作；或者预制体以 **Skin** 或 **Additive** 方式穿着，见[输入](./index.md#两条规则) |
| 改内置动作没用 | 它是只读的。**Create Editable Copy**，然后把绑定和入口都指向副本 |
| W 和 S 一起按时朝一个方向走 | **Accumulation** 是 **Take Highest Absolute Value**。改用 **Cumulative** |
| 交换过轴的键什么也没加上 | 动作是 **Digital** 或 **Axis 1D**：Y 被丢掉了。改成 **Axis 2D (Vector 2D)** |
| 新加一行触发器后动作不再触发 | 一个没有 **Chord Action**（和弦动作）的 **Chord**（和弦）：它会拒绝这个动作。**+** 加的是 **Pressed**；改 **Type** 时只改成你真正想要的触发器 |
| 按键时技能不启动 | **Input Tags** 为空，或者没有技能是用这个标签授予的 |

Java 方面：[输入动作](../java/input.md#输入动作)。
