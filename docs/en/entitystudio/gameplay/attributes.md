# Attributes and Attribute Sets

An attribute is one of a body's numbers: its health, its armour, its stamina. This page explains what an attribute is, how its two values are worked out, what meta values and attribute sets are, then lists ES's standard attributes one by one (the ones to use whenever they mean what you need) and how to add your own. The examples give `my_character` ten more hearts, then a stamina bar of its own.

## What an Attribute Is

A body with an **Ability System** keeps its numbers as attributes. Each has an id (`es:health`), a value, and rules for that value: a floor, a ceiling, whether players' games are told it.

Why a named attribute rather than a variable in a script:

| Because | So |
| --- | --- |
| Everything reads the same number | Every hit is reduced by the target's `es:armor`, a cost checks `es:stamina`, a boss bar shows `es:health`, Minecraft's armour bar shows `es:armor`. None of them knows your scripts |
| Only effects change it | Every change has a source you can see in the debugger, is taken back exactly when it ends, stacks with the others by fixed rules, and can be predicted on the player's own game |
| Ids are shared | An effect written for `es:move_speed` slows any body that has it, yours or another mod's |

```mermaid
flowchart LR
    E["Effects"] --> A["Attributes"]
    A --> F["Formulas"]
    A --> C["Cost checks"]
    A --> H["Bars and HUD"]
    A --> M["Minecraft"]
    A --> S["Scripts"]
```

Attributes are one of three parts that work together: **effects** change attributes and put **tags** on bodies; abilities, AI and other effects decide by the tags, and take their amounts from the attributes. A stun is an effect that gives the tag `state.cc.stunned`; a slow is an effect that lowers `es:move_speed`. Tags: [Gameplay Tags](./tags.md). Effects: [Effects](./effects/index.md).

## Base and Current

Every attribute has two values:

| Value | Is | Changed by |
| --- | --- | --- |
| **Base** | What permanent changes have left it at | Instant effects (a blow, a heal, a cost), and a lasting effect's periodic ticks |
| **Current** | The base seen through every modifier the body's lasting effects hold on it. What gameplay reads | Lasting effects coming and going: a ten-second armour buff adds while it lasts, and takes exactly that away as it ends |

One number could not tell a wounded body from a debuffed one; two can, and a buff never has to remember what the value was before it. `es:attack_power` through a fight:

| Moment | Base | Current | Why |
| --- | --- | --- | --- |
| The body loads | 1 | 1 | The set's starting number |
| A strength potion: a lasting effect, **Add (Base)** 5 for 10 s | 1 | 6 | Held on the current value while it lasts |
| A level gained: an instant effect, **Add (Base)** 2 | 3 | 8 | Instant: the base itself moves, for good |
| The potion ends | 3 | 3 | Its 5 is taken away; the level's 2 stays |

A pool that is spent (health, stamina, mana, poise) is moved by instant effects, so its base and current are usually the same. A stat that is buffed (armour, speed, attack power) is moved by lasting effects, so its current changes and its base stays.

Each line of an effect that changes an attribute (a **modifier**) has an **Operation**. All the modifiers on one attribute come to:

```
current = ((base + Add (Base)) × Multiply (Additive) ÷ Divide (Additive) × Multiply (Compound)) + Add (Final)
```

| **Operation** | Counts as | Two of them, 1.5 and 1.5 (or +5 and +5) |
| --- | --- | --- |
| **Add (Base)** | Added to the base, before any multiplying | +5 and +5 add +10 |
| **Multiply (Additive)** | A multiplier whose fractions add up: the **Magnitude** is the multiplier itself, 1.5 for +50 % | ×2.0, not ×2.25 |
| **Divide (Additive)** | The same, dividing | ÷2.0 |
| **Multiply (Compound)** | A multiplier that multiplies with the others of its kind | ×2.25 |
| **Add (Final)** | Added after every multiply: no percentage scales it | +10 |
| **Override** | The value, outright: the first override on the attribute wins, and nothing else counts | |

A base of 10, with **Add (Base)** 5, **Multiply (Additive)** 1.5 and **Add (Final)** 2: (10 + 5) × 1.5 + 2 = 24.5.

| Kind of effect | What a modifier does |
| --- | --- |
| **Instant** | Worked out against the base, and the answer becomes the new base. **Add (Base)** 6 on `es:damage` is a 6-point blow; **Add (Base)** −4 on `es:stamina` takes 4 for good |
| **Has Duration**, **Infinite** | Held on the current value while the effect lasts. **Add (Base)** here does not change the base: it adds at the base's step of the formula |
| Lasting, with a **Period** | Each tick works like an instant effect, on the base |

Every row of a modifier is on [Modifiers and Magnitudes](./effects/modifiers.md).

## Meta Values

A meta attribute is not something the body has; it is a working number used inside one effect's application. The standard has two, `es:damage` and `es:healing`, both in `es:combat`.

