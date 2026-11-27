# 嵌套预制体与覆盖

预制体里可以放别的预制体：两只手各一把剑、一顶帽子、一个背包。把剑单独做成一个预制体，放到每个要用的地方，以后改一下剑，每一把都会跟着变。每个地方仍然可以有几项设置和别处不同：这些就是**覆盖**。

```mermaid
flowchart LR
    S["预制体 sword"] --> A["在 grip_r 里"]
    S --> B["在 grip_l 里，覆盖：金色"]
```

这一页的剑就是[对象与组件](./objects-and-components.md#添加组件)里做的那把。

## 把预制体放进另一个预制体

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/place-sword.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/place-sword.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/place-sword.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/prefabs/place-sword.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 打开要放剑的那个预制体：`my_first_entity`。
2. 在**资源面板**（Resources）的 **Assets** 标签里，打开 `ldlib2/assets/es/prefabs`。
3. 把 `sword.esprefab` 拖到层级的某一行上。它会放在那个对象下面：放在 `grip_r` 上，剑就在右手里，跟着右手动。

放在空白处，它会放在根对象下面。拖到某一行上时按住 **Ctrl** 松手，会有更多选择：作为子对象加进去，或者用它替换那个对象。

| 嵌套预制体的 | 样子 |
| --- | --- |
| 顶层对象 | 那一行上有一个预制体图标 |
| 它的对象 | 名字是蓝色的。在这里不能移动或删除，只能在剑的预制体本身里改 |
| 你在它下面加的对象 | 名字以 `+` 开头 |
| 文件已经不在的预制体 | 红色。在文件回来之前，按保存时的样子保留 |

### 预制体行

<figure>
<img src="/assets/entitystudio/prefabs/prefab-header.webp" alt="一把嵌套的剑的检视面板：Prefab 'sword' 一行带 Open、Overrides 和 Replace 按钮，下面是它自己的几行">
<figcaption>选中嵌套预制体的顶层对象时，检视面板里会多出一行 <b>Prefab</b>。</figcaption>
</figure>

| 按钮 | 作用 |
| --- | --- |
| **Open**（打开） | 打开剑的预制体本身，改了每一把剑都变 |
| **Overrides**（覆盖） | 列出这一把剑改了什么，见下 |
| **Replace...**（替换...） | 换成另一个预制体 |

### 用对象做出预制体

反过来也行：把层级里的一行拖到 **Assets** 标签里的 `prefabs` 文件夹上。这个对象和它下面的一切会变成一个新的预制体，用对象的名字命名，那一行则变成这个新预制体的嵌套预制体。根对象不能这样拖出去。

拖的是嵌套预制体的顶层时，会先问你：**Original Prefab**（原始预制体，一个独立的新预制体）还是 **Prefab Variant**（预制体变体，见[变体](#变体)）。

## 覆盖

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/overrides.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/overrides.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/overrides.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/prefabs/overrides.en.vtt" srclang="en" label="English">
</video>
</figure>

在一把嵌套的剑上改任何东西，这个改动就是一个覆盖：它只属于这一处。剑的其余部分仍然跟着预制体走。

| 算作覆盖的 | 显示为 |
| --- | --- |
| 改过的设置 | 那一行旁边有一条蓝条，名字变粗 |
| 加上的组件或对象 | 组件的标题栏上有标记；对象的名字以 `+` 开头 |
| 移除的组件 | 一行灰色的 **Removed**（已移除），带 **Revert**（还原）和 **Apply Removal…**（应用移除…） |

顶层对象的名字、位置和旋转不算覆盖：每一处本来就各有各的。

| 想要 | 做法 |
| --- | --- |
| 撤掉一个覆盖 | 右键那一行 → **Revert** |
| 让它成为预制体自己的，每一把剑都这样 | 右键那一行 → **Apply to Prefab 'sword'**（应用到预制体 'sword'） |
| 看全部覆盖 | 检视面板里的 **Overrides** |

<figure>
<img src="/assets/entitystudio/prefabs/overrides-dialog.webp" alt="左手那把剑的覆盖列表：一项改过的物品，带 Revert 和 Apply 按钮">
<figcaption><b>Overrides</b>：每项改动各有自己的 <b>Revert</b> 和 <b>Apply…</b>，底部是 <b>Revert All</b> 和 <b>Apply All</b>。</figcaption>
</figure>

如果预制体改了，某个覆盖对应的设置在预制体里已经没有了，这个覆盖会作为未使用项留着；**Remove Unused**（移除未使用项）清掉它们。

预制体嵌套不止一层时，**Apply**（应用）会把每一层都列出来：**Apply to Prefab** 应用到这项设置所来自的那个预制体，**Apply as Override in Prefab**（在预制体中作为覆盖应用）把它作为覆盖保留在上一层。

## 预制体菜单

<figure>
<img src="/assets/entitystudio/prefabs/prefab-menu.webp" alt="右键嵌套的剑：Prefab 子菜单里有 Open Prefab、Replace、Unpack 和 Unpack Completely">
<figcaption>右键嵌套预制体的那一行 → <b>Prefab</b>。</figcaption>
</figure>

| 菜单项 | 作用 |
| --- | --- |
| **Open Prefab 'sword'**（打开预制体 'sword'） | 打开剑的预制体 |
| **Replace...** | 换成另一个预制体；它的覆盖会被丢掉 |
| **Replace and Keep Overrides...**（替换并保留覆盖...） | 换掉它，保留仍然对得上的覆盖 |
| **Revert All**（全部还原）/ **Apply All to Prefab**（全部应用到预制体） | 一次处理这一处的所有覆盖 |
| **Unpack**（解包） | 把它变成普通对象：不再和预制体关联。嵌套在它里面的预制体仍然是预制体 |
| **Unpack Completely**（完全解包） | 一样，但一直解到最底层 |

在普通对象上，**Prefab → Replace...** 把它换成一个预制体；**Reconnect Prefab...**（重新连接预制体...）把它重新变成放置的预制体，比如在 **Unpack** 之后：它和预制体不同的地方会作为覆盖保留。

## 变体

<figure>
<img src="/assets/entitystudio/prefabs/variant-menu.webp" alt="在 Assets 标签里右键一个预制体文件：Create Prefab Variant">
<figcaption>右键预制体的文件 → <b>Create Prefab Variant</b>。</figcaption>
</figure>

**变体**是由另一个预制体加上它自己的覆盖组成的预制体：`sword_variant` 就是那把剑，也许是金色的。改了剑，变体跟着变；改了变体，只有变体变。用它做一个系列：一个僵尸，和一个戴头盔的僵尸。

## 规则

| 规则 | 为什么 |
| --- | --- |
| 预制体不能包含它自己，隔几层也不行 | 否则永远没完 |
| 保存一个预制体，会更新每个包含它的已打开文档 | 你看到的始终是保存后的预制体加上覆盖 |
| 放进世界后，嵌套预制体就是树的一部分 | 实体不知道它是嵌套进来的：就是一棵树，一次建好 |
