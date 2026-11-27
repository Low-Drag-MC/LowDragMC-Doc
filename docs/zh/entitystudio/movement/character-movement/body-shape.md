# 身体形状

**Body Shape**（身体形状）组件设定实体自己的碰撞箱：Minecraft 让它在世界里移动、推开别的东西、从它里面往外看的那个箱子。它放着一个站立时的碰撞箱和每种姿态各一个碰撞箱，按身体正在做什么来选，还有每个碰撞箱里眼睛（以及摄像机）的位置。

| | |
| --- | --- |
| 放在 | 带着 **Character Movement**（角色移动）的对象，或它下面的对象。在那里找到的第一个 Body Shape 就是用的那个 |
| 没有 **Character Movement** 驱动身体时 | 什么也不做：实体保留它自己的碰撞箱 |
| 形状 | 从上面看是正方形：**Width**（宽度）也是深度。它不随身体的朝向转。在上方向转过的身体上，它沿着那个上方向立着，见[平台、重力和上方向](./platforms-and-gravity.md) |
| 在世界里的大小 | 它的数值乘以实体的 Minecraft **Scale**（缩放）属性 |
| 默认值 | 原版玩家的尺寸，所以加上它对玩家什么也不改变 |

长身体（马、龙）不能有长的碰撞箱：按躯干定大小，其余部分用 **Collider**（碰撞体）。

## 添加

1. 选中带 **Character Movement** 的对象（在 `my_character` 上是根对象）。
2. **Add Component**（添加组件）→ **Body Shape**。
3. 玩家大小的身体，碰撞箱保持原样；别的身体就改 **Standing**（站立）。

<figure>
<img src="/assets/entitystudio/movement/body-shape-inspector.webp" alt="检视面板里的 Body Shape 组件：Standing、Boxes by Tag 的四行，以及后面的几行">
<figcaption>刚加上的 <b>Body Shape</b>：原版玩家的 <b>Standing</b> 碰撞箱、<b>Boxes by Tag</b>（按标签的碰撞箱）的四行，以及后面的几行。</figcaption>
</figure>

## 每一行

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Standing** › **Width** | 0.6 | 横向的格数，深度也一样。0.05 到 16 |
| **Standing** › **Height**（高度） | 1.8 | 从脚到头顶的格数，整个高度。0.05 到 16。身体要有这么多空间才能用这个碰撞箱：姿态用更矮的一行，它就能钻到更矮的东西下面 |
| **Standing** › **Eye Height**（眼睛高度） | 1.62 | 眼睛和摄像机在脚上方多高。0 到 16 |
| **Boxes by Tag** | 四行，见下 | 站立以外的碰撞箱，身体的移动组件持有对应标签时就用那一个 |
| **Override Step Height**（覆盖台阶高度） | 关 | 开：**Step Height**（台阶高度）代替实体自己的台阶高度。关：身体照样能迈上它原来能迈上的高度（玩家 0.6） |
| **Step Height** | 0.6 | **Override Step Height** 开着时，身体不用跳就能迈上多高，单位是格。0 到 4 |
| **Collision Preset**（碰撞预设） | **Body** | 攻击、追踪或重叠向碰撞层询问时，碰撞箱怎么回答，而且只在身体没有活着的体积（受击盒）回答同一个问题时才用。行走不受它影响。预设和碰撞体一起在战斗章里讲 |
| **Physics Collision**（物理碰撞） | 开 | 碰撞箱和世界里的刚体会不会相碰：箱子和布娃娃会挡住它、托着它、推开它。关掉后两者互相穿过：角色的布娃娃接管时，游戏就是这么做的。见[刚体](./rigid-bodies.md) |
| **Can Character Step Up On**（可被迈上） | **No** | 生物或玩家能不能迈上这个身体的任何部分：它的碰撞体、刚体、布娃娃。**No**（不能）：哪个部分都迈不上去，角色的身体就应该这样。**Yes**（能）或 **(Owner)**（拥有者决定）：每个部分按它自己的设置。只管迈台阶：跳上去的身体怎样都能站在上面 |
| **Dynamic Obstacle**（动态障碍） | 关 | 路径要不要绕开这个身体：它下面的地面变成一个跟着它走的障碍区域 |
| **Use Default Obstacle Area**（使用默认障碍区域） | 开 | 障碍的区域是 Obstacle 区域。关：用 **Obstacle Area Override** |
| **Obstacle Area Override**（障碍区域覆盖） | 空 | 不用默认值时用的区域。空：没有障碍 |

