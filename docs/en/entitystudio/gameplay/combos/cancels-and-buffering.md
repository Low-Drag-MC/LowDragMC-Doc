# Cancels and Buffering

A dodge, a block and a hit reaction are abilities of their own, not moves of the combo graph. They cut a string the way one ability cuts another, and the montage of the move playing says when they may. This page covers the two queues a press can wait in, the **Interruptible Window**, **Buffer When Outside a Window**, a dodge-cancel on `my_character`, why a dodge pressed during a blow wins over a swing already queued, guarding the dash against an attack, and everything else that cuts a combo short.

## Two Queues

| | Inside the combo | Between abilities |
| --- | --- | --- |
| What waits | A press for the next move, taken before the playing move's cancel point | A press of another ability (a dodge) refused because the move playing may not be cut yet |
| For what | The move's **Combo Cancel Point**, where the next move starts | An **Interruptible Window** on the move's montage that lets it in |
| How long | Until the cancel point: there is no time limit | The other ability's **Buffer When Outside a Window**, 0 to 5 s |
| How many | The first press only; presses while it waits do nothing | One per body: a newer waiting press replaces the older |
| Set where | Nothing to set: it is how every combo works, see [How the Next Move Is Chosen](./choosing-the-next-move.md) | The montage's **Interruptible Window**s, and the other ability's **Cancel Abilities With Tag** and **Buffer When Outside a Window** |

## Cutting a Move Short

Two settings, on two sides, make a dodge cut a swing:

| Side | Row | Says |
| --- | --- | --- |
| The ability doing the cutting (`my_dodge`) | **Cancel Abilities With Tag** (Details → **Other Abilities**) | Which running abilities it ends as it starts, by their **Asset Tags**: `ability.attack` ends `my_combo` |
| The move being cut (its montage) | **Interruptible Window**, with **Interruptible By** | When it may be ended, and by which abilities, by their **Asset Tags** |

| The montage of the move playing has | An ability that would cancel it |
| --- | --- |
| No **Interruptible Window** | Starts whenever it is pressed, and cuts the move |
| Some | Starts only while the playhead is inside a window whose **Interruptible By** lists one of its **Asset Tags**. Outside, it is refused, or waits if it buffers |
| A window with an empty **Interruptible By** | Is refused throughout that window, and outside the others: nothing may cut the move there. Its bar on the timeline reads `Nobody` |
| Windows none of which list hit reactions | Every hit-reaction ability that would cancel it is refused: the move takes every blow without flinching |

| Rule | |
| --- | --- |
| Parents count | **Interruptible By** `ability.dodge` lets in `ability.dodge` and every tag under it: `ability.dodge.roll` too |
| Montage only | **Interruptible Window** is offered only in the montage editor, and read from the montage's own **Notifies** row |
| Which montage | The one the body plays for the ability animating it: in a combo, the playing move's |
| Who is gated | Only an ability that is starting and whose **Cancel Abilities With Tag** would end the one playing. An ability that cancels nothing is not asked; neither are an effect's **Cancel Abilities with Tags** (a stun), a move's own **Cancel Abilities with Tag**, nor `/es ability cancel` |
| The refusal | The debugger's **Abilities** line reads `what it would cancel is outside the windows that let it`; in Java, `ability.activate_fail.interrupt_window` |

```mermaid
flowchart TD
    P["V pressed"] --> C["Would it cancel the move?"]
    C --> S["No: starts"]
    C --> W["Yes: window lets it in?"]
    W --> Y["Yes: starts, move cut"]
    W --> B["No: buffers?"]
    B --> R["0: refused"]
    B --> Q["Waits for the window"]
```

## Buffer When Outside a Window

On the ability that does the cutting: Details → **Other Abilities** → **Buffer When Outside a Window**.

| Rule | |
| --- | --- |
| Default | 0: a press outside the windows is refused outright |
| Range | 0 to 5 seconds |
| What waits | Only a press refused for being outside the windows. One refused for a cooldown, a cost, a tag or anything else is final |
| While it waits | It starts the moment a window that lets it in opens, if that happens within the seconds given. Otherwise it is dropped |
| One at a time | A body keeps one waiting press. A newer one, of any ability, takes its place |
| Started at last | The full set of checks is asked again: a press that waited and then finds itself on cooldown, or blocked by a tag, is dropped |
| On a player's body | Both sides wait: the player's game tells the server at once that it waits, and each starts it as its own playhead reaches the window, under the same prediction key |

