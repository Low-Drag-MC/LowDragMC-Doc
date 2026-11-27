# 角色移动

**Character Movement**（角色移动）是代替 Minecraft 来移动身体的组件。每个 tick 它拿到对身体的请求，从六种移动模式里挑一种，算出这一步，再让身体的碰撞箱在世界里移动。这一节讲这个组件、它的各种模式和模式之间的过渡、它的设置、跳跃和姿态、转向、身体的碰撞箱、平台和重力、刚体，以及调试。

<figure>
<img src="/assets/entitystudio/movement/character-movement-inspector.webp" alt="my_character 根对象检视面板里的 Character Movement，四个部分标了号">
<figcaption><code>my_character</code> 根对象上的 Character Movement：1 它自己的几行，2 一个设置分组：<b>Character Movement Settings</b>（角色移动设置），3 一个模式分组：<b>Walking</b>（行走），4 <b>Transitions</b>（过渡）。为了放得下，其他设置分组和模式分组在这里是折叠的。</figcaption>
</figure>

## 每个 tick 做什么

| # | 步骤 | 详见 |
| --- | --- | --- |
| 1 | 拿到这个 tick 的请求：移动方向、按键（**Jump**（跳跃）、**Crouch**（潜行）、**Sprint**（疾跑）…）、玩家看向哪里 | [脚本里的输入](../input/input-in-scripts.md) |
| 2 | 问当前模式的过渡要不要换模式：水够深就是 **Swimming**（游泳），脚下没东西就是 **Falling**（下落） | [移动模式](./modes.md) |
| 3 | 模式按请求和设置算出这一步：一个速度和一次转向 | [移动模式](./modes.md)、[设置](./settings.md) |
| 4 | 分层移动（一次弹射、一次击退、蒙太奇的位移）和修饰器（减速）混进来 | [脚本里的移动](../moves/index.md) |
| 5 | 扫掠移动身体的碰撞箱：被墙挡住、走上台阶、被脚下的东西带着走 | [平台、重力和上方向](./platforms-and-gravity.md) |

