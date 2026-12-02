# Combos

A **combo** is a string of moves, one press after another: three swings on the left click, a heavy blow to finish, a charge you let go of. In ES a combo is a **Combo Graph** asset that one ability plays from the first press to the last move. This page explains the parts, how a graph hangs off an ability, how montages time it, who decides what in multiplayer, and which page covers each part.

<figure><img src="/assets/entitystudio/gameplay/combo-editor-my-light.webp" alt="The Combo Graph tab with my_light open: on the Graph pane the green Entry pill and the boxes Light1, Light2 and Light3 in a row, the way from the Entry to Light1 marked attack and the ways Light1 to Light2 and Light2 to Light3 marked attack [next]; Light2 selected, with an orange border; the Details pane on the right with its Move rows: Name Light2, Montage swing_back, Play Rate 1, Cancel Point Earliest (0.20 s on the montage), After Its Windows Nothing, Finisher off, Root Motion Mix Mode Override All, Turn During Root Motion Character Movement's Setting, and the Cost, Cooldown and Effects and Tags groups folded below"><figcaption><code>my_light</code> from <a href="./first-combo.html">Your First Combo</a>: the <b>Entry</b> pill, three moves and the ways on between them, <code>Light2</code> selected with its rows in <b>Details</b>.</figcaption></figure>

## The Parts

| Part | On the canvas | What it is |
| --- | --- | --- |
| **Combo Graph** | The whole tab | An asset: Resources → **Gameplay Abilities** → **Combo Graph**. Usually one per character's move set, so a way from one string into another is one more arrow |
| Move | A box | One montage to play, with its own name, cost, cooldown, tags and effects. The montage is played whole, from its start |
| Way on | A round marker on an arrow between two boxes | "This input, in this window of the move it leaves, goes on to that move". A box may have many; they are tried in **Order** |
| **Entry** | The pill | Where a string starts. Its ways say what a press starts while nothing is playing |
| **Combo Window** | A purple window on the move's montage | A named span of the montage. A way on that names it is taken only by a press inside it |
| **Combo Cancel Point** | A purple marker on the move's montage | Where the next move starts. A press taken before it waits for it; one taken after starts the next move at once |

```mermaid
flowchart LR
    E(["Entry"]) --> L1["Light1: swing"]
    L1 --> L2["Light2: swing_back"]
    L2 --> L3["Light3: swing"]
```

The graph above is `my_light` from [Your First Combo](./first-combo.md): the left click (`input.attack`) starts `Light1` from the **Entry**, and a click inside each swing's `next` window goes on to the following one.

## How It Hangs Off an Ability

A combo graph does nothing by itself. An ability names it in **Details** → **Triggers** → **Combo Graph**, and from then on that one ability plays the whole string.

```mermaid
flowchart LR
    P["First press"] --> G["Ability's gates checked"]
    G --> A["Ability starts"]
    A --> M["Move plays"]
    M --> N["Next press goes on"]
    N --> M
    M --> O["Last move plays out"]
    O --> X["Ability ends"]
```

| | What happens |
| --- | --- |
| The first press | Starts the ability, as any press of a grant's input does. The ability's own gates (cooldown, cost, **Activation Required Tags**, blocks) are checked here, once for the whole string |
| The ability's own graph | Runs first, from **Event Activate Ability**; then the combo starts at the move the **Entry**'s way names. A combo ability usually leaves **Event Activate Ability** wired to nothing: a montage played there is cut by the first move, and an **End Ability** there ends it before any move plays |
| The first move | Commits the ability as it starts: the ability's own cost is paid and its cooldown starts, once for the whole string. Its graph needs no **Commit Ability** |
| Every later press | Goes to the running combo, not to a new start. Only the graph judges it: the way's window, its **Required Tags** / **Blocked Tags**, and the next move's cooldown and **Cost** |
| Between moves | The ability does not end: the next montage simply takes over, under the same ability |
| The end | The last move plays out with nothing queued, and the ability ends. Or something cuts it: another montage over it, a dodge that cancels it, a stun |
| Per-move work | The ability's graph hears four entries: **Event On Combo Move Starting**, **Event On Combo Move Started**, **Event On Combo Move Notify** (a **Montage Notify** of the playing move, where damage goes), **Event On Combo Move Ended** |

