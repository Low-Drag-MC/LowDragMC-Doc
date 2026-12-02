# 平台、重力和上方向

带 **Character Movement**（角色移动）的身体会跟着它站着的东西走（船、矿车、会动的刚体），什么都不用设置。它的重力和上方向可以从脚本改，身体在墙上走就是这样做的。这一页讲这两件事：什么算平台、平台对身体做什么，重力从哪来，以及身体的上方向转过去时有什么变化。

## 平台

### 什么算平台

| 平台 | 例子 | 说明 |
| --- | --- | --- |
| 能被碰撞的实体 | 船、矿车、潜影贝 | 大多数生物不算：它们不能被碰撞。Minecraft 自己什么也不带（站在船上的玩家，船会从他脚下滑走）；ES 会带 |
| 刚体 | 预制体里的箱子、升降台或甲板：带碰撞体的 **Rigid Body**（刚体） | 预制体根对象上的刚体属于服务端，在每个玩家的游戏里都一样。预制体其他任何对象上的刚体是那个实体的一个部件：**Get Movement Base Part**（获取移动基座部件）能区分这些部件 |

只有站在东西上的身体才会找平台，沿着身体自己的下方向找：在墙上的身体站在墙上的东西上。

### 平台做什么

| 什么时候 | 身体 |
| --- | --- |
| 站在上面 | 被带着走，带动时会扫掠，所以墙能挡住带动。它自己的行走叠加在上面。对 Minecraft 来说它一直站在地面上，带动也不算走路：没有脚步声、没有视角晃动，站在航行的船上不动的身体画出来就是站着的：动画蓝图的 **Vanilla Player**（原版玩家）更新把它当作站着，Minecraft 自己的模型也不会原地走 |
| 平台转动 | 身体的朝向跟着转，除非开了 **Ignore Base Rotation**（忽略基座旋转），最后推的那个方向（**Finish Turns**（完成转向））也跟着转。它的惯性不转：跑过一块正在转的甲板的身体，会继续朝原来的方向跑 |
| 走下去或跳下去 | 保留平台在它站的地方的速度，包括转动平台的甩动 |
| 离开平台到了空中 | 不再被带着走，但下落时仍然相对平台来衡量，最远到离开处 16 格：在移动的甲板上跳起来再落回甲板，不会被纠正 |
| 平台在身体的 tick 之后才移动（刚体、更晚 tick 的实体） | 世界 tick 完之后再被带一次，除非 **Supports Based Movement**（支持基座移动）关着 |

**Rigid Bodies**（和刚体的关系）设成 **Physics backend (a rigid body)**（物理后端，身体是刚体）时，改由物理带着身体走，对下面这些节点来说它没有自己的平台，见[刚体](./rigid-bodies.md)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/moving-platform.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/moving-platform.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/moving-platform.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/moving-platform.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_character</code> 站在一艘沿水道移动的船上：跟着它走，在拐弯处跟着它转，跳向岸边时在空中仍然跟着它的速度。</figcaption>
</figure>

### 设置

| 设置 | 在哪 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Supports Based Movement** | **Character Movement** | 开 | 世界 tick 完之后再带一次身体。关着时，在身体自己的 tick 之后才移动的平台会让身体落后它一个 tick，**On Based Movement Applied**（基座移动应用时）也永远不会触发；每个 tick 开始时的那次带动照样发生。关掉适合一大群从不站在会动的东西上的身体 |
| **Ignore Base Rotation** | **Character Movement Settings**（角色移动设置） | 关 | 开：转动的平台不动身体的朝向（身体照样被带着绕圈）。用于朝向归别的东西管的身体：一直看着玩家的 boss、炮塔 |
| **Base Relative Movement**（相对基座移动） | **Player Input**（玩家输入） | 开 | 让身体被要求去的方向相对平台而不是相对世界。请求之后还会被重新计算，在服务端和每次重放里；相对平台的话，那时的意思不变。关着时，中间转过的平台会把「往那边走」带偏一个角度 |
| **Can Character Step Up On**（可被迈上） | **Body Shape**（身体形状） | **No** | 别的身体能不能迈上这个身体的各部分，见[身体形状](./body-shape.md) |

### 例子：站在船上

`my_character` 什么都不用加。把一艘船放在流动的水上，站到船上，让它漂：身体跟着它走，在拐弯处跟着它转。往侧面跳下去，身体会以船的速度继续飞出去。

<!-- check: carrying, turning and the jump off were seen in game with a boat moved along a still channel (a boat drifting on flowing water was not tried) -->


### 在脚本里

