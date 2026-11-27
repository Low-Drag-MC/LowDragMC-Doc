# 刚体

箱子、木板、盖子和布娃娃都是世界物理里的刚体：带 **Rigid Body**（刚体）和碰撞体的预制体。**Character Movement**（角色移动）的 **Rigid Bodies**（和刚体的关系）这一行说明角色对它们来说是什么：被它们挡住的东西、像 Minecraft 生物那样推开它们的东西，或者本身就是一个刚体。怎么搭这些刚体是物理章的内容。

## 三种设置

| **Rigid Bodies** | 角色 | 箱子和木板 | 多人游戏中 | 用于 |
| --- | --- | --- | --- | --- |
| **Walls (default)**（刚体是墙，默认） | 被它们挡住，就像被墙和地板挡住；站在会动的刚体上时被带着走 | 毫无感觉：角色不给它们施加任何力 | 箱子在服务端和玩家的游戏里把身体挡在同一个位置：没有纠正 | 大多数角色 |
| **Pushes (as a vanilla entity)**（用身体形状推，像原版实体） | 用碰撞箱推它们，和 Minecraft 生物一样，它的重量会压在它站着的那个上 | 被走过来撞到时会滑开；木板在它脚下会翘起 | 每一端有自己的物理。只由服务端移动的身体（AI、boss）像生物一样推；玩家的身体在服务端推出不同结果的地方会被纠正 | 应该把道具推到一边的生物和 boss |
| **Physics backend (a rigid body)**（物理后端，身体是刚体） | 本身就是一个刚体，由物理移动 | 被推开、被压下去、它从上面起跳时被踢开 | 玩家的游戏在服务端之前就算出身体和它周围的刚体，在服务端结果不同的地方重新跑一遍物理 | 应该能推箱子、踩得木板摇晃、感觉到脚下道具的玩家 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/rigid-bodies.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/rigid-bodies.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/rigid-bodies.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/rigid-bodies.en.vtt" srclang="en" label="English">
</video>
<figcaption>每种一个箱子：<b>Walls</b> 挡住身体；<b>Pushes</b> 把箱子往前推着滑（在玩家自己的游戏里，它按服务端移动它的样子移动，慢一点点，所以身体一开始看起来像走进了箱子里）；<b>Physics backend</b> 跑着撞上去，把它撞开。</figcaption>
</figure>

## 物理后端怎样移动身体

移动模式还是那些；它们要求的东西交给物理去做。

| | |
| --- | --- |
| 在地面上 | 一个关节把身体在它站的东西上推向模式想要的速度，力不超过这个 tick 内能达到它所需的。一个弹簧让它保持在地面上方台阶高度处，并往下压它站着的东西 |
| 在其他任何模式里 | 它的速度就是模式要求的速度 |
| 离开地面 | 给它离开的东西一个冲量：从木板上起跳会把木板踢一下 |
| 它站着的东西 | 通过关节带着它走、带着它转。它没有自己的平台：**Get Movement Base**（获取移动基座）返回没有，**On Based Movement Applied**（基座移动应用时）也不会触发 |
| 它的形状 | 一个和碰撞箱一样宽、一样高的胶囊体，浮在台阶高度处；碰撞箱改变时（比如潜行）重新生成 |
| 它的质量 | 实体的质量；潜行不会让它变轻 |
| 斜坡 | 能站在最陡 45° 的地面上 |

| 限制 | |
| --- | --- |
| 在哪里运行 | 在服务端，以及操控这个身体的玩家的游戏里。其他每个玩家看到的是服务端的帧 |
| 骑乘 | 身体骑着东西时，它不是刚体：由它的载具移动它 |
| 极小的碰撞箱 | 宽度小于 0.05 格或高度小于 0.1 格的碰撞箱，仍然用普通的移动 |

## 其他组件上的行

| 行 | 在 | 在这里的作用 |
| --- | --- | --- |
| **Physics Collision**（物理碰撞） | **Body Shape**（身体形状） | 关：角色和刚体互相穿过，不管 **Rigid Bodies** 怎么设。角色的布娃娃接管时，游戏就是这么做的。见[身体形状](./body-shape.md) |
| **Can Character Step Up On**（可被迈上） | **Body Shape** | 别的身体能不能迈上这个角色自己的部件 |
| **Can Character Step Up On** | 箱子的 **Collider**（碰撞体） | **Yes**（能，碰撞体的默认值）：比台阶高度矮的箱子像台阶一样能迈上去。**No**（不能）：它挡住角色，或者在 **Pushes** 下被推着走。打算让人推的矮箱子，设成 **No** |

站在会动的刚体（升降台、甲板）上，见[平台、重力和上方向](./platforms-and-gravity.md)。

## 例子：三个箱子

一个箱子：根对象上有 **Rigid Body**、下面有一个使用 **Physics Actor**（物理 Actor）预设的方形 **Collider** 的预制体。放进世界后，它会下落、落地，像墙一样挡住生物和玩家。

1. 在你面前放三个箱子，再把一块木板横放在一个方块上。
2. 穿着 `my_character` 走向一个箱子：它挡住你。
3. 在 `my_character` 的 **Character Movement** 里，把 **Rigid Bodies** 设成 **Pushes (as a vanilla entity)**，保存，运行 `/es reload`（见[改了预制体之后](../../prefabs/in-the-world.md#改了预制体之后)），再走向一个箱子：它在你前面滑开。
4. 设成 **Physics backend (a rigid body)**，保存，`/es reload`，跑着撞上一个：它被撞开。走上木板：它在你的重量下摇晃。

<!-- check: the crates of steps 2 to 4 were seen in game; the plank rocking was not (seen from behind, walking up it showed no clear tip), nor a low crate with Can Character Step Up On at Yes under Pushes -->

在[仿真](../../editor/simulation.md)里也行：保存，它马上就重新加载。

## 坑

| 现象 | 原因 |
| --- | --- |
| 角色穿过箱子 | 它的 **Body Shape** 上 **Physics Collision** 关着；或者箱子的碰撞体用的预设没有物理（**Hurt Box**（受击盒）、**Trigger**（触发器）），所以箱子没有刚体 |
| 多人游戏中推箱子的玩家被拉回去 | 玩家的身体用了 **Pushes**：每一端按自己的方式推箱子。玩家用 **Physics backend**，或者 **Walls** |
| 角色爬上矮箱子而不是推它 | 箱子的碰撞体对 **Can Character Step Up On** 设的是 **Yes** |
| 骑乘时物理停了 | 正常：骑着东西的身体由它的载具移动 |
| 在移动的甲板上 **Get Movement Base** 返回没有 | **Physics backend**：带着身体走的是物理，不是移动 |
