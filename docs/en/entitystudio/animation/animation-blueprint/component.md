# The Animation Blueprint Component

A blueprint plays on a prefab through the **Animation Blueprint** component: it names the blueprint, the rig it poses, and how it runs. This page goes through every row, how to put a blueprint on a prefab, the plain **Animation** component, and the functions scripts can call on both.

## Putting a Blueprint on a Prefab

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/abp-wear.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/abp-wear.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/abp-wear.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

`my_first_entity` from [Your First Entity](../../getting-started/first-entity.md) plays one clip with an **Animation** component. To give it `my_anim` instead, and walk with you in the game:

1. In `my_anim`, **Basic Settings** → **Java Updates** → **+** → **Vanilla Player**, and save. The prefab is worn as **Skin**, so Minecraft moves it: this update writes `Speed` from that movement. See [Java Updates](./java-updates.md#using-it-on-a-prefab-worn-as-skin).
2. Open `my_first_entity`. On `es_player`, remove the **Animation** component (**⋯ → Remove Component**): an object has one animation source.
3. **Add Component → Animation Blueprint**. Drag `my_anim` from Resources onto **Blueprint**.
4. From Resources → **Skeleton**, the **cache** folder, drag the `es_player` skeleton onto **Skeleton**: the rig the blueprint plays on.
5. Drag the `root` row of the Hierarchy onto **Root Bone**, onto the value box on the right of the row: the bones under it are matched to the skeleton's joints by name.
6. Save, and try it with **Play as Player**.

Steps 4 and 5 can be done in either order: the bones are matched as soon as both are set.

::: warning No Skeleton, no animation
**Skeleton** is required. Without it, nothing plays and the model stands in its rest pose: the skeleton decides which joint every node of the graph moves. An imported model's own **Animation** component has it filled in; an **Animation Blueprint** added by hand does not.
:::

## Every Row

<figure>
<img src="/assets/entitystudio/animation/abp-component-inspector.webp" alt="The Animation Blueprint component of es_player in the Inspector">
<figcaption>The <b>Animation Blueprint</b> component on <code>es_player</code>.</figcaption>
</figure>

In the Inspector, the rig's rows come first, then the blueprint's.

### The Rig

| Row | Default | What it does |
| --- | --- | --- |
| **Root Bone** | Set by an import; empty when added by hand | The top object of the rig's bones. Setting it matches the objects under it to the skeleton's joints by name; those objects then follow the pose, and anything put under a bone moves with it |
| **Physics Asset** | None; set by an import that made one | The rig's physics bodies and joints. A **Rigid Body** node with no physics asset of its own simulates this one |
| **Disable Rigid Body Anim Node** | Off | On: this entity's **Rigid Body** nodes pass the animation through and simulate nothing. For a character whose clothes should stay still, or one in a crowd |
| **Kinematic Bones Update Type** | **Skip Simulating Bones** | While some bodies simulate, whether the others follow the animation (**Skip Simulating Bones**) or stay where they are (**Skip All Bones**) |
| **Update Joints From Animation** | Off | On: each tick, a joint whose motor pulls toward a position aims at the angle the animation has it at. A ragdoll with its motors on then holds the animation's pose |
| **Ignore Radial Impulse** | Off | Radial impulses (an explosion's push) leave this body alone |
| **Ignore Radial Force** | Off | Radial forces leave this body alone |
| **Collision Preset** | **Ragdoll** | What its physics bodies in the world (a ragdoll, an arm flung by a hit) are and bump into. **Ragdoll**: creatures and players walk through them. **Physics Actor**: they stop creatures and players, are stood on and pushed by them, but never by their own entity |
| **Can Character Step Up On** | **(Owner)** | Whether a creature or player walking into those bodies steps up onto them. **(Owner)**: as its entity's body shape says; a character's says no, so its ragdoll is pushed, not climbed. Also **Yes**, **No** |

These rows are the same on the plain **Animation** component. Physics assets and ragdolls are covered in the Physics chapter. <!-- link: Physics chapter, when it exists -->

::: info Collision Preset is about physics only
Attacks and traces pass through a ragdoll for now, whatever its preset.
:::

### The Blueprint

| Row | Default | What it does |
| --- | --- | --- |
| **Blueprint** | None | The Animation Blueprint it runs. Changing it while the entity runs starts the new one with its own variables, at their defaults |
| **Skeleton** | None | The rig the blueprint plays on. Required, see above |
| **Layer Overlay** | Empty | Blueprints that fill this blueprint's animation layers. Changing it never restarts the blueprint. See [Animation Layers](./layers.md#filling-a-layer-from-another-blueprint) |
| **Speed** | 1 | Plays everything faster or slower: the graph, montages, and the Event Graph's **Delta Time**. 2 is twice as fast, 0 freezes it |

### Performance and Server

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Server Pose Evaluation** | **Never** | Whether the server poses this entity while a montage plays. **Never**: the server still advances montages, fires their notifies and moves the body by their root motion, with no pose. **While a Montage Plays**: the montage is laid over the rest pose on the server, so an object on a bone (a sword, a hit box) is where the animation puts it, for hit tests | The Anim Graph under the montage is not run on the server: during the blend in and out, the server's pose differs from what players see; the middle matches |
| **Update Rate Optimization** | Off | The smaller the entity is on screen, the less often its pose is worked out, with the frames between blended. For crowds | Leave it off for animation that drives gameplay: root motion travels the same distance in coarser steps, and notifies can land up to two frames late. Never applies in the editor's preview |
| **Pose Graph on Worker** | On | The Anim Graph is worked out on a worker thread, beside the game | Turn it off only for a custom node written in Java that reaches outside its own entity |
| **Event Graph on Worker** | On | The Java Updates and the Event Graph run on a worker thread too, when every node in them allows it | Turn it off when a node writes something shared (spawns a particle, plays a sound, changes another entity), and while debugging the graph. Turning it off leaves **Pose Graph on Worker** as it is |

See [Worker Threads](./index.md#worker-threads) and [Debugging and Performance](../debugging-and-performance.md#performance).

### Blueprint Overrides

A row for each variable the blueprint marks **Exposed**: this prefab's own value, with the editor its type has. Empty rows use the blueprint's default. The heading is hidden while the blueprint exposes nothing. See [Variables](./variables.md#blueprint-overrides).

## The Animation Component

The plain **Animation** component plays one clip, with no graph. It is what an imported model gets, so that it moves at once.

| Row | Default | What it does |
| --- | --- | --- |
| The rig's rows | | As above: **Root Bone**, **Physics Asset**… |
| **Clip** | Set by the import: the first of the model's clips | The clip it plays. Whether it loops is the clip's own setting |
| **Skeleton** | Set by the import | The rig it plays on |
| **Speed** | 1 | How fast the clip plays |

| | **Animation** | **Animation Blueprint** |
| --- | --- | --- |
| Plays | One clip | A whole graph: blends, state machines, layers |
| Montages | No | Yes, through a **Slot** node |
| Named notifies | Nobody hears them: there is no Event Graph | The Event Graph's **On Animation Notify** |
| Reacts to the entity | No | Yes |
| Use it for | Props, a flag, a door, an idle decoration, a first test | Characters, mobs, bosses: anything that reacts |

An object has one or the other. To swap, remove the **Animation** component and add **Animation Blueprint**, then set its **Skeleton** and **Root Bone** as in [the steps above](#putting-a-blueprint-on-a-prefab).

## Script Functions

What scripts (and the blueprint's own Event Graph) can call on the **Animation Blueprint** component. Search for them by name in **Add Node**.

### Montages

`montage` below is a montage asset, such as `swing`. Where it may be left empty, empty means "whichever is playing" or "every one".

| Function | Takes | Does | Gives |
| --- | --- | --- | --- |
| **Montage Play** | The montage, a play rate (1), what to give back (its length, or how long it plays at that rate), a start time in seconds, whether to stop every other montage in its group first (yes) | Plays it, with nothing to call back. For a notify's script; **Play Montage** is the one that waits for it to end | Its length or its duration; 0 if nothing played |
| **Montage Stop** | A blend-out time (below 0: the montage's own), the montage | Blends it out; empty: every playing one | |
| **Montage Jump To Section** | A section name, the montage | Jumps a playing montage to that section | |
| **Montage Set Next Section** | A section, the section to follow it, the montage | Changes which section plays next: a combo's next swing. Empty next section: none follows. A name that is not a section is refused | |
| **Montage Is Playing** | The montage | | Whether it plays and is not blending out; empty: whether any does |
| **Montage Is Active** | The montage | | Whether it is on and not blending out, paused or not |
| **Is Any Montage Playing** | | | Whether any montage is on at all, paused or blending out included |
| **Montage Set Play Rate** | The montage, a new rate (1; below 0 plays backwards) | Changes the speed of one already playing; empty: every one | |
| **Montage Get Play Rate** | The montage | | Its speed; 0 when not playing |
| **Montage Get Position** | The montage | | Where it is, in seconds; 0 when not playing |
| **Montage Set Position** | The montage, a position in seconds | Moves it there | |
| **Montage Get Current Section** | The montage | | The section it is in; empty when not playing |
| **Is Montage Window Open** | A notify name | | Whether a **Montage Notify Window** of that name is open on any montage: "may this be cut short now?" |

A montage name the library cannot find drops the call, with a line in the log. See [Montages and Slots](../montages.md#playing-a-montage).

### Others

| Function | Takes | Does |
| --- | --- | --- |
| **Save Pose Snapshot** | A name | Keeps the pose as drawn now under that name, for the blueprint's **Pose Snapshot** nodes: a body getting up blends out of where its ragdoll lay. Saving again under a name replaces it |
| **Reset Anim Instance Dynamics** | **Teleport Physics** or **Reset Physics** | After moving the body by hand, resets its **Rigid Body** nodes at their next update. **Teleport Physics** carries the bodies along as they hang; **Reset Physics** puts them back to the animation, still |

The rig's physics (ragdolls, impulses, constraints) has functions of its own, on both components; see the Physics chapter. <!-- link: Physics chapter, when it exists -->

### On the Animation Component

| Function | Does |
| --- | --- |
| **Play** | Plays the clip from where it is |
| **Pause** | Holds it where it is |
| **Stop** | Stops it and goes back to the start |
| **Is Playing** | Whether it is advancing |
| **Get Position** | Where the playhead is, in seconds |
| **Set Position** | Moves the playhead; with fire notifies on (the default), the notifies jumped over fire. Going back fires none |
| **Set Animation** | Puts another clip on, stopped at its start, at speed 1 |
| **Play Animation** | Puts a clip on and plays it from the start; the same clip again starts it over |

Its **Speed** can be read and set from scripts too.

## Next

- [Debugging and Performance](../debugging-and-performance.md): watching a blueprint run on an entity in the game.
