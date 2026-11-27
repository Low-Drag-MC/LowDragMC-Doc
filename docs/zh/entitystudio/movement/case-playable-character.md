# 案例：一个完整的可操控角色

本章做完时的 `my_character`：一个预制体，会走、疾跑、跳和二段跳、潜行、匍匐爬行、游泳、攀爬、飞行和滑翔，带肩后摄像机，第一人称下看得到自己的身体，按 **V** 冲刺；以及 `my_anim`，按移动在做什么来切换动画。这一页把整章拼在一起：预制体上有什么，每个设置为什么这样设，动画怎样接上移动。每个部分都链接到搭建它的那一页。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/case-final.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/case-final.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/case-final.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/case-final.en.vtt" srclang="en" label="English">
</video>
<figcaption>从肩后摄像机看 <code>my_character</code>，生存模式，穿着鞘翅，依次走过 <code>my_anim</code> 状态机的每个状态：走和疾跑（Ground），跳上台阶和高台（In Air），梯子（Climb），水池（Swim），爬上十二格高的脚手架塔，从塔顶二段跳再滑翔（Glide），在 1.5 格高的横梁下潜行（Crouch），从一格高的缝隙里爬过去（Prone），以及按 <b>V</b> 冲刺。</figcaption>
</figure>

## 它能做什么

