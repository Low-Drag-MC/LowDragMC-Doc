# 资产

预制体除了对象树，用到的一切都是**资产**：骨架、网格体、材质、动画片段、动画蓝图、技能……这一章讲资产是什么、放在哪、怎么互相找到，以及模型文件怎么变成资产。

```mermaid
flowchart LR
    A[模型文件] --> B[导入]
    B --> C[源模型]
    B --> D[独立资产]
    C --> E[模型资产]
    D --> E
    E --> F[预制体的组件]
```

| 步骤 | 发生什么 | 页面 |
| --- | --- | --- |
| 导入 | 读入 `.glb`、`.gltf` 或 `.obj` 文件，作为源模型或独立资产 | [导入模型](./importing-models.md) |
| 模型资产 | 骨架、网格体、材质和片段：模型带来的东西，每样都是一个单独的资产 | [骨架、网格体、材质与片段](./model-assets.md) |
| 预制体的组件 | 渲染器用网格体和材质，**动画**（Animation）组件用片段 | [第一个实体](../getting-started/first-entity.md) |

## 资产就是文件

每个资产是一个文件 `<名字>.<类型>.nbt`，放在游戏目录 `ldlib2/assets` 下的某个文件夹里。**资源面板**（Resources）每种类型一页地列出它们，见[资源面板](./resources-panel.md)。预制体例外：它们是 `ldlib2/assets/es/prefabs/` 下的 `.esprefab` 文件。

## 文件夹

资源面板的每一页列出存放这种类型的文件夹：

| 文件夹 | 放着 | 能不能改 |
| --- | --- | --- |
| **built-in** | ES 自带的资产，比如内置玩家的 | 不能 |
| **registered** | 模组用 Java 代码加的资产 | 不能 |
| **global** | 你的资产库，所有类型共用：`ldlib2/assets/ldlib2/resources/global/` | 能 |
| **cache** | 源模型导入出来的东西：`ldlib2/assets/es/cache/` | 不能 |
| 你自己的文件夹 | 你加到某一页上的、`ldlib2/assets` 下的任意文件夹 | 能 |

## 两种导入方式

| | **Source Model**（源模型） | **Separate Assets**（独立资产） |
| --- | --- | --- |
| 模型文件 | 留在项目里（`ldlib2/assets/es/sources/`） | 不留 |
| 得到 | **cache** 里的只读资产 | 你选的文件夹里的普通资产文件 |
| 之后改导入设置 | 立刻重新导入 | 再导一次 |
| 文件出了新版本 | 用 **Replace It** 导入：用到它的东西照常工作 | 再导一次，覆盖旧文件 |
| 适合 | 还要在别的软件里继续改的模型 | 想在 ES 里手动改的资产 |

## 引用

资产之间按路径互相指向：渲染器把它的材质存成 `file(./ldlib2/assets/my_mod/diamond.es_material.nbt)`。预制体则按 id 称呼：`es:my_first_entity` 就是 `ldlib2/assets/es/prefabs/my_first_entity.esprefab`。

::: warning 改名和移动会让引用失效
给资产改名、移动或删除它，不会更新指向它的地方：这些引用会失效。要改名就在用它之前改，或者改完之后把用到它的行重新设一遍。
:::

模组用 Java 注册的资产出现在各自那一页的 **registered** 文件夹里；怎么注册在 Java API 章讲。
