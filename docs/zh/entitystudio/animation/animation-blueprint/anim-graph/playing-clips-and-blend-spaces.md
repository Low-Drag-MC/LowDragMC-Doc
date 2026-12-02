# 播放片段和混合空间

动画图表里的每个姿势都从一个**播放器**开始：把动画资产变成姿势、并让播放头在其中一直往前走的节点。这一页完整讲两种播放器的每个引脚和设置，以及让几个播放器保持同步的**同步组**。

| 节点 | 播放 | 图表上的标题 |
| --- | --- | --- |
| [Sequence Player](#序列播放器)（序列播放器） | 一个[片段](../../clips/index.md) | `Play walk_forward` |
| [Blend Space](#混合空间)（混合空间） | 一个[混合空间](../../blend-spaces/index.md)：由一两个数字把几个片段混在一起，并保持同步 | `Blend Space: locomotion` |
| **Aim Offset**（瞄准偏移） | 一个由瞄准姿势组成的混合空间，叠加在另一个姿势之上 | `Aim Offset: bow_aim`。它有单独一页：[瞄准偏移](../../blend-spaces/aim-offsets.md) |

姿势怎样从播放器一路走到 **Output Pose**（输出姿势），以及分支的权重对它有什么影响，见[动画图表](./index.md#姿势怎么流动)。

## 序列播放器

播放一个片段：几乎每个图表的叶子节点。

<figure>
<img src="/assets/entitystudio/animation/anim-graph-sequence-player.webp" alt="选中一个播放 walk_forward 的 Sequence Player，它的设置在图表的检视面板里：Clip、Loop、Start Position、Sync Group、Sync Role">
<figcaption>选中一个序列播放器：它的设置在图表的 <b>Inspector</b>（检视面板）里，每个能做成引脚的设置右边都有一个 <b>Pin</b>（引脚）开关。</figcaption>
</figure>

| 添加方式 | 做法 |
| --- | --- |
| 从片段 | 把片段从资源面板拖到图表上。节点建好时已经设好这个片段，标题也以它命名：`Play walk_forward` |
| 空的 | **Add Node**（添加节点）→ **Pose**（姿势）→ **Sequence Player**，然后在它的 **Clip**（片段）行选片段 |
| 作为整个状态 | 把片段拖进[状态机](./state-machines.md)：得到一个以片段命名的状态，播放器已经连到状态的 **Output Pose** |
| 换片段 | 在 **Clip** 行选另一个，或者从资源面板把片段拖到这一行上。标题跟着变 |

### 引脚

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Clip** | Clip | 这一行的片段 | 只在 **Clip** 做成引脚时才有。见[用变量选片段](#用变量选片段) |
| **Loop**（循环） | Bool | 这一行原来的设置：**Loop** 为开，**Once**（单次）为关，**Use Clip's Setting**（使用片段设置）时取片段自己的 **Loop** | 只在 **Loop** 做成引脚时才有。开为循环，关为只播一次 |
| **Start Position**（起始位置） | Float | 这一行的值 | 只在 **Start Position** 做成引脚时才有 |
| **Play Rate**（播放速率） | Float | 1 | 时间的倍数，每帧读取。见[播放速率](#播放速率) |
| **Pose**（输出） | Pose | | 播放头所在处片段的姿势 |

做成引脚的设置排在节点最前面，顺序和检视面板里一样，然后才是 **Play Rate**。

### 设置

| 设置 | 默认 | 作用 | 用途 / 坑 |
| --- | --- | --- | --- |
| **Clip** | 空 | 播哪个片段。可以做成引脚 | 空着是错误：`Sequence Player has no clip assigned` |
| **Loop** | **Use Clip's Setting** | 播放头到结尾时是否绕回。见[循环](#循环)。可以做成引脚 | 靠[退出时间](./state-machines.md#退出时间)离开的状态用 **Once** |
| **Start Position** | 0 | 每次播放器重新开始时，播放头从片段的第几秒开始。可以做成引脚 | 两份 `idle` 设不同的值，一群角色就不会同时呼吸 |
| **Sync Group**（同步组） | 空 | 它所在的[同步组](#同步组与标记)。空着表示不加入 | 由 **Blend**（混合）混合的两个行走循环 |
| **Sync Role**（同步角色） | **Can Be Leader**（可作为主导者） | 在组里是 **Can Be Leader** 还是 **Always Follower**（始终为跟随者） | 长度绝不能决定步调的播放器用 **Always Follower** |

### 循环

| **Loop** | 播到片段结尾时 | 倒着播，到开头时 |
| --- | --- | --- |
| **Use Clip's Setting** | 照片段自己的 **Loop**（见[基本设置](../../clips/index.md#基本设置)） | 同左 |
| **Loop** | 不管片段怎么设，都绕回开头 | 绕回结尾 |
| **Once** | 停在最后一帧不动。片段本身是循环的，在这里也停在最后一帧，不会跳回第一帧 | 停在第一帧 |

做成引脚后，**Loop** 变成一个 Bool 引脚：开为循环，关为只播一次。**Use Clip's Setting** 没有引脚形式：引脚的初值就是做成引脚那一刻这一行给出的值（**Use Clip's Setting** 下就是片段自己的 **Loop**），所以光做成引脚什么都不会变，直到你给引脚连线或勾选它。从那以后由引脚说了算：之后再改片段自己的 **Loop**，就影响不到这个播放器了。

### 播放速率

| **Play Rate** | 播放头 |
| --- | --- |
| 1 | 片段自己的速度 |
| 0.5 / 2 | 半速 / 两倍速。通知、曲线和根运动也跟着变快或变慢 |
| 0 | 停住：姿势保持不动，也不触发通知 |
| 负数 | 倒着播。在 **Once** 下会停在开头：要倒放一个只播一次的片段，把 **Start Position** 设成片段长度 |
| 任何值，当播放器在同步组里跟随时 | 忽略：跟随者按组的步调走 |

这个引脚每帧都读，所以给它连一个变量，就能让脚稳稳踩在地上：**Vanilla Player**（原版玩家）的 `Rate` 就是为此准备的，见[Java 更新](../java-updates.md#rate)。

### 起始位置

| 情况 | 播放头从哪开始 |
| --- | --- |
| 片段范围内的值 | 片段的第这么多秒 |
| 超过结尾，循环的播放器 | 绕回到片段里 |
| 超过结尾，**Once** | 最后一帧 |
| 做成引脚并已连线 | 播放器重新开始那一刻引脚上的值。播放器运行中改它没有作用，要等下一次重新开始 |

播放器在下面这些情况会重新开始（播放头回到 **Start Position**，同步位置被忘掉）：

| 事件 | 见 |
| --- | --- |
| 实体的图表刚创建时 | |
| 它在状态机里所在的状态被重新进入 | [状态机](./state-machines.md) |
| 带 **Reset Child On Activation**（激活时重置子节点）的 **Blend**，或带 **Reset Child On Activate**（激活时重置子节点）的混合列表，把它的分支从零权重带回来 | [混合](./blending.md) |
| 做成引脚的 **Clip** 换成了另一个片段 | [用变量选片段](#用变量选片段) |

### 每帧做什么

| 它 | 说明 |
| --- | --- |
| 有自己的播放头 | 同一个片段上的两个序列播放器是两个各自独立的播放头 |
| 让播放头前进 帧时间 × **Play Rate** | 只在它有权重时：没人看的分支停在原处。见[权重](./index.md#权重决定谁运行) |
| 播放头经过片段的通知时触发它们 | 以它在姿势里所占的份额作为通知的权重，见[通知与混合](../../clips/notifies.md#通知与混合)。在同步组里，默认只有主导者的通知会触发 |
| 加上片段的曲线 | 每个值乘以它在姿势里所占的份额：占姿势 30% 的行走给出它曲线值的 30%。见[曲线](../../clips/curves.md) |
| 处理片段的位移 | 按它在姿势里所占的份额。位移是移动实体、留在姿势里还是丢掉，由蓝图的 **Root Motion Mode**（根运动模式）决定，见[根运动模式](../../clips/root-motion.md#根运动模式) |

实体加载时找不到的片段会播放绑定姿势，游戏日志会说明是哪个（`clip not found`）。

### 叠加片段

设置了 **Additive**（叠加）的片段存的是差值，不是姿势。播放它的序列播放器输出的就是这个差值：单独用会把角色折成一团。把它连到 **Apply Additive**（应用叠加）或 **Apply Mesh Space Additive**（应用网格体空间叠加）的 **Additive** 引脚上，见[叠加动画](./blending.md#叠加动画)。它的曲线输出的也是差值，位移也一样，除非位移像普通片段那样被拿走（见[谁移动什么](../../clips/root-motion.md#谁移动什么)）。怎样把片段做成叠加的：[叠加片段](../../clips/additive.md)。

### 用变量选片段

武器的待机、生物的嘲讽，在游戏运行时才挑：把 **Clip** 做成引脚，用变量喂给它。

1. 在 Blueprint 标签里添加变量 `IdleClip`，把它的 **Type**（类型）设成片段资产类型（见[类型](../variables.md#类型)）。给它一个默认值，比如 `idle`。
2. 选中序列播放器，打开 **Clip** 行末尾的 **Pin** 开关。节点上出现一个 **Clip** 引脚。
3. 从 Blueprint 标签把 `IdleClip` 拖到图表上，把它的获取节点连到 **Clip**。

| 当 | 结果 |
| --- | --- |
| 变量指向另一个片段 | 播放器用新片段从 **Start Position** 重新开始，而不是从半中间接进来 |
| 变量是空的，或指向找不到的片段 | 绑定姿势 |
| 引脚未连线 | 播放做成引脚时的那个片段 |

::: warning 片段引脚做不到的事
- 只有变量的获取节点能喂给它。连别的东西都是错误：`a Sequence Player's Clip pin can only be driven by a variable of that asset type …`。
- 这样选的片段在蓝图加载时不会检查：普通播放器下放了叠加片段，也没有任何警告。
- 它的曲线只对蓝图已经从直接指定的片段（播放器的 **Clip** 行、混合空间的采样）里认识的曲线名生效。这个片段的其他曲线会被跳过。
:::

### 例子：共用一个蓝图的角色

几个预制体都播 `my_anim`。它们之间应该有两点不同：播哪个待机，以及从待机的哪里开始，这样一排角色就不会同时呼吸。

1. 添加两个 **Scope**（作用域）为 **Exposed**（公开）的变量：`IdleClip`（片段类型，默认 `idle`）和 `IdleOffset`（`float`，默认 0）。
2. 在待机的序列播放器上，把 **Clip** 和 **Start Position** 做成引脚。把 `IdleClip` 的获取节点连到 **Clip**，把 `IdleOffset` 的连到 **Start Position**。
3. 保存。现在每个预制体的 **Animation Blueprint**（动画蓝图）组件在 **Blueprint Overrides**（蓝图覆盖）下都有 `IdleClip` 和 `IdleOffset` 两行：给每个预制体各自的待机和偏移，比如 0、0.7 和 1.4 秒。

见[作用域](../variables.md#作用域)和[蓝图覆盖](../variables.md#蓝图覆盖)。

::: tip
没做成引脚的设置读起来更省，在检视面板里也更容易看到。只把需要被改变的设置做成引脚。
:::

## 混合空间

播放一个[混合空间](../../blend-spaces/index.md)：由几个片段混合出一个姿势，位置由一两个数字决定。运动动画就是这样搭起来的。

<figure>
<img src="/assets/entitystudio/animation/blendspace-node.webp" alt="把 locomotion_8way 拖到动画图表上得到的 Blend Space 节点：引脚 X、Y 和 Play Rate，连到 Output Pose；检视面板里有 Blend Space、Sync Group 和 Sync Role">
<figcaption>把 <code>locomotion_8way</code> 拖到动画图表上并选中。把 <code>Direction</code> 连到 <b>X</b>，<code>Speed</code> 连到 <b>Y</b>。</figcaption>
</figure>

| 添加方式 | 做法 |
| --- | --- |
| 从混合空间 | 从资源面板把它拖到图表上：得到一个标题为 `Blend Space: locomotion` 的 **Blend Space** 节点 |
| 空的 | **Add Node** → **Pose** → **Blend Space**，然后在它的 **Blend Space** 行选资产 |
| 作为整个状态 | 把混合空间拖进状态机：得到一个以它命名的状态，节点已经连到状态的 **Output Pose** |

### 引脚和设置

| 引脚 | 类型 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Blend Space** | Blend Space | 这一行的资产 | 只在 **Blend Space** 做成引脚时才有：由混合空间变量的获取节点选择用哪个混合空间 |
| **X** | Float | 0 | 横轴上的点，用这条轴自己的单位：`locomotion` 里是 `Speed` |
| **Y** | Float | 0 | 竖轴上的点。两个引脚一直都在；单轴的混合空间忽略 **Y** |
| **Play Rate** | Float | 1 | 共享循环速度的倍数 |
| **Pose**（输出） | Pose | | 混合后的姿势 |

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Blend Space** | 空 | 用哪个混合空间。选一个，或把一个拖到这一行上。可以做成引脚。空着是错误：`Blend Space has no asset assigned` |
| **Sync Group**、**Sync Role** | 空、**Can Be Leader** | 和序列播放器上一样；见[同步组里的混合空间](#同步组里的混合空间) |

不管资产是什么，两个轴引脚都留在节点上：如果引脚跟着资产变，每次有人编辑共用的混合空间，节点就会丢一根连线。

### 它怎么处理 X 和 Y

```mermaid
flowchart LR
    I["X 和 Y"] --> S["平滑"]
    S --> C["钳制或环绕"]
    C --> W["采样权重"]
    W --> P["混合后的姿势"]
```

1. 按混合空间轴上的设置平滑每个值：**Smoothing Time**（平滑时间）和 **Smoothing Type**（平滑类型）。这样速度在一个 tick 里从 0 跳到 6，混合也不会突变。
2. 把点限制在每条轴的范围内，或者在开了 **Wrap Input**（环绕输入）的轴上绕回。
3. 找出这个点周围的采样并把它们混合，最多同时三个。

这些都在资产上设置，不在节点上：见[轴设置](../../blend-spaces/index.md#轴设置)和[采样怎样混合](../../blend-spaces/index.md#样本怎么混合)。

| 坑 | |
| --- | --- |
| **X** 和 **Y** 用轴自己的单位 | 从 0 到每秒 6 格的轴，要的是每秒多少格的速度，不是 0 到 1 的比例 |
| 超出范围的输入会被钳制 | 在没开 **Wrap Input** 的轴上，0 到 6 的轴上速度 9 按 6 播放 |
| 进入它所在的状态时，节点会重新开始 | 循环回到开头，平滑也忘掉旧的输入，这样混合不会从一个过时的值扫过整个混合空间 |

### 播放速率与共享循环

混合空间的所有采样都按各自长度的同一比例播放，这个比例前进的步调由混合决定：`walk_forward`（约 0.82 秒）和 `trot_forward`（约 0.9 秒）在整个混合过程中都停在各自循环的同一点上。普通 **Blend** 下的两个序列播放器做不到这一点。循环长度怎么算：[采样之间的同步](../../blend-spaces/index.md#样本之间的同步)。

**Play Rate** 加快的是这个共享循环，而不是一个个地加快采样：通知、曲线和位移一起变快，脚步保持同步。

| **Play Rate** | 循环 |
| --- | --- |
| 1 | 混合自己的步调 |
| 2 / 0.5 | 两倍快 / 一半快 |
| 0 | 停住 |
| 负数 | 倒着走，仍然循环 |
| 任何值，当它在同步组里跟随时 | 忽略 |

片段是原地走、而腿必须跟上实体真实的移动速度时，就用它：把 **Vanilla Player** 的 `Rate` 连进来，内置玩家就是这么做的。

| 在状态机里 | |
| --- | --- |
| **Exit Time**（退出时间） | 在共享循环上计算。混合空间总是循环，所以永远不算播完：每次循环经过那个点，退出时间都会触发 |
| **Playback Ratio**（播放比例） | 共享循环走到的比例，0 到 1 |

### 用变量选混合空间

把 **Blend Space** 做成引脚，再把混合空间变量的获取节点连进去，和[片段引脚](#用变量选片段)一样：用一个变量把潜行的运动动画换成行走的，不用第二个节点。

| 当 | 结果 |
| --- | --- |
| 变量指向另一个混合空间 | 新的混合空间从头开始它的循环，平滑也重新开始 |
| 它是空的，或指向找不到的混合空间 | 绑定姿势 |
| 只有获取节点能驱动这个引脚 | 连别的东西都是错误 |

### 例子：按速度行走

在 `my_anim` 里，`Speed` 由 **Vanilla Player**（或事件图表）写入：

1. 把 `locomotion` 拖到主动画图表上。
2. 从 Blueprint 标签把 `Speed` 拖到它旁边，把 **Value**（值）连到 **X**。
3. 把 **Pose** 连到 **Output Pose**。
4. 在 **Preview Values**（预览值）里依次输入 `Speed` 2、4、6，然后 0：预览会走（`walk_forward`）、小跑（`trot_forward`）、疾跑（`sprint_forward`）、站着（`idle`）。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.en.vtt" srclang="en" label="English">
</video>
<figcaption>动画蓝图概览页里的视频，<code>my_anim</code> 就是在那里做的：把 <code>locomotion</code> 拖到图表上，把 <code>Speed</code> 连到 <b>X</b>，从大约 0:55 起 <b>Preview Values</b> → <code>Speed</code> 2、4、6 和 0。</figcaption>
</figure>

还要方向的话，`locomotion_8way` 这样的双轴混合空间在 **X** 里接 `Direction`、在 **Y** 里接 `Speed`，见[八方向运动](../../blend-spaces/index.md#八方向移动)。

## 瞄准偏移

**Aim Offset** 节点播放一个由叠加瞄准姿势组成的混合空间，把结果叠加在它的 **Base**（基础）姿势之上。怎样做采样、节点的引脚和设置，以及弓的例子，都在[瞄准偏移](../../blend-spaces/aim-offsets.md)。

## 同步组与标记

两个混在一起的片段只有步调一致才好看：两只左脚在同一时刻落地。**Blend Space** 会让自己的采样保持同步。**同步组**对彼此独立的播放器做同样的事：**Blend** 下的两个序列播放器、交叉淡化期间两个状态里各一个播放器、上半身层和腿。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/sync-group.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/sync-group.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/sync-group.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/sync-group.en.vtt" srclang="en" label="English">
</video>
<figcaption>这里 Alpha 固定为 0.5。步调不一致时，两种摆腿相互抵消，变成拖着脚蹭；在同步组 <code>Feet</code> 里，步子是完整的。</figcaption>
</figure>

### 加入同步组

在所有应该一起动的播放器的 **Sync Group** 里输入同一个名字。空着表示不加入。

| 谁 | |
| --- | --- |
| 能加入 | **Sequence Player**、**Blend Space**、**Aim Offset**。蒙太奇从不加入 |
| 在哪里 | 蓝图里的任何地方：主动画图表、状态内部、蓝图自己的层。一个名字在整个蓝图里就是一个组 |
| 跨蓝图 | 由另一个蓝图填入的层（见[动画层](../layers.md)）会加入调用它的蓝图里同名的组：武器的上半身和角色的腿保持同步。调用方蓝图没用到的名字自成一组 |
| 拼写 | 必须完全一致：`Feet` 和 `feet` 是两个组 |
| 做成引脚 | 不行：组在检查蓝图时就定下了，所以 **Sync Group** 没有 **Pin** 开关 |

### 主导者和跟随者

每一帧，每个组里有一个成员**主导**，其余的**跟随**：

1. 在设为 **Can Be Leader** 且有权重的成员中，权重最大的那个主导。选谁依据的是上一帧，所以新的主导者在它开始占最大权重的一帧之后才接手。
2. 主导者按自己的时钟、用自己的 **Play Rate** 播放，就像不在任何组里一样。
3. 其他成员跟随它：步调始终和它一致；只有能按标记对上时（见下），位置才和它一致。

| **Sync Role** | 意思 |
| --- | --- |
| **Can Be Leader** | 权重最大时可以主导。在从行走到小跑的 **Blend** 下，alpha 低于 0.5 时行走主导，高于 0.5 时小跑主导 |
| **Always Follower** | 从不主导：用于长度绝不应该决定步调的播放器，比如很短的呼吸层，或叠在腿上的上半身片段 |

| 情况 | 结果 |
| --- | --- |
| 所有成员都是 **Always Follower** | 没有主导者，每个都按自己的时钟播放，就像没分组一样 |
| 组的第一帧 | 还没选出主导者：所有成员各自自由地跑一帧 |
| 主导者失去主导 | 新的主导者保持自己的位置，整组从那里接着走 |

### 跟随者怎么跟随

| 跟随者 | 跟随方式 |
| --- | --- |
| 片段带有主导者的[同步标记](../../clips/sync-markers.md) | **按标记**：如果主导者从 `LeftFoot` 到 `RightFoot` 走了 40%，跟随者就被放到它自己的 `LeftFoot` 和 `RightFoot` 之间 40% 的位置，不管两个片段的时间安排差别多大 |
| 其他情况（没有标记，或由混合空间主导） | **按步调**：每帧它走过自身长度的比例，和主导者走过它自身长度的比例相同。它从不被放到主导者的位置：它保持开始时的偏移，这个偏移来自它自己的 **Start Position** |

一起开始、循环形状相同的播放器，只靠步调就够了：它们停在各自循环的同一比例上。对晚开始的播放器就不够（它的状态在半步中被进入，就会一直落后那么多），对形状不同的循环也不够（左脚在 8% 落地的行走和左脚在 15% 落地的跑步）。标记能同时解决这两点：不管跟随者什么时候加入，都把标记的时刻对齐。怎样添加标记，以及跟随者到底什么时候能用上它们：[同步标记](../../clips/sync-markers.md#同步组怎么用它们)。

| 对跟随者来说 | 按标记 | 按步调 |
| --- | --- | --- |
| 方向 | 跟主导者一样，包括倒放，不管它自己的 **Play Rate** 怎么设 | 同左 |
| 速度 | 忽略它自己的 **Play Rate** | 同左 |
| 加入时，或步调不一致一帧后回来时 | 直接放到组的位置，而不是移过去，所以中间的东西既不触发也不产生位移 | 从当前位置接着走 |
| 跑在减速的主导者前面 | 在原地等主导者追上，而不是退回去再经过已经触发过的通知 | 保持它的偏移 |

### 同步组里的通知

| 谁的通知会触发 | |
| --- | --- |
| 主导者的 | 总是 |
| 跟随者的 | 只有开了 **Trigger On Follower**（在跟随者上触发）的通知。每一步的两个脚步声变成一个 |
| 和主导者播同一个片段的跟随者 | 算作主导者 |
| 混合空间主导时，所有成员 | 混合空间没有单独一个片段可以算作主导者的片段，所以每个成员都算在主导 |

见通知页里的[触发设置](../../clips/notifies.md#触发设置)和[同步组](../../clips/notifies.md#同步组)。

### 同步组里的混合空间

**Blend Space** 节点可以像任何播放器一样当成员，比如让上半身层和腿保持同步。

| 混合空间是 | 它 |
| --- | --- |
| 主导者 | 按自己的步调乘以它的 **Play Rate** 走共享循环，组跟随它。它不提供标记，所以其他成员都按步调跟随 |
| 跟随者 | 按组的步调走共享循环，忽略自己的 **Play Rate** |

序列播放器主导时，跟随的混合空间的采样只触发开了 **Trigger On Follower** 的通知。

### 例子：行走和小跑同步

用 **Blend** 混合 `walk_forward` 和 `trot_forward`，把 `Speed` 连到 **Alpha**，用 **Map Range**（映射范围）把它变成 0 到 1：**In Range Min**（输入范围最小值）2、**In Range Max**（输入范围最大值）4，见[浮点值](./index.md#浮点值)。

```mermaid
flowchart LR
    W["Play walk_forward"] --> B["Blend"]
    T["Play trot_forward"] --> B
    S["Speed"] --> B
    B --> O(["Output Pose"])
```

| 节点 | **Sync Group** | **Sync Role** |
| --- | --- | --- |
| `Play walk_forward` | `Feet` | **Can Be Leader** |
| `Play trot_forward` | `Feet` | **Can Be Leader** |

| Alpha | 主导者 | 跟随者 |
| --- | --- | --- |
| 低于 0.5 | 行走，按自己的步调 | 小跑，按行走的步调 |
| 高于 0.5 | 小跑 | 行走 |

默认它们按步调跟随。一起开始的话，它们停在各自循环的同一比例上；而 `es_player` 的移动片段都在步伐的同一点（左脚支撑的正中间）开始循环，所以步子是对齐的。不过落脚的时刻并不完全重合：小跑每一步脚着地的时间更短。要让落脚的时刻重合，并让半步中加入的播放器也保持同步，就在两个片段的可编辑副本上给两只脚都打上标记（帧数见[例子：行走和小跑同步](../../clips/sync-markers.md#例子：走路和小跑步调一致)），改播这两个副本：它们就会按标记跟随。

::: tip 或者用混合空间
对按一个数字排布的片段，[混合空间](../../blend-spaces/index.md)不用任何同步组就能做到这一点。同步组是给不在同一个混合空间里的播放器用的：跨状态、跨层、跨 **Blend**。
:::

## 下一步

- [混合、叠加和缓存姿势](./blending.md)：把播放器产出的东西混在一起。
- [状态机](./state-machines.md)：按规则在播放器之间切换。
- [同步标记](../../clips/sync-markers.md)：在片段上标出落脚点。
