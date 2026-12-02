# 根运动

走路动画有两种录法：原地走，或真的往前走。第二种的位移在**根**关节里：这就是**根运动**。导入模型时，ES 把这段位移从片段里提出来，然后由每个播放这个片段的地方决定怎么处理它：放回姿势里、用来移动实体，或者扔掉。这一页讲提出来的是什么、片段上的两个根运动设置、蓝图的 **Root Motion Mode**（根运动模式），以及怎么在编辑器里看片段的位移。

`es_player.glb` 的片段都是原地走：玩家由 Minecraft 自己的移动来移动，动画只要和它对上就行。根运动用在位移由动画决定的动作上：突刺、闪避翻滚、爬上边沿。

```mermaid
flowchart LR
    I["导入"] --> T["位移曲线"]
    I --> P["原地的姿势"]
    T --> M["谁来播放"]
    M --> A["放回姿势"]
    M --> E["移动实体"]
    M --> X["扔掉"]
```

| 在哪 | 设置 | 默认 | 决定 |
| --- | --- | --- | --- |
| 导入 | **Extract Root Motion**（提取根运动） | 开 | 到底要不要把位移从片段里提出来 |
| 导入 | **Extract Vertical Root Motion**（提取竖直根运动） | 开 | 高度要不要也提出来 |
| 导入 | **Extract Root Motion Turn**（提取根运动转向） | 开 | 转向要不要也提出来 |
| 片段 | **Enable Root Motion**（启用根运动） | 关 | 这个片段的位移是否移动实体：在蒙太奇里，以及在 **Root Motion from Everything**（来自所有动画的根运动）下的动画图表里 |
| 片段 | **Force Root Lock**（强制锁定根骨骼） | 关 | 根骨骼是否钉在第一帧 |
| 动画蓝图 | **Root Motion Mode** | **Root Motion from Montages Only**（仅来自蒙太奇的根运动） | 哪些片段可以移动实体 |

## 导入提出了什么

### 根关节

模型的位移由一个关节承载。导入时会综合文件里的所有片段，为整个文件选一次：

| 根关节是 | 这样 |
| --- | --- |
| 文件里有片段真正让它动的、最上层的关节 | 只是存在着的关节（导出的骨架对象，带一个不变的关键帧）会被跳过 |
| 在片段动到的所有蒙皮骨骼之上，且它上面没有蒙皮骨骼 | 只有手臂的片段不会把肩膀误当成角色的根；骨架顶部的 IK 目标和辅助骨骼会被跳过 |

在常见的骨架里，它是髋部，或髋部上面的一个 `root` 关节。这个关节从来不动的片段没有位移。

### 导入设置

