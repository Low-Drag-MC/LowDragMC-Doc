# Performance and Compatibility

## Hardware

VFX graphs need **OpenGL 4.3**. Graphics cards of the last ten years and most integrated ones have it. macOS stops at 4.1 and cannot play them.

Where it is not available VFX graphs do not play, while the other objects of the same effect go on as usual. If you care about those players, give them a simpler version made with the [Particle Emitter](../particle-system/particle-emitter.md).

## Shader Packs

The outputs of a VFX graph are drawn the same way as Photon's other particles, and get along with Iris just as well. A few things to know:

- Effects behind water and glass, and in front of or behind clouds, are treated as for the [Particle Emitter](../particle-system/rendering-materials-and-meshes.md).
- Decals blend colours only and take no part in the pack's lighting.
- Particles can throw shadows once their output is told to, see [Outputs](./outputs.md#shadows). Without a pack the game has no shadow map, and the option does nothing.
- With temporal anti-aliasing of a pack, fast particles smear a little.

## Where the Cost Comes From

The title of each card shows the GPU time of its emitter per frame. Hover it to see how much of that is simulating and how much is drawing. This number is better than any rule of thumb.

The table shows whole frames on an RTX 4080 SUPER, where an empty scene takes 1.9 ms.

| Particles | Particle Emitter (CPU) | VFX graph | VFX graph, sorted |
| --- | --- | --- | --- |
| 10,000 | 3.5 ms | 1.6 ms | 1.7 ms |
| 50,000 | 9.0 ms | – | – |
| 100,000 | – | 2.0 ms | 2.5 ms |
| 1,000,000 | – | 5.6 ms | 7.0 ms |

Emitters without particles take nothing from the graphics card: those that have not begun, are over or wait for a trigger rest by themselves. An effect can therefore have many emitters that take turns.

Simulating is usually cheap. Most trouble comes from drawing:

| What you see | Why, and what helps |
| --- | --- |
| Slow when you get close | Many translucent quads on top of each other. Use fewer, or have those right before the camera vanish with **Camera Fade**. |
| Slow with many tiny particles | Turn off sorting you do not need, turn on **Cull Off-Screen** of the output |
| Update is slow | Rays, neighbours and the **Octaves** of noise cost the most. Cast rays in Initialize and store the result. |
| Smoke is slow | Lower its resolution. The box only has to hold the smoke. |
| A liquid is slow | Turn on **Half Resolution** of its output, take fewer steps per second |
| It shows up late the first time | Its shaders are still compiling. The game does not freeze, and the effect catches up once they are done. Preload it to be ready in time. |

## Leaving Out What Nobody Sees

On the VFX graph object:

- **Pause Out of Sight** stops a looping effect while it is out of the picture. Off by default; turn it on for ambient effects that are always there.
- **Save by Distance** has the distances **Full up to** and **Least from**, with fewer and fewer particles in between and, if you like, none drawn beyond.
- **Cull** fits the box to where the particles really are, with **Follow Particles** or by recording once.

**Fewer Far Away** of a Spawn stage can be turned off for particles the effect cannot do without, such as those that form a bolt of lightning.

Particles far away can be drawn in a cheaper way:

- With two outputs, one with a **Draw Distance** and the other with the same distance as **Drawn From**: meshes close by and quads far away, for example.
- With one mesh output that has **Choose Mesh By** set to **Screen Size**, and several meshes, each simpler than the one before.
- **Gradual Change** lets particles change over one by one rather than all at the same distance. Two outputs that hand over to one another need the same value.

## Settings for Players

**Mods → Photon → Config → GPU Particles**, stored in `config/photon-client.toml` under `[gpu_particles]`.

| Setting | Key | Default (range) | What it does |
| --- | --- | --- | --- |
| Density | `density` | 1.0 (0.05–1) | The share of their particles that VFX graphs spawn |
| Particle budget | `budget` | 2000000 | About how many particles can be alive at once. Beyond it, the effects farthest away stop spawning first. |
| Smoke detail | `smoke_detail` | 1.0 (0.25–1) | The share of its cells along each side that smoke gets |
| Smoke time | `smoke_time` | 5.0 (0–100) | How many milliseconds per frame all smoke may take before it gets less detail by itself. 0 for no limit. |

How much effects may shake the view is set by **Camera shake** (`camera_shake`, 0–1, at the top level of the same file). 0 turns it off.

## Known Limits

- Particles more than 64 blocks from their object see neither blocks nor world light.
- Smoke, liquids and haze cast no shadows. The other outputs need a shader pack for theirs.
- Events reported to the game and light outputs come 1–3 frames late.
- A surface has at most 1024 cells along each side.
