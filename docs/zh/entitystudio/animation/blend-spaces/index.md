# 混合空间

**混合空间**把片段沿一个或两个数值排开，混合离当前值最近的那几个。把 `idle` 放在速度 0，`walk_forward` 放在 2，`trot_forward` 放在 4，`sprint_forward` 放在 6（单位是格每秒）：速度为 3 时，实体处在走路和小跑的正中间，没有接缝。

```mermaid
flowchart LR
    I["X 和 Y"] --> S["平滑"]
    S --> C["钳制或环绕"]
    C --> W["样本权重"]
    W --> P["混合后的姿势"]
```

每一帧，混合空间取连进来的值，如果你要求就先平滑，找到这个点周围的样本，再混合它们的姿势。它的所有样本步调一致地播放，所以走路和小跑混合时会落在同一只脚上。

## 新建一个

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blend-space.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blend-space.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blend-space.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/blend-space.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 资源面板 → **Animation**（动画）→ **Blend Space**（混合空间），选 **global**（或你自己的文件夹），右键空白处 → **Add a New Resource**（添加新资源），然后重命名为 `locomotion`。
2. 双击它。在 **Asset Details**（资产细节）里，把 **Preview Subject**（预览主体）设为 **Prefab**（预制体）、`es:my_first_entity`：这是预览显示的东西。
3. 新的混合空间只有一个轴 **X**，从 0 到 1。展开 **Horizontal Axis**（水平轴）：**Name**（名称）`Speed`，**Maximum**（最大值）6，**Grid Divisions**（网格分段）6。
4. 从资源面板 → **Animation Clip**（动画片段，在 **cache** 文件夹里）把片段拖到 **Layout**（布局）网格上：`idle` 放在 0，`walk_forward` 放在 2，`trot_forward` 放在 4，`sprint_forward` 放在 6。
5. 在网格里拖动来移动预览点，看混合效果。**Save**（保存）。

::: tip
先设好轴的范围再放样本。之后再改 **Minimum**（最小值）或 **Maximum**，样本不会跟着移动，结果它们会落在网格上别的位置。
:::

## 编辑器

<figure>
<img src="/assets/entitystudio/animation/blendspace-editor-numbered.webp" alt="混合空间编辑器打开 locomotion，三个部分标了号">
<figcaption>混合空间编辑器打开的是 <code>locomotion</code>。</figcaption>
</figure>

