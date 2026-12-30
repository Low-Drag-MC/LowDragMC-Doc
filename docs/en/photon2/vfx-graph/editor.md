# The Editor

The VFX graph editor has three main areas: the **cards** in the middle, the **parameters** on the right and the **preview** at the lower right. Below them you can open **Timing** and the **Particle Table**. Panels can be dragged, docked and closed; right-click an empty spot to open one again.

<figure>
<img src="/assets/photon2/vfx/editor.webp" alt="The VFX graph editor with the graph Hammer Strike">
<figcaption>The editor with the built-in graph Hammer Strike. Emitter cards on the left, parameters of the selected module and the preview on the right.</figcaption>
</figure>

## Cards

Each emitter is one card. It runs from top to bottom.

| Part | What it does |
| --- | --- |
| Title | The name of the emitter; change it in the Graph Inspector. The numbers are living particles, capacity and GPU time per frame. They turn orange when the emitter is full. |
| **+** of the title | Adds a stage, such as a second output. |
| **+** of a stage | Adds a module to this stage. |
| Line | A module, with its most important value at the end. Click the value to unfold all of them on the card. |
| Node button | Opens the computation canvas of this module, as does a double-click. |
| Eye | Click it to switch the module off or on. Right-click it to decide [when the module works](./modules-and-values.md#conditions): always, never, or only under a condition. |
| Arrow of a trigger | Drag it onto another emitter to [set that one off](./emitters.md#triggers). |

Common actions:

| Action | How |
| --- | --- |
| Move a module | Drag its line, also to another stage or emitter. |
| Copy a module | Hold <kbd>Ctrl</kbd> while dragging, or <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>V</kbd>. Pasting works in other graphs too. |
| Select several | <kbd>Ctrl</kbd>+click. The Graph Inspector changes modules of the same kind together. |
| Switch off | Click the eye. Click it again to switch it on. |
| Arrange the cards | Right-click → **Tidy Up**. |
| Look at one emitter | Right-click a card → **Preview Only This**. What it depends on is played along. |
| Find what is selected | <kbd>F</kbd> brings the selected cards or nodes into the middle, or shows everything when nothing is selected. |
| Undo | <kbd>Ctrl</kbd>+<kbd>Z</kbd>. A whole drag or a whole input counts as one step. |

## Graph Inspector

Select an emitter, a stage or a module and this panel lists all of its settings.

- The **circle** at the right end of an input decides where its value comes from, see [Where Values Come From](./modules-and-values.md#sources).
- Hover a name for an explanation.
- Numbers can be dragged sideways. Hold <kbd>Shift</kbd> for ten times faster, <kbd>Ctrl</kbd> for ten times slower.
- **Look** of an output holds the material, the blending and the other render settings, the same as those of a Particle Emitter.

### Hints and Errors

When something is wrong, the log below says why and marks the module. Click an entry to go there. Besides errors, it points out what runs but is hardly meant that way: not enough capacity, no output, a trigger that is not connected to any emitter.

Select the emitter or module, and its parameters on the right start with the same message. Where the editor knows what helps there is a button for it, such as "Set Capacity to 1300". One click does it, and undo takes it back.

When an effect cannot be drawn in the game, the chat says why, with the file and the line. In a game players have installed this is off, and **Effect errors in the chat** in Photon's configuration turns it on. The log has it in any case.

### Graphs Inside of Graphs

Double-click a module group or a parent emitter to go into that graph. If you changed something there, you are asked whether to save it before you leave. Built-in graphs are read-only: **Edit a Copy** at the top left opens one that can be changed.

## Computation Canvas

Double-click a module to see its canvas: where values come from on the left, the module on the right, and the nodes in between. It works like the shader graph: right-click to add nodes, drag from ports to connect, and drop a wire on an empty spot to list the nodes that fit.

<figure>
<img src="/assets/photon2/vfx/canvas.webp" alt="The canvas of a module, with a few maths nodes connected to its inputs">
<figcaption>The canvas of one module. Only nodes that belong to it are here. The path at the top leads back to the cards.</figcaption>
</figure>

Most effects never need the canvas, as the usual sources are in the Graph Inspector. Open it when you want to write a formula.

If several modules use the same computation, it gets a line under **Shared Computations** at the bottom of the card. Change it once and it changes everywhere.

## Preview

The preview plays the real effect and follows every change.

| Action | How |
| --- | --- |
| Turn, pan, zoom | Drag with the left button, with the middle button, scroll |
| Go to a moment | Drag the time slider. If you change the graph while paused, it is worked out again up to the same moment. |
| Slow motion, repeat | The options button at the right |
| Move or turn the object | Options → **Movement**. Trails and the like only show on something that moves. |
| Add some creatures | Options → **Creatures**. They can walk around, and you can choose who has the effect. |
| Other surroundings | Options → **Floor**, **Room with a Door**, **Night**. The room shows how smoke and debris meet walls, the night how things glow and light. |
| Send an event | Options → **Send Event**. Only there if the graph waits for one. |
| Other random numbers | Options → **Another Random Seed** |
| Framing | The whole effect is kept in view by itself. After looking around, **Keep the Effect in View** goes back to that. |

These settings are saved with the graph.

The preview also makes the thumbnail for the resource panel. It picks a good moment by itself. To choose your own, pause where you like it and turn on **Keep This as the Thumbnail**.

### Handles

If the selected module has a shape, a position or a direction, handles appear in the preview. Drag them to change the centre, radius, size or angle.

<figure>
<img src="/assets/photon2/vfx/handles.webp" alt="Handles of a cone in the preview">
<figcaption>The handles of the cone of Position (Shape). Only fixed values have handles; what is computed cannot be dragged.</figcaption>
</figure>

## Timing

The **Timing** panel shows with bars when each emitter spawns particles and how long they live.

<figure>
<img src="/assets/photon2/vfx/timing.webp" alt="The Timing panel with one row per emitter and bars for spawning and living">
<figcaption>The solid part is spawning. The fainter part behind it is the rest of the last particles' lives.</figcaption>
</figure>

- Drag a bar to move its start, drag its ends to change its length.
- Hold <kbd>Ctrl</kbd> to snap to 0.1 seconds.
- Click the ruler to play from there.
- An emitter that is triggered by others says by whom.

## Particle Table

The **Particle Table** lists the particles of the preview line by line, with the real numbers of their position, velocity, colour and custom attributes. Pause and go **One Tick Further** to see what happens in every step. The table can be copied into a spreadsheet.

It also works for an effect that is playing: select the VFX graph object and click **Particles** in the inspector.

## Module Groups

Modules that often go together can be packed into one: select them, right-click → **Pack into a Module Group**.

- Double-click a group to edit it. The path at the top leads back.
- A group can have **inputs** that get their own values in every place it is used.
- Right-click → **Save to the Library** to use it in other graphs.

The library comes with a few: Fade In and Out, Flicker, Pulse, Ring Burst, Swirl, Fall and Bounce.
