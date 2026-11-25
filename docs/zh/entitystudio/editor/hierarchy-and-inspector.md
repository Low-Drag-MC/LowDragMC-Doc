# 层级与检视面板

**层级**（Hierarchy）是预制体的对象树。**检视面板**（Inspector）显示选中的对象：它自己的设置和它的组件。

## 层级

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/hierarchy.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/hierarchy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/hierarchy.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/hierarchy.en.vtt" srclang="en" label="English">
</video>
</figure>

| 想要 | 做法 |
| --- | --- |
| 加一个对象 | 右键它的父对象 → **Add Child Object** |
| 改名 | 选中它，在检视面板顶部的 **Name** 里输入 |
| 移到另一个对象下面 | 把它的行拖到另一行上 |
| 移到另一个对象的前面或后面 | 拖到另一行的上边缘或下边缘 |
| 复制一份 | 右键 → **Duplicate** |
| 复制到另一个对象下面 | 右键 → **Copy**，再右键新的父对象 → **Paste as Child** |
| 删除 | 右键 → **Remove Object** |
| 编辑时暂时藏起来 | 行首的眼睛。只在编辑器里隐藏，预制体本身不变 |
| 找到它 | 在树上方的搜索框里输入 |

挂在骨骼下的对象会随着模型的动画跟着那根骨骼动：帽子放在 `head` 下，剑放在 `grip_r` 下。

搜索框按名字的一部分查找，不分大小写。`body > hand` 找 `body` 下面某处的 `hand`；`/arm_[lr]/` 是正则表达式。

从资源面板把模型或预制体拖到某一行上，它就放在那一行下面。放在另一个预制体里的预制体还有一个 **Prefab** 子菜单（打开、应用、还原、解包），在预制体那一章讲。

## 检视面板

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/inspector.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/inspector.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/inspector.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/inspector.en.vtt" srclang="en" label="English">
</video>
</figure>

### 对象自己的几行

| 行 | 是 |
| --- | --- |
| **Name** | 对象的名字 |
| **Enabled** | 关掉后，这个对象和它下面的一切都不工作 |
| **Visible** | 关掉后，这个对象和它下面的一切都不画 |
| **Worn As** | 只在预制体的根对象上：没人指定时预制体怎么穿，见[仿真](./simulation.md#play-as-player) |
| **Position**、**Rotation**、**Scale** | 对象相对父对象的位置、旋转和缩放 |

### 组件

每个组件先是一个标题栏，下面是它的设置。

| 标题栏上的 | 作用 |
| --- | --- |
| 开关 | 启用或停用这个组件 |
| 名字 | 点一下折叠或展开它的设置 |
| **⋯** | **Move Up**（上移）、**Move Down**（下移）、**Remove Component**（移除组件） |

设置旁边的 **?**：鼠标停在上面会显示说明。

### 添加组件

<figure>
<img src="/assets/entitystudio/editor/add-component.webp" alt="分组的 Add Component 列表，带搜索框">
<figcaption>检视面板底部的 <b>Add Component</b>。</figcaption>
</figure>

输入文字筛选列表，然后双击一个组件；或者用方向键选中，按 **Enter**。

## 历史

每一步改动都记在检视面板旁边的 **History**（历史）标签里。

| 想要 | 做法 |
| --- | --- |
| 撤销 | **Ctrl+Z** |
| 重做 | **Ctrl+Y** 或 **Ctrl+Shift+Z** |
| 回到任意一步 | 在历史里点那一步 |

历史保留最近 20 步。
