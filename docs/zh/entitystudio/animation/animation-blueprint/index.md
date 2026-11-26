# 动画蓝图

**动画蓝图**是一种资产，每一帧决定模型摆出什么姿势。它读取实体在做什么，把这些变成几个数值，再按这些数值把片段混合成一个姿势。这一页讲它由什么组成、怎么运行；这一节的其他页面逐个讲每个部分。

```mermaid
flowchart LR
    E["实体"] --> J["Java 更新"]
    J --> EG["事件图表"]
    EG --> V["变量"]
    V --> AG["动画图表"]
    AG --> P["姿势"]
    P --> R["渲染器"]
```

## 它由什么组成

| 部分 | 是 | 页面 |
| --- | --- | --- |
| **Variables**（变量） | 图表之间带名字的数值：`Speed`、`Direction`、`Falling`。整个蓝图共用一张表 | [变量](./variables.md) |
| **Event Graph**（事件图表） | 每次算姿势之前运行的脚本：读取实体，设置变量 | [事件图表](./event-graph.md) |
| **Main Anim Graph**（主动画图表） | 把变量变成姿势：片段、混合空间、状态机、蒙太奇槽位、骨骼控制，最后到 **Output Pose**（输出姿势） | [动画图表](./anim-graph/index.md) |
| **Animation Layers**（动画层） | 带名字的几段姿势图表，可以被另一个蓝图替换，比如每种武器一套上半身 | [动画层](./layers.md) |
| **Java Updates**（Java 更新） | 用 Java 写的代码，在事件图表之前设置变量。ES 自带 **Vanilla Player**（原版玩家） | [Java 更新](./java-updates.md) |
| **Basic Settings**（基本设置） | 编辑器在什么上预览它、它是为哪副骨架做的、它怎么处理根运动 | [编辑器](./editor.md#基本设置) |

蓝图通过 **Animation Blueprint**（动画蓝图）组件在预制体上播放，见[动画蓝图组件](./component.md)。

## 每次更新的运行顺序

在玩家的游戏里，对这个玩家看得到的每个实体，每一帧：

```mermaid
flowchart TB
    M["蒙太奇前进"] --> G["写入玩法数值"]
    G --> J["Java 更新"]
    J --> U["事件更新"]
    U --> A["动画图表"]
    A --> O["输出姿势"]
    O --> PE["动画求值后"]
    PE --> N["通知事件"]
    N --> R["渲染器绘制"]
```

| 步骤 | 发生什么 | 线程 |
| --- | --- | --- |
| 1. 蒙太奇 | 正在播的蒙太奇按这一帧的时间往前走，赶在图表之前，这样图表采样到的就是它们的新位置 | 主线程 |
| 2. 玩法数值 | 从蓝图外面设的数值（脚本的 **Set Anim Variable**（设置动画变量）、复制来的变量）写进变量 | 主线程 |
| 3. **Java Updates** | 选中的每个 Java 更新从上到下依次运行 | 主线程，或和事件图表一起在工作线程 |
| 4. **Event Update**（事件更新） | 事件图表从 **Event Update** 开始运行：Java 更新写的值，它可以读、可以改，也可以不管 | 主线程，或工作线程 |
| 5. 动画图表 | 从 **Output Pose** 往回拉取：状态机做决定、混合算权重、采样片段和蒙太奇槽位、骨骼控制移动骨骼 | 工作线程，或主线程 |
| 6. 姿势 | 姿势变成骨骼矩阵；根运动移动身体 | 和第 5 步相同 |
| 7. **Event Post Evaluate Animation**（事件动画求值后） | 姿势算完之后运行 | 主线程 |
| 8. 通知 | 这一帧片段经过的通知，触发 **On Animation Notify**（动画通知时）和 **On Anim Notify State**（动画通知状态）系列事件 | 主线程 |
| 9. 绘制 | 蒙皮渲染器和挂在骨骼上的东西用上新姿势 | 主线程 |

在第一次更新之前，只运行一次：先 **Event Initialize Animation**（事件初始化动画），然后 **Event Linked Animation Layers Initialized**（事件链接动画层已初始化），再然后 **Begin Play**（开始运行，只在游戏里）。见[事件图表](./event-graph.md#事件)。

因为同一次更新里事件图表先运行，它设的变量就是动画图表在同一帧里读到的值。

### 帧和 tick

| 运行频率 | 什么 |
| --- | --- |
| 每个渲染帧（屏幕画多快就多快） | 事件图表、Java 更新、动画图表、通知、Post Evaluate |
| 每个游戏 tick（每秒 20 次） | 发送复制的变量、**Begin Play** 和事件图表监听的事件、服务端上的蒙太奇 |

**Event Update** 上的 **Delta Time**（增量时间）是距事件图表上次运行过去的时间，乘以组件的 **Speed**（速度）。它不是固定的一个 tick。

::: info 没人看见的就不运行
姿势、事件图表和 Java 更新只为最近被画过的实体运行。你身后的实体不花任何开销；它回到视野里时，从它的数值停下的地方接着来。不在视野里时，蒙太奇照样按 tick 往前走，所以挥到一半的剑不会冻住。
:::

## 客户端和服务端

| | 玩家的游戏 | 服务端 |
| --- | --- | --- |
| 事件图表和 Java 更新 | 为它画的每个实体运行 | 从不运行 |
| 动画图表（姿势） | 为它画的每个实体算 | 不算，除非 **Server Pose Evaluation**（服务端姿势求值）要求 |
| 蒙太奇 | 播放并混合 | 也播放，按 tick：在服务端触发它们的通知，按它们的根运动移动身体 |
| 变量 | 由事件图表每帧设置 | 由脚本和命令设置；只有勾了 **Replicate**（复制）才发给玩家 |

服务端让蒙太奇保持同步：播放一个蒙太奇时，服务端那份按同一个时钟往前走，所以命中窗口会在动画说的那一刻在服务端打开。默认服务端根本没有姿势；**Server Pose Evaluation** → **While a Montage Plays**（播放蒙太奇时）让它在蒙太奇播放期间有姿势，用来对手或武器做命中检测。见[组件](./component.md#性能与服务端)和[蒙太奇](../montages/index.md)。

## 工作线程

给很多实体算姿势的工作会分摊到工作线程上，和游戏并行；主线程在这一帧结束时等它们算完。组件上的两个开关控制这件事，默认都开着。线程只在这一节讲，其他页面都链接到这里。

| 开关 | 挪到工作线程的 | 什么时候关掉 |
| --- | --- | --- |
| **Pose Graph on Worker**（姿势图表在工作线程运行） | 动画图表：状态、混合、播放头、骨骼控制 | 用 Java 写的自定义节点会碰到它自己实体以外的东西 |
| **Event Graph on Worker**（事件图表在工作线程运行） | Java 更新和事件图表，和姿势一起 | 事件图表里有节点会写共享的东西：生成粒子、播声音、改别的实体、在 Java 里填缓存。调试图表时也要关。关掉它不影响 **Pose Graph on Worker** |

| 在工作线程上安全 | 会让整个事件图表留在主线程，即使开着 **Event Graph on Worker** |
| --- | --- |
| 读取世界、实体和它的移动 | 声明自己不能离开主线程的节点：**Montage Play**（播放蒙太奇）、**Montage Is Playing**（蒙太奇是否在播放）和其他大多数组件函数，连只是查询的那些也算 |
| 变量、数学、**Interp To**（插值到）、**Previous Value**（上次的值）、**Calculate Direction**（计算方向） | 脚本里会等待或监听的节点：等待、定时器、**Bind Event**（绑定事件）、**Custom Script Event**（自定义脚本事件） |
| | 选中的 Java 更新里有还不能上工作线程的。**Vanilla Player** 就不能：选了它的每个蓝图（内置玩家的、`my_anim`）都在主线程上运行 Java 更新和事件图表 |
| | 通过 **Layer Overlay**（层覆盖）链接进来的蓝图有这样的事件图表：底层蓝图和它的覆盖层要么一起去工作线程，要么都不去 |

| 另外 | |
| --- | --- |
| 日志 | 每个蓝图会说一次是哪个节点让它留在了主线程：`Event Graph stays on the render thread: it contains '…'`。Java 更新让它留下时没有日志。什么都不会坏，只是多花一点时间 |
| 声明自己安全的节点 | 仍然可能写共享的东西。遇到这种节点，把 **Event Graph on Worker** 关掉 |
| 蓝图第一次运行 | 它的事件图表先在主线程上跑；从下一帧起才可能挪到工作线程 |
| 调试 Java | 在 Java 调试器里单步跟 Java 更新或自定义节点时，把两个开关都关掉：工作线程上的断点会停住先走到它的那个线程 |
| 始终在主线程 | **Event Post Evaluate Animation**、通知事件和蒙太奇事件，在工作线程算完之后 |

在 Java 里，这两个开关可以在实体运行时改：见[组件的设置](./debugging-and-performance.md#组件的设置)。

## 编译

没有编译按钮。每次改动都会立刻把整个蓝图重新检查一遍，有问题的地方显示在图表底部的那一栏里，见[编辑器](./editor.md#诊断栏)。

| 消息 | 表示 |
| --- | --- |
| `Error: …` | 蓝图不能播放。在游戏里，用它的实体停在绑定姿势，日志里写着 `failed to compile` |
| `Warning: …` | 能播，但有东西不起作用：没连上的姿势输入、没人读的节点 |
| `Error: 2 error(s) inside this blueprint's animation layers — open the layer's tab to see them` | 显示在 **Main Anim Graph** 上：错误在某个层自己的标签里 |

每条消息显示在它的节点所在的那张图表的标签里。骨架上没有的骨骼名字也会报出来。姿势图表的所有消息见[图表报错时](./anim-graph/index.md#图表报错时)。

## 存了什么

一个蓝图就是一个文件 `<name>.es_abp.nbt`，放在资源面板的某个文件夹里。在任何一张图表的标签里按 **Save**（保存），都会写入整个蓝图：

| 存下的 | 谁用 |
| --- | --- |
| Basic Settings | 编辑器 |
| 变量，连同它们的类型、默认值、**Scope**（作用域）和 **Replicate** | 事件图表、组件的 **Blueprint Overrides**（蓝图覆盖） |
| 主动画图表、事件图表、每个层 | 编辑器和游戏 |
| 图表编译后的形式 | 游戏：它播的是这个，不是你看到的图表 |

## 内置蓝图

ES 自带的蓝图（比如内置玩家的那个）列在资源面板 **Animation Blueprint** 页的 **built-in** 下。它们和其他蓝图一样能打开，标签上写着 `(built-in, read only)`：

| 你可以 | 你不能 |
| --- | --- |
| 查看每张图表、每项设置和每个变量 | 改动、添加或删除任何东西；**Save** 是隐藏的 |
| 播放预览，改 **Preview Values**（预览值） | |

想改一个，就把它复制到你自己的文件夹里：在资源面板里右键它 → **Copy**（复制），选文件夹和名字。副本就是一个普通的蓝图。见[内置玩家](../../prefabs/built-in-player.md)。

## 你的第一个蓝图

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.en.vtt" srclang="en" label="English">
</video>
</figure>

用[混合空间](../blend-spaces/index.md)里的 `locomotion` 混合空间，按速度混合走、小跑和疾跑：

1. 资源面板 → **Animation** → **Animation Blueprint**，右键一个文件夹 → **Add a New Resource**（新建资源）。命名为 `my_anim`，然后双击它。
2. 在 **Basic Settings** 里把 **Preview Subject**（预览主体）设成 **Prefab**（预制体），选 `es:my_first_entity`（或者设成 **Source Model**，选 `es_player`）。
3. 点 **Variables** 上的 **+**；在检视面板里把它命名为 `Speed`。
4. 从资源面板把 `locomotion` 拖到 **Main Anim Graph** 上，把它的 **Pose**（姿势）连到 **Output Pose**。
5. 从 Blueprint 标签把 `Speed` 拖到图表上，连到混合空间的 **X**。
6. 在 **Preview Values** 里改 **Speed**：预览会走、小跑、疾跑。**Save**。

要让它在游戏里跟着你走，见[把蓝图放到预制体上](./component.md#把蓝图放到预制体上)。

## 下一步

| 读 | 了解 |
| --- | --- |
| [编辑器](./editor.md) | 编辑器的每个面板和每项设置 |
| [变量](./variables.md) | 类型、作用域、复制、覆盖 |
| [事件图表](./event-graph.md) | 读取实体 |
| [动画图表](./anim-graph/index.md) | 搭出姿势 |
| [动画蓝图组件](./component.md) | 把它放到预制体上 |
