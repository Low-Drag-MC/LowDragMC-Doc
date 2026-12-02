# 瞄准

技能怎么决定效果落到谁身上。一条线、一次范围搜索、或玩家自己的瞄准，都会变成 **Target Data**（目标数据），技能再把它交给应用效果的节点。

```mermaid
flowchart LR
  L[Line Trace By Channel] --> H[Ability Target Data From Hit Result]
  H --> D[目标数据]
  P[Perform Targeting Request] --> D
  W[Wait Target Data] --> D
  D --> A[Apply Gameplay Effect To Target]
```

## 选目标的几种方式

| 方式 | 选中 | 节点 | 用于 |
| --- | --- | --- | --- |
| 一条线 | 从眼睛射出的线碰到的第一个东西 | **Line Trace By Channel**（按通道线条追踪）→ **Ability Target Data From Hit Result**（从命中结果生成技能目标数据） | 正前方的一个目标。[第一个技能](./first-ability.md)用的就是它 |
| 瞄准预设 | 范围或扫掠找到的每个身体，经过筛选和排序 | **Perform Targeting Request**（执行瞄准请求） | 打中前方所有东西的横扫、身体周围的爆炸、最近的敌人 |
| 目标 Actor | 玩家瞄准并确认的东西 | **Wait Target Data**（等待目标数据） | 放在地上的法术、施法前选好的目标 |
| 攻击窗口 | 挥砍时刀刃轨迹碰到的东西 | 在蒙太奇上，不用图表 | 跟着武器走的近战。在战斗章讲 |

目标数据接到技能自己的 **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果）或 **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格）的 **Target Data** 引脚上，就是 **Add Node**（添加节点）里 **Ability**（技能）文件夹下的那两个。它们作用于目标数据里的每个身体，包括原版生物（在服务端），而且不会排除施法者：施法者在目标数据里的话，效果也会落到施法者身上。这两个节点和长得像的那些节点见[在脚本里应用效果](./effects/applying.md)。

## 瞄准预设

瞄准预设是一串步骤：选出身体，筛选，排序。

在 **Resources**（资源面板）里做一个：**Gameplay Abilities**（技能系统）→ **Targeting Presets**（瞄准预设），选你的文件夹，右键空白处 → **Add a New Resource**（添加新资源），再 **Rename**（重命名）。它保存为 `<name>.es_targeting_preset.nbt`。双击它会在单独的标签页里打开，带 **Save**（保存）。AI 也用同样的预设选目标。

<figure><img src="/assets/entitystudio/gameplay/targeting-preset.webp" alt="在标签页里打开的 my_sweep：Tasks 里展开着 Select: AOE（Shape 为 Sphere，Channel 为 es:attack，Source Offset 0 1 1.5，Relative Offset 开，Ignore Source Actor 开，Radius 1.5），下面是 Filter: Alive；列表下方是 + 打开的菜单，列着从 Select: AOE 到 Sort: By Angle 的十种步骤"><figcaption>下面例子里的 <code>my_sweep</code>，以及 <b>+</b> 打开的菜单：所有种类的步骤。</figcaption></figure>

标签页里只有一个列表：**Tasks**（任务）。**+** 会问你加哪种步骤，各行可以拖动调整顺序。步骤从上到下，作用在同一份结果列表上。顺序没有强制要求，所以按先选、再筛、再排的顺序放：放在任何选择步骤之前的筛选，没有东西可筛。

| 种类 | 步骤 |
| --- | --- |
| 选择 | **Select: AOE**（选择：AOE）、**Select: Trace**（选择：追踪）、**Select: Source Actor**（选择：源 Actor） |
| 筛选 | **Filter: Actor Type**（筛选：Actor 类型）、**Filter: Tags**（筛选：标签）、**Filter: Allegiance**（筛选：阵营）、**Filter: Alive**（筛选：存活）、**Filter: Line Of Sight**（筛选：视线） |
| 排序 | **Sort: By Distance**（排序：按距离）、**Sort: By Angle**（排序：按角度） |

搜索怎么进行：

- 从身体站的地方开始：它的脚下。
- 范围朝身体面向的方向转，不是摄像机看的方向。
- 两端各自搜索：预测时玩家的客户端搜一次，服务端搜一次。结果不会从一端发到另一端。
- 一个身体只会被找到一次，不管范围碰到了它的几个体积。
- 这个游戏里没有的步骤种类（来自没装的模组）会留在文件里，但被跳过。

