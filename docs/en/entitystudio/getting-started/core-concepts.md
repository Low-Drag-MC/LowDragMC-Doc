# Core Concepts

A vanilla entity's model, animation and behaviour are written in Java. In ES they are **assets** you make in the editor. You put assets together into a **prefab**, and a prefab placed in the world is an **entity**.

```mermaid
flowchart TD
    F["Model file"] --> A["Assets"]
    A --> C["Components"]
    C --> P["Prefab"]
    P --> E["New entity"]
    P --> V["Worn by an entity"]
```

| Step | How |
| --- | --- |
| Model file → assets | Import it into the editor |
| Assets → components | Components point at the assets they use |
| Components → prefab | Components sit on the objects of a prefab |
| Prefab → new entity | `/es spawn` |
| Prefab → worn by an entity | `/es mount`, on a player or a vanilla mob |

## The Four Ideas

| Idea | What it is | Where you see it |
| --- | --- | --- |
| Asset | A file you make or import: a mesh, a material, an animation clip, a graph… | The Resources panel |
| Prefab | A tree of objects that defines one kind of entity | The Hierarchy |
| Component | A piece of ability on an object: draw a mesh, play animation, move, fight… | The Inspector |
| Entity | A prefab living in the world | The game |

<figure>
<img src="/assets/entitystudio/getting-started/core-concepts-numbered.webp" alt="The editor with the Hierarchy, Inspector and Scene numbered">
<figcaption>One prefab in the editor.</figcaption>
</figure>

| # | Panel | Shows |
| --- | --- | --- |
| 1 | Hierarchy | The prefab: its tree of objects. Bones are objects too. |
| 2 | Inspector | The components on the selected object, and their settings |
| 3 | Scene | The prefab as it will look and move in the game |

### Assets

An imported model file becomes a **source model**. ES reads the file once and makes the assets inside it: a skeleton, meshes, materials and animation clips. They are read-only; you change them by changing the import settings or the file.

Other assets are yours to edit: materials you create, animation blueprints, abilities, AI state trees and more. Each kind has its own page in the Resources panel.

Many of them are **node graphs**: an animation blueprint, an ability, a state tree, a script. You connect nodes instead of writing code.

### Prefabs

A prefab is a tree of objects, and it **is** the entity's definition: there is no separate entity class to write. A prefab can hold other prefabs, such as a sword prefab in a character's hand.

```mermaid
flowchart TD
    R["es_player"] --> AN(["Animation"])
    R --> BO["root (bones)"]
    R --> B["body"]
    B --> BR(["Skinned Mesh Renderer"])
    R --> W["arms_wide"]
    W --> WR(["Skinned Mesh Renderer"])
```

<small>Rectangles are objects, rounded boxes are components. This is the prefab you make in [Your First Entity](./first-entity.md) (with `arms_slim` if your skin is slim).</small>

### Components

What an object can do is the components on it. A few of the ones you will meet:

| Component | Gives the object |
| --- | --- |
| Skinned Mesh Renderer | A mesh that bends with the skeleton |
| Animation | One animation clip, playing |
| Animation Blueprint | Animation driven by a graph: walk, run, jump, blend between them |
| Character Movement | Walking, falling, swimming, flying |
| Ability System | Attributes such as health, and abilities such as attacks |
| AI Controller | A brain: what to do, where to go |
| Collider | A shape that touches or hits other things |
| Camera, Spring Arm | The view when a player controls it |

Each component's settings are in the Inspector. The chapters that follow cover them system by system.

### Entities

| Command | Result |
| --- | --- |
| `/es spawn <prefab>` | A new entity built from the prefab, a few blocks in front of you |
| `/es mount <targets> <name> <prefab>` | The prefab worn by existing entities: players or vanilla mobs. `<name>` lets one entity wear several. |

A prefab is named after its file: `ldlib2/assets/es/prefabs/my_first_entity.esprefab` is `es:my_first_entity`.

## Server and Client

A world always runs on a server, even in single player. The **server** decides what is true: where the entity is, its health, whether an attack hit. The **client** draws it and predicts the moves of the player it belongs to. Every component already knows which side it runs on, so you only need this when you build for multiplayer.

## One Character, System by System

What it takes to make a character that walks and fights, and where each part is explained:

| You want it to | System | Chapter |
| --- | --- | --- |
| Look like your model | Model import, materials | [Assets and Import](../assets-and-import/index.md) |
| Be one thing you can spawn | Prefabs and components | [Entities and Prefabs](../prefabs/index.md) |
| Walk, run and jump with matching animation | Animation blueprints | [Animation](../animation/index.md) |
| Move when the player presses keys | Character Movement, input | Movement, Input and Camera |
| Swing a sword that costs stamina and deals damage | Ability System | Gameplay Framework |
| Know what the sword hit | Colliders, hit detection | Combat |

::: info
These chapters come after Getting Started. For now, the next step is to make something.
:::

## Next

[Your First Entity](./first-entity.md): from a `.glb` file to an animated entity.