| 节点 | 给出什么 |
| --- | --- |
| **Get Movement Base**（获取移动基座） | 身体站在什么上、被什么带着走。在普通地面上和在空中时没有：从平台跳下后，落地前都没有 |
| **Get Movement Base Part** | 它的哪个部件：−1 表示整体，或者没有平台 |
| **Get Movement Base Velocity At Body**（获取身体处的移动基座速度） | 平台在身体站的地方移动得多快，包括它的转动：跳下去时带走的就是这个 |
| **Get World Velocity**（获取世界速度） | 身体自己的速度加上平台的速度：在移动的甲板上射击、要给目标留提前量时就按这个瞄。**Get Velocity**（获取速度）不算平台 |
| **Is A Dynamic Base**（是否为动态基座）、**Is Base Simulating Physics**（基座是否在模拟物理） | 平台能不能动（这里的每个平台都能），以及是不是由物理移动它 |
| **Get Movement Base Transform**（获取移动基座变换） | 平台在哪、转成什么样 |
| **Get Movement Base Velocity**（获取移动基座速度）、**Get Movement Base Velocity At Point**（获取移动基座某点的速度） | 平台在它自己的原点、或者在它上面某个世界坐标点移动得多快 |
| **Get Movement Base Entity**（获取移动基座实体）、**Get Movement Base Kind**（获取移动基座种类） | 平台是哪个实体（刚体没有），以及它的种类：`es:entity` 或 `minebox3d:body` |
| **Transform Based Location To World**（基座位置转世界）、**Transform World Location To Based**（世界位置转基座），以及 **Direction** 和 **Rotator** 的同样节点 | 把位置、方向和旋转换算到平台上，再换算回来 |

**Get Movement Base Velocity At Body** 是移动组件自己的，取身体站的那个点。**Get Movement Base Velocity** 有基座引脚，给的是平台在它原点的速度。

