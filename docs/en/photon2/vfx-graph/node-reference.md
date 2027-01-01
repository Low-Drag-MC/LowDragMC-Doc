# Node reference

Every node whose result can be wired to a value of a module. This page is generated from the code and says the same as the editor. Common sources need no wire: click the circle beside a value.

## Grid {#vfx-grid}

### Cell {#vfx-cell}

Which cell of the grid this particle is.

**Outputs**

- **Cell**: Its number along each axis, from 0.
- **Cell Size**: How large one cell is, in blocks.
- **Cells**: How many cells there are along each axis.
- **Fraction**: Where its middle is in the grid, from 0 to 1.
- **Number**: Its number among all cells: along X first, then Y, then Z.

### Grid Change {#vfx-grid-change}

How what a grid has changes from cell to cell.

| Setting | Default | What it does |
| --- | --- | --- |
| Look Up by | Position | How the place is given.<br>**Position**: By a position in blocks.<br>**Cell**: By the number of a cell along each axis. |
| Attribute | Velocity | Which attribute of the cells. Custom takes one of your own by its name.<br>**Size**, **Color**, **Position**, **Custom** |
| Beyond the Border | Edge | What is beyond the border.<br>**Edge**: The nearest cell at the border.<br>**Repeat**: The grid once more.<br>**Nothing**: 0. |
| Compute | Divergence | What to compute.<br>**Divergence**: How much more flows out of the cell than into it. Needs a Vec3.<br>**Curl**: The axis and speed at which it turns about the cell. Needs a Vec3.<br>**Slope**: Which way it rises, and how steeply. Needs a Float.<br>**Average of Neighbours**: The average of the cells next to it. |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter with the grid. Empty for this one. |
| Type | Float | The type of the custom attribute. |
| Cell |  | Which cell. The one the particle is in without a wire. |
| Offset | 0, 0, 0 | Looks this many cells further along each axis. |
| Position | 0, 0, 0 | Where to look. The particle, or its own cell in the grid itself, without a wire. |

**Outputs**

- **Value**: The result, for a distance of one block.

### Grid Value {#vfx-grid-value}

Reads what a grid has at a place.

In the grid itself it is the state its section began with. Of other emitters it is what their latest step left.

| Setting | Default | What it does |
| --- | --- | --- |
| Look Up by | Position | How the place is given.<br>**Position**: By a position in blocks.<br>**Cell**: By the number of a cell along each axis. |
| Attribute | Velocity | Which attribute of the cells. Custom takes one of your own by its name.<br>**Size**, **Color**, **Position**, **Custom** |
| Beyond the Border | Edge | What is read beyond the border.<br>**Edge**: The nearest cell at the border.<br>**Repeat**: The grid once more.<br>**Nothing**: 0. |
| Between Cells | Smooth | What is read between the middles of cells.<br>**Smooth**: A straight transition.<br>**Sharp**: A curved transition that keeps more detail.<br>**Nearest**: The nearest cell. |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter with the grid. Empty for this one. |
| Type | Float | The type of the custom attribute. |
| Cell |  | Which cell. The one the particle is in without a wire. |
| Offset | 0, 0, 0 | Looks this many cells further along each axis. |
| Position | 0, 0, 0 | Where to look. The particle, or its own cell in the grid itself, without a wire. |

**Outputs**

- **Inside**: Whether the place is in the grid.
- **Value**: What the grid has there.

## Module Group {#vfx-group-nodes}

### Group Input {#vfx-group-input}

Something a module group asks of whoever uses it.

Inputs of the same name are one and the same. Outside of a group it is just its default.

| Setting | Default | What it does |
| --- | --- | --- |
| Name | Value | What the input is called. |
| Type | Float | What kind of value it is. |
| Default | 0 | What a new use of the group starts with. |

**Outputs**

- **Value**: What the group was given.

## Particle {#vfx-particle}

### Age {#vfx-age}

How old the particle is.

**Outputs**

- **Age**: Seconds since it was born.
- **Lifetime**: Seconds it lives altogether.
- **Share**: How much of its life is over, from 0 to 1.

### Chance {#vfx-chance}

True for some of the particles, or now and then.

| Setting | Default | What it does |
| --- | --- | --- |
| How | Some of Them | What the chance is for.<br>**Some of Them**: For each particle, once and for all.<br>**Per Second**: So many times a second on average, however long the steps are.<br>**Every Step**: Anew in every step. |
| One for Each | Particle | What is asked.<br>**Particle**: Every particle.<br>**Strip**: All particles of a strip get the same answer. |
| Chance | 0.5 | From 0 for none to 1 for all. |
| Rate |  | How many times a second. |

**Outputs**

- **Yes**: Whether it is one of them.

### Count in Groups {#vfx-count}

Deals particles or strips out into groups of so many.

For what comes in threes: the group says which bundle it is for, the place which one of the bundle it is.

| Setting | Default | What it does |
| --- | --- | --- |
| One for Each | Particle | What is counted.<br>**Particle**: The particles.<br>**Strip**: The strips.<br>**Number**: The input Number. |
| In Group | 4 | How many there are in each group. |
| Number |  | The number to deal out. |

**Outputs**

- **Module Group**: Which group it is in, from 0 on.
- **Number**: Its number, from 0 on.
- **Place**: Which one of its group it is, from 0 on.
- **Share**: The same from 0 for the first to 1 for the last.

### Fade In and Out {#vfx-envelope}

Rises, stays there, and falls back again.

Multiply it with a size, a brightness or a force to have it come and go.

| Setting | Default | What it does |
| --- | --- | --- |
| By | Life | Which time it goes by.<br>**Life**: The share of the particle's life that is over, from 0 to 1.<br>**Age**: The age of the particle in seconds.<br>**Effect Time**: Seconds since the effect began.<br>**Custom**: Time. |
| Eased | on | Starts and stops gently instead of in a straight line. |
| Until | A Moment | When it falls again.<br>**A Moment**: So that it is back to 0 at Ends.<br>**The Effect Stops**: Once the effect is told to stop. Fall is in seconds then.<br>**Forever**: Never. |
| Begins | 0 | When it begins to rise. |
| Ends | 1 | When it is back to 0. |
| Fall | 0.3 | How long it falls before that. |
| Highest | 1 | The value in between. |
| Lowest | 0 | The value before and after. |
| Rise | 0.2 | How long that takes. 0 for at once. |
| Time |  | The time to go by. |

**Outputs**

- **Over**: Whether it is all over.
- **Value**: Between Lowest and Highest.

### Get Attribute {#vfx-get-attribute}

Reads an attribute of the particle.

It is the value right where it is used: blocks further up have already changed it.

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Position | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| From | This Particle | Whose attribute.<br>**This Particle**<br>**Source**: What caused the birth: a particle with a Trigger, or an event. |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Type | Float | The type of the custom attribute. |

**Outputs**

- **Value**: Its value.

### Iteration {#vfx-iteration}

Which round of a Simulation Stage this is.

**Outputs**

- **Count**: How many rounds there are.
- **Index**: The round, from 0.

### Liquid Drop {#vfx-liquid-drop}

What this particle is doing in its liquid. For colours, foam and spray.

| Setting | Default | What it does |
| --- | --- | --- |
| Fast From | 3 | From which speed a drop on its own counts as spray, in blocks per second. |

**Outputs**

- **Density**: How closely the others are around it: 0 on its own, 1 within the liquid.
- **Speed**: How fast it is, in blocks per second.
- **Spray**: 1 for a fast drop on its own, 0 within the liquid.
- **Stirring**: How much its neighbours move against each other, per second. High in whirls and where streams meet.
- **Surface**: 1 at the surface, 0 deep inside.

