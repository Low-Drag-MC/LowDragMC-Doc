# Emitters

Most effects take several emitters: an explosion has a flash, smoke, debris and a shock wave, each on a card of its own.

## Starting from a Template

**+ Emitter** opens a searchable panel:

| Group | Contents |
| --- | --- |
| **Empty** | A spawner and an output, nothing else |
| **Grid** | Particles are cells that stay in place, see [Grids](./smoke-liquids-grids.md#grids) |
| **Templates** | Fountain, burst, sparks, sparks with trails, flames, smoke puffs, dust, falling, swirl, debris, breaking apart, glow, shock ring, trail, beam, lightning, surface glitter, flickering light, simulated smoke, water and sand |
| **Copy from Library** | A copy of an emitter from any graph |
| **Inherit From** | Follows an emitter of another graph, see [Inheritance](#inherit) |

A template is only a beginning. It is made of ordinary modules that you can change as you like.

## Capacity

**Initialize → Capacity** is the most particles alive at once, and memory is set aside for all of them. When it is reached no more are born, and the numbers in the title turn orange.

You need about *spawned per second × longest lifetime*, or the number of a burst. A little to spare is enough; there is no need to double it.

## How Long It Spawns

The option **Runs** of the **Spawn** stage says when particles are born:

| Runs | Meaning |
| --- | --- |
| Without End | For as long as the effect plays |
| Once | For a while, and then no more |
| Again and Again | For a while, then a pause, over and over |
| Several Times | As often as you say |

**Delay Before** lets emitters begin one after another. It is easier to drag the bars in the [Timing](./editor.md#timing) panel.

An emitter can have several Spawn stages, for example a burst first and steady smoke after it.

Once the effect has ended no more are born, and those that are there live out their lifetime. Particles without a lifetime shrink away; **Update → Linger After End** says how fast. If they should go in their own way, such as dissolving, turn off **Shrink Away** next to it: they then stay as they are until that time is over.

## How Particles Are Arranged

**Initialize → Particles** decides how particles belong together:

| Form | Used for |
| --- | --- |
| **Single** | Each particle is born, moves and dies by itself. Most effects. |
| **Strips** | Each birth brings a whole strip, in order. For lightning, beams, ropes, grass and slashes. Spawn counts strips. |
| **Grid** | Particles fill a box and do not move. For water surfaces, spreading patterns and air flow. |

A strip is put together from modules that each do one thing, in any combination:

| Module | What it does |
| --- | --- |
| **Path** | Where the points are: between two points, through a list, around a shape. Move the end to have it grow. |
| **Jagged** | Leaves the path: in sudden jumps like lightning, smoothly like a ribbon, or for good like a crack. |
| **Branch** | Grows out of another strip. |
| **Bend in Wind** | Sways like grass and gives way to entities that walk through. |
| **Rope** | Keeps the distances between points, for ropes and chains. |
| **Pin** | Which points do not move. Put it above forces and Rope. |

<figure>
<img src="/assets/photon2/vfx/strips.webp" alt="Lightning, a beam, grass and a curtain made of strips">
<figcaption>What strips can be: chain lightning, a beam, sea anemones and a glowing curtain.</figcaption>
</figure>

## Triggers {#triggers}

A **Trigger** module has particles of one emitter bring to life particles of another. Add it, then drag a wire from the arrow at the end of its line:

- Drop it anywhere on another card to set that emitter off.
- Drop it on an empty spot to add a new emitter that is connected at once.
- Or tick emitters under **Sets Off** in the Graph Inspector. One trigger can set off several.

| When | Meaning |
| --- | --- |
| On Birth | In the step it is born |
| On Death | When its life is over or it is killed |
| On Collision | When it hits something. What lies on the ground or slides along it does not go off again |
| Over Time | So many times per second, such as smoke along the way |
| Over Distance | So many times per block moved, evenly spaced |
| Every Step | In each step. Use it with [Only When](./modules-and-values.md#conditions), for example above a certain speed |

Triggered particles are born where the one that triggered them is. **Inherit from Source** also hands over colour, velocity, size or any custom attribute. An emitter that is triggered needs no Spawn stage.

That happens once, at birth. To stay with the particle that set it off, use the module **Follow Source**: for the glow of a missile or the crumbs around a meteor. When the source is gone, its followers can stay, fly on or go with it. For other attributes of the source, use the node **Other Particle** with **By** set to **Source**.

Triggers can form a chain, and the last of them can lead to an **Output Event** that tells the game: to play a sound, to play another effect or to call your code, see [Playing and Controlling](./playing.md#output-events).

### A Trail Behind Each Particle {#trails}

A trail is an emitter of its own. The flying particle leaves a point behind for every bit of its way, and a **Ribbon Output** joins the points that come from the same particle.

- From the start: the template **Sparks with Trails** brings the sparks and their trails.
- For particles you already have: add **Trail Behind Each Particle** to their **Update**. The trigger and the emitter of the trail come connected.

The **Lifetime** of the points decides how long the trail is, and the trigger's **Over Distance** how close together they are.

## Reading Other Emitters

Once an emitter has a name, others can read it:

- The node **Other Particle** reads any attribute of a particle of another emitter.
- The node **Neighbors** counts the particles around, with their average velocity and direction.
- Modules such as **Stay On**, **Follow Trail** and **Attract** can have another emitter as their target.

The runes of the *Guardian*, for example, follow its stones, which are another emitter.

## Position and Rotation

Each emitter has a **Position** and a **Rotation** of its own in the Initialize stage, seen from the effect object. What its modules call **Local** counts from there. To put a whole emitter overhead or turn it, change this one place. It can be a curve, too.

## Inheritance {#inherit}

An emitter can inherit from an emitter of another graph in the library: it follows what changes there, and only records what you change here. Use it for families of effects, such as the same fire in five colours.

- New: **+ Emitter → Inherit From**.
- Make an existing emitter a parent: right-click its card → **Save to Library as Parent**.
- Lines you changed have a blue bar, lines that are only here a green one. Right-click → **Revert to Parent** takes a change back.
- To stop following: right-click → **Parent → Stop Inheriting**.

<figure>
<img src="/assets/photon2/vfx/inherit.webp" alt="The card of an emitter that inherits, with blue bars at changed lines">
<figcaption>An emitter that inherits. Its parent is named below the title; double-click to open it.</figcaption>
</figure>
