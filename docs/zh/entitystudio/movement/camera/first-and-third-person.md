# 第一人称与第三人称

Minecraft 玩家随时可以按 **F5** 切换人称视角。预制体可以为两种人称视角都做好准备：每种人称视角一个摄像机，它的每个渲染器在每种人称视角下画什么，每种人称视角下哪些按键生效，以及身体怎么转。这一页先让 `my_character` 在第一人称下能看到自己的身体，再依次讲这几部分。

## 三种视角

**F5** 在三种视角之间轮换。ES 把它们分成两组：

| **F5** | 视角 | 算作 |
| --- | --- | --- |
| 起始 | 从眼睛往外看 | **First Person**（第一人称） |
| 按一次 | 在身体后面 | **Third Person**（第三人称） |
| 按两次 | 在前面，回头看身体 | **Third Person** |

下面所有指定人称视角的设置（摄像机的、渲染器的、输入上下文的）都用这两组。人称视角是玩家自己的：只存在于他们的游戏里，从不传到服务端。旁观另一个玩家时，你看到的是对方的预制体按它的设置在你的人称视角下的样子。

## 一个预制体，两种人称视角

只在第三人称下用的预制体，这里的都不需要：保持默认时，渲染器在第三人称下画、在第一人称下什么都不画，和 Minecraft 对玩家身体的做法一样。两种人称视角都要时，`my_character` 最后是这样：

```
my_character
└ root object          Character Movement, Body Shape, Player Input, Script
   ├ es_player         Animation Blueprint (my_anim)
   │  ├ body           Skinned Mesh Renderer   First Person: World, Hidden In First Person: head
   │  ├ arms_wide      Skinned Mesh Renderer   First Person: World
   │  └ root
   │     └ … neck
   │          └ head
   │             └ fp_camera   Camera   Perspective: First Person, Anchor: Object
   └ camera_boom       Spring Arm
      └ follow_camera  Camera   Perspective: Any
```

