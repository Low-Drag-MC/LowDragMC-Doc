# How the Next Move Is Chosen

Every press, release and hold that reaches a running combo is judged by the same rules: what the graph says, which move is playing, and where that move's montage is. This page goes through the rules one by one, then puts them on timelines. The rows themselves are on [The Combo Graph Editor](./combo-editor.md); the overview is on [Combos](./index.md).

The timelines use `my_light` from [Your First Combo](./first-combo.md), and `Heavy` from [Finishers, Holds and Charges](./finishers-and-charges.md):

| Move | Montage | Its windows |
| --- | --- | --- |
| `Light1`, `Light3` | `swing`, 0.3 s | **Combo Window** `next` from 0.05 s to the end; **Combo Cancel Point** at 0.2 s |
| `Light2` | `swing_back`, 0.3 s | The same |
| `Heavy` | `heavy`, 1.33 s | **Combo Cancel Point** at 1.0 s. A **Finisher** |

## What a Press Is Judged On

| Input | Read from |
| --- | --- |
| The graph | The moves, their ways on in **Order**, each move's **Cancel Point**, **After Its Windows** and **Finisher** |
| The move playing | None while the combo has not started, or has ended |
| Where its montage is | In montage seconds, from the move's start. A **Play Rate** of 0.8 makes a 0.2 s cancel point come 0.25 s into the move; the rules still say 0.2 |
| The montage's windows | Its own **Combo Window**s and **Combo Cancel Point**s, read off the montage's **Notifies** row. Not a clip's |
| The body | The tags it holds now, for **Required Tags** and **Blocked Tags**, the moves it is cooling down from, and whether it can pay each move's **Cost** |

A player's press is judged on the player's own game, from its own playhead, and the next move plays at once; the server judges it again. See [Multiplayer and Debugging](./multiplayer-and-debugging.md).

## Press, Release and Held

A way's **Timing** says which of the three it answers. A way takes only its own timing: a press never takes a **Release** way, a release never takes a **Press** way.

| **Timing** | Happens | From the **Entry** | Uses |
| --- | --- | --- | --- |
| **Press** | The key goes down | Yes | Almost everything |
| **Release** | The key comes up, after being down at least **Min Held** | Yes | A charge let go of; a tap and a long hold that do different things |
| **Held** | Checked every tick while the key is still down, with no new press | No | Hold the key through a move and the combo goes on by itself |

