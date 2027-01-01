# Interacting with the World

VFX graphs know the world around them, and work all of it out on the graphics card.

| What | What you can do with it |
| --- | --- |
| **Blocks, fluids** | Collide, stand on the ground, ask what is somewhere, get the light, cast rays |
| **Entities** | Collide, find the nearest, connect one after another, read their models and textures |
| **Photon colliders** | Collide, cast rays |
| **Rigid bodies** | Collide, cast rays, be in the way of smoke and liquids. Needs MineBox3D |
| **Photon force fields** | Feel the same fields as CPU particles do |
| **The scene** | Collide with everything visible, take colours and positions from the picture |
| **Shapes and meshes** | Be born on the surface, cling to it, collide, measure the distance |

## Blocks

- **Collide with Blocks** uses the true collision boxes, so slabs, fences and trapdoors are exact. Water and lava can count as well.
- **Place on Ground** puts particles onto the ground below; for rings, footprints and grass.
- **Kill in Blocks** is for rain that ends where it lands.
- **Crawl** has particles walk on the surface of blocks, up walls and over edges; for swarms of insects. The built-in graph **Silverfish Horde** uses it.
- **Steer Clear** looks ahead and turns particles away before they hit something; for fish and birds. It also avoids entities, colliders and rigid bodies.
- The nodes **Block at Position** and **Light at Position** ask about any place.

This data covers a cube of 256 blocks around the effect object. Beyond it, particles see neither blocks nor light.

## Entities {#entities}

- **Nearest Entity** gives the position, direction, velocity and height of a target. For homing missiles and halos.
- **Entity by Number** gives the entities around one by one, from near to far or as a chain. The built-in graph **Chain Lightning** uses it.
- **Collide with Entities** lets particles bounce off creatures.

All of them have **Parts**. By default the whole body is one box; pick **Head**, **Hands**, **Feet** or **Every Limb** instead. **Entity by Number** also gives the **End** of a limb and how fast that moves, for flames from hands or dust under feet. The built-in graph **Smoke of Hands and Feet** uses it. A creature whose model is not made of boxes stays whole.

### Models of Creatures

**Position (Mesh)** and other modules can use an **Entity Model**: particles are placed on the surface of a creature, take the colour there and follow its movement.

<figure>
<img src="/assets/photon2/vfx/creatures.webp" alt="A creature turning to petals, a teleport, and afterimages">
<figcaption>The built-in graphs Gommage, Teleport Out and Afterimages. They work with any creature, players and those of other mods included.</figcaption>
</figure>

It can be the owner of the effect, the nearest creature or the nearest player. An effect can also hide the real creature for a while and show particles in its place, so that it really falls apart into petals.

You also decide when: **Hidden After** keeps the real one a little longer, until the particles cover it, and after **Hidden For** it comes back.

To test this in the editor, turn on **Creatures** in the options of the preview. They can walk, too, and you can choose which kind has the effect.

## Things That Break {#breaking}

A model can stand there whole and then fall to pieces. The template **Breaking Apart** is the quickest way to begin. It is made of these parts:

| Part | What it does |
| --- | --- |
| The model source **Broken Model** | Cuts any model into as many pieces as you say and closes the cuts. The model can be a block, blocks of the world, a creature or a file. |
| **Smaller Near** and **Place of the Blow** of the Broken Model | Splinters where it was hit, large pieces farther away |
| **Inside** of the Broken Model | What the cuts look like: as outside, a block, or a whole texture. With **Nothing, Hollow** only a shell is left, like glass or porcelain. |
| **Position: Pieces of a Mesh** | Each particle becomes one piece, in the place where that belongs |
| **Mesh Info → Pieces** | Wired to the count of a **Spawn Burst**, so that as many are born as there are pieces |
| **Hold Together** (optional) | Keeps everything in place until it is hit or nothing holds it up. What stands on pieces that are gone comes down. |
| **Come to Rest** (optional) | Has pieces lie still where they landed, without trembling and without the cost of collisions |
| A mesh output with **Choose Mesh By** set to **Piece** | Each particle draws only its own piece |

All of them need the same mesh. Make it an **exposed variable** and wire that to **Position: Pieces of a Mesh**, to **Mesh Info** and to the **Mesh** of the output: then there is one place to change it, and every object that plays the graph can have a model of its own.

The built-in graph **Breaking Statue** shows all of it: send it the event `hit` and the statue breaks where it was hit.

## The Scene

**Collide with Scene** uses the depth of the picture, so particles hit whatever can be seen, also things that are no blocks. Where nothing can be seen there is no collision.

**Position (Scene)** puts particles onto visible surfaces. The built-in graph **LiDAR Scanner** is made that way.