### Neighbors {#vfx-neighbors}

What other particles of this system are nearby.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Most | 32 | The most neighbours each particle looks at. Keeps crowded places from getting slow. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 1 | How far to look, in blocks. |

**Outputs**

- **Away**: The way out of the crowd. Longer where it is closer.
- **Center**: The middle of them all.
- **Count**: How many there are.
- **Distance**: How far away the nearest one is.
- **Nearest**: Where the nearest one is.
- **Velocity**: Their average velocity.

### Place on Strip {#vfx-on-strip}

Where on its strip a particle is.

Works everywhere for an emitter whose Particles are Strips. For others it is only known once the particles are born, and counts those still alive.

**Outputs**

- **Along**: 0 at the first particle, 1 at the last.
- **Count**: How many particles the strip has.
- **Index**: Its place, from 0.
- **Strip**: Which strip it is.

### Order {#vfx-order}

When it is whose turn, by where particles are: the front of a dissolve, a wave that runs through.

Order is from 0 for the first to 1 for the last. When is the same in seconds.

::: tip
It looks at where a particle is now. Ask while it still stands still and keep the answer in an attribute, or use it with Stay On.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Backwards | off | The last ones first. |
| By | Direction | What decides it.<br>**Direction**: From one end of a box to the other, along Direction.<br>**Distance**: From the middle outwards.<br>**Custom**: Value, from 0 to 1.<br>**Nothing**: Only patches and chance. |
| One for Each | Particle | What gets a random number of its own.<br>**Particle**: Every particle.<br>**Strip**: All particles of a strip share one. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Begins | 0 | When the first ones go, in seconds. |
| Center | 0, 0, 0 | The middle of what it runs through. |
| Direction | 0, 1, 0 | The way the front runs. |
| Lasts | 2 | How long it takes from the first to the last, in seconds. |
| Patch Size | 0.4 | How large the patches are, in blocks. |
| Patches | 0.2 | How ragged the front is, in patches. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Random | 0.1 | How much chance there is in it. |
| Size | 2, 2, 2 | How large that is. For a mesh take Size of Mesh Info. |
| Value |  | What decides it, from 0 to 1. |

**Outputs**

- **Order**: From 0 for the first to 1 for the last.
- **When**: The moment in seconds.

### Other Particle {#vfx-other-particle}

Reads a particle of another emitter in this graph, or another one of its own.

Give the emitter a name in its Initialize. Its particles are as its latest step left them.

With the name of its own emitter it sees the others as they were when the section began.

::: tip
The index of a particle changes as others die. To stay with one, store its handle in an attribute at birth and look it up by that.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Position | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| By | Index | How the particle is found.<br>**Index**: By its number among the living.<br>**Handle**: By a handle this node gave before.<br>**Nearest**: The one closest to Position. It looks at the first 64.<br>**Source**: The one that set this one off. Its emitter only has to be named when several do. |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter. |
| Type | Float | The type of the custom attribute. |
| Handle |  | The stored handle. |
| Index | 0 | Which one. Beyond the last it starts over. |
| Position |  | What it has to be close to. |

**Outputs**

- **Count**: How many particles that emitter has.
- **Distance**: How far it is from there, in blocks. Very large when there is none.
- **Exists**: Whether the particle is alive.
- **Handle**: Finds this particle again as long as it lives.
- **Value**: The attribute, or its usual value when there is no such particle.

### Random {#vfx-random}

A random number between two.

| Setting | Default | What it does |
| --- | --- | --- |
| Changes | Never | When it changes.<br>**Never**: It stays the same.<br>**Every Step**: It is a new one in each step.<br>**At a Rate**: So many times a second, not all at the same moment. For flickering. |
| One for Each | Particle | What gets a number of its own.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one.<br>**Number**: The same Number always gets the same. |
| Type | Float | The type of the number.<br>**Float**, **Vec2**, **Vec3**, **Vec4**, **Int** |
| Max | 1 | The highest value. |
| Min | 0 | The lowest value. |
| Number |  | What the random number belongs to. |
| Rate |  | Changes per second. |
| Seed |  | Nodes with the same seed agree, also in different emitters. 0 for one of its own. |

**Outputs**

- **Value**: The number.

### Particle on Strip {#vfx-strip-particle}

Reads another particle of the same ribbon: the one before, the one after, or one of the ends.

Particles with the same Strip Index are one ribbon, in the order of their Strip Position, or of their birth when nothing sets it.

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Position | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Type | Float | The type of the custom attribute. |
| Which | Previous | Which one is read.<br>**Previous**: The one before this.<br>**Next**: The one after this.<br>**First**: The one the ribbon begins with.<br>**Last**: The one the ribbon ends with. |

**Outputs**

- **Along**: How far along the ribbon this particle is, from 0 to 1.
- **Count**: How many particles the ribbon has.
- **Exists**: Whether there is one.
- **Place**: Which place this particle has on the ribbon, from 0.
- **Value**: The attribute. Where there is no such particle it is this one's own.

## World {#vfx-world}

### Block at Position {#vfx-block-at}

Whether a place is inside a block or a fluid.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |

**Outputs**

- **Depth**: How far below the surface of the fluid, in blocks.
- **Fluid**: Whether it is in any fluid.
- **Lava**: Whether it is in lava.
- **Solid**: Whether it is inside a block.
- **Water**: Whether it is in water.

### Camera {#vfx-camera}

What the effect is seen from.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |

**Outputs**

- **Aspect Ratio**: Width of the picture by its height.
- **Forward**: Where it looks.
- **Field of View**: How much it sees from top to bottom, in degrees.
- **Position**: Where it is.
- **Right**: Its right.
- **Up**: Its up.

### Entity by Number {#vfx-entity-at}

One after the other of the entities around the effect. For what goes to each of them, or from one to the next.

Give particles the number of the entity they are for, such as Particle ID divided by how many each is to have.

::: tip
With Parts, each arm, leg or head is one of them: a creature with two hands and two feet takes four numbers.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Order | Nearest First | What comes first.<br>**Nearest First**: The closest to the effect.<br>**Chain**: The closest to the effect, then the closest to that one, and so on. |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities are looked for, in blocks. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Index | 0 | Which one, from 0. |

**Outputs**

- **Center**: The middle of its box.
- **Count**: How many there are, 64 at most.
- **End**: Where the limb ends: the hand or the foot. The middle for a whole body.
- **End Velocity**: How that end moves, in blocks per second.
- **Found**: Whether there are as many.
- **Size**: The size of its box.
- **Velocity**: How it moves, in blocks per second.

### Light at Position {#vfx-light-at}

How bright the world is at a place.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Which Way | off | Also says which way it gets brighter, for what is drawn to light or shuns it. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |

**Outputs**

- **Block Light**: Block light, 0 to 15.
- **Brightness**: The brighter of the two, 0 to 1.
- **Light**: Block and sky light, as the Light attribute takes it.
- **Sky Light**: Sky light, 0 to 15.
- **Toward Lamps**: Where block light gets brighter. As long as the light rises over a block, about 1 by a torch, 0 where it is even.
- **Toward Sky**: Where sky light gets brighter, out of a cave for example.

### Liquid at Position {#vfx-liquid-at}

How a simulated liquid moves at a place, and how much of it is there.

::: tip
It is as the latest step left it.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter with the liquid. Empty for this one, or else the first that has one. |
| Position | 0, 0, 0 | Where to look. The position of the particle without a wire. |

**Outputs**

- **Density**: How full it is there: 0 for air, 1 within the liquid.
- **Inside**: Whether the place is in the liquid.
- **Outwards**: The direction out of the liquid, with a length of 1.
- **Velocity**: How fast it flows there.

