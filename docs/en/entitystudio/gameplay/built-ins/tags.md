# Built-in Tags

The 131 standard tags ES declares: what each means, and which ones ES itself reads or writes. Most are only names, a shared vocabulary so that two mods that never heard of each other agree on what "stunned" or "an attack" is. What tags are and how conditions use them is on [Gameplay Tags](../tags.md).

There is no list of them in the **Tags** page: open the tag picker from any tag field. Each shows as `name [Short name]`, with its description and **Declared by es** on the right.

<figure><img src="/assets/entitystudio/gameplay/builtin-tag-tree.webp" alt="The Gameplay Tags picker opened from a field holding state.cc.stunned, everything under state unfolded: state.cc with its six children airborne, knocked_down, rooted, silenced, staggered and stunned; state.guard with blocking, broken and parry_window; state.regen_paused with mana, poise and stamina; and the rest of state's tags. stunned is selected, and beside the list: state.cc.stunned [Stunned], Cannot move or act., Declared by es"><figcaption>The picker opened from <b>Activation Blocked Tags</b> on <code>state.cc.stunned</code>, every tag under <code>state</code> unfolded.</figcaption></figure>

## What ES Itself Reads or Writes

Everything else on this page means something only because your abilities, effects and scripts use it.

| Tag | What ES does with it |
| --- | --- |
| `state.dead` | Added by the **Ability System** when the body dies. A body holding it starts no ability but one tagged `ability.death` |
| `state.dying` | Read at death: a dead body holding it stays in the world, up to 30 seconds, until the tag goes. For a death animation |
| `event.death` | Sent to a body with an **Ability System** as it dies: the killer as instigator, the killing blow as magnitude |
| `event.kill` | Sent to the killer, when it has an **Ability System**, as a body with an **Ability System** dies: the body that died as target. Killing a vanilla zombie sends neither event |
| `state.invulnerable` | Read on every hit: refused, except the void and `/kill`. Given by `es:invulnerable` |
| `state.movement_stopped` | Read by **Character Movement**: the body's own move input is held back. Given by the crowd controls |
| `state.ability_input_blocked` | Read by the **Ability System**: input tags start no ability. Abilities started by events or scripts still start |
| `state.poise_broken`, `event.poise.broken` | When `es:poise` reaches 0, the **Ability System** puts `es:poise_broken` on (which gives the tag) and sends the event |
| `ability.death` | The one kind of ability a dead body still starts |
| `ability.behavior.survives_death` | Not cancelled when **Clear On Death** clears the body at death |
| `ability.activate_fail.*` | Handed, with the reason, to Java code listening for refused activations |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Asset tags of Minecraft's own hits and heals, as the effects a body with an **Ability System** takes them as |
| `effect.remove_on_death` | Effects holding it come off at death, whatever else the death keeps |
| `input.confirm`, `input.cancel` | Read by target actors: confirm or cancel the aim ([Targeting](../targeting.md)) |
| `data.duration` | What an ability's **Cooldown Seconds** is passed under |
| `mover.*` | The movement's own tags, mirrored into the **Ability System** so ability and effect conditions can read them |

The built-in effects give and read more of them; the tables below say which. Death, the vanilla hit and `Clear On Death` are on [Vanilla Health and Damage](../vanilla-health-and-damage.md).

## The Roots

| Tag | Short name | Means |
| --- | --- | --- |
| `ability` | Ability | What an ability is: matched by cancel, block and interrupt rules |
| `state` | State | What a body is right now, held while an effect, a window or an ability holds it |
| `cooldown` | Cooldown | An ability is on cooldown while its cooldown tag is held |
| `event` | Event | Something that happened: sent to an ability system once, may start abilities, never held |
| `cue` | Cue | A look (sound, particles) played by tag |
| `data` | Data | The names of parameters: numbers passed into an effect by whoever applies it |
| `input` | Input | What was pressed, never what happened |
| `effect` | Effect | What an effect is: for immunity, removal and stacking |
| `team` | Team | A side |

Put your own under your own segment: `state.my.burning`, `cooldown.my.attack`. That is a convention, not a rule.

## State Tags

