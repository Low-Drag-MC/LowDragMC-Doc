# Entities and Prefabs

A **prefab** defines one kind of entity. It is a tree of **objects**, and what the entity can do is the **components** on those objects. There is no entity class to write and no separate entity settings: a model, its animation, its movement, its health all come from components.

```mermaid
flowchart TD
    E["An entity in the world"] --> B["Wears: body"]
    E --> X["Wears: another prefab"]
    B --> P["Prefab"]
    P --> O["Objects"]
    O --> C(["Components"])
```

| Part | Is |
| --- | --- |
| Entity | Something in the world: one ES spawned, or any entity that already exists, a player or a villager |
| Wears | An entity wears one or more prefabs, each under a name. `body` is its main one |
| Prefab | A tree of objects, saved as an `.esprefab` file |
| Object | A node of the tree: a name, a place relative to its parent, two switches. Every bone of a model is an object too |
| Component | An ability on an object: draw a mesh, play animation, move, take damage… |

The prefabs an entity wears are not sealed off from each other: a component finds what it needs on the same entity, whichever of its prefabs that is in.

## Where Each Part of an Entity Comes From

| The entity's | Comes from | Covered in |
| --- | --- | --- |
| Look | **Skinned Mesh Renderer**, **Mesh Renderer**, **Item Renderer**… | Rendering |
| Animation | **Animation** (one clip) or **Animation Blueprint** | [Animation](../animation/index.md) |
| Movement | **Character Movement**. Without it, Minecraft moves the entity as usual | Movement, Input and Camera |
| Size of its box | **Body Shape** | Movement, Input and Camera |
| Health and attributes | **Ability System** | Gameplay Framework |
| Who steers it | **Player Input**, or an **AI Controller** | Movement, AI |
| How it is worn | **Worn As** on the root object, or the command that puts it on | [Putting Prefabs into the World](./in-the-world.md) |

## A Prefab's Life in the World

```mermaid
flowchart LR
    A["Put in"] --> B["Tree built"]
    B --> C["Components start"]
    C --> D["Run every tick"]
    D --> E["Taken off"]
```

| Moment | What happens |
| --- | --- |
| Put in | `/es spawn` makes a new entity wearing it, or `/es mount` puts it on an existing one |
| Tree built | The whole tree is copied from the prefab, nested prefabs included |
| Components start | Only once the whole tree is there, so a component always finds the rest of the tree |
| Run | Every enabled component runs each tick. Turning an object off stops it and everything under it, and turning it back on starts them again |
| Taken off | `/es unmount`, the entity leaving the world, or the prefab being worn under the same name again |

## In This Chapter

| Page | Read it to |
| --- | --- |
| [Objects and Components](./objects-and-components.md) | Turn things on and off, add components, know which side each runs on |
| [Nested Prefabs and Overrides](./nested-prefabs.md) | Make something once and use it in many prefabs, with changes per place |
| [Putting Prefabs into the World](./in-the-world.md) | Spawn prefabs and dress any entity in them |
| [Scenes](./scenes.md) | Save a piece of world with its entities, and place it anywhere |
| [The Built-in Player](./built-in-player.md) | Wear ES's own player model, or start your own from it |
| [Components](./components.md) | Look up every built-in component |
