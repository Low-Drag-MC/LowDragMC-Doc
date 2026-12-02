# Calculations

A modifier moves one attribute by one number. Damage needs more: the attacker's strength, or the number the attack passes, a bonus for a heavy blow, nothing at all when the formula decides the blow missed. That is a calculation, run from an effect's **Executions** group. The target's armour is not the formula's business: it reduces the formula's answer afterwards, as it reduces every hit. This page covers the **Executions** row, the four built-in formulas, formulas of your own drawn as a graph, and letting `my_attack` decide what `my_damage` is worth.

## When a Calculation Runs

| | |
| --- | --- |
| On which effects | Ones that execute: an **Instant** effect as it lands, a periodic effect at each tick. A lasting effect without a period never runs its **Executions** |
| In what order | The effect's **Modifiers** first, then each **Executions** row in list order. A formula sees what the modifiers just did |
| Where | On the server only. A predicted effect does not run its formulas; the server's application does |
| What it does | Reads numbers off the two bodies, the effect and its parameters, and answers with changes to attributes, nearly always `es:damage`. It changes nothing itself: the answer goes through the same path a modifier's does |
| Stacks | Its answer is multiplied by the effect's stack count, unless the formula says it handled the count itself |

## The Executions Row

**Executions** (folded) → **+**.

<figure><img src="/assets/entitystudio/gameplay/executions-row.webp" alt="my_damage with its Executions group unfolded: one row, Calculation Damage Formula (es:damage_execution) — built in, Passed-In Tags empty, Scoped Modifiers and Conditional Effects folded"><figcaption><code>my_damage</code> as <a href="#example-the-attack-decides-the-damage">Example: The Attack Decides the Damage</a> leaves it: one <b>Executions</b> row on the <b>Damage Formula</b>.</figcaption></figure>

