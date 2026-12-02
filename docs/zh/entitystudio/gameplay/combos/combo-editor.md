# 连招图编辑器

双击一张 **Combo Graph**（连招图），它会在自己的编辑器标签页里打开：一块画着招式和它们之间接法的画布，以及一个显示选中内容的 **Details**（细节）窗格。这一页讲怎么新建连招图、标签页、画布上的每种操作，以及招式和接法的每一行。这些行随着时间对一次按键起什么作用，见[下一招怎么选](./choosing-the-next-move.md)。

<figure><img src="/assets/entitystudio/gameplay/combo-editor-layout.webp" alt="在标签页里打开的 my_light，三个部分标了号：1 是栏，Save 灰着，状态为 Saved；2 是 Graph 窗格，有绿色的 Entry 药丸形块，Light1、Light2、Light3 排成一行，由标着 attack、attack [next]、attack [next] 的接法连起来，下面是 Heavy，从 Entry 有一根标着 heavy 的接法通往它，每个轻击招式也各有一根标着 heavy [next] 的接法通往它；Light2 被选中，带橙色边框；3 是 Details 窗格，展开着 Light2 的 Move 组，Cost, Cooldown and Effects 和 Tags 折叠着"><figcaption>做完<a href="./finishers-and-charges.html">终结招、按住与蓄力</a>之后的 <code>my_light</code>，选中了 <code>Light2</code>：1 栏，2 <b>Graph</b>，3 <b>Details</b>（拖得比默认的 30% 宽一点，折叠了其中两组）。</figcaption></figure>

## 新建一张

1. 资源面板 → **Gameplay Abilities**（技能系统）→ **Combo Graph**（这一组的最后一页），选你自己的文件夹（**global**，或你加的文件夹）。
2. 右键空白处 → **Add a New Resource**（添加新资源）。右键新资产 → **Rename**（重命名）：技能靠这个名字找到它。
3. 双击它。它在一个标签页里打开，里面只有 **Entry**（入口）药丸形块。

