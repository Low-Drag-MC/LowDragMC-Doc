# 脚本里的输入

在脚本说明一个键是什么意思之前，它什么也不是。这一页讲脚本接收动作的 **Input Action**（输入动作）入口、把动作变成移动的 **Set Movement Input**（设置移动输入）、其他事情怎么传到服务端，以及读取动作、人称视角、视角、输入锁的节点，还有在一段时间内改变输入的蒙太奇窗口。

它们都在脚本的 **Add Node**（添加节点）菜单里，大部分在 **Input**（输入）下面。脚本必须在带有 **Player Input**（玩家输入）的预制体上。

## Input Action 入口

<figure>
<img src="/assets/entitystudio/movement/input-entry-pins.webp" alt="选中的 Input Action: Move 入口：它的五个出口和四个引脚，以及图表的 Inspector 面板，Options 下的 Input Action 一行为 Move">
<figcaption>选中的入口 <b>Input Action: Move</b>：它的五个出口和四个引脚，以及图表的 <b>Inspector</b> 面板，<b>Options</b> 下有它的 <b>Input Action</b> 一行。</figcaption>
</figure>

在节点自己的 **Input Action** 一行上选它的动作；或者选中入口，在图表的 **Inspector**（检视面板）里 **Options**（选项）下的 **Input Action** 一行上选：点一下，或从资源面板拖一个动作进来。之后节点就以它命名：**Input Action: Move**、**Input Action: my_dash**。没选动作时它永远不运行。

| 出口 | 运行 |
| --- | --- |
| **Started**（已开始） | 一次，在动作开始时：一次按下。直接进入已触发的那一帧也会运行，就在 **Triggered** 之前 |
| **Triggered**（已触发） | 动作满足的每一帧。用于任何持续的事：行走、保持一个姿态 |
| **Ongoing**（持续中） | 动作正在观察、但还没满足的每一帧：还没到时间的按住 |
| **Canceled**（已取消） | 一次，在满足之前就放弃时：按住太早松开 |
| **Completed**（已完成） | 一次，在满足过、现在停下时：按着的键松开 |

| 引脚 | 类型 | 是 |
| --- | --- | --- |
| **Value**（值） | 取自动作的 **Value Type**（值类型）：布尔、浮点、2D 向量或向量 | 动作这一帧的值。**Move**（移动）的值直接连进 **Set Movement Input** 的 **Move** |
| **Elapsed Seconds**（已用秒数） | 浮点 | 动作已经进行了多久，持续中和已触发合计：蓄力条。在 **Canceled** 和 **Completed** 时，是那次按下持续了多久；从下一次开始重新为 0 |
| **Triggered Seconds**（触发秒数） | 浮点 | 已经触发了多久；按住还在计时期间，它小于 **Elapsed Seconds**。在 **Completed** 时是触发了多久；在 **Canceled** 时为 0，因为根本没触发过 |
| **Perspective**（视角模式） | Perspective | 动作触发时的人称视角：**First Person**（第一人称）、**Third Person (Back)**（第三人称·背后）、**Third Person (Front)**（第三人称·正面）。连进 **Switch On View Perspective**（按视角切换） |

