# Using the Standard

ES ships a standard: one set of tag names, a set of ready effects, and the attributes they use. This page is the recommended way to build the everyday parts of a fighting game with it (cooldowns, costs, crowd control, damage, pushes, poise, regeneration, input), each with the exact assets and numbers to use and a short example on `my_character`.

Following the standard is what lets separate work fit together. A stun made with `es:stun` is refused by the same immunity, removed by the same cleanse and stops the same abilities as everyone else's stun. An ability tagged `ability.attack` is stopped by every stun, including stuns from mods you have never seen. A stun of your own with its own tag would match none of that.

## How the Pieces Fit

| Piece | Is | Example |
| --- | --- | --- |
| Tag | A name and a marker: what state a body is in, what an ability is, what an effect is | `state.cc.stunned`, `ability.attack`, `effect.debuff` |
| Effect | A template that does something once put on a body: changes attributes, gives the body tags, blocks or interrupts abilities | `es:stun`, `es:damage`, `es:cooldown` |
| Attribute | A number on the body | `es:health`, `es:attack_power`, `es:armor` |

Effects change numbers through attributes and change states through tags. Abilities, AI and other effects make their decisions by asking about tags.

```mermaid
flowchart LR
    S["Ability or attack"] --> E["Effect with parameters"]
    E --> A["Attributes change"]
    E --> T["Body gets tags"]
    T --> R["Abilities, AI, effects read tags"]
```

See [Gameplay Tags](../tags.md), [Attributes and Attribute Sets](../attributes.md) and [Effects](../effects/index.md) for each piece on its own.

### Effects Are Templates

An effect asset says what to do: how long, which attributes, which tags, which abilities to block or interrupt. Applying it puts a copy on the body. An instant effect does its work and leaves nothing behind.

### Parameters

The applier can hand that copy numbers, each under a `data.*` tag: `data.damage` 7, `data.duration` 0.8. A number in the effect set to **Magnitude From** **Parameter** with that tag uses what was passed. So one effect asset serves many uses: this blow deals 3 and that one 8, this stun lasts 0.5 seconds and that one 2.

| Rule | |
| --- | --- |
| Not passed | Every built-in effect has a default for each parameter: `es:stun` without `data.duration` lasts 1 second. In your own effect, turn on **Default When Unset** to give a default. Without one, an unset parameter reads 0 and the log says so once |
| **Coefficient** | Multiplies the passed number. A cost or a hit passes a positive number; the line that takes it off uses −1 |
| One effect each | The numbers on an effect's row go to that effect only. A blow that both damages and poisons gives `es:damage` `data.damage` 6 and `es:poison` `data.damage` 1 (a bite), and neither sees the other's |
| **Hit Parameters** | An attack window has a second list, **Hit Parameters**, for scripts to read with **Get Hit Parameter** ("this blow launches its victim 8 blocks"). No effect ever reads those |
| What it reads | Open the effect: **Parameters It Reads** at the top lists every parameter, where it is used, and what it is worth when unset |

### Where Parameters Are Given

Every place that names an effect to apply has the same shape: pick the effect, and under it a **Parameters** list, one **Tag** → **Value** row each. Once an effect is picked, the readout under it lists what it reads, whether each has a default, and which are still missing (**Fill In** adds a row).