### Nearest Entity {#vfx-nearest-entity}

The entity closest to a place.

| Setting | Default | What it does |
| --- | --- | --- |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities are looked for, in blocks. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |

**Outputs**

- **Center**: The middle of its box.
- **Distance**: How far away its box is.
- **Found**: Whether there is one.
- **Size**: The size of its box.
- **Velocity**: How it moves, in blocks per second.

### Raycast Blocks {#vfx-raycast}

Finds the first block in one direction.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| With | Blocks | What it can hit.<br>**Blocks**, **Fluids**, **Both** |
| Direction | 0, -1, 0 | Which way to look. |
| Distance | 16 | How far to look, in blocks. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 0 | 0 for a thin ray, more for a ball on its way. |

**Outputs**

- **Away**: How far away it is.
- **Hit**: Whether there is one.
- **Normal**: Which way the surface faces.
- **Point**: Where it was hit.

### Raycast Colliders {#vfx-raycast-colliders}

Finds the first collider object of the effect in one direction.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Direction | 0, -1, 0 | Which way to look. |
| Distance | 16 | How far to look, in blocks. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 0 | 0 for a thin ray, more for a ball on its way. |

**Outputs**

- **Away**: How far away it is.
- **Hit**: Whether there is one.
- **Normal**: Which way the surface faces.
- **Point**: Where it was hit.
- **Velocity**: How it moves, in blocks per second.

### Raycast Entities {#vfx-raycast-entities}

Finds the first entity in one direction, by its box.

::: tip
To scan blocks and entities at once, use this and Raycast Blocks, and take the one that is less far away.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities are looked for, in blocks. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Direction | 0, -1, 0 | Which way to look. |
| Distance | 16 | How far to look, in blocks. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 0 | 0 for a thin ray, more for a ball on its way. |

**Outputs**

- **Away**: How far away it is.
- **Hit**: Whether there is one.
- **Normal**: Which way the surface faces.
- **Point**: Where it was hit.
- **Velocity**: How it moves, in blocks per second.

### Raycast Rigid Bodies {#vfx-raycast-rigid}

Finds the first rigid body of the MineBox3D mod in one direction.

::: tip
Without MineBox3D it hits nothing.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Range | 16 | How far from the effect rigid bodies are looked for, in blocks. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Direction | 0, -1, 0 | Which way to look. |
| Distance | 16 | How far to look, in blocks. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 0 | 0 for a thin ray, more for a ball on its way. |

**Outputs**

- **Away**: How far away it is.
- **Hit**: Whether there is one.
- **Normal**: Which way the surface faces.
- **Point**: Where it was hit.
- **Velocity**: How it moves, in blocks per second.

### Raycast World {#vfx-raycast-world}

Looks from a place in a direction for the first thing in the way: blocks, fluids, entities and the project's colliders.

For beams that end where they hit, scanners, and what is to lie on the ground.

::: tip
Each block it is wired to works it out anew. When several need it, keep it in a custom attribute.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Blocks | on | Whether it stops at blocks. |
| Colliders | off | Whether it stops at the colliders of the project. |
| Entities | on | Whether it stops at entities. |
| Fluids | off | Whether it stops at fluids. |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities and rigid bodies are looked for, in blocks. |
| Rigid Bodies | off | Whether it stops at the rigid bodies of MineBox3D. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Direction | 0, -1, 0 | Which way it looks. |
| Distance | 16 | How far it looks, in blocks. |
| Position | 0, 0, 0 | Where it starts. The particle, if nothing is wired. |
| Radius | 0 | How thick the ray is, in blocks. 0 is a line. |

**Outputs**

- **Away**: How far away that is, in blocks.
- **Hit**: Whether there is something.
- **Kind**: What it hits: 1 a block, 2 a fluid, 3 an entity, 4 a collider, 5 a rigid body, 0 nothing.
- **Normal**: Which way what it hits faces.
- **On Entity**: Whether that is an entity.
- **Point**: Where it hits, or the end of the ray.
- **Velocity**: How fast what it hits moves, in blocks per second.

### Scene at Position {#vfx-scene}

What the camera sees where a place would be.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |

**Outputs**

- **Behind**: How far the place is behind what is seen, below 0 in front of it.
- **Color**: Its colour.
- **Normal**: Which way the surface faces.
- **Point**: Where the surface is.
- **Visible**: Whether the place is within the picture.

### Screen Position {#vfx-screen-position}

Where on the screen a place is.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |

**Outputs**

- **Depth**: How far in front of the camera, in blocks.
- **UV**: From the lower left, 0 to 1.
- **Visible**: Whether it is within the picture.

### Smoke at Position {#vfx-smoke-at}

How the simulated smoke moves at a place, and how much there is.

::: tip
It is as the latest step left it.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the system that feeds the smoke. Empty for this one, or else the first that does. |
| Position | 0, 0, 0 | Where to look. The position of the particle without a wire. |

**Outputs**

- **Color**: The colour of the smoke there.
- **Density**: How dense the smoke is there.
- **Heat**: How hot the gas is there.
- **Inside**: Whether the place is in the box the smoke is simulated in.
- **Velocity**: How fast the gas moves there.

### Sound {#vfx-sound}

What the game plays at the moment, for particles that move with the music.

For an equalizer give each bar a pitch from 0 to 1, such as its number divided by how many there are, and use the level as its height.

::: tip
It is what can be heard where the camera is. The volume settings of the player do not matter, but what they have turned off entirely is not played at all.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Kind | All Sounds | Which sounds count. They are the ones the game has a volume slider for.<br>**All Sounds**, **Music**, **Jukebox and Note Blocks**, **Weather**, **Blocks**, **Hostile Creatures**, **Friendly Creatures**, **Players**, **Ambient**, **Voice** |
| Moment | 1 | Which moment of the wave: 0 is the oldest, about 20 milliseconds ago, 1 the latest. |
| Pitch | 0 | Which part of the sound: 0 is the deepest bass, 1 the highest treble. |

**Outputs**

- **Loudness**: How loud all of it is together, 0 to 1.
- **Level**: How loud it is at that pitch, 0 to 1. Rises at once and falls slowly.
- **Wave**: The wave at that moment, -1 to 1.

## System {#vfx-system}

### Change Space {#vfx-change-space}

Takes a position or direction from one space to another.

| Setting | Default | What it does |
| --- | --- | --- |
| Kind | Position | What it is. Directions do not move along with the object.<br>**Position**, **Direction** |
| Space | Local | The space it is in.<br>**Local**<br>**World**<br>**Camera**: What the camera sees: x to the right, y up, z ahead. |
| To | World | The space to take it to.<br>**World**<br>**Local**<br>**Camera**: What the camera sees: x to the right, y up, z ahead. |
| In | 0, 0, 0 | The position or direction. |

**Outputs**

- **Out**: The same in the other space.

### Level of Detail {#vfx-detail}

How much of itself the effect is asked to show.

Lets fewer particles make up for the missing ones, for example by being larger.

**Outputs**

- **Detail**: The share of the births that take place: 1 up close, less far away or when the player asked for fewer particles.

### List Item {#vfx-list-item}

Reads one of the values of a list.

Make the list a variable of the graph to give each effect its own: in the editor, or from code with instance.set.

| Setting | Default | What it does |
| --- | --- | --- |
| Beyond | Repeat | What is read before the first and after the last.<br>**Repeat**: The list starts over.<br>**Stay at the End**: The first or the last.<br>**Nothing**: Zero, and Found is false. |
| Index | 0 | Which one, from 0. |
| List |  | The list. |

