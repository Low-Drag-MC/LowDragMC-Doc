# 编辑器导览

编辑器的每个部分叫什么。[编辑器](../editor/)章会逐个深入讲。

<figure>
<img src="/assets/entitystudio/getting-started/editor-tour-numbered.webp" alt="标出六个区域的 EntityStudio 编辑器">
<figcaption>打开着<a href="./first-entity.html">第一个实体</a>里那个预制体的编辑器。</figcaption>
</figure>

| # | 区域 | 用来 |
| --- | --- | --- |
| 1 | 菜单栏 | **File**：新建、打开、保存、设置、退出。**View**：编辑器的窗口大小。 |
| 2 | 层级（Hierarchy） | 当前预制体里的对象。旁边的 **Runtime（运行时）** 和 **Runtime Settings（运行时设置）** 标签用于运行中的世界。 |
| 3 | 场景 / 游戏（Scene / Game） | **场景**显示预制体，可以绕着它看。**游戏**显示你按 Play 后正在运行的世界。 |
| 4 | Play | 不离开编辑器，在一个运行中的世界里试预制体。 |
| 5 | 检视面板 / 历史（Inspector / History） | **检视面板**：选中对象的组件和设置。**历史**：能撤销的操作。 |
| 6 | 资源面板（Resources） | 你的资产，每种一页，在左边一列按分组排列。 |

面板可以拖动标签，停靠到别的位置。

## 日常操作

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/editor-tour.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/editor-tour.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/editor-tour.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/editor-tour.en.vtt" srclang="en" label="English">
</video>
</figure>

| 想要 | 做法 |
| --- | --- |
| 转动视角 | 在场景里拖动 |
| 缩放 | 在场景里滚动滚轮 |
| 选中对象 | 在层级里点它 |
| 改设置 | 在检视面板里改 |
| 撤销 | Ctrl+Z |
| 保存 | File → Save |

## 文档

编辑器一次处理一个文档，用 **File → New** 新建：

| 文档 | 是 |
| --- | --- |
| 预制体（Prefab） | 一种实体，就像教程里做的那样 |
| 场景（Scene） | 由预制体摆放组成的一处地方 |

## 下一步

如果你熟悉 Unity 或 Unreal，[概念对照](./coming-from-other-engines.md)把它们的名词对到 ES 上。否则，入门章就读完了。
