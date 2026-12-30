# Smoke, Liquids and Grids

These three are real simulations: gas is stopped by walls and curls up, water flows and collects, and values in a grid spread to their neighbours. They cost more than plain particles, so mind the notes about cost.

## Smoke and Fire {#smoke}

The quickest way is the template **Simulated Smoke**, or a copy of the built-in graphs **Smoke Column** and **Burning Gas**.

<figure>
<img src="/assets/photon2/vfx/smoke.webp" alt="Smoke spreading through rooms, smoke with holes shot into it, and the blast of a meteor">
<figcaption>Simulated smoke and fire. It goes round walls and through doors, shots tear holes in it, and flames light it from within.</figcaption>
</figure>

**Smoke Output** does not draw particles. They are only the sources: each one gives off smoke and heat where it is, and pushes the gas the way it moves. The gas flows in a box that goes along with the effect. For an emitter in the world the box turns with the object about the vertical only, and the smoke already in it stays where it is. For an effect that can also face up or down, set **Box Turns** to **Like The Object**.

| Setting | What it does |
| --- | --- |
| Box Size, Box Center | How far it reaches. With an exposed variable it can grow or move while the effect plays: the smoke goes on in the new box. |
| Resolution | Cells along the longest side of the box, so how fine it is. It decides the cost together with the shape of the box. |
| Smoke / Heat per Second | How much each particle gives off. Heat makes smoke rise, and glow. |
| Buoyancy, Weight of the Smoke | Hot gas rises, cold smoke sinks. For dry ice, use a negative buoyancy. |
| Dissipation, Cooling | How fast smoke and heat fade |
| Swirl Strength, Turbulence | More of the small curls |
| Expansion | Hot gas pushes outward; for explosions |
| Hot / Cool Glow | The colours of the fire. Black for no fire. |
| Blocks / Bodies in the Way | Whether it flows around walls, entities and colliders |
| Limbs in the Way | Creatures are in the way with their arms, legs and heads as they move, instead of one box. A wave of the hand stirs the smoke. |
| Wind, Wind's Space | A wind in the whole box. In **Local** space it turns with the object, in **World** space it always blows the same way, such as east. |