An effect that hurts writes how much this hit is worth into `es:damage`. The moment the effect's application is over, ES turns what is there into a real hit on the body (through Minecraft: the red flash, the hurt sound, kill credit, death at 0) and empties it. `es:healing` is the same, upwards. So every hit passes one point where a formula can work it out and modifiers can still add to it or scale it before it lands, and health only ever goes down through a real hit.

| | A meta attribute |
| --- | --- |
| Holds a number | Only during one application; 0 the rest of the time |
| Written by | Instant effects, a periodic effect's ticks, formulas. The built-in effects `es:damage`, `es:burning` and `es:poison` write `es:damage`; `es:healing` writes `es:healing` |
| Several writes in one application | Worked out together, then turned into one hit: +10 then ×0.5 is a 5-point hit, not 10 and then 5 |
| A lasting effect without a period | Does nothing to it: nothing is turned into a hit while it is held |
| Sent to players, saved | Never |
| Shown | In **F3 + E** and the debugger only while it is not 0, in red, marked `[meta]` |

| Example | How |
| --- | --- |
| A 5-point hit | An instant effect, modifier `es:damage` **Add (Base)** 5. The body's armour still takes its share; give the effect a **Damage Type** component naming a type armour does not reduce (`minecraft:magic`) and it does not |
| A heal of 6 | The built-in effect `es:healing` with the parameter `data.healing` 6 |
| Damage worked out by a formula | A formula that writes `es:damage`, such as the built-in **Damage Formula**, which takes the number the attack passes or the attacker's attack power: [Calculations](./effects/calculations.md) |

