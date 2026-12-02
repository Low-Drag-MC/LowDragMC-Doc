# Built-in Assets

What ES ships for the gameplay framework, ready to use or to copy: attribute sets, effects, formulas, standard tags, fighting input actions and a health bar. This page says where to find them and how to start your own from one; [Built-in Effects and Formulas](./effects.md) and [Built-in Tags](./tags.md) list them one by one.

How to use them together (the recommended way to do cooldowns, costs, crowd control, damage, pushes, poise, regeneration and input) is [Using the Standard](./recommended-usage.md).

## What Ships

| Kind | What | Listed on |
| --- | --- | --- |
| Attribute sets | 6: `es:vitals`, `es:combat` and `es:vanilla`, given to every **Ability System** by default; `es:stamina`, `es:mana`, `es:poise` to add | [Below](#attribute-sets) |
| Effects | 29: damage, healing, a cooldown, crowd controls, burning and poison, defensive states, poise, stamina and mana | [Built-in Effects and Formulas](./effects.md) |
| Formulas | 4: the damage formula, Minecraft's armour curve, and two that pass a hit's or a heal's number through | [Built-in Effects and Formulas](./effects.md#formulas) |
| Tags | 131 standard tags | [Built-in Tags](./tags.md) |
| Input actions | 8 fighting actions, each carrying an `input.*` tag | [Below](#fighting-input-actions) |
| UI and prefab | A health bar, `es:health_bar` | [Below](#the-health-bar) |
| Target actor classes | 3, for aiming before an ability goes on | [Targeting](../targeting.md#target-actors) |

ES ships **no** abilities, ability sets, gameplay cue assets or targeting presets. `cue.hit` and its children are tag names nothing answers until you make a cue for them.

## Where They Are

Each resource page that has built-ins shows them in a read-only **registered** folder, beside your own files.

| Page (**Resources** panel) | Built-ins in `registered` |
| --- | --- |
| **Gameplay Abilities** → **Gameplay Effect** | The 29 effects |
| **Gameplay Abilities** → **Attribute Set** | The 6 sets |
| **Gameplay Abilities** → **Calculation** | The 4 formulas |
| **Input** → **Input Action** / **Input Context** | The built-in actions and **Default Controls** |
| **UI** | `es:health_bar` and `es:target_circle` |

The standard tags have no folder: browse them in the tag picker that opens from any tag field, where each shows as `name [Short name]` with its description. See [Gameplay Tags](../tags.md#the-tag-picker).

Double-click a built-in effect or attribute set to open it read-only: its tab says **Read-only (built-in)**, and **Save** only tells you to use **Create Editable Copy**. A formula opens a box that describes it and lists the parameters it reads. Built-in effects and attribute sets show by name in their **registered** folder and in pickers (`es:stun` is **Stun**); an attribute picker lists each built-in attribute by name beside its id and says what it is for when you hover the row. These pages are the full reference.

<figure><img src="/assets/entitystudio/gameplay/registered-folder.webp" alt="Above: the Gameplay Effect page of the Resources panel on its registered folder, the 29 built-in effects as tiles labelled with their names (Burning, Cleanse, Cooldown … Stun), the right-click menu on the Poison tile (es:poison) with Copy highlighted. Below: the Copy Resource To dialog, Copy to global, Name es_poison_copy, Confirm and Cancel"><figcaption>Above, the <b>registered</b> folder of <b>Gameplay Effect</b>, right-clicked on <code>es:poison</code>. Below, the dialog <b>Copy</b> opens, set to make <code>es_poison_copy</code> in <b>global</b>.</figcaption></figure>

## Starting From a Built-in

A built-in cannot be edited. Copy it, change the copy, and point at the copy.

| Way | Steps |
| --- | --- |
| From the panel | Right-click the built-in → **Copy**. The **Copy Resource To** dialog asks **Copy to** (a library you can write to) and **Name** (`es_poison_copy` for `es:poison`: the colon becomes `_`). Confirm |
| From its tab | Open it, then **Create Editable Copy**: the same **Copy Resource To** dialog. The copy goes where you picked and opens in a tab of its own, ready to edit |

The copy's id is its file name. Everything that should use it has to name the copy: the ability's **Cost**, the ability set's **Effects**, the **Attribute Sets** list.

::: warning A file cannot stand in for a built-in
Built-ins are looked up before files. Saving your own file under a built-in's name does not change what `es:poison` does: give the copy its own name and point at it.
:::

Formulas cannot be copied: they are written in Java. To change how damage is worked out, make a **Calculation** asset of your own ([Calculations](../effects/calculations.md)).

## Attribute Sets

The six sets are the standard's attributes: the ids every built-in effect, formula and bar reads and writes. Use them whenever they mean what you need, and add your own only for what they do not cover. Each attribute's meaning, what reads it and an example: [The Standard Attributes](../attributes.md#the-standard-attributes).

| Set | Given by default | Attributes: base (bounds) | Use it for | Built-ins that work on it |
| --- | --- | --- | --- | --- |
| `es:vitals` | Yes | `es:max_health` 20 (at least 1); `es:health` 20 (0 to `es:max_health`) | Every body's health. Both are Minecraft's own health and max health | `es:damage` and `es:healing` (through the meta values), the **Boss Bar**; `es:health_bar` reads Minecraft's health, which `es:health` is |
| `es:combat` | Yes | `es:attack_power` 1; `es:armor` 0; `es:armor_toughness` 0; `es:knockback_resistance` 0 (0 to 1); `es:attack_speed` 4; `es:move_speed` 1, a multiplier; `es:jump_height_scale` 1, a multiplier; `es:damage_taken` 1, a multiplier on every hit taken; `es:damage` and `es:healing`, meta | Fighting and moving. Without it, ES's effects cannot hurt or heal the body | The **Damage Formula** and **Vanilla Armour Formula**, `es:damage`, `es:healing`, `es:burning`, `es:poison`; every hit's armour step reads `es:armor` and `es:armor_toughness`; **Character Movement** reads the two multipliers |
| `es:vanilla` | Yes | 11 dials for Minecraft's own rules, each 1 by default (`es:vanilla_hurt_cooldown_ticks` 20), none below 0. See [The `es:vanilla` Dials](../vanilla-health-and-damage.md#the-es-vanilla-dials) | How much of Minecraft's armour, shields, knockback, fall damage, healing… applies to the body | Minecraft's own damage, healing, knockback and fall |
| `es:stamina` | No | `es:max_stamina` 20 (at least 1); `es:stamina` 20 (0 to `es:max_stamina`); `es:stamina_regen` 4 a second; `es:stamina_regen_delay` 1 second | Stamina spent by dodges, blocks, sprints | `es:stamina_cost`, `es:stamina_regen`, `es:stamina_regen_pause` |
| `es:mana` | No | `es:max_mana` 100 (at least 1); `es:mana` 100 (0 to `es:max_mana`); `es:mana_regen` 5 a second; `es:mana_regen_delay` 1 second | Mana spent by spells | `es:mana_cost`, `es:mana_regen`, `es:mana_regen_pause` |
| `es:poise` | No | `es:max_poise` 100; `es:poise` 100 (0 to `es:max_poise`); `es:poise_regen` 20 a second; `es:poise_regen_delay` 3 seconds | Wearing a body down to a break | `es:poise_damage`, `es:poise_broken`, `es:poise_refill`, `es:poise_regen`, `es:poise_regen_pause`; ES itself breaks the body when `es:poise` reaches 0 |

Every other attribute is at least 0. A body without `es:stamina`, `es:mana` or `es:poise` has nothing to spend or wear: a cost on it can never be paid, `es:poise_damage` does nothing to it. The three come with no regeneration running: the `es:*_regen` attributes are rates that the regeneration effects read, and those effects go on through an ability set's **Effects** ([Granting and Activation](../abilities/granting-and-activation.md#ability-sets)). How sets are given, and why a copy of `es:vitals` added after it changes nothing, is on [Attributes and Attribute Sets](../attributes.md#giving-sets-to-a-body). Not in the standard yet: a health regeneration and a built-in slow, see [Not in the Standard Yet](../attributes.md#not-in-the-standard-yet).

::: warning One id, two things
`es:stamina`, `es:mana` and `es:poise` are each an attribute and the set that holds it. `es:damage`, `es:healing`, `es:stamina_regen`, `es:mana_regen` and `es:poise_regen` are each an attribute and an effect. Each picker offers only its own kind, so the editor never mixes them up; these pages always say which one they mean.
:::

## Fighting Input Actions

| Action | Id | Input tag |
| --- | --- | --- |
| **Attack** | `es_attack` | `input.attack` |
| **Heavy Attack** | `es_attack_heavy` | `input.attack.heavy` |
| **Skill** | `es_skill` | `input.skill` |
| **Dodge** | `es_dodge` | `input.dodge` |
| **Block** | `es_block` | `input.block` |
| **Interact** | `es_interact` | `input.interact` |
| **Confirm** | `es_confirm` | `input.confirm` |
| **Cancel** | `es_cancel` | `input.cancel` |

None is bound to a key, and **Default Controls** binds none of them: bind them in a context of your own, as `my_combat` binds the left button to **Attack**. While the action is held, its tag is held down on the body the player steers, and abilities granted with that exact tag start as it goes down ([Granting and Activation](../abilities/granting-and-activation.md#input-tags)). The actions themselves are on [Input Actions](../../movement/input/input-actions.md#input-tags).

## The Health Bar

| Built-in | What it is |
| --- | --- |
| UI `es:health_bar` | A bar with the numbers on it, reading the health of the entity it is shown on: Minecraft's health, which `es:health` follows on a body with an **Ability System** |
| Prefab `es:health_bar` | That UI on a **World UI** facing the camera, 2.45 blocks above the feet (over a player-sized head), drawn through walls |
| UI `es:target_circle` | A white disc with a rim, coloured by the component's tint. Not about health |

Mount the bar over any living thing, vanilla mobs included:

```
/es mount @e[type=zombie] hud es:health_bar additive
```

`hud` is the name the mount goes by and `additive` leaves the zombie exactly as it was. Take it off with `/es unmount @e[type=zombie] hud`. A bar mounted on a zombie is gone when the zombie is. Other bars (a boss bar, your own HUD) are on [Vanilla Health and Damage](../vanilla-health-and-damage.md).

## Example: Being Stunned

A built-in effect on yourself, straight from the chat. Wear `my_character`, with `my_combo` on the left click ([Your First Combo](../combos/first-combo.md); `my_attack` if you skipped the combo section). Its **Asset Tags** hold `ability.attack`.

1. `/es effect apply @s stun`. The chat answers `applied 'es:stun' to … — no parameters passed: each it reads is its default, or 0`.
2. For one second the body neither walks nor jumps, even with **W** held or **Space** pressed, and the left button swings nothing. Then it walks on, and the next click swings.
3. Turn on **F3 + E** (or open `/es debugger` and double-click your **Ability System**) and apply it again. While it lasts, the **Ability System** lines read:

   | Section | Reads |
   | --- | --- |
   | **Effects** | `es:stun  0.25s left of 1s` (counting down), then `grants state.cc.stunned, state.movement_stopped` |
   | **Abilities** | `my_combo  — blocked by an effect  [input.attack]`, and the same for every other ability tagged with one of the five tags below (`my_dodge`) |
   | **Tags** | `state.cc.stunned` and `state.movement_stopped` |
   | **Blocked ability tags** | `ability.attack (except ability.behavior.usable_while_cc)  by an effect`, and the same for `ability.block`, `ability.dodge`, `ability.parry`, `ability.skill` |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/stun-self.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/stun-self.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/stun-self.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/stun-self.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Walking with <b>F3 + E</b> on, <code>/es effect apply @s stun</code>: the body stops and a click swings nothing; the frame is held while the card lists <code>es:stun</code>, the blocked abilities and the five blocked tags. The stun ends, the body walks on, and the next click swings.</figcaption>
</figure>

The stun blocks and cancels abilities whose asset tags are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry`. An ability with none of these tags still starts while stunned: tag each ability with what it is. The command passes no parameters, so the stun always lasts its default second; a longer one is passed `data.duration` by whoever applies it ([Applying Effects in Scripts](../effects/applying.md#making-a-spec-first)). Every rule of the stun is on [Built-in Effects and Formulas](./effects.md#crowd-control).
