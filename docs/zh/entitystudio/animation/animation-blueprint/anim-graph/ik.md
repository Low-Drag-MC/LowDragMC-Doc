# IK

IK 节点弯曲一条骨骼链，让它的末端够到一个目标：手放到握把上、脚放到它的 IK 脚部骨骼上、尾巴伸向一个点。它们都是骨骼控制节点，所以怎么添加、位置用哪个空间给、**Alpha**、**Performance**（性能）和预览里的控制柄，都和[骨骼控制](./skeletal-controls.md)里讲的一样。

IK（反向运动学）是倒着算的：从肢体末端应该在哪里，推出它前面的关节要怎么弯。FK（正向运动学）是平常的方向，也就是片段摆一条肢体的方式：每个关节从它的父骨骼转起，一直到末端。所以在设置里，**FK** 骨骼是动画里原本的那根骨骼，**IK** 骨骼是求解器要把肢体弯过去的目标。

| 节点 | 骨骼链 | 目标 | 用来做 |
| --- | --- | --- | --- |
| [Two Bone IK](#双骨骼-ik)（双骨骼 IK） | 正好两根骨骼和它们的末端 | 一个点，以及肘部或膝盖要弯向的一个点 | 手放在把手上、手放在第二个握把上、一只脚踩在台阶上 |
| [Leg IK](#腿部-ik)（腿部 IK） | 列表里的每条腿 | 姿势里已有的一根骨骼（IK 脚） | 脚部放置或步幅扭曲这套设置的最后一步 |
| [FABRIK](#fabrik) | 任意长度 | 一个点 | 伸手够东西：三根骨骼的手臂、吊臂、触手 |
| [CCDIK](#ccdik) | 任意长度，逐个关节 | 一个点 | 会卷曲的骨骼链：尾巴、前倾的脊柱 |
| [Spline IK](#样条-ik)（样条 IK） | 任意长度 | 一条你塑形的曲线 | 平滑弯曲的脊柱、脖子和尾巴 |

**Foot Placement**（脚部放置）、**Stride Warping**（步幅扭曲）和 **Orientation Warping**（朝向扭曲）这几个节点移动 IK 脚部骨骼，**Leg IK** 再把腿弯到这些骨骼上；它们在[脚部与扭曲](./feet-and-warping.md)里讲。

## 双骨骼 IK

弯曲一条两根骨骼的肢体，让它的末端够到执行器。**IK Bone**（IK 骨骼）是肢体的末端（手、脚）；它的父骨骼和祖父骨骼就是弯曲的那两根骨骼。关节目标决定肘部或膝盖朝哪边。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source**（源） | 姿势 | | |
| **Effector Location**（执行器位置） | 向量 | 0, 0, 0 | 肢体末端应该够到的地方，在 **Effector Location Space**（执行器位置空间）里 |
| **Joint Target Location**（关节目标位置） | 向量 | 0, 0, 0 | 肘部或膝盖要弯向的一个点，在 **Joint Target Location Space**（关节目标位置空间）里 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **IK Bone** | 空 | 肢体的末端：手腕、脚踝 |
| **Lower Bone**（下段骨骼） | 空 | 留空：IK 骨骼的两级父骨骼就是这条肢体。IK 骨骼是小腿末端的一个标记点、而不是关节时才设它：这里填小腿，肢体就是小腿和它的父骨骼，标记点永远不会被写入 |
| **IK** › **Allow Stretching**（允许拉伸） | 关 | 目标太远时，让肢体伸长超过自身长度，而不是够不着。关闭时，够不着的目标会让肢体朝它伸直 |
| **IK** › **Start Stretch Ratio**（开始拉伸比例） | 1 | 伸出的距离占肢体长度的比例，超过它就开始拉伸。0.9 会让拉伸平缓地开始 |
| **IK** › **Max Stretch Scale**（最大拉伸缩放） | 1.2 | 肢体最多能变多长：1.2 表示最多长五分之一 |
| **IK** › **Allow Twist**（允许扭转） | 开 | 关闭时，骨骼保留动画给它们的、绕自身轴的扭转：目标移动时膝盖不会跟着转，靠的就是它 |
| **IK** › **Twist Axis**（扭转轴） | 0, 1, 0 | **Allow Twist** 关闭时，用来衡量扭转的骨骼自身轴 |
| **Effector**（执行器） › **Effector Location Space** | Component Space | **Effector Location** 的坐标系。在 **Bone Space** 里，它是相对 **Effector Target**（执行器目标）骨骼的偏移：为零时肢体伸向那根骨骼 |
| **Effector** › **Effector Target** | 空 | 在两种骨骼空间里，**Effector Location** 相对的那根骨骼 |
| **Effector** › **Take Rotation from Effector Space**（从执行器空间获取旋转） | 关 | 末端骨骼取执行器骨骼的旋转（只在骨骼空间下） |
| **Effector** › **Maintain Effector Rel Rot**（保持执行器相对旋转） | 关 | 末端骨骼保持相对上面那根骨骼的旋转，所以脚和小腿的夹角不变。关闭时，它保持在骨架空间里的旋转 |
| **Joint Target**（关节目标） › **Joint Target Location Space** | Component Space | **Joint Target Location** 的坐标系 |
| **Joint Target** › **Joint Target** | 空 | 在骨骼空间里，**Joint Target Location** 相对的那根骨骼。骨架可以在每个膝盖前面放一根骨骼专门干这个 |

::: warning
- 两个引脚都未连线时，是组件空间里的 (0, 0, 0)：两脚之间的地面。新建的节点会把手拉到地上，肘部也朝那里弯。看效果之前先把两个都设好。
- 没有关节限制：目标在膝盖后面会让膝盖反折。Leg IK 的 **Enable Rotation Limit**（启用旋转限制）对两根骨骼的腿（比如 `es_player` 的腿）也没用：它只作用于超过两根骨骼的腿。
:::

**例子：`es_player` 的左手握在右手的握把上**

用于握在 `grip_r` 里的双手武器：

1. 在 Slot 之后添加 **Two Bone IK**。**IK Bone**：`hand_l`（肢体是 `lower_arm_l` 和 `upper_arm_l`）。
2. **Effector Location Space**：**Bone Space**（骨骼空间）；**Effector Target**：`grip_r`。**Effector Location** 为 (0, 0, 0) 时左手会到握把上；用这个引脚在握把自己的坐标系里微调。
3. **Joint Target Location Space**：**Component Space**（组件空间）；**Joint Target Location** (−0.6, 1.0, 0.3)：在它的左后方，让肘部朝外。
4. **Alpha Input Type**（Alpha 输入类型）：**Bool Value**（布尔值）；把一个 Bool 变量 `TwoHanded` 连进 **Enabled**（启用）；**Blend In Time**（混入时间）和 **Blend Out Time**（混出时间）设为 0.15。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/two-bone-ik.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/two-bone-ik.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/two-bone-ik.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/two-bone-ik.en.vtt" srclang="en" label="English">
</video>
<figcaption>在一个播放 <code>hold_right</code> 的蓝图上做第 1 到 3 步，<b>Alpha</b> 是在 0 到 1 之间手动输入的，没有用变量开关。琥珀色三角形是肢体；红线连到关节目标。</figcaption>
</figure>

## 腿部 IK

弯曲每条腿，让它的脚够到它的 IK 脚部骨骼。每个目标都是姿势里已有的一根骨骼，通常是前面的 [Foot Placement](./feet-and-warping.md#脚部放置) 或 [Stride Warping](./feet-and-warping.md#步幅扭曲) 移动过的，所以这个节点自己没有引脚。

Leg IK 分得清膝盖和手肘：有一个最小角度，让腿永远不会折到自己身上；会记住弯曲方向，在腿太直、看不出该往哪弯时使用；有软 IK，让膝盖在完全伸直时不会突然弹直；还有扭转校正，把腿转到和 IK 脚的朝向一致。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

能做成引脚的：**Soft Percent Length**（软化长度百分比）、**Soft Alpha**（软化 Alpha）。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Settings**（设置） › **Reach Precision**（到达精度） | 0.001 | 脚离 IK 骨骼多近才算够到。在这个距离以内的脚不再处理 |
| **Settings** › **Max Iterations**（最大迭代次数） | 12 | 超过两根骨骼的腿的迭代上限。两根骨骼的腿一步就能解出来 |
| **Settings** › **Soft Percent Length** | 1 | 小于 1 时，脚从腿长的这个比例开始柔和地接近完全伸直，膝盖不会突然弹直。1 表示关闭；0.97 是个不错的起点 |
| **Settings** › **Soft Alpha** | 1 | 软化作用多少 |

**Legs**（腿）列表每条腿一行，行标题是它的 FK 脚部骨骼；**+** 添加一行。

| 行设置 | 默认 | 作用 |
| --- | --- | --- |
| **IK Foot Bone**（IK 脚部骨骼） | 空 | 目标：脚要放到的骨骼。移动它的节点决定了脚去哪里 |
| **FK Foot Bone**（FK 脚部骨骼） | 空 | 要弯曲的那条腿的脚。这条腿就是这根骨骼，加上它上面 **Num Bones in Limb**（肢体骨骼数）根父骨骼 |
| **Lower Bone** | 空 | FK 脚是小腿末端的一个标记点时，把它设成小腿：这时脚就是小腿的末端，也就是标记点在绑定姿势里所在的位置 |
| **Num Bones in Limb** | 2 | 脚上面属于这条腿的骨骼数：一个膝盖和一个髋部。总共不到三个关节的腿会被放弃 |
| **Min Rotation Angle**（最小旋转角度） | 15 | 旋转限制打开时，膝盖合拢的夹角永远不会小于这么多度 |
| **Foot Bone Forward Axis**（脚部骨骼前向轴） | Y | 脚自身哪根轴朝前，扭转校正要用 |
| **Hinge Rotation Axis**（铰链旋转轴） | None | 膝盖绕着转的那根髋部轴。设了它，腿会记住上次往哪边弯，在太直看不出来时沿用，比如膝盖锁直站在方块边缘时。None 关闭这个记忆 |
| **Enable Rotation Limit** | 关 | 不让膝盖反弯，也不让它合拢超过 **Min Rotation Angle**。只对超过两根骨骼的腿有效：在两根骨骼的腿上什么都不做 |
| **Enable Knee Twist Correction**（启用膝盖扭转校正） | 开 | 让整条腿绕着髋到脚的连线转动，使 FK 脚的朝向和 IK 脚一致 |
| **Twist Offset Curve Name**（扭转偏移曲线名称） | 空 | 一条以度为单位的曲线，在髋和脚不动的情况下让膝盖往外或往里转。大约 ±15 比较合适 |

::: warning
脚是小腿末端标记点的腿，不管它那一行怎么写，都没有膝盖扭转校正：没有真正的脚部骨骼，也就没有脚的朝向可以对齐。
:::

`es_player` 的做法见[把腿部节点组合起来](./feet-and-warping.md#把腿部节点组合起来)。

## FABRIK

把任意长度的骨骼链拉到执行器上。骨骼链从 **Root Bone**（根骨骼）到 **Tip Bone**（末端骨骼），中间不管有多少根骨骼，每根骨骼都保持自己的长度。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Effector Location** | 向量 | 0, 0, 0 | 末端应该够到的地方 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Tip Bone** | 空 | 远端，也就是去够目标的那一端。必须在 **Root Bone** 下面 |
| **Root Bone** | 空 | 近端。它永远不动：骨骼链从这里被拉出去的锚点。它上面的骨骼不受影响 |
| **End Effector**（末端执行器） › **Effector Transform Space**（执行器变换空间） | Component Space | **Effector Location** 的坐标系。**Bone Space** 把它当作相对 **Effector Target** 的偏移 |
| **End Effector** › **Effector Target** | 空 | 在两种骨骼空间里，这个位置相对的那根骨骼 |
| **End Effector** › **Effector Rotation Source**（执行器旋转来源） | Keep Local Space Rotation | 末端的旋转从哪里来：**Keep Component Space Rotation**（保持组件空间旋转）、**Keep Local Space Rotation**（保持局部空间旋转）或 **Copy from Target**（从目标复制）。FABRIK 只决定位置；没有这一项，末端会指向最后一段骨骼碰巧落到的方向 |
| **Solver**（求解器） › **Precision**（精度） | 0.01 | 离目标多近算解出来了，单位是格。越小需要的轮数越多。不接受 0 |
| **Solver** › **Max Iterations** | 10 | 每帧的开销上限。到上限还没解完的骨骼链方向是对的，但会差一点够不到 |

**例子：`es_player` 向前伸出右臂**

1. 添加 **FABRIK**。**Tip Bone** `hand_r`，**Root Bone** `upper_arm_r`：肩关节不动，手臂往外伸。
2. 把一个 Vector 变量 `ReachTarget` 连进 **Effector Location**，组件空间。(0.35, 1.5, −0.45) 在右肩前方、稍微高一点。
3. 预览里的绿线是这个节点控制的骨骼链；红叉是目标。骨骼链够不到红叉，说明目标超出了范围：手臂从肩到手腕大约 0.53 格。

## CCDIK

逐个关节地把骨骼链转向执行器：每个关节依次旋转，让骨骼链的末端指向执行器，反复进行，直到足够接近或轮数用完。每个关节的限制能防止尾巴或触手折回到自己身上。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Effector Location** | 向量 | 0, 0, 0 | 末端应该够到的地方 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Tip Bone** | 空 | 远端，也就是去够目标的那一端。必须在 **Root Bone** 下面 |
| **Root Bone** | 空 | 近端。永远不转：每一轮都只在它和末端之间进行 |
| **Effector** › **Effector Location Space** | Component Space | **Effector Location** 的坐标系 |
| **Effector** › **Effector Target** | 空 | 在两种骨骼空间里，这个位置相对的那根骨骼 |
| **Solver** › **Precision** | 0.01 | 多近算解出来了，单位是格。不接受 0 |
| **Solver** › **Max Iterations** | 10 | 每帧允许的轮数。CCDIK 每步走得小：需要的轮数比 FABRIK 多 |
| **Solver** › **Start from Tail**（从末端开始） | 开 | 从最靠近末端的关节开始，往根部逐个转。从末端开始时，主要靠末端去够，根部几乎不动（像手臂）；从根部开始时，整条骨骼链一起摆 |
| **Solver** › **Enable Rotation Limit** | 关 | 每个关节的转动额度是否在整次解算中累计用掉，用完额度的关节就停下 |
| **Solver** › **Rotation Limits**（旋转限制） | 空 | 每个关节每一步最多转多少度，从根部开始，用逗号分隔。没写的项是 30 |

::: warning Rotation Limits 总是生效
**Enable Rotation Limit** 关闭不等于不限制：不管哪种情况，每个关节每一步都会被钳制在它的角度以内。这个角度就是步长，所以填 0 会冻住那个关节。第一个数属于 **Root Bone**，而它永远不转。
:::

**例子：`es_player` 朝一个点倾身**

1. 添加 **CCDIK**。**Root Bone** `hips`，**Tip Bone** `head`：转动的是 `spine`、`chest` 和 `neck`。
2. **Start from Tail** 关，让整个上半身倾过去，而不是只动脖子。
3. **Rotation Limits** `0, 10, 15, 25`：`hips`（不用），然后是 `spine`、`chest`、`neck`。
4. **Effector Location** (0, 1.3, −0.6)，组件空间：在胸前、比头稍低。

## 样条 IK

让骨骼链沿一条曲线摆放。曲线一开始就是骨骼链自己的绑定姿势；一组控制点移动它，每个控制点都是相对绑定姿势所在位置的偏移。没有东西去瞄准它：形状是制作出来的，这正是它和其他骨骼链求解器不同的地方。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

能做成引脚的：**Roll**（翻滚）、**Twist Start**（扭转起点）、**Twist End**（扭转终点）、**Stretch**（拉伸）、**Offset**（偏移）：把它们做成引脚，就能从图表里让形状动起来。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Start Bone**（起始骨骼） | 空 | 第一根骨骼。曲线从这里开始，这根骨骼永远不离开曲线的起点 |
| **End Bone**（结束骨骼） | 空 | 最后一根骨骼，在起始骨骼下面。中间的所有骨骼都沿曲线摆放 |
| **Curve**（曲线） › **Bone Axis**（骨骼轴） | X | 骨骼自身哪根轴沿着骨骼链方向。设错的话，骨骼会横着躺在曲线上 |
| **Curve** › **Auto Calculate Spline**（自动计算样条） | 开 | 每根骨骼一个控制点。关闭时，用 **Point Count**（点数量）个手柄近似整条骨骼链：要拖的手柄更少，长骨骼链上更平滑 |
| **Curve** › **Point Count** | 2 | 不自动计算时的手柄数。2 是两端之间的一条直线；3 能让它弯成弓形 |
| **Curve** › **Stretch** | 0 | 0 让每根骨骼保持自己的长度，所以比曲线短的骨骼链会提前结束。1 会缩放骨骼，覆盖整条曲线 |
| **Curve** › **Offset** | 0 | 第一根骨骼在曲线上离起点多远，单位是格 |
| **Twist**（扭转） › **Roll** | 0 | 沿整条骨骼链、绕骨骼轴的固定扭转，单位是度 |
| **Twist** › **Twist Start** / **Twist End** | 0 / 0 | 两端各自的扭转，单位是度。两个值不同会让骨骼链拧成螺旋 |
| **Twist** › **Twist Blend**（扭转混合） | Linear | 扭转在两端之间怎么分布。**Custom**（自定义）沿着它下面的曲线 |
| **Twist** › **Custom Curve**（自定义曲线） | 空 | 从左到右是骨骼链从起点到终点，从下到上是从 **Twist Start** 到 **Twist End** 走了多少。编辑方式和其他曲线字段一样，见[编辑曲线字段](../../clips/curves.md#编辑曲线字段) |

**Control Points**（控制点）列表按从起始骨骼开始的顺序存放手柄；**+** 添加一个。没有对应行的手柄留在绑定姿势的位置。

| 控制点设置 | 默认 | 作用 |
| --- | --- | --- |
| **Translation**（平移） | 0, 0, 0 | 手柄从绑定姿势位置移动的量，在骨架自己的空间里 |
| **Rotation**（旋转） | 0, 0, 0 | 手柄的转动，欧拉角（度）。骨骼经过时会取曲线的旋转 |
| **Scale**（缩放） | 1, 1, 1 | 手柄的缩放，乘上去。骨骼经过时会取这个缩放 |

::: tip
不确定你的骨骼沿哪根轴？在其中一根上放一个 [Observe Bone](./skeletal-controls.md#观察骨骼)，看它的三轴标记。
:::

**例子：驼背的 `es_player`**

1. 添加 **Spline IK**。**Start Bone** `spine`，**End Bone** `head`。
2. **Bone Axis**：**Y**：`es_player` 的脊柱骨骼沿 Y 向上。
3. **Auto Calculate Spline** 保持开启：四个手柄，分别在 `spine`、`chest`、`neck`、`head` 上。
4. 添加四行 **Point**（点）。前两行保持为零。第三行（`neck`）：**Translation** (0, 0, −0.08)。第四行（`head`）：**Translation** (0, −0.05, −0.2)。脖子和头往前往下探；橙色曲线和粉色手柄显示出形状。

<figure>
<img src="/assets/entitystudio/animation/spline-ik.webp" alt="从侧面看 es_player，Spline IK 从 spine 到 head：绿色骨骼链和粉色手柄让脖子和头向前弯；检视面板显示 Start Bone 为 spine、End Bone 为 head，Control Points 下有四行 Point，第三行的 Translation z 为 -0.08">
<figcaption>从侧面看这个例子。绿线是骨骼链，粉色叉是四个手柄。</figcaption>
</figure>

## 下一步

- [脚部与扭曲](./feet-and-warping.md)：移动 IK 脚的那些节点，Leg IK 再把腿弯到这些 IK 脚上。
- [骨骼控制](./skeletal-controls.md)：空间、**Alpha**、控制柄，以及其他移动骨骼的节点。