How the hit then goes through Minecraft is on [Vanilla Health and Damage](./vanilla-health-and-damage.md#an-es-hit).

## Attribute Sets

Attributes come in sets. A set is a list of attribute declarations: an id, a starting value, a floor, a ceiling, whether players are sent it. A body has exactly the attributes of the sets listed in its **Ability System**'s **Attribute Sets**, and no others.

| Rule | |
| --- | --- |
| No set, no attribute | A modifier on an attribute the body has not got is skipped without a word; reading it gives 0 |
| Ids are global | Two sets that both declare `es:health` declare the same attribute. A body given both has one `es:health`, as the set higher in its list declares it |
| The set gives the start | Each attribute starts at its set's **Base** (times its level curve). From then on, effects move it |
| Two ways to declare one | An **Attribute Set** asset ([The Attribute Set Editor](#the-attribute-set-editor)), or Java ([Declaring a Set](./java/effects.md#declaring-a-set)). ES's own sets are Java |

## The Standard Attributes

ES ships a standard: six sets whose attributes have fixed ids and fixed meanings. **Use them whenever they mean what you need.** The built-in effects (damage, healing, costs, regeneration, poise), the built-in formulas, the health bar, the boss bar and Minecraft's own rules read and write these ids and no others. A stamina of your own under another name (`my:stamina`) works with none of them: the built-in stamina cost cannot spend it, the built-in regeneration cannot refill it, and another mod's "drain stamina" effect never touches it.

### The Built-in Sets

| Set | Given by default | Holds | Give it to |
| --- | --- | --- | --- |
| `es:vitals` | Yes | Health and max health | Every body |
| `es:combat` | Yes | Attack power, armour, armour toughness, knockback resistance, attack speed, move speed, jump height, damage taken; the meta `es:damage` and `es:healing` | Every body that fights or moves. Without it, ES's effects cannot hurt or heal the body |
| `es:vanilla` | Yes | 11 dials for how much of Minecraft's own rules apply | Every body. All at "as Minecraft does it" until an effect moves them |
| `es:stamina` | No | Stamina, its ceiling, regeneration rate and delay | Bodies that spend stamina: dodges, blocks, sprints |
| `es:mana` | No | Mana, the same four | Bodies that cast |
| `es:poise` | No | Poise, the same four | Bodies that can be worn down to a break |

Add a set with **Ability System** → **Attribute Sets** → **+**. They are in the read-only **registered** folder of the **Attribute Set** page, see [Built-in Assets](./built-ins/index.md#attribute-sets).

In the tables below, **Default / Min / Max** is the starting value, the floor and the ceiling; "none" is no bound, and `≤ es:max_…` is a ceiling that is another attribute. A row that names a Minecraft attribute drives it, see [Linked to Minecraft](#linked-to-minecraft).

### Health: `es:vitals`

| Attribute | Default / Min / Max | What it is, and what uses it | Example |
| --- | --- | --- | --- |
| `es:max_health` | 20 / 1 / none | The most health the body can have. It is Minecraft's max health: the two bases are kept the same both ways, and what effects add shows as more hearts. Read by the boss bar and the health bar | "+10 health" gear: a lasting effect, **Add (Base)** 10 on `es:max_health` |
| `es:health` | 20 / 0 / ≤ `es:max_health` | Health; 0 is death. It is Minecraft's health, read back every tick, so potions, food and other mods move it too | Do not change it directly: hurt through `es:damage`, heal through `es:healing`, see [Health](./vanilla-health-and-damage.md#health) |

### Fighting and Moving: `es:combat`

| Attribute | Default / Min / Max | What it is, and what uses it | Example |
| --- | --- | --- | --- |
| `es:attack_power` | 1 / 0 / none | Attack power. The **Damage Formula** uses the attacker's (as it was when the effect was made) when no `data.damage` is passed. What effects add also goes onto Minecraft's Attack Damage. A held weapon's damage is not in it | An attack buff: a lasting effect, **Add (Base)** 5; every hit that passes no `data.damage` is 5 harder |
| `es:armor` | 0 / 0 / none | The body's whole armour, the same number Minecraft's armour bar shows: what it wears, its kind's own (a zombie's 2), other mods', the set's **Base** on top, and what effects add or take. Every hit on the body is reduced by it once, by Minecraft's armour curve; the **Damage Formula** does not subtract it, the **Vanilla Armour Formula** reads it. An effect taking armour away takes it from what the body wears too, down to 0 | A monster with 8 more armour: a copy of `es:combat` with **Base** 8, above or in place of `es:combat`. How a hit comes through armour: [Worked Through](./vanilla-health-and-damage.md#worked-through). Your own formula subtracting it counts it twice: read [Armour and `es:armor`](./vanilla-health-and-damage.md#armour-and-es-armor) |
| `es:armor_toughness` | 0 / 0 / none | Minecraft's second armour number, how well armour holds against a big hit. The whole of it, as `es:armor` is: what the body wears included, the same number Minecraft uses. Read by the armour curve and the **Vanilla Armour Formula** | |
| `es:knockback_resistance` | 0 / 0 / 1 | 0 is pushed as normal, 1 not at all. It reaches the body only through Minecraft's Knockback Resistance, which every push uses, the built-in `es:knockback` included: what effects add counts, a set's **Base** does not. While the body holds `state.super_armor`, ES holds Minecraft's Knockback Resistance at 1 on its own | A boss nothing pushes: an **Infinite** effect, **Override** 1. Or turn `es:vanilla_knockback` to 0 |
| `es:attack_speed` | 4 / 0 / none | Attacks a second, Minecraft's unit. What effects add goes onto Minecraft's Attack Speed (a player's attack cooldown). Nothing in ES reads it | |
| `es:move_speed` | 1 / 0 / none | A multiplier on how fast the body moves: 1 its own speed, 0.7 30 % slower, 1.2 20 % faster. A body **Character Movement** moves: the top speeds walking, swimming, flying and across a ladder, and how quickly they are reached, but not the jump; pathfinding plans with the scaled speed. A body Minecraft moves: Minecraft's Movement Speed, multiplied. The whole value counts, a set's **Base** too | "Slowed 30 %": a lasting effect, **Multiply (Compound)** 0.7 |
| `es:jump_height_scale` | 1 / 0 / none | A multiplier on how high the body jumps: 2 twice as high, 0 not at all. **Character Movement**: the jump's take-off speed, and pathfinding looks for ledges it can now reach. A body Minecraft moves: Minecraft's Jump Strength (Minecraft's own pathfinding ignores it). Worked out from the height reached, not by multiplying the speed | "Light-footed": a lasting effect, **Multiply (Compound)** 1.5 |
| `es:damage_taken` | 1 / 0 / none | A multiplier on every hit the body takes, an effect's, a script's or Minecraft's: 1.5 takes 50 % more, 0.5 half, 0 nothing. Applied after armour, Resistance and enchantments, before absorption hearts and the **Incoming Damage Effect**. Not the void or `/kill`. See [Every Hit, One Route](./vanilla-health-and-damage.md#every-hit-one-route) | "Vulnerable": a lasting effect, **Multiply (Compound)** 1.3. A damage reduction: **Multiply (Compound)** 0.7 |
| `es:damage` | meta | How much the hit being applied is worth, see [Meta Values](#meta-values). Written by the built-in effects `es:damage`, `es:burning` and `es:poison` | A 5-point hit: an instant effect, **Add (Base)** 5 on `es:damage` |
| `es:healing` | meta | How much the heal being applied is worth. Written by the built-in effect `es:healing` | Life steal: an instant effect on the attacker, **Add (Base)** on `es:healing` |

### Stamina: `es:stamina`

| Attribute | Default / Min / Max | What it is, and what uses it | Example |
| --- | --- | --- | --- |
| `es:max_stamina` | 20 / 1 / none | The most stamina | "Endurance": an **Infinite** effect, **Add (Base)** 10 |
| `es:stamina` | 20 / 0 / ≤ `es:max_stamina` | Stamina. ES spends none on its own: it is for costs. The built-in `es:stamina_cost` takes `data.cost` off it; an ability whose **Cost** spends it is checked against it before it starts | A dodge that costs 5: the ability's **Cost** is `es:stamina_cost`, its parameter `data.cost` 5 |
| `es:stamina_regen` | 4 / 0 / none | Stamina back each second, while the effect `es:stamina_regen` is on the body. ES puts that effect on no body by itself | "Second wind": a lasting effect, **Multiply (Compound)** 1.5 |
| `es:stamina_regen_delay` | 1 / 0 / none | Seconds stamina waits after being spent before it comes back: how long `es:stamina_regen_pause` holds | Heavy armour that slows recovery: a lasting effect, **Add (Base)** 1 |

### Mana: `es:mana`

| Attribute | Default / Min / Max | What it is, and what uses it | Example |
| --- | --- | --- | --- |
| `es:max_mana` | 100 / 1 / none | The most mana | |
| `es:mana` | 100 / 0 / ≤ `es:max_mana` | Mana. ES spends none on its own: the built-in `es:mana_cost` takes `data.cost` off it, and an ability whose **Cost** spends it is checked against it | A fireball that costs 30: **Cost** `es:mana_cost`, `data.cost` 30 |
| `es:mana_regen` | 5 / 0 / none | Mana back each second, while the effect `es:mana_regen` is on the body | |
| `es:mana_regen_delay` | 1 / 0 / none | Seconds mana waits after being spent: how long `es:mana_regen_pause` holds | |

### Poise: `es:poise`

| Attribute | Default / Min / Max | What it is, and what uses it | Example |
| --- | --- | --- | --- |
| `es:max_poise` | 100 / 0 / none | The most poise; a break ends with poise back at this | An elite that takes more blows to break: a copy of `es:poise` with **Base** 200 in both rows, in place of `es:poise` |
| `es:poise` | 100 / 0 / ≤ `es:max_poise` | Poise left. The built-in `es:poise_damage` wears it (`data.poise_damage`, 10 when not passed); a blow's damage does not. However it reaches 0 from above, the body's poise is broken: ES puts the **Ability System**'s **Poise Break Effect** on it (`es:poise_broken` unless another is named: `state.poise_broken` for 3 s) and sends it `event.poise.broken`. The break itself stops nothing; poise is full again as it ends. If the break effect does not land (an immunity refuses it), there is no break: poise is full again at once | A heavy blow: in the attack window, `es:poise_damage` with `data.poise_damage` 30 beside the `es:damage` effect |
| `es:poise_regen` | 20 / 0 / none | Poise back each second, while the effect `es:poise_regen` is on the body. Not while broken | |
| `es:poise_regen_delay` | 3 / 0 / none | Seconds poise waits after the last time it was worn: how long `es:poise_regen_pause` holds | |

What a break should do (a stagger, an opening for a finisher) is yours: an ability triggered by `event.poise.broken`. Every rule of the poise effects: [Built-in Effects and Formulas](./built-ins/effects.md#poise).

### Minecraft's Rules: `es:vanilla`

Each is "how much of this rule of Minecraft's applies to this body": 1 as Minecraft does it, 0 not at all. Only `es:vanilla_hurt_sound` is sent to players' games. What each does at 0, and examples: [The `es:vanilla` Dials](./vanilla-health-and-damage.md#the-es-vanilla-dials).

| Attribute | Default / Min / Max | Scales |
| --- | --- | --- |
| `es:vanilla_armor` | 1 / 0 / none | What armour and armour toughness take off a hit: the body's whole armour, `es:armor` |
| `es:vanilla_protection` | 1 / 0 / none | What protection enchantments take off |
| `es:vanilla_resistance` | 1 / 0 / none | What the Resistance effect takes off |
| `es:vanilla_absorption` | 1 / 0 / none | How much absorption hearts soak |
| `es:vanilla_shield` | 1 / 0 / none | How much a raised shield blocks |
| `es:vanilla_knockback` | 1 / 0 / none | How far a push moves the body, Minecraft's and the effects' |
| `es:vanilla_fall_damage` | 1 / 0 / none | Fall damage |
| `es:vanilla_healing` | 1 / 0 / none | Every heal Minecraft gives |
| `es:vanilla_damage_taken` | 1 / 0 / none | Every hit no effect or script dealt (Minecraft's, another mod's), before armour. Not ES's own hits; not the void or `/kill` |
| `es:vanilla_hurt_cooldown_ticks` | 20 / 0 / none | Ticks after a hit during which the next Minecraft hit or **Apply Damage** counts only by how much it is bigger. An effect's hit neither waits for it nor starts it |
| `es:vanilla_hurt_sound` | 1 / 0 / none | How loud the hurt sound is |

### Which One to Use

| You want | Use | Rather than |
| --- | --- | --- |
| More hearts | A lasting effect on `es:max_health` for a while; a higher **Base** in your copy of `es:vitals` for good, which a body that has started takes at its next load, see [Health](./vanilla-health-and-damage.md#health) | |
| To hurt | The built-in effect `es:damage`, or a modifier on `es:damage` | A modifier on `es:health`: no red flash, no hurt sound, and it skips armour and the rest of [the route](./vanilla-health-and-damage.md#every-hit-one-route) |
| To heal | The built-in effect `es:healing` with `data.healing` | A modifier on `es:health` |
| A slow or a haste | A lasting effect, **Multiply (Compound)** on `es:move_speed` | A speed number of your own: **Character Movement**, pathfinding and Minecraft do not read it |
| Higher jumps, or none | `es:jump_height_scale` | |
| Stamina or mana | The `es:stamina` or `es:mana` set, with the built-in costs and regeneration | `my:stamina`: the built-ins do not know it |
| A stagger meter | The `es:poise` set, `es:poise_damage`, `event.poise.broken` | A counter in a script |
| Armour on a monster you build | `es:armor`: a set's **Base** or a lasting effect. Every hit is reduced by it once | Subtracting it in your own formula as well, with `es:vanilla_armor` left at 1: it counts twice |
| A body nothing can push | `es:vanilla_knockback` 0, or `es:knockback_resistance` 1, by an effect | |
| Every hit to hurt more or less | `es:damage_taken` | `es:vanilla_damage_taken`, which leaves ES's own hits alone |
| Minecraft's hits to hurt more or less | `es:vanilla_damage_taken` | It does not scale ES's own hits |
| Rage, ammunition, focus, anything the standard has not got | An attribute of your own, see [Your Own Attributes](#your-own-attributes) | |

### Recipes

The standard's recommended ways for the parts that live on attributes, in short. Each is worked through, with `my_character`, on [Using the Standard](./built-ins/recommended-usage.md) ([Cost](./built-ins/recommended-usage.md#cost), [Poise](./built-ins/recommended-usage.md#poise), [Regeneration](./built-ins/recommended-usage.md#regeneration)); every built-in effect named here is on [Built-in Effects and Formulas](./built-ins/effects.md).

| Recipe | How |
| --- | --- |
| Turn on stamina, mana or poise | Add `es:stamina`, `es:mana` or `es:poise` to the body's **Attribute Sets**. A body without the set has nothing to spend or wear: a cost on it can never be paid, and `es:poise_damage` does nothing to it |
| Spend stamina or mana | The ability's **Cost** is `es:stamina_cost` or `es:mana_cost`, with `data.cost` in its **Parameters**. Before the ability starts, ES checks the body has at least that much; at **Commit Ability** it is taken off, and the regeneration waits `es:stamina_regen_delay` / `es:mana_regen_delay` seconds. See [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#costs) |
| Regenerate | Put `es:stamina_regen`, `es:mana_regen` or `es:poise_regen` in an ability set's **Effects**: the body carries it as long as it has the ability set. It is an **Infinite** effect that adds a quarter of the rate attribute every quarter second, up to the ceiling, and sleeps while the body holds `state.regen_paused.stamina` / `.mana` / `.poise` (and, for poise, `state.poise_broken`). See [Granting and Activation](./abilities/granting-and-activation.md#ability-sets) |
| Pause regeneration from your own effect | Add `es:stamina_regen_pause` (or the mana or poise one) to its **Apply Additional Effects**. The built-in costs and `es:poise_damage` do it already |
| Faster or slower regeneration | A lasting effect on the rate attribute: "recover 50 % faster" is **Multiply (Compound)** 1.5 on `es:stamina_regen` |
| Wear poise | `es:poise_damage` beside the damage effect, `data.poise_damage` its amount. A body in `state.invulnerable` is not worn; one in `state.super_armor` is: super armour stops the reaction, not the wear |
| Answer a break | An ability triggered by `event.poise.broken` plays the stagger or opens the finisher window |

### Not in the Standard Yet

| Missing | Meanwhile |
| --- | --- |
| A health regeneration rate and effect | Minecraft's own regeneration still heals, scaled by `es:vanilla_healing`. Or an **Infinite** effect of your own with a **Period**, writing `es:healing` each tick |
| A built-in slow effect | A lasting effect of your own, **Multiply (Compound)** below 1 on `es:move_speed` |

## Your Own Attributes

For a number the standard has not got. An id is global and nothing checks how it is written, so follow these rules:

| Rule | Example |
| --- | --- |
| `namespace:name`, lower case, words joined by `_` | `my:focus` |
| The namespace is yours: your mod's id or your project's. Never `es:` for a new id: ES may add the same name later | `mymod:rage`, not `es:rage` |
| A pool and its ceiling, paired as the standard pairs them: `max_` before the name, and the value's **Max Attribute** set to it | `my:max_focus`, `my:focus` |
| Regeneration as the standard does it: a rate a second and a delay in seconds | `my:focus_regen`, `my:focus_regen_delay` |
| A multiplier says so in its name, and 1 means unchanged | `my:cast_speed_scale` |
| Use the standard's id when the meaning is the same | Stamina is `es:stamina`, not `my:stamina` |
| Declare an `es:` id in your own set only to give it other starting numbers, and then put your set above ES's in the list, or take ES's set off | A copy of `es:poise` with **Base** 200 |

To make one: an **Attribute Set** asset with your rows ([The Attribute Set Editor](#the-attribute-set-editor)), added to the body's **Attribute Sets**. Every attribute field offers it from then on.

A pool of your own works as the standard's do once it has the same three effects. Copy the stamina ones and point them at yours:

| Copy of | Change |
| --- | --- |
| `es:stamina_cost` | Its modifier's **Attribute**: `my:focus`. Its additional effect: your copy of the pause |
| `es:stamina_regen_pause` | Its **Duration Magnitude** reads `my:focus_regen_delay`; the tag it grants is one of yours, named as [Gameplay Tags](./tags.md) says |
| `es:stamina_regen` | Its modifier's **Attribute**: `my:focus`, and its magnitude reads `my:focus_regen`; it sleeps while the body holds your pause tag |

<!-- check: verify in the editor that copies of es:stamina_cost, es:stamina_regen_pause and es:stamina_regen show these rows (modifier Attribute, Attribute Based magnitude on the target's rate, Duration Magnitude reading the delay, Grant Tags to Target Actor, Require Tags to Apply/Continue This Effect, Apply Additional Effects) and that the copies regenerate my:focus -->

A cost of your own can also be made from scratch: an **Instant** effect, a modifier on `my:focus`, **Operation** **Add (Base)**, **Magnitude From** **Parameter** `data.cost` with **Coefficient** −1 ([Parameter](./effects/modifiers.md#parameter)); the rest of it is on [Another Resource](./built-ins/recommended-usage.md#another-resource).

## The Attribute Set Editor

<figure><img src="/assets/entitystudio/gameplay/attribute-set-editor.webp" alt="my_stamina open in its tab, saved: the Attributes list with four rows, es:max_stamina Base 30 Min 1, es:stamina Base 30 Min 0 Max Attribute es:max_stamina, es:stamina_regen Base 6 Min 0, es:stamina_regen_delay Base 1 Min 0, each with its Level Curve folded under Base"><figcaption><code>my_stamina</code>, from the example at the end of this page: four rows, each unfolded, <b>Level Curve</b> folded under <b>Base</b>. The note in the <b>Max Attribute</b> field, <code>starts at 20.0</code>, is the built-in <code>es:stamina</code> set's value for <code>es:max_stamina</code>, not this set's 30.</figcaption></figure>

**Resources** → **Gameplay Abilities** → **Attribute Set**. Make one as any asset (**Add a New Resource** in your folder, **Rename**, double-click), or start from a built-in: ES's sets are in the read-only **registered** folder; open one and **Create Editable Copy**, or right-click it → **Copy** (see [Starting From a Built-in](./built-ins/index.md#starting-from-a-built-in)). The asset's id is its file name. The tab has **Save** and a status, as an Input Action's does, see [Making One](../movement/input/input-actions.md#making-one).

The set is one list, **Attributes**, one row per attribute:

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Id** | Empty | How everything names the attribute, `es:health` style: a namespace, a colon, a name. Saved in lower case | An id is global: see [Your Own Attributes](#your-own-attributes) |
| **Base** | 0 | What a new body starts at. Unfold its **Level Curve** to scale it by the body's level: the base times the curve's value at the **Attribute Level** | A curve with no keys does not scale |
| **Min** | Blank: no floor | The lowest the base and the current value may go | Free text: a typo reads as blank, no floor |
| **Max** | Blank: no ceiling | The highest they may go | Leave it blank for no ceiling, not a very large number. Free text, as **Min** |
| **Max Attribute** | None | A ceiling that is another attribute: `es:stamina` never above `es:max_stamina`. When that one comes down, this one comes down with it, base and all; when it goes up, this one stays | |
| **Initial Only** | Off | On: the level curve sets it only as the body starts, not again when the body gains a level later (health that a level-up does not refill) | Only means something with a level curve |
| **Meta** | Off | A working value that exists only inside one effect's application, as `es:damage` and `es:healing` are ([Meta Values](#meta-values)). Never sent, never saved; it is emptied after each use | Ticking it turns **Replicate** off. A lasting effect that holds a modifier on a meta attribute (without a period) does nothing |
| **Replicate** | On | Players' games are sent it, the owner's included. Off: only the server has the real value, and each game works it out from the starting value and the effects it knows of | Health needs it; a number only the server reads does not |
| **Owner Only** | Off | With **Replicate** on: only the owning player's game is sent it, the others work it out. For a number only that player's screen shows: mana, ammunition | Turned off whenever **Replicate** is |

The checkboxes **Meta**, **Replicate** and **Owner Only** turn each other off when saved, as the table says, but go on showing what you ticked until the asset is opened again.

| Picking an attribute | |
| --- | --- |
| Any attribute field | A search box: type part of a name, and every attribute the project has is offered, with the set that declares it and its starting value. An id nothing declares yet is kept as typed, so an effect can be written before its set |
| Dragging a set | An attribute set dragged from Resources onto any attribute field fills it in. A set with several attributes asks which, with a menu |

## Giving Sets to a Body

Two rows of the **Ability System**:

| Row | Default | What it does |
| --- | --- | --- |
| **Attribute Sets** | `es:vitals`, `es:combat`, `es:vanilla` | The sets the body is given as it loads, in this order. **+** adds one; drag a row to reorder |
| **Attribute Level** | 1 (1 to 10000) | The level the attributes start at: every **Level Curve** is read here. The node **Init Attribute Set Defaults** sets them again at another level, a level gained |

A set the body cannot find is skipped, and the log says so once.

::: warning The set higher in the list wins
Two sets declaring the same id: the body takes the one higher in the list, its base and its bounds; when the two declare it differently, the log says which set decided. Copy `es:vitals` to `my_vitals`, change its numbers and add it below `es:vitals`, and nothing changes: drag it above `es:vitals`, or remove `es:vitals`. A set whose ids no other set declares, such as a copy of `es:stamina`, can go anywhere.
:::

## Linked to Minecraft

Some attributes drive Minecraft's own, on a living body:

| ES attribute | Minecraft's | What reaches Minecraft |
| --- | --- | --- |
| `es:max_health` | Max Health | Its base is Minecraft's base, kept in step both ways; effects add on top of it. See [Health](./vanilla-health-and-damage.md#health) |
| `es:health` | Health | The same number, read back every tick |
| `es:move_speed` | Movement Speed | The current value, as a multiplier on Minecraft's. It also scales **Character Movement**'s speeds |
| `es:jump_height_scale` | Jump Strength | Jumps this many times as high. It also scales **Character Movement**'s jump |
| `es:armor` | Armor | The whole number, both ways: what the body wears and its kind's own come into `es:armor`, and the set's **Base** and what effects add or take go out to Minecraft |
| `es:armor_toughness` | Armor Toughness | The same |
| `es:attack_power` | Attack Damage | What effects add to it: current minus base |
| `es:knockback_resistance` | Knockback Resistance | The same |
| `es:attack_speed` | Attack Speed | The same |

Armour and toughness are one number on each side: the armour bar shows `es:armor`, a set's `es:armor` base of 10 included, and an effect taking 4 armour off a player in iron takes it off what they wear. For the last three only what effects add is pushed, as a modifier of its own on Minecraft's attribute: a sword, potions and other mods go on counting on top, and a set's own **Base** stays ES's alone. A set's `es:knockback_resistance` base of 1 does not stop a push. Minecraft caps its own side as usual: armour at 30, toughness at 20, knockback resistance at 1, max health at 1024.

The other way round, on a body with an Ability System, Minecraft's numbers do not come back into those three: a sword's damage is not in `es:attack_power`. On a body without one (a zombie your effect hits), ES reads its armour, toughness, attack damage, knockback resistance and health from Minecraft, and the lasting effects you put on it change Minecraft's own attributes (armour, toughness, attack damage, knockback resistance, speed, jump, max health, attack speed) while they last, see [Which Bodies Can Be Hurt](./vanilla-health-and-damage.md#which-bodies-can-be-hurt).

## Two Sides

| | |
| --- | --- |
| The server | Holds the real values |
| A replicated attribute | Every game that sees the body is sent its base and current value. A game that is also sent the effect list (all of them under **Replication Mode** **Full**, the owner's under **Mixed**) works the current value out from its effects; the others show what they were sent |
| Not replicated (**Replicate** off, the `es:vanilla_*` dials but `es:vanilla_hurt_sound`) | Each game works it out from the starting value and the effects it knows of |
| Meta | Never sent |
| In a predicted ability | The player's game may put an effect on its own body early; the attributes it changes move at once, and move back if the server refuses |
| Saved | Never: a reload starts the body from its sets' numbers. See [Not Saved](./vanilla-health-and-damage.md#not-saved) |

## In Scripts

| Node | Folder | Pins | What it does |
| --- | --- | --- | --- |
| **Get Float Attribute** | **Attributes** | **Attribute** | The current value. 0 for an attribute the body has not got. A player's game reads what it was sent |
| **Get Float Attribute Base** | **Attributes** | **Attribute** | The base |
| **Init Attribute Set Defaults** | **Attributes** | **Level**, **Initial Init** | Sets every base that has a level curve to its value at **Level**: a level gained. **Initial Init** also sets the **Initial Only** ones, as a body starting over. Server only |
| **Wait For Attribute Changed** | **Ability Async**, any script | **Target Actor** (self), **Attribute**, **Only Trigger Once** | Fires each time the current value changes, with **Attribute**, **New Value** and **Old Value**. A HUD bar listens with this |

There is no node that sets an attribute: an effect changes it, so the change can be predicted, stacked, removed and shown. To set a value outright, apply an effect with an **Override** modifier. Inside an ability, the tasks **Wait For Attribute Change** and its variants wait on a value, see [Ability Tasks](./abilities/tasks.md#attributes). Showing attributes on a HUD is in the UI chapter. From the chat, `/es attr @s` lists every attribute of a body, with its base where it differs.

## Example: Ten More Hearts

`my_character` gets a second row of hearts while an effect is on.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/more-hearts.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/more-hearts.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>In survival with <b>F3 + E</b> on: <code>my_more_hearts</code> applied, a second row of empty hearts and <code>es:max_health  40  (base 20)</code> with <code>add_base 20  ← my_more_hearts</code> under it; Instant Health fills four of them (28 health); removed, one row again and health cut to 20.</figcaption>
</figure>

1. A new Gameplay Effect, `my_more_hearts`: **Duration** **Infinite**; **Modifiers** → **+**: **Attribute** `es:max_health`, **Operation** **Add (Base)**, **Magnitude** 20. **Save**.
2. In your world:

```mcfunction
/es effect apply @s my_more_hearts
```

3. A second row of hearts appears, empty: the effect raised the most you can have, not what you have, and they fill as you heal. **F3 + E**: `es:max_health  40  (base 20)`, and under it `add_base 20  ← my_more_hearts`.
4. Take it off:

```mcfunction
/es effect remove @s my_more_hearts
```

Back to one row; health above 20 is cut to 20.

| Why | |
| --- | --- |
| An effect, not a set with a higher `es:max_health` | The hearts come and go with the effect. A new **Base** in a set is for good, and reaches a body that has already started only when its Ability System loads again, see [Health](./vanilla-health-and-damage.md#health) |
| **Infinite** | Held until removed, then taken back exactly. An **Instant** one would raise the base for good |
| **Add (Base)** 20 | Adds 20 on the current value while it lasts; the base stays 20 |
| `es:max_health`, the standard id | Minecraft's hearts, the boss bar and the health bar all follow it |

## Example: Stamina of Your Own

`my_character` gets the standard stamina, with a larger pool and faster regeneration.

1. **Resources** → **Gameplay Abilities** → **Attribute Set** → **registered**: double-click `es:stamina`. It opens read-only.
2. **Create Editable Copy**: in the dialog, set **Copy to** to your folder and **Name** to `my_stamina`, and confirm. Close the read-only tab, and double-click `my_stamina` in your folder.
3. Change three **Base** rows, then **Save**:

| **Id** | **Base** |
| --- | --- |
| `es:max_stamina` | 30 |
| `es:stamina` | 30 |
| `es:stamina_regen` | 6 |
| `es:stamina_regen_delay` | 1 (as it is) |

4. On `my_character`'s root: **Ability System** → **Attribute Sets** → **+** → `my_stamina`. **File → Save**, then `/es reload` in your world.

**F3 + E** lists four more attributes: `es:max_stamina  30`, `es:stamina  30`, `es:stamina_regen  6`, `es:stamina_regen_delay  1`.

<!-- check: verify in the editor that Create Editable Copy on the registered es:stamina set shows the Copy Resource To dialog (Copy to, Name) and puts the copy in the folder picked -->

| Why | |
| --- | --- |
| A copy of `es:stamina` | The ids stay the standard's, so the built-in stamina cost and regeneration effects work with it |
| Nothing removed from **Attribute Sets** | `es:stamina` is not given by default: no other set on the body declares these ids |
| It does not refill yet | Stamina comes back only while the regeneration effect is on the body. [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina) puts it on, and makes the swing spend 4 |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A copy of a built-in set with new numbers changes nothing | The built-in is above it in **Attribute Sets**: drag the copy above it, or remove the built-in. The log says which set decided |
| An effect on `es:stamina` does nothing | The body has no set declaring `es:stamina`: add `es:stamina` or your copy. A modifier on an attribute the body has not got is skipped without a word |
| An ability whose **Cost** is `es:stamina_cost` never starts | The body has no `es:stamina` set, so it can never pay: the log says so once, and the failure is `ability.activate_fail.cost` |
| Stamina never comes back | Nothing put `es:stamina_regen` on the body: add it to an ability set's **Effects** |
| The built-in cost or regeneration ignores your stamina | Your attribute is `my:stamina`, not `es:stamina`: use the standard id, or copy the three effects as [Your Own Attributes](#your-own-attributes) shows |
| **Min** or **Max** seems ignored | A typo in the field reads as no bound |
| A value goes over its ceiling | **Max Attribute** is set on the ceiling instead of on the value it bounds |
| Armour counts twice | Your own formula subtracts `es:armor` while the body's `es:vanilla_armor` is still 1: [Armour and `es:armor`](./vanilla-health-and-damage.md#armour-and-es-armor) |
| A set's `es:knockback_resistance` of 1, and the body is still pushed | Only what effects add is pushed to Minecraft ([Linked to Minecraft](#linked-to-minecraft)): give it by an effect, or turn `es:vanilla_knockback` to 0 |
| A new `es:max_health` **Base** does not show on a player yet | It reaches a body that has started when its Ability System loads again |
| A buff to `es:damage` with a duration does nothing | `es:damage` is meta: change it from an instant effect or a periodic tick |
| Another player's game shows a different number | **Replicate** is off for it, or **Owner Only** is on |
| Attributes back to their starting numbers after a reload | They are not saved |

In Java: [Tags, Attributes and Effects in Java](./java/effects.md).
