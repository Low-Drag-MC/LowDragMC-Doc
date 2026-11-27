# 跳跃和姿态

每个移动按键对 Character Movement 移动的身体做什么：跳跃和二段跳、潜行、匍匐、疾跑、创造模式飞行，以及在水里和梯子上的上下。每一项都讲：按键、设置、身体的碰撞箱怎么变，以及动画蓝图读什么。

这些按键是 **Set Movement Input**（设置移动输入）的字段，由脚本的 **Input Action**（输入动作）条目写入，见[脚本里的输入](../input/input-in-scripts.md)。[第一个角色](../first-character.md)里的 `my_character` 已经写了除 **Prone** 以外的所有按键。

| 按键 | `my_character` 的键 | 做什么 | 设置 | 碰撞箱 | 动画读的 |
| --- | --- | --- | --- | --- | --- |
| **Jump**（跳跃） | 空格 | 从地面起跳；在水里和飞行时上升；爬梯子；在空中张开鞘翅 | **Jump Speed**（跳跃向上速度）、**Handle Jump**（处理跳跃）、**Air Jumps**（空中跳跃次数） | 不变 | **Is Falling**（是否在下落）、**Is Airborne**（是否在空中） |
| **Crouch**（潜行） | Shift | 走得慢、更低；玩家的身体会在边缘停住 | **Sneak Multiplier**（潜行倍率） | 潜行那一行：1.5 高 | **Is Crouching**（是否在潜行） |
| **Prone**（匍匐） | 还没有：[例子](#例子：匍匐钻过一道缝)绑到 C | 爬行，更低；压过 **Crouch** | **Prone Speed Multiplier**（匍匐倍率） | 匍匐那一行：0.6 高 | **Has Gameplay Tag**（是否有 Gameplay 标签）`mover.stance.is_prone` |
| **Sprint**（疾跑） | Ctrl，或连按两次 W | 奔跑，按 Minecraft 的疾跑规则 | **Sprint Multiplier**（疾跑倍率）、**Flight Sprint Multiplier**（飞行疾跑倍率） | 不变 | **Is Sprinting**（是否在疾跑）、**Get Ground Speed**（获取地面速度） |
| **Descend**（下降） | Shift | 在水里和飞行时下降 | **Swim Up/Down Speed**（上浮/下潜速度）、**Flight Climb Speed**（飞行爬升速度） | | |
| **Toggle Flight**（切换飞行） | 连按两次空格 | 在游戏允许的地方打开或关闭飞行 | **Flight Settings**（飞行设置） | | **Is Flying**（是否在飞行） |

碰撞箱就是 **Body Shape**（身体形状）的那几行，见[身体形状](./body-shape.md)。读取见[读取移动](../../animation/animation-blueprint/event-graph.md#移动读取)；`es_player.glb` 每种都有片段（`jump_start`、`jump_air`、`jump_land`、`sneak_*`、`crawl_*`、`swim_*`、`climb_*`、`fly_*`、`glide`）。

## 跳跃

**Jump** 是按住的状态，不是一次按下：移动取的是它按下去的那一刻。落地时一直按着，不会再跳；松开再按才行（在 Minecraft 里，按住键每次落地都会再跳）。**Handle Jump** 开着、身体在地面上（它的模式带着 `mover.is_on_ground`）时，那一刻就是一次跳跃：

| | |
| --- | --- |
| 模式 | 进入 **Air Mode**（空中模式），也就是 Falling（下落） |
| 向上的速度 | 设成按 Minecraft 的方式缩放后的 **Jump Speed**（见[跳多高](#跳多高)），替换身体原来在这个方向上的速度，所以什么时候按，跳得都一样 |
| 水平速度 | 保留：助跑起跳会跳到别处去。离开的平台的速度会加上去。疾跑起跳还会沿身体面朝的方向多推每秒 4 格，和 Minecraft 一样，空中控制让它趋向疾跑的速度而不是行走的速度。跳得比 Minecraft 远，见[跳多远](#跳多远) |
| 第一个 tick | 重力还不往下拉，和 Minecraft 一样：所以 8.4 能跳上一格高的台阶 |
| 另外 | 对玩家，跳跃会消耗饱食度（疾跑起跳更多），并计入「跳跃次数」统计。其他模组会把它当作普通的跳跃 |

### 跳多高

在正常重力下，按移动的方式一个 tick 一个 tick 地算：

| **Jump Speed** | 大约升高 | 能跳上 |
| --- | --- | --- |
| 6 | 0.72 格 | 一个台阶（半砖高） |
| 8.4（默认） | 1.32 格 | 一格 |
| 10 | 1.82 格 | 一格半 |
| 11 | 2.17 格 | 两格 |
| 12 | 2.56 格 | 两格半 |


高度大致和速度的平方成正比：高度翻倍大约要 1.4 倍的速度。

游戏运行时还有什么会改变它：

| 来源 | 对身体离地速度的影响 |
| --- | --- |
| **Scaled Speed Modifier**（速度缩放修饰器）的 **Jump Scale**（跳跃缩放）、身体的 `es:jump_height_scale` 属性 | 缩放跳跃 |
| Minecraft 的跳跃力度属性 | 乘以这个属性相对它基础值的比例 |
| 起跳的方块 | 蜂蜜块减半；模组的方块按它自己的跳跃系数 |
| 跳跃提升 | 每级加每秒 2 格：跳跃提升 I 的离地速度是 10.4，在上表 10 和 11 两行之间 |

二段跳在空中的那几跳，保持起始那一跳的速度。AI 导航规划攀爬时用的是同一种跳跃，包括跳跃提升，但不算它此刻脚下的方块。

### 跳多远

在空中，身体会继续趋向它行走或疾跑的速度，所以它跳得比 Minecraft 玩家远。默认设置下，在平地上：

| 跳跃 | 带着身体走多远 | 在 Minecraft 里 |
| --- | --- | --- |
| 行走起跳 | 2.59 格 | 2.04 |
| 疾跑起跳 | 4.00 格 | 3.63 |
| 连续疾跑起跳 | 每次 4.00 | 逐渐增加到 4.28 |
| 从 3 格高的平台边缘走下去 | 向外 2.16 格 | 1.49 |

### 二段跳

把 Character Movement 上的 **Air Jumps** 设成 1。然后：

| | |
| --- | --- |
| 从地面 | 第一次按照常起跳 |
| 在空中 | 下一次按以 **Jump Speed** 再跳一次，替换掉下落。在第一跳的最高点按，两跳加起来大约升高 2.6 格 |
| 从边缘走下去 | 空中的那一跳也能用 |
| 跳完了 | 按了什么也不做，直到身体重新站稳；除非它穿着鞘翅：那么用完最后一跳之后再按就会张开鞘翅，开始滑翔，见 [Gliding](./modes.md#gliding) |
| 更大的数 | 2 是三段跳，最多 8 |

它需要 **Handle Jump** 开着。两端都从同一个请求做出这些跳跃，所以玩家的二段跳是预测的，没有延迟。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/double-jump.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/double-jump.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/double-jump.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/double-jump.en.vtt" srclang="en" label="English">
</video>
<figcaption><b>Air Jumps</b> 为 1：跳一次够不着两格高的平台，在最高点再按一次就上去了；从平台另一边走下去，空中的那一跳还能用。</figcaption>
</figure>

### Jump 做别的事的时候

| 身体在 | **Jump** |
| --- | --- |
| 游泳 | 按住时以 **Swim Up/Down Speed** 上浮。不会跳：身体不在地面上，站在水底也不算 |
| 飞行 | 按住时以 **Flight Climb Speed** 上升 |
| 攀爬 | 按住时往上爬，和往梯子里推一样 |
| 在空中，穿着鞘翅，没有空中跳跃次数了 | 张开鞘翅：身体开始滑翔，见 [Gliding](./modes.md#gliding) |
| 在空中，没有跳跃次数了 | 什么也不做 |

**Handle Jump** 关着时这些照样有效；只有跳跃本身停了，而且因为没有空中跳跃可用，在空中一按就马上张开鞘翅。跳跃是蒙太奇或它自己的技能的身体，就把 **Handle Jump** 关掉。

## 潜行

| | |
| --- | --- |
| 速度 | **Walk Speed**（行走速度）× **Sneak Multiplier**：每秒 1.3 格 |
| 碰撞箱 | **Body Shape** 的潜行那一行：1.5 高，眼睛在 1.27。摄像机跟着眼睛一起降下来 |
| 在天花板下 | 没有站起来的空间时松开 **Crouch**，身体会一直潜行到有空间为止：潜行的碰撞箱、潜行的速度、**Is Crouching** 为真，和 Minecraft 里的玩家一样。见[在天花板下松开](#在天花板下松开) |
| 在边缘 | 玩家的身体潜行时不会从边缘走下去，和 Minecraft 一样。其他身体会 |
| 在梯子或藤蔓上 | 让身体停住。在脚手架上则让身体往下走 |
| 在空中 | 仍然是潜行：这是一个姿势，和地面无关 |
| 飞行时 | 从不：身体飞行时忽略 **Crouch** |
| 疾跑 | 继续：潜行不会结束疾跑，两者相乘。潜行时不能开始疾跑 |

Minecraft 自己的标志也跟着变：每个玩家都看到这个身体在潜行，读取潜行状态的东西（名牌、脚手架）也会知道。

## 匍匐

**Prone** 让身体趴下：比潜行更慢、更低，两个都按着时它压过 **Crouch**。

| | |
| --- | --- |
| 速度 | **Walk Speed** × **Prone Speed Multiplier**：每秒 0.65 格 |
| 碰撞箱 | **Body Shape** 的匍匐那一行：0.6 高，眼睛在 0.4。能钻过一格高的缝 |
| 姿势 | Minecraft 的游泳姿势，在水外就是爬行 |
| 疾跑 | 匍匐时不能开始；已经在跑的继续跑 |
| 飞行时 | 从不：身体飞行时忽略 **Prone** |
| 动画 | 没有现成的节点：用 **Has Gameplay Tag** `mover.stance.is_prone`。用 **Vanilla Player**（原版玩家）Java 更新时，匍匐的身体处在它的 **Crawl**（爬行）状态（`Base` 9），见 [Java 更新](../../animation/animation-blueprint/java-updates.md#vanilla-player) |

**Default Controls**（默认操作）没有给它绑任何键。自己加一个：

### 例子：匍匐钻过一道缝

1. **动作和按键。** 动作 `my_prone`（0.3 秒的 **Hold**（按住），这样轻按 C 什么也不做，按住才让身体一直趴着）在[输入动作](../input/input-actions.md#例子：my-prone-和-my-dash)里做好，在[你自己的按键](../input/input-contexts.md#你自己的按键)里的上下文 `my_keys` 中绑到 C。
2. **脚本。** 在 `my_controls` 里，给 `my_prone` 加一个 **Input Action** 条目：**Triggered**（已触发）→ 勾上 **Prone** 的 **Set Movement Input**，它随后显示为 **Set Movement Input (Character Input: Prone)**。
3. **碰撞箱。** 不用做什么：**Body Shape** 的匍匐那一行默认就是 0.6 高，见[身体形状](./body-shape.md)。
4. **动画。** `es_player.glb` 有 `crawl_*` 片段（`crawl_idle`、`crawl_forward`、`crawl_left`、`crawl_right`、`crawl_backward`）。在 **Has Gameplay Tag** `mover.stance.is_prone` 时切换到它们，见[读取移动](../../animation/animation-blueprint/event-graph.md#移动读取)。

保存，用 **Play as Player**（作为玩家玩），在展示场地上那道一格高的缝前按住 C。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/prone.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/prone.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/prone.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/prone.en.vtt" srclang="en" label="English">
</video>
<figcaption>用 <b>F3 + B</b> 显示碰撞箱：按住 C，碰撞箱降到 0.6，身体从一格高的横梁下爬过去；在横梁下松开 C，它会继续爬，直到从另一边出来。</figcaption>
</figure>

### 在天花板下松开

按键松开时，如果没有站起来的空间，身体会取放得下的最大姿态，就像 Minecraft 里的玩家在矮隧道里会一直爬着。碰撞箱、速度和标签一起变：

| 松开 | 上方空间 | 身体 |
| --- | --- | --- |
| **Prone** 或 **Crouch** | 够站起来 | 站起来 |
| **Prone** | 比站立的碰撞箱小，但够潜行的碰撞箱 | 潜行：潜行的碰撞箱和速度，**Is Crouching** 为真 |
| **Prone** | 比潜行的碰撞箱小 | 继续匍匐：匍匐的碰撞箱、爬行的速度、`mover.stance.is_prone` |
| **Crouch** | 比站立的碰撞箱小 | 继续潜行 |

碰撞箱就是 **Body Shape** 的那几行（没有 Body Shape 的身体，用 Minecraft 自己每种姿势的碰撞箱）。空间是在移动内部检查的，所以玩家的游戏和服务端结果一致。<!-- check: seen in game since the fix: let go of Prone under a one-block beam, the body keeps crawling and the prone tag; let go under a 1.5-high ceiling, it crouches -->

## 疾跑

**Sprint** 照 Minecraft 的疾跑规则：它是一种开始之后就保持着的状态，不是按住的键。

| 开始 | |
| --- | --- |
| 按住 **Sprint** | 正在往前推（至少推到满推的大部分），不在潜行或匍匐，不在使用物品，没有失明，不在滑翔，并且吃饱了（饱食度高于 6，或者允许飞行）。在水里只有完全没入水下时才行 |
| 连按两次前进 | 在地面上或水下，6 个 tick 内松开前进再按一次，来自人手按的键 |

| 结束 | 不会结束 |
| --- | --- |
| 不再往前推 | 松开 **Sprint** |
| 饱食度降到 6 或更低 | 潜行，或者趴下 |
| 迎头撞上墙（沿着墙擦过去不会） | 跳跃 |
| 涉水：在水里但没在水下，游泳时除外 | |
| 游泳时离开水 | |
| 疾跑中攻击，和 Minecraft 一样 | |

| 处在 | 速度 |
| --- | --- |
| 行走 | **Walk Speed** × **Sprint Multiplier**：每秒 5.6 格 |
| 飞行 | **Flight Speed**（飞行速度）× **Flight Sprint Multiplier**：21.8 |
| 水下 | 大约两倍 **Swim Speed**（游泳速度），和 Minecraft 的快速游泳一样 |

**Is Sprinting** 只在身体同时被要求移动时才为真：站着不动按住键不算疾跑。**Run Particles**（奔跑粒子）按身体实际移动得多快扬起尘土，见 [Run Particles](./component.md#run-particles-和-run-particle-speed)。这些规则和 Minecraft 移动的身体比有什么不同，见[原版移动还是 ES 移动](../vanilla-and-es-movement.md)。

## 飞行

**Toggle Flight** 打开或关闭创造模式飞行。每按一次切换一次，不管按多久，而且只在游戏允许飞行的地方有效：创造模式，或任何其他能让玩家飞的东西。在生存模式下身体不会飞，在那里连按两次也不会攒着：切到创造模式后，要再请求一次才会起飞。在半空中被拿走飞行权限，飞行就结束。

| | |
| --- | --- |
| 向上 | 按住 **Jump**，速度是 **Flight Climb Speed** |
| 向下 | 按住 **Descend**，同样的速度 |
| 水平 | 趋向 **Flight Speed**，疾跑时是两倍 |
| 滑行 | **Flight Drag**（飞行阻力）和 **Flight Vertical Drag**（飞行竖直阻力）：它会慢慢减速停下，而不是一下停死 |
| 结束 | 落地、再按一次 **Toggle Flight**，或者游戏不再允许飞行 |

对 ES 移动的身体，Minecraft 自己的双击跳跃键、以及它的上飞和下飞键都是关掉的：不写 **Toggle Flight**、**Jump** 和 **Descend** 的脚本就飞不起来。`my_character` 三个都写了；**Default Controls** 把 **Toggle Flight** 放在连按两次空格上。

被游戏放进 Flying（飞行）的身体（**Queue Next Mode**（排入下一个模式）、**Starting Mode**（起始模式）），不需要权限也不需要切换就能飞，直到有东西要求换成别的模式。见 [Flying](./modes.md#flying)。

::: info Shift 既是 Crouch 也是 Descend
`my_character` 用同一个键写 **Crouch** 和 **Descend**。飞行时只有 **Descend** 算数：飞着的身体从不潜行。在水里两个都算，和 Minecraft 一样：按着 Shift 踩水的身体会下沉，同时也在潜行。动画应该先问模式（**Is Swimming**（是否在游泳）、**Is Flying**），再问姿态。
:::

## 在水里上下

| 按住 | 在水里 |
| --- | --- |
| **Jump** | 以 **Swim Up/Down Speed**（每秒 2 格）上浮 |
| **Descend** | 以同样的速度下潜 |
| 都不按 | 以 **Sink Speed**（下沉速度，0.6）慢慢下沉 |
| 朝岸边推 | 靠近水面、上方有空间时，身体以 **Out of Water Speed**（出水速度）被抬出水 |

不写 **Jump** 和 **Descend** 的身体没法往上游：它会沉下去。

### 平躺游泳

在 **Swimming**（游泳）模式里，身体保持直立，涉水或踩水，用站立时的碰撞箱。只有划水时它才平躺下来，和玩家一样：

| | |
| --- | --- |
| 开始 | 头在水下时疾跑 |
| 保持 | 只要疾跑还在继续、身体还在水里，在水面上也是 |
| 结束 | 疾跑结束，或者身体离开水。在岩浆里从不，飞行时从不 |
| 碰撞箱和姿势 | `mover.stance.is_swimming` 对应的 **Body Shape** 那一行：默认 0.6 高。Minecraft 的游泳姿势和游泳标志也跟着变 |
| 动画 | **Has Gameplay Tag** `mover.stance.is_swimming`（显示为 **Swimming Stroke**（游泳姿态））。**Is Swimming** 说的是模式：涉水时也为真 |

从陆地上带进来的疾跑不会变成划水：涉水会在水面上结束它。

## 在梯子上

| 做 | 在梯子或藤蔓上 |
| --- | --- |
| 往里推，或按住 **Jump** | 往上爬，默认值下大约每秒 2.4 格 |
| 按住 **Crouch** | 抓住不动：不会下滑。在脚手架上则往下走 |
| 什么也不做 | 往下滑，不会快过 **Climb Slide Speed**（攀爬滑落速度） |
| 走出它的方块 | 松手，进入空中模式 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体从不跳 | **Handle Jump** 关着、**Jump Speed** 是 0、脚本没写 **Jump**，或者 Walking 的 **Gameplay Tags**（Gameplay 标签）丢了 `mover.is_on_ground` |
| 跳不上一格 | **Jump Speed** 低于大约 8、有 **Jump Scale** 很低的 **Scaled Speed Modifier**，或者身体是从蜂蜜块上起跳的 |
| 身体直立着游泳 | 它在涉水或踩水：只有头在水下疾跑时才平躺，见[平躺游泳](#平躺游泳) |
| 没有二段跳 | **Air Jumps** 是 0，或者 **Handle Jump** 关着 |
| 身体不往上游 | 脚本在水里既没写 **Jump** 也没写 **Descend** |
| 创造模式下不能飞 | 脚本没写 **Toggle Flight** |
| 疾跑开始不了 | 在潜行或匍匐、在使用物品、饿了、失明、在滑翔，或者往前推得不够 |
| 匍匐对碰撞箱没作用 | 没有 `mover.stance.is_prone` 对应的 **Body Shape** 行，或者列表里排在它上面、身体也带着的另一行 |
| 潜行的生物从边缘走下去了 | 边缘停住只对玩家的身体有效 |
