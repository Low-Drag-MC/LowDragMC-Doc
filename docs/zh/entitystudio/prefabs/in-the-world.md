# 把预制体放进世界

预制体进入世界有两种方式：作为一个新的实体，或者穿在一个已有的实体身上，玩家或任何生物都行。

| 方式 | 命令 | 实体是 |
| --- | --- | --- |
| 生成 | `/es spawn <prefab>` | 一个新的 ES 实体，由预制体建出来 |
| 穿上 | `/es mount <targets> <name> <prefab> [how]` | 任何已有的实体：玩家、村民、僵尸…… |

两个都需要管理员权限（等级 2）。用之前，先在编辑器里用 **Play** 试一下预制体：见[仿真](../editor/simulation.md)。

## 生成

| 命令 | 生成 |
| --- | --- |
| `/es spawn es:my_first_entity` | 一个穿着这个预制体的实体，在你前方三格，朝向和你一样。它没有生命值：什么都伤不了它 |
| `/es spawn alive es:my_first_entity` | 一样，但作为活体：有生命值和属性，会受伤，会死 |
| `/es spawn es:my_first_entity <blueprint>` | 播另一个动画蓝图，而不是预制体自己的 |
| `/es clear` | 移除这个世界里 `/es spawn` 生成的所有实体 |

脚本也能生成预制体，用 **Spawn Prefab**（生成预制体）节点。

## 穿上

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/wear-on-villager.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/wear-on-villager.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/wear-on-villager.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/prefabs/wear-on-villager.en.vtt" srclang="en" label="English">
</video>
</figure>

```
/es mount @e[type=villager] body es:my_first_entity skin
```

| 部分 | 是 |
| --- | --- |
| `<targets>` | 谁来穿：`@s` 是你自己，也可以是任何实体选择器 |
| `<name>` | 穿在哪个名字下。`body` 是实体的主要外观。用同一个名字再穿一个预制体会替换掉前一个；换一个名字就是再加一个 |
| `<prefab>` | 预制体，比如 `es:my_first_entity` |
| `[how]` | 怎么穿，见下。不写时：用预制体根对象的 **Worn As**（穿法）；如果它是 **Auto**（自动），就是 `additive` |

### 怎么穿

| `[how]` | 编辑器里叫 | 实体原来的模型 | 谁让它移动 | 用来 |
| --- | --- | --- | --- | --- |
| `skin` | Skin（皮肤） | 隐藏 | Minecraft，和以前一样 | 给玩家或生物换一副外观 |
| `additive` | Additive（叠加） | 照样画出来 | Minecraft，和以前一样 | 加点东西：帽子、翅膀、背包 |
| `replace` | Replace（替换） | 隐藏 | 预制体自己的移动组件 | 有自己移动方式的自制角色，穿在玩家身上 |
| `control` | Moves Only（只驱动移动） | 照样画出来 | 预制体的移动组件 | 只要移动，不换外观 |
| `logic` | Logic（逻辑） | 照样画出来；预制体不画 | 预制体的移动组件 | 只要预制体的行为：技能、脚本 |

每一种都是四个开关的组合；用 `+` 把开关连起来就能自己配，比如 `control+hide_self_render`。

| 开关 | 编辑器里叫 | 打开表示 |
| --- | --- | --- |
| `control` | Moves the Body（驱动实体移动） | 预制体的移动决定实体往哪走 |
| `hide_host_render` | Hides the Body's Own Model（隐藏实体自己的模型） | 不画实体自己的模型，只画它穿着的东西 |
| `hide_self_render` | Not Drawn（不绘制） | 不画预制体：它只做它的组件做的事 |
| `fit_host` | As Tall as the Body（和实体一样高） | 把预制体缩放到实体的高度 |

要设定一个预制体平时怎么穿，选中它的根对象，设置 **Worn As**：之后不写 `[how]` 的 `/es mount`，以及编辑器里的 **Play as Player**（作为玩家玩），都会用它。

### 取下

| 命令 | 作用 |
| --- | --- |
| `/es unmount <targets> <name>` | 取下穿在那个名字下的东西 |
| `/es status [target]` | 列出一个实体穿着什么，以及是什么在移动它 |

## 改了预制体之后

| 它在哪 | 要看到改动 |
| --- | --- |
| 在编辑器的仿真里 | 保存：仿真会立刻重新载入它 |
| 在你的世界里 | `/es reload` 按保存的文件重建每个实体的预制体 |
