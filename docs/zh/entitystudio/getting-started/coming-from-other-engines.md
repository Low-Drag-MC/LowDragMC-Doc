# 概念对照

如果你熟悉 Unity 或 Unreal，ES 的大部分概念你心里已经有对应的名字。这一页是本 wiki 唯一使用那些名字的地方；其他页面都用 ES 自己的说法来讲。

::: info 相近，不等于相同
「最接近」指的是作用相同，不是功能清单相同。每个 ES 章节会说清楚 ES 版本具体做什么。
:::

## 基本构件

| ES | Unity 里最接近的 | Unreal 里最接近的 |
| --- | --- | --- |
| 预制体（Prefab） | Prefab | Actor 的蓝图类 |
| 对象（预制体里的） | GameObject | Actor / Scene Component |
| 组件 | Component | Actor Component |
| 场景（文档） | Scene | Level Instance |
| 源模型 | 导入的模型（FBX） | 导入的 Skeletal Mesh |
| 资源面板 | Project 窗口 | Content Browser |
| Play（编辑器里） | Play Mode | Play In Editor |

## 动画

| ES | Unity 里最接近的 | Unreal 里最接近的 |
| --- | --- | --- |
| 动画片段 | Animation Clip | Animation Sequence |
| 动画组件 | Animation（旧版）组件 | 「Use Animation Asset」模式 |
| 动画蓝图 | Animator Controller | Animation Blueprint |
| 混合空间 | Blend Tree | Blend Space |
| 蒙太奇 | — | Anim Montage |
| Control Rig | Animation Rigging | Control Rig |
| 序列 | Timeline | Sequencer |

## 玩法

| ES | Unity 里最接近的 | Unreal 里最接近的 |
| --- | --- | --- |
| 角色移动 | Character Controller | Mover |
| 输入动作 / 输入上下文 | Input System 的 action / action map | Enhanced Input 的 Input Action / Mapping Context |
| 技能系统 | — | Gameplay Ability System |
| 状态树 | — | StateTree |
| 世界 UI / HUD | 世界空间 / 屏幕空间 Canvas | Widget Component / 视口 Widget |
| 脚本（节点图） | Visual Scripting | Blueprint 图 |

## 不一样的地方

| 在 ES 里 | 这意味着 |
| --- | --- |
| 预制体**就是**实体。`/es spawn` 用它生成新实体；`/es mount` 把它穿到已有的实体上：玩家或原版生物。 | 不用写实体类，也不用另外挂模型。 |
| 一切都跑在 Minecraft 服务端上，单人游戏也一样；客户端负责画和预测。 | 每段逻辑要想清楚放在哪一端；ES 的组件自己已经知道。 |
| 游戏逻辑按 tick 推进，每秒 20 个；动画和绘制每帧都跑。 | 「每次更新」跑的游戏逻辑每秒跑 20 次，与帧率无关。 |
| 长度单位是方块。导入的模型默认缩放到 1.9 格高，除非你改 **Height in Blocks**。 | 模型按什么比例导出都行，导入时设好想要的高度。 |
