# 摄像机组件

**Camera**（摄像机）组件是玩家透过身体往外看时用的镜头：它在哪、朝哪指、看得多宽，以及画面是什么样子。这一页先讲每种搭法下镜头最后在哪，再逐行讲它的每一行设置。

## 镜头在哪里

镜头在哪取决于两件事：有没有 [Spring Arm](./spring-arm.md)（弹簧臂）架着它，以及玩家当前的人称视角。

| | 第三人称 | 第一人称 |
| --- | --- | --- |
| 在臂上（它的对象或上面某个对象上有 Spring Arm） | 在臂的末端，再按 Camera 对象自己的 **Position**（位置）和 **Rotation**（旋转）移动和倾斜 | 在臂的支点上，也就是眼睛处，沿着臂的指向看 |
| 没有臂，**Anchor**（锚点）为 **Eyes**（眼睛） | 在眼睛处，按对象在身体里的偏移移动，然后由 Minecraft 自己往后拉 4 格，见[没有臂时的第三人称](#没有臂时的第三人称) | 在眼睛处，按对象在身体里的偏移移动。保持创建时的位置不动，就是 Minecraft 自己的摄像机，潜行也一样 |
| 没有臂，**Anchor** 为 **Object**（对象） | 正好在对象被画出来的位置，然后由 Minecraft 往后拉 | 正好在对象被画出来的位置：放在头部骨骼上，动画把头放到哪它就在哪 |

没有臂时，**Follow View Rotation**（跟随视图旋转）开着，镜头就看向玩家看的方向；关掉，就沿它对象的 −Z 看。

## 每一行

<figure>
<img src="/assets/entitystudio/movement/camera-rows.webp" alt="检视面板里 follow_camera 的 Camera 组件，全部是默认值，从 Perspective Any 到 Hurt Tilt 1">
<figcaption><code>follow_camera</code> 的 <b>Camera</b>，每一行都是默认值。</figcaption>
</figure>

这里按作用分组。每一行也都可以在脚本里读取和设置，见[脚本、抖动与镜头切换](./scripts-and-shakes.md#摄像机和弹簧臂节点)。

### 用于哪种人称视角

| 行 | 默认 | 作用 |
| --- | --- | --- |
| **Perspective**（人称） | **Any**（任意） | 在哪种人称视角下透过这个摄像机看：**Any**、**First Person**（第一人称）、**Third Person**（第三人称，背后和正面两种视角）。一个身体可以给每种人称视角各穿一个，放在两个对象上：用为玩家当前人称视角做的那个，没有就用设成 **Any** 的。见[用哪个摄像机](./index.md#用哪个摄像机) |

### 没有臂时在哪里

| 行 | 默认 | 作用 | 坑 |
| --- | --- | --- | --- |
| **Anchor** | **Eyes** | **Eyes**：在 Minecraft 的眼睛高度，按这个对象在身体里的位置移动。**Object**：正好在这个对象在身体里的位置，所以放在头部骨骼上的摄像机会跟着动画里的头走 | 放在骨骼上时，**Eyes** 会把骨骼在身体里的整个高度加到眼睛高度上，摄像机就跑到头顶上方很远的地方。这种情况用 **Object**。在臂上不读取 |
| **Follow View Rotation** | 开 | 开：看向玩家看的方向。关：沿它对象的 −Z 看，跟着身体转：一个固定镜头 | 在臂上不读取：跟随由臂来做，镜头跟着臂的末端转。要倾斜臂上的摄像机，旋转 Camera 的对象 |

锚定在对象上的摄像机，在挥砍或突刺时可能探出身体的碰撞箱。它会被保持在眼睛这一侧：从眼睛扫掠过去，在离墙十分之一格的地方停下。

### 镜头

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Field Of View**（视场角） | 0 | 0–170 | 摄像机看到的竖直角度，单位是度。0：用玩家自己的视场设置，不去动它 |
| **Focal Length**（焦距） | 0 | 0–1000 | 镜头的焦距，单位是毫米。0 把角度交给 **Field Of View**。设了它，角度就由它和 **Film Height** 算出，和真实镜头一样：越长越窄。默认底片下，35 约为 23°，12 约为 60° |
| **Film Width**（底片宽度） | 24.89 | 1–100 | 底片的宽度，单位是毫米。只在 **Constrain Aspect Ratio** 开着时读取 |
| **Film Height**（底片高度） | 14 | 1–100 | 底片的高度，单位是毫米：**Focal Length** 以它为准来算，也决定镜头有多模糊 |
| **Constrain Aspect Ratio**（锁定画幅） | 关 | | 开：不管窗口是什么形状，画面都保持底片的形状：窗口更窄时上下有黑边，更宽时左右有黑边。黑边之间框住的内容在任何窗口里都一样 |

### 景深

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Aperture**（光圈） | 0 | 0–32 | 镜头的 f 值。0：整个画面都清晰。设了它，比 **Focus Distance** 近或远的东西会模糊，数值越小越模糊：1.4 能把一张脸单独突出，8 能让房间里大部分都清晰 |
| **Focus Distance**（对焦距离） | 5 | 0.05–512 | 镜头前方多远处的画面是清晰的，单位是格。只在 **Aperture** 大于 0 时读取 |

### 第一人称

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **First Person Field Of View**（第一人称视场角） | 0 | 0–170 | 第一人称时画在一切前面的东西所用的角度：Minecraft 的手和手持物品，以及预制体画在[第一人称层](./first-and-third-person.md#画什么)里的东西。0 就是 Minecraft 自己的 70。和 **Field Of View** 分开，和 Minecraft 的做法一样：手不会跟着玩家的设置或疾跑变宽 |
| **Minecraft's Hands**（Minecraft 的手） | **Hands And Items**（手和物品） | | 第一人称时 Minecraft 还画它自己的手的哪些部分：**Hands And Items**、**Items Only**（只有物品）、**None**（不画）。见[手和物品](./first-and-third-person.md#手和物品) |

### 视角

| 行 | 默认 | 范围 | 作用 |
| --- | --- | --- | --- |
| **Roll**（翻滚） | 0 | −180–180 | 在镜头指向的基础上，视角倾斜多少，单位是度。正值向右倾，地平线逆时针转。用于会侧倾的载具、受击反应 |
| **Pitch Min**（最小俯仰） | −90 | −90–90 | 视角最多能往上瞄多少。用的是 Minecraft 的俯仰：负值向上，−90 是正上方。见[俯仰限制](#俯仰限制) |
| **Pitch Max**（最大俯仰） | 90 | −90–90 | 最多能往下多少。90 是正下方 |
| **Hurt Tilt**（受击镜头倾斜） | 1 | 0–4 | 身体被任何东西打中时（一击、摔落），视角显示多少 Minecraft 的受伤倾斜，叠在玩家自己的 **Damage Tilt**（受伤抖动效果）选项之上。1 是 Minecraft 的，0 没有，大于 1 更强 |

## 哪些行在什么时候起作用

| 行 | 在臂上，第三人称 | 在臂上，第一人称 | 没有臂，第三人称 | 没有臂，第一人称 |
| --- | --- | --- | --- | --- |
| **Perspective** | ✔ | ✔ | ✔ | ✔ |
| **Anchor** | | | ✔ | ✔ |
| **Follow View Rotation** | | | ✔ | ✔ |
| 对象自己的 Position 和 Rotation | ✔（从臂的末端算起） | | ✔（相对眼睛的偏移；Rotation 只在 Follow View Rotation 关时） | ✔（同左） |
| 镜头的各行、景深 | ✔ | ✔ | ✔ | ✔ |
| **First Person Field Of View**、**Minecraft's Hands** | | ✔ | | ✔ |
| **Roll**、**Hurt Tilt** | ✔ | ✔ | ✔ | ✔ |
| **Pitch Min**、**Pitch Max** | ✔ | ✔ | ✔ | ✔ |

## 视场角

| | |
| --- | --- |
| 0 | 不是一个值，而是「不管」：视场角是玩家的，来自他们的设置。Minecraft 自己的变化照样发生：疾跑时变宽，水下变窄 |
| 大于 0 | 就用这个角度，不管玩家设的是多少。它也取代了 Minecraft 疾跑时的变宽和水下的变窄，因为它取代的正是那些变化作用的那个数 |
| 设了 **Focal Length** | 角度是镜头的，不读取 **Field Of View** |
| 改变它 | 立刻生效。脚本设置它时，会直接跳到新的角度 |

用在瞄准镜、固定视角的地图、载具上。普通角色保持 0：视场角是玩家自己的设置。

### 黑边

**Constrain Aspect Ratio** 开着时，世界画满整个窗口，黑边盖在上面，所以黑边之间露出来的就是底片框住的内容。黑边是画面的一部分：快捷栏和 HUD 的其他部分画在它们上面。

| 底片 | 形状 |
| --- | --- |
| 24.89 × 14（默认） | 16:9 |
| 33.46 × 14 | 2.39:1，宽银幕 |
| 14 × 14 | 正方形 |

## 景深

一层盖在最终画面上的模糊：偏离 **Focus Distance** 的东西会模糊，模糊程度取决于偏离多远、镜头开多大（**Aperture**），以及镜头有多长。同样的 Aperture 下，更长的 **Focal Length** 或更窄的 **Field Of View** 会更模糊。Minecraft 的手和 HUD 在它之后才画，保持清晰。

::: info 光影包和「极佳！」画质
用光影包时，以及画质为 **Fabulous!**（极佳！）时，模糊改由 Photon 自己的景深效果来做：照样能用，但更粗糙一些。
:::

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/camera-lens.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/camera-lens.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/camera-lens.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/camera-lens.en.vtt" srclang="en" label="English">
</video>
<figcaption>在游戏里，越肩摄像机后面，在运行中的副本上逐行修改 <code>follow_camera</code> 的镜头：<b>Field Of View</b> 40，然后 <b>Focal Length</b> 50，然后打开 <b>Constrain Aspect Ratio</b> 并把 <b>Film Width</b> 设为 33.46（出现黑边），然后 <b>Aperture</b> 2.8、<b>Focus Distance</b> 3：身后 20 到 40 格的场地变模糊，头保持清晰。</figcaption>
</figure>

## 俯仰限制

**Pitch Min** 和 **Pitch Max** 限制视角最多能往上、往下瞄多少：用于不能朝正上方看的载具或固定炮台。

| | |
| --- | --- |
| 作用于 | 预制体自己做的转动：**Add Control Rotation**（添加控制旋转），也就是输入上下文里绑定的鼠标所驱动的那个。见[脚本里的输入](../input/input-in-scripts.md) |
| 不作用于 | 交给 Minecraft 的鼠标（没有输入上下文绑定它）：由 Minecraft 转动视角，这两行不起作用。**Set Control Rotation**（设置控制旋转），它直接指定视角朝向 |
| 超过 ±90 | 没有作用：Minecraft 自己就把视角限制在 ±90 |
| 用哪个摄像机的 | 玩家当前人称视角下负责的那个摄像机，所以第一人称摄像机可以和第三人称的限制得不一样 |

## 没有臂时的第三人称

没有 Spring Arm 的 Camera 保留 Minecraft 自己的第三人称：视角沿镜头往后拉 4 格（乘以身体的缩放），由 Minecraft 做撞墙扫掠，正面视角掉过头来，和完全没有预制体时一样。其他改这个距离的模组照样能用。只为视场角或翻滚加的摄像机，**F5** 保持原样。

要让第三人称摄像机停在眼睛上，把它挂在 **Target Arm Length**（目标臂长度）为 0 的 Spring Arm 上。

## Hurt Tilt

Minecraft 会让被打中的人的视角倾斜，按玩家的 **Damage Tilt** 选项缩放。**Hurt Tilt** 再缩放一次，作用于玩家当前人称视角下负责的那个摄像机：骑在 boss 身上、不该跟着晃的骑手设 0，想让每一击都有感觉的游戏设 2。没有摄像机的身体保留 Minecraft 完整的倾斜。

## 下一步

- [第一人称与第三人称](./first-and-third-person.md)：每种人称视角一个摄像机，以及身体在每种人称视角下画什么。
- [在编辑器里](./in-the-editor.md)：玩之前就看到摄像机看到的画面。
