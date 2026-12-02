# Finishers, Holds and Charges

A heavy blow for `my_character`'s string: first on a key of its own, **R**, ending the string and cooling down for three seconds; then on a held left click; then as a charge on **R** you let go of. On the way you use **Finisher**, a move's cooldown, the **Held** and **Release** timings, **Min Held** and **Immediate**.

**You need:**

| What | From |
| --- | --- |
| `my_light` (`Light1`, `Light2`, `Light3`), `my_combo` naming it, and `my_kit` granting `my_combo` on `input.attack` | [Your First Combo](./first-combo.md) |
| The tag table `my_tags` | [Example: `my_tags`](../tags.md#example-my-tags) |
| The input context `my_combat`, live in third person | [Example: the Left Click in Third Person](../../movement/input/input-contexts.md#example-the-left-click-in-third-person) |

| Step | You add | It does |
| --- | --- | --- |
| [1](#_1-put-heavy-attack-on-r) | **R** → **Heavy Attack** in `my_combat` | **R** presses `input.attack.heavy` |
| [2](#_2-declare-the-cooldown-tag) | `cooldown.my.heavy` in `my_tags` | The tag the heavy cools down by |
| [3](#_3-make-the-heavy-montage) | A montage, `heavy` | An overhand throw, its blow, its cancel point |
| [4](#_4-add-the-heavy-move) | A move `Heavy` and four ways on to it | **R** from nothing, or inside a swing's `next` |
| [5](#_5-let-the-grant-hear-r) | `input.attack.heavy` on `my_combo`'s grant | The combo hears **R** |
| [6](#_6-play-it) | | |

Then two variants: [on a held click](#variant-heavy-on-a-held-click), and [as a charge](#variant-a-charged-heavy-on-r).

## 1. Put Heavy Attack on R

1. Open the input context `my_combat`.
2. **Bindings** → **+**: **Key Source** **Raw Key**, **Key** `key.keyboard.r`, **Action** **Heavy Attack** (`es_attack_heavy`). Add no trigger.
3. **Save**.

| Why | |
| --- | --- |
| **Heavy Attack** | A built-in action that already carries `input.attack.heavy`, see [The Built-in Actions](../../movement/input/input-actions.md#the-built-in-actions) |
| **R** | Free in Minecraft's default controls, and not used by `my_keys` |
| `my_combat` | Live in third person, as the left click is: in first person **R** does nothing |
| No trigger | The action then triggers for as long as the key is down, and its tag stays down with it. The hold and the charge below need that: a **Pressed** or **Tap** trigger would make every press a blip |

## 2. Declare the Cooldown Tag

Open `my_tags`, **Tags** → **+**: **Tag** `cooldown.my.heavy`, **Comment** `Held while Heavy cools down`. **Save**.

## 3. Make the `heavy` Montage

<figure><img src="/assets/entitystudio/gameplay/combo-heavy-montage.webp" alt="The heavy montage in its editor, the playhead at 0.900 of 1.333 s: the preview shows es_player bent forward with the right arm brought down in front of the body, mid-throw; on the timeline, trident_throw_right fills the DefaultSlot row, and on the Notifies row the pink Montage Notify Hit sits under the playhead at 0.9 s and the purple Combo Cancel Point at 1.0 s"><figcaption><code>heavy</code> after step 3, the playhead on <code>Hit</code> at 0.9 s: the arm is coming through. The cancel point follows at 1.0 s.</figcaption></figure>

1. Resources → **Animation** → **Montage**, your folder → **Add a New Resource**, rename it `heavy`, double-click it.
2. Drag the clip `trident_throw_right` (Resources → **Animation Clip**) onto the **DefaultSlot** row: 1.33 s, the right arm brought over the head and forward. If `swing` plays on `UpperBody`, click the **DefaultSlot** header and set its **Slot Name** to `UpperBody` too. In **Basic Settings**, leave **Group** on `DefaultGroup`, and the blends as they are.
3. Scrub to 0.9 s, where the arm comes forward: it is drawn back by 0.45 s, held there, and thrown forward from about 0.85 s to 1.05 s. On the **Notifies** row, right-click there → **Add Notify...** → **Montage Notify**, **Name** `Hit`, **Time** 0.9.
4. Right-click the track at 1.0 s → **Add Notify...** → **Combo Cancel Point**. Leave its **Name** empty.
5. **Save**.

| Why | |
| --- | --- |
| `trident_throw_right` | `es_player` has no sword clips. The overhand throw reads as a big committed blow beside the 0.3 s swings: the body sinks and draws the arm back for most of a second before it comes through |
| `Hit` | `my_combo`'s graph already deals `my_damage` at every **Montage Notify** of the move playing: the heavy hurts with no change to the ability. To hit harder, **Branch** on **Event On Combo Move Notify**'s **Move** and pass a larger `data.damage` for `Heavy`, as [Your First Combo](./first-combo.md) suggests for `Light3` |
| The cancel point at 1.0 s | Nothing goes on from a finisher with no ways of its own, so it marks only where the throw's recovery begins: what a move holds as **Committed Tags** is let go of there, and a way you add out of `Heavy` later would go on there |
| The same slot and group as `swing` | A move's montage must cut the one before it, and only does within one group |

## 4. Add the Heavy Move

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-build.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-build.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-build.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-build.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Steps 1 to 4: <code>heavy</code> dropped below the string and renamed <code>Heavy</code>; <b>Finisher</b>, three seconds of cooldown on <code>cooldown.my.heavy</code> (the yellow warning goes as the tag is picked); the ways from the <b>Entry</b> and from <code>Light1</code> set by hand, those from <code>Light2</code> and <code>Light3</code> skipped ahead; saved.</figcaption>
</figure>

1. Open `my_light`. Drag the montage `heavy` from Resources onto the canvas. Rename the new box `Heavy`.
2. With `Heavy` selected, in **Details**:

   | Group | Row | Set to |
   | --- | --- | --- |
   | **Move** | **Finisher** | On |
   | **Cost, Cooldown and Effects** | **Cooldown Seconds** | 3 |
   | **Cost, Cooldown and Effects** | **Cooldown Tags** | `cooldown.my.heavy` |

3. Draw four ways to `Heavy`, from the **Entry** pill and from each light move, and set them:

   | Way on | **Input** | **Timing** | **Window** |
   | --- | --- | --- | --- |
   | Entry → Heavy | `input.attack.heavy` | **Press** | (none on an **Entry** way) |
   | Light1 → Heavy | `input.attack.heavy` | **Press** | `next` |
   | Light2 → Heavy | `input.attack.heavy` | **Press** | `next` |
   | Light3 → Heavy | `input.attack.heavy` | **Press** | `next` |

4. **Save**.

<figure><img src="/assets/entitystudio/gameplay/combo-heavy-graph.webp" alt="my_light with Heavy: Light1, Light2 and Light3 in a row joined by ways marked attack and attack [next]; Heavy below them, reached by a way marked heavy from the Entry and one marked heavy [next] from each light move; Heavy selected, its Details with Name Heavy, Montage heavy, Cancel Point Earliest (1.00 s on the montage), After Its Windows Nothing, Finisher ticked; under Cost, Cooldown and Effects an empty Cost, Cooldown Seconds 3 and Cooldown Tags cooldown.my.heavy"><figcaption><code>my_light</code> after step 4, <code>Heavy</code> selected: <b>Finisher</b> on, <b>Cooldown Seconds</b> 3, <b>Cooldown Tags</b> <code>cooldown.my.heavy</code>, and its cancel point read off <code>heavy</code> at 1.00 s.</figcaption></figure>

| Why | |
| --- | --- |
| **Finisher** | While `Heavy` plays, a left click starts nothing: the string is over until the throw ends. Without it, a click during the throw would start `Light1` at its cancel point |
| **Cooldown Seconds** 3, **Cooldown Tags** | The built-in `es:cooldown` goes on the body as `Heavy` starts, holding `cooldown.my.heavy` for 3 s. While it is held, no way leads to `Heavy` |
| **Cost** left empty | The group's first row: the heavy is free. Filled in, it is checked before a way to `Heavy` is taken and paid as `Heavy` starts, after its cooldown, see [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md) |
| Entry → Heavy | **R** with nothing playing starts the ability at `Heavy` |
| A way from each light move, in `next` | **R** inside a swing's `next` goes on to `Heavy` at that swing's cancel point. **R** becomes one of each swing's own keys, so outside `next` it does nothing; see [Where the Heavy Key Works](#where-the-heavy-key-works) for the other choices |
| Out of `Light3` too | `Light3` has no way on the left click, but it now has one on **R**: the string can end on the heavy after the third swing |

## 5. Let the Grant Hear R

1. Open `my_kit`. On the **Grant** row of `my_combo`, **Input Tags** → **+** → `input.attack.heavy`. It now lists `input.attack` and `input.attack.heavy`.
2. **Save**, then `/es reload` in the world.

A combo hears only the keys its grant lists. Without this row **R** reaches nothing, though the graph has ways on it.

## 6. Play It

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-finisher.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-finisher.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-finisher.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-finisher.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>R alone throws, and es:cooldown appears under Effects; R again does nothing. Three seconds later, click, click, R: right, left, the throw, and clicks during it do nothing until it ends.</figcaption>
</figure>

| You do | What happens |
| --- | --- |
| **R**, nothing playing | `Heavy`: the arm comes over and at `Hit` the zombie takes the same blow as from a swing, 5.904 through its 2 armour. The ability ends as the throw plays out |
| **R** again within 3 s | Nothing. **F3 + E** lists `es:cooldown` under **Effects**, granting `cooldown.my.heavy` |
| Click, then **R** inside the swing | `Light1`, then `Heavy` at `Light1`'s cancel point (at once if you pressed after it) |
| Click, click, click, **R** | `Light1`, `Light2`, `Light3`, then `Heavy` |
| **R** in the first 0.05 s of a swing | Nothing: before `next`, and **R** is the swing's own key now |
| Click, then **R** within 3 s of the last heavy | The swing plays out and nothing follows: its way to `Heavy` is passed over, and **R** does not fall through to the **Entry** |
| Clicks during the throw | Nothing: `Heavy` is a **Finisher**. Once it ends, a click starts `Light1` |
| Click and **R** both inside a swing's `next`, before its cancel point | Whichever came first. The second press is lost: only the first queued press counts |

The heavy's super armour, and the other things a move can hold while it plays: [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md).

## What Finisher Does

| While the move plays | **Finisher** off | **Finisher** on |
| --- | --- | --- |
| A press of a key that is not one of its own | The **Entry**'s way for it, at the move's cancel point | Nothing |
| Its own key once past its windows, **After Its Windows** **Back to Entry** | The **Entry**'s way for it | Nothing |
| The same, **Itself (Loop)** | The move again | The move again |
| Its own ways on | Taken as usual | Taken as usual |
| Once it has ended | | Every key works again, from the **Entry** |

A finisher closes the string, not the moves after it: give `Heavy` a way on of its own (a follow-up slash on a click in a window of `heavy`) and that way still works.

## Where the Heavy Key Works

Which ways you draw on **R** decides where it works. The rules are on [How the Next Move Is Chosen](./choosing-the-next-move.md).

| Ways on `input.attack.heavy` | **R** from nothing | **R** during `Light1` or `Light2` | **R** during `Light3` |
| --- | --- | --- | --- |
| Entry → Heavy only | `Heavy` | `Heavy` at the swing's cancel point, pressed anywhere in the swing: **R** is not the swing's own key, so it starts another string from the **Entry** | The same. Nothing if `Light3` is a **Finisher** |
| Entry → Heavy, and a way from each light move in `next` (this page) | `Heavy` | `Heavy`, only if pressed inside `next` | `Heavy` inside `next`, **Finisher** or not |
| Light3 → Heavy in `next` only | Nothing | Nothing | `Heavy` inside `next`: the heavy only ever ends the full string |

## Variant: Heavy on a Held Click

Hold the third click instead of pressing **R**: tap and the string goes round as before; hold and it ends on the heavy.

1. Open `swing`. On the **Notifies** row, add a second **Combo Window** (**Add Notify State...** → **Combo Window**): **Window Name** `late`, **Time** 0.2, **Duration** 0.1, to the end. **Save**.
2. In `my_light`, draw another way from `Light3` to `Heavy`: **Input** `input.attack`, **Timing** **Held**, **Window** `late`. The marker reads `attack held [late]`. **Save**.

| Why | |
| --- | --- |
| **Held** | Taken while the left button is still down as `late` opens, with no new press: the click that started `Light3`, kept down |
| A window from 0.2 s | A normal click is let go long before: it must not count as a hold. With **Whole Move**, any click held for two ticks would take the way |
| `late` on `swing` | `Light3` plays `swing`. `Light1` plays it too, but no way out of `Light1` names `late`, so there it does nothing |
| A tap still goes round | A **Held** way is not a **Press** way: the left click is still not one of `Light3`'s own keys, so a click during `Light3` starts `Light1` at its cancel point, as before |

| Time | Playing | Left button | What happens |
| --- | --- | --- | --- |
| 0.00 | Nothing | Down, up at 0.08 | `Light1` |
| 0.10 | `Light1` at 0.10 | Down, up at 0.18 | `Light2` is queued, and starts at 0.20 |
| 0.30 | `Light2` at 0.10 | Down, and kept down | `Light3` is queued, and starts at 0.40 |
| 0.60 | `Light3` at 0.20 | Still down | `late` opens with the button down, at the cancel point: `Heavy` at once |
| 0.45 instead | `Light3` at 0.05 | Let go | No hold when `late` opens: `Light3` plays out, and the ability ends |

`Heavy`'s cooldown counts here too: held within 3 s of the last heavy, nothing happens.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-heavy-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-heavy-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-hold.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-heavy-hold.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Quick clicks go round; with the third click held down, the throw follows as the third swing reaches 0.2 s.</figcaption>
</figure>

## Variant: A Charged Heavy on R

**R** from nothing raises the arm and holds it; let go after half a second for the heavy, sooner for a light swing.

```mermaid
flowchart LR
    E(["Entry"]) --> C["Charge"]
    C --> H["Heavy: held 0.5 s"]
    C --> L["Light1: any release"]
```

1. **The montage.** A new montage `charge`: drag `trident_aim_right` onto the slot row (the same slot as `swing`). Select the **Default** section marker and set its **Next Section** to `Default`: the label reads `Default (loop)`. No **Montage Notify**, no **Combo Cancel Point**. **Save**.
2. **The move.** In `my_light`, drag `charge` onto the canvas and rename it `Charge`. Turn on **Finisher**.
3. **The way in.** Right-click the marker of Entry → Heavy → **Delete Way On**. Draw Entry → Charge: **Input** `input.attack.heavy`, **Timing** **Press**.
4. **The ways out**, drawn in this order:

   | **Order** | Way on | **Input** | **Timing** | **Min Held** | **Immediate** |
   | --- | --- | --- | --- | --- | --- |
   | 1 | Charge → Heavy | `input.attack.heavy` | **Release** | 0.5 | On |
   | 2 | Charge → Light1 | `input.attack.heavy` | **Release** | 0 | On |

5. **Save**, and `/es reload`.

The markers read `heavy released after 0.5s` and `heavy released`. The ways from the light moves to `Heavy` stay.

| Why | |
| --- | --- |
| A looping section | `Charge` holds the raised arm for as long as **R** is down. Nothing ends the loop but a way out, or something cutting the combo |
| **Release** | Taken as **R** comes up. **Min Held** counts from the moment **R** went down, which is when `Charge` started |
| Heavy first | A move's release ways are tried in **Order**: the longest **Min Held** first, or the 0 s way would take every release |
| The 0 s way to `Light1` | Every release leaves the charge. Without it, a release under 0.5 s would leave `Charge` looping on with the key up |
| **Immediate** | With no **Combo Cancel Point**, a release waits for the montage's end, which a loop reaches only as a lap ends: `trident_aim_right` is 2.5 s, so **R** let go 1 s in gives the throw 1.5 s later. **Immediate** goes on at the release |
| **Finisher** on `Charge` | A left click during the charge is another string's press: it would start `Light1` from the **Entry** at the charge's cancel point, its montage's end. As a finisher, the click does nothing |
| The light moves' ways to `Heavy` stay | **R** inside the string stays an instant heavy; only **R** from nothing charges |

| You do | What happens |
| --- | --- |
| Hold **R**, let go after a second | The arm rises and stays up; on release, the throw |
| Tap **R** | The arm starts to rise; on release, `Light1` |
| Hold **R** within 3 s of the last heavy, let go after a second | `Light1`: the way to `Heavy` is passed over while it cools down, and the next release way is taken |
| Click, then **R** inside `next` | `Heavy` at the swing's cancel point, no charge: the light move's own way |

::: info R during a string, from the Entry
Delete the light moves' ways to `Heavy`, and **R** during a swing starts another string: `Charge`, queued for the swing's cancel point. A quick **R** let go of while the press is still queued is kept for `Charge`: it starts at the cancel point and takes the release at once, held for as long as **R** was down. A tap gives `Light1`.
:::

To refuse the charge altogether while `Heavy` cools down, give the Entry → Charge way **Blocked Tags** `cooldown.my.heavy`: **R** then does nothing for those 3 s.

On a player's body the player's game decides the release, with the hold it measured, and the server takes that hold as said. See [Multiplayer and Debugging](./multiplayer-and-debugging.md).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-charge.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-charge.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-charge.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-charge.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>R held a second, the throw; R tapped, a right swing; R held again while Heavy cools down, a right swing. Each release goes on at once on the player's game, and a tick later on the server.</figcaption>
</figure>

## Pitfalls

| Symptom | Cause |
| --- | --- |
| **R** does nothing at all | `my_kit`'s grant does not list `input.attack.heavy`; the binding is not in `my_combat`, or you are in first person; the **Entry** has no way on **R** |
| **R** during a swing does nothing | It came before `next`, or `Heavy` is cooling down, or the body cannot pay `Heavy`'s **Cost**, or another press was already queued |
| **R** works from nothing but never inside the string | The ways from the light moves name a window their montage does not have: such a way is never taken, and **R**, being the swing's own key, does not fall through to the **Entry** either |
| Clicks during the heavy start the string again | **Finisher** is off on `Heavy` |
| The heavy hurts as much as a swing | Expected: the same `Hit` chain runs for every move. **Branch** on **Move** for a stronger effect |
| The held click never gives the heavy | `late` not saved on `swing`, or not named; the way's **Timing** is not **Held**; the binding has a **Pressed** trigger; the body held `state.ability_input_blocked` while `late` was open (blocked input holds back a hold as it does a press) |
| The heavy comes on a normal click | The **Held** way's **Window** is **Whole Move**, or `late` opens too early |
| The charge never ends | No release way with **Min Held** 0 |
| Every release gives `Light1` | The `Light1` way is first in **Order**, or `Heavy` is cooling down |
