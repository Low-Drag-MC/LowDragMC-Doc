# 设置

Character Movement 移动时用的数值放在**设置包**里：几个模式共用的、有名字的分组，比如 **Walk Speed**（行走速度），行走读它，下落时的空中控制也读它。这一页逐行讲七个设置包，哪个模式读哪个，游戏运行时什么会改变这些数值，以及在哪里改它们。

<figure>
<img src="/assets/entitystudio/movement/settings-group.webp" alt="默认值下的 Character Movement Settings 分组，点开了 Ground Mode 这一行，列出各个模式">
<figcaption>默认值下的 <b>Character Movement Settings</b>（角色移动设置）。点开 <b>Ground Mode</b>（地面模式）会列出各个模式；输入文字可以搜索。</figcaption>
</figure>

默认值是原版玩家的，从 Minecraft 的每 tick 数值换算成每秒数值，所以身体一上来就以 Minecraft 玩家的速度行走、疾跑、游泳和飞行。它的跳跃比 Minecraft 的跳得更远，见[跳多远](./stances-and-jumps.md#跳多远)。

## 哪个模式读哪个

| 设置包 | 谁读 |
| --- | --- |
| **Character Movement Settings** | 每个模式。Walking（行走）和 Falling（下落）的速度从这里取，Climbing（攀爬）取它的 **Acceleration**（加速度）和 **Braking**（制动）。每个模式都读 **Turn Rate**（转向速率）、**Remain Vertical**（保持竖直）和那三个模式名；除了 Gliding（滑翔），每个模式都读 **Accelerate To Velocity Input**（加速到速度输入） |
| **Stance Settings**（姿态设置） | Walking，以及 Falling 用来算它趋向的速度 |
| **Falling Settings**（下落设置） | Falling |
| **Swimming Settings**（游泳设置） | Swimming（游泳）、**Enter Fluid**（进入液体）过渡（**Swim Depth**（游泳深度）），以及 **Leave Fluid**（离开液体）过渡（**Stop Swimming Depth**（停止游泳深度）） |
| **Flight Settings**（飞行设置） | Flying（飞行） |
| **Climbing Settings**（攀爬设置） | Climbing |
| **Planar Constraint**（平面约束） | 组件本身，不管运行的是哪个模式 |

Gliding 的数值在模式上，不在设置包里：见 [Gliding](./modes.md#gliding)。

::: info 为什么用设置包
修饰器（减速、速度上限）在它运行的那些 tick 里改变设置包，别的什么也不改。所以设置包里的数值是减速能碰到的；模式上的数值，任何修饰器都碰不到。见[修饰器](../moves/modifiers.md)。
:::

## Character Movement Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Remain Vertical** | 开 | | 开：身体只绕自己的上方向转。请求的朝向里带着俯仰时，先把它放平；被什么东西弄歪的身体，会按 **Turn Rate** 转回竖直。关：请求它朝哪，它就把头指向哪，像跟着摄像机的飞行物。不管哪种，Gliding 都会让身体倾斜 |
| **Ground Mode** | **Walking** | 一个模式 | 身体落地时进入的模式，也是飞行或滑翔在地面上结束时去的模式 |
| **Air Mode**（空中模式） | **Falling** | 一个模式 | 离开地面时去的模式：从边缘走下去、跳跃、离开水或梯子、飘浮 |
| **Swimming Mode**（游泳模式） | **Swimming** | 一个模式 | 在够深的流体里去的模式。深度是 **Swimming Settings** 里的 **Swim Depth** |
| **Walk Speed** | 4.317 | 0–40 | 在地面上每秒走多少格：Minecraft 的行走速度。也是空中控制趋向的速度。减速或加速改的就是这个数 |
| **Acceleration** | 55 | 1–200 | 身体朝请求的速度推得多猛，单位是格/秒每秒。55 时 2 个 tick 就到全速行走 |
| **Accelerate To Velocity Input** | 开 | | 只用于请求的是速度而不是方向的情况：路径跟随、脚本把身体引向一个点。开：按 **Acceleration** 达到这个速度。关：下一个 tick 就达到。不管哪种，已经比它快的身体都会马上降到这个速度，所以不会滑过要去的地方 |
| **Braking** | 40 | 0–200 | 没有请求时减速，单位是格/秒每秒。40 时行走 3 个 tick 停下 |
| **Stop Threshold**（停止阈值） | 0.05 | 0–1 | 速度低于这个值（格/秒）、又没有请求时，身体立刻停死。制动本身会降到零；这一项是为了结束制动弱时剩下的缓慢漂移（**Braking** 很低，或者在空中被 **Air Control**（空中控制）缩小了），不然移动用的混合空间会把它当成在走路 |
| **Floor Sweep Distance**（地面扫掠距离） | 0.4 | 0–2 | 每次移动后，在行走的身体下方多远处找它的地面，单位是格。在这个范围内的地面就是身体被放回去的地方：动画根运动的高度抬不起行走的身体，这么浅的下台阶是走下去而不是掉下去。范围内没有地面，身体就在空中了 |
| **Jump Speed**（跳跃向上速度） | 8.4 | 0–40 | 起跳离地时的向上速度，格/秒：Minecraft 的每 tick 0.42。其他值能跳多高，见[跳跃和姿态](./stances-and-jumps.md) |
| **Turn Rate** | 500 | −1–3600 | 身体朝它想面向的方向最快能转多快，度/秒。负数是立刻转过去。500 时转半圈用三分之一秒多一点。有 **Turn Generator**（转向生成器）的模式不用它；蒙太奇的转向窗口开着时由窗口代替它。见[转向](./turning.md) |
| **Allow Turn During Root Motion**（根运动期间允许转向） | 关 | | 关：蒙太奇的根运动带着身体走时，朝向归片段管。开：模式自己的转向照样运行，片段的旋转叠在上面。只针对一个蒙太奇：**Play Montage**（播放蒙太奇）上的 **Turn During Root Motion**（根运动时转向），见[根运动](../../animation/montages/root-motion.md#转向) |
| **Ignore Base Rotation**（忽略基座旋转） | 关 | | 关：会转的平台带着身体的朝向一起转。开：不动朝向；身体照样被带着绕圈。用于朝向归别的东西管的身体：炮塔、一直面朝玩家的 boss。见[平台、重力和上方向](./platforms-and-gravity.md) |

**Ground Mode**、**Air Mode** 和 **Swimming Mode** 是按名字列出模式的下拉列表。有了它们，模组自己的行走模式或空中模式就能代替自带的那个，每条过渡也照样能找到它。填一个身体没有的模式，每次往那里交接都什么也不做。

## Stance Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Sprint Multiplier**（疾跑倍率） | 1.3 | 0–10 | 疾跑时的 **Walk Speed** 倍数：默认值下每秒 5.6 格 |
| **Sneak Multiplier**（潜行倍率） | 0.3 | 0–2 | 潜行时的 **Walk Speed** 倍数：1.3 |
| **Prone Speed Multiplier**（匍匐倍率） | 0.15 | 0–2 | 匍匐时的 **Walk Speed** 倍数：0.65。要比 **Sneak Multiplier** 小，不然爬行看起来就像潜行 |

匍匐取代潜行；疾跑在两者之上再乘一次，和 Minecraft 一样：疾跑时潜行的身体以行走速度的 0.3 × 1.3 移动。Walking 读这些，Falling 用它们算空中控制趋向的速度：疾跑起跳在空中保持疾跑的速度。见[跳跃和姿态](./stances-and-jumps.md)。

## Falling Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Air Control** | 0.2 | 0–1 | 身体在空中有 **Acceleration** 和 **Braking** 的多大比例。0：在半空中完全没法操控。1：和在地面上一样。制动也按同样的比例，所以身体不会在跳到一半时突然停住 |
| **Terminal Velocity**（终端速度） | 78.4 | 0–200 | 身体下落最快多快，格/秒：Minecraft 的值 |

## Swimming Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Swim Speed**（游泳速度） | 2.2 | 0–20 | 推到底时的水平速度，格/秒 |
| **Swim Up/Down Speed**（上浮/下潜速度） | 2 | 0–20 | **Jump**（跳跃）上浮、**Descend**（下降）下潜有多快 |
| **Sink Speed**（下沉速度） | 0.6 | 0–10 | 两个都不按时往下漂的速度。0 就浮着 |
| **Water Drag**（水中阻力） | 4 | 0–40 | 流体把速度拉向请求的速度有多猛，按每秒算：4 时每 tick 缩小五分之一的差距，就是 Minecraft 的水。速度会正好停在请求的值上，所以上面那些速度说多少就是多少 |
| **Lava Factor**（岩浆系数） | 0.35 | 0–1 | 流体是岩浆时，上面每个游泳数值都乘以它 |
| **Swim Depth** | 0.6 | 0–3 | 流体要和身体重叠多深它才游泳，从碰撞箱底部往上算，单位是格。按它自己的碰撞箱量：高个子到脚踝和矮个子到腰，是同一个数 |
| **Stop Swimming Depth** | −0.5 | −1–3 | 游泳的身体在流体里要保持多深才继续游泳，单位是格，和 **Swim Depth** 一样量。小于 0 时，表示脚可以离开流体多高仍算在游泳：在水面按住 **Jump** 时身体一下出水一下入水，一直保持游泳，期间像在空中一样下落。要小于 **Swim Depth**：比它大时用 **Swim Depth**。站到了流体外的东西上，游泳立刻结束 |
| **Out of Water Speed**（出水速度） | 6 | 0–20 | 游泳的身体顶着某个东西、它上方 0.6 格高处有空间并且出了水面时，只要还顶着，每 tick 给它的向上速度：够爬上和水面齐平的岸，爬不上高出一格的。0 就永远爬不出来 |

## Flight Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Flight Speed**（飞行速度） | 10.9 | 0–100 | 飞行时的水平速度，格/秒：Minecraft 的创造模式飞行 |
| **Flight Sprint Multiplier**（飞行疾跑倍率） | 2 | 0–10 | 疾跑时的 **Flight Speed** 倍数：21.8 |
| **Flight Climb Speed**（飞行爬升速度） | 7.5 | 0–100 | **Jump** 升高、**Descend** 降低有多快 |
| **Flight Drag**（飞行阻力） | 1.8 | 0–40 | 水平飞行靠近请求的速度有多快，按每秒算：Minecraft 的每 tick 保留 0.91。飞行能滑行着停下而不是一下停死，靠的就是它 |
| **Flight Vertical Drag**（飞行竖直阻力） | 8 | 0–40 | 上下方向的同一个东西，故意更快：Minecraft 的每 tick 0.6。创造模式飞行的手感就差在这里 |

## Climbing Settings

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Climb Speed**（攀爬速度） | 3 | 0–20 | 在梯子、藤蔓或脚手架上的横向速度，格/秒：Minecraft 的值 |
| **Climb Lift**（攀爬上升） | 4 | 0–20 | 身体往可攀爬方块里推或按住 **Jump** 时，每 tick 设的向上速度。这不是它攀爬的速度：它是在移动之后才设的，所以下一次移动前会被扣掉一个 tick 的重力（1.6），4 时大约每秒爬 2.4 格。设成 1.6 或更低，往梯子里推就再也抬不起身体了 |
| **Climb Slide Speed**（攀爬滑落速度） | 3 | 0–20 | 身体沿可攀爬方块往下滑最快多快：Minecraft 的值，所以从多高的梯子上下来都安全 |

## Planar Constraint

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Lock To A Plane**（锁定到平面） | 关 | 把身体的移动限制在一个平面上：横版卷轴的走廊、绕着一个圈转的 boss、轨道。这一步里离开平面的部分会被去掉，被推出平面的身体（被推开、沿墙滑开、被传送）在下一步被拉回来 |
| **Plane Normal**（平面法线） | 0, 0, 1 | 哪个方向算「离开平面」，长度随意。零向量不指定任何平面，身体不受限制。默认值让身体沿 X 轴走 |
| **Plane Offset**（平面偏移） | 0 | 平面沿法线放在哪。用默认法线时，就是身体被固定在的世界 Z 坐标。这是世界空间，所以设了它的预制体会被固定在某个世界里的某个位置 |

要从脚本把身体锁一阵子，就用算好的数值排入一个 **Plane Constraint Modifier**（平面约束修饰器），见[修饰器](../moves/modifiers.md#plane-constraint-modifier)。

## 游戏运行时什么会改变这些数值

| 数值 | 修饰器和属性 | 效果和方块 |
| --- | --- | --- |
| **Walk Speed** | **Scaled Speed Modifier**（速度缩放修饰器）的 **Speed Scale**（速度缩放）、**Speed Cap Modifier**（速度上限修饰器）；身体的 `es:move_speed` 属性 | 迅捷和缓慢效果；脚下的灵魂沙和蜂蜜块（0.4），模组的减速方块按它自己的系数；灵魂疾行把灵魂沙的减速抵消回去 |
| **Acceleration**、**Braking** | **Scaled Speed Modifier** 的 **Acceleration Scale**（加速度缩放）；`es:move_speed` | 在地面上时，冰和其他滑的方块，包括模组的 |
| **Jump Speed** | **Scaled Speed Modifier** 的 **Jump Scale**（跳跃缩放）；身体的 `es:jump_height_scale` 属性 | Minecraft 的跳跃力度属性、跳跃提升，以及脚下的蜂蜜块（减半），见[跳多高](./stances-and-jumps.md#跳多高) |
| **Swim Speed** | **Speed Scale**、**Speed Cap Modifier** | 海豚的恩惠、深海探索者、在水下疾跑；在岩浆里是 **Lava Factor** |
| **Swim Up/Down Speed** | **Speed Scale** | 在岩浆里是 **Lava Factor** |
| **Flight Speed** | **Speed Scale**、**Speed Cap Modifier** | 不受迅捷效果影响 |
| **Flight Climb Speed** | **Speed Scale** | |
| **Climb Speed** | **Speed Scale**、**Speed Cap Modifier** | 不受迅捷效果影响 |
| **Turn Rate** | **Scaled Turn Modifier**（转向缩放修饰器），只在速率大于 0 时 | |
| **Air Control**、**Terminal Velocity**、**Sink Speed**、**Climb Lift**、**Climb Slide Speed**、几个姿态倍率 | 没有 | 缓降限制下落；飘浮代替重力往上抬 |
| Gliding 的几行 | 没有：它们在模式上 | |

除了 Gliding，脚下的方块会按它的速度系数让每个模式变慢：灵魂沙和蜂蜜块降到 0.4，模组的方块按它自己的系数。穿着灵魂疾行的靴子，灵魂沙的减速就没了。修饰器见[修饰器](../moves/modifiers.md)。`es:move_speed` 和 `es:jump_height_scale` 是身体的 **Ability System**（技能系统）的属性：技能章会讲。

## 改设置

| 在哪 | 改的是什么 |
| --- | --- |
| 预制体，在检视面板里 | 由它生成的每个身体，在每一端。通常的做法 |
| [变体](../../prefabs/nested-prefabs.md#变体) | 某一类身体的个别数值；其余的跟着父预制体 |
| 仿真的 **Runtime**（运行时）标签 | 只改那份运行中的副本。对玩家操控的身体，要在 **Server**（服务端）和 **This Client**（本客户端）上做同样的改动（**Runtime** 顶部的选择）：这样两端都按它走，不会有纠正。只改一端会让两端对不上，玩家就会被纠正。见[运行时](../../editor/simulation.md#运行时面板) |
| 预制体，仿真进行中 | 保存后，由它生成的一切会马上重建，见[运行中修改预制体](../../editor/simulation.md#运行中修改预制体) |
| 游戏中途 | 用修饰器：设置从不发送也从不回退，修饰器会 |
| 从 Java | `settings()`，见[设置和行](../java/movement.md#设置和行) |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/settings-live.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/settings-live.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/settings-live.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/settings-live.en.vtt" srclang="en" label="English">
</video>
<figcaption>仿真 <code>my_character</code>：在 <b>Runtime</b> 里先在 <b>Server</b> 副本上、再在 <b>This Client</b> 上把 <b>Acceleration</b> 从 55 改成 2，现在走路要两秒才起步。停下归 <b>Braking</b> 管，所以停得照样快。<b>Stop</b>（停止）会丢掉这个改动：预制体里还是 55。</figcaption>
</figure>

<!-- check: a change on one copy alone was not tried in game; the line above about corrections for it is from the code -->


## 常用设置

| 你想要 | 改 |
| --- | --- |
| 沉重的身体，起步和停下都慢 | **Acceleration** 15，**Braking** 10 |
| 跟手的操控，在空中和地面上一样能操控 | **Acceleration** 200，**Braking** 200，**Air Control** 1 |
| 一到空中就完全不能操控 | **Air Control** 0 |
| 走得更快、但疾跑不变快 | 调高 **Walk Speed**，相应调低 **Sprint Multiplier** |
| 在水里浮着的身体 | **Sink Speed** 0 |
| 永远爬不出水的身体 | **Out of Water Speed** 0 |
| 更快的创造模式飞行 | 调高 **Flight Speed**；想停得更干脆，**Flight Drag** 也调高 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 被减速的身体照样掉得一样快 | 减速不改重力，也不改 **Terminal Velocity**。在空中它只降低 **Air Control** 趋向的速度 |
| 身体永远不落地，或永远不出水 | **Ground Mode** 或 **Air Mode** 填了身体没有的模式 |
| 滑翔的数值不理会减速 | 它们是 Gliding 自己的几行；没有修饰器碰得到 |
| 在运行中的副本上改了设置，玩家开始抖 | 只改了一端。改预制体，或者用修饰器 |