## Example: A Dodge-Cancel

`my_dodge` on **V** cuts the light swings in their recovery, and a **V** pressed during a blow comes out as the recovery opens.

**You need:**

| What | From |
| --- | --- |
| `my_dodge` on **V**, playing `dash` with **Play Montage And Wait** | [Example 2: A Dodge with a Cooldown](../abilities/costs-and-cooldowns.md#example-2-a-dodge-with-a-cooldown) |
| `my_combo` running `my_light`, with **Asset Tags** `ability.attack`; the montages `swing` and `swing_back`, each with a **Combo Cancel Point** at 0.2 s | [Your First Combo](./first-combo.md) |
| Optionally the heavy finisher's montage `heavy` | [Finishers, Holds and Charges](./finishers-and-charges.md) |

If you built [Example 4: No Dodging Out of a Blow's Commit](./cooldowns-costs-and-tags.md#example-4-no-dodging-out-of-a-blow-s-commit), first take `state.committed` out of `my_dodge`'s **Activation Blocked Tags** (the moves' **Committed Tags** may stay). A refusal for a tag is final: with it there, a **V** in the blow is dropped instead of waiting for the recovery.

1. **The windows.** Open `swing`. On the **Notifies** row, right-click a track → **Add Notify State...** → **Interruptible Window**, from 0.2 s (the cancel point) to the end, 0.3 s. In the **Inspector**: **Interruptible By** → **+** → `ability.dodge`. **Save**. Do the same on `swing_back`, and on `heavy` from its cancel point to its end.
2. **The dodge.** Open `my_dodge`. **Details** → **Other Abilities**:

| Row | Set to |
| --- | --- |
| **Cancel Abilities With Tag** | `ability.attack` |
| **Buffer When Outside a Window** | 0.3 |
| **Block Abilities With Tag** | `ability.attack` |

3. **Save**, and `/es reload` in your world.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-dodge-cancel.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-dodge-cancel.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-dodge-cancel.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-dodge-cancel.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>V late in the swing dashes at once; V in the blow waits for the recovery (the card's my_dodge line says why); V with Light2 queued takes the cancel point, and Light2 never plays; a click during the dash does nothing. Then swing's Interruptible Window in its editor.</figcaption>
</figure>

| Why | |
| --- | --- |
| Window from the cancel point | The recovery: the blow has landed. Starting it at the cancel point also lets a waiting dodge in at the very moment a queued swing would start, see [A Waiting Dodge Beats a Queued Swing](#a-waiting-dodge-beats-a-queued-swing) |
| **Interruptible By** `ability.dodge` | `my_dodge`'s **Asset Tags**. A hit-reaction ability of yours that cancels `ability.attack` is now refused during the whole swing |
| **Cancel Abilities With Tag** `ability.attack` | Without it the swing's windows are never asked: `dash` would take the body from the swing at any moment, ending the combo all the same |
| **Buffer When Outside a Window** 0.3 | A swing is 0.3 s: a **V** anywhere in the blow is held until the recovery. In `heavy`, a **V** more than 0.3 s before its window is dropped |
| **Block Abilities With Tag** `ability.attack` | The other way round, see [Guarding the Dash Against an Attack](#guarding-the-dash-against-an-attack) |

| You do | What happens |
| --- | --- |
| Left click, then **V** after 0.2 s | The dash at once; the swing is cut, `my_combo` ends |
| Left click, then **V** before 0.2 s | The swing lands; at 0.2 s the dash comes |
| Left click twice (the second queues `Light2`), then **V** before 0.2 s | At 0.2 s the dash comes, and `Light2` never plays |
| **V** with `my_dodge` cooling down, during a swing | Nothing: the cooldown refusal is final, it does not wait |
| **V** with nothing playing | The dash, as before |
| Left click during the dash | Nothing: `my_dodge` blocks `ability.attack` while it runs. The first click after it swings |

<!-- check: verify in game, in a dedicated-server world: a V pressed in the first 0.2 s of a swing starts the dash at 0.2 s on the player's game and on the server alike, with nothing pulled back; with Light2 queued, Light2 never starts on either side -->

## A Waiting Dodge Beats a Queued Swing

At a move's cancel point, in this order:

| # | At the cancel point |
| --- | --- |
| 1 | The move's **Committed Tags** are let go of |
| 2 | A press waiting for an **Interruptible Window** that opens here is tried: the dodge starts, and its **Cancel Abilities With Tag** ends the combo |
| 3 | If the combo is still going, the queued next move starts |

So a player can take back a swing they queued by pressing dodge: the dodge goes first, and the queued swing goes with the combo it ended.

| Time | Left click, left click, **V** |
| --- | --- |
| 0.00 s | `Light1` starts |
| 0.08 s | Click inside `next`, before the cancel point: `Light2` is queued for 0.2 s |
| 0.12 s | **V**: refused (the window opens at 0.2 s), and waits |
| 0.15 s | `Hit`: the blow lands |
| 0.20 s | Cancel point: the waiting dodge goes first, cuts `my_combo`; `Light2` never plays |

A window that opens later than the cancel point gives the queued swing the cancel point: `Light2` starts, and the dodge waits on for a window of `Light2`'s montage, if its time has not run out.

## Guarding the Dash Against an Attack

The reverse is not guarded by the swing's windows: a left click during `dash` starts `my_combo`, whose first montage takes the body from `dash`, and the dodge ends half-way. **Interruptible Window**s gate only an ability that cancels another; `my_combo` cancels nothing, it just plays a montage.

| Fix | Does |
| --- | --- |
| `my_dodge`'s **Block Abilities With Tag** `ability.attack` (the example's) | No attack starts while the dodge runs. A click during the dash is lost |
| `my_combo`'s **Cancel Abilities With Tag** `ability.dodge`, and an **Interruptible Window** on `dash` near its end, **Interruptible By** `ability.attack` | An attack may cut the dash only in that window; with a **Buffer When Outside a Window** on `my_combo`, a click during the dash comes out as the window opens |

## Crowd Control and Other Cuts

| What | What happens to the combo |
| --- | --- |
| `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup` | Cancel the running abilities tagged `ability.attack` (so `my_combo`) and block new ones while they last. Not held back by **Interruptible Window**s. A body holding `state.super_armor` (a move's **Owned Tags**, say) refuses every one of them, and the move plays on. See [Crowd Control](../built-ins/recommended-usage.md#crowd-control) |
| An ability whose **Cancel Abilities With Tag** matches `ability.attack` | Gated by the playing move's **Interruptible Window**s, as the dodge is |
| **Input Lock Window** with **Move Ends It After** | The first request to move after the window ends `my_combo`: walking out of a recovery |
| Another montage played on the body (by another ability, a script) | The combo is over at once, as the move's montage is cut |
| `/es ability cancel @s my_combo` | Cancelled |
| **End Ability** or **Cancel Ability** in `my_combo`'s own graph | Ends the string; the playing move's montage is stopped |
| A move's **Cancel Abilities with Tag** naming `ability.attack` | Never the combo's own run |

However it is cut, the playing move is told: **Event On Combo Move Ended** with **Interrupted** true, then the ability's **Event On End Ability**. Its **Owned Tags** and **Committed Tags** are given back.

`/es effect apply @s stun` during a swing ends `my_combo` on the next tick, on the player's game and on the server: the swing blends out, a left click does nothing while the second of the stun lasts, and the first click after it starts `Light1`.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| **V** cuts the swing at any time, even in the blow | No **Interruptible Window** on that move's montage (a montage with none may be cut whenever), or `my_dodge` has no **Cancel Abilities With Tag** `ability.attack` (its `dash` then simply replaces the swing, and no window is asked) |
| **V** never cuts the swing, even in the recovery | No window on the montage lists `ability.dodge` (a typo, another tag) |
| **V** during the blow is lost | **Buffer When Outside a Window** is 0, or too short to reach the window, or the dodge was refused for something else (a cooldown, `state.committed` in its **Activation Blocked Tags**) |
| The queued swing plays and the dodge comes after it | The window opens later than the move's cancel point |
| A hit reaction never plays during a swing | The swing's windows do not list it. Intended for armoured moves; add its tag to **Interruptible By** where it may |
| A stun does not wait for the window | Effects are not gated by **Interruptible Window**s |
| A left click cuts the dash | Nothing guards it: see [Guarding the Dash Against an Attack](#guarding-the-dash-against-an-attack) |
| A press of another ability waiting was dropped | A newer waiting press, of any ability, replaced it |
