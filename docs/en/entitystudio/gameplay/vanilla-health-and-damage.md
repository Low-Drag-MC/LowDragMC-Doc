# Vanilla Health and Damage

What changes for a body once it has an **Ability System**: the one route every hit takes, whoever deals it, how health, healing and death work, and the eleven `es:vanilla_*` dials that say how much of Minecraft's own rules still apply to it. The standard names for all of this, and which to use for what, are in [The Standard for Health and Damage](#the-standard-for-health-and-damage). The example on this page takes the fall damage off `my_character`.

<figure><img src="/assets/entitystudio/gameplay/ability-system-rows.webp" alt="The Inspector on my_character's root, the Ability System unfolded with nine rows numbered: Attribute Sets holding Vitals, Combat and Vanilla Rules, Attribute Level 1, Abilities with my_attack's Grant row on input.attack, Ability Sets, Incoming Damage Effect, Incoming Healing Effect, Poise Break Effect Poise Broken, Clear On Death, Replication Mode Full"><figcaption>The <b>Ability System</b> on <code>my_character</code>'s root, as Your First Ability leaves it, rows numbered.</figcaption></figure>

| # | Row | Read more |
| --- | --- | --- |
| 1 | **Attribute Sets** | [Giving Sets to a Body](./attributes.md#giving-sets-to-a-body) |
| 2 | **Attribute Level** | [Giving Sets to a Body](./attributes.md#giving-sets-to-a-body) |
| 3 | **Abilities** | [The Ability System's Rows](./abilities/granting-and-activation.md#the-ability-system-s-rows) |
| 4 | **Ability Sets** | [Ability Sets](./abilities/granting-and-activation.md#ability-sets) |
| 5, 6 | **Incoming Damage Effect**, **Incoming Healing Effect** | [The Three Rows](#the-three-rows), below |
| 7 | **Poise Break Effect** (default `es:poise_broken`, shown as **Poise Broken**) | [Poise](./built-ins/recommended-usage.md#poise) |
| 8 | **Clear On Death** | [The Three Rows](#the-three-rows), below |
| 9 | **Replication Mode** | [Replication Mode](./effects/applying.md#replication-mode) |

## Which Bodies Can Be Hurt

Health and death are Minecraft's: a body can be hurt only if Minecraft lets it be.

| Body | Takes hits | Notes |
| --- | --- | --- |
| A player, wearing a prefab or not | Yes | |
| A vanilla mob wearing a prefab (`/es mount @e[type=zombie] body …`) | Yes | The mob's own health, now ruled by the prefab's Ability System |
| `/es spawn alive <prefab>` | Yes: a living body, 20 health | |
| **Place (Living)** in a simulation | Yes | Marked **(Recommended)** for a prefab with an Ability System or an AI Controller, see [Modes](../editor/simulation.md#modes) |
| A prefab spawned by the **Spawn Prefab** node or the **Spawn Actor** task | **Body** **Auto** (the default): yes when the prefab has an Ability System anywhere in it | **Living** and **Non-living** force it either way |
| `/es spawn <prefab>`, without `alive`; **Place (Prop)**; **Body** **Non-living** | Only by effects: Minecraft's hits and a script's **Apply Damage** do nothing to it | With an Ability System, an effect's damage takes its `es:health` down by [the same route](#every-hit-one-route); at 0 nothing dies |

A living body with no Ability System (a vanilla zombie, a player wearing no prefab) takes hits and dies at 0 as any Minecraft mob does. It has no dials and no **Incoming Damage Effect**, but the lasting effects you put on it count: ES keeps them for it, so a lasting armour change, `es:damage_taken`, `state.invulnerable` and super armour all work on it.

::: tip Zombies ignore ES creatures
A zombie goes after players, villagers, iron golems and turtles. It will not attack a `/es spawn alive` body until that body hits it first. To watch a zombie hurt something, let it hurt you, wearing `my_character`.
:::

## The Standard for Health and Damage

ES's standard names for health, hits, heals and death. Use them as the table says: every built-in effect, formula, bar and rule below works through these names, and so does anything another mod builds on the standard.

| Name | What it is | Use it for |
| --- | --- | --- |
| `es:health` | Attribute: health, 0 is death | Reading health. Not for changing it: an effect that writes it sets the number without a hit |
| `es:max_health` | Attribute: the most health | More or fewer hearts, by a lasting effect |
| `es:damage`, the effect | Built-in instant effect running the **Damage Formula**: (`data.damage`, or the attacker's `es:attack_power`) × multiplier, at least 0. The target's armour then reduces it as it reduces any hit. Asset tag `effect.damage` | Hurting. Pass `data.damage` |
| `es:damage`, the attribute | Meta attribute: how much the hit being applied is worth | Hurting from an effect of your own without the formula: a fixed bite, as `es:burning` and `es:poison` do |
| `es:damage_taken` | Attribute in `es:combat`: a multiplier on every hit, after armour. 1 by default, at least 0 | A vulnerability (1.3: 30 % more) or a damage reduction (0.5), against every hit |
| `es:healing`, the effect | Built-in instant effect adding `data.healing` (0 when not passed, and the log says so once). Asset tag `effect.healing` | Healing |
| `es:healing`, the attribute | Meta attribute: how much the heal being applied is worth | Healing from an effect of your own |
| `data.damage`, `data.healing` | Parameter tags | The amounts passed to those effects. Also what every hit and Minecraft's heals arrive as, in [the three rows](#the-three-rows) |
| `effect.damage.fire`, `effect.damage.poison`, … | Effect tags, under `effect.damage` | Saying what kind of damage an effect deals, so an immunity or a resistance can ask for it. See [Built-in Tags](./built-ins/tags.md) |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Effect tags ES adds to the **Incoming Damage Effect** or **Incoming Healing Effect** each time it runs for a hit or a heal no effect or script made, whichever effect the row names | Telling Minecraft's hits from ES's in a filter; an immunity to `effect.damage` stops both |
| `es:generic`, `es:poison`, `es:burning` | Minecraft damage types ES adds. `es:generic`: a hit given no damage type that no living body dealt (a body hurting itself, a prop, nobody); armour reduces it. `es:poison`, `es:burning`: the built-in bites; armour does not reduce them, Fire Resistance refuses a burn. None of the three pushes | The **Damage Type** of an effect or of **Apply Damage**, see [Damage Types](./built-ins/recommended-usage.md#damage-types) |
| `state.invulnerable` | State tag: no hit lands. Given by the built-in `es:invulnerable` | Invulnerability windows, from any effect |
| `effect.remove_on_death`, `state.dead`, `state.dying`, `event.death`, `event.kill`, `ability.death`, `ability.behavior.survives_death` | Tags of dying | [Death](#death), below |
| `es:vanilla_*` | Attributes: 11 dials | How much of Minecraft's own rules apply, see [The `es:vanilla` Dials](#the-es-vanilla-dials) |

Each attribute in detail: [The Standard Attributes](./attributes.md#the-standard-attributes). Each built-in effect: [Built-in Effects and Formulas](./built-ins/effects.md). The recommended way to hurt and heal, worked through: [Damage and Healing](./built-ins/recommended-usage.md#damage-and-healing).

## Every Hit, One Route

A zombie's punch, an arrow, lava, a fall, an effect's `es:damage`, a script's **Apply Damage**: every hit on a living body takes the same steps in the same order, whoever dealt it, and whether the body has an Ability System or not. Armour is counted once, at step 5, for every kind of hit.

```mermaid
flowchart LR
    R["Refusals"] --> I["On Damage Incoming"]
    I --> V["x es:vanilla_damage_taken"]
    V --> S["Shield"]
    S --> A["Armour and enchantments"]
    A --> T["x es:damage_taken"]
    T --> E["Incoming Damage Effect"]
    E --> B["Absorption, then health"]
```

| # | Step | Set by | Not for |
| --- | --- | --- | --- |
| 1 | **Refusals**: the body itself (a creative-mode player, Minecraft's Invulnerable flag, Fire Resistance against a fire damage type such as `es:burning`); a teammate's hit, when the team keeps friendly fire off; a body holding `state.invulnerable`. A refused hit is nothing at all | The tag, from any effect (the built-in `es:invulnerable` gives it); the side, see [Cue and Team Tags](./built-ins/tags.md#cue-and-team-tags) | The void and `/kill` pass `state.invulnerable`, as they pass creative mode |
| 2 | **On Damage Incoming**: a graph listening on the body may change the number (**Set Damage**) or **Cancel** the hit. A number below 0 counts as 0 | Scripts (the combat chapter) | |
| 3 | × `es:vanilla_damage_taken`, only on a hit no effect or script dealt: Minecraft's own, another mod's | The dial | ES's hits; the void, `/kill` |
| 4 | A raised shield blocks | `es:vanilla_shield` | |
| 5 | Minecraft's armour curve over the body's one armour number, `es:armor`, and `es:armor_toughness`; then Resistance; then the Protection enchantments. Each reduction is scaled by its dial | `es:vanilla_armor`, `es:vanilla_resistance`, `es:vanilla_protection` | A damage type that skips armour (`es:poison`, `es:burning`, `minecraft:magic`…) skips the armour |
| 6 | × `es:damage_taken` | The attribute, on the body or from a lasting effect | The void, `/kill` |
| 7 | The **Incoming Damage Effect**: the number arrives as `data.damage`, and what the effect writes to `es:damage` is the hit from now on. Empty leaves it as it is. Below 0 counts as 0 | The row, see [The Three Rows](#the-three-rows) | A body without an Ability System; the void, `/kill` |
| 8 | Absorption hearts soak, then health is taken. `es:health` follows, and **On Any Damage** (and the attacker's **On Instigated Any Damage**) hears what got through | `es:vanilla_absorption` | |

The armour curve is Minecraft 1.21.1's: `damage × (1 − clamp(armour − damage ÷ (2 + toughness ÷ 4), armour ÷ 5, 20) ÷ 25)`. Minecraft counts at most 30 armour and 20 toughness. Other mods that change a hit's number have their say before ES's own steps 3, 6 and 7. Minecraft's hurt cooldown comes after the shield, for Minecraft's hits and a script's **Apply Damage**: a hit inside it counts only by how much it is bigger than the last one (`es:vanilla_hurt_cooldown_ticks`). An effect's hit passes it, see [An ES Hit](#an-es-hit).

Step 7 makes every hit on a body with an Ability System an effect applied to it. So effect rules apply: an immunity to `effect.damage` on the body stops Minecraft's hits as well as ES's, and **Wait Gameplay Effect Applied** with no filter finishes on every hit the body takes. A hit no effect or script dealt carries `effect.damage.vanilla` on that application, whichever effect the row names: filter on it to tell Minecraft's hits from ES's.

### Each Kind of Body

| | A body with an Ability System | A living body without one (a vanilla zombie) | A prop: a non-living body with an Ability System |
| --- | --- | --- | --- |
| Hurt by | Every kind of hit | Every kind of hit | Effects only |
| Steps | All eight | All but the dials and step 7: Minecraft's own rules apply in full | 1 (its own Invulnerable flag, a fire-immune kind against fire, a teammate, `state.invulnerable`), 2, 5 (the armour curve alone, scaled by `es:vanilla_armor`), 6, 7, then `es:health`. No shield, Resistance, Protection or absorption |
| `es:damage_taken`, armour changes, `state.invulnerable` | From its effects | From lasting effects ES keeps for it | From its effects |
| At 0 health | Dies | Dies | Nothing happens |

### Worked Through

The same blow on three bodies in iron armour (15 points). The zombie also has its own 2, 17 in all. Each wears a lasting effect raising `es:damage_taken` to 1.5. The blow is an effect's 10, such as `es:damage` with `data.damage` 10.

| Step | A pig with an Ability System (`es:armor` 15) | A zombie without one (17) | A prop (`es:armor` 15) |
| --- | --- | --- | --- |
| The effect's number | 10 | 10 | 10 |
| 5: armour curve | 15 against 10 keeps 10 points, 40 % off: 6 | 17 keeps 12, 48 % off: 5.2 | As the pig: 6 |
| 6: × `es:damage_taken` 1.5 | 9 | 7.8 | 9 |
| 7: **Incoming Damage Effect**, empty | 9 | (none) | 9 |
| Health lost | **9** | **7.8** | **9** (its `es:health`) |

The same bodies under other conditions. "A mob's 3" is a zombie's punch worth 3, which no effect or script dealt:

| Hit, under | Pig | Zombie | Prop |
| --- | --- | --- | --- |
| An effect's 10, nothing else | 6 | 5.2 | 6 |
| A mob's 3, nothing else | 1.38 | 1.14 | (not hurt) |
| A script's **Apply Damage** 10, nothing else | 6 | 5.2 | (not hurt) |
| An effect's 10, a lasting effect taking 8 armour | 9.2 | 8.4 | 9.2 |
| An effect's 10, a lasting effect giving 8 armour | 2.8 | 2 | 2.8 |
| A mob's 3, `es:vanilla_damage_taken` 2 (6 before the armour) | 3.12 | (no dials) | (not hurt) |
| An effect's 10, `es:vanilla_damage_taken` 2 | 6: not a Minecraft hit | (no dials) | 6 |
| An effect's 10, an **Incoming Damage Effect** halving it | 3 | (no row) | 3 |
| A mob's 3, the same halving effect (its application tagged `effect.damage.vanilla`) | 0.69 | (no row) | (not hurt) |
| An effect's 10, **On Damage Incoming** doubling it (20 before the armour) | 16 | 14.4 | 16 |
| An effect's 10, `es:invulnerable` on the body, or from a teammate | 0 | 0 | 0 |
| A mob's 3 in the same tick as an effect's 10 | 1.38: the effect left the hurt cooldown as it found it | 1.14 | (not hurt) |

## An ES Hit

An effect that writes `es:damage`, such as `my_damage`, makes its hit through Minecraft too, with the attacker as the source of the damage: kill credit, the death message and the mob turning on its attacker all work. A script's **Apply Damage** does the same. Both take [the route above](#every-hit-one-route); what is particular to them:

| | An effect's damage | A script's **Apply Damage** |
| --- | --- | --- |
| The number | What the effect writes to `es:damage`: its formula's result, or a modifier's number. No armour is taken off before the route | **Base Damage** |
| Damage type | The effect's **Damage Type** component. Without one: the applier's own kind, a player's attack or a mob's attack, or `es:generic` when no living body applied it (a body hurting itself, a prop, nobody) | **Damage Type**. Empty: the same rule, from the instigator |
| Hurt cooldown | Passed, and left as it was: every bite of a poison lands however fast, and a zombie's punch in the same tick still lands whole | Respected as for a Minecraft hit. **Bypass Cooldown** passes it |
| Knockback | None: an effect's damage never shoves. Add a **Knock Back Target** component or `es:knockback` to push | The hit pushes as a melee hit does, unless its damage type does not push (`es:generic`, `es:poison`, `es:burning`); **Knockback** adds more |
| `es:vanilla_damage_taken` | Not applied | Not applied |
| A creative-mode player | Takes nothing | Takes nothing |

Lasting and periodic effects reach a body without an Ability System as well: ES keeps them and ticks them for it on the server. What they change in armour, toughness, attack damage, knockback resistance, speed, jump, max health and attack speed reaches Minecraft's own attributes until they end. See [Applying Effects in Scripts](./effects/applying.md#on-a-body-without-an-ability-system).

## The Three Rows

Three of the **Ability System**'s rows are about this page:

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Incoming Damage Effect** | Empty | Every hit on the body (an effect's, a script's, Minecraft's) is run through this effect, after armour and `es:damage_taken`, before absorption hearts: the amount arrives as `data.damage`, and whatever the effect writes to `es:damage` is what the body takes. Its tags, conditional effects and cues happen for every hit. A hit no effect or script dealt carries `effect.damage.vanilla` on that application, whichever effect is named. Empty leaves the amount as it is. The void and `/kill` skip it | An effect that writes no `es:damage` leaves the amount as it was, and the log says so once. Armour has already been taken off: a formula here that subtracts `es:armor` counts it twice |
| **Incoming Healing Effect** | Empty | The same for every heal Minecraft gives (an effect's `es:healing` goes past it): the amount arrives as `data.healing`, what the effect writes to `es:healing` is what the body gets back. Its application carries `effect.healing.vanilla`. Empty leaves the amount as it is | |
| **Clear On Death** | Off | On: dying cancels every running ability and removes every effect. Off: only effects tagged `effect.remove_on_death` are removed | See [Death](#death) |

## The `es:vanilla` Dials

The set `es:vanilla`, part of the standard and given by default, holds one attribute per rule of Minecraft's that ES lets you scale. Each is "how much of it applies to this body": 1 is as Minecraft does it, 0 is not at all, anything else scales it. None has a ceiling, and none goes below 0.

| Attribute | Default | Scales | At 0 | For example |
| --- | --- | --- | --- | --- |
| `es:vanilla_armor` | 1 | What armour and armour toughness take off a hit, as one: the body's whole armour, `es:armor` | Armour takes nothing off | 0 on a monster whose own formula subtracts `es:armor`, so it counts once: [Armour and `es:armor`](#armour-and-es-armor) |
| `es:vanilla_protection` | 1 | What Protection and the other protection enchantments take off | Enchantments protect nothing | |
| `es:vanilla_resistance` | 1 | What the Resistance effect takes off | Resistance protects nothing | |
| `es:vanilla_absorption` | 1 | How much absorption hearts soak | Absorption hearts soak nothing | |
| `es:vanilla_hurt_cooldown_ticks` | 20 | Not a fraction: the ticks after a hit during which the next Minecraft hit or **Apply Damage** counts only by how much it is bigger, Minecraft's own 20. An effect's hit neither waits for it nor starts it | Every hit lands, however fast | |
| `es:vanilla_damage_taken` | 1 | Every hit no effect or script dealt (Minecraft's, another mod's), before armour. Not ES's own hits; not the void or `/kill` | Those hits do nothing | "Vulnerable to the world": a lasting effect, **Multiply (Compound)** 1.3, and zombies, arrows and lava hurt 30 % more. For a vulnerability to every hit, ES's included, use `es:damage_taken` |
| `es:vanilla_shield` | 1 | How much a raised shield blocks | The block is refused: the shield is not damaged, the body takes the hit | |
| `es:vanilla_knockback` | 1 | How hard a shove moves the body, ES's own **Knock Back Target** included. Minecraft's knockback resistance multiplies with it | The body cannot be shoved | A boss nothing pushes: an **Infinite** effect, **Override** 0 |
| `es:vanilla_fall_damage` | 1 | Fall damage | No fall damage | A flying creature: an **Infinite** effect, **Override** 0, see the [example](#example-no-fall-damage) |
| `es:vanilla_healing` | 1 | Every heal Minecraft gives: natural regeneration, potions, food, `/effect` | No healing from Minecraft | "No natural healing": a lasting effect, **Multiply (Compound)** 0. Only Minecraft's heals stop: `es:healing` still heals |
| `es:vanilla_hurt_sound` | 1 | How loud the body's hurt sound is | Silent hits | |

| Rule | |
| --- | --- |
| Changed by | An effect, as any attribute: **Override** 0 to switch a rule off, **Multiply (Compound)** 0.5 to halve it. See the [example](#example-no-fall-damage) |
| A body without the set | Acts exactly as Minecraft does |
| Sent to players | Only `es:vanilla_hurt_sound`, which players' games play: every player hears its value, whatever the **Replication Mode**. The other ten are read by the server alone |
| Shown | In **F3 + E** and the debugger; the ten the server alone reads are marked `[server only]` |
| A rule of your own | A mod can make a dial of its own in Java, in a set of its own, named under its own namespace (`mymod:vanilla_drowning`): [A Minecraft Behaviour of Your Own](./java/effects.md#a-minecraft-behaviour-of-your-own) |

## Armour and `es:armor`

A body has one armour number. `es:armor` is all of it, and it is the number Minecraft shows on the armour bar and uses:

| | `es:armor` (and `es:armor_toughness`) |
| --- | --- |
| Is | What the body wears, its kind's own (a zombie's 2), another mod's, the set's **Base** on top (0 in `es:combat`), and what its effects add or take |
| Taken off a hit by | Minecraft's armour curve, once, at [step 5](#every-hit-one-route), for every kind of hit, times `es:vanilla_armor`. The **Damage Formula** takes none off |
| An effect taking armour away | Takes it from the worn armour too, down to 0 |
| Above Minecraft's limits | Minecraft counts at most 30 armour and 20 toughness: `es:armor` can read higher, but a hit is reduced as by 30 |
| On a body without an Ability System | The same number, read from Minecraft; a lasting effect ES keeps for the body adds to it and takes away again as it ends |

| Body | Recommended |
| --- | --- |
| Any body, as it comes | Nothing to do. Armour from the set, from effects and from what it wears adds up to one number, and every hit is reduced by it once |
| A monster whose armour your own formula takes off (a flat "damage − armour") | `es:vanilla_armor` 0 on it (an **Infinite** effect, **Override** 0, in its ability set's **Effects**), and the formula reads `es:armor`, the whole armour. Otherwise the armour counts twice. The **Vanilla Armour Formula** is Minecraft's own curve as a formula, for the same case: [Calculations](./effects/calculations.md#the-built-in-formulas) |
| A player | Leave `es:vanilla_armor` at 1. At 0, nothing takes armour off a zombie's punch or an arrow, which run no formula, unless the **Incoming Damage Effect** subtracts `es:armor` |

With `es:vanilla_armor` 0 and a formula worth `20 − es:armor`, the pig and the prop of [Worked Through](#worked-through) lose 7.5: the formula's 5, times their `es:damage_taken` 1.5.

## Health

| | |
| --- | --- |
| `es:health` | Minecraft's own health, read back every tick and after every hit. Potions, food, `/effect`, other mods: whatever moved Minecraft's health, `es:health` shows it |
| `es:max_health` | Minecraft's max health. What effects add to it shows as more hearts, see [Attributes and Attribute Sets](./attributes.md#linked-to-minecraft) |
| An effect that changes `es:health` | Sets the health: no red flash, no hurt sound. It skips [the whole route](#every-hit-one-route): armour, `es:damage_taken`, the **Incoming Damage Effect**, invulnerability, absorption. Taking it to 0 is still a death, the kill going to whoever applied the effect (a totem does not save it: a totem answers a hit, and this is not one, as with `/kill`) |
| An effect that changes `es:damage` | A real hit, as above. This is how an effect hurts |
| A creative-mode player | Takes nothing from `es:damage`, as from any hit; a change to `es:health` still lands |
| The first time | The first time a body has an Ability System, its health and max health are set to its sets' numbers (`es:vitals`: 20 of 20). From then on Minecraft saves its health and max health, after a death too |
| A set's max health changed later | Reaches a body that has already started the next time its Ability System loads (the player rejoins, the chunk reloads): its max health moves by what the set's number changed, keeping what play added to it (a level gained, a permanent change). Health stays, held under the new maximum |

::: tip More hearts for now, or for good
A lasting effect on `es:max_health` gives hearts while it lasts, as [Example: Ten More Hearts](./attributes.md#example-ten-more-hearts) does. A new **Base** in the set changes every body that uses the set, from its next load.
:::

## Healing

| Step | |
| --- | --- |
| 1 | A Minecraft heal (natural regeneration, a potion, food, `/effect`, another mod) is multiplied by `es:vanilla_healing` |
| 2 | The result goes through the **Incoming Healing Effect** as `data.healing`, its application tagged `effect.healing.vanilla`; what the effect writes to `es:healing` is the heal. Nothing left, nothing healed |
| An effect that writes `es:healing` | Heals through Minecraft directly, without these two steps |

The standard has no health regeneration of its own yet: Minecraft's natural regeneration goes on as above. See [Not in the Standard Yet](./attributes.md#not-in-the-standard-yet).

## Death

A body with an Ability System dies as Minecraft says: health at 0. Then, on the server, in this order:

| # | What happens | |
| --- | --- | --- |
| 1 | **Clear On Death** on: every running ability is cancelled and every effect removed. Off (the default): only effects tagged `effect.remove_on_death` are removed | An ability tagged `ability.behavior.survives_death` keeps running. The built-in stuns and other crowd controls carry `effect.remove_on_death` |
| 2 | The body is given `state.dead` | From now on only abilities tagged `ability.death` may start |
| 3 | The event `event.death` is sent to the body, with the killer as instigator and the killing blow as its magnitude | A death ability triggered by it starts here, on a body already dead |
| 4 | `event.kill` is sent to the killer's Ability System, if it has one | |

A body without an Ability System, such as a vanilla zombie, has no steps 1 to 3. Step 4 still happens: its killer's Ability System is sent `event.kill`, the dead body as target and the killing blow as magnitude, also when an effect took the last of its health.

While the dead body holds `state.dying`, it stays in the world instead of vanishing after Minecraft's second: up to 30 s more. A death ability holds it for its death animation. Triggers and death abilities are on [Granting and Activation](./abilities/granting-and-activation.md#triggers).

## What Stays as in Minecraft

| | |
| --- | --- |
| Hunger and natural regeneration | As in Minecraft; regeneration scaled by `es:vanilla_healing` |
| Potions and effects | Resistance, Regeneration, Absorption, Health Boost… all work, the first three through their dials |
| Worn armour and enchantments | Count, through `es:vanilla_armor` and `es:vanilla_protection` |
| Shields | Block, through `es:vanilla_shield` |
| Fall damage | Taken, through `es:vanilla_fall_damage`, also by a player whose body **Character Movement** moves (worn as **Replace**) |
| Creative mode | No damage |
| The void, `/kill` | Kill, even through `state.invulnerable`, an `es:damage_taken` of 0 or an **Incoming Damage Effect** |
| A totem of undying | Saves the body from a hit; not from an effect setting `es:health` to 0 |
| Drops, experience, the death message | As for any death. A body an effect writes down to 0 health is the applier's kill: experience, drops only a player's kill gives, statistics |

## Not Saved

A body's attributes, effects and tags are not saved: leave the world, or let the chunk unload, and the body comes back with its sets' starting numbers, no effects and no tags. A player's health survives because Minecraft saves it. An effect meant to last for good is put back each time: put it in an ability set's **Effects**, see [Granting and Activation](./abilities/granting-and-activation.md#ability-sets).

## Health Bars

| Bar | Shows | How |
| --- | --- | --- |
| The player's own hearts | Their health and max health, as always | Nothing to do |
| **Boss Bar** component | Minecraft's boss bar, on the screens of those who see the body, filled by its health or any attribute | Add the component to the prefab |
| `es:health_bar` | A bar over the head, read from Minecraft's health, on any body | `/es mount @e[type=zombie] hud es:health_bar additive`, see [The Health Bar](./built-ins/index.md#the-health-bar) |
| A HUD of your own | Any attribute: read with **Get Float Attribute** and **Wait For Attribute Changed** | The UI chapter |

## Example: No Fall Damage

`my_character` lands from any height unhurt.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/no-fall-damage.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/no-fall-damage.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/no-fall-damage.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/no-fall-damage.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_character</code> worn as <b>Skin</b>, in survival: off a tower nine blocks high it loses three hearts; with <code>my_no_fall</code> applied, the card shows <code>es:vanilla_fall_damage  0  (base 1)</code> and <code>override 0  ← my_no_fall</code>, and the same fall costs nothing.</figcaption>
</figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Effect**: in your folder, **Add a New Resource**, rename it `my_no_fall`, double-click it.
2. **Timing** → **Duration**: **Infinite**.
3. **Modifiers** → **+**: **Attribute** `es:vanilla_fall_damage`, **Operation** **Override**, **Magnitude** 0. **Save**.
4. In your world, in survival, wearing `my_character` (as **Replace**, as [Your First Character](../movement/first-character.md) leaves it, or as **Skin**: the fall counts either way):

```mcfunction
/es effect apply @s my_no_fall
```

The chat says it was applied, naming the effect by its file: `applied 'file(./ldlib2/assets/ldlib2/resources/global/my_no_fall.es_effect.nbt)' to …`. Walk off something high: you land without losing a heart, where the same nine blocks cost three hearts before. **F3 + E** shows `es:vanilla_fall_damage  0  (base 1)  [server only]`, and under it the line `override 0  ← my_no_fall`.

5. To take it off again:

```mcfunction
/es effect remove @s my_no_fall
```

| Why | |
| --- | --- |
| `es:vanilla_fall_damage`, the standard dial | Minecraft's fall damage on this body reads it, and no other number |
| **Infinite** | It holds its change until removed. An **Instant** effect would set the dial's base to 0 for good, with nothing to take off later |
| **Override** 0 | The first override decides the value, whatever else is on the attribute. **Multiply (Compound)** 0.5 would halve fall damage instead |
| `/es effect apply` | A test from the chat: the effect is applied by the body to itself, with no parameters passed. In play, an ability set's **Effects** puts it on whenever the body loads, see [Example: Moving `my_attack` into an Ability Set](./abilities/granting-and-activation.md#example-moving-my-attack-into-an-ability-set) |

The effect is gone after you leave the world and come back: [Not Saved](#not-saved).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| Your effect's 6 takes less than 6 off a zombie | Armour reduces every hit once, an effect's included: 6 against a zombie's own 2 armour is 5.904. For damage armour should not touch, give the effect a **Damage Type** that skips armour: [An ES Hit](#an-es-hit) |
| A monster's armour seems to count twice | Your own formula subtracts `es:armor` while Minecraft's armour step still runs. Turn its `es:vanilla_armor` to 0: [Armour and `es:armor`](#armour-and-es-armor) |
| A player's diamond armour stopped protecting them | Their `es:vanilla_armor` is 0, and nothing subtracts `es:armor` from Minecraft's hits |
| A "vulnerable" debuff on `es:vanilla_damage_taken` does nothing to your abilities' hits | That dial scales only hits no effect or script dealt. Use `es:damage_taken`, which scales every hit |
| **Wait Gameplay Effect Applied** with no filter finishes on every hit | Every hit runs the **Incoming Damage Effect** on the body. Filter on `effect.damage.vanilla` for Minecraft's hits, or its absence for ES's |
| An effect lowers `es:health` but there is no red flash, and a totem does not save the body | It writes `es:health`. Write `es:damage` for a hit |
| A new **Base** for `es:max_health` does not show on a player yet | It reaches a body that has started when its Ability System loads again: [Health](#health) |
| A creative-mode player shrugs off your effect | `es:damage` is a hit, and creative players take no hits |
| The second **Apply Damage** of a fast combo is lost | Minecraft's hurt cooldown: turn on **Bypass Cooldown**, or deal the damage through an effect, which passes it |
| Knock Back Target does not push a body | Its `es:vanilla_knockback` is 0, its knockback resistance is 1, or it holds `state.super_armor` |
| An immunity you gave a body against `effect.damage` also stops falls and arrows | Minecraft's hits run the **Incoming Damage Effect** tagged `effect.damage.vanilla`, which is under `effect.damage`: ask for the kinds you mean |
| A `/es spawn` body never dies | It was spawned without `alive`: Minecraft cannot hurt it |
| A body keeps its effect's bonus after a reload, then loses it | Attributes, effects and tags are not saved: [Not Saved](#not-saved) |
