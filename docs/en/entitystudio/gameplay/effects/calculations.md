# Calculations

A modifier moves one attribute by one number. Damage needs more: the attacker's strength against the victim's armour, a bonus for a heavy blow, nothing at all when the armour soaks the whole hit. That is a calculation, run from an effect's **Executions** group. This page covers the **Executions** row, the four built-in formulas, formulas of your own drawn as a graph, and making `my_damage` count armour.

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

<figure><img src="/assets/entitystudio/gameplay/executions-row.webp" alt="my_damage with its Executions group unfolded: one row, Calculation Damage Formula (es:damage_execution) — built in, Passed-In Tags empty, Scoped Modifiers and Conditional Effects folded"><figcaption><code>my_damage</code> as <a href="#example-armour-counts">Example: Armour Counts</a> leaves it: one <b>Executions</b> row on the <b>Damage Formula</b>.</figcaption></figure>

| Row | Default | What it does |
| --- | --- | --- |
| **Calculation** | Empty | Which formula. A search box over the formulas' ids, listing the built-in ones (`Damage Formula (es:damage_execution)  — built in`) and then every **Calculation** asset (marked `— calculation asset`). Empty (`<none>`): the row only applies its **Conditional Effects**, always |
| **Passed-In Tags** | Empty | Tags this row hands its formula. One effect can run one formula twice with different flavours. A drawn formula sees them only with **Requires Passed In Tags** on in its Details |
| **Scoped Modifiers** (folded) | Empty | Adjustments that exist only while this formula runs. See [Scoped Modifiers](#scoped-modifiers) |
| **Conditional Effects** (folded) | Empty | Effects applied when the formula says the hit landed. See [Conditional Effects](#conditional-effects) |

A formula name nothing answers to (a calculation not in the library, a mod not installed) does nothing: the log says so once, and the row's conditional effects are skipped too.

## The Built-in Formulas

| Name | Id | Works out | Writes |
| --- | --- | --- | --- |
| **Damage Formula** | `es:damage_execution` | `max(0, raw × multiplier − armour)`. Raw is the parameter `data.damage`, or when unset the attacker's `es:attack_power` as it was when the effect was made. Multiplier is the scoped value `multiplier`, 1 when unset. Armour is the target's `es:armor` now. 0 turns the row's conditional effects off | `es:damage` |
| **Vanilla Armour Formula** | `es:vanilla_armor_execution` | Minecraft's own armour curve, from `data.damage` (or the attacker's attack power) × `multiplier`, the target's `es:armor` and `es:armor_toughness`. Heavy armour always keeps a fifth of its value, as in Minecraft | `es:damage` |
| **Vanilla Damage Pass-Through** | `es:incoming_damage_execution` | `data.damage` (0 when unset) × `multiplier`, no armour. What the body's **Incoming Damage Effect** uses when that row is empty | `es:damage` |
| **Vanilla Healing Pass-Through** | `es:incoming_healing_execution` | `data.healing` (0 when unset), unchanged | `es:healing` |

They are in the **Calculation** page's **registered** folder; double-click one for its description. A **Calculation** asset of your own with the same name does not replace a built-in. The two pass-throughs are what [Vanilla Health and Damage](../vanilla-health-and-damage.md) runs Minecraft's own hits and heals through; the built-in effect `es:damage` is an instant effect running the Damage Formula ([Built-in Effects and Formulas](../built-ins/effects.md)).

::: warning The Damage Formula with no data.damage
Unset, raw is the attacker's `es:attack_power`, which is 1 on a body with the default sets. Against a zombie's 2 armour that is 0: the hit lands for nothing. Pass `data.damage`, or raise the attacker's attack power.
:::

On a body with an Ability System, Minecraft's armour still reduces the formula's result a second time; on a vanilla mob it does not. The `es:armor` a formula reads on such a body is the set's base plus what effects add, not the armour it wears. Which bodies should switch Minecraft's reduction off (`es:vanilla_armor` 0: a monster you build that wears nothing) and which must not (a player) is on [Armour and `es:armor`](../vanilla-health-and-damage.md#armour-and-es-armor).

### Which Damage to Use

| You want | Use |
| --- | --- |
| An ordinary blow: an amount, minus armour | The built-in effect `es:damage` with `data.damage`. No effect or formula of your own: this is the standard damage |
| The same, plus a scoped modifier or conditional effects of your own | Your own **Instant** effect with an **Executions** row on the **Damage Formula**, reading `data.damage` (as `my_damage` below) |
| Minecraft's armour curve instead of a flat subtraction | Your own effect on the **Vanilla Armour Formula**. It still reads `es:armor` and `es:armor_toughness`, not the armour a body with an Ability System wears |
| Damage armour does not touch (bites, true damage) | A modifier writing `es:damage` directly, as `es:burning` and `es:poison` do; or a formula of your own (`my_pierce`, below) |

Whichever you choose, give the effect the asset tag `effect.damage`, and a damage type under it if it has one (`effect.damage.fire`, `effect.damage.magic`…), so immunities and reductions can find it: see [Tags This Effect Has (Asset Tags)](./components.md#tags-this-effect-has-asset-tags).

## Scoped Modifiers

A scoped modifier changes a number for this one run of the formula. The body's real attribute never moves and nothing listening to it hears. Each row has two shapes in one; the **Is A Transient** switch says which rows count.

| Row | Default | Shape | What it does |
| --- | --- | --- | --- |
| **Is A Transient** | Off | | On: a named number the formula reads back. Off: an adjustment to an attribute the formula captures |
| **Name** | Empty | Transient | What the formula calls the number. A search over the names the formula declares; each result says `— the formula reads this` or `— the formula does NOT read this` |
| **Attribute** | Empty | Attribute | Which captured attribute. A formula's **Invalid Scoped Modifier Attributes** are left out of the list |
| **Side** | **Source** | Attribute | **Source**: the applier's. **Target**: the receiver's |
| **Capture Value** | **Magnitude** | Attribute | Which reading it adjusts. It must match how the formula reads it: a formula reading current armour is not changed by a modifier over base armour |
| **Snapshot** | Off | Attribute | Whether the applier's attribute is read as it was when the effect was made |
| **Operator** | **Add (Base)** | Both | How the adjustment combines, the [six operations](./modifiers.md#operations) |
| **Magnitude From** | **Scalable Float** | Both | How much, any of the [four forms](./modifiers.md#the-four-forms) |

| You want | Rows |
| --- | --- |
| This hit ignores 5 armour | **Attribute** `es:armor`, **Side** **Target**, **Capture Value** **Magnitude**, **Operator** **Add (Base)**, **Magnitude** −5 |
| A heavy hit worth double | **Is A Transient** on, **Name** `multiplier`, **Operator** **Override**, **Magnitude** 2 |
| A crit multiplier the attack decides | As above with **Magnitude From** **Parameter** `data.crit` |

A transient nobody set starts at its operator's neutral value: 1 for the multiplies and the divide, 0 for the rest. So **Override** 2, or **Multiply (Compound)** 2, both give 2.

::: warning The built-in formulas declare no names
The **Name** list offers only what a **Calculation** asset declares in **Valid Transient Aggregator Identifiers**. A built-in formula declares nothing, so on a Damage Formula row `multiplier` shows `— the formula does NOT read this`. It does read it: the Damage Formula and the Vanilla Armour Formula both read `multiplier`.
:::

## Conditional Effects

| Row | Default | What it does |
| --- | --- | --- |
| **Effect** | Empty | An effect applied to the same body after the formula, when the formula says the hit landed |
| **Required Source Tags** | Empty | Applied only when the applier holds these tags. Empty: always |

"And set them on fire" belongs here rather than in **Apply Additional Effects**: a hit the armour soaked completely (the Damage Formula's 0) does not set anyone on fire. A row with no **Calculation** applies its conditional effects every time. The effects are looked up in the library of whoever applied this one, so they exist when the target is a vanilla mob.

## Your Own Calculation

A **Calculation** asset is a formula drawn as a graph.

1. **Resources** → **Gameplay Abilities** → **Calculation** → **Add a New Resource**, and name it.
2. Double-click it. It opens in two panes: the graph on the left, already holding **Event Calculate**, and **Details** on the right.
3. Draw the formula from **Event Calculate**. **Save** in the graph's header saves both panes; the tab title shows `*` while there is something to save.
4. In an effect's **Executions** row, pick it as the **Calculation**.

<figure><img src="/assets/entitystudio/gameplay/calculation-editor.webp" alt="A new Calculation asset, my_pierce, open in its tab: the Calculation Graph pane with Event Calculate (Next, Level, Stacks) on the left; the Details pane on the right with the Attributes group (Relevant Attributes To Capture, Requires Passed In Tags) and the Scoped Modifiers group (Invalid Scoped Modifier Attributes, Valid Transient Aggregator Identifiers)"><figcaption>A new <b>Calculation</b>, named <code>my_pierce</code> for the example below: <b>Event Calculate</b> already in the graph, and the two groups of <b>Details</b>.</figcaption></figure>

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
| **Set Trigger Conditional Effects** | **Should Trigger** (on) | Off: the row's **Conditional Effects** do not follow. Use it for a fully blocked hit |
| **Mark Stack Count Handled Manually** | | The engine will not multiply the answer by **Stacks**: for a formula that uses the count in its own way |
| **Mark Gameplay Cues Handled Manually** | | The effect's cues are not played for this run |

### Details

| Row | Default | What it does |
| --- | --- | --- |
| **Attributes** → **Relevant Attributes To Capture** | Empty | The attributes, and whose, the formula may read. Each **Capture** row has **Capture Attribute**, **Capture From** (new rows start at `es:armor`, **Target**), **Capture Value** and **Snapshot** |
| **Attributes** → **Requires Passed In Tags** | Off | Whether the **Passed-In Tags** of an effect's row reach this formula. Off: **Has Captured Tag** with **Passed In** is always false |
| **Scoped Modifiers** → **Invalid Scoped Modifier Attributes** | Empty | Attributes an effect may not scope-modify on a row naming this formula. Only the editor reads it: they are left out of the **Attribute** list |
| **Scoped Modifiers** → **Valid Transient Aggregator Identifiers** | Empty | The transient names this formula reads, offered in the **Name** list of an effect's scoped modifiers |

::: warning An empty capture list allows everything
With **Relevant Attributes To Capture** empty, the formula may read any attribute. Add one row and only the listed attributes (by attribute and side) can be read; anything else reads 0 and the log says so. The row's tooltip says an undeclared attribute reads 0, which is only true once the list has a row. **Capture Value** and **Snapshot** on these rows change nothing: the **Capture Attribute** node's own pins decide how it reads.
:::

### Example: a Formula of Your Own

`my_pierce`: damage that ignores armour, worth exactly what the attack passes.

| Node | Settings / wired to |
| --- | --- |
| **Event Calculate** | → **Add Output Modifier** |
| **Get Parameter** | **Data Tag** `data.damage`, **Default If Not Found** 0 |
| **Add Output Modifier** | **Attribute** `es:damage`, **Op** **Add (Base)**, **Magnitude** ← **Get Parameter** |

Pick `my_pierce` as the **Calculation** of an effect's row instead of the Damage Formula, and the effect deals `data.damage` whatever the armour. Its **Parameters It Reads** lists `data.damage`, read by `calculation my_pierce`. <!-- check: verify in game: an effect running my_pierce with data.damage 6 takes 6 off a zombie -->

## Example: Armour Counts

`my_damage` takes 6 off whatever it hits, armour or not. Make it go through the Damage Formula, so a zombie's 2 armour takes 2 off each hit.

1. Open `my_damage`. Remove its **Modifiers** row (the `es:damage` line): the formula writes the damage now.
2. **Executions** → **+** → **Calculation**: type `damage` and pick **Damage Formula**. While it is open, **Components** → **+** → **Kind** **Tags This Effect Has (Asset Tags)**, **Tags** `effect.damage`, the standard mark of a damage effect. **Save**. **Parameters It Reads** now lists `data.damage`, unset: the attacker's Attack Power.
3. Open `my_attack`. Where the graph applies `my_damage`, put a spec in between, so the attack can pass its damage:

| Node | Settings / wired to |
| --- | --- |
| **Make Outgoing Gameplay Effect Spec** (**Ability** folder) | **Gameplay Effect Class** `my_damage` |
| **Set Effect Parameter** (**Effects** folder) | **Spec Handle** ← the spec; **Data Tag** `data.damage`; **Magnitude** 6. Its execution input takes the wire that went into the old apply node |
| **Apply Gameplay Effect Spec To Target** (**Ability** folder) | **Effect Spec Handle** ← **Set Effect Parameter**'s output; **Target Data** ← the same target data as before. Its execution output goes on to whatever followed the old apply node |

4. Delete the old **Apply Gameplay Effect To Target** for `my_damage`, and **Save**.

A zombie now loses 4 a slash, 6 − 2, and dies on the fifth (left without `my_poison`, which adds its bites).

| Why | |
| --- | --- |
| The formula instead of a modifier | A modifier cannot read the victim's armour; a formula reads both bodies |
| `data.damage` from the ability | Without it the formula falls back on attack power 1, and the zombie takes 0 |
| A spec, then **Set Effect Parameter** | The plain apply node passes no parameters. The spec carries the number to the effect |
| The **Ability** folder's spec nodes | They take the target data and reach a zombie, and **Make Outgoing Gameplay Effect Spec** runs the ability's **Edit Spec Values** and carries its tags. See [Applying Effects in Scripts](./applying.md) |
| No change for the knockback or the poison | **Knock Back Target** stays on `my_damage`; `my_poison` keeps its own apply node |
| `my_damage`, not the built-in `es:damage` | `es:damage` is the same formula reading the same `data.damage`: picking it in **Make Outgoing Gameplay Effect Spec** deals the same 4. `my_damage` is kept here because it also carries the push. With only built-ins, the push is `es:knockback` applied beside it, see [Using the Standard](../built-ins/recommended-usage.md#damage-and-healing) |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The hit deals 0 | No `data.damage` passed and attack power 1 against 2 armour; or a drawn formula with no **Event Calculate**; or it reads an attribute not in its non-empty **Relevant Attributes To Capture** |
| The formula never runs | The effect is lasting with no period; or the **Calculation** name matches nothing (logged once) |
| A hit's "and also" effects fire on a fully blocked hit | The formula never calls **Set Trigger Conditional Effects** off. The Damage Formula does this for you at 0 |
| Damage triples with three stacks when it should not | The engine multiplies a formula's answer by the stack count. Call **Mark Stack Count Handled Manually** |
| A `multiplier` scoped modifier "is not read" | The **Name** list only knows names a **Calculation** asset declares; the built-in formulas do read `multiplier` |
| A **Delay** in the formula does nothing | A formula cannot wait |
| Passed-In Tags are never seen | **Requires Passed In Tags** is off in the formula's **Details** |

In Java: a formula registered with `Executions.register`; see [Tags, Attributes and Effects in Java](../java/effects.md#formulas).
