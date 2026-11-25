# Scenes

A **scene** is a piece of world saved as one file: its blocks, the entities in it, and markers called anchors. Place it anywhere in a world with one command: an arena with its boss, a camp with its guards, a room for a cutscene.

| | Prefab | Scene |
| --- | --- | --- |
| Holds | One tree of objects: one kind of entity | Blocks, plus any number of entities and anchors, each where it stands |
| Edited in | The Scene view, around the prefab | A world of its own, its **edit level**, which you walk around in |
| Goes into the world by | `/es spawn`, `/es mount` | `/es scene place` |
| File | `ldlib2/assets/<namespace>/prefabs/<name>.esprefab` | `ldlib2/assets/<namespace>/scenes/<name>.esscene` |

## Making One

**File → New → Scene**:

| Entry | Starts from |
| --- | --- |
| **Empty** | Nothing: a void or a superflat ground |
| **From the Current World** | A copy of the world you are in. Put the bounds round what the scene should keep |

<figure>
<img src="/assets/entitystudio/prefabs/scene-settings.webp" alt="A new scene: Scene Settings on the left with Import / Export, Background, Player and Bounds; its edit level in the Game view">
<figcaption>A new scene: its settings on the left, its edit level in the <b>Game</b> view.</figcaption>
</figure>

A new scene takes you straight into its **edit level**: a world of its own where nothing moves but you. The **Scene Settings** tab sets the rest:

| Group | Sets |
| --- | --- |
| **Import / Export** | **Import File…** (`.nbt`, `.schem`, `.litematic`, `.esscene`), **Import Structure…**, **Import Scene…**, **Export…** |
| **Background** | **Void** or **Superflat**: what is around the scene while you edit it |
| **Player** | **Spawn**: where Play starts you. **Plays As**: a prefab you wear when you play it |
| **Bounds** | The box the scene keeps when saved (**Min X** … **Max Z**). **Show Bounds** draws it; **Frame the Bounds** looks at it |

## Editing It

Click into the Game view's picture to move around and build. After you leave, **Edit in Its Level** on the Scene Settings tab takes you back in.

| To | Do |
| --- | --- |
| Build | By hand in creative, or with any building mod |
| Add an entity | Drag a prefab from Resources into the Game view picture |
| Add an anchor | **+** in the **Runtime** pane → **Add Anchor**: a named point for scripts to find |
| Try it | **Play** simulates a copy of the scene; **Stop** goes back to editing |
| Save | **File → Save** |

Only the host of a single-player world, or an operator, can edit scenes.

Select an entity in the Runtime pane to set what it is to the scene:

| Setting | Means |
| --- | --- |
| **Name** | What scripts find it by, once the scene is placed |
| **Tags** | Its tags, separated by commas; commands find it by them too |
| **Only in the Editor** | A stand-in to work by: neither a simulation nor a placed scene has it |
| **Spawned Later** | Not placed with the scene: it waits for a script to bring it in |
| **Spawn Anchor** | Play starts you here |

The prefabs worn by an entity in a scene can have overrides for that scene alone, just like a [nested prefab](./nested-prefabs.md#overrides).

## Placing It

```
/es scene place es:arena ~ ~ ~
```

| Argument | Default | Is |
| --- | --- | --- |
| `<scene>` | | The scene, e.g. `es:arena` |
| `[pos]` | Where you stand | Its corner |
| `[rotation]` | `none` | `clockwise_90`, `180` or `counterclockwise_90`, as for `/place template` |
| `[mirror]` | `none` | `front_back` or `left_right` |
| `[blocks]` | `all` | `all`, `skip_air` (keep what is there where the scene has air) or `keep_existing` |
| `[entities]` | `true` | Whether its entities come too |
| `[clear_entities]` | `false` | Whether entities already in the box are removed first |
| `[record]` | `true` | Whether the placement is remembered: what it placed, its anchors, and its entities that are spawned later |

| Command | Does |
| --- | --- |
| `/es scene placements` | Lists the placed scenes |
| `/es scene placements at [pos]` | The placement at a spot |
| `/es scene placements release <id>` | Forgets a placement's record. What it put into the world stays |

Scripts place scenes too, and find their entities and anchors by name.