The color, the wind, the buoyancy, the glow and the like are one for the whole body of smoke. They take a fixed value or an [exposed variable](./modules-and-values.md#sources), but nothing that is computed for each particle. With a variable they can change at any time while it plays, for example from white to black smoke along a timeline. The same goes for the look of a Liquid Output.

To have other particles drift with the smoke, give them **Carried by Smoke**. It suits embers and ash.

Several emitters can share one body of smoke: one of them has the **Smoke Output**, the others **Feed Smoke**. That is how the trails of many missiles take just one simulation.

### Where It Comes From

**Feeds Where** says where each particle puts its smoke:

| Option | Effect | Use |
| --- | --- | --- |
| Its Place | In a ball around the particle | Camp fires, chimneys |
| Its Way | Along the way it went in this step, without gaps however fast it is | Trails of meteors and splinters |
| A Line | All along a line from the particle to **End** | Beams, cracks, shots |
| The Space Around It | Spreads from the particle round corners and through doors, never through walls, until it takes up **Volume** | Smoke grenades, gas leaks |

**Clear Rate** does the opposite and takes smoke away. With no smoke and no heat, and a clear rate of 10 or more, shots and blasts tear holes in it. In smoke that fills a space, those close from their sides within **Holes Last**. The built-in graph **Smoke Grenade** works this way.

### Lighting

- [Dynamic lights of Photon](../dynamic-lights/index.md) nearby shine into the smoke, each from its place, and the smoke shades itself. **Lights with Shadow** is how many of the nearest it holds up. All of this costs nothing while there are no lights.
- With a higher **Forward Scattering** the rim gets brighter when a light is behind the smoke.
- With **Lighting** set to **World**, each part of the smoke is as bright as the world is there: more so next to a torch.

**Cost**: a box of 64 cells along each side takes about 0.6 ms per frame, 128 cells about 1.8 ms (RTX 4080 SUPER). Players can limit the time of all smoke together in Photon's config; it gets less detail by itself when it takes longer.

## Liquids, Sand and Snow {#liquids}

Put the **Liquid** module into Update with **Gravity** above it, and change the output to **Liquid Output**: the particles become a body of liquid. The templates **Simulated Water** and **Simulated Sand** have all of that connected.

<figure>
<img src="/assets/photon2/vfx/liquids.webp" alt="Water jet, floodgate, force field and sand">
<figcaption>Built-in graphs: Water Jet, Floodgate, Force Field and Sand.</figcaption>
</figure>

The **Material** of the module decides how it behaves:

| Material | Behaviour |
| --- | --- |
| Liquid | Flows, splashes and settles to a level. More **Viscosity** makes it like honey or lava. |
| Sand | Heaps up and slides when too steep |
| Snow | Packs together and breaks apart |
| Jelly | Springs back into shape |

**Liquid Output** draws in two ways: **Clear Liquid** bends the picture behind it and gets darker with depth; **Grains** is for sand and snow.

- A liquid only exists inside its box. **Box Size** and **Resolution** decide its reach and its finest streams. As with smoke, a variable can move the box or make it larger, and **Box Turns** says how it follows the object.
- It takes enough particles to make one body: spawn as many as fill the opening at their speed, about 8 to a cell.
- It flows around blocks, entities and colliders, and feels ordinary forces: attraction, turbulence and force fields can all push it.
- Fast water gets foam, controlled by **Liquid Foam**.
- Other particles float on it or go along with it with **Carried by Liquid**.

**Cost**: about 200,000 drops take 2–3 ms per frame at 60 FPS. Drawing depends on how much of the screen it covers, hardly on the number of drops.

## Grids {#grids}

Set **Initialize → Particles** to **Grid**, and the particles become the cells of a box. They are there from the start and neither move nor die, but they are still particles: they have custom attributes and can use any module and output.

There are three main uses.

### Water Surfaces

See the built-in graphs **Pond** and **Sea Shore**.

| Module | What it does |
| --- | --- |
| **Waves** | Ripples that run over water of a constant level. For ponds. |
| **Shallow Water** | Water that really flows: down the terrain, stopped by blocks, flooding and receding. Goes into a **Simulation Stage**. |
| **Stir** | Creatures, colliders or a point disturb the water |
| **Swell** | Waves that roll in from afar |
| **Foam**, **Water Look**, **Wet Ground** | Surf, the colour and refraction of water, and wet marks where it has been |

It is drawn by a **Surface Output**. Leaves, boats and froth are put on the water with **Float**.

### Spreading Patterns

Mycelium, frost, the edge of a fire, ink: each cell holds a value, **Spread** lets it flow to the neighbours, and rules of your own decide how it grows. **Mycelium** and **Ink Dissolve** are good examples.

### Air Flow

**Flow Along**, **Keep Volume** and **Swirl** together are a simple simulation of air that carries particles. See the built-in graph **Wind Field**.

### Between Particles and Grids

- The module **Add to Grid** lets other emitters write into cells: ripples from footsteps, heat from a torch.
- The node **Grid Value** lets any particle read the cell at a place.

<figure>
<img src="/assets/photon2/vfx/grids.webp" alt="Sea shore, mycelium, hologram map and the cracks of a hammer strike">
<figcaption>What grids can be: a sea shore, mycelium, a hologram map, and the glowing cracks of a hammer strike.</figcaption>
</figure>

## Which One?

| For | Use |
| --- | --- |
| A little steam, smoke far away | Plain quads with a smoke texture; far cheaper |
| Smoke that fills a room and turns corners, large explosions | Smoke |
| Fountains, pouring, streams that hit something | Liquid |
| Wide water, calm or with waves | Grid with Waves or Shallow Water |
| Patterns that grow | Grid with Spread |
