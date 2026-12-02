# 移动模式

**移动模式**是身体的一种移动方式，有自己的物理：在地面上走、在重力下落、游泳。Character Movement 有六种，还有在它们之间切换身体的**过渡**（检视面板里的 **Transitions**）。这一页讲每种模式、十条过渡和问它们的顺序，以及脚本怎样改变模式。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/modes-tour.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/modes-tour.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/modes-tour.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/modes-tour.en.vtt" srclang="en" label="English">
</video>
<figcaption>一路走下来，六种模式全都用到，开着 <b>F3 + E</b>：右边的卡片随模式变化显示当前模式。走下平台边缘、爬上梯子、跳进水池再从岸边上来、用创造模式飞上一座塔，再从塔上张开鞘翅飞下去。</figcaption>
</figure>

## 六种模式

| 模式 | Id | 身体 | 在 Minecraft 里 | 读取 | 给的标签 |
| --- | --- | --- | --- | --- | --- |
| **Walking**（行走） | `es:walking` | 在地面上 | 行走、疾跑、潜行 | **Character Movement Settings**（角色移动设置）、**Stance Settings**（姿态设置） | `mover.is_on_ground` |
| **Falling**（下落） | `es:falling` | 在空中，受重力 | 跳起、掉落、飘浮 | **Character Movement Settings**、**Falling Settings**（下落设置）、**Stance Settings** | `mover.is_in_air`、`mover.is_falling`、`mover.skip_vertical_anim_root_motion` |
| **Swimming**（游泳） | `es:swimming` | 在水或岩浆里 | 游泳 | **Character Movement Settings**、**Swimming Settings**（游泳设置） | `mover.is_swimming` |
| **Climbing**（攀爬） | `es:climbing` | 在梯子、藤蔓或脚手架里 | 攀爬 | **Character Movement Settings**、**Climbing Settings**（攀爬设置） | `mover.is_climbing` |
| **Flying**（飞行） | `es:flying` | 靠自己的力量飞，没有重力 | 创造模式飞行 | **Character Movement Settings**、**Flight Settings**（飞行设置） | `mover.is_in_air`、`mover.is_flying` |
| **Gliding**（滑翔） | `es:gliding` | 张开着鞘翅 | 鞘翅飞行 | **Character Movement Settings**（只读 **Turn Rate**（转向速率）），以及自己的五行 | `mover.is_in_air`、`mover.is_gliding`、`mover.skip_vertical_anim_root_motion` |

每个模式读的数值见[设置](./settings.md)；不管运行的是哪个模式，**Planar Constraint**（平面约束）都生效。这些标签是什么意思、哪些节点读它们，见[标签和事件](../moves/tags-and-events.md)。

<figure>
<img src="/assets/entitystudio/movement/mode-groups.webp" alt="检视面板里的 Gliding 分组，以及展开到 Walking > Leave Ground 的 Transitions 分组">
<figcaption><b>Gliding</b> 分组，有它的五个数值和 <b>Gameplay Tags</b>（Gameplay 标签）；下面是 <b>Transitions</b>，展开了 <b>Walking &gt; Leave Ground</b>（离开地面）。</figcaption>
</figure>

每个模式在检视面板里是一个分组，标题是它的名字。每个分组都有 **Gameplay Tags**：模式运行时给身体的标签。

### Walking

