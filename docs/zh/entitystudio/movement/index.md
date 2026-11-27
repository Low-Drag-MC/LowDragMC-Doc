# 移动、输入与摄像机

按下一个键，怎样变成身体走出的一步。没有 **Character Movement**（角色移动）的实体由 Minecraft 移动，按 **Skin**（皮肤）穿着的预制体也是这样。给它的预制体加上 Character Movement，再按 **Replace**（替换）穿上，每一步就都由 ES 自己来算：行走、下落、游泳、攀爬、飞行和滑翔，操控它的按键，以及跟着它的摄像机。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/overview.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/overview.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/overview.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/overview.en.vtt" srclang="en" label="English">
</video>
<figcaption>本章做完时的 <code>my_character</code>，从它的肩后摄像机看：走、疾跑、走上两级一格高的台阶、爬上梯子、跳进水池再从岸边上来，以及按 V 冲刺。</figcaption>
</figure>

## 从按键到一步

```mermaid
flowchart LR
    K["按键"] --> X["输入上下文"]
    X --> A["输入动作"]
    A --> E["输入动作入口"]
    E --> S["设置移动输入"]
    S --> R["请求"]
    subgraph CM["角色移动"]
        RU["过渡选出模式"] --> MO["模式算出这一步"]
        MO --> MI["移动混进来"]
        MI --> SW["扫掠"]
    end
    R --> RU
    SW --> B["身体"]
    B --> AN["动画蓝图读取"]
    B --> CA["摄像机跟随"]
```

