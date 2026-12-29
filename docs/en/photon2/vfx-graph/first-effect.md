# Your First VFX Graph

This page builds a fountain of sparks that bounce on the ground, then lets each dying spark leave a puff of smoke. Along the way you use templates, modules, value sources, triggers and variables.

## 1. Create a Graph

1. Open the editor (`/photon_editor`) and create or open an FX project.
2. Right-click in the hierarchy and choose **New → VFX Graph (GPU)**.
3. Select the new object. In the **VFX Graph** row of the inspector, click the add button, choose **New Graph…** and call it `spark_fountain`.

The graph is saved under **VFX Graph** in the resource panel and opens in the editor. To open it again later, double-click the resource or use the edit button of that row.

It also works the other way round: drag a graph from the resource panel into the scene or the hierarchy, and an object that plays it is made for you. Dropped on the **VFX Graph** row of the inspector, it replaces the graph of that object.

::: tip Built-in graphs are read-only
The resource panel has many [finished graphs](./examples.md). To change one you need a copy: the edit button in the object's **VFX Graph** row makes one for you and opens it.
:::

## 2. Add an Emitter

An empty graph has a **+ Emitter** button in the middle. Click it and pick **Templates → Sparks** in the panel that opens. Its right side shows what the template looks like and which modules it is made of.

<figure>
<img src="/assets/photon2/vfx/add-emitter.webp" alt="The panel for adding an emitter, with a list of templates with pictures on the left and a description on the right">
<figcaption>The panel for adding an emitter. Type to search; related words are found too.</figcaption>
</figure>

A card appears and the preview at the lower right begins to play: glowing streaks shoot up, fall and bounce.

## 3. Change Some Values

From top to bottom, a card is the life of a particle: **Spawn** decides how many are born, **Initialize** sets how they begin, **Update** runs in every step, and **Output** draws them. Each line is a module, with its most important value at the end.

- Click the value at the end of a line to change it right on the card.
- Select a line to see all of its settings in the **Graph Inspector**.

Try these:

| Module | Setting | Change to |
| --- | --- | --- |
| Spawn Rate | Rate | `220` |
| Gravity | Force | `0, -6, 0` |
| Collide with Blocks | Bounce | `0.7` |

The preview follows while you drag a value. Nothing needs to compile for that.

## 4. Give a Value Another Source

Fixed values tend to look stiff. Every input has a coloured circle at its right end that says where its value comes from.

1. Select **Collide with Blocks** in the Update stage.
2. Click the circle at the end of **Bounce** and choose **Random per Particle**.
3. Set **Min** to `0.2` and **Max** to `0.9`.

Now some sparks bounce high and others stop soon. The same way you can choose **Curve over Life**, **Particle Attribute**, **Exposed Variable** or any operator node, see [Where Values Come From](./modules-and-values.md#sources).

<figure>
<img src="/assets/photon2/vfx/value-source.webp" alt="The value source menu in the Graph Inspector">
<figcaption>The menu of value sources. What you choose is nested below the input, and its own inputs can have other sources again.</figcaption>
</figure>

## 5. Smoke from Dying Sparks

1. On the card of the sparks, click the **+** of **Update** and add a **Trigger**. As it is, it goes off once **On Death**.
2. Drag the arrow at the end of its line to an empty spot on the right. The panel for adding an emitter opens again; this time choose **Templates → Smoke Puffs**.
3. The new emitter is already connected, and it has no Spawn stage: all of its particles come from the sparks.
4. There are many sparks and we want less smoke: right-click the eye of the trigger, choose **Only When → By Chance** and change the chance to `0.15`.

<figure>
<img src="/assets/photon2/vfx/trigger.webp" alt="Two emitter cards with a wire from the trigger of the sparks to the smoke">
<figcaption>A wire connects a trigger to the emitter it sets off. It is the only kind of wire on the cards.</figcaption>
</figure>

A puff is born where the spark that triggered it is. To take over its colour or velocity as well, add **Inherit from Source** to the **Initialize** stage of the smoke.

## 6. Expose a Variable

To let whoever uses the effect choose the colour:

1. Select **Set Color** of the sparks, click the circle of **Color**, choose **Exposed Variable → Make a New One** and call it `sparkColor`.
2. Save the graph (<kbd>Ctrl</kbd>+<kbd>S</kbd>).
3. Go back to the effect and select the VFX graph object. `sparkColor` is now under **Exposed Variables** in the inspector. A change here only affects this object.

The timeline can animate it and code can set it, see [Playing and Controlling](./playing.md).

## 7. Play It

Save and export the effect like any other, see [Getting Started](../getting-started.md#_6-save-and-export).

```mcfunction
/photon fx mymod:spark_fountain block ~ ~ ~
```

## Next Steps

- Take some built-in graphs apart. Good ones to begin with are **Fire**, **Colliding Balls** and **Chain Lightning**; then have a look at **Hammer Strike**.
- Read about [the editor](./editor.md). The preview and the Timing panel save a lot of time.