## Haze {#haze}

**Haze Output** moves the fog of the world closer and gives it the colour of the particle: for sandstorms, mist and halls full of smoke. Blocks, creatures and particles fade in it alike, at next to no cost.

- The place of the particle and **Radius** say where the haze is, **Sight** how far one sees in it, and **Edge** how quickly it thickens on the way in.
- Only players inside of it see it. Give it some smoke or dust to be seen from outside, as the built-in graph **Sandstorm** does.
- It does not show in the scene of the editor. Shader packs with a fog of their own may leave it out.

## Rigid bodies {#rigid-bodies}

With [MineBox3D](https://github.com/Low-Drag-MC/MineBox3D) installed, effects meet its rigid bodies: crates, boulders, debris, ragdolls. Without it these settings do nothing, the effect plays all the same, and the editor says so at the modules that ask for them.

| Where | How |
| --- | --- |
| **Collide with Rigid Bodies** | Particles bounce off them, and are pushed aside by those that move |
| **Raycast Rigid Bodies**, **Raycast World** | Rays end at them |
| **Crawl**, **Steer Clear** | Turn on **Rigid Bodies** |
| **Stir**, **Take Along** | Choose **Rigid Bodies** as the source |
| Smoke and liquids | They go around them by themselves; turn off **Rigid Bodies in the Way** if they should not |
| CPU Particle Emitter | **Physics → Collision → Rigid Bodies** |

- Balls, capsules, boxes, hulls, meshes and height fields count. The first four are exact. Meshes and height fields are turned into distance fields in the background, which takes a second or two at most; until then particles pass through. Up to 8 blocks in size they are off by a few hundredths of a block, larger ones by more.
- Each module looks at the nearest 64 shapes. Particles never push them.
- Sensors, bodies that stand for creatures and the terrain made of blocks are left out: use the collision with entities and blocks for those.
- There are none in the preview of the editor. Play the effect in the world to see them.

On an RTX 4080 SUPER a million particles among 64 boxes and hulls take about 4 ms a step, among 64 meshes about 7 ms.

## Rays

**Raycast World** tests blocks, fluids, entities, colliders and rigid bodies at once and returns the nearest hit, its normal and what it hit. Use it for lasers that end at a wall and shock waves that follow the terrain.

Rays are expensive. If one ray in Initialize will do, do not cast one in every step of Update. When several modules need the same ray, store its result in a custom attribute.

## Shapes

All modules with a shape – Position (Shape), Conform to Shape, Collide with Shape, Kill in Shape and so on – share the same ones: sphere, box, cone, torus, circle, line, plane, cylinder, and patterns such as rings, rows, stars, spiral arms and honeycombs.

**Follow a Path** carries particles through a list of places like a current. The list can come from a variable, so the route may change at any time.

You can also use:

- **Meshes**: any model of the library.
- **Volumes**: vector fields from `.vf` and `.fga` files, or distance fields baked from a mesh. Those are worked out in the background, and the effect waits for them before it begins.
- **Models that move**: take a creature or an animated model as the shape, and its distances follow every movement. Particles can keep clear of a walking zombie, cling to a swinging arm or vanish inside of a body.
- **Point clouds**: `.ply` files as scanners, Blender and CloudCompare write them. The node **Point of a Cloud** gives position and colour by number, so particles can form a scanned thing or turn from one into another. See the built-in graph **Scan Turning into Another**.

**Resolution** of the shape sets how fine the distances are. A model that moves needs new ones for every pose, and 32 to 64 is enough: a zombie takes 0.14 ms at 32, 0.43 ms at 64 and 1.8 ms at 128 on an RTX 4080 SUPER.

## Sound {#sound}

The **Sound** node reads what is playing. Particles can dance to the music, or react to steps and explosions.

- **Kind** says what to listen to: all sounds, or only one kind such as music, jukeboxes and note blocks, weather or creatures.
- **Level**: how loud one pitch is, from 0 to 1. **Pitch** 0 is the deepest bass (40 Hz), 1 the highest treble (16000 Hz), with 64 bands in between. A bass drum is near 0.1, voices are at about 0.3 to 0.7.
- **Loudness**: how loud everything is together, from 0 to 1.
- **Wave**: the wave of the last 20 milliseconds or so, from -1 to 1. **Moment** 0 is the oldest, 1 is now.

Sounds get quieter with their distance from the camera, the way the player hears them. The volume settings do not matter: with the music turned down the effect still moves. What is turned off entirely is not played by the game, so it is not heard either, and neither are the sounds of other programs.

The analysis runs on the sound thread and takes about 0.02 ms per frame. Nothing is done while no effect asks. The built-in graph **Music Ring** is a complete example.
