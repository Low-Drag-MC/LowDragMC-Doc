# Module reference

Every module, in the groups of the "Add Module" panel. This page is generated from the code and says the same as the editor.

Every module also has an **Only When** condition, see [conditions](./modules-and-values.md#conditions).

## Spawning {#vfx-spawning}

### Spawn Burst {#vfx-spawn-burst}

Many particles at once, one time in each loop.

**Goes into**: Spawn

| Setting | Default | What it does |
| --- | --- | --- |
| Count | 30 | How many particles. Strips, if the emitter comes in those. |
| Time | 0 | Seconds into the loop. |

### Spawn Over Distance {#vfx-spawn-distance}

Particles for each block the object moves.

**Goes into**: Spawn

| Setting | Default | What it does |
| --- | --- | --- |
| Per Block | 5 | Particles per block. |

### Spawn Periodic Burst {#vfx-spawn-periodic}

A burst every so many seconds, as long as the spawner is on.

**Goes into**: Spawn

| Setting | Default | What it does |
| --- | --- | --- |
| Count | 10 | Particles in each burst. |
| First | 0 | Seconds until the first burst. |
| Period | 1 | Seconds between two bursts. |

### Spawn Rate {#vfx-spawn-rate}

So many particles each second, evenly spread.

**Goes into**: Spawn

| Setting | Default | What it does |
| --- | --- | --- |
| Rate | 10 | Particles per second. Strips, if the emitter comes in those. |

## Event {#vfx-event}

### Trigger {#vfx-trigger}

Has a particle set something off: births in a system, or an Output Event.

Connect Event to an Initialize or an Output Event. Particles born of it can read the attributes of the one that caused them.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| When | On Death | When it goes off.<br>**On Death**: When its life ends, whatever ends it.<br>**On Birth**: In its first step.<br>**On Collision**: When it hits something. What lies on the ground or slides along it does not go off again.<br>**Over Time**: Rate times a second.<br>**Over Distance**: Rate times for each block it moves. For trails.<br>**Every Step**: In every step, which soon adds up. |
| Count | 1 | How many births each time. |
| Rate |  | How often: each second, or for each block it moves. |

## Position {#vfx-position}

### Branch {#vfx-branch}

Has each strip leave another one somewhere along it, at an angle.

Goes into an emitter of its own whose strips are the branches. Give it the name of the emitter with the trunks; that of another emitter with branches gives twigs.

In the Update the branches come along with what they leave, and begin to grow once it has got to them.

::: tip
Jagged below it makes them jagged as well.
:::

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Changes | Never | When it leaves from another place.<br>**Never**: It stays where it began.<br>**At a Rate**: So many times a second. With the rate of the trunk's Jagged, both change at the same moment. |
| From | Random Point | What a branch leaves.<br>**Random Point**: Somewhere on a strip of an emitter. The branches are dealt out evenly to its strips.<br>**Source**: The particle that set this one off, by a trigger. |
| When Gone | Ends | What happens once the particle it left is no longer there.<br>**Ends**: It ends as well.<br>**Stays**: It stays where it is.<br>**Takes Another**: It leaves from another one. |
| Sideways | All Around | Which ways it leaves.<br>**All Around**: All ways.<br>**In a Plane**: Only within a plane, to one side or the other. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter with the strips to leave. Empty: older strips of this one. |
| Takes Look | on | Takes on the size and the color of where it begins. |
| First | 0.1 | The first place along the trunk that has branches, from 0 to 1. |
| Last | 0.85 | The last one. |
| Max Angle | 50 | How far at most. |
| Max Length | 1.2 | How long at most. |
| Min Angle | 20 | How far it turns away from the trunk at least, in degrees. |
| Min Length | 0.5 | How long it is at least, in blocks. |
| Normal |  | What the plane faces. |
| Rate |  | How many times a second it leaves from another place. |
| Thinner | 0.6 | Its size, as a multiple of the trunk's. |

### Float {#vfx-float}

Keeps particles on the water of a grid and lets them drift along.

For leaves, bubbles and boats. In an Initialize it only puts them on the water once, which is right for spray.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Turns with the Water | on | Whether whirls turn them. |
| System |  | The name of the emitter with the water. |
| Drag | 3.5 | How quickly they take on the speed of the water. |
| Lift | 0 | How far above the water they float, in blocks. |

### Follow Source {#vfx-follow-source}

Takes a particle along with the one that set it off, wherever that goes.

For what belongs to a flying particle: a glow around a meteor, flames on debris, sparks circling a bolt. What else moves the particle comes on top.

Its emitter has to be set off by a Trigger. Position is not taken over by itself: put Inherit from Source for Position into Initialize to start where the source is.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| When Gone | Let Go | What happens once the source is no longer there.<br>**Let Go**: It flies on by itself.<br>**Ends**: It ends as well.<br>**Stays**: It stays where it is. |
| System |  | Which emitter the source is of. Only needed when several set this one off. |
| Turns Along | off | Goes around with the source when that turns, as if it was a part of it. |
| Inherit Velocity | 1 | How much of the speed it had with the source it keeps. |
| How Much | 1 | How much of the way it goes along: 1 all of it, less leaves it behind. |

### Hold Together {#vfx-hold-together}

Keeps the pieces of a mesh in their places until they are told to come loose, or nothing holds them up any more.

Put it below everything that moves them: while it holds a piece nothing else has a say.

Since Release is below 0 for as long as a piece is held, and counts the seconds after that.

::: tip
Needs particles that were placed with Position: Pieces of a Mesh, and knows their mesh from there.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Ages Once Released | on | The age of a piece only begins when it comes loose. |
| Space | Local | What the velocity is relative to.<br>**Local**, **World** |
| Stands On | Bottom | What the whole thing rests on. Pieces with no way there from piece to piece fall.<br>**Bottom**: The pieces at its lowest end, as a statue.<br>**Top**: The pieces at its highest end, as a chandelier.<br>**Both Ends**: Either of the two, as a pillar.<br>**Nothing**: Every piece holds by itself, and only comes loose when told to. |
| Loosen | off | Whether this piece comes loose now. |
| Velocity | 0, 0, 0 | What it leaves with. |

### Jagged {#vfx-jagged}

Moves the points of a strip off their way, in large bends and smaller ones on them.

Goes below what lays the strip out. At a Rate looks like lightning, Smoothly like a ribbon in the wind, Never like a crack.

::: tip
In an output it only changes what is seen: branches and particles that follow the strip stay on the way it had.
:::

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Changes | At a Rate | When it takes on another form.<br>**At a Rate**: So many times a second, all at once.<br>**Smoothly**: All the time, from one into the next.<br>**Never**: It stays as it is. |
| Hold | Both Ends | Which ends stay where they are.<br>**Both Ends**: Both.<br>**First**: The first point. The other end goes where it likes.<br>**Nothing**: None. |
| Rounded | off | Bends instead of corners. |
| Sideways | All Around | Which ways it gets off its way.<br>**All Around**: All ways.<br>**In a Plane**: Only within a plane: flat on the ground, or on a wall. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Amplitude | 0.4 | How far off its way it gets, in blocks. |
| Bends | 3 | How many large bends there are along the strip. |
| Normal |  | What the plane faces. |
| Octaves | 4 | How many times smaller bends come on top. |
| Rate | 12 | How many times a second it changes. |
| Roughness | 0.5 | How large each smaller layer is compared to the one before. |
| Seed | 0 | Another number, other bends. |
| Shift | 0 | Moves the bends along the strip. Raise it over time to have them run. |
| Within | 0.2 | How much of the strip the held ends take to be fully jagged. |

### Place on Ground {#vfx-on-ground}

Finds the ground below or a little above, and puts the particle there or remembers how high it is.

It knows slabs, stairs and other blocks that are not full. In an Initialize it is done once, in an Update the particle follows the ground.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Name |  | The name of the custom attribute. |
| Sets | Position | What it does with the ground it finds.<br>**Position**: The particle is put there.<br>**Height**: Its height goes into a custom attribute, and the particle stays. |
| What | Blocks | What counts as ground.<br>**Blocks**: Blocks.<br>**Fluids**: The surface of water and lava.<br>**Both**: Whichever is higher. |
| Without Ground | Leave | What happens where there is no ground.<br>**Leave**: Nothing changes.<br>**Kill**: The particle ends.<br>**At a Height**: Height is taken. |
| Look Up | 2 | How far above the particle it starts to look, in blocks. |
| Look Down | 8 | How far below the particle it looks, in blocks. |
| Height |  | The height to use without any ground. |
| Lift | 0 | How far above the ground it ends up, in blocks. |

### Path {#vfx-path}

Lays the points of a strip along a way: from one place to another, through a list of places, or around a shape.

For beams, lightning, ropes and rings. In the Update it follows its ends wherever they go, in the Initialize it only gives the points their first place.

To have it grow, raise End from 0 to 1 over the age. Branches wait until it has got to them.

::: tip
Leaves which way it goes at each point in Direction, and how far along the point is in Strip Coordinate, for the texture.
:::

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Bow | Straight | How it gets there.<br>**Straight**: In a straight line.<br>**Arc**: Over a bow that is Height high in the middle.<br>**Control Point**: Pulled towards a third place.<br>**Tangents**: Leaves and arrives the ways it is told. The longer they are, the wider it swings. |
| By | Along Strip | What decides where on the way a particle is.<br>**Along Strip**: Its place on its strip: the first at the start, the last at the end.<br>**Random**: Luck. For single particles strewn along a way.<br>**Custom**: The input Share. |
| Closed |  | Goes back from the last place to the first. |
| Points | Spread Out | What the points do while only a part of the way is there.<br>**Spread Out**: All of them share what there is.<br>**Keep Their Places**: Each waits at the tip until it has got to its place. What jags or leaves the way stays where it is. |
| Rounded |  | Round at the places of the list instead of with corners. |
| Shape |  | Which shape. Its measures are the inputs below. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Way | Between Two Points | What the way is.<br>**Between Two Points**: From one place to another.<br>**Through a List**: Through each place of a list, at an even pace.<br>**Around a Shape**: Around a shape, once or several times: rings, spirals, springs. |
| Waves Across |  | Half waves along one side of the plate. |
| Angles |  | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc |  | How much of the full turn is there, in degrees. |
| Arms |  | How many arms. |
| Arriving |  | Which way it arrives at the end, and how strongly. |
| Cell Width |  | How wide a cell of the comb is, in blocks. |
| Center |  | Where its middle is. |
| Climb |  | How far up it gets on the way, as a share of the shape's height. |
| Control Point |  | The place it is pulled to. |
| End | 1 | Where on the way it ends. Raise it to have the strip grow. |
| From | 0, 0, 0 | Where it begins. |
| Height |  | How high it bows in the middle, in blocks. For a shape, how high that is. |
| Leaving |  | Which way it leaves the start, and how strongly. |
| Level |  | Where on the shape, from bottom to top: 0.5 is the middle. |
| Line Density |  | How many lines there are between the crests and troughs. 0 for one where the waves cancel out. |
| List |  | The places, one after the other. |
| Narrows |  | How much closer to the middle it gets on the way. 1 ends there. |
| Waves the Other Way |  | Half waves along the other side. The more the two differ, the richer the figure. |
| Radius |  | The radius in blocks. |
| Rings |  | How many rings. |
| Rows |  | How many lines side by side. |
| Share |  | Where on the way, from 0 to 1. |
| Side |  | How long a side of the plate is, in blocks. |
| Sides |  | From how many sides waves come. 5 and more than 6 never repeat. |
| Size |  | The full size along each axis. |
| Skip |  | Each line goes to the point so many further on. |
| Start | 0 | Where on the way the strip begins, from 0 to 1. |
| Tips |  | How many tips the star has. |
| To | 0, 3, 0 | Where it ends. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Turns |  | How many times it goes around. |
| Up |  | Which way it bows. |
| Volume |  | The volume to use. |
| Wave Length |  | How long a wave is, in blocks. |

### Pin {#vfx-pin}

Keeps some points of a strip in place, whatever else moves them.

Goes above the forces and Rope, which leave held points alone when they hold the same ones.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| To | Where They Began | Where they are kept.<br>**Where They Began**: Where they were born, as the object sees it: they come along with it.<br>**A Place**: The input Place. |
| Which | First | Which points.<br>**First**: The first of each strip.<br>**First Two**: The first two, which also gives the way the strip starts out.<br>**Last**: The last of each strip.<br>**Both Ends**: The first and the last.<br>**All**: All particles, with or without strips. |
| Place |  | Where they are kept. |

### Position (Mesh) {#vfx-position-mesh}

Places particles on a mesh, also on an animated one or on a creature.

In an Update, particles stay on their place while the mesh moves.

For a player or a creature, choose Entity Model as the source of the mesh.

Texel puts one particle on each pixel of the texture: use Sequence with it, and Texels of Mesh Info for how many to spawn.

::: tip
Without a mesh, no particles are born.
:::

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Anywhere on It |  | Anywhere on the pixel, not only in its middle. For several particles on each. |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| Lie on Surface | off | Turns particles to lie flat on the surface, as large as a pixel of its texture there. |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Place | Surface | What of the mesh to use.<br>**Surface**, **Edge**, **Vertex**, **Texel** |
| Sampling | Random | How particles share out the places.<br>**Random**: Anywhere, independent of each other.<br>**Even**: Spread out as evenly as possible.<br>**Sequence**: One after the other, Count of them for one round. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Take Color | off | Also takes the colour there: that of the vertices, and of the texture of creatures, blocks and items. |
| Texels Across |  | How many pixels each way a particle takes together: more than 1 cuts the surface into tiles. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Center | 0, 0, 0 | Where its middle is. |
| Count |  | Particles for one round over the mesh. |
| Lift | 0 | How far above the surface, in blocks. |
| Mesh |  | The mesh to use. |
| Part | -1 | The number of the part of the mesh to use. -1 for the whole mesh. |
| Size | 1, 1, 1 | Scales the mesh. |

### Position: Pieces of a Mesh {#vfx-position-piece}

Makes each particle one piece of a mesh, in the place where that belongs. All of them together are the whole mesh.

For a mesh of several parts, such as a Broken Model. It sets position, orientation, size, scale, mass and mesh index, and Direction to lead away from the middle.

The average piece has mass 1, so forces and drag act on it as they do on any other particle.

Draw them with a Mesh Output that has Mesh By set to Piece. It takes the mesh from here.

::: tip
Let as many be born as there are pieces, or more: those that find none left are not born.
:::

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it. |
| Space | Local | What the place of the mesh is relative to.<br>**Local**, **World** |
| Which | In Turn | Which piece a particle becomes.<br>**In Turn**: One after the other.<br>**Random**: Any of them. Some may come twice.<br>**Input**: The one with the number Part. |
| Angles | 0, 0, 0 | How the mesh is turned, in degrees. |
| Center | 0, 0, 0 | Where the middle of the mesh is. |
| Mesh |  | The mesh in pieces. |
| Part |  | The number of the piece, from 0. There is no particle for a number beyond the last. |
| Size | 1, 1, 1 | How large the mesh is. |

### Position (Rows) {#vfx-position-rows}

Places particles in rows, one after the other: along x first, then y, then z.

Once every place is taken, the next particle begins again at the first.

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Center | 0, 0, 0 | Where its middle is. |
| Extent | 2, 2, 2 | How large the whole box is, from edge to edge. |
| Jitter | 0 | How far from the middle of its place a particle may be: 1 for anywhere in it. |
| Rows | 8, 8, 1 | How many next to each other along x, y and z. |

### Position (Scene) {#vfx-position-scene}

Places new particles on whatever the camera sees.

::: tip
Particles that would land on the sky are not born.
:::

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Take Color | off | Also takes the colour seen there. |
| Where | Random | Which points of the picture.<br>**Random**: Anywhere.<br>**Grid**: Line by line from the lower left.<br>**Custom**: The point at UV. |
| Columns |  | Points in a row of the grid. |
| Farthest | 256 | Nothing further away than this is used, in blocks. |
| Lift | 0 | How far off the surface, in blocks. |
| Rows |  | Rows of the grid. |
| UV |  | The point on the screen, 0 to 1 from the lower left. |

### Position (Shape) {#vfx-position-shape}

Places particles on or in a shape.

It also writes the way out of the shape to Direction, for Speed to use.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Sampling | Random | How particles share out the places.<br>**Random**: Anywhere, independent of each other.<br>**Even**: Spread out as evenly as possible.<br>**Sequence**: One after the other, Count of them for one round. |
| Shape | Sphere | Which shape. Its measures are the inputs below. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Waves Across |  | Half waves along one side of the plate. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Arms |  | How many arms. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Cell Width |  | How wide a cell of the comb is, in blocks. |
| Center | 0, 0, 0 | Where its middle is. |
| Count |  | Particles for one round through the shape. |
| From |  | Where the line begins. |
| Height |  | The height in blocks. |
| Line Density |  | How many lines there are between the crests and troughs. 0 for one where the waves cancel out. |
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

### Repeat Around {#vfx-repeat-around}

Puts what is there once around an axis again and again, as in a kaleidoscope or a magic circle.

Follows the modules that place and push particles: it turns each of them on to its copy.

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| Mirror | off | Every other copy is mirrored. |
| One for Each | Particle | What goes to a copy as a whole.<br>**Particle**: Every particle.<br>**Strip**: Every strip. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Axis | 0, 1, 0 | The axis they stand around. |
| Center | 0, 0, 0 | A point on the axis. |
| Copies | 6 | How many there are in one full turn. |

### Spiral {#vfx-spiral}

Winds particles around the way they fly, or around an axis.

Each stays on its course and circles around it, so other modules can still steer it. For missiles, magic and wing tips.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Turns About | Way Flown | What they wind around.<br>**Way Flown**: The way they fly.<br>**Axis**: Axis. |
| Any Start | on | Each begins somewhere else on the circle. Off, they all wind in step. |
| One for Each | Particle | What gets a start of its own.<br>**Particle**: Every particle.<br>**Strip**: All particles of a strip share one. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Axis |  | The axis to wind around. |
| Grows In | 0.4 | How many seconds the circle takes to open. |
| Radius | 0.3 | How far from their course, in blocks. |
| Start | 0 | Where on the circle they begin, in degrees. |
| Turns | 1.5 | Turns per second. Below 0 the other way round. |

### Stay On {#vfx-stay-on}

Holds particles on a mesh or a creature while it moves, until it lets them go.

Forces and collisions only take hold once a particle is released. It then flies on with the speed the surface had.

The attribute Since Release tells how long ago that was; below 0 it is still held. Use it with Fade In and Out, Show and Kill.

With Order for When, a creature falls apart from one end to the other.

::: tip
Put it after the forces.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Ages Once Released | on | Their life only begins once they are released. |
| Anywhere on It |  | Anywhere on the pixel, not only in its middle. For several particles on each. |
| Lie on Surface | on | Turns particles to lie flat on the surface, as large as a pixel of its texture there. |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Place | Surface | What of the mesh to use.<br>**Surface**, **Edge**, **Vertex**, **Texel** |
| Sampling | Random | How particles share out the places.<br>**Random**: Anywhere, independent of each other.<br>**Even**: Spread out as evenly as possible.<br>**Sequence**: One after the other, Count of them for one round. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Take Color | off | Takes the colour there when the particle is born. |
| Texels Across |  | How many pixels each way a particle takes together: more than 1 cuts the surface into tiles. |
| Until | A Moment | When it lets go.<br>**A Moment**: At the age given by When.<br>**Condition**: As soon as Release is true.<br>**Forever**: Never. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Center | 0, 0, 0 | Where its middle is. |
| Count |  | Particles for one round over the mesh. |
| Inherit Velocity | 1 | How much of the surface's speed it keeps. |
| Lift | 0 | How far above the surface, in blocks. |
| Mesh |  | The mesh to use. |
| Part | -1 | The number of the part of the mesh to use. -1 for the whole mesh. |
| Release |  | Lets go of the particle once this is true. It is not caught again. |
| Size | 1, 1, 1 | Scales the mesh. |
| When | 1 | The age at which it is released, in seconds. |

## Velocity {#vfx-velocity}

### Follow Trail {#vfx-follow-trail}

Steers by what a grid holds ahead, to the left and to the right, as slime mould and ants do.

Have the same particles leave something there with Add to Grid, and the grid spread and fade it: paths and nets come of that.

::: tip
Particles need a velocity to start with. It only turns it.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Size | What of the cells they follow.<br>**Size**, **Color**, **Position**, **Custom** |
| Name | Value | The name of the custom attribute. |
| System |  | The grid. Empty for the only one there is. |
| Type | Float | The type of the custom attribute. |
| Ahead | 0.1 | How far ahead they feel, in blocks. A few cells look best. |
| Sensor Angle | 30 | How far to the side they feel, in degrees. Wide angles give loose nets, narrow ones long threads. |
| Turn Speed | 700 | How fast they turn, in degrees per second. |
| Wander | 40 | How far they stray by chance, in degrees within a second. |

### Add Object Velocity {#vfx-inherit-velocity}

Adds some of the object's own velocity.

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| Amount | 1 | 0 for none, 1 for all of it. |

### Limit Speed {#vfx-limit-speed}

Slows down particles that are too fast.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Keeps Moving | off | Also speeds up those that are too slow, as for something that never stops swimming. |
| Damping | 1 | How much of the excess is gone after a second. 1 cuts it off at once. |
| Least |  | The lowest speed that is left alone, in blocks per second. What stands still stays so. |
| Limit | 1 | The highest speed that is left alone, in blocks per second. |

### Speed {#vfx-speed}

Gives particles a random speed in some direction.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| Mode | Direction | Which direction.<br>**Direction**: The particle's Direction: away from the shape it was placed on.<br>**Vector**: The one given.<br>**Random**: Any, different for each particle.<br>**Away From Point**: Away from Center.<br>**Around Axis**: Around the axis through Center. |
| One for Each | Particle | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Axis |  | The direction of the axis. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Center |  | Where its middle is. |
| Max | 1 | The highest speed. |
| Min | 1 | The lowest speed, in blocks per second. |
| Spread | 0 | How far it may be off: 0 not at all, 1 any direction. |
| Vector |  | The direction. Its length does not matter. |

## Force {#vfx-force-modules}

### Attract {#vfx-attract}

Pulls particles to a point, or pushes them away.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Ends particles that have arrived. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Center | 0, 0, 0 | Where its middle is. |
| Falloff | 1 | How the strength drops towards the radius. 1 is a straight line, higher values drop sooner. |
| Kill Radius |  | How close counts as arrived. |
| Radius | 0 | How far it reaches. 0 for everywhere. |
| Strength | 1 | How strong the pull is. Below 0 it pushes. |

### Bend in Wind {#vfx-bend}

Has each strip stand like a blade of grass: it bends with the wind, gives way to whoever walks into it, and swings back.

Three or four points for each strip are enough for grass. Tentacles and seaweed want more, and less stiffness: lower Swings.

It is the only thing that needs to move the strip: no speed, no forces, no rope.

::: tip
Leaves how far it leans in the custom attribute lean, as a Vec3. Read it to have what lies flat catch the light.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Gives Way | off | Whether entities push it aside. |
| Include Owner |  | Whether the entity that plays the effect counts, too. |
| Parts |  | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range |  | How far from the effect entities are looked for, in blocks. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Stands | On Its First Point | Where its foot is.<br>**On Its First Point**: Where the first point of the strip is: set that one's position to move it.<br>**Where It Began**: Where the strip was born. The fastest, for thousands of blades.<br>**A Place**: The input Place. |
| Who |  | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Damping | 0.35 | How soon it comes to rest. 0 swings on, 1 does not swing at all. |
| Flutter | 0.25 | How much it trembles in the wind. |
| Give | 0.2 | How far it leans for each block per second of wind, in radians. |
| Length | 1 | How long it is, in blocks. |
| Most Angle | 85 | How far it bends at most, in degrees. |
| Place |  | Where its foot is. |
| Reach |  | How close someone has to be to push it, in blocks. |
| Swings | 1.3 | How many times a second it swings. More is stiffer. |
| Up | 0, 1, 0 | Which way it stands without wind. A little different for each strip looks more natural. |
| Wind | 0, 0, 0 | The velocity of the wind: a constant one, or that of a grid. |

### Carried by Smoke {#vfx-carried-by-smoke}

Has particles drift with the smoke or fire of a Smoke Output: embers, ash, sparks.

::: tip
Outside of the smoke's box nothing carries them.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| System |  | The name of the system that feeds the smoke. Empty for this one, or else the first that does. |
| Drag | 4 | How quickly particles take on the speed of the wind. |
| Strength | 1 | How much of the speed of the gas they get. |

### Conform to Shape {#vfx-conform}

Draws particles to the surface of a shape and holds them there.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Shape | Sphere | Which shape. Its measures are the inputs below. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Waves Across |  | Half waves along one side of the plate. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Arms |  | How many arms. |
| Cell Width |  | How wide a cell of the comb is, in blocks. |
| Center | 0, 0, 0 | Where its middle is. |
| Force | 20 | The most force used to get them there. |
| From |  | Where the line begins. |
| Height |  | The height in blocks. |
| Line Density |  | How many lines there are between the crests and troughs. 0 for one where the waves cancel out. |
| Waves the Other Way |  | Half waves along the other side. The more the two differ, the richer the figure. |
| Radius | 1 | The radius in blocks. |
| Rings |  | How many rings. |
| Rows |  | How many lines side by side. |
| Side |  | How long a side of the plate is, in blocks. |
| Sides |  | From how many sides waves come. 5 and more than 6 never repeat. |
| Size |  | The full size along each axis. |
| Skip |  | Each line goes to the point so many further on. |
| Speed | 5 | How fast they come, in blocks per second. |
| Stick Distance | 0.1 | How close counts as being there. |
| Stick Force | 50 | The most force used to hold them there. |
| Tips |  | How many tips the star has. |
| To |  | Where the line ends. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Turns |  | How often each arm winds around on its way out. |
| Volume |  | The volume to use. |
| Wave Length |  | How long a wave is, in blocks. |

### Drag {#vfx-drag}

Slows particles down over time.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| By Size | off | Larger particles slow down more. |
| Drag | 1 | How quickly speed is lost. |

### Flock {#vfx-flock}

Keeps particles together like a flock of birds.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Alignment | 2 | How strongly it takes on the direction of the others. |
| Cohesion | 1 | How strongly it is drawn to the middle of the others. |
| Most | 32 | The most neighbours each particle looks at. Keeps crowded places from getting slow. |
| Radius | 1 | How far each one sees, in blocks. |
| Separation | 4 | How strongly it keeps its distance. |

### Follow a Path {#vfx-follow-path}

A current through a list of places that takes particles along, as water in a pipe.

It pushes them to where the way goes next to them, turns them about it, and brings those back that stray too far. Past the end they go on straight ahead.

The fourth number of a place is how wide the way is there, as a share of the radius. 0 counts as 1.

::: tip
It carries particles that move by themselves. To put them on the way once, use Path.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Closed | off | Goes back from the last place to the first, for ever. |
| Rounded | on | Round at the places of the list instead of with corners. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Around | 0 | How fast it turns about the way at its edge, in blocks per second. |
| Drag | 2 | How quickly they take on the speed of the current. |
| List |  | The places it goes through, at least two. |
| Pull | 3 | How fast those come back that are a block or more too far out, in blocks per second. |
| Radius | 1 | How far from the way they may be, in blocks. |
| Speed | 4 | How fast it flows, in blocks per second. |

### Force {#vfx-force}

Pushes all particles the same way. Heavier ones give in less.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Applies | As Force | How particles take the push.<br>**As Force**: An acceleration, for a mass of one.<br>**As Wind**: The velocity of the air around them. They take it on the faster, the more drag there is. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Drag |  | How quickly particles take on the speed of the wind. |
| Force | 1, 0, 0 | The push, in blocks per second squared; as wind, the velocity of the air. |

### Force Fields {#vfx-force-fields}

Applies the force fields of the effect, as External Forces does on a particle emitter.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Multiplier | 1 | Multiplies their strength. |

### Funnel {#vfx-funnel}

A whirlwind that draws in at the foot, winds up and throws out at the top.

It is a wind: heavier drag has particles follow it closer.

Center can differ from particle to particle, for several of them at once.

::: tip
It only holds what is near. Let particles begin around its foot.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Around | 7 | How fast it goes round at the wall, in blocks per second. Below 0 the other way. |
| Axis | 0, 1, 0 | Which way it goes up. |
| Center | 0, 0, 0 | The middle of its foot. |
| Drag | 6 | How quickly particles take on the speed of the wind. |
| Height | 5 | How high it is, in blocks. |
| Pull | 3 | How strongly it draws particles to its wall. |
| Radius | 0.5 | The radius of its wall at the foot. |
| Rise Speed | 4 | How fast it goes up, in blocks per second. |
| Sway | 0.3 | How far it bends to and fro at the top, in blocks. |
| Top Radius | 1.5 | The radius of its wall at the top. |

### Gravity {#vfx-gravity}

Accelerates all particles alike, whatever their mass.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Force | 0, -9.81, 0 | The acceleration along the world's axes. |

### Jet {#vfx-jet}

A stream of air that spreads over what it hits: the wash of a rotor, a thruster close to the ground.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Hits | Blocks | What stops it.<br>**Blocks**: The first block in its way.<br>**Distance**: A wall at Distance.<br>**Nothing**: It blows on until its reach is over. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Center | 0, 0, 0 | Where it comes from. |
| Direction | 0, -1, 0 | Which way it blows. |
| Distance |  | How far away the wall is. |
| Drag | 8 | How quickly particles take on the speed of the wind. |
| Radius | 1 | How wide it is, in blocks. |
| Reach | 12 | How far it gets in all, along its way and then along the wall. |
| Speed | 8 | How fast the air is, in blocks per second. |

### Rope {#vfx-rope}

Keeps the particles of each ribbon a length apart, like the points of a rope.

Forces go into the Update. Collisions go below it, into the same stage.

::: tip
It gives way less with more iterations of the stage: 8 are enough for most.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Hold | First | Which particles stay where they are put.<br>**First**: The first of each ribbon. Set its position in the Update to lead it around.<br>**First Two**: The first two, which also gives the way the rope starts out.<br>**Both Ends**: The first and the last.<br>**Nothing**: None: all of it moves freely. |
| Bend Resistance | 0 | How much it wants to be straight. 0 is a rope, 1 a rod. |
| Length | 0.1 | How far one particle is from the next, in blocks. |
| Stiffness | 1 | 1 for a rope that does not stretch, less for a rubber band. |

### Steer Clear {#vfx-steer-clear}

Looks ahead and turns particles away before they run into something.

They keep their speed and take whichever way is the most open. For flocks, fish, crowds and missiles.

::: tip
It only steers. Add a collision module for those that get pushed into a wall all the same.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Blocks | on | Whether they avoid blocks. |
| Colliders | off | Whether they avoid the colliders of the project. |
| Entities | off | Whether they avoid entities. |
| Fluids | off | Whether they avoid fluids. |
| Include Owner |  | Whether the entity that plays the effect counts, too. |
| Parts |  | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range |  | How far from the effect entities and rigid bodies are looked for, in blocks. |
| Rigid Bodies | off | Whether they avoid the rigid bodies of MineBox3D. |
| Ways Around | Any Way | Which ways they may turn.<br>**Any Way**: Over, under and around it, for what flies or swims.<br>**On the Level**: Only to the left and the right, for what walks. |
| Who |  | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Ahead | 3 | How far they look ahead, in blocks. |
| Brake | 0 | How much they slow down where every way is blocked. |
| Feelers | 9 | How many ways they try once something is ahead. More find narrow gaps and cost more. |
| Radius | 0.3 | How much room they need to each side. |
| Steps |  | Anything lower than this is no obstacle, in blocks. |
| Strength | 2 | How sharply they turn. They turn harder the closer it is. |

### Take Along {#vfx-take-along}

Something that passes by takes the air along, and pushes it aside.

For dust, leaves, smoke and grass that someone walks through. What stands still leaves the air alone.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| By | Entities | What passes by.<br>**Entities**: The entities around.<br>**Rigid Bodies**: The rigid bodies of MineBox3D around.<br>**A Point**: A point that you move, with the velocity you give it. |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities and rigid bodies are looked for, in blocks. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Along | 1 | How much of its speed the air takes on. |
| Aside | 0.7 | How much of its speed goes into pushing the air out of the way. |
| Center |  | Where the point is. |
| Drag | 8 | How quickly particles take on the speed of the wind. |
| Push | 0 | Pushes outwards at this speed as well, also while it stands still. Below 0 it draws in. |
| Radius |  | How large the point is. |
| Reach | 1 | How far around it the air is moved, in blocks. |
| Velocity |  | How fast the point goes. |

### Turbulence {#vfx-turbulence}

Swirls particles about without bunching them up.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Applies | As Force | How particles take the push.<br>**As Force**: An acceleration, for a mass of one.<br>**As Wind**: The velocity of the air around them. They take it on the faster, the more drag there is. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Drag |  | How quickly particles take on the speed of the wind. |
| Evolution | 0.5 | How fast the swirls change. |
| Frequency | 1 | How close together the features are. Higher is finer. |
| Lacunarity | 2 | How much finer each layer is than the one before. |
| Octaves | 1 | Layers of finer and finer noise. Each one costs as much as the first. |
| Roughness | 0.5 | How strong each layer is compared with the one before. |
| Strength | 1 | How strong the swirls are. |

### Vector Field {#vfx-vector-field}

Pushes particles by the vectors stored in a volume.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Applies | As Force | How particles take the push.<br>**As Force**: An acceleration, for a mass of one.<br>**As Wind**: The velocity of the air around them. They take it on the faster, the more drag there is. |
| Beyond | Nothing | What there is outside of the volume.<br>**Nothing**: No push.<br>**Edge**: What is at its edge.<br>**Repeat**: The volume again. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Center | 0, 0, 0 | Where its middle is. |
| Drag |  | How quickly particles take on the speed of the wind. |
| Size | 1, 1, 1 | The size of the volume in blocks. |
| Strength | 1 | Multiplies the vectors. |
| Volume |  | The volume to use. |

### Vortex {#vfx-vortex}

Drives particles around an axis.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Applies | As Force | How particles take the push.<br>**As Force**: An acceleration, for a mass of one.<br>**As Wind**: The velocity of the air around them. They take it on the faster, the more drag there is. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Axis | 0, 1, 0 | The direction of the axis. |
| Center | 0, 0, 0 | Where its middle is. |
| Drag |  | How quickly particles take on the speed of the wind. |
| Falloff | 1 | How the strength drops towards the radius. 1 is a straight line, higher values drop sooner. |
| Pull | 0 | How strongly they are drawn in. Below 0 they are driven out. |
| Radius | 0 | How far it reaches. 0 for everywhere. |
| Strength | 1 | How strongly they are driven around. |

## Orientation {#vfx-orientation}

### Orient {#vfx-orient}

Decides which way particles face.

The Angle attribute still turns them on top of this.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Mode | Camera Plane | What they face.<br>**Camera Plane**: Flat to the screen.<br>**Camera Position**: The camera itself.<br>**Along Velocity**: Standing along the way they fly. For streaks.<br>**Along Direction**: Standing along the Direction attribute, turned to the camera.<br>**Around Axis**: Standing along an axis and turned to the camera.<br>**Look At Point**: A point.<br>**Forward And Up**: As given by the two directions.<br>**Flat On Ground**: Lying down and facing up, its top to the north. Angle turns it.<br>**Random**: Any way at all, each its own. For pieces and stones. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Axis |  | The axis they stand along. |
| Forward |  | Which way they look. |
| Target |  | The point they look at. |
| Up |  | Which way their top is. |

### Roll {#vfx-roll}

Rolls round particles over the ground without slipping.

The turn follows from how far they go and how large they are. In the air they go on turning as they did.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Rolls On | What It Touches | Where they roll.<br>**What It Touches**: On whatever a collision module says they hit, uphill and downhill.<br>**A Level**: As if on a plane, whether they touch something or not. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Input**: Particle Radius. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Particle Radius |  | The radius of the particle in blocks. |
| Up |  | Which way is up from that plane. |

### Spin {#vfx-spin}

Keeps pieces turning until they hit the ground and come to lie on it.

Belongs together with a collision module. Without one it turns them for as long as they live.

It works on the Orientation, so give them one to start with, for example with Orient set to Random.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Turns About | Random | What they turn about.<br>**Random**: Each about an axis of its own.<br>**Head Over Heels**: Forward, the way they fly.<br>**Way Flown**: Around their way, as an arrow or a drill does.<br>**Axis**: Around Axis, all of them. |
| Comes to Lie | On a Side | How they lie in the end.<br>**On a Side**: On whichever side is the nearest.<br>**On its Face**: Flat, with the front or the back up. For leaves, cards and pages.<br>**Never**: As it comes. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Air Drag | 0 | How quickly the air slows the turning down. 0 for not at all. |
| Axis |  | The axis to turn around. |
| Contact Drag | 8 | How quickly it stops on the ground. |
| Max | 720 | The fastest, in degrees per second. |
| Min | 180 | The slowest, in degrees per second. Below 0 the other way round. |

### Stretch by Speed {#vfx-stretch}

Makes particles longer the faster they go.

**Goes into**: Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Along Velocity | on | Stands them along the way they fly. Without it they keep the way they face, and grow longer upwards. |
| By Speed | 0.1 | Added length for each block per second. |
| Most | 10 | The longest they get, as a multiple. |

## Attribute {#vfx-attribute}

### Approach {#vfx-approach}

Brings an attribute closer to a value in every step.

With 0 as the value, a glow dies down by itself after something lit it.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Size | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| How | Smoothly | How it gets there.<br>**Smoothly**: The closer, the slower. At a speed of 1 it covers two thirds of the way in a second.<br>**Steadily**: By the same amount every second. |
| Name | Value | The name of the custom attribute. |
| Own Speed Down | off | Another speed for when the value gets smaller. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Type | Float | The type of the custom attribute. |
| Speed | 5 | How quickly. |
| Speed Down |  | How quickly when it gets smaller. |
| To | 0.1 | Where it goes. |

### Attribute over Life {#vfx-attribute-over-life}

Changes an attribute along a curve, or the colour along a gradient.

::: tip
In an output it only changes what is drawn, so the original value stays. Multiply in an Update would add up with every step.
:::

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Color | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| By | Age | What decides the place on the curve.<br>**Age**: How much of its life is over.<br>**Effect Time**: How long the effect has been playing.<br>**Along Strip**: Where on its strip the particle is: the first at the start of the curve, the last at its end.<br>**Speed**: How fast it is, between two speeds.<br>**Random**: A random place for each particle that stays the same.<br>**Custom**: Sample. |
| Composition | Multiply | How the result goes together with the value the particle already has.<br>**Multiply**: Multiplies it.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Repeat |  | Begins again at the end of the curve. |
| Space |  | What a velocity is relative to.<br>**Local**, **World** |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Curve |  | Where between From and To it is. |
| Duration |  | Seconds for the whole curve. |
| From |  | The value at 0 of the curve. |
| Gradient |  | The colours. |
| Sample |  | The place on the curve, from 0 to 1. |
| Speeds |  | The speed for the start of the curve, and for its end. |
| To |  | The value at 1 of the curve. |

### Color from Texture {#vfx-color-from-texture}

Gives particles the colour a picture has where they are.

In an Initialize, they keep the colour they were born with and carry the picture along. In an Update or Output, the picture stays and they move through it.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| Plane | Upright | How the picture is held.<br>**Upright**: Like a painting on a wall that faces z.<br>**Flat**: Like a carpet. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Texture |  | Which picture. |
| Where | Position | How a place on the picture is found.<br>**Position**: The picture is spread out in space around Center.<br>**Grid Cell**: The picture covers the grid, for the cells of a grid.<br>**UV**: As the input says. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Center | 0, 0, 0 | Where its middle is. |
| Extent |  | How large the picture is, in blocks. |
| Picture |  | The picture, when it comes from a variable. |
| UV |  | The place on the picture, from 0 to 1. |

### Inherit from Source {#vfx-inherit}

Takes an attribute from what caused the birth: a particle, or an event.

**Goes into**: Initialize

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Position | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| Name | Value | The name of the custom attribute. |
| Type | Float | The type of the custom attribute. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |

### Set Alpha {#vfx-set-alpha}

Sets how opaque particles are.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 1 | The value. |

### Set Angle {#vfx-set-angle}

Turns particles, in degrees. The z axis spins a quad in its own plane.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0, 0, 0 | The value. |

### Set Angular Velocity {#vfx-set-angular-velocity}

Sets how fast particles turn, in degrees per second.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0, 0, 0 | The value. |

### Set Attribute {#vfx-set-attribute}

Sets any attribute, also one of your own.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Position | Which attribute. Custom makes one of your own under a name.<br>**Size**, **Color**, **Position**, **Custom** |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| Name | Value | The name of the custom attribute. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Type | Float | The type of the custom attribute. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0, 0, 0 | The value. |

### Set Color {#vfx-set-color}

Sets the colour of particles. It may be brighter than white.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value |  | The value. |

### Set Lifetime {#vfx-set-lifetime}

Sets how many seconds particles live.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 1 | The value. |

### Set Position {#vfx-set-position}

Sets where particles are.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0, 0, 0 | The value. |

### Set Scale {#vfx-set-scale}

Scales particles along each axis, on top of their size.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 1, 1, 1 | The value. |

### Set Size {#vfx-set-size}

Sets the size of particles in blocks, from edge to edge.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0.1 | The value. |

### Set Velocity {#vfx-set-velocity}

Sets how particles move, in blocks per second.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Composition | Overwrite | How the result goes together with the value the particle already has.<br>**Overwrite**: Replaces it.<br>**Add**: Is added to it.<br>**Multiply**: Multiplies it.<br>**Blend**: Mixes the two by Blend. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random | Off | Takes a random value between two for each particle.<br>**Off**<br>**Uniform**: One random number for all components.<br>**Per Component**: A random number for each component. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| From |  | One end of what is possible. |
| To |  | The other end. |
| Blend |  | 0 keeps the old value, 1 takes the new one. |
| Value | 0, 0, 0 | The value. |

## Collision {#vfx-collision}

### Collide with Blocks {#vfx-collide-blocks}

Particles bounce off the blocks of the world.

Works everywhere around the effect, whether it is seen or not.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Whether a particle ends when it touches something. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Box**: As far as the box around it reaches that way, however it is turned. For stones and other pieces.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| With | Blocks | What stops them.<br>**Blocks**, **Fluids**, **Both** |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |

### Collide with Colliders {#vfx-collide-colliders}

Particles bounce off the collider objects of the effect.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Whether a particle ends when it touches something. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |

### Collide with Entities {#vfx-collide-entities}

Particles bounce off entities, which push them along.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Whether a particle ends when it touches something. |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| Range | 16 | How far from the effect entities are looked for, in blocks. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |

### Collide with Particles {#vfx-collide-particles}

Keeps the particles of this system from overlapping.

::: tip
Put it into a Simulation Stage with a few iterations to let piles come to rest.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| As Large as They Are Full | off | Flat and long ones count as a ball with as much room as their box has, not as one around the whole. For stones and debris that pile up. |
| Bounce | 0.3 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Most | 16 | The most neighbours each particle looks at. Keeps crowded places from getting slow. |
| Strength | 1 | How much of an overlap is resolved at once. |

### Collide with Rigid Bodies {#vfx-collide-rigid}

Particles bounce off the rigid bodies of the MineBox3D mod: balls, capsules, boxes, hulls and meshes.

The nearest 64 shapes count. Particles never push them.

::: tip
Without MineBox3D it does nothing. The effect plays all the same.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Whether a particle ends when it touches something. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| Range | 16 | How far from the effect rigid bodies are looked for, in blocks. |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |

### Collide with Scene {#vfx-collide-scene}

Particles bounce off everything solid that is on the screen.

::: tip
What is hidden or behind the camera does not stop them. Use Collide with Blocks where that matters.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Kill | off | Whether a particle ends when it touches something. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |
| Thickness | 1 | How thick things are taken to be, in blocks. Particles further behind them pass. |

### Collide with Shape {#vfx-collide-shape}

Keeps particles out of a shape, or inside of it.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Inside | off | Keeps them inside. |
| Kill | off | Whether a particle ends when it touches something. |
| Radius From | Size | How far from its position a particle touches things.<br>**Size**: Half of its size.<br>**Thinnest Side**: Half of its thinnest side. For slabs and leaves that are to lie on the ground.<br>**Nothing**: It is a point.<br>**Input**: Particle Radius. |
| Shape | Sphere | Which shape. Its measures are the inputs below.<br>**Sphere**, **Box**, **Cone**, **Torus**, **Plane**, **Volume** |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Bounce | 0.5 | How much of its speed towards the surface comes back. 0 stops it there, 1 loses nothing. |
| Center | 0, 0, 0 | Where its middle is. |
| Friction | 0.1 | How much of its speed along the surface is lost with each contact. |
| Height |  | The height in blocks. |
| Lifetime Loss | 0 | How much of its lifetime a hit costs, from 0 to 1. Lying there costs nothing. |
| Particle Radius |  | The radius of the particle in blocks. |
| Radius | 1 | The radius in blocks. |
| Size |  | The full size along each axis. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Volume |  | The volume to use. |

### Come to Rest {#vfx-come-to-rest}

Has particles that lie on something and hardly move any more stay exactly where they are.

Goes with collision modules: piles stop creeping. A push or the loss of what it lay on sets a particle moving again.

Resting For counts how many seconds it has not moved.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| After | 0.4 | For how many seconds it has to be that slow. |
| Speed | 0.15 | Slower than this counts as standing still, in blocks per second. |
| Wake Speed | 1.5 | How fast something has to push it to get it going again, in blocks per second. |

### Crawl {#vfx-crawl}

Keeps particles on the surface of blocks and walks them over it: up walls, round edges and down again.

Whatever moves them moves them along the surface. Where there is nothing under them they fall.

The Direction attribute points away from what they are on. Give it to Orient as the up of Forward And Up, with the velocity as forward.

::: tip
It does the falling itself, so leave out Gravity.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Blocks | on | Whether they walk on blocks. |
| Colliders | off | Whether they walk on the colliders of the project. |
| Entities | off | Whether they walk on entities. |
| Fluids | off | Whether they walk on water and lava. |
| Include Owner |  | Whether the entity that plays the effect counts, too. |
| Parts |  | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range |  | How far from the effect entities and rigid bodies are looked for, in blocks. |
| Rigid Bodies | off | Whether they walk on the rigid bodies of MineBox3D. |
| Who |  | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Climbs Walls up to | 4 | The highest wall they go up, in blocks. At a higher one they turn. |
| Falls | 20 | How fast they pick up speed when they fall. |
| Reach of the Grip | 0.2 | How far they reach for the surface before they fall off, in blocks. |
| Radius | 0.05 | How far above the surface their middle is, in blocks. 0 for models that stand on their origin. |

### Kill {#vfx-kill}

Ends the particle when the condition is true.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Only When | off | When it ends. |

### Kill in Blocks {#vfx-kill-blocks}

Ends particles that get into blocks or fluids, or leave a fluid.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| When | In Blocks | When they end.<br>**In Blocks**, **In Fluids**, **In Either**, **Out of Fluids** |

### Kill in Shape {#vfx-kill-shape}

Ends particles that get into a shape, or out of it.

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Outside | off | Ends those outside instead. |
| Shape | Sphere | Which shape. Its measures are the inputs below.<br>**Sphere**, **Box**, **Cone**, **Torus**, **Plane**, **Volume** |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Angles | 0, 0, 0 | How it is turned, in degrees: x tips it forward (pitch), y turns it round (yaw), z tips it sideways (roll). |
| Arc | 360 | How much of the full turn is there, in degrees. |
| Center | 0, 0, 0 | Where its middle is. |
| Height |  | The height in blocks. |
| Radius | 1 | The radius in blocks. |
| Size |  | The full size along each axis. |
| Top Radius |  | The radius at the top. |
| Tube Radius |  | How thick the ring is. |
| Volume |  | The volume to use. |

## Liquids and Sand {#vfx-liquids}

### Carried by Liquid {#vfx-carried-by-liquid}

Lets a simulated liquid take these particles along: foam, leaves, bubbles, dye.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| System |  | The name of the emitter with the liquid. Empty for this one, or else the first that has one. |
| Buoyancy | 0 | How strongly they are pushed up and out of it. With gravity, more than its pull floats, less sinks. |
| Drag | 6 | How quickly they do. |
| Strength | 1 | How much of the liquid's speed they take on. |

### Liquid {#vfx-liquid}

Makes the particles one body of water, sand, snow or jelly that flows, splashes and piles up.

Each particle is a drop. They keep their distance, run around blocks and bodies, and are only simulated inside the box. Draw them with a Liquid Output.

::: tip
Give it Gravity above it, and enough particles: those that come in a second fill what they come through at their speed, with Particles per Cell to a cell.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Outside the Box | End | What becomes of particles that leave the box.<br>**End**: They are gone.<br>**Stay Inside**: The box is closed, like a tank.<br>**Fly On**: They go on as ordinary particles, without the others. |
| Box Turns | Like The Object | How a box in the world turns with the object. What is already in it stays where it is.<br>**Like The Object**: In every way, as an emitter in local space does.<br>**About The Vertical**: About the vertical only, so that what rises keeps its room above. |
| Cohesion | 0 | How much it draws together: into beads for a liquid, into lumps for sand. From 0 to 1. |
| Colour Mixing | 0 | How quickly neighbours take on each other's colour. 0 keeps every particle's own. |
| Ground Grip |  | How firmly it holds on to blocks and bodies. With little of it, heaps slide apart. |
| Blocks in the Way | on | Blocks are in its way. |
| Bodies in the Way | on | Creatures and balls are in its way and take it along. |
| Ground Friction | 0.1 | How much blocks and bodies slow down what runs along them. 0 lets it slide. |
| Limbs in the Way | off | Creatures are in the way with each arm, leg and head as it moves, instead of with one box. |
| Material | Liquid | What the particles are together.<br>**Liquid**: Flows and evens out.<br>**Sand**: Piles up and slides off where it gets too steep.<br>**Snow**: Sticks together, breaks in lumps and can be pressed.<br>**Jelly**: Wobbles and goes back to the shape it was born in. |
| Rigid Bodies in the Way | on | The rigid bodies of MineBox3D are in its way. |
| Particles per Cell | 8 | How many particles fill one cell. Tells how much each one holds. |
| Resolution | 48 | Cells along the longest side of the box. Smaller cells show more detail and need more particles: twice as fine takes eight times as many. |
| Steps per Second | 240 | How often a second it is worked out. Fast or stiff matter needs more, slow matter gets by with less and costs less. |
| Box Center | 0, 2, 0 | Where the middle of the box is, seen from the object. A variable can move it while the effect plays. |
| Box Size | 6, 5, 6 | The size of the box it is simulated in, in blocks. When a variable changes it, there are more cells or fewer, each as large as before. |
| Firmness |  | How hard it is to press and to break, from 0 to 1. |
| Angle of Repose |  | The steepest slope it can lie on, in degrees. |
| Stiffness |  | How strongly it goes back to its shape, from 0 to 1. |
| Viscosity | 0 | How thick it is. 0 is water, around 1 honey. |

### Liquid Foam {#vfx-liquid-foam}

Gives a liquid foam where it is fast and stirred up.

It is kept in the Foam attribute, travels with the particles and goes away by itself. The Liquid Output draws it.

::: tip
Without a Liquid module, only the speed counts.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Amount | 1 | How quickly it comes. 0 for none. |
| Foam Life | 1.5 | After how many seconds most of it is gone. |
| Patch Size | 0.6 | The size of the patches it comes in. 0 for an even coat. |
| Speed | 2 | Around which speed it begins, in blocks per second. |
| Stirring | 6 | How much neighbours have to move against each other for it. Lower gives more foam. |

## Grid {#vfx-grid}

### Add to Grid {#vfx-add-to-grid}

Leaves a value for the grid of another emitter, at the place of the particle.

The cells have it from their next step on.

::: tip
Many particles can add to the same cell. Values are kept to about a millionth, up to some thousands for each particle.
:::

**Goes into**: Initialize, Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Velocity | Which attribute of the cells. Custom takes one of your own by its name.<br>**Size**, **Color**, **Position**, **Custom** |
| Beyond the Border | Nothing | What becomes of particles outside of the grid.<br>**Nothing**: They leave nothing.<br>**Edge**: The cells at the border get it.<br>**Repeat**: It comes in on the other side. |
| Between Cells | Smooth | Which cells get it.<br>**Smooth**: It is shared out among the cells around the particle.<br>**Nearest**: The one cell the particle is in gets all of it. |
| Mode | Add | What the cells do with it.<br>**Add**: It is added to what they have.<br>**Average**: They take the weighted average of what all particles there leave. |
| Name | Value | The name of the custom attribute. |
| Per Second | on | Leaves the value over one second instead of once in each step, so that it does not depend on the frame rate. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| System |  | The name of the emitter with the grid. |
| Type | Float | The type of the custom attribute. |
| Position | 0, 0, 0 | Where it leaves it. The position of the particle without a wire. |
| Value | 1, 1, 1 | What it leaves. |
| Weight | 1 | How much this particle counts. |

### Flow Along {#vfx-flow-along}

Carries what the cells have along with their velocity.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Velocity | What is carried. Velocity carries itself.<br>**Size**, **Color**, **Position**, **Custom** |
| Beyond the Border | Edge | What flows in from outside.<br>**Edge**: The same as at the border.<br>**Repeat**: What leaves on the other side.<br>**Nothing**: Nothing. |
| Between Cells | Smooth | How it is read between the cells.<br>**Smooth**: Evenly. Fine details blur over time.<br>**Sharp**: Keeps details for longer, for a little more work. |
| Name | Value | The name of the custom attribute. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Type | Float | The type of the custom attribute. |
| Velocity | 0, 0, 0 | How fast it flows. The velocity of the cell without a wire. |

### Foam {#vfx-foam}

Foam where the water breaks. It floats along and is gone after a while.

How much there is is in the Foam attribute, from 0 to 1. It leaves custom attributes, too: breaks, how much the water breaks right now, and soaked, 1 where Shallow Water is or has just been.

For spray, let another emitter read breaks from this grid and keep the particles born where it is high.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Dries in | 8 | How many seconds the ground stays wet behind the water. |
| Lasts | 3.5 | How many seconds foam lasts. Over deep water it goes sooner. |
| Strength | 1 | How easily it foams. |

### Keep Volume {#vfx-keep-volume}

Makes the velocity of a grid flow like water or air: what comes in on one side has to leave on another.

Put it into a Simulation Stage with 20 or more iterations. More of them reach farther.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Borders | Closed | What is at the border.<br>**Closed**: Walls.<br>**Open**: It can flow in and out.<br>**Repeat**: The other side. |
| Obstacles | off | Whether cells can be solid. |
| Solid |  | The custom attribute, a Bool, that says which cells are. Their velocity is how fast they push. |
| Expansion | 0 | How much a cell swells: by this many times its own volume in a second. Blasts and burning gas do. |

### Shallow Water {#vfx-shallow-water}

Water that runs downhill over uneven ground, fills hollows and rolls over the shore.

Put it into a Simulation Stage. Two iterations are one step, so 8 to 16 are enough for most water.

It works with custom attributes: ground and level are the heights of the ground and of the water, depth is how deep the water is. Add to or take from depth to pour or drain. All are in blocks.

The velocity says how fast the water runs. Change it before this module, with Stir or a force, and the water is pushed.

::: tip
The velocity says how fast the water runs.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Borders | Closed | What is at the border.<br>**Closed**: Walls.<br>**Open**: The water runs off. |
| Ground | Blocks | Where the ground comes from.<br>**Blocks**: The blocks of the world. It follows when they change.<br>**Attribute**: The custom attribute ground, which you set. |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Look Up | 2 | How far above the cells it starts to look for ground, in blocks. |
| Look Down | 8 | How far below the cells it looks for ground, in blocks. |
| Damping | 0.2 | How quickly it comes to rest. |
| Gravity | 9.8 | How strongly water is drawn down. More of it makes faster waves. |
| Level | 0 | How high the water stands at the start. Ground above it is dry. |
| Seepage | 0 | How much of a thin film of water sinks into the ground in a second, in blocks. Keeps puddles from staying on the shore. |

### Spread {#vfx-spread}

Evens out what cells next to each other have: heat, scent, colour.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Attribute | Velocity | Which attribute of the cells. Custom takes one of your own by its name.<br>**Size**, **Color**, **Position**, **Custom** |
| Beyond the Border | Edge | What is beyond the border.<br>**Edge**: The same as at the border, so that nothing gets lost.<br>**Repeat**: The other side.<br>**Nothing**: Nothing, so that it seeps away. |
| Name | Value | The name of the custom attribute. |
| Type | Float | The type of the custom attribute. |
| Rate | 2 | How fast it evens out. |

### Stir {#vfx-stir}

Whatever moves through the grid takes the water or the air of its cells along.

It changes the velocity of the cells. Shallow Water then piles up in front and runs around it, and Waves spread from it.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Include Owner | off | Whether the entity that plays the effect counts, too. |
| Parts | Whole Body | Which part of the creatures counts.<br>**Whole Body**: One box around all of it, as in the game.<br>**Every Limb**: A box for each arm, leg and other part of its model, that moves and turns as it is drawn. A creature whose model is not made of boxes stays whole.<br>**Head**: Only its head.<br>**Hands**: Its arms and hands, or its front legs.<br>**Feet**: Its legs and feet.<br>**Hands and Feet**: Both, in the order right hand, left hand, right foot, left foot. |
| Range | 16 | How far from the effect entities and rigid bodies are looked for, in blocks. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Stirred by | Entities | What stirs.<br>**Entities**: Players, mobs and things around the effect.<br>**Colliders**: The collider objects of the effect.<br>**Rigid Bodies**: The rigid bodies of MineBox3D around the effect.<br>**A Point**: A ball at a position of your own. |
| Also When Still | on | Whether something that stands still holds up what flows against it. Off, only what moves counts. |
| Who | All | Which entities count.<br>**All**, **Living**, **Mobs**, **Players** |
| Carries Along | 1 | How much of its velocity they get. 1 for all of it, 0 to only slow them down. |
| Position |  | The middle of the ball. |
| Radius |  | The radius of the ball, in blocks. |
| Softness | 0.2 | How wide the edge of what stirs is, in blocks. It is never narrower than a cell. |
| Strength | 14 | How quickly the cells take on the velocity of what is in them. |
| Velocity |  | How fast the ball moves. It pushes that way. |
| Waves | 1 | How strong the waves are it makes, for Waves. |

### Swell {#vfx-swell}

Sends waves into the water from one side of the grid.

Works with Waves and with Shallow Water. They run up the shore and break by themselves.

::: tip
Behind the zone the water itself carries them on, in Shallow Water faster where it is deep. High waves over little depth break early.
:::

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Space | Local | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Direction | 1, 0, 0 | Where the waves run to. They come in at the opposite side. |
| Height | 0.5 | From trough to crest, in blocks. |
| Irregularity | 0.5 | How much waves differ in height, time and along the crest. 0 for all the same. |
| Length | 12 | From crest to crest, in blocks. |
| Level | 0 | Where the water would stand without waves. |
| Period | 4 | How many seconds pass from one wave to the next. |
| Zone | 2.5 | How wide the strip at the border is that makes the waves, in blocks. |

### Swirl {#vfx-swirl}

Strengthens the small eddies in the flow of a grid.

Belongs after Flow Along, which blurs them.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Beyond the Border | Edge | What is beyond the border.<br>**Edge**: The same flow as at the border.<br>**Repeat**: The other side.<br>**Nothing**: Everything stands still there. |
| Strength | 2 | How strongly. |

### Waves {#vfx-waves}

Lets waves run over the grid.

They are in the custom attributes height, in blocks, and rise, how fast it changes. Add to either to make a wave.

**Goes into**: Update, Simulation Stage

| Setting | Default | What it does |
| --- | --- | --- |
| Borders | Reflect | What waves do at the border.<br>**Reflect**: They come back.<br>**Fade Out**: They run out, as if the water went on.<br>**Repeat**: They come in on the other side. |
| Damping | 0.5 | How quickly they die down. |
| Speed | 2 | How fast they run, in blocks a second. |

## VFX Blocks {#vfx-block}

### Custom Code {#vfx-custom}

Changes particles with GLSL of your own.

Outputs are named after the attributes they change. Attributes can also be read in the code by their name.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Space | As Simulated | What the positions, directions and rotations in the code are relative to. Its inputs are given as they are.<br>**As Simulated**: The space of the emitter, without a detour. In World, positions count from near the effect, not from the world's origin.<br>**Local**<br>**World** |
| Code |  | Its inputs, the attributes it changes, and the code. |
| Strength | 0 | An input of the example code. |

## Output {#vfx-output}

### Black Hole Look {#vfx-black-hole-look}

Turns each particle into a black hole with a disk of clouds around it. The world behind it bends.

The particle's size is how far it reaches: nothing bends beyond that. An output that still has its first look gets a cube with the material black_hole along with this module.

Everything but Horizon is measured in horizons, so the whole thing grows with the particle.

::: tip
It can only show what is on the screen: what lies behind the camera or outside the picture is made up from the edge.
:::

::: tip
Effects are only bent if their output has Composite Mode set to Vanilla.
:::

**Goes into**: Mesh Output

| Setting | Default | What it does |
| --- | --- | --- |
| Bending | 1 | How strongly light is bent. 1 is what a real one does, 0 leaves only the disk. |
| Brightness | 1 | How bright the disk is. |
| Density | 1 | How much the clouds hide. 0 for no disk. |
| Disk Begins | 3.6 | Where the disk begins, in horizons from the middle. |
| Disk Ends | 15 | Where the disk ends, in horizons from the middle. Beyond half the particle's size it is cut off. |
| Horizon | 0.032 | How large the black ball is, as a share of the particle's size. |
| Inner Color |  | The colour of the disk at its inner edge. |
| Middle Color |  | The colour between them. Cannot be brighter than white. |
| Outer Color |  | The colour of the disk further out. |
| Ring | 1 | How bright the thin ring of light around the black ball is. |
| Speed | 1 | How fast the disk turns. Below 0 it turns the other way. |
| Thickness | 0.8 | How high the clouds rise above the disk, in horizons. |

### Camera Fade {#vfx-camera-fade}

Fades out particles that are too close to the camera or too far away.

**Goes into**: Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Far Full | 0 | Up to here they show fully. |
| Far Gone | 0 | Beyond this they are gone. 0 for no limit. |
| Near Full | 1 | From here on they show fully. |
| Near Gone | 0.25 | Closer than this they are gone, in blocks. |

### Camera Offset {#vfx-camera-offset}

Draws particles a bit closer to the camera, so they do not cut into things.

**Goes into**: Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Offset | 0.25 | How much closer, in blocks. |

### Flipbook {#vfx-flipbook}

Plays a sheet of pictures.

The sheet is the one of the material, if it has its own. Otherwise say here how many pictures are side by side and below each other.

::: tip
One picture fades into the next with Blend Frames, a setting of the material.
:::

**Goes into**: Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| By | Life | What moves it on.<br>**Life**: It takes the whole life of the particle, and ends with the last picture.<br>**Time**: So many frames each second, again and again. |
| Columns | 0 | Pictures side by side. 0 to go by the material or the output. |
| One for Each |  | What gets a value of its own: every particle, or every strip with all of its particles together.<br>**Particle**: Every particle.<br>**Strip**: All particles with the same Strip Index share one. |
| Random Start | off | Each particle begins with another frame. |
| Rows | 0 | Pictures below each other. 0 to go by the material or the output. |
| Cycles | 1 | How often it plays through in a lifetime. |
| Frames | 0 | Plays only the first so many. 0 for all of the sheet. |
| Frames per Second |  | Frames per second. |

### Screen Size {#vfx-screen-size}

Sets the size of particles in pixels.

**Goes into**: Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Mode | Exact | What Pixels means.<br>**Exact**: Always that size.<br>**At Least**: Never smaller. Grown ones fade by as much, which ends flickering far away.<br>**At Most**: Never larger. |
| Pixels | 4 | The size on the screen. |

### Shade {#vfx-shade}

Darkens particles by which way they face.

For flat particles on a surface, which have no shading of their own. Lit like creatures, texels of a creature look like the creature.

**Goes into**: Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Faces | Front | Which way they face.<br>**Front**: Their front.<br>**Direction**: The Direction attribute, which the modules for positions leave the surface's normal in. |
| Lit Like | Like Creatures | Where the light comes from.<br>**Like Creatures**: As the game lights creatures.<br>**Blocks**: As the game darkens the sides of blocks.<br>**One Light**: From Light. |
| Space |  | What the positions and directions of this node are relative to.<br>**Local**: The object that plays the effect.<br>**World**: The world. |
| Ambient |  | How bright the side away from it is. |
| Light |  | Where the light is, as a direction. |
| Strength | 1 | 0 leaves them as they are, 1 shades them fully. |

### Show {#vfx-show}

Has this output draw only some of the particles.

Two outputs can share the particles this way: the pieces that still hold as flat texels, the loose ones as petals.

**Goes into**: Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output

| Setting | Default | What it does |
| --- | --- | --- |
| Which | Condition | Which ones.<br>**Condition**: Those for which Condition is true.<br>**Held**: Those Stay On still holds.<br>**Released**: Those it has let go of. |
| Condition | on | Whether the particle is drawn. |

### Water Look {#vfx-water-look}

Turns the sheet of a Surface Output into water: clear at the shore, darker where it is deep, with ripples, light on the ground and foam.

It uses whatever the emitter has: Waves or Shallow Water for the height, Foam for the foam. An output that still has its first look gets the material water along with this module.

::: tip
Colour, bending and shine of the reflection are in the material.
:::

**Goes into**: Surface Output

| Setting | Default | What it does |
| --- | --- | --- |
| Clarity | 1.33 | How far one sees into the water, in blocks. |
| Deep Color |  | The colour of deep water. |
| Depth | 1 | How deep the water is where nothing in the emitter says so, in blocks. |
| Foam Size | 0.4 | How large the bubbles of the foam are, in blocks. 0 for no foam. |
| Light Net | 1 | How bright the net of light on the ground is. 0 for none. |
| Soft Rim | 1 | How wide the strip is in which the water fades out at the border of the grid, in blocks. |
| Ripples | 1 | How strong the small ripples are the grid is too coarse for. 0 for none. |
| Shallow Color |  | What shallow water does to the colours behind it. |

### Wet Ground {#vfx-wet-ground}

Darkens the ground the water has just run off from.

Give it a Surface Output of its own, drawn before that of the water. The emitter needs Shallow Water and Foam, which says how long the ground stays wet.

**Goes into**: Surface Output

| Setting | Default | What it does |
| --- | --- | --- |
| Color |  | The colour that lies over the ground. Its opacity says how much. |
| Lift | 0.012 | How far above the ground it is drawn, in blocks. Keeps it from flickering. |

## Module Group {#vfx-group}

### Module Group {#vfx-group-use}

Runs the modules of a group here, with values of its own.

**Goes into**: Spawn, Initialize, Update, Simulation Stage, Quad Output, Mesh Output, Ribbon Output, Light Output, Surface Output, Smoke Output, Liquid Output
