# 动画层

**动画层**是一段带名字的姿势图表，实体运行时可以被另一个蓝图替换。一个运动蓝图调用它的 `UpperBody` 层；剑的蓝图用剑的姿势填充 `UpperBody`，弓的蓝图用弓的姿势填充它。换武器就换掉了上半身，不碰双腿，走路也不会重新开始。

```mermaid
flowchart LR
    M["my_anim 主图表"] --> L["链接动画层 UpperBody"]
    L --> D["my_anim 自己的 UpperBody"]
    L --> S["sword_anim 的 UpperBody"]
    L --> B["bow_anim 的 UpperBody"]
```

| 部分 | 在哪 | 作用 |
| --- | --- | --- |
| 层 | Blueprint 标签里的 **Animation Layers**（动画层） | 声明一个名字和它接收的姿势，并带着一个默认实现 |
| **Linked Anim Layer**（链接动画层） | 姿势图表里的一个节点 | 调用这个层：把姿势交给它，拿回它的姿势 |
| **Input Pose**（输入姿势） | 层里面的一个节点 | 调用方交进来的姿势 |
| **Layer Overlay**（层覆盖） | 在 **Animation Blueprint**（动画蓝图）组件上 | 用哪些蓝图的实现替换层自己的实现 |

## 声明层

点 Blueprint 标签里 **Animation Layers** 上的 **+**，或者右键它 → **Add Animation Layer**（添加动画层）。层的名字是 `NewLayer`（之后是 `NewLayer1`……），接收一个叫 `In Pose` 的输入，并在它自己的标签里打开，里面有一个 **Input Pose** 和一个 **Output Pose**（输出姿势），还没连起来。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Name**（名称） | `NewLayer` | 调用和覆盖层按它来匹配。不能为空、不能是 `Main`，也不能和别的层重名：被拒绝的名字会保持原样 |
| **Input Poses**（输入姿势） | `In Pose` | 调用方交进来的姿势，用逗号隔开：`In Pose` 或 `Base, Aim`。每个名字两边的空格会被去掉，空的和重复的名字也会被去掉。留空就是一个从零开始搭姿势的层 |

名字和输入姿势合在一起是层的**签名**：另一个蓝图要替代这个层，必须声明一模一样的签名。

| 想要 | 做法 |
| --- | --- |
| 打开它的图表 | 双击它那一行，或者右键 → **Open Layer**（打开层） |
| 改名 | 检视面板里的 **Name**，或者右键 → **Rename Layer**（重命名层）。调用它的每个 **Linked Anim Layer** 都会跟着变 |
| 给一个输入改名 | 在 **Input Poses** 里改那个名字：列表按顺序读，所以第一个名字替换第一个输入。读它的 **Input Pose** 节点会跟着变 |
| 加一个输入 | 在末尾加一个名字：每个 **Linked Anim Layer** 都会多出一个对应的引脚 |
| 删除 | 右键 → **Delete Layer**（删除层）。它的标签会关掉；调用它的地方显示 `Error: unknown animation layer: '…'` |

层那一行显示它的签名：`UpperBody  (In Pose)`。

::: warning 输入列表按位置匹配
每个名字替换的是原来在它那个位置上的名字。从 `Base, Aim` 里删掉前面的名字，`Aim` 就到了第一位：原来读 `Base` 的 **Input Pose** 节点现在读 `Aim`，接到每个 **Linked Anim Layer** 第一个引脚的连线现在喂给 `Aim`，原来喂给 `Aim` 的连线丢了引脚。要去掉一个输入，就从末尾删，或者删完检查一遍连线。
:::

::: warning 改名不会传到别的蓝图
在 `my_anim` 里给 `UpperBody` 改名或改输入，`sword_anim` 和 `bow_anim` 里什么都不会改名。它们的 `UpperBody` 对不上了，就不再填充它，直到你在那边也改名。
:::

## 层的实现

层的标签是一张和主动画图表一样的姿势图表：片段、混合空间、状态机、骨骼控制，最后到它的 **Output Pose**。它在这里搭出来的，就是没有覆盖层替换它时运行的东西。

### Input Pose

调用方交进来的姿势，在一个引脚上。新建层时它就在层的标签里；它可以删掉（一个忽略输入的全身层也是好层），也可以从 **Add Node**（添加节点）里再加回来。