The rest of this section is the press. [Release](#release) and [Held](#held) follow, and are simpler.

## A Press, Rule by Rule

```mermaid
flowchart TD
    P["A press"] --> Q{"A move playing?"}
    Q --> E["No: the Entry's way, now"]
    Q --> W{"Yes: an own way open?"}
    W --> G["Yes: next move, at the cancel point"]
    W --> K{"No: one of its own keys?"}
    K --> L["Yes: After Its Windows, once past"]
    K --> X["No: the Entry's way, at the cancel point"]
```

| # | When | What happens |
| --- | --- | --- |
| 1 | Nothing is playing | The **Entry**'s ways for the key, in **Order**: the first that may be taken starts its move at once. None: nothing starts |
| 2 | A way out of the playing move takes the key, may be taken, and its **Window** is open | The first such way, in **Order**, goes on: at the move's cancel point if the press came before it, at once if after. **Immediate**: at once wherever |
| 3 | The key is one of the move's own keys, but rule 2 found nothing | Nothing, until the move's windows for that key are past. Then **After Its Windows** |
| 4 | Any other key | The **Entry**'s way for it, at the playing move's cancel point. Not out of a **Finisher** |

"May be taken" means the way's **Required Tags** and **Blocked Tags** hold against the body's own tags, the move it leads to is not cooling down, and the body can pay that move's **Cost**.

### 1. Nothing Playing: the Entry

The first press starts the ability itself, so the ability's own checks come first: its cooldown, its cost, its **Activation Required Tags** and **Activation Blocked Tags**, other abilities blocking it. Then the **Entry**'s ways for the key are tried in **Order**. The ability's cost and cooldown are paid as the move a way leads to starts.

| The **Entry** has | A press of `input.attack.heavy` |
| --- | --- |
| One way on it, to `Heavy`, which may be taken | `Heavy` starts |
| One way on it, `Heavy` cooling down, or its **Cost** more than the body has | Nothing starts: the ability does not even begin |
| Two ways on it, Order 1 to `Heavy`, Order 2 to `Light1` | `Heavy` when it is ready, `Light1` while it cools down |
| No way on it | Nothing |

### 2. The Move's Own Ways

The playing move's ways are tried in **Order**. The first that takes the key, may be taken, and whose **Window** is open at the playhead goes on. A way earlier in **Order** whose window is shut does not stop a later one whose window is open.

| The press comes | The next move starts |
| --- | --- |
| Inside the window, before the cancel point | At the cancel point. The press is *queued* |
| Inside the window, at or after the cancel point | At once |
| Inside the window, the way has **Immediate** | At once, cutting the move where it is |
| Outside every window of its ways | See rule 3 |

**Whole Move** is a window that is always open. A **Combo Window** with no **Window Name** cannot be named by a way, so it times nothing.

### 3. Own Keys and After Its Windows

A move's **own keys** are the keys its own **Press** ways take, and the key the **Entry** starts it with. A press of an own key that no way can take now is not passed on to the **Entry**: until the move's windows for that key are past it does nothing, and after that **After Its Windows** decides.

| Rule | |
| --- | --- |
| Past, for one key | Every window of the move's ways for that key has closed, *and* the move's cancel point has gone by |
| Before that | The press does nothing. It is not kept for later |
| Ways over **Whole Move** | Have no window to close: they do not hold "past" back |
| A way whose **Required Tags** fail | Still counts as the move's own: inside its window, a press of its key does nothing, rather than starting the string over |
| A way naming a window the montage lacks | Counts as a window that never closes: that key is never past, and **After Its Windows** never acts on it. The way's **Window** row says so in red: `Not on the montage - never taken` |
| Past | **After Its Windows** decides, and the next move starts at once (the cancel point has gone by) |

| **After Its Windows** | A press of an own key, once past |
| --- | --- |
| **Nothing** (default) | Does nothing. The move plays out and the combo ends |
| **Back to Entry** | The **Entry**'s way for the press: the string starts over. Not from a **Finisher** |
| **Itself (Loop)** | The same move starts over, unless it is cooling down or the body cannot pay its **Cost** |

In `my_light`, `next` runs to the end of each swing, so a click is never past `next` before the swing ends, and **After Its Windows** never acts. It matters for a window that closes early. Two windows of the same name on one montage: a press between them does nothing, and the move is past only after the second.

### 4. Other Keys Go Through the Entry

A key that is not one of the playing move's own keys starts another string: the **Entry**'s way for it, at the playing move's cancel point. "A heavy press during a light swing waits for the swing, then follows."

| Rule | |
| --- | --- |
| When | At the playing move's cancel point if the press came before it; at once after it |
| Which way | The **Entry**'s first way for the key that may be taken, in **Order** |
| Out of a **Finisher** | Nothing: a finisher lets no new string in until it has ended |
| The **Entry** has no way for the key | Nothing |
| A move with no ways at all | Has no own keys but the one the **Entry** starts it with. `Light3` is not started by the **Entry**, so it has none: a click during it, at any point, is another string's and starts `Light1` at its cancel point, and the string goes round. Its **After Its Windows** row never applies, whatever it says. Only **Finisher** stops the loop, as in [Your First Combo](./first-combo.md) |

### Only the First Press Counts

Once a press is queued for the cancel point, nothing else reaches the combo until the next move starts: not a second click, not another key, not a hold, not a release other than the queued key's own (kept for the queued move, see [Release](#release)). The first press of a queued combo wins.

| | |
| --- | --- |
| A click, then the heavy key, before the cancel point | The click's move starts. The heavy press is lost |
| A dodge pressed while a move is queued | A dodge is another ability, not a press of the combo: it is judged by its own rules. One waiting for the recovery starts *before* the queued move at the cancel point, see [Cancels and Buffering](./cancels-and-buffering.md) |

### At the Cancel Point

In this order, inside the montage step that reaches it:

1. The move's **Committed Tags** are let go of.
2. Abilities waiting for a window that opens here start (a buffered dodge). If one of them cuts the combo, the queued move never starts.
3. The queued move starts.

With no **Combo Cancel Point** on the montage, the cancel point is the montage's end: a queued move starts as the move plays out. A move whose montage ends before reaching its cancel point (a blend out, a section that ends the montage early) starts the queued move as it ends.

## Immediate

A way with **Immediate** goes on as soon as it is taken: the move it leaves is cut where it is. It is still taken only inside its **Window**.

| Use it for | |
| --- | --- |
| A way out of a move that never reaches a cancel point | A looping charge, see [Finishers, Holds and Charges](./finishers-and-charges.md) |
| A move that is itself a way out of another | A slash straight out of a wind-up |
| Not for | A plain string: it cuts every swing at the press, and a blow after the press may never land |

## Order

**Order** is the place of a way among the ways out of the same box (or out of the **Entry**). It shows only when there is more than one. A new way goes last.

Say `Light2` had two ways out on `input.attack`, both in `next`, one of them to a move `Frenzy` of your own:

| **Order** | To | **Required Tags** | A click in `next` |
| --- | --- | --- | --- |
| 1 | `Frenzy` | `state.my.frenzy` | Taken while the body holds `state.my.frenzy` |
| 2 | `Light3` | | Taken otherwise |

Swap them and `Frenzy` is never reached: `Light3` may always be taken.

## Release

A release goes to the playing move's own **Release** ways for that key, in **Order**: the first that may be taken, whose **Window** is open, and whose **Min Held** the hold reached. As a press does, it goes on at the cancel point, at once after it, or at once with **Immediate**. That is all: a release has no **After Its Windows**, and never starts another string.

| Rule | |
| --- | --- |
| **Min Held** | Counted from the moment the key went down. Ways are tried in **Order**, so put the longest **Min Held** first: Order 1 at 0.5 s, Order 2 at 0 |
| Nothing playing | The **Entry**'s **Release** ways for the key: the first that may be taken starts its move. A press of that key starts nothing, unless the **Entry** also has a **Press** way for it |
| Nothing takes the release | Nothing happens; the move plays on. On a looping move this means it loops on: give a release a way with **Min Held** 0 as a catch-all |
| While a press is queued | A release of the key that queued it is kept, and told to the queued move as it starts, with how long the key was held, unless the key is down again by then: a charge queued behind a swing and let go early still goes to its short release. Any other release is not heard |

## Held

On the side that judges presses, every tick, while nothing is queued and the playing move has a **Held** way: each input tag that is down, and that the grant answers to (its **Input Tags**), is offered as a hold. A **Held** way whose **Window** is open, and which may be taken, goes on as a press would.

| Rule | |
| --- | --- |
| No new press | The key whose press started the move, still down, is enough. A key pressed during the move is judged as a press first; kept down, it counts as a hold only if that press started nothing |
| Never from the **Entry** | A hold with nothing playing is a press |
| Give it a late window | With **Whole Move**, a normal click held for two ticks takes the way. Use a window that opens after a click has been let go, such as 0.2 s in |
| A press still wins | A click during the move is judged as a press first; once something is queued, holds are no longer offered |
| The key's action | Must stay triggering while the key is down. The built-in actions (**Attack**, **Heavy Attack**…) do. A **Pressed** or **Tap** trigger on the binding makes the tag come up at once: no hold, and a **Min Held** never reached |

## Keys and Gameplay Events

| What reaches a combo | Matched | Timings | Needs |
| --- | --- | --- | --- |
| An input tag, from an input action going down and up (or **Press Input Tag** / **Release Input Tag**) | Exactly: `input.attack.heavy` does not take a way on `input.attack` | **Press**, **Release**, **Held** | The tag in the grant's **Input Tags** |
| A gameplay event sent to the body | By its tag or any tag above it: `event.my.slash.strong` takes a way on `event.my.slash`. The playing move's own ways are tried before the **Entry**'s | **Press** only | Nothing more: every **Press** way's input becomes an event trigger of the grant |

The event triggers follow the graph as it was last saved: after adding a **Press** way on a new input and `/es reload`, an event of that tag starts the ability on a grant given before the change too. While the body holds `state.ability_input_blocked`, key presses and releases do not reach the combo, and **Held** ways wait: a key kept down through the block goes on only once the block has ended.

## Timelines

### Clicks Through `my_light`

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-timeline-clicks.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-timeline-clicks.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-timeline-clicks.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-timeline-clicks.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The first rows of the table at a quarter speed (each move's Play Rate at 0.25, for the recording), held at each click, with the card's task line: a lost click, a queued one, Light2 at the cancel point, Light3 at once, the string played out.</figcaption>
</figure>

| Time | Playing | You | What happens |
| --- | --- | --- | --- |
| 0.00 | Nothing | Click | Rule 1: `Light1` starts |
| 0.03 | `Light1` at 0.03 | Click | Before `next`: rule 3, nothing. The click is gone |
| 0.08 | `Light1` at 0.08 | Click | Rule 2, before the cancel point: `Light2` is queued |
| 0.12 | `Light1` at 0.12 | Click | Something is queued: nothing |
| 0.20 | `Light1` at 0.20 | | The cancel point: `Light2` starts |
| 0.45 | `Light2` at 0.25 | Click | Rule 2, after the cancel point: `Light3` starts at once |
| 0.60 | `Light3` at 0.15 | Click | Rule 4: not an own key of `Light3`. `Light1` is queued for 0.2 |
| 0.65 | `Light3` at 0.20 | | `Light1` starts. Without the click at 0.60, `Light3` would play out at 0.75 and the ability end |

::: tip Watching it slowly
`/es ability globalscale 0.25` plays every move of a combo at a quarter of its **Play Rate**, as it does the montages of **Play Montage And Wait**; `/es ability globalscale 1` puts it back. The rules still read montage seconds, so the timeline stays the same. Setting each move's **Play Rate** low for a while does the same for one graph.
:::

### A Window That Closes Early

Say `swing_back`'s `next` ended at 0.25 s instead of at the end. A click during `Light2`:

| `Light2` at | **Nothing** | **Back to Entry** | **Itself (Loop)** |
| --- | --- | --- | --- |
| 0.10 | `Light3` at 0.20 (rule 2) | The same | The same |
| 0.22 | `Light3` at once | The same | The same |
| 0.27 | Nothing: past, and **Nothing** | `Light1` at once | `Light2` again at once |
| After 0.30 | The combo has ended: `Light1` starts a new string | The same | The same |

### Another Key, and a Finisher

`Heavy` has a way from the **Entry** on `input.attack.heavy` and nothing out of it; it is a **Finisher**.

| Time | Playing | You | **Finisher** off | **Finisher** on |
| --- | --- | --- | --- | --- |
| 0.00 | Nothing | Heavy key | `Heavy` starts | The same |
| 0.40 | `Heavy` at 0.40 | Click | Rule 4: `Light1` is queued for 1.0 | Nothing |
| 1.00 | `Heavy` at 1.00 | | `Light1` starts | Nothing |
| 1.33 | `Heavy` plays out | | | The ability ends |
| 1.50 | Nothing | Click | | Rule 1: `Light1`, a new string |

### A Charge Let Go Of

A looping `Charge` started from the **Entry** by a press of the heavy key, with two ways out on the same key: Order 1 **Release**, **Min Held** 0.5, **Immediate**, to `Heavy`; Order 2 **Release**, **Min Held** 0, **Immediate**, to `Light1`.

| Key down | Key up at | What happens |
| --- | --- | --- |
| 0.00 | 0.30 | Held 0.3 s: Order 1 needs 0.5, so Order 2: `Light1` at once |
| 0.00 | 0.80 | Held 0.8 s: Order 1, `Heavy` at once |
| 0.00 | 0.80, `Heavy` cooling down | Order 1 may not be taken: `Light1` |
| 0.00 | Still down | `Charge` loops on |

## When the Combo Ends

| The combo | The ability |
| --- | --- |
| A move plays out with nothing queued | Ends, as by **End Ability** |
| Another montage cuts the move's (a dodge, a hit reaction) | Ends at once, the move told it was interrupted |
| The ability is cancelled or ended by something else (a stun, **Cancel Abilities With Tag**) | Its move's montage is stopped |

On the server, a player's move that played out waits 0.25 s more before the ability ends: a press made just before the end on the player's game may still be on its way. See [Multiplayer and Debugging](./multiplayer-and-debugging.md).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A quick double click gives one swing | The second click came before the window opened: it is not kept. Open the window earlier |
| The second key of two pressed together does nothing | Only the first press queued for the cancel point counts |
| The string never ends while you click | The last move has no ways and is not a **Finisher**: your click starts the string over |
| A press during the move does nothing, and the string does not start over after it either | **After Its Windows** is **Nothing**, or a way names a window the montage does not have, so the key is never past |
| A press of the heavy key during a swing waits for the swing | That is rule 4: another string waits for the cancel point. Give the swing a way of its own on that key, or **Immediate** on such a way |
| A **Held** way fires on every click | Its window opens too early, or it is **Whole Move** |
| A **Release** way never fires | **Min Held** too long, the key's binding has a **Pressed** or **Tap** trigger, or a longer way earlier in **Order** takes it |
| A looping move never ends | Nothing takes the release: add a catch-all with **Min Held** 0 |
| A way works by event but not by key | Keys match exactly; events match tags above too. Or the grant's **Input Tags** miss the key's tag |
