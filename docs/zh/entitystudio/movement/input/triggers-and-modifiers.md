# 触发器与输入修饰器

**触发器**决定动作什么时候触发：一次按下、一次按住、一次双击、两个键一起按。**修饰器**加工动作的值：取反、交换到另一个轴、缩放、平滑。两者都放在列表里，放在[动作](./input-actions.md)上（对绑到它的每个键都起作用），或放在一条[绑定](./input-contexts.md#一条绑定)上（只对那个键起作用）。这一页是全部十一种触发器和七种修饰器的参考，附带常用做法。

列表的每一行开头是 **Type**（类型），一个列出所有种类的菜单，下面是这个种类自己的各行。换一个 **Type**，会把这一行换成那个种类的全新一行。触发器列表上的 **+** 加一个 **Pressed**（按下），修饰器列表上的加一个 **Negate**（取反）。

## 触发器怎样组合

```mermaid
flowchart LR
    K["每个键"] --> BM["绑定的修饰器"]
    BM --> BT["绑定的触发器"]
    BT --> C["合并各键"]
    C --> AM["动作的修饰器"]
    AM --> AT["动作的触发器"]
    AT --> E["事件"]
```

| 步骤 | |
| --- | --- |
| 每条绑定 | 它的修饰器加工它那个键的值，然后它的触发器判断这个值 |
| 同一个动作的各条绑定之间 | 值按动作的 **Accumulation**（累积方式）合起来。触发器不合：各条绑定互为替代，走得最远的那条（已触发，其次持续中，再次无）说了算 |
| 动作 | 它的修饰器加工合起来的值，然后它的触发器判断这个值 |
| 结果 | 只要有任何一条绑定带触发器，动作的触发器就只能让结果更严，不能更松：动作上的 **Down**（持续按下）不会让带 **Hold**（按住）的键提前触发 |

每种触发器都有一个类别。它不用你选，跟着触发器一起来：

| 类别 | 规则 | 触发器 |
| --- | --- | --- |
| 显式 | 满足其中任何一个就够 | 除下面两种以外的所有触发器 |
| 隐式 | 必须全部满足 | **Chord**（和弦） |
| 阻断 | 一旦满足，就拒绝这个动作，不管其他的怎么说 | **Chord Blocker**（和弦阻断），以及自己的键按着、而它的动作没触发时的 **Chord** |

| 列表里有 | 动作触发的条件 |
| --- | --- |
| 这里和任何绑定上都没有触发器 | 它的值不为零 |
| 只有显式触发器 | 至少满足一个 |
| 只有隐式触发器 | 全部满足 |
| 两种都有 | 所有隐式的，再加至少一个显式的 |
| 一个已满足的阻断 | 永远不触发，只要它一直满足 |

否则，只要有触发器还在观察（比如还没按够时间的按住），动作就是 **Ongoing**（持续中）。

每种触发器都有一个共用的行：

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Actuation Threshold**（驱动阈值） | 0.5，从 0 到 1 | 值要动多少才算按下，拿值的长度来比较。键只有 0 或 1，所以任何阈值都算它按下；它对轴才有意义 |

每种触发器每帧都会更新，即使另一个触发器正在拒绝这个动作，所以按住会一直计时。每条绑定都运行自己那一份触发器：绑到同一个动作上的两个键，从不共用一个按住计时。

## 触发器一览

| 触发器 | 行（默认） | **Ongoing** 的时候 | **Triggered**（已触发） | 按下再松开会得到 |
| --- | --- | --- | --- | --- |
| **Down** | | 从不 | 键按着的每一帧 | **Started**（已开始）和 **Triggered**，每帧 **Triggered**，松开时 **Completed**（已完成） |
| **Pressed** | | 从不 | 键按下的那一帧 | **Started** 和 **Triggered**，然后下一帧 **Completed** |
| **Released**（松开） | | 键按着时 | 键松开的那一帧 | **Started**，每帧 **Ongoing**，松开时 **Triggered**，下一帧 **Completed** |
| **Hold** | **Hold Time**（按住时间）1.0 秒，**One Shot**（单次）关 | 键按着、还没到 **Hold Time** 时 | 按住满 **Hold Time** 之后的每一帧（开了 **One Shot** 只有第一帧） | **Started**、**Ongoing**…、**Triggered**…，松开时 **Completed**。太早松开：**Canceled**（已取消） |
| **Hold And Release**（按住后松开） | **Hold Time** 0.5 秒 | 键按着时 | 键松开的那一帧，前提是按住满了 **Hold Time** | **Started**、**Ongoing**…，松开时 **Triggered**，下一帧 **Completed**。太早松开：**Canceled** |
| **Tap**（轻按） | **Release Within**（松开时限）0.2 秒 | 键按着、还在 **Release Within** 之内时 | 键松开的那一帧，前提是在 **Release Within** 之内 | **Started**、**Ongoing**，松开时 **Triggered**，**Completed**。按得太久：还按着时就 **Canceled** |
| **Repeated Tap**（连续轻按） | **Taps**（轻按次数）2，**Tap Window**（轻按窗口）0.5 秒，**Release Within** 0.2 秒 | 从第一次轻按到最后一次，包括中间的间隔 | 最后一次轻按松开时 | **Started**、**Ongoing**…、**Triggered**、**Completed**。太慢，或某次轻按按得太久：**Canceled** |
| **Repeated Press**（连续按下） | **Presses**（按下次数）2，**Press Window**（按下窗口）0.3 秒 | 从第一次按下到最后一次 | 最后一次按下的那一帧，不管按住多久 | **Started**、**Ongoing**…、**Triggered**，下一帧 **Completed**。太慢：**Canceled** |
| **Pulse**（脉冲） | **Fire Immediately**（立即触发）开，**Interval**（间隔）1.0 秒，**Repeat Limit**（重复上限）0 | 键按着、在两次脉冲之间 | 每次脉冲一帧 | **Started** 和 **Triggered**、**Ongoing**…、每次脉冲 **Triggered**…，松开时通常是 **Canceled** |
| **Chord** | **Chord Action**（和弦动作）空 | | 自己的键按着、而且另一个动作已触发时 | 见 [Chord 和 Chord Blocker](#chord-和-chord-blocker) |
| **Chord Blocker** | **Chord Action** 空 | | | 另一个动作已触发时拒绝这个动作 |

**Type** 菜单按名字排列它们，别的模组加的种类也混在其中：Chord、Chord Blocker、Down、Hold、Hold And Release、Pressed、Pulse、Released、Repeated Press、Repeated Tap、Tap。修饰器的菜单和下面表格的顺序一样。

### Hold

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Hold Time** | 1.0 秒，从 0 到 10 | 键要按住多久动作才触发 |
| **One Shot** | 关 | 开：到达 **Hold Time** 时触发一次，然后在还按着时就 **Completed**，直到松开再按下之前都不再有动静。关：按着时每帧都一直触发 |

姿态要的是关：C 按着时 `my_prone` 一直处于已触发，所以脚本每个 tick 都要求 **Prone**（匍匐），身体一直趴着。开适合长按之后只发生一次的事。

### Hold And Release

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Hold Time** | 0.5 秒，从 0 到 10 | 键要按住多久，松开才算数。松开得更早，就以 **Canceled** 结束 |

蓄力攻击：**Ongoing** 用 **Elapsed Seconds**（已用秒数）画蓄力条；在 **Triggered** 时，**Elapsed Seconds** 就是键按住了多久。在 **Canceled** 时，**Elapsed Seconds** 仍然是太早松开之前键按住了多久，而 **Triggered Seconds**（触发秒数）为 0。从下一次按下开始，两个都重新从 0 算。

### Tap 和 Repeated Tap

| 行 | 触发器 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Release Within** | 两者 | 0.2 秒，从 0 到 2 | 每次按下要多快松开才算轻按。按得更久：什么也不触发，整串重新开始 |
| **Taps** | **Repeated Tap** | 2，从 1 到 8 | 轻按几次。两次就是双击 |
| **Tap Window** | **Repeated Tap** | 0.5 秒，从 0 到 5 | 下一次轻按最多可以隔多久才来。每次轻按都会重新计时：它是两次轻按之间的间隔，不是所有轻按加起来的时限 |

**Repeated Tap** 在最后一次轻按松开时触发。第二下按住不放的双击（就像 Minecraft 玩家双击空格再按住往上飞那样）永远不会触发它：那是 **Repeated Press** 的事。

### Repeated Press

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Presses** | 2，从 1 到 8 | 按几次。两次就是 Minecraft 的双击 |
| **Press Window** | 0.3 秒，从 0 到 5 | 下一次按下最多可以隔多久才来；每次按下都重新计时。Minecraft 的空格双击允许六个 tick，也就是 0.3 秒 |

最后一次按下的那一刻它就触发，不管每次按住多久。内置的 **Toggle Flight**（切换飞行）用的就是它，配的就是这些默认值。

### Pulse

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Fire Immediately** | 开 | 开：键按下时就是第一次脉冲。关：过一个 **Interval** 之后 |
| **Interval** | 1.0 秒，从 0 到 10 | 按住时两次脉冲之间的秒数。0 表示每帧都触发 |
| **Repeat Limit** | 0，从 0 到 100 | 每次按下最多几次脉冲。0 表示不限 |

两次脉冲之间动作是 **Ongoing**，所以松开几乎总是以 **Canceled** 结束，只有松开正好落在脉冲那一帧时才是 **Completed**。如果结束时一定要做点什么，两个都要连。

### Chord 和 Chord Blocker

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Chord Action** | 空 | 另一个动作，选法和绑定的 **Action**（动作）行一样：点一下来选，或从资源面板拖一个进来 |

| 触发器 | 这个动作 |
| --- | --- |
| **Chord** | 只有在 **Chord Action** 指定的动作已触发时才可能触发。自己的键按着、而另一个动作没触发时，这个动作被直接拒绝 |
| **Chord Blocker** | 在 **Chord Action** 指定的动作已触发时被拒绝 |

**Chord** 只约束它自己那条绑定的键。那个键松着时，和弦什么也不说：只按住和弦的那个键（按着 Shift，不按空格）什么也不触发，什么也不开始。旁边没有别的触发器的 **Chord**，在两个都按着的每一帧都触发；在它旁边放一个 **Pressed**，每次按下只触发一次。

::: warning 空的 Chord Action
留空时，**Chord** 会永远拒绝它的动作，**Chord Blocker** 则从不阻断。另一个动作也必须在某个生效的上下文里绑上；没人绑的动作永远不会触发。
:::

Shift + 空格闪避、单按空格跳跃，做在 **Default Controls**（默认操作）的可编辑副本里（要用副本，是因为跳跃那条绑定要改）：

| 绑定 | **Triggers**（触发器） |
| --- | --- |
| **Key Binding**（按键绑定）`key.jump` → `my_dodge`（新的） | **Pressed**，加上 **Chord Action** 为 **Sneak**（潜行）的 **Chord** |
| **Key Binding** `key.jump` → **Jump**（跳跃，已有的） | **Chord Action** 为 **Sneak** 的 **Chord Blocker** |

没有阻断的话，Shift + 空格会同时闪避和跳跃。和弦读取的是另一个动作这一帧的状态；如果那个动作这一帧还没算出来，就读上一帧的：所以和弦要配一个按住的东西，比如 Shift，不要配只触发一帧的动作。

## 修饰器怎样运行

| 顺序 | |
| --- | --- |
| 1 | 每条绑定的修饰器，从上到下，作用在那个键的值上 |
| 2 | 各键的值按 **Accumulation** 合起来 |
| 3 | 动作的修饰器，从上到下，作用在合起来的值上 |

每个修饰器之后，值都会按动作的 **Value Type**（值类型）截掉多出来的部分：Digital 或 1D 动作只留 X，2D 动作留 X 和 Y。顺序有影响：**Dead Zone**（死区）放在 **Response Curve**（响应曲线）前面和放在后面手感不同；而 **Swizzle**（交换轴）已经把值挪到 Y 之后，只勾了 X 的 **Negate** 什么也不做。

## 修饰器一览

| 修饰器 | 行（默认） | 作用 | 用于 |
| --- | --- | --- | --- |
| **Dead Zone** | **Dead Zone** 0.2，**Saturation**（饱和阈值）1.0，**Shape**（形状）**Radial**（径向） | 低于 **Dead Zone** 读作没有；两者之间拉伸到 0–1；达到或超过 **Saturation** 读作满 | 应该忽略小幅移动的轴。键只有 0 或 1，原样通过 |
| **Negate** | **Negate X**（取反 X）、**Negate Y**、**Negate Z**，全开 | 把每个勾上的轴的正负号翻过来 | **Move**（移动）上的 S 向后 |
| **Response Curve** | **Curve X**（曲线 X）、**Curve Y**、**Curve Z**：1，从 0.01 到 10 | 把每个轴按它的指数乘方，保留正负号。1 什么也不改。对 −1 到 1 的值，大于 1 让小幅移动更细，而满的仍然是满的。鼠标轴会超过 1，所以在那里大于 1 让快速移动更快 | **Look**（环顾）上的鼠标加速 |
| **Scalar**（缩放） | **Scale X**（缩放 X）、**Scale Y**、**Scale Z**：1，从 −100 到 100 | 每个轴乘上它 | 灵敏度，按轴分别设 |
| **Scale By Delta Time**（按增量时间缩放） | | 乘上从上一帧以来的秒数 | 值是速率、按每秒算的动作。用在行走上很少是对的，行走本来就是按 tick 进行的 |
| **Smooth**（平滑） | **Smoothing Speed**（平滑速度）10，从 0 到 100 | 追着原始值走，而不是直接跳过去：越低越平滑、越慢。同一个数在任何帧率下手感都一样。0 表示直接跳 | 让键盘的推动像摇杆一样渐入渐出，这样混合空间不会从待机一下跳到行走 |
| **Swizzle** | **Axis Order**（轴顺序）**YXZ (swap X and Y)**（YXZ·交换 X 和 Y） | 重新排列轴 | 把 A 和 D 放到 **Move** 的 Y 上；把 **Mouse Y**（鼠标 Y）放到 **Look** 的 Y 上 |

### Dead Zone 的形状

| **Shape** | |
| --- | --- |
| **Radial** | 各轴一起看，按值的长度判断，然后拉伸。默认 |
| **Axial**（轴向） | 每个轴单独看。斜着推时，值读起来比直着推短 |
| **Unscaled Radial**（未缩放径向） | 各轴一起看：低于 **Dead Zone** 为无，高于 **Saturation** 截到它，中间不变 |

### Swizzle 的顺序

| **Axis Order** | X、Y、Z 变成 |
| --- | --- |
| **YXZ (swap X and Y)** | Y、X、Z |
| **ZYX (swap X and Z)**（ZYX·交换 X 和 Z） | Z、Y、X |
| **XZY (swap Y and Z)**（XZY·交换 Y 和 Z） | X、Z、Y |
| **YZX (X takes Y, Y takes Z, Z takes X)**（YZX·X 取 Y，Y 取 Z，Z 取 X） | Y、Z、X |
| **ZXY (X takes Z, Y takes X, Z takes Y)**（ZXY·X 取 Z，Y 取 X，Z 取 Y） | Z、X、Y |

### Negate 的勾选

用 **+** 加的 **Negate** 会把三个轴都取反。每个键都把值给在 X 上，所以三个都勾时，不管 Negate 在 **Swizzle** 前面还是后面，都能把键取反。只勾 **Negate X** 时（Default Controls 在 S 和 D 上就是这样），它必须放在前面。

### Smooth 会拖尾

**Smooth** 自己记着一个值，每条绑定一份。松开一个做了平滑的键，值要过一会儿才落到零：动作还会继续触发，身体还会再走一小段。这正是它要的摇杆手感；用在 **Digital (Bool)**（数字·布尔）的按钮上，它只会推迟松开。

## 常用做法

| 你想要 | 做法 |
| --- | --- |
| 长按时做点什么 | **Hold**。只做一次就开 **One Shot**，按多久做多久就关 |
| 不是按住的轻按 | **Tap** |
| 按住蓄力，松开释放 | **Hold And Release**；在 **Triggered** 时读 **Elapsed Seconds** |
| Minecraft 的双击：第二下按下时触发，按住也没关系 | **Repeated Press** |
| 两次快速轻按组成的双击，在第二下松开时触发 | **Repeated Tap** |
| 两个键一起按 | 在组合的键上放 **Chord**，旁边放 **Pressed** 让每次按下只触发一次；同一个键的普通动作上放 **Chord Blocker** |
| 按住时重复 | **Pulse** |
| 两个键里只有一个需要按住 | **Hold** 放在那个键的绑定上，而不是放在动作上 |
| 鼠标灵敏度 | **Mouse X**（鼠标 X）和 **Mouse Y** 的绑定上放 **Scalar** |
| 反转鼠标 Y | **Mouse Y** 的绑定上放 **Negate** |
| 一个轴上的相反键 | 动作上用 **Cumulative**（累加），其中一个键的绑定上放 **Negate** |
| 把一个键放到 2D 动作的 Y 上 | 它的绑定上放 **Swizzle** **YXZ** |

## 观察触发器

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/trigger-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/trigger-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/trigger-hold.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/trigger-hold.en.vtt" srclang="en" label="English">
</video>
<figcaption>打开 <b>F3 + E</b> 时的 <code>my_prone</code>，角落里是它的 <b>Player Input</b> 几行：按住时，这一行在 <code>Ongoing</code> 期间数着 <code>Hold:…/0.30</code>，然后变成 <code>Triggered</code>，身体趴下；松开，<code>Completed</code> 一帧，身体站起来。在 0.15 秒时松开，这一行显示 <code>Canceled</code> 一帧，身体一直站着。</figcaption>
</figure>

调试器和 **F3 + E** 会显示每种触发器正在数什么：

| 触发器 | 显示 |
| --- | --- |
| **Hold** | `Hold:0.10/0.30`：到目前按住了多久，满值是 **Hold Time** |
| **Tap**、**Hold And Release** | `Held:0.12`：到目前按住了多久 |
| **Pressed** | `Pressed:Held`：还按着，所以松开之前不会再触发 |
| **Released** | `Released:Held`：按着，等着松开 |
| **Repeated Tap** | `Repeated Taps:1/2` |
| **Repeated Press** | `Repeated Presses:1/2` |
| **Pulse** | `Triggers:1/0, Interval:0.53/1.00`：到目前的脉冲次数和 **Repeat Limit**，离下一次还有多远 |

动作自己的触发器在 **Player Input**（玩家输入）一栏里它那一行上（`Triggers: …`）；绑定的触发器在 **Input Context**（输入上下文）一栏里那条绑定的行上。见[观察输入](./index.md#观察输入)。`Canceled` 和 `Completed` 只持续一帧；之后 **F3 + E** 就去掉这一行（它只列出正在做事的动作），调试器显示 `None`。

## 坑

| 现象 | 原因 |
| --- | --- |
| 加了触发器后动作再也不触发 | **Chord Action** 为空的 **Chord**，或者它的动作没有被任何生效的上下文绑上 |
| 做了和弦的动作在两个键都按着的每一帧都触发 | **Chord** 旁边什么也没有。加一个 **Pressed** |
| 组合键把两个动作都触发了 | 普通动作上没有 **Chord Blocker** |
| 动作上的 Down 没让按住的键更早触发 | 动作的触发器只会收窄绑定的 |
| 按下再按住的双击没反应 | **Repeated Tap** 要的是快速轻按。用 **Repeated Press** |
| **Pulse** 的结束在 **Completed** 上从来听不到 | 它在两次脉冲之间以 **Canceled** 结束。两个都连 |
| 松开时 **Triggered Seconds** 为 0 | 动作以 **Canceled** 结束：它根本没触发过。**Elapsed Seconds** 说明按住了多久 |
| **Negate** 没用 | 只勾了 **Negate X**，又放在把值挪到 Y 的 **Swizzle** 后面 |
| 键松开后身体还在走 | 推动上有 **Smooth** |

自己的触发器和修饰器要用 Java 写：[自己的触发器和修饰器](../java/input.md#你自己的触发器和修饰器)。
