# 安装

## 需要

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| 加载器 | NeoForge 21.1.217 或更新 |

| 模组 | 从哪里下载 |
| --- | --- |
| EntityStudio | `entitystudio-1.21.1-<版本>-all.jar`，KilaGraph 和 MineBox3D 已经在里面 |
| [LDLib2](../../ldlib2/) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ldlib) · [Modrinth](https://modrinth.com/mod/ldlib) |
| [Photon](../../photon2/) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/photon) · [Modrinth](https://modrinth.com/mod/photon-editor) |

三个 jar 都放进 `mods` 文件夹，客户端和服务器都要装。LDLib2 或 Photon 没装或版本太旧时，NeoForge 会在游戏启动时告诉你需要哪个版本。

## 打开编辑器

在单人世界里输入：

```mcfunction
/es editor
```

<figure>
<img src="/assets/entitystudio/getting-started/install-command.webp" alt="聊天栏里输入了 /es editor">
<figcaption>在聊天栏输入后按回车。编辑器打开时是空的；File → New（新建）开始一个预制体。</figcaption>
</figure>

| 想要 | 做法 |
| --- | --- |
| 关闭编辑器 | **File → Exit**。按 Esc 不会关闭：在编辑器里它只是普通的按键输入。 |
| 让世界在旁边继续运行 | 在 **File → settings → Appearance（外观）** 里打开 **Open in Its Own Window（在独立窗口中打开）**，编辑器就会开在单独的桌面窗口里。 |

::: warning 只能在单人游戏里用
`/es editor` 在服务器上不能运行：编辑器改的是你自己游戏目录里的文件。
:::

你做的所有东西都保存在游戏目录的 `ldlib2` 文件夹里。

## 给模组开发者

ES 发布在 FirstDark 的 Maven snapshots 仓库，LDLib2、KilaGraph 和 Photon 会作为编译依赖一起带上。

```gradle
repositories {
    maven { url = "https://maven.firstdark.dev/snapshots" }   // EntityStudio, LDLib2, KilaGraph, Photon, MineBox3D
    mavenCentral()                                              // jglTF, Jackson
}

dependencies {
    implementation "com.lowdragmc.entitystudio:entitystudio-${minecraft_version}:${entitystudio_version}"
}
```

在 `neoforge.mods.toml` 里声明依赖，模组 id 是 `es`：

```toml
[[dependencies.${mod_id}]]
    modId = "es"
    type = "required"
    versionRange = "[21.0.0.1,)"
    ordering = "AFTER"
    side = "BOTH"
```

你的模组的玩家要装 EntityStudio、LDLib2 和 Photon，见[需要](#需要)。

想让自己的 Java 方法和字段出现在 ES 的节点图里，再加上注解处理器：

```gradle
dependencies {
    annotationProcessor "com.lowdragmc.entitystudio:entitystudio-script-processor:${entitystudio_version}"
}
```

## 许可证

| 内容 | 许可证 |
| --- | --- |
| EntityStudio | [GNU LGPL v3.0](https://github.com/Low-Drag-MC/EntityStudio/blob/master/LICENSE) |
| EntityStudio 依赖的 Photon 2 | 它自己的：[CC BY-NC-SA 4.0 加附加条款](https://github.com/Low-Drag-MC/Photon/blob/1.21/LICENSE) |
| 内置玩家模型和它的动画（`es:player`、`es_player.glb`） | MIT |

::: warning 同样要遵守 Photon 2 的许可证
Photon 2 不属于 EntityStudio，LGPL 也不授予任何 Photon 2 的权利。使用、分发 EntityStudio 或在它之上开发的人，都必须同时遵守 EntityStudio 运行所用的 Photon 2 的许可证，包括其中的非商业条款。
:::

## 下一步

正式打开编辑器之前，先看[核心概念](./core-concepts.md)，了解编辑器处理的是什么。
