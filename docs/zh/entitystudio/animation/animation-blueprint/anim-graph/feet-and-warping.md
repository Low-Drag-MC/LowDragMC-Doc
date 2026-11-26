# 脚部与扭曲

有三个骨骼控制节点让腿贴合地面、贴合身体真正的移动：**Foot Placement**（脚部放置）让脚踩在脚下的方块上，**Stride Warping**（步幅扭曲）拉长或缩短步幅，**Orientation Warping**（朝向扭曲）把下半身转到移动方向上。它们都不弯腿：它们移动的是 **IK foot bones**（IK 脚部骨骼），以及骨盆，或者身体和脊柱；之后的 [Leg IK](./ik.md#腿部-ik) 再把每条腿弯到它的 IK 脚上。怎么添加、空间、**Alpha**、**Performance**（性能）和预览里的控制柄，都和[骨骼控制](./skeletal-controls.md)里讲的一样。

| 节点 | 作用 |
| --- | --- |
| [Foot Placement](#脚部放置) | 让脚踩在脚下的地面上，并降低骨盆 |
| [Stride Warping](#步幅扭曲) | 拉长或缩短步幅，让脚不打滑 |
| [Orientation Warping](#朝向扭曲) | 把下半身转到移动方向上，再把脊柱转回来 |

在它们的设置里，**FK foot bone**（FK 脚部骨骼）是动画里原本的脚，**IK foot bone** 是这些节点移动、再由 Leg IK 读取的目标（这两个词见 [IK](./ik.md)）。骨架可以带单独的 IK 脚部骨骼；`es_player` 没有，它用自己的脚当目标：见[把腿部节点组合起来](#把腿部节点组合起来)。

## 脚部放置

让脚踩在脚下的地面上，并相应地降低骨盆：站在楼梯上、一只脚高出一格的身体；着地时待在原地、而不是打滑的脚。它读取姿势、地面和角色，写入 IK 脚部骨骼和骨盆。之后的 [Leg IK](./ik.md#腿部-ik) 把腿弯过去接上它们。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source**（源） | 姿势 | | |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Settings**（设置） › **Pelvis Bone**（骨盆骨骼） | 空 | 腿挂在上面的骨盆。必填：每个髋部都相对它来测量，移动它是为了让脚始终够得着 |
| **Settings** › **IK Foot Root Bone**（IK 脚部根骨骼） | 空 | 这根骨骼所在的平面，就是制作动画时的地面。留空就用骨架的原点平面 |
| **Settings** › **Plant Speed Mode**（着地速度模式） | Manual | 每只脚的速度从哪里来。**Manual**（手动）读取这条腿的 **Speed Curve Name**（速度曲线名称），没设这一项的腿永远不会着地。**Graph**（图表）测量脚移动了多远、加上身体带着它走了多远，不需要曲线 |

**Legs**（腿）列表每只脚一行，行标题是它的 FK 脚部骨骼。

| 行设置 | 默认 | 作用 |
| --- | --- | --- |
| **FK Foot Bone** | 空 | 动画里原本的脚：只读，从不写入 |
| **IK Foot Bone** | 空 | 这个节点写入的骨骼，也是后面的 Leg IK 读取的目标。在脚是标记点的骨架上，和 FK 脚填同一个标记点 |
| **Ball Bone**（脚掌骨骼） | 空 | 脚掌，FK 脚的子骨骼：着地的脚绕它转动，腿伸得过直之前会先抬起脚跟。留空：脚绕脚踝转，永远不抬脚跟 |
| **Lower Bone**（下段骨骼） | 空 | FK 脚是小腿末端的标记点时，设成小腿 |
| **Num Bones in Limb**（肢体骨骼数） | 2 | 脚上面组成这条腿的骨骼数。它们的长度加起来，就是脚最远能够到的距离 |
| **Speed Curve Name** | 空 | 一条存着这只脚速度的曲线。只在 **Manual** 模式下读取 |
| **Disable Lock Curve Name**（禁用锁定曲线名称） | 空 | 一条曲线，为 1 时这只脚不会锁定 |
| **Disable Leg Curve Name**（禁用腿部曲线名称） | 空 | 一条曲线，为 1 时这条腿完全保持动画原样 |

下面的长度单位是格，速度按每秒计。

**Plant Settings**（着地设置）：脚什么时候算着地、着地时固定住什么、什么时候松开。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Speed Threshold**（速度阈值） | 0.6 | 脚速低于这个值时脚可以着地；等于这个值时，脚完全贴合地面 |
| **Distance to Ground**（离地距离） | 0.1 | 脚要离动画自己的地面多近才能着地 |
| **Lock Type**（锁定类型） | Pivot Around Ball | 着地的脚固定住什么：**Pivot Around Ball**（绕脚掌旋转）固定脚尖、让脚跟可以抬起；**Pivot Around Ankle**（绕脚踝旋转）固定脚踝的位置，旋转取自动画；**Lock Rotation**（锁定旋转）两者都固定；**Unlocked**（不锁定）从不锁定 |
| **Unplant Radius**（离地半径） | 0.35 | 着地的脚在水平方向上离动画现在给它的位置多远时就松开 |
| **Replant Radius Ratio**（重新着地半径比例） | 0.35 | 回到离地半径的这个比例以内时重新着地。设为 1 时，已着地的脚不会因为偏离太远而松开：它最多离开离地半径那么远，跟着身体滑动 |
| **Unplant Angle**（离地角度） | 45 | 着地的脚相对动画扭转多少度时就松开 |
| **Replant Angle Ratio**（重新着地角度比例） | 0.5 | 回到离地角度的这个比例以内时重新着地 |
| **Max Extension Ratio**（最大伸展比例） | 0.5 | 着地时最多能用掉腿剩余伸展距离的多少，超过后脚会被往髋部那边拉回。1 允许腿伸直 |
| **Min Extension Ratio**（最小伸展比例） | 0.2 | 腿永远不会被压缩到短于自身长度的这个比例 |
| **Separating Distance**（分离距离） | 0 | 让每只自由的脚离两脚之间的平面至少这么远，免得两脚交叉。0 表示关闭 |
| **Unalignment Speed Threshold**（失准速度阈值） | 2 | 脚速高于这个值时，脚忽略地面；介于它和 **Speed Threshold** 之间时两者混合 |
| **Ankle Twist Reduction**（脚踝扭转衰减） | 0.75 | 把脚转到贴合地面时产生的脚踝扭转，要抵消掉多少 |
| **Reconstruct World Plant from Velocity**（根据速度重建世界着地点） | 关 | 用骨架减去角色的速度来重建上一帧的着地点，而不是把它记在世界里 |
| **Adjust Heel Before Planting**（着地前调整脚跟） | 关 | 脚还没着地时就抬起脚跟，防止腿伸得过直 |

**Interpolation Settings**（插值设置）：弹簧。刚度的平方根就是弹簧的频率；阻尼为 1 是临界阻尼，低于 1 会冲过头。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Unplant Linear Stiffness**（离地线性刚度） / **Damping**（阻尼） | 250 / 1 | 刚松开的脚弹回动画位置有多快 |
| **Unplant Angular Stiffness**（离地角刚度） / **Damping** | 450 / 1 | 同上，针对它的旋转 |
| **Separation Stiffness**（分离刚度） / **Damping** | 1000 / 1 | 不会被读取：分离弹簧用的是地面的那一组。改了也没用 |
| **Floor Linear Stiffness**（地面线性刚度） / **Damping** | 1000 / 1 | 着地平面的高度跟随找到的地面有多快。越硬越会一下子跳到台阶上，越软越会平缓地过渡 |
| **Floor Angular Stiffness**（地面角刚度） / **Damping** | 450 / 1 | 着地平面的坡度跟随有多快。方块顶面是平的，所以只有在报告为斜坡的地面上它才会动 |
| **Enable Floor Interpolation**（启用地面插值） | 开 | 关闭时，着地平面就是这一帧找到的平面，遇到台阶会一下子跳上去 |
| **Smooth Root Bone**（平滑根骨骼） | 关 | 也按骨盆平滑后的偏移移动根骨骼 |
| **Enable Separation Interpolation**（启用分离插值） | 开 | 分离推力用弹簧过渡，而不是一下子加上 |

**Trace Settings**（追踪设置）：每只脚下面的探测。在世界里，探测的是脚下那一列方块。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Start Offset**（起始偏移） | −0.75 | 探测从哪里开始；负数在脚的上方。要高到能看见快要踩上去的台阶 |
| **End Offset**（结束偏移） | 1 | 在哪里结束；正数在下方。要低到能找到抬起的脚下面的地面 |
| **Sweep Radius**（扫掠半径） | 0.05 | 探测有多宽：它覆盖五列方块，中心一列加四周各一列，取最高的命中 |
| **Max Ground Penetration**（最大地面穿透） | 0.1 | 平滑后的着地平面最多能沉到找到的地面以下多深。负数表示关闭 |
| **Enabled**（启用） | 开 | 关闭时不做探测，地面就是角色站着的那个平面 |

**Pelvis Settings**（骨盆设置）：骨盆怎么跟着脚往下。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Max Offset**（最大偏移） | 0.5 | 骨盆最多能离开动画位置多远。到了上限，脚可能够不到它的地面 |
| **Linear Stiffness**（线性刚度） / **Linear Damping**（线性阻尼） | 350 / 1 | 骨盆的弹簧 |
| **Horizontal Rebalancing Weight**（水平再平衡权重） | 0.3 | 骨盆随双脚的偏移横向移动多少。值太高会让网格体偏离身体的碰撞箱 |
| **Max Offset Horizontal**（最大水平偏移） | 0.1 | 骨盆下沉时最多考虑多大的水平脚部偏移。超过后，着地的脚先滚动，再滑动 |
| **Heel Lift Ratio**（脚跟抬起比例） | 0.5 | 1 先抬脚跟再降骨盆，0 先降骨盆 |
| **Pelvis Height Mode**（骨盆高度模式） | All Legs | 不会被读取：不管它怎么设，每条腿都会被求解 |
| **Actor Movement Compensation Mode**（Actor 移动补偿模式） | Component Space | 身体本身上移一格时骨盆怎么做。**Component Space**（组件空间）跟着身体：像原版身体一样一下子跳上台阶。**World Space**（世界空间）保持住并用弹簧过渡。**Sudden Motion Only**（仅突然运动）在台阶上保持住，结果每上一个一格高的台阶，身体都会陷到髋部 |
| **Enable Interpolation**（启用插值） | 开 | 骨盆用弹簧移到它的偏移，而不是一下子到位 |
| **Disable Pelvis Offset in Air**（空中禁用骨盆偏移） | 开 | 角色不在地面上时不做台阶补偿 |
| **Disable Pelvis Curve Name**（禁用骨盆曲线名称） | 空 | 一条曲线，为 1 时骨盆留在动画给的位置 |

::: warning
- **Manual** 速度模式下没有 **Speed Curve Name** 时，脚永远不会着地。没有速度曲线的片段（`es_player.glb` 的片段全都没有）要用 **Graph**。
- 单独用时，这个节点只移动 IK 脚部骨骼。后面没有 **Leg IK** 的话，腿不会跟过去。
- 在蓝图的预览里，地面就是 **Floor**（地面），在预览的 **View**（视图）菜单里，默认打开。关闭时，脚找不到任何东西，姿势和动画完全一样：用这个来分辨是动画的问题还是地面的问题。
:::

## 步幅扭曲

让脚走过的距离和身体走过的距离一致，并保持片段制作时的步频：一个走路片段用在走得更快的身体上时，会拉长步幅，而不是让脚打滑。它移动 IK 脚，并把骨盆拉过去；之后的 [Leg IK](./ik.md#腿部-ik) 把腿弯过去。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Stride Direction**（步幅方向） | 向量 | 0, 0, −1 | 步子朝哪个方向；骨架的前方 |
| **Stride Scale**（步幅缩放） | 数字 | 1 | 在 **Manual** 模式下，每一步变长或变短多少 |
| **Locomotion Speed**（运动速度） | 数字 | 0 | 在 **Graph** 模式下，身体移动有多快：会除以片段自身的速度 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

能做成引脚的：**Min Root Motion Speed**（最小根运动速度）。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Settings** › **Mode**（模式） | Manual | **Manual** 取 **Stride Scale** 引脚。**Graph** 用 **Locomotion Speed** 除以片段自身的根运动速度，并沿根运动的方向迈步。Graph 需要一个会移动的片段，并打开 **Enable Root Motion**（启用根运动） |
| **Settings** › **Pelvis Bone** | 空 | 腿挂在上面的骨骼，脚被扭曲到够不着时会被往脚那边拉 |
| **Settings** › **IK Foot Root Bone** | 空 | IK 脚挂在上面的骨骼，它给出地面所在的平面。留空就用骨架的原点 |
| **Settings** › **Min Root Motion Speed** | 0.1 | Graph 模式下，片段速度低于这个值时，缩放退回 1 |
| **Settings** › **Disable If Missing Root Motion**（缺少根运动时禁用） | 开 | Graph 模式下，连进它的分支里没有任何东西带根运动时，不动姿势。关闭时，按缩放 1 运行 |
| **Advanced**（高级） › **Orient Using Floor Normal**（按地面法线定向） | 开 | 先把步幅方向平放到地面上，这样斜坡上的身体会沿着坡迈步 |
| **Advanced** › **Compensate Using Thigh Rotation**（用大腿旋转补偿） | 开 | 转动每条大腿去跟随它被扭曲的脚，让腿保持形状 |
| **Advanced** › **Clamp Using FK Limits**（按 FK 限制钳制） | 开 | 不让被扭曲的脚离大腿比动画里的腿伸得更远。需要上一行打开 |
| **Floor Normal**（地面法线） › **Space**（空间） / **Direction**（方向） | World Space / 0, 1, 0 | 地面朝哪个方向。**Space** 可以是 **Component Space**、**World Space** 或 **IK Foot Root Local Space**（IK 脚部根骨骼局部空间） |
| **Gravity**（重力） › **Space** / **Direction** | World Space / 0, −1, 0 | 哪边是下：沿着它从每条大腿往下落，找到这一步缩放所围绕的点 |
| **Stride Scale Modifier**（步幅缩放修饰器） | 全关 | 对缩放做映射范围、缩放和偏差、钳制和缓动，不管缩放是哪种模式算出来的。和 alpha 的 **Alpha Scale Bias Clamp**（Alpha 缩放偏差钳制）是同样几行，见[浮点值](./index.md#浮点值) |
| **Pelvis Solver**（骨盆求解器） › **Pelvis Stiffness**（骨盆刚度） | 150 | 把骨盆带到求解器给出的位置的弹簧 |
| **Pelvis Solver** › **Pelvis Damping Ratio**（骨盆阻尼比） | 1 | 它的阻尼。1 是临界阻尼；低于 1 骨盆会冲过头 |
| **Pelvis Solver** › **Pelvis Adjustment Alpha**（骨盆调整 Alpha） | 0.5 | 采用求解出的调整的多少，这样动画里骨盆的一部分动作能保留下来 |
| **Pelvis Solver** › **Pelvis Max Distance**（骨盆最大距离） | 0.1 | 骨盆最远能离开动画位置多远 |
| **Pelvis Solver** › **Pelvis Error Tolerance**（骨盆误差容差） | 0.0001 | 某一轮让骨盆移动的距离小于这个值时，求解就停下 |
| **Pelvis Solver** › **Pelvis Max Iterations**（骨盆最大迭代次数） | 3 | 求解最多能做几轮 |

**Feet**（脚）列表每只脚一行：

| 行设置 | 默认 | 作用 |
| --- | --- | --- |
| **IK Foot Bone** | 空 | 这个节点移动的骨骼，也是后面的 Leg IK 要把腿弯过去的目标 |
| **FK Foot Bone** | 空 | 动画里原本的脚：腿原来有多长，钳制就按这个来 |
| **Thigh Bone**（大腿骨骼） | 空 | 这条腿的顶端。每只脚的步幅都围绕它自己大腿下方的一个点缩放 |

::: warning
`es_player.glb` 的片段都是原地走的：它们没有根运动，所以 **Graph** 模式没有东西可以拿来除。用 **Manual**，自己算出缩放：**Stride Scale** = `Speed` ÷ 片段制作时对应的速度。
:::

## 朝向扭曲

把下半身转到身体真正移动的方向上，再把脊柱往回转同样的角度，这样一个向前跑的片段就能朝任何方向横移，而胸口仍然朝着角色看的方向。

| 引脚 | 类型 | 未连线时 | 是什么 |
| --- | --- | --- | --- |
| **Source** | 姿势 | | |
| **Orientation Angle**（朝向角度） | 数字 | 0 | **Manual** 模式：要扭曲的角度，单位是度 |
| **Locomotion Angle**（运动角度） | 数字 | 0 | **Graph** 模式：移动方向，从骨架前方算起的度数 |
| **Locomotion Direction**（运动方向） | 向量 | 0, 0, 0 | **Graph** 模式：世界里的移动方向。不为零时优先于角度 |
| **Manual Root Motion Velocity**（手动根运动速度） | 向量 | 0, 0, 0 | 打开 **Use Manual Root Motion Velocity**（使用手动根运动速度）时读取 |
| **Current Clip**（当前片段） | 片段 | 空 | 为 **Target Time**（目标时间）提前读取根运动的那个片段。一开始就是引脚 |
| **Clip Time**（片段时间） | 数字 | 0 | 这个片段的播放头在哪里 |
| **Target Time** | 数字 | 0.8 | 一开始就是引脚；见下 |
| **Alpha** | 数字 | 1 | |
| **Pose**（输出） | 姿势 | | |

还能做成引脚的：**Distributed Bone Orientation Alpha**（分布式骨骼朝向 Alpha）、**Min Root Motion Speed**、**Locomotion Angle Delta Threshold**（运动角度变化阈值）、**Scale By Global Blend Weight**（按全局混合权重缩放）、**Use Manual Root Motion Velocity**。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Current Clip** | 空，做成引脚 | 引脚背后的那一行，在检视面板最上面 |
| **Settings** › **Mode** | Manual | **Manual** 取 **Orientation Angle**。**Graph** 测量片段的根运动和移动方向之间的角度；原地制作的片段没有根运动，节点就保持为零 |
| **Settings** › **Rotation Axis**（旋转轴） | Y | 身体绕着转的轴。Y 是向上 |
| **Settings** › **Root Bone**（根骨骼） | 空 | 身体那份转动加在哪根骨骼上。留空：骨架的第一根骨骼。骨架有好几根顶层骨骼时要设它 |
| **Settings** › **IK Foot Root Bone** | 空 | 所有 IK 脚都挂在上面的骨骼。身体没有承担的那份转动由它承担 |
| **Settings** › **Distributed Bone Orientation Alpha** | 0.5 | 转动怎么分配：1 转身体、不动 IK 脚，0 只转 IK 链，0.5 各一半 |
| **Settings** › **Min Root Motion Speed** | 0.1 | 根运动比这个值慢（格每秒）时不做扭曲：起步、停下和待机都不处理。大于 0 时要保持插值打开，否则身体减速时角度会突然归零 |
| **Settings** › **Locomotion Angle Delta Threshold** | 90 | 超过这么多度时改为反向：身体往后走时，向前跑的片段会变成倒着播的跑，而不是把身体对折。0 关闭这个功能 |
| **Spine Bones**（脊柱骨骼） | 空列表 | 往回转、让上半身继续朝向原来看的方向的骨骼。完整的一份回转在它们之间分摊：三根骨骼各承担三分之一 |
| **IK Foot Bones**（IK 脚部骨骼） | 空列表 | 被 IK 脚部根骨骼带着转的 IK 脚。它们的位置跟着动；自身朝向不变 |
| **Interpolation**（插值） › **Rotation Interp Speed**（旋转插值速度） | 10 | 每秒向目标角度靠近的 alpha。0 表示瞬间到位。第一帧总是瞬间到位 |
| **Interpolation** › **Max Correction Degrees**（最大纠正角度） | 180 | 一秒内最多能纠正多少度，也是角度的钳制范围 |
| **Interpolation** › **Counter Compensate By Root Motion**（用根运动反向补偿） | 开 | 让片段自己的转动直接通过，而不是和它对抗。如果你的根运动有抖动、想让它平滑，就关掉 |
| **Interpolation** › **Counter Compensate Interp Speed**（反向补偿插值速度） | 45 | 对这部分直接通过的转动做的平滑。0 会卡顿 |
| **Interpolation** › **Max Root Motion Delta To Compensate**（可补偿的最大根运动增量） | 45 | 一帧内大于这个值的根运动转动不会直接通过：那是原地转身，或者是有问题的混合 |
| **Experimental**（实验性） › **Target Time** | 0.8 | 提前多少秒读取片段里的根运动。现在和那时，哪个需要的扭曲更小就用哪个。需要 **Current Clip**。0 只读这一帧 |
| **Experimental** › **Scale By Global Blend Weight** | 关 | 按这个分支此刻的权重缩放角度，这样过渡时扭曲会跟着它的分支一起淡出 |
| **Experimental** › **Use Manual Root Motion Velocity** | 关 | 从引脚取根运动速度 |

::: warning 它需要 IK 脚
除非至少有一根脊柱骨骼、一个 **IK Foot Root Bone**，以及至少一行 **IK Foot Bones**，否则这个节点什么都不做。`es_player` 没有 IK 脚部骨骼，所以它没法直接用 Orientation Warping：骨架需要一个 IK 脚部根骨骼，下面每条腿各挂一个 IK 脚。

在 **Manual** 模式下，角度为 0 或 ±180 时完全不起作用。
:::

**例子**，用在一副有 IK 脚、只播放向前片段的骨架上：

1. **Mode** 设为 **Manual**；把 `Direction` 变量（朝向和移动方向之间的夹角，−180..180）连进 **Orientation Angle**。
2. **Root Bone** 填骨架的根骨骼，**IK Foot Root Bone** 填它的 IK 根骨骼；**Spine Bones**：脊柱和胸部；**IK Foot Bones**：两个 IK 脚。
3. 后面接一个 **Leg IK**，把腿弯到移动后的脚上。

## 把腿部节点组合起来

腿部控制节点通过 IK 脚部骨骼把工作往下传，所以它们的顺序是固定的：

```mermaid
flowchart LR
    L["运动动画"] --> S["Slot"]
    S --> W["Stride Warping"]
    W --> F["Foot Placement"]
    F --> K["Leg IK"]
    K --> O["Output Pose"]
```

`es_player` 没有单独的 IK 脚部骨骼：它的脚就是自己的目标。每只脚都是小腿末端的一个关节，所以两个脚部骨骼字段都填它，再把小腿填进 **Lower Bone**：

| 设置 | 左 | 右 |
| --- | --- | --- |
| **Pelvis Bone** | `hips` | |
| **FK Foot Bone** | `foot_l` | `foot_r` |
| **IK Foot Bone** | `foot_l` | `foot_r` |
| **Lower Bone** | `lower_leg_l` | `lower_leg_r` |
| **Num Bones in Limb** | 2 | 2 |
| **Ball Bone** | 空：没有脚趾骨骼，所以脚绕脚踝转 | |
| **Thigh Bone**（Stride Warping） | `upper_leg_l` | `upper_leg_r` |
| **IK Foot Root Bone** | 空 | |

**为 `es_player` 做踩台阶的脚**

1. 在 Slot 之后依次添加 **Foot Placement**、**Leg IK**，再接 **Output Pose**（输出姿势）。
2. Foot Placement：**Pelvis Bone** `hips`；**Plant Speed Mode** 选 **Graph**；按表格加两行 **Legs**。
3. Leg IK：两行 **Legs**，用同样的骨骼。
4. 在预览里打开 **Floor** 时，脚摆动时画成绿色，着地时画成红色。
5. 运行起来，走上台阶或楼梯：低的那只脚往下够，骨盆跟着降下来让它够到。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/foot-placement.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/foot-placement.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/foot-placement.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/foot-placement.en.vtt" srclang="en" label="English">
</video>
<figcaption>Foot Placement 和 Leg IK 接在 <code>locomotion</code> 混合空间之后，按表格设置，以玩家身份运行：跨在台阶上、走到楼梯一半，先是两者的 <b>Alpha</b> 都为 0，然后为 1。</figcaption>
</figure>

<!-- check: Stride Warping with the same es_player bones not verified in game -->

## 下一步

- [IK](./ik.md#腿部-ik)：每套腿部设置最后都要接的 Leg IK。
- [物理节点](./physics-nodes.md)：不靠解算、而是摆动的骨骼。
