# 调试移动

游戏运行时，怎样看清身体的移动在做什么：它在哪个模式、什么可能让它离开这个模式，它走得多快、最快能多快，它被要求做什么，什么在带着它走，以及服务端不得不纠正玩家的游戏有多频繁。调试器本身见[调试器](../../editor/debugger.md)；这一页讲它显示的移动相关内容、几个命令，以及一张常见现象表。

## 看哪里

| 工具 | 显示 | 用于 |
| --- | --- | --- |
| 调试器：`/es debugger`，或仿真时的 **Runtime**（运行时） | **Character Movement**（角色移动）组件的 **Mover** 和 **Character Mover**（角色 Mover）部分；**Player Input**（玩家输入）有它自己的 | 数字摆在面前，回答「身体为什么这样做？」 |
| **F3 + E** | 同样的几行，显示在屏幕右边的卡片上，包括你自己和你准星下的身体 | 不用打开任何东西就看一眼 |
| `/es movelog true` | 把每次纠正写进日志，以及两端最先在哪里对不上 | 一直被拉回去的玩家 |
| `/es status` | 身体穿着什么、由哪个移动组件移动、它的模式 id（`es:walking`）、它朝向哪里 | 「我的预制体到底有没有在驱动这个身体？」 |
| **F3 + B** | 每个实体的碰撞箱，对带 **Body Shape**（身体形状）的身体就是那个碰撞箱；**F3 + V** 逐个切换 ES 额外加的轮廓，扭曲目标也在其中 | 检查潜行时碰撞箱有没有缩小，或者扭曲目标在哪 |

调试器和 **F3 + E** 需要单人世界或管理员权限；没有的话，聊天栏会说 `[es] the debugger needs a singleplayer world or operator permission`。它们显示的是服务端看到的情况，每秒读取五次；有一行标着 `this client`，是玩家自己的游戏。

## 打开调试器

1. `/es debugger`，或者[仿真](../../editor/simulation.md)时的 **Runtime** 标签。
2. 把你的身体一路展开到带 **Character Movement** 的对象（在 `my_character` 上是根对象）。
3. 双击 **Character Movement**。它的标签页先显示 **Mover** 部分，然后是 **Character Mover** 部分。

调试器是游戏旁边一个单独的窗口。它的 **Character Movement** 标签页在三个时刻的样子：

<figure><img src="/assets/entitystudio/movement/movement-debugger-walk.webp" alt="行走时调试器的 Character Movement 标签页：Mode Walking，Motion 一行 speed 4.32 max 4.32，Input 一行 move 0.00, 0.00, 1.00 directional intent，held Look, Tapped"><figcaption>行走：<code>speed 4.32</code>，达到了最高速度，<b>Input</b>（输入）下面是推动的方向。</figcaption></figure>

<figure><img src="/assets/entitystudio/movement/movement-debugger-jump.webp" alt="跳到一半时调试器的 Character Movement 标签页：Mode Falling，from Walking 6 ticks ago [requested]，以及下落的 leave-by 过渡"><figcaption>一次跳跃：<code>Mode  Falling</code>、<code>from Walking</code>，以及可能让它离开下落的过渡。</figcaption></figure>

<figure><img src="/assets/entitystudio/movement/movement-debugger-swim.webp" alt="在水里时调试器的 Character Movement 标签页：Mode Swimming，stance 和 box 两行，fluid 一行显示 eyes under"><figcaption>在水池里：<code>Mode  Swimming</code>，<code>stance</code> 和 <code>box</code> 两行（只有在水下疾跑时才是 <code>swimming</code> 和游泳那一行），以及 <b>World</b>（世界）下面的 <code>fluid</code> 一行。</figcaption></figure>

::: info 名字和 id
**Mover**、**Character Mover** 和 **Player Input** 部分跟随游戏语言，模式、过渡、按住的按键和内置动作的名字和编辑器里一样（**Walking**（行走）、**Leave Ground**（离开地面）、**Jump**（跳跃））。**World** 和 **State**（状态）两块、分层移动、修饰器和标签都是英文，用 id 显示（`es:turn_override`、`mover.is_in_air`）。
:::

## Mover 部分

行是白色的；说明什么都没发生时是灰色；有额外的东西在起作用时（分层移动、修饰器、纠正）是浅蓝色；出了问题时是红色。

### 最上面几行

