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

## Output Events {#output-events}

An **Output Event** is the way out of the graph and into the game: connect a trigger to it, and the object is told when particles collide or die. The object's **Reactions** decide what happens then, without any code:

| Reaction | What it does |
| --- | --- |
| **Play Sound** | Plays a sound where the particle is, with random volume and pitch if you like |
| **Play Effect** | Plays another effect where the particle is, turned the way it was going if you like |
| **Send Signal** | Tells other systems, like a signal of the timeline |

The data has to be read back from the graphics card, so a reaction comes 1–3 frames late. Thousands of particles may report the same at once; each reaction says how many it answers per tick.

## Simulation Cache

A simulation cache records what the particles do into a file and plays that instead of simulating.

- It is the same every time, which suits cutscenes.
- The timeline can be moved back and forth without working anything out again.
- It saves the cost of simulating, not that of drawing.

Click **Simulation Cache → Record…** and choose a length and a frame rate. Recorded particles move and turn with the object, but no longer react to variables and events. The drops of a liquid are particles and are recorded, too, but many of them make a large file. Smoke is not recorded: the recorded particles make it again.

## Java API

`VFXEmitter` is an object of the effect. Find it with `FXRuntime`:

```java
FXRuntime runtime = ...;
if (runtime.findObjects("sparks").getFirst() instanceof VFXEmitter vfx) {
    // sets an exposed variable, in the type it has in the graph; null goes back to the object's setting
    vfx.getRuntime().setVariable("strength", 2.5f);

    // sends the event "hit" into the graph: 40 particles, born at a place in the world
    vfx.send("hit", 40, new Vector3d(x, y, z), Map.of("velocity", new Vector3f(0, 4, 0)));

    // listens to an output event; called on the render thread a few frames later
    vfx.listen("landed", event -> spawnMark(event.position(), event.vector("velocity")));
}
```

All of this is client only. To set it off from the server, use your own packets, or [commands and timeline signals](../commands.md).

### List Variables

A variable of the type **List** takes up to 4096 places or values at once, such as the points of a path. Create one with `ListValue.of(...)` and pass it to `setVariable`.