**Outputs**

- **Count**: How many the list has.
- **Found**: Whether there is one.
- **Number**: The fourth.
- **Value**: All four.
- **Vector**: The first three numbers, such as a place.

### Object {#vfx-object}

Where the object that plays the effect is, and how it moves.

| Setting | Default | What it does |
| --- | --- | --- |
| Space | World | What the positions and directions of this node are relative to.<br>**World**: The world.<br>**Local**: The object that plays the effect. |

**Outputs**

- **Forward**: Its forward.
- **Position**: Where it is.
- **Right**: Its right.
- **Up**: Its up.
- **Velocity**: How it moves, in blocks per second.

### Repeat {#vfx-repeat}

Counts from 0 to 1 again and again. Read a curve or a gradient at it.

So that a curve plays over the time of the effect rather than over the life of a particle.

| Setting | Default | What it does |
| --- | --- | --- |
| Mode | Over and Over | What comes after the end.<br>**Over and Over**: It begins again at 0.<br>**Back and Forth**: It goes back to 0, then on again.<br>**Once**: It stays at 1. |
| Time | Effect Time | Which seconds it counts.<br>**Effect Time**: Since the effect began: the same for all.<br>**Age**: Since the particle was born.<br>**Custom**: Seconds. |
| Begins | 0 | When the first one begins. |
| Length | 1 | How many seconds it takes from 0 to 1. |
| Seconds |  | The time to go by. |

**Outputs**

- **Round**: How many are over.
- **Share**: From 0 to 1.

### Rhythm {#vfx-rhythm}

A value that flickers, swings or beats as time goes by.

For lights, glowing runes, thrusters and whatever else must not stand still.

| Setting | Default | What it does |
| --- | --- | --- |
| Each on Its Own | off | Whether every particle has its own instead of all going together. |
| Shape | Flicker | How it goes up and down.<br>**Flicker**: At random, without jumps, like a flame.<br>**Wave**: Gently up and down.<br>**Triangle**: Straight up and straight down.<br>**Saw**: Straight up, then back at once.<br>**On and Off**: On and off.<br>**Beat**: At once up, then dying away, like a heartbeat or a strike. |
| Time | Effect Time | Which seconds it goes by.<br>**Effect Time**: Since the effect began.<br>**Age**: Since the particle was born.<br>**Custom**: Seconds. |
| Highest | 1 | The value at the top. |
| Lowest | 0 | The value at the bottom. |
| Ahead by | 0 | How far it is ahead, in rounds. 0.5 is half of one. |
| Rate | 12 | How often it goes up and down in a second. |
| Seconds |  | The time to go by. |
| Sharpness |  | How fast it dies away. |
| Width |  | The share of the time it is on. |

**Outputs**

- **Value**: Between Lowest and Highest.

### Spawner State {#vfx-spawn-state}

Where the spawner is in its loops. Only for what a Spawn context takes.

**Outputs**

- **Active**: False during delays and after the last loop.
- **Loop**: Which loop it is, from 0.
- **Share**: How much of this loop is over, from 0 to 1.
- **Time**: Seconds since this loop began.

### Effect Time {#vfx-time}

The clock of the effect. It stands still when the effect does.

**Outputs**

- **Step Length**: Seconds this step takes.
- **Step**: Steps since the effect began.
- **Stopped For**: Seconds since the effect was told to stop, 0 before that.
- **Time**: Seconds since the effect began.

## Noise {#vfx-noise-nodes}

### Curl Noise {#vfx-curl-noise}

A field of swirls. Particles that follow it do not bunch up.

| Setting | Default | What it does |
| --- | --- | --- |
| Frequency | 1 | How close together the features are. Higher is finer. |
| Lacunarity | 2 | How much finer each layer is than the one before. |
| Octaves | 1 | Layers of finer and finer noise. Each one costs as much as the first. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Roughness | 0.5 | How strong each layer is compared with the one before. |
| Time | 0 | Moves the swirls on. Connect Effect Time to have them change. |

**Outputs**

- **Value**: The direction of the flow.

### Noise {#vfx-noise}

Random values that change smoothly from place to place.

| Setting | Default | What it does |
| --- | --- | --- |
| Kind | Gradient | What it looks like.<br>**Gradient**: Soft clouds, around 0.<br>**Value**: Blurry blocks, around 0.<br>**Cells**: Cells, by the distance to the nearest of many points.<br>**Cracks**: 0 along the borders between cells and more inside of them: cracked ground, scales, foam. |
| Frequency | 1 | How close together the features are. Higher is finer. |
| Lacunarity | 2 | How much finer each layer is than the one before. |
| Octaves | 1 | Layers of finer and finer noise. Each one costs as much as the first. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Roughness | 0.5 | How strong each layer is compared with the one before. |

**Outputs**

- **Slope**: The way it grows fastest.
- **Value**: The noise.

## Make Rotation {#vfx-rotation-nodes}

### Directions {#vfx-direction}

A direction for each particle, all of them within a cone or a sector.

For shots, jets and explosions, and with Lines for the rays of a scanner.

| Setting | Default | What it does |
| --- | --- | --- |
| Pattern | Random | How they are strewn.<br>**Random**: By luck.<br>**Even**: Evenly, without clumps.<br>**Lines**: In rings around the middle of a cone, or in the rows of a sector, one after the other.<br>**Custom**: By the input Numbers. |
| One for Each | Particle | What has a direction of its own.<br>**Particle**: Each particle.<br>**Strip**: Each strip: all of its points have the same.<br>**Number**: Each value of the input Number. |
| Within | Cone | What they are within.<br>**Cone**: A cone about the direction.<br>**Sector**: So wide and so high, like what a camera sees. |
| Angle | 30 | How far they get from the middle, in degrees. 180 is all around. |
| Forward | 0, 0, 1 | The middle of the cone or the sector. |
| Height |  | How high the sector is, in degrees. |
| Lines |  | How many rings or rows there are. |
| Number |  | Which one of them. |
| Numbers |  | Where within: two numbers from 0 to 1. |
| Per Line |  | How many directions each has. |
| Up |  | Which way the sector is upright. |
| Width |  | How wide the sector is, in degrees. |

**Outputs**

- **Direction**: The direction.
- **Numbers**: Where it is within them: two numbers from 0 to 1, for colors for example.

### Rotate {#vfx-rotate}

Turns a vector by a rotation, or joins two rotations.

| Setting | Default | What it does |
| --- | --- | --- |
| What | Vector | What is turned.<br>**Vector**: A vector.<br>**Vector Back**: A vector, the other way round.<br>**Rotation**: Another rotation. |
| In | 0, 0, 0 | What to turn. |
| Rotation |  | How to turn it. |

**Outputs**

- **Out**: The result.

### Make Rotation {#vfx-rotation}

Makes a rotation, as the Orientation attribute takes it.

| Setting | Default | What it does |
| --- | --- | --- |
| From | Angles | What to make it from.<br>**Angles**, **Axis And Angle**, **Forward And Up** |
| Angle |  | How far, in degrees. |
| Angles | 0, 0, 0 | In degrees: x is pitch, y is yaw, z is roll. |
| Axis |  | The axis to turn around. |
| Forward |  | Where it looks. |
| Up |  | Which way its top is. |

**Outputs**

- **Rotation**: The rotation.

## Context {#vfx-context}

### Event {#vfx-event}

Particles are born whenever the effect is sent an event of this name.

Events come from code, or from a signal of this name on a signal track. What they carry along is the source of the particles.

| Setting | Default | What it does |
| --- | --- | --- |
| Name | OnEvent | The name to listen for. |

