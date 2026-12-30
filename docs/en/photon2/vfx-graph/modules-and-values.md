# Modules and Values

## The Order of Things

An emitter is made of stages, and the modules of a stage run from top to bottom.

| Stage | Runs | Used for |
| --- | --- | --- |
| **Spawn** | Once per step for the whole emitter | How many particles are born in this step |
| **Event** | When an event of its name arrives | Takes the place of Spawn; set off by code or a signal |
| **Initialize** | Once for each new particle | Position, velocity, lifetime, size and colour at birth |
| **Update** | In every step for each living particle | Forces, collisions, kills, triggers |
| **Simulation Stage** | After Update, over as many rounds as you like | Particles that affect each other, spreading and flow in grids |
| **Output** | In every frame for each particle | Drawing. It changes the picture only, never the particle. |

At its end, Update moves particles by their velocity, turns them by their angular velocity, makes them older and removes those past their lifetime. Each of these can be switched off in the settings of the stage. Without an Update stage they still happen.

::: tip Order matters
A force below *Collide with Blocks* takes part in collisions only from the next step on. To work with the velocity after a collision, put the module below it.
:::

::: tip Put changes of looks into the output
Modules that only change the look, such as shrinking over life, are cheapest in the output: they take no memory and are worked out while drawing. Put them into Update when another module has to read the result.
:::

## Particle Attributes

What a particle carries is called an **attribute**: position, velocity, age, lifetime, color, alpha, size, angle and so on. Modules read and write them. An attribute that no module uses takes no memory.

**Set Attribute** changes any of them. The common ones have modules of their own: Set Color, Set Size, Set Lifetime… Their **Composition** says how the new value meets the old one:

| Composition | Result |
| --- | --- |
| Overwrite | The new value |
| Add | The old value plus the new one |
| Multiply | The old value times the new one |
| Blend | Closer to the new value, by the share in **Blend** |

### Custom Attributes

To have particles remember something else, choose **Custom** as the attribute of **Set Attribute**, and give it a name and a type. Read it with **Get Attribute**, or pick it as a value source under **Particle Attribute**. For example, store a random `heat` in Initialize, lower it slowly in Update, and let it decide the colour in the output.

## Where Values Come From {#sources}

The circle at the right end of every input decides where its value comes from.

| Source | What you get |
| --- | --- |
| **Fixed Value** | The same for all particles |
| **Random per Particle** | Something between two values, once for each particle and for all its life |
| **Curve / Gradient over Life** | Changes from birth to death along a curve or a colour bar |
| **Over the Effect's Time** | Curves, gradients, in and out with the effect, flicker, wave, on and off, beat |
| **Particle Attribute** | One of the particle's own attributes |
| **Each Number by Itself** | Every number of a vector gets a source of its own |
| **Exposed Variable** | A value that whoever uses the graph can change |
| **Already Computed** | A result from elsewhere in the graph, used in several places |
| **A Function** | A function of the library, see [Functions](#functions) |
| **Other Nodes…** | Any operator, see the [Node Reference](./node-reference.md) |

A few inputs have one value for the whole emitter, such as the look of smoke and liquids. They take only a fixed value or an exposed variable.

The source you choose is nested below the input, and its own inputs have dots again, as deep as you like. Without opening the canvas you can say "the faster, the brighter": color → gradient → at the particle attribute *speed*.

::: tip Changing the source keeps the value
When you go from a fixed value to a random one or a curve, it begins with the value you had. The same goes for the way back.
:::

### Curves and Gradients

Click the picture of a curve or gradient to open its window.

| Action | How |
| --- | --- |
| Add a key | Click anywhere on the curve, or on the colour bar |
| Move keys | Drag them, or use the arrow keys. While dragging, <kbd>Shift</kbd> keeps to one direction and <kbd>Ctrl</kbd> snaps to the scale. |
| Remove a key | Right-click it, or press <kbd>Delete</kbd> |
| Select by frame, select all, see all | Drag on an empty spot, <kbd>Ctrl</kbd>+<kbd>A</kbd>, <kbd>F</kbd> |
| Tangents, common shapes | Right-click an empty spot |
| Type exact numbers | Select keys and fill in the fields below |
| Close | <kbd>Esc</kbd>, or click outside. Your changes are kept. |

### Random Numbers

- They come from the particle's own number and the random seed of the effect. The same seed gives the same result.
- The random numbers of two modules have nothing to do with each other. To use one in two places, make it a shared computation or store it in a custom attribute.
- The **Random** node can also change at a rate, which makes things flicker, and can give a whole strip the same number.

### Functions {#functions}

When you need a computation in several places, turn it into a function. A function has inputs and outputs of its own. All operators work in it, and meshes, volumes and lists can go in as well.

- Select nodes on the canvas and right-click → **Turn into a Function**. Wires that come in become inputs, wires that go out become outputs.
- Right-click → **Use a Function** and choose one of the library. The menu of an input's dot has them too.
- Double-click a function to edit it. Add inputs and outputs in the variables panel.
- Right-click → **Save to the Library** to use it in other graphs. When you change a function of the library, all graphs that use it follow.
- Right-click → **Copy into This Graph** for a copy that belongs to this graph alone.

The particle nodes in a function read the particle it is used for. Where you use a function twice, the two have different random numbers.

Three come with Photon: **Orbit**, **Wobble** and **From Mesh to Mesh**. Shader functions work here as well.

## Conditions: When a Module Works {#conditions}

Every module has an **Only When**. Right-click the eye at the end of its line to set it. It is decided for each particle by itself.

<figure>
<img src="/assets/photon2/vfx/only-when.webp" alt="The menu that says when a module works">
<figcaption>The menu of the eye. The eye of a module with a condition is blue, and tells the condition when you hover it.</figcaption>
</figure>

| Choice | Meaning |
| --- | --- |
| **Always** | The default |
| **Never (Switched Off)** | Off for now. The settings stay in the graph. |
| **Only When → More than a Number** | For example older than one second, faster than 5 |
| **Only When → By Chance** | For example 15 % of the particles, or twice a second on average |
| **Only When → Share of Life / Effect Time** | In the second half of its life, two seconds into the effect |
| **Only When → others** | Anything that says yes or no, such as "is it in water" |

While the condition does not hold, it is as if the module were not there for that particle. Modules that remember something, such as *Jagged* or *Rope*, go on once it holds again.

Conditions replace many extra emitters: among the same particles, some leave a trail, some change colour at a wall, and those that fall into water slow down.

## Directions and Spaces

Settings about places and directions have a **Space**:

| Space | Counts from |
| --- | --- |
| As Simulated | The space the particles live in; the default |
| Local | The emitter, moving and turning with it |
| World | Directions are those of the world |

The space of the particles themselves is set in **Initialize → Space**: **Local** particles go along with the object, **World** particles stay where they were born. Fountains, smoke and trails usually want World; shields and halos that belong to an object want Local.

Lengths are in blocks, times in seconds, angles in degrees.

## Values That Change Live

When you edit fixed numbers, curves, gradients, colours and the numbers of conditions, the playing particles use them at once and nothing starts over. Only a change of structure – adding a module, changing an option or a source – needs to compile, which usually takes less than a second. The preview goes on with the old version meanwhile.
