# 输入

玩家按下的键怎样变成脚本收到的事件：按键、按键输入给的动作、参与其中的组件，以及两条容易让人栽跟头的规则。后面几页逐一讲每个部分。

| 页面 | 内容 |
| --- | --- |
| [输入动作](./input-actions.md) | 玩家能做的事、内置的动作，以及自己做一个 |
| [输入上下文](./input-contexts.md) | 哪个键输入给哪个动作、逐行看 Default Controls、优先级、人称视角、从 Minecraft 手里拿走鼠标按键 |
| [触发器与输入修饰器](./triggers-and-modifiers.md) | 按住、轻按、双击、组合键；把一个值取反、交换轴、平滑 |
| [脚本里的输入](./input-in-scripts.md) | **Input Action**（输入动作）入口、**Set Movement Input**（设置移动输入）、视角、输入锁、蒙太奇窗口 |

## 从按键到入口

```mermaid
flowchart LR
    K["按键"] --> B["绑定"]
    B --> A["输入动作"]
    A --> E["事件"]
    E --> S["Input Action 入口"]
    S --> R["请求"]
```

| 阶段 | 发生什么 | 在哪设置 |
| --- | --- | --- |
| 按键 | 一个键、一个鼠标按键，或四个鼠标轴之一，给出一个数：键按着时是 1，轴给的是鼠标的移动量 | [按键来源](./input-contexts.md#按键来源) |
| 绑定 | 一个生效中的输入上下文里的一行：这个键输入给这个动作。绑定自己的触发器和修饰器先运行，只作用在这一个键上 | [输入上下文](./input-contexts.md) |
| 输入动作 | 绑定到它的所有键的值合在一起，然后运行动作自己的修饰器和触发器 | [输入动作](./input-actions.md) |
| 事件 | 动作的状态和上一帧相比怎么变了：**Started**（已开始）、**Triggered**（已触发）、**Ongoing**（持续中）、**Canceled**（已取消）或 **Completed**（已完成） | [事件](#事件) |
| **Input Action** 入口 | 脚本里对应这个动作的入口，对每个发生了的事件运行对应的出口，带上动作的 **Value**（值） | [脚本里的输入](./input-in-scripts.md) |
| 请求 | 入口里的 **Set Movement Input** 把这次按键的意思（向前推、跳）写进身体这个 tick 要的东西里 | [Set Movement Input](./input-in-scripts.md#set-movement-input) |

## 事件

每一帧，动作最后都处在三种状态之一：无、**Ongoing**（正在观察，还没满足：还没按够时间的按住）或 **Triggered**（满足了）。事件就是从上一帧的状态到这一帧状态的变化。

| 上一帧 | 这一帧 | 事件 |
| --- | --- | --- |
| 无 | Ongoing | **Started** |
| 无 | Triggered | **Started**，然后 **Triggered**，都在同一帧 |
| Ongoing | Ongoing | **Ongoing**，每帧一次 |
| Ongoing | Triggered | **Triggered** |
| Ongoing | 无 | **Canceled**：还没满足就放弃了，比如按住太早松开 |
| Triggered | Triggered | **Triggered**，每帧一次 |
| Triggered | Ongoing | **Ongoing** |
| Triggered | 无 | **Completed**：满足过，现在停了，比如按着的键松开了 |
| 无 | 无 | 没有：入口不运行 |

哪里都没有触发器的动作，只要值不为零就是 **Triggered**。所以一个绑到 **Jump**（跳跃）上的普通按键，按下时发出 **Started** 和 **Triggered**，按住的每一帧都发出 **Triggered**，松开时发出 **Completed**。触发器会改变这一点；每种触发器发出哪些事件，见[触发器与输入修饰器](./triggers-and-modifiers.md#触发器一览)。

## 组件

它们都在 **Add Component**（添加组件）→ **Control**（控制）里。

| 组件 | 行 | 作用 |
| --- | --- | --- |
| **Player Input**（玩家输入） | **Orient To Movement (Third Person)**（朝向移动方向·第三人称）、**Orient To Movement (First Person)**（朝向移动方向·第一人称）、**Finish Turns**（完成转向）、**Base Relative Movement**（相对基座移动）；见[转向](../character-movement/turning.md) | 让键盘前的玩家操控这个身体。它不认识任何按键：每个动作是什么意思，由脚本里的 **Input Action** 入口来说。添加它时会一并添加一个 **Input Context**（输入上下文）和一个 **Controller**（控制器）。它所在的对象或上级对象上要有 **Character Movement**（角色移动） |
| **Input Context** | **Input Context**，默认 **Default Controls**（默认操作） | 预制体穿着时让一个上下文的按键生效，脱下时撤掉。一个对象上可以有好几个；见[输入上下文](./input-contexts.md) |
| **Controller** | 没有；检视面板里有一行字说明它的用途 | 记着身体瞄向哪里（对玩家来说就是他的摄像机），以及两把输入锁。没有要设置的；脚本会用它，见[视角](./input-in-scripts.md#视角)和[输入锁](./input-in-scripts.md#输入锁) |
| **Walk Forward**（向前行走） | **Speed**（速度），默认 0 | 没人操控时，让身体以每秒 **Speed** 格向正前方走：测试用的假人、会动的道具。为 0 时什么也不要。不会超过 **Walk Speed**（行走速度）。和 Player Input 放在一起时，两者的推动相加，最多加到满推 |
| **Script**（脚本） | **Script** | 装着图表，图表里的 **Input Action** 入口接收动作。它必须在带有 Player Input 的预制体里 |

## 两条规则

::: warning 输入只在一台机器上运行
读取按键、运行触发器、触发 **Input Action** 入口，都只发生在操控这个身体的那位玩家的游戏里。服务端上不会，AI 不会，正在看着你的其他玩家的游戏里也不会。发给服务端的是 **Set Movement Input** 写下的请求，从来不是哪些键按着；入口做的其他事都只留在那个游戏里，除非它自己去调用服务端。见[通知服务端](./input-in-scripts.md#通知服务端)。
:::

::: warning 输入每帧运行，移动每 tick 运行
动作每渲染一帧求值一次，所以比一个 tick 还短的轻按也不会丢。身体每秒移动 20 次，每个 tick 取上一个 tick 以来任何一帧按下过的按钮，以及最后一帧的推动。在两个 tick 之间按下又松开的键照样能跳。入口的 **Triggered** 出口每帧运行一次，不是每 tick 一次：它累加的东西（计数器、声音）在帧率高时会跑得更快。
:::

还有一个容易漏掉的条件：只有预制体在移动身体时，也就是带着 **Character Movement**、以 **Replace** 方式穿着时，**Input Action** 入口才会运行。以 **Skin** 或 **Additive** 方式穿着时，是 Minecraft 在移动玩家，入口一声不响。见[原版移动还是 ES 移动](../vanilla-and-es-movement.md)。

打开界面时（聊天、物品栏、菜单），什么都不会触发：正在触发的动作以 **Completed** 结束，还在半路上的以 **Canceled** 结束。

## 鼠标

| 你的上下文 | 谁来转视角 |
| --- | --- |
| 不绑任何鼠标轴（Default Controls 一个也没绑） | Minecraft，和平时一样：灵敏度、平滑和反转 Y 轴都有效 |
| 某个生效中的上下文绑了 **Mouse X**（鼠标 X）或 **Mouse Y**（鼠标 Y）轴 | 你的脚本。Minecraft 不再转动玩家；视角只通过 **Add Control Rotation**（添加控制旋转）转动。绑了却没连线，摄像机就不动了 |

怎么连线，以及为什么不要用另外两个轴来做：见[自己转动视角](./input-in-scripts.md#自己转动视角)。

## 内置了什么

| | | 去读 |
| --- | --- | --- |
| 每个角色都有的六个动作 | **Move**（移动）、**Look**（环顾）、**Jump**、**Sneak**（潜行）、**Sprint**（疾跑）、**Toggle Flight**（切换飞行） | [内置动作](./input-actions.md#内置动作) |
| 八个战斗动作 | **Attack**（攻击）、**Heavy Attack**（重攻击）、**Skill**（技能）、**Dodge**（闪避）、**Block**（格挡）、**Interact**（交互）、**Confirm**（确认）、**Cancel**（取消），每个都会按下一个技能输入标签 | [内置动作](./input-actions.md#内置动作) |
| 一个上下文，**Default Controls**（`es_default_controls`） | 移动在 W A S D 上，跳跃和切换飞行在空格上，潜行在 Shift 上，疾跑在 Ctrl 上，全都通过 Minecraft 自己的按键绑定 | [逐行看 Default Controls](./input-contexts.md#逐行看-default-controls) |
| 故意不绑的 | **Look** 和八个战斗动作：没有哪个默认键适合所有游戏 | [你自己的按键](./input-contexts.md#你自己的按键) |

内置的都是只读的。要改一个，就用 **Create Editable Copy**（创建可编辑副本）复制一份，然后用副本。

## 观察输入

<figure><img src="/assets/entitystudio/movement/input-debugger.webp" alt="按住 W 和空格时，调试器窗口里 my_character 的 Player Input：Steering 显示由本客户端操控和它最后的请求；This Client's Input 显示 Third Person (Back)，Break Block、Attack Entity 和 Swing At Nothing 的原版操作已关闭；Contexts 里是 Default Controls、my_keys 和 my_combat，各为 p=0 ×1 component；Actions 里 Jump 为 Triggered (true)，Move 为 Triggered (X=1.000 Y=0.000)，其他都是 none"><figcaption>按住 W 和空格时，调试器里 <code>my_character</code> 的 <b>Player Input</b>：<b>Move</b> 和 <b>Jump</b> 已触发，身体添加的三个上下文，以及它的 <code>my_combat</code> 上下文关掉的点击。</figcaption></figure>

在你操控的身体上打开[调试器](../../editor/debugger.md)，双击一个组件：

| 组件 | 显示 |
| --- | --- |
| **Player Input** | 这个游戏是否在操控这个身体，以及有多少个 **Input Action** 入口在监听，按入口逐个数遍所有脚本（一个都没有时显示为红色：身体什么也没被要求）。**This Client's Input**（本客户端的输入）下面：人称视角、有上下文绑了鼠标轴时显示 `mouse taken`、哪些 Minecraft 点击被关掉了。每个加上的上下文，优先级高的在前，带着有几样东西加了它（一个组件、一个图表），在当前人称视角下关闭时变暗。每个正在求值的动作：它这一帧的事件、秒数、值，以及它自己的触发器怎么说（`Hold:0.10/0.30`） |
| **Input Context** | 这个组件指定的上下文、它是否生效、它的优先级和 **Live In**（生效视角），以及每条绑定：`live`、`masked by`（被另一个上下文遮住）、`held over`（生效时它的键已经按着，等着松开）、`swallowed`（没有动作的绑定，把它的键从下面所有上下文那里拿走）、`action not found`，或 `off in this perspective` |
| **Controller** | 身体瞄向哪里，以及在这个游戏里和服务端上，各有多少把锁锁着行走和视角 |

**F3 + E** 会为 Player Input 显示一行：有几个脚本在监听（`1 listening`，不管那个脚本有几个入口），以及此刻正在起作用的动作。

**Player Input** 这一栏跟随游戏语言，用名字称呼内置的动作和上下文（**Move**、**Default Controls**）；你自己的动作和上下文显示文件名（`my_keys`）。**Input Context** 这一栏只有英文，用的是 id（`es_move`）。

## ES 里没有的

| | |
| --- | --- |
| 手柄 | 没有：只支持键盘和鼠标 |
| 在 Minecraft 的「按键控制」里改绑你自己的动作 | 只能通过 Minecraft 已有的按键绑定；你自己的键是原始按键，玩家改不了。见[按键来源](./input-contexts.md#按键来源) |
| 每 tick 运行一次而不是每帧一次的入口 | 没有：每个 **Input Action** 入口都是每帧运行 |

Java 方面（注册动作和上下文、自己的触发器和修饰器、输入生产者），见[Java 里的输入](../java/input.md)。
