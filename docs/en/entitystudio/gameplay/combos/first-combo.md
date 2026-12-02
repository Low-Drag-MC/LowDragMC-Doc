# Your First Combo

Three left clicks, three blows: right arm, left arm, right arm, each one hurting what is in front of `my_character`. On this page the montages get the windows that time a combo, a combo graph `my_light` strings three moves together, and a new ability `my_combo` plays it in place of `my_attack`. Each part is explained on the pages after this one.

**You need:**

| What | From |
| --- | --- |
| `my_character` with the **Ability System**, the left click in third person on **Attack** (`my_combat`), and the ability set `my_kit` granting `my_attack` on `input.attack` | [Your First Ability](../first-ability.md), [Example: Moving `my_attack` into an Ability Set](../abilities/granting-and-activation.md#example-moving-my-attack-into-an-ability-set) |
| The montage `swing` (one `swing_right`, 0.3 s), with its **Montage Notify** `Hit` at 0.15 s and its blends at 0.05 and 0.1 | [Your First Ability](../first-ability.md#_5-mark-the-blow-on-swing) |
| The effect `my_damage` as the effects pages leave it: the **Damage Formula**, given `data.damage` 6 by the ability, and a push from **Knock Back Target**; and the poison `my_poison` | [Example: The Attack Decides the Damage](../effects/calculations.md#example-the-attack-decides-the-damage), [Example: Knockback on Every Hit](../effects/components.md#example-knockback-on-every-hit), [Example: a Poisoned Blade](../effects/duration-and-stacking.md#example-a-poisoned-blade) |
| `my_anim` with a **Slot** node for the slot `swing` plays on | [The Slot Node](../../animation/montages/slots-and-groups.md#the-slot-node) |

| Step | You add | It does |
| --- | --- | --- |
| [1](#_1-make-swing-back) | A montage, `swing_back` | The second blow, with the left arm |
| [2](#_2-mark-the-windows) | A **Combo Window** and a **Combo Cancel Point** on both montages | When a click counts, and where the next swing starts |
| [3](#_3-make-the-combo-graph) | A combo graph, `my_light` | Three moves and the ways from one to the next |
| [4](#_4-make-the-ability) | An ability, `my_combo` | Plays `my_light`, and damages at every `Hit` |
| [5](#_5-grant-it) | `my_combo` in `my_kit`, in place of `my_attack` | The left click starts the combo |
| [6](#_6-play-it) | | Three clicks, three blows |

## 1. Make `swing_back`

1. Resources → **Animation** → **Montage**, your folder → right-click empty space → **Add a New Resource**. Rename it `swing_back` and double-click it.
2. Drag the clip `swing_left` (Resources → **Animation Clip**) onto the **DefaultSlot** row. If `swing` plays on `UpperBody` (from [An Upper-Body Slot](../../animation/montages/slots-and-groups.md#an-upper-body-slot)), click the **DefaultSlot** header and set its **Slot Name** to `UpperBody` too.
3. **Basic Settings**: **Name** `swing_back`; **Blend In** → **Time** 0.05; **Blend Out** → **Time** 0.1. Leave **Group** on `DefaultGroup`, as `swing` has it.
4. On the **Notifies** row, right-click the track at about 0.15 s → **Add Notify...** → **Montage Notify**. In the **Inspector**, **Name** `Hit`, **Time** 0.15.
5. **Save**.

| Why | |
| --- | --- |
| Short blends | `swing_left` is 0.3 s long. With the default 0.25 s blends it never reaches full weight, see [Short Montages](../../animation/montages/blending.md#short-montages) |
| The same slot and group as `swing` | Each move's montage cuts the one before it, which only happens within one group. And a montage on a slot the blueprint does not play does not show |
| `Hit` | The moment the blow lands: `swing_left` raises the left arm by 0.1 s and brings it down through the rest of the clip, as `swing_right` does the right. The ability hears it, see step 4 |

## 2. Mark the Windows

Do this on `swing`, then on `swing_back`.

1. Open the montage. On the **Notifies** row, right-click the track at about 0.05 s → **Add Notify State...** → **Combo Window**. In the **Inspector**: **Window Name** `next`, **Time** 0.05, **Duration** 0.25, so it runs to the end of the montage.
2. Right-click the track at 0.2 s → **Add Notify...** → **Combo Cancel Point**. **Time** 0.2. Leave its **Name** empty.
3. **Save**.

<figure><img src="/assets/entitystudio/gameplay/combo-montage-windows.webp" alt="The swing montage in its editor: on the Notifies row, track 1 holds the pink Montage Notify Hit at 0.15 s and the purple Combo Cancel Point at 0.2 s, and track 2 the purple Combo Window bar next from 0.05 s to the end of the 0.3 s montage, selected; the Inspector reads Combo Window: Tag None, Count 1, Window Name next, then Time 0.05 and Duration 0.25"><figcaption><code>swing</code> after step 2: <code>Hit</code> (pink) and the cancel point (purple) on the first track, the window <code>next</code> on the second, selected, with its <b>Window Name</b> in the <b>Inspector</b>.</figcaption></figure>

What each part of `swing` now does with a click:

| Time | On the montage | A click here |
| --- | --- | --- |
| 0 – 0.05 s | Before the window | Is lost: too early. It is not kept for later |
| 0.05 – 0.2 s | `next` open; `Hit` at 0.15 s | Waits for the cancel point: the next swing starts at 0.2 s |
| 0.2 – 0.3 s | `next` open, past the cancel point | Starts the next swing at once |
| After 0.3 s | The swing is over | The combo ended with it: the click starts the string again |

| Why | |
| --- | --- |
| One name, `next`, on both | A way on names a window by its **Window Name**. Both montages use the same name, so the same way setting works out of either |
| The window opens early | A click before it is thrown away, not saved for later, so a quick double-click is wanted inside it |
| The cancel point after `Hit` | The next swing cuts this one at the cancel point, and a notify after the cut never fires. At 0.2 s the blow at 0.15 s has always landed |
| No **Name** on the cancel point | A name is for a montage with several cancel points that different moves pick from. A move that picks none takes the earliest |

Every setting of both, and the other windows a combo move can carry: [Montages for Combos](./montages-for-combos.md).

## 3. Make the Combo Graph

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-editor-build-my-light.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-editor-build-my-light.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-build-my-light.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-editor-build-my-light.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Steps 1 to 7: <code>my_light</code> made and opened, <code>swing</code>, <code>swing_back</code> and <code>swing</code> dropped on (boxes <code>swing</code>, <code>swing_back</code>, <code>swing 2</code>), renamed, three ways drawn and given their <b>Input</b> and <b>Window</b>, saved. The second and third rename and the last way's rows are skipped ahead.</figcaption>
</figure>

1. Resources → **Gameplay Abilities** → **Combo Graph** (the last page of the group), your folder → right-click empty space → **Add a New Resource**. Rename it `my_light` and double-click it.
2. It opens in a tab of its own: the **Graph** pane on the left, with an **Entry** pill on it, and the **Details** pane on the right.
3. Drag the montage `swing` from Resources → **Animation** → **Montage** onto the empty canvas. A box appears, named `swing`, playing it. Drag `swing_back` beside it, then `swing` again: boxes `swing_back` and `swing 2`.
4. Rename the three boxes: select one, and in **Details** → **Move** set its **Name** (or right-click it → **Rename Move**). `swing` becomes `Light1`, `swing_back` becomes `Light2`, `swing 2` becomes `Light3`.
5. Draw the ways on: drag from the **Entry** pill's frame to `Light1`, from `Light1`'s dark outer frame to `Light2`, from `Light2`'s to `Light3`. Each new way is drawn grey, marked `?`: it takes no input yet.
6. Click each way's round marker and set it in **Details**:

| Way on | **Input** | **Timing** | **Window** |
| --- | --- | --- | --- |
| Entry → Light1 | `input.attack` | **Press** (as it comes) | (an **Entry** way has none) |
| Light1 → Light2 | `input.attack` | **Press** | `next` |
| Light2 → Light3 | `input.attack` | **Press** | `next` |

7. **Save** (in the bar above the graph).

The markers now read `attack`, `attack [next]` and `attack [next]`: the input tag's last part, and the window in brackets.

| Why | |
| --- | --- |
| One move per swing, `swing` twice | A move is a montage played whole. Two moves may play the same montage; they are told apart by their names |
| **Window** `next` | Picked from the windows on the montage of the move the way leaves. **Whole Move**, the default, would take a click anywhere in the swing |
| Nothing out of `Light3` | See [What Happens After the Third](#what-happens-after-the-third) |

Every row of a move and of a way on: [The Combo Graph Editor](./combo-editor.md).

## 4. Make the Ability

<figure><img src="/assets/entitystudio/gameplay/combo-ability-graph.webp" alt="my_combo in its tab: Event Activate Ability alone at the top left, wired to nothing; Event On Combo Move Notify into Line Trace By Channel, whose Start and End come from Get Host Entity, Entity Info with Eye Position and Look Direction, Vector Scale (scale 5) and Vector Add; the trace on into Set Effect Parameter (data.damage, Magnitude 6) on Make Outgoing Gameplay Effect Spec of my_damage, then Apply Gameplay Effect Spec To Target and Apply Gameplay Effect To Target on my_poison, both fed by Ability Target Data From Hit Result; the Details pane with Triggers open: an empty Ability Triggers list and Combo Graph my_light"><figcaption><code>my_combo</code> after this step: <b>Event Activate Ability</b> on its own, the hit hung on <b>Event On Combo Move Notify</b>, and <b>Combo Graph</b> <code>my_light</code> under <b>Triggers</b>.</figcaption></figure>

1. Resources → **Gameplay Abilities** → **Gameplay Ability**, your folder → **Add a New Resource**. Rename it `my_combo` and double-click it.
2. **Details** → **Tags** → **Asset Tags** → **+**, and pick `ability.attack`.
3. **Details** → **Triggers** → **Combo Graph**: pick `my_light`, or drag it from the Resources panel onto the row.
4. In the graph, leave **Event Activate Ability** where it is, wired to nothing. Add the hit, the same chain `my_attack` has once the effects pages are done with it (the trace of [Your First Ability](../first-ability.md#_6-make-the-ability), the spec of [Example: The Attack Decides the Damage](../effects/calculations.md#example-the-attack-decides-the-damage), the poison of [Example: a Poisoned Blade](../effects/duration-and-stacking.md#example-a-poisoned-blade)), hung on the combo's notify entry instead of the montage task, and with a trace that reaches 5 blocks instead of 3:

| Node (right-click → **Add Node**) | Set | Wire |
| --- | --- | --- |
| **Event On Combo Move Notify** (in **Ability**) | | Into **Line Trace By Channel** |
| **Get Host Entity** | | Into **Entity Info** |
| **Entity Info**, with the blocks **Eye Position** and **Look Direction** | | |
| **Vector Scale** | **Look Direction** scaled by 5 | Into **Vector Add** |
| **Vector Add** | **Eye Position** + the scaled direction | |
| **Line Trace By Channel** | **Start** ← **Eye Position**, **End** ← **Vector Add**. **Trace Channel** left on **Vanilla Aim** | On into **Set Effect Parameter** |
| **Ability Target Data From Hit Result** (in **Target Data**) | Its input ← the trace's **Blocking Hit** | Into the **Target Data** of the two apply nodes below |
| **Make Outgoing Gameplay Effect Spec** (in **Ability**) | **Effect** `my_damage` | Into **Set Effect Parameter**'s **Spec** |
| **Set Effect Parameter** (in **Effects**) | **Data Tag** `data.damage`; **Magnitude** 6 | On into **Apply Gameplay Effect Spec To Target** |
| **Apply Gameplay Effect Spec To Target** (in **Ability**) | **Effect Spec Handle** ← **Set Effect Parameter**'s output | On into **Apply Gameplay Effect To Target** |
| **Apply Gameplay Effect To Target** (in **Ability**) | **Effect** `my_poison` | |

5. **Save**.

| Why | |
| --- | --- |
| **Event Activate Ability** wired to nothing | It still runs first; the combo starts after it, at the move the **Entry**'s way names. A montage played from here would be cut by `Light1`, and an **End Ability** here would end the ability before any move played |
| No **End Ability** anywhere | The combo ends the ability by itself: when a move plays out with no click waiting, or when something cuts it short |
| **Event On Combo Move Notify** | Runs for every **Montage Notify** of whichever move is playing: `Hit` in `Light1`, `Light2` and `Light3` alike. Its **Move** pin says which move, its **Notify Name** which notify. `Hit` is the only one here; with several, **Branch** on **Notify Name** |
| A trace of 5 blocks | Every blow pushes the zombie back (the **Knock Back Target** on `my_damage`), and in a quick string the next blow comes 0.15 s later, while it is still flying. A zombie 3 blocks in front is 3.5 blocks out by `Light2`'s blow and nearly 5 by `Light3`'s: past `my_attack`'s 3 blocks |
| `data.damage` 6 on a spec | `my_damage` runs the **Damage Formula**, which reads the blow from `data.damage`: applied without it, the blow is the attacker's attack power, 1: 0.94 through a zombie's armour of 2 |
| A blow per move of its own | **Branch** on **Move** before the trace, and pass a larger `data.damage` for `Light3` |
| **Asset Tags** `ability.attack` | The built-in stuns stop abilities tagged `ability.attack`: stunned, the string stops and the click does nothing |
| No cost, no cooldown | Not needed for a first combo. Stamina per string or per swing, and a cooldown on a move: [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md) |

The notify runs on the player's game and on the server alike, as `my_attack`'s **On Notify Begin** did: the zombie is hurt by the server's run, once per move. Three clicks are three blows of 5.904 on a zombie (6 through its own armour of 2), each with the poison's bite on top.

## 5. Grant It

1. Open `my_kit`. In **Abilities**, the **Grant** row with `my_attack`: set **Ability** to `my_combo`. **Input Tags** stays `input.attack`.
2. **Save**.

| Why | |
| --- | --- |
| Replace `my_attack`, do not add beside it | Two grants on `input.attack` both start on one click: `my_attack`'s swing and the combo's would cut each other |
| **Input Tags** `input.attack` | A combo hears only the presses of the tags its grant lists. List every input tag the graph's ways use: here, only `input.attack` |

`my_attack` stays in your library, unused. Nothing else of `my_kit` changes: `my_dodge` on **V** and the effects stay.

## 6. Play It

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/combo-light-in-game.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/combo-light-in-game.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/combo-light-in-game.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/combo-light-in-game.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>One click, then three quick ones and a fourth: each blow lands, the F3 + E card's Abilities rows follow the string, and the fourth click starts Light1 again.</figcaption>
</figure>

1. **File → Exit**, and run `/es reload`.
2. **F5** for third person, a zombie within three blocks in front of you (`/es mount @e[type=zombie] hud es:health_bar additive` shows what it has left). Each blow pushes it back about two blocks (the **Knock Back Target** on `my_damage`): close in again before the next string.
3. Click once; then three times quickly.

| You do | What happens |
| --- | --- |
| One click | `Light1`: the right arm swings; at `Hit` the zombie loses 5.904 (6 through its armour of 2), is pushed back, and the poison starts to bite. The ability ends with the swing |
| Three quick clicks | Right, left, right: `Light1`, `Light2`, `Light3`, each blow landing. The second and third start at the swing before's cancel point, or at once if you click after it |
| Click, wait, click | Two `Light1`s: the first swing ended before the second click, so the string started over |
| Click twice within the first 0.05 s of a swing | The second click is lost: `next` was not open yet |
| Keep clicking | After `Light3`, `Light1` again, and round: see below |
| **F3 + E** while clicking | **Abilities** lists `my_combo  ▶ running  [input.attack]`, and under it the server's run's task line, such as `Combo: Light2 @ 0.15 → Light3`: the move playing, where its montage is on the server, and the move a click is waiting to start. The server's playhead is a tick or so behind your game's |

Three quick clicks are over in 0.7 s: three distinct swings, but fast. For weightier swings, lower each move's **Play Rate** in `my_light` (0.8 makes the string 0.9 s); its windows and cancel point stretch with it.

### What Happens After the Third

`Light3` has no way on of its own, and the **Entry** does not start it. So for `Light3`, a click of `input.attack` is not one of its own keys: it counts as the start of a new string, and the **Entry**'s way to `Light1` goes on at `Light3`'s cancel point. Keep clicking and the string goes round: right, left, right, right, left, right.

| To | Do |
| --- | --- |
| Stop after three | Select `Light3`, turn on **Finisher**. A click during it now does nothing; once it has played out, the next click starts `Light1` |
| Keep going round | Leave it as it is |

The rules behind this, and **After Its Windows** for a move that has ways of its own: [How the Next Move Is Chosen](./choosing-the-next-move.md).

| Something is off | Look at |
| --- | --- |
| A click does nothing at all | `my_kit`'s row: **Ability** not `my_combo`, or **Input Tags** not exactly `input.attack`. The **Entry** → `Light1` way has no **Input** (grey, `?`). You are in first person, where `my_combat` is not live |
| Nothing, and the log says `the ability 'my_combo' names the combo graph '…', which its library does not have` | `my_light` not saved, or renamed after you picked it: pick it again in **Combo Graph** |
| Only `Light1` ever plays | The clicks come after the swing has ended. Or the way's **Window** names a window the move's montage does not have (renamed since, or the montage not saved after step 2): such a way is never taken, and its **Window** row says so in red, `Not on the montage - never taken` |
| The second swing starts only once the first has played out | No **Combo Cancel Point** on the montage, or it was not saved: the move plays out first |
| The swings play, nothing is hurt | The chain hangs off **Event Activate Ability** instead of **Event On Combo Move Notify**; the **Effects** folder's apply nodes instead of the **Ability** folder's; no **Set Effect Parameter** `data.damage`, so the blow is attack power 1, a scratch of 0.94 through the zombie's armour; `Hit` placed after the cancel point, so the next swing cuts it first; the zombie further than the trace reaches |
| Two swings fight, or one stutters | `my_attack` is still granted on `input.attack` beside `my_combo` |
| A swing does not show, but the zombie is hurt | `swing_back` is on a slot `my_anim` does not play |
| `/es ability activate @s my_combo` says it `is a combo ability and was not started` | It cannot start a combo: it gives no press. Press the key |

::: info The dodge cuts the string
**V** during a swing dashes, and the string is over; a click during the dash starts `Light1`, which cuts the dash. Each ability's montage stops the other's. Making them take turns is [Cancels and Buffering](./cancels-and-buffering.md).
:::

## What You Just Used

| You did | It was | Read more |
| --- | --- | --- |
| Put a **Combo Window** `next` on each montage | When a click counts for the ways that name it | [Montages for Combos](./montages-for-combos.md#combo-window) |
| Put a **Combo Cancel Point** at 0.2 s | Where the next move starts | [Montages for Combos](./montages-for-combos.md#combo-cancel-point) |
| Made `my_light`, three moves, three ways on | A combo graph | [The Combo Graph Editor](./combo-editor.md) |
| Picked **Window** `next` on two ways | A click counts only inside that window | [How the Next Move Is Chosen](./choosing-the-next-move.md) |
| Named `my_light` in `my_combo`'s **Combo Graph** | One ability plays the whole string | [Combos](./index.md#how-it-hangs-off-an-ability) |
| Hung the hit on **Event On Combo Move Notify** | A **Montage Notify** of whichever move is playing | [Montages for Combos](./montages-for-combos.md#damage-montage-notify) |
| Granted it on `input.attack` | The grant lists every input the graph's ways use | [Granting and Activation](../abilities/granting-and-activation.md#input-tags) |

## Next

| Read | For |
| --- | --- |
| [Finishers, Holds and Charges](./finishers-and-charges.md) | A heavy blow on its own key that ends the string, on a hold, and as a charge |
| [Cooldowns, Costs and Tags](./cooldowns-costs-and-tags.md) | Stamina per swing, a cooldown on one move |
| [Cancels and Buffering](./cancels-and-buffering.md) | Dodging out of a swing's recovery, and a dodge pressed too early that waits for it |
