# 在脚本里应用效果

效果资产在被应用之前什么也不做。技能、技能集、攻击窗口，以及身体自己那几行受到伤害的设置，会替你应用效果；这一页讲怎么从图表里应用：在技能里用哪个节点、在其他脚本里用哪个，先构建规格，移除和读取效果，事件，哪些能作用到原版生物，以及 **Replication Mode**（复制模式）。

## 用哪个节点

**Add Node**（添加节点）里有两个文件夹放着应用节点。这张表值得记住：

<figure><img src="/assets/entitystudio/gameplay/apply-nodes.webp" alt="在 my_attack 的图表里用 Add Node 搜索 apply gameplay effect to，截了两次：五行结果，Apply Gameplay Effect To Target 标为 1，Apply Gameplay Effect To Entity 标为 2。上图选中第 1 行，旁边的面板显示 Ability，引脚里有 Target Data；下图选中第 2 行，面板显示 Effects，列出 Target Entity"><figcaption>在 <b>Add Node</b> 里搜索 <code>apply gameplay effect to</code>。选中一行，列表旁边面板的标题下面会写出它所在的文件夹。1（上图）<b>Apply Gameplay Effect To Target</b> 属于 <b>Ability</b> 文件夹，接受 <b>Target Data</b>；2（下图）<b>Apply Gameplay Effect To Entity</b> 属于 <b>Effects</b> 文件夹，接受一个 <b>Target Entity</b>。</figcaption></figure>

| 节点 | 文件夹 | 在哪里能用 | 谁接收 | 能作用到原版僵尸吗 |
| --- | --- | --- | --- | --- |
| **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果） | **Ability**（技能） | 只在技能图表里 | **Target Data**（目标数据）里的每个身体 | 能，在服务端 |
| **Apply Gameplay Effect To Entity**（对实体应用 Gameplay 效果） | **Effects**（效果） | 任何脚本 | 一个实体（**Target Entity**（目标实体）） | 不能：什么也不发生，日志说一次它没有技能系统 |
| **Apply Gameplay Effect To Targets**（对多个目标应用 Gameplay 效果） | **Effects** | 任何脚本 | 列表里的每个实体（**Targets**（目标列表）） | 能，在服务端 |
| **Apply Gameplay Effect To Owner**（对拥有者应用 Gameplay 效果） | **Ability** | 只在技能图表里 | 技能所在的身体 | |
| **Apply Gameplay Effect To Self**（对自身应用 Gameplay 效果） | **Effects** | 任何脚本 | 脚本自己的身体 | |

::: warning 在技能里，用 Ability 文件夹的节点
它们接受来自追踪或瞄准请求的目标数据，所以打中什么都能挂上；而且它们生成的每个规格都带着技能的 **Asset Tags**（资产标签），并经过技能的 **Edit Spec Values**（编辑规格值）。**Effects** 文件夹的 **Apply Gameplay Effect To Entity** 只接受一个实体，还会跳过所有没有技能系统的身体，而 Minecraft 里的身体大多是这样。见[瞄准](../targeting.md)。
:::

### 它们的引脚

| 节点 | 引脚（默认值） | 返回 |
| --- | --- | --- |
| **Apply Gameplay Effect To Target**（**Ability**） | **Target Data**、**Effect**（效果）、**Gameplay Effect Level**（Gameplay 效果等级，1）、**Stacks**（堆叠数，1） | 生效效果的句柄，每个接受了它、并且带技能系统的身体一个 |
| **Apply Gameplay Effect To Owner**（**Ability**） | **Effect**、**Gameplay Effect Level**（1）、**Stacks**（1） | 一个句柄 |
| **Apply Gameplay Effect To Self**（**Effects**） | **Effect**、**Level**（等级，1）、**Stacks**（1） | 一个句柄 |
| **Apply Gameplay Effect To Entity**（**Effects**） | **Effect**、**Target Entity**、**Level**（1）、**Stacks**（1） | 一个句柄 |
| **Apply Gameplay Effect To Targets**（**Effects**） | **Effect**、**Targets**、**Level**（1）、**Stacks**（1） | 有几个身体接受了它 |

| 返回的句柄 | 含义 |
| --- | --- |
| 大于 0 | 生效的效果，供以后移除或读取 |
| 0 | 应用成功的即时效果；身体上什么也没留下 |
| −1 | 没应用上：被某个要求、免疫或概率拒绝，或者这里不允许应用 |

