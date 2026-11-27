# 第一个角色

你自己的模型，由 ES 来移动：这一页把 `my_first_entity` 变成 `my_character`，一个会走、疾跑、跳、潜行、在创造模式下会飞的角色，移动由 ES 而不是 Minecraft 来算。

**你需要：**[第一个实体](../getting-started/first-entity.md)里的 `my_first_entity`。如果你在动画章里给它加了蓝图 `my_anim`，它也会一起带过来。

| 步骤 | 你加上 | 它的作用 |
| --- | --- | --- |
| [1](#_1-做一个变体) | 一个变体，`my_character` | 让 `my_first_entity` 保持原样，照旧按 Skin 穿 |
| [2](#_2-加上移动组件) | **Character Movement**（角色移动）、**Body Shape**（身体形状）、**Player Input**（玩家输入） | 移动、身体的碰撞箱，以及一个玩家能操控的身体 |
| [3](#_3-写出操作) | 一个脚本，`my_controls` | 每个键是什么意思 |
| [4](#_4-把脚本放到角色上) | 一个 **Script**（脚本）组件 | 在角色上运行 `my_controls` |
| [5](#_5-按-replace-穿上) | **Worn As**（穿法）设成 **Replace**（替换） | 由预制体移动你，而不是 Minecraft |
| [6](#_6-玩一玩) | | 走、疾跑、跳、潜行、飞 |
| [7](#_7-在你的世界里穿上) | | 在你自己的世界里也一样 |

## 1. 做一个变体

1. 输入 `/es editor`。在 **Resources**（资源面板）的 **Assets**（资产）标签里，打开 `ldlib2/assets/es/prefabs`。
2. 右键 `my_first_entity.esprefab` → **Create Prefab Variant**（创建预制体变体）。新文件 `my_first_entity_variant` 会被选中。
3. 右键它 → **Rename**（重命名），输入 `my_character.esprefab`：这个框里是完整的文件名，所以要保留 `.esprefab`。
4. 双击打开它。问你要不要在新窗口里打开时，选 **Reject**（拒绝）：它会在原处打开，替换掉现在打开的预制体。

变体就是 `my_first_entity` 加上它自己的改动：这一页做的一切都只改 `my_character`，`my_first_entity` 仍然是你已有的那个 Skin 版本。见[变体](../prefabs/nested-prefabs.md#变体)。

## 2. 加上移动组件

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-components.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-components.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-components.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-components.en.vtt" srclang="en" label="English">
</video>
<figcaption>第 1、2 步：把 <code>my_first_entity</code> 做成变体 <code>my_character</code>，再给它的根对象加上 <b>Character Movement</b>、<b>Body Shape</b> 和 <b>Player Input</b>。</figcaption>
</figure>

1. 选中根对象：层级最上面那一行。
2. **Add Component**（添加组件），输入 `movement`，双击 **Character Movement**（在 **Movement**（移动）分类里）。
3. **Add Component**，输入 `body`，双击 **Body Shape**（在 **Movement** 里）。
4. **Add Component**，输入 `player input`，双击 **Player Input**（在 **Control**（控制）里）。

**Player Input** 会顺带加上另外两个：检视面板里，根对象上现在有五个组件。

| 组件 | 在这里是什么 | 一开始是 |
| --- | --- | --- |
| **Character Movement** | 代替 Minecraft 的移动来移动身体 | 原版玩家：**Walk Speed**（行走速度）每秒 4.317 格、**Jump Speed**（跳跃向上速度）8.4（在 **Character Movement Settings**（角色移动设置）里），**Sprint Multiplier**（疾跑倍率）1.3、**Sneak Multiplier**（潜行倍率）0.3（在 **Stance Settings**（姿态设置）里）。每个数值都在[设置](./character-movement/settings.md)里 |
| **Body Shape** | 身体的碰撞箱，每种姿态一个 | 原版玩家的：**Standing**（站立）宽 0.6、高 1.8，**Eye Height**（眼睛高度）1.62；**Boxes by Tag**（按标签的碰撞箱）下，潜行时高 1.5，平游、滑翔和匍匐时高 0.6。见[身体形状](./character-movement/body-shape.md) |
| **Player Input** | 让键盘前的玩家操控这个身体 | **Orient To Movement (Third Person)**（朝向移动方向·第三人称）开着：第三人称下，身体会转向它走的方向。见[转向](./character-movement/turning.md) |
| **Input Context**（输入上下文） | 穿着预制体时哪些键生效 | **Default Controls**（默认操作）：W A S D、Space、Shift 和 Ctrl，通过 Minecraft 自己的按键绑定。见[输入上下文](./input/input-contexts.md) |
| **Controller**（控制器） | 身体瞄着哪里，以及让它不能走或不能转视角的锁 | 不用设置。见[输入](./input/index.md) |

::: warning 光有 Player Input 什么也动不了
**Player Input** 不认识任何按键，**Default Controls** 也只说明哪个键送给哪个动作。动作是什么意思由脚本来定：没有 **Input Action**（输入动作）入口在听，就没人向身体要任何东西，它就站着不动。下一步写的就是这些入口。
:::

## 3. 写出操作

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-script.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-script.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-script.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-script.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_controls</code>：手动做出 <b>Move</b>（移动）入口和它的 <b>Set Movement Input (Character Input: Move)</b>，另外四个一次加上，然后 <b>Save</b>（保存）。</figcaption>
</figure>

1. **Resources** → **Scripts**（脚本）→ **Script**。在 **global** 文件夹里，右键空白处 → **Add a New Resource**（添加新资源），再右键新脚本 → **Rename**，命名为 `my_controls`。双击它：它会在自己的标签页里打开，是空的。
2. 右键画布 → **Add Node**（添加节点），输入 `input action`，双击 **Input Action**（在 **Input**（输入）里）。打开图表的 **Inspector**（检视面板，标题在画布右上方），选中这个节点。在 **Options**（选项）下点 **Input Action** 那一行，选 **Move**（`es_move`，在 **registered** 文件夹里）；节点自己的 **Input Action** 一行也能做同样的事。节点的标题现在是 **Input Action: Move**，它的 **Value**（值）引脚是一个由两个数组成的向量：X 向前，Y 向左。
3. 右键 → **Add Node** → **Set Movement Input**（设置移动输入，也在 **Input** 里）。它的标题是 **Set Movement Input (Character Input)**：它写的是请求里每个角色都有的那部分。选中它；在图表的 **Inspector** 面板里，**Input** 保持 **Character Input**（角色输入），在 **Fields**（字段）下勾上 **Move**。它现在是 **Set Movement Input (Character Input: Move)**，带一个 **Move** 引脚。
4. 把入口的 **Triggered**（已触发）连到 **Set Movement Input (Character Input: Move)**，把它的 **Value** 连到 **Move**。
5. 用同样的方法做另外四个，每个一个 **Input Action** 加一个 **Set Movement Input**：

| # | **Input Action** | 从哪连 | 勾上的 **Fields** | 节点显示为 |
| --- | --- | --- | --- | --- |
| 1 | **Move**（`es_move`） | **Triggered**，再把 **Value** 连到 **Move** | **Move** | **Set Movement Input (Character Input: Move)** |
| 2 | **Jump**（跳跃，`es_jump`） | **Triggered** | **Jump** | **Set Movement Input (Character Input: Jump)** |
| 3 | **Sprint**（疾跑，`es_sprint`） | **Triggered** | **Sprint** | **Set Movement Input (Character Input: Sprint)** |
| 4 | **Sneak**（潜行，`es_sneak`） | **Triggered** | **Crouch**（潜行）、**Descend**（下降） | **Set Movement Input (Character Input: Crouch, Descend)** |
| 5 | **Toggle Flight**（切换飞行，`es_toggle_fly`） | **Triggered** | **Toggle Flight** | **Set Movement Input (Character Input: Toggle Flight)** |

6. **Save**。

<figure>
<img src="/assets/entitystudio/movement/first-character-script-done.webp" alt="做好的 my_controls：五个 Input Action 入口排成一列，每个的 Triggered 连到它的 Set Movement Input 节点，Move 的 Value 连到 Move">
<figcaption>做好的 <code>my_controls</code>：每个入口的 <b>Triggered</b> 连到它的 <b>Set Movement Input</b>，<b>Move</b> 的 <b>Value</b> 连到 <b>Move</b>。</figcaption>
</figure>

| 为什么 | |
| --- | --- |
| **Triggered** | 动作开着的每一帧都会触发：按住 W 时、按住 Space 时。**Toggle Flight** 自带一个触发器：0.3 秒内按两次，所以它的 **Triggered** 只触发一次，在第二次按下时 |
| **Jump**、**Sprint** 等没有连线 | 按钮字段的引脚一开始就是勾上的。节点只在它的键按着时运行，这就在这个 tick 按下了那个按钮 |
| 没有松开的入口 | 请求每个 tick 都从零开始建：这个 tick 没人按的键就是松开的，没人给的推动就是零 |
| **Crouch** 和 **Descend** 用同一个键 | **Crouch** 在地面上潜行；**Descend** 在游泳或飞行时往下走，就像 **Jump** 在那时往上走。飞行中的身体从不潜行，所以飞行时 Shift 只会让它下降 |

每个入口和字段都在[脚本里的输入](./input/input-in-scripts.md)里。

## 4. 把脚本放到角色上

1. 点 **Scene**（场景）标签回到 `my_character`，选中根对象。
2. **Add Component**，输入 `script`，双击 **Script**（在 **Control** 里）。
3. 从资源面板把 `my_controls` 拖到它的 **Script** 一行上。

**Input Action** 入口只在带 **Player Input** 的预制体上的脚本里运行，而且只在操控它的那个玩家的游戏里运行。

## 5. 按 Replace 穿上

1. 选中根对象，把 **Worn As** 设成 **Replace**。
2. **File → Save**。

| **Worn As** | 你原来的模型 | 谁让你移动 |
| --- | --- | --- |
| **Skin**（皮肤），`my_first_entity` 就是这样穿的 | 隐藏 | Minecraft。预制体的 **Character Movement** 什么也不做 |
| **Replace** | 隐藏 | 预制体的 **Character Movement** |

留在 **Auto**（自动）的话，**Play as Player**（作为玩家玩）和没写穿法的 `/es mount` 也都会按 Replace 来穿它，因为它有 **Player Input**（没有 Player Input 的 Auto 预制体按 Additive 穿）。设成 **Replace**，是把这一点明确写下来，不管它以后再加什么组件。其他穿法以及各自改变什么，见[原版移动还是 ES 移动](./vanilla-and-es-movement.md)。

## 6. 玩一玩

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-character-play.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-character-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-character-play.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/first-character-play.en.vtt" srclang="en" label="English">
</video>
<figcaption>在 Game 视图里玩 <code>my_character</code>，舞台是 <b>This World</b>（当前世界），旁边有一级一格高的台阶：走、疾跑、走上台阶，再从侧面看潜行着走到边缘停住；然后切到 <b>Creative</b>（创造模式），按两次 Space 起飞，按 Shift 下降，脚碰到地面之前都不会潜行。这里的身体穿的蓝图为腿做的每件事各配了一个片段；<code>my_anim</code> 对这些全都播它的走路（见下面的提示）。</figcaption>
</figure>

1. 点 **Game**（游戏）标签。把方式设成 **Play as Player**（它标着 **(Recommended)**（推荐）：预制体有 **Player Input**），**Worn As** 设成 **As the Prefab Says**（照预制体的）。想要一级能跳上去的台阶、一处能潜行着走到边上的落差，就在你的世界里站到这样的地方旁边，把舞台设成 **This World**：沙盒是你所在世界的副本，你从你站的地方开始。见[舞台](../editor/simulation.md#舞台)。
2. 按 **Play**，点进画面。

| 做 | 键 | 会怎样 |
| --- | --- | --- |
| 走 | **W A S D** | 身体朝摄像机看的方向走 |
| 疾跑 | **Ctrl**，或连按两下 **W** | 更快，×1.3。松开 Ctrl 后还会继续，停下、迎面撞上墙或太饿时结束：和 Minecraft 一样 |
| 跳 | **Space** | 跳上一格高的台阶 |
| 潜行 | **Shift** | 更慢、更矮。潜行着走到落差边缘，你会停在那里 |
| 看自己 | **F5** | 第三人称下，身体会转向它走的方向 |

3. 按 **Esc**，把 Game 视图工具栏左边的游戏模式列表设成 **Creative**（和层级旁边 **Runtime Settings**（运行时设置）→ **Player**（玩家）→ **Game Mode**（游戏模式）是同一个设置）。再点进画面。

| 做 | 键 | 会怎样 |
| --- | --- | --- |
| 飞 | 连按两下 **Space** | **Toggle Flight**：身体起飞 |
| 上 / 下 | 按住 **Space** / **Shift** | **Jump** 往上，**Descend** 往下 |
| 降落 | 下降到地面上 | 一碰到地面，飞行就结束，和 Minecraft 一样 |

4. 按 **Stop**。游戏模式会恢复原样。

::: tip `my_anim` 照样能用
`my_anim` 的 **Vanilla Player**（原版玩家）Java 更新会读身体每个 tick 走到了哪里，以及 Minecraft 的潜行、游泳、疾跑和飞行标记，而 ES 每个 tick 都会把这些标记写回去，所以蓝图的动画和按 Skin 穿着时一样。`my_anim` 本身只会按 `Speed` 站着和走：潜行、跳跃和飞行都播同一个走路，直到它的图表也按 `Base` 切换；`Base` 已经说明了身体在做其中哪一件，见 [Base](../animation/animation-blueprint/java-updates.md#base)。要改为直接读 ES 的移动（速度、方向、**Is Falling**（是否下落）），见[例子：速度、方向和下落](../animation/animation-blueprint/event-graph.md#例子：速度、方向和下落)。
:::

| 不对劲 | 看哪里 |
| --- | --- |
| 什么都没变，Minecraft 照常让你走 | Game 标签工具栏上的 **Worn As**：是 **Skin** 或 **Additive**（叠加）时，由 Minecraft 移动你 |
| 完全动不了 | **Script** 组件没放脚本，或者某个入口后面没有 **Set Movement Input**，或者它的 **Fields** 没勾 |
| 你原来的模型从预制体里透出来 | 你是按 **Additive** 穿的：选 **Replace** |
| 创造模式下飞不起来 | 没有 **Toggle Flight** 的入口，或者游戏模式不是 **Creative** |
| 飞行或游泳时下不去 | **Sneak** 入口上没勾 **Descend** |

## 7. 在你的世界里穿上

1. **File → Exit**。
2. 输入：

```mcfunction
/es mount @s body es:my_character replace
```

最后一个词可以不写：根对象的 **Worn As** 已经是 **Replace**。要换回你自己的模型和 Minecraft 的移动：

```mcfunction
/es unmount @s body
```

`/es status` 会列出你穿着什么，以及正在移动你的 Mover。见[把预制体放进世界](../prefabs/in-the-world.md)。

## 你刚才用到了什么

| 你做了 | 它是 | 了解更多 |
| --- | --- | --- |
| 加上 **Character Movement** | ES 的移动：六种模式和它们之间的过渡 | [角色移动](./character-movement/index.md) |
| 保留它的数值 | 原版玩家的行走、跳跃和疾跑 | [设置](./character-movement/settings.md) |
| 加上 **Body Shape** | 身体的碰撞箱，每种姿态一个 | [身体形状](./character-movement/body-shape.md) |
| 加上 **Player Input** | 用键盘操控的身体，带着 **Input Context** 和 **Controller** | [输入](./input/index.md) |
| 用了 **Default Controls** | 内置的按键和动作 | [输入上下文](./input/input-contexts.md)、[输入动作](./input/input-actions.md) |
| 写了五个带 **Set Movement Input** 的 **Input Action** 入口 | 请求：每个 tick 要身体做什么 | [脚本里的输入](./input/input-in-scripts.md) |
| 疾跑、潜行、飞行 | 姿态和飞行 | [跳跃和姿态](./character-movement/stances-and-jumps.md) |
| 按 **Replace** 穿上 | 由 ES 移动玩家 | [原版移动还是 ES 移动](./vanilla-and-es-movement.md) |
| `/es mount`、`/es unmount` | 在世界里穿上预制体 | [把预制体放进世界](../prefabs/in-the-world.md#穿上) |

## 下一步

| 读 | 为了 |
| --- | --- |
| [原版移动还是 ES 移动](./vanilla-and-es-movement.md) | 现在由 ES 移动你了，哪些还和 Minecraft 一样，哪些不一样 |
| [弹簧臂](./camera/spring-arm.md#搭一个越肩摄像机) | 给 `my_character` 一个肩后摄像机 |
| [输入](./input/index.md) | 你自己的按键和动作 |
