# 场景

**场景**是存成一个文件的一块世界：里面的方块、实体，以及叫作锚点的标记。用一条命令就能把它放到世界的任何地方：带着 boss 的竞技场、有守卫的营地、拍过场动画用的房间。

| | 预制体 | 场景 |
| --- | --- | --- |
| 装的是 | 一棵对象树：一种实体 | 方块，加上任意多个实体和锚点，各在各的位置 |
| 在哪编辑 | 场景视图里，围着预制体 | 它自己的一个世界，它的**编辑维度**，你在里面走来走去 |
| 进入世界靠 | `/es spawn`、`/es mount` | `/es scene place` |
| 文件 | `ldlib2/assets/<namespace>/prefabs/<name>.esprefab` | `ldlib2/assets/<namespace>/scenes/<name>.esscene` |

## 新建场景

**File → New → Scene**：

| 选项 | 从什么开始 |
| --- | --- |
| **Empty**（空场景） | 什么都没有：虚空或超平坦地面 |
| **From the Current World**（从当前世界开始） | 你所在世界的一份副本。把范围框套住场景要留下的东西 |

<figure>
<img src="/assets/entitystudio/prefabs/scene-settings.webp" alt="一个新场景：左边是 Scene Settings，有 Import / Export、Background、Player 和 Bounds；它的编辑维度在 Game 视图里">
<figcaption>一个新场景：左边是它的设置，<b>Game</b> 视图里是它的编辑维度。</figcaption>
</figure>

新建场景会直接把你送进它的**编辑维度**：它自己的一个世界，除了你什么都不会动。其余的在 **Scene Settings**（场景设置）标签里设：

| 分组 | 设置 |
| --- | --- |
| **Import / Export**（导入 / 导出） | **Import File…**（导入文件…，`.nbt`、`.schem`、`.litematic`、`.esscene`）、**Import Structure…**（导入结构…）、**Import Scene…**（导入场景…）、**Export…**（导出…） |
| **Background**（背景） | **Void**（虚空）或 **Superflat**（超平坦）：编辑时场景周围是什么 |
| **Player**（玩家） | **Spawn**（出生点）：Play 时你从哪开始。**Plays As**（扮演）：Play 时你穿上的预制体 |
| **Bounds**（范围） | 场景保存时留下的那个框（**Min X** … **Max Z**）。**Show Bounds**（显示范围框）把它画出来；**Frame the Bounds**（镜头对准范围框）看向它 |

## 编辑

点进 Game 视图的画面就能走动和建造。离开之后，Scene Settings 标签里的 **Edit in Its Level**（进入编辑维度）会把你带回去。

| 想要 | 做法 |
| --- | --- |
| 建造 | 在创造模式里手搭，或用任何建造类模组 |
| 加一个实体 | 从资源面板把预制体拖进 Game 视图的画面 |
| 加一个锚点 | **Runtime**（运行时）面板里的 **+** → **Add Anchor**（添加锚点）：一个带名字的点，让脚本去找 |
| 试一试 | **Play** 仿真场景的一份副本；**Stop** 回到编辑 |
| 保存 | **File → Save** |

只有单人世界的房主或管理员能编辑场景。

在 Runtime 面板里选中一个实体，设置它在场景里是什么：

| 设置 | 表示 |
| --- | --- |
| **Name**（名称） | 场景放下之后，脚本按这个名字找它 |
| **Tags**（标签） | 它的标签，用逗号隔开；命令也能按标签找它 |
| **Only in the Editor**（只在编辑器里） | 一个干活时用的替身：仿真和放下的场景里都没有它 |
| **Spawned Later**（之后再生成） | 不随场景一起放下：等脚本把它带进来 |
| **Spawn Anchor**（出生点） | Play 时你从这里开始 |

场景里实体穿着的预制体，可以有只属于这个场景的覆盖，和[嵌套预制体](./nested-prefabs.md#覆盖)一样。

## 放置

```
/es scene place es:arena ~ ~ ~
```

| 参数 | 默认 | 是 |
| --- | --- | --- |
| `<scene>` | | 场景，比如 `es:arena` |
| `[pos]` | 你站的地方 | 它的角 |
| `[rotation]` | `none` | `clockwise_90`、`180` 或 `counterclockwise_90`，和 `/place template` 一样 |
| `[mirror]` | `none` | `front_back` 或 `left_right` |
| `[blocks]` | `all` | `all`、`skip_air`（场景里是空气的地方保留原来的东西）或 `keep_existing` |
| `[entities]` | `true` | 它的实体要不要一起放 |
| `[clear_entities]` | `false` | 要不要先移除框里已有的实体 |
| `[record]` | `true` | 要不要记下这次放置：放了什么、它的锚点、它之后再生成的实体 |

| 命令 | 作用 |
| --- | --- |
| `/es scene placements` | 列出放下的场景 |
| `/es scene placements at [pos]` | 某个位置上的那次放置 |
| `/es scene placements release <id>` | 忘掉一次放置的记录。它放进世界的东西留着 |

脚本也能放置场景，并按名字找到里面的实体和锚点。
