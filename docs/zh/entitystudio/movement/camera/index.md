# 摄像机

玩家透过一个身体往外看时看到什么，由这个身体穿着的预制体上的两个组件决定：**Camera**（摄像机）是镜头，**Spring Arm**（弹簧臂）是把镜头架在身体后面的那根臂。这一页讲每种搭法能得到什么、一个身体带着好几个摄像机时用哪一个，以及每一部分在哪一页讲。

## 三种搭法

| 预制体里有 | 第一人称 | 第三人称（**F5**） | 用在 |
| --- | --- | --- | --- |
| 没有 **Camera** | Minecraft 自己的视角 | Minecraft 自己的视角 | 原版摄像机就够用的任何东西 |
| 只有一个 **Camera** | 在眼睛处（或者正好在它的对象上，见[锚点](./camera-component.md#镜头在哪里)） | Minecraft 自己往后拉：沿镜头往后 4 格 | 只改镜头：视场角、翻滚、黑边、景深。**F5** 和原来一样 |
| 一个 **Spring Arm**，它的对象的子对象上有一个 **Camera** | 臂折起来：镜头在臂的起点，也就是眼睛处 | 在臂的末端：你自己的跟随摄像机，有长度、肩部偏移、延迟和撞墙检测 | 角色：越肩视角、俯视视角、沉稳的跟随摄像机 |

两个组件都在 **Add Component → Rendering**（渲染）里。一个对象上每种最多一个。

## 越肩摄像机是怎么搭的

```mermaid
flowchart LR
    B[身体的眼睛] --> A[camera_boom：Spring Arm]
    A --> E[臂的末端]
    E --> C[follow_camera：Camera]
```

<figure>
<img src="/assets/entitystudio/movement/camera-hierarchy.webp" alt="my_character 的层级：Root、es_player、+ camera_boom，以及它下面选中的 follow_camera。场景里用黄色画出一条线：从身体的脚往上到眼睛处的十字，再往后越过右肩，到摄像机的方框和取景框">
<figcaption><code>camera_boom</code> 在根对象下面，<code>follow_camera</code> 在它下面，处于选中状态（<code>+</code> 标出变体新加的对象）。场景画出了这根臂：从对象往上到眼睛，再往后到臂的末端，摄像机的取景框就在那里。</figcaption>
</figure>

| 对象 | 组件 | 作用 |
| --- | --- | --- |
| `camera_boom`，根对象的子对象 | **Spring Arm** | 从身体的眼睛出发，指向玩家看的方向，往后伸，有墙挡着时缩回来。它的对象下面的一切都挂在它的末端 |
| `follow_camera`，`camera_boom` 的子对象 | **Camera** | 镜头，在臂的末端。它自己的 Position 和 Rotation 从那里移动和倾斜镜头 |

具体步骤见[弹簧臂](./spring-arm.md#搭一个越肩摄像机)。要能从里面看到自己的身体、在头上再放第二个摄像机，见[第一人称与第三人称](./first-and-third-person.md)。

## 用哪个摄像机

摄像机跟着玩家正在透过它看的那个东西：几乎总是他们自己的身体，也可能是他们旁观的玩家，或者过场把视角交给的某个身体。在这个身体穿着的摄像机里：

| 规则 | |
| --- | --- |
| 只算正在运行的 | 关掉的摄像机，或者在关掉的对象上的摄像机，会被跳过。开关摄像机是换镜头的一种办法 |
| 先用为这个人称视角做的 | **Perspective**（人称）是玩家当前人称视角（**First Person** 或 **Third Person**）的摄像机，优先于设成 **Any**（任意）的。**Any** 服务于没有自己摄像机的那个人称视角 |
| 穿着好几个预制体 | 先问用来移动身体的那个（**Replace** 或 **Moves Only**），再按穿上的顺序问其他的 |
| 在同一个预制体里 | 层级顺序里的第一个 |
| 同一个人称视角有两个 | 第一个生效，第二个被忽略。除了[调试器](./in-the-editor.md#调试器)，没有任何地方会提示 |
| 一个都没有 | 视角是 Minecraft 的 |

不管预制体怎么穿，摄像机都起作用：穿成 **Skin** 时由 Minecraft 移动身体，Spring Arm 照样跟着视角。

::: info 只在玩家自己的游戏里
摄像机从不通过网络发送。每个玩家的游戏根据自己透过去看的身体摆放自己的视角，服务端根本没有视角。用脚本改摄像机，只改这个脚本所运行的那一份副本，见[脚本、抖动与镜头切换](./scripts-and-shakes.md#在哪里改)。
:::

## 在哪一页讲

| 你想要 | 去读 |
| --- | --- |
| 跟随摄像机：越肩、俯视、带延迟 | [弹簧臂](./spring-arm.md) |
| 视场角、按焦距缩放、黑边、景深、翻滚、俯仰限制 | [摄像机组件](./camera-component.md) |
| 能从里面看到的身体、它自己的第一人称摄像机、手和物品 | [第一人称与第三人称](./first-and-third-person.md) |
| 玩之前先看到摄像机，玩的时候检查它 | [在编辑器里](./in-the-editor.md) |
| 用脚本改摄像机、让它抖动，或者切到另一个摄像机 | [脚本、抖动与镜头切换](./scripts-and-shakes.md) |

## ES 里没有的

| | |
| --- | --- |
| 自由环绕的摄像机 | 没有：臂总是跟着玩家看的方向，或者它的对象指的方向 |
| 越肩视角用的准星，从屏幕中间瞄准 | 只有技能有：摄像机跟着视角转时，**Wait Target Data**（等待目标数据）放出的目标 Actor 瞄准准星下的东西，见 [Wait Target Data](../../../../en/entitystudio/gameplay/targeting.md#wait-target-data)<!-- check: point this at the zh chapter 7 page once it is translated -->。Minecraft 自己的点击仍然从身体的眼睛瞄准 |
| 预制体没有第一人称摄像机时，**F5** 跳过第一人称 | 没有：**F5** 总是轮流经过全部三个视角 |
| 在序列之外从一个摄像机混合到另一个 | 没有：切换摄像机就是硬切。混合是序列的 [Camera Cuts](./scripts-and-shakes.md#只有序列能做的)（镜头切换） |
