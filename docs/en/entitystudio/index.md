# EntityStudio

EntityStudio (ES) lets you make custom entities inside the game: import a model, give it animations, movement, abilities and AI in an editor, and what you build is an entity you can spawn in the world.

<figure>
<img src="/assets/entitystudio/getting-started/editor-overview.webp" alt="The EntityStudio editor with a player model open">
<figcaption>The editor with the model from the Getting Started tutorial open.</figcaption>
</figure>

## What You Can Make

| You want | ES gives you |
| --- | --- |
| A creature or character with its own model | Model import (glTF), skeletons, materials |
| Animation that reacts to what it does | Animation clips, animation blueprints, state machines, blend spaces |
| Its own way of moving | Movement modes, input, cameras |
| Attacks, skills, health and damage | An ability system with tags, attributes and effects |
| Enemies and companions that think | Navigation, perception and state trees |
| A new body for the player | Wear any prefab on the player or on a vanilla mob |

## Where to Start

| You are | Read |
| --- | --- |
| New to ES | [Getting Started](./getting-started/), then the tutorial [Your First Entity](./getting-started/first-entity.md) |
| Done with the tutorial | [Editor](./editor/): every part of the editor, and trying prefabs in a sandbox |
| Building your own characters | [Assets and Import](./assets-and-import/), [Entities and Prefabs](./prefabs/), then [Animation](./animation/) |
| A mod developer | [Installation](./getting-started/installation.md#for-mod-developers), then [Core Concepts](./getting-started/core-concepts.md) |
| Coming from Unity or Unreal | [Coming from Other Engines](./getting-started/coming-from-other-engines.md) |

::: info Built on LDLib2 and Photon
The editor framework, the Resources panel and the UI come from [LDLib2](../ldlib2/); effects come from [Photon2](../photon2/). ES pages link there where they rely on them.
:::