### Select: AOE

身体处一个范围里的所有东西。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Shape**（形状） | **Sphere**（球体） | 身体处的 **Box**（盒体）、**Cylinder**（圆柱体）、**Sphere** 或 **Capsule**（胶囊体）；或者 **Source Component**（源组件）：身体自己的一个体积，在它此刻所在的位置 |
| **Channel**（通道） | `es:attack` | 找到响应这个通道的身体：默认就是攻击能打中的东西。**Object Types** 和 **Profile** 都为空时才用它 |
| **Profile**（预设） | 空 | 按这个碰撞预设查询，而不是按通道 |
| **Object Types**（对象类型） | 无 | 找到属于这些对象类型之一的身体，不管它们怎么响应。列了任何一个，就优先于 **Profile** 和 **Channel** |
| **Source Offset**（源偏移） | 0, 0, 0 | 把范围从身体处挪开：按世界坐标，或者开了 **Relative Offset** 时按身体自己的坐标系 |
| **Rotation Offset**（旋转偏移） | 0, 0, 0 | 范围朝身体面向的方向转过之后，再额外转多少度 |
| **Relative Offset**（相对偏移） | 关 | **Source Offset** 按身体自己的坐标系算：+Z 向前，+Y 向上。前方两格，不管身体朝哪都在前方 |
| **Ignore Source Actor**（忽略源 Actor） | 开 | 排除身体本身，包括它的碰撞箱和它身上的每个体积 |
| **Ignore Instigator**（忽略发起者） | 关 | 排除发起者。在技能里，身体同时也是发起者 |
| **Half Extent**（半尺寸） | 0, 0, 0 | **Box**：每个轴上的一半尺寸。**Cylinder**：X 是半径，Y 是高度的一半 |
| **Radius**（半径） | 3 | **Sphere** 和 **Capsule** 用，单位格 |
| **Half Height**（半高） | 0 | **Capsule**：整体高度的一半，含两端的半球 |
| **Source Volume**（源体积） | 空 | **Source Component** 用：体积所在对象的名字。用它的第一个体积 |

::: warning 新建的 AOE 找的是身体周围的东西，不是身体自己
新步骤是一个半径 3 格的球，中心在脚下，并排除身体自己。换成 **Box** 或 **Cylinder** 后，不设 **Half Extent** 就什么也找不到；关掉 **Ignore Source Actor**，发起搜索的身体自己也会被找到。在这些默认值之前保存的预设，保留它保存时的值。
:::

范围找到的身体没有撞击点：它的命中位置就是它站的地方，也就是脚下。用这种命中播放的提示，就在那里播放。

### Select: Trace

沿一条线或一次扫掠的所有东西，朝身体看的方向。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Trace Type**（追踪类型） | **Line**（线条） | **Line**，或者沿瞄准方向扫掠的 **Sphere**、**Capsule** 或 **Box**。胶囊体和盒体先转向瞄准方向，再按 **Swept Rotation** 转 |
| **Channel** | `es:vanilla_aim` | 碰到响应这个通道的身体。**Profile** 为空时才用它。`es:vanilla_aim` 会被方块和生物挡住；`es:visibility` 穿过生物 |
| **Profile** | 空 | 改按这个碰撞预设查询 |
| **Swept Radius**（扫掠半径） | 0.1 | **Sphere** 和 **Capsule** 用，单位格 |
| **Capsule Half Height**（胶囊体半高） | 0.1 | 胶囊体整体高度的一半，含两端的半球 |
| **Box Half Extent**（盒体半尺寸） | 0.1, 0.1, 0.1 | **Box**：每个轴上的一半尺寸 |
| **Swept Rotation**（扫掠旋转） | 0, 0, 0 | 胶囊体或盒体再额外转多少度 |
| **Trace Length**（追踪长度） | 5 | 多远，单位格 |
| **Source Offset** | 0, 0, 0 | 把起点从身体处挪开，按世界坐标轴 |
| **Explicit Direction**（显式方向） | 0, 0, 0 | 改朝这个方向追踪。为零时：活体按它的视线方向，其他按它的朝向 |
| **Multi Trace**（多重追踪） | 开 | 路上的每个身体，近的在前。关：只要挡住它的那一个 |
| **Ignore Source Actor** | 开 | 排除身体本身 |
| **Ignore Instigator** | 关 | 排除发起者 |

