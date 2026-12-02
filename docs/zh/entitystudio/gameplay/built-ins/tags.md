# 内置标签

ES 声明的 131 个标准标签，逐个列出：每个是什么意思、ES 自己拿它做什么、谁给它或发出它、谁读它，再加一个例子。只要其中某个说的正是你的意思，在你自己的技能、效果和脚本里就用这些名字。为什么要有标准、怎样给自己的标签起名、条件怎样用标签，见 [Gameplay 标签](../tags.md#标准)。

**Tags**（标签）页里没有它们的列表：从任意一个标签字段打开标签选择器。每个都显示成 `名字 [短名]`，右边是它的说明和 **Declared by es**（声明于 es）。

<figure><img src="/assets/entitystudio/gameplay/builtin-tag-tree.webp" alt="从一个填着 state.cc.stunned 的字段打开的 Gameplay Tags 选择器，state 下面全部展开：state.cc 和它的六个子标签 airborne、knocked_down、rooted、silenced、staggered、stunned；state.guard 和 blocking、broken、parry_window；state.regen_paused 和 mana、poise、stamina；以及 state 的其余标签。选中了 stunned，列表旁边是：state.cc.stunned [Stunned]、Cannot move or act.、Declared by es"><figcaption>从填着 <code>state.cc.stunned</code> 的 <b>Activation Blocked Tags</b>（激活阻止标签）打开的选择器，<code>state</code> 下的每个标签都展开了。</figcaption></figure>

## 怎么读这些表

每个标签都按选择器里的样子写：`state.cc.stunned` [眩晕]。**ES** 这一列说明框架本身和它有多大关系：

| ES 列 | 意思 |
| --- | --- |
| 只是名字 | ES 的代码从不读也不写它。它的意思就是这一页说的那样，因为标准这么规定：就拿它表示这个意思，不要挪作他用 |
| 加上 / 发出 | 框架自己把这个标签挂到身体上，或者自己发出这个事件 |
| 读取 | 身体持有它时，框架的行为会不一样 |
| 内置效果 | 只有内置效果给它或检查它。你自己的效果也可以这样做；意思相同时，也应该这样做 |

ES 自己给或自己发的标签，永远不该由你手动给：`state.dead`、`event.death`、`event.kill`、`event.poise.broken`、`ability.activate_fail.*`、`effect.damage.vanilla`、`effect.healing.vanilla`、各个 `mover.*` 标签。其余每一个都由你来挂，用它「谁给」那一列列出的方式。

## ES 自己读、写或发出的

框架自己的规则，集中在这里。这一页上其余的标签之所以有意义，是因为内置效果、你的资产和其他模组在用它们。

| 标签 | ES 拿它做什么 |
| --- | --- |
| `state.dead` | 身体死亡时由 **Ability System**（技能系统）加上。持有它的身体只能启动标了 `ability.death` 的技能 |
| `state.dying` | 死亡时读取：持有它的死亡身体留在世界里，最多 30 秒，直到这个标签消失 |
| `event.death`、`event.kill` | `event.death` 发给有 **Ability System** 的死亡身体；`event.kill` 发给它的击杀者（如果击杀者也有），不管杀的是什么 |
| `state.invulnerable` | 每次命中时读取：拒绝，虚空和 `/kill` 除外。效果的击退和击飞也被拒绝 |
| `state.super_armor` | 由内置控制、**Knock Back Target**（击退目标）和 **Knock Up Target**（击飞目标）读取，也由身体的击退抗性读取：持有期间击退抗性保持满值 |
| `state.movement_stopped` | 由 **Character Movement**（角色移动）读取：身体自己的移动输入被拦住 |
| `state.ability_input_blocked` | 由 **Ability System** 读取：按键不会启动任何技能 |
| `state.poise_broken`、`event.poise.broken` | `es:poise` 降到 0 时，**Ability System** 挂上它的 **Poise Break Effect**（破韧效果），没另选就是 `es:poise_broken`，由它给这个标签；并发出这个事件 |
| `ability.death` | 死亡身体仍会启动的唯一一类技能 |
| `ability.behavior.survives_death` | 死亡时 **Clear On Death**（死亡时清理技能和效果）清理身体，不会取消它 |
| `ability.activate_fail.*` | 连同原因一起交给监听激活被拒的 Java 代码 |
| `effect.damage.vanilla`、`effect.healing.vanilla` | 受伤或治疗不是来自 ES 时，加到 **Incoming Damage Effect**（受到伤害效果）或 **Incoming Healing Effect**（受到治疗效果）的那一次应用上，不管那一行指定的是哪个效果 |
| `effect.remove_on_death` | 持有它的效果在死亡时移除，不管死亡保留了别的什么 |
| `input.confirm`、`input.cancel` | 有目标 Actor 在等待时，按下就确认或取消它（[瞄准](../targeting.md)） |
| `data.duration` | 技能的 **Cooldown Seconds**（冷却秒数）放在它下面传进来 |
| `data.damage`、`data.healing` | 每一击（效果的、脚本的、Minecraft 的）或 Minecraft 的每次治疗，放在它下面传进 **Incoming Damage Effect** 或 **Incoming Healing Effect** |
| `team.friendly`、`team.monsters`、`team.neutral` | 在 Java 的阵营表里，三个阵营彼此的关系 |
| `mover.*` | 移动自己的标签，映射到 **Ability System** 里，好让技能和效果的条件能读到 |

死亡、原版的一击和 **Clear On Death** 见[原版生命值与伤害](../vanilla-health-and-damage.md)；内置效果见[内置效果与公式](./effects.md)。

## 根

每个根说的是一类东西；根本身很少挂到什么东西上：用它下面的标签。

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `ability` [技能分类] | 技能「是什么」；取消、阻止、打断的规则按它匹配 | 只是名字 | 技能的 **Asset Tags**（资产标签） | 技能的 **Cancel Abilities With Tag**（取消带标签的技能）和 **Block Abilities With Tag**（阻止带标签的技能），效果里同样的几行，**Interruptible Window**（可被打断窗口）的 **Interruptible By**（可被谁打断） | 火球的 **Asset Tags** 里有 `ability.skill` |
| `state` [状态] | 身体「现在处于什么状态」；由效果、窗口或技能持有 | 只是名字 | 效果、**Tag Window**（标签窗口）、技能的 **Activation Owned Tags**（激活时拥有的标签） | 技能和效果的条件、脚本 | 「受控时不能用」就是 **Activation Blocked Tags** 填 `state.cc` |
| `cooldown` [冷却] | 持有冷却 tag 期间，技能处于冷却中 | 读取：冷却标签被持有的技能不会开始 | 冷却效果，在它持续期间 | 冷却检查、**Get Cooldown Time Remaining**（获取冷却剩余时间） | 火球的 **Cooldown Tags**（冷却标签）：`cooldown.my.fireball` |
| `event` [事件] | 「发生了什么」；发给技能系统一次，可以触发技能，不会挂在身上 | 只是名字 | ES、攻击窗口、**Send Gameplay Event To Actor**（向 Actor 发送 Gameplay 事件） | **Ability Triggers**（技能触发器）、连招图的接法、**Wait Gameplay Event**（等待 Gameplay 事件） | 受击反应由 `event.hit.taken` 触发 |
| `input` [输入] | 「按了什么键」，不是「发生了什么」 | 读取：输入动作按下时，把它的标签告诉 **Ability System** | 输入动作的 **Input Tags**（输入 Tags）；脚本里的 **Press Input Tag**（按下输入 Tag） | 授予行的 **Input Tags**、连招图的接法 | 攻击连招的授予列出 `input.attack` |
| `effect` [效果分类] | 效果「是什么」；免疫、移除、叠加按它查 | 只是名字 | 效果的 **Tags This Effect Has (Asset Tags)**（此效果拥有的标签（资产标签）） | **Immunity to Other Effects**（免疫其他效果）、**Remove Other Effects**（移除其他效果）、**Remove Active Effects With Tags**（移除带标签的生效效果） | 你的冰冻带着 `effect.debuff`，所以净化能移除它 |
| `data` [数值名] | 参数的名字——参数就是应用效果的一方传进效果里的数值 | 部分会读：见[参数标签](#参数标签) | 攻击窗口、连招招式、消耗和技能集的 **Parameters**（参数）行；脚本里的 **Set Effect Parameter**（设置效果参数） | 效果里设为来自参数的数值 | `es:damage` 带 `data.damage` 8 |
| `cue` [表现] | 表现（声音、特效、震屏），按 tag 播放 | 读取：提示按它们的标签播放 | 效果、技能、蒙太奇、脚本 | Gameplay 提示资产 | [Gameplay 提示](../cues.md) |
| `team` [阵营] | 一个阵营 | 读取：各阵营彼此怎么看待 | **Set Team**（设置队伍）、**AI Controller**（AI控制器）的 **Team**（队伍） | AI 感知，「敌对还是友好」的判断 | 一个在 `team.monsters` 上的 boss |
| `mover` [移动状态] | 移动系统报告的身体状态 | 加上 | 移动系统，按它的模式和姿态 | 移动本身、**Body Shape**（身体形状）；技能和效果的条件、触发器 | 见[移动标签](#移动标签) |

## 状态标签

身体现在是什么状态。有东西持有它时就在，按次数计，最后一个持有者放手时消失。

### 生与死

| 标签 | 意思 | ES | 谁给或发出 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.dead` [死亡] | 血量归零，从死的那一刻起持有 | 加上：死亡时在服务端加上，同步给所有人。读取：身体只能启动标了 `ability.death` 的技能；其他的以 `ability.activate_fail.is_dead` 被拒绝 | **Ability System** | 激活检查、你的 AI 的条件 | 目标持有 `state.dead` 时，AI 换一个目标 |
| `state.dying` [死亡中] | 死了、还在播死亡过程；持有期间尸体不消失 | 读取：持有它的死亡身体留在世界里，在 Minecraft 一秒的倒地之后最多再留 30 秒 | 你：通常是死亡技能的 **Activation Owned Tags** | 死亡身体的移除 | 死亡技能在播放 3 秒倒地动画时拥有 `state.dying`；技能结束，身体才消失 |
| `event.death` [死亡] | 这具身体死了；发起者 = 击杀者，数值 = 致命一击 | 发出：在服务端发给有 **Ability System** 的死亡身体，在 **Clear On Death** 和 `state.dead` 之后 | **Ability System** | 死亡技能的 **Ability Triggers** | 死亡技能：**Asset Tags** 填 `ability.death`，由 `event.death` 触发 |
| `event.kill` [击杀] | 这具身体杀死了谁；目标 = 死者，数值 = 致命一击 | 发出：击杀者有 **Ability System** 时，在服务端发给它。杀死一只原版僵尸会给击杀者发 `event.kill`；僵尸没有 **Ability System**，收不到 `event.death` | **Ability System** | 被动技能的 **Ability Triggers** | 击杀回血：由 `event.kill` 触发的技能应用 `es:healing`，`data.healing` 4 |

由这两个事件触发的死亡技能必须在服务端运行：选 **Server Initiated**（服务端发起）或 **Server Only**（仅服务端），见[触发器](../abilities/granting-and-activation.md#触发器)。

### 正在做事

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.acting` [动作中] | 正在做一个招式或技能 | 只是名字 | 技能的 **Activation Owned Tags** | 输入脚本、等招式结束的 AI | 每个攻击和技能都拥有 `state.acting`；AI 等它消失再出下一招 |
| `state.committed` [不可取消] | 处在招式不可取消的那一段。它是父级：各套招式自己的段挂在它下面（`state.committed.mymod.slash`） | 只是名字 | 连招招式的 **Committed Tags**（出手段标签）（[连招](../combos/index.md)）、**Tag Window** | 等招式过去的技能 | 闪避的 **Activation Blocked Tags** 里有 `state.committed`：挥砍的出手段里闪不出去 |
| `state.casting` [施法中] | 起手或吟唱中 | 只是名字 | 技能的 **Activation Owned Tags**；`es:timed_state` 配合 **Add Granted Tag**（添加授予标签）给一段固定时间 | 技能条件 | 火球在起手期间拥有 `state.casting`；被它阻止的冲刺打断不了施法 |
| `state.charging` [蓄力中] | 按住蓄力中 | 只是名字 | 覆盖蓄力的 **Tag Window** | 连招接法、技能条件 | 重击的蓄力循环持有 `state.charging`；某条连招接法要求它 |
| `state.aiming` [瞄准中] | 瞄准中 | 只是名字 | 瞄准技能的 **Activation Owned Tags**、移动修饰器的 **Gameplay Tags**（Gameplay 标签） | 动画、移动、条件 | 拉弓时拥有 `state.aiming`；持有期间动画蓝图播放瞄准姿势 |

### 防御

ES 没有自带格挡或弹反：这些是你自己的格挡、弹反该持有的名字。

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.guard` [防御] | 任何防御状态（父级） | 只是名字 | 它的子标签 | 一次问清「它到底在不在防御」 | |
| `state.guard.blocking` [格挡中] | 举着格挡 | 只是名字 | 格挡技能的 **Activation Owned Tags** | 你的受击脚本、体力暂停、HUD | 格挡技能拥有 `state.guard.blocking`；承受攻击的脚本看到它就格挡 |
| `state.guard.parry_window` [弹反窗口] | 此刻挨打会被弹反 | 只是名字 | 格挡开头、或弹反蒙太奇上的 **Tag Window** | 你的受击脚本 | 格挡开头一个 0.2 秒的 **Tag Window** |
| `state.guard.broken` [破防] | 格挡被打破，一段时间内不能再挡 | 内置效果：`es:guard_broken` 给它，并在持续期间（没给 `data.duration` 时 1.5 秒）阻止并取消 `ability.block` 和 `ability.parry` 之下的技能 | `es:guard_broken` | 格挡技能的条件 | 重击破防：攻击窗口效果 `es:guard_broken`，`data.duration` 2 |

### 控制

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.cc` [受控] | 任何受控状态（父级）；问它就能覆盖所有种类，包括 mod 自己加的 | 内置效果：`es:cc_immune` 拒绝任何授予它下面标签的效果 | 内置控制给的标签都在它下面；你的也该如此 | **Activation Blocked Tags**、免疫 | 解控技的 **Activation Required Tags**（激活所需标签）：`state.cc` |
| `state.cc.stunned` [眩晕] | 不能动，也不能放技能 | 内置效果：`es:stun` 把它和 `state.movement_stopped` 一起给，并阻止和取消攻击、技能、闪避、格挡和弹反（没给 `data.duration` 时 1 秒） | `es:stun` | 条件、AI | 攻击窗口效果 `es:stun`，`data.duration` 1.5 |
| `state.cc.staggered` [硬直] | 挨打后的硬直 | 内置效果：`es:stagger`，和眩晕一样，但 0.5 秒 | `es:stagger`；受击反应技能的 **Activation Owned Tags** | 条件 | 受击反应在播放受击动作期间拥有 `state.cc.staggered` |
| `state.cc.knocked_down` [击倒] | 被击倒在地 | 内置效果：`es:knockdown`，和眩晕一样，但 1.5 秒 | `es:knockdown` | 条件、AI | AI 等 `state.cc.knocked_down` 过去再靠近 |
| `state.cc.airborne` [浮空] | 被打到空中，可以被追打 | 内置效果：`es:knockup` 把身体往上抛 `data.knockup` 格，并在整个飞行期间正好持有它；被 `state.invulnerable` 拒绝 | `es:knockup` | 追打的攻击、被抛起身体自己的条件 | 浮空追打技能问目标 **Has Matching Gameplay Tag**（是否有匹配的 Gameplay 标签）`state.cc.airborne`。连招接法的 **Required Tags**（需要的标签）是攻击者自己的，不是目标的：用它们问不了目标 |
| `state.cc.rooted` [定身] | 不能移动，能放技能 | 内置效果：`es:root` 把它和 `state.movement_stopped` 一起给，什么都不阻止（没给 `data.duration` 时 2 秒） | `es:root` | 移动、条件 | |
| `state.cc.silenced` [沉默] | 不能放技能，能移动和普攻 | 内置效果：`es:silence` 只阻止并取消 `ability.skill` 之下的技能（没给 `data.duration` 时 3 秒） | `es:silence` | 条件 | |
| `state.movement_stopped` [禁止移动] | 自己不能走、不能跳；推力、击飞和重力照样起作用 | 读取：持有期间，身体自己的移动输入（走、跳、蹲、寻路）被拦住。只对带 ES 移动的身体有效：原版生物、或按 **Skin**（皮肤）穿着的预制体照样能动 | 眩晕、硬直、击倒、击飞和定身；你的也可以 | **Character Movement** | 大招的 **Activation Owned Tags**：施法者在大招播放时站着不动 |
| `state.ability_input_blocked` [禁止技能输入] | 按键放不出技能（过场、对话时） | 读取：按键（输入标签和输入 id）既不启动也不告知任何技能；松开照常传递；由事件和脚本启动的技能照样启动 | 你：一个效果，或在服务端用 **Add Loose Gameplay Tag**（添加松散 Gameplay 标签）并打开 **Should Replicate**（是否复制） | **Ability System** | 从对话开始到结束一直持有它 |

### 防护

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.super_armor` [霸体] | 照样掉血，但内置的控制都挂不上，攻击也推不动它 | 内置效果：六种控制和 `es:knockback` 挂不到持有它的身体上；**Knock Back Target** 和 **Knock Up Target** 让它留在原地，效果的其余部分照常生效。读取：它的击退抗性保持满值，所以生物或玩家的攻击、箭、冲击弓、脚本的 **Apply Damage**（应用伤害）或 **Knock Back**（击退）都推不动它；爆炸照样能推。韧性照样被削 | `es:super_armor`、**Tag Window** | 控制和 `es:knockback` 生效时、击退和击飞组件、击退抗性 | 在重击的出手段上放一个 `state.super_armor` 的 **Tag Window**：这一招不会被打断 |
| `state.cc_immune` [免控] | 身上有它时，内置的控制都挂不上 | 内置效果：不管这个标签是谁挂上的，每种内置控制都拒绝持有它的身体。`es:cc_immune` 还会拒绝其他任何授予 `state.cc` 之下标签的效果 | `es:cc_immune`、你自己的效果、松散标签 | 控制，在生效时 | 起身后一秒免控：应用 `es:cc_immune`，`data.duration` 1 |
| `state.invulnerable` [无敌] | 持有期间不受伤害，也不会被击退或击飞 | 读取：每次命中都被拒绝，虚空和 `/kill` 除外；效果的击退和击飞被拒绝。控制照样能挂上 | `es:invulnerable`、**Tag Window**、你自己的效果 | 命中、推、抛；`es:poise_damage` | 闪避的无敌帧：闪避蒙太奇上一个 `state.invulnerable` 的 **Tag Window** |

::: info 霸体只管内置的东西
你自己的控制、力或移动（冰冻效果、脚本的弹射、排入的移动）不会自己去查 `state.super_armor`：给它加上这个检查。霸体到来时已经在身上的控制会留着。
:::

### 韧性与回复

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.poise_broken` [破韧] | 韧性被削到 0。只是一个状态：不锁移动，也不打断技能 | 加上：`es:poise` 降到 0 时，ES 挂上 **Ability System** 的 **Poise Break Effect**（没另选就是 `es:poise_broken`，3 秒），由它给这个标签；它结束时韧性回满。挂不上的破韧（被拒绝，或已经被别的东西破韧）会立刻回满韧性，什么也不发 | ES，通过 **Poise Break Effect** | `es:poise_damage`（破韧期间不削）、`es:poise_regen`（暂停）、你的破韧技能、AI、伤害加成 | 终结技只能对持有 `state.poise_broken` 的目标开始 |
| `state.regen_paused` [暂停回复] | 数值刚被消耗或削掉，等一会儿才开始回（父级） | 只是名字 | 它的子标签 | 内置回复，通过子标签 | |
| `state.regen_paused.poise` [韧性暂停回复] | 韧性等一会儿才开始回 | 内置效果：由 `es:poise_regen_pause` 持有 `es:poise_regen_delay` 秒；期间 `es:poise_regen` 什么也不加 | `es:poise_damage` 会挂上这个暂停 | `es:poise_regen` | |
| `state.regen_paused.stamina` [体力暂停回复] | 体力等一会儿才开始回 | 内置效果：由 `es:stamina_regen_pause` 持有 `es:stamina_regen_delay` 秒；期间 `es:stamina_regen` 什么也不加 | `es:stamina_cost`；你自己花体力的效果，在它的 **Apply Additional Effects**（应用附加效果）里加 `es:stamina_regen_pause` | `es:stamina_regen` | 耗体力的疾跑把 `es:stamina_regen_pause` 作为后续效果挂上 |
| `state.regen_paused.mana` [法力暂停回复] | 法力等一会儿才开始回 | 内置效果：由 `es:mana_regen_pause` 持有 `es:mana_regen_delay` 秒 | `es:mana_cost` | `es:mana_regen` | |

韧性、体力、法力属性集和它们的回复，见[属性与属性集](../attributes.md)和[内置效果与公式](./effects.md)。

### 异常状态

| 标签 | 意思 | ES | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `state.burning` [燃烧] | 着火 | 内置效果：由 `es:burning` 给 | `es:burning` | 效果条件、计算 | 对燃烧的目标伤害翻倍：一行伤害带 **Only When**（仅当）→ **Target Has**（目标拥有）`state.burning` |
| `state.poisoned` [中毒] | 中毒 | 内置效果：由 `es:poison` 给 | `es:poison`、`my_poison` | 净化技能、条件 | 解毒技能要求 `state.poisoned` |
| `state.frozen` [冰冻] | 冰冻 | 只是名字：没有内置效果给它 | 你自己的冰冻效果 | | 你的冰冻授予 `state.frozen`，并带着 `effect.debuff` |

## 技能标签

技能是什么，填在它的 **Asset Tags** 里。给每个技能都标上它是什么：内置控制按这些标签挡住技能，一个都没有的技能不会被挡住。

| 标签 | 意思 | ES | 谁读 | 例子 |
| --- | --- | --- | --- | --- |
| `ability.attack` [攻击] | 普通攻击（连段） | 内置效果：被 `es:stun`、`es:stagger`、`es:knockdown`、`es:knockup` 阻止并取消 | 取消和阻止的行、可被打断窗口 | `my_attack` 和 `my_combo` 的 **Asset Tags** |
| `ability.attack.heavy` [重攻击] | 重攻击 | 和 `ability.attack` 一样，因为在它之下 | 同上 | |
| `ability.skill` [技能] | 有冷却或消耗的招式 | 和 `ability.attack` 一样，另外还被 `es:silence` 阻止并取消 | 同上 | 火球 |
| `ability.skill.ultimate` [大招] | 大招 | 和 `ability.skill` 一样 | 同上 | |
| `ability.dodge` [闪避] | 闪避 | 和 `ability.attack` 一样 | 同上 | `my_dodge` 的 **Asset Tags** |
| `ability.block` [格挡] | 格挡 | 和 `ability.attack` 一样，另外还被 `es:guard_broken` 阻止并取消 | 同上 | |
| `ability.parry` [弹反] | 主动弹反 | 和 `ability.block` 一样 | 同上 | |
| `ability.reaction` [反应] | 挨打后的各种反应（父级）；可以一次取消或阻止全部 | 只是名字：内置控制不管反应 | 取消和阻止的行 | 重击的 **Block Abilities With Tag** 填 `ability.reaction`：挥砍期间不播受击 |
| `ability.reaction.hit` [受击反应] | 被打中后的反应（受击、击退） | 只是名字 | 同上 | 由 `event.hit.taken` 触发的受击动作 |
| `ability.reaction.blocked` [格挡反应] | 挡住一击后的反应 | 只是名字 | 同上 | 由 `event.guard.blocked` 触发 |
| `ability.reaction.parry` [弹反后动作] | 弹反成功后的动作 | 只是名字 | 同上 | 由 `event.guard.parried` 触发 |
| `ability.death` [死亡技能] | 死亡时播放的技能 | 读取：死亡身体仍会启动的唯一一类 | 激活检查 | **Asset Tags** 填 `ability.death`，**Ability Triggers** 填 `event.death` |

### 行为

规则怎么对待一个技能。它和「是什么」并存，从不代替它：解控技仍然是 `ability.skill`，再加一个行为。

| 标签 | 意思 | ES | 谁读 | 例子 |
| --- | --- | --- | --- | --- |
| `ability.behavior` [行为标记] | 父级 | 只是名字 | | |
| `ability.behavior.usable_while_cc` [受控时可用] | 控制效果既不阻止它，也不打断它 | 内置效果：每种内置控制（包括沉默）都把它列在 **Except**（除外）里。`es:guard_broken` 没有 | **Block Abilities with Tags**（按标签阻止技能）和 **Cancel Abilities with Tags**（按标签取消技能）的 **Except** 行 | 解控技：**Asset Tags** 填 `ability.skill` 和 `ability.behavior.usable_while_cc` |
| `ability.behavior.survives_death` [死亡时保留] | 死亡清理其它技能时不取消它 | 读取：打开 **Clear On Death** 时，死亡会取消所有正在运行的技能，只有这些除外 | 死亡 | 身体倒下时继续播放的遗言 |

### 激活失败

技能为什么没开始。ES 把原因交给监听激活被拒的 Java 代码（[Java 中的技能与提示](../java/abilities.md)）；图表永远看不到它们。在游戏里，调试器用文字显示原因（[调试玩法框架](../debugging.md#_4-技能)）。每个都由 ES 填写；Java 可以改每种原因用哪个标签。

| 标签 | 意思 | 例子 |
| --- | --- | --- |
| `ability.activate_fail` [激活失败] | 父级 | |
| `ability.activate_fail.can_activate` [技能自己拒绝] | 技能自己的 **Can Activate Ability**（技能能否激活）说不行 | |
| `ability.activate_fail.cooldown` [冷却中] | 冷却中 | 在技能图标上闪一下「冷却中」 |
| `ability.activate_fail.cost` [消耗不足] | 付不起消耗 | 播放一个「体力不足」的音效 |
| `ability.activate_fail.networking` [不在这一端] | 这个技能在另一端运行，这里不能启动 | |
| `ability.activate_fail.tags_blocked` [被 tag 阻止] | 被某个 tag 挡住，比如眩晕 | |
| `ability.activate_fail.tags_missing` [缺少 tag] | 缺少需要的 tag | |
| `ability.activate_fail.interrupt_window` [不在可打断窗口] | 它要打断的动作现在不在可打断窗口里（[连招](../combos/index.md)） | |
| `ability.activate_fail.is_dead` [已死亡] | 身体已经死了，而这不是死亡技能 | |

## 事件标签

发给身体一次；从不被持有。由事件触发的技能在收到它时开始（[触发器](../abilities/granting-and-activation.md#触发器)）；**Wait Gameplay Event** 等待一个事件。`event.death` 和 `event.kill` 在[生与死](#生与死)里。

| 标签 | 意思 | ES | 谁发出 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `event.hit.taken` [被打中] | 这具身体挨了一击（没挡住） | 只是名字 | **Event To Target**（发给目标的事件）填了它的攻击窗口，每次命中时 | 受击反应的 **Ability Triggers** | **Event To Target** 填 `event.hit.taken`；受击动作由它触发 |
| `event.hit.landed` [打中了] | 这具身体打中了别人 | 只是名字 | **Event To Attacker**（发给攻击者的事件）填了它的攻击窗口 | 被动技能、连击计数 | 「命中回体力」：由 `event.hit.landed` 触发的被动技能 |
| `event.guard.blocked` [挡住了] | 这具身体挡住了一击 | 只是名字 | 你的格挡，用 **Send Gameplay Event To Actor** | 格挡反应 | |
| `event.guard.parried` [弹反了] | 这具身体弹反了一击 | 只是名字 | 你的格挡 | 弹反后动作 | |
| `event.guard.broken` [被破防] | 这具身体被破防了 | 只是名字 | 你的格挡 | 破防反应 | |
| `event.attack.blocked` [攻击被挡] | 自己的攻击被挡住了（发给攻击方） | 只是名字 | 你的格挡 | 攻击方的弹刀 | |
| `event.attack.parried` [攻击被弹反] | 自己的攻击被弹反了（发给攻击方） | 只是名字 | 你的格挡 | 攻击方的硬直 | 由 `event.attack.parried` 触发的弹刀技能播放弹刀动作，并对自己应用 `es:stagger` |
| `event.poise.broken` [破韧] | 韧性耗尽。发起者：打破它的那一方 | 发出：在 `es:poise` 降到 0 的那一刻，于服务端发出 | **Ability System** | 破韧技能：硬直、终结技的空档 | 由 `event.poise.broken` 触发的技能播放一段长硬直 |
| `event.ai` [AI 感知] | AI 感知到的东西（父级） | 只是名字 | 你的感知脚本 | 状态树过渡 | |
| `event.ai.seen` [看见] | AI 看见了它在找的东西 | 只是名字 | 你的感知脚本 | 状态树过渡 | |
| `event.ai.heard` [听见] | AI 听见了它在听的东西 | 只是名字 | 你的感知脚本 | 状态树过渡 | |
| `event.ai.lost` [丢失目标] | AI 跟丢了它在追的东西 | 只是名字 | 你的感知脚本 | 状态树过渡 | |

::: info 等你来发的名字
ES 从不发 `event.guard.*`、`event.attack.*` 或 `event.ai.*` 事件，`event.hit.*` 也只在攻击窗口要求时才发。用 **Send Gameplay Event To Actor** 自己发，就用这些名字，这样任何人做的任何反应都能由它们触发。
:::

## 输入标签

按了什么。输入动作按下时，把它带的标签告诉玩家所操控的身体，授予时填了完全相同标签的技能就会开始（[授予与激活](../abilities/granting-and-activation.md#输入标签)）。AI 或脚本用 **Press Input Tag** 按下一个。

| 标签 | 意思 | 由谁带着 | ES | 例子 |
| --- | --- | --- | --- | --- |
| `input.attack` [攻击键] | 攻击键 | `es_attack` | 读取，和每个输入标签一样 | 攻击连招的授予列出 `input.attack` |
| `input.attack.heavy` [重攻击键] | 重攻击键 | `es_attack_heavy` | 同上 | 监听 `input.attack` 的授予不会因它开始：输入标签要完全匹配 |
| `input.skill` [技能键] | 技能键；有多个技能键的游戏在它下面自己起名 | `es_skill` | 同上 | 四个技能键：`input.skill.1` … `input.skill.4` |
| `input.dodge` [闪避键] | 闪避键 | `es_dodge` | 同上 | `my_dodge` 的授予列出 `input.dodge` |
| `input.block` [格挡键] | 格挡键 | `es_block` | 同上；松开时，正在运行的格挡会被告知，**Wait Input Release**（等待输入松开）能听到 | 按住格挡：授予列出 `input.block`，技能在 **Wait Input Release** 之后结束 |
| `input.interact` [交互键] | 交互键 | `es_interact` | 同上 | |
| `input.confirm` [确认] | 确认（目标、选项） | `es_confirm` | 读取：有目标 Actor 在等待时，按下就确认它，不启动别的。其他时候是普通的输入标签 | 用绑到 **Confirm**（确认）的键放下一个地面目标 |
| `input.cancel` [取消] | 取消（目标、选项） | `es_cancel` | 读取：同上，换成取消 | |

这些动作都没有绑键（[战斗输入动作](./index.md#战斗输入动作)）。身体持有 `state.ability_input_blocked` 时，没有按键能到达技能。

## 参数标签

数传进效果时放在哪个名字下。每个读参数的内置效果都有一个默认值，用于没人传的时候。给参数的地方：攻击窗口里效果的 **Parameters** 行、连招招式的 **Cost**（消耗）和 **Start Effects**（开始时效果）、技能的 **Cost** 和 **Additional Costs**（额外消耗）、技能集的 **Effects**（效果）；脚本里的 **Set Effect Parameter**。

| 标签 | 意思 | 谁读（没给时） | 例子 |
| --- | --- | --- | --- |
| `data.damage` [伤害] | 伤害数值 | `es:damage` 的公式（攻击方的 `es:attack_power`）；`es:burning` 和 `es:poison`，生效时和之后每秒（1）；**Vanilla Armour Formula**（原版护甲公式）和 **Vanilla Damage Pass-Through**（原版受伤转入）。有 **Ability System** 的身体受到的每一击（效果的、脚本的、Minecraft 的）都放在它下面传进 **Incoming Damage Effect** | 攻击窗口：`es:damage`，`data.damage` 8 |
| `data.healing` [治疗] | 治疗数值 | `es:healing`（什么也不治疗）；**Vanilla Healing Pass-Through**（原版治疗转入）。Minecraft 的治疗放在它下面传进 **Incoming Healing Effect** | 治疗：`es:healing`，`data.healing` 6 |
| `data.knockup` [击飞高度] | 一击把对方打飞多高，单位格 | `es:knockup`（1.5），它也用这个数算出浮空时间 | 挑飞：`es:knockup`，`data.knockup` 3 |
| `data.knockback` [击退距离] | 一击把对方推开多远，用 Minecraft 的击退单位——原版近战是 0.4 | `es:knockback`（0.4） | 重击：`es:knockback`，`data.knockback` 1.2 |
| `data.cost` [消耗量] | 消耗多少 | `es:stamina_cost`、`es:mana_cost`（什么也不扣，日志提示一次）；你自己的消耗效果 | 火球：**Cost** 选 `es:mana_cost`，`data.cost` 30 |
| `data.duration` [时长] | 持续多久，单位秒 | 每个有固定时长的内置效果：`es:cooldown`（1）、`es:timed_state`（1）、`es:stun`（1）、`es:stagger`（0.5）、`es:knockdown`（1.5）、`es:root`（2）、`es:silence`（3）、`es:burning`（4）、`es:poison`（6）、`es:invulnerable`（1）、`es:super_armor`（1）、`es:cc_immune`（2）、`es:guard_broken`（1.5）、`es:poise_broken`（3）。技能的 **Cooldown Seconds** 放在它下面传进来 | 两秒眩晕：`es:stun`，`data.duration` 2 |
| `data.poise_damage` [削韧量] | 一击削掉多少韧性 | `es:poise_damage`（10）。对持有 `state.invulnerable` 的身体不削；对霸体照削。没有 `es:poise` 的身体没有韧性可削 | 攻击窗口：`es:poise_damage`，`data.poise_damage` 25 |

每个参数只给它自己的效果：一击带 `es:damage`（`data.damage` 6）和 `es:poison`（`data.damage` 1），就给一个传 6、另一个传 1。参数怎么工作：[修饰器与数值](../effects/modifiers.md#参数)。

## 效果标签

效果是什么，填在它的资产标签里（**Tags This Effect Has (Asset Tags)**）：免疫、净化和移除查的就是它们。你自己的效果也照样打标签，同样的规则就能抓到它们。

| 标签 | 意思 | ES | 在哪些效果上 | 谁读 | 例子 |
| --- | --- | --- | --- | --- | --- |
| `effect.damage` [伤害] | 造成伤害的效果 | 只是名字 | `es:damage` | 免疫、移除 | 免疫一切伤害：**Effect Tag Query**（效果标签查询）`any(effect.damage)` |
| `effect.damage.vanilla` [原版伤害] | 不是效果或脚本造成的伤害（摔落、岩浆、箭、其他 mod 的……） | 加上：有 **Ability System** 的身体受到的每一击都经过它的 **Incoming Damage Effect**；这样的一击，那一次应用就带着这个标签，不管那一行指定的是哪个效果。ES 效果或脚本的一击从来不带 | **Incoming Damage Effect**，在那一次应用上 | 把 Minecraft 的攻击排除在外的过滤 | 免疫 Minecraft 的伤害：按 `any(effect.damage.vanilla)` 的免疫 |
| `effect.damage.unblockable` [不可格挡] | 格挡挡不住的伤害 | 只是名字 | 你的效果，或攻击窗口的 **Attack Tags**（攻击标签） | 你的格挡 | |
| `effect.damage.physical` [物理] | 物理伤害 | 只是名字 | 你的效果 | 免疫、减伤 | |
| `effect.damage.fire` [火焰] | 火焰伤害 | 只是名字 | `es:burning` | 免疫、减伤 | 免疫火焰：按 `any(effect.damage.fire)` 的免疫，它也会拒绝 `es:burning` |
| `effect.damage.frost` [冰霜] | 冰霜伤害 | 只是名字 | 你的效果 | 免疫、减伤 | |
| `effect.damage.lightning` [雷电] | 雷电伤害 | 只是名字 | 你的效果 | 免疫、减伤 | |
| `effect.damage.poison` [毒素] | 毒素伤害 | 只是名字 | `es:poison` | 免疫、减伤 | |
| `effect.damage.magic` [魔法] | 魔法伤害 | 只是名字 | 你的效果 | 免疫、减伤 | |
| `effect.healing` [治疗] | 治疗的效果 | 只是名字 | `es:healing` | 免疫、移除 | |
| `effect.healing.vanilla` [原版治疗] | Minecraft 自己的治疗（生命恢复、药水）转成的效果 | 加上，就像治疗版的 `effect.damage.vanilla`：Minecraft 的每次治疗都带着这个标签经过 **Incoming Healing Effect** | **Incoming Healing Effect**，在那一次应用上 | 过滤 | |
| `effect.buff` [增益] | 对持有者有利；驱散会移除它 | 只是名字 | `es:invulnerable`、`es:super_armor`、`es:cc_immune` | 你的驱散 | 驱散：**Remove Other Effects**，**Effect Tag Query** `any(effect.buff)` |
| `effect.debuff` [减益] | 对持有者不利；净化会移除它 | 内置效果：`es:cleanse` 移除每个持有它的效果 | 六种控制、`es:knockback`、`es:burning`、`es:poison`、`es:guard_broken`、`es:poise_broken` | `es:cleanse` | `my_poison` 带着 `effect.debuff`，所以 `es:cleanse` 能移除它 |
| `effect.cost` [消耗] | 技能的消耗效果 | 只是名字 | `es:stamina_cost`、`es:mana_cost`，以及你的 | 查消耗的查询 | |
| `effect.cooldown` [冷却] | 技能的冷却效果 | 只是名字 | `es:cooldown` | **Remove Active Effects With Tags** | 重置所有冷却：移除带 `effect.cooldown` 的效果 |
| `effect.remove_on_death` [死亡时移除] | 身体死亡时移除，不管死亡清理保留了什么 | 读取：身体死亡时，持有它的效果被移除，不管死亡保留了别的什么 | 六种控制、`es:burning`、`es:poison`、`es:poise_broken` | 死亡 | |

::: tip 原版标签加在受到伤害 / 治疗效果上
不是来自 ES 的一击或治疗，会在身体的 **Incoming Damage Effect** 或 **Incoming Healing Effect** 的那一次应用上带着 `effect.damage.vanilla` 或 `effect.healing.vanilla`，不管那一行是空的，还是指定了你的某个效果：按这些标签的过滤两种情况下都能看到 Minecraft 的攻击。ES 的每一击都经过同一个 **Incoming Damage Effect**，但不带这个标签，所以靠这个标签区分两者。
:::

## 提示与阵营标签

| 标签 | 意思 | ES | 谁给或谁用 | 例子 |
| --- | --- | --- | --- | --- |
| `cue.hit` [命中] | 打中时的表现（火花、音效） | 只是名字：没有附带对应的提示资产（[Gameplay 提示](../cues.md)） | 攻击窗口、技能 | `my_hit_cue` 响应 `cue.hit` |
| `cue.hit.blocked` [被格挡] | 被挡住时的表现 | 只是名字 | 你的格挡 | 你自己为 `cue.hit.blocked.mymod` 做的提示资产 |
| `cue.hit.parried` [被弹反] | 被弹反时的表现 | 只是名字 | 你的格挡 | |
| `team.friendly` [友方] | 友方阵营（玩家和他们的盟友） | 读取：三个标准阵营之一。默认不把任何人放进去 | **Set Team**、**AI Controller** 的 **Team** | 把玩家和他们的召唤物放进 `team.friendly` |
| `team.monsters` [怪物] | 怪物阵营，和友方敌对 | 同上 | 同上 | 在 `team.monsters` 上的 boss |
| `team.neutral` [中立] | 对另外两个阵营都中立，双向 | 同上 | 同上 | |

阵营之间怎么相处，属于 AI 章的内容。

## 移动标签

由身体的 **Character Movement** 持有，并映射到它的 **Ability System** 里，这样技能就能要求 `mover.is_on_ground`，效果也能在 `mover.is_swimming` 时休眠。全部由 ES 加上：永远别手动给。每一端的副本持有自己的；它们从不发送。每个由什么设置，见[标签与事件](../../movement/moves/tags-and-events.md)。

| 标签 | 意思 | 谁给 | 谁读 | 例子 |
| --- | --- | --- | --- | --- |
| `mover` [移动状态] | 父级 | | | |
| `mover.is_on_ground` [在地面] | 在地面上 | 行走模式 | 跳跃（没有它的模式不能跳）、寻路、你的条件 | 砸地技能的 **Activation Required Tags** |
| `mover.is_in_air` [在空中] | 在空中 | 下落、飞行、滑翔 | 移动、你的条件 | 空中攻击的 **Activation Required Tags** |
| `mover.is_falling` [下落] | 下落中 | 下落 | 移动、寻路 | |
| `mover.is_flying` [飞行] | 飞行中 | 飞行 | 移动、寻路 | |
| `mover.is_swimming` [游泳] | 处于游泳模式，蹚水和踩水也算 | 游泳 | 移动、寻路 | 技能的 **Activation Blocked Tags**：水里不能施法 |
| `mover.is_gliding` [滑翔] | 滑翔中 | 滑翔 | 移动、**Body Shape** | |
| `mover.is_climbing` [攀爬] | 攀爬梯子、藤蔓或脚手架 | 攀爬 | 移动、寻路 | |
| `mover.is_sprinting` [冲刺] | 冲刺中 | 腿 | 你的条件、动画 | 疾跑攻击的 **Activation Required Tags** |
| `mover.stance.is_crouching` [下蹲] | 下蹲中 | 腿 | **Body Shape**、移动 | |
| `mover.stance.is_prone` [趴下] | 趴在地上 | 腿 | **Body Shape** | |
| `mover.stance.is_swimming` [游泳姿态] | 平躺在水里游 | 腿 | **Body Shape** | |
| `mover.anim_root_motion` [根运动] | 被动画根运动带着走：父级，自己从不被持有 | | 移动 | |
| `mover.anim_root_motion.montage` [蒙太奇根运动] | 被蒙太奇根运动带着走 | 蒙太奇的位移 | 移动 | |
| `mover.skip_vertical_anim_root_motion` [忽略竖直根运动] | 根运动把高度交给模式，所以重力照样往下拉 | 下落、滑翔 | 蒙太奇的高度规则 | |
| `mover.disable_landing` [禁止落地] | 持有期间下落不会落地 | 默认没有：你用它标记的分层移动或修饰器 | 下落模式的着地 | 空中连段的分层移动带着它，于是身体保持在空中的模式 |

::: warning `mover.disable_landing` 只在来自移动时才算
着地读的是移动自己持有的标签：模式、正在运行的分层移动或修饰器。由效果或 **Tag Window** 授予时，这个标签放在 **Ability System** 上，身体照样会着地。
:::

## 模组的短名

模组在自己的语言文件里给自己的标签起短名、写说明，放在 `es.tag.<名字>` 和 `es.tag.<名字>.desc` 下：

```json
"es.tag.state.mymod.frenzy": "Frenzy",
"es.tag.state.mymod.frenzy.desc": "Attacks faster, takes more damage."
```

选择器就会显示 `state.mymod.frenzy [Frenzy]` 和说明。怎样给自己的标签起名见[给自己的标签起名](../tags.md#给自己的标签起名)；怎样声明见 [Gameplay 标签](../tags.md#标签表)和 [Java 中的标签、属性与效果](../java/effects.md#声明)。
