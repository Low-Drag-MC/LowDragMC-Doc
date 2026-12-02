# 编辑器里的摄像机

玩之前就能看到预制体的摄像机：场景会画出臂和镜头将会在哪里，**Camera Preview**（摄像机预览）显示镜头看到的画面。玩的时候，调试器会告诉你哪个摄像机在负责、臂在做什么。这一页讲这三样。

## Gizmos

场景的 **Gizmos**（辅助图形）菜单里两者各有一项，带着各自的 **Visible** 和 **Show All** 开关（见[场景视图](../../editor/scene-view.md#gizmos（辅助图形）)）。默认两者都会为选中的对象画出来。

| 项 | 画出 |
| --- | --- |
| **Cameras**（摄像机） | 镜头：一个小方块，带一个指向它看的方向的鼻子。选中时还会画出它的视锥体，用游戏的视场角、按游戏窗口的形状画；开着 **Constrain Aspect Ratio**（锁定画幅）时按底片的形状。以及它挂在什么上面：它的 Spring Arm（弹簧臂）；没有臂时是 Minecraft 自己的：从对象往上到眼睛，再往后 4 格。**Perspective**（人称）为 **First Person**（第一人称）的摄像机，画在第一人称会把它放的地方（头部骨骼上的摄像机就画在头上），而不是往后 4 格；**Any**（任意）或 **Third Person**（第三人称）的，画在第三人称会把它放的地方 |
| **Spring Arms**（弹簧臂） | 臂：从它的对象往上到它出发的眼睛处（一个十字：支点，也是它上面的第一人称摄像机所在的地方），再往后到它的末端（一个小一点的十字：对象下面的一切挂着的地方） |

选中的那个画成黄色，其他的画成蓝色。**Show All** 开着时，点一个镜头或支点就会选中它的对象。

两者都画在游戏会放它们的地方，前提是身体静止站在预制体的原点、面朝模型面朝的方向、平视前方（或者在摄像机的[俯仰限制](./camera-component.md#俯仰限制)允许的范围内尽量平视）。身体的眼睛在它的 **Body Shape**（身体形状）的站立眼睛高度；没有 Body Shape 时，是玩家的 1.62。

## Camera Preview

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/camera-preview-overlay.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/camera-preview-overlay.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/camera-preview-overlay.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/camera-preview-overlay.en.vtt" srclang="en" label="English">
</video>
<figcaption>把 <code>follow_camera</code> 的预览挪到左上角、调好大小并钉住；然后 <code>fp_camera</code> 的预览出现在第一个留下的位置，它是为 <b>First Person</b> 做的，底栏给出第一人称层的角度，它的镜头画在眼睛处。</figcaption>
</figure>

选中一个带着正在运行的 **Camera**（摄像机）的对象，场景的一角就会出现一个小窗口，显示这个摄像机在游戏里看到的画面。你做的每一处修改它都会立刻跟上：臂的长度和偏移、Camera 对象自己的位置和倾斜、翻滚、视场角。

| 部分 | 显示 |
| --- | --- |
| 画面 | 身体静止站在原点时游戏的视角，在棋盘格地板上，按游戏窗口的形状（取景框是别的形状时，周围是黑的）。开着 **Constrain Aspect Ratio** 时，画面在里面保持底片的形状，带着游戏里那样的黑边。身体按游戏在那个人称视角下的画法来画，包括每个渲染器的 **Perspective** 设置 |
| **Third Person** / **First Person** / **Third Person (Front)**（第三人称（正面）） | 显示的人称视角。设成 **Any** 的摄像机，有一个按钮按 **F5** 的顺序轮流切换 **First Person**、**Third Person** 和 **Third Person (Front)**。设成 **Third Person** 的，按钮在背后和正面之间切换。**First Person** 的摄像机只显示那个词 |
| 视场角 | 镜头画画面用的角度：设了 **Focal Length**（焦距）时用它的，否则用 **Field Of View**（视场角）的（`FOV 90°`），两者都是 0 时为 `FOV 70° (the player's)`。第一人称下，旁边还有第一人称层的角度：`· first-person layer 70°` |
| 取代画面的文字 | `First Person: looked through fp_camera, not this camera`：在这个人称视角下，游戏用的是预制体的另一个摄像机，所以这个摄像机在那里永远看不到 |

第一人称下，画面按游戏的画法来画：先在世界里画设为 **World**（世界）的东西，再在它前面、用摄像机的 **First Person Field Of View**（第一人称视场角）画设为 **First-Person Layer**（第一人称层）的东西，**Hidden In First Person**（第一人称时隐藏的骨骼）里的骨骼会缩没。

### 窗口

| 想要 | 做法 |
| --- | --- |
| 移动它 | 拖它的标题栏（对象的名字）。场景改变大小时，它会靠向最近的角 |
| 调整大小 | 拖它的边 |
| 折叠成只剩标题 | 标题栏左边的箭头，或者双击标题栏 |
| 选中别的东西时也让它留着 | 标题栏右边的图钉：钉住时亮绿色。再点一次就松开 |
| 关掉预览 | 场景工具栏上的 **View → Camera Preview**。默认开着 |

它的位置和大小会被记住，用在你下一个选中的摄像机上。第一次出现在右下角。图钉不会被记住。

### 预览显示不了的

| | |
| --- | --- |
| 景深 | 没有模糊：在游戏里试 |
| 墙、延迟、鼠标 | 身体静止站着、平视前方，脚下是向四周各延伸 16 格的棋盘格地板；没有可以撞上的世界 |
| 第一人称下的特效 | 不管它们的 **Perspective** 怎么设，都会显示 |
| Minecraft 的手 | 第一人称画面里不画 |

## 在游戏里试

**Play as Player**（作为玩家玩，见[仿真](../../editor/simulation.md#play-as-player)），然后按 **F5** 轮流看三种视角。要调整运行中的摄像机：

| 方式 | |
| --- | --- |
| **Runtime**（运行时）标签 | 展开你的身体，选中 `camera_boom` 或 `follow_camera`，修改它的设置。在 Runtime 顶部选 **This Client**（本客户端）：摄像机是在你的游戏里摆放的，服务端的副本改了也不会改变你看到的东西。仿真停止时修改会丢失 |
| 运行中保存 | 在场景里修改预制体并保存：运行中的副本会立刻按它重建。见[运行中修改预制体](../../editor/simulation.md#运行中修改预制体) |

<!-- check: verify that changing a running Spring Arm or Camera in the Runtime tab (This Client) changes the view at once -->

## 调试器

**Camera** 和 **Spring Arm** 组件各有一个调试页：在 **Runtime** 标签里（双击组件）、在 `/es debugger` 窗口里，以及 **F3 + E** 上的一行。见[调试器](../../editor/debugger.md)。只有透过这个身体看的那个游戏才有视角：在别人的身体上，两者都显示 `not looked through here — only the client looking through it has a view`，**F3 + E** 什么都不显示。

<figure><img src="/assets/entitystudio/movement/camera-debugger.webp" alt="调试器窗口的两个标签，上下排列，第三人称、背对一堵墙。follow_camera 的 Camera：View，in charge，view target Dev，third person on the arm body > Root > camera_boom；Point of view 在 -31.15, -57.76, 15.94，yaw -180.0 pitch 15.0 roll -0.0，fov the player's (70)；Limits，view pitch 15.0 within [-90.0, 90.0]。camera_boom 的 Spring Arm：Reach 3.07 → 1.79 blocked；Aim yaw 180.0 pitch 15.0 (rotation lag 10/s)；Pivot on the body"><figcaption>调试器里 <code>follow_camera</code> 的 <b>Camera</b> 标签和 <code>camera_boom</code> 的 <b>Spring Arm</b> 标签，背对墙一格半：臂想伸到 3.07（它的 3 加上插槽偏移），墙把它挡在了 1.79。</figcaption></figure>

### Camera 这一栏

| 行 | 意思 |
| --- | --- |
| `in charge  view target …` | 这个摄像机为那个身体摆放了这一帧。身体不是你的时显示 `(handed the view, or spectated)` |
| `third person  on the arm camera_boom` | 人称视角，以及镜头挂在什么上面。第一人称下显示 `(folded)`。没有臂时：`no arm — at the eyes`、`no arm — on its object`，或 `vanilla's own third person pulls it back` |
| **Point of view** | 这一帧从哪里画出来的，以及它的偏航、俯仰和翻滚 |
| `fov 90  (the camera's)` / `fov the player's (70)` | 视场角那一行的值，或者玩家自己的设置 |
| **Limits** | 视角的俯仰在摄像机的限制以内（`within`），或者被固定在某个限制上（`held at`）；叠在指向之上的翻滚；没有臂的摄像机显示 `follows the view` 或 `a fixed shot — looks down its object's -Z` |
| `ignored: another camera on this body is in charge — …` | 红色显示：同一个人称视角的第二个摄像机。只用第一个 |
| `for first person: not used in this perspective` | 另一个人称视角的摄像机，等着按 **F5** |
| `for any perspective: this one has its own camera — …` | 设成 **Any** 的摄像机，而这个人称视角有它自己的摄像机 |

### Spring Arm 这一栏

| 行 | 意思 |
| --- | --- |
| **Reach** `3.00  clear` | 它想伸多远，单位是格，以及没有东西挡着 |
| **Reach** `3.00 → 1.10  blocked` | 世界把它挡短了，停在 1.10 |
| **Reach** `(collision test off)`、`folded — first person` | 没有撞墙检测；或者折到了它的支点上 |
| **Aim** `yaw … pitch …` | 让它指向哪里。有 **Rotation Lag**（旋转延迟）时，落后期间显示 `→ …  catching up` |
| **Pivot** `on the body` | 它从哪里出发。有 **Position Lag**（位置延迟）时显示 `0.42 behind the body`，被 **Lag Max Distance**（延迟最大距离）拦住时显示 `held at the max …` |
| `the camera in charge does not hang off this arm — it is not placed` | 视角来自另一个摄像机，所以这根臂不会被摆放 |

在 **F3 + E** 上，摄像机给出一行（`in charge  third person on its arm  fov the player's 70`），臂给出它的 **Reach** 那一行。
