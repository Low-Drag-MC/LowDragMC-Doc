# Simulation

**Play** runs the open prefab in a **sandbox**: a world of its own, inside the editor. You try what you made at once, without leaving the editor and without touching your real world.

```mermaid
flowchart LR
    A[Your world] --> B[Play]
    B --> C[Sandbox]
    C --> D[Stop]
    D --> A
```

| When you | ES |
| --- | --- |
| Press **Play** | Notes down your player (inventory, health, effects, where you stand), makes the sandbox and takes you into it |
| Play in the sandbox | Runs the prefab there. Blocks you break, mobs you kill and time that passes stay in the sandbox |
| Press **Stop** | Brings you back as you were, puts back the game rules and the time it changed, and deletes the sandbox |

## Starting

1. Click the **Game** tab. Its bar holds the **mode** and the **stage**.
2. Press the green **Play** button (on the Game view's bar or the Scene's), or **Alt+P**.

A simulation runs the prefab as it is saved. With unsaved changes, Play asks first: **Save and Start**.

## Modes

<figure>
<img src="/assets/entitystudio/editor/sim-modes.webp" alt="The mode list open: Play as Player, Place (Living), Place (Prop)">
</figure>

| Mode | The prefab | You |
| --- | --- | --- |
| **Play as Player** | Worn by you | Play it, in Survival |
| **Place (Living)** | Put in front of you as a living entity, which can be hurt and die | Watch, in Spectator |
| **Place (Prop)** | Put in front of you | Watch, in Spectator |
| **Watch** (scenes only) | The scene runs | Watch, in Spectator |

One mode is marked **(Recommended)**, from what the prefab has:

| The prefab has | Recommended |
| --- | --- |
| Player Input | Play as Player |
| AI Controller or Ability System | Place (Living) |
| Neither | Place (Prop) |

The editor remembers the mode you picked for each prefab.

### Play as Player {#play-as-player}

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/getting-started/first-entity-play.webp" style="width: 100%">
<source src="/assets/entitystudio/getting-started/first-entity-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/getting-started/first-entity-play.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Play as Player puts the prefab on you. **Worn As**, beside the mode, says how:

<figure>
<img src="/assets/entitystudio/editor/sim-worn-as.webp" alt="The Worn As list open: As the Prefab Says, Skin, Replace, Additive">
</figure>

| Worn As | Your own model | What moves you |
| --- | --- | --- |
| **Skin** | Hidden | Minecraft, as usual |
| **Replace** | Hidden | The prefab's own movement |
| **Additive** | Still drawn, with the prefab over it | Minecraft, as usual |
| **As the Prefab Says** | What the root's **Worn As** says. Left on **Auto**: Replace if the prefab has Player Input, otherwise Additive |

The root's **Worn As** is also what `/es mount` uses when the command does not say.

## Stages

<figure>
<img src="/assets/entitystudio/editor/sim-stages.webp" alt="The stage list open: Superflat, This World, Scene">
</figure>

| Stage | The sandbox is | You start |
| --- | --- | --- |
| **Superflat** | A flat grass world | At its centre, at noon |
| **This World** | A copy of the dimension you are in | Where you stand, at the time it is there |
| **Scene** | A scene you pick, as it is saved | At its spawn, or where the Scene's camera is |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-this-world.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-this-world.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-this-world.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-this-world.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>This World: the house blown up in the sandbox is untouched in the real world.</figcaption>
</figure>

## The Game View

When the simulation starts, the editor switches to the **Game** view: the sandbox, as you see it.

| To | Do |
| --- | --- |
| Play | Click into the picture |
| Get the mouse back | **Esc** |
| Change game mode, time or weather, or heal | The buttons at the left of the Game view's bar |
| Pause / resume | The pause button, or the **Pause** key |
| Go on one tick | **Frame Skip**, while paused |
| Fill the screen with the game | **Alt+Enter**; again to come back |
| Stop | The red button, or **Alt+P** |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-pause-step.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-pause-step.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-pause-step.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-pause-step.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Pause, then Frame Skip: the walk moves on one tick at a time.</figcaption>
</figure>

The line under the picture always says what is going on, and which keys do what.

## Edit Mode

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-edit-mode.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-edit-mode.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-edit-mode.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-edit-mode.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

**Alt+E** turns Edit Mode on and off. The camera leaves the player, and the running world becomes something you can pick apart.

| To | Do |
| --- | --- |
| Fly | Hold the right button, then **W A S D**, **E**, **Q** |
| Select a body | Click it in the picture |
| Move or turn it | **W**, **E**, then drag the handles. **X** switches world and own axes |
| Put it on the floor | **End** |
| Look at it | **F** |
| Delete it | **Delete** |

## Runtime

The **Runtime** tab, beside the Hierarchy, lists everything in the running world: each body, what it wears, and the objects and components inside.

| To | Do |
| --- | --- |
| See a body or an object as it is now | Select it: the Inspector shows it |
| Choose whose copy you see | **This Client** or **Server**, at the top of Runtime |
| Look at a body | Double-click its row |
| Add an entity | **+** |
| Put a prefab on a body, or into the world | Drag it from Resources onto the body's row, or into the picture |
| Remove a body or a worn prefab | Right-click → **Delete Body** / **Remove Mount** |
| Open a component's debugger | Double-click it, see [Debugger](./debugger.md) |

Changes made in the Inspector here change that running copy only. To change the prefab, select it in the Hierarchy.

## Runtime Settings

<figure>
<img src="/assets/entitystudio/editor/runtime-settings.webp" alt="The Runtime Settings tab while simulating">
</figure>

| Group | Settings |
| --- | --- |
| Player | Game mode, health, food, invulnerable; heal, feed, clear effects |
| World | Time of day, daylight cycle, weather, weather cycle |
| Speed | Game speed: ×0.25, ×0.5, ×1, ×2 |
| Rules | Difficulty, mob spawning, keep inventory, mob griefing, natural regeneration, fall damage |

All of them go back as they were when the simulation stops.

## Changing the Prefab While It Runs

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/sim-hot-swap.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/sim-hot-swap.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/sim-hot-swap.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/sim-hot-swap.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Keep the simulation running, go back to the Scene, change the prefab and save (**Ctrl+S**). Everything in the sandbox made from it is rebuilt from the saved prefab at once. What it wears stays on; what it was in the middle of starts over.
