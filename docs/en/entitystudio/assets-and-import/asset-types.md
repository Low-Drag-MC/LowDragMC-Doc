# Asset Types

Every type of asset, in the order of the Resources panel's pages. Types in a group are under that group's page.

## Models and Drawing

| Type | Is | More in |
| --- | --- | --- |
| Source Model | An imported model file, kept in the project | [Importing Models](./importing-models.md) |
| Skeleton | Bones and their hierarchy | [Model assets](./model-assets.md#skeletons) |
| Mesh | A shape skinned to a skeleton | [Model assets](./model-assets.md#meshes-and-textures) |
| Material | How a mesh is drawn | [Model assets](./model-assets.md#materials) |
| Tags | A table of gameplay tags | [Gameplay Framework](../gameplay/index.md) |
| Curves | A reusable curve | Animation chapter |
| UI | A layout for a world UI or a HUD | UI chapter |

## Animation

| Type | Is | More in |
| --- | --- | --- |
| Animation Clip | Bone poses over time | [Model assets](./model-assets.md#animation-clips), Animation chapter |
| Blend Space | Clips blended by one or two values, such as speed and direction | Animation chapter |
| Montage | Clips cut into sections, played on demand: attacks, emotes | Animation chapter |
| Animation Blueprint | The graph that picks and blends a character's animation | Animation chapter |
| Sequence | A timed scene: cameras, characters, events | Sequences chapter |
| Control Rig | A rig that poses bones by rules: IK, aiming, procedural motion | Animation chapter |

## Physics

| Type | Is | More in |
| --- | --- | --- |
| Physics Asset | Bodies and joints for a skeleton: ragdolls, physical animation | Physics chapter |
| Chain Preset | Settings for a chain of bodies, such as a tail or hair | Physics chapter |
| Physical Material | Friction and bounce | Physics chapter |
| Collision Settings | What collides with what | Physics chapter |

## Input

| Type | Is | More in |
| --- | --- | --- |
| Input Action | One thing a player can do: move, jump, attack | Input chapter |
| Input Context | Which keys trigger which actions | Input chapter |

## Gameplay Abilities

| Type | Is | More in |
| --- | --- | --- |
| Gameplay Ability | Something an entity can do: an attack, a dodge, a spell | [Gameplay Framework](../gameplay/index.md) |
| Ability Set | Abilities and effects given together | [Gameplay Framework](../gameplay/index.md) |
| Gameplay Effect | A change to attributes or tags: damage, a buff, a cooldown | [Gameplay Framework](../gameplay/index.md) |
| Attribute Set | Numbers an entity has: health, stamina, attack | [Gameplay Framework](../gameplay/index.md) |
| Calculation | A graph that works out a value, such as damage | [Gameplay Framework](../gameplay/index.md) |
| Gameplay Cues | Effects and sounds played for gameplay events | [Gameplay Framework](../gameplay/index.md) |
| Combo Graph | Which move can follow which | [Combos](../gameplay/combos/index.md) |

## AI

| Type | Is | More in |
| --- | --- | --- |
| State Tree | An AI's behaviour, as states and the moves between them | AI chapter |
| State Tree Node | A reusable task or condition for state trees | AI chapter |
| AI Sense | How an AI sees, hears or otherwise notices | AI chapter |
| Team Settings | Who is friend and who is foe | AI chapter |
| Targeting Presets | How an ability or an AI picks targets | [Gameplay Framework](../gameplay/index.md) |

## Scripts

| Type | Is | More in |
| --- | --- | --- |
| Script | A node graph that runs on an entity | Scripts chapter |
| Move Graph | Custom movement, as a node graph | Movement chapter |

## Other

| Type | Is |
| --- | --- |
| Colors | Named colours, shared by the editor's UI |
| Prefab | An entity: objects and components. A file of its own in `ldlib2/assets/es/prefabs/`, made with **File → New** rather than in Resources |
