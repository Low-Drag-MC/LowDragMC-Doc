# The Combo Graph Editor

Double-clicking a **Combo Graph** opens it in an editor tab of its own: a canvas of moves and the ways on between them, and a **Details** pane for whatever is selected. This page covers making a graph, the tab, every gesture on the canvas, and every row of a move and of a way on. What the rows do to a press, in time, is on [How the Next Move Is Chosen](./choosing-the-next-move.md).

<figure><img src="/assets/entitystudio/gameplay/combo-editor-layout.webp" alt="my_light open in its tab, three parts numbered: 1 the bar, with Save greyed and the status Saved; 2 the Graph pane, with the green Entry pill, Light1, Light2 and Light3 in a row joined by ways marked attack, attack [next] and attack [next], and Heavy below them, reached by a way marked heavy from the Entry and one marked heavy [next] from each light move; Light2 selected, with an orange border; 3 the Details pane with Light2's Move group open and Cost, Cooldown and Effects and Tags folded"><figcaption><code>my_light</code> after <a href="./finishers-and-charges.html">Finishers, Holds and Charges</a>, <code>Light2</code> selected: 1 the bar, 2 <b>Graph</b>, 3 <b>Details</b> (dragged a little wider than its 30 %, two of its groups folded).</figcaption></figure>

## Making One

1. Resources → **Gameplay Abilities** → **Combo Graph** (the last page of the group), and pick your own folder (**global**, or one you added).
2. Right-click empty space → **Add a New Resource**. Right-click the new asset → **Rename**: the name is how abilities find it.
3. Double-click it. It opens in a tab, holding only the **Entry** pill.

A graph does nothing until an ability names it: the ability's **Details** → **Triggers** → **Combo Graph**, picked or dragged from the Resources panel onto the row. See [Combos](./index.md) and the [Triggers](../abilities/ability-editor.md#triggers) rows.

One graph usually holds a character's whole move set, light string, heavy blow and charge together, so that a way from one string into another is one more arrow.

## The Tab

| Part | |
| --- | --- |
| The tab's title | The graph's name, with ` *` while it has unsaved changes. Double-clicking a graph that is already open brings its tab forward: one tab per graph |
| 1 The bar | **Save**, lit only while there is something to save, and the status **Saved** or **Unsaved changes**. A read-only graph shows **Read-only (built-in)** in yellow and **Create Editable Copy**, below |
| 2 **Graph** (left) | The canvas, 70 % of the width. Drag the border between the panes to resize them, from 30 % to 90 % |
| 3 **Details** (right) | The rows of the selected move or way on. Empty when nothing is selected, and when the **Entry** pill is: the pill has no settings |
| Closing | With unsaved changes, a dialog asks to save first |

Every edit is a step of the editor's **History**, undone with **Ctrl+Z** (see [History](../../editor/hierarchy-and-inspector.md#history)). A run of edits on one row (typing a number, browsing a picker) is one step. Undoing back to what was saved makes the tab clean again.

| Step in **History** | Made by |
| --- | --- |
| **Add Move** | **Add Move**, or a montage dropped on the canvas |
| **Rename Move** | **Rename Move**, or the **Name** row |
| **Delete Move** | **Delete Move** |
| **Move Box** | Letting go of a dragged box or pill |
| **Add Way On** | Dragging an arrow from one box to another |
| **Delete Way On** | **Delete Way On** |
| **Edit Combo Graph** | Any other row |

A saved graph reaches a body already granted its ability without `/es reload`: the next string plays it, on the player's game and on the server alike. Gameplay events follow it too: a **Press** way on a new input is heard by events on the grants already given, see [Keys and Gameplay Events](./choosing-the-next-move.md#keys-and-gameplay-events). A key is heard only if the grant's **Input Tags** list it.

## The Canvas

