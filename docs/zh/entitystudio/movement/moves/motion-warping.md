# Motion Warping

蒙太奇的根运动让身体移动的距离，和它的片段走的正好一样。有三种通知窗口会在播放头处于其中时改变这段位移：**Motion Warping**（运动扭曲）把它弯过去，让身体结束在一个目标上（正好落在受害者面前的突刺、手正好够到边沿的攀爬）；**Root Motion Scale**（根运动缩放）把它乘上一个倍数；**Script Root Motion**（脚本根运动）让脚本自己写出每个 tick 的位移（用一个原地跑的片段做出的冲刺）。这一页讲这三种窗口、**Motion Warping** 组件和它的扭曲目标、关闭条件、事件、多人游戏，以及两个完整的例子。

这些窗口只作用于移动组件带着走的位移：蒙太奇第一条槽位轨道上、开着 **Enable Root Motion**（启用根运动）的片段，在带 **Character Movement**（角色移动）的身体上播放。这段位移怎样移动身体、怎样和行走混合、怎样结束，见[蒙太奇的根运动](../../animation/montages/root-motion.md)。

| 窗口 | 种类 | 放在 | 需要 |
| --- | --- | --- | --- |
| **Motion Warping** | 窗口 | 片段或蒙太奇 | 身体的 **Motion Warping** 组件上，有窗口给出的那个名字的扭曲目标 |
| **Root Motion Scale** | 窗口 | 片段或蒙太奇 | 什么都不需要 |
| **Script Root Motion** | 窗口 | 片段或蒙太奇 | 一个脚本，带着 **Event**（事件）和窗口相同的 **On Root Motion**（根运动时）入口 |

