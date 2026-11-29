# 标签和事件

移动中的身体持有一些 **Gameplay 标签**，说明它正在做什么：在地上、在空中、在游泳、在潜行、被蒙太奇带着走。脚本和动画蓝图查询这些标签，而不是比较模式名；标签来了或走了，脚本会听到一个事件。这一页列出这些标签、读取和修改它们的节点，以及移动事件：标签变化、撞击、平台带着身体走。

## 标签

| 标签 | 持有的时候 | 由谁给 |
| --- | --- | --- |
| `mover.is_on_ground` | 模式让身体在地面上 | 行走 |
| `mover.is_in_air` | 模式让它在空中 | 下落、飞行、滑翔 |
| `mover.is_falling` | 下落 | 下落 |
| `mover.is_flying` | 飞行 | 飞行 |
| `mover.is_swimming` | 在游泳模式里，包括蹚水和踩水 | 游泳 |
| `mover.is_gliding` | 用鞘翅滑翔 | 滑翔 |
| `mover.is_climbing` | 在梯子、藤蔓或脚手架上 | 攀爬 |
| `mover.stance.is_crouching` | 潜行 | 腿：**Crouch**（潜行）请求 |
| `mover.stance.is_prone` | 趴在地上 | 腿：**Prone**（匍匐）请求 |
| `mover.stance.is_swimming` | 在水里平躺着游：头在水下疾跑，见[平躺游泳](../character-movement/stances-and-jumps.md#平躺游泳)。显示为 **Swimming Stroke**（游泳姿态） | 腿 |
| `mover.is_sprinting` | 疾跑：一旦开始就保持的状态，不是一直按着的键 | 腿 |
| `mover.anim_root_motion` | 自己从不被持有：它是一个父标签。查询它（非精确匹配）会找到下面那个 | |
| `mover.anim_root_motion.montage` | 蒙太奇的根运动正带着身体走 | 蒙太奇的位移 |
| `mover.skip_vertical_anim_root_motion` | 蒙太奇的位移把高度交给模式，所以重力照样往下拉 | 下落、滑翔 |
| `mover.disable_landing` | 下落时不着地：地面照样挡住身体，身体停在上面，但保持空中模式，直到标签消失 | 默认没有：由你给它打上这个标签的修饰器或分层移动给 |

身体还持有：每个正在运行的分层移动和修饰器上的标签（它们的 **Gameplay Tags**（Gameplay 标签）引脚），以及脚本从外部添加的任何标签。

::: tip 查标签，别查模式
「是不是在空中」是 `mover.is_in_air`，而不是「模式是不是 `es:falling`」：之后加进来、同样在空中的模式（俯冲、跑墙）也带着这个标签，每个读取它的地方都照样能用。动画蓝图的状态机也一样，见[移动读取](../../animation/animation-blueprint/event-graph.md#移动读取)。
:::

::: warning 改模式的标签，就改了它的行为
跳跃、着地和蒙太奇的高度规则都读这些标签。没有 `mover.is_on_ground` 的行走模式不能跳。见[移动模式](../character-movement/modes.md)。
:::

## 读取和修改标签

在 Add Node → **Movement**（移动）下。**Target**（目标）不连线时，每个节点问的都是驱动「这个脚本的预制体所在身体」的那个移动。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Get Gameplay Tags**（获取 Gameplay 标签） | | 身体持有的所有标签，作为一个新容器 |
| **Has Gameplay Tag**（是否有 Gameplay 标签） | **Tag To Find**（要查找的标签）、**Exact Match**（精确匹配） | 身体是否持有这个标签。不开 **Exact Match** 时，它下面的标签也算：`mover` 能找到 `mover.is_falling` |
| **Add Gameplay Tag**（添加 Gameplay 标签） | **Tag To Add**（要添加的标签） | 从移动之外给身体一个标签，见[添加的标签](#添加的标签) |
| **Add Gameplay Tags**（添加多个 Gameplay 标签） | **Tags To Add**（要添加的多个标签） | 同上，对一组里的每个标签 |
| **Remove Gameplay Tag**（移除 Gameplay 标签） | **Tag To Remove**（要移除的标签） | 去掉 **Add Gameplay Tag** 加上的标签。模式、姿态、移动或修饰器给的不行 |
| **Remove Gameplay Tags**（移除多个 Gameplay 标签） | **Tags To Remove**（要移除的多个标签） | 同上，对一组里的每个标签 |
| **Has Features With Tag**（是否有带标签的移动功能） | **Tag To Find**、**Require Exact Match**（要求精确匹配） | 是否有分层移动或修饰器（正在运行、已排入或已预定）带着这个标签 |
| **Cancel Features With Tag**（取消带标签的移动功能） | **Tag To Cancel**（要取消的标签）、**Require Exact Match** | 结束所有带这个标签的分层移动和修饰器；从不涉及模式。见[取消](./layered-moves.md#取消) |

**Character Movement**（角色移动）上有读取这些标签的现成问题：**Is On Ground**（是否在地面上）、**Is Airborne**（是否在空中）、**Is Falling**（是否在下落）、**Is Swimming**（是否在游泳）、**Is Flying**（是否在飞行）、**Is Gliding**（是否在滑翔）、**Is Climbing**（是否在攀爬）、**Is Crouching**（是否在潜行）、**Is Sprinting**（是否在疾跑），以及 **Is Grounded**（是否着地：不管什么模式，脚碰到了可行走的东西）。它们的表在[移动读取](../../animation/animation-blueprint/event-graph.md#移动读取)。

### 添加的标签

**Add Gameplay Tag** 加上的标签不属于移动的状态：

| | 移动给的标签 | 从外部添加的标签 |
| --- | --- | --- |
| 发给其他玩家 | 是 | 否：只属于这个副本 |
| 被纠正撤销 | 和其他一切一起重放 | 不受影响 |
| 保存 | 是 | 否 |
| 计数 | | 否：加两次，移除一次就没了 |
| 着地会读取（`mover.disable_landing`） | 是 | 否 |
| 跳跃和蒙太奇的高度规则会读取 | 是 | 是：在玩家操控的身体上，要在服务端和玩家的游戏里都加，否则两边不一致，玩家会被纠正 |

要让身体暂时不着地，排入一个带 `mover.disable_landing` 的修饰器或分层移动，而不是添加一个标签。

你自己的标签（比如 `my.aiming`）在一个 Tags 资产里声明，这样它就有说明，也会出现在标签选择器里；见[标签表](../../../../en/entitystudio/gameplay/tags.md#tag-tables)。<!-- check: point this at the zh chapter 7 page once it is translated -->

## 事件

在 Add Node 的 **Movement** 入口里。

### On Mover Tag Added / On Mover Tag Removed

| | |
| --- | --- |
| **Tag**（标签），过滤 | 听哪些标签：这一个，以及它下面的每个标签。空则听所有标签 |
| 触发 | 这个副本每运行完身体的一个 tick、这个 tick 安定下来之后；从外部添加或移除的标签则立刻触发 |
| 在哪 | 身体的每个副本：服务端、操控的玩家的游戏、其他玩家的游戏 |
| 谁听得到 | 身体穿着的任何预制体上的脚本：事件跟着驱动身体的那个移动走 |
| 顺序 | 先移除，后添加。在一个 tick 内来了又走的标签从没被持有过，不会通知 |

| 输出 | 交出什么 |
| --- | --- |
| **Tag** | 这个标签 |
| **External**（外部） | 是用 **Add / Remove Gameplay Tag** 添加或移除的，而不是由移动 |
| **Caused By Rollback**（由回滚引起） | 这个副本自上一轮以来被倒回并重放过（一次纠正），所以这个变化可能是一个被收回的猜测，而不是什么新的东西 |

| 要听 | 听这个 |
| --- | --- |
| 着地 | **On Mover Tag Added**（移动标签添加时），`mover.is_on_ground` |
| 离开地面（跳起或走下去） | **On Mover Tag Removed**（移动标签移除时），`mover.is_on_ground` |
| 入水 | **On Mover Tag Added**，`mover.is_swimming` |
| 划水开始 / 停止 | **Added** / **Removed**，`mover.stance.is_swimming` |
| 潜行、站起 | **Added** / **Removed**，`mover.stance.is_crouching` |
| 蒙太奇开始 / 停止带着身体走 | **Added** / **Removed**，`mover.anim_root_motion` |
| 你的减速开始和结束 | **Added** / **Removed**，减速自己的标签 |

没有 On Landed、On Jumped 或 On Movement Mode Changed 这样的入口：用上面的标签事件。技能可以用 **Wait Movement Mode Change**（等待移动模式变化）任务等待一个模式：它的 **New Mode**（新模式）引脚为空时，任何变化都算；**On Change**（变化时）交出 **New Movement Mode**（新移动模式）。Java 可以直接监听模式变化，见 [Java：移动](../java/movement.md)。

### On Movement Impact

身体被什么东西挡住了：用来做一声闷响、扬尘、踉跄、蹬墙跳、撞碎前面东西的冲锋。移动本身已经会让身体沿着墙滑开；这个事件是用来作出反应的。

| 输出 | 交出什么 |
| --- | --- |
| **Self**（自身） | 谁被挡住了 |
| **Normal**（法线） | 障碍物把身体往哪边推回，指向身体。按轴对齐：墙给出它的面，角给出对角线 |
| **Lost Speed**（损失速度） | 损失了多少速度，格/秒。按它分支：擦过一个角和撞上一堵墙，触发的是同一个事件 |
| **Landing**（着地） | 是身体在空中之后碰到地面时为 true |
| **Mode**（模式） | 当时运行的移动模式 |
| **Attempted**（请求位移） | 这个 tick 要求移动多少，格 |
| **Achieved**（实际位移） | 世界允许了多少，格 |

| | |
| --- | --- |
| 不算撞击 | 站在地面上。身体在地面上开始一个 tick 时，只有侧向损失的才算。着地的那个 tick 算，**Landing** 为 true |
| 太小，不算 | 低于 0.5 格/秒的都不报告 |
| 在哪 | 只在计算这个 tick 的地方：服务端，和操控的玩家的游戏。纠正的重放期间从不触发。其他玩家的游戏听不到 |
| 谁听得到 | 有 **Character Movement** 的那个预制体上的脚本 |

### On Based Movement Applied

身体的平台（船、矿车、升降台、移动中的刚体）带着它走了：在平台移动过的每个 tick 之后触发。用来让某样东西和身体乘着的东西保持同步：随船转动的摄像机、不该滑开的瞄准。

| 输出 | 交出什么 |
| --- | --- |
| **Translation**（平移） | 平台把身体带了多远，格，世界轴向 |
| **Turn**（转动） | 它把身体的面向转了多少，偏航角度，向右转为正 |
| **Delta Time**（增量时间） | 距上次通知的秒数：一个 tick；在一次运行了玩家两个 tick 的服务端上是两个 |

离开一个平台，不管是踏上另一个，还是完全离开，都会以空内容通知一次。在计算这个 tick 的地方触发（服务端、操控的玩家的游戏），重放中从不触发，**Character Movement** 上的 **Supports Based Movement**（支持基座移动）关着时也从不触发。见[平台、重力和上方向](../character-movement/platforms-and-gravity.md)。

## 例子：着地扬尘

`my_character` 着地的地方会扬起一团尘土。

1. 在 `my_controls` 里，加入口 **On Mover Tag Added**。把它的 **Tag** 设成 `mover.is_on_ground`。
2. 把它接到一个以 **Caused By Rollback** 为条件的 **Branch**（分支），只从 **False** 往下走：倒回了一次着地的纠正，不应该扬两次尘土。
3. 在 **False** 上：**Spawn FX**（生成特效）。**Fx**（特效）：你的尘土特效（动画一章 [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip) 里的命中爆发 `ares_wither_queen/hit` 可以先拿来代替；节点的字段写作 `photon:ares_wither_queen/hit`）。**Attach To**（附着到）不连线：脚本自己的对象，也就是根，在脚底。**Attached**（附着）关，让尘土留在地上。**Scale**（缩放）0.5。

<!-- check: the FX id was typed into the field, not picked: confirm the Spawn FX picker lists the zip's hit effect under that id -->

从两格高的台子跳下：脚一着地，尘土就扬起来。它在每个玩家的游戏里都会运行，因为标签事件在每个副本上都会触发；在服务端，**Spawn FX** 什么都不做。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/landing-event.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/landing-event.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/landing-event.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/landing-event.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_controls</code> 里的三个节点，然后是游戏：从两格高的平台上下来，代替尘土的那团爆发在脚落地的地方炸开；原地跳一下，落地时又是一团。只从玩家自己的游戏里看。</figcaption>
</figure>

::: tip 只要重重落地
标签在每次着地时都会来，一格的落差也算。只想在身体重重落地时扬尘，就用 **On Movement Impact**（移动撞击时），条件是 **Landing** 为 true、**Lost Speed** 大于比如 8。这个事件只在服务端和操控的玩家的游戏里触发，所以单用它，只有那个玩家看得到尘土。
:::

## 坑

| 现象 | 原因 |
| --- | --- |
| 加了一个新的空中模式，状态机就坏了 | 它在比较模式名。改为查询 `mover.is_in_air` |
| 添加的标签在服务端上没有，或者玩家被纠正 | 只在一个副本上加了：添加的标签从不发送 |
| 卡顿之后，着地特效播了两次 | 没有按 **Caused By Rollback** 拦住 |
| **On Movement Impact** 在其他玩家的游戏里从不触发 | 正常：它只在计算这个 tick 的地方触发。要所有人都看到的东西，用标签事件 |
| **Remove Gameplay Tag** 移除不掉 `mover.is_falling` | 只有添加的标签能移除；模式的标签属于移动 |
| 添加的 `mover.disable_landing` 什么都不做 | 着地只读移动自己的标签。把这个标签放在修饰器或分层移动上 |
| 以 **Skin** 方式穿着的身体上什么都不触发 | 那个身体由 Minecraft 移动：没有 **Character Movement** 来发出这些事件 |
