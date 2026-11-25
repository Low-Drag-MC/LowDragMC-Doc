# 资源面板

编辑器底部的**资源面板**（Resources）存放你的资产：每种类型一页，每页里是存放这种类型的文件夹。

<figure>
<img src="/assets/entitystudio/assets/resources-panel-numbered.webp" alt="资源面板的 Animation Clip 页，各部分标了号">
</figure>

| # | 部分 | 用来 |
| --- | --- | --- |
| 1 | 页 | 选类型。Animation、Physics、Input、Gameplay Abilities、AI 和 Scripts 是分组：先点分组，再点里面的页 |
| 2 | 文件夹 | 选显示这种类型的哪个文件夹 |
| 3 | 搜索与格子 | 按名字找资产、排序、对资产做操作 |
| 4 | 路径 | 看选中资产对应的文件 |

## 找资产

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/panel-browse.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/panel-browse.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/panel-browse.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/panel-browse.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 打开那种类型的页，有分组就先点分组。
2. 选一个文件夹。页面默认打开 **built-in**；你自己的资产在 **global** 或你加的文件夹里。
3. 在搜索框里输入，按名字筛选这个文件夹。旁边的按钮按名字、日期或大小排序。

右键页签那一条，可以移动它、藏起从来不用的页，或让它排成一行。

## 你自己的文件夹

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/panel-folders.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/panel-folders.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/panel-folders.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/panel-folders.en.vtt" srclang="en" label="English">
</video>
</figure>

1. 右键文件夹列表 → **New** → **file**。
2. 在 `ldlib2/assets` 下选一个文件夹，点 **Confirm**。还没有这个文件夹的话，先在文件管理器里或 Assets 标签里建好。

这个文件夹现在就列在这一页上了，里面的资产会出现在每个选择框里。你在里面放哪些类型，就把它加到哪些类型的页上。没列出的文件夹照样能用：里面的资产按路径找得到，只是不在面板里显示。

## 操作资产

<figure>
<img src="/assets/entitystudio/assets/tile-menu.webp" alt="资产的右键菜单">
</figure>

| 想要 | 做法 |
| --- | --- |
| 新建一个 | 右键空白处 → **Add a New Resource** |
| 编辑 | 双击，或右键 → **Edit** |
| 改名 | 右键 → **Rename**，输入，按 **Enter** |
| 复制到另一个文件夹 | 右键 → **Copy**，选文件夹和名字 |
| 复制路径 | 右键 → **Copy Path** |
| 删除 | 右键 → **Remove** |
| 使用 | 拖到检视面板的某一行上 |

有些类型有自己的菜单项：Source Model 页的 **Import Model...**，片段的 **Create Editable Copy**。

## Assets 标签

<figure>
<img src="/assets/entitystudio/assets/assets-tab.webp" alt="Assets 标签，显示 prefabs 文件夹">
</figure>

资源面板的第一个标签（文件夹图标）照磁盘上的样子显示你的文件：左边是文件夹，右边是里面的文件。用它建文件夹、移动文件、找到没有哪一页列出的文件。右键文件夹 → **Use As Resource Provider**，把它列到它那种类型的页上。从文件管理器拖进来的文件可以复制进来，也可以导入。

## 检视面板里的资产行

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/assets/asset-row.webp" style="width: 100%">
<source src="/assets/entitystudio/assets/asset-row.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/assets/asset-row.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/assets/asset-row.en.vtt" srclang="en" label="English">
</video>
</figure>

接受一个资产的设置，比如渲染器的 **Material 0**，就是一行资产行。

| 想要 | 做法 |
| --- | --- |
| 选资产 | 点这一行：选择框会搜索所有文件夹 |
| 清空 | 在选择框里选 **None**，或右键这一行 → **None** |
| 从资源面板设 | 把格子拖到这一行上 |
| 找到它用的资产 | 行右端的文件夹按钮会在 Assets 标签里打开那个文件 |
| 复制到另一行 | 右键 → copy，再右键另一行 → paste |
