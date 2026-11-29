# 分段

**分段**是蒙太奇里有名字的一段，带一个链接，说明它之后播放哪个分段。分段把一个蒙太奇变成一段小程序：一串攻击、一个按住按键就一直循环的动作、一个在播放中才决定走哪个结尾的选择。这一页讲怎样创建分段、链接它们、在运行时操控它们，还有两个完整的例子。

```mermaid
flowchart LR
    A["Hit1"] --> B["Hit2"]
    B --> C["Hit3"]
    D["Hold"] --> D
    D --> E["Release"]
```

## 分段是什么

| | |
| --- | --- |
| 从哪开始 | 从它自己的 **Time**（时间） |
| 到哪结束 | 到下一个分段的 **Time**，或者到蒙太奇的结尾 |
| 第一个分段 | 总是位于 0。除非指定了别的分段或位置，播放都从这里开始 |
| **Next Section**（下一分段） | 这个分段结束时播放到哪去：另一个分段（时间轴上任何位置，前面的也行）、它自己，或者 **None**（无） |
| 区段 | 分段和区段互不相干：一个分段可以从片段中间开始，一个分段也可以覆盖好几个片段 |

每个蒙太奇至少有一个分段；新蒙太奇有一个位于 0 的 **Default**，不通向任何分段。

## 创建分段

<figure>
<img src="/assets/entitystudio/animation/montage-section-details.webp" alt="蒙太奇编辑器，Sections 行上有三个分段，选中了 Section2：它的 Name、Time 0.1，以及展开的 Next Section 列表，里面有 None、Default、Section2 和 Section3">
<figcaption>在 <code>swing</code> 上双击两次，加了两个分段。选中了 <code>Section2</code>：它的 <b>Next Section</b> 列表。</figcaption>
</figure>

| 在 **Sections**（分段）行上 | 作用 |
| --- | --- |
| 右键空白处 → **New Montage Section at…**（在…处新建蒙太奇分段） | 在那个时间加一个。右键这一行的标题，就在播放头处加一个 |
| 双击空白处 | 在那里加一个 |
| 拖动一个标记 | 移动它。第一个始终在 0。它会吸附到帧、区段边缘、其他标记和曲线关键帧 |
| 选中后按 **Delete**，或右键 → **Delete Selection**（删除所选） | 删掉它，并取消所有通向它的分段的链接。最后一个分段不能删 |
| **Ctrl+C**、**Ctrl+V** | 复制标记，粘贴在播放头处，间距不变。粘贴的标记如果名字已被占用，会换一个新的 `Section<n>` 名字 |
| 鼠标悬停在标记上 | 显示它的标签和时间 |

| 加一个分段时 | |
| --- | --- |
| 它的名字 | `Section<n>`，n 是加上它之后的分段数：新蒙太奇上加的第一个是 `Section2`。在检视面板里改名 |
| 它的时间 | 你点的位置，限制在 0 到蒙太奇结尾之间 |
| 它的链接 | None。但时间上紧挨在它前面的那个分段，如果原来不通向任何分段，现在会通向它：从左往右加分段，就搭成了一条链 |

每个标记的标签说明它通向哪里：

| 标签 | 意思 |
| --- | --- |
| `Hit1 > Hit2` | 接着通向 `Hit2` |
| `Hold (loop)` | 通回它自己 |
| `Hit3`（只有名字） | 不通向任何分段：蒙太奇在这里结束 |

## 分段设置

点一个标记；检视面板显示：

| 行 | 作用 |
| --- | --- |
| **Name**（名称） | 在蒙太奇里唯一。改名时，所有指向它的分段会跟着重新链接。空名字或已被占用的名字会被拒绝 |
| **Time** | 它从哪开始，以秒计。第一个分段的固定为 0（它的提示里也这么说） |
| **Next Section** | **None**，或任意一个分段，包括它自己。选自己就循环；**None** 让蒙太奇在那里结束 |

脚本用的是分段名（**Starting Section**（起始分段）、**Montage Jump To Section**（跳转到分段）……）：起简短、固定的名字，比如 `Hit1`、`Hold`、`Release`。

## 一次链接全部分段

