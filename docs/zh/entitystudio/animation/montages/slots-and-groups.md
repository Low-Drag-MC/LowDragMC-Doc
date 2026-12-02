# 槽位与组

蒙太奇是**播放到一个槽位里**的：动画图表里一个有名字的位置，由一个 **Slot**（槽位）节点让它在那里接管。**组**决定哪些蒙太奇会互相停止，**标签**说明某个东西是哪一类蒙太奇。这一页讲 Slot 节点、它放在哪、同时播放多个蒙太奇和多个槽位、上半身槽位、组和标签。

## Slot 节点

在动画图表里添加它：右键 → **Add Node**（添加节点）→ **Pose**（姿势）→ **Slot**。它的标题显示它的槽位：**Slot: DefaultSlot**。

| 引脚 | 类型 | 是 |
| --- | --- | --- |
| **Source**（源，输入） | 姿势 | 这个槽位里什么都没播放时显示的姿势 |
| **Pose**（输出） | 姿势 | 源姿势，上面盖着这个槽位里正在播放的东西 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Slot Name**（槽位名称，只在检视面板里） | `DefaultSlot` | 这个节点显示哪个槽位。蒙太奇的槽位轨道写的是同一个名字，逐字一致，大小写也算。要手动输入，不能选：没有槽位列表。留空表示 `DefaultSlot` |

节点上不列出蒙太奇，也不需要为每个蒙太奇做什么设置：任何有这个槽位名轨道的蒙太奇，播放时都会在这里显示。

## 槽位每帧做什么

