# 分层移动

**分层移动**在身体的移动模式之上移动它一段时间：把它抛向空中的击飞、一次弹射、跳上一处边沿、被拉向爆炸中心。它每个 tick 提议一个速度，再和模式提议的速度混合。这一页讲 **Queue Layered Move**（排入分层移动）、八个内置移动的每个引脚、移动怎样混合和结束，以及它们不适合做什么。

| | |
| --- | --- |
| 存在哪 | 身体的移动状态里：会被预测、由服务端检查、纠正时重放、随世界保存、发给每个玩家 |
| 持续 | 它的 **Duration**（持续时间），单位秒。0 正好是一个 tick；小于零则一直持续到被取消 |
| 同时 | 一个身体上最多 8 个。第九个会被拒绝（节点返回 false），而不是挤掉一个正在运行的 |
| 由谁排入 | 服务端上的 **Queue Layered Move**。蒙太奇（它们的根运动）、**Character Movement**（角色移动）的 **Air Jumps**（空中跳跃次数）和 Java 也会排入 |

## Queue Layered Move

Add Node → **Movement**（移动）→ **Queue Layered Move**。

<figure>
<img src="/assets/entitystudio/movement/layered-move-picker.webp" alt="一个 Move 设成 Jump To 的 Queue Layered Move 节点，下面是 Jump To 的引脚；上面是 Move 那一行打开的 Select Resource 对话框，它的 registered 文件夹按名字列出八个内置移动：Linear Velocity、Jump Impulse、Jump To、Move To、Move To (Moving Target)、Radial Impulse、Launch、Multi Jump">
<figcaption><b>Move</b> 设成 <b>Jump To</b>：它的引脚出现在节点上。点这一行会打开选择器：八个内置移动按名字放在 <b>registered</b> 文件夹里；你的移动图表在 <b>global</b> 里。这里以列表显示（文件夹的右键菜单：<b>List</b>、<b>Small</b>）。</figcaption>
</figure>

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Body**（身体） | 命中的目标，否则是这个脚本的身体 | 移动谁。在响应命中的入口里（比如 **On Hit**（命中时））不连线时，是被命中的身体；在其他地方，是这个脚本的预制体所在的身体 |
| **Move**（移动） | 无 | 哪个移动：一个内置的，或你的一个[移动图表](./move-graphs.md)。点这一行选一个：内置的按名字放在选择器的 **registered** 文件夹里，你的移动图表在 **global** 里。选好后，它的引脚会加到节点上 |
| **Gameplay Tags**（Gameplay 标签） | 空 | 移动运行期间身体持有的标签。**Cancel Features With Tag**（取消带标签的移动功能）按它们结束移动，**Has Gameplay Tag**（是否有 Gameplay 标签）也找得到它们，见[标签和事件](./tags-and-events.md) |
| （移动自己的引脚） | 移动自己的默认值 | 下面按移动列出。移动图表的引脚就是它的参数，用变量名命名 |
| **Return Value**（返回值） | | 移动已排入时为 true。没选移动、在客户端上、身体没有东西能移动、这一端找不到这个移动，或者已经有 8 个在运行时，为 false |

