# Installation

## Requirements

| | |
| --- | --- |
| Minecraft | 1.21.1 |
| Loader | NeoForge 21.1.217 or newer |

| Mod | Where to get it |
| --- | --- |
| EntityStudio | `entitystudio-1.21.1-<version>-all.jar`. KilaGraph and MineBox3D are inside it |
| [LDLib2](../../ldlib2/) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ldlib) · [Modrinth](https://modrinth.com/mod/ldlib) |
| [Photon](../../photon2/) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/photon) · [Modrinth](https://modrinth.com/mod/photon-editor) |

Put all three jars in your `mods` folder, on the client and on a server. If LDLib2 or Photon is missing or too old, NeoForge names the version it needs when the game starts.

## Open the Editor

In a single-player world, run:

```mcfunction
/es editor
```

<figure>
<img src="/assets/entitystudio/getting-started/install-command.webp" alt="The chat with /es editor typed in">
<figcaption>Type it in the chat and press Enter. The editor opens empty; File → New starts a prefab.</figcaption>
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

ES is published to the FirstDark Maven snapshots repository. LDLib2, KilaGraph and Photon come with it as compile dependencies.

```gradle
repositories {
    maven { url = "https://maven.firstdark.dev/snapshots" }   // EntityStudio, LDLib2, KilaGraph, Photon, MineBox3D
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

Players of your mod install EntityStudio, LDLib2 and Photon, as in [Requirements](#requirements).

To expose your own Java methods and fields to ES node graphs, also add the annotation processor:

```gradle
dependencies {
    annotationProcessor "com.lowdragmc.entitystudio:entitystudio-script-processor:${entitystudio_version}"
}
```

## License

| What | License |
| --- | --- |
| EntityStudio | [GNU LGPL v3.0](https://github.com/Low-Drag-MC/EntityStudio/blob/master/LICENSE) |
| Photon 2, which EntityStudio requires | Its own: [CC BY-NC-SA 4.0 with additional terms](https://github.com/Low-Drag-MC/Photon/blob/1.21/LICENSE) |
| The built-in player model and its animations (`es:player`, `es_player.glb`) | MIT |

::: warning Photon 2's license applies too
Photon 2 is not part of EntityStudio, and the LGPL grants nothing for it. Anyone who uses, distributes or builds on EntityStudio must also comply with Photon 2's license, including its non-commercial terms, for the Photon 2 it runs with.
:::

## Next

[Core Concepts](./core-concepts.md) explains what the editor works with before you open it for real.
