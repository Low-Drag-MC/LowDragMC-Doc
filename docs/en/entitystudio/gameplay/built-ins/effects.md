# Built-in Effects and Formulas

Every effect and formula ES ships: what each does, the parameters it reads and their defaults, the tags it gives, what it blocks and what refuses it, and an example of the usual way to use it. They are the standard: use them before making effects of your own, so your stuns, poisons and cooldowns follow the same rules as everyone else's. How they fit together into cooldowns, costs, controls and the rest is on [Using the Standard](./recommended-usage.md).

They are in the **registered** folder of **Gameplay Effect** and **Calculation**. To change one, copy it ([Built-in Assets](./index.md#starting-from-a-built-in)).

## Reading the Tables

| Column | Means |
| --- | --- |
| **Does** | What happens to the body it is applied to |
| **Reads (unset)** | The parameters it reads, and what each is worth when the applier passes none. A parameter is a number passed under a `data.*` tag by whoever applies the effect: an attack window's **Effects** row, a combo move's **Start Effects**, an ability's **Cost**, an ability set's **Effects**, **Set Effect Parameter** in a script. See [Parameters](../effects/modifiers.md#parameters) |
| **Lasts** | **Instant**, a time, or **Infinite**; and what a second application does |
| **Gives** | Tags the body holds while the effect is on it |
| **Asset tags** | What the effect is, for cleanses, immunities and removal by tag. Given to nobody |
| **Rules** | What it blocks or interrupts, and what refuses it |

`/es effect apply` passes no parameters, so an effect applied that way reads every default; one with no default reads 0.

All 29 at a glance:

| Group | Effects |
| --- | --- |
| [Damage, healing and cooldown](#damage-healing-and-cooldown) | `es:damage`, `es:healing`, `es:cooldown`, `es:timed_state` |
| [Crowd control](#crowd-control) | `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup`, `es:root`, `es:silence`, and the push `es:knockback` |
| [Burning and poison](#burning-and-poison) | `es:burning`, `es:poison` |
| [Defensive states and cleanse](#defensive-states-and-cleanse) | `es:invulnerable`, `es:super_armor`, `es:cc_immune`, `es:guard_broken`, `es:cleanse` |
| [Poise](#poise) | `es:poise_damage`, `es:poise_broken`, `es:poise_refill`, `es:poise_regen`, `es:poise_regen_pause` |
| [Stamina and mana](#stamina-and-mana) | `es:stamina_cost`, `es:stamina_regen`, `es:stamina_regen_pause`, `es:mana_cost`, `es:mana_regen`, `es:mana_regen_pause` |

<figure><img src="/assets/entitystudio/gameplay/builtin-poison.webp" alt="es:poison, its tab titled Poison, open from the registered folder, Read-only (built-in) beside Create Editable Copy: Parameters It Reads listing data.damage (unset reads as 1) and data.duration (unset reads as 6); Timing with Duration Has Duration read from data.duration, Period 1 and Execute On Application on; one modifier, es:damage, Add (Base), from the parameter data.damage with default 1; Stacking Aggregate by Target, Stack Limit 1; Components starting with Damage Type es:poison"><figcaption><code>es:poison</code> opened read-only from the <b>registered</b> folder: what it reads, its timing, its one modifier, its stacking, and the first of its components, its <b>Damage Type</b>.</figcaption></figure>

## Damage, Healing and Cooldown

| Effect | Does | Reads (unset) | Lasts | Gives | Asset tags |
| --- | --- | --- | --- | --- | --- |
| `es:damage` | Runs the [Damage Formula](#formulas): a hit worth `max(0, damage × multiplier)`, which the target's armour then reduces as it lands | `data.damage` (the attacker's `es:attack_power`) | Instant | | `effect.damage` |
| `es:healing` | Heals the target by `data.healing`, through the meta attribute `es:healing` | `data.healing` (**none**: heals 0, logged once) | Instant | | `effect.healing` |
| `es:cooldown` | What an ability's or combo move's **Cooldown Seconds** and **Cooldown Tags** put on: holds the cooldown tags for the seconds | `data.duration` (1 s) | A time. Each use is a copy of its own: it never stacks | The cooldown tags of whatever put it on | `effect.cooldown` |
| `es:timed_state` | Holds whatever tags the applier adds to that one application, for a while, and nothing else | `data.duration` (1 s) | A time. Each application is a copy of its own | Only the tags added with **Add Granted Tag** | |

| Effect | Rules |
| --- | --- |
| `es:damage` | A result of 0 counts as a miss: the conditional effects of its formula row do not follow. It does not push: list `es:knockback` beside it. The formula takes no armour off. The hit goes the way every hit goes: the target's whole armour (`es:armor`, the number Minecraft shows) reduces it once on Minecraft's curve, then Resistance, Protection and `es:damage_taken`, see [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route). With no **Damage Type** it is dealt as the applier's attack (a player's, a mob's), or `es:generic` |
| `es:cooldown` | Used for you when **Custom Cooldown Effect** is empty and **Cooldown Seconds** or **Cooldown Tags** is set. A copy of it made into your own cooldown effect must not stack (**Stack** **None**), or different abilities' cooldowns merge into one |
| `es:timed_state` | Needs a script or Java: an attack window, a combo move, a **Cost** or an ability set hand an effect numbers, never tags |

| Effect | Example |
| --- | --- |
| `es:damage` | An attack window's **Effects**: `es:damage`, `data.damage` 8. Without the parameter, the blow is the attacker's attack power |
| `es:healing` | A heal ability applies `es:healing` to its own body with `data.healing` 6 |
| `es:cooldown` | Not picked by hand: a fireball sets **Cooldown Seconds** 5 and **Cooldown Tags** `cooldown.skill.fireball` |
| `es:timed_state` | Two seconds of `state.casting` from an ability: **Make Outgoing Gameplay Effect Spec** `es:timed_state` → **Add Granted Tag** `state.casting` → **Set Effect Parameter** `data.duration` 2 → **Apply Gameplay Effect Spec To Owner** |

::: warning Two effects that do little without their parameter
`es:damage` without `data.damage` hits with the attacker's `es:attack_power`, 1 unless something raised it: through a zombie's own 2 armour, that is 0.94. `es:healing` without `data.healing` heals 0, so `/es effect apply @s healing` heals nothing. Pass the number (**Fill In** adds the row), or copy the effect and give its magnitude a **Default** ([Modifiers and Magnitudes](../effects/modifiers.md#parameter)).
:::

How damage and healing reach Minecraft's health is on [Vanilla Health and Damage](../vanilla-health-and-damage.md); cooldowns on an ability, on [Costs and Cooldowns](../abilities/costs-and-cooldowns.md#cooldowns); on a combo move, on [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md).

## Crowd Control

| Effect | Does | Reads (unset) | Gives | Rules |
| --- | --- | --- | --- | --- |
| `es:stun` | Cannot move, cannot act | `data.duration` (1 s) | `state.cc.stunned`, `state.movement_stopped` | Blocks and interrupts actions |
| `es:stagger` | The reel after a blow | `data.duration` (0.5 s) | `state.cc.staggered`, `state.movement_stopped` | Blocks and interrupts actions |
| `es:knockdown` | Knocked to the ground | `data.duration` (1.5 s) | `state.cc.knocked_down`, `state.movement_stopped` | Blocks and interrupts actions |
| `es:knockup` | Thrown straight up `data.knockup` blocks; lands where it rose. Held in the air for exactly the flight, worked out from the height | `data.knockup` (1.5 blocks) | `state.cc.airborne`, `state.movement_stopped` | Blocks and interrupts actions. Refused by `state.invulnerable`, and by a body Minecraft keeps from harm (a creative player): then nothing of it lands |
| `es:root` | Cannot move; can still act | `data.duration` (2 s) | `state.cc.rooted`, `state.movement_stopped` | Blocks nothing |
| `es:silence` | Cannot use skills; can move and attack | `data.duration` (3 s) | `state.cc.silenced` | Blocks and interrupts `ability.skill` only |

"Actions" are abilities whose **Asset Tags** are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry`. **Blocks** means they cannot start while the effect is on; **interrupts** means one already running is cancelled as it lands. A child counts: an ability tagged `ability.attack.heavy` is an attack.

Rules all six share:

| Rule | |
| --- | --- |
| Lasts | A time. Applied again, the clock starts over; the time does not add up (**Aggregate by Target**, **Stack Limit** 1) |
| `state.super_armor`, `state.cc_immune` | Refused by a body holding either, whatever put it there: `es:super_armor`, `es:cc_immune`, a tag window, an effect of your own, a tag added by a script. Checked as the control lands: one already on stays |
| Spared | An ability tagged `ability.behavior.usable_while_cc` is neither blocked nor interrupted: a break-free. Hit reactions (`ability.reaction`) and death abilities (`ability.death`) are not actions, so they are never stopped |
| Asset tags | `effect.debuff` (so `es:cleanse` takes it off) and `effect.remove_on_death` (so it comes off at death) |
| `state.movement_stopped` | Holds back the body's own movement input under **Character Movement** (walking, jumping, crouching…). Pushes, throws and gravity still move it |

| Effect | Does | Reads (unset) | Lasts | Asset tags | Refused by |
| --- | --- | --- | --- | --- | --- |
| `es:knockback` | Shoves the target away from whoever applied it, as a **Knock Back Target** component does. No stagger | `data.knockback` (0.4, Minecraft's own melee) | Instant | `effect.debuff` | `state.super_armor`, `state.invulnerable` |

`es:knockback` gives no `state.cc` tag, so `state.cc_immune` does not stop it. Its push, like every ES push, is scaled by the target's `es:vanilla_knockback` and Minecraft's knockback resistance.

| Effect | Example |
| --- | --- |
| `es:stun` | An attack window's **Effects**: `es:stun`, `data.duration` 1.5 |
| `es:stagger` | Every blow staggers: add `es:stagger` to the attack window with no parameter, 0.5 s |
| `es:knockdown` | The last blow of a combo: `es:knockdown`, `data.duration` 2 |
| `es:knockup` | A launcher: `es:knockup`, `data.knockup` 3. The follow-up that should only hit a body in the air checks the target for `state.cc.airborne` |
| `es:root` | Grasping vines: `es:root`, `data.duration` 3 |
| `es:silence` | A sealing shot: `es:silence`, `data.duration` 4 |
| `es:knockback` | A heavy blow pushes further: `es:knockback`, `data.knockback` 1.2. To push and stagger, add `es:stagger` to the same window |

::: info Super armour stops the built-in controls, not yours
`state.super_armor` refuses all six controls above and `es:knockback`, and the **Knock Back Target** and **Knock Up Target** of any effect leave the body where it is. A crowd control, force or move of your own checks the tag itself: give your own control the same refusal (**Require Tags to Apply/Continue This Effect**, **Block (Application)** `state.super_armor`).
:::

::: warning Untagged abilities ignore crowd control
An ability with none of the five tags in its **Asset Tags** starts and keeps running while stunned. Tag each ability with what it is.
:::

::: info On a vanilla mob, or a body Minecraft moves
`state.movement_stopped` holds back only **Character Movement**. A zombie (no **Ability System**, no **Character Movement**) takes a stun, but nothing holds back its own walking and attacking; a vanilla player walks on too, though its abilities are blocked. On a zombie only the pushes of `es:knockback` and `es:knockup` show.
:::

## Burning and Poison

| Effect | Does | Reads (unset) | Lasts | Gives | Asset tags |
| --- | --- | --- | --- | --- | --- |
| `es:burning` | `data.damage` damage as it lands, then every second | `data.damage` each bite (1); `data.duration` (4 s) | A time, a bite each second. Applied again, the clock starts over; the bites do not stack | `state.burning` | `effect.debuff`, `effect.damage.fire`, `effect.remove_on_death` |
| `es:poison` | The same | `data.damage` each bite (1); `data.duration` (6 s) | The same | `state.poisoned` | `effect.debuff`, `effect.damage.poison`, `effect.remove_on_death` |

| Behaviour | |
| --- | --- |
| Bites | One as it lands, then one each second, the last on the very end: applied with `/es effect apply`, `es:burning` bites 5 times and `es:poison` 7. A bite due on the last moment lands before the effect comes off, see [Duration, Period and Stacking](../effects/duration-and-stacking.md#how-the-clock-runs) |
| Damage type | Each bite is dealt as the damage type `es:burning` or `es:poison`, whoever applied it, and goes straight into `es:damage`: no formula, so no attack power. Neither type is reduced by armour; Resistance, Protection and `es:damage_taken` still count, see [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route). Neither pushes the body |
| Fire | `es:burning` does not set the body on fire. It is a fire: Fire Resistance, and a body that never burns (a blaze), take nothing from it |
| Who hurt it | A bite is a hurt by whoever applied the effect: the body flashes red, makes its hurt sound and turns on its attacker. A bite does not wait for Minecraft's hurt cooldown, nor starts it: a blow in the same moment lands in full |
| Immune to one kind | An immunity to fire or to poison asks for the asset tag: **Immunity to Other Effects**, **Effect Tag Query** `any(effect.damage.fire)` |

| Effect | Example |
| --- | --- |
| `es:burning` | A flaming sword: in the same attack window, `es:damage` with `data.damage` 6 and `es:burning` with `data.damage` 1 and `data.duration` 5. Each effect gets only its own row's numbers |
| `es:poison` | A venom blade: `es:poison`, `data.damage` 2, `data.duration` 8 |

## Defensive States and Cleanse

| Effect | Does | Reads (unset) | Gives | Asset tags | Rules |
| --- | --- | --- | --- | --- | --- |
| `es:invulnerable` | Takes no hit, and effects cannot push or throw it | `data.duration` (1 s) | `state.invulnerable` | `effect.buff` | Every hit is refused, an effect's damage included, except the void and `/kill`. `es:knockback`, `es:knockup`, **Knock Back Target**, **Knock Up Target** and `es:poise_damage` leave the body alone |
| `es:super_armor` | Takes damage as usual, but no crowd control lands and blows do not push it | `data.duration` (1 s) | `state.super_armor` | `effect.buff` | The six controls and `es:knockback` refuse a body holding the tag, and the **Knock Back Target** and **Knock Up Target** of any effect leave it where it is while the rest of that effect lands ([Knock Back Target](../effects/components.md#knock-back-target)). Its knockback resistance is held at full, so a mob's or player's blow, an arrow, a Punch bow and a script's **Apply Damage** or **Knock Back** do not push it either; an explosion still does. Poise is still worn |
| `es:cc_immune` | No crowd control lands | `data.duration` (2 s) | `state.cc_immune` | `effect.buff` | The built-in controls refuse a body holding the tag. This effect also turns away every effect that gives a `state.cc` tag, other mods' controls included |
| `es:guard_broken` | Cannot block or parry for a while | `data.duration` (1.5 s) | `state.guard.broken` | `effect.debuff` | Blocks and interrupts `ability.block` and `ability.parry`, with no exception for `usable_while_cc`. Not refused by `state.cc_immune` (it is not a crowd control), and not removed at death |
| `es:cleanse` | Takes off every effect whose asset tags hold `effect.debuff`, every stack: the crowd controls, burning, poison, `es:guard_broken`, `es:poise_broken`, and your own debuffs | | | | Instant |

The four lasting ones start their clock over when applied again; the time does not add up.

| Effect | Example |
| --- | --- |
| `es:invulnerable` | Three untouchable seconds as a boss enters: it applies `es:invulnerable` to itself with `data.duration` 3. A dodge's invulnerable frames are more often a tag window in its montage giving `state.invulnerable` |
| `es:super_armor` | Super armour while a big move swings: the combo move's **Start Effects** ([Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md)), `es:super_armor`, `data.duration` 0.8. Inside one montage, a tag window giving `state.super_armor` does the same |
| `es:cc_immune` | One second of immunity after getting up, against chain stuns: apply `es:cc_immune` to itself with `data.duration` 1 |
| `es:guard_broken` | A guard-breaking blow: an attack window with **Also When Blocked** on, `es:guard_broken`, `data.duration` 2 |
| `es:cleanse` | A break-free (asset tags `ability.skill` and `ability.behavior.usable_while_cc`) applies `es:cleanse` to its own body |

## Poise

Poise is a second bar that only decides when a body breaks. It needs the `es:poise` attribute set on the body: a body without it has nothing to wear.

```mermaid
flowchart LR
  D[es:poise_damage] --> P[es:poise falls]
  P --> Z[reaches 0]
  Z --> B[es:poise_broken and event.poise.broken]
  B --> R[es:poise_refill as it ends]
```

| Effect | Does | Reads (unset) | Lasts | Gives | Rules |
| --- | --- | --- | --- | --- | --- |
| `es:poise_damage` | Takes `data.poise_damage` off `es:poise`, then puts on `es:poise_regen_pause` | `data.poise_damage` (10) | Instant | | Refused by `state.invulnerable` and by a body already in `state.poise_broken`. Super armour does not stop it |
| `es:poise_broken` | Put on by ES when `es:poise` reaches 0, unless the body's **Ability System** names another **Poise Break Effect**. The state alone: it holds nothing still and interrupts nothing | `data.duration` (3 s). ES applies it with no parameters, so its break lasts 3 seconds; a longer one is a copy with another duration, named as the **Poise Break Effect** | A time. As it comes off, however it comes off, it puts on `es:poise_refill` | `state.poise_broken` | Asset tags `effect.debuff`, `effect.remove_on_death` |
| `es:poise_refill` | Sets `es:poise` to the body's `es:max_poise` | | Instant | | Put on by `es:poise_broken` as it ends |
| `es:poise_regen` | Every 0.25 s, a quarter of the body's `es:poise_regen` back, up to `es:max_poise` | | Infinite; one per body | | Sleeps while `state.regen_paused.poise` or `state.poise_broken` is held |
| `es:poise_regen_pause` | Pauses poise regeneration | | The body's `es:poise_regen_delay` (3 s); applied again, starts over | `state.regen_paused.poise` | Put on by `es:poise_damage` |

When `es:poise` reaches 0, the **Ability System** itself puts on the effect its **Poise Break Effect** row names (`es:poise_broken` unless you pick another, for its default 3 seconds), and sends the body `event.poise.broken`, with whoever wore the poise down as its instigator. While broken, poise is neither worn nor regenerated. What a break does (a stagger, an opening for a finisher) is an ability of yours triggered by `event.poise.broken` ([Triggers](../abilities/granting-and-activation.md#triggers)). A break that cannot go on (refused by an immunity, the body already holding `state.poise_broken` from something else, or a **Poise Break Effect** that is not in the library) is no break: poise refills at once and no event is sent.

::: tip A longer break
Copy `es:poise_broken` ([Built-in Assets](./index.md#starting-from-a-built-in)), give the copy another **Duration Magnitude**, and pick it as the body's **Poise Break Effect**. Keep what the copy gives and puts on as it ends: `state.poise_broken`, and `es:poise_refill`. Without the refill, poise stays at 0 after the break and never breaks again.
:::

| Effect | Example |
| --- | --- |
| `es:poise_damage` | A heavy blow wears poise: in the attack window, `es:damage` and also `es:poise_damage` with `data.poise_damage` 30. A blow's damage alone wears none |
| `es:poise_broken` | A stagger on break: an ability triggered by `event.poise.broken` plays its own reel and opens a finisher window |
| `es:poise_regen` | An elite enemy's ability set lists it in **Effects**: left alone for a while, its poise comes back |
| `es:poise_regen_pause` | Not picked by hand: `es:poise_damage` puts it on |

## Stamina and Mana

| Effect | Does | Reads (unset) | Rules |
| --- | --- | --- | --- |
| `es:stamina_cost` | Takes `data.cost` off `es:stamina` at once, then puts on `es:stamina_regen_pause` | `data.cost` (**none**: takes nothing, logged once) | Instant. As an ability's or a combo move's **Cost**, the same `data.cost` is checked first: a body that cannot pay does not start the ability, and no way leads to the move |
| `es:mana_cost` | Takes `data.cost` off `es:mana` at once, then puts on `es:mana_regen_pause` | `data.cost` (**none**) | The same |

Both carry the asset tag `effect.cost`, so a query for costs finds them; give a cost effect of your own the same tag.

| Effect | Does | Lasts | Gives | Rules |
| --- | --- | --- | --- | --- |
| `es:stamina_regen` | Every 0.25 s, a quarter of the body's `es:stamina_regen` back, up to `es:max_stamina` | Infinite; one per body, however often it is put on | | Sleeps while `state.regen_paused.stamina` is held |
| `es:stamina_regen_pause` | Pauses stamina regeneration | The body's `es:stamina_regen_delay` (1 s); applied again, starts over | `state.regen_paused.stamina` | Put on by `es:stamina_cost` |
| `es:mana_regen` | The same for `es:mana`, by `es:mana_regen`, up to `es:max_mana` | Infinite; one per body | | Sleeps while `state.regen_paused.mana` is held |
| `es:mana_regen_pause` | Pauses mana regeneration | The body's `es:mana_regen_delay` (1 s); applied again, starts over | `state.regen_paused.mana` | Put on by `es:mana_cost` |

The regenerations and pauses read no parameter: the rates and delays are the body's attributes, so a buff that speeds regeneration changes the attribute (`es:stamina_regen` **Multiply (Compound)** 1.5).

| | |
| --- | --- |
| Needs | The `es:stamina` or `es:mana` attribute set on the body. A cost that spends an attribute the body has not got can never be paid, and the log says so once |
| No `data.cost` | Nothing is taken, and the log says `[es] nothing set the magnitude 'data.cost' this effect asked for; using 0` once. Fill it in on the ability's **Cost** row with **Fill In** |
| Not automatic | Nothing regenerates until `es:stamina_regen` or `es:mana_regen` is on the body: ES never puts it on. Put it in an ability set's **Effects**, so it goes on with the set |
| A cost of your own | Add `es:stamina_regen_pause` to your effect's **Apply Additional Effects** → **On Application Gameplay Effects**, so it pauses as `es:stamina_cost` does |

| Effect | Example |
| --- | --- |
| `es:stamina_cost` | A sprint ability: **Cost** `es:stamina_cost`, `data.cost` 5. `my_attack` takes 4 a swing in [Example 1: A Swing That Costs Stamina](../abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina) |
| `es:mana_cost` | A fireball: **Cost** `es:mana_cost`, `data.cost` 30 |
| `es:stamina_regen` | The player's ability set lists it in **Effects**: stamina comes back by itself. `my_kit` does this in [Example 1: A Swing That Costs Stamina](../abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina) |
| `es:stamina_regen_pause` | A dash effect of your own that spends stamina puts it on as an additional effect |
| `es:mana_regen` | A mage's ability set lists it in **Effects** |
| `es:mana_regen_pause` | Not picked by hand: `es:mana_cost` puts it on |

## Formulas

The four built-in formulas are in the **registered** folder of **Gameplay Abilities** → **Calculation**. Pick one in an effect's **Executions** → **Calculation** ([Calculations](../effects/calculations.md)). Double-click one to read its description. They cannot be copied or replaced.

| Formula | Id | Works out | Reads |
| --- | --- | --- | --- |
| **Damage Formula** | `es:damage_execution` | `max(0, raw × multiplier)` into `es:damage`, no armour | `data.damage` |
| **Vanilla Armour Formula** | `es:vanilla_armor_execution` | Minecraft's armour curve over `raw × multiplier`, into `es:damage` | `data.damage` |
| **Vanilla Damage Pass-Through** | `es:incoming_damage_execution` | `data.damage × multiplier` into `es:damage`, no armour | `data.damage` (0) |
| **Vanilla Healing Pass-Through** | `es:incoming_healing_execution` | `data.healing` into `es:healing` | `data.healing` (0) |

| Term | Is |
| --- | --- |
| raw | `data.damage`; when it is not passed, the attacker's `es:attack_power` as it was when the effect was made |
| multiplier | The scoped value `multiplier`, set by a **Scoped Modifier** on the effect's execution row (a head shot, a critical hit); 1 when nothing sets it |
| armour | Read by the Vanilla Armour Formula only: the target's `es:armor` and `es:armor_toughness` as they are now, its whole armour |

| Formula | Detail |
| --- | --- |
| **Damage Formula** | The number the attack decides, nothing taken off. Armour reduces the hit once, as it lands, the same as any hit ([Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route)): 6 on a zombie, through its own 2 armour, is 5.904. A result of 0 is a miss: the execution row's **Conditional Effects** do not go on. `es:damage` runs it |
| **Vanilla Armour Formula** | Minecraft 1.21.1's curve, from the target's `es:armor` and `es:armor_toughness`: `ratio = clamp(armour − damage ÷ (2 + toughness ÷ 4), armour × 0.2, 20) ÷ 25`, then `damage × (1 − ratio)`. Only for a target whose `es:vanilla_armor` is 0, where Minecraft's own armour step is off and this formula takes its place; on any other target the armour counts twice ([Armour and `es:armor`](../vanilla-health-and-damage.md#armour-and-es-armor)). Armour-piercing enchantments are not counted. 0 turns the conditional effects off too |
| **Vanilla Damage Pass-Through** | Keeps the number the hit is worth by the time it reaches the target's **Incoming Damage Effect**. This is what an empty **Incoming Damage Effect** does, see [Vanilla Health and Damage](../vanilla-health-and-damage.md#the-three-rows) |
| **Vanilla Healing Pass-Through** | Keeps the heal. What an empty **Incoming Healing Effect** does |
