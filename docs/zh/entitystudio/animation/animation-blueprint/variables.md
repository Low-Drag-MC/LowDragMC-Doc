# 变量

变量是动画蓝图用到的数值：`Speed`、`Direction`、`Falling`，武器挥砍时用的那个片段。事件图表和 Java 更新写它们；动画图表、状态机的过渡规则和层读它们。整个蓝图共用一张表。

```mermaid
flowchart LR
    J["Java 更新"] --> V["变量"]
    EG["事件图表"] --> V
    S["脚本"] --> V
    V --> AG["动画图表"]
    V --> TR["过渡规则"]
    V --> L["层"]
```

## 添加变量

点 Blueprint 标签里 **Variables**（变量）那一行上的 **+**，或者右键 → **Add Variable**（添加变量）。你会得到一个名叫 `NewVar` 的 `float`（之后是 `NewVar1`、`NewVar2`……），它是选中的，设置在检视面板里。在那里给它改名、选类型。

<figure>
<img src="/assets/entitystudio/animation/abp-variable-inspector.webp" alt="选中变量 Speed 的检视面板：Name、Type、Written By Vanilla Player、Scope、默认值">
<figcaption>选中的变量 <code>Speed</code>。<b>Written By</b> 表示它由一个 Java 更新填写。</figcaption>
</figure>

