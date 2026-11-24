# Coming from Other Engines

If you know Unity or Unreal, most ES ideas already have a name in your head. This page is the only place in this wiki that uses those names; every other page explains ES on its own terms.

::: info Close, not identical
"Closest" means the same job, not the same feature list. Each ES chapter says what the ES version does.
:::

## Building Blocks

| ES | Closest in Unity | Closest in Unreal |
| --- | --- | --- |
| Prefab | Prefab | Blueprint class of an Actor |
| Object (in a prefab) | GameObject | Actor / Scene Component |
| Component | Component | Actor Component |
| Scene (document) | Scene | Level Instance |
| Source model | Imported model (FBX) | Imported Skeletal Mesh |
| Resources panel | Project window | Content Browser |
| Play (in the editor) | Play Mode | Play In Editor |

## Animation

| ES | Closest in Unity | Closest in Unreal |
| --- | --- | --- |
| Animation Clip | Animation Clip | Animation Sequence |
| Animation component | Animation (legacy) component | "Use Animation Asset" mode |
| Animation Blueprint | Animator Controller | Animation Blueprint |
| Blend Space | Blend Tree | Blend Space |
| Montage | — | Anim Montage |
| Control Rig | Animation Rigging | Control Rig |
| Sequence | Timeline | Sequencer |

## Gameplay

| ES | Closest in Unity | Closest in Unreal |
| --- | --- | --- |
| Character Movement | Character Controller | Mover |
| Input Action / Input Context | Input System actions / action maps | Enhanced Input Action / Mapping Context |
| Ability System | — | Gameplay Ability System |
| State Tree | — | StateTree |
| World UI / HUD | World-space / screen-space Canvas | Widget Component / viewport widget |
| Script (node graph) | Visual Scripting | Blueprint graph |

## What Works Differently

| In ES | Why it matters |
| --- | --- |
| A prefab **is** the entity. `/es spawn` makes a new entity from it; `/es mount` puts it on an entity that already exists, a player or a vanilla mob. | There is no entity class to write and no model to attach separately. |
| Everything runs on a Minecraft server, single player included. The client draws and predicts. | Decide which side a piece of logic belongs to; ES components already know theirs. |
| Gameplay advances in ticks, 20 per second. Animation and drawing run every frame. | Game logic that runs "every update" runs 20 times a second, whatever the frame rate. |
| 1 block is the unit of length. An imported model is scaled to 1.9 blocks tall unless you change **Height in Blocks**. | Bring models in at any scale; set the height you want at import. |