三个导航相关的行只对会寻路的生物有用，在 AI 章里讲。

## Boxes by Tag

每一行是一个碰撞箱（**Width**、**Height**、**Eye Height**）加上 **While Holding**（持有标签时）：移动组件必须持有这个标签，身体才用这个碰撞箱。

| **While Holding** | 宽度 | 高度 | 眼睛高度 | 什么时候用 |
| --- | --- | --- | --- | --- |
| `mover.is_gliding` | 0.6 | 0.6 | 0.4 | 滑翔 |
| `mover.stance.is_swimming` | 0.6 | 0.6 | 0.4 | 平躺游泳：在水下疾跑，见[平躺游泳](./stances-and-jumps.md#平躺游泳)。涉水或踩水时，身体保持站立的碰撞箱 |
| `mover.stance.is_prone` | 0.6 | 0.6 | 0.4 | 匍匐 |
| `mover.stance.is_crouching` | 0.6 | 1.5 | 1.27 | 潜行 |

| 规则 | |
| --- | --- |
| 第一行胜出 | 从上往下，第一个标签被移动组件持有的那一行就是碰撞箱。潜行着平躺游泳的身体用游泳的碰撞箱。拖动一行的把手可以重新排序 |
| 一个都没持有 | **Standing** |
| 只算移动自己的标签 | 模式的标签，身体持有的潜行、匍匐和划水标签，以及正在运行的修饰器或分层移动的标签。从移动外部加的标签不算，所以服务端和玩家的游戏总是得到同一个碰撞箱。见[标签和事件](../moves/tags-and-events.md#标签) |
| 新的一行 | **+** 加一份没有标签的 **Standing** 副本。没有标签的行永远不会被用到 |
| 变大需要空间 | 变小总是马上发生。更大的碰撞箱只有放得下时才会用上：在矮天花板下潜行的身体会一直潜行着，用潜行的速度、持有潜行标签，直到有空间站起来。见[在天花板下松开](./stances-and-jumps.md#在天花板下松开) |
| 从不潜行的身体 | 删掉潜行那一行：它潜行时保持站立的碰撞箱 |
| 别的模组加的模式 | 给那个模式的标签加一行 |

身体画出来的姿势另外跟着姿态走：潜行画 Minecraft 的潜行姿势，匍匐和平躺游泳画它的游泳姿势，滑翔画它的鞘翅姿势。睡觉和死亡保留 Minecraft 自己的碰撞箱和姿势。

匍匐碰撞箱的实际用法（钻过一格高的洞），见[跳跃和姿态](./stances-and-jumps.md)。

## 控制柄

场景会画出碰撞箱。它在场景的 **Gizmos**（控制柄）菜单里的条目是 **Body Shape**，有 **Visible**（可见）和 **Show All**（全部显示），见[控制柄](../../editor/scene-view.md#gizmos（辅助图形）)。

| 选中 | 画出 |
| --- | --- |
| 带 Body Shape 的对象 | 白色的碰撞箱，以及 **Eye Height** 处一个红色方框：和游戏里 **F3 + B** 用的颜色一样 |
| 展开列表时 **Boxes by Tag** 的一行 | 那一行的碰撞箱，白色和红色，后面是淡灰色的站立碰撞箱 |
| 别的对象，开着 **Show All** | 站立的碰撞箱，淡灰色 |

不管 Body Shape 在哪个对象上，它都画在预制体的原点，也就是实体站的地方：游戏放碰撞箱的同一个位置。

<figure>
<img src="/assets/entitystudio/movement/body-shape-gizmo.webp" alt="选中了 Boxes by Tag 的潜行那一行：场景用白色画出它 1.5 高的碰撞箱和红色的眼睛方框，后面是淡淡的站立碰撞箱">
<figcaption>点一下潜行那一行字段旁边的地方选中它：它 1.5 高的碰撞箱是白色，眼睛方框是红色、在 1.27，后面是淡灰色的 1.8 高站立碰撞箱。</figcaption>
</figure>

在游戏里，**F3 + B** 画出实体的碰撞箱，也就是这个箱子：看着它在身体潜行时缩小。

## Step Height

**Override Step Height** 关着时，身体能迈上实体自己能迈上的高度：玩家是 0.6。开着时，身体能迈上 **Step Height**，通过 Minecraft 的台阶高度属性实现，这个属性也会传到玩家的游戏里，所以两端迈得一样。关掉组件，实体就恢复它自己的台阶高度。

## 从脚本

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Set Body Size**（设置身体尺寸） | **Tag**（标签）、**Width**、**Height**、**Eye Height** | 改一个碰撞箱的大小：**Tag** 对应的那一行，没有标签就是 **Standing** |
| **Set Body Width**（设置身体宽度）、**Set Body Height**（设置身体高度）、**Set Eye Height**（设置眼睛高度） | **Tag** 和那一个数值 | 同上，只改一个数值 |
| **Get Body Width**（获取身体宽度）、**Get Body Height**（获取身体高度）、**Get Eye Height**（获取眼睛高度） | **Tag** | 设定的碰撞箱，不算身体的缩放。没有对应行的标签返回 0 |
| **Get Scaled Body Width**（获取缩放后的身体宽度）、**Get Scaled Body Height**（获取缩放后的身体高度）、**Get Scaled Eye Height**（获取缩放后的眼睛高度） | **Tag** | 这个身体上的碰撞箱，算上它的 **Scale** |
| **Get / Set Collision Profile Name**（获取 / 设置碰撞预设名称） | 预设的 id，比如 `es:body` | **Collision Preset**。名字为空就什么也不改 |
| **Get / Set Step Height**、**Get / Set Override Step Height**、**Get / Set Physics Collision**、**Get / Set Can Character Step Up On** | 值 | 同名的那几行 |

<!-- check: the property nodes' names (Set Step Height, Set Override Step Height, Set Physics Collision, Set Can Character Step Up On) as the node menu shows them -->

| 规则 | |
| --- | --- |
| 马上生效，不检查空间 | 身体正在用的碰撞箱，一设就变：在天花板下变大，身体可能会卡进天花板里 |
| 行就是检视面板里的那些 | 没有对应行的 **Tag** 什么也不改 |
| 限制在那几行的范围内 | 尺寸 0.05 到 16，眼睛 0 到 16，台阶 0 到 4。不是数的值（除以零）会被拒绝 |
| 每份副本上都要设 | 碰撞箱的任何东西都不会发送：每份副本自己算自己的。在 **Begin Play**（开始运行）或每份副本都会收到的事件里设，永远不要放在 **Switch Has Authority**（按权威端切换）后面，不然玩家的游戏会用一个服务端没有的碰撞箱移动 |

从脚本设的 **Physics Collision** 只改脚本运行的那一端。

## 坑

| 现象 | 原因 |
| --- | --- |
| 身体潜行时碰撞箱不变 | 没有潜行那一行；Body Shape 不在 Character Movement 的对象上或它下面；预制体以 **Skin** 穿着，所以由 Minecraft 移动身体 |
| 身体站不起来 | 上方没有空间：它保持潜行或匍匐，用那个速度，一有空间就站起来 |
| 平躺游泳时潜行那一行从不出现 | 排在前面的一行（`mover.stance.is_swimming`）胜出：行是从上往下读的 |
| 在水里从不出现游泳的碰撞箱 | 身体在涉水或踩水：只有头在水下疾跑时才平躺 |
| 在任何深水里碰撞箱都是矮的，身体却画成直立的 | 那一行填的是模式的标签 `mover.is_swimming`。改选 `mover.stance.is_swimming` |
| 从脚本加的标签不改变碰撞箱 | 只算移动自己的标签 |
| **Set Body Size** 之后玩家被来回拉扯 | 它只在服务端运行了。在每份副本上都设 |
| 加了 Body Shape，身体能迈上的高度没变 | **Override Step Height** 关着 |
| 长条生物的碰撞箱从侧面伸出来 | 碰撞箱是正方形的：按躯干定大小，其余部分用碰撞体 |
