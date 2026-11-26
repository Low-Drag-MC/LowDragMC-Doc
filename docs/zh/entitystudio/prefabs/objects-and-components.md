# 对象与组件

对象是树上的一个位置；它的组件是它做的事。这一页讲怎么开关它们、添加组件、哪些组件能放在一起，以及每个组件跑在游戏的哪一端。选中、改名和移动对象见[层级与检视面板](../editor/hierarchy-and-inspector.md)。

## 开关

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/switches.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/switches.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/switches.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/prefabs/switches.en.vtt" srclang="en" label="English">
</video>
</figure>

| 开关 | 在哪 | 关掉表示 | 存进预制体 |
| --- | --- | --- | --- |
| 组件开关 | 组件的标题栏上 | 这个组件什么都不做：不 tick、不播动画、不画 | 是 |
| **Visible**（可见） | 检视面板里对象自己的几行 | 这个对象和它下面的一切都不画。它照样运行，该带着动的东西照样带着动 | 是 |
| **Enabled**（启用） | 检视面板里对象自己的几行 | 这个对象和它下面的一切都停下：它们身上的每个组件都什么都不做 | 是 |
| 眼睛 | 层级里每一行的开头 | 编辑时藏起来，好看到它后面的东西 | 否，只在这次编辑中有效 |

::: tip
关掉移动组件，实体会交还给 Minecraft 自己的移动，而不是冻在原地。
:::

## 组件

<figure>
<img src="/assets/entitystudio/prefabs/component-bar.webp" alt="检视面板里一个组件的标题栏：折叠箭头、图标、开关、名字和 ⋯ 按钮">
<figcaption>组件的标题栏。</figcaption>
</figure>

| 从左到右 | 作用 |
| --- | --- |
| 箭头和名字 | 折叠或展开设置。鼠标停在名字上可以看这个组件做什么 |
| 开关 | 启用或禁用它 |
| **⋯** | **Move Up**（上移）、**Move Down**（下移）、**Remove Component**（移除组件）。在嵌套预制体上还有 **Revert**（还原）和 **Apply**（应用），见[嵌套预制体](./nested-prefabs.md#覆盖) |

### 添加组件

<figure>
<img src="/assets/entitystudio/prefabs/add-component-collider.webp" alt="在 Add Component 里搜索 collider：Hurt Box、Shield、Attack Volume 和 Trigger，列表旁边是说明">
<figcaption><b>Add Component</b>，搜索 <code>collider</code>。左边的面板说明选中的那一行。</figcaption>
</figure>

检视面板底部的 **Add Component**（添加组件）按分类列出所有组件：Rendering（渲染）、Animation（动画）、Movement（移动）、Collision（碰撞）、Control（控制）、Gameplay（玩法）。输入文字搜索，单击一行看说明，双击添加。

| 列表里 | 表示 |
| --- | --- |
| 下面还有几行的组件 | 同一个组件的几种现成配置。**Collider**（碰撞体）有 **Hurt Box**（受击盒）、**Shield**（盾牌）、**Attack Volume**（攻击体积）和 **Trigger**（触发器）几种 |
| 列表里没有的组件 | 这个对象不能加它，见下面的规则 |
| **One per object**（每个对象只能一个） | 同一个对象上不能再加第二个 |
| **Client only**（只在客户端） | 它只存在于你玩的游戏里，服务端上没有 |
| **Adds … too**（同时添加……） | 它需要的其他组件会一起加上 |

组件加进来时是折叠的。下面是加一个组件并设置好的例子，一把由 **Item Renderer**（物品渲染器）画出来的剑：

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/make-sword.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/make-sword.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/make-sword.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/prefabs/make-sword.en.vtt" srclang="en" label="English">
</video>
</figure>

1. **File → New → Prefab → Empty**（新建空预制体）。选中它的根对象，命名为 `sword`。
2. **Add Component**，搜索 `item`，双击 **Item Renderer**。
3. 展开 **Item**（物品），点一下物品，输入 `diamond_sword`，再点 **Diamond Sword**（钻石剑）。
4. 把 **Display Context**（显示上下文）设成 **Held**（持有）：剑按手里拿着的样子画。
5. **File → Save**，命名为 `sword`。从现在起它就是 `es:sword`；[嵌套预制体](./nested-prefabs.md)会把它放到手里。

### 规则

| 规则 | 哪些组件 |
| --- | --- |
| 每个对象只能一个 | Skinned Mesh Renderer、Mesh Renderer、Animation Blueprint、Character Movement、Player Skin、Body Shape、Player Input、Controller、AI Controller、Path Following、Nav Mover、AI Perception、AI Perception Stimuli Source、Camera、Spring Arm、Ability System、Rigid Body、Motion Warping、World Reticle，以及三种目标 Actor |
| 每个对象只能有一个动画来源 | **Animation**（动画）和 **Animation Blueprint**（动画蓝图）都会给骨架摆姿势：一个对象只能有其中一个 |
| 一起加上 | **Player Input**（玩家输入）会带上 **Input Context**（输入上下文）和 **Controller**（控制器）。**AI Controller**（AI 控制器）会带上 **Path Following**（路径跟随）和 **Nav Mover**（导航移动） |

其他组件在一个对象上想加几个都行：好几个碰撞体、好几个物品渲染器。

组件会在同一个实体上找和它配合的其他组件：**Animation Blueprint** 读它所在实体的 **Character Movement**（角色移动），**Spring Arm**（弹簧臂）带着它下面的 **Camera**（摄像机）。一个组件需要另一个组件时，它的说明里会写。

## 服务端和客户端

世界跑在服务端上，单人游戏也一样；每个玩家的游戏是一个客户端。每个组件都知道自己在哪一端，所以预制体不用额外设置就能在多人游戏里用。写脚本时，或者想知道为什么别人看不到某样东西时，这一点才要紧。

| 运行在 | 组件 |
| --- | --- |
| 在客户端上画 | 所有渲染器、World UI、HUD、Light、Camera、Spring Arm、Player Skin。Photon FX Player 只存在于客户端 |
| 服务端 | AI Controller、Path Following、各种 Nav 组件、AI Perception、Boss Bar、Radius Target Actor、Radial Force、Sequence Player。State Tree 默认在服务端 |
| 两端都有 | Collider、Script、Rigid Body、Physics Constraint、Physical Animation、Motion Warping。Character Movement：客户端预测，服务端纠正。Ability System：服务端决定，同步给客户端 |
| 分开 | Animation Blueprint：事件图表在客户端运行，服务端让蒙太奇保持同步 |
| 只在操控它的玩家那里 | Input Context、World Reticle、追踪类目标 Actor |

完整列表见[组件](./components.md)。
