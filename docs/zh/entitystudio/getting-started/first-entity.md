# 第一个实体

从一个模型文件做出一个在世界里走路的实体：导入、搭建、在编辑器里试，再放进游戏。

<figure>
<img src="/assets/entitystudio/getting-started/world-entity.webp" alt="做好的实体在原地走路">
<figcaption>这一页结束时你会做到的样子。</figcaption>
</figure>

**你需要：**[装好](./installation.md)的 ES、一个单人世界，以及这个模型：

| 文件 | 是什么 |
| --- | --- |
| <a href="/LowDragMC-Doc/entitystudio/es_player.glb" download>es_player.glb</a> | Minecraft 风格的玩家：一副骨架、方块网格体和 104 个动画片段 |

换成任何 `.glb` 或 `.gltf` 模型，步骤都一样，只是名字不同。这个模型和它的动画采用 MIT 协议，可以随意用在你自己的项目里。

## 1. 导入模型

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-import.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-import.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-import.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-import.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 输入 `/es editor`，然后 **File → New → Prefab → Empty**（新建空预制体）。
2. 在**资源面板**（Resources）里打开 **Source Model**（源模型）页和它的 **global** 文件夹。
3. 从文件管理器把 `es_player.glb` 拖到这个面板上。
4. 在导入对话框里保持 **Source Model**。在 **Meshes** 下先取消 **All**，再勾上 `body` 和适合你皮肤的手臂。
5. 点 **Import**，再点 **Confirm**。

这个文件里不只一副身体。本教程只要两个网格体：`body` 和一副手臂。

| 文件里的网格体 | 是什么 | 现在 |
| --- | --- | --- |
| `body` | 头、身体和腿 | ✔ |
| `arms_wide` | 经典皮肤用的手臂（4 像素宽，像 Steve） | 皮肤是经典型就勾 |
| `arms_slim` | 纤细皮肤用的手臂（3 像素宽，像 Alex） | 皮肤是纤细型就勾 |
| `layer_*` | 皮肤外层：帽子、外套、袖子、裤子 | |
| `armor_*`、`cloak`、`elytra` | 盔甲、披风和鞘翅 | |

::: tip 选哪副手臂？
你在启动器或 minecraft.net 设置皮肤时选过「经典」还是「纤细」。手臂选错了，手臂上会出现透明的空条。
:::

现在它是一个**源模型**：ES 已经读出它的骨架、网格体、材质和动画片段，在各个资源页里以只读方式列出。

## 2. 放进预制体

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-place.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-place.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-place.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-place.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 把源模型页里的 `es_player` 格子拖进**层级（Hierarchy）**。
2. 选中 `es_player` 并展开。

| 层级里的 | 是 |
| --- | --- |
| `es_player` | 模型本身，已经带着一个**动画**（Animation）组件 |
| `root` | 骨架：每根骨骼都是一个对象 |
| `body`，以及 `arms_wide` 或 `arms_slim` | 网格体，各带一个**蒙皮网格体渲染器（Skinned Mesh Renderer）** |

::: tip 黑紫格子？
那是缺贴图的样子。`es_player.glb` 自己不带贴图：Minecraft 玩家的皮肤来自玩家本人。下一步给它一张。
:::

## 3. 给它皮肤

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-skin.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-skin.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-skin.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-skin.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 在资源面板里打开 **Material**（材质）页和它的 **global** 文件夹。
2. 在空白处右键 → **Add a New Resource**。
3. 双击新材质。把 **Base Color** 设成 **Player Skin**，然后点 **Save**。
4. 点 **Scene** 标签回到场景。选中 `body`，展开它的蒙皮网格体渲染器，把材质拖到 **Material 0** 上。
5. 手臂也一样。

**Player Skin** 显示穿着这个模型的玩家的皮肤；放在别的东西上时，显示你自己的皮肤。

## 4. 让它走起来

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-animate.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-animate.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-animate.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-animate.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 选中 `es_player`，展开它的动画组件。
2. 在资源面板里打开 **Animation**（动画）分组下的 **Animation Clip**（动画片段）页。从文件导入的片段在 **cache** 文件夹里。
3. 搜索 `walk_forward`，把它拖到 **Clip** 这一行。

场景里马上就播起来了。动画组件循环播放一个片段；也可以试试 `idle` 或 `sprint_forward`。

## 5. 保存，并在编辑器里试一试

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-play.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.en.vtt" srclang="en" label="English">
</video>
</figure>

1. **File → Save**。命名为 `my_first_entity.esprefab`，点 **Confirm**。
2. 点 **Game**（游戏）标签。在它的工具栏里把方式设成 **Play as Player**，**Worn As**（穿法）设成 **Skin**。
3. 按 **Play**：绿色按钮。
4. 点进画面就能操控：你正穿着自己的实体，镜头从你身后开始。按 **Esc** 把鼠标还给编辑器。
5. 按 **Stop**：红色按钮。

Play 会在一个**沙盒**里运行预制体：一个单独的临时世界，你在里面做的任何事都不会影响真实世界。方式决定预制体怎么进去：

| 方式 | 预制体 | 你 |
| --- | --- | --- |
| Play as Player（作为玩家玩） | 穿在你身上 | 亲自操控 |
| Place (Living)（放进去看·活体） | 放在你面前，作为能受伤的活体 | 旁观，自由飞行 |
| Place (Prop)（放进去看·道具） | 放在你面前 | 旁观，自由飞行 |

**Skin** 会在你穿着它时藏起你原来的模型，和第 7 步的 `skin` 一样。各种方式和穿法见[仿真](../editor/simulation.md)。

## 6. 在你的世界里生成

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-spawn.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-spawn.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-spawn.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-spawn.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 关闭编辑器：**File → Exit**。
2. 输入：

```mcfunction
/es spawn es:my_first_entity
```

实体出现在你前方几格，朝向和你一样，在原地走路。

## 7. 穿到自己身上

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-wear.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-wear.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-wear.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-wear.en.vtt" srclang="en" label="English">
</video>
</figure>

```mcfunction
/es mount @s body es:my_first_entity skin
```

按 F5 看看自己：你现在就是这个模型。命令最后一个词决定怎么穿：

| 结尾 | 你原来的模型 | 谁让你移动 |
| --- | --- | --- |
| `skin` | 隐藏 | Minecraft，和平时一样 |
| `additive`（或不写） | 照样画出来，和预制体叠在一起 | Minecraft，和平时一样 |
| `replace` | 隐藏 | 预制体自己的移动组件 |

这个预制体没有自己的移动组件，所以用 `skin`。不管你做什么，它都只播那一个片段；让动画跟着玩家的动作变，是动画蓝图的工作，在动画章里讲。

## 你刚才用到了什么

| 你做了 | 它是 | 了解更多 |
| --- | --- | --- |
| 导入 `es_player.glb` | 源模型和它的资产 | [核心概念：资产](./core-concepts.md#资产) |
| 在层级里搭出对象树 | 预制体 | [核心概念：预制体](./core-concepts.md#预制体) |
| 设置动画和蒙皮网格体渲染器 | 组件 | [核心概念：组件](./core-concepts.md#组件) |
| 按 Play | 在沙盒世界里的仿真 | [仿真](../editor/simulation.md) |
| `/es spawn`、`/es mount` | 实体 | [核心概念：实体](./core-concepts.md#实体) |

## 下一步

[编辑器导览](./editor-tour.md)：编辑器的其他部分，一块一块看。