**Stacks** 是一次应用值几层：一次三层的应用，只问一次堆叠规则，而不是三次应用。**Effects** 文件夹的节点，从调用它们的那个技能系统所在的身体应用：没连线时就是脚本自己的身体。要从另一个身体应用，把那个身体的 **Get Ability System Component**（获取技能系统组件）连进节点。

两个文件夹的应用节点都不会把施放者排除在外：包含施放者的目标列表或目标数据，也会应用到它身上。用 **Filter Target Data**（筛选目标数据，选 **No Self**，即「排除自身」）或者追踪自带的「忽略自身」选项把它去掉。

::: info 没连线的 Target Entity
不连线时，**Effects** 文件夹的 **Apply Gameplay Effect To Entity** 瞄准的是当前这次命中打中的身体：也就是 **On Hit**（命中时）入口响应的那个（见战斗章）。既没有命中、也没有目标时，什么也不应用，日志会说明。<!-- check: link the combat chapter's On Hit page once it exists -->
:::

## 先构建规格

规格是效果在被应用之前的一次应用：效果、它的等级、它的来源，以及你给它加的数和标签。效果要读参数，或者这次应用要带上资产本身没有的东西时，就先构建一个。

| 节点 | 文件夹 | 作用 |
| --- | --- | --- |
| **Make Outgoing Gameplay Effect Spec**（构建传出 Gameplay 效果规格） | **Ability** | 来自这个技能的规格：它的上下文写明技能和技能等级，带着技能的 **Asset Tags**，并且已经经过技能的 **Edit Spec Values**。引脚 **Effect**、**Level**（1） |
| **Make Outgoing Spec**（构建传出规格） | **Effects** | 来自调用它的那个身体的规格。引脚 **Effect**、**Level**（1）。效果不在库里时什么也没有 |
| **Set Effect Parameter**（设置效果参数） | **Effects** | **Spec**（规格）、**Data Tag**（数据标签）、**Magnitude**（数值）：效果在那个标签下读的一个数（[参数](./modifiers.md#参数)）。返回同一个规格 |
| **Set Effect Parameter By Name**（按名称设置效果参数） | **Effects** | 同上，但用普通名字，只有 Java 写的数值会读 |
| **Add Granted Tag**（添加授予标签）、**Add Granted Tags**（添加多个授予标签） | **Effects** | 这次应用在身上、且未被抑制期间，还会授予这些标签 |
| **Add Asset Tag**（添加资产标签）、**Add Asset Tags**（添加多个资产标签） | **Effects** | 这次应用还算作这些：`attack.heavy`，供查询、**Only When**（仅当）和公式读取 |
| **Get Granted Tags**（获取授予标签）、**Get Asset Tags**（获取资产标签） | **Effects** | 它授予什么、它是什么，包括资产里的和后加上的 |
| **Set Duration**（设置持续时间） | **Effects** | 这次应用持续多久，单位秒，不管资产怎么写。只有有持续时间的效果才有这个可设 |
| **Set Stack Count**（设置堆叠层数）、**Set Stack Count To Max**（设置堆叠层数为最大） | **Effects** | 这一次应用值几层；**To Max** 用的是 **Stack Limit**（堆叠上限），没有上限的效果什么也不做 |
| **Get Effect Context**（获取效果上下文） | **Effects** | 它从哪来。同一个文件夹的 **Effect Context …** 节点读它：**Effect Context Get Instigator Actor**（效果上下文获取发起者 Actor）、**… Get Effect Causer**、**… Get Source Object**、**… Get Ability**、**… Get Ability Level**、**… Has Hit Result**、**… Get Hit Result**、**… Has Origin**、**… Get Origin**、**… Get Actors** |
| **Apply Gameplay Effect Spec To Target**（对目标应用 Gameplay 效果规格） | **Ability** | **Effect Spec Handle**（效果规格句柄）、**Target Data**：应用到目标数据指明的每个身体上，各自一份 |
| **Apply Gameplay Effect Spec To Owner**（对拥有者应用 Gameplay 效果规格） | **Ability** | **Effect Spec Handle**：应用到技能的身体上 |
| **Apply Gameplay Effect Spec To Self**（对自身应用 Gameplay 效果规格） | **Effects** | **Spec**：应用到调用它的那个身体上 |
| **Apply Gameplay Effect Spec To Entity**（对实体应用 Gameplay 效果规格） | **Effects** | **Spec**、**Target Entity**：应用到一个带技能系统的实体上 |

构建节点是纯节点：没有执行引脚。**Set Effect Parameter** 和应用节点有。**Effects** 文件夹的规格节点（**Set Effect Parameter**，以及上面的添加、获取和设置节点）把规格引脚叫做 **Spec**；**Ability** 文件夹的两个规格应用节点把它叫做 **Effect Spec Handle**。完整的例子是[执行计算](./calculations.md#例子：攻击决定伤害)里 `my_attack` 传 `data.damage` 6。

### 在图表里用内置效果

大多数时候，规格里的效果是一个内置效果，再给上它的标准参数。在技能里：

| 你想要 | **Make Outgoing Gameplay Effect Spec** | 然后 | 用什么应用 |
| --- | --- | --- | --- |
| 8 点的一击 | `es:damage` | **Set Effect Parameter** `data.damage` 8 | **Apply Gameplay Effect Spec To Target** |
| 两秒眩晕 | `es:stun` | **Set Effect Parameter** `data.duration` 2 | **Apply Gameplay Effect Spec To Target** |
| 推得更狠 | `es:knockback` | **Set Effect Parameter** `data.knockback` 1.2 | **Apply Gameplay Effect Spec To Target** |
| 给自己治疗 6 | `es:healing` | **Set Effect Parameter** `data.healing` 6 | **Apply Gameplay Effect Spec To Owner** |
| 持有 `state.casting` 两秒 | `es:timed_state` | **Add Granted Tag** `state.casting`，然后 **Set Effect Parameter** `data.duration` 2 | **Apply Gameplay Effect Spec To Owner** |

每个规格只带自己的数：既造成伤害又眩晕的一击是两个规格，各有各的 **Set Effect Parameter**。`es:timed_state` 是唯一需要脚本的内置效果：其他地方指定效果的行（攻击窗口、**Cost**（消耗）、技能集的 **Effects**）只能给数，不能给标签。每个内置效果和它读什么：[内置效果与公式](../built-ins/effects.md)。

## 移除

所有移除都归服务端。在客户端上，这些节点什么也不做。

| 节点 | 引脚（默认值） | 撤掉 |
| --- | --- | --- |
| **Remove Active Gameplay Effect**（移除生效的 Gameplay 效果） | **Handle**（句柄）、**Stacks To Remove**（移除堆叠层数，−1） | 带这个句柄的效果。−1，或者等于它的层数：整个效果。更少的话只会降低层数，这不算移除：随移除而来的东西都不会触发 |
| **Remove Active Gameplay Effect By Source Effect**（按源效果移除生效的 Gameplay 效果） | **Gameplay Effect**（Gameplay 效果）、**Instigator Ability System Component**（发起者的技能系统组件）、**Stacks To Remove**（−1） | 那个资产的所有生效效果；连了发起者的话，只撤掉它应用的那些 |
| **Remove Active Effects With Tags**（移除带标签的生效效果） | **Tags**（标签） | 资产标签里有其中任何一个的每个效果 |
| **Remove Active Effects With Source Tags**（移除带来源标签的生效效果） | **Tags** | 这次应用带着其中任何一个的每个效果：它的资产标签、应用时加上的标签，以及应用方传下来的标签（技能自己的 **Asset Tags**） |
| **Remove Active Effects With Applied Tags**（移除带应用标签的生效效果） | **Tags** | 资产标签或授予标签里有其中任何一个的每个效果 |
| **Remove Active Effects With Granted Tags**（移除带授予标签的生效效果） | **Tags** | 和 **With Applied Tags** 一样 |
| **Remove Active Effects Matching Query**（移除匹配查询的生效效果） | **Query**（查询） | 资产标签匹配某个标签查询的每个效果：解除效果就是由它做成的 |

按标签和按查询的节点返回撤掉了几个效果；**Remove Active Gameplay Effect** 返回有没有这个效果。放在效果里的解除，是 **Remove Other Effects**（移除其他效果）组件（[效果组件](./components.md#移除其他效果)）。

按标准标签移除，而不是按效果名，这样移除对你的效果、内置效果和其他模组的效果都一样有效：

| 要结束 | 节点 | 标签 |
| --- | --- | --- |
| 所有减益（净化） | **Remove Active Effects With Tags** | `effect.debuff` |
| 所有增益（驱散） | **Remove Active Effects With Tags** | `effect.buff` |
| 所有冷却 | **Remove Active Effects With Tags** | `effect.cooldown` |
| 某一个技能的冷却 | **Remove Active Effects With Granted Tags** | 它的冷却标签，比如 `cooldown.my.dash` |
| 所有控制 | **Remove Active Effects With Granted Tags** | `state.cc` |

## 读取和修改生效的效果

| 节点 | 引脚 | 给出 |
| --- | --- | --- |
| **Get Active Effects**（获取生效效果） | **Query**（没连线：全部） | 查询匹配的每个生效效果的句柄，按挂上的先后顺序 |
| **Get Active Effects With All Tags**（获取带全部标签的生效效果） | **Tags** | 资产标签包含这里全部标签的每个效果的句柄 |
| **Make Gameplay Effect Query**（构建 Gameplay 效果查询） | **Owning Tag Query**（所属标签查询）、**Effect Tag Query**（效果标签查询）、**Source Spec Tag Query**（来源规格标签查询）、**Source Aggregate Tag Query**（来源汇总标签查询）、**Modifying Attribute**（修改的属性）、**Effect Source**（效果来源）、**Effect Definition**（效果定义） | 一个查询；设了的每个部分都必须匹配，没设的部分什么也不问（[效果查询](./components.md#效果查询)） |
| **Get Gameplay Effect Count**（获取 Gameplay 效果计数） | **Effect** | 身体带着那个效果的几层。和 0 比较就是「有没有」 |
| **Get Active Gameplay Effect Stack Count**（获取生效 Gameplay 效果的堆叠层数） | **Active Handle**（生效句柄） | 它的层数；没有则为 0 |
| **Get Active Gameplay Effect Stack Limit Count**（获取生效 Gameplay 效果的堆叠层数上限） | **Active Handle** | 它的 **Stack Limit** |
| **Get Active Gameplay Effect Remaining Duration**（获取生效 Gameplay 效果的剩余持续时间） | **Active Handle** | 剩余秒数；永不到期的为 −1；没有这个效果为 0 |
| **Get Active Gameplay Effect Total Duration**（获取生效 Gameplay 效果的总持续时间） | **Active Handle** | 一共持续多久；永不到期的为 −1 |
| **Get Active Gameplay Effect Start Time**（获取生效 Gameplay 效果的开始时间）、**… Expected End Time** | **Active Handle** | 以世界时间的秒数计；永不到期的，结束时间为 −1 |
| **Get Gameplay Effect Magnitude**（获取 Gameplay 效果的数值） | **Handle**、**Attribute**（属性） | 它作用于那个属性的第一个修饰器，一层值多少；没有则为 −1 |
| **Get Gameplay Effect From Active Effect Handle**（从生效效果句柄获取 Gameplay 效果） | **Active Handle** | 它是哪个效果资产 |
| **Get Active Gameplay Effect Debug String**（获取生效 Gameplay 效果的调试字符串） | **Active Handle** | 一行文字：效果、句柄、层数、等级、剩余时间 |
| **Get Gameplay Effect UI Data**（获取 Gameplay 效果 UI 数据） | **Effect** | 它的 **UI Data**（UI 数据）组件里的名字、说明和图标；没有则为空 |
| **Set Active Gameplay Effect Level**（设置生效 Gameplay 效果的等级） | **Active Handle**、**New Level**（新等级） | 按新等级重新计算它的修饰器；计时不动。只在服务端 |
| **Set Active Gameplay Effect Level Using Query**（按查询设置生效 Gameplay 效果的等级） | **Query**、**New Level** | 对每个匹配的都这样做。只在服务端 |
| **Update Active Effect Parameter**（更新生效效果的参数） | **Active Handle**、**Parameter**（参数）、**New Value**（新数值） | 改一个已经在身上的效果的某个参数；重新计算它的修饰器。只在服务端 |

客户端只知道服务端发给它的东西：见[复制模式](#复制模式)。句柄属于各自的副本：客户端预测的效果有它自己的句柄，服务端的那份到达后就没了。

读属性用 **Get Float Attribute**（获取浮点属性）和 **Get Float Attribute Base**（获取浮点属性基础值），也在 **Effects** 文件夹里：见[属性与属性集](../attributes.md#在脚本里)。

## 事件

脚本里 **Ability System**（技能系统）分类下的入口，每个都有一个可选的 **Asset Tag**（资产标签）过滤（效果的资产标签，或者它下面的某个标签）：

| 入口 | 何时运行 | 输出 | 在哪运行 |
| --- | --- | --- | --- |
| **On Gameplay Effect Applied To Self**（Gameplay 效果应用到自身时） | 有效果应用到这个身体上：即时效果、新的持续效果，或者新叠的一层。周期的一跳不算 | **Source**（来源）、**Effect**、**Spec**、**Active Handle** | 应用发生的地方：服务端，以及预测了它的客户端 |
| **On Gameplay Effect Applied To Target**（Gameplay 效果应用到目标时） | 这个身体的效果被应用到某个身体上，就在那个身体收到上面那个入口之后 | **Target**（目标）、**Effect**、**Spec**、**Active Handle** | 应用方的服务端副本，以及它进行预测的客户端 |
| **On Active Gameplay Effect Added**（生效的 Gameplay 效果添加时） | 持续效果的标签和修饰器开始起作用时：新的、未被抑制的效果，以及被抑制的效果每次恢复时。新叠一层不算 | **Effect**、**Spec**、**Active Handle** | 这个身体的每个副本 |
| **On Gameplay Effect Removed**（Gameplay 效果移除时） | 效果撤掉，它的标签和修饰器都没了之后 | **Effect**、**Active Handle**、**Removal Info**（移除信息） | 每个副本。**Removal Info** 说明是提前结束（解除、移除）还是到期；在客户端的副本上永远是「到期」 |
| **On Periodic Gameplay Effect Executed**（周期 Gameplay 效果执行时） | 这个身体上的周期效果跳了一次 | **Source**、**Effect**、**Spec**、**Active Handle** | 只在服务端 |
| **On Gameplay Effect Blocked By Immunity**（Gameplay 效果被免疫阻挡时） | 这个身体上的免疫挡掉了一个效果 | **Effect**、**Spec**、**Immunity Handle**（免疫句柄） | 应用发生的地方 |

脚本要等某一次应用、而不是听每一次时，用 **Wait Gameplay Effect Applied To Actor**（等待 Gameplay 效果应用到 Actor，在 **Ability Async**（技能异步）里）：它可以在任何身体上等，能按应用方、承受方和效果的标签过滤，也能在第一次之后停下。在技能里，效果相关的任务做同样的事：见[技能任务](../abilities/tasks.md#效果)。

## 从按键：不在客户端上

::: warning 在 Input Action 入口里应用，什么也不做
**Input Action**（输入动作）入口在玩家自己的客户端上运行，而客户端只在技能的预测里才应用效果。在那里用 **Apply Gameplay Effect To Self** 什么也不做；日志说一次（`… ran on a client outside a prediction window and did nothing: attributes are the server's`）。
:::

| 方式 | 怎么做 |
| --- | --- |
| 做成技能（最好） | 由按键的 **Input Tags**（输入标签）启动的技能，用 **Apply Gameplay Effect To Owner** 应用它，在玩家的客户端上立刻预测。见[授予与激活](../abilities/granting-and-activation.md) |
| 发到服务端 | **Input Action** → **Call Server RPC**（调用服务端 RPC），在那个 **Server RPC**（服务端 RPC）入口里用 **Apply Gameplay Effect To Self**。效果要晚一个来回才挂上 |

可能在两端都运行的脚本（**Tick**（每 tick）、**Begin Play**（开始运行））应该在应用之前，先按 **Has Authority**（是否权威端）分支。

## 在没有技能系统的身体上

原版的僵尸、牛，别的模组的 boss：它们都没有技能系统，可是 **Ability** 文件夹的应用节点、**Apply Gameplay Effect To Targets** 和攻击窗口照样能给它们挂上效果。ES 在服务端为这样的身体单独记录它身上的效果。

| | 有技能系统的身体 | 没有技能系统的身体 |
| --- | --- | --- |
| 即时效果 | 有 | 有 |
| 持续效果和周期效果 | 有 | 有：ES 替这个身体保存它们，让它们按时跳 |
| `es:damage`、`es:healing` | 真正的受伤或治疗 | 真正的受伤或治疗，你是攻击方：生物闪红，并转身冲你来 |
| 公式读的属性 | 身体自己的 | 它的生命值、最大生命值、护甲、护甲韧性、攻击伤害和击退抗性，每个 tick 从 Minecraft 读取 |
| 作用于护甲、护甲韧性、攻击力、击退抗性、速度、跳跃、最大生命值、攻击速度的持续修饰器 | 改变身体 | 也改变它：效果持续期间，Minecraft 自己的数值跟着变，所以被效果削了护甲的僵尸，挨剑时护甲就少了 |
| 持续的 `es:damage_taken` | 在护甲之后缩放每一击 | 一样 |
| 其他修饰器 | 改变身体 | 只记在 ES 的记录里 |
| 它授予的标签 | 在身体上，所有规则和脚本都看得到 | 在 ES 的记录里：它身上的 ES 效果看得到，`state.invulnerable` 拒绝打它的攻击，`state.super_armor` 挡住推它的力。除此之外谁也看不到 |
| **Knock Back Target**（击退目标）、**Knock Up Target**（击飞目标）、**Apply Vanilla Mob Effect**（应用原版状态效果）、**Remove Other Effects** | 有 | 有 |
| 阻止、取消或授予技能 | 有 | 没用：它没有技能 |
| 提示 | 播放 | 不播（[Gameplay 提示](../cues.md#从效果)） |
| 客户端看得到 | 按 **Replication Mode** 的设置 | 看不到 |
| 预测 | 能，在技能里 | 从不：由服务端那次运行来应用 |
| 存档 | 不存 | 不存 |
| 护甲、抗性提升和保护附魔对效果伤害的作用 | 减免它，一次 | 减免它，一次 |
| 扣掉它最后一点生命的效果 | 死亡 | 和被任何一击打死一样：掉落物、经验，击杀算给应用效果的一方 |

没穿预制体的玩家也是这样的身体：它的持续效果穿过传送门后还跟着它。生物穿过传送门后，身上的效果一个也不剩。控制效果（眩晕）能挂到原版生物上，但看不出任何作用：它们停的是 ES 的移动，而这样的身体不用 ES 的移动。见[内置效果与公式](../built-ins/effects.md)、[每一下伤害，同一条路](../vanilla-health-and-damage.md#每一下伤害，同一条路)和[原版生命值与伤害](../vanilla-health-and-damage.md)。

## 复制模式

**Ability System** 组件上的一行：身体的效果列表有多少会发到客户端。

| **Replication Mode** | 拥有者的客户端 | 其他每个客户端 | 用于 |
| --- | --- | --- | --- |
| **Full**（完整，默认） | 效果本身，并且自己算出它们的标签和修饰器 | 同上 | 客户端的脚本或 HUD 要读它效果的任何身体 |
| **Mixed**（混合） | 效果本身 | 只有效果给的标签 | 自己的 HUD 需要这份列表、而别人的不需要的玩家 |
| **Minimal**（最小） | 什么也没有 | 只有标签 | 没有玩家拥有的身体，比如 AI 生物：拥有者反正什么也收不到 |

两端都从预制体读这个模式；它从不发送。客户端上的 **Get Active Effects**、**Get Gameplay Effect Count** 和 **F3+E** 只看得到这个模式发来的东西。

## 不用图表测试

| 命令 | 作用 |
| --- | --- |
| `/es effect apply <targets> <effect> [level]` | 应用到每个带技能系统的目标上，由那个身体自己应用，用给定的等级（省略时为 1）。它不传任何参数，并会提示这一点 |
| `/es effect list <targets>` | 列出生效的效果和它们的句柄：`[3] my_poison: Active (Stack: 2)` |
| `/es effect remove <targets> <effect or handle>` | 数字移除那个句柄；文字移除 id 里包含它的每个效果，连同所有层 |

效果按名字查找：先找完全相同的名字，否则找包含你输入内容的最短 id。`/es effect apply @s my_poison` 能找到你在编辑器里做的资产，聊天栏用它的文件来称呼它：`applied 'file(./ldlib2/assets/ldlib2/resources/global/my_poison.es_effect.nbt)' to …`；`/es effect list` 和 `/es effect remove` 用短名字 `my_poison` 称呼它。输入 `poison`，而不是 `es:poison`：带冒号的名字要加引号，Tab 补全会替你加。没有技能系统的目标（僵尸）会显示 `has no ability system`。整个 `/es` 命令树都需要 2 级管理员权限。更多见[调试玩法框架](../debugging.md#命令)。
