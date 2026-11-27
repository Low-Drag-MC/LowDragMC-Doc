# 原版移动还是 ES 移动

预制体要么穿在 Minecraft 的移动之上，要么代替它。这一页帮你为角色选一种，并列出 ES 移动玩家之后，哪些和 Minecraft 一样，哪些不一样。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/vanilla-vs-es.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/vanilla-vs-es.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/vanilla-vs-es.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/vanilla-vs-es.en.vtt" srclang="en" label="English">
</video>
<figcaption>打开 <b>F3 + E</b>，同一段楼梯爬两次：先是按 Skin 穿的 <code>my_first_entity</code>，没有 Character Movement 卡片；再是按 Replace 穿的 <code>my_character</code>，右边出现了它的 Character Movement 卡片。</figcaption>
</figure>

## 三种穿法

| **Worn As**（穿法） | `[how]` | 实体原来的模型 | 谁移动它 | 用于 |
| --- | --- | --- | --- | --- |
| **Skin**（皮肤） | `skin` | 隐藏 | Minecraft，和平时一样 | 给玩家或生物换个样子，行为和以前完全一样。内置玩家 `es:player` 就是这样穿的 |
| **Replace**（替换） | `replace` | 隐藏 | 预制体的 **Character Movement**（角色移动） | 你自己的角色：自己的速度、二段跳、匍匐、摄像机、带着身体走的移动和蒙太奇 |
| **Moves Only**（只驱动移动） | `control` | 照样画出来，走路时腿照样摆动 | 预制体的 **Character Movement** | 原版模型配上 ES 的移动，或者只在上面加几个你自己的部件 |

