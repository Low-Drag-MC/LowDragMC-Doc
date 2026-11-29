# Vanilla Health and Damage

What changes for a body once it has an **Ability System**: which hits still go Minecraft's way, which go through ES, how health, healing and death work, and the eleven `es:vanilla_*` dials that say how much of Minecraft's own rules still apply to it. The standard names for all of this, and which to use for what, are in [The Standard for Health and Damage](#the-standard-for-health-and-damage). The example on this page takes the fall damage off `my_character`.

<figure><img src="/assets/entitystudio/gameplay/ability-system-rows.webp" alt="The Inspector on my_character's root, the Ability System unfolded with its eight rows numbered: Attribute Sets holding es:vitals, es:combat and es:vanilla, Attribute Level 1, Abilities with my_attack's Grant row on input.attack, Ability Sets, Incoming Damage Effect, Incoming Healing Effect, Clear On Death, Replication Mode Full"><figcaption>The <b>Ability System</b> on <code>my_character</code>'s root, as Your First Ability leaves it, its eight rows numbered.</figcaption></figure>

| # | Row | Read more |
| --- | --- | --- |
| 1 | **Attribute Sets** | [Giving Sets to a Body](./attributes.md#giving-sets-to-a-body) |
| 2 | **Attribute Level** | [Giving Sets to a Body](./attributes.md#giving-sets-to-a-body) |
| 3 | **Abilities** | [The Ability System's Rows](./abilities/granting-and-activation.md#the-ability-system-s-rows) |
| 4 | **Ability Sets** | [Ability Sets](./abilities/granting-and-activation.md#ability-sets) |
| 5, 6, 7 | **Incoming Damage Effect**, **Incoming Healing Effect**, **Clear On Death** | [The Three Rows](#the-three-rows), below |
| 8 | **Replication Mode** | [Replication Mode](./effects/applying.md#replication-mode) |

## Which Bodies Can Be Hurt

Health and death are Minecraft's: a body can be hurt only if Minecraft lets it be.

| Body | Takes hits | Notes |
| --- | --- | --- |
| A player, wearing a prefab or not | Yes | |
| A vanilla mob wearing a prefab (`/es mount @e[type=zombie] body …`) | Yes | The mob's own health, now ruled by the prefab's Ability System |
| `/es spawn alive <prefab>` | Yes: a living body, 20 health | |
| **Place (Living)** in a simulation | Yes | Marked **(Recommended)** for a prefab with an Ability System or an AI Controller, see [Modes](../editor/simulation.md#modes) |
| `/es spawn <prefab>`, without `alive`; **Place (Prop)** | No: Minecraft never hurts it | With an Ability System its `es:health` is a number of its own: effects move it, and at 0 nothing dies |
| A prefab spawned by the **Spawn Prefab** node | No | The node has no option to make it living |

A living body with no Ability System still takes hits and dies at 0, as any Minecraft mob does; it only has none of ES's numbers.

::: tip Zombies ignore ES creatures
A zombie goes after players, villagers, iron golems and turtles. It will not attack a `/es spawn alive` body until that body hits it first. To watch a zombie hurt something, let it hurt you, wearing `my_character`.
:::

## The Standard for Health and Damage

ES's standard names for health, hits, heals and death. Use them as the table says: every built-in effect, formula, bar and rule below works through these names, and so does anything another mod builds on the standard.

| Name | What it is | Use it for |
| --- | --- | --- |
| `es:health` | Attribute: health, 0 is death | Reading health. Not for changing it: an effect that writes it sets the number without a hit |
| `es:max_health` | Attribute: the most health | More or fewer hearts, by a lasting effect |
| `es:damage`, the effect | Built-in instant effect running the **Damage Formula**: (`data.damage`, or the attacker's `es:attack_power`) × multiplier − the target's `es:armor`, at least 0. Asset tag `effect.damage` | Hurting. Pass `data.damage` |
| `es:damage`, the attribute | Meta attribute: how much the hit being applied is worth | Hurting from an effect of your own without the formula: burning, poison, true damage |
| `es:healing`, the effect | Built-in instant effect adding `data.healing` (0 when not passed, and the log says so once). Asset tag `effect.healing` | Healing |
| `es:healing`, the attribute | Meta attribute: how much the heal being applied is worth | Healing from an effect of your own |
| `data.damage`, `data.healing` | Parameter tags | The amounts passed to those effects. Also what Minecraft's own hits and heals arrive as, in [the three rows](#the-three-rows) |
| `effect.damage.fire`, `effect.damage.poison`, … | Effect tags, under `effect.damage` | Saying what kind of damage an effect deals, so an immunity or a resistance can ask for it. See [Built-in Tags](./built-ins/tags.md) |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Effect tags ES gives Minecraft's own hits and heals | Telling Minecraft's hits from ES's in a filter; an immunity to `effect.damage` stops both |
| `state.invulnerable` | State tag: no hit lands. Given by the built-in `es:invulnerable` | Invulnerability windows, from any effect |
| `effect.remove_on_death`, `state.dead`, `state.dying`, `event.death`, `event.kill`, `ability.death`, `ability.behavior.survives_death` | Tags of dying | [Death](#death), below |
| `es:vanilla_*` | Attributes: 11 dials | How much of Minecraft's own rules apply, see [The `es:vanilla` Dials](#the-es-vanilla-dials) |

Each attribute in detail: [The Standard Attributes](./attributes.md#the-standard-attributes). Each built-in effect: [Built-in Effects and Formulas](./built-ins/effects.md). The recommended way to hurt and heal, worked through: [Damage and Healing](./built-ins/recommended-usage.md#damage-and-healing).

## A Minecraft Hit

A zombie's punch, an arrow, lava, a fall: any hit Minecraft makes, on a body with an Ability System.

```mermaid
flowchart LR
    H["Minecraft hit"] --> I["Refused if state.invulnerable"]
    I --> D["Each reduction scaled by its dial"]
    D --> X["Amount x es:vanilla_damage_taken"]
    X --> E["Incoming Damage Effect"]
    E --> M["Armour, absorption, health"]
    M --> S["es:health follows"]
```

| # | Step | Set by |
| --- | --- | --- |
| 1 | A body holding `state.invulnerable` takes nothing. The void and `/kill` still go through, as they do through creative mode | The tag, from any effect (the built-in `es:invulnerable` gives it) |
| 2 | Minecraft's armour, enchantment protection, Resistance and absorption will each be multiplied by their dial. The hurt cooldown after the hit is set | `es:vanilla_armor`, `_protection`, `_resistance`, `_absorption`, `es:vanilla_hurt_cooldown_ticks` |
| 3 | The amount is multiplied by `es:vanilla_damage_taken` | The dial |
| 4 | The amount goes through the **Incoming Damage Effect** as the parameter `data.damage`; what the effect writes to `es:damage` is the hit from now on. Empty: ES's own pass-through, which leaves the amount unchanged | The row, see [The Three Rows](#the-three-rows) |
| 5 | Minecraft takes armour, absorption and health off as always, with step 2's dials on its reductions | Minecraft |
| 6 | `es:health` is set to what the body has left | |

Other mods that only change the amount of a hit have their say before step 3.

Step 4 makes every Minecraft hit an effect applied to the body, tagged `effect.damage.vanilla` when the row is empty (an effect you name there carries the tags you give it). So effect rules apply to it: an immunity to `effect.damage` on the body stops Minecraft's hits as well as ES's, and **Wait Gameplay Effect Applied** with no filter also finishes on a zombie's punch.

## An ES Hit

An effect that writes `es:damage`, such as `my_damage`, makes its hit through Minecraft too, with the attacker as the source of the damage: kill credit, the death message and the mob turning on its attacker all work.

| | On a body with an Ability System | On a body without one (a zombie) |
| --- | --- | --- |
| Hurt cooldown | Cleared before the hit, so every bite of a poison lands, however fast | The same |
| Knockback | None: an effect's damage never shoves. Add a **Knock Back Target** component to push | The same |
| Minecraft's armour, protection, Resistance, absorption | Still apply, each scaled by its dial | Do not apply: the effect's arithmetic already had the mob's own armour to read |
| `es:vanilla_damage_taken`, **Incoming Damage Effect** | Not run: an effect's number is already the answer | (none) |
| A creative-mode player | Takes nothing | |
| Cues, sent to players, saved | As for any effect | None of the three |

So today the same `my_damage` takes 6 from a zombie and less from a player in armour: on a body with an Ability System, Minecraft's armour still lowers ES's own hits. See [Armour and `es:armor`](#armour-and-es-armor) for which bodies should turn that off.

Lasting and periodic effects reach a body without an Ability System as well: ES keeps them and ticks them for it on the server. See [Applying Effects in Scripts](./effects/applying.md#on-a-body-without-an-ability-system).

## The Three Rows

Three of the **Ability System**'s rows are about this page:

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Incoming Damage Effect** | Empty | Every Minecraft hit on the body is run through this effect: the amount arrives as `data.damage`, and whatever the effect writes to `es:damage` is what the body takes. Its tags, conditional effects and cues happen for a zombie's punch too. Empty runs ES's own pass-through, tagged `effect.damage.vanilla`, which leaves the amount as Minecraft worked it out | An effect that writes no `es:damage` is ignored, and the log says so once. A formula here reads the body's `es:armor`, which holds the set's number and what effects add, not the armour it wears: see [Armour and `es:armor`](#armour-and-es-armor) |
| **Incoming Healing Effect** | Empty | The same for every heal: the amount arrives as `data.healing`, what the effect writes to `es:healing` is what the body gets back. Empty runs the pass-through, tagged `effect.healing.vanilla` | |
| **Clear On Death** | Off | On: dying cancels every running ability and removes every effect. Off: only effects tagged `effect.remove_on_death` are removed | See [Death](#death) |

## The `es:vanilla` Dials

The set `es:vanilla`, part of the standard and given by default, holds one attribute per rule of Minecraft's that ES lets you scale. Each is "how much of it applies to this body": 1 is as Minecraft does it, 0 is not at all, anything else scales it. None has a ceiling, and none goes below 0.

| Attribute | Default | Scales | At 0 | For example |
| --- | --- | --- | --- | --- |
| `es:vanilla_armor` | 1 | What worn armour and armour toughness take off a hit, as one | Armour takes nothing off | 0 on a monster whose armour is `es:armor`, so it counts once: [Armour and `es:armor`](#armour-and-es-armor) |
| `es:vanilla_protection` | 1 | What Protection and the other protection enchantments take off | Enchantments protect nothing | |
| `es:vanilla_resistance` | 1 | What the Resistance effect takes off | Resistance protects nothing | |
| `es:vanilla_absorption` | 1 | How much absorption hearts soak | Absorption hearts soak nothing | |
| `es:vanilla_hurt_cooldown_ticks` | 20 | Not a fraction: the ticks after a hit during which Minecraft's next hit is shrugged off, Minecraft's own 20 | Every hit lands, however fast | |
| `es:vanilla_damage_taken` | 1 | Every Minecraft hit, before the **Incoming Damage Effect** and before armour. Not ES's own hits | Minecraft's hits do nothing | "Vulnerable": a lasting effect, **Multiply (Compound)** 1.3, and zombies, arrows and lava hurt 30 % more. Effects' hits are not changed |
| `es:vanilla_shield` | 1 | How much a raised shield blocks | The block is refused: the shield is not damaged, the body takes the hit | |
| `es:vanilla_knockback` | 1 | How hard a shove moves the body, ES's own **Knock Back Target** included. Minecraft's knockback resistance multiplies with it | The body cannot be shoved | A boss nothing pushes: an **Infinite** effect, **Override** 0 |
| `es:vanilla_fall_damage` | 1 | Fall damage | No fall damage | A flying creature: an **Infinite** effect, **Override** 0, see the [example](#example-no-fall-damage) |
| `es:vanilla_healing` | 1 | Every heal Minecraft gives: natural regeneration, potions, food, `/effect` | No healing from Minecraft | "No natural healing": a lasting effect, **Multiply (Compound)** 0. Only Minecraft's heals stop: `es:healing` still heals |
| `es:vanilla_hurt_sound` | 1 | How loud the body's hurt sound is | Silent hits | |

| Rule | |
| --- | --- |
| Changed by | An effect, as any attribute: **Override** 0 to switch a rule off, **Multiply (Compound)** 0.5 to halve it. See the [example](#example-no-fall-damage) |
| A body without the set | Acts exactly as Minecraft does |
| Sent to players | Never: the server reads them. `es:vanilla_hurt_sound`, which players' games play, is worked out on each game from the effects it is sent: with **Replication Mode** **Mixed** or **Minimal**, other players do not hear an effect that changes it |
| Shown | In **F3 + E** and the debugger, marked `[server only]` |
| A rule of your own | A mod can make a dial of its own in Java, in a set of its own, named under its own namespace (`mymod:vanilla_drowning`): [A Minecraft Behaviour of Your Own](./java/effects.md#a-minecraft-behaviour-of-your-own) |

## Armour and `es:armor`

A body with an Ability System has two armours, and they are not the same number:

| | `es:armor` | Minecraft's armour |
| --- | --- | --- |
| Is | The set's **Base** (0 in `es:combat`) plus what effects add | What the body wears, plus what effects add to `es:armor` |
| Taken off a hit by | The **Damage Formula** (and the **Vanilla Armour Formula**), on ES's hits that use them | Minecraft, on every hit, ES's included, times `es:vanilla_armor` |
| Shows on the armour bar | Only what effects add | Yes |

So an ES hit through the **Damage Formula** on such a body is reduced twice: once by `es:armor` in the formula, then by Minecraft's armour as it lands. What an effect adds to `es:armor` is in both, and counts twice.

| Body | Recommended |
| --- | --- |
| A monster you build, its armour in `es:armor` | `es:vanilla_armor` 0 on it (an **Infinite** effect, **Override** 0, in its ability set's **Effects**). Its armour then counts once, in the formula. It wears nothing, so nothing else is lost |
| A player, or anything that wears armour | Leave `es:vanilla_armor` at 1. At 0, worn armour stops protecting against zombies and arrows as well, and a formula in the **Incoming Damage Effect** does not bring it back: worn armour is not in `es:armor` |
| A vanilla mob without an Ability System | Nothing to do: ES reads its own armour as `es:armor`, and Minecraft does not reduce the hit again |

## Health

| | |
| --- | --- |
| `es:health` | Minecraft's own health, read back every tick and after every hit. Potions, food, `/effect`, other mods: whatever moved Minecraft's health, `es:health` shows it |
| `es:max_health` | Minecraft's max health. What effects add to it shows as more hearts, see [Attributes and Attribute Sets](./attributes.md#linked-to-minecraft) |
| An effect that changes `es:health` | Sets the health: no red flash, no hurt sound, no attacker. Taking it to 0 is still a death (a totem does not save it: a totem answers a hit) |
| An effect that changes `es:damage` | A real hit, as above. This is how an effect hurts |
| A creative-mode player | Takes nothing from `es:damage`, as from any hit; a change to `es:health` still lands |
| The first time | The first time a body has an Ability System, its health and max health are set to its sets' numbers (`es:vitals`: 20 of 20). From then on Minecraft's saved health and max health win, after a death too |

::: warning The set's max health counts once
Changing `es:max_health`'s **Base** in a set of your own does nothing to a player who has already worn an Ability System: their max health was taken from the sets the first time, and Minecraft keeps it. To give more hearts, use an effect, as [Example: Ten More Hearts](./attributes.md#example-ten-more-hearts) does.
:::

## Healing

| Step | |
| --- | --- |
| 1 | A Minecraft heal (natural regeneration, a potion, food, `/effect`, another mod) is multiplied by `es:vanilla_healing` |
| 2 | The result goes through the **Incoming Healing Effect** as `data.healing`, an effect tagged `effect.healing.vanilla` when the row is empty; what the effect writes to `es:healing` is the heal. Nothing left, nothing healed |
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

None of this happens to a body without an Ability System: killing a vanilla zombie sends neither `event.death` nor `event.kill`.

While the dead body holds `state.dying`, it stays in the world instead of vanishing after Minecraft's second: up to 30 s more. A death ability holds it for its death animation. Triggers and death abilities are on [Granting and Activation](./abilities/granting-and-activation.md#triggers).

## What Stays as in Minecraft

| | |
| --- | --- |
| Hunger and natural regeneration | As in Minecraft; regeneration scaled by `es:vanilla_healing` |
| Potions and effects | Resistance, Regeneration, Absorption, Health Boost… all work, the first three through their dials |
| Worn armour and enchantments | Count, through `es:vanilla_armor` and `es:vanilla_protection` |
| Shields | Block, through `es:vanilla_shield` |
| Fall damage | Taken, through `es:vanilla_fall_damage`. Not by a player whose body **Character Movement** moves (worn as **Replace**): today such a player takes none at all, see [Example: No Fall Damage](#example-no-fall-damage) |
| Creative mode | No damage |
| The void, `/kill` | Kill, even through `state.invulnerable` |
| A totem of undying | Saves the body from a hit; not from an effect setting `es:health` to 0 |
| Drops, experience, the death message | As for any death |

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

::: warning Worn as Replace, a player takes no fall damage today
Worn as **Replace**, as [Your First Character](../movement/first-character.md) leaves it, `my_character`'s **Character Movement** moves you, and a player moved that way never takes fall damage, with or without this effect: Minecraft's server counts a player's falls only from the moves the player's own game reports. To see the dial at work, wear `my_character` as **Skin** for the test (`/es mount @s body es:my_character skin`): Minecraft moves you again, and the **Ability System** comes with it.
:::

1. **Resources** → **Gameplay Abilities** → **Gameplay Effect**: in your folder, **Add a New Resource**, rename it `my_no_fall`, double-click it.
2. **Timing** → **Duration**: **Infinite**.
3. **Modifiers** → **+**: **Attribute** `es:vanilla_fall_damage`, **Operation** **Override**, **Magnitude** 0. **Save**.
4. In your world, in survival, wearing `my_character` as **Skin** (see the warning above):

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
| Your own effect hurts a zombie more than a player | Minecraft's armour still applies to ES's hits on a body with an Ability System: [An ES Hit](#an-es-hit) |
| A monster's `es:armor` seems to count twice | It does for what effects add; Minecraft's armour also reduces the hit. Turn its `es:vanilla_armor` to 0: [Armour and `es:armor`](#armour-and-es-armor) |
| A player's diamond armour stopped protecting them | Their `es:vanilla_armor` is 0. Worn armour is not in `es:armor`, so no formula makes up for it |
| A "vulnerable" debuff on `es:vanilla_damage_taken` does nothing to your abilities' hits | The dial scales Minecraft's hits only |
| An effect lowers `es:health` but there is no red flash, and a totem does not save the body | It writes `es:health`. Write `es:damage` for a hit |
| A new **Base** for `es:max_health` changes nothing on your player | The first time counted: [Health](#health). Use an effect |
| A creative-mode player shrugs off your effect | `es:damage` is a hit, and creative players take no hits |
| A poison's bites are eaten by the hurt cooldown | Not with ES's own hits: the cooldown is cleared before each. A Minecraft hit right after still waits out `es:vanilla_hurt_cooldown_ticks` |
| Knock Back Target does not push a body | Its `es:vanilla_knockback` is 0, or its knockback resistance is 1 |
| An immunity you gave a body against `effect.damage` also stops falls and arrows | Minecraft's hits arrive as an effect tagged `effect.damage.vanilla`, which is under `effect.damage`: ask for the kinds you mean |
| A `/es spawn` body never dies | It was spawned without `alive`: Minecraft cannot hurt it |
| A player wearing `my_character` never takes fall damage, `my_no_fall` or not | Worn as **Replace**, its **Character Movement** moves the player, and today such a player takes no fall damage: [Example: No Fall Damage](#example-no-fall-damage) |
| A body keeps its effect's bonus after a reload, then loses it | Attributes, effects and tags are not saved: [Not Saved](#not-saved) |
