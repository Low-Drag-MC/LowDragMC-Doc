# Interacting with the World

VFX graphs know the world around them, and work all of it out on the graphics card.

| What | What you can do with it |
| --- | --- |
| **Blocks, fluids** | Collide, stand on the ground, ask what is somewhere, get the light, cast rays |
| **Entities** | Collide, find the nearest, connect one after another, read their models and textures |
| **Photon colliders** | Collide, cast rays |
| **Photon force fields** | Feel the same fields as CPU particles do |
| **The scene** | Collide with everything visible, take colours and positions from the picture |
| **Shapes and meshes** | Be born on the surface, cling to it, collide, measure the distance |

## Blocks

- **Collide with Blocks** uses the true collision boxes, so slabs, fences and trapdoors are exact. Water and lava can count as well.
- **Place on Ground** puts particles onto the ground below; for rings, footprints and grass.
- **Kill in Blocks** is for rain that ends where it lands.
- The nodes **Block at Position** and **Light at Position** ask about any place.

This data covers a cube of 128 blocks around the effect object. Beyond it, particles see neither blocks nor light.

## Entities {#entities}

- **Nearest Entity** gives the position, direction, velocity and height of a target. For homing missiles and halos.
- **Entity by Number** gives the entities around one by one, from near to far or as a chain. The built-in graph **Chain Lightning** uses it.
- **Collide with Entities** lets particles bounce off creatures.

### Models of Creatures

**Position (Mesh)** and other modules can use an **Entity Model**: particles are placed on the surface of a creature, take the colour there and follow its movement.

<figure>
<img src="/assets/photon2/vfx/creatures.webp" alt="A creature turning to petals, a teleport, and afterimages">
<figcaption>The built-in graphs Gommage, Teleport Out and Afterimages. They work with any creature, players and those of other mods included.</figcaption>
</figure>

It can be the owner of the effect, the nearest creature or the nearest player. An effect can also hide the real creature for a while and show particles in its place, so that it really falls apart into petals.

To test this in the editor, turn on **Creatures** in the options of the preview.

## The Scene

**Collide with Scene** uses the depth of the picture, so particles hit whatever can be seen, also things that are no blocks. Where nothing can be seen there is no collision.

**Position (Scene)** puts particles onto visible surfaces. The built-in graph **LiDAR Scanner** is made that way.

## Rays

**Raycast World** tests blocks, fluids, entities and colliders at once and returns the nearest hit, its normal and what it hit. Use it for lasers that end at a wall and shock waves that follow the terrain.

Rays are expensive. If one ray in Initialize will do, do not cast one in every step of Update. When several modules need the same ray, store its result in a custom attribute.

## Shapes

All modules with a shape – Position (Shape), Conform to Shape, Collide with Shape, Kill in Shape and so on – share the same ones: sphere, box, cone, torus, circle, line, plane, cylinder, and patterns such as rings, rows, stars, spiral arms and honeycombs.

You can also use:

- **Meshes**: any model of the library.
- **Volumes**: vector fields from `.vf` and `.fga` files, or distance fields baked from a mesh. Those are worked out in the background and have no effect until they are ready.