::: warning 新建的 Trace 从脚下开始
新步骤射程 5 格，查询 `es:vanilla_aim`（会被方块和生物挡住，和线条追踪节点一样），并排除身体自己，但它从身体站的地方开始。要从玩家眼睛处瞄准，把 **Source Offset** 设为 0, 1.6, 0；要近战距离，把 **Trace Length** 设为 3。在这些默认值之前保存的预设，保留它保存时的值。
:::

### Select: Source Actor

加上身体自己：对自己施放的技能、落到施法者自己身上的治疗。它没有设置。

### 筛选

| 步骤 | 设置 | 去掉 |
| --- | --- | --- |
| **Filter: Actor Type** | **Required Types**（必需类型）、**Ignored Types**（忽略类型）：实体类型 id，比如 `minecraft:zombie` | **Ignored Types** 里的每种类型；**Required Types** 列了任何类型时，还有不在里面的每种类型。忽略优先。两个都空就全部保留 |
| **Filter: Tags** | **Required Tags**（必需标签）、**Ignored Tags**（忽略标签） | 缺少任何一个必需标签、或带着任何一个忽略标签的身体。没有 **Ability System**（技能系统）的身体不带标签，所以过不了任何必需标签 |
| **Filter: Allegiance** | **Keep**（保留）：**Not Allied**（非同盟，默认）或 **Allied**（同盟） | **Not Allied** 保留敌人，**Allied** 只保留友方。友方指 ES 队伍里的友方，或按 Minecraft 自己的规则：同一个计分板队伍、驯服的动物和它的主人。发起搜索的身体永远不会保留 |
| **Filter: Alive** | 无 | 死了的、正在死的、已经离开世界的身体、旁观者 |
| **Filter: Line Of Sight** | 无 | 被方块挡住的身体：从搜索者的眼睛到这个身体中间的线碰到了方块。只算方块 |

### 排序

| 步骤 | 设置 | 顺序 |
| --- | --- | --- |
| **Sort: By Distance** | **Ascending**（升序，开）；**Distance To Nearest Collider**（到最近碰撞体的距离，关）；**Channel**（`es:vanilla_aim`） | 近的在前，按每个身体站的位置算。开了 **Distance To Nearest Collider** 时，按它阻挡 **Channel** 的最近体积算 |
| **Sort: By Angle** | **Ascending**（开） | 离身体看的方向最近的在前 |

关掉 **Ascending**，大的排在前面。两个排序会叠加：每个排序按自己的最大值给每个结果打 0 到 1 的分，按总分决定顺序。先 **Sort: By Distance** 再 **Sort: By Angle**，就同时按两者排。

## 节点

| 节点 | 在哪 | 引脚 | 返回 |
| --- | --- | --- | --- |
| **Perform Targeting Request** | 技能图表（任务） | **Targeting Preset**（瞄准预设）、**Use Async Targeting**（使用异步瞄准） | **On Target Ready**（目标就绪时），带 **Targets**（目标列表）、**Hit Results**（命中结果列表）和 **Target Data** |
| **Perform Filtering Request**（执行筛选请求） | 技能图表（任务） | **Targeting Preset**、**In Targets**（目标）、**Use Async Targeting** | 同上，预设的步骤作用于 **In Targets** 里的身体 |
| **Perform Targeting Async Action**（执行瞄准异步动作） | 任何脚本 | **Source Actor**（源 Actor，不连线时是脚本的身体）、**Targeting Preset**、**Use Async Targeting**、**Instigator**（发起者） | **Targeted**（已瞄准），带同样三个输出 |
| **Perform Filtering Async Action**（执行筛选异步动作） | 任何脚本 | 上面这些，再加 **In Targets** | 同上 |
| **Execute Targeting Request**（立即执行瞄准请求） | 任何脚本 | **Source Actor**、**Targeting Preset**、**In Targets**、**Instigator** | 那三个输出，立即给出 |

| 输出 | 内容 |
| --- | --- |
| **Targets** | 那些身体，按预设的顺序 |
| **Hit Results** | 每个身体是在哪里找到的 |
| **Target Data** | 同样的结果做成目标数据，每个身体一条：把它接到效果上 |

**Use Async Targeting** 关着时，节点往下走之前就有结果。开着时，搜索分摊到接下来的几个 tick，结果晚些才来；技能先结束的话就丢掉结果。在技能里，身体既是源也是发起者，所以 **Ignore Instigator** 也会把它排除。资源库里没有的预设什么也不启动，并在日志里提示一次：`[es] Perform Targeting names a targeting preset the library cannot resolve: '…'`。任务的一般说明见[技能任务](./abilities/tasks.md)。

