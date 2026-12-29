# VFX Graph (GPU Particles)

<VersionBadge version="next release" label="Since" icon="tag" />

A VFX graph is a particle system that lives entirely on the graphics card. Spawning, motion, collision and drawing all happen on the GPU, so hundreds of thousands of particles stay smooth, and effects become possible that CPU particles cannot do: smoke and water that flow, grains that push each other, particles that cling to a creature, patterns that spread.

<figure>
<img src="/assets/photon2/vfx/gallery.webp" alt="Built-in VFX graphs: hammer strike, sea shore, floodgate, missile swarm, frost prison, portal of sparks, meteor impact, LiDAR scanner, breaking statue, haunted bookshelf, mycelium and holy swords">
<figcaption>Some of the built-in graphs. Drag one from the resource panel into the scene to play it, or make a copy to take it apart.</figcaption>
</figure>

If you know Niagara from Unreal, this will feel familiar: an effect is made of **emitters**, an emitter is a stack of **modules** that run from top to bottom, and every value of a module can be fixed or come from a curve, a random number, a particle attribute or any computation.

## VFX Graph or Particle Emitter?

VFX graphs do not replace the [Particle Emitter](../particle-system/particle-emitter.md). Both can be used in the same effect.

| | Particle Emitter (CPU) | VFX Graph (GPU) |
| --- | --- | --- |
| Suitable particle count | Up to a few thousand | Thousands to over a million |
| Authoring | A fixed set of modules with switches and values | Modules combined freely, values computed by nodes |
| Particles that affect each other | No | Collision, flocking, neighbour search |
| Smoke, liquids, water surfaces | No | Yes |
| Models and textures of creatures | No | Yes |
| World collision | Blocks, entities, colliders | Blocks, fluids, entities, colliders, scene depth |
| Results available to code | At once | 1–3 frames late, as they are read back from the GPU |
| Requirements | Anything that runs the game | OpenGL 4.3 (no macOS) |

Keep using the Particle Emitter for small, simple effects. Choose a VFX graph when you need many particles, particles that react to each other, or motion of your own design.

## Terms

```mermaid
flowchart LR
    FX["FX project"] --> O["VFX Graph (GPU) object"]
    O --> G["VFX graph resource"]
    G --> E1["Emitter: sparks"]
    G --> E2["Emitter: smoke"]
    E1 --> M["Spawn → Initialize → Update → Output"]
```

- A **VFX graph** is a resource like a material or a mesh. It lives in the resource panel and can be shared by many effects.
- A **VFX Graph (GPU) object** sits in the hierarchy of an effect and plays a graph. It has its own position, variables, materials and playback settings, and never changes the graph itself.
- An **emitter** is one card of the graph. A graph can have many, and they can trigger and read each other.
- A **stage** is a part of an emitter: Spawn, Initialize, Update, Simulation Stage or Output.
- A **module** is one line of a stage that does one thing, such as *Gravity* or *Collide with Blocks*.
- An **exposed variable** is a value the graph offers to the outside. The object that plays it, the timeline and code can change it.

## Where to Go Next

| Goal | Page |
| --- | --- |
| Make a first effect in ten minutes | [Your First VFX Graph](./first-effect.md) |
| Get to know the editor | [The Editor](./editor.md) |
| Understand modules, value sources and conditions | [Modules and Values](./modules-and-values.md) |
| Use several emitters, templates, inheritance and triggers | [Emitters](./emitters.md) |
| Decide what particles look like | [Outputs](./outputs.md) |
| Smoke, fire, water, sand, surfaces, spreading patterns | [Smoke, Liquids and Grids](./smoke-liquids-grids.md) |
| Let an effect react to blocks, creatures and the scene | [Interacting with the World](./world.md) |
| Play it in the game, drive it from a timeline or code | [Playing and Controlling](./playing.md) |
| Keep the cost down, use shader packs | [Performance and Compatibility](./performance-and-compatibility.md) |
| Add your own modules in Java | [Extending](./extending.md) |
| See what the built-in graphs are | [Built-in Graphs](./examples.md) |
| Look up a module or node | [Module Reference](./module-reference.md), [Node Reference](./node-reference.md) |
