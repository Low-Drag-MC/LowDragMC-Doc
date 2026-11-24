# Installation

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| Loader | NeoForge 21.1.217 or newer |
| Mods to install | Only `entitystudio-1.21.1-<version>-all.jar`. LDLib2, KilaGraph and Photon are inside it. |

Put the jar in your `mods` folder, as with any mod.

## Open the Editor

In a single-player world, run:

```mcfunction
/es editor
```

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/open-editor.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/open-editor.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/open-editor.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/open-editor.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The editor opens empty. File → New starts a prefab; the tutorial does this first.</figcaption>
</figure>

| To | Do |
| --- | --- |
| Close the editor | **File → Exit**. Esc does not close it: in an editor it is ordinary typing. |
| Keep the world running beside it | Turn on **Open in Its Own Window** in **File → settings → Appearance**. The editor then opens in a desktop window of its own. |

::: warning Single-player only
`/es editor` refuses to run on a server: the editor works on the files in your own game directory.
:::

Everything you make is saved under the `ldlib2` folder of your game directory.

## For Mod Developers

ES is published to the FirstDark Maven snapshots repository. Its dependencies come with it.

```gradle
repositories {
    maven { url = "https://maven.firstdark.dev/snapshots" }   // EntityStudio, LDLib2, KilaGraph, Photon
    mavenCentral()                                              // jglTF, Jackson
}

dependencies {
    implementation "com.lowdragmc.entitystudio:entitystudio-${minecraft_version}:${entitystudio_version}"
}
```

Declare the dependency in `neoforge.mods.toml`. The mod id is `es`.

```toml
[[dependencies.${mod_id}]]
    modId = "es"
    type = "required"
    versionRange = "[21.0.0.1,)"
    ordering = "AFTER"
    side = "BOTH"
```

To expose your own Java methods and fields to ES node graphs, also add the annotation processor:

```gradle
dependencies {
    annotationProcessor "com.lowdragmc.entitystudio:entitystudio-script-processor:${entitystudio_version}"
}
```

## Next

[Core Concepts](./core-concepts.md) explains what the editor works with before you open it for real.