### Module Group {#vfx-group}

Modules that are used as one, as often as needed.

Add it like any other module, wherever everything in it can run. When it is changed here, all that use it change along.

Groups of graphs saved in the library can be used in every other graph.

::: tip
What multiplies a value belongs in an Output: in an Update it does so again at every step.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Name | group | What it is called in the list of modules. |
| Used In | Anywhere | Which stage it is made for. Elsewhere it is neither offered nor allowed.<br>**Anywhere**, **Spawn**, **Initialize**, **Update**, **Output** |

### Initialize {#vfx-initialize}

Begins a particle system. Its blocks run once for each new particle.

| Setting | Default | What it does |
| --- | --- | --- |
| Particles | Single | Whether particles come one by one, as whole strips, or are the cells of a grid.<br>**Single**: Each is born, moves about and dies.<br>**Strips**: Each birth brings a whole strip of them, in order. For ribbons, ropes, lightning, grass and beams. Spawn then counts strips.<br>**Grid**: They fill a box around the object from the start and stay there. For water, fluids, waves and anything else that spreads from cell to cell. |
| Capacity | 1024 | The most particles alive at once. The memory for them is always taken, so keep it close to what is needed. |
| Cells Move |  | Lets velocity move the cells themselves. Without it, velocity is only what flows through them. |
| Cells X |  | How many cells along X. |
| Cells Y |  | How many cells along Y. 1 for a grid that lies flat. |
| Cells Z |  | How many cells along Z. 1 for a grid that stands upright. |
| Grid Size |  | How large the whole box is, in blocks. |
| Lasts |  | For how many seconds the grid keeps an effect going. 0 for as long as other particles do. |
| Name |  | What other systems of the graph call this one. Only needed when one reads its particles. |
| Points per Strip |  | How many particles make up one strip. More of them bend more finely. |
| Space | Local | What the particles live in.<br>**Local**: They move and turn along with the object.<br>**World**: They stay behind when the object moves. |
| Most Strips |  | The most strips at once. |
| Place | 0, 0, 0 | Where this emitter stands, seen from the object. What its modules call Local counts from here. |
| Rotation | 0, 0, 0 | How this emitter is turned, in degrees. Its modules turn along. |

### Output Event {#vfx-output-event}

Tells the outside what a Trigger reports: for sounds, other effects or code.

What happens then is set in the emitter's Reactions, or by a listener in code.

Its own Reactions belong to the graph, so whoever plays the effect gets them. The ones of the emitter come on top.

::: tip
It has to come back from the GPU, which takes one to three frames.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Capacity | 64 | The most reports between two frames. |
| Name | OnOutput | The name it is heard under. |
| Reactions |  | What happens by itself when a report arrives: a sound, another effect, a shaking camera, a post effect. |

### Feed Smoke {#vfx-output-feed-smoke}

Has particles feed the smoke or fire of another emitter's Smoke Output: one gas, with sources of several kinds.

::: tip
Use it when flames, trails and debris should all mix in one cloud. The box and the look of the gas are set at that Smoke Output.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Feeds Where | Its Place | Where a particle feeds the gas.<br>**Its Place**: In a ball around it.<br>**Its Way**: All along the way it went since the last step, so that what is fast leaves a line without gaps. It feeds as much as at one place.<br>**A Line**: All along a line from it to End: beams, shots, cracks. Each place of the line gets as much as one ball would.<br>**The Space Around It**: Spreads through the air from the particle until it takes up Volume: round corners and through doors, never through walls. For smoke grenades and gas leaks. |
| System |  | The name of the emitter with the Smoke Output. Empty for the first that has one. |
| Carries Along | 4 | How strongly the gas around the particle takes on its velocity. 0 for not at all. |
| Clear Rate | 0 | How fast smoke is taken away there. At 10 it is gone in a few tenths of a second. For shots and blasts that tear holes. |
| Density |  | How dense the smoke gets there. |
| End |  | The other end of the line. |
| Fill Rate |  | How fast a place that was reached gets dense. |
| Spread Speed |  | How fast it spreads, in blocks per second. |
| Flattening |  | 1 for as high as wide. More keeps it low above the ground. |
| Heat per Second | 3 | How much heat the particle adds in a second. Negative values cool. |
| Holes Last |  | Seconds until a hole torn by Clear Rate has closed again, from its sides. |
| Radius | 0.5 | How far around itself the particle feeds the gas, in blocks. |
| Roughness |  | How bumpy its edge is. |
| Smoke per Second | 3 | How much density the particle adds in a second, in its own colour. Its opacity multiplies it. With two dozen particles 3 makes a plume, a single one needs about 30. |
| Softness |  | How far the edge fades out, in blocks. |
| Volume |  | How many blocks of air it fills. |

### Haze Output {#vfx-output-haze}

Whoever is near a particle sees less far: for sandstorms, mist, smoke-filled halls.

It moves the fog of the world itself closer and gives it the colour of the particle. Blocks, creatures, particles and smoke all fade in it alike, and it costs nothing.

::: tip
It only shows to who is inside. From outside nothing is to be seen of it, so give it some smoke or dust to go with it.
:::

::: tip
It shows in the world, not in the editor's scene. Shader packs that make their own fog leave it out.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Lighting | World | Whether it gets dark at night and in caves.<br>**World**: As bright as the world is at the camera.<br>**Full Bright**: Always in the full colour of the particle. |
| Name |  | What the emitter's settings call this output. |
| Begins | 0 | How far away it begins to hide things. Below 0, even the nearest have some of it. |
| Edge | 6 | Over how many blocks from there inwards it comes in. |
| Radius | 16 | How far around the particle it reaches, in blocks. |
| Sight | 24 | How far one sees: beyond that there is only haze. The opacity of the particle thins it. |

### Light Output {#vfx-output-light}

Makes particles light the world, in their own colour.

::: tip
Uses Photon's dynamic lights, so they have to be turned on. Lights come a few frames after the particles.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Most | 32 | The most lights at once. With more particles, only some of them get one. |
| Name |  | What the emitter's settings call this output. |
| Shadows | off | Whether the lights cast shadows. Expensive. |
| Spot | off | A cone of light instead of light all around. |
| Direction |  | Where the cone points. The way the particle flies when nothing is connected. |
| Inner Angle |  | Up to this angle the light is at full strength, in degrees. |
| Intensity | 4 | How bright. The colour and opacity of the particle multiply it. |
| Outer Angle |  | Beyond this angle there is none, in degrees. |
| Range | 4 | How far the light reaches, in blocks. |
| Source Radius | 0.1 | The size of what shines. Larger ones give softer light. |
| Volumetric | 0 | How much the light shows in the air. |

### Liquid Output {#vfx-output-liquid}

Draws the particles as one surface: clear water with foam, or sand of fine grains.

Goes with the Liquid module, but takes any particles: their Size counts if it is set.

