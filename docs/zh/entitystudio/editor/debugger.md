# 调试器

调试器显示一个 ES 实体身上每个组件此刻在做什么，游戏运行时随时能看：动画播到哪个片段、播了多久，移动模式和速度，技能和它们的标签，状态树处在哪个状态。

## 三个入口

| 入口 | 打开的是 | 什么时候用 |
| --- | --- | --- |
| `/es debugger` | 一个独立窗口，放在游戏旁边 | 在自己的世界里玩，把调试器放在第二块屏幕上 |
| 编辑器的 **Runtime** 面板 | 同一套面板，在编辑器里 | 仿真预制体时 |
| **F3 + E** | 叠在游戏画面上的摘要，不开窗口 | 什么都不想打开，快速看一眼 |

## 在编辑器里

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/debugger-runtime.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/debugger-runtime.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/debugger-runtime.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/debugger-runtime.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 开始[仿真](./simulation.md)。
2. 在 **Runtime** 里展开一个实体：先是它穿着的预制体，再是里面的对象，再是它们的组件。
3. 双击一个组件。它的调试页以标签的形式开在检视面板旁边。

想开几个开几个，每个都是单独的标签。

## 调试器窗口

<figure>
<img src="/assets/entitystudio/editor/debugger-window.webp" alt="调试器窗口，打开着一个实体的 Animation 组件">
<figcaption><code>/es debugger</code>，打开着那个走路实体的 Animation 组件。</figcaption>
</figure>

`/es debugger` 打开一个单独的窗口，用法一样：左边列出整个世界，从每个实体一直到它的组件；双击组件打开它。磁铁按钮让窗口保持在游戏上面。

窗口里只列出有调试界面的组件。

## F3 + E

<figure>
<img src="/assets/entitystudio/editor/debug-overlay.webp" alt="叠在游戏上的 F3 + E 摘要，描述穿着的预制体的 Animation 组件">
<figcaption>穿着 <code>my_first_entity</code>：角落里的卡片就是它的 Animation 组件。</figcaption>
</figure>

按住 **F3** 再按 **E**，打开或关闭这份摘要。它显示你自己这个 ES 实体，以及准星对着的那个，每个组件几行。实体要有能被打中的东西（身体形状或碰撞体），准星才对得上它。

## 哪些组件有调试界面

| 系统 | 组件 |
| --- | --- |
| 动画 | Animation、Animation Blueprint（连同它的 Control Rig） |
| 移动 | Character Movement、Motion Warping |
| 输入与相机 | Player Input、Input Context、Controller、Camera、Spring Arm |
| 技能 | Ability System |
| 物理 | Collider、Rigid Body、Physics Constraint |
| AI | AI Perception、State Tree |
| 逻辑 | Script |
| UI | HUD、World UI |

每个系统的调试页显示什么，在各自那一章讲。
