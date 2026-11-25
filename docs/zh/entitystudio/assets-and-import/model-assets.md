# 骨架、网格体、材质与片段

模型带来的四种资产：各自是做什么的，在哪里改。

| 资产 | 是 | 它的编辑器 | 来自源模型时 |
| --- | --- | --- | --- |
| 骨架 | 骨骼，以及它们怎么连在一起 | 骨骼、预览、混合配置 | 只读；**Create Copy** 复制一份能改的 |
| 网格体 | 形状，以及它怎么随骨骼弯曲 | 没有：它的格子显示成线框 | 只读 |
| 材质 | 网格体怎么画 | 类型、着色器、颜色和纹理、渲染状态 | 只读 |
| 动画片段 | 骨骼随时间变化的姿势 | 设置、预览和时间轴 | 只读；**Create Editable Copy** 复制一份能改的 |

## 材质

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/material-edit.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/material-edit.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/material-edit.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/material-edit.en.vtt" srclang="en" label="English">
</video>
<figcaption>一个画 Minecraft 钻石块纹理的新材质。</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/assets/material-editor.webp" alt="材质编辑器">
</figure>

| 设置 | 选项 |
| --- | --- |
| **Type** | 自己的网格体用 **Shader**；**Equipped Armor**、**Player Cape** 和 **Equipped Elytra** 画穿戴者身上穿着的东西 |
| **Shader** | **Lit**（受世界光照影响）、**Unlit**、**Lit Decal**、**Enchantment Glint** |
| **Base Color**、**Emission** | 颜色从哪来（见下），以及染色 |
| **Render State** | **Blend**（不透明、镂空、半透明、叠加）、**Two Sided**、镂空用的 **Cutoff** |

每个纹理设置都有一个来源：

| 来源 | 画 | 例如 |
| --- | --- | --- |
| **Texture** | 一个纹理文件，按名字 | 随模型带来的纹理 |
| **Player Skin** | 穿着它的玩家的皮肤 | 玩家模型，就像[第一个实体](../getting-started/first-entity.md#_3-给它皮肤)里那样 |
| **World UI** | 预制体画的一个世界 UI | 机器上的屏幕 |
| **White** | 纯白，于是染色就是它的颜色 | 纯色 |
| **Game Texture** | Minecraft 或模组的任意纹理，按 **Location** | `minecraft:textures/block/diamond_block.png` |
| **Atlas Sprite** | 纹理图集里的一个精灵 | 游戏拼好的方块纹理 |

按 **Save** 改动才会写进文件；在那之前只存在于编辑器的标签页里。

::: tip 改导入的材质
随源模型导入的材质是只读的。新建一个材质（在你的文件夹里 **Add a New Resource**），设好，再把它拖到渲染器的材质行上。
:::

## 动画片段

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/clip-copy.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/clip-copy.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/clip-copy.en.vtt" srclang="en" label="English">
</video>
</figure>

<figure>
<img src="/assets/entitystudio/assets/clip-editor.webp" alt="片段编辑器：设置、预览和时间轴">
</figure>

| 部分 | 放着 |
| --- | --- |
| **Basic Settings** | 循环、根运动、叠加、时长、帧率，以及预览显示什么 |
| **Preview** | 在模型上播放的片段 |
| **Timeline** | 通知、曲线和同步标记，在动画章讲 |

导入的片段是只读的：右键 → **Create Editable Copy**，把副本存到你选的文件夹并打开它。

## 骨架

<figure>
<img src="/assets/entitystudio/assets/skeleton-editor.webp" alt="骨架编辑器：骨骼、预览和混合配置">
</figure>

双击骨架，看它的骨骼，在预览里试一试。它自己的设置是**混合配置**（blend profile），在动画章讲。

## 网格体与纹理

网格体没有编辑器：渲染器照导入时的样子用它。纹理不是单独的资产：它们是写在用到它们的材质旁边的图片文件。
