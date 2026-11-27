# Scene View

The **Scene** shows the open prefab. Here you look at it from any side and move, rotate and scale its objects.

## Moving the Camera

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/scene-camera.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/scene-camera.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/scene-camera.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/scene-camera.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

| To | Do |
| --- | --- |
| Turn around the model | Drag with the left button on empty space |
| Pan | Drag with the middle button |
| Zoom | Scroll |
| Fly | Hold the right button, then **W A S D** to move, **E** up, **Q** down; move the mouse to look |
| Fly faster | Also hold **Shift**, or scroll while flying |

## Moving Objects

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/scene-gizmos.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/scene-gizmos.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/scene-gizmos.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/editor/scene-gizmos.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

Select an object in the [Hierarchy](./hierarchy-and-inspector.md), pick a tool, then drag its handles. While you drag, the handle shows how far you have moved, turned or scaled.

| Key | Tool | Drag |
| --- | --- | --- |
| **W** | Move | An arrow moves along one axis; a square, across two |
| **E** | Rotate | A ring turns around one axis |
| **R** | Scale | A handle scales along one axis |
| **Q** | None | Hides the handles |
| **X** | World / Local | Switches the handles between the world's axes and the object's own |

The same tools are on the small bar at the top left of the Scene. To put an object back exactly, type its **Position**, **Rotation** and **Scale** in the Inspector.

## The Scene's Top Bar

| Control | Does |
| --- | --- |
| **Persp** / **Ortho** | Perspective or orthographic camera |
| **Gizmos** | Which components draw helper shapes, see below |
| **View** | **Display Info**: the readout in the corner. **Camera Preview**: what the prefab's camera sees, in a small window |
| Green **Play** button | Runs the prefab in a sandbox, see [Simulation](./simulation.md) |

### Gizmos

<figure>
<img src="/assets/entitystudio/editor/scene-gizmos-menu.webp" alt="The Gizmos menu open, with the Cameras entry's Visible and Show All">
<figcaption>Each kind of helper shape has its own <b>Visible</b> and <b>Show All</b>.</figcaption>
</figure>

| Setting | Off | On |
| --- | --- | --- |
| **Visible** | The kind is not drawn, and cannot be clicked | Drawn for the selected object |
| **Show All** | Only the selected object's | Every object's, and clicking one selects its object |

The kinds include cameras, spring arms, lights, colliders, rigid bodies, world UI, IK setups and Foot Placement: one for each component that has a shape worth seeing.

### Display Info

The readout in the top-left corner of the Scene:

| Line | Means |
| --- | --- |
| `fps`, `anim … ms` | The game's frame rate, and what posing this preview costs |
| `tris`, `verts` | Triangles and vertices drawn |
| `mesh`, `bones` | Meshes drawn, and bones in the skeletons |
| `particles` | Particles, when there are any |
