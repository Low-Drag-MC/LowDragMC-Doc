# Abilities

An **ability** is something a body does when asked: a swing, a dodge, a spell, a death. It is an asset with a graph in it. A key, an event or a script asks it to start; its cooldown, cost and tags are checked first; then its graph plays montages, waits, finds targets and applies effects, until the graph itself ends it. This page shows the life of an ability, the asset, which side of the game runs what, and which page covers each part.

## The Life of an Ability

```mermaid
flowchart LR
    G["Granted"] --> A["Asked to start"]
    A --> C["Gates checked"]
    C --> E["Event Activate Ability"]
    E --> M["Commit Ability"]
    M --> T["Tasks wait"]
    T --> X["End Ability"]
    X --> O["Event On End Ability"]
```

| Step | What happens | Covered in |
| --- | --- | --- |
| Granted | The body's **Ability System** holds a grant: the ability, its level, and the input that starts it. Grants are made on the server | [Granting and Activation](./granting-and-activation.md) |
| Asked to start | A key whose input action carries the grant's input tag, a trigger, a script node, or a command | [Granting and Activation](./granting-and-activation.md) |
| Gates checked | Cooldown, cost, tags, in a fixed order. A refused start runs nothing | [What Is Checked Before It Starts](./granting-and-activation.md#what-is-checked-before-it-starts) |
| **Event Activate Ability** | The graph runs from its entry | [The Ability Graph](./ability-graph.md) |
| **Commit Ability** | The cost is paid and the cooldown starts. Until then nothing is spent | [Costs and Cooldowns](./costs-and-cooldowns.md) |
| Tasks | **Play Montage And Wait**, **Wait Delay**, **Wait Gameplay Event**…: the graph waits for something and goes on when it happens | [Ability Tasks](./tasks.md) |
| **End Ability** or **Cancel Ability** | The run is over: its tasks are cancelled, its **Activation Owned Tags** taken off, its blocks lifted | [The Ability Graph](./ability-graph.md#ending) |
| **Event On End Ability** | Runs once, however it ended, with **Was Cancelled** | [The Ability Graph](./ability-graph.md#entries-and-answers) |

::: warning Two things the graph does not do for you
Reaching **Event Activate Ability** does not commit: an ability that never calls **Commit Ability** never pays and never cools down (an ability with a **Combo Graph** is the exception: it commits itself as its first move starts). And the graph reaching its last node does not end it: until something calls **End Ability**, the ability stays running, keeps its **Activation Owned Tags**, and keeps blocking what its **Block Abilities With Tag** names. Wire every way a montage can finish (**On Completed**, **On Interrupted**, **On Cancelled**) into **End Ability**.
:::

## The Asset

| | |
| --- | --- |
| Where | Resources → **Gameplay Abilities** → **Gameplay Ability** |
| File | `<name>.es_ability.nbt`. The ability's id is the file's name: renaming the asset renames the ability |
| Making one | Right-click empty space → **Add a New Resource**. A new ability already holds an **Event Activate Ability** node |
| Editing it | Double-click: its own tab, the graph on the left, **Details** on the right, one **Save** for both. See [The Ability Editor](./ability-editor.md) |
| Built-in ones | None: ES ships no ready-made abilities. The **registered** folder lists abilities a mod registers in Java; they open read-only and cannot be copied, as their logic is code |

| An ability has | Set in | Page |
| --- | --- | --- |
| What it is, what it needs, what it blocks, its cost and cooldown, where it runs | The **Details** pane | [The Ability Editor](./ability-editor.md) |
| What it does | The graph: its entries, its own functions, every script node | [The Ability Graph](./ability-graph.md) |
| Waiting: montages, delays, events, input | Task nodes in the graph | [Ability Tasks](./tasks.md) |
| Who has it, and what starts it | The body's **Ability System** component, an **Ability Set** | [Granting and Activation](./granting-and-activation.md) |

## Two Sides: Predicted and Decided

Every game has a server, a single-player world included, and each player's game keeps its own copy of every body. When a player presses the key for an attack, their game does not wait for the server: it runs the ability at once. This is **prediction**. The request goes to the server under a **prediction key**; the server checks the gates itself, runs the same graph under the same key, and confirms. What the player's game already did under that key is matched with what the server does, not done twice.

```mermaid
flowchart LR
    K["Key pressed"] --> P["Player's game runs it"]
    P --> R["Request with key"]
    R --> S["Server checks gates"]
    S --> Y["Server runs it too"]
    S --> N["Server refuses"]
    N --> U["Player's run undone"]
```

| The server | Then |
| --- | --- |
| Agrees | Its run is filed under the player's key: the montage it plays, the cost and cooldown it applies, the cues it sends are recognised by the player's game as the ones it already has |
| Refuses (on cooldown there, cannot pay there, held a tag the player's game had not heard of yet) | Everything the player's game did under the key is taken back and its run ends. A montage it predicted fades out over 0.25 s |

Two rules to keep in mind while building one:

| Rule | Why it matters |
| --- | --- |
| An effect really lands only on the server | Attributes are the server's. The player's game may show its own guess on itself at once, but the zombie's health drops when the server's run applies the hit |
| Attributes change only through effects | There is no node that sets an attribute. Damage, a cost, a heal: each is an effect. See [Effects](../effects/index.md) |

### What Each Side Does

| | The player's game, at once | The server |
| --- | --- | --- |
| Plays a montage (**Play Montage And Wait**, **Play Anim And Wait**) | Yes | Yes, under the same key: the player's game does not play it twice |
| **Commit Ability**: the cost and cooldown on itself | Yes | Yes |
| **Activation Owned Tags** | Yes | Yes, and sent to everyone |
| Cues | Plays them at once | Plays none; sends them to the other players' games |
| Effects on itself and on bodies with an Ability System | Yes, as a guess | Yes: these are the real ones |
| Effects on bodies without an Ability System (a vanilla zombie) | No | Yes |
| **Give Ability**, **Clear Ability**, removing an effect | No | Yes |
| **Queue Layered Move** | No: it does nothing and says so once in the log | Yes |
| **Spawn Actor** | No | Yes |

The other players see the montage the server plays, through the body's Animation Blueprint, see [Multiplayer](../../animation/montages/multiplayer.md). To do something on one side only, branch the graph with **Has Authority** or **Is Locally Controlled**, see [Which Side Runs What](./ability-graph.md#which-side-runs-what).

A body nobody steers (a mob, a placed NPC) has no player's game in front of the server: the server is the side that steers it, and the ability runs once, there.

### A Player's Own Movement

A dodge or a dash the player presses is a montage the ability plays with **Play Montage And Wait**: the player's game plays it at once, the server plays the same montage under the same key, and each side moves the body by the same root motion. There is no delay and nothing to pull back. **Queue Layered Move** is not for this: in the player's run it does nothing, so the body would move only when the server's correction arrives. The dodge on **V** in [Costs and Cooldowns](./costs-and-cooldowns.md#example-2-a-dodge-with-a-cooldown) is built this way.

## Where It Runs: Net Execution Policy

Each ability says which copies run it, in its **Net Execution Policy** (Details → **Advanced**).

| **Net Execution Policy** | Runs | Use it for |
| --- | --- | --- |
| **Local Predicted** (default) | The player's game runs it at once and asks the server, which runs it too and may refuse, undoing the player's run | Anything a player presses: attacks, dodges, skills |
| **Local Only** | Only the side that steers the body. On a player's body, only their game: the server never runs it, so the effects it applies there do nothing | Something only that player's screen needs |
| **Server Initiated** | The server runs it first, then tells the player's game to run its copy | An ability started by something only the server sees, such as an event sent on the server, that the player should still see at once on their own game |
| **Server Only** | Only the server | Logic no player's game needs to run: a passive that answers `event.kill` |

::: warning A trigger only starts an ability where the policy runs it
A **Local Predicted** ability on a player's body is started by its trigger only on that player's game. An event sent only on the server never reaches it there, and the ability does not start. Make such an ability **Server Initiated** or **Server Only**. See [Triggers](./granting-and-activation.md#triggers).
:::

## Words Used in This Section

| Word | Means |
| --- | --- |
| Grant | An ability given to a body, with a level and the input that starts it. One body may hold two grants of the same ability |
| Run | One start of an ability, from **Event Activate Ability** to its end. An **Instanced Per Execution** ability may have several runs at once |
| Commit | Paying the cost and starting the cooldown, with **Commit Ability** |
| Task | A node that waits inside an ability: a montage, a delay, an event |
| Prediction key | The number a player's run and the server's run share, so the server's results are matched with the player's guesses |
| Steering side | The game that controls the body: the player's own game for a player's body, the server for everything else |

## In This Section

| Page | Covers |
| --- | --- |
| [The Ability Editor](./ability-editor.md) | The editor's layout and every row of the **Details** pane, the two kinds of instance |
| [Granting and Activation](./granting-and-activation.md) | Giving a body an ability, **Ability Sets**, every way an ability starts (input tags from the input chapter, triggers, scripts), the checks before it starts, gameplay events |
| [Costs and Cooldowns](./costs-and-cooldowns.md) | Checking and paying, cost effects, cooldowns, the testing switches; a swing that costs stamina and a dodge on a cooldown |
| [The Ability Graph](./ability-graph.md) | The entries, the ability's own functions, the Ability System nodes any script can use, which side runs what, what ends an ability |
| [Ability Tasks](./tasks.md) | Every task node: its pins, outputs and pitfalls |

A string of moves played by one ability (three swings on one key, a heavy finisher) is the next section, [Combos](../combos/index.md).

Starting out? [Your First Ability](../first-ability.md) builds `my_attack` from nothing before these pages take it apart. In Java: [Abilities and Cues in Java](../java/abilities.md).