它在身体的下一个 tick 开始。没有 **Character Movement** 的身体（原版生物）上也能用：移动期间会借给它一个，见[没有 Character Movement 的身体](./index.md#没有-character-movement-的身体)。

::: warning 由服务端调用
**Queue Layered Move** 只在服务端运行；在客户端上什么都不做（日志提示一次）。玩家的游戏自己开始的移动，是服务端从没做过的猜测，下一次纠正会把它拿掉。**Input Action**（输入动作）入口在玩家的游戏里运行：用 **Call Server RPC**（调用服务端 RPC）把按键发上去，在 **Server RPC**（服务端 RPC）入口里排入移动。
:::

::: tip 先分支，再排入
排入的移动在它的持续时间内接管身体（原版生物的 AI 和 Minecraft 的击退都被暂停），即使它什么都不做。在脚本里先决定它该不该发生；别排入一个强度为 0 的移动。
:::

### 不适合玩家自己的冲刺

在服务端排入的移动，要晚一个来回才以纠正的形式到达操控身体的玩家：冲刺开始得晚，网络慢时玩家还会被往前拉。玩家自己的移动（冲刺、闪避、突刺）是一个蒙太奇：玩家的游戏在一个预测键下立刻播放它，服务端在同一个键下播放；它的位移来自片段的根运动，片段是原地跑的时候，则来自 **Script Root Motion**（脚本根运动）窗口。见[例子：冲刺](./motion-warping.md#例子：冲刺)。

分层移动用来排入发生在身体身上的事：命中造成的击飞、弹射台的一抛、被漩涡吸过去。

## 每个移动都有的引脚

每个内置移动在自己的引脚之后都有这些。移动图表把同样的设置放在它的 **Proposed Move**（提议移动）节点上，名字相同，只是 **Settle Velocity**（收尾速度）在那里拆成了 **Settle X / Y / Z**（收尾 X / Y / Z），见[移动图表](./move-graphs.md#proposed-move-节点)。

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Mix Mode**（混合方式） | 移动自己的（见各个移动） | 它的速度怎样和模式的、和其他移动的结合，见[混合方式](#混合方式) |
| **Priority**（优先级） | 0 | 两个覆盖类的移动里哪个赢。高的赢；相同时，运行得更久的那个赢。**Additive Velocity**（叠加速度）的移动从不比较优先级 |
| **Duration** | 移动自己的 | 秒。0 是一个 tick，小于零则直到被取消。自己有 **Duration** 引脚的移动只显示一次，放在它自己的引脚里 |
| **Finish Velocity**（结束速度） | **Maintain**（保持） | 移动结束的那个 tick，身体留下的速度，见[移动怎样结束](#移动怎样结束) |
| **Settle Velocity** | 0, 0, 0 | 配合 **Set**（设置）：结束时的速度，格/秒 |
| **Settle Clamp**（收尾钳制） | 0 | 配合 **Clamp**（钳制）：速度被限制到的上限，格/秒，方向不变 |

每个引脚在节点上都有提示。

### 混合方式

| **Mix Mode** | 移动的速度 | 运行期间的重力 | 模式的转向 |
| --- | --- | --- | --- |
| **Additive Velocity** | 加到模式提议的速度上：身体照样走，同时被推 | 照样往下拉 | 保留；移动提议的转向会加上去 |
| **Override Velocity**（覆盖速度） | 替换模式的速度，三个轴全部 | 丢弃：高度由移动决定 | 保留，除非移动提议了自己的转向，那样就替换掉 |
| **Override Except Vertical Velocity**（覆盖，竖直速度除外） | 替换水平速度；竖直的仍归模式 | 照样往下拉；还在上升的跳跃、还在托着的升降台都保留 | 同 **Override Velocity** |
| **Override All**（全部覆盖） | 替换模式提议的一切。这个 tick 甚至不会向模式要移动 | 丢弃 | 同 **Override Velocity** |

内置移动从不提议转向：不管哪种混合方式，身体都按它的模式转向。蒙太奇的根运动和移动图表总会提议一个转向，即使是零，所以在覆盖方式下它们会保持朝向。

## 移动怎样混合

```mermaid
flowchart LR
    A["每个移动提议"] --> B["覆盖：优先级最高的赢"]
    B --> C["叠加速度：求和，除非有覆盖赢了"]
    C --> D["混入模式"]
    D --> E["结束速度"]
```

| 规则 | |
| --- | --- |
| 先移动，后模式 | 每个正在运行的移动先提议，合在一起，然后才向模式要。**Override All** 下根本不问模式 |
| 覆盖下的叠加速度 | 组合里一旦有 **Override Velocity** 或 **Override All** 的移动，所有 **Additive Velocity** 的移动都被整个跳过，而不是加在上面：风不会推动一个正在被击退的身体。**Override Except Vertical Velocity** 不挡 **Additive Velocity** 的移动 |
| 两个覆盖 | **Priority** 高的赢；相同时，运行得更久的那个赢。后到的移动不会打断已经在屏幕上的那个，除非它用更高的优先级要求这样做 |
| 顺序 | 结果和哪个移动先排入无关 |
| 移动偏好的模式 | 移动可以要求一个模式（**Jump To**（跳到）要下落，**Launch**（发射）要它的 **Force Movement Mode**（强制移动模式））。只在移动的第一个 tick、在向模式要移动之前切过去，所以移动期间着地的身体会重新走起来 |
| 下落中的蒙太奇位移 | 身体下落或滑翔时，蒙太奇 **Override All** 的位移会变成 **Override Except Vertical Velocity**，所以重力照样往下拉，见[蒙太奇的根运动](../../animation/montages/root-motion.md#混合模式) |

## 移动怎样结束

| 移动 | 结束 |
| --- | --- |
| 到了它的 **Duration** | 在时间用完的那个 tick。一个 0.2 秒的移动，在每秒 20 tick 下正好运行 4 个 tick |
| **Duration** 小于零 | 自己永远不会结束：要取消它 |
| 是按条件结束的内置移动 | **Multi Jump**（多段跳）在身体重新站住或跳跃次数用完时 |
| 是带 **Is Finished**（是否已结束）的移动图表 | 那个引脚为 true 的 tick，见[移动图表](./move-graphs.md#is-finished) |
| 被取消 | 用 **Cancel Features With Tag** 取消带某个标签的移动，或用 **Cancel Movement Effects**（取消移动效果）取消全部 |

| **Finish Velocity** | 结束的那个 tick，身体的速度 | 用于 |
| --- | --- | --- |
| **Maintain** | 保持移动给它的速度；之后交给模式（行走会刹住它，下落会让它飞出去） | 一推、一次弹射 |
| **Set** | 变成 **Settle Velocity**。把竖直交给模式的移动，在这里也不动竖直 | `0, 0, 0`：冲刺结束时立刻停住 |
| **Clamp** | 方向不变，速度限制到 **Settle Clamp** | 一阵加速之后，交回跑步的速度 |

被取消的移动和自然用完的结束方式一样：它的结束速度照样生效。

### 取消

| 节点 | 运行在 | 结束 |
| --- | --- | --- |
| **Cancel Features With Tag** | 调用它的那一端 | 所有带这个标签的分层移动和修饰器，带它下面的标签也算，除非开了 **Require Exact Match**（要求精确匹配）。已排入的永远不会开始。返回是否有东西带着这个标签 |
| **Has Features With Tag**（是否有带标签的移动功能） | 任何地方 | 只询问，不结束任何东西：有正在运行、已排入或已预定的移动或修饰器带着这个标签时为 true |
| **Cancel Movement Effects** | 只在服务端 | 身体上所有分层移动，包括蒙太奇的位移。返回结束了几个。用于取消击飞的弹反、净化。只想结束其中一部分，就给它们打标签，用 **Cancel Features With Tag** |

在玩家操控的身体上，要在服务端取消：只在玩家的游戏里取消，会被下一次纠正收回。

## 内置移动

它们在资源面板 → **Scripts**（脚本）→ **Move Graph**（移动图表）的 **registered** 文件夹里，只读：双击一个，可以看它的说明和引脚。这里列出每个移动自己的引脚；节点上，[每个移动都有的引脚](#每个移动都有的引脚)跟在它们后面。

| 移动 | 一句话 | 默认 **Mix Mode** | 默认 **Duration** |
| --- | --- | --- | --- |
| [Linear Velocity](#linear-velocity)（线性速度） | 一段时间的速度 | **Additive Velocity** | 1 |
| [Jump Impulse](#jump-impulse)（跳跃冲量） | 保持一段时间的向上速度 | **Override Velocity** | 0（一个 tick） |
| [Jump To](#jump-to) | 一条弧线：这么远、这么高、用这么久 | **Override Velocity** | 1 |
| [Move To](#move-to)（移动到） | 在设定的时间里沿直线到一个地方 | **Override Velocity** | 1 |
| [Move To (Moving Target)](#move-to-moving-target)（移动到，会动的目标） | 同上，目标是一个一直在动的实体 | **Override Velocity** | 1 |
| [Radial Impulse](#radial-impulse)（径向冲量） | 在一个半径内，从一个点推开（或拉向它） | **Additive Velocity** | 0（一个 tick） |
| [Launch](#launch) | 先让身体进入一个模式，再立刻给它一个速度 | **Override Velocity** | 0（一个 tick） |
| [Multi Jump](#multi-jump) | 在空中跳，直到身体重新站住 | **Override Velocity** | −1（直到它自己结束） |

### Linear Velocity

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Velocity**（速度） | 0, 0, 0 | 格/秒。按世界轴向，除非下面两个之一开着 |
| **Duration** | 1 | 秒。0 是一个 tick：一次击退 |
| **Velocity Start Relative**（速度按开始时朝向） | 关 | **Velocity** 相对于移动第一个 tick 时身体面向的方向（+Z 向前，+Y 向上，+X 向它的左边），之后固定：之后转身不会改变它的方向 |
| **Velocity Always Relative**（速度始终按朝向） | 关 | 每个 tick 都相对于身体面向的方向：转身会带着它转。两个都开时，它优先于 **Velocity Start Relative** |

| 形态 | 设置 |
| --- | --- |
| 击退 | **Duration** 0，**Mix Mode** 设 **Override Velocity**：那个 tick 的速度就是它给的 |
| 沿面向推一把 | **Velocity** (0, 2, 8)，**Velocity Start Relative** 开，**Duration** 0.2，**Override Velocity** |
| 风、传送带 | **Duration** −1 或很长，**Additive Velocity**：身体可以逆着它走 |

::: warning Duration 0 是一个 tick
20 格/秒的推力只推一个 tick，身体移动一格。只有本来就想要单次一踢的击退才设 0。
:::

### Jump Impulse

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Upwards Speed**（向上速度） | 8.4 | 沿身体上方向的速度，格/秒。8.4 是普通跳跃 |
| **Duration** | 0 | 保持向上速度的秒数。0 是单次弹起，重力立刻开始消减它；更长则以固定的速率保持上升 |

每个 tick 它替换竖直速度、保留水平速度，所以跑着跳会跳到前面去。离开移动平台时，平台的速度会保留。它只在 **Override Velocity** 下起作用：其他混合方式下什么都不做，日志提示一次。

### Jump To

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Jump Distance**（跳跃距离） | 4 | 弧线沿面向在多远处结束，格。0 是原地上下 |
| **Jump Height**（跳跃高度） | 1.5 | 弧线顶点多高，格 |
| **Duration** | 1 | 弧线用多少秒。必须大于 0：为 0 时什么都不做，日志会说明 |
| **Use Actor Rotation**（使用 Actor 朝向） | 开 | 弧线沿移动开始时身体面向的方向，只读一次：跳到一半转身不会让它拐弯，因为落点只定一次 <!-- check: the pin's tooltip still says the facing is read as it goes; the code (JumpToMove.onStart) reads it once --> |
| **Jump Rotation**（跳跃方向） | 0 | **Use Actor Rotation** 关时：弧线的方向，一个偏航角度，按 Minecraft 的量法（0 朝南） |

它是一条路径，不是一个力：每个 tick 它提议让身体留在弧线上的速度，所以重力改变不了落点。第一个 tick，它让身体进入下落。结束时（**Maintain**），身体带着弧线末端的速度继续下落。

### Move To

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Target Location**（目标位置） | 0, 0, 0 | 去哪，世界位置 |
| **Duration** | 1 | 用多少秒到达。必须大于 0 |
| **Restrict Speed To Expected**（限制为预期速度） | 关 | 开：永远不超过这条线自己的速度，所以被墙挡住的身体脱身后不会冲过去追赶 |

这条线从排入移动时身体站的地方开始。每个 tick，身体都瞄准这条线说它在这个 tick 结束时应该在的位置：被撞离了线，会被带回来。

### Move To (Moving Target)

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Location Actor**（位置 Actor） | 无 | 要移动到的实体。每个 tick 它的位置就是目标 |
| **Target Location** | 0, 0, 0 | **Location Actor** 为空时去哪 |
| **Duration** | 1 | 用多少秒到达 |
| **Restrict Speed To Expected** | 关 | 同 **Move To** |

这条线仍然从身体排入时所在的地方开始，所以逃跑的目标会让线变长、身体变快。实体不在了或被卸载了，目标就留在它最后所在的地方。

### Radial Impulse

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Location**（位置） | 0, 0, 0 | 中心，世界位置 |
| **Location Actor** | 无 | 改用一个实体做中心，每个 tick 读取 |
| **Radius**（半径） | 1 | 距中心多远以内的身体会被推到，格 |
| **Magnitude**（强度） | 8.4 | 满强度时的格/秒。8.4 是普通跳跃的速度；0 什么都不推 |
| **Is Push**（是推开） | 开 | 背离中心；关则拉向中心 |
| **No Vertical Velocity**（无竖直速度） | 关 | 沿身体上方向不给速度：让脚留在地上的一推 |
| **Use Fixed World Direction**（使用固定世界方向） | 关 | 沿下面两个角度推，而不是背离中心 |
| **Fixed World Yaw**（固定世界偏航）、**Fixed World Pitch**（固定世界俯仰） | 0, 0 | 固定的方向，度 |
| **Duration** | 0 | 秒。0 是一个 tick：一次爆炸 |

**Radius** 之外的身体从它那里什么都得不到（不是被停住：这个移动只是不参与）。要做一次推到周围所有东西的爆炸，[Radial Force](./index.md#radial-force)（径向力）组件的 **Fire Impulse**（触发冲量）更简单。

### Launch

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Launch Velocity**（发射速度） | 0, 0, 0 | 格/秒，世界轴向 |
| **Force Movement Mode** | 空 | 先让身体进入的模式，从模式列表里选，比如 **Falling**（下落）。空表示不切换 |

弹射台：默认一个 tick、覆盖。从地面弹射时选 **Falling** 很重要：在行走模式下，地面摩擦会在同一个 tick 刹住弹射。

### Multi Jump

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Maximum In Air Jumps**（最大空中跳跃次数） | 1 | 重新站住之前，身体在空中可以跳几次（至少 1） |
| **Upwards Speed** | 8.4 | 每次跳跃的格/秒 |

它一直运行到身体重新站在可行走的地面上，或用完跳跃次数。在空中每次重新按下跳跃就是一跳。角色的二段跳，改为在 **Character Movement** 上设 **Air Jumps**：按下跳跃或身体走下边缘时，它会自己在两端排入这个移动。见[跳跃、潜行、匍匐、疾跑、飞行](../character-movement/stances-and-jumps.md)。

## 例子：命中时击飞

`swing` 蒙太奇的攻击把打中的东西抛向空中。命中在服务端判定，所以击飞也在那里排入。

1. 在 `swing` 蒙太奇的出招那一段上放一个 **Attack Window**（攻击窗口），见战斗一章。<!-- check: link the combat chapter's Attack Window page once it exists -->
2. 在攻击者的脚本里：为这个窗口加一个 **On Hit** 入口。
3. 从它接 **Queue Layered Move**：**Body** 不连线（被命中的身体），**Move** 选 **Jump To**，**Jump Distance** 0，**Jump Height** 2.5，**Duration** 0.6，**Gameplay Tags** 填 `my.knocked_up`（你在一个 Tags 资产里定义的标签）。

<!-- check: verify in game: On Hit with Body unwired knocks up the struck body, a vanilla villager included -->

被命中的身体在 0.6 秒里笔直上升 2.5 格再落下，地面更低的话，就从那里继续下落。要同时击退，给 **Jump Distance** 一个值并关掉 **Use Actor Rotation**：这时 **Jump Rotation** 就是方向，脚本可以从攻击者的偏航取得它。原版生物会为此借到一个 Mover。被命中的玩家晚一个来回被纠正进这个移动，对挨了一下的人来说，这正是该有的样子。要用弹反取消它：在服务端 **Cancel Features With Tag** `my.knocked_up`。

## 观察移动

[调试器](../character-movement/debugging.md)的 **Mover** 部分在 **Layered moves**（分层移动）下列出正在运行的移动：种类、混合方式、已运行时间 / 持续时间、优先级（不为 0 时）、结束速度（不是 **Maintain** 时），以及标签。

## 坑

| 现象 | 原因 |
| --- | --- |
| 按键时什么都没发生 | 在 **Input Action** 入口里排入，也就是在玩家的游戏里。改到 **Server RPC** 入口里排入 |
| 玩家的冲刺开始得晚，或者玩家被往前拉 | 玩家自己的移动在服务端排入。用预测的蒙太奇，见[例子：冲刺](./motion-warping.md#例子：冲刺) |
| 一推几乎推不动身体 | **Duration** 0（一个 tick）：这是 **Radial Impulse** 的默认值，或者在 **Linear Velocity** 上设成了 0 |
| **Radial Impulse** 什么都不做 | **Magnitude** 设成了 0，或者身体在 **Radius** 之外 |
| **Jump Impulse** 什么都不做，日志有提示 | 它的 **Mix Mode** 被从 **Override Velocity** 改掉了 |
| **Jump To** 或 **Move To** 什么都不做，日志有提示 | **Duration** 0 |
| 从地面弹射哪都去不了 | 行走把它刹住了：把 **Force Movement Mode** 设成 **Falling** |
| 击退期间风不推了 | 正常：覆盖类的移动运行期间，会跳过所有 **Additive Velocity** 的移动 |
| 移动期间身体不能转向 | 覆盖方式下的移动图表或蒙太奇提议了自己的转向，零也算。内置移动从不拿走转向 |
| 节点返回 false | 没选移动、在客户端上运行、已经有 8 个移动在运行，或者移动图表编译不过（它的编辑器会标出出错的节点，并在诊断栏里列出错误） |
| 日志说 `Queue Layered Move has a '…' pin that '…' no longer declares` | 移动图表被改过，丢了那个参数。在节点上重新选一次这个移动，刷新它的引脚 |
