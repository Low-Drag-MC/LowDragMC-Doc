# Loading and Preloading

Assets load the first time something uses them, then stay loaded. A large prefab spawned for the first time can make the game stutter while it loads; preloading moves that work earlier.

| When | ES loads |
| --- | --- |
| A prefab spawns or is worn for the first time | What it needs to appear |
| Right after that | What it only uses later (clips of moves not yet played, effects…), in the background |
| You run `/es preload` | Everything it uses, before anything spawns |

## Commands

<figure>
<img src="/assets/entitystudio/assets/preload-chat.webp" alt="The chat after /es preload es:my_first_entity">
</figure>

| Command | Does |
| --- | --- |
| `/es preload <prefab>` | Loads the prefab and everything it uses, and says how long it took |
| `/es preload unload <prefab>` | Lets go of a preloaded prefab |
| `/es preload` | What is preloaded, and what is waiting |
| `/es reload` | Builds every prefab in the world again from its saved file, after you change it |

Scripts can do the same with **Preload Prefab**, **Is Prefab Preloaded** and **Unload Prefab**.

## Configuration

**Preload On Spawn** (`preload.preloadOnSpawn`, on by default), in both the client and the server configuration, is the background loading after a first spawn. Turn it off to load only what is needed, when it is needed.
