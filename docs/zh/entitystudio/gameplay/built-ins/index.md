# 内置资产

ES 为玩法框架自带的东西，可以直接用，也可以复制：属性集、效果、公式、标准标签、战斗输入动作和一个血条。这一页讲去哪里找它们，以及怎么以它们为起点做你自己的；[内置效果与公式](./effects.md)和[内置标签](./tags.md)逐个列出它们。

怎么把它们配合起来用（冷却、消耗、控制、伤害、推动、韧性、回复和输入的推荐做法），见[使用标准](./recommended-usage.md)。

## 自带了什么

| 种类 | 是什么 | 列在 |
| --- | --- | --- |
| 属性集 | 6 个：`es:vitals`、`es:combat` 和 `es:vanilla`，默认给每个 **Ability System**（技能系统）；`es:stamina`、`es:mana`、`es:poise` 要自己加 | [下文](#属性集) |
| 效果 | 29 个：伤害、治疗、冷却、控制、燃烧和中毒、防御状态、韧性、体力和法力 | [内置效果与公式](./effects.md) |
| 公式 | 4 个：伤害公式、Minecraft 的护甲曲线，以及两个把伤害或治疗的数值原样传过去的 | [内置效果与公式](./effects.md#公式) |
| 标签 | 131 个标准标签 | [内置标签](./tags.md) |
| 输入动作 | 8 个战斗动作，各带一个 `input.*` 标签 | [下文](#战斗输入动作) |
| UI 和预制体 | 一个血条，`es:health_bar` | [下文](#血条) |
| 目标 Actor 类 | 3 个，用于技能继续之前先瞄准 | [瞄准](../targeting.md#目标-actor) |

ES **不**自带技能、技能集、Gameplay 提示资产或瞄准预设。`cue.hit` 和它的子标签只是标签名，在你为它们做提示之前，没有东西响应。

## 在哪里

每个有内置资产的资源页，都在一个只读的 **registered** 文件夹里显示它们，和你自己的文件放在一起。

| **Resources**（资源面板）里的页 | `registered` 里的内置资产 |
| --- | --- |
| **Gameplay Abilities**（技能系统）→ **Gameplay Effect**（Gameplay 效果） | 29 个效果 |
| **Gameplay Abilities** → **Attribute Set**（属性集） | 6 个属性集 |
| **Gameplay Abilities** → **Calculation**（计算） | 4 个公式 |
| **Input**（输入）→ **Input Action**（输入动作）/ **Input Context**（输入上下文） | 内置动作和 **Default Controls**（默认操作） |
| **UI** | `es:health_bar` 和 `es:target_circle` |

标准标签没有文件夹：在任何标签字段打开的标签选择器里浏览，每个显示为 `name [Short name]`，带说明。见[Gameplay 标签](../tags.md#标签选择器)。

双击内置效果或属性集会以只读方式打开：标签页显示 **Read-only (built-in)**（只读·内置），**Save**（保存）只会提示你用 **Create Editable Copy**（创建可编辑副本）。公式打开的是一个说明框，描述它并列出它读的参数。内置效果和属性集在 **registered** 文件夹和选择器里按名字显示（`es:stun` 就是 **Stun**（眩晕））；属性选择器在每个内置属性的 id 旁边列出它的名字，鼠标悬停在那一行上会说明它的用途。这几页是完整的参考。

<figure><img src="/assets/entitystudio/gameplay/registered-folder.webp" alt="上：资源面板的 Gameplay Effect 页，打开着 registered 文件夹，29 个内置效果显示为带名字的格子（Burning、Cleanse、Cooldown……Stun），Poison 格子（es:poison）上的右键菜单，Copy 高亮。下：Copy Resource To 对话框，Copy to 为 global，Name 为 es_poison_copy，Confirm 和 Cancel"><figcaption>上：<b>Gameplay Effect</b> 的 <b>registered</b> 文件夹，在 <code>es:poison</code> 上右键。下：<b>Copy</b>（复制）打开的对话框，设为在 <b>global</b> 里做出 <code>es_poison_copy</code>。</figcaption></figure>

## 以内置资产为起点

内置资产不能编辑。复制它，改副本，然后指向副本。

| 方式 | 步骤 |
| --- | --- |
| 从面板 | 右键内置资产 → **Copy**。**Copy Resource To**（复制资源到）对话框问 **Copy to**（复制到，一个你能写入的资源库）和 **Name**（名称，`es:poison` 的是 `es_poison_copy`：冒号变成 `_`）。确认 |
| 从它的标签页 | 打开它，然后 **Create Editable Copy**：同一个 **Copy Resource To** 对话框。副本放到你选的地方，并在单独的标签页里打开，可以直接编辑 |

副本的 id 就是它的文件名。所有要用它的地方都得改填副本：技能的 **Cost**（消耗）、技能集的 **Effects**（效果）、**Attribute Sets**（属性集）列表。

::: warning 文件替代不了内置资产
查找时内置资产排在文件前面。用内置资产的名字保存你自己的文件，不会改变 `es:poison` 的行为：给副本起自己的名字，再指向它。
:::

公式不能复制：它们是用 Java 写的。要改伤害的算法，做一个你自己的 **Calculation** 资产（[执行计算](../effects/calculations.md)）。

## 属性集

这六个属性集就是标准里的属性：每个内置效果、公式和血条读写的都是这些 id。只要意思合适就用它们，它们没覆盖的才加你自己的。每个属性的含义、谁读它、以及例子：[标准属性](../attributes.md#标准属性)。

| 属性集 | 默认给 | 属性：基础值（范围） | 用于 | 作用于它的内置资产 |
| --- | --- | --- | --- | --- |
| `es:vitals` | 是 | `es:max_health` 20（至少 1）；`es:health` 20（0 到 `es:max_health`） | 每个身体的生命值。两个就是 Minecraft 自己的生命值和生命上限 | `es:damage` 和 `es:healing`（经过元属性）、**Boss Bar**（Boss 栏）；`es:health_bar` 读 Minecraft 的生命值，也就是 `es:health` |
| `es:combat` | 是 | `es:attack_power` 1；`es:armor` 0；`es:armor_toughness` 0；`es:knockback_resistance` 0（0 到 1）；`es:attack_speed` 4；`es:move_speed` 1，倍率；`es:jump_height_scale` 1，倍率；`es:damage_taken` 1，受到的每一下伤害的倍率；`es:damage` 和 `es:healing`，元属性 | 战斗和移动。没有它，ES 的效果伤不了也治不了这个身体 | **Damage Formula**（伤害公式）和 **Vanilla Armour Formula**（原版护甲公式），`es:damage`、`es:healing`、`es:burning`、`es:poison`；每一下伤害的护甲那一步读 `es:armor` 和 `es:armor_toughness`；**Character Movement**（角色移动）读那两个倍率 |
| `es:vanilla` | 是 | 11 个调节 Minecraft 自己规则的调节项，默认都是 1（`es:vanilla_hurt_cooldown_ticks` 是 20），都不低于 0。见[`es:vanilla` 调节项](../vanilla-health-and-damage.md#es-vanilla-调节项) | Minecraft 的护甲、盾牌、击退、摔落伤害、治疗……在这个身体上生效多少 | Minecraft 自己的伤害、治疗、击退和摔落 |
| `es:stamina` | 否 | `es:max_stamina` 20（至少 1）；`es:stamina` 20（0 到 `es:max_stamina`）；`es:stamina_regen` 每秒 4；`es:stamina_regen_delay` 1 秒 | 闪避、格挡、疾跑花的体力 | `es:stamina_cost`、`es:stamina_regen`、`es:stamina_regen_pause` |
| `es:mana` | 否 | `es:max_mana` 100（至少 1）；`es:mana` 100（0 到 `es:max_mana`）；`es:mana_regen` 每秒 5；`es:mana_regen_delay` 1 秒 | 法术花的法力 | `es:mana_cost`、`es:mana_regen`、`es:mana_regen_pause` |
| `es:poise` | 否 | `es:max_poise` 100；`es:poise` 100（0 到 `es:max_poise`）；`es:poise_regen` 每秒 20；`es:poise_regen_delay` 3 秒 | 把身体磨到破韧 | `es:poise_damage`、`es:poise_broken`、`es:poise_refill`、`es:poise_regen`、`es:poise_regen_pause`；`es:poise` 降到 0 时由 ES 自己让身体破韧 |

其他属性都至少为 0。没有 `es:stamina`、`es:mana` 或 `es:poise` 的身体，就没有可花或可磨的东西：它身上的消耗永远付不起，`es:poise_damage` 对它没用。这三个属性集加上后不会自动回复：`es:*_regen` 属性只是回复效果读的速率，回复效果要通过技能集的 **Effects** 加上（[授予与激活](../abilities/granting-and-activation.md#技能集)）。属性集怎么给，以及为什么在 `es:vitals` 之后再加一份它的副本不起作用，见[属性与属性集](../attributes.md#给身体属性集)。标准里还没有的：生命回复和内置减速，见[标准里还没有的](../attributes.md#标准里还没有的)。

::: warning 一个 id，两样东西
`es:stamina`、`es:mana` 和 `es:poise` 既是属性，也是装着这个属性的属性集。`es:damage`、`es:healing`、`es:stamina_regen`、`es:mana_regen` 和 `es:poise_regen` 既是属性，也是效果。每个选择器只列自己那一种，所以编辑器不会搞混；这几页也总会说明指的是哪一个。
:::

## 战斗输入动作

| 动作 | Id | 输入标签 |
| --- | --- | --- |
| **Attack**（攻击） | `es_attack` | `input.attack` |
| **Heavy Attack**（重攻击） | `es_attack_heavy` | `input.attack.heavy` |
| **Skill**（技能） | `es_skill` | `input.skill` |
| **Dodge**（闪避） | `es_dodge` | `input.dodge` |
| **Block**（格挡） | `es_block` | `input.block` |
| **Interact**（交互） | `es_interact` | `input.interact` |
| **Confirm**（确认） | `es_confirm` | `input.confirm` |
| **Cancel**（取消） | `es_cancel` | `input.cancel` |

它们都没绑按键，**Default Controls** 也一个都没绑：在你自己的上下文里绑，就像 `my_combat` 把鼠标左键绑到 **Attack** 上那样。动作按住时，它的标签在玩家操控的身体上保持按下状态；用这个标签（必须完全一致）授予的技能，在按下的那一刻启动（[授予与激活](../abilities/granting-and-activation.md#输入标签)）。动作本身见[输入动作](../../movement/input/input-actions.md#input-tags)。

## 血条

| 内置资产 | 是什么 |
| --- | --- |
| UI `es:health_bar` | 带数字的血条，读它所在那个实体的生命值：Minecraft 的生命值，有 **Ability System** 的身体上 `es:health` 跟着它 |
| 预制体 `es:health_bar` | 那个 UI 放在面向摄像机的 **World UI**（世界 UI）上，在脚上方 2.45 格（玩家大小的头顶上方），穿墙也能看到 |
| UI `es:target_circle` | 带边的白色圆盘，颜色由组件的着色决定。和生命值无关 |

把血条挂到任何活物上方，包括原版生物：

```
/es mount @e[type=zombie] hud es:health_bar additive
```

`hud` 是这个挂载点的名字，`additive` 让僵尸保持原样。用 `/es unmount @e[type=zombie] hud` 取下来。挂在僵尸上的血条随僵尸一起消失。其他血条（Boss 栏、你自己的 HUD）见[原版生命值与伤害](../vanilla-health-and-damage.md)。

## 例子：被眩晕

直接从聊天栏给自己加一个内置效果。穿上 `my_character`，左键上是 `my_combo`（[第一个连招](../combos/first-combo.md)；跳过了连招一节的话就是 `my_attack`）。它的 **Asset Tags**（资产标签）里有 `ability.attack`。

1. `/es effect apply @s stun`。聊天栏回答 `applied 'es:stun' to … — no parameters passed: each it reads is its default, or 0`。
2. 一秒钟内身体既不走也不跳，即使按住 **W** 或按 **Space**，左键也挥不出去。然后它继续走，下一次点击就挥了出去。
3. 打开 **F3 + E**（或者打开 `/es debugger`，双击你的 **Ability System**），再应用一次。持续期间，**Ability System** 那几行显示：

   | 部分 | 显示 |
   | --- | --- |
   | **Effects** | `es:stun  0.25s left of 1s`（在倒数），然后是 `grants state.cc.stunned, state.movement_stopped` |
   | **Abilities**（技能） | `my_combo  — blocked by an effect  [input.attack]`，每个带下面五个标签之一的其他技能也一样（`my_dodge`） |
   | **Tags**（标签） | `state.cc.stunned` 和 `state.movement_stopped` |
   | **Blocked ability tags**（被阻止的技能标签） | `ability.attack (except ability.behavior.usable_while_cc)  by an effect`，`ability.block`、`ability.dodge`、`ability.parry`、`ability.skill` 也各一行 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/stun-self.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/stun-self.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/stun-self.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/gameplay/stun-self.en.vtt" srclang="en" label="English">
</video>
<figcaption>开着 <b>F3 + E</b> 往前走，<code>/es effect apply @s stun</code>：身体停住，点击也挥不出去；画面定格，卡片上列着 <code>es:stun</code>、被阻止的技能和五个被阻止的标签。眩晕结束，身体继续走，下一次点击就挥了出去。</figcaption>
</figure>

眩晕会阻止并取消资产标签在 `ability.attack`、`ability.skill`、`ability.dodge`、`ability.block` 或 `ability.parry` 下面的技能。这些标签一个都没有的技能，眩晕时照样能启动：给每个技能标上它是什么。这条命令不传参数，所以眩晕总是持续默认的一秒；更长的眩晕，由应用它的一方传 `data.duration`（[在脚本里应用效果](../effects/applying.md#先构建规格)）。眩晕的所有规则见[内置效果与公式](./effects.md#控制)。
