# Animation Blueprints

An **Animation Blueprint** decides, every frame, what pose a model is in. It holds two graphs and the variables between them:

| Part | Runs | Does |
| --- | --- | --- |
| **Event Graph** | Each update | Reads the entity (how fast is it going, is it falling) and sets variables |
| **Variables** | | The values in between: `Speed`, `Direction`, `Falling` |
| **Main Anim Graph** | Each frame | Turns variables into a pose: blends clips, runs state machines, applies skeletal controls |

```mermaid
flowchart LR
    E["Entity"] --> EG["Event Graph"]
    EG --> V["Variables"]
    V --> AG["Anim Graph"]
    AG --> P["Pose"]
```

## The Editor

Make one in Resources → **Animation** → **Animation Blueprint** (right-click a folder → **Add a New Resource**), and double-click it.

<figure>
<img src="/assets/entitystudio/animation/abp-editor-numbered.webp" alt="The Animation Blueprint editor with its panes numbered">
<figcaption>The Animation Blueprint editor.</figcaption>
</figure>

| # | Pane | Holds |
| --- | --- | --- |
| 1 | **Preview** | The blueprint running on a model, live as you edit |
| 2 | **Blueprint** tab | **Basic Settings**, **Preview Values**, the graphs, **Animation Layers** and **Variables**. A **Skeleton** tab beside it lists the bones |
| 3 | Graph tabs | **Main Anim Graph** and **Event Graph**; each tab has its **Save** button |
| 4 | **Inspector** | Whatever is selected in the Blueprint tab |

There is no compile button: every change is checked at once, and problems show in a bar under the graph.

| In a graph | Do |
| --- | --- |
| Add a node | Right-click → **Add Node**, type to search |
| Add a state machine | Right-click → **Add State Machine** (Anim Graph only) |
| Play a clip or a blend space | Drag it from Resources onto the graph |
| Read a variable | Drag it from the Blueprint tab onto the graph. In the Event Graph, pick **Get** or **Set** |
| Connect | Drag from a pin to another pin |

## Variables

**+** on **Variables** adds one, a Float named `NewVar`. Select it to set:

| Setting | Means |
| --- | --- |
| **Name** | What graphs and scripts call it |
| **Type** | Float, Int, Bool, Vector… or any type the Event Graph knows, such as an entity |
| **Scope** | **Exposed**: each prefab using the blueprint can set its own value, on the component. **Local**: only the blueprint |
| **Replicate** | Sent from the server to every client, for values only the server knows |
| Default value | Its value before anything sets it |

## Your First Blueprint

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-setup.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-setup.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-setup.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Walk, trot and sprint blended by speed, with the `locomotion` blend space from [Blend Spaces](./blend-spaces.md):

1. Make a blueprint, name it `my_anim` and open it. In **Basic Settings**, set **Preview Subject** to **Prefab**, `es:my_first_entity` (a **Source Model**, `es_player`, works too).
2. **+** on **Variables**; name it `Speed`.
3. Drag `locomotion` from Resources onto the **Main Anim Graph**, and wire it into **Output Pose**.
4. Drag `Speed` onto the graph and wire it into the blend space's **X**.
5. In **Preview Values**, change **Speed**: the preview walks, trots, sprints. **Save**.

## Event Graph

The Event Graph fills the variables. **Event Update** runs every update, before the pose is worked out; **Delta Time** is the time since the last one.

| Event | Runs |
| --- | --- |
| **Event Update** | Every update |
| **Event Initialize Animation** | Once, when the blueprint starts |
| **Event Post Evaluate Animation** | After each pose is worked out |
| **On Animation Notify** | When a named notify fires, see [Notifies](./notifies.md) |
| Montage events | **On Montage Started**, **Blending Out**, **Ended**… |

To read the entity it runs on, start from **Get Owning Movement**: the movement component moving the entity. From it, **Get Ground Speed**, **Get Velocity**, **Is Falling**, **Is Crouching** and more; **Calculate Direction** turns a velocity into an angle for a direction blend space.

```mermaid
flowchart LR
    U(["Event Update"]) --> S["Set Speed"]
    M["Get Owning Movement"] --> G["Get Ground Speed"]
    G --> S
```

**Get Owning Movement** finds ES's own movement components, such as **Character Movement**. In the editor's preview there is none, so use **Preview Values** there.

### Java Updates

**Basic Settings → Java Updates** runs updates written in Java before the Event Graph. ES has one built in, **Vanilla Player**: it reads a vanilla entity, a player or a mob moved by Minecraft, and writes the variables it knows if the blueprint declares them: `Speed` (blocks per second), `Direction` (degrees from facing), and more for the built-in player's actions. A blueprint with a `Speed` variable and this update animates on any player or mob wearing it with **skin**.

## Using It on a Prefab

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-wear.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-wear.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

To walk with you in the game, `Speed` has to come from the entity. `my_first_entity` is worn as **Skin**, so Minecraft moves it: give the blueprint the **Vanilla Player** Java Update (Basic Settings → **Java Updates** → **+**), which writes `Speed` from how Minecraft moves the wearer. Then:

1. On `es_player` in your prefab, remove the **Animation** component (**⋯ → Remove Component**): an object has one animation source.
2. **Add Component → Animation Blueprint**. Drag your blueprint onto **Blueprint**.
3. From Resources → **Skeleton** (the **cache** folder), drag the `es_player` skeleton onto **Skeleton**: the rig the blueprint plays on.
4. Drag the `root` row of the Hierarchy onto **Root Bone**: the bones under it are found by the skeleton's joint names.
5. Save, and try it with **Play as Player**.

| Animation Blueprint component | Means |
| --- | --- |
| **Blueprint** | The blueprint it runs |
| **Speed** | Plays everything faster or slower |
| **Layer Overlay** | Blueprints that fill its [animation layers](./blending.md#animation-layers) |
| **Blueprint Overrides** | A row per **Exposed** variable: this prefab's own value |
| **Skeleton** | The rig it plays on. Required: which skeleton decides every joint the graph moves |
| **Root Bone** | Where its bones are |
| Performance switches | See [Performance](./debugging-and-performance.md#performance) |
