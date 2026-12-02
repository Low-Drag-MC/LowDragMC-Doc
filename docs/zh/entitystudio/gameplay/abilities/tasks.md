# 技能任务

**任务**是在技能里等待的节点：等一个蒙太奇播完、等一段延迟过去、等一个事件到来、等一个键松开。图表会立刻越过它继续往下走，它的每个结果输出在稍后、那个结果发生时才运行。大多数技能就是由几个任务搭成的。这一页讲任务节点长什么样、一个任务能活多久，并按等待的东西列出每个任务。

## 任务节点长什么样

<figure><img src="/assets/entitystudio/gameplay/play-montage-and-wait.webp" alt="Montage To Play 为 swing 的 Play Montage And Wait 节点：左边是 Trigger，以及从 Task Instance Name 到 Turn During Root Motion 的各个输入；右边是 Next、Async Task、On Completed、On Blended In、On Blend Out、On Interrupted、On Cancelled、On Notify Begin、On Notify End 和 Notify Name"><figcaption><code>my_attack</code> 的图表里的 <b>Play Montage And Wait</b>：左边是执行输入和各个输入；右边是 <b>Next</b>、<b>Async Task</b>、每个结果一个执行输出，以及值输出 <b>Notify Name</b>。</figcaption></figure>

| 部分 | |
| --- | --- |
| 执行输入 | 执行流每次走到它，就开始一个新任务 |
| 输入 | 等什么、怎么等 |
| 执行输出 | 任务开始时立刻运行：图表不在这里等 |
| **Async Task**（异步任务） | 任务本身 |
| 每个结果一个执行输出 | **On Completed**（完成时）、**On Finish**（完成时）、**Event Received**（收到事件时）……：每个都在那件事发生时运行，在稍后，也许运行很多次 |
| 值输出 | 结果交出的东西（**Notify Name**（通知名称）、**Payload**（载荷）、**Time Held**（按住时间）……），从结果的输出读取 |