| Tag | Short name | Means | Used by ES |
| --- | --- | --- | --- |
| `state.dead` | Dead | Health reached zero, held from the moment it died | Framework, above |
| `state.dying` | Dying | Dead and still dying: the body stays until this goes | Framework, above |
| `state.invulnerable` | Invulnerable | Takes no damage, is not knocked back or up | Framework; given by `es:invulnerable`; `es:knockback`, `es:knockup`, `es:poise_damage` refuse it |
| `state.acting` | Acting | Doing a move or a skill: usually what an ability's **Activation Owned Tags** holds | Name only |
| `state.committed` | Committed | In the part of a move that cannot be cancelled | Name only |
| `state.casting` | Casting | Winding up or channelling a skill | Name only |
| `state.charging` | Charging | Holding a charge | Name only |
| `state.aiming` | Aiming | Aiming | Name only |
| `state.guard` | Guard | Any defensive state: a parent | Name only |
| `state.guard.blocking` | Blocking | Holding a block | Name only |
| `state.guard.parry_window` | Parry window | A blow landing now is parried | Name only |
| `state.guard.broken` | Guard broken | Cannot block for a while | Given by `es:guard_broken` |
| `state.cc` | Crowd control | Any crowd control: a parent. Ask it to cover every kind, a mod's own included | Read by `es:cc_immune`'s immunity |
| `state.cc.stunned` | Stunned | Cannot move or act | Given by `es:stun` |
| `state.cc.staggered` | Staggered | Reeling from a blow | Given by `es:stagger` |
| `state.cc.knocked_down` | Knocked down | Knocked to the ground | Given by `es:knockdown` |
| `state.cc.airborne` | Airborne | Knocked into the air | Given by `es:knockup` |
| `state.cc.rooted` | Rooted | Cannot move, can act | Given by `es:root` |
| `state.cc.silenced` | Silenced | Cannot use skills, can move and attack | Given by `es:silence` |
| `state.super_armor` | Super armour | Takes damage, but is neither interrupted nor staggered | Given by `es:super_armor`; refused by `es:stagger` and `es:knockback` only, see the warning on [Built-in Effects and Formulas](./effects.md#crowd-control) |
| `state.cc_immune` | Immune to control | No built-in crowd control lands | Given by `es:cc_immune`; every built-in crowd control refuses a body holding it, whatever put it there |
| `state.poise_broken` | Poise broken | Its poise was worn to 0 | Framework, above; `es:poise_damage` refuses it, `es:poise_regen` sleeps through it |
| `state.regen_paused` | Regeneration paused | A number waits before coming back: a parent | Name only |
| `state.regen_paused.poise` | Poise regeneration paused | | Given by `es:poise_regen_pause`; `es:poise_regen` sleeps through it |
| `state.regen_paused.stamina` | Stamina regeneration paused | | Given by `es:stamina_regen_pause`; `es:stamina_regen` sleeps through it |
| `state.regen_paused.mana` | Mana regeneration paused | | Given by `es:mana_regen_pause`; `es:mana_regen` sleeps through it |
| `state.movement_stopped` | Movement stopped | Cannot move itself; pushes, launches and gravity still move it | Framework, above; given by the crowd controls but `es:silence` |
| `state.ability_input_blocked` | Ability input blocked | A press starts no ability: a cutscene, a dialogue | Framework, above |
| `state.burning` | Burning | Burning | Given by `es:burning` |
| `state.poisoned` | Poisoned | Poisoned | Given by `es:poison` |
| `state.frozen` | Frozen | Frozen | Name only: nothing gives it |

`state.movement_stopped` holds back **Character Movement** only. A body Minecraft moves (a vanilla mob, a prefab worn as **Skin**) keeps moving.

## Ability Tags

What an ability is, for its **Asset Tags**.

| Tag | Short name | Means | Used by ES |
| --- | --- | --- | --- |
| `ability.attack` | Attack | A basic attack: a combo's swings | Blocked and cancelled by `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup` |
| `ability.attack.heavy` | Heavy attack | A heavy attack | As `ability.attack`, being its child |
| `ability.skill` | Skill | A move with a cooldown or a cost | As `ability.attack`, and by `es:silence` |
| `ability.skill.ultimate` | Ultimate | An ultimate | As `ability.skill` |
| `ability.dodge` | Dodge | A dodge | As `ability.attack` |
| `ability.block` | Block | A block | As `ability.attack`, and by `es:guard_broken` |
| `ability.parry` | Parry | An active parry | As `ability.block` |
| `ability.reaction` | Reaction | Any reaction to a blow: a parent, to cancel or block every reaction at once | Name only: the crowd controls leave reactions alone |
| `ability.reaction.hit` | Hit reaction | Reacting to a blow that got through: a flinch | Name only |
| `ability.reaction.blocked` | Block reaction | Reacting to a blow blocked | Name only |
| `ability.reaction.parry` | Parry follow-up | The move after a parry | Name only |
| `ability.death` | Death | A death ability | Framework, above |
| `ability.behavior` | Behavior | How rules treat an ability, beside what it is: a parent | Name only |
| `ability.behavior.usable_while_cc` | Usable while controlled | Neither blocked nor cancelled by a crowd control: a cleanse | Spared by every built-in crowd control (not by `es:guard_broken`) |
| `ability.behavior.survives_death` | Survives death | Not cancelled when its body dies | Framework, above |

### Activation Failures

Why an ability did not start. ES hands them to Java code that listens for refused activations ([Abilities and Cues in Java](../java/abilities.md)); a graph never sees them. In the game, the debugger shows the reason in words ([Debugging the Gameplay Framework](../debugging.md#_4-abilities)).

| Tag | Short name | Means |
| --- | --- | --- |
| `ability.activate_fail` | Activation failed | A parent |
| `ability.activate_fail.can_activate` | Refused by itself | The ability's own **Can Activate Ability** said no |
| `ability.activate_fail.cooldown` | On cooldown | On cooldown |
| `ability.activate_fail.cost` | Cannot pay | Cannot pay the cost |
| `ability.activate_fail.networking` | Not this side's | Not this copy's to start: it runs on the other side |
| `ability.activate_fail.tags_blocked` | Blocked by a tag | A tag blocks it: stunned, for one |
| `ability.activate_fail.tags_missing` | Missing a tag | A tag it needs is missing |
| `ability.activate_fail.interrupt_window` | Outside the window | What it would cancel is not in a window that lets it (combat chapter) |
| `ability.activate_fail.is_dead` | Dead | The body is dead, and this is no death ability |

## Event Tags

Sent to a body once; never held. An ability triggered by an event starts on it ([Triggers](../abilities/granting-and-activation.md#triggers)).

| Tag | Short name | Means | Sent by ES |
| --- | --- | --- | --- |
| `event.death` | Death | This body died | Yes, at the death of a body with an **Ability System** |
| `event.kill` | Kill | This body killed | Yes, to a killer with an **Ability System**, at the death of a body with one |
| `event.poise.broken` | Poise broken | Its poise ran out; the instigator broke it | Yes |
| `event.hit.taken` | Hit taken | A blow got through to this body | Only when an attack window names it (combat chapter) |
| `event.hit.landed` | Hit landed | This body's blow got through | Only when an attack window names it |
| `event.guard.blocked` | Blocked | This body blocked a blow | No |
| `event.guard.parried` | Parried | This body parried a blow | No |
| `event.guard.broken` | Guard broken | This body's guard was broken | No |
| `event.attack.blocked` | Attack blocked | This body's blow was blocked, told to the attacker | No |
| `event.attack.parried` | Attack parried | This body's blow was parried, told to the attacker | No |
| `event.ai` | AI sensed | What an AI's senses found: a parent | No |
| `event.ai.seen` | Seen | The AI saw something it looks for | No |
| `event.ai.heard` | Heard | The AI heard something it listens for | No |
| `event.ai.lost` | Lost | The AI lost what it was following | No |

::: info Names waiting for you
ES never sends the `event.guard.*`, `event.attack.*` or `event.ai.*` events, and sends `event.hit.*` only when an attack window says to. Send them yourself with **Send Gameplay Event To Actor**.
:::

## Input Tags

| Tag | Short name | Carried by | Read by ES |
| --- | --- | --- | --- |
| `input.attack` | Attack key | `es_attack` | |
| `input.attack.heavy` | Heavy attack key | `es_attack_heavy` | |
| `input.skill` | Skill key | `es_skill` | |
| `input.dodge` | Dodge key | `es_dodge` | |
| `input.block` | Block key | `es_block` | |
| `input.interact` | Interact key | `es_interact` | |
| `input.confirm` | Confirm | `es_confirm` | Target actors: confirms the aim |
| `input.cancel` | Cancel | `es_cancel` | Target actors: cancels it |

None of the actions is bound to a key ([Fighting Input Actions](./index.md#fighting-input-actions)). An ability granted with an input tag starts on that exact tag only: `input.attack.heavy` does not start an `input.attack` ability.

## Parameter Tags

The names numbers are passed under.

| Tag | Short name | Means | Read by |
| --- | --- | --- | --- |
| `data.damage` | Damage | How much damage | The Damage Formula, the Vanilla Armour Formula and Vanilla Damage Pass-Through; `es:burning`, `es:poison` |
| `data.healing` | Healing | How much healing | `es:healing`, Vanilla Healing Pass-Through |
| `data.knockup` | Knock-up height | How high a blow knocks its victim, blocks | `es:knockup` |
| `data.knockback` | Knockback | How far a blow shoves, in Minecraft's units (its melee is 0.4) | `es:knockback` |
| `data.cost` | Cost | How much a cost takes | `es:stamina_cost`, `es:mana_cost` |
| `data.duration` | Duration | How long, seconds | Every built-in effect with a set time; an ability's **Cooldown Seconds** is passed under it |
| `data.poise_damage` | Poise damage | How much poise a blow wears | `es:poise_damage` |

## Effect Tags

What an effect is, for its **Asset Tags**: what immunities, cleanses and removals ask for.

| Tag | Short name | Means | Used by ES |
| --- | --- | --- | --- |
| `effect.damage` | Damage | Deals damage | On `es:damage` |
| `effect.damage.vanilla` | Vanilla damage | Minecraft's own hit (a fall, lava, an arrow) as an effect | Framework, above |
| `effect.damage.unblockable` | Unblockable | Damage a guard does not stop | Name only |
| `effect.damage.physical` | Physical | Physical damage | Name only |
| `effect.damage.fire` | Fire | Fire damage | On `es:burning` |
| `effect.damage.frost` | Frost | Frost damage | Name only |
| `effect.damage.lightning` | Lightning | Lightning damage | Name only |
| `effect.damage.poison` | Poison | Poison damage | On `es:poison` |
| `effect.damage.magic` | Magic | Magic damage | Name only |
| `effect.healing` | Healing | Heals | On `es:healing` |
| `effect.healing.vanilla` | Vanilla healing | Minecraft's own healing as an effect | Framework, above |
| `effect.buff` | Buff | Good for whoever has it | On `es:invulnerable`, `es:super_armor`, `es:cc_immune` |
| `effect.debuff` | Debuff | Bad for whoever has it: what a cleanse removes | On the crowd controls, `es:knockback`, `es:burning`, `es:poison`, `es:guard_broken`, `es:poise_broken`; `es:cleanse` removes everything holding it |
| `effect.cost` | Cost | An ability's cost | Name only |
| `effect.cooldown` | Cooldown | An ability's cooldown | On `es:cooldown` |
| `effect.remove_on_death` | Removed on death | Taken off at death | Framework, above; on the crowd controls, `es:burning`, `es:poison`, `es:poise_broken` |

## Cue and Team Tags

| Tag | Short name | Means | Used by ES |
| --- | --- | --- | --- |
| `cue.hit` | Hit | A blow landing: sparks, a sound | Name only: no cue asset ships for it ([Gameplay Cues](../cues.md)) |
| `cue.hit.blocked` | Hit blocked | A blow blocked | Name only |
| `cue.hit.parried` | Hit parried | A blow parried | Name only |
| `team.friendly` | Friendly | The players' side and their allies' | One of the three standard sides; nobody is put on it by default |
| `team.monsters` | Monsters | Hostile to the friendly side | The same |
| `team.neutral` | Neutral | Neutral to both other sides, both ways | The same |

Sides and how they treat each other belong to the AI chapter.

## Movement Tags

Held by the body's **Character Movement**, and mirrored into its **Ability System**, so an ability can require `mover.is_on_ground` or an effect can sleep while `mover.is_swimming`. Each side's copy holds its own; they are never sent. What sets each one is on [Tags and Events](../../movement/moves/tags-and-events.md).

| Tag | Short name | Means |
| --- | --- | --- |
| `mover` | Movement | A parent |
| `mover.is_on_ground` | On ground | On the ground: the walking mode holds it |
| `mover.is_in_air` | In air | In the air: falling, flying and gliding hold it |
| `mover.is_falling` | Falling | Falling |
| `mover.is_flying` | Flying | Flying |
| `mover.is_swimming` | Swimming | Swimming |
| `mover.is_gliding` | Gliding | Gliding on a wing |
| `mover.is_climbing` | Climbing | Climbing a ladder, a vine or a scaffold |
| `mover.is_sprinting` | Sprinting | Sprinting |
| `mover.stance.is_crouching` | Crouching | Crouching |
| `mover.stance.is_prone` | Prone | Flat on the ground |
| `mover.stance.is_swimming` | Swimming Stroke | Lying flat in the water, swimming |
| `mover.anim_root_motion` | Root motion | Moved by an animation's root motion: a parent |
| `mover.anim_root_motion.montage` | Montage root motion | Moved by a montage's root motion |
| `mover.skip_vertical_anim_root_motion` | Skip vertical root motion | Root motion that overrides everything leaves the vertical alone |
| `mover.disable_landing` | Landing disabled | Falling does not land while this is held |

## Short Names From Mods

A mod gives its own tags a short name and a description in its language file, under `es.tag.<name>` and `es.tag.<name>.desc`:

```json
"es.tag.state.mymod.frenzy": "Frenzy",
"es.tag.state.mymod.frenzy.desc": "Attacks faster, takes more damage."
```

The picker then shows `state.mymod.frenzy [Frenzy]` and the description. Declaring the tag itself is on [Gameplay Tags](../tags.md#tag-tables) and [Tags, Attributes and Effects in Java](../java/effects.md#declaring).
