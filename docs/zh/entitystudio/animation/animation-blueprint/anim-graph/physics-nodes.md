# 物理节点：动画动力学和刚体

有两个骨骼控制节点不是去求解骨骼，而是模拟骨骼：骨骼会摆动、滞后，再在动画后面慢慢停稳。它们和别的骨骼控制节点一样放在动画图表里（**Add Node › Pose › Skeletal Controls**，添加节点 › 姿势 › 骨骼控制），所以可以淡入淡出，可以安排它在姿势里的先后，也可以只让状态机里的某些状态用到它。

| | **Anim Dynamics**（动画动力学） | **Rigid Body**（刚体） |
| --- | --- | --- |
| 模拟 | 一条骨骼链（或一根骨骼） | 一个 **Physics Asset**（物理资产）的刚体 |
| 设置在哪 | 全在节点上：刚体、限制、力 | 在物理资产里；节点只决定怎么运行 |
| 会碰到 | 它自己的限制球和限制平面 | 资产里的刚体，还可以选择碰方块和实体 |
| 用来做 | 辫子、尾巴、腰包、耳环 | 由多个刚体组成的头发和布料、松动的部件、整个布娃娃 |
| 共用设置 | **Alpha** 和 **Performance**（性能），见[共用设置](./skeletal-controls.md#共用设置) | **Alpha** 和 **Performance**，见[共用设置](./skeletal-controls.md#共用设置) |

## 动画动力学

在一条骨骼链上跑一个小型物理模拟：骨骼链跟着身体走，在身体后面摆动。把它连在产生身体姿势的东西和 **Output Pose**（输出姿势）之间。

这个节点上的所有长度都以格为单位，不管模型导出时用的是什么单位。

| 引脚 | 类型 | 未连线时 | 作用 |
| --- | --- | --- | --- |
| **Source**（源） | 姿势 | | 骨骼链挂在上面的那个姿势 |
| **Alpha** | 数值 | 1 | 模拟结果用多少，0 到 1。按 **Alpha Input Type**（Alpha 输入类型），它也可以换成一个 **Enabled**（启用）开关，或者根本没有引脚 |
| **Pose**（姿势，输出） | 姿势 | | |

Anim Dynamics 有每个骨骼控制节点都有的 **Alpha** 和 **Performance** 两个分类：**Alpha Input Type** 选择由什么驱动它的强度（一个数、一个带淡入淡出的开关，或者一条曲线），**LOD Threshold**（LOD 阈值）让它在超过某个屏幕大小档位后停下（默认 -1，每一档都运行）。见[共用设置](./skeletal-controls.md#共用设置)。

选中节点时，两根骨骼在检视面板的最上面；节点的标题写着第一根：在带尾巴的模型上是 `Anim Dynamics: tail_01`。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bound Bone**（绑定骨骼） | 空 | 骨骼链的顶端，也是第一根被模拟的骨骼。它留在动画放的位置，可以自由转动；下面的一切都挂在它上面 |
| **Chain End**（链末端） | 空 | 骨骼链的底端。留空时沿骨架一直往下，到绑定骨骼下面的最后一根骨骼，辫子或尾巴通常就要这样 |

其余设置分在八个分类里。很少打开的分类默认收起。

```mermaid
flowchart LR
    A["Setup"] --> B["Body Definitions"]
    B --> C["Physics Parameters"]
    C --> D["Sim Space Settings"]
    D --> E["Spherical Limits"]
    E --> F["Planar Limits"]
    F --> G["Forces"]
    G --> H["Advanced"]
```

### 设置

哪些骨骼摆动，在谁的空间里模拟。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Chain**（链） | 开 | 模拟从 **Bound Bone** 到 **Chain End** 的每根骨骼。关掉时只模拟绑定骨骼，作为一个刚体：腰包、铃铛、耳环 |
| **Simulation Space**（模拟空间） | Component | 骨骼链在哪个空间里模拟，见下 |
| **Relative Space Bone**（相对空间骨骼） | 空 | **Simulation Space** 为 **Bone Relative**（相对骨骼）时，用哪根骨骼的空间 |

| Simulation Space | 骨骼链模拟在 | 怎么感受身体的移动和转向 |
| --- | --- | --- |
| **Component**（组件） | 骨架自己的空间 | 由 Physics Parameters（物理参数）和 Sim Space Settings（模拟空间设置）里的设置作为力加进来 |
| **Actor** | 预制体的空间 | 同上，另外还有骨架在预制体里的偏移 |
| **World**（世界） | 世界的空间 | 不加任何力：只有固定住的顶端拖着骨骼链走 |
| **Root Relative**（相对根骨骼）/ **Bone Relative** | 一根骨骼的空间 | 跟着这根骨骼走；只通过 **Sim Space Angular Alpha**（模拟空间角 Alpha）感受它的转动 |

### 刚体定义

骨骼链上每根骨骼一个刚体。这个列表自动跟着骨骼链走：填好 **Bound Bone** 和 **Chain End**，中间的每根骨骼都会有一行，从第一行复制而来，以骨骼名作标题。行不能手动添加、删除或调整顺序。展开一行，设置这根骨骼能弯多少、有多粗。

| 行里的设置 | 默认 | 作用 |
| --- | --- | --- |
| **Constraint Setup**（约束设置）› **Angular Constraint Type**（角约束类型） | Cone | 骨骼能从动画给的位置转开多远：**Cone**（圆锥）在每个方向上用同一个半角，**Angular**（角度）按每根轴分别设范围（「左右可以，上下一点，自转不行」） |
| **Constraint Setup** › **Cone Angle**（锥角） | 30 | （Cone）能转多远，单位是度。越小越硬：0 时骨骼链几乎不动。30 适合辫子；60 适合松垂的尾巴。它是一堵墙，不是弹簧：单靠它，骨骼链会一直下垂，碰到这个角度就停在那里 |
| **Constraint Setup** › **Twist Axis**（扭转轴） | X Axis | （Angular）骨骼自身哪根轴顺着骨骼：绕它转是扭转，绕另外两根轴转是摆动 |
| **Constraint Setup** › **Angular Limits Min**（角度限制最小值）/ **Max** | 0, 0, 0 / 0, 0, 0 | （Angular）绕骨骼每根轴的范围，单位是度。最小值等于最大值就锁住这根轴；扭转总会被拉回 0 |
| **Constraint Setup** › **Linear X** / **Y** / **Z Limit Type**（线性 X / Y / Z 限制类型） | Limited | 关节能不能沿这根轴滑动。**Limited**（受限）把它限制在轴的最小值和最大值之间（范围为 0 就是普通的球关节）；**Free**（自由）放开它，要靠 **Linear Spring Constant**（线性弹簧常数）把它拉回来 |
| **Constraint Setup** › **Linear Axes Min**（线性轴最小值）/ **Max** | 0, 0, 0 / 0, 0, 0 | 受限的轴能从关节滑开多远 |
| **Collision**（碰撞）› **Collision Type**（碰撞类型） | Custom Sphere | 刚体碰到限制球或限制平面时算多大：**Center of Mass**（质心，没有大小）、**Custom Sphere**（自定义球体，用下面的半径）、**Inner Sphere**（内球体，盒子里最大的球）、**Outer Sphere**（外球体，包住盒子的最小的球） |
| **Collision** › **Sphere Collision Radius**（球体碰撞半径） | 0.06 | 刚体碰限制时的半径；对自动贴合骨骼的盒子来说，也是盒子厚度的一半。越粗越不容易扭转，离限制也越远 |
| **Box Extents**（盒体范围） | 0, 0, 0 | 刚体惯性所用盒子的完整宽度，按骨骼自身的轴。三个都是 0 时盒子贴合骨骼：和骨骼一样长，和半径一样粗 |
| **Local Joint Offset**（局部关节偏移） | 0, 0, 0 | 刚体中心离关节多远，按骨骼自身的轴。0 时挂在顺着骨骼半根骨骼长的位置 |

::: warning 每个刚体有多长
自动贴合的盒子（以及默认的 **Local Joint Offset**）需要一个顺着骨骼的长度。每个刚体从骨骼链上的下一根骨骼取这个长度；最后一个刚体从它骨骼的第一个子骨骼取，即使那根在 **Chain End** 之下。下面什么都没有的骨骼借用上面那个刚体的长度和方向；如果只有一根这样的骨骼（没有子骨骼的绑定骨骼），就退回用它自己的 +Y。借来的或退回的长度至少是 **Sphere Collision Radius** 的两倍。给这样的骨骼单独设好 **Box Extents** 和 **Local Joint Offset**。
:::

### 物理参数

骨骼链受到什么。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Gravity Scale**（重力倍率） | 1 | 骨骼链受多少世界重力。0 是失重；负数让它往上飘 |
| **Use Gravity Override**（使用重力覆盖） | 关 | 用 **Gravity Override**（重力覆盖）代替世界重力：比如一条往侧面掉的骨骼链 |
| **Gravity Override** | 0, 0, 0 | 要用的重力，单位是格/秒²，仍会乘以 **Gravity Scale**。世界本身的重力是 0, −32, 0 |
| **Gravity Override In Sim Space**（在模拟空间中覆盖重力） | 关 | 按模拟空间的轴读覆盖的重力：一个跟着角色转的「下」 |
| **Angular Spring Constant**（角弹簧常数） | 0 | 每根骨骼被拉回动画位置的力度；大于 0 就生效。为 0 时重力总是赢，骨骼链挂在圆锥限制上。把它调大，直到骨骼链跟动画跟得够紧，再往回调，直到它又能摆起来 |
| **Linear Spring Constant** | 0 | 每个刚体被拉回动画位置的力度。线性限制为 **Free** 的关节需要它；球关节不需要 |
| **Component Linear Acc Scale**（组件线性加速度缩放） | 1 | 身体的加速度有多少会甩动骨骼链：起跑时尾巴被落在后面，停下时它往前甩 |
| **Component Linear Vel Scale**（组件线性速度缩放） | 0 | 身体的速度有多少会把骨骼链往后推。匀速奔跑时没有加速度，所以是它让尾巴在奔跑的身体后面飘起来 |
| **Component Applied Linear Acc Clamp**（组件施加线性加速度钳制） | 200 | 上面两项加起来最多能加进多少，单位是格/秒²。别动它：一次传送就是一帧里的巨大速度 |

### 模拟空间设置

身体的转动有多少会传到骨骼链上。默认关闭：骨骼链跟着身体一起转，就像身体的一部分。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Sim Space Angular Alpha** | 0 | 身体的转动有多少会甩动骨骼链。调高后，原地转身会把骨骼链甩出去 |
| **External Angular Velocity**（外部角速度） | 0, 0, 0 | 模拟空间一个恒定的转动，单位是弧度/秒，绕世界轴。只通过 **Sim Space Angular Alpha** 起作用 |
| **Max Angular Velocity**（最大角速度） | 40 | 告诉骨骼链的转动速率的上限，弧度/秒 |
| **Max Angular Acceleration**（最大角加速度） | 400 | 这个速率能变多快的上限，弧度/秒² |

::: warning 甩鼠标
甩一下鼠标，Minecraft 的身体在一个 tick 里就能转几十度（大约每秒三十弧度），甩出去的力度随它的平方增长。玩家操控的东西上，**Sim Space Angular Alpha** 要保持在低值。
:::

### 球形限制

骨骼链被挡在外面、或被关在里面的球。**+** 添加一行。

| 行里的设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone**（骨骼） | 空 | 球跟着哪根骨骼。留空：骨架的原点 |
| **Offset**（偏移） | 0, 0, 0 | 球在哪，按那根骨骼自己的空间 |
| **Radius**（半径） | 0.25 | 球多大。骨骼链离球心至少这么远，再加上它自己的半径 |
| **Inner**（内侧） | 关 | 把骨骼链关在球里，像牵绳：骨骼链可以摆，但离锚点不能超过这个距离 |

### 平面限制

骨骼链只能待在其中一侧的平面：尾巴下面的地板，马尾后面的背。**+** 添加一行。

| 行里的设置 | 默认 | 作用 |
| --- | --- | --- |
| **Bone** | 空 | 平面跟着哪根骨骼。留空：骨架的原点 |
| **Offset** | 0, 0, 0 | 平面上的一个点，按那根骨骼自己的空间 |
| **Normal**（法线） | 0, 1, 0 | 平面朝哪边，按那根骨骼的空间。骨骼链保持在这一侧 |

### 力

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **External Force**（外力） | 0, 0, 0 | 每一节上恒定的推力，世界空间，单位是格/秒²：持续的风或水流。世界里没有可以读的风，所以要风就用它 |

### 高级

很少改的设置。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Linear Damping**（线性阻尼） | 0.7 | 骨骼链每秒损失多少移动。骨骼链看起来发飘、停得慢时调高；头发这类轻的东西调低 |
| **Angular Damping**（角阻尼） | 0.7 | 对转动也一样。各节绕自身长度晃动、而不是像链子那样摆动时调高 |
| **Angular Bias Override**（角偏差覆盖） | 0.3 | 刚体越过限制后，每个求解步把它拉回来的力度。越高弹回越猛，可能抖动；越低骨骼链会先沉过圆锥 |
| **Num Solver Iterations Pre Update**（更新前求解器迭代次数） | 4 | 移动刚体前求解器算多少遍。越多越硬，开销也越大 |
| **Num Solver Iterations Post Update**（更新后求解器迭代次数） | 1 | 移动之后算的遍数，用来防止接触抖动。通常 1 就够 |
| **Substep Rate**（子步频率） | 60 | 不管帧率多少，模拟每秒走多少步。故意固定：否则骨骼链在更快的机器上会停成不一样的样子，而且没人会发现 |
| **Reset Distance**（重置距离） | 4 | 骨骼链离动画位置多远就被拉回原位：传送、骑乘、换模型 |
| **Do Update**（执行更新） | 开 | 模拟走不走。关掉就把骨骼链冻在原地 |
| **Do Eval**（执行求值） | 开 | 节点写不写任何东西。关掉就让动画原样通过，和 Alpha 0 一样，只是由资产里的设置决定，而不是由引脚 |

::: tip 骨骼链炸开
同一个弹簧放在短骨骼上比放在长骨骼上硬得多：惯性随长度的平方变化。骨骼链炸开时，通常要的是更小的步长（更高的 **Substep Rate**），而不是更软的弹簧。
:::

### 调一条骨骼链

1. 先调 **Cone Angle**：骨骼链能离开动画垂多远。
2. 加大 **Angular Spring Constant**，直到它跟动画跟到你想要的程度。
3. 用 **Linear Damping** 和 **Angular Damping** 让它稳下来。
4. 要骨骼链在奔跑的身体后面飘起来，调高 **Component Linear Vel Scale**。
5. 在它会穿过的骨骼上，用 **Spherical Limits**（球形限制）或 **Planar Limits**（平面限制）里的一行把它挡在身体外面。

## 刚体

在姿势上模拟一个物理资产的刚体。设为 **Simulated**（模拟）的刚体会摆动；其余的跟着动画；只有被模拟的骨骼会写回去。节点自己没有指定资产时，模拟 Animation Blueprint 组件上的那个（它的 **Physics Asset** 一行）。

| 引脚 | 类型 | 未连线时 | 作用 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **External Force** | 向量 | 0, 0, 0 | 作用在每个被模拟刚体上的力，世界空间。一开始就是引脚 |
| **Alpha** | 数值 | 1 | 见 [Alpha](./skeletal-controls.md#alpha) |
| **Pose**（输出） | 姿势 | | |

还可以做成引脚的：**Override Physics Asset**（覆盖物理资产）、**World Gravity**（世界重力）、**Component Linear Acc Scale**、**Component Linear Vel Scale**、**Sim Space Settings** 的每一行、**Transfer Bone Velocities**（传递骨骼速度）。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Override Physics Asset** | 无 | 要模拟的物理资产。为无时用组件上的（见下） |

### 设置

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Default To Skeletal Mesh Physics Asset**（默认使用骨骼网格体的物理资产） | 开 | 没有 **Override Physics Asset** 时，模拟 Animation Blueprint 组件上设的 **Physics Asset**。在物理资产编辑器的预览里，就是正在编辑的那个资产 |
| **Use Default As Simulated**（把“默认”当作模拟） | 关 | **Physics Type**（物理类型）为 **Default**（默认）的刚体也模拟。关掉时它们跟着动画，只有 **Simulated** 刚体会摆动 |
| **Override World Gravity**（覆盖世界重力） | 关 | 用 **World Gravity** 代替世界的重力 |
| **World Gravity** | 0, 0, 0 | 覆盖开着时用的重力，格/秒²，世界空间。Minecraft 的是 0, −32, 0 |
| **External Force** | 0, 0, 0 | 作用在每个被模拟刚体上的力，世界空间：一阵风、一股拉力。越重的刚体动得越少 |
| **Component Linear Acc Scale** | 0, 0, 0 | 角色的速度变化有多少会让刚体感受到，按轴分开。这是做 Sim Space Settings 那件事的旧办法：别两个一起用。World Space 下无效 |
| **Component Linear Vel Scale** | 0, 0, 0 | 角色的速度有多少会把刚体往后拖，按轴分开。旧办法，同上 |
| **Component Applied Linear Acc Clamp** | 100, 100, 100 | 上面两项最多能加多少，按轴分开。每个轴都是 0 表示不限制 |
| **Sim Space Settings** | 收起的分组 | 见下 |
| **Base Bone**（基骨） | 空（根骨骼） | **Base Bone Space**（基骨空间）跟着移动的骨骼 |
| **Simulation Space** | Component Space | **Component Space**（组件空间）跟着角色移动：角色的走动和转向只通过 Sim Space Settings 传给刚体。**World Space**（世界空间）留在世界里：角色移动时刚体落在后面，头发和布料就是这样摆起来的。**Base Bone Space** 跟着 **Base Bone** 移动 |
| **Transfer Bone Velocities** | 关 | 模拟开始或重新开始时，刚体带上动画给它们的速度，这样切到物理时不会猛地一跳 |
| **Freeze Incoming Pose On Start**（开始时冻结输入姿势） | 关 | 一旦运行，就把输入姿势定住：没有刚体的骨骼不再播放动画，由物理接管，像布娃娃那样 |
| **Clamp Linear Translation Limit To Ref Pose**（按参考姿势夹紧线性平移限制） | 关 | 位置锁定在上一个刚体上的刚体，一旦比开始时远出大约十分之一，就被拉回来 |
| **World Space Minimum Scale**（世界空间最小缩放） | 0.01 | World Space 下，缩放比这个还小的角色什么都不模拟 |
| **Evaluation Reset Time**（求值重置时间） | 0.01 | 多少秒没被求值（在屏幕外、所在状态没进入）后，刚体从动画重新开始。0 表示永不 |
| **Simulation Timing**（模拟时机） | Default | **Synchronous**（同步）在计算姿势时步进，结果就在同一帧里。**Deferred**（延迟）在旁边同时步进，结果晚一帧显示，这样这一帧不用等它。**Default** 就是 Synchronous |

### 模拟空间设置

模拟空间自身的移动有多少会让刚体感受到。默认关闭，即 **World Alpha**（世界 Alpha）为 0：这时在 Component Space 下，刚体跟着角色移动，像是用螺栓固定在角色身上，只会因为动画而摆动。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **World Alpha** | 0 | 空间的移动有多少传到刚体上，0 到 1。0 会关掉下面所有行 |
| **Velocity Scale Y**（Y 方向速度比例） | 1 | 上下方向的移动（跳跃、下落、下蹲）传过去多少 |
| **Damping Alpha**（阻尼 Alpha） | 1 | 每个刚体自己的阻尼在多大程度上让它逆着空间的速度被拖住，这样在空间里静止的刚体，会像在世界里静止的刚体那样落在后面 |
| **Max Linear Velocity**（最大线速度） | 100 | 空间最快被当作移动多快，格/秒 |
| **Max Angular Velocity** | 10000 | 最快被当作转多快，弧度/秒 |
| **Max Linear Acceleration**（最大线加速度） | 100 | 传过去的最剧烈的速度变化，格/秒² |
| **Max Angular Acceleration** | 10000 | 传过去的最剧烈的转动变化，弧度/秒² |
| **External Linear Drag**（外部线性阻力） | 0, 0, 0 | 作用在每个刚体整体速度上的空气阻力，按轴分开：就像空间在静止的空气里穿行 |
| **External Linear Velocity**（外部线速度） | 0, 0, 0 | 空间当作自己有的一个速度，世界空间：持续的风。World Space 下也有效 |
| **External Angular Velocity** | 0, 0, 0 | 空间当作自己有的一个转动，弧度/秒 |

### 碰撞设置

刚体除了彼此之外还会碰到什么。每个刚体碰哪些种类的东西，在物理资产里的刚体上勾选。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Enable World Geometry**（启用世界几何） | 关 | 把角色周围的世界（方块、刚体、其他实体）收集进模拟，让刚体被它们推动。关掉就省下收集的开销 |
| **Cached Bounds Scale**（缓存范围比例） | 1.2 | 世界收集到刚体之外多远，按刚体大小的倍数，这样不用每帧重新收集。1 到 2 |
| **Force Disable Collision Between Constraint Bodies**（强制关闭约束两端的碰撞） | 关 | 关节连着的任意两个刚体都不碰撞，不管关节怎么设。只在这个节点里生效：资产保持原样 |
| **Allow CCD**（允许 CCD） | 关 | 资产里设成连续碰撞的刚体，在这里也用连续碰撞。有开销，头发很少动得快到需要它 |

::: warning
- 在 **Component Space** 下且 **World Alpha** 为 0 时，刚体跟着角色一起走：走路不会让它们摆动。要头发或布料拖在后面，用 **World Space**，或调高 **World Alpha**。
- 没开 **Enable World Geometry** 时，刚体会穿过方块。
- **Deferred** 对这一帧更省，但总是晚一帧。
:::

### 使用刚体节点，一步一步

1. 给骨架一个 **Physics Asset**，把要摆动的刚体设为 **Simulated**（物理资产在物理章里讲），然后把它放到 **Animation Blueprint**（动画蓝图）组件的 **Physics Asset** 一行，或节点的 **Override Physics Asset** 上。
2. 在动画图表里，在 Slot 之后加一个 **Rigid Body**，往 **Output Pose** 连。
3. 要头发或布料在角色移动时拖在后面：**Simulation Space** 设为 **World Space**，或者保持 **Component Space**，调高 **Sim Space Settings** › **World Alpha**。
4. 只有刚体必须搭在方块上、或要被实体推动时：打开 **Enable World Geometry**。
5. 在预览里打开 **Gizmos**（控制柄）→ **Rigid Body**：被模拟的刚体画成橙色，跟着动画的画成蓝色。在游戏里，调试器的 **Rigid bodies**（刚体）一行显示有多少刚体在模拟、它们一帧花多少。

<!-- check: link the Physics chapter's physics asset page once it exists -->
<!-- media: video, rigid-body-steps, a rig with a Physics Asset whose hair or cloth bodies are Simulated: Rigid Body added after the Slot, Gizmos → Rigid Body on, Simulation Space switched from Component Space to World Space while the preview walks: the orange bodies start to trail -->


## 在哪运行，什么时候重新开始

| | **Anim Dynamics** | **Rigid Body** |
| --- | --- | --- |
| 运行在 | 计算姿势的地方：每个玩家自己的游戏，以及编辑器的预览 | 一样：每个玩家自己的游戏，以及编辑器的预览。从不在服务端运行 |
| 关掉它的方式 | **Alpha** 0 和 **LOD Threshold**、**Do Update** 关（冻住）、**Do Eval** 关（让姿势原样通过） | **Alpha** 0 和 **LOD Threshold**；组件的 **Disable Rigid Body Anim Node**（禁用刚体动画节点）；每个玩家自己在 `config/es-client.toml` 里设 `rigidBodyNodes = false` |
| 重新开始 | 它的分支重新开始时，比如进入它的状态、混合的 **Reset Child On Activation**（激活时重置子节点）生效；以及骨骼链离动画位置超过 **Reset Distance** 时 | 身体在一个 tick 里移动超过 8 格、或它的移动报告了一次传送时，刚体跟着身体一起带过去。物理资产改变时、超过 **Evaluation Reset Time** 没被求值后、以及脚本调用 **Reset Anim Instance Dynamics** 时，重新开始 |

**Disable Rigid Body Anim Node** 见[组件](../component.md#骨架)，各自的开销见[调试与性能](../debugging-and-performance.md#每个节点的开销)。

## 控制柄

两个节点都在动画蓝图编辑器的预览里绘制，在 **Gizmos** 菜单的 **Anim Dynamics** 和 **Rigid Body** 两行下。每个只画图表里选中的那个节点，除非勾上 **Show All**（全部显示）。

| 控制柄 | 画出 |
| --- | --- |
| **Anim Dynamics** | 每个刚体画在模拟放的位置，是它自己的盒子，带一条连到它所挂关节的线；限制球和限制平面画成淡红色。没有模拟的地方（预制体编辑器）按制作时的样子画刚体，青色 |
| **Rigid Body** | 刚体画在模拟放的位置：被模拟的橙色，跟着动画的蓝色；每个关节画成从两个刚体引出的黄线 |

骨骼链画在模拟放的位置，而不是动画放的位置：两者的差别就是效果。