这个 tick 结束后，动画蓝图读取结果（速度、模式、标签），摄像机跟着身体走。一个 tick 里完整的顺序，包括即时移动效果和收尾速度，见[一个 tick](../moves/index.md#一个-tick)。

它自己不决定往哪走。每个 tick 由预制体上的别的东西告诉它去哪：

| 由谁操控 | 用于 |
| --- | --- |
| **Player Input**（玩家输入） | 玩家操控的身体，见[输入](../input/index.md) |
| **AI Controller**（AI 控制器） | 自己找路的生物（AI 章） |
| **Walk Forward**（向前行走） | 只会以固定速度一直往前走的身体：测试假人、会动的道具 |

没有东西操控时，身体照样会下落，也能被推动，但不会走到任何地方去。

## 模式和过渡

**移动模式**是一种移动方式，有自己的物理：在地面上走、在重力下落、游泳。**过渡**（检视面板里的 **Transitions**）把身体从一个模式换到另一个模式。每个模式都带着可能把身体拉出这个模式的过渡，在移动之前按顺序问它们。

```mermaid
flowchart LR
    W["Walking"] --> F["Falling"]
    F --> W
    W --> S["Swimming"]
    F --> S
    S --> F
    W --> C["Climbing"]
    F --> C
    C --> F
    W --> FL["Flying"]
    F --> FL
    FL --> W
    FL --> F
    F --> G["Gliding"]
    G --> W
    G --> F
```

| 模式 | 身体 |
| --- | --- |
| **Walking** | 在地面上 |
| **Falling** | 在空中受重力：跳起、掉落、飘浮 |
| **Swimming** | 在足够深的水或岩浆里 |
| **Climbing**（攀爬） | 在梯子、藤蔓或脚手架里 |
| **Flying**（飞行） | 在创造模式飞行中，用 **Toggle Flight**（切换飞行）打开 |
| **Gliding**（滑翔） | 张开着鞘翅 |

图里画的是主要的路线；还有几条直接跨过去（滑翔进水就是游泳）。每种模式、每条过渡以及问它们的顺序，见[移动模式](./modes.md)。

## 三种数据

| 种类 | 是 | 例子 | 在检视面板的哪里 |
| --- | --- | --- | --- |
| **Settings**（设置） | 几个模式共用的数值，放在有名字的设置包里 | 行走读 **Walk Speed**（行走速度），下落时的空中控制也读它 | 每个设置包一个分组：[设置](./settings.md) |
| 模式自己的几行 | 只属于一个模式的东西。只有 **Gliding** 有数值；每个模式都有 **Gameplay Tags**（Gameplay 标签），**Walking** 还有 **Turn Generator**（转向生成器） | **Glide Drag**（滑翔阻力） | 每个模式一个分组：[移动模式](./modes.md) |
| **Tags**（标签） | 身体正在做什么，是模式和姿态给它的 Gameplay 标签 | `mover.is_on_ground`、`mover.is_in_air` | 在脚本和蓝图里读：[标签和事件](../moves/tags-and-events.md) |

::: tip 按标签问，别按模式名问
「是否在空中」是 `mover.is_in_air`（或 **Is Airborne**（是否在空中）），而不是「模式是不是 Falling」：Flying 和 Gliding 也在空中，以后模组加的、带着这个标签的模式也是。动画蓝图的状态机也一样，见[读取移动](../../animation/animation-blueprint/event-graph.md#移动读取)。
:::

## 两端

玩家操控的身体，服务端上有一份 Character Movement，那个玩家的游戏里有一份，其他每个玩家的游戏里也各有一份。

```mermaid
flowchart LR
    K["按键"] --> RQ["请求"]
    RQ --> PC["玩家那份马上移动"]
    RQ --> UP["发给服务端"]
    UP --> SC["服务端那份移动"]
    SC --> CP["比较"]
    CP --> CO["纠正"]
    CO --> RP["玩家回退并重放"]
    SC --> OT["其他玩家画出它"]
```

| 副本 | 做什么 |
| --- | --- |
| 操控的玩家那份 | 用玩家自己的请求马上移动身体，不等服务端 |
| 服务端那份 | 把同一个请求跑过同样的模式。它的结果才算数 |
| 纠正 | 两边对不上时，服务端发来身体所在的位置；玩家的游戏回到那个 tick，把之后的每个请求重放一遍 |
| 其他每个玩家那份 | 什么都不算：画出服务端发来的帧，稍微落后一点 |

没有玩家操控的身体（AI 生物、道具）只由服务端移动，每个玩家都把它画出来。

作者要记住的：

| 规矩 | 因为 | 详见 |
| --- | --- | --- |
| 在服务端改玩家的移动 | 请求会自己发上去；脚本排入的分层移动或修饰器不会。只在玩家的游戏里排入，就什么也不做 | [由哪一端排入](../moves/index.md#由哪一端排入) |
| 只在一端加的标签不算数 | **Add Gameplay Tag**（添加 Gameplay 标签）只改那一份副本，而且从不发送 | [添加的标签](../moves/tags-and-events.md#添加的标签) |
| 设置是预制体的 | 它们从不发送，也从不回退。只在一份副本上改（在仿真的 [Runtime](../../editor/simulation.md#运行时面板)（运行时）标签里选 **This Client**（本客户端）时，或者从 Java 改），两份副本就会移动得不一样。要在游戏中途改，就排入一个[修饰器](../moves/modifiers.md) | [设置](./settings.md) |
| 纠正很多说明两份副本对不上 | 有什么东西一端知道、另一端不知道 | [调试](./debugging.md) |

要看纠正：Character Movement 调试器会数它们，`/es movelog true` 会把每一次写进日志（玩一会儿，然后 `/es movelog` 打印次数）。见[调试](./debugging.md)。

## 没有 Character Movement 的身体

| 身体 | 由谁移动 |
| --- | --- |
| 没有预制体，或预制体里没有 Character Movement | Minecraft |
| 带 Character Movement 的预制体，以不带 **Moves the Body**（驱动实体移动）的方式穿着（**Skin**、**Additive**） | Minecraft。组件只读取身体 |
| 带 Character Movement 的预制体，以 **Replace**、**Moves Only** 或 **Logic** 穿着 | Character Movement |
| 同上，但组件被关掉 | 又是 Minecraft：关掉它会把身体交回去，而不是让它冻住不动 |

穿预制体的各种方式见[怎么穿](../../prefabs/in-the-world.md#怎么穿)；ES 移动身体时有什么不同，见[原版移动还是 ES 移动](../vanilla-and-es-movement.md)。

分层移动作用到由 Minecraft 移动的身体上时（把僵尸击飞），ES 会在这次移动期间借给身体一个 **Temporary Mover**（临时 Mover）；你自己从来不用加。见[没有 Character Movement 的身体](../moves/index.md#没有-character-movement-的身体)。

## 本节内容

| 页面 | 讲什么 |
| --- | --- |
| [Character Movement 组件](./component.md) | 检视面板怎么排布，以及组件本身的每一行 |
| [移动模式](./modes.md) | 六种模式、它们之间的十条过渡、从脚本换模式 |
| [设置](./settings.md) | 每个设置包的每个数值，以及游戏运行时什么会改变它们 |
| [跳跃和姿态](./stances-and-jumps.md) | 跳跃和二段跳、潜行、匍匐、疾跑、飞行、在水里上下 |
| [转向](./turning.md) | 身体朝向哪里，以及转过去有多快 |
| [身体形状](./body-shape.md) | 身体的碰撞箱，站着时和每种姿态下 |
| [平台、重力和上方向](./platforms-and-gravity.md) | 移动平台、自己的重力、在墙上走 |
| [刚体](./rigid-bodies.md) | 箱子和其他物理刚体：当成墙、被推开，还是由物理本身来动 |
| [调试](./debugging.md) | 调试器、F3+E 卡片，以及每种现象是什么意思 |

加一个自己的模式、过渡或设置包要用 Java：[扩展移动](../java/movement.md#扩展移动)。
