# 资产类型

所有资产类型，按资源面板各页的顺序排列。分组里的类型在那个分组的页下。

## 模型与绘制

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Source Model（源模型） | 导入的模型文件，保存在项目里 | [导入模型](./importing-models.md) |
| Skeleton（骨架） | 骨骼和它们的层级 | [模型资产](./model-assets.md#骨架) |
| Mesh（网格体） | 蒙皮到骨架上的形状 | [模型资产](./model-assets.md#网格体与纹理) |
| Material（材质） | 网格体怎么画 | [模型资产](./model-assets.md#材质) |
| Tags（标签） | 一张 Gameplay 标签表 | 玩法框架章 |
| Curves（曲线） | 可以复用的曲线 | 动画章 |
| UI | 世界 UI 或 HUD 的布局 | UI 章 |

## 动画

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Animation Clip（动画片段） | 骨骼随时间变化的姿势 | [模型资产](./model-assets.md#动画片段)、动画章 |
| Blend Space（混合空间） | 按一两个值混合的片段，比如速度和方向 | 动画章 |
| Montage（蒙太奇） | 切成分段、按需播放的片段：攻击、表情动作 | 动画章 |
| Animation Blueprint（动画蓝图） | 挑选并混合角色动画的图 | 动画章 |
| Sequence（序列） | 按时间编排的一段场面：镜头、角色、事件 | 序列章 |
| Control Rig（控制绑定） | 按规则摆骨骼的绑定：IK、瞄准、程序化动作 | 动画章 |

## 物理

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Physics Asset（物理资产） | 骨架的刚体和关节：布娃娃、物理动画 | 物理章 |
| Chain Preset（链预设） | 一串刚体的设置，比如尾巴或头发 | 物理章 |
| Physical Material（物理材质） | 摩擦和弹性 | 物理章 |
| Collision Settings（碰撞设置） | 什么和什么碰撞 | 物理章 |

## 输入

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Input Action（输入动作） | 玩家能做的一件事：移动、跳、攻击 | 输入章 |
| Input Context（输入上下文） | 哪些键触发哪些动作 | 输入章 |

## Gameplay 技能

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Gameplay Ability（Gameplay 技能） | 实体能做的一件事：一次攻击、一次闪避、一个法术 | 玩法框架章 |
| Ability Set（技能集） | 一起给出的技能和效果 | 玩法框架章 |
| Gameplay Effect（Gameplay 效果） | 对属性或标签的改变：伤害、增益、冷却 | 玩法框架章 |
| Attribute Set（属性集） | 实体拥有的数值：生命、耐力、攻击 | 玩法框架章 |
| Calculation（计算） | 算出一个值的图，比如伤害 | 玩法框架章 |
| Gameplay Cues（Gameplay 提示） | 为游戏事件播放的特效和声音 | 玩法框架章 |
| Combo Graph（连招图） | 哪个招式能接哪个 | [连招](../../../en/entitystudio/gameplay/combos/index.md) <!-- check: point this at the zh chapter 7 page once it is translated --> |

## AI

| 类型 | 是 | 详见 |
| --- | --- | --- |
| State Tree（状态树） | AI 的行为：一个个状态和它们之间的切换 | AI 章 |
| State Tree Node（状态树节点） | 状态树可以复用的任务或条件 | AI 章 |
| AI Sense（AI 感官） | AI 怎么看见、听见或用别的方式察觉 | AI 章 |
| Team Settings（队伍设置） | 谁是朋友、谁是敌人 | AI 章 |
| Targeting Presets（瞄准预设） | 技能或 AI 怎么选目标 | 玩法框架章 |

## 脚本

| 类型 | 是 | 详见 |
| --- | --- | --- |
| Script（脚本） | 在实体上运行的节点图 | 脚本章 |
| Move Graph（移动图表） | 用节点图写的自定义移动 | 移动章 |

## 其他

| 类型 | 是 |
| --- | --- |
| Colors（颜色） | 有名字的颜色，编辑器界面共用 |
| Prefab（预制体） | 一个实体：对象和组件。单独一个文件，在 `ldlib2/assets/es/prefabs/` 下，用 **File → New** 新建，不在资源面板里建 |