这些在源模型上，见[导入模型](../../assets-and-import/importing-models.md#设置)。改其中一个，模型会重新导入。

| 设置 | 开 | 关 |
| --- | --- | --- |
| **Extract Root Motion** | 根骨骼的水平位移和转向从每个片段里提出来，变成一条位移曲线 | 位移留在姿势里：网格体会走离实体，也没有任何东西能按它移动实体 |
| **Extract Vertical Root Motion** | 高度也提出来：会升高的片段能带着身体往上 | 高度留在姿势里：下蹲和小跳留在网格体里，会升高的片段会把身体留在原处 |
| **Extract Root Motion Turn** | 让角色转向的片段会转动它的身体 | 转向留在姿势里，身体保持朝向不变。根关节是髋部、每次挥动都让它扭过去再扭回来时，关掉它 |

「水平」和「高度」指的是模型自己的方向，不是关节的轴：导出时侧躺着的骨架也能正确拆分。

导入之后姿势里还留着什么：

| 根骨骼的部分 | 提出来 | 留在姿势里 |
| --- | --- | --- |
| 水平位置 | 总是（开着 **Extract Root Motion** 时） | 第一帧的，整个片段都是它 |
| 高度 | 开着 **Extract Vertical Root Motion** 时 | 第一帧的；没开时是全部高度 |
| 朝向（绕上方向轴的转动） | 开着 **Extract Root Motion Turn** 时 | 第一帧的；没开时是全部转动 |
| 前倾、翻滚、侧倾 | 从不 | 全部 |

::: warning 三次插值的根关键帧不处理
根关节位置用三次插值打关键帧的片段，位移留在姿势里；根旋转是三次插值的片段，转向留在姿势里：拆分三次曲线会把它弄坏。导入报告会逐个片段说明：`'…': root joint translates with CUBIC keys; root motion left in the pose.` 或 `'…': root joint rotates with CUBIC keys; its heading is left in the pose.` 用线性关键帧导出根骨骼，才能得到它的位移。
:::

位移在 ES 里不能编辑：每次导入都会从文件重新生成。修正和[在序列中编辑](./clip-editor.md#在序列中编辑)只改骨骼关键帧。从序列写回的片段保持原来的位移；在序列里移动根骨骼改的是姿势，不是位移。

## 片段上的设置

两个都在片段的[基本设置](./index.md#基本设置)里。每次改动是一步撤销。

| 设置 | 作用 | 注意 |
| --- | --- | --- |
| **Enable Root Motion** | 播放这个片段的蒙太奇按它的位移移动实体，并在播放期间接管实体的移动。**Root Motion from Everything** 下的动画图表也按它移动实体。在这个模式和 **Ignore Root Motion**（忽略根运动）下，位移是否从姿势里拿掉也由它决定：不勾，根骨骼按做好的样子在姿势里移动。片段完全没有位移时，实体会被定在原地：姿态就是这样播的 | 导入时关了 **Extract Root Motion** 的片段，或根关键帧是三次插值的片段，位移仍在姿势里。勾上它，实体被定住，网格体却走开了。先开着提取重新导入 |
| **Force Root Lock** | 不管片段在哪播放，都把根骨骼钉在第一帧的位置，即使它的位移没被用上。位置（包括高度）和朝向被固定；前倾照样播放 | 下蹲本身就是重点的片段（比如着地）别开它。在没有提取出位移的片段上它不起作用 |

**Force Root Lock** 用在做成带位移的片段上（每一轮都往前走的走路、把根骨骼抬起来的跳跃），且这个片段由状态机在默认模式下播放，而默认模式按做好的样子播放根骨骼：不开它，网格体会走到实体前面去，每一轮又弹回来。锁定只改姿势显示出来的样子：把片段位移当作移动来用的蒙太奇照样会用。

**Enable Root Motion** 在动画图表里还有一个不那么显眼的作用：开着它的片段，不管什么模式，总会把位移交给图表里的 **Stride Warping**（步幅扭曲）、**Orientation Warping**（朝向扭曲）和 **Foot Placement**（脚部放置）节点。见[脚与扭曲](../animation-blueprint/anim-graph/feet-and-warping.md)。

## 根运动模式

在动画蓝图的[基本设置](../animation-blueprint/editor.md#基本设置)里设置。它决定哪些片段可以用自己的位移移动身体；这里是讲它的地方，别的页面都链接到这里。

| **Root Motion Mode** | 图表播放的片段 | 开了 **Enable Root Motion** 的蒙太奇片段 | 用在 |
| --- | --- | --- | --- |
| **Root Motion from Montages Only**（这是默认值） | 位移留在姿势里：带位移的走路会走开 | 移动实体 | 大多数角色：移动代码移动它们，蒙太奇负责特殊动作（带位移的攻击和闪避）。让走路片段原地播放；`es_player.glb` 的片段就是这样 |
| **Root Motion from Everything** | 开了 **Enable Root Motion** 的原地播放；它们的位移按各片段在混合里的权重混合起来，在每个玩家的游戏里移动动画蓝图组件所在的对象。没开的把位移留在姿势里，什么也不移动 | 移动实体 | 每一步都决定它往哪走的生物 <!-- check: graph travel is added to owner.transform().localPosition on players' games only (AnimationBlueprintComponent.applyRootMotion), not handed to the movement component; confirm in game what this does to an entity before recommending the mode --> |
| **Ignore Root Motion** | 开了 **Enable Root Motion** 的原地播放，位移被扔掉。没开的把位移留在姿势里 | 在玩家的游戏里原地播放；但服务端仍会移动实体，见下文 | 展示动作，但不让它们真的移动 |
| **No Root Motion Extraction**（不提取根运动） | 根骨骼按做好的样子播放 | 在玩家的游戏里，根骨骼按做好的样子播放；但服务端仍会移动实体，见下文 | 完全按做好的样子播放片段，连位移一起 |

「原地播放」是说位移曲线不放回去：根骨骼停在第一帧的位置、高度和朝向（或者保持导入时留在姿势里的高度和转向）。

在蒙太奇里，没开 **Enable Root Motion** 的片段在任何模式下都把位移留在姿势里。

::: warning 服务端不读这个模式
只有运行图表的地方，也就是玩家的游戏里，才知道这个模式。服务端不运行图表，不管蓝图怎么设，总是让开了 **Enable Root Motion** 的蒙太奇片段移动实体，玩家的游戏也会被纠正成服务端的结果。不想让蒙太奇移动身体，就在它的片段上关掉 **Enable Root Motion**。见[根运动模式与服务端](../montages/root-motion.md#根运动模式和服务端)。
:::

### 谁移动什么

同一个片段，用不同的方式播放：

| 播放者 | 它的位移 |
| --- | --- |
| **Animation**（动画）组件 | 高度和转向在姿势里播放；水平位移不播。对象从不移动。带位移的走路会原地走，按做好的样子上下起伏和转向 |
| 动画图表里的 **Sequence Player**（序列播放器）或 **Blend Space**（混合空间） | 按上面 **Root Motion Mode** 和片段自己的 **Enable Root Motion** 说的。混合空间按样本的权重混合它们的位移 |
| 蒙太奇的第一条槽位轨道，片段开了 **Enable Root Motion** | 移动实体：在玩家的游戏里，限于名字带「from」的两个模式；在服务端，不管什么模式。见[蒙太奇根运动](../montages/root-motion.md) |
| 蒙太奇的其他槽位轨道 | 留在姿势里：只有第一条槽位轨道会移动实体 |
| 任何播放者，片段开了 **Force Root Lock** | 不管什么模式，姿势都保持第一帧的根骨骼 |
| Apply Additive，或叠加蒙太奇（片段是[叠加](./additive.md)的） | 和上面任何片段一样：它的位移（相对基础的差值）留在姿势里，除非被拿走；只有开了 **Enable Root Motion** 才移动实体。以某个基础动画为基准的，只按比基础动画多走的那部分移动 |
| 片段编辑器的预览 | 按下文 **RM** 的选择 |

## 在蒙太奇里

用蒙太奇是让位移移动实体的常见方式。简单说：

| | |
| --- | --- |
| 哪些片段 | 蒙太奇**第一条**槽位轨道上、开了 **Enable Root Motion** 的片段 |
| 移动什么 | 实体的移动组件（比如 **Character Movement**（角色移动）），作为它自己每一步更新里的一次移动：墙、坡和台阶会像挡住走路一样挡住它。没有移动组件时，直接移动动画蓝图组件所在的对象 |
| 怎么和移动混合 | **Play Montage**（播放蒙太奇）的 **Root Motion Mix Mode**（根运动混合模式） |

蒙太奇这一边的内容见[蒙太奇根运动](../montages/root-motion.md)。

### 改变位移

放在片段（或蒙太奇）上的通知窗口，在播放头位于窗口内时改变它的位移。它们作用于由移动组件承载的蒙太奇位移：

| 窗口 | 作用 |
| --- | --- |
| **Root Motion Scale**（根运动缩放） | 在片段自己的空间里按轴乘位移：**Scale**（缩放）(1, 1, 1)。`×2` 让突刺走两倍远，`×0.5` 让闪避只走一半。条上显示倍数，比如 `×2` |
| **Motion Warping**（运动扭曲） | 弯曲位移，让它结束在一个命名的扭曲目标上：落在受害者身上的突刺、手正好够到边沿的攀爬 |
| **Script Root Motion**（脚本根运动） | 脚本的 **On Root Motion**（根运动时）入口改写每次更新的位移 |

见[战斗与玩法窗口](./notifies.md#战斗与玩法窗口)。

## 预览里的根运动

<!-- media: video, clip-root-motion-preview, a clip that really travels (not from es_player.glb, whose clips walk on the spot: a roll or lunge from another model): RM: Reset with Path: on, the model moving along the yellow path and snapping back; then RM: Loop, the model walking away lap after lap; then RM: Ignore, the model on the spot while the path is still drawn -->

片段编辑器的预览有自己的开关，不用蓝图也能看片段的位移：

| 预览 | 显示 |
| --- | --- |
| **RM: Reset**（根运动：重置，默认） | 模型沿位移移动，每转一圈跳回原处。拖动播放头会把它放到位移在播放头处的位置 |
| **RM: Loop**（根运动：循环） | 模型一圈接一圈一直往前走，片段怎么转它就怎么转 |
| **RM: Ignore**（根运动：忽略） | 去掉水平位移的片段。高度和转向仍在姿势里显示，除非开了 **Force Root Lock** |
| **Path: on**（路径：开） | 沿根骨骼的路径把位移画成一条线，从地面开始，只随片段本身的上下（比如跳）起伏，播放头处有一个十字。每种 **RM** 选择下都会画，包括 **RM: Ignore** |

原地走的片段，比如 `es_player.glb` 的那些，没有向前的位移：**Path** 只在地面上画出一个小线团（髋部的摇摆和起伏），三种 **RM** 选择看起来几乎一样。这是判断片段到底带不带根运动最快的办法。

混合空间编辑器和蒙太奇编辑器也有同样的 **RM** 选择，动画蓝图编辑器的预览也有；它们都不随资产保存。

::: tip 看 Force Root Lock 的效果
勾上 **Force Root Lock**，再选 **RM: Ignore**：模型显示的就是不取用位移的播放者会显示的样子，片段被定在第一帧的位置和朝向。
:::

## 例子：这个片段带位移吗？

1. 从 `es_player` 的 cache 里打开 `walk_forward`。**Path: on** 只在地面上画出一个小线团，**RM: Reset** 和 **RM: Ignore** 看起来几乎一样：没有向前的位移。蓝图在任何模式下都能播它。
2. 打开一个你自己的、播放时会往前走的片段。**Path: on** 画出它的路线；**RM: Ignore** 让它原地播放。
3. 要把它做成由蒙太奇带着走的突刺：**Create Editable Copy**（创建可编辑副本），在副本上勾 **Enable Root Motion**，**Save**（保存），再把副本放到一个蒙太奇的第一条槽位轨道上。
4. 要在状态机里播它，又不让网格体跑到实体前面：改为在副本上勾 **Force Root Lock**，让移动来移动实体。

## 常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 网格体走离实体，每一轮又弹回来 | 带位移的片段在图表里，模式是 **Root Motion from Montages Only** | 在片段上开 **Force Root Lock** |
| 蒙太奇把实体定住，网格体却走开了 | 位移留在姿势里（关了提取，或根关键帧是三次插值）的片段开了 **Enable Root Motion** | 开着 **Extract Root Motion**、用线性根关键帧重新导入 |
| 会升高的片段把身体留在原处 | **Extract Vertical Root Motion** 关了 | 打开它，让高度成为移动能跟随的位移 |
| 每次挥动都让整个身体转一点 | 根关节是髋部，**Extract Root Motion Turn** 把髋部的扭动提了出来 | 关掉 **Extract Root Motion Turn** |
| 蒙太奇播放时实体不动 | 片段在第二条槽位轨道上，或它的 **Enable Root Motion** 关着 | 放到第一条槽位轨道上；勾上 **Enable Root Motion** |
| 蓝图设成 **Ignore Root Motion**，蒙太奇还是移动了实体 | 服务端不运行图表，总是让蒙太奇带着身体走 | 在蒙太奇的片段上关掉 **Enable Root Motion** |
