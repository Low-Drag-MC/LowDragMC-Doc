# Physics Nodes: Anim Dynamics and Rigid Body

Two skeletal controls simulate bones instead of solving them: the bones swing, lag and settle behind the animation. They sit in the Anim Graph like any other control (**Add Node › Pose › Skeletal Controls**), so they can be faded, ordered against the rest of the pose, and reached by some states of a machine and not others.

| | **Anim Dynamics** | **Rigid Body** |
| --- | --- | --- |
| Simulates | One chain of bones (or one bone) | The bodies of a **Physics Asset** |
| Set up | Entirely on the node: bodies, limits, forces | In the Physics Asset; the node says how it runs |
| Meets | Its own limit spheres and planes | The asset's bodies, and optionally blocks and entities |
| Use it for | A braid, a tail, a pouch, an earring | Hair and cloth made of several bodies, loose parts, a whole ragdoll |
| Shared settings | **Alpha** and **Performance**, see [Shared Settings](./skeletal-controls.md#shared-settings) | **Alpha** and **Performance**, see [Shared Settings](./skeletal-controls.md#shared-settings) |

## Anim Dynamics

Runs a small physics simulation on a chain of bones: the chain follows the body and swings behind it. Wire it between whatever makes the body's pose and the **Output Pose**.

Every length on this node is in blocks, whatever units the model was exported in.

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | The pose the chain hangs off |
| **Alpha** | Number | 1 | How much of the simulated result to use, 0 to 1. By **Alpha Input Type** it is an **Enabled** switch instead, or no pin at all |
| **Pose** (out) | Pose | | |

Anim Dynamics has the **Alpha** and **Performance** categories every skeletal control has: **Alpha Input Type** picks what drives its strength (a number, a switch with a fade, or a curve), and **LOD Threshold** stops it past a screen-size bracket (-1, the default, runs it at every one). See [Shared Settings](./skeletal-controls.md#shared-settings).

The two bones are at the top of the Inspector when the node is selected; the node's title names the first: `Anim Dynamics: tail_01` on a model with a tail.

| Setting | Default | What it does |
| --- | --- | --- |
| **Bound Bone** | Empty | The top of the chain, and the first bone simulated. It stays where the animation puts it and is free to turn; everything below hangs off it |
| **Chain End** | Empty | The bottom of the chain. Empty follows the rig down to the last bone under the bound bone, which is what a braid or a tail usually wants |

The rest is in eight categories. The ones rarely opened start closed.

```mermaid
flowchart LR
    A["Setup"] --> B["Body Definitions"]
    B --> C["Physics Parameters"]
    C --> D["Sim Space Settings"]
    D --> E["Spherical Limits"]
    E --> F["Planar Limits"]
    F --> G["Forces"]
    G --> H["Advanced"]
```

### Setup

Which bones swing, and whose space they are simulated in.

| Setting | Default | What it does |
| --- | --- | --- |
| **Chain** | On | Simulate every bone from **Bound Bone** down to **Chain End**. Off, only the bound bone, as one body: a pouch, a bell, an earring |
| **Simulation Space** | Component | The space the chain is simulated in, see below |
| **Relative Space Bone** | Empty | The bone whose space is used, when **Simulation Space** is **Bone Relative** |

| Simulation Space | The chain is simulated in | Feels the body's travel and turning |
| --- | --- | --- |
| **Component** | The rig's own space | Injected as forces, by the Physics Parameters and Sim Space Settings |
| **Actor** | The prefab's space | The same, and the rig's own offset inside the prefab too |
| **World** | The level's space | Nothing injected: only the nailed top drags the chain along |
| **Root Relative** / **Bone Relative** | A bone's space | Rides with that bone; feels it turn only through **Sim Space Angular Alpha** |

### Body Definitions

One body per bone of the chain. The list keeps itself to the chain: name a **Bound Bone** and a **Chain End** and every bone between gets a row, copied from the first, titled by its bone. Rows cannot be added, removed or reordered by hand. Open a row to say how far that bone may bend and how thick it is.

| Row setting | Default | What it does |
| --- | --- | --- |
| **Constraint Setup** › **Angular Constraint Type** | Cone | How far the bone may turn from where the animation has it: a **Cone** of one half-angle in every direction, or an **Angular** range with limits per axis ("sideways yes, up and down a little, spin never") |
| **Constraint Setup** › **Cone Angle** | 30 | (Cone) How far, in degrees. Small is stiff: at 0 the chain barely moves. 30 is a good braid; 60 a loose tail. It is a wall, not a spring: on its own the chain sags until it hits this and stays there |
| **Constraint Setup** › **Twist Axis** | X Axis | (Angular) Which of the bone's own axes runs along it: turning about it is twist, about the other two is swing |
| **Constraint Setup** › **Angular Limits Min** / **Max** | 0, 0, 0 / 0, 0, 0 | (Angular) The range about each of the bone's axes, degrees. Equal min and max lock that axis; twist is always driven back to zero |
| **Constraint Setup** › **Linear X** / **Y** / **Z Limit Type** | Limited | Whether the joint may slide along that axis. **Limited** holds it within the axes' min and max (a range of 0 is a plain ball joint); **Free** lets it go, and needs a **Linear Spring Constant** to come back |
| **Constraint Setup** › **Linear Axes Min** / **Max** | 0, 0, 0 / 0, 0, 0 | How far a Limited axis may slide from the joint |
| **Collision** › **Collision Type** | Custom Sphere | How big the body is against a limit sphere or plane: **Center of Mass** (no size), **Custom Sphere** (the radius below), **Inner Sphere** (the largest ball in the box), **Outer Sphere** (the smallest ball round it) |
| **Collision** › **Sphere Collision Radius** | 0.06 | The body's radius against limits, and, for a box left to fit its bone, half the box's thickness. Thicker resists twisting more and stands further off a limit |
| **Box Extents** | 0, 0, 0 | The full widths of the box the body's inertia comes from, in the bone's own axes. All three 0 fits the box to the bone: as long as the bone, as thick as the radius |
| **Local Joint Offset** | 0, 0, 0 | Where the body's centre sits from its joint, in the bone's own axes. 0 hangs it half a bone along the bone |

::: warning How long each body is
A fitted box (and the default **Local Joint Offset**) needs a length along the bone. Each body takes it from the next bone of the chain; the last body from its bone's first child, even one below **Chain End**. A bone with nothing under it borrows the length and direction of the body above it, and a single such bone (a bound bone with no children) falls back to its own +Y. A borrowed or fallen-back length is at least twice the **Sphere Collision Radius**. Give such a bone **Box Extents** and a **Local Joint Offset** of its own.
:::

### Physics Parameters

What the chain feels.

| Setting | Default | What it does |
| --- | --- | --- |
| **Gravity Scale** | 1 | How much of the world's gravity the chain feels. 0 is weightless; negative floats it upwards |
| **Use Gravity Override** | Off | Use **Gravity Override** instead of the world's gravity: a chain that falls sideways |
| **Gravity Override** | 0, 0, 0 | The gravity to use, blocks per second squared, still scaled by **Gravity Scale**. The world's own is 0, −32, 0 |
| **Gravity Override In Sim Space** | Off | Read the override in the simulation's axes: a "down" that turns with the character |
| **Angular Spring Constant** | 0 | How hard each bone is pulled back to where the animation has it; on whenever above 0. At 0 gravity always wins and the chain hangs at the cone limit. Raise it until the chain follows the animation as closely as you want, then back off until it swings again |
| **Linear Spring Constant** | 0 | How hard each body is pulled back to where the animation has it. Needed by a joint with a **Free** linear limit; a ball joint does not need it |
| **Component Linear Acc Scale** | 1 | How much of the body's acceleration throws the chain: start running and the tail is left behind, stop and it swings forward |
| **Component Linear Vel Scale** | 0 | How much of the body's speed pushes the chain back. At a steady run there is no acceleration, so this is what makes a tail stream out behind a runner |
| **Component Applied Linear Acc Clamp** | 200 | A ceiling on what the two above may inject between them, blocks per second squared. Keep it: a teleport is one frame of enormous speed |

### Sim Space Settings

How much of the body's turning reaches the chain. Off by default: the chain turns with the body as if part of it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Sim Space Angular Alpha** | 0 | How much of the body's turning throws the chain. Turned up, a spin on the spot swings the chain out |
| **External Angular Velocity** | 0, 0, 0 | A constant spin of the simulation's space, radians per second about world axes. Felt only through **Sim Space Angular Alpha** |
| **Max Angular Velocity** | 40 | A ceiling on the turn rate the chain is told about, radians per second |
| **Max Angular Acceleration** | 400 | A ceiling on how fast that rate may change, radians per second squared |

::: warning Mouse flicks
A mouse flick turns a Minecraft body tens of degrees in one tick (about thirty radians per second), and the fling grows with the square of that. Keep **Sim Space Angular Alpha** low on anything a player steers.
:::

### Spherical Limits

Balls the chain is kept out of, or held inside. **+** adds a row.

| Row setting | Default | What it does |
| --- | --- | --- |
| **Bone** | Empty | The bone the ball rides on. Empty: the rig's origin |
| **Offset** | 0, 0, 0 | Where the ball sits, in that bone's own space |
| **Radius** | 0.25 | How big the ball is. The chain is kept this far from its centre, plus its own radius |
| **Inner** | Off | Hold the chain inside the ball, like a leash: a chain that may swing, but not further than this from its anchor |

### Planar Limits

Planes the chain is kept on one side of: a floor for a tail, a back for a ponytail. **+** adds a row.

| Row setting | Default | What it does |
| --- | --- | --- |
| **Bone** | Empty | The bone the plane rides on. Empty: the rig's origin |
| **Offset** | 0, 0, 0 | A point on the plane, in that bone's own space |
| **Normal** | 0, 1, 0 | Which way the plane faces, in that bone's space. The chain is kept on this side |

### Forces

| Setting | Default | What it does |
| --- | --- | --- |
| **External Force** | 0, 0, 0 | A constant push on every link, in world space, blocks per second squared: a steady wind or a current. There is no wind in the world to read, so this is how you get one |

### Advanced

The settings rarely changed.

| Setting | Default | What it does |
| --- | --- | --- |
| **Linear Damping** | 0.7 | How much travel the chain loses per second. Raise it when the chain looks floaty and slow to settle; lower it for something light like hair |
| **Angular Damping** | 0.7 | The same for spin. Raise it when links wobble about their own length instead of swinging as a chain |
| **Angular Bias Override** | 0.3 | How hard a limit pulls a body back once past it, per solver step. Higher snaps back harder and can jitter; lower lets the chain sink past its cone first |
| **Num Solver Iterations Pre Update** | 4 | How hard the solver works before moving the bodies. More is stiffer and costs more |
| **Num Solver Iterations Post Update** | 1 | Passes after moving them, which stop contacts jittering. 1 is usually enough |
| **Substep Rate** | 60 | How often the simulation steps per second, whatever the frame rate. Fixed on purpose: a chain that settled differently on a faster machine would never be noticed |
| **Reset Distance** | 4 | How far the chain may get from where the animation has it before it is snapped back: teleports, mounting, model swaps |
| **Do Update** | On | Whether the simulation steps at all. Off freezes the chain where it is |
| **Do Eval** | On | Whether the node writes anything. Off passes the animation through untouched, like Alpha 0, but from the asset instead of a pin |

::: tip A chain that explodes
A spring on a short bone is far stiffer than the same spring on a long one: inertia goes with the square of the length. A chain that blows up usually needs a smaller step (a higher **Substep Rate**), not a softer spring.
:::

### Tuning a Chain

1. Start with **Cone Angle**: how far the chain may hang from the animation.
2. Add **Angular Spring Constant** until it follows the animation as much as you want.
3. Settle it with **Linear Damping** and **Angular Damping**.
4. For a chain streaming behind a runner, raise **Component Linear Vel Scale**.
5. Keep it out of the body with a row in **Spherical Limits** or **Planar Limits** on the bone it would pass through.

## Rigid Body

Simulates a Physics Asset's bodies on the pose. The bodies set to **Simulated** swing; the rest follow the animation; only the simulated bones are written back. With no asset of its own it simulates the one on the Animation Blueprint component (its **Physics Asset** row).

| Pin | Type | Unwired | What |
| --- | --- | --- | --- |
| **Source** | Pose | | |
| **External Force** | Vector | 0, 0, 0 | A force on every simulated body, in the world. A pin from the start |
| **Alpha** | Number | 1 | See [Alpha](./skeletal-controls.md#alpha) |
| **Pose** (out) | Pose | | |

Can also be pins: **Override Physics Asset**, **World Gravity**, **Component Linear Acc Scale**, **Component Linear Vel Scale**, every **Sim Space Settings** row, **Transfer Bone Velocities**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Override Physics Asset** | None | The Physics Asset to simulate. None uses the component's (below) |

### Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Default To Skeletal Mesh Physics Asset** | On | With no **Override Physics Asset**, simulate the **Physics Asset** set on the Animation Blueprint component. In the physics asset editor's preview, the asset being edited |
| **Use Default As Simulated** | Off | Bodies whose **Physics Type** is **Default** simulate too. Off, they follow the animation and only **Simulated** bodies swing |
| **Override World Gravity** | Off | Use **World Gravity** instead of the world's |
| **World Gravity** | 0, 0, 0 | The gravity used while the override is on, blocks per second squared, in the world. Minecraft's is 0, −32, 0 |
| **External Force** | 0, 0, 0 | A force on every simulated body, in the world: a gust, a pull. A heavier body moves less |
| **Component Linear Acc Scale** | 0, 0, 0 | How much of the character's change of speed the bodies feel, per axis. An older way to do what Sim Space Settings do: do not use both. Not in World Space |
| **Component Linear Vel Scale** | 0, 0, 0 | How much of the character's speed drags the bodies back, per axis. The older way, as above |
| **Component Applied Linear Acc Clamp** | 100, 100, 100 | The most the two above may add, per axis. Zero on every axis is no limit |
| **Sim Space Settings** | Closed group | See below |
| **Base Bone** | Empty (the root) | The bone **Base Bone Space** moves with |
| **Simulation Space** | Component Space | **Component Space** moves with the character: its walking and turning reach the bodies only through the Sim Space Settings. **World Space** stays in the world: the bodies trail behind as the character moves, which is what makes hair and cloth swing. **Base Bone Space** moves with **Base Bone** |
| **Transfer Bone Velocities** | Off | When the simulation starts or starts again, the bodies take the speed the animation had them at, so going over to physics does not jerk |
| **Freeze Incoming Pose On Start** | Off | Once it runs, hold the incoming pose still: the bones without a body stop animating and physics takes over, as a ragdoll's does |
| **Clamp Linear Translation Limit To Ref Pose** | Off | A body locked in place to the one above is pulled back once it is about a tenth further away than it started |
| **World Space Minimum Scale** | 0.01 | In World Space, a character scaled smaller than this simulates nothing |
| **Evaluation Reset Time** | 0.01 | Seconds without being evaluated (off screen, a state not entered) after which the bodies start again from the animation. 0 is never |
| **Simulation Timing** | Default | **Synchronous** steps where the pose is worked out, the result in the same frame. **Deferred** steps alongside and shows the result a frame later, so the frame does not wait. **Default** is Synchronous |

### Sim Space Settings

How much of the simulation space's own movement the bodies feel. Off by default (**World Alpha** 0): in Component Space the bodies then move with the character as if bolted to it, and swing only from the animation.

| Setting | Default | What it does |
| --- | --- | --- |
| **World Alpha** | 0 | How much of the space's movement reaches the bodies, 0 to 1. 0 switches every row below off |
| **Velocity Scale Y** | 1 | How much of the up and down movement (jumps, falls, crouches) is passed on |
| **Damping Alpha** | 1 | How much each body's own damping drags it against the space's speed, so a body at rest in the space trails as one at rest in the world would |
| **Max Linear Velocity** | 100 | The fastest the space is taken to move, blocks per second |
| **Max Angular Velocity** | 10000 | The fastest it is taken to turn, radians per second |
| **Max Linear Acceleration** | 100 | The sharpest change of speed passed on, blocks per second squared |
| **Max Angular Acceleration** | 10000 | The sharpest change of turning passed on, radians per second squared |
| **External Linear Drag** | 0, 0, 0 | Air resistance on each body's whole speed, per axis: as if the space pushed through still air |
| **External Linear Velocity** | 0, 0, 0 | A speed the space acts as if it had, in the world: a steady wind. Works in World Space too |
| **External Angular Velocity** | 0, 0, 0 | A turning the space acts as if it had, radians per second |

### Collision Settings

What the bodies meet besides each other. Which kinds of thing each body meets is ticked on the body, in the Physics Asset.

| Setting | Default | What it does |
| --- | --- | --- |
| **Enable World Geometry** | Off | Gather the world round the character into the simulation (blocks, rigid bodies, other entities) so the bodies are pushed by it. Off saves the gathering |
| **Cached Bounds Scale** | 1.2 | How far past the bodies the world is gathered, as a multiple of their size, so it is not gathered again every frame. 1 to 2 |
| **Force Disable Collision Between Constraint Bodies** | Off | No two bodies a joint connects collide, whatever the joint says. In this node only: the asset is left as it is |
| **Allow CCD** | Off | Bodies set to continuous collision in the asset get it here. It costs, and hair seldom moves fast enough to need it |

::: warning
- In **Component Space** with **World Alpha** 0 the bodies ride along with the character: walking does not swing them. For trailing hair or cloth, use **World Space**, or raise **World Alpha**.
- Without **Enable World Geometry**, the bodies pass through blocks.
- **Deferred** is cheaper for the frame, and always a frame behind.
:::

### Using Rigid Body, Step by Step

1. Give the rig a **Physics Asset** whose bodies that should swing are set to **Simulated** (Physics Assets are covered in the Physics chapter), and put it on the **Animation Blueprint** component's **Physics Asset** row, or on the node's **Override Physics Asset**.
2. In the Anim Graph, after the Slot, add **Rigid Body** and wire it towards **Output Pose**.
3. For hair or cloth that trails as the character moves: **Simulation Space** **World Space**, or keep **Component Space** and raise **Sim Space Settings** › **World Alpha**.
4. Only where the bodies must rest on blocks or be pushed by entities: **Enable World Geometry** on.
5. In the preview, turn on **Gizmos** → **Rigid Body**: simulated bodies are drawn orange, those following the animation blue. In the game, the debugger's **Rigid bodies** line says how many bodies simulate and what a frame of them costs.

<!-- check: link the Physics chapter's physics asset page once it exists -->
<!-- media: video, rigid-body-steps, a rig with a Physics Asset whose hair or cloth bodies are Simulated: Rigid Body added after the Slot, Gizmos → Rigid Body on, Simulation Space switched from Component Space to World Space while the preview walks: the orange bodies start to trail -->


## Where They Run and When They Start Over

| | **Anim Dynamics** | **Rigid Body** |
| --- | --- | --- |
| Runs | Where the pose is worked out: each player's game, and the editor's preview | The same: each player's game, and the editor's preview. Never on the server |
| Switched off by | **Alpha** 0 and **LOD Threshold**, **Do Update** off (frozen), **Do Eval** off (passes the pose through) | **Alpha** 0 and **LOD Threshold**; the component's **Disable Rigid Body Anim Node**; each player's own `rigidBodyNodes = false` in `config/es-client.toml` |
| Starts over | When its branch starts again (its state entered, a blend's **Reset Child On Activation**), and when the chain gets further than **Reset Distance** from where the animation has it | Carried along with the body when it moves more than 8 blocks in one tick, or its movement reports a teleport. Starts again when its physics asset changes, after **Evaluation Reset Time** without being evaluated, and on a script's **Reset Anim Instance Dynamics** |

See [The Component](../component.md#the-rig) for **Disable Rigid Body Anim Node** and [Debugging and Performance](../debugging-and-performance.md#per-node-costs) for what each costs.

## Gizmos

Both nodes draw in the Animation Blueprint editor's preview, under the **Gizmos** menu's **Anim Dynamics** and **Rigid Body** rows. Each draws only the node selected in the graph, unless **Show All** is ticked.

| Gizmo | Draws |
| --- | --- |
| **Anim Dynamics** | Each body as its own box where the simulation has it, with a line to the joint it hangs from; the limit spheres and planes in faint red. Where nothing simulates (the prefab editor), the bodies as authored, in teal |
| **Rigid Body** | The bodies where the simulation has them: simulated ones orange, ones following the animation blue; each joint as yellow lines from its two bodies |

The chain is drawn where the simulation put it, not where the animation did: the difference is the effect.

