# 修饰器

**修饰器**在一段时间里改变身体移动所依据的数值，但不移动它：瞄准时速度减半、在深泥里被限速、拿着重武器转身变慢、身体被锁在一个平面上。这一页讲 **Queue Movement Modifier**（排入移动修饰器）、四种修饰器、两个怎样叠在一起，以及它们怎样结束。

| | |
| --- | --- |
| 改变 | 这个 tick 的设置（行走速度、加速度、转向速率……），每个 tick 都由作者设定的数值和每个正在运行的修饰器重新算出来。什么都不写回去，所以结束时也没有什么需要撤销 |
| 持续 | 它的 **Duration**（持续时间）：秒，0 是一个 tick，小于零则直到被取消 |
| 存在哪 | 身体的移动状态里：会被预测、检查、重放，发给每个玩家 |
| 同时 | 一个身体上最多 16 个 |
| 由谁排入 | 服务端上的 **Queue Movement Modifier**。技能系统的移动速度属性用的是它自己的一个，见[属性与属性集](../../../../en/entitystudio/gameplay/attributes.md#linked-to-minecraft) <!-- check: point this at the zh chapter 7 page once it is translated --> |

## Queue Movement Modifier

Add Node → **Movement**（移动）→ **Queue Movement Modifier**。在它的 **Movement Modifier**（移动修饰器）设置里选种类；这个种类的设置会变成引脚。

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Movement Modifier** | 无 | 种类，见[种类](#种类)。别的模组添加的种类也列在里面 |
| （种类的引脚） | 种类的默认值 | 见下文 |
| **Gameplay Tags**（Gameplay 标签） | 空 | 它运行期间身体持有的标签：**Cancel Features With Tag**（取消带标签的移动功能）匹配的就是它们，**Has Gameplay Tag**（是否有 Gameplay 标签）在脚本或动画蓝图里找到的也是它们。同一种类的两个也靠它们区分，见下文 |
| **Duration** | −1 | 秒。小于零则一直持续到被取消；0 正好应用一个 tick |
| **Return Value**（返回值） | | 修饰器的句柄，一个用来取消它的数字。被拒绝时为 0：没选种类、在客户端上运行、身体上已经有 16 个，或者已经有一个同种类、同标签的 |

它在身体的下一个 tick 生效。

::: warning 由服务端调用
**Queue Movement Modifier** 只在服务端运行；在客户端上什么都不做（日志提示一次）。谁被减速由服务端决定，玩家的游戏自己加的减速会被下一次纠正收回。从按键触发时，用 **Call Server RPC**（调用服务端 RPC）把按键发上去，就像下面的例子。
:::

### 同一种类的两个

| 已经在运行的 | 新来的 | 结果 |
| --- | --- | --- |
| 没有这个种类的 | 任意 | 开始 |
| 同种类、**同标签** | 排入 | 被拒绝：不叠加，正在运行的那个也不会重新开始。节点返回 0，没有句柄 |
| 同种类、不同标签 | 排入 | 两个都运行。两个 **Scaled Speed**（速度缩放）相乘（两个一半得到四分之一）；两个 **Speed Cap**（速度上限）取较低的 |
| 另一个种类 | 排入 | 两个都运行 |

缩放类先应用，按开始的先后；上限类最后应用，所以不管谁先开始，上限都压得住加速。

## 结束一个修饰器

| 节点 | 运行在 | 引脚 | 作用 |
| --- | --- | --- | --- |
| **Cancel Modifier From Handle**（按句柄取消修饰器） | 只在服务端 | **Modifier Handle**（修饰器句柄） | 结束带这个句柄的修饰器。它已经结束时返回 false，这不是错误。在客户端上什么都不做，日志提示一次 |
| **Is Modifier Active Or Queued**（修饰器是否生效或已排入） | 任何地方 | **Modifier Handle** | 它在运行或等着开始时为 true：拿着句柄的脚本靠它得知减速已经过去了 |
| **Cancel Features With Tag** | 调用它的那一端 | **Tag To Cancel**（要取消的标签）、**Require Exact Match**（要求精确匹配） | 结束所有带这个标签（或它下面的标签）的修饰器和分层移动。已排入的永远不会开始 |

句柄只在排入这个修饰器的那台机器上有意义：把它留在创建它的服务端脚本里。要从别的地方结束减速（净化、技能、另一个脚本），给它打标签，按标签取消。在玩家操控的身体上，要在服务端取消。

## 种类

### Scaled Speed Modifier

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Speed Scale**（速度缩放） | 1 | 乘以最高速度：行走、游泳（包括上下）、飞行（包括上下），以及在梯子上横向移动（不包括往上爬）。0.5 是半速 |
| **Acceleration Scale**（加速度缩放） | 1 | 乘以身体加速到最高速度有多快，也乘以它刹车有多快 |
| **Jump Scale**（跳跃缩放） | 1 | 乘以跳跃离地时的速度。高度大致和它的平方成正比，所以 0.5 跳不到一半高 |

下落的数值（空中控制、终端速度）和梯子上的攀爬不受影响：减速的身体照样正常下落，也照样能爬。别的模组添加的模式保留它自己的速度。

### Speed Cap Modifier

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Max Speed**（最大速度） | 4.317 | 身体被限制到的最高速度，格/秒：它的行走、游泳和飞行速度，以及爬梯子的速度。4.317 是普通行走 |

| | |
| --- | --- |
| 只降不升 | 高于身体自己最高速度的上限什么都不做 |
| 作用在基础速度上 | 疾跑的 **Sprint Multiplier**（疾跑倍率）、脚下的方块和「速度」这类状态效果照样会放大它：疾跑的身体比上限快 |
| 不影响加速度 | 身体按平常的节奏达到更低的速度，看起来像是地形，而不是减益 |
| 缩放还是上限 | 缩放是相对的（疾跑的人减一半，还是比走路的人快）；上限是绝对的（泥地才不管你原来多快）。关于世界的规则用上限，作用在身体上的效果用缩放 |

### Scaled Turn Modifier

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Turn Rate Scale**（转向速率缩放） | 1 | 乘以身体的 **Turn Rate**（转向速率）。0.5 转得慢一半，0 让它不再转向 |

**Turn Rate** 小于零的身体它管不到（瞬间转向没有一半可言），带 **Turn Generator**（转向生成器）的模式它也管不到，因为生成器替代了速率。要保持朝向，就什么方向都不要求：**Set Movement Input**（设置移动输入）的 **Orientation Intent**（朝向意图）给一个零方向。见[转向](../character-movement/turning.md)。

### Plane Constraint Modifier

| 引脚 | 默认 | 作用 |
| --- | --- | --- |
| **Plane Normal**（平面法线） | 0, 0, 1 | 哪个方向是「离开平面」。长度任意。零不代表任何平面，什么都不做 |
| **Plane Offset**（平面偏移） | 0 | 平面沿法线所在的位置。法线为 (0, 0, 1) 时，就是身体被固定的世界 Z |

它运行期间，身体只在这个平面里移动：横版卷轴的一段、走钢丝。它在持续期间打开 **Character Movement**（角色移动）的 **Planar Constraint**（平面约束）设置，见[设置](../character-movement/settings.md)。

## 例子：瞄准时减速

按住鼠标右键时，`my_character` 减速到 40 %，并得到标签 `my.aiming`，它的动画蓝图可以读这个标签来播放瞄准姿势。按键去请求服务端，由服务端排入减速：减速在按下之后一个来回才到，而不是按下的那一刻。

1. 在一个 Tags 资产里定义标签 `my.aiming`（资源面板 → **Tags**（标签）；见[标签表](../../../../en/entitystudio/gameplay/tags.md#tag-tables)）。<!-- check: point this at the zh chapter 7 page once it is translated -->
2. 新建一个 Input Action `my_aim`（**Digital (Bool)**（数字，布尔），没有触发器），在你的上下文 `my_keys` 里绑定到原始按键 `key.mouse.right`。如果瞄准时手不应该使用物品，就在那里屏蔽原版的右键，见[输入上下文](../input/input-contexts.md)。
3. 在 `my_controls` 里，为 `my_aim` 加一个 **Input Action**（输入动作）入口：
   - **Started**（已开始）→ **Call Server RPC** `aim_start`。
   - **Completed**（已完成）→ **Call Server RPC** `aim_end`。
4. 一个 **Server RPC**（服务端 RPC）入口 `aim_start` → **Queue Movement Modifier**：**Scaled Speed Modifier**（速度缩放修饰器），**Speed Scale** 0.4，**Gameplay Tags** `my.aiming`，**Duration** −1。
5. 一个 **Server RPC** 入口 `aim_end` → **Cancel Features With Tag**：**Tag To Cancel** `my.aiming`。

按住右键走：身体从 4.32 格/秒减速到 1.73 格/秒；松开，它又以 4.32 行走。它运行期间，调试器的 **Mover** 部分（以及 **F3 + E** 的卡片）在 **Modifiers**（修饰器）下列出 `es:scaled_speed`，带着它的标签 `[my.aiming]`，并在 **Tags** 下列出 `my.aiming`。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/aim-slow.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/aim-slow.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/aim-slow.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/aim-slow.en.vtt" srclang="en" label="English">
</video>
<figcaption>开着 <b>F3 + E</b>：行走时 <code>speed 4.32</code>；按住右键，卡片在 <b>Modifiers</b> 下列出 <code>es:scaled_speed #1 … until cancelled [my.aiming]</code>，速度降到 1.73；松开，这一行消失，行走回到 4.32。客户端那一行在减速开始时和结束时各记一次纠正。</figcaption>
</figure>

| 什么时候 | 玩家看到的（单人游戏） |
| --- | --- |
| 按下 | 下一个 tick 减速：服务端把它排入正在运行的那个 tick，而玩家的游戏已经以全速走过了那个 tick |
| 减速开始 | 一次纠正，往回 0.39 格：玩家以全速跑过的那几个 tick，减速后重新跑一遍 |
| 松开 | 再一次，0.39 格，方向反过来 |

有延迟时，这两次纠正随延迟变大：每次都是速度差乘以玩家的游戏领先服务端的时间。

打了标签、按标签取消，减速就不会遗留下来：它运行时再按一次，会请求第二个，而它会被拒绝（同种类、同标签）；松开则结束正在运行的那个。

## 观察修饰器

[调试器](../character-movement/debugging.md)的 **Mover** 部分在 **Modifiers** 下列出它们：种类、`#` 加上它的句柄、已运行时间 / 持续时间、开始前的 `[queued]`，以及它的标签。

## 坑

| 现象 | 原因 |
| --- | --- |
| 按键时什么都没发生 | 在 **Input Action** 入口里排入，也就是在玩家的游戏里。改到 **Server RPC** 入口里排入 |
| 第二个减速什么都不做，句柄是 0 | 和一个正在运行的同种类、同标签：被拒绝了。给它别的标签才能叠加 |
| **Cancel Modifier From Handle** 什么都不做 | 句柄来自另一台机器，或者是 0（修饰器被拒绝了）；或者它在客户端上运行。按标签取消 |
| 减速一直不结束 | **Duration** −1（默认值），而没有东西取消它 |
| 疾跑的身体比 **Speed Cap** 快 | 正常：上限作用在基础速度上，疾跑再把它放大 |
| **Scaled Turn Modifier**（转向缩放修饰器）什么都不做 | 身体靠 **Turn Generator** 转向，或者它的 **Turn Rate** 是负数 |
| 做成分层移动的减速一顿一顿的 | 分层移动提议速度，会和模式对抗。减速是修饰器 |