隐藏的模型会把它的盔甲和手持物品一起藏起来：按 Skin 或 Replace 穿的预制体想要这些，就得自己画。名字标签照样显示。另外两种穿法 **Additive**（叠加）和 **Logic**（逻辑），以及这五种穿法由哪些开关组成，见[怎么穿](../prefabs/in-the-world.md#怎么穿)。

| 你想要 | 穿法 |
| --- | --- |
| 一个模型和一个动画蓝图，Minecraft 的移动不变 | **Skin**，配上蓝图的 **Vanilla Player**（原版玩家）更新，见 [Java 更新](../animation/animation-blueprint/java-updates.md#vanilla-player) |
| 你自己的速度、跳跃、姿态或转向 | **Replace** |
| 由蒙太奇带着走的冲刺或突进 | **Replace** 或 **Moves Only**：蒙太奇的位移通过身体的 **Character Movement** 来移动它，见[蒙太奇的根运动](../animation/montages/root-motion.md) |
| 只要一个肩后摄像机 | 哪种都行：按 Skin 穿时，**Spring Arm**（弹簧臂）也会跟着视角，见[摄像机](./camera/index.md#用哪个摄像机) |

把带移动的预制体按 **Skin** 穿，它的 **Character Movement** 什么也不做：由 Minecraft 移动身体，蓝图里的 **Get Owning Movement**（获取所属 Mover）什么也找不到。

## 哪些和 Minecraft 一样

ES 移动玩家之后，下面这些和 Minecraft 里的玩家一样：

| | 用 ES 的移动时 |
| --- | --- |
| 疾跑 | **Ctrl**，或连按两下 **W**，开始疾跑。饥饿值只剩三个鸡腿或更少、正在使用物品、失明、张开着鞘翅或在潜行时，都不能开始。松开 Ctrl 后还会继续；停下、迎面撞上墙、饥饿值耗尽、从水里上来，或者疾跑中打中东西时结束。潜行不会结束已经在进行的疾跑 |
| 梯子、藤蔓、脚手架 | 走进去，或按住 **Space**，就能往上爬。潜行就停住不动；在脚手架上，潜行则会让你往下走。梯子上方打开的活板门，爬起来和梯子一样 |
| 鞘翅 | 和 Minecraft 一样，穿着它在空中跳就会张开；靠视线操控，而不是 W A S D；飞行时会消耗耐久。还剩 **Air Jumps**（空中跳跃次数）时，在空中按一下是空中跳跃：用完最后一次之后再按，才会张开鞘翅 |
| 药水 | 迅捷和缓慢改变行走速度；缓降限制下落速度；飘浮把身体抬起来。海豚的恩惠和深海探索者让游泳更快。失明让疾跑无法开始 |
| 减速方块 | 灵魂沙和蜂蜜块会让行走变慢，模组里会减速的方块也一样；灵魂疾行能去掉灵魂沙的减速。蜘蛛网、甜浆果丛和细雪会困住身体 |
| 跳跃 | 跳跃提升、跳跃力度属性和蜂蜜块会像在 Minecraft 里一样改变跳跃高度。疾跑跳会把身体往前推。其他模组会把这次跳跃当成玩家的跳跃。跳多远和 Minecraft 不一样，见下 |
| 击退和爆炸 | 它们会作用到身体上，烟花火箭、水流、气泡柱和推挤它的其他实体也一样。击退抗性照样会减弱它们。**Character Movement** 上的 **Pushed By The World**（可被世界推动）默认开着，关掉它，这些就全都没有了 |
| 摔落伤害 | 和 Minecraft 一样，在着地时受到。攀爬和创造模式飞行会清掉下落的距离；下沉慢于每秒 10 格的滑翔能安全着地，更快的会受伤 |
| 原版的标记 | 潜行、游泳、疾跑和飞行每个 tick 都会写回玩家身上，所以 Minecraft 和其他模组照常读得到：摔落伤害、飞行速度、潜行玩家的名字标签 |
| 在边缘潜行 | 会让你停在落差边上，就像 Minecraft 里潜行那样 |
| 饥饿和统计 | 行走、疾跑、游泳和跳跃会像以前一样消耗饥饿值，并计入统计信息和进度 |
| 骑乘 | 在船里、矿车里或马上时，由载具移动你，和 Minecraft 一样 |

## 哪些不一样

| | 用 ES 的移动时 | 为什么 |
| --- | --- | --- |
| 创造模式飞行 | 只能通过预制体的脚本：用 **Toggle Flight**（切换飞行）请求起飞，用 **Jump**（跳跃）和 **Descend**（下降）上下。对 ES 移动的身体，Minecraft 的双击 Space、以及飞行中的 Space 和 Shift 都关掉了。**Default Controls**（默认操作）把 **Toggle Flight** 绑到双击 Space，[第一个角色](./first-character.md#_3-写出操作)写出了这三个 | 身体会飞，是因为它的预制体说它能飞，而不是因为它是玩家。能不能飞仍由游戏模式决定：不允许飞时双击什么也不做，也不会留到以后再算 |
| 跳跃距离 | 用默认设置时，跳得比 Minecraft 远，而且不会越跳越远。单次疾跑跳跳出 4.00 格（Minecraft 3.63）；连续疾跑跳一直是 4.00，而 Minecraft 的会涨到 4.28。走路跳跳出 2.59 格（Minecraft 2.04）；从 3 格高的边缘走下去，身体落在 2.16 格远处（Minecraft 1.49）。按住 **Space** 不会在着地时再跳：每次跳都是新的一次按下。见[跳多远](./character-movement/stances-and-jumps.md#跳多远) | 在空中，身体会一直朝它的行走或疾跑速度调整（**Falling Settings**（下落设置）里的 **Air Control**（空中控制）），而不是照 Minecraft 自己的空中移动。按键按下的那一刻就起跳 |
| 游泳 | **Jump** 往上游，**Descend** 往下；两个都不按时，身体慢慢下沉（**Sink Speed**（下沉速度），每秒 0.6 格）。水没过身体超过 **Swim Depth**（游泳深度）规定的 0.6 格后，它就处于 **Swimming**（游泳），身体直立，就像玩家在水里蹚水或踩水那样。只有头在水下疾跑时，它才会平躺下来，用 0.6 高的游泳碰撞箱和 Minecraft 的游泳姿势，和 Minecraft 一样 | 往上和往下是请求出来的，而不是根据浮力算出来的 |
| 奔跑粒子 | 脚下的尘土看身体实际有多快：达到它此刻能跑出的疾跑速度的 0.9（**Run Particle Speed**（奔跑粒子速度））就有，而不看疾跑标记。这个疾跑速度算上了让身体变快或变慢的东西：有迅捷效果时走路一点也不会扬起尘土，被灵魂沙或修饰器减速的疾跑照样会。朝墙疾跑时没有；蒙太奇带着走的冲刺会有一些。**Run Particles**（奔跑粒子）关掉时：一点也没有 | 身体哪儿也没去的时候，疾跑标记也可能一直开着 |
| 滑翔 | 滑翔时身体真的会低头和抬头俯仰：每个玩家都看得到，动画蓝图也读得到（**Get Actor Pitch**（获取 Actor 俯仰）） | Minecraft 只是把画出来的模型倾斜 |
| 烟花火箭、水流、打击 | 由服务端决定，过一会儿加到你的移动上，在两端的同一个 tick 上，所以没有纠正。火箭的推进或水流会感觉稍晚一点。气泡柱和黏液块是在身体自己移动时碰到的，会马上起作用 | 只有服务端掌握世界真实的样子；你的游戏根据它看到的东西算出来的推动，会是服务端从没做过的推动 |
| 朝向 | 第三人称下，身体会转向它走的方向（**Player Input**（玩家输入）上的 **Orient To Movement (Third Person)**（朝向移动方向·第三人称））；第一人称下，它朝向你看的地方 | 在 **Player Input** 上设置，见[转向](./character-movement/turning.md) |
| 冰和滑的方块 | 按 ES 自己的抓地规则打滑：身体加速和停下都要更久，手感接近 Minecraft，但不是每个 tick 都一模一样。方块有多滑（包括模组的方块）按 Minecraft 的方式读 | |
| 你在哪里 | 你的游戏马上移动你，服务端也用同样的按键移动你，以它的结果为准：你的游戏不再报告自己的位置。两边对不上时，你会被纠正 | 见[两端](./index.md#两端) |


::: tip 在创造模式下飞
按 **Replace** 穿、又没有 **Toggle Flight** 入口的预制体，就算在创造模式下也飞不了。你的角色不该飞的话，这样就够了；该飞的话，见[第一个角色](./first-character.md#_3-写出操作)。
:::

## 换回 Minecraft 的移动

| 做 | 结果 |
| --- | --- |
| `/es unmount @s body` | 预制体被取下：你自己的模型，Minecraft 的移动 |
| 在 **Character Movement** 的标题栏上把它关掉 | 身体回到 Minecraft 的移动，不会被冻住不动。再打开，就又接管回来 |
| 按 **Skin** 穿 | 样子留着；由 Minecraft 移动你 |

## 谁在移动这个身体

<figure><img src="/assets/entitystudio/movement/es-status.webp" alt="按 Replace 穿着 my_character 时 /es status 之后的聊天栏：'body' replace -> es:my_character，29 个对象和 10 个组件，mover character_movement (es:walking, 0.00 b/s)，producer player_input，facing body 0.0, look 0.0，facing the travel in third person, the camera in first，driving this entity: true"><figcaption>按 Replace 穿着 <code>my_character</code> 时的 <code>/es status</code>：它的 Mover 和所在模式的 id <code>es:walking</code>、谁在操控它、它朝向哪里，以及 <code>driving this entity: true</code>。</figcaption></figure>

| 查看 | 显示 |
| --- | --- |
| `/es status` | 你穿着的每个预制体：它的名字、怎么穿的、是哪个预制体。下面是它的 Mover（组件、所在模式的 id，比如 `es:walking`，以及速度）、谁在操控它（`player_input`）、身体和视线各指向哪里、它朝向两者中的哪一个（**Player Input** 在两种人称视角下让身体转向不同时，两条规则都会列出：`the travel in third person, the camera in first`），以及对于穿来移动你的预制体，它的移动正是在移动你的那个时，显示 `driving this entity: true` |
| **F3 + E** | 你所在的这个 ES 实体的概要，逐个组件列出，见[调试器](../editor/debugger.md#f3-e) |

没有 `driving this entity` 这一行，或者它是 `false`，就说明是 Minecraft 在移动你：预制体按 Skin 穿着，或者它的 **Character Movement** 被关掉了。Skin 预制体下面列出的 Mover 是在的，但什么也不移动。
