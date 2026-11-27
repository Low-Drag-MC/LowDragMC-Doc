# 编辑器

编辑器是你搭预制体、试预制体的地方。这一章讲编辑器本身：怎么看、怎么选、怎么改、怎么试、怎么查问题、怎么按自己的习惯摆。全章沿用[第一个实体](../getting-started/first-entity.md)里做的 `my_first_entity`。

## 工作循环

```mermaid
flowchart LR
    A[编辑预制体] --> B[Play]
    B --> C[在沙盒里试]
    C --> D[Stop]
    D --> A
    A --> E[保存]
    E --> F[放进你的世界]
```

| 步骤 | 发生什么 | 页面 |
| --- | --- | --- |
| 编辑 | 在场景、层级和检视面板里改对象和组件 | [场景视图](./scene-view.md)、[层级与检视面板](./hierarchy-and-inspector.md) |
| Play | 预制体在编辑器里的一个沙盒世界中运行 | [仿真](./simulation.md) |
| Stop | 沙盒消失，真实世界从头到尾没被碰过 | [仿真](./simulation.md) |
| 保存 | 预制体可以用命令生成或穿上了 | [第一个实体](../getting-started/first-entity.md#_6-在你的世界里生成) |

## 想做什么，去哪页

| 你想 | 看 |
| --- | --- |
| 绕着模型看，移动、旋转对象 | [场景视图](./scene-view.md) |
| 增删、移动、隐藏对象；加组件、改设置；撤销 | [层级与检视面板](./hierarchy-and-inspector.md) |
| 不离开编辑器就试预制体 | [仿真](./simulation.md) |
| 游戏运行时看一个组件在做什么 | [调试器](./debugger.md) |
| 改快捷键、面板布局或编辑器大小 | [设置、布局与快捷键](./settings-and-shortcuts.md) |

## 文档

编辑器一次打开一个文档。**File → New** 新建，**File → Open** 和 **File → Save** 管其余的。

| 文档 | 新建时从 | 是 |
| --- | --- | --- |
| 预制体（Prefab） | **Empty**（空），或 **Player (Built-in Template)**（内置玩家模板） | 一种实体，就像教程里做的那样 |
| 场景（Scene） | **Empty**（空），或 **From the Current World**（从当前世界） | 由预制体摆放组成的一处地方 |

## 资产编辑器以标签页打开

<figure>
<img src="/assets/entitystudio/editor/asset-editor-tab.webp" alt="材质的编辑器作为标签页开在场景旁边">
<figcaption>双击材质（2），它的编辑器以标签页打开（1）。</figcaption>
</figure>

| # | 是 |
| --- | --- |
| 1 | 中间区域的标签：场景、游戏视图，以及你打开的每个资产的编辑器 |
| 2 | 资源面板里的一个资产：双击打开它的编辑器 |

材质、动画片段、动画蓝图等资产各有自己的编辑器。来自导入文件或 ES 自带的资产是只读的；它们的编辑器里有 **Create Editable Copy**（或 **Make Copy**），复制一份你能改的。