::: tip
Their Color colours it, their Foam covers it. What is behind shows through, bent, and gets darker with depth.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Flattening | 0.8 | How flat drops at the surface are drawn. Makes calm water smooth. |
| Half Resolution | off | Works the surface out at half the size of the picture. Much cheaper, a little softer. |
| Lighting | Full Bright | Where the light on the particles comes from.<br>**Full Bright**: They are always fully lit.<br>**Object**: The light where the effect object is.<br>**World**: The light where each particle is.<br>**Particle**: Each particle's Light attribute. |
| Drawing Order |  | In which order it is drawn among other see-through things. An object that plays the graph can have its own instead. |
| Reflect the Scene | on | Reflects blocks and creatures in the picture, too, not only the sky. |
| Name |  | What the emitter's settings call this output. |
| Kind of Surface | Clear Liquid | What the surface looks like.<br>**Clear Liquid**: A smooth liquid to look through. For lava or paint, raise Murkiness.<br>**Grains**: Covered with fine grains, for sand, snow and dirt. |
| Absorption | 1 | How quickly it takes on its colour with depth. |
| Drop Size | 1 | How large each drop is drawn, as a share of what it should be. |
| Foam Amount | 1 | Multiplies the Foam of the particle. |
| Foam Softness | 0.3 | How softly foam fades into the liquid. 0 gives hard edges. |
| Foam Colour |  | The colour of the foam. |
| Froth | 1 | How much foam looks made of bubbles. 0 is even and flat. |
| Glow | 0 | How much it glows by itself, for lava and magic. |
| Grain Relief | 0.5 | How strongly grains catch the light. |
| Grain Size | 0.015 | The size of one grain, in blocks. |
| Liquid Colour |  | What white light becomes on its way through one block of it. |
| Reflection | 1 | How strongly it reflects. |
| Murkiness | 0.25 | How much it hides what is behind. 0 is clear. |
| Refraction | 1 | How much it bends what is behind. |
| Roughness | 0.12 | How wide the glint is. |
| Shine | 1 | How bright the sun glints on it. |
| Smoothing | 1 | How far single drops are evened out into one surface. 0 shows them. |
| Sparkle | 0.15 | How many grains glint. |

### Mesh Output {#vfx-output-mesh}

Draws a mesh for each particle.

With a Multi-Mesh as its model it draws several: which particle gets which is left to luck, by their weights, or up to the attribute Mesh Index.

::: tip
Particles are sorted among those with the same mesh.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Casts Shadow | off | Has the particles throw shadows, under a shader pack that has shadows. Costs about as much as drawing them once more. What the material's texture leaves out throws none; with a material whose shader is your own, the whole particle does. |
| Cull Off-Screen | off | Skips particles outside of the picture. Worth it for many particles or heavy meshes. |
| Gradual Change | 0 | How gradually particles come and go at these distances and change over to another mesh of Smallest Sizes, from 0 for all at once to 1. With 0.5 each has a distance of its own that is up to a quarter nearer or farther. Two outputs that share a distance hand particles over one by one if both have the same value here. |
| Lighting | Full Bright | Where the light on the particles comes from.<br>**Full Bright**: They are always fully lit.<br>**Object**: The light where the effect object is.<br>**World**: The light where each particle is.<br>**Particle**: Each particle's Light attribute. |
| Look |  | The material, the layer and the other render settings, and the mesh of a mesh output. An object that plays the graph can have its own instead. |
| Draw Distance | 0 | Nor are particles from this many blocks on. 0 for no limit. |
| Choose Mesh By | Weight or Index | How particles choose among several meshes.<br>**Weight or Index**: By luck and the weights, or by their Mesh Index if anything sets that.<br>**Screen Size**: By how large they are in the picture: the finest mesh first, for levels of detail.<br>**Piece**: Each is one part of the mesh, as Position: Pieces of a Mesh has placed them. |
| Smallest Sizes |  | The share of the picture's height a particle takes up at least with the first, the second, the third and the fourth mesh. Smaller ones than that are not drawn. |
| Drawn From | 0 | Particles closer to the camera than this many blocks are not drawn. With two outputs, one can take over from the other. |
| Name |  | What the emitter's settings call this output. |
| Sort | Auto | In which order they are drawn. Matters where they cover each other.<br>**Auto**: Far to near if the material needs it, otherwise not at all.<br>**Off**<br>**Far First**<br>**Near First**<br>**Old First**<br>**Young First** |
| Mesh |  | Another mesh than the model of its look, so that a variable can say which. |

### Quad Output {#vfx-output-quad}

Draws a flat square for each particle, facing the camera unless something turns it.

| Setting | Default | What it does |
| --- | --- | --- |
| Casts Shadow | off | Has the particles throw shadows, under a shader pack that has shadows. Costs about as much as drawing them once more. What the material's texture leaves out throws none; with a material whose shader is your own, the whole particle does. |
| Columns | 1 | Columns of the sprite sheet. |
| Cull Off-Screen | off | Skips particles outside of the picture. Worth it for many particles or heavy meshes. |
| Gradual Change | 0 | How gradually particles come and go at these distances, from 0 for all at once to 1. With 0.5 each has a distance of its own that is up to a quarter nearer or farther. Two outputs that share a distance hand particles over one by one if both have the same value here. |
| Lighting | Full Bright | Where the light on the particles comes from.<br>**Full Bright**: They are always fully lit.<br>**Object**: The light where the effect object is.<br>**World**: The light where each particle is.<br>**Particle**: Each particle's Light attribute. |
| Look |  | The material, the layer and the other render settings, and the mesh of a mesh output. An object that plays the graph can have its own instead. |
| Draw Distance | 0 | Nor are particles from this many blocks on. 0 for no limit. |
| Drawn From | 0 | Particles closer to the camera than this many blocks are not drawn. With two outputs, one can take over from the other. |
| Name |  | What the emitter's settings call this output. |
| Rows | 1 | Rows of the sprite sheet. |
| Sort | Auto | In which order they are drawn. Matters where they cover each other.<br>**Auto**: Far to near if the material needs it, otherwise not at all.<br>**Off**<br>**Far First**<br>**Near First**<br>**Old First**<br>**Young First** |

### Ribbon Output {#vfx-output-ribbon}

Joins particles to bands: trails, ropes and beams.

All particles with the same Strip Index form one band. For trails, let a Trigger leave particles behind that inherit the Strip Index.

| Setting | Default | What it does |
| --- | --- | --- |
| Casts Shadow | off | Has the ribbons throw shadows, under a shader pack that has shadows. Costs about as much as drawing them once more. |
| Connect | In Birth Order | Which particle comes next.<br>**In Birth Order**: The one born next.<br>**By Strip Position**: The one with the next higher Strip Position. |
| Facing | Camera | Which way its front is turned. On a tube the seam of the texture is on the far side.<br>**Camera**: To the camera.<br>**Axis**: Along an axis: up for a band that lies on the ground.<br>**Particle**: The way the particles face, by their Orientation.<br>**Least Twist**: As the axis says at the first particle, and from there on turned as little as its way allows. For bodies and cloth that loop and climb, where a fixed axis would make them flip over. |
| Lighting | Full Bright | Where the light on the particles comes from.<br>**Full Bright**: They are always fully lit.<br>**Object**: The light where the effect object is.<br>**World**: The light where each particle is.<br>**Particle**: Each particle's Light attribute. |
| Look |  | The material, the layer and the other render settings, and the mesh of a mesh output. An object that plays the graph can have its own instead. |
| Name |  | What the emitter's settings call this output. |
| Planes |  | How many bands cross. |
| Shape | Plane | What the ribbon looks like where it is cut across. Planes can be seen from both sides.<br>**Plane**: A flat band.<br>**Crossed Planes**: Several bands through the same middle, so that it is never seen edge-on.<br>**Tube**: Round all the way, as thick as the particles are large. |
| Sides |  | How many sides the tube has. |
| Texture | Stretch | How the texture runs along the band.<br>**Stretch**: Once from one end to the other.<br>**Per Segment**: Once between two particles.<br>**Over Life**: By the age of each particle.<br>**By Strip Coordinate**: By each particle's Strip Coordinate. |
| Axis |  | Where the front is turned to, in the space of the particles. Each particle can have its own; with Least Twist only the first one's counts. |
| Twist |  | Turns it about its own middle, in degrees. Give each particle a different one to twist the ribbon. |

