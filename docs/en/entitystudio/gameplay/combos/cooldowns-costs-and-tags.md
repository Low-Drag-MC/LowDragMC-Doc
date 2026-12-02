# Cooldowns, Costs and Tags

A combo has two sets of rows: the ability's own, in its **Details**, which count once for the whole string, and each move's, in the combo editor's **Details**, which count every time that move starts. This page covers a move's cooldown, its **Cost**, its **Start Effects**, the three tag rows a move has, the ability's own cost and cooldown, the order in which all of it happens as a move starts, and examples on `my_character`.

## Which Row Counts When

| Row | Where | Counts |
| --- | --- | --- |
| **Cost**, **Additional Costs** | The ability (**Costs and Cooldown**) | Checked at the first press, the one that starts the string. Paid once, as the first move starts: the combo commits the ability itself |
| **Cooldown Seconds**, **Cooldown Tags**, **Custom Cooldown Effect** | The ability | The same: checked at the first press, started as the first move starts |
| **Activation Required Tags**, **Activation Blocked Tags** | The ability (**Activation**) | The first press only |
| **Activation Owned Tags** | The ability (**Tags**) | Held from the first move to the end of the string |
| **Cancel Abilities With Tag** | The ability (**Other Abilities**) | Once, as the string starts |
| **Block Abilities With Tag** | The ability | For the whole string. A later press of the string is not a start, so a combo that blocks its own **Asset Tags** still goes on |
| **Cost** | A move (**Cost, Cooldown and Effects**) | Asked of every way that leads to the move, at every press. Paid each time the move starts, after its cooldown |
| **Cooldown Seconds**, **Cooldown Tags**, **Custom Cooldown Effect** | A move | Asked of every way that leads to the move, at every press. Put on the body each time the move starts |
| **Start Effects** | A move | Put on the body each time the move starts. Never checked |
| **Cancel Abilities with Tag** | A move (**Tags**) | Each time the move starts |
| **Owned Tags** | A move | While the move plays |
| **Committed Tags** | A move | From the instant the move starts to its cancel point |
| **Required Tags**, **Blocked Tags** | A way on | At every press that way could take, against the tags the body doing the combo holds |

Everything a later press is judged by sits on the graph: the way's window and tags, and the next move's cooldown and cost. The ability's own gates have had their say at the first press. See [Combos](./index.md).

## As a Move Starts

