# The Animation Blueprint Editor

Every pane of the Animation Blueprint editor, every row of its settings, and how to build on its graphs.

## Opening One

| To | Do |
| --- | --- |
| Make one | Resources → **Animation** → **Animation Blueprint**, right-click a folder → **Add a New Resource** |
| Open it | Double-click it. It opens as a tab beside the Scene; double-clicking one already open does nothing |
| Rename, copy, delete it | Right-click it in Resources, see [The Resources Panel](../../assets-and-import/resources-panel.md#working-with-assets) |

A new blueprint has no variables, an empty **Event Graph** and a **Main Anim Graph** holding only **Output Pose**. Its preview is empty until you give it a **Preview Subject**.

## The Panes

<figure>
<img src="/assets/entitystudio/animation/abp-editor-numbered.webp" alt="The Animation Blueprint editor with its panes numbered">
<figcaption>The Animation Blueprint editor.</figcaption>
</figure>

| # | Pane | Holds |
| --- | --- | --- |
| 1 | **Preview** | The blueprint running on a model, live as you edit |
| 2 | **Blueprint** tab | The outline of the blueprint: **Basic Settings**, **Preview Values**, the graphs, **Animation Layers**, **Variables**. The **Skeleton** tab beside it lists the rig's bones and blend profiles |
| 3 | Graph tabs | **Main Anim Graph**, **Event Graph**, and a tab per open layer |
| 4 | **Inspector** | Whatever is selected in the Blueprint tab |

Each pane is a tab: drag a tab to dock it elsewhere inside the blueprint's editor, for instance the Event Graph beside the Main Anim Graph. Panes cannot be dragged out of the blueprint's own editor.

The tab of the whole editor shows the blueprint's name, with `*` while it has unsaved changes.

## Preview

The preview plays the blueprint on its **Preview Subject** in a small world of its own, with the graphs following it live: the variables come from **Preview Values**.

### The Bar Above the Picture

| Control | Does |
| --- | --- |
| **Persp** / **Ortho** | Perspective or orthographic camera |
| **RM: Reset** | What the preview does with root motion, see below |
| **View** | **Floor**: a floor at the rig's origin, drawn as the grid; a **Foot Placement** node stands on it. Off, the feet find no ground and the pose is exactly what the animation made. **Display Info**: a readout in the corner: triangles, vertices, meshes, bones, particles, and how many milliseconds the pose takes |
| **Gizmos** | Which helper shapes are drawn: the chains of **Anim Dynamics**, the bodies of **Rigid Body**, IK targets and the like. Each kind has **Visible** and **Show All** |

| Root motion choice | The preview |
| --- | --- |
| **RM: Ignore** | Plays everything on the spot |
| **RM: Reset** (default) | Lets root motion move the model, and puts it back where it started when you press the restart button under the picture |
| **RM: Loop** | Lets it move and keeps it going |

The small axes in the bottom-left corner show which way the camera looks: X red, Y green, Z blue.

The camera moves as in the Scene: drag to turn around the model, scroll to zoom, hold the right button and **W A S D** to fly. See [Scene View](../../editor/scene-view.md#moving-the-camera).

### The Bar Under the Picture

| Control | Does |
| --- | --- |
| Restart (first button) | Starts over: every clip player back to its start, every state machine back to **Entry**. Playing or paused stays as it was |
| Play / Pause (second button) | Pauses the whole blueprint, or plays it again (**Space**) |
| **x1.0** | Playback speed: **x0.1**, **x0.25**, **x0.5**, **x1.0**, **x2.0**, **x5.0**, **x10.0** |

There is no step-by-frame: a graph has no timeline to step along.

### What Runs in the Preview

| Runs | Does not run |
| --- | --- |
| The Anim Graph and the notifies its clips pass | **Java Updates**: the variables they write stay at their defaults |
| **Event Initialize Animation**, **Event Update** | **Begin Play** |
| The Event Graph's reads | **Get Owning Movement** finds nothing: the preview has no movement |

So in the preview, drive the variables with [Preview Values](#preview-values). An Event Graph that sets `Speed` from the movement every update would set it to 0 here; guard it as in [the example](./event-graph.md#example-speed-direction-and-falling).

## The Blueprint Tab

| Row | Click | Double-click | Right-click |
| --- | --- | --- | --- |
| **Basic Settings** | Its settings in the Inspector | | **Add Variable** |
| **Preview Values** | The preview's variables in the Inspector | | **Add Variable** |
| **Main Anim Graph** | | Brings its tab forward, back at its top level | **Add Variable** |
| **Event Graph** | | Brings its tab forward | **Add Variable** |
| **Animation Layers** | Folds the group | | **Add Animation Layer** |
| A layer, `UpperBody  (In Pose)` | Its **Name** and **Input Poses** in the Inspector | Opens its tab | **Open Layer**, **Rename Layer**, **Delete Layer** |
| **Variables** | Folds the group | | **Add Variable** |
| A variable, `Speed  float` | Its settings in the Inspector | Puts a **Get** of it in the middle of the graph tab in front | **Rename Variable**, **Delete Variable** |

The **+** at the end of **Animation Layers** and **Variables** adds one, the same as the menu. Right-clicking empty space in the tab adds a variable too.

| A variable row shows | Means |
| --- | --- |
| A page icon | An ordinary variable |
| A link icon | Written by a Java Update: hover it for which. It cannot be renamed, retyped or deleted, see [Java Updates](./java-updates.md) |
| The type on the right | Its type, such as `float`, `int`, `bool`, `Vector3` |

Drag a variable from this tab onto a graph to read it, see [Working on the Canvas](#working-on-the-canvas). Variables are covered in full in [Variables](./variables.md), layers in [Animation Layers](./layers.md).

## Basic Settings

The blueprint's own settings. Click **Basic Settings** in the Blueprint tab.

<figure>
<img src="/assets/entitystudio/animation/abp-basic-settings.webp" alt="Basic Settings of my_anim: Preview Subject Prefab es:my_first_entity, Target Skeleton, Root Motion Mode, Java Updates with Vanilla Player">
<figcaption><b>Basic Settings</b> of <code>my_anim</code>.</figcaption>
</figure>

| Setting | Default | What it does |
| --- | --- | --- |
| **Preview Subject** | **None** | What the preview shows: **None**, **Source Model** or **Prefab** |
| ↳ **Model** | | With **Source Model**: an imported model file, as it was imported: every mesh, its skeleton, its materials |
| ↳ **Prefab** | | With **Prefab**: a prefab id such as `es:my_first_entity`, as you assembled it, with its materials and the props on its bones. Only prefabs with a rig to pose are listed |
| **Target Skeleton** | Empty | The rig the blueprint is made for: the preview plays on it and blend profile names are read off it. Empty means the rig the Preview Subject brings |
| **Root Motion Mode** | **Root Motion from Montages Only** | Which clips move the body by their root motion, see below |
| **Java Updates** | None | Java code that writes variables before the Event Graph, in order. See [Java Updates](./java-updates.md) |
| **Problems** | | What is wrong with the picked Java Updates. Empty when nothing is |

Switching **Preview Subject** to another kind clears what was picked: pick the model or prefab again.

::: tip Target Skeleton for blend profiles
The skeleton an import makes is read only. To add blend profiles, copy the skeleton into your own folder, add them there, and point **Target Skeleton** at the copy: the profiles then show in this blueprint's lists and preview. In the game, the rig is the one the component names, see [The Component](./component.md).
:::

### Root Motion Mode

Root motion is the travel a clip carries: a walk that moves forward, a roll that ends a block away. See [Clips and Root Motion](../clips/root-motion.md).

| Mode | Clips the graph plays | Montages |
| --- | --- | --- |
| **Root Motion from Montages Only** (default) | Keep their travel in the pose: the model walks away from where the body is | Move the body |
| **Root Motion from Everything** | Move the body; the model stays on the spot inside it | Move the body |
| **Ignore Root Motion** | Play on the spot; the travel is thrown away | Play on the spot; the travel is thrown away |
| **No Root Motion Extraction** | Keep their travel in the pose | Keep their travel in the pose |

| Use | For |
| --- | --- |
| **Root Motion from Montages Only** | Characters whose movement moves them, with attacks and dodges that travel. Make the walk clips play on the spot (the clips of `es_player.glb` do) |
| **Root Motion from Everything** | A creature whose every step decides where it goes |
| **Ignore Root Motion** | A body that must never be moved by its animation |
| **No Root Motion Extraction** | Clips played exactly as they were made, travel and all |

## Preview Values

Click **Preview Values** in the Blueprint tab: a row per variable, set straight into the running preview. Change **Speed** and watch the blend move.

| Row | For |
| --- | --- |
| A number, a tick box, X / Y / Z | Numeric variables |
| An asset picker | A variable that holds an asset, such as a clip: what the preview plays |
| None | A variable that holds something only the game has, such as an entity or a movement component |

Nothing here is saved, and it does not change the variables' defaults. A built-in blueprint's Preview Values can be changed too.

## The Skeleton Tab

The rig the blueprint is made for: the **Target Skeleton**, or the one the Preview Subject brings. With neither, it says so.

| Part | Shows |
| --- | --- |
| The top line | Which skeleton it is |
| **25 Bones** | The bone tree, with a filter box: matching bones are shown with their parents |
| **2 Blend Profiles** | The rig's blend profiles, each with its kind (**Time Factor**, **Weight Factor** or **Blend Mask**) and how many bones it lists |

| To | Do |
| --- | --- |
| Use a bone in a node | Drag the bone onto the node's bone list in the graph's Inspector |
| Use a blend profile | Drag the profile onto a **Blend Mask** or blend profile row |
| Copy a name | Right-click → **Copy Bone Name** / **Copy Profile Name** |
| See what a profile covers | Click it: the bone rows are tinted by its weights |

Dropping a bone or a profile on empty canvas does nothing: drop it on the row that wants it.

## Graph Tabs

| Tab | Is |
| --- | --- |
| **Main Anim Graph** | The pose graph, ending in **Output Pose**. See [The Anim Graph](./anim-graph/index.md) |
| **Event Graph** | The script that sets variables, starting at **Event Update**. See [The Event Graph](./event-graph.md) |
| A layer's name | An animation layer's own pose graph. Close it with its **×**; double-click the layer's row to open it again |

### The Bar Above Each Graph

| Left | Middle | Right |
| --- | --- | --- |
| **Save**, **Undo**, **Redo** | Where you are: `root` › `State Machine` › … | **Snap to Grid**, **Align to Nearby Elements**, **Fit View** |

| Control | Does |
| --- | --- |
| **Save** | Saves the whole blueprint, from any tab. Lit only while there is something to save. **Ctrl+S** does the same |
| **Undo** / **Redo** | This graph's history: **Ctrl+Z**, **Ctrl+Y** or **Ctrl+Shift+Z**. Each tab keeps its own |
| The path | Shows how deep you are: inside a state machine, a state, a transition rule. Click a step to go back to it |
| **Snap to Grid** | Nodes land on the grid as you move them. On by default |
| **Align to Nearby Elements** | Guides line a moving node up with the ones around it. Hold **Alt** while dragging to ignore them. On by default |
| **Fit View** | Zooms and pans so every node is in view |

The three are the small squares at the right end of the bar; hover one for its name. The two switches are remembered for each kind of graph.

### The Graph's Own Panels

Two small panels float over each graph:

| Panel | Corner | Shows |
| --- | --- | --- |
| **Inspector** | Top right | The settings of the selected node, state or transition |
| **Preview** | Bottom right | A map of the whole graph. Click or drag in it to move the view. Hidden inside a state machine |

Fold a panel with the arrow on its title bar, drag the title bar to move it, drag its edge to resize it. Folding them gives room on a small screen, where they can cover **Output Pose**.

::: info Two inspectors
The **Inspector** pane on the right of the editor shows what you click in the Blueprint tab: a variable, a layer, Basic Settings. The **Inspector** panel floating in a graph shows the node selected in that graph.
:::

### The Diagnostics Bar

A bar at the bottom of the graph appears when something is wrong. It shows the first message, and how many there are; click it to see them all.

<figure>
<img src="/assets/entitystudio/animation/abp-diagnostics.webp" alt="The diagnostics bar opened under the Main Anim Graph: an error, Sequence Player has no clip assigned, and a warning, pose input b is not connected">
<figcaption>A Blend with a clip-less <b>Sequence Player</b> in A and nothing in B: an error in red, a warning in yellow. Click the bar to open the list.</figcaption>
</figure>

| Looks like | Means |
| --- | --- |
| `Error: unknown variable: 'Speed'` (red) | Must be fixed: the blueprint will not play |
| `Error: Sequence Player has no clip assigned` (red) | A node is missing its asset |
| `Warning: pose input 'B' is not connected (bind pose substituted)` (yellow) | Plays, but that input gives the rest pose |
| `Warning: unreachable node: …` (yellow) | A node nothing leads to from **Output Pose** |
| `Error: 1 error(s) inside this blueprint's animation layers — open the layer's tab to see them` | On the Main Anim Graph only: look in the layers' tabs |

Every change checks the blueprint again; there is no compile step. See [Compiling](./index.md#compiling).

## Working on the Canvas

| To | Do |
| --- | --- |
| Add a node | Right-click empty canvas → **Add Node**, type to search, double-click it. It lands where you right-clicked |
| Add a node already wired | Drag from a pin and let go on empty canvas: the list shows only nodes that fit that pin |
| Add a state machine | Right-click → **Add State Machine** (pose graphs only) |
| Play a clip | Drag a clip from Resources onto the graph: a **Sequence Player** for it |
| Play a blend space | Drag a blend space onto the graph: a **Blend Space** node for it |
| Run a Control Rig | Drag a Control Rig asset onto the graph: a **Control Rig** node for it |
| Read a variable | Drag it from the Blueprint tab onto the graph: a **Get** node. In the Event Graph a menu asks **Get Speed** or **Set Speed** |
| Connect | Drag from a pin to another pin |
| Disconnect | Click a wire and press **Delete**; or right-click a node → **Disconnect All Wires** |
| Select | Click a node; drag a box on empty canvas; **Ctrl+click** to add or remove; **Ctrl+A** for all |
| Move | Drag a node, or a selection |
| Pan | Drag with the right or middle button |
| Zoom | Scroll |
| Go inside | Double-click a **State Machine** node, a state or a transition, see [State Machines](./anim-graph/state-machines.md) |
| Delete | **Delete**, or right-click → **Delete** |
| Copy, cut, paste, duplicate | **Ctrl+C**, **Ctrl+X**, **Ctrl+V** (at the mouse), **Ctrl+D** |

Copy and paste work inside one graph: each tab, and each level you go into (a state, a transition rule), keeps its own clipboard, so what you copy in one cannot be pasted in another.

**Output Pose** and **Event Update** cannot be deleted: every graph has exactly one.

::: warning Some additions are not on the Undo list
A node made by dropping a variable or an asset onto the graph, or by **Add State Machine** (or **Add State** inside a state machine), is not an Undo step of its own. **Undo** right after it takes back the edit before it as well. Delete the node instead.
:::

### The Right-Click Menu

<figure>
<img src="/assets/entitystudio/animation/abp-canvas-menu.webp" alt="The right-click menu of an empty Anim Graph">
<figcaption>Right-click on empty graph.</figcaption>
</figure>

| Entry | Does |
| --- | --- |
| **Add Node** | Opens the node list, with a search box |
| **Create Sticky Note** | A note on the canvas, for comments |
| **Create Placemat** | A coloured frame behind nodes, to group them. Around the selection if there is one |
| **Auto Layout** | Arranges the selection, or the whole graph: **Layered (Sugiyama)**, **Grid**, **Force Directed** |
| **Wire Style** | How wires are drawn: **Default**, **Curved**, **Octilinear (45°)**, **Orthogonal**, **Straight** |
| **Add State Machine** | A new state machine node (pose graphs only) |

With nodes selected, the menu adds what fits all of them: **Copy**, **Cut**, **Paste**, **Duplicate**, **Delete**, **Rename**, **Frame Selection** (zoom to them), **Color...**, **Disconnect All Wires**, **Toggle Collapse** and **Create Subgraph from Selection**. In the Event Graph, the last one makes a function, see [Functions](./event-graph.md#functions).

A built-in blueprint's graphs have no right-click menu: they are read only.

### Shortcuts

| Key | Does |
| --- | --- |
| **Ctrl+S** | Save |
| **Ctrl+Z** / **Ctrl+Y** or **Ctrl+Shift+Z** | Undo / Redo |
| **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D** | Copy / Cut / Paste / Duplicate |
| **Ctrl+A** | Select all |
| **Delete** | Delete the selection |
| **Alt** (while dragging a node) | Ignore the alignment guides |

These follow the editor's keymap, see [Settings, Layout and Shortcuts](../../editor/settings-and-shortcuts.md#default-shortcuts).

## The Inspector

The right pane shows what is selected in the Blueprint tab:

| Selected | Rows |
| --- | --- |
| **Basic Settings** | See [Basic Settings](#basic-settings) |
| **Preview Values** | See [Preview Values](#preview-values) |
| A variable | **Name**, **Type**, **Written By**, **Scope**, **Replicate**, its default. See [Variables](./variables.md#variable-settings) |
| A layer | **Name**, **Input Poses**. See [Animation Layers](./layers.md) |
| A graph row | Nothing yet |

## Saving and Closing

**Save** (or **Ctrl+S**) in any graph tab writes the whole blueprint: graphs, variables, layers and settings together. Entities in the game that use it pick the new version up by themselves.

Closing the editor with unsaved changes asks first: save, or close without saving.

## Next

- [Variables](./variables.md): declaring and setting the values the graphs share.
- [The Event Graph](./event-graph.md): filling them from the entity.