| Where | Applied to | When |
| --- | --- | --- |
| An attack window's **Effects** (in a montage) | The body it hits | On each hit. See the combat chapter <!-- check: link the combat chapter's attack window page once it exists --> |
| A combo move's **Cost** and **Start Effects** | The body doing the move | As the move starts. See [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md) |
| An ability's **Cost** and **Additional Costs** | The body using the ability | When the ability commits; a combo ability commits as its first move starts. See [Costs and Cooldowns](../abilities/costs-and-cooldowns.md) |
| An ability set's **Effects** | The body given the set | When the set is given; taken off when the set is taken away. See [Ability Sets](../abilities/granting-and-activation.md#ability-sets) |
| A script | Whoever the apply node names | **Make Outgoing Gameplay Effect Spec**, then **Set Effect Parameter**, then an **Apply Gameplay Effect Spec To …** node. See [Making a Spec First](../effects/applying.md#making-a-spec-first) |

`/es effect apply` passes no parameters: everything reads its default, or 0.

### The Standard Parameter Names

| Parameter | Means | Read by |
| --- | --- | --- |
| `data.damage` | Damage of one blow, or of one bite | `es:damage` (the base damage), `es:burning` and `es:poison` (each bite) |
| `data.healing` | How much to heal | `es:healing` |
| `data.duration` | How long, in seconds | `es:cooldown`, `es:timed_state`, every crowd control but `es:knockup`, the defensive states, `es:burning`, `es:poison`, `es:poise_broken`. The ability's **Cooldown Seconds** arrives under it too |
| `data.cost` | How much a cost takes. Unset takes nothing | `es:stamina_cost`, `es:mana_cost`, and your own cost effects |
| `data.knockback` | How hard a shove is, in Minecraft's knockback units (its melee hit is 0.4) | `es:knockback` |
| `data.knockup` | How high a throw is, in blocks | `es:knockup` |
| `data.poise_damage` | How much poise a blow wears away | `es:poise_damage` |

Use these names whenever the meaning matches, so any built-in or anyone's effect can be dropped in. A number only your own effects read goes under your own name: `data.<your mod>.<name>`, as the naming rules on [Gameplay Tags](../tags.md) describe.

## The Recipes at a Glance

| You want | Use | Give it |
| --- | --- | --- |
| [A cooldown](#cooldown) | An ability's **Cooldown Seconds** and **Cooldown Tags** | Seconds, and a `cooldown.*` tag of its own |
| [A cost](#cost) | **Cost** `es:stamina_cost` or `es:mana_cost` | `data.cost` |
| [A stun and the other controls](#crowd-control) | `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup`, `es:root`, `es:silence` | `data.duration` (`data.knockup` for `es:knockup`) |
| [Damage](#damage-and-healing) | `es:damage` | `data.damage` |
| [Healing](#damage-and-healing) | `es:healing` | `data.healing` |
| [A push](#knockback-and-knock-up) | `es:knockback` | `data.knockback` |
| [A throw into the air](#knockback-and-knock-up) | `es:knockup` | `data.knockup` |
| [Poise](#poise) | The `es:poise` set and `es:poise_damage` | `data.poise_damage` |
| [Stamina, mana, poise coming back](#regeneration) | `es:stamina_regen`, `es:mana_regen`, `es:poise_regen` in an ability set's **Effects** | Nothing |
| [A key that starts an ability](#input) | A built-in input action, or **Input Tags** on your own | The same `input.*` tag on the grant |

Every built-in effect, with all it reads and gives, is on [Built-in Effects and Formulas](./effects.md).

## Cooldown

An ability is on cooldown while the body holds its cooldown tag. A cooldown effect gives the body that tag while it lasts; when its time runs out, the effect and the tag go together.

### The Usual Way

In the ability's **Details** → **Costs and Cooldown** (a combo move: **Cost, Cooldown and Effects**, see [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md)), fill in only:

| Row | Set to |
| --- | --- |
| **Cooldown Seconds** | How long |
| **Cooldown Tags** | A tag of this ability's own: `cooldown.skill.fireball`, or `cooldown.<your mod>.<ability>` |
| **Custom Cooldown Effect** | Leave it folded and empty |

On commit, ES puts the built-in `es:cooldown` on the body: the seconds go in as its `data.duration`, and the tags are held for as long as it lasts.

::: warning The tag is required
Seconds with no tag never cool anything down: nothing marks the body as cooling. The yellow **Cooldown Check** line under the rows says so.
:::

| Rule | |
| --- | --- |
| Each ability its own tag | They cool down separately. Abilities that share a tag share one cooldown: drink one potion, and every potion waits |
| Each use its own copy | `es:cooldown` does not stack: every use puts on a separate copy with its own seconds and tags |
| Time left | Look for the copy that holds the ability's cooldown tag. In the graph, **Get Cooldown Time Remaining**. The debugger lists each copy on a line of its own, with the tags it holds under it |
| When it starts | When the ability **commits**, as its cost is paid. Starting the graph is not committing: an ability interrupted before **Commit Ability** neither cools down nor pays. **Commit Ability Cooldown** starts the cooldown alone. A combo ability commits itself as its first move starts, once for the whole combo; a combo move cools down as the move starts |
| Clearing every cooldown | `es:cooldown` carries the asset tag `effect.cooldown`. Remove effects with that tag and every cooldown ends at once |

### A Cooldown Effect of Your Own

**Custom Cooldown Effect** (folded) is for what seconds and a tag cannot say: a cooldown an attribute shortens, charges, something more it does while it lasts, a length that grows with the ability's level. The seconds and tags are still handed to it, as `data.duration` and as tags it holds.

::: warning Do not let your cooldown effect stack
Leave its **Stack** at **None**. A cooldown effect that stacks merges the cooldowns of different abilities into one copy, and the newest one's tags and time replace the others'.
:::

### On `my_character`

`my_attack` has **Cooldown Seconds** 0.5 and **Cooldown Tags** `cooldown.my.attack`; `my_dodge` has 2 and `cooldown.my.dash`, as [Costs and Cooldowns](../abilities/costs-and-cooldowns.md) built them. `my_combo`, which took the left click over in [Your First Combo](../combos/first-combo.md), has no cooldown of its own; its heavy finisher cools down by `cooldown.my.heavy`, on the move ([Finishers, Holds and Charges](../combos/finishers-and-charges.md#_4-add-the-heavy-move)). Each uses only its own tag, so swinging never delays the dodge.

To try clearing every cooldown at once, make an effect `my_refresh`:

1. **Gameplay Effect** → **Add a New Resource**, named `my_refresh`. Leave **Duration** at **Instant**.
2. **Components** → **+** → **Kind** **Remove Other Effects**. **Effect Queries** → **+**: **Effect Tag Query** `any(effect.cooldown)`.
3. **Save**.

Press **V** to dodge, then at once `/es effect apply @s my_refresh`. **V** dodges again straight away: the cooldown copy is gone. <!-- check: verify in game: my_refresh removes the es:cooldown copy and V dodges again within the two seconds -->

## Cost

### The Usual Way

| Resource | **Cost** | **Parameters** | The body needs |
| --- | --- | --- | --- |
| Stamina | `es:stamina_cost` | `data.cost` = how much | The `es:stamina` set (or a copy) in **Attribute Sets** |
| Mana | `es:mana_cost` | `data.cost` = how much | The `es:mana` set (or a copy) |

Pick the same effect on every ability and give each its own amount: 10 here, 20 there. Both take the amount off at once and pause regeneration for a moment (they put on `es:stamina_regen_pause` or `es:mana_regen_pause`), see [Regeneration](#regeneration).

| Rule | |
| --- | --- |
| Can it pay | Checked before the ability starts, with the same numbers. Each cost effect is checked on its own against the current value; several costs are not added together. A body that cannot pay does not start the ability, and the reason is `ability.activate_fail.cost` (only Java hears it, through `onAbilityFailed`) |
| A combo | The combo ability's own **Cost** is checked on the first press and paid once, as the first move starts. A move's own **Cost** is checked before a way leads to it and paid as the move starts |
| **Additional Costs** | More cost effects, each with its own **Parameters**: stamina and a charge at once |
| No `data.cost` | Nothing is taken, and the log says so once. The readout marks it *Not filled in - reads as 0* |
| No such attribute | A cost on an attribute the body was never given (`es:stamina_cost` on a body without the stamina set) can never be paid: the ability never starts, and the log says so once |

### Another Resource

For charges, ammunition, rage: make a cost effect of your own.

| Part | Set to |
| --- | --- |
| **Duration** | **Instant** |
| **Modifiers** | The resource's attribute, **Add (Base)**, **Magnitude From** **Parameter**, **Parameter** `data.cost`, **Coefficient** −1 |
| **Components** | **Tags This Effect Has (Asset Tags)** `effect.cost` |
| If the resource regenerates | **Apply Additional Effects** → **On Application Gameplay Effects**: your pause effect, as `es:stamina_cost` puts on `es:stamina_regen_pause` |

### On `my_character`

`my_attack`'s **Cost** is `es:stamina_cost` with `data.cost` 4, on the 30 stamina of `my_stamina`: seven swings, then the eighth is refused until stamina comes back. The walk-through is [Example 1: A Swing That Costs Stamina](../abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina). `my_combo`, on the left click since [Your First Combo](../combos/first-combo.md), pays the same cost once per string with its own **Cost** (paid as the first move starts), or once per swing with each move's **Cost**: see [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md#example-1-stamina-for-each-string).

## Crowd Control

### The Six Controls

| Effect | Gives | Lasts (default) | Holds the body still | Blocks and interrupts |
| --- | --- | --- | --- | --- |
| `es:stun` | `state.cc.stunned` | `data.duration` (1 s) | Yes | Attacks, skills, dodges, blocks, parries |
| `es:stagger` | `state.cc.staggered` | `data.duration` (0.5 s) | Yes | The same |
| `es:knockdown` | `state.cc.knocked_down` | `data.duration` (1.5 s) | Yes | The same |
| `es:knockup` | `state.cc.airborne` | The flight of a `data.knockup`-block throw (1.5) | Yes | The same |
| `es:root` | `state.cc.rooted` | `data.duration` (2 s) | Yes | Nothing: abilities still work |
| `es:silence` | `state.cc.silenced` | `data.duration` (3 s) | No | Skills only (`ability.skill`); walking and attacks still work |

"Holds the body still" means the effect also gives `state.movement_stopped`. "Attacks, skills…" are abilities whose **Asset Tags** are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry`.

| Rule | |
| --- | --- |
| Not affected | Hit reactions and death abilities. Abilities tagged `ability.behavior.usable_while_cc`, such as a break-free |
| Applied again | The clock starts over. The time does not add up |
| Tag your abilities | An ability with none of the five tags in its **Asset Tags** is never blocked: tag each ability with what it is |
| Bodies Minecraft moves | `state.movement_stopped` holds back only ES's **Character Movement**. A mob without it, or a vanilla player, keeps walking while stunned or rooted; only its abilities are stopped |
| Death | Every control comes off when the body dies |

### What Stops a Control

| The body holds | From | Effect |
| --- | --- | --- |
| `state.cc_immune` | `es:cc_immune`, your own effect, or a tag added directly | No built-in control lands. `es:cc_immune` itself also turns away every effect that gives a `state.cc` tag, other mods' controls included |
| `state.super_armor` | `es:super_armor`, or a tag window in a montage | Still takes damage, and its poise is still worn, but no built-in control lands, nor `es:knockback`. The **Knock Back Target** and **Knock Up Target** of any effect leave it where it is, and its knockback resistance is held at full: blows, arrows and a script's push do not move it. Explosions still do. Your own controls and forces check the tag themselves |
| `state.invulnerable` | `es:invulnerable`, or a tag window | Every hit is refused (except the void and `/kill`); effects cannot push or throw it, and its poise is not worn |

| Also standard | Does |
| --- | --- |
| `es:guard_broken` | For `data.duration` (1.5 s) the body cannot block or parry; a block in progress is interrupted. Gives `state.guard.broken` |
| `es:cleanse` | Removes every effect carrying `effect.debuff`: the controls, burning, poison, a broken guard, a poise break |

### A Control of Your Own

A control the standard does not have yet (a freeze, a sleep) fits in with every rule above if it is made like the built-ins:

| Part | Set to |
| --- | --- |
| **Grant Tags to Target Actor** | A tag under `state.cc`: `state.cc.<your mod>.<name>`. Add `state.movement_stopped` if it holds the body still |
| **Tags This Effect Has (Asset Tags)** | `effect.debuff` and `effect.remove_on_death` |
| **Require Tags to Apply/Continue This Effect** | **Block (Application)** `state.cc_immune`, `state.super_armor` |
| **Block Abilities with Tags** and **Cancel Abilities with Tags** | **Tags** `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry`; **Except** `ability.behavior.usable_while_cc` |
| **Timing** | **Has Duration**, **Duration Magnitude** from **Parameter** `data.duration` with a default |
| **Stacking** | **Aggregate by Target**, **Stack Limit** 1 |

With these, `es:cc_immune` and super armour refuse it, `es:cleanse` removes it, death takes it off, and anything asking "is the body under `state.cc`?" sees it. The components are on [Effect Components](../effects/components.md).

### On `my_character`

`my_combo` (on the left click) carries `ability.attack`, as `my_attack` did, and `my_dodge` carries `ability.dodge`, so a stun stops both.

| Do | See |
| --- | --- |
| `/es effect apply @s stun` | For a second the body does not walk, a left click swings nothing and **V** does not dodge |
| `/es effect apply @s cc_immune`, then within two seconds `/es effect apply @s stun` | The chat says `failed to apply 'es:stun' to …`: the stun is refused |

<!-- check: verify in game: during es:stun my_dodge does not start on V, and es:stun is refused while es:cc_immune holds -->

A longer stun is the applier's `data.duration`: in an ability, **Make Outgoing Gameplay Effect Spec** `es:stun`, **Set Effect Parameter** `data.duration` 2, **Apply Gameplay Effect Spec To Target**.

## Damage and Healing

### The Usual Way

`es:damage` with `data.damage`:

```
damage = (data.damage, or the attacker's es:attack_power when unset) × multiplier, at least 0
```

The hit then goes the way every hit goes, whoever deals it ([Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route)): the target's armour reduces it once on Minecraft's curve, then Resistance and Protection, then `es:damage_taken` multiplies it, then the target's **Incoming Damage Effect** has it, and what is left comes off absorption hearts and health.

| Rule | |
| --- | --- |
| 0 is a miss | When the formula's result is 0, the effect's conditional effects do not follow. A hit armour stops does not count as a miss |
| Through Minecraft | The number is written into the meta attribute `es:damage`, not straight into health. As soon as the effect finishes, it becomes a real Minecraft hurt (the red flash, the hurt events, the kill credit) and goes back to 0. It neither waits for Minecraft's hurt cooldown nor starts it. `es:healing` works the same for heals |
| Damage type | With no **Damage Type** component on the effect, it is dealt as the applier's own attack (a player's, a mob's); put on a body by itself, or with no living applier, as `es:generic`. Armour counts on all three. A **Damage Type** of `minecraft:magic` is a hit armour does not reduce |
| No push | An effect's damage never pushes, unlike Minecraft's own hit. Add `es:knockback` for that, see [Knockback and Knock-up](#knockback-and-knock-up) |
| Healing | `es:healing` with `data.healing`. Unset heals 0 and is logged once |
| One armour | `es:armor` is the body's whole armour: what it wears, its kind's own, what other mods and the set's **Base** give, and what effects add. Minecraft shows the same number. An effect taking armour off takes it from what is worn too, down to 0. See [Armour and `es:armor`](../vanilla-health-and-damage.md#armour-and-es-armor) |
| More or less damage taken | `es:damage_taken` on the target (default 1) multiplies every hit after armour: 1.5 for a vulnerability, 0.5 to take half. `es:vanilla_damage_taken` counts only Minecraft's and other mods' hits, before armour |

### Damage of Your Own

Skip the formula by writing to `es:damage` directly from a modifier: **Attribute** `es:damage`, **Add (Base)**, any magnitude. `es:burning` and `es:poison` do this for each bite. The hit still goes the whole way: armour, `es:damage_taken`, the **Incoming Damage Effect**. A modifier on `es:health` itself is not a hit: it skips all of that, and invulnerability too.

::: warning Only an instant effect, or a periodic tick
A meta attribute does something only when it is written by an instant effect or by a tick of a periodic one. A lasting effect without a **Period** holding `es:damage` deals nothing.
:::

### Damage Types

A hit has two kinds of "type". The effect's asset tags say what it is made of, so immunities and reductions among effects can ask for it:

| Asset tag | For |
| --- | --- |
| `effect.damage` | Every damage effect (`es:damage` carries it; give it to yours too) |
| `effect.damage.physical`, `.fire`, `.frost`, `.lightning`, `.poison`, `.magic` | What it is made of. `es:burning` carries `.fire`, `es:poison` carries `.poison` |
| `effect.damage.unblockable` | Damage your blocking logic should let through |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Carried by the **Incoming Damage Effect** or **Incoming Healing Effect** for that one application when the hurt or heal did not come from ES (a fall, lava, a zombie's punch, another mod), whichever effect the row names. Never on an ES effect's or a script's hit |

A ten-second fire immunity, for example, is a **Has Duration** effect with **Immunity to Other Effects**, **Effect Tag Query** `any(effect.damage.fire)`.

The Minecraft damage type is what the hurt itself is: it decides armour, Fire Resistance, knockback and the death message. Name one on an effect with the **Damage Type** component. ES adds three:

| Damage type | Used by | Armour reduces it | Pushes | Notes |
| --- | --- | --- | --- | --- |
| `es:generic` | An effect with no **Damage Type**, put on a body by itself or with no living applier (a trap) | Yes | No | Minecraft's plain death message |
| `es:poison` | Every bite of `es:poison` | No | No | |
| `es:burning` | Every bite of `es:burning` | No | No | A fire: Fire Resistance, and a body that never burns, take nothing |

With no **Damage Type**, an effect applied by a player is dealt as a player's attack, and one applied by a mob as a mob's attack.

### On `my_character`

The left click's blow goes through `my_damage`, which [Calculations](../effects/calculations.md#example-the-attack-decides-the-damage) sets up to run the Damage Formula with `data.damage` 6: in `my_combo` at every move's `Hit` ([Your First Combo](../combos/first-combo.md#_4-make-the-ability)), as in `my_attack` before it. The built-in `es:damage` is the same formula, so the standard way needs no effect of your own. In that graph, where the hit is applied:

| Node | Settings / wired to |
| --- | --- |
| **Make Outgoing Gameplay Effect Spec** (**Ability** folder) | **Effect** `es:damage` |
| **Set Effect Parameter** | **Spec** ← the spec; **Data Tag** `data.damage`; **Magnitude** 6 |
| **Apply Gameplay Effect Spec To Target** (**Ability** folder) | **Effect Spec Handle** ← **Set Effect Parameter**; **Target Data** ← the hit's target data |

A zombie loses 5.904 a blow (6 through its own 2 armour), as with `my_damage`. The push `my_damage` carries is then `es:knockback`, applied beside it the same way.

## Knockback and Knock-up

| Effect | Does | Reads | Refused by |
| --- | --- | --- | --- |
| `es:knockback` | Pushes the target away from whoever applied it. Instant | `data.knockback` (0.4, Minecraft's melee hit) | `state.super_armor`, `state.invulnerable` |
| `es:knockup` | Throws the target straight up; it lands where it rose. While in the air it holds `state.cc.airborne`, for as long as the flight lasts (worked out from the height) | `data.knockup` (1.5 blocks) | `state.cc_immune`, `state.super_armor`, `state.invulnerable`, and a body Minecraft keeps from harm (a creative player) |

| Rule | |
| --- | --- |
| Damage does not push | List `es:knockback` beside the damage. A heavy blow: `es:damage` `data.damage` 8 and `es:knockback` `data.knockback` 1.2 |
| No stagger | `es:knockback` only pushes. For a push and a stagger, add `es:stagger` too |
| Resistance | The target's knockback resistance and its `es:vanilla_knockback` scale the push, as they do Minecraft's |
| Chasing a throw | A follow-up move that should only hit a body in the air requires `state.cc.airborne` on the target |
| Minecraft's own hits | Melee, arrows and explosions keep their usual push. On a body in super armour, everything that counts knockback resistance (melee, arrows, a Punch bow, a script's **Apply Damage** or **Knock Back**) pushes nothing; explosions still push |

### In an Effect of Your Own

Pushing and throwing are the components **Knock Back Target** (**Strength**) and **Knock Up Target** (**Height**): any effect can carry them, with a fixed number, a parameter (`data.knockback`, `data.knockup`) or an attribute. Each pushes or throws once as the effect lands: on a lasting effect, only at that moment, not for as long as it lasts.

::: info Super armour and your own pushes
On a body in super armour, **Knock Back Target** does not push and **Knock Up Target** does not throw, while the rest of the effect, its damage included, lands. `es:knockback` is refused whole, because it also has **Require Tags to Apply/Continue This Effect** with **Block (Application)** `state.super_armor`, `state.invulnerable`: add the same row to your own effect when nothing of it should land. A force or a move of your own (a launch from a script, a queued move) does not ask: check `state.super_armor` yourself.
:::

### On `my_character`

`my_damage` already pushes with a **Knock Back Target** of 0.4 ([Example: Knockback on Every Hit](../effects/components.md#example-knockback-on-every-hit)). Written with the standard instead, the push is `es:knockback` applied next to `es:damage`, given `data.knockback` 0.4, or 1.2 for a heavy blow.

To feel a knock-up, in survival: `/es effect apply @s knockup`. The body is thrown 1.5 blocks up and lands where it was; with **F3+E** on, its tags show `state.cc.airborne` until it lands. <!-- check: verify in game: /es effect apply @s knockup throws a survival player 1.5 blocks and F3+E shows state.cc.airborne for the flight -->

## Poise

Poise is optional: a second bar that decides only when a body breaks.

| Step | What happens |
| --- | --- |
| Give the body poise | Add `es:poise` to the **Attribute Sets** of its **Ability System**. Without it, poise damage does nothing |
| Wear it | List `es:poise_damage` beside the damage, with `data.poise_damage` (10 when unset). Damage alone wears no poise |
| It reaches 0 | ES puts the **Ability System**'s **Poise Break Effect** on the body, `es:poise_broken` unless you name another (`state.poise_broken` for 3 seconds: ES passes it no parameters, so its break lasts 3), and sends the body `event.poise.broken`, with whoever broke it as the instigator |
| While broken | It is not worn further and does not regenerate. The break itself stops nothing and interrupts nothing |
| The break ends | Poise is refilled to `es:max_poise`, however the break ended |
| Coming back over time | Only with `es:poise_regen` on the body: after `es:poise_regen_delay` seconds (3) since the last wear, `es:poise_regen` a second (20), up to the maximum |

| Rule | |
| --- | --- |
| What the break does | Your choice: make an ability triggered by `event.poise.broken` that plays a stagger or opens a finisher window ([Triggers](../abilities/granting-and-activation.md#triggers)) |
| Invulnerable | Not worn at all |
| Super armour | Still worn: it stops the controls, not the wear |
| A longer break | Copy `es:poise_broken`, give the copy a longer **Duration Magnitude**, and pick it as the **Poise Break Effect** on the body's **Ability System**. The copy must still give `state.poise_broken` and put on `es:poise_refill` as it ends, or poise stays at 0 and never breaks again |
| A break that cannot land | If the break effect is refused (an immunity to debuffs, or `state.poise_broken` already held from elsewhere), it is no break: poise refills at once and no event is sent |

### On `my_character`

1. Add `es:poise` to `my_character`'s **Attribute Sets**, save, and wear it again.
2. With **F3+E** on, run `/es effect apply @s poise_damage` ten times. Each takes 10 off `es:poise` (it passes no parameters, so each uses the default 10).
3. At the tenth, `es:poise` reaches 0: **Effects** shows `es:poise_broken` counting down from 3 seconds and the body holds `state.poise_broken`. When it ends, `es:poise` is back at 100.

<!-- check: verify in game: ten /es effect apply @s poise_damage break my_character's poise, es:poise_broken shows for 3 s, and es:poise refills to 100 -->

Nothing comes back between the ten unless `es:poise_regen` is on the body: put it in `my_kit`'s **Effects** for that.

## Regeneration

| Rule | |
| --- | --- |
| The attributes first | Stamina, mana and poise are optional sets (`es:stamina`, `es:mana`, `es:poise`), none given by default. Add them to the **Attribute Sets** of the bodies that use them |
| An effect, always on | `es:stamina_regen`, `es:mana_regen`, `es:poise_regen`: every 0.25 seconds, a quarter of the body's regeneration rate, up to the maximum. One per body, however often it is put on |
| Not automatic | ES never puts regeneration on a body. Put it in an ability set's **Effects**: the body carries it while it has the set, and loses it with the set. Or apply it from a script or Java |
| Pausing | `es:stamina_cost` and `es:mana_cost` pause regeneration for `es:stamina_regen_delay` / `es:mana_regen_delay` seconds (1 each); `es:poise_damage` for `es:poise_regen_delay` (3). A stamina cost of your own adds `es:stamina_regen_pause` in **Apply Additional Effects** |
| Changing the speed | The rate is an attribute: a buff "stamina back 50% faster" is a lasting effect with `es:stamina_regen` **Multiply (Compound)** 1.5 |

| Built-in rate | Default | Delay | Default |
| --- | --- | --- | --- |
| `es:stamina_regen` | 4 a second | `es:stamina_regen_delay` | 1 s |
| `es:mana_regen` | 5 a second | `es:mana_regen_delay` | 1 s |
| `es:poise_regen` | 20 a second | `es:poise_regen_delay` | 3 s |

Health regeneration is not in the standard yet: there is no built-in attribute or effect for it.

### On `my_character`

`my_kit`'s **Effects** holds `es:stamina_regen`, and `my_stamina` (a copy of `es:stamina`) sets the rate to 6 a second, so stamina comes back a second after the last swing. See [Example 1: A Swing That Costs Stamina](../abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina).

## Death

| Rule | |
| --- | --- |
| `effect.remove_on_death` | Effects with this asset tag come off when the body dies. The built-in controls, burning, poison and the poise break carry it |
| **Clear On Death** | On the body's **Ability System**: when it dies, every running ability is cancelled (except those tagged `ability.behavior.survives_death`) and every effect removed, before the death ability starts. Off by default: only the effects above come off |
| After death | A dead body starts only abilities tagged `ability.death`: a death animation, last words |

More on [Vanilla Health and Damage](../vanilla-health-and-damage.md#death).

## Input

A key reaches an ability in three steps:

```mermaid
flowchart LR
    K["Key"] --> C["Input context"]
    C --> A["Input action"]
    A --> T["input tag"]
    T --> G["Grant with the same tag"]
```

| Step | Where |
| --- | --- |
| Which key is which action | An **Input Context** (your game binds it) |
| Which tags the action presses | The action's **Input Tags** |
| Which ability answers | A grant whose **Input Tags** hold that tag: a row of an ability set's **Abilities** or of the **Ability System**'s **Abilities** (each row is an ability, an **Input ID** and **Input Tags**), or an ability an effect grants (**Grant Gameplay Abilities**, whose rows have **Input Tags** too) |

### The Eight Built-in Actions

| Action | Tag |
| --- | --- |
| **Attack** (`es_attack`) | `input.attack` |
| **Heavy Attack** (`es_attack_heavy`) | `input.attack.heavy` |
| **Skill** (`es_skill`) | `input.skill` (several skill keys: `input.skill.1`, `input.skill.2`…) |
| **Dodge** (`es_dodge`) | `input.dodge` |
| **Block** (`es_block`) | `input.block` |
| **Interact** (`es_interact`) | `input.interact` |
| **Confirm** (`es_confirm`) | `input.confirm` |
| **Cancel** (`es_cancel`) | `input.cancel` |

None is bound to a key: bind them in your own input context. Or give an action of your own **Input Tags**.

| Rule | |
| --- | --- |
| Press | An ability not running starts; one running is told of the press |
| Release | A running ability is told; **Wait Input Release** hears it. A release never starts anything |
| Exact match | `input.attack.heavy` does not start an ability granted on `input.attack` |
| A press on a running ability | It does not restart it. For "press again to start over", start it by a gameplay event and, on an **Instanced Per Actor** ability, turn on **Retrigger Instanced Ability** |
| Combo abilities | The grant's row must list every input tag its combo graph uses: a combo hears only those. See [How the Next Move Is Chosen](../combos/choosing-the-next-move.md#keys-and-gameplay-events) |
| Combo **Timing** | **Press** (default); **Release**, with **Min Held** seconds; **Held**: still down as the window opens, so holding the key carries the combo on |
| Hold to choose | An ordinary ability branches on **Wait Input Release**'s **Time Held**. A combo move lists several **Release** ways, each with its **Min Held**, longest first |
| Confirm and cancel | While something waits for a confirm (picking a spot), `input.confirm` confirms and `input.cancel` cancels, instead of starting abilities |
| Other sources | AI and scripts use **Press Input Tag** and **Release Input Tag**. A gameplay event still moves a combo on, as a press: it takes a way on its own tag or on a tag above it. **Press Input ID** still works for **Input ID** grants |
| One path per key | An action that carries a tag should not also send an event or press an input id for the same key, or the ability hears it twice |

### On `my_character`

`my_combat` binds the left button to **Attack**, which presses `input.attack`, and **R** to **Heavy Attack**, which presses `input.attack.heavy`; `my_kit` grants `my_combo` on both ([Your First Combo](../combos/first-combo.md#_5-grant-it), [Finishers, Holds and Charges](../combos/finishers-and-charges.md#_5-let-the-grant-hear-r)), where it granted `my_attack` on `input.attack` before. `my_dash` on **V** carries `input.dodge`, and `my_kit` grants `my_dodge` on the same tag. See [Input Tags](../abilities/granting-and-activation.md#input-tags).

## Not in the Standard Yet

| Missing | Instead |
| --- | --- |
| A slow (`es:slow`) | A lasting effect of your own: `es:move_speed` **Multiply (Compound)** 0.7 for 30% slower, with **Tags This Effect Has (Asset Tags)** `effect.debuff` |
| A freeze | `state.frozen` is only a name. Make a control of your own as [above](#a-control-of-your-own) |
| Health regeneration | No attribute or effect yet |
| Sleep, fear, taunt | Not planned for now |

## Known Limits

| Limit | |
| --- | --- |
| Bodies Minecraft moves keep walking | `state.movement_stopped` holds only ES's **Character Movement**: a mob without it, or a vanilla player, walks on while stunned or rooted; only its abilities are blocked |
