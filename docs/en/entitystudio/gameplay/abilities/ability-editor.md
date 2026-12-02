# The Ability Editor

Double-clicking a **Gameplay Ability** opens it in an editor of its own: the graph, which says what the ability does, and the **Details** pane, which says what the ability is, when it may start, what it blocks, what it costs and where it runs. This page covers the layout and every row of **Details**.

## Opening One

1. Resources → **Gameplay Abilities** → **Gameplay Ability**, and pick your own folder (**global**, or one you added).
2. Right-click empty space → **Add a New Resource**. Right-click the new asset → **Rename**, and name it: the name is the ability's id.
3. Double-click it.

## The Layout

<figure><img src="/assets/entitystudio/gameplay/ability-editor-layout.webp" alt="my_attack open in its tab, titled my_attack * after an unsaved edit: the Ability Graph pane on the left, about three quarters of the width, with Event Activate Ability, Play Montage And Wait and its three End Ability nodes, the line trace and what feeds it, and the nodes that apply my_damage and my_poison; the Details pane on the right with its six groups folded"><figcaption><code>my_attack</code> in its tab: the graph on the left, <b>Details</b> on the right, and <code>*</code> on the tab after an unsaved edit.</figcaption></figure>

| Part | |
| --- | --- |
| The tab | The ability's name, with `*` while it has unsaved changes. Closing it with unsaved changes asks first: save, or close without saving |
| **Ability Graph** (left) | The graph, about three quarters of the width. A new ability starts with **Event Activate Ability** in it. See [The Ability Graph](./ability-graph.md) |
| **Details** (right) | The ability's own settings, always the ability's, whatever node is selected. Drag the border between the two panes to resize them |
| **Save** | In the bar above the graph. Writes the graph and **Details** together: an edit on either side lights it up |

