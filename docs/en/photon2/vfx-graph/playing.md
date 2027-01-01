# Playing and Controlling

The **VFX Graph (GPU)** object of an effect plays a graph. Effects are played as always: commands, blocks, entities, timelines and the Java API work as for any other effect.

## Settings of the Object

| Setting | What it does |
| --- | --- |
| **VFX Graph** | Which graph it plays. You can also create and edit one here. |
| **Exposed Variables** | The exposed variables of the graph. Changes here only affect this object. |
| **Outputs** | Material and render settings of each output. What you change gets a button to go back. <a id="outputs"></a> |
| **Duration, Looping, Start Delay, Prewarm** | As for the Particle Emitter. Prewarming simulates at most 200 steps. |
| **Random Seed** | With a fixed one, it plays the same every time |
| **Steps per Second** | 0 for one step per frame. With a fixed rate the result does not depend on the frame rate. |
| **Cull** | Does not draw while its box is out of sight. With **Follow Particles** the GPU works out the box by itself, or you **Record Once**. |
| **Pause Out of Sight** | A looping effect stands still while nobody sees it |
| **Save by Distance** | Fewer particles far away, or none drawn |
| **Simulation Cache** | Plays recorded particles, see below |
| **Reactions** | What to do when the graph reports an event, see below |

## Timeline

Every exposed variable of the graph is a property that can have keyframes and be [recorded](../timeline/animation-and-recording.md) like any other.

A signal on a signal track becomes an event in the graph: if its name is that of an **Event** stage, particles are born there. The data of the signal can have:

| Key | Meaning |
| --- | --- |
| `count` | How many particles; 1 if not given |
| `position` | Where, seen from the object, as three numbers |
| others | Attributes for the particles by name, read with **Inherit from Source** |

### Parameters of an Event {#event-parameters}

A variable has one value for the whole effect. The parameters of an event belong to that one event, so several explosions at once can each have a size of their own.

1. Add **Inherit from Source** to **Initialize** and pick an attribute. For a parameter of your own pick **Custom**, give it a name such as `power` and choose its type.
2. Read it in later modules with **Get Attribute**, for example for the size.
3. Unfold the **Event** stage: **Parameters** lists everything this event accepts. Code and signals use the names shown there.

What is not sent has its initial value, which is 0 for your own. Where a custom attribute has the name of a built-in one, go by the name in the list, such as `custom_size`.

## Output Events {#output-events}

An **Output Event** is the way out of the graph and into the game: connect a trigger to it, and the object is told when particles collide or die. The object's **Reactions** decide what happens then, without any code:

| Reaction | What it does |
| --- | --- |
| **Play Sound** | Plays a sound where the particle is, with random volume and pitch if you like |
| **Play Effect** | Plays another effect where the particle is, turned the way it was going if you like |
| **Shake the Camera** | Shakes the view, weaker the farther away. Players can turn it down or off in the config. |
| **Post Effect** | Plays a post effect once, such as a shock wave, a white flash or black and white impact frames |
| **Send Signal** | Tells other systems, like a signal of the timeline |

The data has to be read back from the graphics card, so a reaction comes 1–3 frames late. Thousands of particles may report the same at once; each reaction says how many it answers per tick.

Sounds, shaking, post effects and effects can be heard and seen in the preview of the editor already, and stand still while it is paused. Dragging the time line to another moment does not set off the reactions on the way there.

There are two places for reactions. Those in **Reactions** of the **Output Event** come with the graph, in every effect that plays it; those on the object are for this object only. What belongs to the graph itself, such as its sound and its shaking, is best kept in the graph: then it works as soon as you drop the graph into a scene.

### Post Effects as Reactions {#post-effects}

A **Post Effect** reaction has the same settings as a [post process clip of the timeline](../timeline/signals-audio-groups-and-post.md): choose an effect, and let curves decide its strength and its parameters. A few more belong to the reaction:

