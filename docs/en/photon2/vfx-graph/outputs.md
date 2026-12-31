# Outputs

An output decides how particles are drawn. An emitter can have several, for example to draw its particles as quads and have them give off light.

| Output | Draws | Used for |
| --- | --- | --- |
| **Quad Output** | A flat square for each particle | Sparks, smoke, glows, rain and snow |
| **Mesh Output** | A model for each particle | Debris, petals, missiles, fish |
| **Ribbon Output** | Particles joined to a band or tube | Trails, lightning, beams, ropes |
| **Surface Output** | A grid joined to one sheet | Water, cloth, holographic terrain |
| **Light Output** | A dynamic light for each particle | Sparks that light the blocks around |
| **Smoke Output** | Simulated smoke and fire | See [Smoke](./smoke-liquids-grids.md#smoke) |
| **Liquid Output** | Particles as one body of liquid, sand or snow | See [Liquids](./smoke-liquids-grids.md#liquids) |
| **Feed Smoke** | Nothing; its particles add to smoke that is simulated elsewhere | Many missile trails in one body of smoke |
| **Haze Output** | Nothing; players near a particle see less far | Sandstorms and mist, see [Haze](./world.md#haze) |

## Look

Select an output: **Look** in the Graph Inspector holds the material and the render settings, the same as those of a [Particle Emitter](../particle-system/rendering-materials-and-meshes.md). These materials work:

- Texture and Sprite materials
- The [Kila Material](../shaders-and-gpu/kila-material.md), with decals, dissolve and distortion
- [Shader graphs](../shaders-and-gpu/shader-graph-getting-started.md)
- Hand-written shader materials that read particle data the way Photon offers it, see [Additional GPU Data](../shaders-and-gpu/additional-gpu-data.md)

A new output has a look right away: soft dots for quads and a soft trail for ribbons, the model's own texture for meshes, and shaded white for surfaces. Pick another one from the material library, which has the common textures: fire, smoke, drops, glows, cracks and magic, with flipbooks among them.

The object that plays a graph can use other materials without touching other objects, see [Playing and Controlling](./playing.md#outputs).

### Which Way a Ribbon Faces

**Facing** of the **Ribbon Output** decides where the flat side of the band looks:

| Option | Good for |
| --- | --- |
| Camera | Beams, lightning and trails; the default |
| Axis | Slashes, flags and bands that lie on the ground. **Axis** can differ from particle to particle. |
| Particle | The particles' own *Orientation* |
| Least Twist | Bodies and cloth that loop and climb, such as dragons and scarves. Only the first point follows the axis; from there the band turns as little as its way allows and never flips over. |

## Modules That Only Change the Look

These belong into an output and leave the particle as it is:

| Module | What it does |
| --- | --- |
| **Attribute over Life** | Size, colour and alpha change over life, by speed or along a strip |
| **Orient** | Faces the camera, along the velocity, around an axis, or looks at a point |
| **Stretch by Speed** | The faster, the longer; for sparks and rain |
| **Flipbook** | Plays the frames of a texture, with smooth steps if you like |
| **Camera Fade** | Fades out very close to and very far from the camera |
| **Screen Size** | Keeps a minimum of pixels, so that small particles far away do not flicker |
| **Show** | Hides some of the particles. With two outputs, the same particles can be drawn in different ways. |
| **Shade** | Makes the side turned away from the light darker |

## Lighting

Quads, meshes and ribbons have an option **Lighting**:

| Option | Meaning |
| --- | --- |
| Full Bright | Always fully lit; for what glows |
| Object | The light where the effect object is |
| World | Each particle has the light where it is |
| Particle | The particle's *Light* attribute |

To have particles lit by [Photon's dynamic lights](../dynamic-lights/lit-particles-and-shaders.md), turn on **Lit by Dynamic Lights** in the material.

## Shadows {#shadows}

Quads, meshes, ribbons and surfaces have an option **Casts Shadow**, which is off. With it on, particles throw shadows onto ground and walls like blocks do, under a shader pack that has shadows.

- In the shadow, quads and ribbons that face the camera face the sun, so shadows do not get thin when you look from another side.
- What the texture leaves out throws no shadow. Texture, Sprite and Kila materials go by the alpha of their main texture; with your own shaders and shader graphs the whole particle does.
- Additive textures on black have no alpha, and their shadow is a full square. Particles that glow like this rarely need one.
- It costs about as much as drawing the particles once more: 0.2 ms for 100,000 quads on an RTX 4080 SUPER.
- At most about 400,000 quads (2.4 million vertices) of an output have a shadow.

## Order and Transparency

- **Sort** is automatic: only translucent materials are sorted from far to near.
- Outputs are drawn in the order of the cards and of the layers in their render settings.
- Many translucent particles on top of each other are expensive. Use fewer and larger ones where you can.

## Mesh Output

One output can have several meshes, and each particle takes one at random, by a number, or by its size on the screen for levels of detail. **Position (Mesh)** puts particles onto the surface of a model, which can also be a [creature](./world.md#entities).

- **A mesh by variable**: wire a mesh variable to **Mesh** of the output and it takes the place of the model in the look. One graph can then show a different model for each object.
- **The model's own texture**: pick **The Model's Own** in the material library, and creatures have their skin and blocks look like themselves. The texture of any material can be set to it, to add dissolve or glow on top.
- **Going away by dissolving**: with the material **Dissolving Model**, a model burns away from small holes with a glowing edge as the alpha of its particle goes from 1 to 0. Solid models cannot simply fade, so use this instead.
- **Solid models**: set the blend to **Opaque** and turn on **Depth Write**. With the **Layer** of the render settings set to **Opaque** as well, they are drawn before water and glass and look right behind them.
- **One piece each**: set **Choose Mesh By** to **Piece** for [things that break](./world.md#breaking).