A body that was granted the ability before you saved keeps the version it was granted. Run `/es reload`, which builds every worn prefab again from its saved file, to give it the saved one (see [After You Change a Prefab](../../prefabs/in-the-world.md#after-you-change-a-prefab)). <!-- check: verify in game whether a saved ability reaches a body already granted it, or only after /es reload -->

## The Details Pane

<figure><img src="/assets/entitystudio/gameplay/ability-details.webp" alt="my_attack's Details pane in two columns, every group open and numbered: 1 Tags with Asset Tags ability.attack, 2 Activation and 3 Triggers on the left; 4 Other Abilities, 5 Costs and Cooldown with Cost es:stamina_cost, Parameters data.cost 4, Cooldown Seconds 0.5 and Cooldown Tags cooldown.my.attack, and 6 Advanced on the right"><figcaption><code>my_attack</code>'s <b>Details</b> with the cost and cooldown of Costs and Cooldowns, every group open: 1 to 3 on the left, 4 to 6 on the right.</figcaption></figure>

Six groups, in this order. Hover a group's title or a row's name for its tooltip. **Advanced** starts folded: most abilities keep its defaults.

| # | Group | Answers |
| --- | --- | --- |
| 1 | **Tags** | What the ability is, and what the body holds while it runs |
| 2 | **Activation** | Which tags the body must hold, or must not, for it to start |
| 3 | **Triggers** | What starts it without anybody naming it |
| 4 | **Other Abilities** | What it interrupts as it starts, and what it holds shut while it runs |
| 5 | **Costs and Cooldown** | What it spends, and how long until it may start again |
| 6 | **Advanced** | What it runs on, where it runs, and what a player's game may ask of it |

Every tag row opens the tag picker, see [Gameplay Tags](../tags.md).

### Tags

| Row | Default | What it does | Use it for |
| --- | --- | --- | --- |
| **Asset Tags** | Empty | What the ability *is*. They are what other abilities' **Cancel Abilities With Tag** and **Block Abilities With Tag**, and effects' **Block Abilities with Tags** and **Cancel Abilities with Tags**, match against. **Try Activate Abilities By Tag** finds abilities by them | `ability.attack` on an attack, `ability.dodge` on a dodge. The built-in stuns block and cancel abilities tagged under `ability.attack`, `.skill`, `.dodge`, `.block` and `.parry`: an ability with none of these still starts while stunned, see [Built-in Effects and Formulas](../built-ins/effects.md#crowd-control). A dead body starts only abilities tagged `ability.death` |
| **Activation Owned Tags** | Empty | Held by the body for as long as the ability runs, and taken back however it ends | One ability holding off others without either knowing about the other: a cast holds `state.casting`, and every ability with `state.casting` in its **Activation Blocked Tags** waits for it |

### Activation

| Row | Default | What it does |
| --- | --- | --- |
| **Activation Required Tags** | Empty | The body must hold every one of these for the ability to start |
| **Activation Blocked Tags** | Empty | The body must hold none of these. Checked before **Activation Required Tags** |

Both are checked only as the ability starts. Losing a required tag halfway through does not end a run; an effect's **Cancel Abilities with Tags** or a trigger with **Owned Tag Present** does that.

### Triggers

| Row | Default | What it does |
| --- | --- | --- |
| **Ability Triggers** | Empty | What starts the ability without anybody naming it: one row per way in, each a **Trigger Tag** and a **Trigger Source** (**Gameplay Event**, **Owned Tag Added** or **Owned Tag Present**). An event that matches several rows starts it once. See [Triggers](./granting-and-activation.md#triggers) |
| **Combo Graph** | None | The moves the ability plays one after another as presses come in, see [Combos](../combos/index.md). Such an ability commits itself as its first move starts: its **Cost** and cooldown are checked on the first press and paid once for the whole combo |
| **Source Required Tags** | Empty | When an event starts the ability, whoever caused it must have held all of these: read from the event's **Instigator Tags** |
| **Source Blocked Tags** | Empty | The same, none of these |
| **Target Required Tags** | Empty | When an event starts it, whoever the event happened to must have held all of these: read from the event's **Target Tags** |
| **Target Blocked Tags** | Empty | The same, none of these |

The four source and target rows matter only for a start by an event. A start by a key, a script or a command skips them.

::: warning A trigger row with no tag is dropped
A row added with **+** and left without a **Trigger Tag** is removed, without a word, when you save.
:::

### Other Abilities

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Cancel Abilities With Tag** | Empty | As this ability starts, abilities already running whose **Asset Tags** match are interrupted | The run that is starting is spared, but other runs of the same ability are cancelled like any other: an attack that names its own tag here cuts its previous swing short |
| **Buffer When Outside a Window** | 0 | Seconds, 0 to 5: how long a press waits for the interruptible window of what it would cancel, see [Cancels and Buffering](../combos/cancels-and-buffering.md) | Only that refusal waits: one for a cooldown, a cost or a tag is final |
| **Block Abilities With Tag** | Empty | While this ability runs, abilities whose **Asset Tags** match may not start, this ability included | Blocks until the run ends. To let the next swing in during the recovery, call **Set Should Block Other Abilities** off in the graph, see [Ending](./ability-graph.md#ending) |

Cancel is about what is already running, block about what would start next: an attack usually wants both.

### Costs and Cooldown

| Row | Default | What it does |
| --- | --- | --- |
| **Cost** | None | An effect applied to the body by **Commit Ability** (or, with a **Combo Graph**, as the first move starts), such as `es:stamina_cost`. Under it, the line **This effect reads:** lists the numbers the effect reads, with a **Fill In** button for each one not given yet, and **Parameters** holds the numbers: one row per number, a **Tag** and a **Value** |
| **Additional Costs** | Empty | More cost effects, each with its own **Effect**, **This effect reads:** line and **Parameters**. Every cost is checked before the ability starts and every one is paid together on commit |
| **Cooldown Seconds** | 0 | How long the cooldown lasts, handed to the cooldown effect as `data.duration`. 0 leaves the cooldown effect's own length |
| **Cooldown Tags** | Empty | Held by the body for as long as the cooldown lasts. The ability may not start while the body holds any of them; two abilities with the same tag share one cooldown |
| **Cooldown Check** | Hidden | A yellow line, shown only when nothing would ever be cooling down: *"No cooldown tag: nothing is cooling down by this, so the seconds alone never stop it starting again. Give it a Cooldown Tag above."* |
| **Custom Cooldown Effect** → **Effect** | Empty, folded | An effect of your own whose duration is the cooldown, for what the two rows above cannot say. **Cooldown Seconds** and **Cooldown Tags** are still handed to it. Its **This effect reads:** line shows what it reads |

How checking and paying work, the built-in cost effects and the cooldown in detail: [Costs and Cooldowns](./costs-and-cooldowns.md).

### Advanced

| Row | Default | What it does |
| --- | --- | --- |
| **Instancing Policy** | **Instanced Per Execution** | What each start runs on. See [Two Kinds of Instance](#two-kinds-of-instance) |
| **Net Execution Policy** | **Local Predicted** | Which copies run it: **Local Predicted**, **Local Only**, **Server Initiated**, **Server Only**. See [Where It Runs: Net Execution Policy](./index.md#where-it-runs-net-execution-policy) |
| **Net Security Policy** | **Client or Server** | What a player's game may ask of it on the server, below |
| **Server Respects Remote Ability Cancellation** | On | The server's run ends when the player's run ends or cancels. Off, the server's run finishes on its own terms whatever the player's game did |
| **Retrigger Instanced Ability** | Off | For **Instanced Per Actor** only: starting it while it runs (by a trigger, a script or a command; a key press is not a start) ends the running one and starts again. Off, the second start is refused |
| **Replicate Input Directly** | Off | While it runs, the player's game tells the server of every press and release of the ability's input, so the server's run hears them too. Off, **Wait Input Press** and **Wait Input Release** still send what they wait for |

| **Net Security Policy** | The server refuses |
| --- | --- |
| **Client or Server** | Nothing |
| **Server Only Execution** | A player's game asking to start it |
| **Server Only Termination** | A player's game asking to end or cancel it |
| **Server Only** | Both |

## Two Kinds of Instance

| **Instancing Policy** | Each start | Variables | Started again while it runs (a trigger, a script, a command) |
| --- | --- | --- | --- |
| **Instanced Per Execution** | A fresh run of its own | Start from their defaults every time | A second run starts beside the first |
| **Instanced Per Actor** | The grant's one instance, made as it is granted, runs again | Keep their values from the last run | Refused, unless **Retrigger Instanced Ability** ends the running one and starts over |

::: tip A key pressed again starts nothing
A press of the grant's input while it runs is not a start: the running run is told of it (a **Wait Input Press** hears it), whatever the policy. Clicking during a swing never starts a second swing. Only a trigger, a **Try Activate** node or `/es ability activate` starts a second run of an **Instanced Per Execution** ability; to stop that, put the ability's own asset tag in **Block Abilities With Tag** (`ability.attack` on `my_attack`), or switch it to **Instanced Per Actor**.
:::

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The ability starts while the body is stunned | It has no asset tag under `ability.attack`, `.skill`, `.dodge`, `.block` or `.parry`, which the built-in stuns block |
| A cooldown is set and never stops anything | **Cooldown Seconds** without **Cooldown Tags**: the yellow **Cooldown Check** line says so |
| Every other ability stays blocked after one ran | Its run never reached **End Ability**: it is still running, holding its blocks and **Activation Owned Tags** |
| An ability triggered by an event never starts on a player | It is **Local Predicted** and the event is sent only on the server, see [Triggers](./granting-and-activation.md#triggers) |
| Edits do not show in the game | Not saved (`*` on the tab), or the body was granted the old version: `/es reload` |
