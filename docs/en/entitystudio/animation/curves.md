# Curves and Morph Targets

A **curve** is a named number that changes over a clip's or a montage's time, next to its bone keys: how far through a turn the body is, how much weight is on the left foot, how wide the mouth is open. When clips blend, their curves blend the same way, so the graph can read one value for whatever is playing.

## Adding a Curve

<figure>
<img src="/assets/entitystudio/animation/clip-curves.webp" alt="The clip editor on an editable copy of walk_forward, with a new curve under Curves">
<figcaption>A curve added to an editable copy of <code>walk_forward</code>.</figcaption>
</figure>

In the clip editor (or the montage editor), the **Curves** group of the timeline: **+** adds an empty curve. Name it, then double-click in its graph to add keys. Curves are identified by name: two clips with a curve of the same name feed the same value.

Clips imported from a file are read only: make an editable copy first, see [Clips](./clips.md). The clips of `es_player.glb` bring no curves of their own.

## Reading a Curve

| Where | How |
| --- | --- |
| Event Graph | **Get Curve Value** with the curve's name |
| A skeletal control or a Blend | **Alpha Input Type** → **Anim Curve Value**: the curve drives how strong it is |
| A Control Rig node | **Curves to Variables** |
| Morph targets | Automatically: see below |

## Morph Targets

A **morph target** (or blend shape) is a second shape of a mesh, such as a smile or a blink, mixed in by a weight from 0 to 1. ES imports morph targets from `.glb` and `.gltf` files with the mesh.

| To set a weight | How |
| --- | --- |
| By animation | A curve with **the same name as the morph target**: the Animation Blueprint sets every renderer's morph target of that name from the curve |
| By hand | The renderer's Inspector has a slider per morph target; one a curve drives is marked |
| By script | **Set Morph Weight** on the renderer |

::: warning
Morph target animation stored in the file itself (glTF `weights` channels) is not imported. Key the shapes as curves of the same names instead.
:::

`es_player.glb` has no morph targets: block models rarely need them.