In this order, each time a move starts, the first one included. Before the first move, the combo commits the ability: its own cost and cooldown go on, see [The Ability's Own Cost and Cooldown](#the-ability-s-own-cost-and-cooldown).

```mermaid
flowchart LR
    E["Last move ends"] --> C["Cancel Abilities with Tag"]
    C --> S["On Combo Move Starting"]
    S --> M["Montage plays"]
    M --> T["Owned and Committed Tags"]
    T --> D["Cooldown effect"]
    D --> K["Cost"]
    K --> F["Start Effects"]
    F --> G["On Combo Move Started"]
```

| Step | What happens |
| --- | --- |
| The last move ends | Its **Owned Tags** (and **Committed Tags** it still holds) are given back; the ability's graph hears **Event On Combo Move Ended** |
| **Cancel Abilities with Tag** | Running abilities whose **Asset Tags** match are cancelled. The combo's own run is spared |
| **Event On Combo Move Starting** | The ability's graph, before the montage plays: the only place **Set Combo Move Turn** is heard |
| The montage plays | With the move's **Play Rate**, **Root Motion Mix Mode** and **Turn During Root Motion** |
| The tags | **Owned Tags**, then **Committed Tags** |
| The cooldown | The move's cooldown effect goes on the body |
| **Cost** | The move's cost effect goes on the body, with its numbers. It was checked as the way to the move was taken, and is not asked again here |
| **Start Effects** | Each row in turn, on the body doing the move |
| **Event On Combo Move Started** | The ability's graph: what differs by move, beside what the move itself says |

Any step may end the combo (a **Start Effects** row that sets off something that cancels the ability, an **End Ability** in **Event On Combo Move Starting**); the steps after it are then skipped.

## A Move's Cooldown

In the move's **Details** → **Cost, Cooldown and Effects**, below the **Cost** row, laid out as an ability's **Costs and Cooldown** is:

| Row | Default | What it does |
| --- | --- | --- |
| **Cooldown Seconds** | 0 | How long, handed to the cooldown effect as `data.duration`. 0 leaves the effect's own length (1 s for the built-in `es:cooldown`) |
| **Cooldown Tags** | Empty | Held by the body while the cooldown lasts. While the body holds one, no way leads to this move |
| **Cooldown Check** | Hidden | The yellow line, shown when nothing would ever be cooling down: seconds with no tag |
| **Custom Cooldown Effect** → **Effect** | Empty, folded | A cooldown effect of the move's own. **Cooldown Seconds** and **Cooldown Tags** are still handed to it |

Leave **Custom Cooldown Effect** empty and fill in the other two: ES then puts the built-in `es:cooldown` on the body, as it does for an ability. This is the standard way: one `cooldown.*` tag of the move's own, see [Using the Standard: Cooldown](../built-ins/recommended-usage.md#cooldown). A cooldown effect of your own must not stack, see [A Cooldown Effect of Your Own](../built-ins/recommended-usage.md#a-cooldown-effect-of-your-own).

| Rule | |
| --- | --- |
| When it starts | As the move starts, every time it starts. There is no commit for a move |
| What it stops | Every way that leads to the move, the **Entry**'s included, and **Itself (Loop)**. **Try Activate Combo At** refuses to start at it |
| What it does not stop | The move already playing, the other moves, the ability |
| A way to a cooling move | Is passed over: the press tries the next way for the same input, in **Order**. Two ways on one key, the first to `Heavy` and the second to `Light1`, give "the heavy when it is ready, a light swing otherwise" |
| A shared tag | Is a shared cooldown: two moves with `cooldown.my.heavy` wait for each other, and so does an ability with the same tag |
| On a player's game | Put on under the move's prediction, so a cooldown the server refuses is taken back with the move |
| `/es ability ignorecooldowns true` | Move cooldowns are neither asked nor put on, as an ability's own are not: none appears in the debugger |

## A Move's Cost

The first row of **Cost, Cooldown and Effects**: an effect, its **This effect reads:** line and its **Parameters**, as an ability's **Cost** is laid out (see [Costs and Cooldowns](../abilities/costs-and-cooldowns.md#checking-and-paying)). Empty, the move is free.

| Rule | |
| --- | --- |
| When it is checked | At every press, for every way that leads to the move, the **Entry**'s included: a body that could not pay it with those numbers is not taken there |
| A way to a move the body cannot pay | Is passed over, as a way to a cooling move is: the press tries the next way for the same input, in **Order**. With no other way, the press does nothing and the move playing plays out |
| When it is paid | As the move starts, every time it starts, after its cooldown |
| **Try Activate Combo At** | Refuses to start at a move the body cannot pay |
| `/es ability ignorecosts true` | Move costs are neither asked nor paid, as for an ability |

The standard stamina charge is `es:stamina_cost` with `data.cost`, see [Using the Standard: Cost](../built-ins/recommended-usage.md#cost). Example 2 below takes four a swing.

## Start Effects

**Start Effects** is a list: each row an **Effect**, its **This effect reads:** line and its **Parameters**, as an ability set's **Effects** rows are (see [Ability Sets](../abilities/granting-and-activation.md#ability-sets)). Each is put on the body doing the move, as the move starts.

| Use it for | Example |
| --- | --- |
| Something the move gives its own body | `es:super_armor` with `data.duration` 0.8: the heavy blow is not staggered through its wind-up, see [Built-in Effects and Formulas](../built-ins/effects.md) |
| A buff a move leaves behind | A lasting effect of your own: the third swing leaves `es:attack_power` raised for a few seconds |

::: warning A cost here is never checked
**Start Effects** are put on whatever the body holds. `es:stamina_cost` in a move's **Start Effects** takes its `data.cost` even from a body that has less than that: with 2 left and a cost of 4, `es:stamina` goes to 0 (not below), and the string goes on at 0 stamina. What a move spends goes in its **Cost**, which is checked.
:::

## Tags on a Move

In the move's **Details** → **Tags**:

| Row | Held or done | Use it for | Pitfall |
| --- | --- | --- | --- |
| **Cancel Abilities with Tag** | Running abilities with these **Asset Tags** are cancelled as the move starts | A move that is a way out of something else: a counter that ends the block it was started from | Not held back by the other ability's **Interruptible Window**s: those gate only an ability starting, not a move. The combo's own run is never cancelled by it |
| **Owned Tags** | Held while the move plays, given back however it ends | `state.super_armor` through the heavy blow; a tag the next way's **Required Tags** asks for; a tag an AI watches | Held only on the copies that run the combo (the player's game and the server, or the server alone for a mob), not sent to other players' games |
| **Committed Tags** | Held from the instant the move starts to its cancel point, and let go of there before a queued move starts | `state.committed`: the blow's committed part, which other abilities wait out | A move whose montage has no **Combo Cancel Point** holds them to its end. One with its cancel point at 0 never holds them |

Committed tags are handed from move to move without a gap: a move cut before its cancel point (by a way with **Immediate**) gives its committed tags back only once the next move holds its own. What waits on them never sees a frame between two moves.

The ability's **Activation Owned Tags** are a third layer, held from the first move to the end of the string: the standard `state.acting` for the whole combo, a move's **Owned Tags** for one swing.

::: tip Waiting a tag out is a refusal
An ability with `state.committed` in its **Activation Blocked Tags** is refused during the commit, not held until it ends: the press is gone. For a dodge pressed during a blow that comes out as the recovery opens, use an **Interruptible Window** and **Buffer When Outside a Window**, see [Cancels and Buffering](./cancels-and-buffering.md). The two do not mix: a refusal for a tag is final and never waits.
:::

## The Ability's Own Cost and Cooldown

The ability's **Cost** and cooldown work as they do on any ability (see [Costs and Cooldowns](../abilities/costs-and-cooldowns.md#checking-and-paying)), with one difference in timing: the ability starts once per string.

| | On a combo ability |
| --- | --- |
| Checked | At the first press. A body that cannot pay, or is cooling down, does not start the string: the press does nothing, and the debugger says `cannot afford the cost` or `on cooldown` |
| Paid | Once, as the first move starts: the combo commits the ability itself, its cooldown and its cost, before the first move's montage plays. The ability's graph needs no **Commit Ability** |
| A graph that commits too | Nothing is paid twice. A **Commit Ability**, **Commit Ability Cost** or **Commit Ability Cooldown** in **Event Activate Ability** pays its part, and the combo pays only what is left; one later in the string goes through and pays nothing more |
| A commit that fails | Something took what the first press could pay before the first move started: the ability ends, and no move plays |
| Later presses | Not checked against the ability's cost or cooldown at all. Each move's own **Cost** and cooldown are |
| An ability cooldown | Starts as the string starts and spaces out strings, not swings. A pause between swings is a move's cooldown |

::: warning Leave Event Activate Ability free of montages and ends
The ability's own graph runs first, then the combo starts. **End Ability** there ends the ability before any move plays; a **Play Montage And Wait** there fights the first move for the body.
:::

## Example 1: Stamina for Each String

`my_combo` from [Your First Combo](./first-combo.md) costs 4 stamina when a string starts, and the three swings that follow are free. You need `my_stamina` and `es:stamina_regen` on `my_character`, as in [Example 1: A Swing That Costs Stamina](../abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina).

1. Open `my_combo`. **Details** → **Costs and Cooldown** → **Cost**: `es:stamina_cost`, **Fill In** under **This effect reads:**, and set the new **Parameters** row's **Value** to 4.
2. **Save**, and `/es reload` in your world. The graph needs nothing: the combo pays the cost as `Light1` starts.

| You do | `es:stamina` |
| --- | --- |
| Three left clicks in time: `Light1`, `Light2`, `Light3` | 30 → 26 on the first click; the second and third take nothing |
| Strings one after another | 4 off at each first click |
| A first click at 2 stamina | Nothing starts; **F3 + E** reads `my_combo  — cannot afford the cost` |

## Example 2: Stamina for Each Swing, Gated at the Start

Four stamina a swing, and no swing started without four to spend. The ability's **Cost** gates the first swing and pays for it; the later swings pay through their own **Cost**.

1. Keep Example 1's **Cost** on `my_combo`.
2. Open `my_light`. Select `Light2`: **Cost, Cooldown and Effects** → **Cost**: `es:stamina_cost`, **Fill In** under **This effect reads:**, **Value** 4. Do the same on `Light3`. Leave `Light1` without: the ability's cost has paid for it.
3. **Save**.

| You do | `es:stamina` |
| --- | --- |
| A three-hit string from 30 | 26, 22, 18 |
| A string started at 6 | 2 after `Light1`. The click for `Light2` does nothing, as 2 cannot pay its 4: `Light1` plays out and the string ends there |
| A first click at 2, or at 0 | Nothing starts: `my_combo  — cannot afford the cost` |

Each payment also pauses the regeneration for a second (`es:stamina_regen_pause`), the moves' costs included.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-stamina.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-stamina.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-stamina.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-stamina.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Three strings back to back: 30 to 26, 22, 18; then 14, 10, 6. Recorded before a move had a <b>Cost</b> of its own, with <code>Light2</code> and <code>Light3</code> paying through <b>Start Effects</b>: the third string goes on to 2 and 0 here, where with <b>Cost</b> it stops at 2 after <code>Light1</code>. A second after the last payment the stamina climbs back.</figcaption>
</figure>

## Example 3: The Heavy's Cooldown and Super Armour

The heavy finisher `Heavy` from [Finishers, Holds and Charges](./finishers-and-charges.md) has **Cooldown Seconds** 3 and **Cooldown Tags** `cooldown.my.heavy`. Add `cooldown.my.heavy` to your tag table `my_tags` if you have not (see [Example: `my_tags`](../tags.md#example-my-tags)).

1. Open `my_light` and select `Heavy`.
2. **Tags** → **Owned Tags** → **+** → `state.super_armor`.
3. **Save**.

<figure><img src="/assets/entitystudio/gameplay/combo-move-heavy-rows.webp" alt="Heavy selected in my_light, its Details with the Move group folded: Cooldown and Effects with Cooldown Seconds 3, Cooldown Tags cooldown.my.heavy, no yellow Cooldown Check line, Custom Cooldown Effect folded and an empty Start Effects list; Tags with an empty Cancel Abilities with Tag list, Owned Tags state.super_armor and an empty Committed Tags list"><figcaption><code>Heavy</code> after this example: three seconds of cooldown holding <code>cooldown.my.heavy</code>, so no <b>Cooldown Check</b> warning, and <code>state.super_armor</code> held while it plays.</figcaption></figure>

| In the game | What happens |
| --- | --- |
| Heavy key, and again within 3 s once `Heavy` has ended | The second press does nothing: the **Entry**'s way to `Heavy` is passed over while the body holds `cooldown.my.heavy`. **F3 + E** shows `es:cooldown` under **Effects**, with `grants cooldown.my.heavy` under it |
| Left click, then the heavy key inside the swing's `next` window, within 3 s of the last heavy | The swing plays out and nothing follows: its way to `Heavy` is passed over, and the heavy key, being one of the swing's own keys, does not fall through to the **Entry**. A second way from the swing on the heavy key, to another move, would be taken instead |
| `es:stagger`, `es:stun`, `es:knockback` or any other built-in control comes during `Heavy` | Refused: the body holds `state.super_armor` while the move plays, and `Heavy` goes on. A zombie's blow hurts but does not push. Once `Heavy` has ended, they land again. Super armour refuses a control as it comes and takes none off: a stun that landed before still holds |

| Super armour through a move | Held | Seen by |
| --- | --- | --- |
| **Owned Tags** `state.super_armor` | Exactly while the move plays, ending with it however it ends | The server and the player's game, not other players' games |
| **Start Effects** `es:super_armor`, `data.duration` 0.8 | For 0.8 s from the move's start, even if the move is cut sooner | Every game, as an effect: listed under **Effects** in the debugger |
| A **Tag Window** `state.super_armor` on the montage | While the playhead is inside it: a part of the move | Each game that plays the montage |

## Example 4: No Dodging Out of a Blow's Commit

The simplest guard: a dodge refused while a swing is committed, free in the recovery.

1. In `my_light`, select `Light1`: **Tags** → **Committed Tags** → **+** → `state.committed`. The same on `Light2` and `Light3`.
2. **Save**. Open `my_dodge`: **Activation** → **Activation Blocked Tags** → **+** → `state.committed`. **Save**, `/es reload`.

| You do | What happens |
| --- | --- |
| **V** in the first 0.2 s of a swing, before its cancel point | Nothing: `my_dodge  — tag requirements not met`. The press is not kept |
| **V** after the cancel point | The dash plays at once and cuts the swing: the combo ends |

To have a press during the commit come out at the recovery instead of being lost, do not use this: build [Cancels and Buffering](./cancels-and-buffering.md)'s example, and leave `state.committed` out of `my_dodge`.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| No string starts at all | **End Ability**, or a montage played, in **Event Activate Ability**; or the body cannot pay the ability's **Cost** or the first move's |
| The string stops early when stamina runs low | A move's **Cost** the body cannot pay: the way to it is passed over |
| Stamina goes to 0 mid-string and the swings go on | A cost in **Start Effects**: never checked. Move it to the move's **Cost** |
| A move's cooldown never stops it | **Cooldown Seconds** without **Cooldown Tags**: the yellow **Cooldown Check** line says so |
| The heavy does not come, and a light swing plays instead | `Heavy` is cooling down, and a later way on the same key was taken |
| Two moves wait for each other | They share a cooldown tag |
| A move's cooldown does not show in the debugger | `/es ability ignorecooldowns true` is on: move cooldowns are not put on at all |
| Other players do not see a move's tag | **Owned Tags** and **Committed Tags** are held only on the copies that run the combo |
| A dodge pressed during the blow is lost | It is refused by a tag (**Activation Blocked Tags**), which never waits. See [Cancels and Buffering](./cancels-and-buffering.md) |