| 行 | 意思 |
| --- | --- |
| `[observing]`（红色） | 这个移动组件什么都不移动：别的东西在驱动身体，它只是在看 |
| `server: authority, simulated here` | 服务端自己移动这个身体：生物，或者没人操控的身体 |
| `server: authority, steered by client requests` | 玩家在操控它，服务端运行他的请求。`, 3 queued`：在排队等着的请求。`, gone quiet`：请求不再来了 |
| `this client: autonomous, never corrected` | 你的游戏先于服务端移动这个身体，两边一直一致 |
| `this client: autonomous, corrected 4× (0.31 blocks) — /es movelog true says why` | 服务端纠正了你的游戏 4 次，一共 0.31 格。见[纠正](#纠正) |
| `; 2 late shove(s) replayed (0.20 blocks)` | 服务端在你的游戏已经跑过的 tick 上给身体的推动，用一次重放补了进去：不算对不上 |
| `this client: simulated` | 你的游戏只按服务端的 tick 画出这个身体：别的玩家的，或者生物 |

### 模式

| 行 | 意思 |
| --- | --- |
| `Mode  Walking` | 现在的模式，按名字 |
| `from Falling, 12 ticks ago` | 之前的模式，以及多久之前换的 |
| `[requested]` | 这个模式是应移动自己的请求进入的（**Queue Next Mode**（排入下一个模式）、即时移动效果、分层移动的首选模式），而不是由模式的过渡 |
| `modes: …` | 这个身体拥有的每个模式 |
| `leaves by: …` | 可能让它离开这个模式的过渡，按问的顺序；`(global)` 表示在每个模式里都生效的过渡 |

模式和过渡是什么：[移动模式](./modes.md)。

### 运动

| 行 | 意思 |
| --- | --- |
| `speed 4.32  max 4.32  vertical 0.00` | 沿地面的速度、模式的最高速度、沿上方向的速度。身体比最高速度还快时显示浅蓝色：有分层移动、修饰器或推力在带着它 |
| `velocity …` | 每秒多少格，世界坐标轴 |
| `intent …` | 身体判定自己想往哪个方向走 |
| `facing … pitch … roll …` | 它朝向哪里，单位是度 |
| `turning …  pitch …  roll … °/s` | 它转得多快，偏航在前，和 `facing` 那一行一样。只在转的时候有。见[转向](./turning.md) |

### 世界

移动在这个 tick 采样到的世界信息，以及身体在世界里站在哪。

| 行 | 意思 |
| --- | --- |
| `at` | 身体在哪 |
| `stance` | `standing`、`crouching`、`prone`、`swimming`（平躺，在水下疾跑；涉水是 `standing`）或 `gliding` |
| `box` | 它用的是哪个 **Body Shape** 碰撞箱：`standing`，或者它那一行的标签。见[身体形状](./body-shape.md) |
| `base`、`on it at`、`base captured`、`carried`、`base speed` | 它站着的平台、站在平台的哪里、这个 tick 以及世界 tick 之后它被带了多远，以及平台移动得多快。从平台跳下之后是 `(in the air off it, not carried)`。见[平台、重力和上方向](./platforms-and-gravity.md) |
| `after the level  off (Supports Based Movement)` | **Supports Based Movement**（支持基座移动）关着 |
| `floor` | `walkable`、`not walkable` 或 `none`，在下方多远，以及它的法线 |
| `gravity` | 它受什么重力下落；脚本设过时是 `(override)`；缓降限制下落时是 `falling …` |
| `up` | 它的上方向，只在不是世界上方向时显示 |
| `speed  ×1  block ×1  swim ×1` | 世界让它的速度乘以多少：效果和属性、它站着的方块（灵魂沙、蜂蜜块）、游泳 |
| `ground  friction 0.60  step 0.60` | 地面有多滑（冰是 0.98），以及它能迈多高 |
| `fluid` | 它在水或岩浆里有多深；眼睛也在下面时是 `eyes under` |
| `conditions` | `climbable` 或 `on scaffolding`、`may fly`、`may glide`（穿着还能飞的鞘翅，并且身体没骑着东西）、`levitating …`、`using an item`、`blind`、`too hungry to sprint` |

### 输入、移动、修饰器、标签、状态

| 块 | 显示 |
| --- | --- |
| **Input** `#…` | 服务端最后运行的请求，按 tick 编号。没有请求时是 `nothing asked`。`move …` 以及它是怎么请求的（`directional intent` 或 `velocity`）；`held:` 按住的按键（`Jump`、`Crouch`、`Sprint`、`Descend`、`Prone`、`Look`、`Toggle Flight`、`Tapped`）；`suggested mode:` 按名字；`face …`，请求的朝向；然后是请求里的其他任何部分，有名字的按名字，没有的按 id，比如 Turn Window 开着时的 `es:turn_override` |
| **Layered moves**（分层移动） | 每个正在运行的移动：它的种类、怎么混合、已运行的时间和总时长（没有时长的是 `until cancelled`）、不为 0 时的优先级 `p…`、改变速度时它怎么结束 `then …`，以及它的标签。见[分层移动](../moves/layered-moves.md) |
| **Modifiers**（修饰器） | 每个修饰器：它的种类、句柄 `#`、已运行的时间、开始前的 `[queued]`、它的标签。见[修饰器](../moves/modifiers.md) |
| **Tags**（标签） | 移动组件持有的每个标签。见[标签和事件](../moves/tags-and-events.md) |
| **State** | 移动状态的每一块，逐个字段：`es:character` 放着腿的状态（在地面上、潜行、平躺游泳、疾跑…） |

## Character Mover 部分

有腿的身体多出来的部分。

| 行 | 意思 |
| --- | --- |
| `Character` | 它在做什么，从 `on ground`、`airborne`、`falling`、`swimming`、`flying`、`gliding`、`climbing`、`crouching`、`sprinting` 里选。都不是就是 `—` |
| `floor normal …` | 脚碰到的地面的朝向 |
| `jump ready` / `jump not now` | 现在能不能起跳 |
| `jump left to a hook (handle jump off)` | **Handle Jump**（处理跳跃）关着：由别的东西决定身体什么时候跳 |
| `air jumps 1 left of 1` | **Air Jumps**（空中跳跃次数）大于 0 时：还能在空中跳几次 |

这些背后的几行见 [Character Movement 组件](./component.md)和[跳跃和姿态](./stances-and-jumps.md)。

## Player Input 部分

**Player Input** 有自己的调试器（同样双击打开）。它的 **Steering**（操控）块说明身体是不是从你的游戏操控的、有多少个 **Input Action**（输入动作）条目在监听（所有脚本加起来算；一个都没有时是红色：不会发出请求）、最后一个请求的 tick，以及身体怎么朝向：`faces where it moves` 或 `where it looks`、`finishes turns`、`relative to what it stands on`。其余部分（上下文和动作）见[输入](../input/index.md)。

## F3 + E

按住 **F3** 再按 **E**。**Mover** 和 **Character Mover** 的几行会出现在屏幕右边的卡片上，包括你自己的身体和你准星下的那个；**Player Input** 给出一行摘要和正在触发的动作。见 [F3 + E](../../editor/debugger.md#f3-e)。

<figure><img src="/assets/entitystudio/movement/movement-f3e.webp" alt="穿着 my_character 跳到一半、开着 F3 + E：右边的卡片显示 Mode Falling、from Walking、Motion 和 World 的几行、标签 mover.is_in_air 和 mover.is_falling，以及 Character airborne, falling"><figcaption>开着 <b>F3 + E</b> 跳到一半：右边是 Character Movement 的卡片，<code>Mode  Falling</code>、<code>from Walking</code>，以及 <code>Character airborne, falling</code>。</figcaption></figure>

## 纠正

玩家的游戏用自己的按键马上移动自己的身体，服务端稍后运行同样的请求。两边在一个 tick 结束时位置不同，服务端就发出纠正：玩家的游戏把身体放回去，重放最近的几个 tick，玩家看到的是一下跳动。连接卡的时候有几次小的纠正是正常的；纠正接连不断，说明两端做的不是同一件事。

服务端的传送（`/tp`、末影珍珠、在床上醒来）不算纠正：身体停在被放到的地方，速度清零，玩家的游戏从那里重放最近的几个 tick，什么都不计数。

| 原因 | 修法 |
| --- | --- |
| 脚本在玩家的游戏里排入了分层移动或修饰器 | 在服务端排入，从 **Server RPC**（服务端 RPC）条目里。**Queue Layered Move**（排入分层移动）和 **Queue Movement Modifier**（排入移动修饰器）在客户端的脚本里什么也不做，并在日志里提示一次：`… ran in a script on a client and did nothing there …`。从 Java 调用时，`queueLayeredMove` 和 `queueModifier` 在身体自己的模拟之外也会同样拒绝客户端上的调用 |
| 只在一端给移动组件加了标签 | 在两端都会运行的地方加，见[标签和事件](../moves/tags-and-events.md) |
| 脚本只在一端改了移动设置 | 设置不会发送：两端都改，或者用修饰器，见[修饰器](../moves/modifiers.md) |
| 只在一端设了 **Body Shape** 的尺寸 | 在每份副本上都设，见[身体形状](./body-shape.md) |
| 玩家的身体把 **Rigid Bodies**（和刚体的关系）设成了 **Pushes** | 每一端按自己的方式推箱子：用 **Walls** 或 **Physics backend**，见[刚体](./rigid-bodies.md) |
| 服务端对玩家的效果是用 **Queue** 排入的 | 一个往返之后会有一下小跳动：用 **Schedule … As Authority**，见[即时移动效果](../moves/instant-effects.md) |

### 日志

`/es movelog true` 把每次纠正写进游戏日志；只输入 `/es movelog` 会报告服务端发出了多少次、你的游戏应用了多少次。每次纠正有服务端的一行（`[es][server] correct #…`）和你的游戏的一行（`[es][client] corrected #…`），服务端那一行在 `BLAME` 后面写出最先不同的东西：

| `BLAME` | 两端的 |
| --- | --- |
| `MODE` | 那个 tick 的模式不同 |
| `MODIFIERS` | 运行的修饰器不同 |
| `MONTAGE PRESENCE` | 一端有蒙太奇在带着身体走，另一端没有 |
| `MONTAGE PLAYHEAD` | 同一个蒙太奇播到了不同的位置 |
| `FACING` | 朝向不同，所以根运动或推力的方向不同 |
| `NOTHING UPSTREAM` | 模式、播放头和朝向都一样，结果还是不同：去看设置，以及两端采样到的世界 |

每一行还给出两端各把身体放在哪、两端的偏航和模式，以及是什么移动在带着它。在专用服务端上，这个命令只打开服务端那一侧的日志。`/es movelog false` 关掉它。

## 命令

| 命令 | 作用 |
| --- | --- |
| `/es movelog true` / `false` | 记录每次移动纠正，或者停止 |
| `/es movelog` | 从打开日志以来，服务端发出了多少次纠正、这个游戏应用了多少次 |
| `/es status` | 你自己：你穿着什么，以及每个预制体的对象树、`mover: character_movement (es:walking, 4.32 b/s), producer: player_input`、`facing: body …, look …, facing the travel`（或者 `the camera`；**Player Input** 在两种视角下让身体朝向不同时是 `the travel in third person, the camera in first`），它在移动你时还有 `driving this entity: true` |
| `/es status <target>` | 对另一个实体做同样的事 |

和所有 `/es` 命令一样，它们需要管理员权限。`/es status` 报告的是服务端看到的情况，不管游戏是什么语言都用英文，模式按 id 显示：`NO TREE` 表示服务端读不到这个预制体。

## 常见现象

| 现象 | 看哪里 | 可能的原因 |
| --- | --- | --- |
| 身体不动 | **Player Input** 部分；`/es status` | 没有 **Input Action** 条目在监听（`no request is made`）；预制体以 **Skin** 穿着，所以由 Minecraft 移动身体（没有 `driving this entity` 一行）；**Character Movement** 被关掉了 |
| 一个键没反应 | **Player Input** 部分，上下文 | 预制体不移动身体（以 **Skin** 穿着，或者没有启用的 **Character Movement**）：**Input Action** 条目只在它移动身体时才运行。或者这个上下文在当前视角下没生效，或者上面有一个上下文绑了同一个键。见[输入上下文](../input/input-contexts.md) |
| 摄像机不转 | **Player Input** 部分 | 一个生效的上下文绑了鼠标轴，这会把鼠标从 Minecraft 手里拿走，但没有东西把那个动作接到 **Add Control Rotation**（添加控制旋转）上。见[脚本里的输入](../input/input-in-scripts.md) |
| 玩家一直被拉回去 | `this client` 那一行，然后 `/es movelog true` | 见[纠正](#纠正) |
| 身体不跳 | **Character Mover** 的 `jump` 一行；**Tags** | **Handle Jump** 关着；**Jump Speed**（跳跃向上速度）是 0；Walking 的标签改了，不再持有 `mover.is_on_ground` |
| 身体不往上游 | **Input** 的 `held:` | 请求里没有接 **Jump** 或 **Descend**（下降） |
| 身体不飞 | **World** 的 `conditions` | 没有 `may fly`：没有创造模式飞行或其他权限；或者没有接 **Toggle Flight**（切换飞行） |
| 身体不疾跑 | **World** 的 `conditions`；**Input** 的 `held:` | `too hungry to sprint`、`using an item`、`blind`；在潜行或匍匐；往前推得不够。见[跳跃和姿态](./stances-and-jumps.md) |
| 潜行时碰撞箱不缩小 | **World** 的 `box`；**F3 + B** | 没有潜行那一行，或者 **Body Shape** 不在 Character Movement 的对象上或它下面：见[身体形状](./body-shape.md) |
| 身体朝向不对 | **Motion**（运动）的 `facing`；**Input** 的 `face` | 见[转向](./turning.md) |
