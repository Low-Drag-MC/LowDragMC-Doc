# Putting Prefabs into the World

A prefab reaches the world in one of two ways: as a new entity of its own, or worn by an entity that is already there, a player or any mob.

| Way | Command | The entity is |
| --- | --- | --- |
| Spawn | `/es spawn <prefab>` | A new ES entity, built from the prefab |
| Wear | `/es mount <targets> <name> <prefab> [how]` | Any existing entity: players, villagers, zombies… |

Both need operator permission (level 2). Before either, try the prefab in the editor with **Play**: see [Simulation](../editor/simulation.md).

## Spawning

| Command | Makes |
| --- | --- |
| `/es spawn es:my_first_entity` | An entity that wears the prefab, three blocks in front of you, facing the way you face. It has no health: nothing can hurt it |
| `/es spawn alive es:my_first_entity` | The same as a living entity: it has health and attributes, takes damage and can die |
| `/es spawn es:my_first_entity <blueprint>` | Plays another animation blueprint instead of the prefab's own |
| `/es clear` | Removes every entity `/es spawn` made in this world |

Scripts spawn prefabs too, with the **Spawn Prefab** node.

## Wearing

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/wear-on-villager.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/wear-on-villager.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/wear-on-villager.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/prefabs/wear-on-villager.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

```
/es mount @e[type=villager] body es:my_first_entity skin
```

| Part | Is |
| --- | --- |
| `<targets>` | Who wears it: `@s` for yourself, any entity selector |
| `<name>` | The name it is worn under. `body` is an entity's main look. Wearing another prefab under the same name replaces the first; another name adds a second one |
| `<prefab>` | The prefab, e.g. `es:my_first_entity` |
| `[how]` | How it is worn, below. Left out: the **Worn As** of the prefab's root object; if that is **Auto**, `additive` |

### How It Is Worn

| `[how]` | In the editor | The entity's own model | Who moves it | Use it for |
| --- | --- | --- | --- | --- |
| `skin` | Skin | Hidden | Minecraft, as before | A new look for a player or a mob |
| `additive` | Additive | Still drawn | Minecraft, as before | Something extra: a hat, wings, a backpack |
| `replace` | Replace | Hidden | The prefab's own movement components | A character of your own with its own movement, on a player |
| `control` | Moves Only | Still drawn | The prefab's movement components | Movement without a new look |
| `logic` | Logic | Still drawn; the prefab is not drawn | The prefab's movement components | Only the prefab's behaviour: abilities, scripts |

Each of these is a set of four switches; join them with `+` to make your own, such as `control+hide_self_render`.

| Switch | In the editor | On means |
| --- | --- | --- |
| `control` | Moves the Body | The prefab's movement drives where the entity goes |
| `hide_host_render` | Hides the Body's Own Model | The entity's own model is not drawn, only what it wears |
| `hide_self_render` | Not Drawn | The prefab is not drawn: it only does what its components do |
| `fit_host` | As Tall as the Body | The prefab is scaled to the entity's height |

To set how a prefab is usually worn, select its root object and set **Worn As**: then `/es mount` without `[how]`, and **Play as Player** in the editor, use it.

### Taking It Off

| Command | Does |
| --- | --- |
| `/es unmount <targets> <name>` | Takes off what is worn under that name |
| `/es status [target]` | Lists what an entity wears, and what moves it |

## After You Change a Prefab

| Where it is | To see the change |
| --- | --- |
| In a simulation in the editor | Save: the simulation reloads it at once |
| In your world | `/es reload` rebuilds every entity's prefabs from the saved files |
