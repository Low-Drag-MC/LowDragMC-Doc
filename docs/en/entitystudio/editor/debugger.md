# Debugger

The debugger shows what each component of an ES entity is doing right now, while the game runs: the clip an animation is on and how far in, the movement mode and velocity, the abilities and their tags, the state a state tree is in.

## Three Ways In

| Way in | Opens | Use it when |
| --- | --- | --- |
| `/es debugger` | A window of its own, beside the game | Playing in your world, with the debugger on a second screen |
| **Runtime**, in the editor | The same panels, inside the editor | Simulating a prefab |
| **F3 + E** | A summary over the game, no window | A quick look without opening anything |

## In the Editor

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/debugger-runtime.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/debugger-runtime.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/debugger-runtime.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/debugger-runtime.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Start a [simulation](./simulation.md).
2. In **Runtime**, unfold a body: what it wears, then its objects, then their components.
3. Double-click a component. Its debugger opens as a tab beside the Inspector.

Open as many as you like; each is a tab of its own.

## The Debugger Window

<figure>
<img src="/assets/entitystudio/editor/debugger-window.webp" alt="The debugger window, with an entity's Animation component open">
<figcaption><code>/es debugger</code>, with the walking entity's Animation component open.</figcaption>
</figure>

`/es debugger` opens a separate window. It works the same way: the left side lists the world, from each body down to its components; double-click a component to open it. The magnet button keeps the window above the game.

The window lists only the components that have a debugger.

## F3 + E

<figure>
<img src="/assets/entitystudio/editor/debug-overlay.webp" alt="The F3 + E summary over the game, describing the worn prefab's Animation component">
<figcaption>Wearing <code>my_first_entity</code>: the card in the corner is its Animation component.</figcaption>
</figure>

Hold **F3** and press **E** to turn the summary on or off. It shows the ES entity you are, and the one under your crosshair, a few lines per component. An entity is under the crosshair only if it has something to hit: a body shape or colliders.

## What Has a Debugger

| System | Components |
| --- | --- |
| Animation | Animation, Animation Blueprint (with its Control Rig) |
| Movement | Character Movement, Motion Warping |
| Input and camera | Player Input, Input Context, Controller, Camera, Spring Arm |
| Abilities | Ability System |
| Physics | Collider, Rigid Body, Physics Constraint |
| AI | AI Perception, State Tree |
| Logic | Script |
| UI | HUD, World UI |

Each system's chapter explains what its debugger shows.