一帧里同时发出 **Started** 和 **Triggered** 时，先把 **Started** 那一串跑完，再跑 **Triggered** 的。每种触发器给出哪些事件，见[触发器一览](./triggers-and-modifiers.md#触发器一览)。

### 在哪里、什么时候运行

| 条件 | |
| --- | --- |
| 玩家自己的游戏 | 只在操控这个身体的玩家的游戏里。服务端上不会，别的玩家的游戏里也不会 |
| 带 **Player Input** 的预制体 | 入口接收的是它所在预制体里的 **Player Input** |
| 以 **Replace** 方式穿着 | 只在预制体移动身体时：以 **Replace** 方式穿着，并带有 **Character Movement**（角色移动）。以 **Skin** 或 **Additive** 方式穿着时，入口从不运行 |
| 有生效的上下文绑了这个动作 | 没有任何生效上下文绑的动作永远不会触发 |
| 每帧 | 它的动作有动静的每一个渲染帧；什么都没按的帧什么也不运行 |

### 用哪个出口

| 你想要 | 连 |
| --- | --- |
| 按住的事：行走、姿态、瞄准 | **Triggered**，松开时什么都不用连：见[不用管松开](#不用管松开) |
| 每次按下一次的事：冲刺、跳跃音效、蒙太奇 | **Started**，或者给动作一个 **Pressed**（按下）触发器，然后用 **Triggered** |
| 按下结束时的事 | **Completed** 和 **Canceled** 都连，除非触发器只可能以一种方式结束 |
| 蓄力 | **Ongoing** 读 **Elapsed Seconds** 画蓄力条；**Hold And Release**（按住后松开）的 **Triggered** 放出蓄满的招式 |

::: warning Triggered 每帧都运行
在没有触发器的动作上，键按着的每一帧 **Triggered** 都会运行：放在那里的 **Play Montage**（播放蒙太奇）每帧都会重新开始蒙太奇。只该发生一次的事，用 **Started**，或者一个 **Pressed** 触发器。
:::

## Set Movement Input

<figure>
<img src="/assets/entitystudio/movement/set-movement-input.webp" alt="选中的 Set Movement Input (Character Input: Crouch, Descend)，由一个 Sneak 入口的 Triggered 连过来；下面的 Inspector 面板里有 Mover、Input 和 Fields 勾选列表">
<figcaption>选中的 <b>Set Movement Input (Character Input: Crouch, Descend)</b>，由一个 <b>Sneak</b> 入口的 <b>Triggered</b> 运行：下面是图表的 <b>Inspector</b> 面板，有 <b>Mover</b>、<b>Input</b> 和 <b>Fields</b> 勾选列表，勾上了 <b>Crouch</b> 和 <b>Descend</b>。</figcaption>
</figure>

**Set Movement Input** 写的是移动请求的字段：身体这个 tick 要的东西。它是脚本做的事里唯一一件会自己传到服务端的。

| 在节点上或检视面板里 | 默认 | 作用 |
| --- | --- | --- |
| **Mover** | **Every mover**（所有 Mover） | 把 **Input** 列表缩小到某一种 Mover 读取的内容 |
| **Input**（输入） | **Character Input**（角色输入） | 请求的哪一部分：**Character Input** 是每个角色都有的；模组可以加更多。点旁边的帮助，看每个字段是什么意思、哪些 Mover 读它 |
| **Fields**（字段） | 一个都没勾 | 只在检视面板里。每个勾上的字段都会变成节点上的一个引脚。勾上的会写入，零也写；没勾的不动。标题跟着变：**Set Movement Input (Character Input: Crouch, Descend)** |
| **Target**（目标） | 脚本自己的身体 | 写谁的请求：一个自身或下级带有 Player Input 的对象 |

### Character Input 的字段

| 字段 | 引脚 | 引脚默认 | 多次写入 | 它要的是什么 |
| --- | --- | --- | --- | --- |
| **Move** | 2D 向量 | (0, 0) | 相加 | 推动：X 向前，Y 向左，各自从 −1 到 1，以玩家看的方向为准。截到长度 1，所以斜着走不会更快。把 **Move** 的 **Value** 直接连进来 |
| **Velocity**（速度） | 向量 | (0, 0, 0) | 以最后一次写入为准 | 一个速度而不是推动，每秒多少格，世界空间。这个 tick 里取代 **Move**，零表示停下，而不是没有。不会超过当前模式的最高速度 |
| **Orientation Intent**（朝向意图） | 向量 | (0, 0, 0) | 以最后一次写入为准 | 身体想朝向哪里，用世界里的一个方向表示。零表示故意不转。这个 tick 里压过 Player Input 的 **Orient To Movement**（朝向移动方向）：比如锁定目标 |
| **Control Rotation**（控制旋转） | **Yaw**（偏航）、**Pitch**（俯仰） | 0, 0 | 以最后一次写入为准 | 控制器看向哪里，也就是 **Move** 所依据的方向。Player Input 每个 tick 都按摄像机给出它；只有在「向前」不该是「我看的方向」时才设置它（载具、固定摄像机）。它不会移动摄像机 |
| **Suggested Movement Mode**（建议移动模式） | 移动模式 | 无 | 以最后一次写入为准 | 这个 tick 要进入的移动模式。是请求，不是命令：仍然由模式的规则决定。身体没有的模式会被忽略，日志里提示一次 |
| **Jump**（跳跃） | 布尔 | true | 有人按着就算按着 | 是按着，不是按下：移动取的是它按下的那一刻。游泳或飞行时也表示向上 |
| **Crouch**（潜行） | 布尔 | true | 有人按着就算按着 | Minecraft 的潜行：在地面上蹲下。飞行时忽略 |
| **Sprint**（疾跑） | 布尔 | true | 有人按着就算按着 | Minecraft 的疾跑键：向前移动时按着，就开始疾跑；松开不会结束疾跑 |
| **Descend**（下降） | 布尔 | true | 有人按着就算按着 | 游泳或飞行时向下：在那里是 **Jump** 的反面 |
| **Toggle Flight**（切换飞行） | 布尔 | true | 有人按着就算按着 | 在游戏允许飞行的地方，打开或关闭创造模式飞行。按着只切换一次。不允许飞行的地方它什么也不做，也不会攒着留到以后 |
| **Prone**（匍匐） | 布尔 | true | 有人按着就算按着 | 趴下：比潜行更慢，并且优先于潜行。飞行时忽略 |

每个字段对身体做了什么：[移动模式](../character-movement/modes.md)、[跳跃与姿态](../character-movement/stances-and-jumps.md)、[转向](../character-movement/turning.md)。

| 规则 | |
| --- | --- |
| 按钮引脚默认为 true | 勾上 **Jump**，引脚不用管：节点运行期间，跳跃就按着 |
| 任何一帧按下过的按钮都算 | 比一个 tick 还短的按下照样能跳 |
| 推动或持续的值：取最后一帧的 | **Move** 是 tick 之前最后一帧键给的值，不是各帧的和 |
| 勾上就是写入 | 勾上 **Orientation Intent** 却不连线，就是要身体别转；**Control Rotation** 不连线，就指向偏航 0 的前方；**Velocity** 不连线，就让身体停下 |

### 不用管松开

请求每个 tick 都从零开始搭。这个 tick 没人按的按钮就是松着的，没人给的推动就是零。只连 **Triggered**，别的都不用：键松开时，入口不再运行，身体也就不再要求。

### 写到了哪里

| Set Movement Input 运行在 | **Target** | 它落到 | 生效 |
| --- | --- | --- | --- |
| 这个身体的一个 **Input Action** 入口 | 不连线 | 这一帧在请求里的那一份 | 在下一个 tick |
| **Tick**（每 tick）、**Begin Play**（开始运行）或任何其他入口 | 不连线 | 别人对这个身体的要求里，保留到它的下一个 tick | 在生成这个身体请求的那一份上：玩家的身体在玩家的游戏里，没有玩家操控的身体在服务端 |
| 任何地方 | 连到另一个对象 | 别人对那个身体的要求里 | 同上 |

所以服务端的脚本可以操控一个不归任何玩家操控的身体：给它 **Player Input**，再在它的 **Tick** 里放 **Set Movement Input**。在服务端为玩家的身体写的，永远不会被读到。

如果身体的 Mover 不读所选 **Input** 里的任何东西，请求会带着它，但没有东西理会；日志里提示一次。

## 通知服务端

**Input Action** 入口只在玩家的游戏里运行。它用 **Set Movement Input** 写的东西每个 tick 随请求一起发上去。它做的其他事都到不了服务端。

```mermaid
flowchart LR
    E["Input Action 入口"] --> M["Set Movement Input"]
    M --> Q["请求，每 tick"]
    E --> C["Call Server RPC"]
    C --> S["Server RPC 入口"]
    S --> W["服务端去做"]
```

| 在 **Input Action** 入口里 | 到服务端 |
| --- | --- |
| **Set Movement Input** | 自己就到，随请求一起 |
| 按下一个带 **Input Tags**（输入标签）的动作 | 技能系统会听到这个标签；见技能一章 |
| 其他任何事：变量、伤害、分层移动、移动修饰器 | 不会。用 **Call Server RPC**（调用服务端 RPC），在它调用的 **Server RPC**（服务端 RPC）入口里去做 |
| **Play Montage** | 只在玩家的游戏里播。玩家自己的招式在这里带着预测键立即播放，服务端再用同一个键重放一遍，见[例子：冲刺](../moves/motion-warping.md#例子：冲刺) |

<!-- check: link the scripting chapter's RPC page (Call Server RPC, Server RPC) once it exists -->

::: warning 放在 Input Action 入口里的分层移动什么也不做
**Queue Layered Move**（排入分层移动）和 **Queue Movement Modifier**（排入移动修饰器）只在服务端运行，**Cancel Modifier From Handle**（按句柄取消修饰器）、**Cancel Movement Effects**（取消移动效果）和 **Schedule Instant Movement Effect As Authority**（以权威端预定即时移动效果）也一样。在 **Input Action** 入口里它们什么也不做，日志里提示一次：`… ran in a script on a client and did nothing there`。在 **Server RPC** 入口里排入它们，而且玩家自己的冲刺根本不要用它们：见[由哪一端排入](../moves/index.md#由哪一端排入)。
:::

## 读取动作

| 节点 | 引脚 | 给出 |
| --- | --- | --- |
| **Get Action Value**（获取动作值） | **Target**；检视面板里选动作 | **Value**，类型跟着动作，以及 **Magnitude**（数值），也就是它的长度。不管动作在做什么：按到一半的按住也有值。用来在入口里问另一个动作：**Jump** 触发时，**Sprint** 按着吗？ |
| **Get Action Elapsed Seconds**（获取动作已用秒数） | **Target**（Player Input）、**Action**（动作） | 那个动作已经进行了多久，持续中和已触发合计；什么都没做的动作为 0 |
| **Get Action Triggered Seconds**（获取动作触发秒数） | **Target**、**Action** | 已经触发了多久；没在触发的动作为 0 |

它们读的是玩家自己的游戏。在服务端，以及对没有任何生效上下文绑的动作，值是 false 或零，秒数是 0。

## 人称视角

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Get View Perspective**（获取视角模式） | 无 | 这个游戏正从哪个人称视角看：**First Person**、**Third Person (Back)**、**Third Person (Front)**，或者在没有摄像机的地方（服务端）为 **None**（无） |
| **Switch On View Perspective** | **Perspective**：不连线时用这个游戏的 | 运行一个出口：**First Person**、**Third Person Back**（第三人称后方）、**Third Person Front**（第三人称前方）或 **None**。要「任一种第三人称」，把两个都连到同一个节点 |

它们用于让一个处理逻辑在每个人称视角下做不同的事。要让一个键在某个人称视角下完全不起作用，改设它所在上下文的 **Live In**（生效视角），见 [Live In](./input-contexts.md#live-in)。永远不要根据它们决定任何服务端必须认同的事：服务端没有视角。**None** 出口的存在，是为了让在服务端的运行不会走进第一人称的分支。

## 从脚本加上下文

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Add Mapping Context**（添加映射上下文） | **Mapping Context**（映射上下文）；**Ignore All Pressed Keys Until Release**（忽略已按下的键直至松开），开 | 为玩家让一个上下文生效，直到移除。它和其他上下文之间由它的 **Priority**（优先级）决定 |
| **Remove Mapping Context**（移除映射上下文） | 同上 | 撤回它被加上的其中一次。移除一个从没加过的什么也不做 |

| 规则 | |
| --- | --- |
| 只在玩家的游戏里 | 它们只在操控脚本所在身体的那位玩家的游戏里起作用。在服务端或别的玩家的游戏里什么也不做；从 **Input Action** 入口、**Begin Play** 或 **Client RPC**（客户端 RPC）里运行它们 |
| 会计数 | 加两次，就要移除两次 |
| 要你自己撤销 | 脱下预制体不会移除它们；离开世界会 |
| **Ignore All Pressed Keys Until Release** | 开：变化发生时已经按着的键，对开/关型动作来说在松开之前没有意义，所以结束瞄准的那次点击不会同时挥一下。关：在变化前后一直按着的键立刻起作用 |

让上下文生效的其他方式，见[让上下文生效](./input-contexts.md#让上下文生效)。

## 视角

**Controller**（控制器）记着身体瞄向哪里：对玩家来说就是他的摄像机。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Get Control Rotation**（获取控制旋转） | **Target** | 身体看向哪里，单位是度：X 是俯仰（往上看为负），Y 是偏航（0 朝南，90 朝西），Z 为 0。不是身体面朝的方向；身体横移时两者就不同 |
| **Set Control Rotation**（设置控制旋转） | **Target**、**New Rotation**（新旋转；X 俯仰，限制在 ±90 以内；Y 偏航） | 直接指定视角：过场的取景、一下对准目标。视角锁拦不住它。它在哪里运行就在哪里生效：在玩家的游戏里转动他的视角，在服务端则让一个生物瞄准 |
| **Add Control Rotation**（添加控制旋转） | **Target**、**Look**（视角；X 横向，Y 上下） | 按 **Look** 转动视角，用 Minecraft 的鼠标单位（每单位 0.15°），所以 **Look** 动作的值可以直接连进来。从身体自己的 **Input Action** 入口调用时，在那一帧结束时生效；从其他任何地方调用则立即生效。视角锁会拦住它。它的俯仰限制在摄像机的范围内，见[俯仰限制](../camera/camera-component.md#俯仰限制) |

**Target**：Controller，或者自身或下级带有 Controller 的对象。不连线时，同样按这个规则用脚本自己的对象。

### 自己转动视角

绑上鼠标后，只有你的脚本转动视角时它才会转：用于你自己的灵敏度曲线、摄像机的 **Pitch Min**（最小俯仰）和 **Pitch Max**（最大俯仰），或者只有某些键能转的视角。

1. 做一个输入上下文 `my_look`，带两条绑定，**Key Source**（按键来源）都设为 **Axis**（轴）：

   | **Key**（按键） | **Action** | **Modifiers**（修饰器） |
   | --- | --- | --- |
   | **Mouse X**（鼠标 X） | **Look**（环顾，`es_look`） | 无 |
   | **Mouse Y**（鼠标 Y） | **Look**（`es_look`） | **Swizzle**（交换轴），**YXZ (swap X and Y)**（YXZ·交换 X 和 Y） |

2. 在 `my_character` 的根对象上再加一个 **Input Context**（输入上下文）组件，设成 `my_look`。
3. 在 `my_controls` 里：给 **Look** 加一个 **Input Action** 入口，**Triggered** → **Add Control Rotation**，把它的 **Value** 连进 **Look**。

现在视角和 Minecraft 的转法一样：鼠标轴已经带上了玩家的灵敏度、平滑和反转 Y 轴。在绑定上放 **Scalar**（缩放）改灵敏度，放 **Response Curve**（响应曲线）加上加速。<!-- check: verify in game that with my_look the view turns exactly as without it, and that the camera's Pitch Min / Max now apply -->

::: warning 绑了却不连，摄像机就不动
`my_look` 生效期间，Minecraft 完全不转视角。少了 **Add Control Rotation**，或者它被视角锁拦住，摄像机就一动不动。也不要为此把 **View Turned Yaw**（视角转过的偏航）或 **View Turned Pitch**（视角转过的俯仰）绑到 **Look** 上：它们报告的是视角已经转过的量，再喂回 **Add Control Rotation**，鼠标停下后视角还会继续转。
:::

## 输入锁

锁让身体在一段时间里不能走，或者视角不能转：眩晕、过场、引导法术。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Set Ignore Move Input**（设置忽略移动输入） | **New Move Input**（新移动输入） | true 加一把行走锁，false 还回一把。只锁行走：**Move** 和 **Velocity** 从请求里拿掉，但身体仍然能跳，也仍然能被瞄准 |
| **Reset Ignore Move Input**（重置忽略移动输入） | | 解开所有行走锁，不管加了多少把 |
| **Is Move Input Ignored**（是否忽略移动输入） | | 是否有东西锁着行走 |
| **Set Ignore Look Input**（设置忽略视角输入） | **New Look Input**（新视角输入） | 对视角做同样的事：鼠标和 **Add Control Rotation** 不再转动它。**Set Control Rotation** 仍然有效 |
| **Reset Ignore Look Input**（重置忽略视角输入）、**Is Look Input Ignored**（是否忽略视角输入） | | 同行走 |
| **Reset Ignore Input Flags**（重置忽略输入标志） | | 两种都解开，不管是谁加的：用于独占整个画面的东西结束时 |
| **Client Ignore Move Input**（客户端忽略移动输入）、**Client Ignore Look Input**（客户端忽略视角输入） | **Ignore**（忽略） | 从服务端调用：在这个身体所属玩家的游戏里加锁；对其他身体则立即加。返回是否已加锁或已发送 |
| **Client Reset Ignore Input Flags**（客户端重置忽略输入标志） | | 在那边把两种都解开 |

| 规则 | |
| --- | --- |
| 锁会叠加 | 每加一把都要单独还，所以两个同时控制操作的东西不会互相解锁 |
| 在哪里算数 | 玩家的行走和视角是在他自己的游戏里产生的。在服务端脚本里（**Server RPC** 入口、服务端上的技能）对玩家的控制器加的锁什么也拦不住：用 **Client** 开头的那几个 |
| 从不归还的锁 | 会让身体卡住。`/es lock reset` 解开输入它的那位玩家的锁；`/es lock move true`、`/es lock look false` 等加一把或还一把，发到他的游戏。关掉 Controller 会解开所有锁 |
| 每个身体各管各的 | 锁住骑手不会锁住他骑的东西 |

Controller 的调试器会显示每种锁各有几把，分别在这个游戏里和服务端上，见[观察输入](./index.md#观察输入)。

## 蒙太奇里的窗口

有两种通知窗口会在片段或蒙太奇的一段时间里改变输入。像添加其他通知一样添加它们，见[通知](../../animation/clips/notifies.md#战斗与玩法窗口)。

**Input Context Window**（输入上下文窗口）：播放头在里面时，给玩家的按键加上一个上下文。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Input Context** | 无 | 窗口开始时加上、结束时撤掉的上下文。由它的 **Priority** 决定：它绑的键，比它低的上下文都看不到，所以一条没有动作的绑定会在这段时间里吞掉一个键 |
| **Ignore Held Keys**（忽略按住的键） | 开 | 窗口打开或关闭时已经按着的键，对开/关型动作来说在松开之前没有意义：开始这个招式的键，不会同时成为它打开的上下文里的一个动作 |

它只在玩家自己的游戏里、对他操控的身体起作用，别处都不起作用。对 AI，或者要限制身体不管由谁操控都能做什么，用下面的锁。条上显示上下文的名字。

**Input Lock Window**（锁输入窗口）：播放头在里面时，扣下请求的某些部分，不管请求是谁发的。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Locked**（锁住） | **Move**、**Velocity**、**Jump**、**Crouch** | 身体不能做什么：请求字段的勾选列表（**Move**、**Velocity**、**Suggested Movement Mode**、**Jump**、**Crouch**、**Sprint**、**Descend**、**Toggle Flight**、**Prone**，以及模组加的任何字段）。从每个请求里拿掉，玩家的按键和 AI 的路径都一样。行走占两行：**Move** 是按键的推动，**Velocity** 是路径跟随者用来要求移动的 |
| **Move Ends It After**（之后按移动收招） | 关 | 窗口完整走过一遍之后，第一个要移动的请求就结束招式：播放这个蒙太奇的技能结束，没有技能播放的蒙太奇则以自己的混出停下。挥砍的收尾阶段可以直接走开，不用脚本 |
| **Steered By**（对谁生效） | **Anyone**（所有人） | 它限制哪些身体：**Anyone**、**Player**（玩家；由玩家操控的身体）、**Not Player**（非玩家；生物、boss） |

一直按着穿过窗口的 **Jump** 或 **Toggle Flight**，要等键松开后才会再次算数。**Orientation Intent** 和 **Control Rotation** 锁不住；窗口里的转向是 **Turn Window**（转向窗口）的事。条上显示锁住了什么（`move · jump`），**Move Ends It After** 开着时带一个 `→`。

## 坑

| 现象 | 原因 |
| --- | --- |
| 没有入口运行，身体站着不动 | 没有入口在监听（Player Input 调试器会用红字说明）；预制体以 **Skin** 或 **Additive** 方式穿着；或者没有生效的上下文绑了这个动作 |
| 入口在运行，身体却站着不动 | **Set Movement Input** 一个字段都没勾；或者勾了 **Velocity** 却没连线，这等于要求停下 |
| 不管摄像机怎么转，身体都朝南走 | 勾了 **Control Rotation** 却没连线：偏航 0 |
| 身体从不转身 | 勾了 **Orientation Intent** 却没连线：零表示不转 |
| 冲刺或伤害调用在服务端没效果 | 入口在玩家的游戏里运行。用 **Call Server RPC**；玩家自己的冲刺用预测的蒙太奇 |
| 蒙太奇每帧都重新开始 | 从没有触发器的动作的 **Triggered** 播放的。用 **Started** |
| 摄像机冻住了 | 有生效的上下文绑了 **Mouse X** 或 **Mouse Y**，而 **Look** 没连进 **Add Control Rotation**，或者有视角锁 |
| 技能加的锁对玩家没用 | 加在了服务端。用 **Client Ignore Move Input** |
| 预制体脱下后键还生效 | 有 **Add Mapping Context** 而没有 **Remove Mapping Context** |
| 服务端 **Tick** 操控玩家没效果 | 玩家身体的 **Set Movement Input** 只在那位玩家的游戏里算数 |

Java 里用代码做同样的事：[接收动作](../java/input.md#监听动作)、[写请求](../java/input.md#写请求)、[锁](../java/input.md#锁)。