技能指定它之前，连招图什么都不做：在技能的 **Details** → **Triggers**（触发器）→ **Combo Graph** 里选上它，或从资源面板拖到这一行上。见[连招](./index.md)和 [Triggers](../abilities/ability-editor.md#triggers) 那几行。

一张连招图通常装下一个角色的整套招式，轻击串、重击和蓄力都放在一起，这样从一串接到另一串只是多一个箭头。

## 标签页

| 部分 | |
| --- | --- |
| 标签页标题 | 连招图的名字，有未保存的改动时带 ` *`。双击已经打开的连招图，会把它的标签页切到前面：一张连招图只开一个标签页 |
| 1 栏 | **Save**（保存），只在有东西要保存时可点；以及状态 **Saved**（已保存）或 **Unsaved changes**（有未保存的更改）。只读的连招图显示黄色的 **Read-only (built-in)**（只读·内置）和 **Create Editable Copy**（创建可编辑副本），见下文 |
| 2 **Graph**（图，左边） | 画布，占宽度的 70%。拖动两个窗格之间的边界可以调整大小，范围 30% 到 90% |
| 3 **Details**（右边） | 选中的招式或接法的各行。什么都没选、或选中的是 **Entry** 药丸形块时为空：药丸形块没有设置 |
| 关闭 | 有未保存的改动时，会弹出对话框，先问要不要保存 |

每次编辑都是编辑器 **History**（历史）里的一步，用 **Ctrl+Z** 撤销（见[历史](../../editor/hierarchy-and-inspector.md#历史)）。在同一行上连续的编辑（输入一个数字、在选择器里翻找）算一步。撤销回保存时的样子，标签页就又变干净了。

| **History** 里的步骤 | 由什么产生 |
| --- | --- |
| **Add Move**（添加招式） | **Add Move**，或把蒙太奇拖到画布上 |
| **Rename Move**（重命名招式） | **Rename Move**，或 **Name**（名字）行 |
| **Delete Move**（删除招式） | **Delete Move** |
| **Move Box**（移动方框） | 松开拖动的方框或药丸形块 |
| **Add Way On**（添加接法） | 从一个方框拖箭头到另一个 |
| **Delete Way On**（删除接法） | **Delete Way On** |
| **Edit Combo Graph**（编辑连招图） | 其他任何一行 |

保存后的连招图不用 `/es reload`，就会作用到已经授予了它的技能的身体上：下一串就按它播，玩家的游戏和服务端都一样。Gameplay 事件也会跟着变：新输入上的 **Press**（按下）接法，在已经给出的授予上也能被事件触发，见[按键与 Gameplay 事件](./choosing-the-next-move.md#按键与-gameplay-事件)。按键则只有授予的 **Input Tags**（输入标签）列了它才听得到。

## 画布

这块画布就是画状态机用的那块（见[添加、连接、删除](../../animation/animation-blueprint/anim-graph/state-machines.md#添加、连接、删除)），只是状态换成了招式。

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-editor-gestures.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-editor-gestures.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-gestures.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-gestures.en.vtt" srclang="en" label="English">
</video>
<figcaption>在一张空连招图上：拖入 <code>swing</code>，<b>Add Move</b>，从亮绿的边框拉出一根接法、再从 <b>Entry</b> 药丸形块拉出一根，移动一个方框，<b>Delete Way On</b> 和 <b>Delete Move</b>，然后滚动滚轮、在空白处拖动。</figcaption>
</figure>

| 想要 | 做法 |
| --- | --- |
| 加一个播放蒙太奇的招式 | 从资源面板 → **Animation**（动画）→ **Montage**（蒙太奇）把一个蒙太奇拖到画布上。方框以蒙太奇命名（`swing`；已有同名招式时为 `swing 2`），播放这个蒙太奇，并被选中 |
| 加一个空招式 | 右键空白处 → **Add Move**：一个名叫 `Move`（之后是 `Move 2`……）、没有蒙太奇的方框 |
| 加一根接法 | 从方框的深色外框（鼠标下会亮绿）拖到另一个方框。新接法被选中，在设置 **Input**（输入）之前画成灰色、标着 `?` |
| 从 **Entry** 加一根接法 | 从 **Entry** 药丸形块的边框拖到一个方框 |
| 移动方框 | 拖它浅色的内部。**Entry** 药丸形块也这样移动 |
| 选中 | 点一个方框，或一根接法的圆形标记：它的各行出现在 **Details** 里。点空白处取消选中 |
| 重命名招式 | 右键它 → **Rename Move**，或用它的 **Name** 行 |
| 删除招式 | 右键它 → **Delete Move**。所有进出它的接法一起删掉 |
| 删除接法 | 右键它的标记 → **Delete Way On** |
| 平移 | 拖动空白处，或用中键拖 |
| 缩放 | 鼠标滚轮。打开时会框住整张图，但不会放大超过 1:1 |

| 这块画布上没有 | |
| --- | --- |
| 从一招到它自己的接法 | 不允许。要重新开始的招式，用 **After Its Windows**（窗口过了再按）→ **Itself (Loop)**（自身（循环）） |
| 指向 **Entry** 的接法 | 不允许。要重新开始的一串，用 **After Its Windows** → **Back to Entry**（回入口），或加一根到第一招的接法 |
| 拖入片段 | 只有蒙太奇能生成招式：招式播的是蒙太奇 |
| **Delete** 键、双击 | 什么都不做：从右键菜单删除。双击方框或标记什么都不打开 |
| 正在播哪一招 | 画布不会点亮正在播的招式。看 **F3 + E** 里技能的任务行，见[多人游戏与调试](./multiplayer-and-debugging.md) |
| 播放连招图 | 没有预览：进游戏试 |

### 接法怎么画

两个方框之间不管有几根接法，都共用一条线。每根接法是线旁的一个圆形标记，指向它去的方向，两个方向的标记分在线的两侧。选中的那个是橙色。

| 标签 | 这根接法接 |
| --- | --- |
| `attack` | `input.attack` 的一次按下：标签是输入标签的最后一段 |
| `attack [next]` | 同上，但只在蒙太奇的 **Combo Window**（连招窗口）`next` 里 |
| `heavy released`（`松开 heavy`） | 松开 `input.attack.heavy` |
| `heavy released after 0.5s`（`按住 0.5 秒后松开 heavy`） | 按住至少 0.5 秒（**Min Held**（至少按住））后松开 |
| `attack held [late]`（`按住 attack [late]`） | 窗口 `late` 开着时 `input.attack` 还按着 |
| `?`，灰色 | 什么都不接：没有 **Input**。永远不会走 |

同一张连招图里，两个输入的标签最后一段相同时（`input.attack` 和 `event.my.attack`），会用完整的标签标注，这样在画布上能分清。

## 招式的细节

<figure><img src="/assets/entitystudio/gameplay/combo-move-details.webp" alt="Light2 的 Details，所有组都展开：Move 组里有 Name Light2、Montage swing_back、Play Rate 1、Cancel Point Earliest，下面是 0.20 s (on the montage)，After Its Windows Nothing、Finisher 关、Root Motion Mix Mode Override All 和 Turn During Root Motion Character Movement's Setting；Cost, Cooldown and Effects 组里有空的 Cost 和它空的 Parameters 列表、Cooldown Seconds 0、空的 Cooldown Tags 列表、折叠的 Custom Cooldown Effect 和空的 Start Effects 列表；Tags 组里有空的 Cancel Abilities with Tag、Owned Tags 和 Committed Tags 列表"><figcaption><code>Light2</code> 的各行，除了名字和蒙太奇，都和新招式一样。<b>Cancel Point</b> 下面的读数说明 <code>swing_back</code> 上最早的标记在哪。</figcaption></figure>

选中一个方框。有三组，都是展开的。把鼠标停在某一行的名字上，可以看到它的提示。

### 招式

| 行 | 默认 | 范围 / 选项 | 作用 |
| --- | --- | --- | --- |
| **Name** | `Move`；拖入生成的招式为蒙太奇的名字 | 文本，在图里唯一：空名字不允许，别的招式已经用了的名字会变红、不生效（**Rename Move** 里也一样） | 技能的图表在四个 **Event On Combo Move …** 入口里收到的名字（它们的 **Move**（招式）引脚），以及 **Try Activate Combo At**（尝试从某招激活连招）从哪一招开始 |
| **Montage** | 无 | 一个蒙太奇：选它，或从资源面板拖一个到这一行上 | 这一招播什么：整段，从头开始。它上面的 **Combo Window**，就是从这一招*出去*的接法能指定的窗口；它上面的 **Combo Cancel Point**（接招点），就是 **Cancel Point** 可以选的标记 |
| **Play Rate**（播放速率） | 1 | 0.05 到 10，滚轮每格 0.05 | 蒙太奇的播放速率。窗口和接招点按蒙太奇的秒数算，所以会跟着拉伸：0.8 时，0.2 秒的接招点出现在招式开始后 0.25 秒。`/es ability globalscale` 会再缩放它 |
| **Cancel Point**（接招点） | **Earliest**（最早的那个） | **Earliest**，然后是蒙太奇上每个 **Combo Cancel Point** 的 **Name** | 下一招在哪个标记开始。**Earliest**：蒙太奇上第一个标记，不管叫什么。选一个名字：那个名字的标记，这样两个播同一个蒙太奇的招式可以在不同的点接。旁边的读数说明它落在哪，见下文。列表跟着蒙太奇变：这一行显示期间加上或改名的标记会立刻出现在选项里 |
| **After Its Windows** | **Nothing**（不算） | **Nothing**、**Back to Entry**、**Itself (Loop)** | 这一招自己的某个键，在这一招对这个键的接法的每个窗口都关了、它的接招点也过了之后按下，做什么。**Nothing**：播完。**Back to Entry**：**Entry** 对这次按键的接法，这一串重来。**Itself (Loop)**：再出这一招。只在有自己的键的招式上显示：有自己接法的招式，或 **Entry** 出的招式。一串的最后一招，比如 `Light3`，没有自己的键，也没有这一行。见[下一招怎么选](./choosing-the-next-move.md) |
| **Finisher**（终结招） | 关 | | 开：直到这一招结束，后面只能接它自己的接法。按另一串的键不会从 **Entry** 出招，**Back to Entry** 也不起作用（**Itself (Loop)** 照样有效）。见[终结招、按住与蓄力](./finishers-and-charges.md) |
| **Root Motion Mix Mode**（根运动混合模式） | **Override All**（全部覆盖） | **Additive Velocity**（叠加速度）、**Override Velocity**（覆盖速度）、**Override All**、**Override Except Vertical Velocity**（覆盖（竖直速度除外）） | 蒙太奇的根运动怎样带动身体：和 **Play Montage And Wait**（播放蒙太奇并等待）的引脚是同一个选择，只针对这一招。**Override Except Vertical Velocity** 把高度留给重力 |
| **Turn During Root Motion**（根运动时转向） | **Character Movement's Setting**（按角色移动的设置） | **Character Movement's Setting**、**Locked**（锁定）、**Allowed**（允许） | 蒙太奇带着身体走时，身体能不能转向：**Play Montage And Wait** 的那个引脚，只针对这一招。技能的图表可以在 **Event On Combo Move Starting**（事件连招招式即将开始时）里用 **Set Combo Move Turn**（设置连招招式转向）把某一次播放锁住 |

两行根运动设置只对会移动身体的蒙太奇有意义。见[根运动](../../animation/montages/root-motion.md)。

| **Cancel Point** 读数 | 意思 |
| --- | --- |
| `0.20 s (on the montage)`（`0.20 秒（蒙太奇上）`） | 它选中的标记，以及标记在哪 |
| `Plays out (the montage marks none)`（`播完（蒙太奇上没有接招点）`） | 蒙太奇上没有 **Combo Cancel Point**：招式期间收下的按键要等它结束 |
| `Not on the montage - plays out`（`蒙太奇上没有这个标记——播完才接`），红色 | 招式选了蒙太奇上没有的名字（之后改了名，或删了）。它会播完，同上。这个名字留在列表里，免得丢掉；改选 **Earliest** 或现有的名字 |

### 消耗、冷却与效果

排法和技能的消耗与冷却一样，见 [Costs and Cooldown](../abilities/ability-editor.md#costs-and-cooldown)。

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Cost**（消耗） | 空 | 一个效果，带它的 **This effect reads:**（这个效果读的参数：）一行和 **Parameters**（参数），即 **Tag**（标签）和 **Value**（值）：这一招要花的东西，在招式开始时、冷却之后加到身体上。身体付不起时，没有接法能到这一招，AI 也不能从这一招开始。空：这一招免费 |
| **Cooldown Seconds**（冷却秒数） | 0 | 0 或更大，滚轮每格 0.1。这一招的冷却持续多久，作为 `data.duration` 交给冷却效果。0 表示用效果自己的时长 |
| **Cooldown Tags**（冷却标签） | 空 | 冷却期间身体持有它们。身体持有其中任何一个时，没有接法能到这一招，AI 也不能从这一招开始。两个招式填同一个标签，就共享一个冷却 |
| **Cooldown Check**（冷却检查） | 隐藏 | 一行黄字，冷却不会持有任何标签时显示：*「没有冷却标签：冷却靠标签判断，只填秒数不会冷却。请在上面填一个冷却标签。」* |
| **Custom Cooldown Effect**（自定义冷却效果）→ **Effect**（效果） | 空，折叠着 | 这一招自己的冷却效果，用于上面两行表达不了的情况。秒数和标签照样交给它。空着、又填了秒数或标签时，用内置的 `es:cooldown`。它的 **This effect reads:** 一行列出它读什么 |
| **Start Effects**（开始时效果） | 空 | 一个列表：**+** 加一项，每项是一个 **Effect**，带它的 **This effect reads:** 一行和 **Parameters**（**Tag**、**Value**）。招式开始时加到身体上 |

冷却和消耗在招式开始时加上。**Start Effects** 不管身体付不付得起都会应用：招式要花的东西放进 **Cost**，它才会被检查。什么放哪里，见[冷却、消耗与标签](./cooldowns-costs-and-tags.md)。

### 标签

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Cancel Abilities with Tag**（取消带这些标签的技能） | 空 | 招式开始时，正在运行、**Asset Tags**（资产标签）里有其中任何一个的技能会被取消（连招自己的技能除外） |
| **Owned Tags**（持有标签） | 空 | 招式播放期间持有，不管它怎么结束都会还回去。别的技能和接法可以要求它们 |
| **Committed Tags**（出手段标签） | 空 | 从招式开始到它的接招点持有：它的出手段。在接招点放掉，在等在那里的招式开始之前 |

每个标签行都会打开标签选择器，见 [Gameplay 标签](../tags.md)。这些标签持有在运行连招的那几份副本上，见[冷却、消耗与标签](./cooldowns-costs-and-tags.md)。

## 接法的细节

<figure><img src="/assets/entitystudio/gameplay/combo-way-details.webp" alt="选中了接法 Light1 → Light2 的 my_light：它的标记和标签 attack [next] 画成橙色；Details 窗格的标题是 Light1 → Light2，里面有 Input input.attack、Timing Press、Window next、Immediate 关、空的 Required Tags 和 Blocked Tags 列表、空的 Tag Query，以及 Order 1"><figcaption>接法 <code>Light1 → Light2</code>。显示了 <b>Order</b>，是因为 <code>Light1</code> 还有第二根接法，通往 <code>Heavy</code>。这里的 <b>Window</b> 列表提供 <b>Whole Move</b> 和 <code>next</code>，也就是 <code>swing</code> 上唯一的窗口。</figcaption></figure>

选中一根接法的标记。这一组的标题写着它从哪到哪：`Light1 → Light2`、`Entry → Light1`。

| 行 | 默认 | 范围 / 选项 | 显示 | 作用 |
| --- | --- | --- | --- | --- |
| **Input** | 无 | 一个标签 | 总是 | 什么会走这根接法：一个输入标签，比如 `input.attack`，由按键的输入动作按下；或者当作按下发来的 Gameplay 事件。无：永远不走，画成灰色 |
| **Timing**（时机） | **Press** | **Press**、**Release**（松开）、**Held**（按住着）。从 **Entry** 出发的接法：只有 **Press** 和 **Release** | 总是 | **Press**：键按下时。**Release**：键松开时，且至少按住了 **Min Held**。**Held**：窗口开着时键还按着，不用再按一次。Gameplay 事件永远只算按下 |
| **Min Held** | 0 | 0 到 30 秒，滚轮每格 0.1 | 只在 **Release** 时 | 键要按下多久，松开时才走这根接法，从按下的那一刻算起。0 表示任何松开都算 |
| **Window**（窗口） | **Whole Move**（整招） | **Whole Move**，然后是离开的那一招的蒙太奇上每个 **Combo Window** 的 **Window Name**（窗口名）。没有 **Window Name** 的 **Combo Window**（新建时就是这样）不列出 | **Entry** 的接法上没有 | 按键必须在那个窗口开着时来。**Whole Move**：招式的任何时候。列表跟着蒙太奇变：这一行显示期间加上或起了名字的窗口会立刻出现在选项里。蒙太奇上已经没有的名字，会在这一行旁边用红字显示 `Not on the montage - never taken`（蒙太奇上没有这个窗口——永远接不上） |
| **Immediate**（立刻接） | 关 | | **Entry** 的接法上没有 | 走了这根接法，下一招马上开始，不管这一招播到哪都切掉，而不是等接招点。仍然只在它的 **Window** 里才会走 |
| **Required Tags**（需要的标签） | 空 | | 总是 | 做连招的身体必须全部持有这些，这根接法才会走 |
| **Blocked Tags**（挡住的标签） | 空 | | 总是 | 身体一个都不能持有 |
| **Tag Query**（标签查询） | 空 | 一个查询，手动输入：`any(state.my.frenzy)`。不是查询的文本会变红、不生效 | 总是 | 和上面两行一起检查：身体持有的标签也必须符合它。空表示没有条件 |
| **Order**（顺序） | 它的位置，从 1 开始 | 1 到接法的数量 | 只在方框（或 **Entry**）有不止一根接法时 | 在同一个方框出去的接法里排第几个试。对一次按键，第一根接得了、现在又能走的接法，就是接上的那根 |

| 规则 | |
| --- | --- |
| 输入标签完全匹配 | `input.attack.heavy` 走不了填着 `input.attack` 的接法。只有当作按下发来的 Gameplay 事件，才也会被填着它上级标签的接法接走 |
| 一根接法「能走」 | 它的 **Required Tags**、**Blocked Tags** 和 **Tag Query** 成立，它去的那一招不在冷却，身体也付得起那一招的 **Cost**。否则按 **Order** 试下一根 |
| 新接法排在最后 | 后画的接法后试。用 **Order** 改 |
| 授予要列出每个输入 | 技能的授予（它的 **Input Tags**）必须包含接法用到的每个输入标签，否则连招永远听不到那个键，见[授予与激活](../abilities/granting-and-activation.md#输入标签) |

::: warning 蒙太奇上没有的 **Window**
指了蒙太奇上没有的窗口（之后改了名或删了）的接法会留在列表里，用红字标着 `Not on the montage - never taken`。它永远不会走，而且会让这一招的 **After Its Windows** 永远不对那个键起作用。改选 **Whole Move** 或现有的窗口。
:::

接法的标签条件（包括查询）也能用 Java 设置。见 [Java 中的连招](../java/combos.md)。

## 只读的连招图

来自你不能写入的资源库的连招图，或模组用 Java 注册的连招图（在 **Combo Graph** 页的 **registered** 文件夹里），以只读方式打开：

| | |
| --- | --- |
| 栏 | **Save** 灰着，状态是黄色的 **Read-only (built-in)**，以及 **Create Editable Copy** |
| 画布 | 可以选中；不能添加、移动、画线或删除，右键菜单是空的 |
| **Details** | 显示各行，但不接受编辑 |
| **Create Editable Copy** | 询问 **Copy to**（复制到）：一个你能写入的资源库，**global** 排在最前；以及 **Name**：连招图的 id 加 `_copy`，`mymod:light` 变成 `mymod_light_copy`。按 **Confirm**（确认）后复制过去，并在它自己的标签页里打开副本，可以直接编辑 |

ES 自己不带任何连招图。

## 坑

| 现象 | 原因 |
| --- | --- |
| 接法从不触发，画成灰色 | 它没有 **Input** |
| 接法从不触发，画得正常 | 它的 **Window** 指了蒙太奇上没有的窗口（这一行旁边有红字）；输入标签和按键的不同（要完全匹配）；授予的 **Input Tags** 没列它；它的 **Required Tags** / **Blocked Tags** / **Tag Query** 不满足；它去的那一招在冷却，或那一招的 **Cost** 超过身体拥有的 |
| 下一招要等这一招结束 | **Cancel Point** 显示 `Plays out`：蒙太奇上没有 **Combo Cancel Point**，或选的名字不在上面 |
| **Window** 列表只有 **Whole Move** | 它离开的那一招没有蒙太奇，或者蒙太奇上没有带 **Window Name** 的 **Combo Window**。**Combo Window** 要放在蒙太奇自己的 **Notifies**（通知）行上：片段的 **Add Notify State...**（添加通知状态...）菜单里没有它 |
| 两行根运动设置没效果 | 蒙太奇不移动身体 |
| 改动在游戏里看不到 | 没保存（标签页上有 ` *`），或没重新加载：`/es reload` |

## 下一步

| 阅读 | 了解 |
| --- | --- |
| [下一招怎么选](./choosing-the-next-move.md) | 这些行对每次按键起什么作用，带时间线 |
| [终结招、按住与蓄力](./finishers-and-charges.md) | **Finisher**、**Held**、**Release**、**Min Held** 和 **Immediate** 的实际用法 |
| [连招用的蒙太奇](./montages-for-combos.md) | 这些行从中选择的 **Combo Window** 和 **Combo Cancel Point** |
