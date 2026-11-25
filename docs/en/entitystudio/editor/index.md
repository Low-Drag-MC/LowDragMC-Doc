# Editor

The editor is where you build prefabs and try them. This chapter covers the editor itself: looking, selecting, changing, testing, finding problems and arranging it your way. It uses `my_first_entity` from [Your First Entity](../getting-started/first-entity.md) throughout.

## The Working Loop

```mermaid
flowchart LR
    A[Edit the prefab] --> B[Play]
    B --> C[Try it in a sandbox]
    C --> D[Stop]
    D --> A
    A --> E[Save]
    E --> F[Use it in your world]
```

| Step | What happens | Page |
| --- | --- | --- |
| Edit | Change objects and components in the Scene, the Hierarchy and the Inspector | [Scene View](./scene-view.md), [Hierarchy and Inspector](./hierarchy-and-inspector.md) |
| Play | The prefab runs in a sandbox world inside the editor | [Simulation](./simulation.md) |
| Stop | The sandbox goes away; your real world was never touched | [Simulation](./simulation.md) |
| Save | The prefab can now be spawned or worn with commands | [Your First Entity](../getting-started/first-entity.md#_6-spawn-it-in-your-world) |

## Where to Go

| You want to | Read |
| --- | --- |
| Look around a model, move and rotate objects | [Scene View](./scene-view.md) |
| Add, move, hide or delete objects; add components and change settings; undo | [Hierarchy and Inspector](./hierarchy-and-inspector.md) |
| Try a prefab without leaving the editor | [Simulation](./simulation.md) |
| See what a component is doing while the game runs | [Debugger](./debugger.md) |
| Change shortcuts, panel layout or the editor's size | [Settings, Layout and Shortcuts](./settings-and-shortcuts.md) |

## Documents

The editor has one document open at a time. **File → New** makes one; **File → Open** and **File → Save** do the rest.

| Document | New from | Is |
| --- | --- | --- |
| Prefab | **Empty**, or **Player (Built-in Template)** | One kind of entity, as in the tutorial |
| Scene | **Empty**, or **From the Current World** | A place built from prefabs, placed together |

## Asset Editors Open as Tabs

<figure>
<img src="/assets/entitystudio/editor/asset-editor-tab.webp" alt="A material's editor open as a tab beside the Scene">
<figcaption>Double-clicking the material (2) opened its editor as a tab (1).</figcaption>
</figure>

| # | What |
| --- | --- |
| 1 | The centre's tabs: the Scene, the Game view, and an editor for each asset you open |
| 2 | An asset in Resources: double-click it to open its editor |

Materials, animation clips, animation blueprints and the other assets each have an editor of their own. Assets that come from an imported file or from ES itself are read-only; their editor offers **Create Editable Copy** (or **Make Copy**) to get one you can change.