**Basic Settings**（基本设置）里有两个按钮，能一次重新链接所有分段（各算一步撤销）：

| 行 | 按钮 | 作用 | 用于 |
| --- | --- | --- | --- |
| **Link Sections In Order**（按顺序链接分段） | **Create Default**（创建默认） | 每个分段通向时间上的下一个；最后一个不通向任何分段 | 分段被移动过或不按顺序加过之后，要一条简单的链 |
| **Unlink All Sections**（取消链接所有分段） | **Clear**（清除） | 没有分段通向任何地方：每个都播到结尾，然后蒙太奇混出 | 由几个独立招式组成、用 **Starting Section** 挑选的蒙太奇，或者只由脚本来串联的蒙太奇 |

## 链、循环和分支

| Next Section | 分段结束时 |
| --- | --- |
| 另一个分段 | 播放跳到那个分段的开头，即使它在时间轴上更靠前 |
| 它自己 | 再播一遍，只要没有东西改这个链接就一直这样 |
| **None** | 蒙太奇结束：它会混出（见[蒙太奇怎样结束](./blending.md#蒙太奇怎样结束)），即使时间轴上后面还有分段 |

| 形状 | 设置成 | 由什么操控 |
| --- | --- | --- |
| 链：`Hit1` → `Hit2` → `Hit3` | 每个通向下一个 | 不需要：一路播下去 |
| 只有按键才继续的连招 | 全部不链接 | 按键及时按下时调用 **Montage Set Next Section**（设置下一分段） |
| 循环：`Hold` | `Hold` 通向它自己 | 用 **Montage Jump To Section** `Release` 离开它 |
| 分支：`Swing` 之后是 `Recover` 或 `Finisher` | `Swing` 通向 `Recover` | 达成条件时 **Montage Set Next Section** `Swing` → `Finisher` |
| 一组招式：`Left`、`Right`、`Overhead` | 全部不链接 | 由 **Starting Section** 选播哪一个 |

倒着播（负的播放速率）时，蒙太奇沿链接反向走：到了一个分段的开头，就去通向它的那个分段；到了一个没有分段通向它的分段开头，就结束。

## 播放从哪开始

| Play Montage 的输入 | 效果 |
| --- | --- |
| **Starting Section** 指定了一个分段 | 从那个分段的开头开始播放。它优先于 **Starting Position**（起始位置） |
| **Starting Section** 指定的不是分段 | 记一次日志，然后忽略：从 **Starting Position** 开始播放 |
| **Starting Position** | 从蒙太奇开头算起的秒数，限制在 0 到它的长度之间 |

从某个分段开始，和从 0 开始再跳过去不一样：一个从某分段开始的根运动蒙太奇，从第一帧起就按那个分段的位移带着身体走。见[根运动](./root-motion.md)。

## 播放中改链接

| 调用 | 在哪 | 作用 |
| --- | --- | --- |
| **Montage Set Next Section** | 动画蓝图组件，见[组件函数](./playing.md#组件函数) | 改一个分段通向哪里，只对这次播放有效。**Next Section** 为空就取消链接；不是这个蒙太奇里的分段名会被拒绝，保留原来的链接 |
| **Montage Jump To Section** | 动画蓝图组件 | 立刻去一个分段：去它的开头，倒着播时去它的结尾 |
| **Montage Set Next Section Name**（设置下一分段名） | 技能，作用于它正在播放的蒙太奇 | 和 Set Next Section 一样，但如果下一分段名是蒙太奇里没有的，就取消链接 |
| **Montage Jump To Section** | 技能，作用于它正在播放的蒙太奇 | 和组件的一样，在客户端上还会请求服务端也这样做 |
| **Montage Get Current Section**（获取当前分段） | 动画蓝图组件 | 播放头所在的分段；什么都没播放时为空 |

资产从来不会被改：这样设的链接属于这次播放，下一次播放从蒙太奇里保存的链接开始。

| 改链接还是跳转？ | |
| --- | --- |
| **Montage Set Next Section** | 当前分段播到结尾，然后走新的链接。交接发生在制作者对齐过姿势的地方：这一下会做完整，衔接顺滑 |
| **Montage Jump To Section** | 当前分段在当前位置被切断。反应快，但姿势会跳一下，除非混合把它盖住 |

::: warning 在混出开始之前设好链接
一个不通向任何分段的分段，会在它结尾之前 **Blend Out**（混出）那么长的时间处开始蒙太奇的自动混出（设了 **Blend Out Trigger Time**（混出触发时间）的，就在结尾前那么多秒处）。从那一刻起，任何调用都操控不了这个蒙太奇了，见[正在混出的蒙太奇不算在播放](./playing.md#组件函数)。用 `swing_right`（0.3 秒）和 0.25 秒的 Blend Out，链接必须在前 0.05 秒内设好。

做连招时，要么在资产里把分段链接好、按键没来时再取消链接，要么把 **Blend Out Trigger Time** 设成 0，让混出在分段的最末尾才开始（淡出时停在最后一帧）。
:::

## 到达分段边界时发生什么

在到达边界的那次更新里，按这个顺序：

1. 边界之前的[分支点](./notifies-and-curves.md#分支点)在这一步之内触发（正好在边界上结束的窗口先关闭）。其他通知只是记下来；它们在更新之后才触发。见[分段边界上的通知](./notifies-and-curves.md#分段边界上的通知)。
2. 这时才读链接，在那些分支点之后，所以其中某个分支点设的链接，在这一个边界上就生效。
3. 播放头去下一个分段。**On Montage Section Changed**（蒙太奇分段切换时）在更新之后、和其他蒙太奇事件一起收到；回到同一个分段时，它的 **Looped**（已循环）为真。见[蒙太奇事件](./events.md#顺序和时机)。
4. 带着身体走的蒙太奇开始那个分段的位移。见[根运动](./root-motion.md#分段、跳转和速率变化)。

一个链接会跳回去的分段开头的通知，每一轮都会触发，所以循环每转一圈都会播放它的声音。

## 例子：按住与松开

一次射箭，按住按键一直瞄准，松开才射，用 `es_player` 的片段。

```mermaid
flowchart LR
    H["Hold：bow_aim_right"] --> H
    H -.-> R["Release：bow_shoot_right"]
```

1. 做一个蒙太奇 `bow_shot`。把 `bow_aim_right` 和 `bow_shoot_right` 依次拖到 **DefaultSlot** 上。
2. 把 **Default** 分段改名为 `Hold`。
3. 在 **Sections** 行上第二个区段开始的地方双击（标记会吸附到区段边缘）。把新分段改名为 `Release`。
4. 加 `Release` 时，`Hold` 已经链接到它了。选中 `Hold`，把它的 **Next Section** 设成 `Hold`：标签显示 `Hold (loop)`。`Release` 通向 **None**。
5. 在脚本里：按下按键时，**Play Montage**（播放蒙太奇）`bow_shot`。松开时，二选一：

| 松开时 | 结果 |
| --- | --- |
| **Montage Jump To Section** `Release` | 立刻射出，不管瞄准循环播到哪 |
| **Montage Set Next Section** `Hold` → `Release` | 当前这一圈瞄准播完，然后射出 |

预览里蒙太奇会一直循环 `Hold`；把播放头拖进 `Release` 就能看到射箭。

## 例子：三连击

`combo` 蒙太奇：三次挥砍，每一次都只有在及时再按攻击键时才播放。

| 分段 | 时间 | 下面的片段 | Next Section |
| --- | --- | --- | --- |
| `Hit1` | 0 | `swing_right` | **None** |
| `Hit2` | 0.3 | `swing_left` | **None** |
| `Hit3` | 0.6 | `swing_right` | **None** |

1. 做 `combo`。把 `swing_right`、`swing_left`、`swing_right` 拖到 **DefaultSlot** 上：一共 0.9 秒。
2. 把 **Default** 改名为 `Hit1`；在 **Sections** 行的 0.3 和 0.6 处各双击一次，改名为 `Hit2` 和 `Hit3`。
3. **Unlink All Sections** → **Clear**：现在每一击都会结束蒙太奇，除非另有指示。
4. **Blend In**（混入）的 **Time** 设 0.05，**Blend Out** 的 **Time** 设 0.1，**Blend Out Trigger Time** 设 0：混出在一击的结尾才开始，所以直到最后一帧，按键都算数。
5. 在 **Notifies**（通知）行上加一个 **Montage Notify Window**（蒙太奇通知窗口），命名为 `Window1`，从 0.1 到 0.3；再加一个 `Window2`，从 0.4 到 0.6：这是按键能让连招继续的时刻。见[蒙太奇专用通知](./notifies-and-curves.md#蒙太奇专用通知)。
6. 在预制体的脚本里，攻击键按下时：

```mermaid
flowchart LR
    K["攻击键"] --> P{"Montage Is Playing：combo"}
    P --> N["否：Play Montage combo"]
    P --> W1{"Window1 打开"}
    W1 --> L1["Set Next：Hit1 到 Hit2"]
    P --> W2{"Window2 打开"}
    W2 --> L2["Set Next：Hit2 到 Hit3"]
```

| 节点 | 设置 |
| --- | --- |
| **Montage Is Playing**（蒙太奇是否在播放） | **Montage**（蒙太奇）`combo`。为假：**Play Montage** `combo` |
| **Is Montage Window Open**（蒙太奇窗口是否打开） | **Window**（窗口）`Window1`。为真：**Montage Set Next Section**，**Section Name To Change**（要改的分段名）`Hit1`，**Next Section** `Hit2`，**Montage** `combo` |
| **Is Montage Window Open** | **Window** `Window2`。为真：**Montage Set Next Section** `Hit2` → `Hit3` |

在窗口之外按键什么都不做；不按，这一击就播完，蒙太奇混出。想要更利落、把每一击的收招都截短的连招，就在窗口里改用 **Montage Jump To Section** `Hit2` / `Hit3`。

::: info 多人游戏中
按键只在玩家自己的游戏里收到。要让服务端和其他玩家也看到这串连招，服务端也得播放并重新链接这个蒙太奇。见[多人游戏](./multiplayer.md#抢在服务端之前操控)。
:::

连招就是分段加上链接或跳转。比一小串更长的连招，用 **Combo Graph**（连招图）：一招一个蒙太奇，带窗口、接招点和会等待的按键，见[连招](../../../../en/entitystudio/gameplay/combos/index.md)；缓冲和打断见[打断与缓冲](../../../../en/entitystudio/gameplay/combos/cancels-and-buffering.md)。<!-- check: point these two links at the zh chapter 7 pages once they are translated -->

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-combo-sections.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-combo-sections.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-combo-sections.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-combo-sections.en.vtt" srclang="en" label="English">
</video>
<figcaption>编辑器里的 <code>combo</code> 蒙太奇：从左往右加的分段会一路播下去；<b>Unlink All Sections</b> → <b>Clear</b> 之后，<code>Hit2</code> 单独播放（Loop 开着）。<code>Window1</code> 和 <code>Window2</code> 在 <b>Notifies</b> 行上，播放头在里面时会亮起来。</figcaption>
</figure>

## 预览里的分段

| 预览 | |
| --- | --- |
| 跟着链接走 | 和游戏里一样：循环会循环，不通向任何分段的分段会结束这次播放 |
| **Loop**（循环）开 | 结束了的播放从它结束时所在分段的开头重新开始。所有分段都不链接时，把播放头放在 `Hit2` 里，按 **Space**，就能反复单独看 `Hit2` |
| 拖动播放头 | 在分段之间随意移动，不管有没有链接 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 蒙太奇播完了所有分段，可没人链接过它们 | 从左往右加分段时已经把它们链接上了。**Clear** 它们 |
| 某个分段从来不播 | 没有东西通向它。从它开始（**Starting Section**）、链接到它，或者跳到它 |
| 一击后段的连招按键被忽略 | 自动混出已经开始了。见上面的警告 |
| **Montage Set Next Section** 没用 | 某个名字拼错了（区分大小写），或者蒙太奇正在混出 |
| 循环永远不结束 | 没有东西跳出或改链接离开它，而 **Auto Blend Out**（自动混出）对通向别处的分段不起作用。用 **Montage Stop**（停止蒙太奇）停掉它，或者跳出去 |