### Smoke Output {#vfx-output-smoke}

Has particles feed smoke or fire that is simulated as a gas and drawn as a volume.

::: tip
The particles themselves are not drawn: they only say where smoke and heat come from and where the gas is pulled along. A few dozen of them are enough.
:::

::: tip
It is simulated in a box around the emitter. In world space the smoke stays behind when the emitter moves; in local space it is part of it.
:::

::: tip
It costs as much as its box has cells, whatever the number of particles: twice the resolution takes eight times the memory. Nothing is computed while there is no smoke.
:::

::: tip
For smoke, have a few particles rise from a small circle. For fire, give them more heat, less smoke, and set the two glow colours.
:::

::: tip
Lights of Photon near it shine into the smoke, each from its place, and the smoke shades itself. That costs nothing while there are none.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Box Turns | About The Vertical | How a box in the world turns with the object. What is already in it stays where it is.<br>**About The Vertical**: About the vertical only, so that what rises keeps its room above.<br>**Like The Object**: In every way, as an emitter in local space does. |
| Feeds Where | Its Place | Where a particle feeds the gas.<br>**Its Place**: In a ball around it.<br>**Its Way**: All along the way it went since the last step, so that what is fast leaves a line without gaps. It feeds as much as at one place.<br>**A Line**: All along a line from it to End: beams, shots, cracks. Each place of the line gets as much as one ball would.<br>**The Space Around It**: Spreads through the air from the particle until it takes up Volume: round corners and through doors, never through walls. For smoke grenades and gas leaks. |
| Lights with Shadow | 4 | How many of the nearest lights the smoke itself holds up, so that it is dark behind. 8 at most. |
| Lighting | Object | What light of the game falls on the smoke.<br>**Object**: That of where the emitter is, for all of it.<br>**World**: Each place has its own: bright next to a torch, dark in a cave.<br>**Full Bright**: It is always as bright as by day. |
| Drawing Order |  | In which order it is drawn among other see-through things. An object that plays the graph can have its own instead. |
| Name |  | What the emitter's settings call this output. |
| Pressure Iterations | 20 | How often the pressure is worked out for each step. With too few the gas looks squashed; most effects need no more than 20. |
| Resolution | 64 | How many cells the longest side of the box has. More show finer swirls and cost much more. |
| Blocks in the Way | on | The gas flows around the blocks of the world. |
| Bodies in the Way | on | The gas flows around entities and the Colliders of the effect, and those that move push it along. |
| Limbs in the Way | off | Creatures are in the way with each arm, leg and head as it moves, instead of with one box. |
| Rigid Bodies in the Way | on | The gas flows around the rigid bodies of MineBox3D, and those that move push it along. |
| Ray Step | 1 | How far apart the smoke is looked at along each line of sight, in cells. Smaller is smoother and slower. |
| Closed Box | off | Keeps the gas inside of the box, as if it were made of glass. |
| Wind's Space | Local | Which way the wind counts: along the axes of the object, so that it turns with it, or along those of the world.<br>**Local**, **World** |
| Box Center | 0, 2.5, 0 | Where the middle of the box is, from the object. Leave room above for what rises. A variable can move it while the effect plays. |
| Box Size | 5, 6, 5 | How large the box is that the gas is simulated in, in blocks. Gas that leaves it is gone. When a variable changes it, the smoke goes on in the new box. |
| Buoyancy | 4 | How strongly heat makes the gas rise. |
| Carries Along | 4 | How strongly the gas around the particle takes on its velocity. 0 for not at all. |
| Clear Rate | 0 | How fast smoke is taken away there. At 10 it is gone in a few tenths of a second. For shots and blasts that tear holes. |
| Cool Glow |  | What gas glows like that has nearly cooled down. |
| Cooling | 0.9 | How fast the heat is lost, and with it the lift and the glow. |
| Density |  | How dense the smoke gets there. |
| Dissipation | 0.35 | How fast the smoke fades. At 1, about a third is left after one second. |
| End |  | The other end of the line. |
| Expansion | 0 | How much the gas swells where it is heated, for blasts. |
| Fill Rate |  | How fast a place that was reached gets dense. |
| Spread Speed |  | How fast it spreads, in blocks per second. |
| Fire Light | 1 | How brightly the glowing gas lights the smoke around it. 0 for not at all. |
| Flattening |  | 1 for as high as wide. More keeps it low above the ground. |
| Heat per Second | 3 | How much heat the particle adds in a second. Negative values cool. |
| Holes Last |  | Seconds until a hole torn by Clear Rate has closed again, from its sides. |
| Hottest At | 1 | The heat at which it has the hot colour. |
| Hot Glow |  | What the hottest gas glows like. Black for none. |
| Dynamic Light | 1 | How brightly the dynamic lights of Photon shine on it. 0 for not at all, and for free. |
| Radius | 0.5 | How far around itself the particle feeds the gas, in blocks. |
| Roughness |  | How bumpy its edge is. |
| Forward Scattering | 0.35 | How much light goes on ahead in the smoke. Higher values give a bright rim when a light is behind it. |
| Self Shadow | 0.8 | How dark the smoke gets where other smoke keeps the light from it. |
| Drag | 0.1 | How fast the gas slows down by itself. |
| Opacity | 5 | How much one block of smoke of density 1 hides. |
| Smoke per Second | 3 | How much density the particle adds in a second, in its own colour. Its opacity multiplies it. With two dozen particles 3 makes a plume, a single one needs about 30. |
| Weight of the Smoke | 0.2 | How strongly dense smoke sinks. |
| Softness |  | How far the edge fades out, in blocks. |
| Turbulence | 1 | How strongly the smoke is stirred at random. |
| Turbulence Size | 1.2 | How large those random swirls are, in blocks. |
| Turbulence Speed | 0.6 | How fast they change. |
| Volume |  | How many blocks of air it fills. |
| Swirl Strength | 0.5 | Makes small swirls stronger that the grid would smooth out. Too much of it shows as ripples. |
| Wind | 0, 0, 0 | Speeds up all of the gas, in blocks per second, every second. |

### Surface Output {#vfx-output-surface}

Joins the cells of a grid to one smooth sheet: water, cloth, terrain.

The grid has to be one cell thick. Each cell is a corner of the sheet: move it with its Position, and colour it.

::: tip
Normals come from the neighbouring cells, so materials with lighting follow the waves.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Casts Shadow | off | Has the surface throw shadows, under a shader pack that has shadows. Costs about as much as drawing it once more. |
| Lighting | Full Bright | Where the light on the particles comes from.<br>**Full Bright**: They are always fully lit.<br>**Object**: The light where the effect object is.<br>**World**: The light where each particle is.<br>**Particle**: Each particle's Light attribute. |
| Look |  | The material, the layer and the other render settings, and the mesh of a mesh output. An object that plays the graph can have its own instead. |
| Name |  | What the emitter's settings call this output. |

### Spawn {#vfx-spawn}

Decides when and how many particles are born.

Its blocks say how many: a rate, bursts, or by the distance moved. Everything here is counted on the GPU.

| Setting | Default | What it does |
| --- | --- | --- |
| Runs | Without End | For how long it brings particles, and whether that begins anew.<br>**Without End**: For as long as the effect plays.<br>**Once**: For a while, and then no more.<br>**Again and Again**: For a while, then a pause, and so on without end.<br>**Several Times**: As often as you say. |
| Fewer Far Away | on | Whether fewer of them are born when the effect is far away or the player asked for fewer particles. Turn it off for particles the effect cannot do without. A burst always keeps at least one. |
| Delay After |  | Seconds it waits after that, each time. |
| Delay Before | 0 | Seconds it waits before that, each time. |
| Duration |  | Seconds it brings particles for, each time. |
| Loops |  | How many times. |

