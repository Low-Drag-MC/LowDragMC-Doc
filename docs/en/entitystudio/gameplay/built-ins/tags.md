# Built-in Tags

The 131 standard tags ES declares, one by one: what each means, what ES itself does with it, who gives or sends it, who reads it, and an example. They are the names to use in your own abilities, effects and scripts whenever one of them says what you mean. Why there is a standard, how to name tags of your own and how conditions use them is on [Gameplay Tags](../tags.md#the-standard).

There is no list of them in the **Tags** page: open the tag picker from any tag field. Each shows as `name [Short name]`, with its description and **Declared by es** on the right.

<figure><img src="/assets/entitystudio/gameplay/builtin-tag-tree.webp" alt="The Gameplay Tags picker opened from a field holding state.cc.stunned, everything under state unfolded: state.cc with its six children airborne, knocked_down, rooted, silenced, staggered and stunned; state.guard with blocking, broken and parry_window; state.regen_paused with mana, poise and stamina; and the rest of state's tags. stunned is selected, and beside the list: state.cc.stunned [Stunned], Cannot move or act., Declared by es"><figcaption>The picker opened from <b>Activation Blocked Tags</b> on <code>state.cc.stunned</code>, every tag under <code>state</code> unfolded.</figcaption></figure>

## Reading the Tables

Each tag is shown as the picker shows it: `state.cc.stunned` [Stunned]. The **ES** column says how much the framework itself has to do with it:

| ES column | Means |
| --- | --- |
| Name only | ES's code never reads or writes it. It means what this page says because the standard says so: use it for that, and for nothing else |
| Adds / Sends | The framework puts the tag on the body, or sends the event, by itself |
| Reads | The framework behaves differently while a body holds it |
| Built-in effects | Only the built-in effects give it or check it. Your own effects can do the same, and should if they mean the same thing |

The tags ES gives or sends by itself are never yours to give by hand: `state.dead`, `event.death`, `event.kill`, `event.poise.broken`, `ability.activate_fail.*`, `effect.damage.vanilla`, `effect.healing.vanilla`, the `mover.*` tags. Every other one is yours to put on, by the means its **Given by** column lists.

## What ES Itself Reads, Writes or Sends

The framework's own rules, in one place. Everything else on this page means something because the built-in effects, your assets and other mods use it.

| Tag | What ES does with it |
| --- | --- |
| `state.dead` | Added by the **Ability System** when the body dies. A body holding it starts no ability but one tagged `ability.death` |
| `state.dying` | Read at death: a dead body holding it stays in the world, up to 30 seconds, until the tag goes |
| `event.death`, `event.kill` | `event.death` to a dying body with an **Ability System**; `event.kill` to its killer, if the killer has one, whatever it killed |
| `state.invulnerable` | Read on every hit: refused, except the void and `/kill`. Effects' knockback and knock-up are refused too |
| `state.super_armor` | Read by the built-in controls, by **Knock Back Target** and **Knock Up Target**, and by the body's knockback resistance, held at full while the tag is on |
| `state.movement_stopped` | Read by **Character Movement**: the body's own move input is held back |
| `state.ability_input_blocked` | Read by the **Ability System**: key presses start no ability |
| `state.poise_broken`, `event.poise.broken` | When `es:poise` reaches 0, the **Ability System** puts its **Poise Break Effect** on (`es:poise_broken` unless another is named; it gives the tag) and sends the event |
| `ability.death` | The one kind of ability a dead body still starts |
| `ability.behavior.survives_death` | Not cancelled when **Clear On Death** clears the body at death |
| `ability.activate_fail.*` | Handed, with the reason, to Java code listening for refused activations |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Added to the **Incoming Damage Effect** or **Incoming Healing Effect**, for that one application, when the hurt or heal did not come from ES, whichever effect the row names |
| `effect.remove_on_death` | Effects holding it come off at death, whatever else the death keeps |
| `input.confirm`, `input.cancel` | While a target actor waits, the press confirms or cancels it ([Targeting](../targeting.md)) |
| `data.duration` | What an ability's **Cooldown Seconds** is passed under |
| `data.damage`, `data.healing` | What every hit (an effect's, a script's, Minecraft's) or a Minecraft heal is passed into the **Incoming Damage Effect** or **Incoming Healing Effect** under |
| `team.friendly`, `team.monsters`, `team.neutral` | How the three sides take each other, in Java's team table |
| `mover.*` | The movement's own tags, mirrored into the **Ability System** so ability and effect conditions can read them |

Death, the vanilla hit and **Clear On Death** are on [Vanilla Health and Damage](../vanilla-health-and-damage.md); the built-in effects on [Built-in Effects and Formulas](./effects.md).

## The Roots

Each root says one kind of thing; a root itself is rarely put on anything: use the tags under it.

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `ability` [Ability] | What an ability is: matched by cancel, block and interrupt rules | Name only | An ability's **Asset Tags** | **Cancel Abilities With Tag** and **Block Abilities With Tag** of abilities, the same rows of effects, an **Interruptible Window**'s **Interruptible By** | A fireball's **Asset Tags** hold `ability.skill` |
| `state` [State] | What a body is right now, held while an effect, a window or an ability holds it | Name only | Effects, **Tag Window**s, an ability's **Activation Owned Tags** | Ability and effect conditions, scripts | "Not while controlled" is **Activation Blocked Tags** `state.cc` |
| `cooldown` [Cooldown] | An ability is on cooldown while its cooldown tag is held | Reads: an ability whose cooldown tag is held does not start | The cooldown effect, while it lasts | The cooldown check, **Get Cooldown Time Remaining** | A fireball's **Cooldown Tags**: `cooldown.my.fireball` |
| `event` [Event] | Something that happened: sent to an **Ability System** once, may start abilities, never held | Name only | ES, attack windows, **Send Gameplay Event To Actor** | **Ability Triggers**, combo graph links, **Wait Gameplay Event** | A hit reaction is triggered by `event.hit.taken` |
| `input` [Input] | What was pressed, never what happened | Reads: an input action going down tells the **Ability System** its tags | Input actions' **Input Tags**; **Press Input Tag** in a script | A grant row's **Input Tags**, combo graph links | The attack combo's grant lists `input.attack` |
| `effect` [Effect] | What an effect is: for immunity, removal and stacking | Name only | An effect's **Tags This Effect Has (Asset Tags)** | **Immunity to Other Effects**, **Remove Other Effects**, **Remove Active Effects With Tags** | Your freeze carries `effect.debuff`, so a cleanse removes it |
| `data` [Data] | The names of parameters: numbers passed into an effect by whoever applies it | Some read: see [Parameter Tags](#parameter-tags) | The **Parameters** rows of attack windows, combo moves, costs and ability sets; **Set Effect Parameter** in a script | An effect's numbers set to come from a parameter | `es:damage` with `data.damage` 8 |
| `cue` [Cue] | A look (sound, particles) played by tag | Reads: cues are played by their tag | Effects, abilities, montages, scripts | Gameplay cue assets | [Gameplay Cues](../cues.md) |
| `team` [Team] | A side | Reads: how sides take each other | **Set Team**, an **AI Controller**'s **Team** | AI perception, "hostile or friendly" checks | A boss on `team.monsters` |
| `mover` [Movement] | What the movement says a body is doing | Adds | The movement, by its mode and stance | The movement itself, **Body Shape**; ability and effect conditions, triggers | See [Movement Tags](#movement-tags) |

## State Tags

What a body is right now. Held while something holds it, counted, and gone when the last holder lets go.

### Life and Death

| Tag | Means | ES | Given or sent by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.dead` [Dead] | Health reached zero, held from the moment it died | Adds it at death, on the server, told to everyone. Reads it: the body starts no ability but one tagged `ability.death`; others are refused with `ability.activate_fail.is_dead` | The **Ability System** | Activation checks, your AI's conditions | An AI whose target holds `state.dead` picks another target |
| `state.dying` [Dying] | Dead and still dying: the body stays until this goes | Reads it: a dead body holding it stays in the world, up to 30 s past Minecraft's one-second fall | You: usually a death ability's **Activation Owned Tags** | The removal of dead bodies | A death ability owns `state.dying` while its 3-second fall plays; it ends, and the body goes |
| `event.death` [Death] | This body died. Instigator: the killer. Magnitude: the killing blow | Sends it, on the server, to a dying body with an **Ability System**, after **Clear On Death** and `state.dead` | The **Ability System** | A death ability's **Ability Triggers** | A death ability: **Asset Tags** `ability.death`, triggered by `event.death` |
| `event.kill` [Kill] | This body killed. Target: the body that died. Magnitude: the killing blow | Sends it to the killer's **Ability System**, when the killer has one, on the server. Killing a vanilla zombie sends the killer `event.kill`; the zombie, with no **Ability System**, gets no `event.death` | The **Ability System** | A passive's **Ability Triggers** | Heal on kill: an ability triggered by `event.kill` applies `es:healing` with `data.healing` 4 |

A death ability triggered by one of these must run on the server: **Server Initiated** or **Server Only** ([Triggers](../abilities/granting-and-activation.md#triggers)).

### Doing Something

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.acting` [Acting] | Doing a move or a skill | Name only | An ability's **Activation Owned Tags** | Input scripts, an AI waiting for the move to end | Every attack and skill owns `state.acting`; the AI waits for it to go before its next move |
| `state.committed` [Committed] | In the part of a move that cannot be cancelled. A parent: a move set's own parts go under it (`state.committed.mymod.slash`) | Name only | A combo move's **Committed Tags** ([Combos](../combos/index.md)), a **Tag Window** | Abilities waiting the move out | A dodge's **Activation Blocked Tags** hold `state.committed`: no dodging out of a swing's commit |
| `state.casting` [Casting] | Winding up or channelling a skill | Name only | An ability's **Activation Owned Tags**; `es:timed_state` with **Add Granted Tag** for a set time | Ability conditions | A fireball owns `state.casting` while it winds up; a dash blocked by it cannot cut the cast |
| `state.charging` [Charging] | Holding a charge | Name only | A **Tag Window** over the charge | Combo links, ability conditions | A heavy swing's charge loop holds `state.charging`; a combo link requires it |
| `state.aiming` [Aiming] | Aiming | Name only | An aiming ability's **Activation Owned Tags**, a movement modifier's **Gameplay Tags** | Animation, movement, conditions | A bow's draw owns `state.aiming`; the blueprint plays the aim pose while it is held |

### Guard

ES ships no block or parry of its own: these are the names yours should hold.

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.guard` [Guard] | Any defensive state: a parent | Name only | Its children | "Is it defending at all", in one question | |
| `state.guard.blocking` [Blocking] | Holding a block | Name only | A block ability's **Activation Owned Tags** | Your hit script, a stamina pause, a HUD | A block ability owns `state.guard.blocking`; the script that takes a blow sees it and blocks |
| `state.guard.parry_window` [Parry window] | A blow landing now is parried | Name only | A **Tag Window** at the start of a block, or on a parry montage | Your hit script | A 0.2 s **Tag Window** at the start of the block |
| `state.guard.broken` [Guard broken] | Cannot block for a while | Built-in effects: `es:guard_broken` gives it, and blocks and cancels abilities under `ability.block` and `ability.parry` while it lasts (1.5 s unless given `data.duration`) | `es:guard_broken` | Block abilities' conditions | A heavy blow breaks a guard: attack window effect `es:guard_broken`, `data.duration` 2 |

### Crowd Control

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.cc` [Crowd control] | Any crowd control: a parent. Ask it to cover every kind, a mod's own included | Built-in effects: `es:cc_immune` refuses any effect that grants a tag under it | The built-in controls give tags under it; so should yours | **Activation Blocked Tags**, immunity | A break-free skill's **Activation Required Tags**: `state.cc` |
| `state.cc.stunned` [Stunned] | Cannot move or act | Built-in effects: `es:stun` gives it with `state.movement_stopped`, and blocks and cancels attacks, skills, dodges, blocks and parries (1 s unless given `data.duration`) | `es:stun` | Conditions, AI | Attack window effect `es:stun`, `data.duration` 1.5 |
| `state.cc.staggered` [Staggered] | Reeling from a blow | Built-in effects: `es:stagger`, as the stun but 0.5 s | `es:stagger`; a hit-reaction ability's **Activation Owned Tags** | Conditions | A hit reaction owns `state.cc.staggered` while its flinch plays |
| `state.cc.knocked_down` [Knocked down] | Knocked to the ground | Built-in effects: `es:knockdown`, as the stun but 1.5 s | `es:knockdown` | Conditions, AI | An AI waits out `state.cc.knocked_down` before closing in |
| `state.cc.airborne` [Airborne] | Knocked into the air, open to blows that follow it up | Built-in effects: `es:knockup` throws the body `data.knockup` blocks up and holds this for exactly the flight; refused by `state.invulnerable` | `es:knockup` | Follow-up attacks, the thrown body's own conditions | A juggle ability asks its target **Has Matching Gameplay Tag** `state.cc.airborne`. A combo link's **Required Tags** are the attacker's own, not the target's: they cannot ask this of the target |
| `state.cc.rooted` [Rooted] | Cannot move, can act | Built-in effects: `es:root` gives it with `state.movement_stopped` and blocks nothing (2 s unless given `data.duration`) | `es:root` | Movement, conditions | |
| `state.cc.silenced` [Silenced] | Cannot use skills, can move and attack | Built-in effects: `es:silence` blocks and cancels abilities under `ability.skill` only (3 s unless given `data.duration`) | `es:silence` | Conditions | |
| `state.movement_stopped` [Movement stopped] | Cannot move itself; pushes, launches and gravity still move it | Reads it: the body's own move input (walking, jumping, crouching, path following) is held back while it is held. Only on a body with ES movement: a vanilla mob or a prefab worn as **Skin** keeps moving | The stun, stagger, knock-down, knock-up and root; yours too | **Character Movement** | An ultimate's **Activation Owned Tags**: the caster stands still while it plays |
| `state.ability_input_blocked` [Ability input blocked] | A press starts no ability: a cutscene, a dialogue | Reads it: key presses (input tags and input ids) start and tell nothing; releases still go through; abilities started by events and scripts still start | You: an effect, or **Add Loose Gameplay Tag** on the server with **Should Replicate** | The **Ability System** | Hold it from a dialogue's start to its end |

### Defence

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.super_armor` [Super armour] | Takes damage, but no built-in crowd control lands and blows do not push it | Built-in effects: the six controls and `es:knockback` do not land on a body holding it; **Knock Back Target** and **Knock Up Target** leave it where it is, the rest of their effect landing. Reads it: its knockback resistance is held at full, so a mob's or player's blow, an arrow, a Punch bow, a script's **Apply Damage** or **Knock Back** do not push it; an explosion still does. Poise is still worn | `es:super_armor`, a **Tag Window** | The controls and `es:knockback` as they land, the knock components, the knockback resistance | A **Tag Window** `state.super_armor` over a heavy swing's commit: it is not knocked out of it |
| `state.cc_immune` [Immune to control] | No built-in crowd control lands | Built-in effects: every built-in control refuses a body holding it, whatever put it there. `es:cc_immune` also refuses any other effect granting a tag under `state.cc` | `es:cc_immune`, your own effect, a loose tag | The controls, as they land | One second of immunity after getting up: apply `es:cc_immune` with `data.duration` 1 |
| `state.invulnerable` [Invulnerable] | Takes no damage, is not knocked back or up | Reads it: every hit is refused, except the void and `/kill`; effects' knockback and knock-up are refused. Crowd control still lands | `es:invulnerable`, a **Tag Window**, your own effect | The hit, the shove, the throw; `es:poise_damage` | A dodge's invulnerable frames: a **Tag Window** `state.invulnerable` on the dodge montage |

::: info Super armour answers for the built-ins only
A crowd control, force or move of your own (a freeze effect, a launch from a script, a queued move) does not ask for `state.super_armor` by itself: give it the check. A control already on the body when super armour comes stays.
:::

### Poise and Regeneration

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.poise_broken` [Poise broken] | Its poise was worn to 0. The state alone: it stops no movement and cancels no ability | Adds it: when `es:poise` reaches 0, ES puts the **Ability System**'s **Poise Break Effect** on (`es:poise_broken`, 3 s, unless another is named), which gives the tag; as it ends, poise is full again. A break that cannot go on (refused, or already broken by something else) refills poise at once and sends nothing | ES, through the **Poise Break Effect** | `es:poise_damage` (not worn while broken), `es:poise_regen` (sleeps), your break abilities, AI, damage bonuses | A finisher may only start on a target holding `state.poise_broken` |
| `state.regen_paused` [Regeneration paused] | A number waits a moment before coming back: a parent | Name only | Its children | The built-in regenerations, through the children | |
| `state.regen_paused.poise` [Poise regeneration paused] | Poise waits before coming back | Built-in effects: held by `es:poise_regen_pause` for `es:poise_regen_delay` seconds; `es:poise_regen` adds nothing meanwhile | `es:poise_damage` puts the pause on | `es:poise_regen` | |
| `state.regen_paused.stamina` [Stamina regeneration paused] | Stamina waits before coming back | Built-in effects: held by `es:stamina_regen_pause` for `es:stamina_regen_delay` seconds; `es:stamina_regen` adds nothing meanwhile | `es:stamina_cost`; your own stamina-spending effect, with `es:stamina_regen_pause` in its **Apply Additional Effects** | `es:stamina_regen` | A sprint that drains stamina puts `es:stamina_regen_pause` on as a follow-up |
| `state.regen_paused.mana` [Mana regeneration paused] | Mana waits before coming back | Built-in effects: held by `es:mana_regen_pause` for `es:mana_regen_delay` seconds | `es:mana_cost` | `es:mana_regen` | |

The poise, stamina and mana sets and their regeneration are on [Attributes and Attribute Sets](../attributes.md) and [Built-in Effects and Formulas](./effects.md).

### Conditions

| Tag | Means | ES | Given by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `state.burning` [Burning] | On fire | Built-in effects: given by `es:burning` | `es:burning` | Effect conditions, calculations | Double damage against burning targets: a damage line with **Only When** → **Target Has** `state.burning` |
| `state.poisoned` [Poisoned] | Poisoned | Built-in effects: given by `es:poison` | `es:poison`, `my_poison` | Cleanse abilities, conditions | An antidote ability requires `state.poisoned` |
| `state.frozen` [Frozen] | Frozen | Name only: no built-in effect gives it | Your own freeze effect | | Your freeze grants `state.frozen` and carries `effect.debuff` |

## Ability Tags

What an ability is, for its **Asset Tags**. Tag every ability with what it is: the built-in crowd controls stop abilities by these tags, and an ability with none of them is not stopped.

| Tag | Means | ES | Read by | Example |
| --- | --- | --- | --- | --- |
| `ability.attack` [Attack] | A basic attack: a combo's swings | Built-in effects: blocked and cancelled by `es:stun`, `es:stagger`, `es:knockdown`, `es:knockup` | Cancel and block rows, interruptible windows | `my_attack`'s and `my_combo`'s **Asset Tags** |
| `ability.attack.heavy` [Heavy attack] | A heavy attack | As `ability.attack`, being under it | The same | |
| `ability.skill` [Skill] | A move with a cooldown or a cost | As `ability.attack`, and by `es:silence` | The same | A fireball |
| `ability.skill.ultimate` [Ultimate] | An ultimate | As `ability.skill` | The same | |
| `ability.dodge` [Dodge] | A dodge | As `ability.attack` | The same | `my_dodge`'s **Asset Tags** |
| `ability.block` [Block] | A block | As `ability.attack`, and by `es:guard_broken` | The same | |
| `ability.parry` [Parry] | An active parry | As `ability.block` | The same | |
| `ability.reaction` [Reaction] | Any reaction to a blow: a parent, to cancel or block every reaction at once | Name only: the built-in controls leave reactions alone | Cancel and block rows | A heavy swing's **Block Abilities With Tag** `ability.reaction`: no flinch while it swings |
| `ability.reaction.hit` [Hit reaction] | Reacting to a blow that got through: a flinch, a knockback | Name only | The same | A flinch triggered by `event.hit.taken` |
| `ability.reaction.blocked` [Block reaction] | Reacting to a blow blocked | Name only | The same | Triggered by `event.guard.blocked` |
| `ability.reaction.parry` [Parry follow-up] | The move after a parry | Name only | The same | Triggered by `event.guard.parried` |
| `ability.death` [Death] | A death ability | Reads it: the only kind a dead body still starts | Activation checks | **Asset Tags** `ability.death`, **Ability Triggers** `event.death` |

### Behaviour

How rules treat an ability, beside what it is, never instead of it: a break-free stays `ability.skill` and adds a behaviour.

| Tag | Means | ES | Read by | Example |
| --- | --- | --- | --- | --- |
| `ability.behavior` [Behavior] | A parent | Name only | | |
| `ability.behavior.usable_while_cc` [Usable while controlled] | Neither blocked nor cancelled by a crowd control | Built-in effects: every built-in control (the silence included) lists it in its **Except**. `es:guard_broken` does not | The **Except** rows of **Block Abilities with Tags** and **Cancel Abilities with Tags** | A break-free: **Asset Tags** `ability.skill` and `ability.behavior.usable_while_cc` |
| `ability.behavior.survives_death` [Survives death] | Not cancelled when its body dies | Reads it: with **Clear On Death** on, death cancels every running ability but these | Death | Last words that keep playing as the body falls |

### Activation Failures

Why an ability did not start. ES hands the reason to Java code that listens for refused activations ([Abilities and Cues in Java](../java/abilities.md)); a graph never sees them. In the game, the debugger shows the reason in words ([Debugging the Gameplay Framework](../debugging.md#_4-abilities)). Each is filled in by ES; Java can change which tag each reason uses.

| Tag | Means | Example |
| --- | --- | --- |
| `ability.activate_fail` [Activation failed] | A parent | |
| `ability.activate_fail.can_activate` [Refused by itself] | The ability's own **Can Activate Ability** said no | |
| `ability.activate_fail.cooldown` [On cooldown] | On cooldown | Flash "on cooldown" over the skill's icon |
| `ability.activate_fail.cost` [Cannot pay] | Cannot pay the cost | Play a "not enough stamina" sound |
| `ability.activate_fail.networking` [Not this side's] | Not this copy's to start: it runs on the other side | |
| `ability.activate_fail.tags_blocked` [Blocked by a tag] | A tag blocks it: stunned, for one | |
| `ability.activate_fail.tags_missing` [Missing a tag] | A tag it needs is missing | |
| `ability.activate_fail.interrupt_window` [Outside the window] | What it would cancel is not in a window that lets it ([Combos](../combos/index.md)) | |
| `ability.activate_fail.is_dead` [Dead] | The body is dead, and this is no death ability | |

## Event Tags

Sent to a body once; never held. An ability triggered by an event starts on it ([Triggers](../abilities/granting-and-activation.md#triggers)); **Wait Gameplay Event** waits for one. `event.death` and `event.kill` are under [Life and Death](#life-and-death).

| Tag | Means | ES | Sent by | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `event.hit.taken` [Hit taken] | A blow got through to this body | Name only | An attack window whose **Event To Target** names it, on every hit | Hit reactions' **Ability Triggers** | **Event To Target** `event.hit.taken`; the flinch is triggered by it |
| `event.hit.landed` [Hit landed] | This body's blow got through | Name only | An attack window whose **Event To Attacker** names it | Passives, combo counters | "Stamina back on a hit": a passive triggered by `event.hit.landed` |
| `event.guard.blocked` [Blocked] | This body blocked a blow | Name only | Your guard, with **Send Gameplay Event To Actor** | Block reactions | |
| `event.guard.parried` [Parried] | This body parried a blow | Name only | Your guard | Parry follow-ups | |
| `event.guard.broken` [Guard broken] | This body's guard was broken | Name only | Your guard | Guard-break reactions | |
| `event.attack.blocked` [Attack blocked] | This body's blow was blocked: told to the attacker | Name only | Your guard | The attacker's recoil | |
| `event.attack.parried` [Attack parried] | This body's blow was parried: told to the attacker | Name only | Your guard | The attacker's stagger | A recoil ability triggered by `event.attack.parried` plays the recoil and applies `es:stagger` to itself |
| `event.poise.broken` [Poise broken] | Its poise ran out. Instigator: whoever broke it | Sends it, on the server, the moment `es:poise` reaches 0 | The **Ability System** | Break abilities: a stagger, a finisher's opening | An ability triggered by `event.poise.broken` plays a long stagger |
| `event.ai` [AI sensed] | What an AI's senses found: a parent | Name only | Your perception script | State tree transitions | |
| `event.ai.seen` [Seen] | The AI saw something it looks for | Name only | Your perception script | State tree transitions | |
| `event.ai.heard` [Heard] | The AI heard something it listens for | Name only | Your perception script | State tree transitions | |
| `event.ai.lost` [Lost] | The AI lost what it was following | Name only | Your perception script | State tree transitions | |

::: info Names waiting for you
ES never sends the `event.guard.*`, `event.attack.*` or `event.ai.*` events, and sends `event.hit.*` only when an attack window says to. Send them yourself with **Send Gameplay Event To Actor**, under these names, so every reaction anyone makes can be triggered by them.
:::

## Input Tags

What was pressed. An input action going down tells the body its player steers which tags it carries, and abilities granted with that exact tag start ([Granting and Activation](../abilities/granting-and-activation.md#input-tags)). An AI or a script presses one with **Press Input Tag**.

| Tag | Means | Carried by | ES | Example |
| --- | --- | --- | --- | --- |
| `input.attack` [Attack key] | The attack key | `es_attack` | Reads, as every input tag | The attack combo's grant lists `input.attack` |
| `input.attack.heavy` [Heavy attack key] | The heavy attack key | `es_attack_heavy` | The same | A grant listening for `input.attack` does not start on it: input tags match exactly |
| `input.skill` [Skill key] | The skill key. A game with several names its own under it | `es_skill` | The same | Four skill keys: `input.skill.1` … `input.skill.4` |
| `input.dodge` [Dodge key] | The dodge key | `es_dodge` | The same | `my_dodge`'s grant lists `input.dodge` |
| `input.block` [Block key] | The block key | `es_block` | The same; on release, a running block is told, which **Wait Input Release** hears | A held block: the grant lists `input.block`, the ability ends after **Wait Input Release** |
| `input.interact` [Interact key] | The interact key | `es_interact` | The same | |
| `input.confirm` [Confirm] | Confirm: a target, a choice | `es_confirm` | Reads: while a target actor waits, the press confirms it and starts nothing else. Otherwise an ordinary input tag | Place a ground target with the key bound to **Confirm** |
| `input.cancel` [Cancel] | Cancel: a target, a choice | `es_cancel` | Reads: the same, cancelling | |

None of the actions is bound to a key ([Fighting Input Actions](./index.md#fighting-input-actions)). While a body holds `state.ability_input_blocked`, no press reaches an ability.

## Parameter Tags

The names numbers are passed into an effect under. Each built-in effect that reads one has a default for when nobody passes it. Where parameters are given: the **Parameters** rows of an attack window's effects, a combo move's **Cost** and **Start Effects**, an ability's **Cost** and **Additional Costs**, an ability set's **Effects**; **Set Effect Parameter** in a script.

| Tag | Means | Read by (when not given) | Example |
| --- | --- | --- | --- |
| `data.damage` [Damage] | How much damage | `es:damage`'s formula (the attacker's `es:attack_power`); `es:burning` and `es:poison`, as they land and each second (1); the **Vanilla Armour Formula** and **Vanilla Damage Pass-Through**. Every hit on a body with an **Ability System** (an effect's, a script's, Minecraft's) arrives under it into the **Incoming Damage Effect** | Attack window: `es:damage`, `data.damage` 8 |
| `data.healing` [Healing] | How much healing | `es:healing` (nothing healed); **Vanilla Healing Pass-Through**. A Minecraft heal arrives under it into the **Incoming Healing Effect** | A heal: `es:healing`, `data.healing` 6 |
| `data.knockup` [Knock-up height] | How high a blow knocks its victim, in blocks | `es:knockup` (1.5), which also works out the airborne time from it | A launcher: `es:knockup`, `data.knockup` 3 |
| `data.knockback` [Knockback] | How far a blow shoves, in Minecraft's units: its own melee is 0.4 | `es:knockback` (0.4) | A heavy blow: `es:knockback`, `data.knockback` 1.2 |
| `data.cost` [Cost] | How much a cost takes | `es:stamina_cost`, `es:mana_cost` (nothing taken, and the log says so once); your own cost effects | A fireball: **Cost** `es:mana_cost`, `data.cost` 30 |
| `data.duration` [Duration] | How long, in seconds | Every built-in effect with a set time: `es:cooldown` (1), `es:timed_state` (1), `es:stun` (1), `es:stagger` (0.5), `es:knockdown` (1.5), `es:root` (2), `es:silence` (3), `es:burning` (4), `es:poison` (6), `es:invulnerable` (1), `es:super_armor` (1), `es:cc_immune` (2), `es:guard_broken` (1.5), `es:poise_broken` (3). An ability's **Cooldown Seconds** is passed under it | A two-second stun: `es:stun`, `data.duration` 2 |
| `data.poise_damage` [Poise damage] | How much poise a blow wears | `es:poise_damage` (10). Not on a body holding `state.invulnerable`; on one in super armour all the same. A body without `es:poise` has none to wear | Attack window: `es:poise_damage`, `data.poise_damage` 25 |

Each parameter goes to its own effect only: a blow with `es:damage` (`data.damage` 6) and `es:poison` (`data.damage` 1) passes 6 to one and 1 to the other. How parameters work: [Modifiers and Magnitudes](../effects/modifiers.md#parameters).

## Effect Tags

What an effect is, for its asset tags (**Tags This Effect Has (Asset Tags)**): what immunities, cleanses and removals ask for. Tag your own effects the same way, so the same rules catch them.

| Tag | Means | ES | On | Read by | Example |
| --- | --- | --- | --- | --- | --- |
| `effect.damage` [Damage] | Deals damage | Name only | `es:damage` | Immunities, removals | Immune to all damage: **Effect Tag Query** `any(effect.damage)` |
| `effect.damage.vanilla` [Vanilla damage] | A hit no effect or script dealt (a fall, lava, an arrow, another mod's) | Adds it: every hit on a body with an **Ability System** goes through its **Incoming Damage Effect**; on a hit like this, that one application carries the tag, whichever effect the row names. An ES effect's or script's hit never does | The **Incoming Damage Effect**, for that application | Filters that leave Minecraft's hits out | Immune to Minecraft's damage: an immunity on `any(effect.damage.vanilla)` |
| `effect.damage.unblockable` [Unblockable] | Damage a guard does not stop | Name only | Yours, or an attack window's **Attack Tags** | Your guard | |
| `effect.damage.physical` [Physical] | Physical damage | Name only | Yours | Immunities, resistances | |
| `effect.damage.fire` [Fire] | Fire damage | Name only | `es:burning` | Immunities, resistances | Immune to fire: an immunity on `any(effect.damage.fire)`, which refuses `es:burning` too |
| `effect.damage.frost` [Frost] | Frost damage | Name only | Yours | Immunities, resistances | |
| `effect.damage.lightning` [Lightning] | Lightning damage | Name only | Yours | Immunities, resistances | |
| `effect.damage.poison` [Poison] | Poison damage | Name only | `es:poison` | Immunities, resistances | |
| `effect.damage.magic` [Magic] | Magic damage | Name only | Yours | Immunities, resistances | |
| `effect.healing` [Healing] | Heals | Name only | `es:healing` | Immunities, removals | |
| `effect.healing.vanilla` [Vanilla healing] | Minecraft's own healing (regeneration, a potion) as an effect | Adds it, as `effect.damage.vanilla` for heals: every Minecraft heal goes through the **Incoming Healing Effect** with the tag | The **Incoming Healing Effect**, for that application | Filters | |
| `effect.buff` [Buff] | Good for whoever has it: what a dispel removes | Name only | `es:invulnerable`, `es:super_armor`, `es:cc_immune` | Your dispel | A dispel: **Remove Other Effects**, **Effect Tag Query** `any(effect.buff)` |
| `effect.debuff` [Debuff] | Bad for whoever has it: what a cleanse removes | Built-in effects: `es:cleanse` removes every effect holding it | The six controls, `es:knockback`, `es:burning`, `es:poison`, `es:guard_broken`, `es:poise_broken` | `es:cleanse` | `my_poison` carries `effect.debuff`, so `es:cleanse` removes it |
| `effect.cost` [Cost] | An ability's cost | Name only | `es:stamina_cost`, `es:mana_cost`, and yours | Queries for costs | |
| `effect.cooldown` [Cooldown] | An ability's cooldown | Name only | `es:cooldown` | **Remove Active Effects With Tags** | Reset every cooldown: remove effects with `effect.cooldown` |
| `effect.remove_on_death` [Removed on death] | Taken off at death | Reads it: effects holding it come off as the body dies, whatever else the death keeps | The six controls, `es:burning`, `es:poison`, `es:poise_broken` | Death | |

::: tip The vanilla tags are added to the incoming effects
A hit or heal that did not come from ES carries `effect.damage.vanilla` or `effect.healing.vanilla` on that one application of the body's **Incoming Damage Effect** or **Incoming Healing Effect**, whether the row is empty or names an effect of yours: filters on those tags see Minecraft's hits either way. Every ES hit goes through the same **Incoming Damage Effect** without the tag, so the tag is how to tell the two apart.
:::

## Cue and Team Tags

| Tag | Means | ES | Given or used by | Example |
| --- | --- | --- | --- | --- |
| `cue.hit` [Hit] | A blow landing: sparks, a sound | Name only: no cue asset ships for it ([Gameplay Cues](../cues.md)) | Attack windows, abilities | `my_hit_cue` answers `cue.hit` |
| `cue.hit.blocked` [Hit blocked] | A blow blocked | Name only | Your guard | A cue asset of yours for `cue.hit.blocked.mymod` |
| `cue.hit.parried` [Hit parried] | A blow parried | Name only | Your guard | |
| `team.friendly` [Friendly] | The players' side and their allies' | Reads: one of the three standard sides. Nobody is put on it by default | **Set Team**, an **AI Controller**'s **Team** | Put the players and their summons on `team.friendly` |
| `team.monsters` [Monsters] | Hostile to the friendly side | The same | The same | A boss on `team.monsters` |
| `team.neutral` [Neutral] | Neutral to both other sides, both ways | The same | The same | |

How sides take each other belongs to the AI chapter.

## Movement Tags

Held by the body's **Character Movement**, and mirrored into its **Ability System**, so an ability can require `mover.is_on_ground` or an effect can sleep while `mover.is_swimming`. ES adds them all: never give them by hand. Each side's copy holds its own; they are never sent. What sets each one is on [Tags and Events](../../movement/moves/tags-and-events.md).

| Tag | Means | Given by | Read by | Example |
| --- | --- | --- | --- | --- |
| `mover` [Movement] | A parent | | | |
| `mover.is_on_ground` [On ground] | On the ground | The walking mode | The jump (a mode without it cannot jump), path following, your conditions | A ground slam's **Activation Required Tags** |
| `mover.is_in_air` [In air] | In the air | Falling, flying, gliding | The movement, your conditions | An air attack's **Activation Required Tags** |
| `mover.is_falling` [Falling] | Falling | Falling | The movement, path following | |
| `mover.is_flying` [Flying] | Flying | Flying | The movement, path following | |
| `mover.is_swimming` [Swimming] | In the swimming mode, wading and treading water included | Swimming | The movement, path following | A skill's **Activation Blocked Tags**: no casting in water |
| `mover.is_gliding` [Gliding] | Gliding on a wing | Gliding | The movement, **Body Shape** | |
| `mover.is_climbing` [Climbing] | On a ladder, a vine or a scaffold | Climbing | The movement, path following | |
| `mover.is_sprinting` [Sprinting] | Sprinting | The legs | Your conditions, animation | A sprint attack's **Activation Required Tags** |
| `mover.stance.is_crouching` [Crouching] | Crouching | The legs | **Body Shape**, the movement | |
| `mover.stance.is_prone` [Prone] | Flat on the ground | The legs | **Body Shape** | |
| `mover.stance.is_swimming` [Swimming Stroke] | Lying flat in the water, swimming | The legs | **Body Shape** | |
| `mover.anim_root_motion` [Root motion] | Moved by an animation's root motion: a parent, never held itself | | The movement | |
| `mover.anim_root_motion.montage` [Montage root motion] | Moved by a montage's root motion | The montage's travel | The movement | |
| `mover.skip_vertical_anim_root_motion` [Skip vertical root motion] | Root motion leaves the height to the mode, so gravity keeps pulling | Falling, gliding | The montage height rule | |
| `mover.disable_landing` [Landing disabled] | Falling does not land while this is held | Nothing by default: a layered move or a modifier you tag with it | The falling mode's landing | An air combo's layered move carries it, so the body stays in the air mode |

::: warning `mover.disable_landing` only counts from the movement
The landing reads the tags the movement itself holds: a mode, a running layered move or modifier. Granted by an effect or a **Tag Window**, the tag sits on the **Ability System** and the body lands all the same.
:::

## Short Names From Mods

A mod gives its own tags a short name and a description in its language file, under `es.tag.<name>` and `es.tag.<name>.desc`:

```json
"es.tag.state.mymod.frenzy": "Frenzy",
"es.tag.state.mymod.frenzy.desc": "Attacks faster, takes more damage."
```

The picker then shows `state.mymod.frenzy [Frenzy]` and the description. Naming a tag of your own is on [Naming Your Own](../tags.md#naming-your-own); declaring it on [Gameplay Tags](../tags.md#tag-tables) and [Tags, Attributes and Effects in Java](../java/effects.md#declaring).
