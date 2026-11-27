# 导入模型

模型文件经过导入对话框变成资产：骨架、网格体、材质、动画片段，要的话还有物理资产。

| 格式 | |
| --- | --- |
| `.glb`、`.gltf` | 推荐：骨架、蒙皮网格体、材质、动画 |
| `.obj` | 网格体和材质，没有骨架和动画 |
| `.fbx` | 不支持：在建模软件里导出 glTF，或者转换一下 |

## 开始导入

| 把文件拖到这里，或用这里的菜单 | 得到 |
| --- | --- |
| **Source Model** 页，或右键它 → **Import Model...** | 完整的对话框：Source Model 或 Separate Assets |
| **Skeleton**、**Mesh**、**Material**、**Animation Clip** 或 **Physics Asset** 页 | 只导这一种，作为独立资产，放进这一页正显示的文件夹 |
| **Assets** 标签 | 用 **Import as** 选一种类型，导进那里打开的文件夹 |

从任何文件管理器都能拖：把文件拖到编辑器上。

## 导入对话框

<figure>
<img src="/assets/entitystudio/assets/import-dialog-numbered.webp" alt="导入一个已经在项目里的文件时的对话框，各部分标了号">
</figure>

| # | 部分 | 作用 |
| --- | --- | --- |
| 1 | **Import As** | **Source Model** 或 **Separate Assets**，见[资产](./index.md#两种导入方式)。导入一个已经是源模型的文件时会多出 **Name Taken**：**Keep Both** 或 **Replace It** |
| 2 | 文件里有什么 | 每种一个列表。**All** 全选或全不选；只勾你要的 |
| 3 | **Settings** | 模型怎么导进来，见下 |
| 4 | **Import** | 导入，然后显示一份报告 |

### 设置

| 设置 | 默认 | 什么时候改 |
| --- | --- | --- |
| **Height in Blocks** | 1.9 | 模型要站成另一个高度。不管导出时用什么单位，它都会被做成正好这么高。0 表示关掉 |
| **Scale Factor** | 1 | Height in Blocks 为 0 时：文件里的一个单位变成这么多格 |
| **Face Forward** | 开 | 模型导进来前后反了：模型本来就是朝 Minecraft 的前方做的，就关掉它 |
| **Create Physics Asset** | 关 | 你要给骨架做布娃娃或物理刚体 |
| **Clips Loop** | 开 | 大多数片段应该只播一次 |
| **Extract Root Motion** | 开 | 片段里的位移应该留在动画里，而不是移动实体 |
| **Extract Vertical Root Motion** | 开 | 跳跃和下蹲应该留在动画里 |
| **Extract Root Motion Turn** | 开 | 根关节是髋部，它的摆动不应该让整个实体转向 |
| **Bake Helper Joints** | 关 | 髋部上方有个辅助关节，让绑定混合得不好 |

每个设置都有一个 **?**：鼠标悬停看完整说明。

## 导入源模型之后

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-settings.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-settings.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-settings.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/import-settings.en.vtt" srclang="en" label="English">
</video>
</figure>

| 想要 | 做法 |
| --- | --- |
| 改导入设置，或改导入哪些东西 | 选中源模型的格子：它的设置和列表都在检视面板里。每改一次就重新导入一次 |
| 看它导入了什么 | 格子上的 ▶ 会把它们列出来；可以拖，也可以双击查看 |
| 用它搭一个预制体 | 把它的格子拖进层级 |
| 和文件对一下 | 双击它的格子：文件变了就重新导入，并显示报告 |

文件本身保存在 `ldlib2/assets/es/sources/`。编辑器打开时，文件变过的源模型会重新导入。

::: warning 预制体保持搭建时的大小
已经用源模型搭好的预制体，在 **Height in Blocks** 或 **Scale Factor** 改了之后仍是原来的大小：它的骨骼存在预制体里。要用新大小，就从源模型重新搭一次。
:::

## 文件出了新版本

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-again.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-again.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-again.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/import-again.en.vtt" srclang="en" label="English">
</video>
</figure>

把这个文件再作为 Source Model 导入一次，然后选：

| Name Taken | 结果 |
| --- | --- |
| **Replace It** | 还是同一个源模型，改从新文件导入。用到它的东西照常工作 |
| **Keep Both**（默认） | 第二个源模型 `es_player_2`，和第一个并排 |

## 独立资产

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/import-separate.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/import-separate.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/import-separate.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/import-separate.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 选 **Separate Assets**，或者把文件拖到你要的那种类型的页上。
2. **Folder**：文件放到哪里。**...** 换一个；不能选 cache。
3. **List in resource panels**：勾上，这个文件夹就会出现在它现在存有资产的每一页上。
4. 勾上要导入的东西，点 **Import**。

纹理写在材质旁边。如果那里已经有同名文件，**Name Taken** 会问：**Replace**（覆盖），还是 **Keep Both**（新名字后面加一个数字）。

## 报告

<figure>
<img src="/assets/entitystudio/assets/import-report.webp" alt="一份导入报告：两个动画写进了一个文件夹">
</figure>

每次导入结束都有一份报告：资产放到了哪、每种多少个，然后是这个文件值得知道的情况，按严重程度着色。导入失败会说明原因。