## 变量设置

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Name**（名称） | `NewVar` | 图表和脚本用这个名字叫它。区分大小写：`speed` 不是 `Speed` |
| **Type**（类型） | `float` | 它存什么。是一个搜索框：输入几个字母 |
| **Written By**（写入者） | | 只在选中的某个 Java 更新会写这个变量时显示：是哪一个。见[锁定的变量](#锁定的变量) |
| **Scope**（作用域） | **Local**（局部） | **Exposed**（公开）：用这个蓝图的每个预制体都能给它一个自己的值。**Local**：只有蓝图自己设它 |
| **Replicate**（复制） | 关 | 从服务端发到玩家的游戏里。只有能发送的类型才显示 |
| 默认值 | 0、false、类型的空值 | 没人设它之前的值 |

## 名称

在 **Name** 里输入新名字，或者右键那一行 → **Rename Variable**（重命名变量）。已经用过的名字或空名字会被拒绝：输入框变红。

改名会改掉每张图表里叫这个变量的每个节点：主动画图表、事件图表、每个层，以及每个状态机和函数里面。别的都不用改。

::: warning 脚本和命令也按名字找它
脚本的 **Set Anim Variable**（设置动画变量）、`/es param`，以及组件的 **Blueprint Overrides**（蓝图覆盖）都按名字找变量。它们不会跟着一起改名。
:::

## 类型

类型决定变量能存什么，也就决定了在哪里能读它。

| 类型 | 存 | 动画图表能不能读 |
| --- | --- | --- |
| `float` | 带小数的数：速度、角度、权重 | 能 |
| `int` | 整数：一个状态，**Blend Poses by Int**（按整数混合姿势）的下标 | 能 |
| `bool` | 真或假 | 能 |
| `Vector3` | 三个数：一个方向，给 **Modify Bone**（修改骨骼）的每个轴一个角度 | 能 |
| 其他数字类型，比如 `double` 或 `long` | 数字，在蓝图里收窄成 `float` | 能 |
| 资产类型（片段、混合空间、蒙太奇……） | 哪个资产：一种武器的挥砍、一个角色的待机 | 能，通过接受这种资产的引脚 |
| 事件图表认识的其他东西（移动组件、实体、字符串……） | 一个对象 | 事件图表能读；动画图表只能通过 **Get Reference Variable**（获取引用变量）接到同类型的引脚上 |

::: info 数字和对象
数字（`float`、`int`、`bool`、向量）是动画图表拿来混合的东西：过渡规则、混合权重、混合空间的 **X** 都读它们。存对象的变量，比如事件图表一直拿着的那个移动组件，和它们放在一起。事件图表能读也能设；动画图表只能把它交给同类型的节点引脚。
:::

改类型时：

| 会发生 | 为什么 |
| --- | --- |
| 默认值回到新类型的空值 | 旧的值放不进去 |
| 它的每个 **Get**（获取）和 **Set**（设置）都换成新的引脚类型 | 让连线保持正确 |
| 接不上的连线停在一个标记上 | 你把类型改回去，它会自己回来 |
| 检视面板重新生成 | 默认值那一行跟着类型变 |

## 作用域

| 作用域 | 谁来设 | 用来 |
| --- | --- | --- |
| **Local**（默认） | 只有蓝图：它的事件图表、它的 Java 更新、运行时的脚本 | 蓝图自己算出来的一切：`Speed`、`Direction`、`Falling` |
| **Exposed** | 还有用它的每个预制体，在组件的 **Blueprint Overrides** 里 | 共用一个蓝图的角色之间不同的东西：待机片段、走路速度倍率、左撇子开关 |

**Exposed** 变量会在播放这个蓝图的每个 **Animation Blueprint**（动画蓝图）组件的 **Blueprint Overrides** 下多出一行。见[蓝图覆盖](#蓝图覆盖)。

## 复制

勾上后，变量的值一变，就会从服务端发到每个画着这个实体的玩家的游戏里。

| 该勾的 | 不该勾的 |
| --- | --- |
| 只有服务端知道的：姿态、蓄力等级、拔出的是哪把武器 | 每个玩家的游戏自己就能算出来的：速度、方向、是否在地面上。读移动组件不花什么，也不用发送 |
| 服务端脚本用 **Set Anim Variable** 设的值 | 事件图表每次更新都设的值：反正会盖掉服务端发来的 |

| 规则 | |
| --- | --- |
| 谁发 | 服务端。玩家自己的游戏可能提前设这个值，比如在预测一个蒙太奇时；服务端的值到了就替换它 |
| 哪些类型 | 数字，以及能写下来的对象，比如资产。存移动组件或实体的变量发不了：没有这个勾选项 |
| Java 更新的变量 | 从不发：Java 更新在每个游戏里每帧都写它们。没有这个勾选项 |

::: warning 不勾就什么都不发
服务端上由脚本或命令设的变量，不勾 **Replicate** 就不会出现在任何人的屏幕上。
:::

## 默认值

变量检视面板的最后几行设置它的默认值：一个数字、一个勾选框、向量的 **X** / **Y** / **Z**、资产的选择器。这是它开始时的值，也是预览在你改 **Preview Values**（预览值）之前用的值。

由 Java 更新写入的变量仍然可以改默认值：Java 更新不在预览里运行，所以预览用的就是它。

## 删除变量

右键它那一行 → **Delete Variable**（删除变量）。

| 图表 | 用到它的节点会怎样 |
| --- | --- |
| 事件图表 | 它的 **Get Variable**（获取变量）和 **Set Variable**（设置变量）节点跟着一起删掉 |
| 动画图表、过渡规则、层 | 节点留着，诊断栏会显示 `Error: unknown variable: 'Speed'`，直到你删掉它们，或把变量加回来 |

选中的 Java 更新会写的变量不能删除；它那一行上没有 **Delete Variable**。

## 读和设

| 在哪 | 读 | 设 |
| --- | --- | --- |
| 动画图表和层 | **Get Speed**（获取 Speed） | 不能：姿势图表只读 |
| 过渡规则 | **Get Speed** | 不能 |
| 事件图表 | **Get Variable** | **Set Variable** |
| Java 更新 | 能 | 能 |
| 预制体上别处的脚本 | **Get Anim Variable**（获取动画变量）：读的是脚本设的值，不是事件图表算出来的 | **Set Anim Variable**（`bool`、`float` 或 `int`） |
| 预制体 | | **Blueprint Overrides**，只限 **Exposed** 变量 |
| 命令 | | `/es param`、`/es flag` |

要放一个，就把它那一行从 Blueprint 标签拖到图表上。在事件图表里会弹出菜单问你要 **Get Speed** 还是 **Set Speed**（设置 Speed）。双击那一行会在前面那张图表的中间放一个 **Get**。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-variable-drop.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-variable-drop.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-variable-drop.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-variable-drop.en.vtt" srclang="en" label="English">
</video>
<figcaption>放到动画图表上，<code>Speed</code> 变成一个读取节点。放到事件图表上，会弹出菜单让你选 <b>Get Speed</b> 或 <b>Set Speed</b>。</figcaption>
</figure>

| 节点 | 引脚 |
| --- | --- |
| **Get Speed**（动画图表） | **Value**（值）：它当前的值，类型就是它的类型 |
| **Get Variable**（事件图表） | 它当前的值，类型就是它的类型。在图表的检视面板里选变量 |
| **Set Variable**（事件图表） | 输入：执行引脚和新值，类型就是它的类型。输出：执行引脚，接着往下走 |

同一次更新里，一个 **Set** 之后的每个 **Get** 都能看到它：事件图表从上往下运行，然后动画图表读结果。

### 从脚本设置

预制体上的脚本（一把武器、一个技能、角色自己的逻辑）用 **Set Anim Variable** 告诉动画只有它知道的事：变量的名字、类型 **Bool**（布尔）、**Float**（浮点）或 **Int**（整数）、值。**Target**（目标）是带着动画蓝图的对象，或者组件本身；不连的话就是脚本自己所在的对象。

| 会发生 | |
| --- | --- |
| 在运行脚本的那个游戏里 | 立刻写入；动画图表从下一次更新起读到它 |
| 在其他玩家的游戏里 | 只有变量勾了 **Replicate**、并且脚本是在服务端上运行的才会 |
| 如果事件图表也设同一个名字 | 事件图表说了算：它在后面运行 |

所以把活分开：事件图表读移动组件，脚本设移动组件不知道的东西。

### 从命令设置

| 命令 | 设 |
| --- | --- |
| `/es param <name> <value> [targets]` | 一个 `float` 变量 |
| `/es flag <name> true [targets]`、`/es flag <name> false [targets]` | 一个 `bool` 变量 |

两个都作用于 `[targets]` 里每个播放动画蓝图的实体：用 `/es spawn` 或 `/es spawn alive` 生成的实体，或者穿着预制体的玩家。不写 `[targets]` 时，作用于 256 格内除你以外最近的这种实体（`@s` 设你自己的）。它们在服务端上设，所以变量必须勾 **Replicate** 才能显示出来；没勾时回复里会写 `(not replicated: …)`。在世界里试状态机很方便：`/es flag Armed true`。

## 蓝图覆盖

在预制体上，**Animation Blueprint** 组件会在 **Blueprint Overrides** 下给每个 **Exposed** 变量列一行：这个预制体自己的值。

<figure style="max-width: 380px">
<img src="/assets/entitystudio/animation/abp-blueprint-overrides.webp" alt="my_first_entity 里 es_player 的 Animation Blueprint 组件，展开着 Blueprint Overrides：一行 Speed，设成 0">
<figcaption>在 <code>my_anim</code> 里把 <code>Speed</code> 设成 <b>Exposed</b> 并保存后，组件的 <b>Blueprint Overrides</b> 下出现一行 <b>Speed</b>。</figcaption>
</figure>

| | |
| --- | --- |
| 行 | 变量的名字，配上它类型对应的编辑控件：数字、勾选框、资产选择器 |
| 空着 | 用蓝图自己的默认值 |
| 保存 | 和预制体存在一起。服务端和玩家的游戏都用同一个预制体建出来，所以不用发送 |
| 生效 | 给实体建蓝图时：之后事件图表仍然可以改它 |

什么都没公开的蓝图不显示 **Blueprint Overrides** 标题。勾上 **Exposed** 并保存蓝图后，检视面板里已经打开的组件会加上这一行。

## 锁定的变量

选中的 Java 更新按名字和类型找到它要写的变量，所以只要这个更新还选着：

| 不能 | 能 |
| --- | --- |
| 改名、改类型、删除 | 改默认值 |
| 勾 **Replicate** | 在每张图表里读它；在事件图表里设它，事件图表在这个更新之后运行 |

它那一行上显示一个链接图标，它的检视面板里有一行 **Written By**。去掉这个 Java 更新就解锁了；变量还在，变成普通变量。见 [Java 更新](./java-updates.md)。

## 下一步

- [事件图表](./event-graph.md)：每次更新从实体里设置变量。