| 部分 | 是 | 详见 |
| --- | --- | --- |
| 按键 | 键盘或鼠标上的一个键：要么是 Minecraft 的按键绑定，玩家可以在「按键控制」里改绑；要么是原始按键，你放在哪就一直在哪 | [输入上下文](./input/input-contexts.md) |
| **Input Context**（输入上下文） | 此刻哪些键算数，每个键送给哪个动作 | [输入上下文](./input/input-contexts.md) |
| **Input Action**（输入动作） | 玩家能做的一件事，比如移动或跳跃，不管是哪个键做的 | [输入动作](./input/input-actions.md) |
| **Input Action** 入口 | 预制体上的脚本里听到这个动作的地方 | [脚本里的输入](./input/input-in-scripts.md) |
| **Set Movement Input**（设置移动输入） | 说明这个动作是什么意思的节点：往这个方向推、跳、潜行、疾跑 | [脚本里的输入](./input/input-in-scripts.md) |
| 请求 | 一个 tick 里对身体的全部要求。发到服务端的就是它 | [两端](#两端) |
| **Character Movement** | 移动身体的组件：一张模式表，加上模式之间的过渡 | [角色移动](./character-movement/index.md) |
| 混进来的移动 | 弹射、击退、减速、蒙太奇的位移，由脚本和世界加进来 | [脚本里的移动](./moves/index.md) |
| 扫掠 | 身体的碰撞箱在世界里移动：被墙挡住、走上台阶、被脚下的东西带着走 | [平台、重力和上方向](./character-movement/platforms-and-gravity.md) |
| 动画蓝图 | 读取身体怎么移动（速度、模式、是否下落），来选动画 | [读取实体](../animation/animation-blueprint/event-graph.md#读取实体) |
| 摄像机 | 跟着你正通过它观看的身体 | [摄像机](./camera/index.md) |

一个 tick 里的步骤比这张图画的多（最先是即时移动效果，模式之前是修饰器，模式之后是收尾速度）：见[一个 tick](./moves/index.md#一个-tick)。

## 各个部分

### 输入动作

**Input Action** 是玩家能做的一件事，名字和任何按键都无关：Move、Jump、Sneak。脚本听的是动作，从不听按键，所以不管玩家选了哪个键，同一个脚本都能用；武器预制体也可以把自己的键绑到角色已经认识的动作上。

ES 自带每个角色都有的动作（**Move**（移动）、**Look**（环顾）、**Jump**（跳跃）、**Sneak**（潜行）、**Sprint**（疾跑）、**Toggle Flight**（切换飞行）），以及八个战斗动作（**Attack**（攻击）、**Heavy Attack**（重攻击）、**Skill**（技能）、**Dodge**（闪避）、**Block**（格挡）、**Interact**（交互）、**Confirm**（确认）、**Cancel**（取消））。它们的 id 是 `es_move`、`es_jump` 等等。见[输入动作](./input/input-actions.md)。

### 输入上下文

**Input Context** 说明哪些键送给哪些动作。玩家穿着一个预制体、而这个预制体的 **Input Context** 组件指定了它时，它就生效；脚本添加它时也生效。取下预制体，它的键也跟着没了。

内置的 **Default Controls**（默认操作）把移动绑到 W、A、S、D，把 Jump 和 Toggle Flight 绑到 Space（Toggle Flight 是双击），Sneak 绑到 Shift，Sprint 绑到 Ctrl，全都通过 Minecraft 自己的按键绑定。它没给 **Look** 绑任何键，所以鼠标像在 Minecraft 里一样转动视角；也没给战斗动作绑键：用哪个键战斗，由你的游戏来定。见[输入上下文](./input/input-contexts.md)。

### 入口和请求

脚本没说之前，一个键什么意思也没有。脚本里的 **Input Action** 入口会在它的动作有动静的每一帧运行，那里的 **Set Movement Input** 节点把它的意思写进请求：往这个方向 **Move**、**Jump**、**Crouch**（潜行）。

请求每个 tick 都从零开始重新建。这个 tick 没人按的按钮就是松开的，没人给的推动就是零：你永远不用写松开按键时会怎样。见[脚本里的输入](./input/input-in-scripts.md)。

::: warning 光有 Player Input 什么也动不了
**Player Input**（玩家输入）不认识任何按键。没有 **Input Action** 入口在听，它就什么也不向身体要，身体就站着不动。[第一个角色](./first-character.md)会写出让它走起来的五个入口。
:::

### 角色移动

**Character Movement** 是一张移动模式表，加上从一个模式换到另一个模式的过渡。每个 tick 先由过渡选出模式（从边缘走下去，就是 **Leave Ground**（离开地面）过渡，进入 **Falling**（下落）），再由模式按请求算出这一步。

| 模式 | 什么时候 |
| --- | --- |
| **Walking**（行走） | 在地面上 |
| **Falling** | 在空中，受重力：跳起、掉落 |
| **Swimming**（游泳） | 在足够深的水或岩浆里 |
| **Climbing**（攀爬） | 在梯子、藤蔓或脚手架上 |
| **Flying**（飞行） | 创造模式飞行，由 **Toggle Flight** 打开 |
| **Gliding**（滑翔） | 张开鞘翅时 |

它的数值一开始和原版玩家一样：行走每秒 4.317 格，起跳离地的速度 8.4，疾跑是行走的 1.3 倍。见[角色移动](./character-movement/index.md)。

### 摄像机

玩家通过身体看出去时看到的画面。没有 **Camera**（摄像机）组件时，就是 Minecraft 自己的视角；有了 **Spring Arm**（弹簧臂）和 **Camera**，就是你自己的跟随摄像机。摄像机只存在于玩家自己的游戏里：它从不发送到任何地方，跟着的是这个玩家正通过它观看的身体。见[摄像机](./camera/index.md)。

## 两端

世界运行在服务端上，单人游戏也一样；每个玩家的游戏是一个客户端。玩家操控的身体在两边都会移动。

```mermaid
flowchart LR
    P["玩家的游戏马上移动"] --> U["请求发上去"]
    U --> S["服务端用同样的方式移动"]
    S --> C["对不上的地方纠正"]
    C --> RP["玩家的游戏回退并重放"]
    S --> O["其他玩家画出服务端的帧"]
```

| 谁 | 做什么 |
| --- | --- |
| 操控的玩家的游戏 | 读按键，建好请求，马上移动身体，不等服务端 |
| 服务端 | 收到每个 tick 的请求和视线方向，按它用同样的方式移动身体。它的结果才是真的 |
| 纠正 | 两边对不上时，服务端发来身体所在的位置；玩家的游戏回到那个 tick，把那之后的请求重放一遍 |
| 其他每个玩家的游戏 | 不为这个身体运行任何移动：画出服务端发来的帧，稍微落后一点 |

**请求会自己发到服务端。脚本排入的移动不会。**

| 东西 | 会不会到服务端 |
| --- | --- |
| 请求（**Set Movement Input**） | 自己过去，每个 tick |
| 哪些键按着，以及输入的触发器和输入修饰器 | 从不：服务端只看得到请求 |
| 在 **Input Action** 入口里排入的分层移动或修饰器 | 从不：**Input Action** 入口只在玩家的游戏里运行。要在服务端排入，见[由哪一端排入](./moves/index.md#由哪一端排入) |
| 玩家抢先播放的蒙太奇 | 服务端用同一个预测键再播一次，由 **Call Server RPC**（调用服务端 RPC）发过去，见[例子：冲刺](./moves/motion-warping.md#例子：冲刺) |
| 摄像机 | 从不 |

所以玩家自己的冲刺、闪避或突进是两端都播的蒙太奇，而被打中时的击飞是服务端排入的移动：玩家自己的动作必须在玩家的游戏里马上开始，打没打中则由服务端来定。[脚本里的移动](./moves/index.md)下的各页都由这条规矩而来；预测本身在多人游戏那一章里讲。

## 按一下，一步一步看

在[第一个角色](./first-character.md)做出的 `my_character` 上，按住 **W**，再按 **Space**：

| # | 发生什么 | 在哪 | 详见 |
| --- | --- | --- | --- |
| 1 | W 被按住。**Default Controls** 把它送给 **Move**，值为 (1, 0)：X 向前，Y 向侧面 | 玩家的游戏，每帧 | [输入动作](./input/input-actions.md) |
| 2 | **Move** 的 **Input Action** 入口触发 **Triggered**（已触发）；**Set Movement Input** 把它的 **Value**（值）写进 **Move** | 玩家的游戏，每帧 | [脚本里的输入](./input/input-in-scripts.md) |
| 3 | 取出这个 tick 的请求，带上视线方向，发上去 | 玩家的游戏，然后是服务端 | [两端](#两端) |
| 4 | **Walking** 让身体朝摄像机看的方向加速到 **Walk Speed**（行走速度），每秒 4.317 格 | 两端 | [移动模式](./character-movement/modes.md) |
| 5 | Space：**Jump** 入口写入 **Jump**。身体在地面上，所以它跳起来：被放进 **Falling**，以 **Jump Speed**（跳跃向上速度）每秒 8.4 格离开地面，保留着跑动的速度 | 两端 | [跳跃和姿态](./character-movement/stances-and-jumps.md) |
| 6 | 重力把它拉下来；着地后回到 **Walking** | 两端 | [移动模式](./character-movement/modes.md) |
| 7 | 动画蓝图读 **Is Falling**（是否下落），播放它的跳跃 | 每个画出这个身体的游戏 | [移动读取](../animation/animation-blueprint/event-graph.md#移动读取) |
| 8 | 摄像机，或者拿着它的 Spring Arm，跟着视角走 | 只在玩家的游戏里 | [弹簧臂](./camera/spring-arm.md) |

## 去哪里看

| 你想要 | 读 |
| --- | --- |
| 用你自己的模型做一个玩家操控的角色 | [第一个角色](./first-character.md) |
| 在 Minecraft 的移动和 ES 的移动之间做选择，并知道会变什么 | [原版移动还是 ES 移动](./vanilla-and-es-movement.md) |
| 你自己的按键和动作 | [输入动作](./input/input-actions.md)、[输入上下文](./input/input-contexts.md) |
| 长按、双击、组合键 | [触发器与输入修饰器](./input/triggers-and-modifiers.md) |
| 在脚本里决定一个键做什么 | [脚本里的输入](./input/input-in-scripts.md) |
| 行走速度、跳跃高度，移动的每个数值 | [设置](./character-movement/settings.md) |
| 二段跳、匍匐、疾跑、飞行 | [跳跃和姿态](./character-movement/stances-and-jumps.md) |
| 身体朝向移动方向，或者朝向摄像机 | [转向](./character-movement/turning.md) |
| 身体碰撞箱的大小，站着和潜行时 | [身体形状](./character-movement/body-shape.md) |
| 在墙上走、移动平台、别的重力 | [平台、重力和上方向](./character-movement/platforms-and-gravity.md) |
| 推箱子，被箱子推 | [刚体](./character-movement/rigid-bodies.md) |
| 身体为什么抖，或者为什么被拉回去 | [调试](./character-movement/debugging.md) |
| 肩后摄像机 | [弹簧臂](./camera/spring-arm.md) |
| 第一人称下看到自己的身体 | [第一人称与第三人称](./camera/first-and-third-person.md) |
| 玩家的冲刺或闪避 | [例子：冲刺](./moves/motion-warping.md#例子：冲刺) |
| 被打中时击飞 | [分层移动](./moves/layered-moves.md#例子：命中时击飞) |
| 瞄准时减速 | [修饰器](./moves/modifiers.md#例子：瞄准时减速) |
| 身体着地时扬起尘土 | [标签和事件](./moves/tags-and-events.md#例子：着地扬尘) |
| 正好落到目标身上的突进 | [Motion Warping](./moves/motion-warping.md) |
| 内置的移动都做不到的移动 | [移动图表](./moves/move-graphs.md) |
| 上面这些放在同一个角色上，按模式播放动画 | [案例：可操控的角色](./case-playable-character.md) |
| 全部用 Java 来做 | [Java 中的移动](./java/movement.md)、[Java 中的输入](./java/input.md) |

## 本章内容

| 部分 | 讲什么 |
| --- | --- |
| [第一个角色](./first-character.md) | `my_first_entity` 的一个变体，用 ES 的移动来走、疾跑、跳、潜行和飞 |
| [原版移动还是 ES 移动](./vanilla-and-es-movement.md) | Skin、Replace、Moves Only；哪些和 Minecraft 一样，哪些不一样 |
| [输入](./input/index.md) | 动作、上下文、触发器和输入修饰器，以及把它们变成请求的节点 |
| [角色移动](./character-movement/index.md) | 这个组件、它的模式和设置、姿态、转向、身体的碰撞箱、平台和重力、刚体、调试 |
| [摄像机](./camera/index.md) | Spring Arm、Camera、第一人称与第三人称、编辑器里的摄像机、脚本和抖动 |
| [脚本里的移动](./moves/index.md) | 分层移动、即时移动效果、修饰器、标签和事件、移动图表、Motion Warping |
| [案例：可操控的角色](./case-playable-character.md) | 把本章拼到 `my_character` 上，再配一个为每种模式播放动画的状态机 |
| Java：[移动](./java/movement.md)、[输入](./java/input.md) | 节点背后的每个调用，以及模组怎样加自己的模式、移动、触发器和输入 |

| 你是 | 读 |
| --- | --- |
| 在编辑器里做内容 | 从[第一个角色](./first-character.md)开始，按顺序读 |
| 模组开发者 | 这一页、[角色移动](./character-movement/index.md)和[脚本里的移动](./moves/index.md)，然后是两页 Java |