### Simulation Stage {#vfx-stage}

Goes over all particles again within the same step.

Everything above is done for all particles before it begins. Use it for particles that react to each other, and for constraints that take several rounds.

| Setting | Default | What it does |
| --- | --- | --- |
| Iterations | 1 | How many rounds in each step. |

### Update {#vfx-update}

Runs its blocks for every living particle in each step.

::: tip
A system without an Update still moves and ages its particles.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Age | on | Makes particles older after the blocks. |
| Linger After End | 1.5 | In seconds. Only for particles without a lifetime, which would keep the effect there for ever: once the effect has ended they shrink away within this time. Whoever has a lifetime lives it out. |
| Move | on | Moves particles by their velocity after the blocks. |
| Dies of Age | on | Ends particles whose age has passed their lifetime. |
| Shrink Away | on | Once the effect has ended, they shrink one after the other. When this is off, all of them stay as they are until the time is over: for particles whose end you draw yourself. |
| Turn | on | Turns particles by their angular velocity after the blocks. |

## Shapes {#vfx-shapes}

### Mesh Info {#vfx-mesh-info}

How much of a mesh there is: its parts, its area and the box around it.

::: tip
Connect Texels or Pieces to the count of a Spawn Burst to have one particle for each.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | Where Center and Size are measured.<br>**Local**, **World** |
| Texels Across | 1 | Counts tiles of so many pixels each way instead of single ones. |
| Mesh |  | The mesh to use. |
| Part | -1 | The number of the part of the mesh to use. -1 for the whole mesh. |

**Outputs**

- **Area**: Its surface in square blocks, all parts of it.
- **Center**: The middle of the box around all of it.
- **Faces**: Its triangles.
- **Pieces**: How many pieces it falls into: as many as Position: Pieces of a Mesh needs.
- **Size**: How large that box is.
- **Texels**: Pixels of the texture on it, those that are see-through included.
- **Vertices**: Its vertices.

### Point on Mesh {#vfx-mesh-point}

A place on a mesh. Each particle has its own unless you choose one.

| Setting | Default | What it does |
| --- | --- | --- |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Place | Surface | What of the mesh to use.<br>**Surface**, **Edge**, **Vertex**, **Texel** |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Texels Across |  | How many pixels each way a particle takes together: more than 1 cuts the surface into tiles. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Center | 0, 0, 0 | Where its middle is. |
| Mesh |  | The mesh to use. |
| Numbers | 0, 0, 0 | Three numbers from 0 to 1 that choose the place. |
| Part | -1 | The number of the part of the mesh to use. -1 for the whole mesh. |
| Size | 1, 1, 1 | Scales the mesh. |

**Outputs**

- **Color**: Its colour: that of the vertices, and of the texture of creatures, blocks and items.
- **Found**: Whether there is any surface.
- **Normal**: Which way the surface faces.
- **Position**: The place.
- **Rotation**: Lies flat on the surface, with the top of the texture up.
- **Texel Size**: How wide and high a pixel of the texture is there, in blocks. 0 without a texture.
- **UV**: Its texture coordinate.

### Point of a Cloud {#vfx-point-of-cloud}

Reads where one of the points of a scan is, and its colour.

The points come from a .ply file, as scanners, Blender and CloudCompare write them. Give each particle its own number to show all of a cloud, or go from a point of one cloud to a point of another.

::: tip
While the file is still being read there are no points yet, and Found is false.
:::

| Setting | Default | What it does |
| --- | --- | --- |
| Beyond | Repeat | What is read before the first and after the last.<br>**Repeat**: The cloud starts over, so that more particles than points share them evenly.<br>**Nothing**: Zero, and Found is false. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Center | 0, 0, 0 | Where its middle is. |
| Point Cloud |  | The point cloud. |
| Index | 0 | Which point, from 0. Without a connection each particle takes the one with its own number. |
| Size | 1, 1, 1 | How large it is. A cloud that is made to fit is one block along its longest side at 1. |

**Outputs**

- **Color**: Its colour, white if the file has none.
- **Count**: How many points the cloud has.
- **Found**: Whether there is such a point, and the file was read.
- **Position**: Where the point is.

### Distance to Shape {#vfx-shape-distance}

How far a place is from the surface of a shape.

| Setting | Default | What it does |
| --- | --- | --- |
| Shape | Sphere | Which shape. Its measures are the inputs below. |
| Waves Across |  | Half waves along one side of the plate. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Arms |  | How many arms. |
| Cell Width |  | How wide a cell of the comb is, in blocks. |
| Center | 0, 0, 0 | Where its middle is. |
| From |  | Where the line begins. |
| Height |  | The height in blocks. |
| Line Density |  | How many lines there are between the crests and troughs. 0 for one where the waves cancel out. |
| Waves the Other Way |  | Half waves along the other side. The more the two differ, the richer the figure. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Radius | 1 | The radius in blocks. |
| Rings |  | How many rings. |
| Rows |  | How many lines side by side. |
| Side |  | How long a side of the plate is, in blocks. |
| Sides |  | From how many sides waves come. 5 and more than 6 never repeat. |
| Size |  | The full size along each axis. |
| Skip |  | Each line goes to the point so many further on. |
| Tips |  | How many tips the star has. |
| To |  | Where the line ends. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Turns |  | How often each arm winds around on its way out. |
| Volume |  | The volume to use. |
| Wave Length |  | How long a wave is, in blocks. |

**Outputs**

- **Away**: The way out.
- **Distance**: Below 0 inside.

### Point on Shape {#vfx-shape-point}

A place on a shape, chosen by three numbers.

| Setting | Default | What it does |
| --- | --- | --- |
| Shape | Sphere | Which shape. Its measures are the inputs below. |
| Waves Across |  | Half waves along one side of the plate. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Arms |  | How many arms. |
| Cell Width |  | How wide a cell of the comb is, in blocks. |
| Center | 0, 0, 0 | Where its middle is. |
| From |  | Where the line begins. |
| Height |  | The height in blocks. |
| Line Density |  | How many lines there are between the crests and troughs. 0 for one where the waves cancel out. |
| Numbers | 0, 0.5, 1 | From 0 to 1: along it, across it, and how far out. |
| Waves the Other Way |  | Half waves along the other side. The more the two differ, the richer the figure. |
| Radius | 1 | The radius in blocks. |
| Rings |  | How many rings. |
| Rows |  | How many lines side by side. |
| Side |  | How long a side of the plate is, in blocks. |
| Sides |  | From how many sides waves come. 5 and more than 6 never repeat. |
| Size |  | The full size along each axis. |
| Skip |  | Each line goes to the point so many further on. |
| Thickness | 1 | 0 for the surface only, 1 for all of the inside. |
| Tips |  | How many tips the star has. |
| To |  | Where the line ends. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Turns |  | How often each arm winds around on its way out. |
| Volume |  | The volume to use. |
| Wave Length |  | How long a wave is, in blocks. |

**Outputs**

- **Away**: The way out there.
- **Position**: The place.

### Sample Volume {#vfx-volume}

What a volume has at a place.

| Setting | Default | What it does |
| --- | --- | --- |
| Repeat | off | Whether the volume goes on beyond its edges. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Center | 0, 0, 0 | Where its middle is. |
| Position | 0, 0, 0 | The place to look at. The particle itself when nothing is connected. |
| Size | 1, 1, 1 | The size of the volume in blocks. |
| Volume |  | The volume to use. |

**Outputs**

- **Inside**: Whether the place is inside of the volume.
- **Value**: Its value there.
