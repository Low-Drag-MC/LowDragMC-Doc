# 技能图表

技能编辑器的左边是技能的图表：技能启动之后做什么。它是一个脚本图表，有自己的入口和函数（提交、结束、对目标应用效果），以及会等待的任务节点。这一页讲图表里有什么、它的入口、技能自己的函数、任何脚本都能用的技能系统节点、哪一端运行什么，以及所有会结束技能的东西。任务有[单独的一页](./tasks.md)。

## 图表里有什么

| | |
| --- | --- |
| 节点 | 每个脚本节点，加上技能自己的节点。只有 **Script**（脚本）组件才运行的入口（**Begin Play**（开始运行）、**Tick**（每 tick）、**Input Action**（输入动作）、通知……）不在里面：在技能里它们永远不会触发 |
| 变量 | 属于这次运行。**Instanced Per Execution**（按执行实例化）：每次启动都是新的。**Instanced Per Actor**（按 Actor 实例化）：从一次启动保留到下一次。从不发送到任何地方：玩家的运行和服务端的运行各有各的 |
| 身体 | **Get Host Entity**（获取宿主实体）和未连线的 **Object**（对象）或 **Target**（目标）引脚，指的都是运行这个技能的 **Ability System**（技能系统）所在的身体 |

<figure><img src="/assets/entitystudio/gameplay/ability-node-menu.webp" alt="在 my_attack 的图表上打开的 Add Node（在空白画布上右键，Add Node），Nodes 展开到各个文件夹，十个文件夹被高亮：Ability、Effects、Tags、Gameplay Cues、Attributes、Abilities、Target Data、Ability Async、Ability Tasks 和 Targeting"><figcaption><code>my_attack</code> 的图表上的 <b>Add Node</b>，<b>Nodes</b> 已展开：下表里的十个文件夹在其余文件夹中被高亮。</figcaption></figure>

