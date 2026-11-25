# Objects and Components

An object is a place in the tree; its components are what it does. This page covers turning them on and off, adding components, the rules for which can go together, and which side of the game each runs on. Selecting, renaming and moving objects are in [Hierarchy and Inspector](../editor/hierarchy-and-inspector.md).

## Three Switches

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/switches.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/switches.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/switches.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/prefabs/switches.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| Switch | Where | Off means | Saved in the prefab |
| --- | --- | --- | --- |
| Component switch | On the component's bar | That component does nothing: no tick, no animation, no drawing | Yes |
| **Visible** | The object's rows in the Inspector | The object and everything under it is not drawn. It still runs and still moves what it moves | Yes |
| **Enabled** | The object's rows in the Inspector | The object and everything under it stops: every component on them does nothing | Yes |
| Eye | The start of a Hierarchy row | Hidden while you edit, so you can see past it | No, only this editing session |

::: tip
Turning off a movement component hands the entity back to Minecraft's own movement; it does not leave it frozen in place.
:::

## Components

<figure>
<img src="/assets/entitystudio/prefabs/component-bar.webp" alt="A component's bar in the Inspector: fold arrow, icon, switch, name and the ⋯ button">
<figcaption>A component's bar.</figcaption>
</figure>

| From the left | Does |
| --- | --- |
| Arrow and name | Fold or unfold the settings. Hover the name to read what the component does |
| Switch | Turn it on or off |
| **⋯** | **Move Up**, **Move Down**, **Remove Component**. On a nested prefab, also **Revert** and **Apply**, see [Nested Prefabs](./nested-prefabs.md#overrides) |

### Adding One

<figure>
<img src="/assets/entitystudio/prefabs/add-component-collider.webp" alt="Add Component searched for collider: Hurt Box, Shield, Attack Volume and Trigger, with a description beside the list">
<figcaption><b>Add Component</b>, searched for <code>collider</code>. The panel on the left describes the selected row.</figcaption>
</figure>

**Add Component** at the bottom of the Inspector lists every component by category: Rendering, Animation, Movement, Collision, Control, Gameplay. Type to search, click a row to read about it, double-click to add it.

| In the list | Means |
| --- | --- |
| A component with rows under it | Ready-made setups of one component. **Collider** comes as **Hurt Box**, **Shield**, **Attack Volume** and **Trigger** |
| A component missing from the list | This object cannot take it, see the rules below |
| **One per object** | A second one is not allowed on the same object |
| **Client only** | It exists only in the game you play, not on the server |
| **Adds … too** | Other components it needs come with it |

A component comes in folded. Here is one added and set up, a sword drawn by an **Item Renderer**:

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/prefabs/make-sword.webp" style="width: 100%">
<source src="/assets/entitystudio/prefabs/make-sword.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/prefabs/make-sword.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/prefabs/make-sword.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. **File → New → Prefab → Empty**. Select its root object and name it `sword`.
2. **Add Component**, search `item`, double-click **Item Renderer**.
3. Unfold **Item**, click the item, type `diamond_sword` and click **Diamond Sword**.
4. Set **Display Context** to **Held**: the sword is drawn the way a hand holds it.
5. **File → Save**, name it `sword`. It is `es:sword` from now on; [Nested Prefabs](./nested-prefabs.md) puts it in a hand.

### Rules

| Rule | Which components |
| --- | --- |
| One per object | Skinned Mesh Renderer, Mesh Renderer, Animation Blueprint, Character Movement, Player Skin, Body Shape, Player Input, Controller, AI Controller, Path Following, Nav Mover, AI Perception, AI Perception Stimuli Source, Camera, Spring Arm, Ability System, Rigid Body, Motion Warping, World Reticle and the three target actors |
| One animation source per object | **Animation** and **Animation Blueprint** both pose the skeleton: an object has one or the other |
| Added together | **Player Input** brings **Input Context** and **Controller**. **AI Controller** brings **Path Following** and **Nav Mover** |

Anything else can go on an object any number of times: several colliders, several item renderers.

A component looks for the others it works with on the same entity: an **Animation Blueprint** reads the **Character Movement** of its entity, a **Spring Arm** carries the **Camera** under it. Where a component expects another, its description says so.

## Server and Client

A world runs on a server, even in single player; each player's game is a client. Every component knows its side, so a prefab works in multiplayer without extra settings. It matters when you write scripts or wonder why something is not seen by others.

| Runs | Components |
| --- | --- |
| Drawn on clients | Every renderer, World UI, HUD, Light, Camera, Spring Arm, Player Skin. Photon FX Player exists only on clients |
| Server | AI Controller, Path Following, Nav components, AI Perception, Boss Bar, Radius Target Actor, Radial Force, Sequence Player. State Tree by default |
| Both | Collider, Script, Rigid Body, Physics Constraint, Physical Animation, Motion Warping. Character Movement: the client predicts, the server corrects. Ability System: decided on the server, synced to clients |
| Split | Animation Blueprint: its Event Graph runs on clients, the server keeps montages in step |
| The controlling player only | Input Context, World Reticle, the trace target actors |

The full list is in [Components](./components.md).