| | |
| --- | --- |
| 速度 | **Walk Speed**（行走速度），乘以姿态的倍率（**Sprint Multiplier**（疾跑倍率）、**Sneak Multiplier**（潜行倍率）、**Prone Speed Multiplier**（匍匐倍率）），乘以脚所在或脚踩的方块（灵魂沙和蜂蜜块：0.4；模组的方块用它自己的系数；灵魂疾行把灵魂沙的系数拉回接近 1），再乘以身体自己的速度属性（迅捷和缓慢效果） |
| 达到速度 | 以 **Acceleration**（加速度）趋向这个速度，没有请求时以 **Braking**（制动）减速。两者都按地面的抓地力缩放：在冰上大约是四分之一，所以身体会滑 |
| 贴着地面 | 一点向下的压力让它留在地面上。每次移动后，下方 **Floor Sweep Distance**（地面扫掠距离）以内的地面就是它被放回去的地方：这么浅的落差是走下去，而不是掉下去 |
| 上台阶 | 最高到身体的台阶高度：玩家是 0.6，见[身体形状](./body-shape.md) |
| 根运动 | 蒙太奇的位移让它沿着地面移动；不采用位移的高度。必须往上升的蒙太奇要在 **Flying** 里播放，见[根运动](../../animation/montages/root-motion.md) |
| 离开 | 从边缘走下去：进入 **Air Mode**（空中模式），保留它走下来的那个平台的速度。跳跃：进入 **Air Mode**。它的过渡见[下文](#哪个模式问哪些过渡) |
| 自己的一行 | **Turn Generator**（转向生成器），只有这个模式有：身体转得多快，见[转向](./turning.md) |

### Falling

| | |
| --- | --- |
| 重力 | 身体自己的：玩家和大多数生物每秒下落速度增加 32 格/秒。不会快过 **Terminal Velocity**（终端速度） |
| 起跳 | 身体向上离开地面的那个 tick，重力还不往下拉，和 Minecraft 一样。所以 8.4 的跳跃能跳上一格高的台阶 |
| 操控 | **Air Control**（空中控制）：**Acceleration** 和 **Braking** 的一个比例，趋向 **Walk Speed** 乘以姿态倍率，和 Walking 的一样（也算上脚下的方块和速度属性）：疾跑起跳会保持疾跑的速度 |
| 缓降 | 限制下落时的拉力，和 Minecraft 的一样 |
| 飘浮 | 代替重力，把身体往上抬，趋向 Minecraft 的飘浮速度 |
| 着地 | 下一个 tick 进入 **Ground Mode**（地面模式）。有移动或修饰器带着 `mover.disable_landing` 时，它改为以空中模式停在地面上 |

### Swimming

| | |
| --- | --- |
| 进入 | 水或岩浆和身体重叠到 **Swim Depth**（游泳深度）或更深时，从碰撞箱底部往上量（**Enter Fluid**（进入液体）） |
| 水平 | 趋向 **Swim Speed**（游泳速度）。在岩浆里，游泳的一切都乘以 **Lava Factor**（岩浆系数）。有海豚的恩惠和水中效率属性（深海探索者）时更快，在水下疾跑大约快一倍，和 Minecraft 一样 |
| 上下 | **Jump**（跳跃）上浮，**Descend**（下降）下潜，速度是 **Swim Up/Down Speed**（上浮/下潜速度）。两个都不按时，以 **Sink Speed**（下沉速度）下沉 |
| 直立还是平躺 | 直立：涉水或踩水，用站立时的碰撞箱。只有头在水下疾跑时，它才平躺下来，用游泳的碰撞箱和姿势，和玩家一样。见[平躺游泳](./stances-and-jumps.md#平躺游泳) |
| 阻力 | **Water Drag**（水中阻力）把速度拉向请求的速度，身体越快拉得越狠：快速入水和慢慢入水不一样 |
| 岸边 | 顶着某个东西、而它上方 0.6 格高处有空间并且出了水面时，身体以 **Out of Water Speed**（出水速度）被抬上去：爬上和水面齐平的岸 |
| 浅水池 | 站在池底时仍然在游泳；**Is Grounded**（是否着地）为真 |
| 离开 | 在流体里的深度小于 **Stop Swimming Depth**（停止游泳深度）时（**Leave Fluid**（离开液体））：进入 **Air Mode**。默认值 −0.5 让它的脚离开流体半格以内都还在游泳（期间像在空中一样下落），这样在水面上一沉一浮的身体不会进进出出。站到了流体外的东西上，立刻离开 |

### Climbing

| | |
| --- | --- |
| 进入 | 脚在梯子、藤蔓、脚手架或任何 Minecraft 算作可攀爬的方块里时，包括梯子上方打开的活板门（**Enter Climbable**（进入攀爬））。站在旁边不算攀爬。飘浮时不会进入 |
| 横向 | 以 **Acceleration** 和 **Braking** 趋向 **Climb Speed**（攀爬速度） |
| 向上 | 往可攀爬方块里推（朝着梯子走），或按住 **Jump**：每次移动后，竖直速度被设成 **Climb Lift**（攀爬上升），所以再次移动前会被扣掉一个 tick 的重力。默认值下爬升大约每秒 2.4 格，不是 4 |
| 向下 | 重力，不会快过 **Climb Slide Speed**（攀爬滑落速度）：从多高的梯子上下来都安全 |
| 潜行 | 在梯子或藤蔓上让身体停住。在脚手架上则让身体往下走 |
| 摔落伤害 | 没有：抓住就把下落清掉了 |
| 离开 | 脚出了方块之后（**Leave Climbable**（离开攀爬））：进入 **Air Mode** |

### Flying

| | |
| --- | --- |
| 进入 | 允许飞行（创造模式，或任何其他能让玩家飞的东西），并且身体用 **Toggle Flight**（切换飞行）打开了飞行时（**Enter Flight**（进入飞行））。在其他每个模式上，这条过渡都排在除了模式自身检查之外的所有过渡前面，所以飞行优先于水、梯子和鞘翅 |
| 水平 | 趋向 **Flight Speed**（飞行速度），疾跑时再乘以 **Flight Sprint Multiplier**（飞行疾跑倍率），按 **Flight Drag**（飞行阻力）靠近 |
| 上下 | **Jump** 和 **Descend**，速度是 **Flight Climb Speed**（飞行爬升速度），按 **Flight Vertical Drag**（飞行竖直阻力）靠近。没有重力 |
| 姿态 | 从不潜行或匍匐：飞行时忽略 **Crouch**（潜行）和 **Prone**（匍匐），所以用来下降的 Shift 不会同时让它潜行 |
| 离开 | 落地：进入 **Ground Mode**。再按一次 **Toggle Flight**，或者不再允许飞行：在地面上进入 **Ground Mode**，否则进入 **Air Mode**（**Leave Flight**（离开飞行）） |
| 由游戏放进来 | 被 **Queue Next Mode**（排入下一个模式）、**Starting Mode**（起始模式）或某个移动的首选模式放进 Flying 的身体，没有权限也一直留在这里，停在地面上也是，直到有东西要求换成别的模式 |
| 摔落伤害 | 飞行时没有 |

脚本里没有接上 **Toggle Flight** 的身体不能飞：对 ES 移动的身体，Minecraft 自己的双击起飞是关掉的。见[跳跃和姿态](./stances-and-jumps.md)。

### Gliding

| | |
| --- | --- |
| 进入 | 身体的鞘翅张开时（**Enter Glide**（进入滑翔））。移动按 Minecraft 的规则打开它：在空中按 **Jump**，穿着还能飞的鞘翅，不在飞行、不在攀爬、不在水里、不在飘浮、没有骑乘。还剩 **Air Jumps**（空中跳跃次数）时，按下是一次空中跳跃，用完最后一次之后再按才张开鞘翅。它一直张开着，直到身体落地、飞起来、飘浮或失去鞘翅。Minecraft 照样消耗它的耐久 |
| 操控 | 只看视线，和 Minecraft 的鞘翅一样：移动键不起作用。蒙太奇的 **Turn Window**（转向窗口）开着时仍由它决定转向，和在地面上一样 |
| 飞行 | 逐项照搬 Minecraft 的鞘翅：重力按身体有多平来缩放（平飞时是四分之一，俯冲时是全部），下沉转化成速度，速度花在爬升上，速度方向朝视线偏过去 |
| 俯仰 | 身体真的会随视线倾斜，按 **Turn Rate** 转动：自带的模式里只有它会让身体倾斜。离开时会重新放平 |
| 烟花 | 给它加速，作为来自世界的推力：**Pushed By The World**（可被世界推动）关着时不行 |
| 摔落伤害 | 下沉慢于每秒 10 格时没有；俯冲撞地会受伤 |
| 离开 | 鞘翅收起后（**Leave Glide**（离开滑翔））：在地面上进入 **Ground Mode**，否则进入 **Air Mode**。进了水就游泳；鞘翅还张着浮出水面，就又滑翔起来 |

它自己的几行：

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Glide Drag**（滑翔阻力） | 0.2 | 0–20 | 水平阻力，按每秒算。0.2 就是 Minecraft 每 tick 保留 0.99 |
| **Glide Vertical Drag**（滑翔竖直阻力） | 0.4 | 0–20 | 竖直阻力，按每秒算。0.4 就是 Minecraft 的 0.98 |
| **Dive Conversion**（俯冲转换） | 0.1 | 0–1 | 下降时，每 tick 把下沉速度的多大比例转成沿视线方向的速度。俯冲能越冲越快靠的就是它；0 会让滑翔变成一次减慢的下落 |
| **Climb Conversion**（爬升转换） | 0.04 | 0–1 | 抬头时，每 tick 把速度的多大比例花在高度上，升高的量是从前进速度里扣掉的 3.2 倍：从俯冲里拉起来 |
| **Glide Steering**（滑翔转向） | 0.1 | 0–1 | 每 tick 把速度和视线之间的差距缩小多大比例，不改变速度大小：鞘翅像飞机一样转弯就是因为它 |

这些数值在模式上，不在设置包里，所以没有修饰器能改它们。

## 过渡

一条过渡说的是「身体现在应该在那个模式里」。当前模式的过渡在它移动之前按顺序问；第一条指向身体拥有的另一个模式的过渡胜出，身体在同一个 tick 换过去，并用新模式移动。指向当前模式的过渡不算匹配，接着问下一条。

过渡放在哪就是它的优先级：在它所在的每个模式上，**Enter Flight** 都排第一，或者紧跟在模式自身的检查之后，所以飞进水里的创造模式玩家会继续飞。

### 十条过渡

| 过渡 | 去往 | 什么时候 |
| --- | --- | --- |
| **Leave Ground** | **Air Mode** | 身体没站在任何东西上。Walking 在移动之前问 |
| **Enter Flight** | Flying | 允许飞行，并且用 **Toggle Flight** 打开了 |
| **Enter Fluid** | **Swimming Mode**（游泳模式） | 水或岩浆和身体重叠到 **Swim Depth** 或更深 |
| **Enter Glide** | Gliding | 鞘翅张开了 |
| **Levitation**（飘浮） | **Air Mode** | 身体有飘浮效果，站没站在地面上都一样 |
| **Enter Climbable** | Climbing | 脚在可攀爬的方块里，并且没有飘浮 |
| **Leave Fluid** | **Air Mode** | 身体在流体里的深度小于 **Stop Swimming Depth**，或者站到了流体外的东西上 |
| **Leave Climbable** | **Air Mode** | 脚不在可攀爬的方块里 |
| **Leave Glide** | **Ground Mode** 或 **Air Mode** | 鞘翅收起了。站在东西上时去地面模式 |
| **Leave Flight** | **Ground Mode** 或 **Air Mode** | 不再允许飞行，或者飞行被关掉了。对由游戏放进 Flying 的身体不起作用 |

**Ground Mode**、**Air Mode** 和 **Swimming Mode** 是 **Character Movement Settings** 里的几行（默认是 Walking、Falling 和 Swimming），所以行走用的是模组自己模式的移动组件，也能复用每一条过渡。见[设置](./settings.md#character-movement-settings)。

### 哪个模式问哪些过渡

| 模式 | 它的过渡，按问的顺序 |
| --- | --- |
| **Walking** | **Leave Ground**、**Enter Flight**、**Enter Fluid**、**Enter Glide**、**Levitation**、**Enter Climbable** |
| **Falling** | **Enter Flight**、**Enter Fluid**、**Enter Glide**、**Enter Climbable** |
| **Swimming** | **Leave Fluid**、**Enter Flight** |
| **Climbing** | **Leave Climbable**、**Enter Flight**、**Enter Fluid**、**Enter Glide**、**Levitation** |
| **Flying** | **Leave Flight** |
| **Gliding** | **Leave Glide**、**Enter Flight**、**Enter Fluid** |

按 Minecraft 自己的顺序来读：创造模式飞行压过一切；水压过鞘翅；鞘翅压过梯子；飘浮能把身体从地面或梯子上抬起来，但抬不出水、飞行或滑翔。Walking、Swimming、Climbing、Flying 和 Gliding 的第一条过渡，是这个模式自己检查身体到底能不能待在这里，这让建议的模式不会乱来（见[下文](#从脚本)）。

在检视面板里，过渡在 **Transitions** 下面，折叠着，每个模式上的每条过渡一个分组：**Walking > Leave Ground**、**Falling > Enter Fluid** 等等。同一条过渡在两个模式上就是两个分组，各有自己的开关。

### Allow Mode Reentry 和 First Sub Step Only

每条过渡都有两个开关，默认都关。

| 行 | 关 | 开 |
| --- | --- | --- |
| **Allow Mode Reentry**（允许重新进入模式） | 指向当前模式的过渡不匹配，接着问下一条 | 它会触发：离开这个模式再重新进入，这就是让一个模式从头开始的办法 |
| **First Sub Step Only**（仅第一个子步） | 在这个 tick 里每次问到这个模式，都会问这条过渡 | 只在这个 tick 的第一轮问。在 tick 中途才到达的模式（被另一条过渡送过来，或者由别的模式交接过来），不会问它 |

自带的过渡没有一条指向它自己所在的模式，所以除非你把 **Ground Mode**、**Air Mode** 或 **Swimming Mode** 指到别处，**Allow Mode Reentry** 对它们不起作用。这两个开关主要是给模组用 Java 加的过渡用的。

### 模式自己做的切换

不是每次切换都来自过渡。模式自己发现时会交接：

| 模式 | 什么时候交接 | 交给 |
| --- | --- | --- |
| Walking | 从边缘走下去 | **Air Mode** |
| Walking | 跳起来 | **Air Mode** |
| Falling | 落地 | **Ground Mode** |
| Swimming | 移动之后，**Leave Fluid** 的条件成立 | **Air Mode** |
| Climbing | 移动途中离开了可攀爬方块 | **Air Mode** |
| Flying | 落地，或者飞行被关掉了 | **Ground Mode**，不在地面上就是 **Air Mode** |
| Gliding | 鞘翅收起了 | **Ground Mode**，不在地面上就是 **Air Mode** |

一个身体在一个 tick 里最多换 8 次模式。

## 从脚本

| 节点或引脚 | 做什么 | 详见 |
| --- | --- | --- |
| **Queue Next Mode** | 在下一个 tick 把身体放进某个模式。这是一个请求：之后模式的过渡照样运行，所以站着时被送进 Falling 的身体，一个 tick 之后又会走起来 | [Queue Next Mode](../moves/instant-effects.md#queue-next-mode) |
| **Change Mode Effect**（切换模式效果） | 同上，作为即时移动效果，给计划类节点用 | [Change Mode Effect](../moves/instant-effects.md#change-mode-effect) |
| **Set Movement Input**（设置移动输入）上的 **Suggested Movement Mode**（建议移动模式） | 随这个 tick 的请求一起带上的建议。模式自己的过渡会马上把身体送回去时（没有权限的 Flying）不采用；身体没有的模式也不采用，日志会提示一次 | [脚本里的输入](../input/input-in-scripts.md) |
| **Apply Velocity Effect**（应用速度效果）和 **Launch**（发射）移动上的 **Force Movement Mode**（强制移动模式） | 先切换过去的模式，这样从地面发射不会被行走的摩擦吃掉 | [Apply Velocity Effect](../moves/instant-effects.md#apply-velocity-effect)、[Launch](../moves/layered-moves.md#launch) |
| **Jump Impulse Effect**（跳跃冲量效果）上的 **Air Mode** | 跳起来的身体去哪；留空就用它自己的 **Air Mode** | [Jump Impulse Effect](../moves/instant-effects.md#jump-impulse-effect) |

这些都是按名字列出模式的下拉列表，和 **Starting Mode** 一样。读取模式用 **Get Movement Mode Name**（获取移动模式名称）和 **Is Movement Mode**（是否为移动模式）；问标签更好，见[读取移动](../../animation/animation-blueprint/event-graph.md#移动读取)。

对玩家操控的身体，要在哪一端调用它们，见[由哪一端排入](../moves/index.md#由哪一端排入)。

## 模式的 Gameplay 标签

::: warning 改模式的标签会改变它的行为
这些标签不只是个名字。移动会读它们：

| 标签 | 谁读它 |
| --- | --- |
| `mover.is_on_ground` | 跳跃：身体只能从带着它的模式里起跳。从边缘走下去后的 **Air Jumps**。**Is On Ground**（是否在地面上）、AI 导航 |
| `mover.is_falling` | 从边缘走下去后的 **Air Jumps**、**Is Falling**（是否在下落）、AI 导航 |
| `mover.is_gliding` | 滑翔时身体的碰撞箱和姿势（**Body Shape**（身体形状）那一行）、**Is Gliding**（是否在滑翔） |
| `mover.is_swimming` | **Is Swimming**（是否在游泳）、AI 导航。不影响碰撞箱：在水里平躺靠的是姿态标签 `mover.stance.is_swimming`，见[平躺游泳](./stances-and-jumps.md#平躺游泳) |
| `mover.skip_vertical_anim_root_motion` | 蒙太奇的位移把高度交给重力 |
| `mover.is_in_air`、`mover.is_flying`、`mover.is_climbing` | **Is Airborne**（是否在空中）、**Is Flying**（是否在飞行）、**Is Climbing**（是否在攀爬）、AI 导航 |

把 `mover.is_on_ground` 从 Walking 上去掉，身体就再也跳不起来了。给模式加一个你自己的标签，脚本和蓝图就能问它。
:::

## 编辑器里没有的

编辑器不能添加或删除模式和过渡：身体就是这六种模式和它们的过渡。模组用 Java 添加模式、过渡或一种移动组件，见[扩展移动](../java/movement.md#扩展移动)。地面坡度限制和地面摩擦不是设置：坡度由 Minecraft 的碰撞决定，摩擦由脚下的方块决定。

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体跳不起来 | Walking 的 **Gameplay Tags** 丢了 `mover.is_on_ground`，或者见[跳跃和姿态](./stances-and-jumps.md) |
| **Queue Next Mode** 到 Falling 好像什么也没做 | 身体站在地面上：Falling 下一个 tick 就让它落地了。要让它留在空中，在修饰器或移动上带着 `mover.disable_landing` |
| 身体落地后还在飞 | 它是被游戏放进 Flying 的（**Queue Next Mode**、**Starting Mode**）：排入另一个模式来结束它 |
| 水里的创造模式玩家在飞，不在游 | **Enter Flight** 排第一。关掉飞行（**Toggle Flight**），**Enter Fluid** 就能接手 |
| 动画状态机没把 Flying 或 Gliding 算作「在空中」 | 它按名字问 Falling。改问 **Is Airborne** |
