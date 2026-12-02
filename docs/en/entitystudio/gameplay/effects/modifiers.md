# Modifiers and Magnitudes

A modifier is one line of an effect: which attribute, how it combines, and by how much. The "how much" is a **magnitude**, and it can be a plain number, a number that grows with the effect's level, a number read off one of the two bodies, or a number the applier passes in. This page covers every row of a modifier, the six operations, the four forms of a magnitude, and how an ability or a script hands an effect its numbers.

## A Modifier Row

**Modifiers** → **+** adds a row.

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Attribute** | Empty | Which attribute this line moves. A search box over every attribute the built-in sets and your own **Attribute Set** assets declare. Each result reads `es:health — starts at 20.0`, or `es:damage — meta` for a one-hit scratch number. You can also drag an attribute set asset onto the field; a set with several attributes asks which | Empty: the line does nothing and is dropped on save. An attribute the body was never given is skipped silently (an `es:stamina` line on a body without the `es:stamina` set) |
| **Operation** | **Add (Base)** | How the line combines with every other modifier on the same attribute. See [Operations](#operations) | For the multiplies and the divide, the number is the multiplier: +50% is 1.5, not 0.5 |
| **Magnitude From** | **Scalable Float** | Where the number comes from. Only the rows the chosen form reads are shown under it. See [The Four Forms](#the-four-forms) | Rows typed for another form are kept, not used |
| **Only When** (folded) | Empty | Two tag lists, **Source Has** and **Target Has**: the line counts only while both are met. See [Only When](#only-when) | "All of these" only: no "none of", no query |

Lines apply in list order; drag a row to reorder. An instant effect (or a periodic tick) moves the base one line after another, so there the order changes the result: +5 then ×2 on a base of 10 gives 30, ×2 then +5 gives 25. A lasting effect's lines all go into the one formula below, where order matters only for **Override**.

<figure><img src="/assets/entitystudio/gameplay/magnitude-from.webp" alt="my_damage's modifier row: Attribute es:damage — meta, Operation Add (Base), and the Magnitude From list open on Scalable Float, Attribute Based, Custom Calculation and Parameter"><figcaption><code>my_damage</code>'s modifier: <b>Attribute</b> <code>es:damage — meta</code>, and the <b>Magnitude From</b> list open on the four forms.</figcaption></figure>

## Operations

What a line does depends on whether the effect holds it (a lasting effect without a period) or executes it (an instant effect, or a tick of a periodic one):

| **Operation** | Held by a lasting effect | Executed by an instant effect or a periodic tick | Use it for |
| --- | --- | --- | --- |
| **Add (Base)** | Added before any multiply | Added to the base | Damage, a flat bonus. The ordinary one |
| **Multiply (Additive)** | Multiplies; several of them add their fractions first: 1.5 and 1.5 make ×2.0 | Multiplies the base: 1.5 is ×1.5 | Percentage buffs that should not snowball |
| **Divide (Additive)** | Divides; several add their fractions first: 1.5 and 1.5 divide by 2.0 | Divides the base. 0 makes the line do nothing | Percentage reductions |
| **Override** | The first override on the attribute wins outright; every other modifier is ignored | Sets the base to the number | A switch: `es:vanilla_fall_damage` 0 |
| **Multiply (Compound)** | Multiplies; several multiply each other: 1.5 and 1.5 make ×2.25 | Multiplies the base | Percentages that should stack on each other |
| **Add (Final)** | Added after every multiply, so no percentage scales it | Added to the base | A flat bonus a percentage must not grow |

A lasting attribute's current value is

```
current = ((base + Add (Base)) × Multiply (Additive) ÷ Divide (Additive) × Multiply (Compound)) + Add (Final)
```

unless an **Override** is on it, in which case the first override is the answer. Where the base itself comes from, and how ceilings like `es:max_health` work, is on [Attributes and Attribute Sets](../attributes.md#the-attribute-set-editor).

::: warning The first override wins, not the largest
Two effects overriding the same attribute: the one that went on first is the value until it comes off. Make sure only one effect overrides a given attribute at a time.
:::

::: tip Where a percentage lands
With base 10, one Add (Base) 5 and one Multiply (Additive) 1.5, the current value is (10 + 5) × 1.5 = 22.5. The same 5 as **Add (Final)** gives 10 × 1.5 + 5 = 20.
:::

## The Four Forms

Every magnitude in an effect, not only a modifier's, takes one of these forms: the **Duration Magnitude**, the **Max Duration Magnitude**, a knockback's **Strength**, a knock-up's **Height**, a scoped modifier's number. The **Period**, a **Chance** and a granted ability's **Level** are always the first form.

| **Magnitude From** | The number is | Rows |
| --- | --- | --- |
| **Scalable Float** (default) | A number, scaled by the effect's level when its curve has keys | **Magnitude**, **Level Curve** |
| **Attribute Based** | Read off an attribute of the applier or of the receiver | **Coefficient**, **Coefficient Level Curve**, **Capture Attribute**, **Capture From**, **Capture Value**, **Snapshot**, **Pre Add**, **Pre Add Level Curve**, **Post Add**, **Post Add Level Curve**, **Attribute Curve** |
| **Custom Calculation** | Worked out by code a mod registered in Java | **Custom Calculation** |
| **Parameter** | Passed in by whoever applies the effect, under a `data.*` tag | **Parameter**, **Coefficient**, **Default When Unset**, **Default** |

### Scalable Float

| Row | Default | What it does |
| --- | --- | --- |
| **Magnitude** | 0 (the duration's: 5) | The number |
| **Level Curve** (folded) | No keys | Makes the number scale with the effect's level: the number × the curve's value at that level. No keys: the same number at every level |
| → **Interpolation** | **Linear** | Between two keys: **Step** holds the lower key's value, **Linear** runs straight, **Cubic** follows each key's tangents. Switching to **Cubic** while no key has tangents gives them all automatic ones |
| → **Keys** | Empty | One row per level you set: **Level** (not below 0) and **Multiplier**. Levels below the first key and above the last read those keys. Sorted by level on save; of two rows at the same level only the first is kept |
| → **In Tangent**, **Out Tangent** | 0 | Only with **Cubic**: the slope arriving at and leaving the key, in multiplier per level |

An effect's level is whatever its applier says: the **Level** pin of the script nodes, the **Gameplay Effect Level** pin of an ability's nodes, the optional level of `/es effect apply`. All of them default to 1.

Example: a hit worth 6 at level 1 and 9 at level 3: **Magnitude** 6, **Keys** (1, 1) and (3, 1.5), **Linear**. Level 2 gives 6 × 1.25 = 7.5.

### Attribute Based

```
number = Coefficient × (Pre Add + attribute) + Post Add
```

| Row | Default | What it does |
| --- | --- | --- |
| **Coefficient** | 1 | What the attribute (plus **Pre Add**) is multiplied by |
| **Coefficient Level Curve** (folded) | No keys | The coefficient's curve by level |
| **Capture Attribute** | Empty | Which attribute to read. Empty reads 0 |
| **Capture From** | **Source** | **Source**: whoever applied the effect. **Target**: whoever has it. "Scales with the attacker's power" and "reduced by the victim's armour" are the same row pointed two ways |
| **Capture Value** | **Magnitude** | **Magnitude**: the current value. **Base Value**: ignoring every buff. **Bonus Magnitude**: current minus base, the buffs alone |
| **Snapshot** | Off | Off: a lasting effect reads the attribute again every tick while it is on and follows it. On: read once, the applier as it stood when the effect was made. A thrown spear snapshots its thrower; a poison that weakens when its caster is cured does not |
| **Pre Add** | 0 | Added to the attribute before the coefficient |
| **Pre Add Level Curve** (folded) | No keys | **Pre Add**'s curve by level |
| **Post Add** | 0 | Added after the coefficient |
| **Post Add Level Curve** (folded) | No keys | **Post Add**'s curve by level |
| **Attribute Curve** (folded) | No keys | Optional: the attribute's value is looked up in this curve and the answer used instead, before **Pre Add** and the coefficient. **Keys** are **Attribute Value** → **Reads As**: armour into a reduction with diminishing returns |

Example: a blow worth twice the attacker's attack power: **Attribute** `es:damage`, **Add (Base)**, **Attribute Based**, **Coefficient** 2, **Capture Attribute** `es:attack_power`, **Capture From** **Source**.

### Parameter

The applier fills the number in, under a tag. One damage effect then serves every attack in the game, each passing its own amount.

| Row | Default | What it does |
| --- | --- | --- |
| **Parameter** | Empty | The tag the number arrives under, picked like any tag: `data.damage`, `data.cost`, `data.duration`. Use a [standard name](#the-standard-names) when its meaning fits |
| **Coefficient** | 1 | What the passed number is multiplied by. −1 takes it off: a cost passes a positive `data.cost` and its stamina line uses −1, as `es:stamina_cost` does. Standard parameters are always positive amounts; the effect decides the sign |
| **Default When Unset** | Off | Whether this line has a number of its own for when nothing was passed |
| **Default** | 0 | Shown only with **Default When Unset** on: what it reads unset, before the coefficient. A stun that lasts one second unless the attack says otherwise |
| **Parameter Name** | | Shown only for a number a Java author named by plain name; not editable |

::: warning Nothing passed reads 0
Unset, with **Default When Unset** off, the line reads 0 and the log says so once (`nothing set the magnitude 'data.damage' this effect asked for; using 0`). `/es effect apply` never passes parameters, so an effect that reads one does nothing there unless it has a default.
:::

### Custom Calculation

A dropdown of the calculations mods registered in Java. ES ships one, `es:knockup_flight_time`: how long a body thrown up by `data.knockup` blocks (1.5 when unset) stays in the air, which the built-in `es:knockup` uses as its duration. A name nothing registers reads 0 and is logged once. Writing your own is Java: see [Tags, Attributes and Effects in Java](../java/effects.md#custom-magnitudes).

## Only When

The folded **Only When** group on each row decides whether the line counts at all.

| Row | The line counts only while |
| --- | --- |
| **Source Has** | Whoever applied the effect held every one of these tags as it applied it. Asked of the applier's tags as they were when the effect was made, together with the tags the application itself carries (an ability's own **Asset Tags**, for an effect its ability applied), and not asked again |
| **Target Has** | Whoever has the effect holds every one of these tags, followed as they change: on a lasting effect the line starts counting the moment the last of them arrives and stops as soon as one goes. A periodic effect asks at each tick. "This armour only helps while blocking" is this |

Both empty: always. Tags match by parent: **Target Has** `state.cc` counts while the body holds `state.cc.stunned`.

::: tip Only When or a whole effect that sleeps
**Target Has** switches one line. To switch everything an effect holds (its tags, blocks and granted abilities too) as the tags change, use a **Require Tags to Apply/Continue This Effect** component: see [Effect Components](./components.md#require-tags-to-apply-continue-this-effect).
:::

## Parameters

A parameter is a number an effect reads under a `data.*` tag and the applier fills in. The effect editor's first group, **Parameters It Reads**, lists every one the effect expects, gathered from its modifiers, its durations, its formulas and the effects it hands its numbers on to. `my_damage` with the Damage Formula ([Calculations](./calculations.md#example-the-attack-decides-the-damage)) reads:

| Line | Reads |
| --- | --- |
| Title | `This effect reads:` |
| The tag | `data.damage [Damage]` |
| Where | `calculation Damage Formula` |
| Unset | `unset: the attacker's Attack Power` |

An effect that reads nothing says `This effect reads no parameters - whoever applies it has nothing to pass.`

| Line | Means |
| --- | --- |
| The tag and its short name | Hover it for the tag's description |
| Where | `modifies es:damage`, `duration`, `knockback strength`, `calculation …`, `follow-up effect …` |
| Unset | What it is worth when nobody passes it: `unset: reads as 0, logged once`, `unset: reads as 1.0` (a **Default**), or what a formula falls back on |

### The Standard Names

The name belongs to the effect that reads it: whoever applies the effect fills in what it asks for. ES declares these, and every built-in effect reads one of them:

| Parameter | Means | Read by |
| --- | --- | --- |
| `data.damage` | Damage of one blow, or of one bite of a damage over time | `es:damage` and the Damage Formula (unset: the attacker's attack power); `es:burning`, `es:poison` (unset: 1) |
| `data.healing` | How much to heal | `es:healing` (unset: 0, logged) |
| `data.duration` | How long, in seconds | `es:cooldown`, `es:timed_state`, the crowd controls but `es:knockup`, the defensive states, `es:burning`, `es:poison`, `es:poise_broken` (though ES's own poise break passes none). An ability's or combo move's **Cooldown Seconds** arrives under it |
| `data.cost` | How much a cost takes | `es:stamina_cost`, `es:mana_cost` (unset: 0, logged) |
| `data.knockback` | How hard a shove is, in Minecraft's knockback units (its melee hit is 0.4) | `es:knockback` (unset: 0.4) |
| `data.knockup` | How high a throw is, in blocks | `es:knockup` (unset: 1.5) |
| `data.poise_damage` | How much poise a blow wears | `es:poise_damage` (unset: 10) |

| Rule | |
| --- | --- |
| Reuse a standard name | Your own damage effect reads `data.damage`, your own cost `data.cost`, your own timed state `data.duration`. Then an attack window, a combo move or a script fills it in exactly as it would for a built-in, and swapping one effect for another needs no other change |
| A number of your own | Only when no standard name means it: under your own name, `data.<your mod>.<name>`. The naming rules are on [Gameplay Tags](../tags.md) |
| Positive amounts | A standard parameter is an amount: `data.cost` 10, `data.poise_damage` 30. The effect takes it off with **Coefficient** −1 |
| Give every parameter a default | In your own effects, turn on **Default When Unset** for each parameter that has a sensible value, as the built-ins do. Then `/es effect apply`, and an applier that forgot, still get a working effect |

### Where the numbers come from

| Applier | Where you type the numbers | Page |
| --- | --- | --- |
| An ability's cost | **Cost** and **Additional Costs** in the ability's **Details** | [Costs and Cooldowns](../abilities/costs-and-cooldowns.md#costs) |
| An ability's or combo move's cooldown | **Cooldown Seconds**, handed to the cooldown effect as `data.duration` | [Costs and Cooldowns](../abilities/costs-and-cooldowns.md#cooldowns), [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md) |
| An ability set's always-on effects | **Effects** rows of an **Ability Set** | [Granting and Activation](../abilities/granting-and-activation.md#ability-sets) |
| An attack window | Its **Effects** rows, under **On Hit** | The combat chapter <!-- check: link the combat chapter's attack windows page once it exists --> |
| A combo move | Its **Cost** and **Start Effects** rows, put on the body doing the move as it starts | [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md) |
| A script | **Set Effect Parameter** on a spec | [Applying Effects in Scripts](./applying.md#making-a-spec-first) |
| `/es effect apply` | Nowhere: it passes none | [Debugging the Gameplay Framework](../debugging.md#granting-starting-applying) |

| Rule | |
| --- | --- |
| Each effect its own numbers | A row's **Parameters** go to that row's effect only. One blow that deals damage and poisons gives `es:damage` `data.damage` 6 and `es:poison` `data.damage` 1: neither sees the other's number |
| **Hit Parameters** are not effect parameters | An attack window's **Hit Parameters** are numbers the hit carries for scripts answering it (**Get Hit Parameter**: "this blow launches its victim 8 blocks"). No effect reads them; an effect's numbers go in its own row |
| Follow-up effects | An effect that hands its numbers on (**Apply Additional Effects** with **Copy Data From Original Spec**, its **On Complete** lists, overflow effects) lists what those read in its own **Parameters It Reads**, marked `follow-up effect …` |

Every row that names an effect to apply (the cost, ability set, attack window and combo move rows above) is the same shape:

| Part | What it does |
| --- | --- |
| The effect picker | Which effect |
| The readout | What that effect reads, as above. A number it needs that is not in the list below shows **Not filled in - reads as 0** and a **Fill In** button |
| **Fill In** | Adds a row for that tag with the value 0. Type the number |
| **Parameters** | **Tag** / **Value** rows: the numbers handed to this effect, and to this effect only |
| Unread warning | A number under a tag the effect never reads shows `data.x - this effect does not read it`: it does nothing |

## Recipes

| You want | **Duration** | Modifier |
| --- | --- | --- |
| Ten seconds of +10 armour | **Has Duration**, **Magnitude** 10 | `es:armor` **Add (Base)** 10. Minecraft's armour bar shows five more icons while it lasts |
| Run 30% faster for five seconds | **Has Duration**, **Magnitude** 5 | `es:move_speed` **Multiply (Compound)** 1.3 |
| A hit that scales with the attacker's attack power | **Instant** | `es:damage` **Add (Base)**, **Attribute Based**, **Coefficient** 2, **Capture Attribute** `es:attack_power`, **Capture From** **Source** |
| A hit whose size the caller decides | **Instant** | `es:damage` **Add (Base)**, **Parameter** `data.damage`. Or use the built-in `es:damage`, which reads `data.damage` and falls back on the attacker's attack power when nothing is passed |
| Heal 4 | **Instant** | `es:healing` **Add (Base)** 4. Or the built-in `es:healing` given `data.healing` 4 |
| 30% slower for three seconds | **Has Duration**, **Magnitude** 3 | `es:move_speed` **Multiply (Compound)** 0.7, with the asset tag `effect.debuff` so a cleanse removes it. There is no built-in slow yet |
| Switch off fall damage while it holds | **Infinite** | `es:vanilla_fall_damage` **Override** 0 (`my_no_fall`) |

`es:damage` and `es:healing` are meta attributes: a number set for one hit and turned at once into a real hurt or heal on the body. The hurt then goes the way every hit goes: the body's armour, Resistance and Protection reduce it, and its `es:damage_taken` scales it. An `es:damage` of 6 on a zombie takes 5.904 off, through the zombie's 2 armour. See [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route).

::: warning A meta attribute needs an instant effect or a period
A lasting effect without a period holds its lines on the current value and never executes them, so an `es:damage` line there deals nothing. The editor says so under the line, in red: `Changes nothing: a meta attribute`. Put damage on an **Instant** effect, or give the lasting one a **Period**.
:::

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The line changes nothing | The body has no such attribute (its set is not in **Attribute Sets**); or **Only When** is not met; or it is a meta attribute on a lasting effect without a period |
| Two +50% buffs give ×2.0, not ×2.25 | Two **Multiply (Additive)** lines add their fractions. Use **Multiply (Compound)** to compound |
| A 50% buff halves the value | **Multiply** 0.5 is ×0.5. +50% is 1.5 |
| A damage effect hits for 0 | It reads a parameter nobody passed. Check **Parameters It Reads** and the applier's **Parameters**, or turn on **Default When Unset** |
| An attribute stays where another effect left it | An earlier **Override** is still on the body |
| A buff that reads the applier's stat drifts as the applier changes | **Snapshot** is off. Turn it on to freeze the value when the effect is made |

In Java: [Tags, Attributes and Effects in Java](../java/effects.md#modifiers-and-magnitudes).