要让什么东西和身体骑着的东西保持同步，用 **On Based Movement Applied** 事件，见[标签和事件](../moves/tags-and-events.md#on-based-movement-applied)。

## 重力

### 从哪来

| 来源 | 对身体的效果 |
| --- | --- |
| Minecraft 的 **Gravity**（重力）属性 | 世界对活体的拉力：0.08，也就是玩家的值，等于 32 格/秒² |
| Minecraft 的 NoGravity | 没有拉力 |
| **Slow Falling**（缓降） | 限制下落速度，在覆盖下也照样限制 |
| **Levitation**（飘浮） | 通过同名的过渡把身体抬起来，见[移动模式](./modes.md) |
| 脚本的覆盖 | 完全替换世界的拉力，包括方向：**Gravity** 属性和 NoGravity 都不再算数。零是合法的覆盖：没有重力 |

没有重力区域或重力体积：身体的重力只在脚本（或 Java）改它时才会变。

::: info `/es gravity` 就是 Minecraft 的 NoGravity
`/es gravity false` 给 256 格内最近的、用 `/es spawn`（不是 `/es spawn alive`）放出来的实体打开 Minecraft 的 NoGravity；`true` 再把它关掉。它不设覆盖，对玩家也不起作用。
:::

### 改变重力

节点见[即时移动效果](../moves/instant-effects.md#重力和上方向)：

| 要 | 用 | 在 |
| --- | --- | --- |
| 让玩家的身体转过去，在服务端和他的游戏里一样 | **Schedule Instant Movement Effect As Authority**（以权威端计划即时移动效果），配 **Set Gravity Effect**（设置重力效果）或 **Set Up Direction Effect**（设置上方向效果） | 服务端。它在服务端那个 tick 之后 **Event Scheduling Min Delay**（事件调度最小延迟，0.3 秒）生效，两端在同一个 tick，没有纠正 |
| 改一个只由服务端移动的身体（生物） | **Set Gravity Override**（设置重力覆盖）/ **Set Up Direction Override**（设置上方向覆盖） | 服务端，下一个 tick |
| 读取 | **Get Gravity Acceleration**（获取重力加速度）、**Get Up Direction**（获取上方向） | 哪里都行 |

这两个效果一开始覆盖都是关的：勾上 **Override Gravity**（覆盖重力）或 **Override Up Direction**（覆盖上方向），见 [Set Gravity Effect](../moves/instant-effects.md#set-gravity-effect)。

## 上方向

身体的上方向依次是：它的上方向覆盖；没有的话，就是覆盖的重力的反方向；再没有，就是世界的上方向。所以转动重力会带着身体一起转，上方向覆盖则用于上方向应该和拉力不一致的身体。

::: warning 只有沿身体下方向的那部分重力会拉它
只用 **Set Up Direction Effect** 转过去、上方向指向侧面的身体，重力仍然是世界的，竖直向下，没有一点落在它新的下方向上：它不会落到新的地面上。要让身体站在墙上，就把它的**重力**转向墙；上方向会跟着变。
:::

<!-- check: verify in game that an up override of (1, 0, 0) with the world's gravity leaves the body without a pull toward the wall (MoveEnv.resolveGravity takes only the gravity along -up) -->

### 什么会跟着转

| | |
| --- | --- |
| 碰撞箱 | 沿着上方向立着：脚在墙上，头朝外。转过去后，它会被放到放得下的地方，就像 Minecraft 在姿势改变大小时把身体从方块里推出来：从墙上站起来，身体会落在墙边，而不是一半卡在墙里 |
| 行走、跳跃、迈台阶 | 在身体自己的坐标系里：在墙上往前就是沿着墙往前，跳跃是离开墙 |
| 眼睛和视线 | 沿着身体的上方向：在墙上往「上」看，就是看向离开墙的方向 |
| 画面 | 转四分之一圈或更多时，在 **Up Blend Time**（上方向混合时间，在 **Character Movement** 上，默认 0.5 秒，0 到 5）里平滑地翻过去，转得更少就按比例用更少的时间。只影响画面：移动在改变到达的那个 tick 就已经转过去了 |
| 摄像机 | 和身体一起翻过去，走最短的路线 |
| 鼠标 | 绕新的上方向转，Minecraft 上下 90° 的限制也按它来算 |

## 例子：在墙上走

按 **G** 把 `my_character` 拉向它东边的一面墙，于是它落到墙上，沿着墙走；再按一次 **G** 就恢复世界的重力。按键请求服务端，服务端把改变安排在 **Event Scheduling Min Delay**（0.3 秒）之后，所以玩家的游戏和服务端在同一个 tick 做出改变：按下后几分之一秒，永远不会被拉回来。

1. 新建一个输入动作 `my_wall`：**Digital (Bool)**（数字，布尔），触发器 **Pressed**（按下）。在你的上下文 `my_keys` 里把它绑到原始按键 `key.keyboard.g`，见[你自己的按键](../input/input-contexts.md#你自己的按键)。
2. 在 `my_controls` 里，加一个布尔变量 `on_wall`，以及一个 `my_wall` 的 **Input Action**（输入动作）条目：**Triggered**（已触发）→ **Call Server RPC**（调用服务端 RPC）`wall`。
3. 一个 **Server RPC**（服务端 RPC）条目 `wall` → 按 `on_wall` 走 **Branch**（分支）：
   - **False**（假）→ **Schedule Instant Movement Effect As Authority**，**Instant Movement Effect**（即时移动效果）选 **Set Gravity Effect**，**Override Gravity** 开，**Gravity Acceleration**（重力加速度）(32, 0, 0) → 把 `on_wall` 设为 true。
   - **True**（真）→ **Schedule Instant Movement Effect As Authority**，**Set Gravity Effect**，**Override Gravity** 关 → 把 `on_wall` 设为 false。
4. 站在一面至少五格高的墙西边两格处，按 **G**。

稍等片刻（单人游戏里按下后 4 个 tick，0.2 秒），身体侧着落到墙上，它的上方向变成 (−1, 0, 0)，摄像机在半秒内跟着它翻过去。**W** 沿着墙走。要下来，再按一次 **G**：世界的重力回来了，身体在墙边站起来。换一个方向的墙，就把 **Gravity Acceleration** 指向它：南边的墙是 (0, 0, 32)。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/wall-walk.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/wall-walk.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/wall-walk.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/wall-walk.en.vtt" srclang="en" label="English">
</video>
<figcaption>在一面五格高的墙西边两格：按 G，片刻后身体侧着落到墙上，摄像机翻过去；W 沿着墙走；再按 G，身体在墙边站起来。从头到尾没有纠正。</figcaption>
</figure>

| 实测（单人游戏） | |
| --- | --- |
| 从按下到改变 | 玩家的游戏里 4 个 tick（0.2 秒），服务端是同一个 tick：改变被安排在服务端这个身体的 tick 之后 0.3 秒，而服务端比玩家自己的游戏落后 |
| 纠正 | 没有，上墙和下墙都没有 |
| `on_wall` | 在两次按键之间保持住了：第二次 **G** 走的是 **True** 分支 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体转过去了，但飘着，或者从墙上滑下来 | 只改了上方向：要转重力 |
| 什么都没发生 | **Override Gravity** / **Override Up Direction** 没开；或者在玩家的游戏里调用了 **Schedule … As Authority**，在那里它什么也不做，日志会提示一次 |
| 改变之后玩家被拉回去 | **Set Gravity Override** / **Set Up Direction Override** 只在玩家的游戏里运行了 |
| 改变之后片刻玩家突然一跳 | 它是在服务端排入的，但没用 **As Authority**：玩家的游戏是被纠正过去的 |
| 朝向跟着船转 | 正常：开 **Ignore Base Rotation** 就能保持朝向 |
| 在转动的平台上走会偏一个角度 | **Player Input** 上的 **Base Relative Movement** 关着 |
| 身体比刚体升降台落后一个 tick | **Supports Based Movement** 关着 |
| `/es gravity false` 对玩家不起作用 | 它给最近的 ES 实体设 Minecraft 的 NoGravity，不是给你 |
