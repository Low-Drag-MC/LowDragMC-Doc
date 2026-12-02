# Granting and Activation

An ability does nothing until a body is **granted** it, and then nothing until something **starts** it. This page covers every way to give a body an ability (the **Ability System** component's rows, **Ability Sets**, effects, scripts), every way to start one (input tags from your input actions, input ids, triggers, scripts, commands), what is checked before it starts, and gameplay events. The example moves `my_attack` into an ability set, `my_kit`.

```mermaid
flowchart LR
    R["Abilities row or Ability Set"] --> G["Grant on the body"]
    K["Key with input tag"] --> S["Start"]
    T["Trigger"] --> S
    N["Script or command"] --> S
    G --> S
    S --> C["Gates checked"]
    C --> E["Graph runs"]
```

## Ways to Grant

| How | Where | When it is granted | Taken away |
| --- | --- | --- | --- |
| The **Ability System**'s **Abilities** rows | The component, on the prefab | As the body loads, at level 1 | With the body |
| An **Ability Set** in the **Ability System**'s **Ability Sets** | An asset shared by many prefabs, with effects that come with it | As the body loads, at level 1 | With the body |
| An effect with a **Grant Gameplay Abilities** component | The effect, see [Effect Components](../effects/components.md). Each row has its own **Input ID** and **Input Tags**, as a grant row has: a key starts the ability only through them | While the effect is on | As its removal policy says |
| **Give Ability** in a script | Any script, on the server | When the node runs | **Clear Ability** |
| `/es ability grant <targets> <ability>` | The chat | At once, for testing | Not by command |

Grants are made by the server alone; the player's game is told of its own body's grants. A script's **Give Ability** on a player's game does nothing.

### The Ability System's Rows

The **Ability System** component (Add Component → **Gameplay** → **Ability System**) has two rows for abilities. Both are lists that cannot be reordered.

| Row | Each entry | What it does |
| --- | --- | --- |
| **Abilities** | A **Grant**: **Ability**, **Input ID**, **Input Tags** | Grants the ability as the body loads |
| **Ability Sets** | An **Ability Set** asset | Grants every row of the set, then puts on its effects |

| A **Grant**'s row | Default | What it does |
| --- | --- | --- |
| **Ability** | Empty | The **Gameplay Ability** granted |
| **Input ID** | -1 | A number **Press Input ID** and **Release Input ID** name, from -1 to 255. -1 is none. No key presses an input id by itself |
| **Input Tags** | Empty | The input tags that start it, such as `input.attack`: an input action carrying one of them, pressed, starts the ability. See [Input Tags](#input-tags) |

The same ability in two rows is two grants. Each starts on its own, so one key bound to both starts it twice.

### Ability Sets

An **Ability Set** is a list of grants and effects that travel together: a character's kit, a weapon's moves. Resources → **Gameplay Abilities** → **Ability Set**; it opens in a tab of its own, with **Save**.

| Row | Each entry | What it does |
| --- | --- | --- |
| **Abilities** | A **Grant**, as above | Granted in this order, each at level 1. Several rows may share an input: pressing it starts every one of them that is not running |
| **Effects** | An **Effect**, its **This effect reads:** line (none for an effect that reads nothing) and its **Parameters** | Put on the body after the abilities, at level 1, and taken off with the set. A regeneration such as `es:stamina_regen`, a passive, a rule that should always hold. An instant effect happens once and is not taken back |

The **Ability System** has no row for effects of its own: what a body should always carry goes in an ability set's **Effects**.

### From a Script

These are in the node menu's **Abilities** folder. They do something only on the server; on a player's game they are skipped.

| Node | Pins | What it does |
| --- | --- | --- |
| **Give Ability** | **Ability Class**, **Level**, **Input ID** (-1) | Grants the ability. Returns the grant's handle, 0 when nothing was granted |
| **Give Ability And Activate Once** | The same | Grants it, starts it, and takes the grant away when that run ends: a scroll, a shrine's blessing. If it cannot start now, it is not granted at all. Refused for a **Local Only** ability |
| **Clear Ability** | **Handle** | Takes the grant away. A run still going is ended, not cancelled |
| **Clear All Abilities** | | Every grant on the body |
| **Clear All Abilities With Input ID** | **Input ID** | Every grant with that input id |

## Example: Moving `my_attack` into an Ability Set

[Your First Ability](../first-ability.md) granted `my_attack` on the **Ability System**'s own **Abilities** row. The rest of the chapter gives `my_character` more abilities and some effects it should always carry, so they go into one set, `my_kit`.

<figure><img src="/assets/entitystudio/gameplay/ability-set.webp" alt="my_kit open in its tab, Saved: Abilities with one Grant row, Ability my_attack, Input ID -1, Input Tags input.attack; Effects with one row, Effect my_no_fall and an empty Parameters list"><figcaption><code>my_kit</code> after step 4: one grant and one effect. <code>my_no_fall</code> reads no parameters, so no line lists any under it and <b>Parameters</b> stays empty.</figcaption></figure>

1. Resources → **Gameplay Abilities** → **Ability Set**, your folder → right-click empty space → **Add a New Resource**, rename it `my_kit`, double-click it.
2. **Abilities** → **+**. In the new **Grant**: **Ability** `my_attack`, **Input Tags** `input.attack`. Leave **Input ID** at -1.
3. **Effects** → **+**. **Effect** `my_no_fall`, from [Example: No Fall Damage](../vanilla-health-and-damage.md#example-no-fall-damage). It reads no parameters, so **Parameters** stays empty.
4. **Save**.
5. Open `my_character`, select the root, and in its **Ability System**: **Ability Sets** → **+** → `my_kit`. Then in **Abilities**, remove the `my_attack` row. Save the prefab, and run `/es reload` in the world.

| Why | |
| --- | --- |
| A set, not more component rows | Effects the body should always carry can only go in a set. One set can also be shared by several prefabs, and changed in one place |
| `my_no_fall` in **Effects** | It is on from the moment the body loads, without `/es effect apply` |
| Remove the old row | Both left in place are two grants of `my_attack`: one left click starts both runs at once, and `/es ability list @s` lists it twice |

In the world, a left click in third person swings as before, and **F3 + E** lists `my_no_fall` under **Effects** from the moment you load (a fall costs nothing with it; to see it at work, wear `my_character` as **Skin**, see [Example: No Fall Damage](../vanilla-health-and-damage.md#example-no-fall-damage)). `/es ability list @s` lists `my_attack` once, by its short name: `my_attack (LOCAL_PREDICTED - CLIENT_OR_SERVER)`. <!-- check: verify in game what two grants of my_attack on one key look like (the second run's Play Montage And Wait, Stop All Montages on, should cut the first run's swing short before its Hit, so one swing and one hit show) -->

[Costs and Cooldowns](./costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina) adds `es:stamina_regen` and a dodge to `my_kit`.

## Ways to Start

| How | Starts it | Typical use |
| --- | --- | --- |
| [Input tags](#input-tags) | An input action carrying the tag starts triggering on the player's game | Everything a player presses. Recommended |
| [Input ID](#input-id) | **Press Input ID** in a script | A key handled by a script of your own |
| [Triggers](#triggers) | A gameplay event, or the body gaining a tag | Reactions: a death, a hit reaction, "while stunned" |
| [By name or tag](#by-name-or-tag-from-a-script) | **Try Activate Ability By Class**, **Try Activate Abilities By Tag**, **Try Activate Ability** | An AI, a script that decides when |
| A combo graph | The presses its moves take | A string of moves on one ability, see [Combos](../combos/index.md) |
| `/es ability activate <targets> <ability>` | The chat | Testing. A combo ability is refused, with a line saying it starts from a press: see [Combos](../combos/index.md#how-it-hangs-off-an-ability) |

However it is started, an ability runs where its **Net Execution Policy** says, see [Where It Runs: Net Execution Policy](./index.md#where-it-runs-net-execution-policy). Started on the server, a **Local Predicted** ability of a player's body is handed to that player's game to run.

### Input Tags

This is how the keys from the input chapter reach an ability. An **Input Action** has an **Input Tags** row (see [Input Tags](../../movement/input/input-actions.md#input-tags)); a grant has **Input Tags** too. When the two share a tag, the key starts the ability.

```mermaid
flowchart LR
    K["Left click"] --> X["Input Context my_combat"]
    X --> A["Action es_attack"]
    A --> T["Tag input.attack"]
    T --> S["Ability System"]
    S --> G["Grant with input.attack"]
    G --> M["my_attack starts"]
```

| Step | Where | What happens |
| --- | --- | --- |
| The action starts triggering | The player's game | Its tags go down on the Ability System of the body the player steers, in the same frame |
| A grant whose **Input Tags** hold that exact tag | The player's game | Not running: it is started. A **Local Predicted** ability runs on the player's game at once; a **Server Initiated** or **Server Only** one is asked of the server. Already running: it is told of the press, which **Wait Input Press** hears, and nothing new starts, whatever its **Instancing Policy** |
| The action stops triggering | The player's game | The tag comes up: a running grant is told, which **Wait Input Release** hears. A release never starts anything |

| Rule | |
| --- | --- |
| The match is exact | `input.attack.heavy` does not start a grant on `input.attack`, nor the other way round |
| `state.ability_input_blocked` | While the body holds it, a press starts and tells nothing. A release is still told to a running grant, so nothing waits on a key that is up |
| `input.confirm` and `input.cancel` | While something waits for a confirm or a cancel (**Wait Confirm Cancel**, a targeting actor), they go to that instead of starting abilities |
| Without a player | An AI or a script presses a tag with **Press Input Tag** and **Release Input Tag**; **Is Input Tag Held** asks whether it is down |
| Two actions, one tag | Both press the same tag; it comes up when the last of them stops |

The eight built-in fighting actions already carry their tags: **Attack** (`es_attack`) `input.attack`, **Heavy Attack** `input.attack.heavy`, **Skill** `input.skill`, **Dodge** `input.dodge`, **Block** `input.block`, **Interact** `input.interact`, **Confirm** `input.confirm`, **Cancel** `input.cancel`. None is bound to a key by default: bind them in a context of your own, as `my_combat` binds the left click to **Attack** in [Example: the Left Click in Third Person](../../movement/input/input-contexts.md#example-the-left-click-in-third-person). Or add a tag to an action of your own, as the dodge does with `my_dash` in [Example 2: A Dodge with a Cooldown](./costs-and-cooldowns.md#example-2-a-dodge-with-a-cooldown).

### Input ID

A grant's **Input ID** is a number. No key presses it: a script calls **Press Input ID** and **Release Input ID** with the number, and every grant with that id is started or told, as an input tag would. Use input tags unless a script of yours already handles the key.

### Triggers

An ability with **Ability Triggers** rows starts by itself when what a row names happens. Nothing has to know the ability exists: granting it is enough.

| **Trigger Source** | Starts it when | Ends it | The tag |
| --- | --- | --- | --- |
| **Gameplay Event** (default) | A gameplay event with the **Trigger Tag** is sent to the body | Its own graph | Matched with the tags under it: an event `event.hit.critical` starts an ability triggered by `event.hit` |
| **Owned Tag Added** | The body gains the tag | Its own graph: losing the tag does not end it | |
| **Owned Tag Present** | The body gains the tag | Cancelled when the body loses the tag | |

| Inside the graph | |
| --- | --- |
| The entry | **Event Activate Ability From Event**, with the **Event Data**, when the graph has it; otherwise **Event Activate Ability** |
| The event | **Get Triggering Event Data**. A tag trigger hands over an event named by the tag, with the body as instigator and target and the tag's count as **Event Magnitude** |
| The last word | A **Should Ability Respond To Event** entry is asked before anything else, see [Entries and Answers](./ability-graph.md#entries-and-answers) |

::: warning Where a trigger fires follows the Net Execution Policy
A **Local Predicted** or **Local Only** ability is started by its trigger only on the side that steers the body: for a player, their own game. **Server Initiated** and **Server Only** ones only on the server. So an event only the server sends, such as `event.death` or `event.kill`, never starts a **Local Predicted** ability on a player's body: make that ability **Server Initiated** or **Server Only**.
:::

### By Name or Tag from a Script

In the node menu's **Abilities** folder, usable from any script.

| Node | Pins | Starts |
| --- | --- | --- |
| **Try Activate Ability By Class** | **Ability To Activate**, **Allow Remote Activation** (on) | The grant of that ability. A body granted it twice starts the first grant |
| **Try Activate Abilities By Tag** | **Gameplay Tag Container**, **Allow Remote Activation** (on) | Every grant whose **Asset Tags** carry all of the tags and whose tag requirements hold now: `ability.attack` starts whichever attack may start |
| **Try Activate Ability** | **Handle**, **Allow Remote Activation** (on) | The grant **Give Ability** handed back |

Each returns whether it started, or was sent to the side that runs it. With **Allow Remote Activation** off, an ability that runs on the other side is refused instead of sent. A start by name skips the **Source** and **Target** tag rows, which only an event fills.

## What Is Checked Before It Starts

Before the graph runs, these are asked in this order. The first one that fails refuses the start, and nothing in the graph runs.

| # | Check | Refused when | Said in the debugger |
| --- | --- | --- | --- |
| 1 | The Ability System | It is switched off | its ability system is switched off |
| 2 | The copy | It is another player's copy of the body, which never runs abilities | not this copy's to run |
| 3 | **Net Security Policy** | A player's game asks, and the policy refuses that | only the server runs it |
| 4 | Inhibited | **Set User Ability Activation Inhibited** is on | the user's ability activation is inhibited |
| 5 | Death | The body holds `state.dead`, and the ability is not tagged `ability.death` | the body is dead |
| 6 | Cooldown | The body holds one of its cooldown tags | on cooldown |
| 7 | Cost | It cannot pay a cost | cannot afford the cost |
| 8 | Tags | In this order: its **Asset Tags** blocked by a running ability or by an effect; the body holds an **Activation Blocked Tags** tag; the event's source or target holds a blocked tag; a required tag is missing | blocked by another ability, blocked by an effect, tag requirements not met, … |
| 9 | Input | Its **Input ID** is blocked | its input is blocked |
| 10 | Interruptible windows | What it would cancel is outside an interruptible window that lets it, see [Cancels and Buffering](../combos/cancels-and-buffering.md) | what it would cancel is outside the windows that let it |
| 11 | **Can Activate Ability** | The graph's own **Can Activate Ability** entry answers false | its Can Activate Ability said no |

| Also | |
| --- | --- |
| Started by an event | **Should Ability Respond To Event** is asked first, before all of these |
| **Instanced Per Actor**, already running | Refused after the checks, unless **Retrigger Instanced Ability** is on: then the running one is ended and it starts again. This is a start by a trigger, a script or a command: a key press on a running grant is not a start, see [Input Tags](#input-tags) |
| On a player's body | The player's game checks first, then the server checks again with what it knows. A refusal on the server undoes the player's run |

To see why an ability will not start, open `/es debugger` on the body: its **Abilities** list gives the first reason for each ability that cannot start now. See [Debugging the Gameplay Framework](../debugging.md#_4-abilities).

## Gameplay Events

A **gameplay event** is a message to a body: a tag naming what happened, and data about it. It starts the abilities triggered by its tag and wakes the **Wait Gameplay Event** tasks waiting on it.

| **Event Data** field | Holds |
| --- | --- |
| **Event Tag** | What happened |
| **Instigator** | Who caused it |
| **Target** | Who it happened to |
| **Event Magnitude** | A number: how hard, how far, how many |
| **Instigator Tags** | What the cause was: an attack's own tags |
| **Target Tags** | What the one it happened to held at that moment |
| **Context Handle** | Where it came from, the hit included |
| **Target Data** | Who and where |
| **Optional Object**, **Optional Object 2** | Anything else the sender wants to hand over |

Build one with **Make Gameplay Event Data**, read one with **Break Gameplay Event Data**.

| Sending | |
| --- | --- |
| **Send Gameplay Event To Actor** (node menu → **Abilities**) | **Actor** (unwired: this script's body), **Event Tag**, **Payload**. From any script. A body without an Ability System hears nothing, and the log says so once |
| **Send Gameplay Event** | The ability's own: to the body the ability runs on. How one ability starts another of its body's |
| An empty **Instigator** or **Target** | Filled in: the instigator with the sender's body, the target with the body told |
| The order | The abilities the event triggers start first, then the waiting tasks are told |

| Events ES sends by itself | To | When |
| --- | --- | --- |
| `event.death` | The body that died, when it has an Ability System | It dies. **Instigator** is the killer, **Event Magnitude** the killing blow |
| `event.kill` | The killer, when it has an Ability System | It killed another body, with an Ability System or without: a vanilla zombie counts. **Target** is the body that died, **Event Magnitude** the killing blow |
| `event.poise.broken` | The body | Its poise breaks |

These are sent on the server. A body without an Ability System that dies, such as a vanilla zombie, has no `event.death` of its own, but its killer still gets `event.kill`, whether a blow or an effect's damage killed it. `event.hit.taken` and the other `event.hit.*` tags are sent only by attack windows that name them, covered in the combat chapter.

## Pitfalls

Whether a tag under the one named counts differs: **Input Tags** no, a **Gameplay Event** trigger yes, **Wait Gameplay Event** no by default. See the warning on [Conditions on Tags](../tags.md#conditions-on-tags).

| Symptom | Cause |
| --- | --- |
| The key does nothing | No grant has that exact input tag; the action carries no tag; the context binding the key is not live (`my_combat` is third person only); the body holds `state.ability_input_blocked`; or a check refused it, see the debugger |
| `/es ability list` shows the ability twice | It is granted twice, on the **Abilities** row and in a set, or in two sets: one press starts both grants |
| A triggered ability never starts on a player | It is **Local Predicted** and the event is sent only on the server, or the tag is one the player's game never sees |
| **Give Ability** does nothing | It ran on a player's game: grants are the server's |
| A death ability never starts | It is not tagged `ability.death` (a dead body starts nothing else), or it is **Local Predicted** on a player |
