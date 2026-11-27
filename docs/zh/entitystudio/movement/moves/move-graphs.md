# 移动图表

**移动图表**是你自己画的分层移动，用来做[内置移动](./layered-moves.md#内置移动)做不出的移动：先升起再滑翔的一跳、越冲越快的冲锋、在顶点悬停的击飞。同一种图表也可以决定行走的身体转得多快。这一页讲怎样做一个、它有的每个节点、它能读到的每个数值、它怎样运行，以及它做不到什么。

| | |
| --- | --- |
| 是 | 一张由数值组成的图表，每个 tick 算一次：它读取这个 tick，用一个速度和一个转向作答 |
| 没有 | 执行引脚、延迟、入口、效果。它看不到方块或实体：只能通过[读数](#读数)看到世界 |
| 运行 | 在服务端和操控的玩家的游戏里一样运行，每次纠正的重放时再运行一遍：同一个 tick 必须给出同样的答案 |
| 被谁用 | **Queue Layered Move**（排入分层移动），选它作为 **Move**（移动）；以及行走模式的 **Turn Generator**（转向生成器）→ **Graph**（图表） |

## 两种用法

| | 作为分层移动 | 作为转向生成器 |
| --- | --- | --- |
| 在哪选 | **Queue Layered Move** → **Move** | **Character Movement**（角色移动）→ 行走模式那一组 → **Turn Generator** → **Graph** → **Turn Graph**（转向图表） |
| 它的参数 | 变成节点上的引脚，用变量名命名 | 变成 **Turn Graph** 下面的行，每个预制体单独设 |
| 读取什么 | **Proposed Move**（提议移动）节点给出的一切，以及它的设置 | 只有 **Turn Yaw**（转向偏航）、**Turn Pitch**（转向俯仰）和 **Turn Roll**（转向翻滚）：转得多快。速度和设置被忽略 |
| tick 之间的状态 | 有，见[变量](#变量) | 没有：状态变量每个 tick 都读到 0，**Set State**（设置状态）给出的答案被丢掉 |
| 额外的读数 | | **Target Yaw**（目标偏航）、**Target Pitch**（目标俯仰）、**Target Roll**（目标翻滚）：身体被要求面向哪里 |
| 找不到或编译不过的图表 | 移动不会被排入；日志会说明原因 | 身体完全不转向，而不是退回 **Turn Rate**（转向速率） |

只有行走模式有 **Turn Generator**；见[转向](../character-movement/turning.md)。

## 做一个

1. 资源面板 → **Scripts**（脚本）→ **Move Graph**（移动图表）。在空白处右键 → **Add a New Resource**（添加新资源），命名为 `my_hop`。
2. 双击它。它在图表编辑器里打开，**Proposed Move** 节点已经放好了。
3. 在 **Blackboard**（黑板）面板里声明变量；在画布上右键添加节点。
4. **Save**（保存）。

<figure>
<img src="/assets/entitystudio/movement/move-graph-my-hop.webp" alt="my_hop 移动图表：Movement Vector（Reading 为 Forward）和 Get speed 接进 Vector × Scale；Movement Value（Reading 为 Elapsed）接进乘以 12，再用 6 减去它，接进 Make Vector 的 Y；两者接进 Vector +，再接进选中的 Proposed Move 的 Velocity，它的几行是 Preferred Mode Falling、Mix Mode Override All、Duration 0.5">
<figcaption><code>my_hop</code>（<a href="#例子：一跳">下面的例子</a>）：上面是以 <code>speed</code> 向前，下面是上升，两者相加接进 <b>Proposed Move</b> 的 <b>Velocity</b>。节点自己的几行放着它的设置：<b>Preferred Mode</b> <b>Falling</b>、<b>Mix Mode</b> <b>Override All</b>、<b>Duration</b> 0.5。</figcaption>
</figure>

**Proposed Move** 节点不能删除，也不能再加第二个：一张图表只作答一次。移动图表里什么都不能嵌套（没有子图表），把另一个移动图表拖到画布上什么都不会发生。

## Proposed Move 节点

每个 tick，图表都用它来作答。

| 输入 | 默认 | 作用 |
| --- | --- | --- |
| **Velocity**（速度） | （不连线：0, 0, 0） | 格/秒，世界轴向（在上方向被转过的身体上，+Y 是身体的上方向）。覆盖方式下，不连线的意思是「站住」，而不是「没意见」 |
| **Turn Yaw** | 0 | 绕上方向轴转得多快，单位是**度/秒**：是速率，不是角度。正数向右转 |
| **Turn Pitch** | 0 | 俯仰的度/秒，给会前后倾的身体 |
| **Turn Roll** | 0 | 翻滚的度/秒，给会侧倾的身体 |
| **Contributed**（已贡献） | 开 | 关：这个 tick 移动什么都不提议，这和提议零不一样。用于仍然排着、但暂时让开一阵的移动 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Preferred Mode**（首选模式） | **No mode requested**（不要求模式） | 移动开始时让身体进入这个模式，在向那个模式要移动的第一个 tick 之前，而且只在那时：移动期间着地的身体会走起来。选一个，或者输入一个 id |
| **Mix Mode**（混合方式） | **Additive Velocity**（叠加速度） | 答案怎样和模式的结合，见[混合方式](./layered-moves.md#混合方式) |
| **Priority**（优先级） | 0 | 两个覆盖类的移动里哪个赢：高的赢，然后是运行得更久的 |
| **Duration**（持续时间） | 0 | 秒。**0 正好是一个 tick**；小于零，则直到被取消或 **Is Finished**（是否已结束） |
| **Finish Velocity**（结束速度） | **Maintain**（保持） | 移动结束时身体保留什么：**Maintain**；**Set**（设置），设成 **Settle X / Y / Z**（收尾 X / Y / Z）；或 **Clamp**（钳制），把速度限到 **Settle Clamp**（收尾钳制） |
| **Settle X**、**Settle Y**、**Settle Z** | 0 | **Set** 结束时的速度，格/秒 |
| **Settle Clamp** | 0 | **Clamp** 限制到的速度，格/秒 |

在内置移动上，同样的设置是同名的引脚，只是 **Settle X / Y / Z** 合成了一个向量引脚 **Settle Velocity**（收尾速度）。

### 每种混合方式下的转向

图表总会提议一个转向，即使是零：

| **Mix Mode** | 图表的转向 |
| --- | --- |
| **Additive Velocity** | 加到模式自己的转向上。零什么都不改变 |
| **Override Velocity**（覆盖速度）、**Override Except Vertical Velocity**（覆盖，竖直速度除外）、**Override All**（全部覆盖） | 替换模式的转向。零会在移动运行期间一直保持朝向 |

## 读数

**Movement Value**（移动值）读一个数，**Movement Vector**（移动向量）读三个数：读这个 tick 的一个值，在它们的 **Reading**（读数）设置里选，输入时会搜索。这是图表了解任何事情的唯一途径。

| 读数 | 类型 | 是什么 |
| --- | --- | --- |
| **Elapsed**（已用时间） | 数 | 移动已经运行的秒数。第一个 tick 为 0；在转向图表里为 0 |
| **Duration** | 数 | 移动的 **Duration** |
| **Remaining This Slice**（本时间片剩余） | 数 | 这一步里移动还覆盖的那部分：**Delta Seconds**（增量秒数），或者在它最后一个 tick 更少。不是剩下的秒数：那是 **Time Left**（剩余时间） |
| **Time Left** | 数 | 到移动结束的秒数：**Duration** 减去 **Elapsed**，不低于 0。一直运行到被取消的移动为 −1 |
| **Delta Seconds** | 数 | 这一步覆盖的秒数。通常是一个 tick（0.05），但模式切换会把一个 tick 切成两段：除以它，别除以 0.05 |
| **Horizontal Speed**（水平速度） | 数 | 身体沿地面的速度，格/秒 |
| **Velocity** | 向量 | 身体的速度，格/秒（**Movement Vector** 的默认读数） |
| **Yaw**（偏航）、**Pitch**（俯仰）、**Roll**（翻滚） | 数 | 身体面向哪里，度 |
| **Forward**（前方向） | 向量 | 身体的面向，放平，长度一格。「往我指的方向走」就是它乘以一个速度 |
| **Move Intent**（移动意图） | 向量 | 操控要求的：一个方向和强度（长度 0 到 1），或者一个速度，见下一行 |
| **Move Input Type**（移动输入类型） | 数 | 0：**Move Intent** 是方向和强度。1：它是一个速度，格/秒 |
| **Control Yaw**（控制偏航）、**Control Pitch**（控制俯仰） | 数 | 控制器看向哪里；没有东西操控时，是身体自己的面向 |
| **Orientation Intent**（朝向意图） | 向量 | 身体被要求面向哪里；没有要求时为零 |
| **Move Flags**（移动标志） | 数 | 按下的按钮，按位表示：1 跳跃，2 潜行，4 疾跑，8 下降，16 匍匐，32 看，64 切换飞行，128 轻按。用下面的 **Character** 读数更好读 |
| **Gravity**（重力） | 数 | 重力拉身体有多用力，格/秒² |
| **Ground Friction**（地面摩擦力） | 数 | 地面有多滑：普通的 0.6，冰 0.98 |
| **In Fluid**（在流体中） | 数 | 在水或岩浆里为 1，否则为 0 |
| **Fluid Height**（流体高度） | 数 | 身体周围的流体有多深，格；干的时候为 0 |
| **Step Height**（台阶高度） | 数 | 身体不跳就能迈上多高 |
| **Speed Factor**（速度系数） | 数 | 来自身体的属性和效果（速度、缓慢）的速度倍数；没有时为 1 |
| **Max Walk Speed**（最大行走速度） | 数 | 身体移动设置里的 **Walk Speed**（行走速度），经过修饰器之后；没有这些设置的身体为 0 |
| **Acceleration**（加速度）、**Braking**（制动） | 数 | 同一组设置的 **Acceleration** 和 **Braking** |
| **Jump Velocity**（跳跃速度） | 数 | 同一组设置的 **Jump Speed**（跳跃向上速度） |
| **Turn Rate** | 数 | 同一组设置的 **Turn Rate** |
| **Target Yaw**、**Target Pitch**、**Target Roll** | 数 | 只用于转向图表：身体被要求面向哪里。在分层移动里为 0 |

这些之后，是身体的移动保存的数值，按保存它们的部分命名：**Character · Grounded**（着地）、**Character · Crouching**（潜行）、**Character · Sprinting**（疾跑）、**Character · Prone**（匍匐）、**Character · Flying**（飞行）、**Character · Air Ticks**（空中 tick 数）等等；然后是操控在这个 tick 要求的东西，按它们来自的输入命名：**Character Input · Forward**（向前）、**Character Input · Strafe**（横移）、**Character Input · Yaw**（偏航）等等。真 / 假值读作 1 或 0。没有腿的身体（没有 **Character Movement**）这些都读 0。添加这类数值的模组，也会添加读数。

## 变量

在编辑器的 **Blackboard** 面板里声明变量。可以声明四种类型：数、整数、真 / 假和向量；移动图表里别的类型都连不了线。<!-- check: the type names the Blackboard's type picker shows for float, int, bool and vector --> 变量是两种东西之一，取决于有没有东西写它：

| | 参数 | 状态变量 |
| --- | --- | --- |
| 是 | 没有被任何 **Set State** 或 **Initial State**（初始状态）节点指定的变量 | 被某个 **Set State** 或 **Initial State** 节点指定的变量 |
| 由谁设 | **Queue Layered Move**：每个参数一个引脚，以变量命名，从它的默认值开始。在转向图表里，是 **Turn Graph** 下的一行 | 图表自己 |
| 变化 | 移动运行期间从不变化 | 每个 tick 都变成 **Set State** 给出的答案 |
| 用什么读 | **Get Float Variable**（获取浮点变量）、**Get Bool Variable**（获取布尔变量）、**Get Vector Variable**（获取向量变量） | 同样这些：它们读这个 tick 的值 |
| 发送、保存、重放 | 随移动一起 | 随移动一起：纠正会恢复它 |

整数参数显示为一个可以填小数的数字引脚：图表在底层用小数计算。

| 节点 | 设置 | 输入 | 作用 |
| --- | --- | --- | --- |
| **Set State** | **Variable**（变量） | **Value**（值） | 变量在**下一个** tick 的值。每个 tick 都写：不连线时设成 0，而不是保持不动 |
| **Set State (Vector)**（设置状态，向量） | **Variable** | **Value** | 同上，用于向量变量 |
| **Initial State** | **Variable** | **Value** | 变量在移动第一个 tick 的值。在那个 tick 读取，所以它能看到身体（「从它已有的速度开始」）。没有这个节点时，变量从它声明的默认值开始 |
| **Initial State (Vector)**（初始状态，向量） | **Variable** | **Value** | 同上，用于向量变量 |

图表唯一的记忆就是 **Set State**：「把这个留给下一个 tick」是一个答案，而不是一次写入，所以重放会给出同样的答案。

### Is Finished

**Is Finished** 只有一个输入，**Finished**（已结束）。它为 true 的那个 tick，移动结束，不管 **Duration** 是多少。它在移动运行那个 tick 之前被询问，所以它答 true 的那个 tick，移动不参与。不放它，或者不连线，就由 **Duration** 决定。用于结束不靠时钟的移动：在身体着地时停下的击飞（**Character · Grounded** 为 1）、慢下来就结束的冲锋。

## 其他节点

| 分组 | 节点 |
| --- | --- |
| 数 | **Add**（加）、**Subtract**（减）、**Multiply**（乘）、**Divide**（除）、**Clamp**、**Absolute**（绝对值）、**Square Root**（平方根）、**Sin (deg)**、**Cos (deg)**、**Atan2 (deg)**、**Wrap Degrees**（角度回绕） |
| 比较和逻辑 | **Greater**（大于）、**Less**（小于）、**Greater Equal**（大于等于）、**Less Equal**（小于等于）、**Equal**（等于）、**Not Equal**（不等于）、**AND**、**OR**、**NOT**、**Select**（选择：按条件在两个值里选一个） |
| 向量 | **Make Vector**（构建向量）、**Break Vector**（拆分向量）、**Vector +**、**Vector -**、**Vector × Scale**、**Dot Product**（点积）、**Vector Length**（向量长度）、**Normalize**（归一化） |
| 函数 | **Call Function**（调用函数）：在检视面板它的 **Function**（函数）一行里输入函数名，它的引脚（`arg0`、`arg1`……）就会出现：`es.lerp` (a, b, t)、`es.distance`（两个点）、`es.yaw_between`（两个方向，带符号的度数）、`es.cross`、`es.flatten`（去掉高度的向量） |

## 它怎样运行

```mermaid
flowchart LR
    F["Is Finished？"] --> I["第一个 tick：Initial State"]
    I --> P["Proposed Move"]
    P --> S["Set State 留给下一个 tick"]
    P --> M["像任何移动一样混合"]
```

排入之后，这个移动就是一个普通的分层移动：它混合、结束、按标签被取消、发给每个玩家并保存，和内置移动完全一样。没有这张图表的那一端（缺这个资产的服务端）会把这个移动当作立刻结束。

## 例子：一跳

`my_hop` 把身体向前向上抛出，0.5 秒后到达 1.5 格高的顶点，然后让它落下。

1. 做移动图表 `my_hop`，声明一个数字变量 `speed`，默认 6。
2. **Movement Vector**，**Reading** 选 **Forward** → **Vector × Scale**，乘以 **Get Float Variable** `speed`。
3. **Movement Value**，**Reading** 选 **Elapsed** → **Multiply** 乘以 12 → 用 6 **Subtract** 它 → **Make Vector**：X 为 0，它作 Y，Z 为 0。
4. 两者接进 **Vector +** → **Proposed Move** → **Velocity**。
5. 在 **Proposed Move** 上：**Preferred Mode** 选 **Falling**（下落，`es:falling`），**Mix Mode** 选 **Override All**，**Duration** 0.5。**Save**。

| 这 0.5 秒里 | |
| --- | --- |
| 向前 | 每秒 6 格：3 格 |
| 向上 | 开始时每秒 6 格，减慢到 0：1.5 格 |
| 面向 | 保持：**Override All** 下，图表的转向（0）替换模式的转向 |
| 之后 | **Maintain**：身体从顶点继续下落，仍然向前移动，直到着地 |

**Preferred Mode** 很重要：在行走模式下，身体每走一步都会被放回地面上，这一跳就永远离不开地面。

要试一试，在服务端排入：你自己的一个动作 → **Call Server RPC**（调用服务端 RPC）`hop` → 在 **Server RPC**（服务端 RPC）入口 `hop` 里，**Queue Layered Move**，**Move** 选 `my_hop`。节点会多出一个 `speed` 引脚，值为 6。

<figure>
<img src="/assets/entitystudio/movement/move-graph-queue-pins.webp" alt="一个 Move 设成 my_hop 的 Queue Layered Move 节点：它的引脚是 Body、填着 6 的 speed，以及 Gameplay Tags；没有 Mix Mode 或 Duration 引脚">
<figcaption><b>Move</b> 设成 <code>my_hop</code>：一个它自己的引脚 <code>speed</code>，是默认值 6。没有 <b>Mix Mode</b> 或 <b>Duration</b> 引脚：这些由图表的 <b>Proposed Move</b> 带着。</figcaption>
</figure>

<!-- check: verify in game: my_hop queued on a body in walking rises 1.5 blocks and carries 3 blocks forward -->

从按键排入时，玩家看到这一跳晚一个来回才开始（见[不适合玩家自己的冲刺](./layered-moves.md#不适合玩家自己的冲刺)）；在生物上，由它自己的服务端脚本排入，就会立刻运行。

### 转向图表

转向图表回答朝 **Target Yaw** 转得多快。一个转到要求的方向、但每秒不超过 360 度的转向图表：

1. **Movement Value** **Target Yaw** − **Movement Value** **Yaw** → **Wrap Degrees**：还要转的角度。
2. **Divide** 除以 **Movement Value** **Delta Seconds** → **Clamp** 到 −360 和 360 之间 → **Proposed Move** → **Turn Yaw**。
3. **Character Movement** → 行走那一组 → **Turn Generator** → **Graph** → **Turn Graph**：选它。

声明一个数字变量 `rate`，用它代替 360，它就会变成 **Turn Graph** 下的一行，每个预制体单独调。<!-- check: verify in game: the turn graph above turns the body toward its movement at the clamped rate, and the sign of Target Yaw minus Yaw turns it the right way -->

## 编译错误

编译不过的图表照样会保存，也能打开来修。编辑器每次编辑都检查它，和游戏的检查一样：画布下方的诊断栏列出错误，出错的节点画上红色边框，角上有一个 `!` 标记，鼠标悬停在上面时显示消息（警告是黄色）。在游戏里，日志也会说出它们：`[es] the movement graph '…' did not compile: …`；排入它的脚本会提示一次。

| 错误 | 意思 |
| --- | --- |
| `this graph has no Proposed Move node, so it answers nothing` | 缺了这个节点（旧的或手写的文件） |
| `more than one Proposed Move node` | 用别的方式放了两个：留一个 |
| `this Set State writes '…', which this graph does not declare` | **Variable** 指定的东西没有声明。消息会列出状态变量 |
| `'…' is written by more than one Set State node, and only one of them could take effect` | 一个变量有两个 **Set State**（或两个 **Initial State**）节点 |
| `nothing about a moving body is called '…'` | 一个不存在的读数（改了名，或者来自没加载的模组）。消息会把读数全部列出 |
| `this graph asks for the movement mode '…', which is not one of the modes it declares` | **Preferred Mode** 输错了 |
| `'…' takes a number but a vector is wired into it — use Break Vector, or Length` | 向量接进了数字输入 |
| `'…' takes a vector but a number is wired into it — use Make Vector` | 数字接进了向量输入 |
| `unknown function: '…'` | **Call Function** 指定了一个不存在的函数。消息会列出存在的函数 |
| `unknown variable: '…'` | 读取了一个已被删除的变量 |
| `expression cycle` | 一个值喂给了它自己。记忆要通过 **Set State** |

## 局限

| 没有 | 改用 |
| --- | --- |
| 执行引脚、延迟、事件 | 一切都每个 tick 算一次；用 **Set State** 携带状态 |
| 读取方块、实体、一天中的时间、随机数 | 做不到：图表只看得到读数。排入时，把脚本知道的东西作为参数传进去 |
| 曲线 | 用 **Elapsed** 上的数学来塑造运动 |
| 文本、对象、蒙太奇作为值 | 只有数、真 / 假和向量 |
| 引脚名和提示 | 参数引脚显示变量自己的名字，没有提示：按你希望引脚显示的样子给变量起名 |
| 行走之外的转向生成器 | 只有行走模式有 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 移动看不出任何效果 | **Duration** 0（一个 tick），或者 **Contributed** 关着 |
| 身体原地冻住 | 覆盖方式下 **Velocity** 不连线：那是提议停下 |
| 移动运行期间身体不再转向 | 覆盖方式：图表的转向（不连线就是 0）替换了模式的 |
| 向上的移动永远离不开地面 | 行走把身体留在地面上：把 **Preferred Mode** 设成 **Falling** |
| 某个值好像快了或慢了 20 倍 | 每秒的值乘错了东西：速率是每秒的，一步是速率 × **Delta Seconds** |
| **Set State** 的变量重置成 0 | 它的 **Value** 在链条的某处没连线：不连线就写 0 |
| **Queue Layered Move** 上的一个引脚不见了，或者日志说图表 `no longer declares` 它 | 变量被改名、删除了，或者变成了状态变量。在节点上重新选一次这个移动 |
| 转向图表完全不让身体转 | 找不到它或者它编译不过（它的编辑器的诊断栏会说明原因），或者它只给出了速度 |
