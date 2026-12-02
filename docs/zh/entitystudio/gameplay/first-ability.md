# 第一个技能

左键一点，`my_character` 挥动手臂，打伤面前的僵尸。这一页给 `my_character` 加上 ES 的生命值、一个伤害效果 `my_damage`，以及一个技能 `my_attack`：它播放蒙太奇 `swing`，并在这一击落下的那一刻，把 `my_damage` 应用到身体看着的东西上。每个部分都在这一页之后的各页里讲。

**你需要：**

| 什么 | 从哪来 |
| --- | --- |
| `my_character`，按 **Replace**（替换）穿着，带上下文 `my_combat`（第三人称下的左键 → **Attack**（攻击）） | [第一个角色](../movement/first-character.md)、[例子：第三人称下的左键](../movement/input/input-contexts.md#例子：第三人称下的左键) |
| 蒙太奇 `swing`（一个 `swing_right`） | [制作蒙太奇](../animation/montages/editor.md#制作蒙太奇) |
| `my_anim`，带一个 **Slot**（槽位）节点，对应 `swing` 播放的槽位（`DefaultSlot`；如果你照着[上半身槽位](../animation/montages/slots-and-groups.md#上半身槽位)做了，就是 `UpperBody`） | [Slot 节点](../animation/montages/slots-and-groups.md#slot-节点) |

| 步骤 | 你加上 | 它的作用 |
| --- | --- | --- |
| [1](#_1-清掉突进) | | 把左键从第 6 章的突进里腾出来 |
| [2](#_2-加上技能系统) | 一个 **Ability System**（技能系统）组件 | 生命值，以及 ES 保存的其他数值 |
| [3](#_3-让僵尸打你) | | 在 **F3 + E** 里看着生命值往下掉 |
| [4](#_4-做出伤害) | 一个效果，`my_damage` | 「受到 6 点伤害」 |
| [5](#_5-在-swing-上标出这一击) | `swing` 上的一个 **Montage Notify**（蒙太奇通知）`Hit` | 刀刃落下的那一刻 |
| [6](#_6-做出技能) | 一个技能，`my_attack` | 挥砍，并在 `Hit` 时伤害前方的东西 |
| [7](#_7-授予它) | **Abilities**（技能）里的一行 | 左键启动 `my_attack` |
| [8](#_8-玩一玩) | | 四下打死一只僵尸 |

## 1. 清掉突进

第 6 章让左键扑向村民：`my_controls` 里一个给 **Attack** 的 **Input Action**（输入动作）入口（`es_attack`，接在 **Started**（已开始）上），以及它调用的 **Server RPC**（服务端 RPC）入口 `lunge`。从现在起左键归技能管，不清掉的话，一次点击两件事都会发生。

1. 打开 `my_controls`。删掉 **Input Action: Attack** 入口和挂在它后面的一切，以及 **Server RPC** 入口 `lunge` 和它的节点。**Save**（保存）。
2. 根对象上的 **Motion Warping**（运动扭曲）组件可以留着：没有一个指名了目标的窗口，它什么也不做。

**V** 上的冲刺保持原样。[消耗与冷却](./abilities/costs-and-cooldowns.md)之后会把它改成一个技能。

## 2. 加上技能系统

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-component.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-component.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-component.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-component.en.vtt" srclang="en" label="English">
</video>
<figcaption>选中根对象，<b>Add Component</b>，输入 <code>ability</code>，<b>Ability System</b>。展开后有九行：<b>Attribute Sets</b> 里已经有 <b>Vitals</b>、<b>Combat</b> 和 <b>Vanilla Rules</b>（<code>es:vitals</code>、<code>es:combat</code> 和 <code>es:vanilla</code>）。</figcaption>
</figure>

1. 打开 `my_character`，选中根对象。
2. **Add Component**（添加组件），输入 `ability`，双击 **Ability System**（在 **Gameplay** 里）。
3. **File → Save**。

这个组件一开始在 **Attribute Sets**（属性集）里就有三套属性集，这一页需要它的也就这些：

| 属性集 | 给身体 | 更多 |
| --- | --- | --- |
| `es:vitals` | `es:health` 和 `es:max_health`，各 20 | [原版生命值与伤害](./vanilla-health-and-damage.md#生命值) |
| `es:combat` | `es:attack_power`、`es:armor` 和其他战斗数值；还有 `es:damage` 和 `es:healing`，用来承载一击或一次治疗 | [属性与属性集](./attributes.md) |
| `es:vanilla` | 决定 Minecraft 自己的规则生效多少的调节项：护甲、摔落伤害、击退……每个都设成「和 Minecraft 一样」 | [`es:vanilla` 调节项](./vanilla-health-and-damage.md#es-vanilla-调节项) |

## 3. 让僵尸打你

1. **File → Exit**。你身上穿的还是旧的 `my_character`：运行 `/es reload`，它会按保存的文件重建每一个穿着的预制体。（没穿着？`/es mount @s body es:my_character replace`。）
2. `/gamemode survival`，然后 `/summon minecraft:zombie ~ ~ ~4`：要在夜里或屋顶下，因为僵尸在白天会着火。难度不能是和平。
3. 按住 **F3** 再按 **E**。你的卡片多出一个 **Ability System** 区块，列出你的属性：`es:health  20`、`es:max_health  20`，以及 `es:vanilla_*` 调节项，除了 `es:vanilla_hurt_sound`，都标着 `[server only]`。
4. 让僵尸打你。你的心会掉（普通难度下是 3 点生命值），卡片里的 `es:health` 也跟着掉。

`es:health` 就是 Minecraft 自己的生命值，每个 tick 读回来一次：僵尸的一拳照常走 Minecraft 的伤害，ES 的数值跟着变。`/es attr @s` 会在聊天栏里打出同样的数值。再按一次 **F3 + E** 就能关掉。

## 4. 做出伤害

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-effect.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-effect.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-effect.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-effect.en.vtt" srclang="en" label="English">
</video>
<figcaption>在 <b>global</b> 文件夹里做出 <code>my_damage</code>：<b>Duration</b> 保持 <b>Instant</b>，一个作用在 <code>es:damage — meta</code> 上的修饰器，<b>Magnitude</b> 6，然后 <b>Save</b>。</figcaption>
</figure>

1. **Resources**（资源面板）→ **Gameplay Abilities**（技能系统）→ **Gameplay Effect**（Gameplay 效果），选你自己的文件夹（**global**，或者你加的一个）。
2. 右键空白处 → **Add a New Resource**（添加新资源）。右键新资产 → **Rename**（重命名），命名为 `my_damage`。
3. 双击它。它在自己的标签页里打开，顶上有 **Save**。
4. **Timing**（时间）→ **Duration**（持续时间）：保持 **Instant**（即时）。
5. **Modifiers**（修饰器）→ **+**。在新的一行里：

| 行 | 设成 | 意思 |
| --- | --- | --- |
| **Attribute**（属性） | `es:damage`（选择器里显示为 `es:damage  — meta`） | 这一行改的属性 |
| **Operation**（运算） | **Add (Base)**（「加（基础）」，默认） | 加上去 |
| **Magnitude From**（数值来源） | **Scalable Float**（可缩放浮点，默认） | 一个普通的数 |
| **Magnitude**（数值） | 6 | 三颗心 |

6. **Save**。

`es:damage` 不是身体保存的数值，而是「这一击值多少」的格子。效果往里写多少，就变成对身体的一次真正的命中（闪红、受击音效、掉生命值），然后归 0。这一击和其他任何一击一样，要经过身体的护甲，见[每一下伤害，同一条路](./vanilla-health-and-damage.md#每一下伤害，同一条路)。改成写 `es:health` 的话，会直接设定生命值，根本没有命中。效果编辑器的每一行都在[效果](./effects/index.md)里。

## 5. 在 `swing` 上标出这一击

1. 打开蒙太奇 `swing`。
2. 在 **Notifies**（通知）行上，在大约 0.15 秒、手臂落下的地方右键轨道 → **Add Notify...**（添加通知...）→ **Montage Notify**。
3. 在 **Inspector**（检视面板）里，把它的 **Name**（名称）设成 `Hit`（再把 **Time**（时间）设成 0.15，放得更准）。**Save**。

**Montage Notify** 会按名字回调播放这个蒙太奇的东西：技能会在它的 **On Notify Begin**（通知开始时）上听到 `Hit`。见[Montage Notify 和 Montage Notify Window](../animation/montages/notifies-and-curves.md#montage-notify-和-montage-notify-window)。

::: tip 让 `swing` 的混合短一点
`swing` 只有 0.3 秒长。用默认 0.25 秒的 **Blend In**（混入）和 **Blend Out**（混出），它还没混入完就开始混出，只能看到手臂抽一下。把它们设成 0.05 和 0.1，见[短蒙太奇](../animation/montages/blending.md#短蒙太奇)。不管设没设，通知都会触发。
:::

## 6. 做出技能

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-graph.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-graph.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-graph.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-graph.en.vtt" srclang="en" label="English">
</video>
<figcaption><code>my_attack</code>：<b>Asset Tags</b> 填 <code>ability.attack</code>；<b>Play Montage And Wait</b> 播放 <code>swing</code>；追踪用的节点，快进着加上；<b>Ability</b> 文件夹里的 <b>Apply Gameplay Effect To Target</b>，效果是 <code>my_damage</code>；三个出口各接一个 <b>End Ability</b>；<b>Save</b>。</figcaption>
</figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Ability**（Gameplay 技能）。在你的文件夹里 **Add a New Resource**，改名为 `my_attack`，双击它。
2. 它作为一个标签页打开：左边是技能的图表，里面已经有 **Event Activate Ability**（事件激活技能）；右边是它的 **Details**（细节）。
3. **Details** → **Tags**（标签）→ **Asset Tags**（资产标签）→ **+**：点新出现的 `new.tag` 一行，在选择器里选 `ability.attack`。
4. 搭出图表：

| 节点（右键 → **Add Node**（添加节点）） | 设置 | 连线 |
| --- | --- | --- |
| **Event Activate Ability**（已经在了） | | 连进 **Play Montage And Wait** |
| **Play Montage And Wait**（播放蒙太奇并等待，在 **Ability Tasks**（技能任务）里） | **Montage To Play**（要播放的蒙太奇）设 `swing`；其余保持原样 | **On Notify Begin** 连进 **Line Trace By Channel**。**On Completed**（完成时）、**On Interrupted**（被打断时）和 **On Cancelled**（取消时）各连进一个 **End Ability** |
| **Get Host Entity**（获取宿主实体） | | 连进 **Entity Info** |
| **Entity Info**（实体信息），带 **Eye Position**（眼部位置）和 **Look Direction**（朝向）两块 | | |
| **Vector Scale**（向量缩放） | **Look Direction** 乘以 3 | 连进 **Vector Add** |
| **Vector Add**（向量相加） | **Eye Position** + 缩放后的方向：沿视线 3 格远的一个点 | |
| **Line Trace By Channel**（按通道线条追踪） | **Start**（起点）← **Eye Position**，**End**（终点）← **Vector Add**。**Trace Channel**（追踪通道）保持 **Vanilla Aim**（原版瞄准） | 接着连进 **Apply Gameplay Effect To Target** |
| **Ability Target Data From Hit Result**（从命中结果生成技能目标数据，在 **Target Data**（目标数据）里） | 它的输入 ← 追踪的 **Blocking Hit**（阻挡命中） | 连进下面的 **Target Data** |
| **Apply Gameplay Effect To Target**（对目标应用 Gameplay 效果，在 **Ability**（技能）里） | **Effect**（效果）设 `my_damage` | |
| **End Ability**（结束技能，在 **Ability** 里），三个，或者一个接三根线 | | |

5. **Save**。

<figure><img src="/assets/entitystudio/gameplay/first-ability-graph-done.webp" alt="做好的 my_attack 图表：Event Activate Ability 连进播放 swing 的 Play Montage And Wait，它的三个出口连进 End Ability；On Notify Begin 连进 Line Trace By Channel，后者的输入来自 Get Host Entity 和 Entity Info；追踪的 Blocking Hit 连进 Ability Target Data From Hit Result；Apply Gameplay Effect To Target 应用 my_damage"><figcaption>做好的 <code>my_attack</code>。上：播放 <code>swing</code> 的 <b>Play Montage And Wait</b>，三个出口连进 <b>End Ability</b>。中：眼睛的位置和沿视线 3 格远的点连进 <b>Line Trace By Channel</b>，由 <b>On Notify Begin</b> 启动它。下：追踪的 <b>Blocking Hit</b> 变成目标数据，再由 <b>Apply Gameplay Effect To Target</b> 应用 <code>my_damage</code>。</figcaption></figure>

| 为什么 | |
| --- | --- |
| **Asset Tags** `ability.attack` | 说明这个技能是什么。规则按它来匹配：内置的眩晕会挡住带 `ability.attack` 的技能，不带标签的则不管 |
| **Play Montage And Wait** | 技能自己播放蒙太奇的方式：它在两端用技能的预测键播放，技能能听到它的通知和它的结束 |
| **On Notify Begin** | `Hit` 是 `swing` 上唯一的 **Montage Notify**。有好几个时，按它的 **Notify Name**（通知名称）用 **Branch**（分支）分开 |
| 从眼睛出发、3 格长的一条线 | Minecraft 自己在生存模式下的触及距离，沿玩家看的方向。**Get Host Entity** 是穿着这个预制体的身体：在这里就是你 |
| **Vanilla Aim** | Minecraft 的准星查询用的通道：方块和生物都会挡住它，所以线停在僵尸身上，或者停在它前面的墙上。追踪会排除你自己的身体（**Ignore Self**（忽略自身）是开的） |
| **Ability Target Data From Hit Result** | 把命中变成**目标数据**，也就是技能应用效果的对象。没打中，或者打中的是方块，得到的就是里面没有任何人的目标数据：什么都不会应用 |
| **Ability** 下的 **Apply Gameplay Effect To Target** | 它接收目标数据，能作用到没有技能系统的身体上，比如僵尸 |
| 三个出口都接 **End Ability** | 走到图表末尾并不会结束技能。没有 **End Ability**，它会一直运行，调试器也会这样显示 |

::: warning 要用 Ability 文件夹里的那个节点
**Ability** 文件夹里的 **Apply Gameplay Effect To Target** 接收 **Target Data**。它在 **Effects**（效果）文件夹里的邻居 **Apply Gameplay Effect To Entity**（对实体应用 Gameplay 效果）接收的是实体，对没有技能系统的身体什么也不做：僵尸什么都不会受到，日志会提示一次。见[在脚本里应用效果](./effects/applying.md)。
:::

沿着刀刃的轨迹命中，而不是从眼睛拉一条线，是战斗一章里攻击窗口做的事。<!-- check: link the combat chapter's attack window page once it exists --> 这里用到的每个节点，以及其他节点，都在[技能图表](./abilities/ability-graph.md)里。

## 7. 授予它

1. 回到 `my_character`，选中根对象。
2. **Ability System** → **Abilities** → **+**。在新的 **Grant**（授予）一行里：

| 行 | 设成 |
| --- | --- |
| **Ability**（技能） | `my_attack` |
| **Input ID**（输入 ID） | -1（保持原样） |
| **Input Tags**（输入标签） | **+**，然后选 `input.attack` |

3. **File → Save**。

第三人称下的左键按下 **Attack**，它带着输入标签 `input.attack`；技能系统会启动 **Input Tags** 里正好有这个标签的每一个授予，除非它已经在运行。见[授予与激活](./abilities/granting-and-activation.md#输入标签)。

## 8. 玩一玩

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-play.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-play.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-play.en.vtt" srclang="en" label="English">
</video>
<figcaption>夜里的生存模式，第三人称，在 <code>my_character</code> 的肩后摄像机里，画面旁边是 <b>F3 + E</b> 的 <b>Ability System</b> 几行。僵尸的一拳把 <code>es:health</code> 从 20 打到 17；挥四下，它的血条就空了（期间它一直在打你）；对着空气挥一下、对着木板方块挥一下，什么都没伤到。</figcaption>
</figure>

1. **File → Exit**，`/es reload`。
2. 给僵尸头上加一条血条，好看清它们还剩多少：

```mcfunction
/es mount @e[type=zombie] hud es:health_bar additive
```

3. 按 **F5** 切到第三人称，在三格以内看着僵尸，点左键。

| 你做 | 会发生什么 |
| --- | --- |
| 左键点僵尸 | 手臂挥动；落下时僵尸闪红，掉 5.904 点生命值，转身冲你来。它不会被击退：效果的伤害从不推人 |
| 挥四下 | 它死了：20 点生命值，每下 5.904 |
| 对着空气或方块挥 | 照样挥砍；什么都没受伤，方块也不会坏 |
| 按 **F5** 回到第一人称，点左键 | Minecraft 自己的点击：`my_combat` 只在第三人称下生效 |

为什么是 5.904 而不是 6：僵尸自带的 2 点护甲减掉了一点。打在活体身上的每一击都要经过它的护甲，ES 自己的也不例外；2 点护甲下，6 点的一击会少 1.6%。生成时穿着盔甲的僵尸受到的更少。见[每一下伤害，同一条路](./vanilla-health-and-damage.md#每一下伤害，同一条路)。让攻击来决定这一击值多少，是[执行计算](#example-the-attack-decides-the-damage)一页里内置伤害公式做的事。

| 有什么不对 | 看这里 |
| --- | --- |
| 点了完全没反应 | **Abilities** 那一行：**Ability** 是空的，或者 **Input Tags** 不正好是 `input.attack`（它下面的标签，比如 `input.attack.heavy`，不算）。或者你在第一人称 |
| 点一下还会突进 | 第 6 章的 **Attack** 入口还在 `my_controls` 里：见第 1 步 |
| 看不到挥砍，但僵尸受伤了 | `my_anim` 没有对应 `swing` 所在槽位的 **Slot** 节点 |
| 看得到挥砍，僵尸却什么都没受到 | 用了 **Effects** 文件夹里的 **Apply Gameplay Effect To Entity**，而不是 **Ability** 文件夹里的那个节点；僵尸在 3 格以外；通知不在 `swing` 上，或者加了通知之后没保存 `swing`；修饰器的 **Attribute** 不是 `es:damage` |
| 僵尸受了伤，但挥砍只是抽一下 | `swing` 的混合：见第 5 步的提示 |
| 僵尸打你时你的心不掉 | 创造模式，或者和平难度 |

挥砍中途再点不会启动新的一次：这次按键交给正在运行的那一下挥砍，它结束后的第一次点击才会启动下一下。用冷却把挥砍隔开，见[消耗与冷却](./abilities/costs-and-cooldowns.md#例子-1：花体力的挥砍)。

## 你刚才用到了什么

| 你做了 | 它是 | 了解更多 |
| --- | --- | --- |
| 加上 **Ability System** | 身体的标签、属性、效果和技能，由服务端保存 | [玩法框架](./index.md#技能系统) |
| 在 **F3 + E** 里看 `es:health` | Minecraft 的生命值，照样映过来 | [原版生命值与伤害](./vanilla-health-and-damage.md) |
| 做出 `my_damage` | 一个即时效果，带一个作用在 `es:damage` 上的修饰器 | [效果](./effects/index.md)、[属性与属性集](./attributes.md) |
| 加上 **Montage Notify** | 蒙太奇里一个有名字、技能能听到的时刻 | [通知与曲线](../animation/montages/notifies-and-curves.md#montage-notify-和-montage-notify-window) |
| 做出 `my_attack` | 一张带蒙太奇任务的技能图表 | [技能](./abilities/index.md)、[技能任务](./abilities/tasks.md#蒙太奇) |
| 给它 **Asset Tags** `ability.attack` | 说明这个技能是什么，供规则匹配 | [Gameplay 标签](./tags.md) |
| 追踪一条线，做出目标数据 | 效果落到谁身上 | [瞄准](./targeting.md#选目标的几种方式) |
| 在 **Abilities** 里加一行带 **Input Tags** 的 | 由按键启动的授予 | [授予与激活](./abilities/granting-and-activation.md#输入标签) |
| `/es mount … hud es:health_bar additive` | 内置血条 | [内置资产](./built-ins/index.md#血条) |

## 下一步

| 读 | 为了 |
| --- | --- |
| [原版生命值与伤害](./vanilla-health-and-damage.md) | 有了技能系统之后，你自己的生命值、护甲和死亡有什么变化 |
| [Gameplay 标签](./tags.md) | `my_attack` 和它的冷却要用的标签，放在你自己的表里 |
| [消耗与冷却](./abilities/costs-and-cooldowns.md) | 一下耗体力、要等半秒的挥砍 |
