# Variables

Variables are the values an Animation Blueprint works with: `Speed`, `Direction`, `Falling`, the clip a weapon swings with. The Event Graph and the Java Updates write them; the Anim Graph, its state machines' transition rules and its layers read them. One table serves the whole blueprint.

```mermaid
flowchart LR
    J["Java Updates"] --> V["Variables"]
    EG["Event Graph"] --> V
    S["Scripts"] --> V
    V --> AG["Anim Graph"]
    V --> TR["Transition rules"]
    V --> L["Layers"]
```

## Adding One

Click **+** on the **Variables** row of the Blueprint tab, or right-click → **Add Variable**. You get a `float` named `NewVar` (then `NewVar1`, `NewVar2`…), selected, with its settings in the Inspector. Rename it and pick its type there.

<figure>
<img src="/assets/entitystudio/animation/abp-variable-inspector.webp" alt="The Inspector with the variable Speed selected: Name, Type, Written By Vanilla Player, Scope, default value">
<figcaption>The variable <code>Speed</code> selected. <b>Written By</b> shows it is filled by a Java Update.</figcaption>
</figure>

## Variable Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Name** | `NewVar` | What the graphs and scripts call it. Case matters: `speed` is not `Speed` |
| **Type** | `float` | What it holds. A search box: type a few letters |
| **Written By** | | Shown only for a variable a picked Java Update writes: which one. See [Locked Variables](#locked-variables) |
| **Scope** | **Local** | **Exposed**: each prefab using the blueprint can give it its own value. **Local**: only the blueprint sets it |
| **Replicate** | Off | Sent from the server to the players' games. Only shown for types that can be sent |
| The default | 0, false, the type's empty value | Its value before anything sets it |

## Name

Type the new name in **Name**, or right-click the row → **Rename Variable**. A name already used, or a blank one, is refused: the field turns red.

Renaming changes every node that names the variable, in every graph: the Main Anim Graph, the Event Graph, each layer, inside every state machine and function. Nothing else needs fixing.

::: warning Scripts and commands name it too
A script's **Set Anim Variable**, `/es param`, and a component's **Blueprint Overrides** find the variable by its name. Those are not renamed with it.
:::

## Type

The type decides what the variable can hold, and so where it can be read.

| Type | Holds | Read by the Anim Graph |
| --- | --- | --- |
| `float` | A number with a fraction: a speed, an angle, a weight | Yes |
| `int` | A whole number: a state, an index into **Blend Poses by Int** | Yes |
| `bool` | True or false | Yes |
| `Vector3` | Three numbers: a direction, an angle per axis for **Modify Bone** | Yes |
| Other number types, such as `double` or `long` | Numbers, narrowed to a `float` inside the blueprint | Yes |
| An asset type (a clip, a blend space, a montage…) | Which asset: a weapon's swing, a character's idle | Yes, by a pin that takes that asset |
| Anything else the Event Graph knows (a movement component, an entity, a string…) | An object | The Event Graph; the Anim Graph only through a **Get Reference Variable** into a pin of that type |

::: info Numbers and objects
Numbers (`float`, `int`, `bool`, vectors) are what the Anim Graph blends on: a transition rule, a blend weight, a blend space's **X** read them. A variable holding an object, such as the movement component the Event Graph keeps hold of, lives beside them. The Event Graph can read and set it; the Anim Graph can only hand it to a node pin of the same type.
:::

Changing the type:

| Happens | Why |
| --- | --- |
| The default goes back to the new type's empty value | The old value does not fit |
| Every **Get** and **Set** of it changes its pin type | So wires stay honest |
| A wire that no longer fits is parked on a marker | It comes back by itself if you change the type back |
| The Inspector rebuilds | The default's row follows the type |

## Scope

| Scope | Who sets it | Use it for |
| --- | --- | --- |
| **Local** (default) | Only the blueprint: its Event Graph, its Java Updates, scripts at run time | Everything the blueprint works out for itself: `Speed`, `Direction`, `Falling` |
| **Exposed** | Also each prefab using it, on its component's **Blueprint Overrides** | What differs between characters sharing one blueprint: the idle clip, a walk speed scale, a left-handed switch |

An **Exposed** variable gets a row under **Blueprint Overrides** on every **Animation Blueprint** component that plays the blueprint. See [Blueprint Overrides](#blueprint-overrides).

## Replicate

Ticked, the variable's value is sent from the server to every player's game that draws the entity, whenever it changes.

| Tick it for | Leave it off for |
| --- | --- |
| What only the server knows: a stance, a charge level, which weapon is drawn | What each player's game can work out itself: speed, direction, on the ground. Reading the movement costs nothing and needs no sending |
| A value a server-side script sets with **Set Anim Variable** | A value the Event Graph sets every update: it would overwrite what came from the server anyway |

| Rule | |
| --- | --- |
| Who sends | The server. A player's own game may set the value early, as it predicts a montage; the server's value replaces it when it arrives |
| Which types | Numbers, and objects that can be written down, such as an asset. A variable holding a movement component or an entity cannot be sent: the tick is not offered |
| Java Update variables | Never: a Java Update writes them on every game, every frame. The tick is not offered |

::: warning Nothing is sent unless ticked
A variable set on the server by a script or a command reaches nobody's screen unless **Replicate** is ticked.
:::

## Default Value

The last rows of a variable's Inspector set its default: a number, a tick box, **X** / **Y** / **Z** for a vector, a picker for an asset. This is the value it starts with, and the one the preview plays on until you change **Preview Values**.

A variable written by a Java Update can still have its default changed: the preview plays on it, since Java Updates do not run there.

## Deleting One

Right-click its row → **Delete Variable**.

| Graph | What happens to nodes that used it |
| --- | --- |
| Event Graph | Its **Get Variable** and **Set Variable** nodes are deleted with it |
| Anim Graph, transition rules, layers | They stay, and the diagnostics bar says `Error: unknown variable: 'Speed'` until you delete them or add the variable back |

A variable written by a picked Java Update cannot be deleted; there is no **Delete Variable** on its row.

## Reading and Setting It

| Where | Read | Set |
| --- | --- | --- |
| Anim Graph and layers | **Get Speed** | No: a pose graph only reads |
| Transition rules | **Get Speed** | No |
| Event Graph | **Get Variable** | **Set Variable** |
| A Java Update | Yes | Yes |
| A script elsewhere on the prefab | **Get Anim Variable**: what scripts set, not what the Event Graph worked out | **Set Anim Variable** (`bool`, `float` or `int`) |
| The prefab | | **Blueprint Overrides**, **Exposed** variables only |
| A command | | `/es param`, `/es flag` |

To place one, drag its row from the Blueprint tab onto the graph. In the Event Graph a menu asks **Get Speed** or **Set Speed**. Double-clicking the row puts a **Get** in the middle of the graph in front.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-variable-drop.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-variable-drop.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-variable-drop.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-variable-drop.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Dropped on the Anim Graph, <code>Speed</code> becomes a getter. Dropped on the Event Graph, a menu asks for <b>Get Speed</b> or <b>Set Speed</b>.</figcaption>
</figure>

| Node | Pins |
| --- | --- |
| **Get Speed** (Anim Graph) | **Value**: its current value, of its type |
| **Get Variable** (Event Graph) | Its current value, of its type. Pick the variable in the graph's Inspector panel |
| **Set Variable** (Event Graph) | In: the run pin and the new value, of its type. Out: the run pin, to go on |

A **Set** later in the same update is seen by every **Get** after it: the Event Graph runs top to bottom, then the Anim Graph reads the result.

### Set from a Script

A script on the prefab (a weapon, an ability, the character's own logic) tells the animation what only it knows with **Set Anim Variable**: the variable's name, a type of **Bool**, **Float** or **Int**, the value. **Target** is the object carrying the Animation Blueprint, or the component itself; left unwired, the script's own object.

| What happens | |
| --- | --- |
| On the game that runs the script | Written at once; the Anim Graph reads it from the next update |
| On other players' games | Only if the variable is ticked **Replicate** and the script ran on the server |
| If the Event Graph sets the same name | The Event Graph wins: it runs after |

So split the work: the Event Graph reads the movement, scripts set what movement does not know.

### Set from a Command

| Command | Sets |
| --- | --- |
| `/es param <name> <value> [targets]` | A `float` variable |
| `/es flag <name> true [targets]`, `/es flag <name> false [targets]` | A `bool` variable |

Both act on every entity in `[targets]` that plays an Animation Blueprint: one made with `/es spawn` or `/es spawn alive`, or a player wearing a prefab. Without `[targets]`, the nearest such entity within 256 blocks other than you (`@s` sets your own). They set it on the server, so the variable must be ticked **Replicate** to show; the reply says `(not replicated: …)` when it is not. Handy to try a state machine in the world: `/es flag Armed true`.

## Blueprint Overrides

On a prefab, the **Animation Blueprint** component lists a row per **Exposed** variable under **Blueprint Overrides**: this prefab's own value.

<figure style="max-width: 380px">
<img src="/assets/entitystudio/animation/abp-blueprint-overrides.webp" alt="The Animation Blueprint component of es_player in my_first_entity, with Blueprint Overrides open: one row, Speed, set to 0">
<figcaption>With <code>Speed</code> made <b>Exposed</b> in <code>my_anim</code> and saved, the component shows a <b>Speed</b> row under <b>Blueprint Overrides</b>.</figcaption>
</figure>

| | |
| --- | --- |
| Row | The variable's name, with the editor its type has: a number, a tick box, an asset picker |
| Empty | The blueprint's own default |
| Saved | With the prefab. Both the server and the players' games build from the same prefab, so nothing is sent |
| Applied | When the blueprint is built for the entity: the Event Graph can still change it afterwards |

A blueprint that exposes nothing shows no **Blueprint Overrides** heading. Ticking **Exposed** and saving the blueprint adds the row to components already open in the Inspector.

## Locked Variables

A variable a picked Java Update writes is found by that update by its name and type, so while the update is picked:

| Cannot | Can |
| --- | --- |
| Rename it, change its type, delete it | Change its default |
| Tick **Replicate** | Read it in every graph; set it in the Event Graph, which runs after the update |

Its row shows a link icon, and its Inspector a **Written By** row. Removing the Java Update unlocks it; the variable stays, as an ordinary one. See [Java Updates](./java-updates.md).

## Next

- [The Event Graph](./event-graph.md): setting variables from the entity every update.