- **Place Parameter** and **Direction Parameter** tell the effect where on the screen it happens, and which way the particle was flying across it. A shock wave runs outward from the hit, and a blur follows the blade.
- **Weaker Far Away** fades it with the distance. When off, it is all there up to **Distance**.
- **Hide the Hand**: the hand in first person is drawn after all post effects. Turn this on for effects that fill the screen.

**Entities in the Mask** writes creatures nearby, the owner of the effect or an entity from a variable into the [custom mask](../post-processing/built-in-effects-blending-and-masks.md). The effect can then treat them differently from the background, for example as white figures before black. The built-in graph **Impact Frames** shows all of it.

## Simulation Cache

A simulation cache records what the particles do into a file and plays that instead of simulating.

- It is the same every time, which suits cutscenes.
- The timeline can be moved back and forth without working anything out again.
- It saves the cost of simulating, not that of drawing.

Click **Simulation Cache → Record…** and choose a length and a frame rate. Recorded particles move and turn with the object, but no longer react to variables and events. The drops of a liquid are particles and are recorded, too, but many of them make a large file. Smoke is not recorded: the recorded particles make it again. When you skip to a moment, it shows what the last three seconds before it left.

## Bake a Flipbook {#flipbook}

Smoke far away, or a small explosion that happens all the time, need not be simulated each time. **File → Export → Flipbook Texture…** draws the effect that is open into one texture, any effect, not only VFX graphs. A single particle can play all of it then.

- **Fit** frames all there is to see in this time. **Scene View** looks at it the way the scene does.
- **Length** is how many ticks all frames together span. For a loop, take one whole turn.
- **Motion Vectors** also saves an `_mv` texture that says where everything moves until the next frame, and puts a Kila material that uses it into the material library. Frames then flow into each other instead of fading, without showing double even when there are few of them.

The less moves between two frames, the better the vectors. If things jump several times their own size from one to the next, use more frames or a shorter length.

## Java API

`VFXEmitter` is an object of the effect. Find it with `FXRuntime`:

```java
FXRuntime runtime = ...;
if (runtime.findObjects("sparks").getFirst() instanceof VFXEmitter vfx) {
    // sets an exposed variable, in the type it has in the graph; null goes back to the object's setting
    vfx.getRuntime().setVariable("strength", 2.5f);

    // sends the event "hit" into the graph: 40 particles, born at a place in the world
    // power is a parameter the graph made up
    vfx.send("hit", 40, new Vector3d(x, y, z), Map.of("velocity", new Vector3f(0, 4, 0), "power", 6f));

    // listens to an output event; called on the render thread a few frames later
    vfx.listen("landed", event -> spawnMark(event.position(), event.vector("velocity")));
}
```

All of this is client only. To set it off from the server, use your own packets, or [commands and timeline signals](../commands.md).

### Other Models {#models}

An exposed variable of the type **Mesh** is where a model plugs into a graph. The graph has one to begin with, each object that plays it can pick another in the inspector, and code can hand over any model source while the game runs:

```java
var runtime = vfx.getRuntime();
// Gommage: this creature, whose own body is hidden
runtime.setVariable("creature", new EntityModelSource(entity).setHides(true));
// Breaking Statue: an anvil instead, cut into 300 pieces
runtime.setVariable("mesh", new BrokenModelSource(new JsonModelSource(ResourceLocation.parse("minecraft:block/anvil")), 300));
// back to the object's setting
runtime.setVariable("mesh", null);
```

- Set right after the start of the effect, it counts from the very beginning. It can change later too, but particles that are there keep the places they had on the old model.
- Graphs that work with pieces need a `BrokenModelSource`. The model is cut only once, which takes about 0.1 seconds for a creature in 300 pieces: keep the object if you need it again.
- `DynamicMeshSource` is for models that code makes anew each frame. It has no texture, so graphs that take colours from the texture, such as **Gommage**, find none.

### List Variables

A variable of the type **List** takes up to 4096 places or values at once, such as the points of a path. Create one with `ListValue.of(...)` and pass it to `setVariable`.