## 例子：一刀砍中前方所有敌人

左键的那条线只打中十字准星下的那只僵尸。用预设就能打中刀前面的每一只。下面的步骤改的是 `my_combo`（[第一个连招](./combos/first-combo.md#_4-做技能)），也就是左键上的那个技能；下面录像里演示的是 `my_attack`，步骤一样，只是追踪挂在不同的入口上。

1. **Resources** → **Gameplay Abilities** → **Targeting Presets**：在你的文件夹里 **Add a New Resource**，重命名为 `my_sweep`，双击它。
2. **Tasks** → **+** → **Select: AOE**：

   | 设置 | 值 |
   | --- | --- |
   | **Shape** | **Sphere** |
   | **Radius** | 1.5 |
   | **Source Offset** | 0, 1, 1.5 |
   | **Relative Offset** | 开 |
   | **Ignore Source Actor** | 开 |

   **Channel** 保持 `es:attack`。这个球半径 1.5 格，中心在身体上方一格、前方一格半。
3. **Tasks** → **+** → **Filter: Alive**。
4. **Save**。
5. 打开 `my_combo`，把线条追踪换成预设：

   | 节点 | 设置 / 连到 |
   | --- | --- |
   | **Event On Combo Move Notify**（事件连招招式通知时）；在 `my_attack` 里是 **Play Montage And Wait**（播放蒙太奇并等待）的 **On Notify Begin**（通知开始时） | → Perform Targeting Request，代替 Line Trace By Channel |
   | **Perform Targeting Request** | **Targeting Preset** 选 `my_sweep`；**Use Async Targeting** 关 |
   | 它的 **On Target Ready** | → 原来追踪接着的那些节点：`my_damage` 规格的 **Set Effect Parameter**（设置效果参数）和应用节点，以及应用 `my_poison` 的那个，和以前一样 |
   | 它的 **Target Data** | → 它们的 **Target Data**，代替 Ability Target Data From Hit Result |

   删掉 **Line Trace By Channel**、给它供数据的四个节点 **Get Host Entity**（获取宿主实体）、**Entity Info**（实体信息）、**Vector Scale**（向量缩放）、**Vector Add**（向量相加），以及 **Ability Target Data From Hit Result**。[例子：刀刃落点的火花](./cues.md#例子：刀刃落处的火花)里的火花读的是追踪结果，经过它的 **Branch**（分支）和 **Make Gameplay Cue Parameters From Hit Result**（从命中结果构建 Gameplay 提示参数）；要每个身体一朵火花，就在原来 **Branch** 的位置放一个 **For Each**（遍历）：它前面的应用节点接到它的 **In**（输入），**Hit Results** 接到它的 **List**（列表），它的 **Item**（当前元素）接到 **Make Gameplay Cue Parameters From Hit Result**，它的 **Body**（循环体）接到 **Execute GameplayCueWithParams On Owner**（在拥有者上带参数执行 Gameplay 提示）。这样每朵火花都在对应身体的脚下播放。
6. **Save**。

让两只僵尸并排站着，在它们面前挥一下：两只都掉血，而用线的时候只伤到十字准星下的那一只。「前方」是身体面向的方向；在 `my_character` 上就是它最后移动的方向，除非有东西把它转向摄像机。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/sweep.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/sweep.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/sweep.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/sweep.en.vtt" srclang="en" label="English">
</video>
<figcaption>用线时，在两只僵尸面前挥一下只伤到十字准星下的那只。在编辑器里：<code>my_sweep</code> 的两个步骤，以及 <code>my_attack</code> 里用 <b>Perform Targeting Request</b> 代替追踪、用 <b>For Each</b> 代替火花的 <b>Branch</b>，保存。回到游戏，挥一下，两条血条都掉了。</figcaption>
</figure>

## 目标 Actor

目标 Actor 让玩家先瞄准并确认，技能再继续：放在地上的法术、射向十字准星下那个身体的一发飞弹。**Wait Target Data** 放出一个目标 Actor 并等待。

### 自带的三种

| 类（预制体） | 组件 | 返回 |
| --- | --- | --- |
| `es:single_line_trace_target_actor` | **Single Line Trace Target Actor**（单线追踪目标 Actor） | 一个命中：瞄准线最先碰到的东西，或线的终点 |
| `es:ground_trace_target_actor` | **Ground Trace Target Actor**（地面追踪目标 Actor） | 瞄准处下方地面上的一个点；有要求时，找一个放得下指定大小东西的点 |
| `es:radius_target_actor` | **Radius Target Actor**（半径目标 Actor） | **Start Location** 周围 **Radius** 范围内的每个活体，确认时在服务端收集 |

想要自己的默认值或准星，就做一个根对象上有其中一个组件的预制体，把这个预制体选作类。

| 设置 | 用于 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Should Produce Target Data On Server**（在服务端生成目标数据） | 全部 | 关（半径的为开） | 由服务端瞄准，瞄准的玩家只负责确认 |
| **Start Location**（起始位置） | 全部 | 世界原点 | 瞄准从哪里开始。在 **Wait Target Data** 上设，比如设为施法者的变换 |
| **Reticle Class**（准星类） | 全部 | 空 | 根对象上有 **World Reticle**（世界准星）的预制体，放在瞄准落点处。为空就什么也不显示 |
| **Reticle AOE Scale**（准星 AoE 缩放） | 全部 | 0, 0, 0 | 准星标出多大的范围；由准星的脚本读取 |
| **Filter**（过滤器） | 全部 | 无 | 哪些身体算数，用 **Make Filter Handle**（构建筛选器句柄）做；**No Self**（排除自身）会排除施法者 |
| **Debug**（调试） | 全部 | 关 | 画出追踪线和它们的终点 |
| **Max Range**（最大范围） | 单线、地面 | 9999.99 | 瞄准从 **Start Location** 最远能到多远，单位格 |
| **Trace Profile**（追踪预设） | 单线、地面 | **Block All**（全部阻挡） | 追踪按什么查询：被一切挡住 |
| **Trace Affects Aim Pitch**（追踪影响瞄准俯仰） | 单线、地面 | 开 | 摄像机找到的东西能不能让瞄准方向上下倾斜 |
| **Collision Radius**（碰撞半径） | 地面 | 0 | 要放的东西有多宽。大于 0 时，它会往施法者方向退，直到找到放得下的点 |
| **Collision Height**（碰撞高度） | 地面 | 0 | 有多高。超过半径的两倍按胶囊体算，否则按球体 |
| **Radius** | 半径 | 0 | 离 **Start Location** 多远以内的身体会被选中。0 找不到任何人 |

**Start Location**、**Reticle AOE Scale** 和 **Filter** 只能在节点上设；其余的在组件上，也会变成 **Wait Target Data** 上的引脚。

### Wait Target Data

| 引脚 | 作用 |
| --- | --- |
| **Task Instance Name**（任务实例名称） | 用来结束或取消它的名字 |
| **Confirmation Type**（确认类型） | **Instant**（即时）：一放出来就确认。**User Confirmed**（用户确认）：由玩家确认或取消。**Custom**（自定义）：由技能（或 Actor）确认；第一份数据就结束等待。**Custom Multi**（自定义·多次）：同上，可以一次又一次；只有取消才结束 |
| **Class**（类） | 目标 Actor 的类；它的设置会变成下面的引脚 |
| **Valid Data**（有效数据） | 已确认：**Data**（数据）就是目标数据。**Custom Multi** 下每次确认触发一次 |
| **Cancelled**（已取消） | 被取消了，或在 **Custom Multi** 下某次选择被拒绝 |

玩家用带 `input.confirm` 的输入动作确认，用带 `input.cancel` 的取消。内置的 **Confirm**（确认，`es_confirm`）和 **Cancel**（取消，`es_cancel`）动作带着这两个标签，但没有绑定按键：在你自己的上下文里绑定（[输入上下文](../movement/input/input-contexts.md)）。脚本也可以用 **Input Confirm**（输入确认）/ **Input Cancel**（输入取消）或 **Target Confirm**（目标确认）/ **Target Cancel**（目标取消）做同样的事。

**Visualize Targeting**（可视化瞄准）放出一个目标 Actor，只用来显示瞄准，永远不会确认。它的引脚是 **Class**、**Task Instance Name** 和 **Duration**（持续时间，-1 表示技能运行多久就显示多久）。

**World Reticle** 组件让预制体成为准星。它放在预制体的根对象上，只在瞄准的玩家的客户端上显示。

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| **Face Owner Flat**（水平面向拥有者） | 开 | 只绕竖直轴转向施法者。关：完全面向施法者，随坡度倾斜 |
| **Snap To Targeted Actor**（吸附到被瞄准的 Actor） | 关 | 放在被瞄准的身体上，而不是瞄准落点处。只有单线追踪读它 |

::: warning 玩家选的东西不会被检查
单线和地面目标 Actor 在瞄准的玩家的客户端上运行，由客户端把选择发给服务端。服务端原样接受：改过的客户端可以瞄准任何地方。要检查它得用 Java（[Java 中的技能与提示](./java/abilities.md)）。
:::

::: warning 瞄准从哪里来
摄像机跟着玩家视角转时，比如 **Spring Arm**（弹簧臂）上开了 **Follow View Rotation**（跟随视图旋转）、**Inherit Yaw**（继承偏航）和 **Inherit Pitch**（继承俯仰）的越肩摄像机，单线和地面目标 Actor 瞄准的是十字准星下的东西：从摄像机穿过十字准星的一条线找到那个点，瞄准从 **Start Location** 朝它出发，不超过 **Max Range**。第一人称、没有自己的摄像机，或摄像机不跟着视角转（俯视、侧视、固定角度）时，瞄准是从玩家眼睛沿视线方向的一条线。开了 **Should Produce Target Data On Server** 时，服务端从玩家的客户端最后告诉它的摄像机瞄准，所以找到的是同一个点。
:::

目标 Actor 和准星只在瞄准的玩家的客户端上：其他玩家看不到。

## 目标数据节点

在 **Target Data** 文件夹里。

| 分组 | 节点 |
| --- | --- |
| 构建 | **Ability Target Data From Hit Result**、**… From Hit Results**（从多个命中结果生成技能目标数据）、**… From Actor**（从 Actor 生成技能目标数据）、**… From Actor Array**（从 Actor 数组生成技能目标数据）、**… From Locations**（从位置生成技能目标数据）；**Make Targeting Location**（构建瞄准位置） |
| 合并与筛选 | **Append Target Data Handle**（追加目标数据句柄）、**Filter Target Data**（筛选目标数据）配合 **Make Filter Handle**：**Self Filter**（自身筛选）选 Any / No Self / No Others，**Filter Actor**（筛选 Actor），**Required Actor Type**（所需 Actor 类型），**Reverse Filter**（反向筛选） |
| 读取 | **Get Data Count From Target Data**（从目标数据获取数据计数）、**Get Actors From Target Data**（从目标数据获取 Actor）、**Get All Actors From Target Data**（从目标数据获取所有 Actor）、**Does Target Data Contain Actor**（目标数据是否包含 Actor）、**Target Data Has Actor**（目标数据是否有 Actor）、**Target Data Has Hit Result**（目标数据是否有命中结果）、**Get Hit Result From Target Data**（从目标数据获取命中结果）、**Target Data Has Origin**（目标数据是否有原点）、**Get Target Data Origin**（获取目标数据原点）、**Target Data Has End Point**（目标数据是否有终点）、**Get Target Data End Point**（获取目标数据终点） |

超出末尾的条目读出来是空的。

## 调试瞄准

| 工具 | 显示 |
| --- | --- |
| `/es collision targetinglog` | 每次完成的搜索都写进游戏日志，一步一步：每一步之后还剩什么。再输一次停止 |
| `/es collision tracetag es:targeting` | 只画瞄准的查询。再输一次停止 |
| `/es collision tracetagall` | 画出世界里的每个碰撞查询，包括瞄准的。再输一次停止 |
| 目标 Actor 的 **Debug** | 它的追踪线和终点 |

## 坑

| 现象 | 原因 |
| --- | --- |
| 预设什么也找不到 | **Box** 或 **Cylinder** 的 **Half Extent** 还是 0；从脚下开始的 **Trace**（追踪）先碰到了地面；对原版生物用了带必需标签的 **Filter: Tags** |
| 施法者伤到了自己 | 选择步骤上关了 **Ignore Source Actor**，或者预设是在它默认开启之前保存的：应用节点不会排除施法者 |
| 横扫打到了玩家身后 | 范围跟着身体转，不跟摄像机，而身体面向它最后移动的方向 |
| 好像只有服务端那次打中了 | 原版生物就是这样：没有 **Ability System** 的身体上的效果只在服务端生效 |
| **Wait Target Data** 从世界中央开始瞄准 | 从没设过 **Start Location** |
| **User Confirmed** 永远不确认 | 没有东西按下 `input.confirm`：`es_confirm` 在你绑定之前没有按键 |
