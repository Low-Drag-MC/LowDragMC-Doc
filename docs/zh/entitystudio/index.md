# EntityStudio

EntityStudio（ES）让你在游戏里制作自定义实体：导入模型，在编辑器里给它加上动画、移动、技能和 AI，做出来的东西就是一个能在世界里生成的实体。

<figure>
<img src="/assets/entitystudio/getting-started/editor-overview.webp" alt="打开了玩家模型的 EntityStudio 编辑器">
<figcaption>打开着入门教程里那个模型的编辑器。</figcaption>
</figure>

## 能做什么

| 你想要 | ES 提供 |
| --- | --- |
| 有自己模型的生物或角色 | 模型导入（glTF）、骨架、材质 |
| 随动作变化的动画 | 动画片段、动画蓝图、状态机、混合空间 |
| 它自己的移动方式 | 移动模式、输入、摄像机 |
| 攻击、技能、生命值与伤害 | 技能系统：标签、属性、效果 |
| 会思考的敌人和同伴 | 寻路、感知、状态树 |
| 给玩家换一副身体 | 把任意预制体穿到玩家或原版生物身上 |

## 从哪里开始

| 你是 | 先读 |
| --- | --- |
| 第一次用 ES | [入门](./getting-started/)，然后跟着教程[第一个实体](./getting-started/first-entity.md)做 |
| 做完了教程 | [编辑器](./editor/)：编辑器的每个部分，以及在沙盒里试预制体 |
| 要做自己的角色 | [资产](./assets-and-import/)、[实体与预制体](./prefabs/)，然后[动画](./animation/) |
| 模组开发者 | [安装](./getting-started/installation.md#给模组开发者)，然后[核心概念](./getting-started/core-concepts.md) |
| 用过 Unity 或 Unreal | [概念对照](./getting-started/coming-from-other-engines.md) |

::: info 建立在 LDLib2 和 Photon 之上
编辑器框架、资源面板和界面来自 [LDLib2](../ldlib2/)，特效来自 [Photon2](../photon2/)。ES 的页面用到它们的地方会链接过去。
:::