| 面板 | 内容 |
| --- | --- |
| **Asset Details** | 资产的所有内容都在一个列表里：预览主体、各个轴和每个样本。见[资产细节](#资产细节) |
| **Preview**（预览） | 在预览主体上播放网格上那个点的混合 |
| **Layout** | 样本网格，上面有 **Save** 按钮。见[布局网格](#布局网格) |

预览播放的是编辑器里现在的样子，不管保存没有：移动一个样本，预览马上按新的布局混合。

| 预览控件 | 作用 |
| --- | --- |
| 重新开始 | 让混合的循环从头开始 |
| 播放 / 暂停 | 也可以按 **Space** |
| 速度列表 | 以 x0.1 到 x10.0 播放预览 |
| **RM: Ignore**（根运动：忽略）/ **RM: Reset**（根运动：重置）/ **RM: Loop**（根运动：循环） | 预览怎么处理导入时从片段里提出来的位移：原地播放、每次循环转回来时把身体放回原处，或一直走下去。见[根运动](../clips/root-motion.md) |
| **View**（视图） | **Floor**（地面：模型脚下的地面）和 **Display Info**（显示信息：三角形、骨骼，以及预览的开销） |

### 保存

| 要 | 做法 |
| --- | --- |
| 保存 | 网格上方的 **Save**，或在 Layout 面板里按 **Ctrl+S** |
| 看有没有未保存的更改 | 标签页的名字以 `*` 结尾 |
| 丢掉更改 | 关闭标签页，选择不保存 |

<!-- check: the blend space editor seems to have no undo history (nothing in gui/editor/blendspace registers one); confirm Ctrl+Z does nothing there, then add a tip saying so -->

蓝图按路径引用混合空间，所以保存后的改动会传到所有用它的蓝图：它们都不用再保存一次。

### 内置混合空间

内置玩家的混合空间（`locomotion`、`sneak`、`crawl`、`fly`、`turn`、`sneak_turn`、`bow_aim_right`、`bow_aim_left`）列在 **built-in**（内置）下面。它们打开时显示 **(built-in, read only)**（内置，只读）：可以选中样本、移动预览点，但什么都不会改，**Save** 也不起作用。要改其中一个，右键它 → **Copy**（复制）到你自己的文件夹里。

内置的 `locomotion` 是一个做好的二维空间：打开它，看看一个混合空间是怎么布局的。`bow_aim_right` 和 `bow_aim_left` 是沿视角俯仰（-60 到 60）的单轴空间，样本是完整的拉弓姿势（不是叠加的）；它们和自己播放的片段同名。见[不用叠加](./aim-offsets.md#不用叠加)。

## 资产细节

| 行 | 是什么 |
| --- | --- |
| **Preview Subject** | 预览显示什么：**None**（无）、**Source Model**（源模型，然后选 **Model**（模型））或 **Prefab**（然后选 **Prefab**）。这是查看用的设置：它记在资产旁边，从不存进资产，改它也不算未保存的更改。打开一个没有设置它的混合空间时，会选它的片段导入自的那个模型 |
| **Two Dimensional**（二维） | 关：一个轴。开：加上 **Vertical Axis**（竖直轴）。关掉时它的设置会保留，所以再打开时会恢复 |
| **Horizontal Axis** | X 轴，见[轴设置](#轴设置) |
| **Vertical Axis** | Y 轴，只在 **Two Dimensional** 开着时有 |
| **N Blend Samples**（N 个混合样本） | 每个样本一组，见[样本](#样本) |

## 轴设置

两个轴的行一样。

| 设置 | 默认 | 作用 | 用在 / 注意 |
| --- | --- | --- | --- |
| **Name** | X 轴是 `X`，Y 轴是 `Y` | 轴在网格上的标签 | 按你连进来的东西命名：`Speed`、`Direction`。不管叫什么，节点的引脚都还是 **X** 和 **Y** |
| **Minimum** | X 轴 0，Y 轴 -1 | 最小值。低于它的输入会被钳制到它，开了 **Wrap Input**（环绕输入）时从另一端绕回来 | 改它不会移动样本 |
| **Maximum** | 两个轴都是 1 | 最大值，同样钳制或环绕 | 必须大于 **Minimum**：不大于时，资产保存时会把它存成比 Minimum 稍大一点 |
| **Grid Divisions** | 4 | 这个轴上网格分几格，1 到 64。只用来放样本：混合不管它 | 让网格线落在要放样本的地方：-180 到 180 的轴设 8，每 45° 一条线 |
| **Snap to Grid**（对齐到网格） | 开 | 在网格上放下或拖动的样本会落在最近的网格线上 | 要放在两条线之间就关掉。在[样本](#样本)里输入的数字从不对齐 |
| **Wrap Input** | 关 | 这个轴是一个圆：超过一端的输入从另一端绕回来，平滑也走近的那条路绕过去，而不是穿过整个网格回去 | 用于 -180 到 180 的方向，两端都表示正后方。**两端放同一个片段**：环绕改的是输入怎么移动，不是哪些样本参与混合 |
| **Smoothing Time**（平滑时间） | 0 | 输入变化后多少秒才稳定下来。0 是不平滑。大于 0 时会出现更多行 | 见[平滑](#平滑) |

### 平滑

<figure>
<img src="/assets/entitystudio/animation/blendspace-smoothing-rows.webp" alt="Horizontal Axis 的 Smoothing Time 为 0.4，Smoothing Type 列表展开">
<figcaption><b>Smoothing Time</b> 大于 0：出现 <b>Smoothing Type</b>、<b>Damping Ratio</b> 和 <b>Max Speed</b>。</figcaption>
</figure>

不平滑时，跳变的输入（速度在一个 tick 里从 0 变到 6）会让混合突然跳变。平滑后，混合会在 **Smoothing Time** 里跟上输入。

| 行 | 何时显示 | 默认 |
| --- | --- | --- |
| **Smoothing Type**（平滑类型） | **Smoothing Time** 大于 0 | **Spring Damper**（弹簧阻尼） |
| **Damping Ratio**（阻尼比） | 类型是 **Spring Damper** | 1 |
| **Max Speed**（最大速度） | 类型是 **Exponential**（指数）或 **Spring Damper** | 0（不限） |

| Smoothing Type | 怎么跟上输入 | 过了 Smoothing Time 之后 |
| --- | --- | --- |
| **Averaged**（平均） | 把最近 Smoothing Time 里的所有输入取平均，每个分量一样 | 完全到位 |
| **Linear**（线性） | 同样取平均，输入越旧分量越小，按直线递减 | 完全到位 |
| **Cubic**（三次） | 同样取平均，最近的输入几乎算满，旧的到很晚才掉下去 | 完全到位 |
| **Ease In/Out**（缓入/缓出） | 同样取平均，半个窗口之前的输入分量最大，最新和最旧的最小 | 完全到位 |
| **Exponential** | 按差距的大小缩小差距：开始快，最后慢 | 走完约 93% |
| **Spring Damper** | 像弹簧一样把值拉向输入 | 走完约 97% |

| 设置 | 作用 |
| --- | --- |
| **Damping Ratio** | 只用于 **Spring Damper**。1 能又快又平滑地到达，不会冲过目标。小于 1 会冲过头再摆回来：0.7 左右可能看起来更自然。0 永远停不下来。大于 1 会很迟钝 |
| **Max Speed** | 平滑后的值最快能移动多快，单位是轴单位每秒：方向轴上设 90，每秒最多转 90°。0 是不限 |

| 当 | 平滑 |
| --- | --- |
| 节点重新开始（进入它在[状态机](../animation-blueprint/anim-graph/state-machines.md)里所在的状态） | 重新开始，直接取第一个输入，这样混合不会从一个旧值扫过整个空间 |
| 你改了 **Smoothing Type** 或 **Smoothing Time** | 重新开始 |
| 预览暂停了 | 直接取输入：混合直接跳到预览点 |
| **Spring Damper** 在没开 **Wrap Input** 的轴上冲过头 | 停在轴的端点 |

::: tip
内置玩家的 `locomotion` 用的是 **Exponential**：速度轴 0.3 秒，方向轴 0.4 秒。这样换按键时一步之内就能跟上，而身体转身时短暂地几乎停下，也不会让混合在整个空间里甩来甩去。
:::

## 样本

**N Blend Samples** 把每个样本列成一组，组名是它的片段名加上它在列表里的位置（从 0 数）：按[新建一个](#新建一个)里的顺序放的话，`walk_forward` 是 `walk_forward (1)`。选中样本的那一组是展开的，其他的折叠着。

| 行 | 作用 |
| --- | --- |
| **Clip**（片段） | 这个样本播放的片段。选另一个就原地换掉 |
| **X** | 它在水平轴上的位置，单位是轴单位 |
| **Y** | 它在竖直轴上的位置（只有二维才有） |
| **Delete Sample**（删除样本） | 删掉它 |

在这里输入的数字原样使用：不对齐，也不限制在轴的范围内。

片段找不到的样本会保留它的位置，所以它周围的样本仍然在正确的范围里混合，但它不贡献姿势。用这个混合空间的蓝图会为它报告 `clip not found`。

## 布局网格

网格显示各个轴的范围，样本是一个个点，标着它们的片段名。顶部有一行字提示各种操作。

| 要 | 做法 |
| --- | --- |
| 加一个样本 | 从资源面板把片段拖到网格上。在开了 **Snap to Grid** 的每个轴上，它会落在最近的网格线上，并被选中 |
| 选中样本 | 点它。它那一组会在资产细节里展开 |
| 移动样本 | 拖动它。松开时重新计算混合 |
| 删除样本 | 右键它 → **Delete Sample** |
| 移动预览点 | 在网格的其他地方按下并拖动 |
| 在样本上移动预览点 | 按下时按住 **Ctrl**：这次按下移动的是预览点，而不是拿起样本 |

| 网格上的 | 表示 |
| --- | --- |
| 绿色十字 | 预览点：你要求混合所在的位置 |
| 暗绿色的点 | 混合真正所在的位置：平滑、钳制或环绕之后的点。设了 **Smoothing Time** 时它会落后于十字；在环绕的轴上，它会从边缘绕过去 |
| 灰线 | 哪些样本和哪些混合：二维空间里的三角形，一维空间里的线 |
| 橙色圆环 | 选中的样本 |
| 边缘的数字和名字 | 每个轴的 **Minimum**、**Maximum** 和 **Name** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blendspace-wrap-smoothing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blendspace-wrap-smoothing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blendspace-wrap-smoothing.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/blendspace-wrap-smoothing.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>locomotion_8way</code>，Direction 上的 <b>Smoothing Time</b> 设为 1，让暗点慢到看得清。开着 <b>Wrap Input</b> 时，它从一边出去，从另一边进来；关掉时，它扫过整个网格回去。</figcaption>
</figure>

在内置或其他只读的混合空间上，可以选中样本、移动预览点，但不能添加、移动或删除任何东西。

## 样本怎么混合

首先，每个轴都按它范围的比例来量：**Minimum** 处是 0，**Maximum** 处是 1。这样 0 到 6 的速度轴和 -180 到 180 的方向轴上的距离就是一样算的，一个轴不会压过另一个。

| 布局 | 在某个点混合哪些样本 |
| --- | --- |
| 一维 | 两边各一个样本，按距离分。在 `locomotion` 里速度为 3 时，一半 `walk_forward`（在 2），一半 `trot_forward`（在 4）。超过最后一个样本时，就只有那个样本 |
| 二维 | 样本连成三角形，就是那些灰线。在三角形里面，三个角按点离它们多近来分配混合。同时最多三个样本 |
| 二维，点在所有三角形之外 | 最近那条边的两个端点 |
| 二维但样本少于三个，或全在一条线上 | 沿那条线混合，和一维空间一样 |
| 两个样本在同一个位置 | 只播其中一个 |

::: tip
在规则的网格上，每个方格被切成两个三角形，所以格子里的一个点混合的是四个角里的三个。灰线显示取的是哪条对角线。又长又细的三角形会让点穿过它们时混合突然变化：加一个样本把它们拆开。
:::

样本带的其他东西也用同样的权重混合：

| 样本带的 | 混合出来是 |
| --- | --- |
| 姿势 | 一个姿势，每个样本按权重算 |
| [曲线](../clips/curves.md) | 加权混合：**Get Curve Value**（获取曲线值）读到的是角色当前所在混合处的值 |
| 根运动 | 加权的位移，按蓝图的 **Root Motion Mode**（根运动模式）使用。见[根运动](../clips/root-motion.md) |
| 通知 | 每个有权重的样本各自触发，见下文 |

## 样本之间的同步

混合空间的所有样本共用循环里的一个位置，用 0 到 1 的比例表示。每个样本都播放到自己长度的这个比例处：走路走到循环的四分之一时，小跑也一样。

循环前进的速度由混合决定。它的长度是各样本长度按权重的平均。`walk_forward` 大约 0.82 秒，`trot_forward` 大约 0.9 秒：在两者正中间时，它们都是大约 0.86 秒转一圈，走路比自己原本的节奏慢一点，小跑快一点。

| 因为共用循环 | 所以 |
| --- | --- |
| 样本停在步伐的同一个点上 | 片段在循环的同一比例处必须处在步伐的同一个点上。`es_player.glb` 的移动片段都从同一个点开始循环（左脚支撑的中间），所以原样就能对齐。它们的着地点不完全落在相同的比例上，见[同步标记](../clips/sync-markers.md#为什么要标记) |
| 只看比例 | 同一个混合空间的样本之间不用片段上的[同步标记](../clips/sync-markers.md) |
| 循环归混合空间管 | 它总是循环，不管它的片段的 **Loop**（循环）怎么设 |
| 节点上的 **Play Rate**（播放速率）缩放循环 | 每个样本、它们的通知、曲线和位移一起加快或放慢，并保持步调一致 |

::: warning 坑：脚步声响两次
每个有权重的样本都按自己在姿势里的份额触发自己的通知。两者混合时，`walk_forward` 上的脚步声和 `trot_forward` 上的都会播放。调高通知的 **Trigger Weight Threshold**（触发权重阈值），让只有占姿势大部分的样本才播放它：一维空间上大约 0.5。见[触发设置](../clips/notifies.md#触发设置)和[通知与混合](../clips/notifies.md#通知与混合)。
:::

::: tip 把待机放进空间里
把 `idle` 放在同一个空间里可以用，但循环长度会混进待机自己的长度，而且身体起步时，步伐从共用循环恰好所在的位置开始。另一种做法是把站立放在空间外面：用一个状态机，站立状态播放 `idle`，移动状态播放混合空间。进入移动状态时，混合空间的循环从头开始，所以每次起步都一样。内置玩家的 `locomotion` 也把站立放在外面。
:::

### 在同步组里

共用的循环让一个混合空间的样本保持步调一致。要让混合空间也和别的播放器保持一致（上半身的层和腿、另一个状态里的播放器），**Blend Space** 节点可以加入一个**同步组**。作为主导者，它用共用循环决定组的节奏；作为跟随者，它按组的节奏前进，不管自己的 **Play Rate**。见[同步组里的混合空间](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#同步组里的混合空间)。

## 八方向移动

二维混合空间可以往任何方向走：横向是方向，纵向是速度。这里用 `es_player.glb` 的八个 `walk_*` 片段围着 `idle` 来搭。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/blendspace-8way.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/blendspace-8way.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/blendspace-8way.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/blendspace-8way.en.vtt" srclang="en" label="English">
</video>
<figcaption>用下面的轴和样本搭成；这里平滑保持为 0。</figcaption>
</figure>

1. 新建一个混合空间 `locomotion_8way`，把它的 **Preview Subject** 设为 **Prefab**、`es:my_first_entity`。
2. 打开 **Two Dimensional**。
3. **Horizontal Axis**：**Name** `Direction`，**Minimum** -180，**Maximum** 180，**Grid Divisions** 8，**Wrap Input** 开，**Smoothing Time** 0.4，**Smoothing Type** **Exponential**。
4. **Vertical Axis**：**Name** `Speed`，**Minimum** 0，**Maximum** 6，**Grid Divisions** 3（行在 0、2、4 和 6），**Smoothing Time** 0.3，**Smoothing Type** **Exponential**。
5. 按下表，把走路片段放在 Speed 2 那一行上，`idle` 放在 Speed 0 那一行的每个点上。`walk_backward` 两端都要放：-180 和 180 是同一个方向。
6. 在网格上拖着十字转一圈。预览应该往每个方向都能走，到底部时慢慢停下来站住。**Save**。

| Speed ↓ / Direction → | -180 | -135 | -90 | -45 | 0 | 45 | 90 | 135 | 180 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 6（可选） | `run_backward` | `run_backward_left` | `run_left` | `run_forward_left` | `sprint_forward` | `run_forward_right` | `run_right` | `run_backward_right` | `run_backward` |
| 4（可选） | `trot_backward` | `trot_backward_left` | `trot_left` | `trot_forward_left` | `trot_forward` | `trot_forward_right` | `trot_right` | `trot_backward_right` | `trot_backward` |
| 2 | `walk_backward` | `walk_backward_left` | `walk_left` | `walk_forward_left` | `walk_forward` | `walk_forward_right` | `walk_right` | `walk_backward_right` | `walk_backward` |
| 0 | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` | `idle` |

方向从身体面向的方向算起：0 是正前方，-90 是左边，90 是右边，-180 和 180 是正后方。

| 为什么 | |
| --- | --- |
| 0 那一行的每个点都放 `idle` | 底边是完整的一行，所以速度 0 时不管什么方向都是单纯的站立，在 0 和 2 之间，每个走路都淡入到站立。如果只在中间放一个 `idle`，底部的两个角会在所有三角形之外 |
| -180 和 180 放同一个片段 | **Wrap Input** 让输入绕回去，但三角形不会：两端各需要一个样本 |
| Direction 上加平滑，并开 **Wrap Input** | 正后方这一个 tick 可能读到 180，下一个 tick 读到 -180。环绕轴上的平滑走近的那条路绕过去，所以走路不会在侧向的走路之间闪来闪去 |

::: tip 脚不打滑
这些片段是按特定的速度做的。内置玩家的 `locomotion` 把 `walk_*` 放在每秒 1.6 格，`trot_*` 放在 4.317 格，`run_*`（连同 `sprint_forward`）放在 5.612 格：分别对应使用物品而减速的玩家、走路和疾跑。要把行放在这些位置，在 Speed 轴上关掉 **Snap to Grid**，然后在[样本](#样本)里输入 **Y** 值。
:::

### 给它输入

在 `my_anim` 里加上 Float 变量 `Speed` 和 `Direction`，把 `locomotion_8way` 拖到动画图表上，把 `Direction` 连到 **X**，`Speed` 连到 **Y**。

| 在 | 用什么填它们 |
| --- | --- |
| 玩家，或由 Minecraft 移动的生物 | **Vanilla Player**（原版玩家）Java 更新：蓝图有这两个变量时，它会写入 `Speed`（在地面上每秒移动的格数）和 `Direction`（相对面向的度数，向右为正） |
| 由 ES 移动的实体 | 事件图表：**Get Owning Movement**（获取所属 Mover）→ **Get Ground Speed**（获取地面速度）写进 `Speed`；用 **Get Velocity**（获取速度）和 **Get Actor Yaw**（获取 Actor 偏航）算 **Calculate Direction**（计算方向），写进 `Direction` |

见[Java 更新](../animation-blueprint/java-updates.md)和[事件图表](../animation-blueprint/event-graph.md)。

## 叠加样本和瞄准偏移

混合空间的样本也可以是**叠加**片段：要加到另一个姿势上的差值，而不是自己的姿势。按角度排开、通过 **Aim Offset**（瞄准偏移）节点播放，它们会让上半身朝角色看的方向倾，不管它正在做什么。这就是**瞄准偏移**，它有自己的一页：[瞄准偏移](./aim-offsets.md)。

| 有叠加样本时 | 编辑器 |
| --- | --- |
| 预览 | 把样本叠在它们量起的那个片段（它们的 **Base Animation**（基础动画））上播放，或叠在绑定姿势上播放，这样你看到的是瞄准在角色身上的样子，而不是一个光秃秃的差值 |
| 网格、轴和平滑 | 和任何混合空间完全一样 |

叠加片段和普通片段要放在不同的混合空间里：只要有一个叠加样本，整个预览就会切换成按叠加方式播放。

## 在动画图表里

从资源面板把混合空间拖到动画图表上：它变成一个 **Blend Space** 节点，标题是 `Blend Space: locomotion`。拖进[状态机](../animation-blueprint/anim-graph/state-machines.md)时，它变成一个以它命名的状态，节点已经连到状态的 **Output Pose**（输出姿势）上。这个节点也在 **Add Node**（添加节点）的 **Pose**（姿势）下面。

把轴的值连到它的 **X** 和 **Y** 引脚上，用轴自己的单位：`locomotion` 用每秒多少格的 `Speed`，`locomotion_8way` 用度数的 `Direction` 和 `Speed`。它的 **Play Rate** 引脚让共用的循环加快或放慢。节点的每个引脚和设置，以及用变量选择混合空间，见 [Blend Space](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md#混合空间)。

## 接下来

- [瞄准偏移](./aim-offsets.md)：按角度排开的叠加样本。
- [播放片段与混合空间](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md)：Blend Space 节点，以及同步组。
