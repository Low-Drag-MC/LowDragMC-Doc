# 场景视图

**场景**（Scene）显示正在编辑的预制体。在这里你可以从任意角度看它，移动、旋转、缩放它的对象。

## 移动视角

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/scene-camera.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/scene-camera.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/scene-camera.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/scene-camera.en.vtt" srclang="en" label="English">
</video>
</figure>

| 想要 | 做法 |
| --- | --- |
| 绕着模型转 | 在空白处按住左键拖动 |
| 平移 | 按住中键拖动 |
| 缩放 | 滚动滚轮 |
| 飞行 | 按住右键，再用 **W A S D** 移动，**E** 上升，**Q** 下降；移动鼠标看向别处 |
| 飞得更快 | 再按住 **Shift**，或者飞行时滚动滚轮 |

## 移动对象

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/scene-gizmos.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/scene-gizmos.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/scene-gizmos.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/scene-gizmos.en.vtt" srclang="en" label="English">
</video>
</figure>

在[层级](./hierarchy-and-inspector.md)里选中对象，选一个工具，然后拖动控制柄。拖动时，控制柄旁边会显示移动、旋转或缩放了多少。

| 按键 | 工具 | 拖动 |
| --- | --- | --- |
| **W** | 移动 | 箭头沿一个轴移动；小方块在两个轴组成的平面上移动 |
| **E** | 旋转 | 圆环绕一个轴旋转 |
| **R** | 缩放 | 手柄沿一个轴缩放 |
| **Q** | 无 | 隐藏控制柄 |
| **X** | 世界 / 自身 | 控制柄在世界坐标轴和对象自身的坐标轴之间切换 |

场景左上角的小工具栏上也有这几个工具。想把对象精确地放回原处，就在检视面板里输入它的 **Position**、**Rotation** 和 **Scale**。

## 场景顶部的工具栏

| 控件 | 作用 |
| --- | --- |
| **Persp** / **Ortho** | 透视或正交相机 |
| **Gizmos** | 哪些组件画辅助图形，见下文 |
| **View** | **Display Info**：角落里的信息。**Camera Preview**：在小窗口里显示预制体的相机看到的画面 |
| 绿色的 **Play** 按钮 | 在沙盒里运行预制体，见[仿真](./simulation.md) |

### Gizmos（辅助图形）

<figure>
<img src="/assets/entitystudio/editor/scene-gizmos-menu.webp" alt="展开的 Gizmos 菜单，Cameras 一项的 Visible 和 Show All">
<figcaption>每类辅助图形都有自己的 <b>Visible</b> 和 <b>Show All</b>。</figcaption>
</figure>

| 设置 | 关 | 开 |
| --- | --- | --- |
| **Visible** | 这一类不画，也点不到 | 画出选中对象的 |
| **Show All** | 只画选中对象的 | 画出所有对象的，点一下就选中它所属的对象 |

辅助图形包括相机、弹簧臂、灯光、碰撞体、刚体、世界 UI、各种 IK 和 Foot Placement：每个有形状值得看的组件各有一类。

### Display Info（信息显示）

场景左上角的信息：

| 行 | 意思 |
| --- | --- |
| `fps`、`anim … ms` | 游戏的帧率，以及这个预览的姿势计算花了多久 |
| `tris`、`verts` | 画出的三角形和顶点数 |
| `mesh`、`bones` | 画出的网格体数，以及骨架里的骨骼数 |
| `particles` | 粒子数，有粒子时才显示 |