像添加任何通知窗口一样添加：右键一条通知轨道 → **Add Notify State...**（添加通知状态），见[通知](../../animation/clips/notifies.md#添加通知)。蒙太奇第一条槽位轨道上的片段里的窗口也算；在其他槽位轨道上，它们什么都不做，因为那些片段的位移不被采用。

```mermaid
flowchart LR
    S["脚本设置目标"] --> C["Motion Warping 组件"]
    M["蒙太奇的窗口给出名字"] --> W["位移被弯过去"]
    C --> W
    W --> B["身体落在目标上"]
```

## Motion Warping 组件

Add Component → **Gameplay** → **Motion Warping**，加在预制体的任何对象上（每个预制体一个）。它保存身体的**扭曲目标**：带名字的位置，最多 16 个。身体没有窗口要的那个目标时，动画按原样播放。

::: info 它没有可设置的行
这个组件没有要设置的东西：在检视面板里，它只显示一行字说明这一点，因为它只保存脚本放进去的东西。它的内容由 `/es warp` 和调试器列出，见[调试](#调试)。
:::

| | |
| --- | --- |
| 谁找到它 | 每个扭曲节点，从身体上的任何脚本，不用连线；身体的 **Character Movement** 在每次移动前读取它 |
| 没有它的身体 | 扭曲节点什么都不做，并提示一次；窗口按原样播放 |
| 服务端的目标 | 发给每个玩家 |
| 玩家的游戏自己的目标 | 是它的猜测，服务端的目标到达时被整个替换 |

### 扭曲目标

在 Add Node → **Motion Warping** 下。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Add Or Update Warp Target From Location**（从位置添加或更新扭曲目标） | **Name**（名称）、**Location**（位置） | 一个固定位置上的目标，没有特定的面向。替换同名的目标 |
| **Add Or Update Warp Target From Location And Yaw**（从位置和偏航添加或更新扭曲目标） | **Name**、**Location**、**Yaw**（偏航） | 同上，面向 **Yaw**（度，身体的偏航） |
| **Add Or Update Warp Target From Entity**（从实体添加或更新扭曲目标） | **Name**、**Entity**（实体）、**Bone**（骨骼）、**Follow**（跟随）、**Direction**（方向）、**Offset**（偏移）、**Rotation Offset**（旋转偏移） | 一个实体上的目标，或它某根骨骼上的目标。见下文 |
| **Remove Warp Target**（移除扭曲目标） | **Name** | 移除它和它的关闭条件。返回原来有没有 |
| **Remove Warp Targets**（移除多个扭曲目标） | **Names**（名称列表） | 对一个列表做同样的事。返回原来有几个 |
| **Remove All Warp Targets**（移除所有扭曲目标） | | 所有目标和它们的条件。返回有几个 |
| **Find Warp Target**（查找扭曲目标） | **Name** | 目标现在的样子，或者什么都没有。用 **Get Warp Target Location**（获取扭曲目标位置）、**Get Warp Target Yaw**（获取扭曲目标偏航）、**Is Warp Target Following**（扭曲目标是否跟随）读取它 |

三个 **Add** 节点被拒绝时返回 false：**Name** 为空、没有 **Entity**，或者已经有 16 个目标（日志提示一次）。

| **From Entity** 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Name** | | 窗口的 **Warp Target**（扭曲目标）给出的名字。名字必须完全一样 |
| **Entity** | | 要扭曲到的实体 |
| **Bone** | 空 | 它的一根骨骼；空则是实体本身 |
| **Follow** | 关 | 开：扭曲运行期间每个 tick 重新读取，所以突刺会追踪一个移动的目标。关：在下一次移动时读一次 |
| **Direction** | **Target Forward**（目标前方） | 怎样解读 **Offset**。**Target Forward**：沿实体自己的面向。**Target to Owner**（目标到拥有者）：沿从实体到被扭曲身体的连线，所以正的向前偏移会让身体在离它这段距离处停下，不管身体从哪一边来。**World**（世界）：世界轴向 <!-- check: confirm the default Direction shown on the node is Target Forward --> |
| **Offset** | 0, 0, 0 | X 向前，Y 向上，Z 向右，按 **Direction** 说的方式 |
| **Rotation Offset** | 0 | 加到目标面向上的度数 |

目标一直保留，直到被移除。攻击结束时移除它，或者重复用一个名字，让每次攻击替换它。

## Motion Warping 窗口

<figure>
<img src="/assets/entitystudio/movement/motion-warping-window.webp" alt="lunge 的蒙太奇编辑器：Notifies 行上有一个从 0 到 0.2 秒、标着 target 的窗口，已选中；编辑器的 Inspector 显示它的 Motion Warping 设置，Warp Target 为 target，Rotation Type 为 Facing，然后是 Time 0 和 Duration 0.2">
<figcaption><code>lunge</code> 前 0.2 秒上的一个 <b>Motion Warping</b> 窗口，已选中：条上显示它的 <b>Warp Target</b>，蒙太奇编辑器的 <b>Inspector</b> 显示它的设置，这里 <b>Rotation Type</b> 是 <b>Facing</b>。</figcaption>
</figure>

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Warp Target** | 空 | 这个窗口落向的扭曲目标的名字。条上会显示它 |
| **Warp Point**（扭曲点） | **None**（无） | 动画的哪一点去到目标。**None**：根本身。**Static**（静态）：下面那个位置，在动画自己的空间里。**Bone**：下面那根骨骼，取它在窗口结束时所在的位置：手必须落在边沿上的攀爬，就指定手 |
| **Warp Point Position**（扭曲点位置） | 0, 0, 0 | 配合 **Static**：这个点，在动画的模型空间里（模型朝向 −Z） |
| **Warp Point Yaw**（扭曲点偏航） | 0 | 配合 **Static**：它的面向，度（−180 到 180） |
| **Warp Point Bone**（扭曲点骨骼） | 空 | 配合 **Bone**：那根骨骼 |
| **Warp Translation**（扭曲平移） | 开 | 弯曲窗口的位移，让它结束在目标上。关：只扭曲转向 |
| **Ignore Vertical**（忽略竖直方向） | 开 | 忽略目标的高度，保留动画自己的。攀爬要关掉 |
| **Added Translation Easing**（附加平移缓动） | **Hermite Cubic** | 窗口自己没有位移时，用这种缓动在窗口期间把身体移到目标 |
| **Added Translation Curve**（附加平移曲线） | | **Custom**（自定义）缓动的形状 |
| **Warp Rotation**（扭曲旋转） | 开 | 在窗口期间转动身体 |
| **Rotation Type**（旋转类型） | **Default**（默认） | **Default**：最后面向目标所面向的方向。**Facing**（面向）：最后面向目标 |
| **Rotation Method**（旋转方法） | **Slerp**（球面插值） | **Slerp**：在窗口剩下的时间里均匀地转。**Slerp with Clamped Rate**（限速球面插值）：同上，但不超过 **Max Rotation Rate**（最大旋转速率）。**Constant Rate**（恒定速率）：正好以 **Max Rotation Rate** 转，直到转到。**Scale**（缩放）：拉伸片段自己的转向，让它落在目标上（需要会转的片段） |
| **Arrive At Animation End**（在动画结束时到达） | 关 | 瞄得短一些，短掉动画在窗口之后还有的位移，让身体在动画结束时到达目标，而不是在窗口结束时 |
| **Additional Rotation Offset**（附加旋转偏移） | 0 | 加到瞄准的面向上的度数。180 则最后面朝反方向 |
| **Rotation Time Multiplier**（旋转时间倍率） | 1 | 小于 1 转得更早（0.01 到 10）；窗口结束时仍然会转到目标 |
| **Max Rotation Rate** | 0 | 度/秒，用于两种按速率的方法（0 到 3600）。**Slerp** 忽略它 |
| **Max Speed Clamp Ratio**（最大速度钳制比例） | 0 | 最多比动画自己的速度快这么多倍（0 到 20）。2：远处的目标，只按突刺速度的两倍所能走到的去够。0：不限 |

### 到达目标的两种方式

| 片段在窗口内 | 扭曲 |
| --- | --- |
| 有位移（突刺） | 每个 tick 的位移都被拉伸和转动，让终点落在目标上：动画的节奏和形状不变，只有结束的位置变了。每个 tick 都从身体真正所在的位置重新瞄准，所以被推开的身体照样能到达 |
| 原地不动（原地挥砍，和 `es_player.glb` 的所有片段一样） | 身体在窗口期间，按 **Added Translation Easing**，从窗口打开时所在的位置移到目标 |

所以开着 **Enable Root Motion** 的原地片段，照样能把身体带到目标上。窗口应该覆盖招式里身体移动的那部分：在出击之前，而不是跨过出击。

**Turn Window**（转向窗口）设成 **Warp Target** 时，也会让身体转向一个扭曲目标，但不移动它；见战斗一章。<!-- check: link the combat chapter's Turn Window page once it exists -->

## 关闭条件

扭曲目标上的条件成立时，会停止、暂停或放开扭曲：目标跑得太远就别追了，转到它背后就别再转了。用一个 **Create Switch Off … Condition** 节点创建条件，再用 **Add Switch Off Condition**（添加关闭条件）把它挂上去，引脚是 **Target Name**（目标名称）和 **Condition**（条件）。**Remove Switch Off Conditions**（移除关闭条件）按 **Target Name** 去掉它们。身体移动期间，每个 tick 都会判断它们。

| 创建节点 | 引脚 | 成立的时候 |
| --- | --- | --- |
| **Create Switch Off Distance Condition**（创建距离关闭条件） | **Effect**（效果）、**Operator**（运算符：**Less Than** 小于 / **Greater Than** 大于）、**Axes**（轴：**All Axes** 所有轴 / **Ignore Vertical** / **Only Vertical** 只看竖直）、**Distance**（距离）、**Use Warp Target**（使用扭曲目标）、**Entity** | 身体离那个位置比 **Distance** 近或远 |
| **Create Switch Off Angle To Target Condition**（创建目标夹角关闭条件） | **Effect**、**Operator**、**Angle**（角度）、**Ignore Vertical**、**Use Warp Target**、**Entity** | 那个位置偏离身体面向的角度大于或小于 **Angle** 度 |
| **Create Switch Off Composite Condition**（创建组合关闭条件） | **Effect**、**A**、**Logic**（逻辑：**Or** 或 / **And** 且）、**B**、**Use Warp Target**、**Entity** | **A** 或 / 且 **B** 成立，针对同一个位置。用这个条件自己的 **Effect** |
| **Create Switch Off Script Condition**（创建脚本关闭条件） | **Effect**、**Event**、**Use Warp Target**、**Entity** | 脚本说成立：一个 **Event** 相同的 **On Warp Condition**（判断扭曲条件时）入口用 **Set Warp Condition**（设置扭曲条件）作答 |

**Use Warp Target**（默认开）：以条件所挂的那个扭曲目标为测量基准；关则以 **Entity** 为基准。

| **Effect** | 条件成立期间或成立之后 |
| --- | --- |
| **Cancel Follow**（取消跟随） | 跟随的目标停止跟随，留在这个 tick 所在的位置 |
| **Cancel Warping**（取消扭曲） | 目标连同它的条件被移除；窗口不再起作用 |
| **Pause Warping**（暂停扭曲） | 成立期间，动画按原样播放 |
| **Pause Root Motion**（暂停根运动） | 成立期间，动画原地播放 |

## Root Motion Scale

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Scale** | 1, 1, 1 | 在窗口期间按轴乘以位移，在片段自己的空间里。`×2` 让突刺走两倍远；条上显示这个倍数 |

编辑器的预览也按它移动。

## Script Root Motion

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Event** | 空 | 写出位移的 **On Root Motion** 入口的名字。条上会显示它 |

播放头在窗口内的每个 tick，身体上每个带有这个 **Event** 的 **On Root Motion** 入口的脚本都会运行，引脚上是这个 tick 的位移；下游的 **Set Root Motion**（设置根运动）替换它。

| **On Root Motion** | |
| --- | --- |
| **Event name**（事件名称），过滤 | 只听 **Event** 是这个的窗口。空则听所有窗口 |
| **Delta**（增量） | 这个 tick 的位移，在动画的模型空间里、用它自己的单位：−Z 向前，+Y 向上，+X 向右；预制体是正常缩放时，单位就是格 |
| **Yaw** | 这个 tick 的转向，身体的度数 |
| **Dt** | 这个 tick 的时长，秒 |
| **Body**（身体） | 身体在哪 |
| **Body Yaw**（身体偏航） | 它面向哪里 |

| **Set Root Motion** | |
| --- | --- |
| **Travel**（位移） | 这个 tick 的位移，和 **Delta** 一样 |
| **Yaw** | 这个 tick 的转向。把 **Yaw** 原样传过去，就保留片段自己的转向 |

| | |
| --- | --- |
| 没有作答 | 位移原样通过，日志提示一次：没有东西回应这个窗口的事件 |
| 多个作答 | 以最后一个为准 |
| 在哪运行 | 在服务端和操控的玩家的游戏里，每次纠正的重放时再运行一遍：它是移动的一部分。只用它的引脚和常量，不用随机的或来自世界的东西，否则两端会不一致 |
| 转向 | 位移之后会转进身体的面向：「向前」永远是身体面向的方向 |

## 事件

| 入口 | 触发 | 输出 |
| --- | --- | --- |
| **On Warp Begin**（扭曲开始时） | 播放头进入的一个 **Motion Warping** 窗口开始弯曲位移。重放时不触发 | **Target**（目标）；**Source**（来源）：窗口所在的蒙太奇或片段；**Start**（开始）、**End**（结束）：窗口的起止，蒙太奇里的秒数；**Index**（索引） |
| **On Warp Update**（扭曲更新时） | 窗口弯曲位移期间，每个 tick 一次 | 同上 |
| **On Warp End**（扭曲结束时） | 窗口停止弯曲位移：播放头离开了它、它因为缺目标而不再起作用，或者蒙太奇结束了 | 同上 |
| **On Root Motion** | **Script Root Motion** 窗口的每个 tick，见上文 | **Delta**、**Yaw**、**Dt**、**Body**、**Body Yaw** |
| **On Warp Condition** | 判断一个脚本条件 | **Owner**（拥有者）、**Owner Yaw**（拥有者偏航）、**Location**、**Location Yaw**（位置偏航）、**Distance**。用 **Set Warp Condition** 的 **Holds**（成立）作答；不作答表示不成立 |

这三个窗口入口带一个 **Warp target**（扭曲目标）过滤：只听那个目标名字的窗口；空则听全部。它们在服务端和操控的玩家的游戏里运行。

## 询问蒙太奇

| 节点 | 引脚 | 给出 |
| --- | --- | --- |
| **Extract Root Motion From Animation**（从动画提取根运动） | **Animation**（动画）、**Start Time**（开始时间）、**End Time**（结束时间） | 蒙太奇的根运动在它的两个时间之间把身体带到哪里，在动画的空间里，按导入时的样子（不应用预制体的缩放）。不管它的片段有没有开 **Enable Root Motion** 都会读取。用来在去那里找目标之前，先问「这次攻击会落在哪」 |
| **Extract Root Motion Yaw From Animation**（从动画提取根运动偏航） | **Animation**、**Start Time**、**End Time** | 它在这段时间里把身体转了多少，度 |
| **Get Motion Warping Windows From Animation**（从动画获取运动扭曲窗口） | **Animation** | 蒙太奇的每个 **Motion Warping** 窗口，包括它的片段上的，作为 **Start Time**、**End Time**、**Warp Target Name**（扭曲目标名称） |
| **Get Motion Warping Windows For Warp Target From Animation**（从动画获取指定扭曲目标的运动扭曲窗口） | **Animation**、**Warp Target Name** | 只要扭曲向那个目标的窗口 |

## 多人游戏中

玩家自己的攻击由玩家的游戏在一个预测键下抢先播放，服务端在同一个键下播放，见[抢在服务端之前播放](../../animation/montages/multiplayer.md#抢在服务端之前播放)。它的扭曲目标遵循同样的规则：

| 在哪 | 设置目标 |
| --- | --- |
| 在玩家的游戏里，攻击开始的地方 | 要：那个游戏立刻扭曲向它自己的目标 |
| 在服务端，在播放蒙太奇的那个 **Server RPC**（服务端 RPC）里 | 要，用同样的名字：服务端把玩家的扭曲约束在它自己的目标上，偏离不超过被跟随的身体可能移动的距离。目标不能用来把玩家移到服务端不允许的地方 |
| 生物的攻击 | 只在服务端：它的目标会到达每个玩家 |

## 例子：冲刺

`my_character` 按 **V** 向前冲两格半到三格。玩家的游戏立刻播放冲刺；服务端在同一个预测键下播放同一个蒙太奇；位移来自一个 **Script Root Motion** 窗口，因为 `sprint_forward` 和 `es_player.glb` 的每个片段一样，是原地跑的。没有延迟，没有拉回。

```mermaid
flowchart LR
    V["按下 V"] --> P["Play Montage，生成键"]
    P --> R["带着 Key 调用服务端 RPC"]
    R --> S["服务端：Play Montage，同一个键"]
    P --> T["On Root Motion 写出位移"]
    S --> T
```

1. **片段。** 资源面板 → **Animation** → **Animation Clip**（动画片段）：右键 `sprint_forward` → **Create Editable Copy**（创建可编辑副本），命名为 `dash_run`。打开它，勾上 **Enable Root Motion**，**Save**（保存）。
2. **蒙太奇。** 新建一个蒙太奇 `dash`。把 `dash_run` 拖到 **DefaultSlot** 上；选中这个区段，把它的 **End Time** 设成 0.3：短短一段。见[区段设置](../../animation/montages/editor.md#区段设置)。在 **Basic Settings**（基本设置）里，把 **Blend In**（混入）的 **Time**（时间）和 **Blend Out**（混出）的 **Time** 设成 0.05，见 [Blend In 和 Blend Out](../../animation/montages/blending.md#blend-in-和-blend-out)。
3. **窗口。** 在蒙太奇的 **Notifies**（通知）行上，**Add Notify State...** → **Script Root Motion**，从 0 到 0.3 秒。**Event**：`dash`。**Save**。
4. **按键。** 新建一个 Input Action `my_dash`（**Digital (Bool)**（数字，布尔），触发器 **Pressed**（按下）），在你的上下文 `my_keys` 里绑定到原始按键 `key.keyboard.v`。见[输入动作](../input/input-actions.md)。
5. **玩家的游戏。** 在 `my_controls` 里，为 `my_dash` 加一个 **Input Action**（输入动作）入口 → **Triggered**（已触发）→ **Play Montage**（播放蒙太奇）：**Montage To Play**（要播放的蒙太奇）`dash`，**Prediction Key**（预测键）0 → **Call Server RPC**（调用服务端 RPC）`dash`，带一个 Integer 参数 `Key`，从 **Play Montage** 的 **Async Task**（异步任务）的 **Key**（键）连过来。
6. **服务端。** 一个带 Integer 参数 `Key` 的 **Server RPC** 入口 `dash` → **Play Montage**：**Montage To Play** `dash`，**Prediction Key** ← `Key`。
7. **位移。** 一个 **On Root Motion** 入口，**Event name** 填 `dash` → **Set Root Motion**：**Travel** ← **Make Vector**（构建向量）(0, 0, −10 × **Dt**)；**Yaw** 保持 0。

| 为什么 | |
| --- | --- |
| Z 上的 −10 × **Dt** | 在动画的空间里，−Z 是向前：每秒 10 格。位移从按下后的那个 tick 一直到蒙太奇结束的那个 tick，在它的 0.3 秒里是五到六个 tick：2.5 到 3 格 |
| **Blend In**、**Blend Out** 0.05 | 在默认的各 0.25 秒下，0.3 秒的蒙太奇永远到不了它姿势的大约五分之一以上：身体会滑出去，腿几乎不动。位移不取决于它们 |
| **Yaw** 0 | 不转向：冲刺期间身体保持面向。把 **On Root Motion** 的 **Yaw** 传过去，会保留 `sprint_forward` 自己轻微的转向，每次冲刺约 1°，冲刺就会偏离直线 |
| 两端用同一个脚本 | **On Root Motion** 在服务端和玩家的游戏里都运行；两边写出同样的位移，所以服务端认同玩家看到的 |
| **Prediction Key** | 没有它，服务端的播放会作为第二次播放到达，把玩家自己的那次提前切掉，见[多人游戏](../../animation/montages/multiplayer.md#抢在服务端之前播放) |

冲刺和行走一样会被墙挡住。冲下边沿时，它在重力往下拉的同时保持向前的位移（下落把高度交给模式）。`my_anim` 需要一个 `DefaultSlot` 的 **Slot**（槽位）节点才能显示蒙太奇的姿势，见[槽位与组](../../animation/montages/slots-and-groups.md)；不管有没有，位移都会发生。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/dash.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/dash.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/dash.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/dash.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_controls</code> 里第 5 到 7 步的入口，然后是第三人称下的游戏：按 V，身体立刻跑出两格半，跑步姿势是满权重；再朝着墙按一次 V，冲刺在墙边停下。服务端的副本每个 tick 都走了同样的距离，没有纠正。</figcaption>
</figure>

## 例子：扑向村民

左键点击时，`my_character` 扑到它看着的村民面前，转身面向它。

1. 给 `my_character` 的根加上 **Motion Warping**。
2. 对 `swing_right` 用 **Create Editable Copy** → `swing_right_rm`；勾上 **Enable Root Motion**，**Save**。做一个蒙太奇 `lunge`，把它放在 **DefaultSlot** 上。
3. 在 `lunge` 的 **Notifies** 行上，在出击之前的蓄力那段（大约前 0.2 秒）放一个 **Motion Warping** 窗口。**Warp Target** `target`，**Rotation Type** **Facing**。**Save**。
4. 在 `my_controls` 里，攻击的 **Input Action** 入口（`es_attack`，在[输入上下文](../input/input-contexts.md)里绑定到左键）→ **Started**（已开始）。不要用 **Triggered**：Attack 自己没有触发器，所以按住按钮的每一帧都会触发，每一次都会重新开始突刺。
   - 眼睛看向哪里：**Get Host Entity**（获取宿主实体）→ **Entity Info**（实体信息），用它的 **Eye Position**（眼睛位置）和 **Look Direction**（视线方向）两块。用 **Vector Scale**（向量缩放）把方向乘以 8，再用 **Vector Add**（向量相加）加到眼睛位置上：这就是线的终点。
   - 从眼睛到那个终点做一次 **Line Trace By Channel**（按通道线追踪）。**Trace Channel**（追踪通道）保持默认的 **Vanilla Aim**（原版瞄准），也就是 Minecraft 的准星查询的那个通道：方块和生物都会挡住它，所以线会停在村民身上（**Visibility**（可见性）会穿过所有生物）。然后用一个 **Branch**（分支）判断它的 **Hit**（命中），并对它的 **Blocking Hit**（阻挡命中）做 **Break Hit Result**（拆分命中结果）：**Actor** 就是看着的那个实体。<!-- check: link the scripting chapter's trace page once it exists -->
   - 在 **True** 上：**Add Or Update Warp Target From Entity**：**Name** `target`，**Entity** 是那个 Actor，**Follow** 开，**Direction** **Target to Owner**，**Offset** (1, 0, 0)：在它前面一格处停下。
   - **Play Montage** `lunge` → **Call Server RPC** `lunge`，带上它的 **Async Task** 的 **Key** 和那个 Actor。
5. **Server RPC** `lunge` 带两个参数，Integer `Key` 和 Entity `Target`：同样的 **Add Or Update Warp Target From Entity**，用 **Target**，然后 **Play Montage** `lunge`，**Prediction Key** ← `Key`。

点到方块上是一次没有 Actor 的命中：不设目标，挥砍在身体站的地方播放（日志提示一次：窗口没有这个名字的目标）。

`swing_right` 是原地不动的，所以窗口在窗口期间按 **Added Translation Easing** 把身体移到目标，并让它转身面向村民。开着 F3+B 时，窗口扭曲向目标期间，目标会被标出来。玩家看不到纠正：服务端用发给它的实体设置同样的目标，并以同样的方式带着自己的副本走，一个 tick 都不差。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/warp-lunge.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/warp-lunge.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/warp-lunge.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/warp-lunge.en.vtt" srclang="en" label="English">
</video>
<figcaption>开着 <b>F3 + B</b>，在肩后摄像机里，看着五格外的一个村民：左键一点，目标被标出来，挥砍播放的同时，身体在五分之一秒里滑到它前面一格处。窗口本身就是上面那张静态图。</figcaption>
</figure>

## 调试

| 工具 | 显示 |
| --- | --- |
| `/es warp <targets>` | 每个身体的扭曲目标、它们的条件，以及它的蒙太奇此刻打开的窗口。没有这个组件的身体上显示 "no motion warping component" |
| F3+B | 窗口扭曲向一个扭曲目标期间，在目标处画一个标记、一道表示它面向的短线，以及一条从身体到窗口正把位移弯向的地方的线。暂停的目标会变淡 |
| [调试器](../character-movement/debugging.md) | 身体的一个 **Motion Warping** 部分：目标、条件、打开的窗口 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 蒙太奇按原样播放，没有扭曲 | 身体没有 **Motion Warping** 组件；没有和窗口名字完全一样的目标；目标是在窗口打开之后才加的（没找到目标的窗口会一直不起作用，直到它过去） |
| 身体转成了村民自己的面向 | **Rotation Type** 是 **Default**：用 **Facing** |
| 身体停在了目标里面 | **Offset** 为 0：用 **Target to Owner** 和一个向前的偏移 |
| 远处的目标以离谱的速度到达 | 设置 **Max Speed Clamp Ratio** |
| 蒙太奇上的窗口什么都不做 | 它的片段关着 **Enable Root Motion**、它在第二条槽位轨道上，或者身体没有 **Character Movement** |
| 冲刺什么都不做，日志说没有东西作答 | 没有带那个 **Event** 的 **On Root Motion** 入口，或者它从没走到 **Set Root Motion** |
| 冲刺往后走 | **Travel** 的 Z 是正的：向前是 −Z |
| 冲刺在服务端被拉回 | 服务端没有在玩家的键下播放蒙太奇，或者 **On Root Motion** 在两端给出了不同的位移（用了随机的或来自世界的东西） |
| 突刺在服务端被拉短 | 目标只在玩家的游戏里设置了：在 **Server RPC** 里也设置 |
| 攻击之间目标一直留着 | 目标一直保留到被移除：在结束时 **Remove Warp Target**，或者重复用这个名字 |