| 部分 | 只有一份 | 每种人称视角各一份 |
| --- | --- | --- |
| 移动、输入、身体形状、动画 | ✔：一个 Character Movement（角色移动），一套设置 | 只有身体移动时面朝哪边，见[移动与输入](#移动与输入) |
| 摄像机 | | 每种人称视角一个：`fp_camera` 用于第一人称；其余的由 `follow_camera` 负责 |
| 画什么 | | 每个渲染器在自己的 **Perspective**（人称）分组里决定 |

完全不同的第一人称模型（一双带自己动画的手臂）就是根对象下面再加一个对象，它的渲染器设成只在第一人称下画：见[三种常见搭法](#三种常见搭法)。

## 看到自己的身体

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/first-person-body.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/first-person-body.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/first-person-body.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/movement/first-person-body.en.vtt" srclang="en" label="English">
</video>
<figcaption>做完下面的步骤后，游戏里的 <code>my_character</code>。第一人称往下看：肩膀、手臂和腿都画出来了，头不会挡住视线。往前走和横移时，身体一直面向视角看的方向。<b>F5</b>：越肩摄像机；再按 <b>F5</b>：正面视角。</figcaption>
</figure>

在做好[越肩摄像机](./spring-arm.md#搭一个越肩摄像机)的 `my_character` 上：

1. 把 `es_player` → `root` 一直展开到 `head`。右键 `head` → **Add Child Object**（添加子对象），改名为 `fp_camera`。
2. 把它的 **Position**（位置）设为 (0, 0.25, −0.2)：往上到眼睛，再往脸前面挪一点，因为骨骼的 −Z 是身体面朝的方向。<!-- check: these are the first-person example's numbers on another player-sized model. In game (wiki recording move46) they work, but looking 65° down the view is mostly the top of the torso and the shoulders, close up, with the legs only past them; a camera further forward may read better. Confirm in the Camera Preview (First Person) -->
3. **Add Component → Camera**，然后设置：

   | 行 | 值 | 为什么 |
   | --- | --- | --- |
   | **Perspective** | **First Person** | 只在第一人称下透过它看 |
   | **Anchor**（锚点） | **Object**（对象） | 正好在 `fp_camera` 所在的位置，所以动画移动头时视角会跟着走。**Eyes**（眼睛）会把头的整个高度加到眼睛高度上 |
   | **Minecraft's Hands**（Minecraft 的手） | **Items Only**（只有物品） | Minecraft 画你拿着的东西，但不画它自己的手臂：现在身体的手臂就是你的手臂 |

4. 选中 `body`。在它的 **Skinned Mesh Renderer**（蒙皮网格体渲染器）里展开 **Perspective**，把 **First Person** 设为 **World**（世界）。在 **Hidden In First Person**（第一人称时隐藏的骨骼）下添加一项，把 `head` 那一行拖到它上面。<!-- check: how a Hidden In First Person entry is filled in the Inspector (drag the head row onto the entry's value box, as Root Bone is filled) -->
5. 选中 `arms_wide`（或 `arms_slim`），把它的 **Perspective** → **First Person** 也设为 **World**。每个渲染器都有自己的 **Perspective**：保持 **Hide**（不画）的那个，在第一人称视角里就看不到。
6. 保存，**Play as Player**（作为玩家玩），然后往下看。

`follow_camera` 保持 **Any**（任意）：第一人称时，`fp_camera` 是为这个人称视角做的，优先使用；关掉 `fp_camera`，臂就折回到眼睛上。

<figure>
<img src="/assets/entitystudio/movement/first-person-setup.webp" alt="并排的两个检视面板。左边：fp_camera 的 Position 为 (0, 0.25, -0.2)，它的 Camera 设为 Perspective First Person、Anchor Object、Minecraft's Hands Items Only。右边：body，它的 Skinned Mesh Renderer 展开了 Perspective，Third Person 为 Draw，First Person 为 World，Hidden In First Person 里列着 head">
<figcaption>左边：<code>head</code> 下面的 <code>fp_camera</code>，它的 <b>Camera</b> 设为 <b>First Person</b>、<b>Object</b>、<b>Items Only</b>。右边：<code>body</code> 的 <b>Skinned Mesh Renderer</b>，<b>Perspective</b> → <b>First Person</b> 为 <b>World</b>，<b>Hidden In First Person</b> 里有 <code>head</code>。</figcaption>
</figure>

## 每种人称视角一个摄像机

| 行 | 第一人称摄像机这样设 |
| --- | --- |
| **Perspective** | **First Person**。身体的另一个摄像机可以保持 **Any**，或者设成 **Third Person** |
| **Anchor** | 在骨骼上用 **Object**。没有 Spring Arm（弹簧臂）时，摄像机在眼睛处（**Eyes**），或者正好在它的对象上（**Object**） |
| **Follow View Rotation**（跟随视图旋转） | 开，也就是默认：位置来自头，方向来自玩家看的方向 |
| **First Person Field Of View**（第一人称视场角） | 手、手持物品和第一人称层的角度。0 就是 Minecraft 的 70 |
| **Minecraft's Hands** | Minecraft 还画它自己的手的哪些部分，见[手和物品](#手和物品) |
| **Field Of View**（视场角） | 分开的：世界的角度。保持 0 就是玩家自己的 |

把头上的摄像机放在脸前面一点，不要放在头的正中间：从头里面往下看，只能看到从领口里面看出去的胸口顶部。靠近墙时，锚定在对象上的摄像机会在离墙十分之一格的地方停住，所以挥砍时头往前倾也不会看穿墙。

::: warning 骨骼上的摄像机需要身体被画出来
骨骼只在计算身体姿势时才会动，而没有任何东西画出来的身体不会每帧都计算姿势。身体的每个渲染器在第一人称下都是 **Hide** 时，头停在它最后的位置，摄像机也跟着停住。让身体在第一人称下画出来（**World** 或 **First-Person Layer**（第一人称层）），或者改为把摄像机锚定在眼睛上。
:::

<!-- check: verify in game that a head-bone camera freezes in first person when every renderer is Hide (ESComponentType.FrameVisibility.WHEN_DRAWN skips the frame update while nothing has drawn the body recently) -->

## 画什么

每个会画东西的组件都有一个 **Perspective** 分组，在 **Bounds & Culling**（包围盒与剔除）旁边：**Skinned Mesh Renderer**、**Mesh Renderer**（网格体渲染器）、**Item Renderer**（物品渲染器）、**Inventory Renderer**（物品栏渲染器）、**Block Renderer**（方块渲染器）和 **World UI**（世界 UI）。**Photon FX Player**（Photon 特效播放器）有它自己的、更短的一组。

| 行 | 默认 | 选项 |
| --- | --- | --- |
| **Third Person** | **Draw**（绘制） | **Draw**、**Hide**。第三人称是从后面或前面看玩家自己的身体，也是其他人看到的每个身体。只为了从里面看而存在的东西（比如第一人称手臂）就把它设成 Hide |
| **First Person** | **Hide** | 玩家从它所在的身体往外看时它怎么画。**Hide**：不画，和 Minecraft 不画你所在身体的任何部分一样。**World**：画在它所在的地方，在世界里。**First-Person Layer**：画在 Minecraft 画手的地方 |

这些设置是按组件的，不是按对象的：子对象不会继承父对象的设置。它们只改变这个玩家的游戏画什么。被隐藏的东西照样在动，只要身体的其他部分有东西被画出来。

### 世界还是第一人称层

| | **World** | **First-Person Layer** |
| --- | --- | --- |
| 在哪 | 它在世界里真实所在的地方：往下看时你的脚 | Minecraft 画手的地方：在世界之后，在一切前面 |
| 墙 | 和其他东西一样会被墙挡住 | 永远不会：总在前面，也永远不会穿墙 |
| 角度 | 世界的视场角 | 摄像机的 **First Person Field Of View** |
| **F1**（隐藏 HUD） | 照样画 | 隐藏，和 Minecraft 的手一样 |
| 用在 | 往下看时能看到的身体 | 不能伸进墙里的手臂和手持物品 |

画在世界里的身体没有圆形阴影，身上也不会显示火焰。用光影包时，它的阴影按第三人称下身体的画法来画：投下阴影的是别人看到的那个样子。第一人称下睡觉时，身体按第三人称来画，和 Minecraft 一样。

### Hidden In First Person

**Skinned Mesh Renderer** 的一行：这个网格体在第一人称下、从它自己的身体里面画出来时，要缩没的骨骼。每根骨骼都会把它下面的骨骼一起带走。否则为第一人称画出来的身体，它的头会把摄像机塞满。第三人称下什么都不变。

::: tip 一定要把头隐藏
带着头画出来时，你是从身体里面看它的：摄像机看到的是头和胸口的内部。
:::

### 特效

**Photon FX Player** 的 **Perspective** 有 **Third Person**（**Draw**、**Hide**），以及只有 **Hide** 和 **World** 两项的 **First Person**：Photon 把所有粒子放在一起画在世界里，所以特效没有第一人称层。它默认在第一人称下隐藏，和身体一样。设成 **World** 的特效也算是在画身体，所以它挂着的骨骼会继续动。

### 三种常见搭法

| 搭法 | 渲染器 | Minecraft's Hands | 动画 |
| --- | --- | --- | --- |
| 和 Minecraft 一样：第一人称下不画身体的任何部分 | 全部保持默认（**First Person** 为 **Hide**） | **Hands And Items**（手和物品） | 第一人称下不计算身体的姿势 |
| 同一个身体，从里面看 | 身体的网格体设为 **World**（或 **First-Person Layer**），头放进 **Hidden In First Person** | **Items Only** 或 **None**（不画） | 身体自己的动画蓝图，和第三人称下一样 |
| 第一人称专用的模型 | 身体和 Minecraft 一样（**Hide**）。根对象下面再放第二个模型，它的渲染器 **Third Person** 为 **Hide**、**First Person** 为 **First-Person Layer** | **None**，或 **Items Only** | 手臂自己的 Animation Blueprint（动画蓝图） |

## 手和物品

负责的摄像机上的 **Minecraft's Hands** 决定第一人称下 Minecraft 还画什么：

| 选项 | Minecraft 画 | 搭配 |
| --- | --- | --- |
| **Hands And Items** | 它的手臂和拿着的东西，和没有预制体时一样 | 第一人称下不画出来的身体 |
| **Items Only** | 拿着的东西，在吃、喝、拉弓或格挡时按 Minecraft 的方式移动。不画它的手臂 | 能看到的身体，配上 Minecraft 的物品动作 |
| **None** | 什么都不画 | 自己画手和物品的身体 |

### 模型手里的物品

在每只手的握持骨骼（`es_player` 里的 `grip_r`、`grip_l`）下面的对象上放一个 **Inventory Renderer**，就会画出穿戴者拿着的东西：

| 行 | 值 | 为什么 |
| --- | --- | --- |
| **Slot**（槽位） | **Right Hand**（右手）/ **Left Hand**（左手） | 那只手拿着的东西：主手或副手，按身体的惯用手来定。左撇子玩家的主手物品画在左手，和 Minecraft 一样 |
| **Display Context**（显示上下文） | **Held (Automatic)**（手持（自动）） | 按 Minecraft 画拿在那只手里的物品的方式来画，左手镜像 |
| **Perspective** → **First Person** | **Hide** 或 **First-Person Layer** | Minecraft 画物品时（**Items Only**）用 **Hide**。Minecraft's Hands 为 **None** 时用 **First-Person Layer**，就能在模型手里看到物品，跟着手和动画走 |

模型手上拿着的物品，在两种人称视角下都按它被拿着的样子画：Minecraft 自己的第一人称物品动作（吃东西、拉开弓）只存在于 Minecraft 自己画的物品上。要让模型的手臂配合，在身体的动画蓝图或脚本里读取物品在做什么（节点菜单 → **Items**（物品））：

| 函数 | 回答 |
| --- | --- |
| **Is Using Item**（是否在使用物品） | 身体是否在使用物品：吃、喝、拉弓或给弩上弦、举盾或举望远镜 |
| **Get Item Use Arm**（获取使用物品的手臂） | 哪条手臂拿着正在使用的物品 |
| **Get Item Use Animation**（获取物品使用方式） | 怎么拿着用：吃、喝、弓、举盾……；没在使用时为 **None** |
| **Get Item Use Ticks**（获取物品使用时长）、**Get Item Use Progress**（获取物品使用进度） | 已经用了多久，以及进行到哪一步（弓拉开多少、食物吃了多少），0 到 1 |
| **Is Swinging**（是否在挥手）、**Get Swinging Arm**（获取挥动的手臂）、**Get Swing Progress**（获取挥手进度） | Minecraft 的挥手 |
| **Get Attack Strength**（获取攻击强度） | 下一次攻击蓄了多少力，0 到 1 |
| **Get Arm Pose**（获取手臂姿势） | 按 Minecraft 对玩家的规则，一条手臂怎么拿着手里的东西 |
| **Is Crossbow Loaded**（弩是否上弦） | 一条手臂手里的弩是否已经上弦 |

## 移动与输入

两种人称视角共用一个 Character Movement 和一套设置。跟着人称视角变的是：

| 在哪 | 设置 | 默认 | 作用 |
| --- | --- | --- | --- |
| **Player Input**（玩家输入） | **Orient To Movement (Third Person)**（朝向移动方向（第三人称）） | 开 | 第三人称下，身体面朝移动的方向 |
| **Player Input** | **Orient To Movement (First Person)**（朝向移动方向（第一人称）） | 关 | 第一人称下，身体移动时面朝眼睛看的方向，所以横着走时，从里面看到的身体或手臂一直在摄像机前面。见[转向](../character-movement/turning.md) |
| **Input Context**（输入上下文） | **Live In**（生效视角） | **Any** | 上下文的按键在哪些人称视角下生效。不生效的上下文什么都不绑定，也不拦下 Minecraft 的任何东西：绑在 **Third Person** 上下文里的左键，在第一人称下又归 Minecraft 了。服务端没有人称视角，只认 **Any**。见[输入上下文](../input/input-contexts.md) |
| **Input Action**（输入动作）入口 | **Perspective** 引脚 | | 动作触发时所在的人称视角，用在一个在每种人称视角下做不同事情的处理里 |
| 脚本 | **Get View Perspective**（获取视角模式）、**Switch On View Perspective**（按视角切换） | | 当前的人称视角。切换节点为每种视角各有一个出口（**First Person**、**Third Person Back**（第三人称后方）、**Third Person Front**（第三人称前方）），再加一个 **None**，用于没有摄像机的一端：服务端 |
| **HUD** | **Perspective** | **Any** | 在哪里显示：头盔的面罩只在第一人称下显示 |

按 **F5** 会改变哪些上下文生效：那一刻按住的动作会结束，触发 **Canceled**（已取消）或 **Completed**（已完成）。

## ES 里没有的

| | |
| --- | --- |
| **F5** 跳过第一人称 | 没有：没有第一人称摄像机的预制体，在第一人称下照样从眼睛处透过它看 |
| 越肩视角用的准星 | 只有技能有：摄像机跟着视角转时，**Wait Target Data**（等待目标数据）放出的目标 Actor 瞄准准星下的东西，见 [Wait Target Data](../../../../en/entitystudio/gameplay/targeting.md#wait-target-data)<!-- check: point this at the zh chapter 7 page once it is translated -->。Minecraft 自己的点击仍然从身体的眼睛瞄准，而不是从越肩摄像机画面的中间 |
| 特效的第一人称层 | 没有：特效只有 **Hide** 或 **World** |

## 下一步

- [在编辑器里](./in-the-editor.md)：玩之前检查每种人称视角的摄像机。