The grant that starts the ability lists, in its **Input Tags**, every input tag the graph's ways use: `input.attack`, and `input.attack.heavy` once a heavy finisher joins. A combo hears presses only of the tags its grant lists. See [Granting and Activation](../abilities/granting-and-activation.md#input-tags).

::: warning `/es ability activate` does not start a combo
The command would start the ability with no press, so the combo would have no **Entry** way to take. It refuses a combo ability instead, saying it `is a combo ability and was not started`: `a combo ability starts from a press — use its key, or Try Activate Combo At`. Press the key, or start it at a named move with **Try Activate Combo At** from a script.
:::

Dodges, blocks and hit reactions stay abilities of their own. They cut a combo the way any ability cuts another: their **Cancel Abilities With Tag** names the combo ability's **Asset Tags**, and the montage's **Interruptible Window**s say when they may. See [Cancels and Buffering](./cancels-and-buffering.md).

## What Times It: Montages

The graph says which move follows which; the montages say when. Each move plays one montage, and the timing lives on that montage's own **Notifies** row:

| On the move's montage | Says | Page |
| --- | --- | --- |
| **Combo Window** | When a press counts for the ways that name it | [Montages for Combos](./montages-for-combos.md#combo-window) |
| **Combo Cancel Point** | Where the next move starts | [Montages for Combos](./montages-for-combos.md#combo-cancel-point) |
| **Montage Notify** | When the blow lands: the ability's graph hears it as **Event On Combo Move Notify** | [Montages for Combos](./montages-for-combos.md#damage-montage-notify) |
| **Interruptible Window** | When a dodge or a block may cut the move | [Cancels and Buffering](./cancels-and-buffering.md) |
| **Input Lock Window**, **Turn Window** | Whether the body may walk, jump or turn during the move | [Montages for Combos](./montages-for-combos.md#other-windows-inside-a-combo) |

Montage **sections** are not part of the graph: a move is a whole montage. A montage with sections plays its own section chain while its move is the one playing.

A 0.3 s swing with a `next` window from 0.05 s to the end and a cancel point at 0.2 s:

| A click at | Does |
| --- | --- |
| 0 – 0.05 s | Nothing: too early, and it is not kept for later |
| 0.05 – 0.2 s | Waits; the next move starts at 0.2 s |
| 0.2 – 0.3 s | Starts the next move at once |
| After the swing | The combo has ended with the swing: the click starts the string again from the **Entry** |

## A Press Through the Rules

Each press is judged against the graph, the move playing and where its montage's playhead is.

```mermaid
flowchart TD
    P["Press"] --> M["Move playing?"]
    M --> E["No: Entry's way starts a move"]
    M --> W["Own way, window open"]
    M --> K["Own key, no window open"]
    M --> X["Another key"]
    W --> C["Before cancel point: waits"]
    W --> N["After it, or Immediate: now"]
    K --> D["Windows not past: nothing"]
    K --> A["Windows past: After Its Windows"]
    X --> F["Entry's way at cancel point"]
```

| Case | What happens |
| --- | --- |
| Nothing playing | The **Entry**'s ways for that input, in **Order**: the first whose tags are met and whose move is not cooling down, and whose **Cost** the body can pay, starts its move. None: nothing starts |
| A way of the playing move takes the input, and its **Window** is open | Before the move's cancel point, it waits there and the next move starts at the cancel point. At or after it, at once. A way with **Immediate** on goes at once wherever the playhead is |
| One of the move's own keys (a key its own ways take, or the key the **Entry** starts it with), but no way can take it now | Nothing, until every window of those ways has closed and the cancel point has passed. After that, the move's **After Its Windows**: **Nothing**, **Back to Entry**, or **Itself (Loop)** |
| Another key | The **Entry**'s way for that key, starting at the playing move's cancel point: a heavy press during a light swing waits for the swing, then follows. Not out of a move marked **Finisher** |
| A second press while one waits | Nothing: only the first press queued for the cancel point counts |
| No way matches | Nothing; the move plays on, and when it plays out with nothing queued the combo ends |

That table is for a **Press**. Ways can also go on as a key is let go (**Release**, with a **Min Held**) or while it is still down (**Held**). All of it, with timelines: [How the Next Move Is Chosen](./choosing-the-next-move.md).

::: info An input tag is matched exactly
A way on `input.attack` is not taken by `input.attack.heavy`. A gameplay event sent as a press is the exception: it takes a way on its own tag or on a tag above it.
:::

## Who Decides What

On a player's body the combo is predicted, like any **Local Predicted** ability (the default): nothing waits for the server.

```mermaid
flowchart LR
    K["Click"] --> J["Player's game judges it"]
    J --> P["Next move plays at once"]
    J --> S["Server told"]
    S --> R["Server judges it again"]
    R --> Y["Agrees: same move"]
    R --> U["Refuses: move taken back"]
```

| Side | Does |
| --- | --- |
| The player's game | Judges each press from its own playhead, and plays the next move at once under a new prediction key. Tells the server which input, made where in which move, along which way |
| The server | Judges each of those presses again with the same rules, at the point the player's game says it was made, but with the tags and cooldowns the server's body holds. It allows 0.25 s for a player's playhead running ahead of its own, and must pick the same way |
| The server disagrees | A press still waiting for the cancel point is dropped and the move plays on. A move the player's game already started is taken back, and the combo ends |
| Other players' games | See the montages the server plays |
| A mob, a placed NPC, a server-run combo | No prediction: the server judges every press itself |

Details, the log lines and the debugger: [Multiplayer and Debugging](./multiplayer-and-debugging.md).

## What a Combo Graph Does Not Do

| It does not | Instead |
| --- | --- |
| Test attributes on a way | A way tests tags only (**Required Tags**, **Blocked Tags**), beside the next move's cooldown and **Cost**. Give a tag for what you need to test |
| Start a move at a montage section | A move is a whole montage, played from its start. Make one montage per move |
| Show which move is playing on the canvas | Read the ability's task line in **F3 + E** or `/es debugger` |
| Preview a string | The editor has no play button: try it in the game |

## Words Used in This Section

| Word | Means |
| --- | --- |
| Move | A box of the graph: one montage, played whole |
| Way on | An arrow's marker: an input that goes from one move (or the **Entry**) to another |
| String | Moves one after another from one start at the **Entry**: Light1, Light2, Light3 |
| Window | A **Combo Window** on a move's montage: when a press counts for the ways that name it |
| Cancel point | A **Combo Cancel Point** on a move's montage: where the next move starts |
| Queued | A press taken before the cancel point, waiting for it |
| Own key | A key the playing move's own ways take, or the key the **Entry** starts it with |
| Finisher | A move after which nothing but its own ways follow until it ends |

## In This Section

| Page | Covers |
| --- | --- |
| [Your First Combo](./first-combo.md) | A three-hit light combo on the left click, step by step on `my_character` |
| [The Combo Graph Editor](./combo-editor.md) | The tab, the canvas, every row of a move and of a way on |
| [How the Next Move Is Chosen](./choosing-the-next-move.md) | Press, **Release** and **Held**, windows, the cancel point, queuing, **Immediate**, **Order**, **After Its Windows**, **Finisher**, other keys; timelines |
| [Finishers, Holds and Charges](./finishers-and-charges.md) | A heavy finisher on its own key, on a hold, and as a charge you let go of |
| [Montages for Combos](./montages-for-combos.md) | What each move's montage needs, and the other windows inside a combo |
| [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md) | Per-move cooldowns and costs, **Start Effects**, the tags a move holds and cancels; the ability's own cost and cooldown |
| [Cancels and Buffering](./cancels-and-buffering.md) | A dodge that cuts the string, a press held until the recovery, crowd control |
| [Multiplayer and Debugging](./multiplayer-and-debugging.md) | Prediction and the server's judgement, combos run by the server, the debugger, the log, symptoms |
| [Combos in Java](../java/combos.md) | Building and registering graphs in code, the ability hooks |

Starting out? [Your First Combo](./first-combo.md) builds one from nothing. It needs `my_attack`'s pieces from [Your First Ability](../first-ability.md).