任务在节点菜单的 **Ability Tasks**（技能任务）下，只有技能的图表里有。任何脚本都能用的、在技能系统上等待的节点在 **Ability Async**（技能异步）下，见[下文](#ability-async)。

## 任务能活多久

| | |
| --- | --- |
| 自己结束 | 它的结果已成定局时：蒙太奇播完了、延迟过去了、一次性的等待得到了回答 |
| 一直持续 | 会回答很多次的等待（每个事件、每次变化）一直持续到技能结束，除非它的 **Only Trigger Once**（仅触发一次）/ **Trigger Once**（仅触发一次）引脚开着 |
| 技能结束 | 每个还在等的任务都被取消，最后开始的最先取消。被取消的任务不会再触发任何输出，除非下面它自己那一行另有说明 |
| 按名字 | **Confirm Task By Instance Name**（按实例名称确认任务）、**End Task By Instance Name**（按实例名称结束任务）和 **Cancel Task By Instance Name**（按实例名称取消任务）能找到设了 **Task Instance Name**（任务实例名称）的任务：**Play Montage And Wait**（播放蒙太奇并等待）、**Play Anim And Wait**（播放动画并等待）、**Wait Target Data**（等待目标数据）、**Visualize Targeting**（可视化瞄准）；**Start Ability State**（开始技能状态）则以它的 **State Name**（状态名）命名。见[任务与状态](./ability-graph.md#任务与状态) |
| 测试 | `/es ability globalscale` 缩放 **Play Montage And Wait** 和连招招式的播放速率，以及 **Wait Delay**（等待延迟）的时间。**Play Anim And Wait** 保持它自己的速率 |

| 让服务端等玩家的任务 | |
| --- | --- |
| **Wait Input Press**（等待输入按下）、**Wait Input Release**（等待输入松开）、**Wait Net Sync**（等待网络同步）、**Wait Cancel**（等待取消）、**Wait Confirm Cancel**（等待确认或取消）、**Wait Target Data** | 玩家的技能在服务端的那次运行，会等玩家的游戏发来的东西。如果玩家的运行已经结束，就不会再有东西来了：服务端的运行会被取消，而不是一直等着 |

调试器在每个技能下面列出它正在运行的任务，以及每个任务在等什么，比如 `WaitDelay. Time: 2.00. TimeLeft: 0.85`。见[调试玩法框架](../debugging.md#_4-技能)。

## 时间

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Delay** | **Time**（时间，秒） | **On Finish** | 0 或更小时，等到下一个 tick。和脚本的 **Delay**（延迟）不同（技能里也有它），在它还在等的时候再走到它，会在第一个旁边再开始一个等待 |
| **Repeat Action**（重复动作） | **Time Between Actions**（动作间隔）、**Total Action Count**（动作总数） | **On Perform Action**（执行动作时）：**Action Number**（动作序号），从 0 开始；**On Finished**（完成时）：**Action Number** 为 -1 | 第一次动作立刻执行，然后每隔一段时间一次。次数为 0 时立刻完成。间隔为 0 时，每个 tick 一次 |

## 事件

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Gameplay Event**（等待 Gameplay 事件） | **Event Tag**（事件标签）；**Optional External Target**（可选外部目标，未连线：这个身体）；**Only Trigger Once**（关）；**Only Match Exact**（仅精确匹配，开） | **Event Received**（**Payload**：事件数据，用 **Break Gameplay Event Data**（拆分 Gameplay 事件数据）读取） | 技能结束之前的每个匹配事件。**Only Match Exact** 开着时，**Event Tag** 之下的标签不算：关掉时，`event.hit.critical` 会唤醒一个等 `event.hit` 的任务。Gameplay 事件见[授予与激活](./granting-and-activation.md#gameplay-事件) |

## 标签

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Gameplay Tag Add**（等待 Gameplay 标签添加） | **Tag**（标签）、**Optional External Target**、**Only Trigger Once**（关） | **Added**（已添加） | 这个标签或它之下的标签。身体已经持有时立刻触发；之后每次它回来都触发 |
| **Wait Gameplay Tag Remove**（等待 Gameplay 标签移除） | 同上 | **Removed**（已移除） | 身体没有持有时立刻触发；之后每次它离开都触发 |
| **Wait Gameplay Tag Count Change**（等待 Gameplay 标签计数变化） | **Tag**、**Optional External Target** | **Tag Count Changed**（标签计数变化），带 **Tag Count**（标签计数） | 每次增减都触发，它之下的标签也计入。开始时不触发；永远不会自己结束 |
| **Wait Gameplay Tag Query**（等待 Gameplay 标签查询） | **Tag Query**（标签查询）、**Optional External Target**、**Trigger Condition**（触发条件：开始匹配时 / 不再匹配时）、**Only Trigger Once** | **Triggered**（已触发） | 每次答案进入这个条件时触发，开始时已经处于这个条件就立刻触发。空查询永远不触发 |

查询语言见[Gameplay 标签](../tags.md)。

## 属性

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait For Attribute Change**（等待属性变化） | **Attribute**（属性）、**With Tag**（带标签）、**Without Tag**（不带标签）、**Trigger Once**（开）、**Optional External Target** | **On Change**（变化时） | 当前值的任何变动。它不交出任何东西：在它后面读这个属性。设了 **With Tag** 时，只算带那个标签的效果造成的变化 |
| **Wait For Attribute Change With Comparison**（等待属性变化（带比较）） | **Attribute**、**With Tag**、**Without Tag**、**Comparison Type**（比较类型）、**Comparison Value**（比较值）、**Trigger Once**（开）、**Optional External Target** | **On Change** | 同上，只是新值要通过比较 |
| **Wait For Attribute Change Threshold**（等待属性阈值） | **Attribute**、**Comparison Type**、**Comparison Value**、**Trigger Once**（关）、**Optional External Target** | **On Change**（**Matches Comparison**（满足比较）、**Current Value**（当前值）） | 开始时触发一次，然后每次答案翻转时触发。**Trigger Once** 在第一次翻转时停止 |
| **Wait For Attribute Change Ratio Threshold**（等待属性比值阈值） | **Attribute Numerator**（分子属性）、**Attribute Denominator**（分母属性）、**Comparison Type**、**Comparison Value**、**Trigger Once**（关）、**Optional External Target** | **On Change**（**Matches Comparison**、**Current Ratio**（当前比值）） | 一个属性除以另一个：`es:health` 除以 `es:max_health` 小于 0.25，用于低血量时的姿态。变化之后过一个 tick 才看，所以上限比它限制的那个值先变时，不会被当成越过了阈值 |

比较方式：无（总是通过）、大于、小于、大于等于、小于等于、不等于、完全等于。<!-- check: see in the editor how the Comparison Type dropdown and Wait Gameplay Tag Query's Trigger Condition dropdown label their choices (they may show raw ids such as greater_than and when_true) -->

## 效果

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Gameplay Effect Applied To Self**（等待 Gameplay 效果应用到自身） | **Source Filter**（来源筛选）；**Source**、**Target**、**Asset** 和 **Granted Tag Requirements**（来源 / 目标 / 资产 / 授予标签要求）；**Trigger Once**（关）；**Optional External Target**；**Listen For Periodic Effect**（监听周期效果，关） | **On Applied**（应用时），带 **Source**（来源）、**Spec**（规格）、**Active Handle**（生效句柄） | 应用到这个身体上、并通过所有筛选的效果。即时效果的 **Active Handle** 为 0。在效果被应用的地方才听得到：服务端，以及玩家的游戏（对它自己的猜测） |
| **Wait Gameplay Effect Applied To Target**（等待 Gameplay 效果应用到目标） | **Target Filter**（目标筛选）、同样的四个要求、**Trigger Once**、**Optional External Target**、**Listen For Periodic Effect** | **On Applied**，带 **Target**（目标）、**Spec**、**Active Handle** | 这个身体应用到另一个身体上的效果 |
| 两者的 … **Query**（查询）版本 | 用四个 **Tag Query** 引脚代替那些要求 | **On Applied** | 空查询不做任何要求 |
| **Wait Gameplay Effect Blocked By Immunity**（等待 Gameplay 效果被免疫阻挡） | **Source Tag Requirements**（来源标签要求）、**Target Tag Requirements**（目标标签要求）、**Optional External Target**、**Only Trigger Once** | **Blocked**（被阻挡），带 **Blocked Spec**（被挡规格）、**Immunity Gameplay Effect Handle**（免疫 Gameplay 效果句柄） | 身体上的免疫挡下了一个效果。只在服务端：玩家的运行什么都等不到 |
| **Wait For Gameplay Effect Removed**（等待 Gameplay 效果移除） | **Handle**（句柄）、**Optional External Target** | **On Removed**（移除时），带 **Premature Removal**（提前移除）、**Prediction Rejected**（预测被拒）、**Stack Count**（堆叠层数）、**Effect Context**（效果上下文）；**Invalid Handle**（无效句柄） | 一次。不指向任何东西的句柄（即时效果的 0、被拒绝的效果的 -1）立刻走 **Invalid Handle**；已经没了的效果立刻走 **On Removed** |
| **Wait For Gameplay Effect Stack Change**（等待 Gameplay 效果堆叠变化） | **Handle**、**Optional External Target** | **On Change**，带 **Active Handle**、**New Stack Count**（新堆叠层数）、**Previous Stack Count**（原堆叠层数）；**Invalid Handle** | 技能运行期间的每次变化；效果被移除时也不结束 |

**Handle** 是应用节点返回的值。效果见[效果](../effects/index.md)。

## 输入

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Input Press** | **Test Already Pressed**（检测已按下，关） | **On Press**（按下时），带 **Time Waited**（等待时间） | 授予自己的输入（它的输入标签或输入 ID）按下。开：已经按着时立刻继续 |
| **Wait Input Release** | **Test Already Released**（检测已松开，关） | **On Release**（松开时），带 **Time Held** | 它松开。**Time Held** 从等待开始时算起，而不是从按下时：随技能一起开始的蓄力，会立刻开始它的等待 |

两端都会等：玩家的游戏等按键，服务端的运行等玩家的游戏告诉它。玩家的游戏里，**On Press** 或 **On Release** 之后的东西会在一个新的键下重新预测。每一端用自己的时钟计算等待的时间。

## 蒙太奇

| 任务 | 说明 |
| --- | --- |
| **Play Montage And Wait** | 把一个蒙太奇当作技能自己的来播放。每个引脚和输出：[Play Montage And Wait](../../animation/montages/playing.md#play-montage-and-wait) |
| **Play Anim And Wait** | 在一个槽位上把一个片段当作蒙太奇播放，不需要蒙太奇资产。每个引脚和输出：[Play Anim And Wait](../../animation/montages/additive-and-dynamic.md#play-anim-and-wait) |

在技能里要注意的：

| | |
| --- | --- |
| **Prediction Key**（预测键） | 保持 0：会用技能自己的键，这样玩家的运行和服务端的运行播放的是同一个蒙太奇，而不是两个 |
| **Stop When Ability Ends**（技能结束时停止，开） | 技能先结束时，如果蒙太奇还是这个技能的，就停掉它。把 **On Completed**、**On Interrupted**（被打断时）和 **On Cancelled**（取消时）接到 **End Ability**（结束技能），而不是提前结束 |
| **On Notify Begin**（通知开始时）、**On Notify End**（通知结束时） | 这次播放的每个 **Montage Notify**（蒙太奇通知）和 **Montage Notify Window**（蒙太奇通知窗口）都会触发它们，带 **Notify Name**。`my_attack` 在 `Hit` 通知上找目标。蒙太奇有好几个通知时，比较 **Notify Name** |
| 技能被取消 | 蒙太奇在它的混出时间内停下，**On Interrupted** 触发 |
| 任务被按名字取消 | **On Cancelled**；蒙太奇继续播放 |
| 服务端拒绝了玩家的预测 | 蒙太奇在 0.25 秒内被收回 |
| **Play Anim And Wait** 的 **Slot Name**（槽位名称） | 不改就是 `DefaultSlot`：新建的 **Slot**（槽位）节点一开始用的名字。清空的话，什么都不播放，**On Cancelled** 触发，任务一直等到技能结束。动画蓝图里没有哪个 **Slot** 节点用这个名字时，什么都看不到 |
| 蒙太奇函数 | **Montage Jump To Section**（蒙太奇跳转到分段）、**Montage Set Next Section Name**（蒙太奇设置下一分段名称）、**Montage Stop**（蒙太奇停止）作用于技能最后一个蒙太奇任务播放的蒙太奇，见[蒙太奇](./ability-graph.md#蒙太奇) |

## 移动

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Movement Mode Change**（等待移动模式变化） | **New Mode**（新模式，none：任何变化） | **On Change**，带 **New Movement Mode**（新移动模式） | 一次：第一次变成那个模式，或第一次任何变化。开始时身体所处的模式不算。没有 **Character Movement**（角色移动）的身体永远不会回答 |
| **Wait Velocity Change**（等待速度变化） | **Direction**（方向）、**Minimum Magnitude**（最小数值） | **On Velocity Change**（速度变化时） | 每个 tick 看身体沿 **Direction** 的速度（格每秒）；一旦超过 **Minimum Magnitude**，就触发并结束。没有 **Character Movement** 的身体在第一个 tick 就结束，并在日志里说明 |

没有任务会移动身体：冲刺是一个蒙太奇，见[玩家自己的移动](./index.md#玩家自己的移动)。

## 两端与重叠

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait Net Sync** | **Sync Type**（同步类型）：**Both Wait**（双方等待）、**Only Server Wait**（仅服务端等待）、**Only Client Wait**（仅客户端等待） | **On Sync**（同步时） | 两次运行都走到这里之后继续，类型决定谁等谁。没有可等的对象时（服务端操控的身体、没有预测的运行），立刻继续 |
| **Wait For Overlap**（等待重叠） | **Volume**（体积，未连线：整个身体） | **On Overlap**（重叠时），带 **Target Data**（目标数据） | 一次：身体，或它的那一个碰撞体，开始和另一个身体重叠 |

## 其他技能

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Wait For Ability Activate**（等待技能激活） | **With Tag**、**Without Tag**、**Include Triggered Abilities**（包括触发式技能，关）、**Trigger Once**（开） | **On Activate**（激活时），带 **Activated Ability**（激活的技能） | 这个身体启动了一个技能（包括这个技能自己），它的 **Asset Tags**（资产标签）有 **With Tag** 而没有 **Without Tag**。带触发器的技能会被跳过，除非开了 **Include Triggered Abilities** |
| **Wait For Ability Activate With Tag Requirements**（等待技能激活（标签要求）） | **Tag Requirements**（标签要求）、**Include Triggered Abilities**、**Trigger Once** | 同上 | 用一组要求检查资产标签 |
| **Wait For Ability Activate Query**（等待技能激活（查询）） | **Query**、**Include Triggered Abilities**、**Trigger Once** | 同上 | 用一个查询检查资产标签 |
| **Wait For New Ability Commit**（等待新的技能提交） | **With Tag**、**Without Tag**、**Trigger Once**（开） | **On Commit**（提交时），带 **Activated Ability** | 这个身体提交了一个技能。开着 **Broadcast Commit Event**（广播提交事件）的 **Commit Ability Cost**（提交技能消耗）/ **Cooldown**（提交技能冷却）也会通知它 |
| **Wait For New Ability Commit Query**（等待新的技能提交（查询）） | **Query**、**Trigger Once** | 同上 | |

## 确认与取消

| 任务 | 结果 | 说明 |
| --- | --- | --- |
| **Wait Confirm**（等待确认） | **On Confirm**（确认时） | 在仍在预测的玩家的游戏里，等到服务端确认这次运行；在其他地方立刻继续。拒绝永远到不了它：被拒绝的运行会结束 |
| **Wait Cancel** | **On Cancel**（取消时） | 玩家取消：**Input Cancel**（输入取消），或者带 `input.cancel` 的动作 |
| **Wait Confirm Cancel** | **On Confirm**、**On Cancel** | 玩家确认（**Input Confirm**（输入确认）、`input.confirm`）或取消；先到的那个结束它 |

有一个在等时，`input.confirm` 和 `input.cancel` 先交给它们，见[输入标签](./granting-and-activation.md#输入标签)。内置的 **Confirm**（确认）和 **Cancel**（取消）动作带着它们，但没有绑到任何按键上。

## 状态与生成

| 任务 | 输入 | 结果 | 说明 |
| --- | --- | --- | --- |
| **Start Ability State** | **State Name**、**End Current State**（结束当前状态，开） | **On State Ended**（状态结束时）、**On State Interrupted**（状态被打断时） | 技能里一段有名字的过程（「蓄力」「瞄准」），直到 **End Ability State**（结束技能状态）结束它（**On State Ended**），或者技能被取消（**On State Interrupted**）。技能结束时走 **On State Ended**。**End Current State** 会先结束技能已经处于的那些状态 |
| **Spawn Actor**（生成 Actor） | **Target Data**、**Class**（类，一个预制体，它的生成引脚列在它下面）、**Body**（身体，**Auto**（自动）） | **Success**（成功）、**Did Not Spawn**（未生成），都带 **Spawned Actor**（生成的 Actor） | 在目标数据第一项说的位置生成这个预制体。只在服务端：玩家的运行会走 **Did Not Spawn**。**Body**：预制体里任何地方有 **Ability System**（技能系统）时，**Auto** 生成活体，否则生成非活体；**Living**（活体）和 **Non-living**（非活体）强制指定。只有活体会受到 Minecraft 的攻击，见[哪些身体能受伤](../vanilla-health-and-damage.md#哪些身体能受伤) |

## 瞄准

**Perform Targeting Request**（执行瞄准请求）、**Perform Filtering Request**（执行筛选请求）、**Wait Target Data**、**Wait Target Data Using Actor**（使用 Actor 等待目标数据）、**Visualize Targeting** 和 **Visualize Targeting Using Actor**（使用 Actor 可视化瞄准）用来寻找目标：见[瞄准](../targeting.md)。

## Ability Async

七个在身体的技能系统上等待的节点，任何脚本都能用，不只是技能：HUD、身体自己的脚本、状态树节点的图表。它们在 **Ability Async** 下。

| 节点 | 等什么 |
| --- | --- |
| **Wait For Attribute Changed**（等待属性已变化） | 一个属性变化 |
| **Wait Gameplay Effect Applied To Actor**（等待 Gameplay 效果应用到 Actor） | 一个效果被应用到身体上 |
| **Wait Gameplay Event To Actor**（等待发给 Actor 的 Gameplay 事件） | 一个发给身体的 Gameplay 事件 |
| **Wait Gameplay Tag Add To Actor**（等待 Gameplay 标签添加到 Actor） | 身体上出现一个标签 |
| **Wait Gameplay Tag Remove From Actor**（等待 Gameplay 标签从 Actor 移除） | 一个标签离开身体 |
| **Wait Gameplay Tag Count Changed On Actor**（等待 Actor 上的 Gameplay 标签计数变化） | 一个标签的计数变化 |
| **Wait Gameplay Tag Query On Actor**（等待 Actor 上的 Gameplay 标签查询） | 身体的标签匹配一个查询 |

它们和持有它们的那次运行活得一样久：在技能里，就是直到技能结束。**End Action**（结束动作）可以提前结束其中一个。指向没有技能系统的身体时，它一开始就结束，什么都不触发。

## 坑

| 现象 | 原因 |
| --- | --- |
| 某个结果输出从不运行 | 技能先结束了，取消了任务：从任务自己的结果里结束技能 |
| 两个延迟同时在跑 | **Wait Delay** 被走到了两次。换成脚本的 **Delay**，则会让第一个接着跑 |
| **Wait Gameplay Event** 从来听不到 `event.hit.critical` | 它在等 `event.hit`，而 **Only Match Exact** 开着 |
| **Wait Gameplay Tag Add** 一开始就触发 | 身体已经持有这个标签 |
| 玩家按着键时，服务端的运行被取消了 | 玩家的运行先结束了，而服务端的运行在 **Wait Input Release** 上等着 |
| **Play Anim And Wait** 从不播放 | **Slot Name** 为空，或者不是动画蓝图里的某个 **Slot** |
| **Cancel Task By Instance Name** 之后，蒙太奇还在播 | 本来就是这样：按名字取消任务不会动蒙太奇。用 **Montage Stop** |