| 做什么 | 键 | 由什么做出 | 基于 |
| --- | --- | --- | --- |
| 走、疾跑 | **W A S D**，**Ctrl** 或连按两下 **W** | **Default Controls**（默认操作），`my_controls` 的前几个入口 | [第一个角色](./first-character.md) |
| 跳、二段跳 | **Space**，在空中再按 **Space** | **Air Jumps**（空中跳跃次数）1 | [二段跳](./character-movement/stances-and-jumps.md#二段跳) |
| 潜行 | 按住 **Shift** | `my_controls` 里的 **Crouch**（潜行） | [潜行](./character-movement/stances-and-jumps.md#潜行) |
| 匍匐 | 按住 **C** | `my_keys` 里的 `my_prone`，`my_controls` 里的 **Prone**（匍匐） | [匍匐](./character-movement/stances-and-jumps.md#例子：匍匐钻过一道缝) |
| 游泳 | **Space** 往上，**Shift** 往下 | **Jump**（跳跃）和 **Descend**（下降） | [在水里上下](./character-movement/stances-and-jumps.md#在水里上下) |
| 攀爬 | 走进梯子或藤蔓；在脚手架里按 **Space** | **Climbing**（攀爬）模式 | [在梯子上](./character-movement/stances-and-jumps.md#在梯子上) |
| 飞行 | 创造模式下按两次 **Space** | **Toggle Flight**（切换飞行） | [飞行](./character-movement/stances-and-jumps.md#飞行) |
| 滑翔 | 穿着鞘翅，空中跳跃用完后在空中按 **Space** | **Gliding**（滑翔）模式 | [滑翔](./character-movement/modes.md#gliding) |
| 冲刺 | **V** | 蒙太奇 `dash`，两端都播 | [例子：冲刺](./moves/motion-warping.md#例子：冲刺) |
| 肩后摄像机 | **F5** | `camera_boom` 和 `follow_camera` | [做一个肩后摄像机](./camera/spring-arm.md#搭一个越肩摄像机) |
| 第一人称下自己的身体 | **F5** 切回眼睛视角 | `fp_camera`，渲染器的 **Perspective**（人称视角） | [看到自己的身体](./camera/first-and-third-person.md#看到自己的身体) |
| 上面每一项的动画 | | `my_anim` 的状态机，见下 | [动画](#动画) |

## 预制体

```
my_character                （my_first_entity 的变体，Worn As: Replace）
└ 根对象               Character Movement, Body Shape, Player Input, Controller,
   │                   Input Context (Default Controls), Input Context (my_keys), Script (my_controls)
   ├ es_player         Animation Blueprint (my_anim)
   │  ├ body           Skinned Mesh Renderer   First Person: World, Hidden In First Person: head
   │  ├ arms_slim      Skinned Mesh Renderer   First Person: World
   │  └ root
   │     └ … head
   │          └ fp_camera   Camera   Perspective: First Person, Anchor: Object
   └ camera_boom       Spring Arm
      └ follow_camera  Camera   Perspective: Any
```

本章其余的例子都加在同一个预制体上，不改这里的任何东西：第三人称下的左键（`my_combat`，[输入上下文](./input/input-contexts.md#例子：第三人称下的左键)）、瞄准时减速（[修饰器](./moves/modifiers.md#例子：瞄准时减速)）、着地扬尘（[标签和事件](./moves/tags-and-events.md#例子：着地扬尘)）、突进和它的 **Motion Warping**（运动扭曲）组件（[Motion Warping](./moves/motion-warping.md#例子：扑向村民)）。

## 移动，逐个设置

### 角色移动

| 设置 | 值 | 为什么 |
| --- | --- | --- |
| 各个设置包 | 保持原样 | 原版玩家的数值：行走每秒 4.317 格，能跳过一格的跳跃，疾跑 ×1.3。世界就是按这些数值造的：台阶、门和梯子都合适，身体的移动也和玩家预期的一样。见[设置](./character-movement/settings.md) |
| **Air Jumps** | 1 | 二段跳。它也决定鞘翅什么时候张开：还剩空中跳跃时，在空中按 **Space** 是跳；用完最后一次之后再按，才会张开鞘翅。见[二段跳](./character-movement/stances-and-jumps.md#二段跳) |
| **Handle Jump**（处理跳跃） | 开（默认） | 只有它开着，**Air Jumps** 才起作用 |
| **Turn Rate**（转向速率，在 Character Movement Settings 里） | 720 | [第三人称动作](./character-movement/turning.md#三种手感)的手感：在肩后视角下，身体四分之一秒就转到新的方向。滑翔时，身体也以同样的速率朝视线倾斜 |
| **Walking**（行走）→ **Turn Generator**（转向生成器） | **Turn Rate**（默认） | **Leashed To Look**（牵引至视线）会让身体保持在摄像机所看方向的牵引范围之内：朝着摄像机走时，它会斜着往后退，而不是转过身来面朝它走的方向 |

### 身体形状

每一行都保持原样。每个碰撞箱都是为了应付世界对身体的某个要求：

| 行 | 碰撞箱 | 为什么 |
| --- | --- | --- |
| **Standing**（站立） | 宽 0.6、高 1.8，眼睛在 1.62 | 玩家的大小：一格高的台阶、两格高的门洞 |
| `mover.is_gliding` | 高 0.6 | 滑翔能穿过一格高的开口，和 Minecraft 里的鞘翅一样 |
| `mover.stance.is_swimming` | 高 0.6 | 平游能钻过水下一格高的通道 |
| `mover.stance.is_prone` | 高 0.6 | 视频里那条一格高的缝隙 |
| `mover.stance.is_crouching` | 高 1.5，眼睛在 1.27 | 视频里那根低横梁：1.5 格高，站着过不去 |
| 顺序 | 滑翔、游泳、匍匐、潜行 | 身体持有其标签的第一行胜出：平游时按着潜行的身体，用的是游泳的碰撞箱 |

碰撞箱只在放得下的地方才会变回去：在缝隙里松开 **C**，身体会一直爬到出来为止。见[身体形状](./character-movement/body-shape.md)和[在天花板下松开](./character-movement/stances-and-jumps.md#在天花板下松开)。

### 玩家输入

| 行 | 值 | 为什么 |
| --- | --- | --- |
| **Orient To Movement (Third Person)**（朝向移动方向·第三人称） | 开（默认） | 在肩后视角下，身体朝向它跑的方向：摄像机可以绕着它随意转，走路动画按向前来播 |
| **Orient To Movement (First Person)**（朝向移动方向·第一人称） | 关（默认） | 第一人称下，身体移动时朝向眼睛看的方向，所以低头看到的腿一直在摄像机下面。往侧面走就是横着走：这就是地面状态要播八方向混合空间的原因 |
| **Finish Turns**（完成转向） | 开（默认） | 轻按一下键，身体也会完全转过去，而不是只转一部分 |

见[转向](./character-movement/turning.md)。

### 按键

| 上下文 | **Live In**（生效视角） | 绑定 | 为什么 |
| --- | --- | --- | --- |
| **Default Controls** | **Any**（任意） | 把 **W A S D**、**Space**、**Shift**、**Ctrl** 绑到内置动作 | Minecraft 自己的按键绑定：玩家可以在「按键控制」里改绑 |
| `my_keys` | **Any** | 原始按键：**C** 绑到 `my_prone`，**V** 绑到 `my_dash`（还有右键和 **G**，给其他页的例子用） | 匍匐和冲刺在两种人称视角下都能用。Minecraft 默认没用 **V**，**C** 单独按在那里也什么都不做，见[你自己的按键](./input/input-contexts.md#你自己的按键) |

| 动作 | 触发器 | 为什么 |
| --- | --- | --- |
| `my_prone` | **Hold**（按住），0.3 秒 | 轻按 **C** 什么也不做；按住时身体一直趴着；松开就起来 |
| `my_dash` | **Pressed**（按下） | 每按一次冲刺一次，而不是键按着的每一帧都冲一次 |

见[例子：`my_prone` 和 `my_dash`](./input/input-actions.md#例子：my-prone-和-my-dash)。

### 脚本

根对象 **Script**（脚本）组件上的 `my_controls`：

| 入口 | 写入或做什么 | 为什么 |
| --- | --- | --- |
| **Move**（移动）、**Jump**、**Sprint**（疾跑）、**Toggle Flight** | 带那个字段的 **Set Movement Input**（设置移动输入） | 请求：要身体走、跳、疾跑、飞。见[第一个角色](./first-character.md#_3-写出操作) |
| **Sneak**（潜行） | **Crouch** 和 **Descend** | 一个键管两件事：在地面上潜行；游泳或飞行时往下走。飞行中的身体从不潜行 |
| `my_prone` | **Prone** | 两个都按着时，胜过 **Crouch** |
| `my_dash` | **Play Montage**（播放蒙太奇）`dash`，然后带上预测用的 **Key**（键）**Call Server RPC**（调用服务端 RPC）`dash` | 玩家的游戏马上播冲刺；服务端用同一个键播同一个蒙太奇：没有延迟，也不会被拉回去 |
| **Server RPC**（服务端 RPC）`dash` | 用那个 **Prediction Key**（预测键）**Play Montage** `dash` | 冲刺在服务端的那一半 |
| **On Root Motion**（根运动时，`dash`） | **Set Root Motion**（设置根运动），向前每秒 10 格 | `es_player.glb` 的片段都是原地跑的：位移由脚本来写，两端都是 |

完整的冲刺、它的蒙太奇以及每个数值的理由：[例子：冲刺](./moves/motion-warping.md#例子：冲刺)。

### 摄像机和第一人称

| 部分 | 设置 | 为什么 |
| --- | --- | --- |
| `camera_boom` | **Spring Arm**（弹簧臂）：**Target Arm Length**（目标臂长度）3，**Socket Offset**（插槽偏移）(0.6, 0.3, 0)，**Rotation Lag**（旋转延迟）10 | 比 Minecraft 的 4 稍近一点；身体偏到左边，前方视野不被挡住；摄像机稍微落后于鼠标。放在单独的对象上，这样模型不会挂在臂的末端 |
| `follow_camera` | **Camera**（摄像机），**Perspective** 设为 **Any** | 在身体后面观看时用它。第一人称下，专为那个人称视角做的 `fp_camera` 优先 |
| `fp_camera` | `head` 下的 **Camera**：**First Person**（第一人称），**Anchor**（锚点）设为 **Object**（对象），**Minecraft's Hands**（Minecraft 的手）设为 **Items Only**（只有物品） | 视角跟着被动画移动的头走；Minecraft 画手里的物品，不画它自己的手臂 |
| `body`、`arms_slim` | **Perspective** → **First Person** 设为 **World**（世界）；`head` 放进 **Hidden In First Person**（第一人称时隐藏的骨骼） | 低头时看得到身体；头不会挡满摄像机 |

见[弹簧臂](./camera/spring-arm.md)和[第一人称与第三人称](./camera/first-and-third-person.md)。

## 动画

`my_anim` 加上一个状态机 `Movement`，按移动在做什么来选动画：在地面上、在空中、潜行、匍匐、游泳、攀爬、飞行、滑翔。这一节只讲它怎样接上移动。状态机、混合空间和事件图表怎么用，在动画章里讲，每一步都有链接。

```mermaid
flowchart LR
    CM["角色移动"] --> EG["事件图表读取"]
    EG --> V["变量"]
    V --> SM["状态机 Movement"]
    SM --> SL["槽位 DefaultSlot"]
    SL --> OP["输出姿势"]
```

### 它读什么

`my_character` 由 ES 移动，所以 `my_anim` 去问它的移动，做法和[读取实体](../animation/animation-blueprint/event-graph.md#读取实体)教的一样：在事件图表里，**Event Update**（事件更新）→ 按 **Get Owning Movement**（获取所属 Mover）的 **Not Null**（非空）做 **Branch**（分支），然后在 **True**（真）上每个变量一个 **Set**（设置），排成一串。同一个 **Get Owning Movement** 接到每个读取的 **Target**（目标）上。过渡的规则读的是蓝图的变量，而不是实体，所以状态机需要的每个答案都要放进一个变量里。

| 变量 | 类型 | 设置自 | 读取者 |
| --- | --- | --- | --- |
| `Speed` | Float | **Get Ground Speed**（获取地面速度） | 每个混合空间的速度轴 |
| `Direction` | Float | **Calculate Direction**（计算方向），用 **Get Velocity**（获取速度）和 **Get Actor Yaw**（获取 Actor 偏航） | 每个混合空间的方向轴 |
| `ClimbSpeed` | Float | **Get Velocity** → **Break Vector**（拆分向量）→ **Y** | `climb` 混合空间 |
| `Falling` | Bool | **Is Falling**（是否下落） | In Air |
| `Crouching` | Bool | **Is Crouching**（是否潜行） | Crouch |
| `Prone` | Bool | **Has Gameplay Tag**（是否有 Gameplay 标签），`mover.stance.is_prone` | Prone |
| `Swimming` | Bool | **Is Swimming**（是否游泳） | Swim |
| `Stroke` | Bool | **Has Gameplay Tag**，`mover.stance.is_swimming` | Swim 内部：平躺还是直立 |
| `Climbing` | Bool | **Is Climbing**（是否攀爬） | Climb |
| `Flying` | Bool | **Is Flying**（是否飞行） | Fly |
| `Gliding` | Bool | **Is Gliding**（是否滑翔） | Glide |

| 为什么 | |
| --- | --- |
| 读取，而不是模式名 | 这里每个 Bool 都是移动的一个标签，正如[问状态，别问模式](../animation/animation-blueprint/event-graph.md#移动读取)说的：模组加的模式只要带着同样的标签，不用改就能播动画 |
| **Is Falling**，而不是 **Is Airborne**（是否在空中） | 飞行和滑翔时 **Is Airborne** 也为真，而它们有自己的状态 |
| 匍匐和泳姿用 **Has Gameplay Tag** | 它们没有自己的节点。`mover.stance.is_swimming` 是平躺着游；**Is Swimming** 是模式，踩水时也为真，见[平躺游泳](./character-movement/stances-and-jumps.md#平躺游泳) |
| 从速度取 `ClimbSpeed` | 在梯子上往上、往下或停着不动是同一个模式；只有竖直速度能把它们区分开。往上时读到 4，即 **Climb Lift**（攀爬上升）；往下滑时最多 −3，即 **Climb Slide Speed**（攀爬滑落速度） |
| 那个 **Branch** | 编辑器的预览里没有移动：变量保持它们的 **Preview Values**（预览值） |

`my_anim` 保留它的 **Vanilla Player**（原版玩家）Java 更新：按 Skin 穿的 `my_first_entity` 共用这个蓝图，由 Minecraft 移动。在那里，**Get Owning Movement** 什么也找不到，Bool 变量一直是 false，状态机按 **Vanilla Player** 的 `Speed` 和 `Direction` 停在 Ground。在 `my_character` 上，事件图表在这个更新之后运行，用自己的值覆盖 `Speed` 和 `Direction`。见 [Java 更新](../animation/animation-blueprint/java-updates.md)。

### 状态机

<figure>
<img src="/assets/entitystudio/movement/case-state-machine.webp" alt="状态机 Movement 内部：Ground 在中间，带着正在播放的状态的描边，Entry 从左边指向它；它周围 In Air 在上，Prone 在下，Fly、Crouch 在左，Glide、Climb、Swim 在右，每个都用一条带两个过渡标记的线连到 Ground">
<figcaption><code>Movement</code> 内部（顶部的路径显示 <b>root</b> › <b>Movement</b>）：每个状态都连到 Ground，每个方向一个标记。编辑器的预览里没有移动，所以状态机停在 Ground，带绿色描边。</figcaption>
</figure>

在主动画图表里：**Add State Machine**（添加状态机），命名为 `Movement`，把它的 **Pose**（姿势）接到一个 **Slot**（槽位，`DefaultSlot`），再把这个 Slot 接到 **Output Pose**（输出姿势）。里面有八个状态，每个播一样东西：

| 状态 | 播放 | 连线 |
| --- | --- | --- |
| Ground | `locomotion_8way` | **X** ← `Direction`，**Y** ← `Speed` |
| In Air | `jump_air` | 序列播放器，**Loop**（循环）设为 **Loop** |
| Crouch | `sneak_8way` | **X** ← `Direction`，**Y** ← `Speed` |
| Prone | `crawl` | **X** ← `Direction`，**Y** ← `Speed` |
| Swim | **Blend Poses by Bool**（按布尔混合姿势）：**True** 接 `swim_forward`，**False**（假）接 `swim_idle` | **Active**（激活）← `Stroke` |
| Climb | `climb` | **X** ← `ClimbSpeed` |
| Fly | `fly` | **X** ← `Direction`，**Y** ← `Speed` |
| Glide | `glide` | 序列播放器，**Loop** 设为 **Loop** |

入口（Entry）指向 Ground。其他每个状态都有两条过渡，一条从 Ground 过来，一条回到 Ground：

| 过渡 | 规则 | **Blend Duration**（混合时长） | **Priority**（优先级） |
| --- | --- | --- | --- |
| Ground → Fly | `Flying` | 0.2 | 0 |
| Ground → Swim | `Swimming` | 0.2 | 1 |
| Ground → Glide | `Gliding` | 0.2 | 2 |
| Ground → Climb | `Climbing` | 0.2 | 3 |
| Ground → In Air | `Falling` | 0.1 | 4 |
| Ground → Prone | `Prone` | 0.2 | 5 |
| Ground → Crouch | `Crouching` | 0.2 | 6 |
| 它们各自 → Ground | 对它的变量取 **NOT** | 和进去时一样 | |

| 为什么 | |
| --- | --- |
| 一个中心，每个状态都经过 Ground | 十四条过渡，而不是每两个状态之间各一条、最多五十六条。从一个状态到另一个（In Air 到 Glide，Climb 到 In Air）会在 Ground 停留一次更新：状态机每次更新只走一条过渡。这是看不出来的：第二次交叉淡化从当前显示的样子开始，见[交叉淡化中途掉头](../animation/animation-blueprint/anim-graph/state-machines.md#交叉淡化中途掉头) |
| Ground 出去的过渡上的 **Priority** | 从最小的开始问，第一个为真的胜出。模式排在姿态前面：按着 **Shift** 踩水的身体同时在游泳和潜行，应该游泳。In Air 排在其他同样离地的模式后面 |
| In Air 用 0.1 | 跳跃应该马上显示出来；其他变化按默认的 0.2 慢慢过渡 |
| 身体做的每件事一个状态，每个状态一个混合空间 | 每个状态只播适合它的东西：Crouch 里是潜行走，Prone 里是爬。速度和方向在混合空间里面混合，而不是靠更多的状态 |
| 状态机后面的 Slot | `dash` 蒙太奇在 `DefaultSlot` 上播放，盖在状态机所在的任何状态之上。见[槽位与组](../animation/montages/slots-and-groups.md#slot-节点) |

搭状态机、状态和规则：[状态机](../animation/animation-blueprint/anim-graph/state-machines.md)。**Blend Poses by Bool**：[混合](../animation/animation-blueprint/anim-graph/blending.md#按布尔混合姿势)。想要起跳和着地，而不是只有一个 In Air 循环，就把[例子：跳跃](../animation/animation-blueprint/anim-graph/state-machines.md#例子：跳跃)里的状态放到它的位置上。

### 混合空间

每个都按[八方向移动](../animation/blend-spaces/index.md#八方向移动)做 `locomotion_8way` 的方式来做：横轴是 **Direction**（方向，−180 到 180，开着 **Wrap Input**（环绕输入）），纵轴是 **Speed**（速度），0 那一行的每个点上都放静止的片段。

| 混合空间 | 静止，速度 0 时 | 移动 | 所在速度 | 为什么是这个速度 |
| --- | --- | --- | --- | --- |
| `locomotion_8way` | `idle` | `walk_*` 2，`trot_*` 4，`run_*`（正前方用 `sprint_forward`）6 | 0 到 6 | 和动画章里搭的一样：行走（4.3）大部分是小跑，疾跑（5.6）大部分是奔跑 |
| `sneak_8way` | `sneak_idle` | 八个 `sneak_*` | 1.3 | **Walk Speed**（行走速度）× **Sneak Multiplier**（潜行倍率） |
| `crawl` | `crawl_idle` | `crawl_forward`、`crawl_left`、`crawl_right`、`crawl_backward` | 0.65 | **Walk Speed** × **Prone Speed Multiplier**（匍匐倍率） |
| `fly` | `fly_hover` | `fly_forward`、`fly_left`、`fly_right`、`fly_backward` | 10.9 | **Flight Speed**（飞行速度）。疾跑飞行（21.8）停在轴的边缘 |

`climb` 只有一个轴 **Climb Speed**（攀爬速度），从 −3 到 3：−3 处是 `climb_down`，0 处是 `climb_idle`，3 处是 `climb_up`。往上爬时读到 4，超出了轴的末端，所以完整地播 `climb_up`。

## 实际表现

| 你做 | 身体 | 状态机 |
| --- | --- | --- |
| 走、疾跑 | 行走 | Ground，沿着速度轴 |
| 跳、从边缘掉下去 | 下落 | In Air，着地后回到 Ground |
| 空中跳跃 | 仍在下落 | In Air：没有新状态 |
| 空中跳跃用完后按 **Space**，穿着鞘翅 | 滑翔 | In Air → Ground → Glide，两次更新 |
| 走进水里 | 游泳，直立 | Swim，`swim_idle`；头在水下疾跑时是 `swim_forward` |
| 走进梯子 | 攀爬 | Climb，上升时是 `climb_up` |
| 在横梁下按住 **Shift** | 潜行 | Crouch |
| 在缝隙前按住 **C**，仍在潜行 | 匍匐 | Crouch → Ground → Prone |
| 在缝隙里松开 **C** | 仍然匍匐：没地方站起来 | Prone，直到出来 |
| **V** | 冲刺蒙太奇 | 不变：Slot 把冲刺显示在它上面 |
| 先潜行，再跳 | 下落，仍在潜行 | Crouch：潜行跳会保持潜行姿势，和 Minecraft 画的一样。想改成 In Air，就加一条以 `Falling` 为规则的 Crouch → In Air |

<!-- check: not seen in game for this page: Fly (creative flight), Swim's swim_forward (the flat stroke), a crouching jump, and letting go of C inside the gap; the rest is in the video above -->


## 坑

| 现象 | 原因 |
| --- | --- |
| 在 `my_character` 上，除了 Ground 之外的状态都不动 | 它是按 Skin 穿的，所以 **Get Owning Movement** 什么也找不到；或者 **Set** 节点接在了 **Branch** 的 **False** 上 |
| `my_first_entity` 从不潜行也不游泳 | 本来就是这样：按 Skin 穿时，它没有 ES 的移动。它自己的状态要按 **Vanilla Player** 的 `Base` 切换，见 [Base](../animation/animation-blueprint/java-updates.md#base) |
| 游泳时播的是潜行 | 在 Ground 的 **Priority** 里，**Crouch** 排在 **Swim** 前面 |
| 冲刺移动了身体，却看不到它的跑动姿势 | 状态机和 **Output Pose** 之间没有 **Slot** |
| 第一人称下往侧面走，播的却是向前走 | Ground 播的是只有向前的混合空间，比如 `locomotion`：第一人称下身体朝向视角，所以需要 `locomotion_8way` 的侧向行走 |
| 滑翔一直张不开 | 没穿鞘翅，或者空中跳跃还没用完：在空中第一次按是跳 |
| 创造模式下快速二段跳，却飞了起来 | 0.3 秒内按两次 **Space** 也是 **Toggle Flight**，见[飞行](./character-movement/stances-and-jumps.md#飞行) |

## 下一步

| 读 | 为了 |
| --- | --- |
| [Java 中的移动](./java/movement.md) | 这些节点背后的每个调用，以及你自己的模式和移动 |
| [Java 中的输入](./java/input.md) | 由模组注册的动作、上下文和输入 |
