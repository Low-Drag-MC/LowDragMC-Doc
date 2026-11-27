# 弹簧臂

**Spring Arm**（弹簧臂）是第三人称摄像机挂着的那根臂：它从身体的眼睛出发，指向玩家看的方向，往身体后面伸，宁可缩回来也不让摄像机穿进墙里。它的对象的子对象上的 **Camera**（摄像机）就在它的末端。这一页先给 `my_character` 搭一个越肩摄像机，再依次讲臂是怎么摆放的、每一行设置、墙、延迟和常用设置。

## 搭一个越肩摄像机

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/spring-arm-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/spring-arm-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-setup.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-setup.en.vtt" srclang="en" label="English">
</video>
<figcaption>下面的步骤：带 <b>Spring Arm</b> 的 <code>camera_boom</code>，它下面带 <b>Camera</b> 的 <code>follow_camera</code>，把预览钉住，然后设臂的数值，预览随之变化。</figcaption>
</figure>

在[本章开头做的](../first-character.md)角色 `my_character` 上：

1. 在层级里右键根对象（最上面那一行）→ **Add Child Object**（添加子对象），改名为 `camera_boom`。它的 **Position**（位置）保持 0：这样臂就从 Minecraft 自己的摄像机所在的地方出发，也就是眼睛处。
2. 选中 `camera_boom`，然后 **Add Component → Spring Arm**。
3. 右键 `camera_boom` → **Add Child Object**，改名为 `follow_camera`，再给它 **Add Component → Camera**。选中它时，场景的一角会出现 [Camera Preview](./in-the-editor.md#camera-preview)（摄像机预览）。点预览上的图钉，这样选中臂的时候它也不会消失。
4. 回到 `camera_boom`，设置 Spring Arm 的这几行：

   | 行 | 值 | 为什么 |
   | --- | --- | --- |
   | **Target Arm Length**（目标臂长度） | 3 | 比 Minecraft 的 4 近一点 |
   | **Socket Offset**（插槽偏移） | (0.6, 0.3, 0) | 末端往右移 0.6、往上移 0.3：身体偏在画面左边 |
   | **Rotation Lag**（旋转延迟） | 10 | 摄像机稍稍落后于鼠标。要精确瞄准就保持 0，见[延迟](#延迟) |

5. 保存，然后 **Play as Player**（作为玩家玩）。按 **F5** 切到第三人称。

::: warning 给臂一个它自己的对象
臂的对象下面的一切都挂在臂的末端。把 Spring Arm 放在根对象上，整个模型都会被带到臂的末端去。编辑器不会拦着你。
:::

## 臂是怎么摆放的

每一帧，在透过这个身体看的那个玩家的游戏里，按这个顺序：

```mermaid
flowchart LR
    E[眼睛] --> P[支点]
    P --> A[指向]
    A --> R[往后伸]
    R --> W[撞墙检测]
    W --> N[末端]
    N --> C[摄像机]
```

| 步骤 | 由什么组成 | 第一人称时 |
| --- | --- | --- |
| 眼睛 | Minecraft 放它自己摄像机的位置：身体的眼睛高度，潜行时会降低 | 一样 |
| 支点 | 眼睛，再按臂对象的 **Position**（跟着身体转）和 **Target Offset**（目标偏移，不跟着转）移动。**Position Lag**（位置延迟）让它缓动 | 一样：第一人称的镜头就在这里 |
| 指向 | 玩家看的方向；**Follow View Rotation**（跟随视图旋转）关掉时，是臂的对象指的方向。每个轴都可以用 **Inherit** 开关固定住。**Rotation Lag** 让它缓动。在 **F5** 的正面视角里，指向会掉过头来，回头看身体 | 一样：第一人称视角沿着这个指向看 |
| 往后伸 | 从支点沿着指向往后伸 **Target Arm Length**，再横向移动 **Socket Offset**，两者都乘以身体的缩放 | 跳过：臂折到它的支点上 |
| 撞墙检测 | **Do Collision Test**（进行碰撞测试）开着时，臂会缩短到世界挡住它的地方 | 跳过 |
| 末端 | 臂最终到达的地方 | 支点 |
| 摄像机 | 子对象上的 Camera 挂在这里，再按它自己对象的 **Position** 和 **Rotation**（旋转）移动和倾斜 | Camera 在支点上，沿着指向看；它对象自己的 Position 和 Rotation 不起作用 |

## 每一行

<figure>
<img src="/assets/entitystudio/movement/spring-arm-rows.webp" alt="检视面板里 camera_boom 的 Spring Arm 组件：Target Arm Length 3，Socket Offset 0.6, 0.3, 0，Target Offset 0, 0, 0，五个开关都开着，Rotation Lag 10，Position Lag 0，Lag Max Distance 0">
<figcaption><code>camera_boom</code> 的 <b>Spring Arm</b>，用的是越肩摄像机的数值：<b>Target Arm Length</b> 3，<b>Socket Offset</b> (0.6, 0.3, 0)，<b>Rotation Lag</b> 10。</figcaption>
</figure>

| 行 | 默认 | 范围 | 作用 | 第一人称时 |
| --- | --- | --- | --- | --- |
| **Target Arm Length** | 4 | 0–16 | 臂往后伸多远，单位是格，乘以身体的缩放（放大的身体伸得更远，和 Minecraft 自己的摄像机一样）。4 就是 Minecraft 的第三人称 | 不用 |
| **Socket Offset** | (0, 0, 0) | 每个分量 −8–8 | 末端在臂自身空间里的位置，单位是格：X 向右，Y 向上，Z 再往后。它跟着臂转，撞墙检测也一直测到它。和 **Target Arm Length** 一样乘以身体的缩放，所以缩放过的身体构图不变。越肩的偏移就设在这里 | 不用 |
| **Target Offset** | (0, 0, 0) | 每个分量 −8–8 | 移动臂的起点，单位是格，不跟着任何东西转：Y 是身体的上方。把支点抬到头顶上方，就是高视角 | 用：也会移动第一人称的镜头 |
| **Do Collision Test** | 开 | | 宁可缩短臂也不让摄像机穿进墙里，和 Minecraft 的摄像机一样。关：不管有什么挡着都是全长 | 不用 |
| **Follow View Rotation** | 开 | | 开：臂指向玩家看的方向，臂对象自己的旋转被忽略。关：臂沿它对象的 −Z 指，跟着身体转：一个固定的角度 | 用 |
| **Inherit Yaw**（继承偏航） | 开 | | 关：臂的左右转动固定在预制体里臂对象自己的旋转上，在世界里不动。视角和身体都转不动它 | 用 |
| **Inherit Pitch**（继承俯仰） | 开 | | 关：臂的上下角度固定在臂对象自己的角度上。跟随视角时把它关掉，就是跟着玩家一起转的俯视摄像机 | 用 |
| **Inherit Roll**（继承翻滚） | 开 | | 关：臂的倾斜固定在臂对象自己的倾斜上。视角从不倾斜，所以跟随视角时，要让臂倾斜就得把它关掉：用对象的 **Rotation** Z | 用 |
| **Rotation Lag** | 0 | 0–100 | 臂每秒追上身体所看方向的快慢。0：立刻追上，和 Minecraft 的摄像机一样牢牢跟着视角。见[延迟](#延迟) | 用：第一人称视角也会延迟 |
| **Position Lag** | 0 | 0–100 | 支点每秒追上身体位置的快慢。0：立刻 | 用 |
| **Lag Max Distance**（延迟最大距离） | 0 | 0–16 | 支点最多能落后多远，单位是格。0：不限制。只在设了 **Position Lag** 时起作用 | 用 |

## 规则

| 规则 | |
| --- | --- |
| 摄像机挂在最近的臂上 | Camera 使用它自己对象上、或者它上面最近的那个正在运行的 Spring Arm |
| 没有摄像机，就不影响视角 | 对象上和下面都没有 Camera 的臂，对视角没有任何改变。它的子对象照样挂在它的末端 |
| 摄像机放在子对象上 | 放在臂自己的对象上也能用，但镜头就正好在末端，沿着臂看：没法在那里再移动或倾斜它 |
| 支点从眼睛开始 | 不是从对象开始。`camera_boom` 的 Position 保持 0，就是 Minecraft 自己的支点；移动它会移动支点，跟着身体转，两种人称视角都一样 |
| 第一人称把臂折起来 | 镜头在支点上；指向、**Target Offset** 和两种延迟仍然起作用。肩部的偏移要用 **Socket Offset**，不要用对象的 Position，否则第一人称视角也会离开眼睛 |
| 正面视角 | **F5** 的第三个视角让臂掉过头来回看身体，和 Minecraft 对它自己摄像机的做法一样 |
| 身体跟着视角走，不跟着摄像机 | **W** 朝玩家看的方向走。摄像机的转动被固定住时（**Inherit Yaw** 关，或者固定角度），**W** 就不再是「屏幕上方」了 |

## 墙

| | |
| --- | --- |
| 测什么 | 从支点到末端想去的位置（含插槽偏移）的那条线，按 Minecraft 扫掠它自己摄像机的方式扫掠：从一个五分之一格宽的盒子的各个角发出八条射线 |
| 什么会挡住它 | 方块，按它们的外形算。水和其他流体不会，实体也不会 |
| 停在哪里 | 最近的命中处，从支点量起 |
| 有延迟时 | 检测从延迟后的支点出发，所以一根落后的臂，仍然会被它真正背靠着的那堵墙缩短 |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/spring-arm-collision.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/spring-arm-collision.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-collision.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/spring-arm-collision.en.vtt" srclang="en" label="English">
</video>
<figcaption>游戏里的越肩摄像机，设置是在运行中的副本上改的。背对墙一格半：转动视角时，臂把摄像机保持在头后面一点点。<b>Do Collision Test</b> 关：摄像机在墙里面。再打开，走开，然后分别在 <b>Rotation Lag</b> 为 0 和 10 时快速甩一下视角。</figcaption>
</figure>

## 延迟

两种延迟每秒都缩小一定比例的差距，所以它们是缓入，而不是匀速移动，帧率也不影响它们追上的快慢。

| | **Rotation Lag** | **Position Lag** |
| --- | --- | --- |
| 什么在落后 | 臂的指向，落后于玩家看的方向 | 支点，落后于身体的位置 |
| 看起来像 | 沉稳、平滑的摄像机 | 分量感：起步、停下和着地时，摄像机会落后一下 |
| 数值 | 越高越跟手；1 左右就明显很沉 | 10 左右是紧跟，2 非常松 |
| 转动摄像机 | 会延迟 | 不延迟：落后的是支点，不是摄像机 |
| 被甩开时 | 沿较近的方向转回来 | 一帧里跳了超过 16 格（传送、重生、传送门），支点直接跳到身体上 |
| 上限 | | **Lag Max Distance** |

::: warning Rotation Lag 和瞄准
游戏从身体瞄准，不从摄像机瞄准。**Rotation Lag** 还在追的时候，准星和点击打中的东西会稍稍指向不同的地方。讲究精确瞄准的游戏保持 0，或者设得足够小，让它很快追上。
:::

## 常用设置

| 你想要 | 设置 | 备注 |
| --- | --- | --- |
| 越肩 | **Target Arm Length** 3，**Socket Offset** X 0.6、Y 0.3 | 就是上面的例子。X 为负是左肩 |
| 看到更多身体 | **Target Arm Length** 6–8 | 墙会更频繁地把它拉近 |
| 从高处往下看 | **Target Offset** Y 1–2 | 支点抬高，不跟着任何东西转 |
| 俯视，跟着玩家转 | **Inherit Pitch** 关，然后用 `camera_boom` 的 **Rotation** X 把它倾斜（大约 −45 到 −60），**Target Arm Length** 8–10 | 俯仰固定在对象的角度，偏航跟着视角；第一人称时视角也固定在这个俯仰。调角度时看着 Camera Preview <!-- check: sign of Rotation X that tilts the arm down (CameraComponent.lensInTree reads the object's −Z as the look; Rx(−45°) tilts −Z down by the code), confirm in the editor --> |
| 在世界里朝一个固定方向 | **Follow View Rotation** 关，**Inherit Yaw** 关；把 `camera_boom` 转到你想要的角度 | 摄像机不再跟着鼠标或身体转。关于 **W** 见上面最后一条规则 |
| 锁在身体后面的摄像机 | **Follow View Rotation** 关 | 沿 `camera_boom` 的 −Z 指，跟着身体转，不跟着鼠标转 |
| 平滑、有分量感的跟随 | **Position Lag** 8–10，**Lag Max Distance** 2 | 不在乎瞄准的话，**Rotation Lag** 也可以设 |
| 第三人称时也停在眼睛上的摄像机 | **Target Arm Length** 0 | 没有臂的 Camera 在第三人称时会被 Minecraft 往后拉，见[摄像机组件](./camera-component.md#没有臂时的第三人称) |

## 在别人的游戏和服务端上

只有在透过这个身体看的那个玩家的游戏里，臂才会实时摆放。其他地方（服务端、其他玩家的游戏），臂的末端就在按身体自己的视角、第三人称时它应在的位置，没有延迟，也没有撞墙检测。这只影响你在臂下面除了摄像机以外挂的东西：挂在 `camera_boom` 下面的无人机模型，其他玩家看到的是它在没有扫掠过的末端，臂伸进墙里时就会穿墙。

## 下一步

- [摄像机组件](./camera-component.md)：臂末端的镜头。
- [在编辑器里](./in-the-editor.md)：臂的辅助图形、Camera Preview，以及 Spring Arm 的调试器。
