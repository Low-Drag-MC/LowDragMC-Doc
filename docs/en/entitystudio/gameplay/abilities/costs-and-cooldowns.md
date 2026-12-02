# Costs and Cooldowns

A **cost** is what an ability spends each time: stamina, mana, anything an attribute holds. A **cooldown** is how long until it may start again. Both are set in the ability's **Details**, both are checked before the ability starts, and both are paid only when the graph calls **Commit Ability** (an ability with a **Combo Graph** commits by itself, [below](#a-combo-ability)). This page covers the check and the payment, cost effects, cooldowns, the testing switches, and two examples on `my_character`: a swing that costs stamina, and a dodge on **V** with a two-second cooldown.

## Checking and Paying

| When | What happens to the cost and cooldown |
| --- | --- |
| Before the graph runs | **Checked** only: may the body pay, is it off cooldown. Either failing refuses the start, see [What Is Checked Before It Starts](./granting-and-activation.md#what-is-checked-before-it-starts) |
| **Event Activate Ability** runs | Nothing yet. The graph may look around first and decide not to happen, for free |
| **Commit Ability** | Checked again, then **paid**: the cost effects are applied and the cooldown starts. Returns true |
| **Commit Ability** returns false | It is cooling down now, or the body can no longer pay (it spent its stamina on something else meanwhile). Nothing was applied: end the ability |
| Never committed | Never pays, never cools down |

```mermaid
flowchart LR
    S["Start asked"] --> C["Cost and cooldown checked"]
    C --> E["Event Activate Ability"]
    E --> M["Commit Ability"]
    M --> P["Cost paid, cooldown started"]
```

### A Combo Ability

An ability with a **Combo Graph** commits itself as its first move starts, on the player's game and on the server alike: the **Cost** and the cooldown are checked on the first press and paid once for the whole combo. Its graph need not call **Commit Ability**; one that still does (in **Event Activate Ability** or as a move starts) is not charged twice, and its commit returns true. Refused at that point (cooling down, or the body can no longer pay), the ability is cancelled before any move plays. What each move costs or cools down goes in the move's own **Cost** and cooldown rows, see [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md#the-ability-s-own-cost-and-cooldown).

### The Nodes

In the node menu's **Ability** folder of an ability's graph.

| Node | Pins | Does | Returns |
| --- | --- | --- | --- |
| **Commit Ability** | | Checks, then pays the cost and starts the cooldown | Whether it went through |
| **Commit Ability Cost** | **Broadcast Commit Event** | Pays the cost alone, the cooldown left for later or never: "the mana goes when the blow lands" | False when the body can no longer pay; nothing was spent |
| **Commit Ability Cooldown** | **Broadcast Commit Event**, **Force Cooldown** | Starts the cooldown alone | False when it is already cooling down, unless **Force Cooldown** starts it again over the running one |
| **Check Ability Cost** | | Asks whether the body could pay now | Yes / no |
| **Check Ability Cooldown** | | Asks whether the ability is off cooldown | Yes / no |
| **Get Cooldown Time Remaining** | | Seconds left on its cooldown: what a cooldown bar is drawn from | 0 when not cooling down, -1 for one that never runs out |
| **Get Cooldown Duration** | | How long the running cooldown was set for: the bar's length | 0 when not cooling down |

**Broadcast Commit Event** tells the body's **Wait For New Ability Commit** tasks, before the check: they hear it even when the body could not pay. **Event Commit Execute** runs after a whole **Commit Ability** went through, not after the two partial ones. On the player's own game the two cooldown readers include its own guess, so a bar starts the moment the ability commits.

## Costs

| Row | What it holds |
| --- | --- |
| **Cost** | One effect, and the numbers handed to it. Under the picker, the line **This effect reads:** lists what the effect reads, each number not given yet marked *Not filled in - reads as 0* with a **Fill In** button; **Fill In** adds it to **Parameters**, where you set its **Value** |
| **Additional Costs** | More effects, each with its own **This effect reads:** line and **Parameters**. All are checked, all are paid together |

An effect rather than a number, so a cost can take any attribute, scale with level, and be changed by other effects. One cost effect that reads its amount from a parameter serves every ability: each gives its own amount in **Parameters**.

### Can the Body Pay?

| The cost effect | Checked as |
| --- | --- |
| An **Add (Base)** modifier | The attribute's current value plus the amount (with the ability's own **Parameters**) must not drop below zero |
| Any other modifier (a multiply, a custom magnitude) | Not checked: applied on commit, and clamped by the attribute's **Min** |
| A modifier on an attribute the body does not have | The body can never pay, and the log says so once. `es:stamina_cost` on a body without the stamina attributes never starts |

### The Built-in Cost Effects

| Effect | Reads | Does | Needs |
| --- | --- | --- | --- |
| `es:stamina_cost` | `data.cost` (no default: left out, it takes nothing and the log says so once) | Takes `data.cost` off `es:stamina` at once, and pauses its regeneration for `es:stamina_regen_delay` seconds (refreshed by every payment). Carries the asset tag `effect.cost` | The `es:stamina` attribute set, or a copy of it, in the body's **Attribute Sets** |
| `es:mana_cost` | `data.cost` | The same for `es:mana` and `es:mana_regen_delay`, and the same `effect.cost` | The `es:mana` set |

Stamina comes back through `es:stamina_regen`, an effect that is always on: every quarter second it adds a quarter of `es:stamina_regen` to `es:stamina`, and it sleeps while a cost has paused it. Put it in an ability set's **Effects** so the body always carries it. The attribute sets: [Attributes and Attribute Sets](../attributes.md#the-built-in-sets); every built-in effect: [Built-in Effects and Formulas](../built-ins/effects.md#stamina-and-mana).

## Cooldowns

The simple way: **Cooldown Seconds** and **Cooldown Tags**. On commit, the built-in effect `es:cooldown` is put on the body for that many seconds, holding your tags. While the body holds one of an ability's cooldown tags, the ability may not start.

| **Cooldown Seconds** | **Cooldown Tags** | **Custom Cooldown Effect** | The result |
| --- | --- | --- | --- |
| 0.5 | `cooldown.my.attack` | Empty | 0.5 s, during which the body holds `cooldown.my.attack`. The usual case |
| 0 | A tag | Empty | The built-in's own length: 1 s |
| 0.5 | Empty | Empty | No tag, so nothing ever counts as cooling down: the ability starts again at once. The yellow **Cooldown Check** line says so |
| Any | Any | Your effect | Your effect's duration, the seconds handed to it as `data.duration`. It cools down by the tags your effect grants and the **Cooldown Tags** |

| Rule | |
| --- | --- |
| The tag is the cooldown | Not the effect, not the seconds: whatever takes the tag away (removing the effect) ends the cooldown |
| A shared tag is a shared cooldown | Two abilities with `cooldown.my.dash` both wait for whichever ran last |
| Your own effect | For what the two rows cannot say: a cooldown an attribute shortens, one that does something while it lasts. A **Has Duration** effect whose **Duration Magnitude** reads `data.duration`, see [Effects](../effects/index.md) |

## Testing Switches

For testing only, from the chat (operators). They apply to every body, and every player's game is told.

| Command | Does |
| --- | --- |
| `/es ability ignorecooldowns true` | Cooldowns stop nothing. A full commit still starts one, so the debugger still shows it counting; **Commit Ability Cooldown** alone starts none. A combo move's cooldown is neither asked nor put on |
| `/es ability ignorecosts true` | Costs stop nothing. A full commit still pays, so stamina still drops, down to its minimum; **Commit Ability Cost** alone pays nothing. A combo move's **Cost** is neither checked nor taken |
| `/es ability globalscale 0.5` | Montages played by **Play Montage And Wait** and a combo's moves run at half speed, and **Wait Delay** waits twice as long (0 to 100, 1 normal). For watching a fast ability slowly. **Play Anim And Wait** is not scaled |
| `/es ability ignorecooldowns` (no value) | Says what the switches are now |

Turn them back with `false` and `1`: they stay on until you do, from one world to the next. How the debugger shows them and how long they last: [Cheats](../debugging.md#cheats).

## Example 1: A Swing That Costs Stamina

`my_attack` costs 4 stamina per swing and has a half-second cooldown. You need `my_stamina` in `my_character`'s **Attribute Sets** (30 stamina, 6 back a second, see [Example: Stamina of Your Own](../attributes.md#example-stamina-of-your-own)) and `cooldown.my.attack` in your tag table `my_tags` (see [Example: `my_tags`](../tags.md#example-my-tags)).

<figure><img src="/assets/entitystudio/gameplay/costs-group.webp" alt="my_attack's Costs and Cooldown group: Cost es:stamina_cost, under it This effect reads: data.cost [Cost], modifies es:stamina; Parameters with one row, Tag data.cost, Value 4; Additional Costs empty; Cooldown Seconds 0.5; Cooldown Tags cooldown.my.attack; Custom Cooldown Effect folded"><figcaption><b>Costs and Cooldown</b> after step 1: the cost and its one number, half a second on <code>cooldown.my.attack</code>, and no yellow <b>Cooldown Check</b> line.</figcaption></figure>

1. Open `my_attack`. In **Details** → **Costs and Cooldown**:
   - **Cost**: pick `es:stamina_cost`. **This effect reads:** lists `data.cost`, *Not filled in - reads as 0*: click **Fill In**. In the new **Parameters** row, set **Value** to 4.
   - **Cooldown Seconds** 0.5. **Cooldown Tags** → `cooldown.my.attack`.
2. In the graph, between **Event Activate Ability** and **Play Montage And Wait**:

   | Node | Set / wired to |
   | --- | --- |
   | **Event Activate Ability** | → **Commit Ability** |
   | **Commit Ability** | → **Branch**, its **Condition** ← Commit Ability's result |
   | **Branch** **True** | → **Play Montage And Wait**, as before |
   | **Branch** **False** | → **End Ability** |

3. **Save**.
4. Open `my_kit` (from [Example: Moving `my_attack` into an Ability Set](./granting-and-activation.md#example-moving-my-attack-into-an-ability-set)): **Effects** → **+** → `es:stamina_regen`. **Save**. Run `/es reload` in your world.

| Why | |
| --- | --- |
| **Commit Ability** first | A swing that misses still costs and still cools down. To pay only when it lands, commit in the **Hit** branch instead, after the target is found |
| **Branch** **False** → **End Ability** | Refused at commit (the stamina was spent between the press and the commit), the run must still end, or it stays running |
| 0.5 s cooldown | A click during the 0.3 s swing starts nothing anyway (the running swing is told of the press); the cooldown also refuses a click in the 0.2 s after it, so swings come at most two a second |
| `es:stamina_regen` in `my_kit` | Stamina comes back by itself, always, with no command |

In the game, with **F3+E** on: each swing takes 4 off `es:stamina`. Clicking as fast as the cooldown lets you, every swing pauses the regeneration again (the card's **Effects** show `es:stamina_regen … [dormant]` and `es:stamina_regen_pause`), so stamina only falls: seven swings take it from 30 to 2, and the eighth click does nothing (**Abilities** reads `my_attack  — cannot afford the cost  [input.attack]`). Stop for a second and it comes back at 6 a second.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/attack-cost.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/attack-cost.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/attack-cost.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/attack-cost.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Swings at a zombie with <b>F3 + E</b> on, your card's attribute rows, <b>Effects</b> and <b>Abilities</b> beside the picture: <code>es:stamina</code> goes 30, 26, 22 … 2 with the regeneration dormant between swings; the eighth click does nothing (<code>cannot afford the cost</code>); a second after the last swing, stamina climbs back to 30.</figcaption>
</figure>

## Example 2: A Dodge with a Cooldown

Chapter 6's dash on **V** becomes an ability, `my_dodge`, with a two-second cooldown. Its movement stays what it was: the montage `dash` with its **Script Root Motion** window, moved by `my_controls`'s **On Root Motion** entry on both sides, see [Example: a Dash](../../movement/moves/motion-warping.md#example-a-dash). Only who plays the montage changes.

1. **Clear out the old start.** In `my_controls`, delete the **Input Action** entry for `my_dash` and the **Server RPC** entry `dash`. Keep the **On Root Motion** entry `dash`: it still writes the travel. The wider view on a dash from [Example: A Wider View on a Dash](../../movement/camera/scripts-and-shakes.md#example-a-wider-view-on-a-dash) was in that entry and goes with it (to keep it, leave the entry with only its view nodes; it then widens on every press, refused or not).
2. **The ability.** A new **Gameplay Ability** `my_dodge`. **Details**: **Asset Tags** `ability.dodge`; **Cooldown Seconds** 2; **Cooldown Tags** `cooldown.my.dash`. The graph:

   | Node | Set / wired to |
   | --- | --- |
   | **Event Activate Ability** | → **Commit Ability** |
   | **Commit Ability** | → **Branch** on its result |
   | **Branch** **True** | → **Play Montage And Wait**: **Montage To Play** `dash`, the rest as they are |
   | **On Completed**, **On Interrupted**, **On Cancelled** | Each → **End Ability** |
   | **Branch** **False** | → **End Ability** |

   **Save**.
3. **The key.** Open the Input Action `my_dash`: **Input Tags** → **+** → `input.dodge`. **Save**. It stays bound to **V** in `my_keys`.
4. **The grant.** `my_kit` → **Abilities** → **+**: **Ability** `my_dodge`, **Input Tags** `input.dodge`. **Save**, and run `/es reload` in your world.

| Why there is no delay | |
| --- | --- |
| **Local Predicted** (the default) | The press starts `my_dodge` on the player's game at once, and asks the server |
| **Play Montage And Wait** | Plays `dash` under the ability's own prediction key, on the player's game and on the server: the server's play is matched with the player's, not played again. No **Server RPC** and no key to pass by hand, unlike chapter 6 |
| **On Root Motion** on both sides | Each side writes the same travel each tick, so the server agrees with where the player went |
| Commit on both sides | The player's game starts its own copy of the cooldown at once, so a press after the dash but within the two seconds is refused there without asking the server. A press during the dash starts nothing: it goes to the running dash |

| Why | |
| --- | --- |
| `ability.dodge` | The built-in stuns block and cancel dodges: stunned, **V** does nothing |
| Its own cooldown tag | `cooldown.my.dash` is the dodge's alone: swinging does not delay it, and dodging does not delay the swing |
| `input.dodge` on `my_dash`, not the built-in **Dodge** | `my_dash` is already on **V**. The built-in **Dodge** (`es_dodge`) carries `input.dodge` too: bind it instead if you prefer |

In the game: **V** dashes two and a half to three blocks at once, your game and the server going the same half block a tick, with nothing pulled back. Pressed again within two seconds, nothing happens; with **F3 + E** on, the card's **Abilities** list shows `my_dodge  — on cooldown  cooldown 1.40/2s  [input.dodge]` counting down, with `es:cooldown` and its `grants cooldown.my.dash` under **Effects** (the **Ability System** tab of `/es debugger` shows the same). After that, **V** dashes again.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/dash-cooldown.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/dash-cooldown.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/dash-cooldown.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/dash-cooldown.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><b>V</b> with <b>F3 + E</b> on, the card's <b>Effects</b> and <b>Abilities</b> beside the picture: <code>my_dodge  ▶ running  cooldown 1.95/2s</code> as the body dashes; <b>V</b> again a second later and nothing moves while <code>— on cooldown</code> counts down; once it is gone, <b>V</b> dashes again.</figcaption>
</figure>

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The cost is never taken | The graph never reaches **Commit Ability** (an ability with a **Combo Graph** commits by itself) |
| The ability never starts, and the log says the body has no attribute set for it | The cost spends `es:stamina` and the body has no stamina set in **Attribute Sets** |
| It costs nothing | `data.cost` not given: **Fill In** under **Cost**, then set the **Value** |
| Stamina never comes back | No `es:stamina_regen` on the body: put it in an ability set's **Effects** |
| The cooldown never stops it | **Cooldown Seconds** without **Cooldown Tags**: the yellow line says so |
| Two abilities wait for each other | They share a cooldown tag |
| The run stays after a refused commit | **Branch** **False** not wired to **End Ability** |
| The dash plays twice, or is pulled back | The old `my_dash` entry or **Server RPC** `dash` is still in `my_controls`, playing the montage beside the ability |
| **V** does nothing at all | `my_dash` has no `input.dodge`, or `my_kit`'s grant has a different tag: the match is exact |
