# 叠加片段

**叠加**片段存的不是姿势，而是一个差值，比如「再往前倾 10°」或「肩膀往后一缩」。叠加到任何别的姿势上，它都让那个姿势改变同样的量：走路上叠一个受击抖动，瞄准上叠一次呼吸，奔跑上叠一个瞄准。这一页讲片段这一边：**Basic Settings**（基本设置）里的四个叠加行、差值从什么量起、怎么算出来。把它叠上去的节点见[混合](../animation-blueprint/anim-graph/blending.md#叠加动画)。

```mermaid
flowchart LR
    C["片段姿势"] --> D["差值"]
    B["基础姿势"] --> D
    D --> R["结果"]
    P["任意姿势"] --> R
```

| | 普通片段 | 叠加片段 |
| --- | --- | --- |
| 由 Sequence Player 播放，连到 **Output Pose**（输出姿势） | 角色摆出它的姿势 | 一个下面什么都没有的差值：角色缩成一团 |
| 片段编辑器的预览、**Animation**（动画）组件 | 片段本身 | 片段的完整姿势，就像它不是叠加的一样：见[差值怎么算出来](#差值怎么算出来) |
| 该放在 | 任何放姿势的地方 | **Apply Additive**（应用叠加）或 **Apply Mesh Space Additive**（应用网格体空间叠加）下面、瞄准偏移里，或者在蒙太奇里叠在 Slot 上 |
| 它的「无」 | 绑定姿势 | 完全没有变化：不转、不移动、缩放 × 1 |

## 把片段设成叠加

随模型导入的片段是只读的：先复制一份（片段编辑器里的 **Create Editable Copy**（创建可编辑副本），或右键片段 → **Create Editable Copy**，见[只读片段和副本](./index.md#只读片段和副本)）。然后在副本的 **Basic Settings** 里设好这四行，再 **Save**（保存）。

<figure style="max-width: 420px">
<img src="/assets/entitystudio/animation/clip-additive-rows.webp" alt="hurt 的可编辑副本 hurt_additive 的 Basic Settings：Additive 设为 Local space，Base Pose 设为 Frame of this animation，Base Animation 为空，Base Frame 为 0">
<figcaption><code>hurt_additive</code>：<b>Local space</b>，从它自己的第一帧量起。它的 <b>Name</b> 行仍然是 <code>hurt</code>：副本保留存在片段里面的名字。</figcaption>
</figure>

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Additive**（叠加） | **Not additive**（非叠加） | 片段的姿势是不是差值，是哪一种 |
| **Base Pose**（基础姿势） | **Skeleton reference pose**（骨架参考姿势） | 差值从什么量起 |
| **Base Animation**（基础动画） | 空 | **Scaled animation**（缩放的动画）和 **Animation frame**（动画帧）要读的另一个片段。选一个片段，或把片段拖到这一行上。另外两种不管它 |
| **Base Frame**（基础帧） | 0 | **Animation frame** 和 **Frame of this animation**（本动画的帧）要读的帧。另外两种不管它 |

可编辑片段上这四行总是都显示；基础姿势不读的那几行会被忽略，提示里也这么写。只读片段不显示它们。每次改动是一步撤销。

### Additive（叠加）

| **Additive** | 片段的姿势是 | 用在 |
| --- | --- | --- |
| **Not additive** | 姿势本身 | 所有普通片段 |
| **Local space**（局部空间） | 每根骨骼相对于基础的差值，逐根骨骼，各在父骨骼的坐标系里 | 叠在任意姿势上的后坐、受击抖动、呼吸、倾身。用 **Apply Additive** 叠加 |
| **Mesh space rotation**（网格体空间旋转） | 在角色自己的坐标系里量的转动：「向右 30°」是对整个角色而言的右，而不是绕脊椎的父骨骼转。位置和缩放的差值和 **Local space** 一样 | 不管下面的身体在做什么，都必须保持指向同一个方向的瞄准姿势。用 **Apply Mesh Space Additive** 和 Aim Offset 节点叠加，见[瞄准偏移](../blend-spaces/aim-offsets.md) |

基础姿势弯着的时候，两者的差别就出来了：角色前倾时，**Local space** 的「胸口向右转 30°」会绕着前倾的脊椎转胸口；**Mesh space rotation** 的则是从上往下看向右转 30°，不管脊椎在做什么。

### Base Pose（基础姿势）

| **Base Pose** | 从什么量起 | 读 | 用在 |
| --- | --- | --- | --- |
| **Skeleton reference pose** | 骨架的绑定姿势 | 不读别的 | 做成相对于骨架绑定姿势的偏移的片段 |
| **Scaled animation** | **Base Animation**，取它长度中和本片段相同比例的位置：本片段播到一半，就读基础片段的一半处 | **Base Animation** | 「这个走路，但是倾着身」：从另一个片段改出来、基础跟着它一起动的片段 |
| **Animation frame** | **Base Animation** 的某一帧 | **Base Animation**、**Base Frame** | 从同一个姿势量起的一组姿势，比如从水平瞄准量起的各个弓箭瞄准 |
| **Frame of this animation** | 本片段自己的某一帧，通常是 0 | **Base Frame** | 从一个中性姿势开始的动作：受击抖动、后坐、点头。第一帧是「无」，后面就是动作 |

四种里有三种从一个固定的姿势量起。**Scaled animation** 每一帧都要重新读基础片段，所以每帧要多采样一次。

::: tip Base Frame 数的是关键帧，不是标尺上的帧
**Base Frame** 数的是片段自己的关键帧：0 是第一个，1 是第二个。它不跟编辑器的 **Frame Rate**（帧率）走。超过最后一个关键帧的数字读的是片段结尾。关键帧时间不均匀的片段，按关键帧最多的那根骨骼来数。
:::

::: warning Base Animation 找不到
**Scaled animation** 或 **Animation frame** 的 **Base Animation** 为空或找不到时，不会拒绝播放：它改为从骨架的绑定姿势量起，蓝图放到实体上时游戏日志会说明（`additive clip '…' wanted base pose ANIM_FRAME from '…', which is not here — measuring from the bind pose instead`）。日志用片段 **Name**（名称）行里的名字称呼它，而副本的这一行是从原片段继承来的。这时角色看起来是不对劲，而不是坏掉。叠加效果看起来太强时，查一下日志。
:::

## 差值怎么算出来

把片段设成叠加时，它的关键帧不会改变：它存的仍然是普通的姿势，差值在每次播放片段时才算出来。所以片段编辑器的预览照旧显示片段自己的完整姿势；差值只在图表、混合空间或蒙太奇里才显示出来。

每一帧，逐根骨骼：

| 部分 | 差值 | 叠回到一个姿势上 |
| --- | --- | --- |
| 转动 | 片段的转动相对于基础的转动 | 在姿势自己的转动之后应用 |
| 位置 | 片段的位置减基础的位置 | 加到姿势的位置上 |
| 缩放 | 片段的缩放除以基础的缩放 | 乘到姿势的缩放上 |

| 另外 | |
| --- | --- |
| 片段不驱动的骨骼 | 在片段和基础里一样，所以差值为无 |
| 曲线 | 也变成差值：片段的值减去基础里同名曲线的值。基础里没有的曲线保持原样。见[曲线](./curves.md#曲线怎么混合) |
| 根骨骼 | 它的高度和朝向按做好的样子比较，所以髋部下沉或扭转会体现在差值里。它的位移也算进差值，除非像普通片段那样被拿走，见[谁移动什么](./root-motion.md#谁移动什么) |
| **Force Root Lock**（强制锁定根骨骼） | 在片段或它的基础上开着时，比较之前先把那一边的根骨骼定在第一帧 |
| 权重 | 部分权重时，差值从「无变化」平滑地缩小：一半的 40° 转动就是 20° |

## 使用叠加片段

| 在哪 | 需要 | 详见 |
| --- | --- | --- |
| Sequence Player 接进 **Apply Additive** | **Local space** | [Apply Additive](../animation-blueprint/anim-graph/blending.md#应用叠加) |
| Sequence Player 接进 **Apply Mesh Space Additive** | **Mesh space rotation** | [Apply Mesh Space Additive](../animation-blueprint/anim-graph/blending.md#应用网格体空间叠加) |
| 由叠加片段组成的混合空间，接进两者之一 | 每个样本都是节点要的那一种 | [混合空间](../blend-spaces/index.md) |
| 瞄准偏移 | **Mesh space rotation** 样本 | [瞄准偏移](../blend-spaces/aim-offsets.md) |
| 蒙太奇区段 | 哪种都行：蒙太奇会叠加在 Slot 传下来的姿势上，而不是替换它 | [叠加与动态蒙太奇](../montages/additive-and-dynamic.md) |
| 哪里都不用：改用两个普通姿势 | 片段上什么都不用设：**Make Dynamic Additive**（构建动态叠加）用一个实时姿势减去另一个 | [Make Dynamic Additive](../animation-blueprint/anim-graph/blending.md#构建动态叠加) |

单独播放叠加片段的 Sequence Player 输出的是差值，不是姿势。直接连到 **Output Pose**，角色就会缩成一团。

### 类型对不上时

蓝图放到实体上时，ES 会检查每个叠加输入接的是什么，遇到下面这些情况就写进游戏日志：

| 日志 | 意思 |
| --- | --- |
| `clip … feeds an additive input but is not marked additive` | Apply 节点下面接了一个 **Not additive** 片段：它的完整姿势被当作差值叠加，角色缩成一团 |
| `clip … is a local-space additive but feeds an Apply Mesh Space Additive`（或反过来） | **Additive** 类型和节点对不上 |
| `Make Dynamic Additive produces … deltas but feeds an …` | **Make Dynamic Additive** 的 **Mesh Space**（网格体空间）和它接入的节点对不上 |

片段来自变量的 Sequence Player 不检查：它的片段要到游戏运行时才知道。

## 例子：走路时受击抖动

`hurt` 是从站立姿势开始的全身受击抖动。设成叠加之后，就能叠在走路、待机或瞄准上，不用给每种都做一个受击片段。

1. 在 `es_player` 的 cache 里右键 `hurt` → **Create Editable Copy**，命名为 `hurt_additive`。
2. 在副本的 **Basic Settings** 里：**Additive** → **Local space**，**Base Pose** → **Frame of this animation**，**Base Frame** 0。**Save**。现在第一帧是「无变化」，片段其余部分就是受击抖动离开它的幅度。
3. 在 `my_anim` 的动画图表里，把 `locomotion` 混合空间（**X** 接 `Speed`）接进一个 **Apply Additive** 的 **Base**（基础），把播放 `hurt_additive` 的 Sequence Player 接进 **Additive**，再把 Apply Additive 接进 **Output Pose**。
4. 把 **Preview Values**（预览值）→ `Speed` 设成 2：角色在走路，`hurt_additive` 每循环一次就抖一下。
5. 想在被打时只抖一次，就把 `hurt_additive` 作为蒙太奇叠在 Slot 上播放，而不是用循环的播放器；见[叠加与动态蒙太奇](../montages/additive-and-dynamic.md)。

```mermaid
flowchart LR
    L["混合空间 locomotion"] --> A["Apply Additive"]
    H["播放 hurt_additive"] --> A
    A --> O(["Output Pose"])
```

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/additive-flinch.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/additive-flinch.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/additive-flinch.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/additive-flinch.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_anim</code>，<code>Speed</code> 为 2：先是单纯的走路，然后按第 3 步连好（<code>locomotion</code> 接进 <b>Base</b>，Apply Additive 接进 <b>Output Pose</b>），受击抖动叠在了走路上；再把 <b>Alpha</b> 设为 0.5，抖动变小。</figcaption>
</figure>

用 **Animation frame**、**Base Animation** 设为 `idle`、**Base Frame** 0 也行，只要 `hurt` 和 `idle` 的起始站姿一样。从它自己的第一帧量起不需要别的片段，`idle` 改了也不会跑偏。

## 常见问题

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| 角色对折起来 | Apply 节点下面接了 **Not additive** 片段，或叠加片段直接连到了输出 | 查游戏日志；在片段上设 **Additive**，或把它挪到 Apply 节点下面 |
| 叠加效果是应有的两倍，或角色在绑定姿势里也倾着 | **Base Pose** 是 **Skeleton reference pose**，但片段是从另一个姿势做出来的 | 从那个姿势量起：**Animation frame** 或 **Frame of this animation** |
| 身体一弯，瞄准就跑偏 | 用的是 **Local space** 瞄准 | 用 **Mesh space rotation**，放在 **Apply Mesh Space Additive** 或瞄准偏移下面 |
| 叠加片段上的曲线在 **Apply Additive** 下读出来接近 0 | 在那里曲线也变成差值：片段和它的基础上都打成 1 的曲线读出来是 0。（叠加蒙太奇按打好的值叠加片段的曲线，见[叠加与动态蒙太奇](../montages/additive-and-dynamic.md#规则)） | 只在片段上打这条曲线，或从别的片段读它 |
| 片段编辑器显示完整姿势，不是差值 | 正常：关键帧没变 | 在图表、混合空间或蒙太奇里看它 |
| 基础片段改过之后，片段看起来不一样了 | **Scaled animation** 和 **Animation frame** 读的是基础片段现在的样子 | 如果不能跟着基础变，就从片段自己的帧量起 |