| 槽位里 | **Source** 分支 | 输出的 **Pose** |
| --- | --- | --- |
| 什么都没有 | 照常更新 | 源姿势，原样不动 |
| 一个正在混入或混出的蒙太奇，权重为 w | 以权重 1 − w 更新 | 蒙太奇的姿势按 w 盖在源姿势上 |
| 一个满权重的蒙太奇 | **完全不更新**：它里面的播放器和状态机停在原地等着 | 只有蒙太奇的姿势 |
| 一个叠加蒙太奇 | 以满权重更新 | 源姿势加上蒙太奇的差值。见[叠加蒙太奇](./additive-and-dynamic.md#叠加蒙太奇) |
| 多个蒙太奇 | 以 1 − 它们权重之和更新 | 每个蒙太奇按自己的权重；权重加起来超过 1 时，每个都除以总和 |
| 区段之间的空隙，或者找不到片段的区段 | | 对这个蒙太奇来说是骨架的绑定姿势（找不到片段会记一次日志） |

::: warning 满权重蒙太奇下面什么会停住
蒙太奇完全盖住它的槽位时，Slot 下面的一切都不往前走：状态机不检查过渡，走路循环的播放头停住，它的脚步通知不触发，它的曲线也不读。蒙太奇混出时，它们从停下的地方接着走。变量和事件图表照常运行，所以蒙太奇之后的第一帧，状态机可能马上切换。
:::

蒙太奇自己的通知和曲线见[通知与曲线](./notifies-and-curves.md)；混合权重和它们的形状见[混入与混出](./blending.md)。

## Slot 放在哪

```mermaid
flowchart LR
    L["移动动画"] --> S["Slot: DefaultSlot"]
    S --> F["Foot Placement"]
    F --> K["Look At"]
    K --> O(["Output Pose"])
```

| Slot 放在 | 结果 |
| --- | --- |
| 移动动画之后、骨骼控制之前（推荐） | 脚部 IK、注视和其他骨骼控制在蒙太奇之上照样起作用：挥砍时脚踩在它站着的台阶上 |
| 骨骼控制之后、紧挨着 **Output Pose**（输出姿势） | 蒙太奇连它们的结果也替换掉：播放时没有脚部放置 |
| 状态机的某个状态里 | 只有那个状态在播放时才显示蒙太奇。在其他状态里，蒙太奇照样播放、照样发事件，但什么都不显示 |
| 动画层的图表里 | 可以：层能看到它所运行的那个身体的蒙太奇。见[动画层](../animation-blueprint/layers.md) |
| 放两次，两个同名的 Slot 节点 | 两个都显示这个蒙太奇，两个都在姿势里时它会被算两遍：叠加蒙太奇叠两次，蒙太奇的曲线加两次。图表下面的提示栏会警告：`another Slot node already plays slot '…'`。只留一个 |

## 蒙太奇不显示时

::: warning 蒙太奇不显示最常见的原因
图表里没有那个名字的 Slot，或者 Slot 在一个没在播放的分支上。这时蒙太奇照样播放、照样发事件，但什么都不显示。
:::

| 检查 | |
| --- | --- |
| 槽位名 | 蒙太奇轨道的名字和节点的 **Slot Name** 逐字一致 |
| 分支 | Slot 在通向 **Output Pose** 的路径上，而且那个分支有权重：不在一个没激活的状态里，不在 alpha 为 0 的 Blend 后面 |
| 组件 | 身体上有 **Animation Blueprint**（动画蓝图）组件（普通的 **Animation**（动画）组件不播放蒙太奇），并且设好了它的 **Blueprint**（蓝图）和 **Skeleton**（骨架） |
| 蒙太奇 | 它至少有一个区段。空蒙太奇什么都不播；**Play Montage**（播放蒙太奇）会马上报 **On Interrupted**（被打断时） |
| 混合 | 混合很长的超短蒙太奇几乎看不出来，见[短蒙太奇](./blending.md#短蒙太奇) |
| 组 | 同组的另一个蒙太奇紧接着开始，把它停掉了 |

在什么都不显示的槽位上，蒙太奇片段里的通知也不触发（在玩家的游戏里；服务端不运行图表，会为每条槽位轨道触发它们）；蒙太奇自己 **Notifies**（通知）行上的通知照样触发。见[哪些通知会触发](./notifies-and-curves.md#哪些通知会触发)。

## 一个蒙太奇里的多条槽位轨道

一个蒙太奇可以每个槽位一条轨道。每条都在自己的 Slot 节点上播放，同时进行、用同一个时钟：一个位置、一套分段、一个混合权重。

| | |
| --- | --- |
| 用于 | 一个招式驱动图表里的两个地方：整个身体在 `DefaultSlot` 上，单独的手臂层在 `UpperBody` 上 |
| 根运动 | 只从第一条（最上面的）轨道读，见[根运动](./root-motion.md) |
| 图表里没有对应槽位的轨道 | 那一部分什么都不显示；其余照常播放 |
| 它片段里的通知 | 对上一帧 Slot 节点在播放的每条轨道触发；在不运行图表的服务端上，每条轨道都触发 |
| 编辑器的预览 | 一次显示一条轨道，即 **Preview Slot**（预览槽位） |

## 上半身槽位

`swing_right` 动的是右臂、脊柱和胸，腿则停在待机动画第一帧的位置。在 `DefaultSlot` 上，它会在挥砍期间把走路角色的腿定住。放在 **Layered Blend Per Bone**（按骨骼分层混合）下面的上半身槽位上播放，腿就继续走。

```mermaid
flowchart LR
    B["Blend Space: locomotion"] --> SC["Save Cached Pose: Loco"]
    U1["Use Cached Pose: Loco"] --> LB["Layered Blend Per Bone"]
    U2["Use Cached Pose: Loco"] --> UB["Slot: UpperBody"]
    UB --> LB
    LB --> DS["Slot: DefaultSlot"]
    DS --> O(["Output Pose"])
```

1. 在 `my_anim` 里，把 `locomotion` 连到一个 **Save Cached Pose**（保存缓存姿势）上，**Cache Name**（缓存名称）设为 `Loco`。见[缓存姿势](../animation-blueprint/anim-graph/blending.md#缓存姿势)。
2. 加两个读取 `Loco` 的 **Use Cached Pose**（使用缓存姿势）节点。
3. 加一个 **Layered Blend Per Bone**。一个 `Loco` 连进 **Base**（基础）。
4. 加一个 **Slot**，把它的 **Slot Name** 设为 `UpperBody`。另一个 `Loco` 连进它的 **Source**，它的 **Pose** 连进 **Blend 0**。
5. 在 Layered Blend Per Bone 上，**Layer 0 Bones**（第 0 层骨骼）设为 `spine`，**Depth**（深度）0，这样脊柱往上的一切都跟着这个槽位。见[按骨骼分层混合](../animation-blueprint/anim-graph/blending.md#按骨骼分层混合)。
6. 在它后面保留一个 `DefaultSlot`，给移动整个身体的蒙太奇用（受击反应、翻滚）。
7. 打开 `swing`，点 **DefaultSlot** 的标题，把它的 **Slot Name** 设为 `UpperBody`。两个都保存。

现在播放 `swing`，上半身挥砍，腿继续走。缓存姿势让 `locomotion` 只有一个播放头，所以挥砍下面的腿和它周围的身体步调一致。

| 上半身蒙太奇 | 注意 |
| --- | --- |
| 上半身骑在髋部上 | 骨骼是在局部空间里混合的：站着做的挥砍，叠在奔跑上播放，会随奔跑的髋部一起倾斜 |
| 根运动 | 上半身蒙太奇不应该带着身体走：让它片段的 **Enable Root Motion**（启用根运动）保持关闭，或者把它放到 `DefaultSlot` 上一个单独的蒙太奇里 |
| 它的组 | 如果 `DefaultGroup` 的全身蒙太奇不能停掉上半身蒙太奇（反过来也一样），就给上半身蒙太奇单独一个 **Group**（组），比如 `UpperBody` |

<figure>
<img src="/assets/entitystudio/animation/montage-upper-body-graph.webp" alt="my_anim 的主动画图表：上面一行是 Get Speed 连进 locomotion 再连进 Save Cached Pose: Loco；下面是 Use Cached Pose: Loco 连进 Layered Blend Per Bone 的 Base，第二个 Use Cached Pose: Loco 连进 Slot: UpperBody 再连进 Blend 0；分层混合连进 Slot: DefaultSlot 再连进 Output Pose。分层混合被选中，图表的检视面板显示 Layer 0 Bones: spine、Depth 0">
<figcaption><code>my_anim</code> 里的第 1 到 6 步，选中了 Layered Blend Per Bone：它的 <b>Layer 0 Bones</b> 是 <code>spine</code>，<b>Depth</b> 0。</figcaption>
</figure>

## 组

每个蒙太奇都属于一个 **Group**（除非你在 **Basic Settings**（基本设置）里填了别的，否则是 `DefaultGroup`）。

| 规则 | |
| --- | --- |
| 新蒙太奇会停掉它的组 | 播放一个 **Should Stop All Montages**（停止所有蒙太奇）开着（默认）的蒙太奇，会让同组的每个蒙太奇（正在播放的或已经在混出的）在新蒙太奇的 **Blend In**（混入）时间内混出。它们以被打断结束。新的挥砍切掉旧的 |
| 其他组不受影响 | 一个由手臂动作组成的 `UpperBody` 组，可以叠在全身的 `DefaultGroup` 蒙太奇上播放 |
| **Should Stop All Montages** 关 | 新蒙太奇和同组的其他蒙太奇一起播放；在同一个槽位上按权重分享 |
| 同一时间只有一个根运动蒙太奇 | 一个带根运动的新蒙太奇，会在它的 **Blend In** 时间内停掉正在移动身体的那个，不管它是哪个组 |
| 当蒙太奇播放的片段 | 总是在 `DefaultGroup` 里，见[动态蒙太奇](./additive-and-dynamic.md#动态蒙太奇) |
| 再播一次同一个蒙太奇 | 是另一次播放：第一次会像同组的其他蒙太奇一样被停掉 |

### 同时播放多个蒙太奇

| 两个蒙太奇 | 同一个槽位 | 不同槽位 |
| --- | --- | --- |
| 同组 | 新的停掉旧的，旧的在它下面混出 | 新的照样停掉旧的：组和槽位无关 |
| 不同组 | 都播放；在那个槽位上按权重分享姿势（总和超过 1 时，每个都除以总和） | 都播放，各在各的位置 |

被同组新来者停掉的蒙太奇，在新来者的 **Blend In** 时间内混出，所以两者之间的交叉淡化正好持续这么久。见[混入与混出](./blending.md#蒙太奇结束的方式)。

## 标签

**Tags**（标签）用 Gameplay 标签描述这是哪一类蒙太奇：`ability.attack.light`、`ability.attack.heavy`、`ability.dodge`。在 **Basic Settings** → **Tags** 里选，每行一个（**+** 加一行）。

| | |
| --- | --- |
| 谁读它们 | [蒙太奇事件](./events.md#过滤器)的 **By tag**（按标签）过滤器：`#ability.attack` 会收到每个带 `ability.attack` 或它下面任何标签的蒙太奇，轻攻击、重攻击都算 |
| 它们从不做的事 | 停止任何东西。停止是 **Group** 的事 |
| 不是已注册标签的名字 | 蒙太奇加载时丢掉（并记日志） |

| 用标签还是组？ | |
| --- | --- |
| 给监听的脚本用的“所有攻击” | 标签：`ability.attack` |
| “一次攻击切掉上一次攻击” | 组：把攻击放进同一个组 |
| 两者都要 | 没问题：它们互不相干 |

## 下一步

- [混入与混出](./blending.md)：权重做什么，以及蒙太奇怎样结束。
- [播放蒙太奇](./playing.md)：启动蒙太奇的节点和函数。