| Row | Default | What it does |
| --- | --- | --- |
| **Calculation** | Empty | Which formula. A search box over the formulas' ids, listing the built-in ones (`Damage Formula (es:damage_execution)  — built in`) and then every **Calculation** asset (marked `— calculation asset`). Empty (`<none>`): the row only applies its **Conditional Effects**, always |
| **Passed-In Tags** | Empty | Tags this row hands its formula. One effect can run one formula twice with different flavours. A drawn formula sees them only with **Receives Execution Tags** on in its Details |
| **Scoped Modifiers** (folded) | Empty | Adjustments that exist only while this formula runs. See [Scoped Modifiers](#scoped-modifiers) |
| **Conditional Effects** (folded) | Empty | Effects applied when the formula says the hit landed. See [Conditional Effects](#conditional-effects) |

A formula name nothing answers to (a calculation not in the library, a mod not installed) does nothing: the log says so once, and the row's conditional effects are skipped too.

## The Built-in Formulas

| Name | Id | Works out | Writes |
| --- | --- | --- | --- |
| **Damage Formula** | `es:damage_execution` | `max(0, raw × multiplier)`. Raw is the parameter `data.damage`, or when unset the attacker's `es:attack_power` as it was when the effect was made. Multiplier is the scoped value `multiplier`, 1 when unset. No armour: the target's armour reduces the result afterwards. 0 turns the row's conditional effects off | `es:damage` |
| **Vanilla Armour Formula** | `es:vanilla_armor_execution` | Minecraft's own armour curve, from `data.damage` (or the attacker's attack power) × `multiplier`, the target's `es:armor` and `es:armor_toughness`. Heavy armour always keeps a fifth of its value, as in Minecraft. Only for a target whose `es:vanilla_armor` is 0: on any other, the armour counts twice | `es:damage` |
| **Vanilla Damage Pass-Through** | `es:incoming_damage_execution` | `data.damage` (0 when unset) × `multiplier`, no armour. What the body's **Incoming Damage Effect** does when that row is empty | `es:damage` |
| **Vanilla Healing Pass-Through** | `es:incoming_healing_execution` | `data.healing` (0 when unset), unchanged | `es:healing` |

They are in the **Calculation** page's **registered** folder; double-click one for its description. A **Calculation** asset of your own with the same name does not replace a built-in. The two pass-throughs are what [Vanilla Health and Damage](../vanilla-health-and-damage.md) runs every hit, and Minecraft's heals, through when those rows are empty; the built-in effect `es:damage` is an instant effect running the Damage Formula ([Built-in Effects and Formulas](../built-ins/effects.md)).

::: warning The Damage Formula with no data.damage
Unset, raw is the attacker's `es:attack_power`, which is 1 on a body with the default sets: through a zombie's own 2 armour, 0.94. Pass `data.damage`, or raise the attacker's attack power.
:::

The formula's answer is the hit before the target's defences. On every body, with an Ability System or without, armour, Resistance and Protection then reduce it and `es:damage_taken` scales it, once, as for any other hit: see [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route). A formula of your own that subtracts armour as well counts it twice, unless the target's `es:vanilla_armor` is 0: see [Armour and `es:armor`](../vanilla-health-and-damage.md#armour-and-es-armor).

### Which Damage to Use

| You want | Use |
| --- | --- |
| An ordinary blow: an amount, which armour then reduces | The built-in effect `es:damage` with `data.damage`. No effect or formula of your own: this is the standard damage |
| The same, plus a scoped modifier or conditional effects of your own | Your own **Instant** effect with an **Executions** row on the **Damage Formula**, reading `data.damage` (as `my_damage` below) |
| Armour taken off by a rule of your own (a flat "damage − armour", Minecraft's curve as a formula) | Your own effect on a formula that reads `es:armor`, the target's whole armour, or on the **Vanilla Armour Formula**; and `es:vanilla_armor` 0 on the bodies it hits |
| Damage armour does not touch (bites, true damage) | An effect with a **Damage Type** component naming a damage type that skips armour (`minecraft:magic`, `es:poison`), as `es:burning` and `es:poison` do. A formula alone does not skip armour |

Whichever you choose, give the effect the asset tag `effect.damage`, and a damage type under it if it has one (`effect.damage.fire`, `effect.damage.magic`…), so immunities and reductions can find it: see [Tags This Effect Has (Asset Tags)](./components.md#tags-this-effect-has-asset-tags).

## Scoped Modifiers

A scoped modifier changes a number for this one run of the formula. The body's real attribute never moves and nothing listening to it hears. Each row has two shapes in one; the **Is Temporary** switch says which rows count.

| Row | Default | Shape | What it does |
| --- | --- | --- | --- |
| **Is Temporary** | Off | | On: a named number the formula reads back. Off: an adjustment to an attribute the formula captures |
| **Name** | Empty | Temporary | What the formula calls the number. A search over the names the formula declares; each result says `— the formula reads this` or `— the formula does NOT read this` |
| **Attribute** | Empty | Attribute | Which captured attribute. A formula's **Not Adjustable By Effects** are left out of the list |
| **Side** | **Source** | Attribute | **Source**: the applier's. **Target**: the receiver's |
| **Capture Value** | **Magnitude** | Attribute | Which reading it adjusts. It must match how the formula reads it: a formula reading current armour is not changed by a modifier over base armour |
| **Snapshot** | Off | Attribute | Whether the applier's attribute is read as it was when the effect was made |
| **Operator** | **Add (Base)** | Both | How the adjustment combines, the [six operations](./modifiers.md#operations) |
| **Magnitude From** | **Scalable Float** | Both | How much, any of the [four forms](./modifiers.md#the-four-forms) |

| You want | Rows |
| --- | --- |
| This hit 5 stronger, when no `data.damage` is passed | **Attribute** `es:attack_power`, **Side** **Source**, **Capture Value** **Magnitude**, **Operator** **Add (Base)**, **Magnitude** 5 |
| A heavy hit worth double | **Is Temporary** on, **Name** `multiplier`, **Operator** **Override**, **Magnitude** 2 |
| A crit multiplier the attack decides | As above with **Magnitude From** **Parameter** `data.crit` |

A temporary number nobody set starts at its operator's neutral value: 1 for the multiplies and the divide, 0 for the rest. So **Override** 2, or **Multiply (Compound)** 2, both give 2.

The **Name** list offers what the formula declares: a **Calculation** asset in its **Temporary Names**, a built-in formula by itself. The Damage Formula, the Vanilla Armour Formula and the Vanilla Damage Pass-Through all declare `multiplier`, so on their rows it shows `— the formula reads this`.

A scoped modifier on the target's `es:armor` changes nothing under the Damage Formula, which reads no armour. It counts only on a formula that captures armour, such as the Vanilla Armour Formula.

## Conditional Effects

| Row | Default | What it does |
| --- | --- | --- |
| **Effect** | Empty | An effect applied to the same body after the formula, when the formula says the hit landed |
| **Required Source Tags** | Empty | Applied only when the applier holds these tags. Empty: always |

"And set them on fire" belongs here rather than in **Apply Additional Effects**: a hit the formula says did nothing (the Damage Formula's 0, a dodge your own formula decides) does not set anyone on fire. Armour that later stops the hit is not asked: the conditional effects still follow. A row with no **Calculation** applies its conditional effects every time. The effects are looked up in the library of whoever applied this one, so they exist when the target is a vanilla mob.

## Your Own Calculation

A **Calculation** asset is a formula drawn as a graph.

1. **Resources** → **Gameplay Abilities** → **Calculation** → **Add a New Resource**, and name it.
2. Double-click it. It opens in two panes: the graph on the left, already holding **Event Calculate**, and **Details** on the right.
3. Draw the formula from **Event Calculate**. **Save** in the graph's header saves both panes; the tab title shows `*` while there is something to save.
4. In an effect's **Executions** row, pick it as the **Calculation**.

<figure><img src="/assets/entitystudio/gameplay/calculation-editor.webp" alt="A new Calculation asset, my_pierce, open in its tab: the Calculation Graph pane with Event Calculate (Next, Level, Stacks) on the left; the Details pane on the right with the Attributes group (Relevant Attributes To Capture, Requires Passed In Tags) and the Scoped Modifiers group (Invalid Scoped Modifier Attributes, Valid Transient Aggregator Identifiers)"><figcaption>A new <b>Calculation</b>, named <code>my_pierce</code> for the example below: <b>Event Calculate</b> already in the graph, and the two groups of <b>Details</b>. The rows in this picture carry their older names; the table below gives the names the editor shows now.</figcaption></figure>

### Event Calculate

Where the formula begins. Its outputs are **Level**, the effect's level, and **Stacks**, how many stacks it has.

::: warning It runs to completion, now
The effect is part-way through landing and reads the answer as soon as the graph returns. A **Delay**, an apply node, a montage node: each can be placed in the graph and none does anything. Without an **Event Calculate** the formula answers nothing and the log says so.
:::

### The Calculation Nodes

In the **Calculation** folder of **Add Node**. The rest of the script library (math, branches, variables) is there too.

| Node | Pins | What it does |
| --- | --- | --- |
| **Capture Attribute** | **Attribute**, **Side** (**Target**), **Calculation** (**Magnitude**), **Snapshot** (on) | One number off one of the two bodies, this run's scoped modifiers folded in. **Calculation**: **Magnitude** current, **Base Value**, **Bonus Magnitude** (the buffs alone). **Snapshot** matters only for the source: as it was when the effect was made |
| **Get Parameter** | **Data Tag**, **Default If Not Found** | A number the applier passed under a tag, or the default. No log when unset |
| **Get Scoped Value** | **Name**, **Fallback** | A transient the effect's row set, or the fallback |
| **Has Scoped Value** | **Name** | Whether the row set that transient at all |
| **Has Captured Tag** | **Side** (**Target**), **Tag** | Whether the attacker (**Source**), the receiver (**Target**) or the row's **Passed-In Tags** (**Passed In**) hold a tag |
| **Get Effect Context** | | Where the effect came from: who applied it, the ability, the hit. Read it with the **Effect Context …** nodes of the **Effects** folder (**Effect Context Get Hit Result**…): a head shot is a branch on the hit |
| **Add Output Modifier** | **Attribute**, **Op** (**Add (Base)**), **Magnitude** | The answer: a change to one attribute's base, almost always `es:damage`. Called several times, the amounts add up |
| **Set Trigger Conditional Effects** | **Should Trigger** (on) | Off: the row's **Conditional Effects** do not follow. Use it for a hit your formula decides did nothing: a dodge, a block of its own |
| **Mark Stack Count Handled Manually** | | The engine will not multiply the answer by **Stacks**: for a formula that uses the count in its own way |
| **Mark Gameplay Cues Handled Manually** | | The effect's cues are not played for this run |

### Details

| Row | Default | What it does |
| --- | --- | --- |
| **Attributes** → **Attributes It Reads** | Empty | The attributes, and whose, the formula may read. Each **Capture** row has **Capture Attribute** and **Capture From** (new rows start at `es:armor`, **Target**). How one is read (current, base or bonus, snapshot or live) is set on the **Capture Attribute** node that reads it |
| **Attributes** → **Receives Execution Tags** | Off | Whether the **Passed-In Tags** of an effect's row reach this formula. Off: **Has Captured Tag** with **Passed In** is always false |
| **Scoped Modifiers** → **Not Adjustable By Effects** | Empty | Attributes an effect may not scope-modify on a row naming this formula, one **Capture Attribute** per row, whichever side. Only the editor reads it: they are left out of the **Attribute** list |
| **Scoped Modifiers** → **Temporary Names** | Empty | The temporary names this formula reads, offered in the **Name** list of an effect's scoped modifiers |

::: warning An empty list allows everything
With **Attributes It Reads** empty, the formula may read any attribute. Add one row and only the listed attributes (by attribute and side) can be read; anything else reads 0 and the log says so.
:::

### Example: a Formula of Your Own

`my_pierce`: damage worth exactly what the attack passes, with no fallback on attack power and no multiplier.

| Node | Settings / wired to |
| --- | --- |
| **Event Calculate** | → **Add Output Modifier** |
| **Get Parameter** | **Data Tag** `data.damage`, **Default If Not Found** 0 |
| **Add Output Modifier** | **Attribute** `es:damage`, **Op** **Add (Base)**, **Magnitude** ← **Get Parameter** |

Pick `my_pierce` as the **Calculation** of an effect's row instead of the Damage Formula, and the effect deals `data.damage`. Its **Parameters It Reads** lists `data.damage`, read by `calculation my_pierce`. Armour still reduces it, as it reduces every hit. To make it pierce, give the same effect **Components** → **+** → **Kind** **Damage Type**, **Damage Type** `minecraft:magic`, a damage type armour does not reduce: `data.damage` 6 then takes 6 off a zombie. <!-- check: verify in game: an effect running my_pierce with data.damage 6 and Damage Type minecraft:magic takes 6 off a zombie -->

## Example: The Attack Decides the Damage

`my_damage` is worth 6 whatever hits with it. Make it go through the Damage Formula, so the attack passes the number: one effect then serves a light blow and a heavy one.

1. Open `my_damage`. Remove its **Modifiers** row (the `es:damage` line): the formula writes the damage now.
2. **Executions** → **+** → **Calculation**: type `damage` and pick **Damage Formula**. While it is open, **Components** → **+** → **Kind** **Tags This Effect Has (Asset Tags)**, **Tags** `effect.damage`, the standard mark of a damage effect. **Save**. **Parameters It Reads** now lists `data.damage`, unset: the attacker's Attack Power.
3. Open `my_attack`. Where the graph applies `my_damage`, put a spec in between, so the attack can pass its damage:

| Node | Settings / wired to |
| --- | --- |
| **Make Outgoing Gameplay Effect Spec** (**Ability** folder) | **Effect** `my_damage` |
| **Set Effect Parameter** (**Effects** folder) | **Spec** ← the spec; **Data Tag** `data.damage`; **Magnitude** 6. Its execution input takes the wire that went into the old apply node |
| **Apply Gameplay Effect Spec To Target** (**Ability** folder) | **Effect Spec Handle** ← **Set Effect Parameter**'s output; **Target Data** ← the same target data as before. Its execution output goes on to whatever followed the old apply node |

4. Delete the old **Apply Gameplay Effect To Target** for `my_damage`, and **Save**.

A zombie still loses 5.904 a slash: the attack's 6, through the zombie's own 2 armour. It dies on the fourth (left without `my_poison`, which adds its bites). The number now comes from the attack: pass 12 from a heavy blow and the same effect deals 11.808.

| Why | |
| --- | --- |
| The formula instead of a modifier | The formula reads the number the attack passes, falls back on the attacker's attack power, and takes the `multiplier` a scoped modifier sets; a modifier's number is fixed in the effect |
| `data.damage` from the ability | Without it the formula falls back on attack power 1: 0.94 on a zombie |
| A spec, then **Set Effect Parameter** | The plain apply node passes no parameters. The spec carries the number to the effect |
| The **Ability** folder's spec nodes | They take the target data and reach a zombie, and **Make Outgoing Gameplay Effect Spec** runs the ability's **Edit Spec Values** and carries its tags. See [Applying Effects in Scripts](./applying.md) |
| No change for the knockback or the poison | **Knock Back Target** stays on `my_damage`; `my_poison` keeps its own apply node |
| `my_damage`, not the built-in `es:damage` | `es:damage` is the same formula reading the same `data.damage`: picking it in **Make Outgoing Gameplay Effect Spec** deals the same 5.904. `my_damage` is kept here because it also carries the push. With only built-ins, the push is `es:knockback` applied beside it, see [Using the Standard](../built-ins/recommended-usage.md#damage-and-healing) |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The hit deals almost nothing | No `data.damage` passed: attack power 1, 0.94 through a zombie's armour |
| The hit deals 0 | A drawn formula with no **Event Calculate**; or it reads an attribute not in its non-empty **Attributes It Reads** |
| The hit deals less than the formula's answer | Armour, Resistance and Protection reduce every hit, and `es:damage_taken` scales it: [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route) |
| Armour counts twice | Your formula subtracts `es:armor` and the target's `es:vanilla_armor` is not 0 |
| The formula never runs | The effect is lasting with no period; or the **Calculation** name matches nothing (logged once) |
| A hit's "and also" effects fire on a hit your formula says missed | The formula never calls **Set Trigger Conditional Effects** off. The Damage Formula does this for you at 0 |
| Damage triples with three stacks when it should not | The engine multiplies a formula's answer by the stack count. Call **Mark Stack Count Handled Manually** |
| A **Delay** in the formula does nothing | A formula cannot wait |
| Passed-In Tags are never seen | **Receives Execution Tags** is off in the formula's **Details** |

In Java: a formula registered with `Executions.register`; see [Tags, Attributes and Effects in Java](../java/effects.md#formulas).
