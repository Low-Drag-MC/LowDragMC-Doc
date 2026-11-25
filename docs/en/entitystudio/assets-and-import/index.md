# Assets

Everything a prefab is made of, apart from its object tree, is an **asset**: a skeleton, a mesh, a material, an animation clip, an animation blueprint, an ability… This chapter covers what assets are, where they live, how they find each other, and how a model file becomes assets.

```mermaid
flowchart LR
    A[Model file] --> B[Import]
    B --> C[Source model]
    B --> D[Separate assets]
    C --> E[Model assets]
    D --> E
    E --> F[Components of a prefab]
```

| Step | What happens | Page |
| --- | --- | --- |
| Import | A `.glb`, `.gltf` or `.obj` file is read, as a source model or as separate assets | [Importing Models](./importing-models.md) |
| Model assets | Skeleton, meshes, materials and clips: what a model brings, each an asset of its own | [Skeletons, Meshes, Materials and Clips](./model-assets.md) |
| Components of a prefab | A renderer uses a mesh and materials, an Animation component a clip | [Your First Entity](../getting-started/first-entity.md) |

## An Asset Is a File

Each asset is one file, `<name>.<type>.nbt`, in a folder under `ldlib2/assets` in your game directory. The **Resources** panel shows them one type per page; see [The Resources Panel](./resources-panel.md). Prefabs are the exception: they are `.esprefab` files under `ldlib2/assets/es/prefabs/`.

## Folders

Each page of Resources lists the folders that hold that type:

| Folder | Holds | You can change it |
| --- | --- | --- |
| **built-in** | Assets that come with ES, such as the built-in player's | No |
| **registered** | Assets a mod adds in Java code | No |
| **global** | Your library, shared by every type: `ldlib2/assets/ldlib2/resources/global/` | Yes |
| **cache** | What source models were imported into: `ldlib2/assets/es/cache/` | No |
| Your own folders | Any folder under `ldlib2/assets` you add to a page | Yes |

## Two Ways to Import

| | Source Model | Separate Assets |
| --- | --- | --- |
| The model file | Kept in the project (`ldlib2/assets/es/sources/`) | Not kept |
| What you get | Read-only assets in **cache** | Ordinary asset files in a folder you choose |
| Change an import setting later | Imports it again, at once | Import again |
| A new version of the file | Import it with **Replace It**: everything using it keeps working | Import again, replacing the old files |
| Use it for | Models you keep working on in another program | Assets you want to change by hand in ES |

## References

Assets point at each other by path: a renderer stores its material as `file(./ldlib2/assets/my_mod/diamond.es_material.nbt)`. Prefabs are named by id instead: `es:my_first_entity` is `ldlib2/assets/es/prefabs/my_first_entity.esprefab`.

::: warning Renaming and moving break references
Renaming, moving or deleting an asset does not update what points at it: those references stop working. Rename an asset before it is used, or set the rows that use it again afterwards.
:::

Assets that a mod registers in Java show in the **registered** folder of their page; how to register them is in the Java API chapter.
