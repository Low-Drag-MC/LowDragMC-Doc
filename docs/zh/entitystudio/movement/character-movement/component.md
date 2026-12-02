# Character Movement 组件

**Character Movement**（角色移动）放在预制体的某个对象上，通常是根对象，移动穿着这个预制体的身体。这一页讲怎么添加它、它的检视面板怎么排布，以及组件本身的每一行。这些行下面的设置分组和模式分组各有自己的页面。

## 添加

选中对象，然后 **Add Component**（添加组件）→ **Movement**（移动）→ **Character Movement**。

| | |
| --- | --- |
| 每个对象一个 | 编辑器不让你在同一个对象上加第二个 |
| 每个身体一个 | 身体由它穿着的、开着 **Moves the Body**（驱动实体移动）的预制体上找到的第一个开着的移动组件来移动。给一个身体一个就够了 |
| 接管 | 它在以 **Replace**、**Moves Only** 或 **Logic** 穿着的预制体上运行时，Minecraft 自己对这个身体的移动是关掉的。以 **Skin** 或 **Additive** 穿着时，它只读取身体，见[怎么穿](../../prefabs/in-the-world.md#怎么穿) |
| 关掉时 | 它标题栏上的开关会把身体交还给 Minecraft；不会让它冻在原地 |
| 由谁操控 | 同一个预制体上的 **Player Input**（玩家输入）、**AI Controller**（AI 控制器）或 **Walk Forward**（向前行走）。只有它自己时，身体会下落、能被推动，但哪也不去 |
| Body Shape | 它所在对象或下面的 **Body Shape**（身体形状）决定它移动的碰撞箱，每种姿态一个，见[身体形状](./body-shape.md) |

它的数值一开始和原版玩家一样：每秒走 4.317 格，跳跃离地速度 8.4，疾跑是行走的 1.3 倍。

## 检视面板

<figure>
<img src="/assets/entitystudio/movement/character-movement-rows.webp" alt="检视面板里 Character Movement 组件自己的几行，都是默认值">
<figcaption>组件自己的几行，从 <b>Starting Mode</b> 到 <b>Run Particle Speed</b>，都是默认值。</figcaption>
</figure>

检视面板从上到下分四部分：

| # | 部分 | 放着 | 折叠 |
| --- | --- | --- | --- |
| 1 | 组件自己的几行 | 从 **Starting Mode**（起始模式）到 **Run Particle Speed**（奔跑粒子速度），见[下文](#每一行) | |
| 2 | 每个设置包一个分组 | **Planar Constraint**（平面约束）、**Character Movement Settings**（角色移动设置）、**Stance Settings**（姿态设置）、**Falling Settings**（下落设置）、**Swimming Settings**（游泳设置）、**Climbing Settings**（攀爬设置）、**Flight Settings**（飞行设置），按这个顺序：先是组件自己的，然后按第一个读取它的模式出现的顺序排。见[设置](./settings.md) | 展开 |
| 3 | 每个模式一个分组 | **Walking**（行走）、**Falling**（下落）、**Swimming**（游泳）、**Climbing**（攀爬）、**Flying**（飞行）、**Gliding**（滑翔）。每个都有 **Gameplay Tags**（Gameplay 标签）；**Walking** 多一个 **Turn Generator**（转向生成器），**Gliding** 有五个自己的数值。见[移动模式](./modes.md) | 展开 |
| 4 | **Transitions**（过渡） | 每个模式上的每条过渡一个分组，标题写着两者，比如 **Walking > Leave Ground**（离开地面），每个都有 **Allow Mode Reentry**（允许重新进入模式）和 **First Sub Step Only**（仅第一个子步）。见[过渡](./modes.md#过渡) | 折叠，里面的每条过渡也折叠 |

模组用别的模式拼出来的移动组件，只显示它有的设置包和模式：没有游泳的就没有 **Swimming Settings** 分组。

每一行都随预制体保存。[变体](../../prefabs/nested-prefabs.md#变体)可以只覆盖一个数值，其余的继续跟着父预制体。
<!-- check: verify that a variant of my_first_entity overriding one setting (Walk Speed) keeps the others following the parent -->

## 每一行

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Starting Mode** | **(none)**（无） | 一个模式 | 新身体开始时所在的模式，一直待到有东西改变它为止。**(none)**，或者身体没有的模式，就用移动组件自己的：Character Movement 是 Falling，这样第一个 tick 就会找到地面 |
| **Event Scheduling Min Delay**（事件调度最小延迟） | 0.3 | 0–5 秒 | 计划好的即时移动效果或分层移动要往后放多远，好让预测这个身体的玩家在它发生前就知道，两端在同一个 tick 运行它。向上取整到整 tick，至少一个 |
| **Up Blend Time**（上方向混合时间） | 0.5 | 0–5 秒 | 上方向改变要花多久画完，指转四分之一圈或更多时；转得更少就按比例花更少的时间。只影响画面：在模拟里，身体在改变到达的那个 tick 就已经转过去了 |
| **Pushed By The World**（可被世界推动） | 开 | | 击退、爆炸、烟花、水流、气泡柱和其他实体能不能推动身体 |
| **Supports Based Movement**（支持基座移动） | 开 | | 世界 tick 完之后，身体要不要再被带一次，好跟上在这个 tick 里更晚才移动的平台 |
| **Rigid Bodies**（和刚体的关系） | **Walls (default)** | **Walls (default)**（刚体是墙，默认）、**Pushes (as a vanilla entity)**（用身体形状推，像原版实体）、**Physics backend (a rigid body)**（物理后端，身体是刚体） | 对世界里的刚体来说，身体是什么：刚体像墙一样挡住它；它用自己的碰撞箱推开刚体；或者它本身就是一个刚体。见[刚体](./rigid-bodies.md) |
| **Handle Jump**（处理跳跃） | 开 | | **Jump**（跳跃）按下、身体站在地面上时就跳 |
| **Air Jumps**（空中跳跃次数） | 0 | 0–8 | 身体重新站稳之前能在空中跳几次。1 就是二段跳。只在 **Handle Jump** 开着时才读 |
| **Run Particles**（奔跑粒子） | 开 | | 奔跑时脚下要不要扬起 Minecraft 的尘土 |
| **Run Particle Speed** | 0.9 | 0–2 | 身体要多快才扬起尘土，按它疾跑速度的比例算（**Walk Speed**（行走速度）× **Sprint Multiplier**（疾跑倍率），算上此刻让身体变慢或变快的一切） |

### Starting Mode

下拉列表，按名字列出游戏里各个移动组件拥有的每种模式；输入文字可以按名字或 id 搜索。鼠标悬停在一个模式上，能看到它的 id 以及哪些移动组件用到它。输入一个不在列表里的 `namespace:path` 也会作为选项出现，用于模组在游戏运行时加的模式。

| 选 | 用于 |
| --- | --- |
| **(none)** | 任何有腿的东西：它从下落开始，第一个 tick 就落地 |
| **Flying** | 一直在飞的身体：幽灵、无人机。由游戏让它从这里开始时，它不需要创造模式的飞行权限也一直飞着，就算停在地板上也是，直到有东西要求换成别的模式（比如 [Queue Next Mode](../moves/instant-effects.md#queue-next-mode)） |
| **Swimming** | 一开始就在水里的鱼。它和别的游泳的身体一样离开水，见 [Swimming](./modes.md#swimming) |

只有新身体会读它。改了它，已经开始的身体不会变。

### Event Scheduling Min Delay

**Schedule Instant Movement Effect**（计划即时移动效果）和 **Schedule Instant Movement Effect As Authority**（以权威端计划即时移动效果）会读它，见[即时移动效果](../moves/instant-effects.md)；**Radial Force**（径向力）组件也会读它。

| 值 | 效果 |
| --- | --- |
| 比到你的玩家的往返时间长 | 玩家的游戏在效果的那个 tick 之前就知道了：没有重放，没有纠正。等的时间更长 |
| 更短 | 它开始得更早；晚知道的玩家用一次重放把它补进去，照样没有纠正 |

### Pushed By The World

身体被推多远不在这里设：Minecraft 的击退抗性属性在推力到达之前就把它缩放了。这一行只说推力能不能到达。

| 关掉，用于 | 因为 |
| --- | --- |
| 升降台、过场动画的装置 | 它必须正好在脚本放它的地方 |
| 自己决定站在哪的 boss | 玩家的箭和爆炸不能把它推来推去 |

::: warning 关掉也会挡住烟花
烟花火箭的加速是以推力的形式作用到身体上的。**Pushed By The World** 关着的身体，没法用火箭给滑翔加速。
:::

### Supports Based Movement

开着时，站在这个 tick 里比它更晚移动的东西（刚体、更晚 tick 的实体）上的身体，会在世界 tick 完之后再被带一次，脚本会收到 **On Based Movement Applied**（基座移动应用时）。关着时，它会比这样的平台落后一个 tick，这个事件也永远不来；每个 tick 开始时的那次带动照样发生。只有一大群从不站在会动的东西上的身体才关掉它。见[平台、重力和上方向](./platforms-and-gravity.md)。

### Handle Jump 和 Air Jumps

| **Handle Jump** | **Air Jumps** | 按 **Jump** |
| --- | --- | --- |
| 开 | 0 | 从地面起跳。在空中什么也不做 |
| 开 | 1 或更多 | 从地面起跳，然后在空中还能再跳这么多次。从边缘走下去时，这些次数全都还在 |
| 关 | 任意 | 永远不跳。**Jump** 照样能往上游、往上飞、爬梯子 |

跳跃由别的东西决定的身体，就把 **Handle Jump** 关掉：播放蒙太奇的脚本、技能。**Air Jumps** 只在它开着时才有用。见[跳跃和姿态](./stances-and-jumps.md)。

### Run Particles 和 Run Particle Speed

尘土看的是身体实际移动得多快，而不是疾跑键。默认值下，这条线是 0.9 × 4.317 × 1.3，大约每秒 5.05 格：疾跑（5.6）会扬起尘土，行走（4.3）不会，被冲刺带着走的身体也会扬起尘土。顶着墙，或者在一个把身体固定住的移动里，就没有尘土。Minecraft 自己的条件仍然有效：在水或岩浆里、潜行时、死了之后都没有。

这条线跟着身体此刻能跑出的疾跑速度走，算上它正在生效的修饰器、它的速度类效果和它脚下的方块：有迅捷效果的身体行走时不扬尘土，被修饰器减速的身体以变慢后的速度疾跑时照样扬尘土。

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体完全不动 | 没有东西操控它（没有带脚本的 **Player Input**，也没有 AI），或者预制体以 **Skin** 穿着，或者组件被关掉了 |
| 它像在 Minecraft 里那样移动，不按这些数值 | 预制体穿着时没有 **Moves the Body**：Character Movement 只读取身体 |
| 二段跳从来不发生 | **Handle Jump** 关着，或者 **Air Jumps** 是 0 |
| 鞘翅滑翔用火箭加不了速 | **Pushed By The World** 关着 |
| 设成从飞行开始的身体落地走起来了 | **Starting Mode** 是在它开始之后才改的；只有新身体会读它 |

## 下一步

- [移动模式](./modes.md)：这些行下面的分组。
- [设置](./settings.md)：设置分组里的每个数值。
