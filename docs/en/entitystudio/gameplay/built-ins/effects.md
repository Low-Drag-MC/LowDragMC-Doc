# Built-in Effects and Formulas

Every effect and formula ES ships, what each does, what it reads, and the rules it carries. They are in the **registered** folder of **Gameplay Effect** and **Calculation**; to change one, copy it ([Built-in Assets](./index.md#starting-from-a-built-in)).

## Reading the Tables

| Column | Means |
| --- | --- |
| **Lasts** | **Instant**, a time, or **Infinite**. A time written as `data.duration` (1 s) is read from the parameter `data.duration`, 1 second when the applier passes none |
| **Reads** | The parameters it reads and their default when none is passed. A parameter is a number passed under a `data.*` tag by whoever applies the effect: an ability's **Cost** row, an ability set's **Effects** row, **Set Effect Parameter** in a script. See [Modifiers and Magnitudes](../effects/modifiers.md) |
| **Gives** | Tags the body holds while the effect is on it |

`/es effect apply` passes no parameters, so an effect put on that way reads every default. One with no default reads 0.

All 29 at a glance:

| Group | Effects |
| --- | --- |
| [Damage and healing](#damage-and-healing) | `es:damage`, `es:healing` |
| [Cooldown and timed state](#cooldown-and-timed-state) | `es:cooldown`, `es:timed_state` |
| [Crowd control](#crowd-control) | `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup`, `es:root`, `es:silence`, and the push `es:knockback` |
| [Burning and poison](#burning-and-poison) | `es:burning`, `es:poison` |
| [Defensive states and cleanse](#defensive-states-and-cleanse) | `es:invulnerable`, `es:super_armor`, `es:cc_immune`, `es:guard_broken`, `es:cleanse` |
| [Poise](#poise) | `es:poise_damage`, `es:poise_broken`, `es:poise_refill`, `es:poise_regen`, `es:poise_regen_pause` |
| [Stamina and mana](#stamina-and-mana) | `es:stamina_regen`, `es:stamina_regen_pause`, `es:stamina_cost`, `es:mana_regen`, `es:mana_regen_pause`, `es:mana_cost` |

<figure><img src="/assets/entitystudio/gameplay/builtin-poison.webp" alt="es:poison open from the registered folder, Read-only (built-in) beside Create Editable Copy: Parameters It Reads listing data.damage (unset reads as 1) and data.duration (unset reads as 6); Timing with Duration Has Duration read from data.duration, Period 1 and Execute On Application off; one modifier, es:damage, Add (Base), from the parameter data.damage with default 1; Stacking Aggregate by Target, Stack Limit 1"><figcaption><code>es:poison</code> opened read-only from the <b>registered</b> folder: what it reads, its timing, its one modifier and its stacking.</figcaption></figure>

## Damage and Healing

| Effect | Lasts | Reads | Does |
| --- | --- | --- | --- |
| `es:damage` | Instant | `data.damage`; without it, the attacker's `es:attack_power` | Runs the [Damage Formula](#formulas): the target loses `max(0, damage − its es:armor)`. Asset tag `effect.damage` |
| `es:healing` | Instant | `data.healing`, **no default** | Heals the target by `data.healing` (through the meta attribute `es:healing`). Asset tag `effect.healing` |

::: warning Two effects that do nothing without their parameter
`es:damage` without `data.damage` hits with the attacker's `es:attack_power`, 1 unless something raised it. Against a zombie's armour of 2 that is 0. `es:healing` without `data.healing` heals 0, so `/es effect apply @s healing` heals nothing. Pass the number, or copy the effect and give its magnitude a default ([Modifiers and Magnitudes](../effects/modifiers.md)).
:::

How damage and healing reach Minecraft's health is on [Vanilla Health and Damage](../vanilla-health-and-damage.md).

## Cooldown and Timed State

| Effect | Lasts | Reads | Does |
| --- | --- | --- | --- |
| `es:cooldown` | `data.duration` (1 s) | `data.duration` | What an ability's **Cooldown Seconds** and **Cooldown Tags** put on: the seconds arrive as `data.duration`, the tags as what it gives. Asset tag `effect.cooldown`. Each use is a copy of its own. See [Costs and Cooldowns](../abilities/costs-and-cooldowns.md) |
| `es:timed_state` | `data.duration` (1 s) | `data.duration` | Gives only the tags the applier adds to that one application with **Add Granted Tag** on its spec: `state.casting` for two seconds without an effect of its own. Each application is a copy of its own |

`es:timed_state` needs a script: an ability's **Cost**, an ability set's **Effects** or an attack window hand an effect numbers, not tags. See [Applying Effects in Scripts](../effects/applying.md).

## Crowd Control

| Effect | Lasts | Gives | Blocks and cancels | Also refused by |
| --- | --- | --- | --- | --- |
| `es:stun` | `data.duration` (1 s) | `state.cc.stunned`, `state.movement_stopped` | Actions | |
| `es:stagger` | `data.duration` (0.5 s) | `state.cc.staggered`, `state.movement_stopped` | Actions | `state.super_armor` |
| `es:knockdown` | `data.duration` (1.5 s) | `state.cc.knocked_down`, `state.movement_stopped` | Actions | |
| `es:knockup` | The flight of a throw `data.knockup` blocks high (1.5) | `state.cc.airborne`, `state.movement_stopped`; throws the body up | Actions | `state.invulnerable` |
| `es:root` | `data.duration` (2 s) | `state.cc.rooted`, `state.movement_stopped` | Nothing: it can still act | |
| `es:silence` | `data.duration` (3 s) | `state.cc.silenced`; it still moves | `ability.skill` only | |

"Actions" are abilities whose **Asset Tags** are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry`. **Blocks** means they cannot start while the effect is on; **cancels** means one already running is stopped as it lands. A child counts: an ability tagged `ability.attack.heavy` is an attack.

Rules every crowd control above shares:

| Rule | |
| --- | --- |
| Applied again | The clock starts over. The time does not add up |
| `state.cc_immune` | Refused by a body holding it, whatever put it there: `es:cc_immune`, an effect of your own, a tag added by a script |
| Spared | An ability tagged `ability.behavior.usable_while_cc` is neither blocked nor cancelled: a cleanse, a break-free |
| Asset tags | `effect.debuff` (so `es:cleanse` takes it off) and `effect.remove_on_death` (so it comes off at death) |
| `state.movement_stopped` | Holds back the body's own move input under **Character Movement**. Pushes, launches and gravity still move it |

| Effect | Lasts | Reads | Does | Refused by |
| --- | --- | --- | --- | --- |
| `es:knockback` | Instant | `data.knockback` (0.4, Minecraft's own melee) | Shoves the target away, as a **Knock Back Target** component does. Asset tag `effect.debuff` | `state.super_armor`, `state.invulnerable` |

`es:knockback` gives no `state.cc` tag, so `state.cc_immune` does not stop it. Its push, like every ES knockback, is scaled by the target's `es:vanilla_knockback` and Minecraft's knockback resistance. The flight time of `es:knockup` is worked out from its height by `es:knockup_flight_time`, the one built-in **Custom Calculation** an effect's **Magnitude From** can pick.

::: warning Super armour stops less than its name says
`state.super_armor`'s description reads "neither interrupted nor staggered", but only `es:stagger` and `es:knockback` check it. `es:stun`, `es:knockdown` and `es:knockup` land on a body in super armour and cancel its actions all the same.
:::

::: warning Untagged abilities ignore crowd control
An ability with none of the five tags in its **Asset Tags** starts and keeps running while stunned. Tag each ability with what it is.
:::

::: info On a vanilla mob
A zombie has no **Ability System** and no **Character Movement**: a stun lands on it, but nothing holds back its own walking and attacking. Only the pushes of `es:knockback` and `es:knockup` show.
:::

## Burning and Poison

| Effect | Lasts | Reads | Does |
| --- | --- | --- | --- |
| `es:burning` | `data.duration` (4 s) | `data.duration`; `data.damage` (1) | Every second, starting one second after it lands, `data.damage` damage. Gives `state.burning`. Asset tags `effect.debuff`, `effect.damage.fire`, `effect.remove_on_death` |
| `es:poison` | `data.duration` (6 s) | `data.duration`; `data.damage` (1) | The same, giving `state.poisoned`, asset tag `effect.damage.poison` instead of fire |

Applied again, the clock starts over; the bites do not stack.

| Behaviour | |
| --- | --- |
| Bites | No bite as it lands. With a 1-second period and a whole number of seconds, the last bite falls on the very end and may or may not land: `es:burning` bites 3 or 4 times, `es:poison` 5 or 6. A copy with a duration such as 4.5 bites a steady number of times, see [Duration, Period and Stacking](../effects/duration-and-stacking.md) |
| Armour | Each bite goes straight to `es:damage`: the Damage Formula, and so `es:armor`, plays no part. On a body with an **Ability System**, Minecraft's armour reduces a bite applied by someone else, but not one the body applied to itself (with `/es effect apply @s`, for one) |
| Fire | `es:burning` does not set the body on fire, and Fire Resistance does not reduce it |
| Who hurt it | A bite is a hurt by whoever applied the effect: the body flashes red, makes its hurt sound and turns on its attacker |

<!-- check: verify in game how many bites es:poison (6 s) and es:burning (4 s) give when applied with /es effect apply -->

## Defensive States and Cleanse

| Effect | Lasts | Gives | Does |
| --- | --- | --- | --- |
| `es:invulnerable` | `data.duration` (1 s) | `state.invulnerable` | Every hit refused except the void and `/kill`; `es:knockback`, `es:knockup` and `es:poise_damage` refuse the body. Asset tag `effect.buff` |
| `es:super_armor` | `data.duration` (1 s) | `state.super_armor` | Refuses `es:stagger` and `es:knockback`; takes damage as usual. Asset tag `effect.buff` |
| `es:cc_immune` | `data.duration` (2 s) | `state.cc_immune` | Immune to any effect that gives a `state.cc` tag, a mod's own crowd control included. Asset tag `effect.buff` |
| `es:guard_broken` | `data.duration` (1.5 s) | `state.guard.broken` | Blocks and cancels abilities tagged `ability.block` or `ability.parry`, with no exception for `usable_while_cc`. Asset tag `effect.debuff` |
| `es:cleanse` | Instant | | Takes off every effect whose asset tags hold `effect.debuff`, every stack: the crowd controls, burning, poison, `es:guard_broken`, `es:poise_broken` and your own debuffs |

Applied again, each lasting one starts its clock over.

## Poise

Poise is a second health bar that only decides when a body breaks. It needs the `es:poise` attribute set on the body. A body without it has nothing to wear.

```mermaid
flowchart LR
  D[es:poise_damage] --> P[es:poise falls]
  P --> Z[reaches 0]
  Z --> B[es:poise_broken and event.poise.broken]
  B --> R[es:poise_refill as it ends]
```

| Effect | Lasts | Reads | Does |
| --- | --- | --- | --- |
| `es:poise_damage` | Instant | `data.poise_damage` (10) | Takes that much off `es:poise`, then puts on `es:poise_regen_pause`. Not on a body in `state.invulnerable` or already in `state.poise_broken`. Super armour does not stop it |
| `es:poise_broken` | `data.duration` (3 s) | `data.duration` | Gives `state.poise_broken`. As it comes off, however it comes off, puts on `es:poise_refill`. Asset tags `effect.debuff`, `effect.remove_on_death` |
| `es:poise_refill` | Instant | | Sets `es:poise` to the body's `es:max_poise` |
| `es:poise_regen` | Infinite | The body's `es:poise_regen` | Every 0.25 s, a quarter of `es:poise_regen` back. Sleeps while `state.regen_paused.poise` or `state.poise_broken` is held |
| `es:poise_regen_pause` | The body's `es:poise_regen_delay` | | Gives `state.regen_paused.poise`. Applied again, starts over |

When `es:poise` reaches 0, the **Ability System** itself puts `es:poise_broken` on and sends the body `event.poise.broken`, with whoever wore the poise down as its instigator. The break stops nothing and cancels nothing: what it does (a stagger, an opening for a finisher) is an ability of yours triggered by `event.poise.broken` ([Granting and Activation](../abilities/granting-and-activation.md#triggers)). A blow's damage does not wear poise: list `es:poise_damage` beside the damage effect.

## Stamina and Mana

| Effect | Lasts | Reads | Does |
| --- | --- | --- | --- |
| `es:stamina_cost` | Instant | `data.cost`, **no default** | Takes `data.cost` off `es:stamina`, then puts on `es:stamina_regen_pause` |
| `es:stamina_regen` | Infinite | The body's `es:stamina_regen` | Every 0.25 s, a quarter of `es:stamina_regen` back. Sleeps while `state.regen_paused.stamina` is held. One per body, however often it is put on |
| `es:stamina_regen_pause` | The body's `es:stamina_regen_delay` | | Gives `state.regen_paused.stamina`. Applied again, starts over |
| `es:mana_cost` | Instant | `data.cost`, **no default** | The same for `es:mana`, then `es:mana_regen_pause` |
| `es:mana_regen` | Infinite | The body's `es:mana_regen` | The same for `es:mana`, asleep while `state.regen_paused.mana` |
| `es:mana_regen_pause` | The body's `es:mana_regen_delay` | | Gives `state.regen_paused.mana` |

| | |
| --- | --- |
| Needs | The `es:stamina` or `es:mana` attribute set on the body. A cost that spends an attribute the body has not got can never be paid, and the log says so once |
| No `data.cost` | Nothing is taken, and the log says `[es] nothing set the magnitude 'data.cost' this effect asked for; using 0` once. Fill it in on the ability's **Cost** row with **Fill In** |
| Regeneration | Nothing regenerates until `es:stamina_regen` or `es:mana_regen` is on the body: put it in an ability set's **Effects** so it goes on with the set |

The walk-through with `my_attack` and `my_kit` is on [Costs and Cooldowns](../abilities/costs-and-cooldowns.md).

## Formulas

The four built-in formulas are in the **registered** folder of **Gameplay Abilities** → **Calculation**. Pick one in an effect's **Executions** → **Calculation** ([Calculations](../effects/calculations.md)). Double-click one to read its description. They cannot be copied or replaced.

| Formula | Id | Works out | Reads |
| --- | --- | --- | --- |
| **Damage Formula** | `es:damage_execution` | `max(0, raw × multiplier − armour)` into `es:damage` | `data.damage` |
| **Vanilla Armour Formula** | `es:vanilla_armor_execution` | Minecraft's armour curve over `raw × multiplier`, into `es:damage` | `data.damage` |
| **Vanilla Damage Pass-Through** | `es:incoming_damage_execution` | `data.damage × multiplier` into `es:damage`, no armour | `data.damage` (0) |
| **Vanilla Healing Pass-Through** | `es:incoming_healing_execution` | `data.healing` into `es:healing` | `data.healing` (0) |

| Term | Is |
| --- | --- |
| raw | `data.damage`; when it is not passed, the attacker's `es:attack_power` as it was when the effect was made |
| multiplier | The scoped value `multiplier`, set by a **Scoped Modifier** on the effect's execution row (a head shot, a critical hit); 1 when nothing sets it |
| armour | The target's `es:armor`, as it is now |

| Formula | Detail |
| --- | --- |
| **Damage Formula** | A flat subtraction, easy to reason about: 6 against 2 armour is 4. A result of 0 is fully blocked: the execution row's **Conditional Effects** do not go on. `es:damage` runs it |
| **Vanilla Armour Formula** | Minecraft 1.21.1's curve, from the target's `es:armor` and `es:armor_toughness`: `ratio = clamp(armour − damage ÷ (2 + toughness ÷ 4), armour × 0.2, 20) ÷ 25`, then `damage × (1 − ratio)`. The one to pick when ES takes armour over and the game should feel the same. Armour-piercing enchantments are not counted. 0 turns the conditional effects off too |
| **Vanilla Damage Pass-Through** | Keeps the number Minecraft worked out. This is what an empty **Incoming Damage Effect** does, see [Vanilla Health and Damage](../vanilla-health-and-damage.md) |
| **Vanilla Healing Pass-Through** | Keeps Minecraft's heal. What an empty **Incoming Healing Effect** does |
