# Built-in Assets

What ES ships for the gameplay framework, ready to use or to copy: attribute sets, effects, formulas, standard tags, fighting input actions and a health bar. This page says where to find them and how to start your own from one; [Built-in Effects and Formulas](./effects.md) and [Built-in Tags](./tags.md) list them one by one.

## What Ships

| Kind | What | Listed on |
| --- | --- | --- |
| Attribute sets | 6: `es:vitals`, `es:combat` and `es:vanilla`, given to every **Ability System** by default; `es:stamina`, `es:mana`, `es:poise` to add | [Below](#attribute-sets) |
| Effects | 29: damage, healing, a cooldown, crowd controls, burning and poison, defensive states, poise, stamina and mana | [Built-in Effects and Formulas](./effects.md) |
| Formulas | 4: the damage formula, Minecraft's armour curve, and two that pass Minecraft's numbers through | [Built-in Effects and Formulas](./effects.md#formulas) |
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

Double-click a built-in effect or attribute set to open it read-only: its tab says **Read-only (built-in)**, and **Save** only tells you to use **Create Editable Copy**. A formula opens a box that describes it and lists the parameters it reads. The editor shows no display name or description for built-in effects and attributes: these pages are the reference.

<figure><img src="/assets/entitystudio/gameplay/registered-folder.webp" alt="Above: the Gameplay Effect page of the Resources panel on its registered folder, the 29 built-in effects as tiles, the right-click menu on es:poison with Copy highlighted. Below: the Copy Resource To dialog, Copy to global, Name es_poison_copy, Confirm and Cancel"><figcaption>Above, the <b>registered</b> folder of <b>Gameplay Effect</b>, right-clicked on <code>es:poison</code>. Below, the dialog <b>Copy</b> opens, set to make <code>es_poison_copy</code> in <b>global</b>.</figcaption></figure>

## Starting From a Built-in

A built-in cannot be edited. Copy it, change the copy, and point at the copy.

| Way | Steps |
| --- | --- |
| From the panel | Right-click the built-in → **Copy**. The **Copy Resource To** dialog asks **Copy to** (a library you can write to) and **Name** (`es_poison_copy` for `es:poison`: the colon becomes `_`). Confirm |
| From its tab | Open it, then **Create Editable Copy**: the same **Copy Resource To** dialog. The copy goes where you picked; double-click it there to edit it |

The copy's id is its file name. Everything that should use it has to name the copy: the ability's **Cost**, the ability set's **Effects**, the **Attribute Sets** list.

::: warning A file cannot stand in for a built-in
Built-ins are looked up before files. Saving your own file under a built-in's name does not change what `es:poison` does: give the copy its own name and point at it.
:::

Formulas cannot be copied: they are written in Java. To change how damage is worked out, make a **Calculation** asset of your own ([Calculations](../effects/calculations.md)).

## Attribute Sets

| Set | Given by default | Attributes: base (bounds) |
| --- | --- | --- |
| `es:vitals` | Yes | `es:max_health` 20 (at least 1); `es:health` 20 (0 to `es:max_health`) |
| `es:combat` | Yes | `es:attack_power` 1; `es:armor` 0; `es:armor_toughness` 0; `es:knockback_resistance` 0 (0 to 1); `es:attack_speed` 4; `es:move_speed` 1, a multiplier; `es:jump_height_scale` 1, a multiplier; `es:damage` and `es:healing`, meta |
| `es:vanilla` | Yes | 11 dials for Minecraft's own rules, each 1 by default (`es:vanilla_hurt_cooldown_ticks` 20). See [Vanilla Health and Damage](../vanilla-health-and-damage.md) |
| `es:stamina` | No | `es:max_stamina` 20 (at least 1); `es:stamina` 20 (0 to `es:max_stamina`); `es:stamina_regen` 4 a second; `es:stamina_regen_delay` 1 second |
| `es:mana` | No | `es:max_mana` 100 (at least 1); `es:mana` 100 (0 to `es:max_mana`); `es:mana_regen` 5 a second; `es:mana_regen_delay` 1 second |
| `es:poise` | No | `es:max_poise` 100; `es:poise` 100 (0 to `es:max_poise`); `es:poise_regen` 20 a second; `es:poise_regen_delay` 3 seconds |

Every other attribute is at least 0. The three extra sets come with no regeneration running: the `es:*_regen` attributes are rates that the regeneration effects read, and those effects go on through an ability set's **Effects** ([Granting and Activation](../abilities/granting-and-activation.md#ability-sets)). How sets are given, and why a copy of `es:vitals` added after it changes nothing, is on [Attributes and Attribute Sets](../attributes.md#giving-sets-to-a-body).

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

A built-in effect on yourself, straight from the chat. Wear `my_character`, with `my_attack` granted (its **Asset Tags** hold `ability.attack`).

1. `/es effect apply @s stun`. The chat answers `applied 'es:stun' to … — no parameters passed: each it reads is its default, or 0`.
2. For one second the body does not walk, and the left button swings nothing.
3. Open `/es debugger`, double-click your **Ability System**, and apply it again. While it lasts:

   | Section | Reads |
   | --- | --- |
   | **Effects** | `es:stun  0.40s left of 1s`, then `grants state.cc.stunned, state.movement_stopped` |
   | **Abilities** | `my_attack  — blocked by an effect` |
   | **Blocked ability tags** | `ability.attack (except ability.behavior.usable_while_cc)  by an effect`, and the same for `ability.block`, `ability.dodge`, `ability.parry`, `ability.skill` |

<!-- check: verify in game: during es:stun the body wearing my_character cannot walk (state.movement_stopped holds back Character Movement's input) and whether it can still jump -->

<!-- media: video, stun-self, about 15 s, the debugger window beside the game: /es effect apply @s stun, the body stops for a second, a left click does nothing, the Ability System tab shows es:stun counting down, my_attack blocked by an effect, and the Blocked ability tags lines; the stun ends and the next click swings -->

The stun blocks and cancels abilities whose asset tags are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry`. An ability with none of these tags still starts while stunned: tag each ability with what it is. The command passes no parameters, so the stun always lasts its default second; a longer one is passed `data.duration` by whoever applies it ([Applying Effects in Scripts](../effects/applying.md#making-a-spec-first)). Every rule of the stun is on [Built-in Effects and Formulas](./effects.md#crowd-control).