| 节点菜单文件夹 | 包含 | 详见 |
| --- | --- | --- |
| **Ability**（技能） | 下面的入口，以及技能自己的函数 | 本页 |
| **Ability Tasks**（技能任务） | 会等待的节点：蒙太奇、延迟、事件、输入 | [技能任务](./tasks.md) |
| **Ability Async**（技能异步） | 任何脚本都能用的、在身体的技能系统上等待的节点 | [技能任务](./tasks.md#ability-async) |
| **Abilities**（技能） | 技能系统处理技能的节点：启动、授予、输入；**Send Gameplay Event To Actor**（向 Actor 发送 Gameplay 事件） | [下文](#任何脚本都能用的技能系统节点) |
| **Effects**（效果） | 应用、移除、读取效果 | [在脚本里应用效果](../effects/applying.md) |
| **Attributes**（属性） | **Get Float Attribute**（获取浮点属性）、**Get Float Attribute Base**（获取浮点属性基础值）、**Init Attribute Set Defaults**（初始化属性集默认值） | [属性](../attributes.md) |
| **Gameplay Cues**（Gameplay 提示） | 触发提示 | [Gameplay 提示](../cues.md) |
| **Target Data**（目标数据） | 构建和读取目标数据 | [瞄准](../targeting.md) |
| **Targeting**（瞄准） | 从脚本运行的瞄准预设 | [瞄准](../targeting.md) |
| **Tags**（标签） | 询问和修改身体的标签 | [Gameplay 标签](../tags.md) |

## 入口与应答

| 节点 | 输出 | 运行 | 说明 |
| --- | --- | --- | --- |
| **Event Activate Ability**（事件激活技能） | **Level**（等级） | 技能启动时 | **Level** 是它被授予时的等级。走到它并不提交；从它返回也不结束技能。新技能里自带一个 |
| **Event Activate Ability From Event**（事件从事件激活技能） | **Event Data**（事件数据） | 由事件或标签触发器启动时，代替上面那个 | 只有这个入口的技能，被按名字或按键启动时，会立刻被取消，并在日志里留一条警告 |
| **Event On End Ability**（事件结束技能时） | **Was Cancelled**（被取消） | 不管运行怎样结束，都运行一次 | 取消（被打断，被另一个技能、效果或它自己的 **Cancel Ability**（取消技能）取消）时 **Was Cancelled** 为 true，结束时为 false。运行期间授予被收回，算作结束。在这里撤销技能布置的东西：几乎每样东西在两种情况下都要撤销 |
| **Event Commit Execute**（事件提交执行） | | 一次完整的 **Commit Ability**（提交技能）成功之后 | 单独的 **Commit Ability Cost**（提交技能消耗）或 **Commit Ability Cooldown**（提交技能冷却）之后不运行 |
| **Edit Spec Values**（编辑规格值） | **Spec**（规格） | 技能生成的每个效果规格被使用之前：它的消耗、它的冷却、**Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格）、**Apply Gameplay Effect To Owner**（对拥有者应用 Gameplay 效果）和 **To Target**（对目标应用） | 在这里修改规格（一个参数、一个标签）。它的堆叠层数在这之后才设置。别做其他事：不提交、不等待、不结束 |
| **Should Ability Respond To Event**（技能是否响应事件） | **Payload**（载荷） | 事件启动技能之前，在所有检查的最前面 | 用 **Return Node**（返回节点）回答：true 启动，false 拒绝。没有这个入口时，它响应它的触发器指名的每个事件 |
| **Can Activate Ability**（技能能否激活） | **Handle**（句柄） | 所有检查的最后，内置的检查都通过之后 | 用 **Return Node** 回答：true 让它启动；false 拒绝，**Relevant Tags**（相关标签）说明原因。调试器也会问它 |
| **Return Node** | 输入：**Return Value**（返回值）、**Relevant Tags** | 回答上面两个问题的地方 | 第一个走到的那个回答。它不会停止执行流：它后面别放任何有作用的东西。在其他地方走到它，它不回答任何人，日志会提一句 |
| **Is Locally Controlled**（是否本地控制） | **True**（真）、**False**（假） | 放在哪就在哪运行 | 分支：在操控身体的那一端走 **True**，见[哪一端运行什么](#哪一端运行什么) |
| **Has Authority**（是否权威端） | **True**、**False** | 放在哪就在哪运行 | 分支：在服务端的运行上走 **True** |

四个连招入口（**Event On Combo Move Starting**（事件连招招式即将开始时）、**Started**（开始时）、**Notify**（通知时）、**Ended**（结束时））属于带 **Combo Graph**（连招图）的技能：见[连招](../combos/index.md)。

::: warning 这两个问题不是向某次运行问的
**Should Ability Respond To Event** 和 **Can Activate Ability** 在任何运行存在之前就被问，问的是一个专门留着用来问的实例（**Instanced Per Actor** 的话，是那唯一的实例，它可能正在运行）。只回答，别做别的。走不到任何 **Return Node**、或者中途出错的执行流，算作拒绝。
:::

## 技能自己的函数

在 **Ability** 文件夹里；提示节点除外，它们在 **Gameplay Cues** 里。

### 效果

| 节点 | 引脚 | 作用 | 返回 |
| --- | --- | --- | --- |
| **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果） | **Target Data**、**Effect**（效果）、**Gameplay Effect Level**（Gameplay 效果等级，1）、**Stacks**（堆叠数，1） | 以这个技能的名义，把效果应用到目标数据指名的每个身体上。每个身体的上下文带着它自己的那次命中。在服务端，它也能作用到没有技能系统的身体（原版僵尸） | 句柄，每个接受了它的、有技能系统的身体一个 |
| **Apply Gameplay Effect To Owner** | **Effect**、**Gameplay Effect Level**（1）、**Stacks**（1） | 把效果应用到技能自己的身体上 | 句柄；即时效果为 0，没应用上为 -1 |
| **Make Outgoing Gameplay Effect Spec** | **Effect**、**Level**（1） | 一个在应用之前填写的规格：**Set Effect Parameter**（设置效果参数）、标签、持续时间 | 规格 |
| **Apply Gameplay Effect Spec To Owner**（对拥有者应用 Gameplay 效果规格） | **Effect Spec Handle**（效果规格句柄） | 把规格应用到身体上 | 句柄 |
| **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格） | **Effect Spec Handle**、**Target Data** | 把规格应用到目标数据指名的每个身体上 | 句柄 |
| **Remove Granted By Effect**（移除授予它的效果） | | 在服务端拿掉授予了这个技能的效果 | |

**Apply Gameplay Effect To Target** 谁都不落下，施放者自己也不例外：以身体为中心的球形范围会把它也包括进去。用 **Filter Target Data**（筛选目标数据）把它去掉，给它接一个 **Self Filter**（自身筛选）为 **No Self**（排除自身）的 **Make Filter Handle**（构建筛选器句柄）；或者用瞄准预设自己的设置，见[瞄准](../targeting.md)。

::: warning 用 To Target，别用 To Entity
**Ability** 文件夹里的 **Apply Gameplay Effect To Target** 接受 **Target Data**，能作用到原版僵尸。**Effects** 文件夹里的 **Apply Gameplay Effect To Entity**（对实体应用 Gameplay 效果）接受一个实体，对没有技能系统的身体什么都不做。在技能里，用 **Ability** 文件夹的那个。**Apply Gameplay Effect Spec To Target** 和 **Apply Gameplay Effect Spec To Entity**（对实体应用 Gameplay 效果规格）也是同样的一对。见[在脚本里应用效果](../effects/applying.md)。
:::

### 提交与冷却

**Commit Ability**、**Commit Ability Cost**、**Commit Ability Cooldown**、**Check Ability Cost**（检查技能消耗）、**Check Ability Cooldown**（检查技能冷却）、**Get Cooldown Time Remaining**（获取冷却剩余时间）、**Get Cooldown Duration**（获取冷却持续时间）：见[消耗与冷却](./costs-and-cooldowns.md#节点)。

### 提示与事件

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Execute GameplayCue On Owner**（在拥有者上执行 Gameplay 提示）、**Execute GameplayCueWithParams On Owner**（在拥有者上带参数执行 Gameplay 提示）、**Add GameplayCue To Owner**（给拥有者添加 Gameplay 提示）、**Add GameplayCueWithParams To Owner**（给拥有者带参数添加 Gameplay 提示）、**Remove GameplayCue From Owner**（从拥有者移除 Gameplay 提示） | | 在技能的身体上触发或保持一个提示，见[Gameplay 提示](../cues.md) |
| **Send Gameplay Event**（发送 Gameplay 事件） | **Event Tag**（事件标签）、**Payload** | 向技能自己的身体发送一个 Gameplay 事件：一个技能就是这样启动另一个技能的，见[Gameplay 事件](./granting-and-activation.md#gameplay-事件) |

### 结束

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **End Ability**（结束技能） | | 技能完成了。它后面的执行流照样运行 |
| **Cancel Ability** | | 技能放弃：一次 **Was Cancelled** 为 true 的结束。**Set Can Be Canceled**（设置可否取消）关着时，什么都不做 |
| **End Ability Locally**（本地结束技能） | | 只结束这一端的运行，不通知另一端：另一端的运行继续，直到它自己结束 |
| **Set Can Be Canceled** | **Can Be Canceled**（可被取消） | 关：每次取消都会绕过这个技能（另一个技能的、效果的、它自己的 **Cancel Ability**）。**End Ability**、收回授予、另一端的取消，仍然会结束它。用于挥砍过了不可回头那一刻之后的部分 |
| **Set Should Block Other Abilities**（设置是否阻止其他技能） | **Should Block Abilities**（是否阻止技能） | 关：在运行继续的同时，不再阻止 **Block Abilities With Tag**（阻止带标签的技能）指名的技能；开：重新阻止。不取消任何东西。收招时就是这样让下一下挥砍进来的 |
| **Is Ability Ending**（技能是否正在结束） | | 是否已经有东西结束了这次运行：等待之后恢复的执行链可以问它 |
| **Invalidate Client Prediction Key**（使客户端预测键失效） | | 丢掉当前生效的预测键，这样这次运行在它之后做的事，都不会被记作预测 |

### 蒙太奇

这些节点作用于技能最后一个 **Play Montage And Wait**（播放蒙太奇并等待）或 **Play Anim And Wait**（播放动画并等待）播放的蒙太奇，并且只在它仍是身体当前的蒙太奇时有效。

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Get Current Montage**（获取当前蒙太奇） | | 技能正在播放的蒙太奇 |
| **Montage Jump To Section**（蒙太奇跳转到分段） | **Section Name**（分段名称） | 让它跳到一个分段：在这一端，以及（从玩家的游戏发出时）在服务端 |
| **Montage Set Next Section Name**（蒙太奇设置下一分段名称） | **From Section Name**（源分段名称）、**To Section Name**（目标分段名称） | 重新链接某个分段之后播放哪个分段 |
| **Montage Stop**（蒙太奇停止） | **Override Blend Out Time**（覆盖混出时间，-1：用它自己的） | 停止它。不会要求另一端也停 |

每个节点对蒙太奇的具体作用：[Play Montage And Wait](../../animation/montages/playing.md#play-montage-and-wait)。

### 信息

| 节点 | 给出 |
| --- | --- |
| **Get Ability Level**（获取技能等级） | 它被授予时的等级 |
| **Get Triggering Event Data**（获取触发事件数据） | 启动它的事件；不是由事件启动时为空 |
| **Get Avatar Actor From Actor Info**（从 Actor 信息获取化身 Actor）、**Get Owning Actor From Actor Info**（从 Actor 信息获取所属 Actor） | 技能运行所在的身体（两者相同） |
| **Get Ability System Component From Actor Info**（从 Actor 信息获取技能系统组件） | 它的技能系统 |
| **Get Skeletal Mesh Component From Actor Info**（从 Actor 信息获取骨骼网格体组件） | 身体的第一个 **Skinned Mesh Renderer**（蒙皮网格体渲染器） |
| **Get Context From Owner**（从拥有者获取上下文） | 这个技能自己的一个上下文（身体、技能、等级），上面写着 **Optional Target Data**（可选目标数据） |
| **Make Target Location Info From Owner Actor**（从拥有者 Actor 构建目标位置信息）、**… From Owner Skeletal Mesh Component**（从拥有者骨骼网格体组件构建目标位置信息），引脚 **Socket Name**（插槽名） | 瞄准搜索从哪开始：身体，或它的一根骨骼 |

### 任务与状态

| 节点 | 引脚 | 作用 |
| --- | --- | --- |
| **Confirm Task By Instance Name**（按实例名称确认任务） | **Instance Name**（实例名称）、**End Task**（结束任务） | 立刻确认这次运行里所有叫这个名字的任务（**Wait Target Data**（等待目标数据）会交出它的数据）；**End Task** 还会结束它们 |
| **End Task By Instance Name**（按实例名称结束任务） | **Instance Name** | 在下一个 tick 结束它们，不取消 |
| **Cancel Task By Instance Name**（按实例名称取消任务） | **Instance Name** | 在下一个 tick 取消它们：**Play Montage And Wait** 会走 **On Cancelled**（取消时），它的蒙太奇继续播放 |
| **End Ability State**（结束技能状态） | **Optional State Name To End**（要结束的状态名（可选）） | 按名字结束一个 **Start Ability State**（开始技能状态），名字为空时结束所有 |

## 任何脚本都能用的技能系统节点

在 **Abilities** 文件夹里。它们的 **Target** 是一个技能系统；未连线时，是这个脚本自己的身体的技能系统。

| 用途 | 节点 |
| --- | --- |
| 启动 | **Try Activate Ability By Class**（按类尝试激活技能）、**Try Activate Abilities By Tag**（按标签尝试激活技能）、**Try Activate Ability**（尝试激活技能，按句柄），见[在脚本里按名字或标签启动](./granting-and-activation.md#在脚本里按名字或标签启动) |
| 结束 | **End Ability By Class**（按类结束技能），引脚 **Ability**：从技能外面结束那个技能正在运行的一份授予 |
| 询问 | **Is Ability Active**（技能是否激活），引脚 **Ability**；**Get All Abilities**（获取所有技能）、**Find All Abilities With Input ID**（查找所有带输入 ID 的技能）、**Find All Abilities With Tags**（查找所有带标签的技能，**Exact Match**（精确匹配）默认开）、**Find All Abilities Matching Query**（查找所有匹配查询的技能）、**Are Ability Tags Blocked**（技能标签是否被阻止） |
| 授予（仅服务端） | **Give Ability**（授予技能）、**Give Ability And Activate Once**（授予技能并激活一次）、**Clear Ability**（清除技能）、**Clear All Abilities**（清除所有技能）、**Clear All Abilities With Input ID**（清除所有带输入 ID 的技能），见[在脚本里](./granting-and-activation.md#在脚本里) |
| 输入 | **Press Input Tag**（按下输入标签）、**Release Input Tag**（松开输入标签）、**Is Input Tag Held**（输入标签是否按着）、**Press Input ID**（按下输入 ID）、**Release Input ID**（松开输入 ID）、**Input Confirm**（输入确认）、**Input Cancel**（输入取消）、**Target Confirm**（目标确认）、**Target Cancel**（目标取消） |
| 全部挡住 | **Set User Ability Activation Inhibited**（设置用户技能激活被抑制）、**Get User Ability Activation Inhibited**（获取用户技能激活是否被抑制）：开着时，玩家的身体不启动任何技能（比如打开了菜单） |
| 组件 | **Get Ability System Component**（获取技能系统组件） |

::: info 取消其他技能只能用 Java
没有按标签取消另一个技能、或者一次取消所有技能的节点。在图表里，技能可以取消自己（**Cancel Ability**）、按名字结束另一个技能（**End Ability By Class**），或者在启动时打断其他技能（它 Details 里的 **Cancel Abilities With Tag**（取消带标签的技能））。其余的在 Java 里，见[Java 中的技能与提示](../java/abilities.md)。
:::

## 哪一端运行什么

玩家身体上的 **Local Predicted**（本地预测）技能会运行两次：一次在玩家的游戏里，一次在服务端。两个分支节点可以区分这两次运行。

| 运行 | **Has Authority** | **Is Locally Controlled** |
| --- | --- | --- |
| 玩家的身体，在玩家的游戏里 | False | True |
| 玩家的身体，在服务端 | True | False |
| 没人操控的身体（生物），在服务端 | True | True |

| 要做的事 | 按什么分支 |
| --- | --- |
| 生成东西、排入分层移动、授予、移除效果：只有服务端能做的事 | **Has Authority** **True** |
| 改变玩家看到的东西：他的摄像机、他的屏幕 | **Is Locally Controlled** **True** |
| 玩家每按一次就做一次，不管在哪里被看到 | 不用分支：两次运行都做，并按预测键对上（蒙太奇、提示、消耗和冷却） |

**Has Authority** 问的是这次运行，而不是这一端：玩家的游戏里的运行永远不是权威端，即使服务端已经确认了它。脚本节点 **Switch Has Authority**（按权威端切换）问的才是这一端。

## 还有什么会结束技能

除了它自己的 **End Ability** 和 **Cancel Ability**：

| 什么 | 结束还是取消 |
| --- | --- |
| 另一个技能启动，而它的 **Cancel Abilities With Tag** 匹配 | 取消 |
| 效果的 **Cancel Abilities with Tags**（按标签取消技能）组件。内置的眩晕类效果会取消带 `ability.attack`、`.skill`、`.dodge`、`.block` 和 `.parry` 之下标签的技能，带 `ability.behavior.usable_while_cc` 的除外 | 取消 |
| **Owned Tag Present**（拥有标签期间）的触发器，而身体失去了它的标签 | 取消 |
| 死亡，且 **Ability System** 的 **Clear On Death**（死亡时清理技能和效果）开着；带 `ability.behavior.survives_death` 的技能除外 | 取消 |
| `/es ability cancel <targets> <ability>` | 取消 |
| 授予被收回：**Clear Ability**，或者技能集、授予它的效果被移除 | 结束 |
| 另一端的运行结束或取消，且 **Server Respects Remote Ability Cancellation**（服务端遵从远程技能取消）开着 | 结束服务端的运行 |
| 服务端拒绝玩家的预测 | 结束玩家的运行，并撤销它 |

**Set Can Be Canceled** 关着的技能，取消会绕过它。一次运行结束时，不管怎样结束：

| | |
| --- | --- |
| 它的任务 | 被取消，最后开始的最先取消。带 **Stop When Ability Ends**（技能结束时停止）的 **Play Montage And Wait**，如果蒙太奇还是这个技能的，就停掉它；如果是取消，它会走 **On Interrupted**（被打断时） |
| 它的标签和阻止 | **Activation Owned Tags**（激活时拥有的标签）被拿掉，**Block Abilities With Tag** 解除 |
| 它的提示 | 开着 **Remove On Ability End**（技能结束时移除）添加的提示会被移除 |
| **Event On End Ability** | 运行，带着 **Was Cancelled** |

## 坑

| 现象 | 原因 |
| --- | --- |
| 僵尸没受到伤害 | 用的是 **Effects** 文件夹的 **Apply Gameplay Effect To Entity**：改用 **Ability** 文件夹的 **Apply Gameplay Effect To Target** |
| 施放者伤到了自己 | **Apply Gameplay Effect To Target** 的目标数据里包括了施放者：用带 **No Self** 筛选的 **Filter Target Data** |
| 技能一直在运行 | 图表里有一条路径永远走不到 **End Ability**：蒙太奇的某个输出没连线，或者 **Branch**（分支）的 **False** 没接 |
| 联机时某件事发生了两次 | 它在两次运行里都执行了，又不会按预测键对上（生成东西、发消息）：把它放到 **Has Authority** 后面 |
| 只有 **Event Activate Ability From Event** 的技能一启动就结束 | 它是被按键或按名字启动的：加上 **Event Activate Ability** |
| **Return Node** 什么都没回答 | 它不在 **Should Ability Respond To Event** 或 **Can Activate Ability** 后面 |