| | |
| --- | --- |
| 标题 | **Input Pose** |
| 输出 | 这个姿势，引脚以它读的那个输入命名：**In Pose** |
| **Input Pose**（设置，在图表的检视面板里） | 这个节点给出层的哪个输入姿势，从层的 **Input Poses** 列表里选。留空表示第一个 |

几个 **Input Pose** 节点可以读同一个输入：调用方只算一次，每个节点各复制一份。

| 消息 | 表示 |
| --- | --- |
| `Input Pose is only available inside an animation layer` | 它被粘贴到了主动画图表里 |
| `Input Pose reads an input this layer no longer declares` | 它的输入已经从 **Input Poses** 里去掉了：另选一个 |
| `Input Pose 0 is out of range: this layer declares 0 input pose(s)` | 层的 **Input Poses** 是空的：它没有东西可给。删掉这个节点 |
| `Input Pose cannot be read inside a Save Cached Pose subtree` | 把它从 **Save Cached Pose**（保存缓存姿势）下面挪出来 |

**Add Node** 只在层自己的标签里提供它：主动画图表里没有，层里状态机的状态里面也没有。要把输入和状态机一起用，就在层的最顶层把两者合起来，比如用 [Layered Blend Per Bone](./anim-graph/blending.md#按骨骼分层混合)（按骨骼分层混合）。

<!-- check: Input Pose is not in Add Node inside a state of a machine in a layer (state bodies are AnimGraph, the node is registered for AnimLayerGraph only); the compiler would accept one pasted there (LayerInputPoseEditorNode.layer walks out through nested graphs) — confirm whether pasting works before mentioning it -->

## 调用层

在主动画图表、某个状态的图表或另一个层的标签里加一个 **Linked Anim Layer** 节点，然后在图表检视面板里它的 **Layer**（层）设置中选层。事件图表里没有这个节点。

| | |
| --- | --- |
| 标题 | `Linked Anim Layer: UpperBody`；没选层之前是 **Linked Anim Layer** |
| 输入 | 层的每个输入一个姿势引脚，以输入命名，按层里的顺序排。没选层之前：一个引脚 **In Pose** |
| 输出 | **Pose**（姿势）：层搭出来的姿势 |
| **Layer** | 调用哪个层：这个蓝图自己的层的列表。只在图表的检视面板里显示，节点上没有 |

| 输入引脚 | |
| --- | --- |
| 连了 | 节点有权重的每一帧都会算出来交给层，不管层的实现读不读它 |
| 没连 | 绑定姿势。没有警告：忽略输入的层很常见 |

| 消息 | 表示 |
| --- | --- |
| `Linked Anim Layer has no layer assigned` | 在 **Layer** 里选一个 |
| `unknown animation layer: 'UpperBody' (declared: Hands)` | 它指定的层被删了，或者这个节点是从别的蓝图粘贴过来的。括号里是这个蓝图声明的层；一个都没有时是 `(this blueprint declares none)` |
| `animation layer 'Hands' calls itself (through …)` | 一个层调用了它自己，直接或通过别的层。打破这个循环之前，蓝图不会播放 |

和任何节点一样，在没有权重的分支上的 **Linked Anim Layer** 根本不运行：层的播放头和状态机会停住，直到它的分支重新有分量。

一个典型的上半身层接收运动姿势，改动手臂：

```mermaid
flowchart LR
    BS["locomotion"] --> LL["链接动画层 UpperBody"]
    LL --> OP["输出姿势"]
```

`UpperBody` 里面：**Input Pose** → **Layered Blend Per Bone**（基础：输入；层：从脊柱往上的 `hold_right`）→ **Output Pose**。见 [Layered Blend Per Bone](./anim-graph/blending.md#按骨骼分层混合)。

<figure>
<img src="/assets/entitystudio/animation/abp-layer-main.webp" alt="主动画图表：Get Speed 接到 locomotion 的 Blend Space，经过 Linked Anim Layer: UpperBody，接到 Output Pose">
<figcaption>主动画图表调用这个层：运动姿势从 <b>In Pose</b> 进去，层的结果从 <b>Pose</b> 出来。</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/animation/abp-layer-body.webp" alt="UpperBody 层的标签：Input Pose 接到 Layered Blend Per Bone 的 Base，Play hold_right 接到 Blend 0，它的 Pose 接到 Output Pose">
<figcaption><code>UpperBody</code> 标签里面：输入作为基础，<code>hold_right</code> 从 <code>spine</code> 往上混合在它上面。</figcaption>
</figure>

### 有两个输入的层

一个层可以接收不止一个姿势。**Input Poses** 为 `Base, Aim` 的瞄准层，每次调用都有两个引脚：**Base** 上接运动姿势，**Aim** 上接瞄准姿势。在里面，两个 **Input Pose** 节点，一个设成 `Base`，一个设成 `Aim`，把它们交出来。

<figure>
<img src="/assets/entitystudio/animation/layer-two-inputs.webp" alt="主动画图表：Get Speed 接到 locomotion，它的 Pose 接到 Linked Anim Layer: Aiming 的 Base 引脚，bow_aim_right 的 Sequence Player 接到它的 Aim 引脚，层的 Pose 接到 Output Pose">
<img src="/assets/entitystudio/animation/layer-two-inputs-body.webp" alt="Aiming 标签：一个读 Base 的 Input Pose 节点接到 Layered Blend Per Bone 的 Base，另一个读 Aim 的 Input Pose 节点接到 Blend 0，分层混合接到 Output Pose">
<figcaption>上图，主动画图表调用 <code>Aiming</code>（<b>Input Poses</b> 为 <code>Base, Aim</code>）：<b>Base</b> 上是 <code>locomotion</code>，<b>Aim</b> 上是 <code>bow_aim_right</code>。下图，<code>Aiming</code> 标签里面：一个 <b>Input Pose</b> 设成 <code>Base</code>，一个设成 <code>Aim</code>，这里用一个 Layered Blend Per Bone 从 <code>spine</code> 往上合起来。</figcaption>
</figure>

### 在两处调用同一个层

| 层由……运行 | 两个调用它的 **Linked Anim Layer** 节点得到 |
| --- | --- |
| 它自己的实现 | 两份独立的副本：各有各的播放头和状态机，各算各的 |
| 一个覆盖层 | 一份副本，每帧往前走一次：播放头是共用的。它的姿势每次调用算一次，每次用那次调用的输入姿势 |

## 用另一个蓝图填充层

**覆盖层**是一个声明了同名、同输入的层，并为它搭了自己实现的蓝图。作为覆盖层时，它的主动画图表从不运行；只运行它的层。

1. 做一个 `bow_anim`，**Target Skeleton**（目标骨架）或 **Preview Subject**（预览主体）和 `my_anim` 用同一副骨架。
2. 点 **Animation Layers** 上的 **+**；命名为 `UpperBody`，**Input Poses** 为 `In Pose`，和 `my_anim` 里一样。
3. 搭它的实现：**Input Pose** → 一个从 `spine` 往上混合 `bow_aim_right` 的 **Layered Blend Per Bone** → **Output Pose**。保存。
4. 在预制体上，在它的 **Animation Blueprint** 组件（播放 `my_anim` 的那个）的 **Layer Overlay** 里加上 `bow_anim`。

| 覆盖层 | |
| --- | --- |
| 匹配 | 按层的名字和输入姿势，见下 |
| 填充 | 只填它声明的那些层。其余的层保留 `my_anim` 自己的实现 |
| 运行 | 它自己的事件图表和 Java 更新，用它自己的变量：武器的覆盖层可以算只有它需要的东西 |
| 也会拿到 | 从外面设到组件上的值，比如脚本的 **Set Anim Variable**（设置动画变量），按名字 |
| 开始 | 链接上时运行它的 **Event Initialize Animation**（事件初始化动画） |
| 播放在 | 这个实体的骨架上：它的片段应该是为和 `my_anim` 相同的骨架做的 |

实体运行时改 **Layer Overlay** 从不会让底层蓝图重新开始：状态机和片段照常走下去，能在迈步途中换武器就靠这一点。去掉一个覆盖层，层自己的实现就回来了。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-layer-overlay.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-layer-overlay.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-layer-overlay.en.vtt" srclang="en" label="English">
</video>
<figcaption>作为玩家玩 <code>my_first_entity</code>，它用的是 <code>my_anim</code>：先是它自己的 <code>UpperBody</code>，然后在预制体的 <b>Layer Overlay</b> 里加上 <code>bow_anim</code>。手臂拉开了弓；腿仍然按 <code>my_anim</code> 走路。</figcaption>
</figure>

### 匹配

| 规则 | |
| --- | --- |
| 同名 | 完全一样：`upperBody` 填不了 `UpperBody` |
| 同样的输入姿势 | 同样的名字、同样的顺序。`In Pose` 和 `Base` 是不同的层，尽管都只接收一个姿势 |
| 被调用 | 只有某个 **Linked Anim Layer** 调用的层才能被填充。声明了但从没被调用的层，从来不会被用到 |
| 两个覆盖层声明了同一个层 | **Layer Overlay** 列表里靠下的那个填充它。列表不能调整顺序：把应该让出的那个去掉 |
| 空行、同一个覆盖层出现两次 | 忽略 |

### 覆盖层自己的变量

覆盖层有自己的变量表。`bow_anim` 里叫 `Speed` 的变量不是 `my_anim` 的 `Speed`：只有写 `bow_anim` 变量的东西才会写它。

| 会写覆盖层变量的 | 不会写的 |
| --- | --- |
| 它自己的事件图表 | `my_anim` 的事件图表 |
| 它自己的 **Java Updates**（Java 更新），在它的 **Basic Settings**（基本设置）里选 | `my_anim` 的 Java 更新 |
| 按名字从外面设到组件上的值：**Set Anim Variable**、复制来的变量、`/es param` | 组件上的 **Blueprint Overrides**（蓝图覆盖）：它们只给 `my_anim` 的 **Exposed**（公开）变量用 |

::: tip 需要移动信息的覆盖层
如果 `bow_anim` 的实现要读 `Speed`，也给 `bow_anim` 加上 **Vanilla Player**（原版玩家）Java 更新，或者在它自己的事件图表里算 `Speed`。不然它会停在默认值，覆盖层就像角色站着不动那样播放。见 [Java 更新](./java-updates.md)。
:::

### 覆盖层里的事件

| 事件 | 在覆盖层里 |
| --- | --- |
| **Event Initialize Animation** | 链接上时，在底层蓝图自己的之后。每次重新生成时都会再运行，比如保存之后 |
| **Begin Play**（开始运行） | 在游戏里，和底层蓝图的一起；后来才链接的覆盖层在链接上时运行 |
| **Event Update**（事件更新） | 每次更新，紧跟在底层蓝图的之后，不管它的层那时有没有权重 |
| **Event Post Evaluate Animation**（事件动画求值后） | 在底层蓝图的之后 |
| **On Animation Notify**（动画通知时）、**On Anim Notify State**（动画通知状态）系列事件 | 为它自己的层实现播放的片段触发。蒙太奇的通知交给底层蓝图 |
| **Event Linked Animation Layers Initialized**（事件链接动画层已初始化） | 从不：这个事件属于底层蓝图，见[下面](#event-linked-animation-layers-initialized) |

覆盖层被取下时，它的事件图表会停掉：它的等待、定时器和绑定的事件也一起去掉。

### 覆盖层和底层蓝图共用什么

| | |
| --- | --- |
| 蒙太奇 | 覆盖层的层里的 **Slot**（槽位）节点播放底层蓝图的蒙太奇，和底层蓝图里的一样。见[槽位与组](../montages/slots-and-groups.md) |
| 同步组 | 它的播放器加入底层蓝图里同名的[同步组](./anim-graph/playing-clips-and-blend-spaces.md#同步组与标记)：拿弓走路也能和腿的步伐一致 |
| 曲线 | 它的片段的曲线会加到底层蓝图的曲线里：`my_anim` 里的 **Get Curve Value**（获取曲线值）、曲线 alpha 和变形目标都能看到它们 |
| 根运动 | 它的片段提取出的位移，和底层蓝图自己的一样移动身体 |
| 实体 | 它的事件图表读的实体和移动组件，和底层蓝图的一样 |
| 屏幕上的大小 | 在 **Update Rate Optimization**（更新频率优化）下，和底层蓝图在同一个大小档，用于它的骨骼控制的 **LOD Threshold**（LOD 阈值） |

### 运行时更换覆盖层

**Layer Overlay** 属于服务端发给每个玩家、并随世界一起保存的东西。在 Java 里，在服务端上对 `AnimationBlueprintComponent` 调用 `setLayerRefs(List<String>)` 来设置它，参数是覆盖层引用的列表；`layerRefs()` 把它读回来。

| 改动 | 会发生 |
| --- | --- |
| 加了一个覆盖层 | 大约一帧之后、或者它的资产一加载好就生成并链接上。底层蓝图照常播放 |
| 留在列表里的覆盖层 | 从原来的地方接着走：它们的播放头和变量不受影响 |
| 去掉了一个覆盖层 | 放掉它：它填充的层回到底层蓝图自己的实现。之后再加回来，它会从头开始，变量回到默认值 |
| 另一个覆盖层现在填充某个层 | 从下一帧起由它的实现接手；底层蓝图的状态机和播放头不受影响 |

<!-- check: changing Layer Overlay from the Runtime inspector while playing is under investigation; describe it here once settled -->

### 在游戏里编辑覆盖层

在有实体穿着 `bow_anim` 的时候保存它，大约六十帧之内，实体会按新保存的版本重新生成它：它的层从头开始（播放头回到开头，状态机回到 **Entry**（入口）），变量回到默认值，**Event Initialize Animation** 再运行一次。`my_anim` 照常播放。

保存 `my_anim` 本身会重新生成整个蓝图：底层蓝图连同它的覆盖层一起从头开始。

### 没有东西填充时

| 情况 | 结果 |
| --- | --- |
| **Layer Overlay** 是空的 | 每个层在这个蓝图里运行它自己的实现 |
| 覆盖层一个都没声明图表调用的层 | 什么都不变；日志写一次 `layer overlay '…' implements none of the layers this graph calls (names and input poses must match)` |
| 覆盖层对上了一部分层，没对上另一部分 | 它填充对上的那些；其余的保留自己的实现，日志里不会提到它们 |
| 找不到覆盖层的资产 | 层保留自己的实现；日志写一次 `layer overlay '…' was not found, or has no compiled graph; the layers it would fill keep their own bodies`。资产一出现就会链接上 |
| 覆盖层有错误 | 不链接；日志说它编译失败，或者加载失败 |
| 覆盖层的片段是为别的骨架做的 | 照样链接，在这副骨架上播放：这副骨架没有的骨骼会被略过，每根写一行日志（`layer overlay '…': clip …: joint not in skeleton: …`） |
| 层自己的 **Output Pose** 没连 | 绑定姿势，层的标签里有一条警告。新建的层一开始就是这样：它的 **Input Pose** 没连到 **Output Pose** |

## Event Linked Animation Layers Initialized

在底层蓝图的事件图表里运行一次，紧跟在 **Event Initialize Animation** 之后，在它的覆盖层第一次链接上时。层都就位之后才要做的事，接在它后面。见[事件图表](./event-graph.md#事件)。

不管是不是每个覆盖层都已经能链接上，它都只运行一次：资产还在加载的覆盖层会晚些链接上，这个事件不会再运行。只有底层蓝图本身重新生成时，它才会再运行。

## 观察层的运行

| 在哪 | 显示 |
| --- | --- |
| 蓝图编辑器的预览 | 层自己的实现。预览里不应用 **Layer Overlay**，即使 **Preview Subject** 是一个预制体 |
| 调试器 | 实体实际播放的样子，包括覆盖层 |

在调试器的 **Animation Blueprint** 部分，底层蓝图的层标签在运行它自己的实现时是亮的。一旦有覆盖层填充了这个层，那个标签就暗下去：在 **Live**（实时）列表上方的选择器里选覆盖层，比如 `bow_anim`，就能看到它的变量和它亮着的 `UpperBody` 标签。见[调试与性能](./debugging-and-performance.md#选择覆盖层)。

::: tip 在覆盖层自己的编辑器里预览它的实现
`bow_anim` 的主动画图表作为覆盖层时从不运行，所以可以拿来当试验台：在里面把播放 `walk_forward` 的 **Sequence Player**（序列播放器）接到一个 **Linked Anim Layer: UpperBody**，再接到 **Output Pose**。`bow_anim` 自己的预览就会显示走路时它拉弓的手臂。
:::

## 性能

| | 开销 |
| --- | --- |
| 覆盖层编译后的图表 | 只做一次，穿着它的所有实体共用。第一个穿上它的实体在游戏自己的线程上编译它 |
| 每个穿着覆盖层的实体 | 各有一份自己的副本：它的变量，以及每次更新都运行的事件图表和 Java 更新，即使它的层没有权重 |
| 输入姿势 | **Linked Anim Layer** 每个连了线的输入都会算出来，不管实现读不读它 |
| 层自己的实现被调用两次 | 两份副本，都要算。覆盖层被调用两次只往前走一次 |
| 工作线程 | 底层蓝图和它的覆盖层要么一起去工作线程，要么都不去：只要有一个覆盖层的事件图表必须留在主线程，就会把它们全留在那里 |

见[调试与性能](./debugging-and-performance.md#性能)。

## 下一步

- [Java 更新](./java-updates.md)：由 Java 代码写入的变量。
- [动画蓝图组件](./component.md)：**Layer Overlay** 所在的地方。