The canvas is the one state machines are drawn on (see [Adding, Linking, Deleting](../../animation/animation-blueprint/anim-graph/state-machines.md#adding-linking-deleting)), with moves for states.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-editor-gestures.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-editor-gestures.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-gestures.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-gestures.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>On an empty graph: <code>swing</code> dropped on, <b>Add Move</b>, a way pulled from the green-lit frame and one from the <b>Entry</b> pill, a box moved, <b>Delete Way On</b> and <b>Delete Move</b>, then the wheel and a drag on empty space.</figcaption>
</figure>

| To | Do |
| --- | --- |
| Add a move that plays a montage | Drag a montage from Resources → **Animation** → **Montage** onto the canvas. The box is named after the montage (`swing`; `swing 2` if a move has that name already), plays it, and is selected |
| Add an empty move | Right-click empty space → **Add Move**: a box named `Move` (then `Move 2`…) with no montage |
| Add a way on | Drag from a box's dark outer frame (it lights green under the mouse) to another box. The new way is selected, drawn grey and marked `?` until it has an **Input** |
| Add a way from the **Entry** | Drag from the **Entry** pill's frame to a box |
| Move a box | Drag its lighter inside. The **Entry** pill moves the same way |
| Select | Click a box, or a way's round marker: its rows appear in **Details**. Click empty space to clear it |
| Rename a move | Right-click it → **Rename Move**, or its **Name** row |
| Delete a move | Right-click it → **Delete Move**. Every way to and from it goes with it |
| Delete a way on | Right-click its marker → **Delete Way On** |
| Pan | Drag empty space, or drag with the middle button |
| Zoom | Mouse wheel. On opening, the whole graph is framed, never zoomed in past 1:1 |

| Not on this canvas | |
| --- | --- |
| A way from a move to itself | Refused. A move that starts over is **After Its Windows** → **Itself (Loop)** |
| A way into the **Entry** | Refused. A string that starts over is **After Its Windows** → **Back to Entry**, or a way to the first move |
| Dropping a clip | Only montages make moves: a move plays a montage |
| The **Delete** key, double-click | Nothing: delete from the right-click menus. Double-clicking a box or a marker opens nothing |
| Which move is playing | The canvas does not light up the move playing. Read the ability's task line in **F3 + E**, see [Multiplayer and Debugging](./multiplayer-and-debugging.md) |
| Playing the graph | There is no preview: try it in the game |

### How a Way Is Drawn

Two boxes share one line however many ways run between them. Each way is a round marker beside the line, pointing the way it goes, the two directions on opposite sides. The selected one is orange.

| Label | The way takes |
| --- | --- |
| `attack` | A press of `input.attack`: the label is the input tag's last part |
| `attack [next]` | The same, only inside the montage's **Combo Window** `next` |
| `heavy released` | `input.attack.heavy` let go of |
| `heavy released after 0.5s` | Let go of after a hold of at least 0.5 s (**Min Held**) |
| `attack held [late]` | `input.attack` still down while the window `late` is open |
| `?`, grey | Nothing: no **Input**. It is never taken |

Two inputs of one graph whose tags end in the same part (`input.attack` and `event.my.attack`) are labelled with their full tags, so they read apart on the canvas.

## Move Details

<figure><img src="/assets/entitystudio/gameplay/combo-move-details.webp" alt="Light2's Details, every group open: Move with Name Light2, Montage swing_back, Play Rate 1, Cancel Point Earliest and under it 0.20 s (on the montage), After Its Windows Nothing, Finisher off, Root Motion Mix Mode Override All and Turn During Root Motion Character Movement's Setting; Cost, Cooldown and Effects with an empty Cost and its empty Parameters list, Cooldown Seconds 0, an empty Cooldown Tags list, Custom Cooldown Effect folded and an empty Start Effects list; Tags with empty Cancel Abilities with Tag, Owned Tags and Committed Tags lists"><figcaption><code>Light2</code>'s rows as a new move has them, but for its name and montage. The read-out under <b>Cancel Point</b> says where the earliest marker on <code>swing_back</code> is.</figcaption></figure>

Select a box. Three groups, all open. Hover a row's name for its tooltip.

### Move

| Row | Default | Range / options | What it does |
| --- | --- | --- | --- |
| **Name** | `Move`, or the montage's name for a dropped one | Text, unique in the graph: an empty name is refused, and one another move has shows red and is not taken (in **Rename Move** too) | What the ability's graph hears in the four **Event On Combo Move …** entries (their **Move** pin) and what **Try Activate Combo At** starts at |
| **Montage** | None | A montage: pick it, or drag one from Resources onto the row | What the move plays, whole, from its start. Its **Combo Window**s are what the ways on *from* this move can name; its **Combo Cancel Point**s are what **Cancel Point** picks from |
| **Play Rate** | 1 | 0.05 to 10, wheel steps of 0.05 | The montage's play rate. Windows and cancel points are in montage seconds, so they stretch with it: at 0.8 a cancel point at 0.2 s comes 0.25 s into the move. `/es ability globalscale` scales it further |
| **Cancel Point** | **Earliest** | **Earliest**, then every **Name** of the montage's **Combo Cancel Point**s | Which marker the next move starts at. **Earliest**: the first marker on the montage, whatever its name. A name: the marker of that name, so two moves playing one montage can go on at different points. The read-out beside it says what that comes to, below. The list follows the montage: a marker added or renamed while the row is up is offered at once |
| **After Its Windows** | **Nothing** | **Nothing**, **Back to Entry**, **Itself (Loop)** | What a press of one of the move's own keys does once every window of its ways for that key has closed and its cancel point has passed. **Nothing**: it plays out. **Back to Entry**: the **Entry**'s way for the press, the string over. **Itself (Loop)**: this move again. Shown only on a move with own keys: one with ways of its own, or one the **Entry** starts. The last of a string, such as `Light3`, has none, and no row. See [How the Next Move Is Chosen](./choosing-the-next-move.md) |
| **Finisher** | Off | | On: until the move ends, nothing follows it but its own ways on. A press of another string's key starts nothing from the **Entry**, and **Back to Entry** does nothing (**Itself (Loop)** still works). See [Finishers, Holds and Charges](./finishers-and-charges.md) |
| **Root Motion Mix Mode** | **Override All** | **Additive Velocity**, **Override Velocity**, **Override All**, **Override Except Vertical Velocity** | How the montage's root motion moves the body: the same choice as **Play Montage And Wait**'s pin, for this move. **Override Except Vertical Velocity** leaves the height to gravity |
| **Turn During Root Motion** | **Character Movement's Setting** | **Character Movement's Setting**, **Locked**, **Allowed** | Whether the body may turn while the montage carries it: **Play Montage And Wait**'s pin, for this move. The ability's graph may lock it for one play with **Set Combo Move Turn** in **Event On Combo Move Starting** |

The two root motion rows matter only for a montage that moves the body. See [Root Motion](../../animation/montages/root-motion.md).

| **Cancel Point** read-out | Means |
| --- | --- |
| `0.20 s (on the montage)` | The marker it picks, and where it is |
| `Plays out (the montage marks none)` | The montage has no **Combo Cancel Point**: a press taken during the move waits for its end |
| `Not on the montage - plays out`, red | The move picks a name the montage does not have (renamed, or deleted since). It plays out, as above. The name stays in the list so it is not lost; pick **Earliest** or a name that is there |

### Cost, Cooldown and Effects

Laid out as an ability's cost and cooldown are, see [Costs and Cooldown](../abilities/ability-editor.md#costs-and-cooldown).

| Row | Default | What it does |
| --- | --- | --- |
| **Cost** | Empty | An effect, its **This effect reads:** line and **Parameters** (**Tag**, **Value**): what the move spends, put on the body as it starts, after its cooldown. While the body could not pay it, no way leads to this move and an AI cannot start at it. Empty: the move is free |
| **Cooldown Seconds** | 0 | 0 or more, wheel steps of 0.1. How long the move's cooldown lasts, handed to the cooldown effect as `data.duration`. 0 leaves the effect's own length |
| **Cooldown Tags** | Empty | Held by the body while the cooldown lasts. While it holds any of them, no way leads to this move, and an AI cannot start at it. Two moves with the same tag share one cooldown |
| **Cooldown Check** | Hidden | A yellow line, shown when the cooldown would hold no tag: *"No cooldown tag: nothing is cooling down by this, so the seconds alone never stop it starting again. Give it a Cooldown Tag above."* |
| **Custom Cooldown Effect** → **Effect** | Empty, folded | A cooldown effect of the move's own, for what the two rows above cannot say. Seconds and tags are still handed to it. Empty, with seconds or tags set, the built-in `es:cooldown` is used. Its **This effect reads:** line lists what it reads |
| **Start Effects** | Empty | A list: **+** adds an entry, each an **Effect** with its **This effect reads:** line and **Parameters** (**Tag**, **Value**). Put on the body as the move starts |

The cooldown and the cost go on as the move starts. **Start Effects** are applied whether or not the body could afford them: what a move spends goes in **Cost**, which is checked. What to put where: [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md).

### Tags

| Row | Default | What it does |
| --- | --- | --- |
| **Cancel Abilities with Tag** | Empty | Abilities running with any of these **Asset Tags** are cancelled as the move starts (the combo's own ability is spared) |
| **Owned Tags** | Empty | Held while the move plays, given back however it ends. Other abilities and the ways on can ask for them |
| **Committed Tags** | Empty | Held from the move's start to its cancel point: its committed part. Let go of at the cancel point, before the move waiting there starts |

Every tag row opens the tag picker, see [Gameplay Tags](../tags.md). These tags are held on the copies that run the combo, see [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md).

## Way-On Details

<figure><img src="/assets/entitystudio/gameplay/combo-way-details.webp" alt="my_light with the way Light1 → Light2 selected: its marker and its label attack [next] drawn orange; the Details pane titled Light1 → Light2 with Input input.attack, Timing Press, Window next, Immediate off, empty Required Tags and Blocked Tags lists, Tag Query empty, and Order 1"><figcaption>The way <code>Light1 → Light2</code>. <b>Order</b> shows because <code>Light1</code> has a second way, to <code>Heavy</code>. The <b>Window</b> list here offers <b>Whole Move</b> and <code>next</code>, the one window on <code>swing</code>.</figcaption></figure>

Select a way's marker. The group is titled with where it goes: `Light1 → Light2`, `Entry → Light1`.

| Row | Default | Range / options | Shown | What it does |
| --- | --- | --- | --- | --- |
| **Input** | None | A tag | Always | What takes the way: an input tag such as `input.attack`, which a key's input action presses, or a gameplay event sent as a press. None: never taken, drawn grey |
| **Timing** | **Press** | **Press**, **Release**, **Held**. A way from the **Entry**: **Press** and **Release** only | Always | **Press**: as the key goes down. **Release**: as it comes up, after a hold of at least **Min Held**. **Held**: while it is still down as the window is open, without a new press. A gameplay event is only ever a press |
| **Min Held** | 0 | 0 to 30 s, wheel steps of 0.1 | **Release** only | How long the key must have been down for its release to take the way, counted from the moment it went down. 0 takes any release |
| **Window** | **Whole Move** | **Whole Move**, then every **Window Name** of the **Combo Window**s on the montage of the move it leaves. A **Combo Window** with no **Window Name** (as a new one comes) is not listed | Not on **Entry** ways | The press must come in while that window is open. **Whole Move**: anywhere in the move. The list follows the montage: a window added or named while the row is up is offered at once. A name the montage no longer has reads `Not on the montage - never taken` in red beside the row |
| **Immediate** | Off | | Not on **Entry** ways | Taken, the next move starts at once, cutting this one wherever it is, rather than waiting for the cancel point. Still only inside its **Window** |
| **Required Tags** | Empty | | Always | The body doing the combo must hold all of these for the way to be taken |
| **Blocked Tags** | Empty | | Always | The body must hold none of these |
| **Tag Query** | Empty | A query, typed: `any(state.my.frenzy)`. Text that is not one shows red and is not taken | Always | Checked with the two rows above: what the body holds must match it too. Empty is no condition |
| **Order** | Its place, from 1 | 1 to the number of ways | Only when the box (or the **Entry**) has more than one way | Where it is tried among the ways out of the same box. For one press, the first way that takes it and may be taken now is the one that goes on |

| Rule | |
| --- | --- |
| An input tag matches exactly | A way on `input.attack` is not taken by `input.attack.heavy`. Only a gameplay event sent as a press is also taken by a way on a tag above its own |
| A way is "takeable" | Its **Required Tags**, **Blocked Tags** and **Tag Query** hold, the move it leads to is not cooling down, and the body can pay that move's **Cost**. Otherwise the next way in **Order** is tried |
| New ways go last | A way drawn later is tried later. Change it with **Order** |
| The grant lists every input | The grant of the ability (its **Input Tags**) must hold every input tag the ways use, or the combo never hears that key, see [Granting and Activation](../abilities/granting-and-activation.md#input-tags) |

::: warning A **Window** the montage does not have
A way that names a window the montage does not have (renamed or deleted since) is kept in the list, marked `Not on the montage - never taken` in red. It is never taken, and it keeps the move's **After Its Windows** from ever acting on that key. Pick **Whole Move** or a window that is there.
:::

A way's tag requirements, query included, can also be set from Java. See [Combos in Java](../java/combos.md).

## Read-Only Graphs

A graph from a library you cannot write to, or one a mod registers in Java (in the **registered** folder of the **Combo Graph** page), opens read-only:

| | |
| --- | --- |
| The bar | **Save** greyed, the status **Read-only (built-in)** in yellow, and **Create Editable Copy** |
| The canvas | Selecting works; nothing can be added, moved, drawn or deleted, and the right-click menus are empty |
| **Details** | Shows the rows, which take no edits |
| **Create Editable Copy** | Asks **Copy to** (a library you can write to, **global** first) and **Name** (the graph's id with `_copy`: `mymod:light` becomes `mymod_light_copy`), then copies it there on **Confirm** and opens the copy in a tab of its own, ready to edit |

ES ships no combo graphs of its own.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A way never fires, drawn grey | It has no **Input** |
| A way never fires, drawn normally | Its **Window** names a window the montage does not have (red beside the row); the input tag differs from the key's (exact match); the grant's **Input Tags** do not list it; its **Required Tags** / **Blocked Tags** / **Tag Query**; the move it leads to is cooling down, or its **Cost** is more than the body has |
| The next move waits for the end of the move | **Cancel Point** reads `Plays out`: no **Combo Cancel Point** on the montage, or the picked name is not on it |
| The **Window** list offers only **Whole Move** | The move it leaves has no montage, or its montage has no **Combo Window** with a **Window Name**. A **Combo Window** goes on the montage's own **Notifies** row: a clip's **Add Notify State...** menu does not offer it |
| The two root motion rows change nothing | The montage does not move the body |
| A change does not show in the game | Not saved (` *` on the tab), or not reloaded: `/es reload` |

## Next

| Read | For |
| --- | --- |
| [How the Next Move Is Chosen](./choosing-the-next-move.md) | What these rows do to each press, with timelines |
| [Finishers, Holds and Charges](./finishers-and-charges.md) | **Finisher**, **Held**, **Release**, **Min Held** and **Immediate** at work |
| [Montages for Combos](./montages-for-combos.md) | The **Combo Window**s and **Combo Cancel Point**s the rows pick from |
