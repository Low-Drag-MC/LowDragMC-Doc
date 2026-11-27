# 仿真

**Play** 会在一个**沙盒**里运行正在编辑的预制体：编辑器里一个单独的世界。做完马上就能试，不用离开编辑器，也不碰你的真实世界。

```mermaid
flowchart LR
    A[你的世界] --> B[Play]
    B --> C[沙盒]
    C --> D[Stop]
    D --> A
```

| 当你 | ES 会 |
| --- | --- |
| 按 **Play** | 记下你的玩家状态（物品栏、生命、效果、站的位置），建好沙盒，把你送进去 |
| 在沙盒里玩 | 在那里运行预制体。你挖的方块、杀的生物、过去的时间都只留在沙盒里 |
| 按 **Stop** | 把你还原成进去之前的样子，改过的游戏规则和时间都放回去，删掉沙盒 |

## 开始

1. 点 **Game**（游戏）标签。它的工具栏上有**方式**和**舞台**。
2. 按绿色的 **Play** 按钮（游戏视图或场景的工具栏上都有），或 **Alt+P**。

仿真运行的是预制体保存下来的样子。有没保存的改动时，Play 会先问你：**Save and Start**（保存并开始）。

## 方式

<figure>
<img src="/assets/entitystudio/editor/sim-modes.webp" alt="展开的方式列表：Play as Player、Place (Living)、Place (Prop)">
</figure>

| 方式 | 预制体 | 你 |
| --- | --- | --- |
| **Play as Player**（作为玩家玩） | 穿在你身上 | 亲自操控，生存模式 |
| **Place (Living)**（放进去看·活体） | 放在你面前，作为能受伤、会死的活体 | 旁观，旁观者模式 |
| **Place (Prop)**（放进去看·道具） | 放在你面前 | 旁观，旁观者模式 |
| **Watch**（观看，只用于场景） | 场景运行 | 旁观，旁观者模式 |

其中一种会标上 **(Recommended)**（推荐），按预制体里有什么来定：

| 预制体里有 | 推荐 |
| --- | --- |
| Player Input（玩家输入） | Play as Player |
| AI Controller 或 Ability System（技能系统） | Place (Living) |
| 都没有 | Place (Prop) |

编辑器会按预制体记住你上次选的方式。

### 作为玩家玩 {#play-as-player}

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-play.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.en.vtt" srclang="en" label="English">
</video>
</figure>

Play as Player 把预制体穿在你身上。方式旁边的 **Worn As**（穿法）决定怎么穿：

<figure>
<img src="/assets/entitystudio/editor/sim-worn-as.webp" alt="展开的 Worn As 列表：As the Prefab Says、Skin、Replace、Additive">
</figure>

| 穿法 | 你原来的模型 | 谁让你移动 |
| --- | --- | --- |
| **Skin** | 隐藏 | Minecraft，和平时一样 |
| **Replace** | 隐藏 | 预制体自己的移动组件 |
| **Additive** | 照样画出来，和预制体叠在一起 | Minecraft，和平时一样 |
| **As the Prefab Says**（照预制体的） | 照根对象的 **Worn As**。它是 **Auto** 时：有 Player Input 就用 Replace，否则 Additive |

根对象的 **Worn As** 也是 `/es mount` 没写穿法时用的那个。

## 舞台

<figure>
<img src="/assets/entitystudio/editor/sim-stages.webp" alt="展开的舞台列表：Superflat、This World、Scene">
</figure>

| 舞台 | 沙盒是 | 你从哪开始 |
| --- | --- | --- |
| **Superflat**（超平坦） | 一片平坦的草地世界 | 中央，正午 |
| **This World**（这个世界） | 你所在维度的副本 | 你站的地方，那里当时的时间 |
| **Scene**（场景） | 你选的一个场景，按它保存下来的样子 | 它的出生点，或者场景相机所在的位置 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-this-world.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-this-world.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-this-world.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-this-world.en.vtt" srclang="en" label="English">
</video>
<figcaption>This World：在沙盒里炸掉的房子，在真实世界里完好无损。</figcaption>
</figure>

## 游戏视图

仿真开始后，编辑器切到 **Game**（游戏）视图：你在沙盒里看到的画面。

| 想要 | 做法 |
| --- | --- |
| 操控 | 点进画面 |
| 把鼠标拿回来 | **Esc** |
| 改游戏模式、时间、天气，或回满血 | 游戏视图工具栏左边的按钮 |
| 暂停 / 继续 | 暂停按钮，或 **Pause** 键 |
| 往前走一个 tick | 暂停时按 **Frame Skip**（单步） |
| 让游戏占满屏幕 | **Alt+Enter**；再按一次回来 |
| 停止 | 红色按钮，或 **Alt+P** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-pause-step.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-pause-step.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-pause-step.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-pause-step.en.vtt" srclang="en" label="English">
</video>
<figcaption>暂停后单步：走路动画一次走一个 tick。</figcaption>
</figure>

画面下面那一行随时说明现在的状态，以及哪些键能用。

## 编辑模式

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-edit-mode.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-edit-mode.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-edit-mode.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-edit-mode.en.vtt" srclang="en" label="English">
</video>
</figure>

**Alt+E** 打开或关闭编辑模式。相机离开玩家，运行中的世界变成可以逐个检查的东西。

| 想要 | 做法 |
| --- | --- |
| 飞行 | 按住右键，再用 **W A S D**、**E**、**Q** |
| 选中一个实体 | 在画面里点它 |
| 移动或旋转它 | **W**、**E**，然后拖控制柄。**X** 切换世界轴和自身轴 |
| 放到地面上 | **End** |
| 相机对准它 | **F** |
| 删除它 | **Delete** |

## 运行时面板

层级旁边的 **Runtime**（运行时）标签列出运行中世界里的一切：每个实体、它穿着的预制体，以及里面的对象和组件。

| 想要 | 做法 |
| --- | --- |
| 看一个实体或对象此刻的状态 | 选中它：检视面板会显示它 |
| 选看哪一边的副本 | Runtime 顶部的 **This Client**（本客户端）或 **Server**（服务端） |
| 相机对准一个实体 | 双击它那一行 |
| 添加实体 | **+** |
| 给实体穿上预制体，或放进世界 | 从资源面板把预制体拖到实体那一行上，或拖进画面 |
| 删除实体或它穿着的预制体 | 右键 → **Delete Body** / **Remove Mount** |
| 打开组件的调试页 | 双击它，见[调试器](./debugger.md) |

在这里通过检视面板做的改动只改这份运行中的副本。要改预制体本身，在层级里选中它。

## 运行时设置

<figure>
<img src="/assets/entitystudio/editor/runtime-settings.webp" alt="仿真时的 Runtime Settings 标签">
</figure>

| 分组 | 设置 |
| --- | --- |
| 玩家 | 游戏模式、生命、饥饿、无敌；回血、喂饱、清除效果 |
| 世界 | 时间、昼夜循环、天气、天气循环 |
| 速度 | 游戏速度：×0.25、×0.5、×1、×2 |
| 规则 | 难度、生物生成、死亡不掉落、生物破坏、自然回血、摔落伤害 |

仿真停止时，这些都会恢复原样。

## 运行中修改预制体

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-hot-swap.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-hot-swap.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-hot-swap.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-hot-swap.en.vtt" srclang="en" label="English">
</video>
</figure>

仿真不停，回到场景，改预制体，然后保存（**Ctrl+S**）。沙盒里由它生成的东西会立刻按保存后的预制体重建。穿着的预制体还在；它正在做的事从头开始。
