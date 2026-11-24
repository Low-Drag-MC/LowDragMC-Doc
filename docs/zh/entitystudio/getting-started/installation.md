# 安装

## 需要

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| 加载器 | NeoForge 21.1.217 或更新 |
| 要装的模组 | 只要 `entitystudio-1.21.1-<版本>-all.jar`，LDLib2、KilaGraph 和 Photon 都在里面 |

和其他模组一样，把 jar 放进 `mods` 文件夹。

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

ES 发布在 FirstDark 的 Maven snapshots 仓库，依赖会一起带上。

```gradle
repositories {
    maven { url = "https://maven.firstdark.dev/snapshots" }   // EntityStudio, LDLib2, KilaGraph, Photon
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

想让自己的 Java 方法和字段出现在 ES 的节点图里，再加上注解处理器：

```gradle
dependencies {
    annotationProcessor "com.lowdragmc.entitystudio:entitystudio-script-processor:${entitystudio_version}"
}
```

## 下一步

正式打开编辑器之前，先看[核心概念](./core-concepts.md)，了解编辑器处理的是什么。
