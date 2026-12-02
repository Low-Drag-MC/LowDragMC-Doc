# Gameplay Tags

A gameplay tag is a dotted name, such as `state.cc.stunned`, that says something about a body or an asset in a way every rule can ask about. This page explains what tags are for and how they work with attributes and effects, the standard names ES ships and how to name your own, tag tables, the tag picker, conditions written over tags, and the nodes that read and change them. Every standard tag, one by one, is on [Built-in Tags](./built-ins/tags.md).

## Why Tags

Most rules in a fight are a question: may the body swing now? May this stun land? May the poison keep ticking? Asking "is the effect `es:stun` on the body?" would tie every rule to one asset, and a stun someone else makes would slip through all of them. ES asks a name instead:

- Whatever stuns a body gives it the tag `state.cc.stunned`, for as long as the stun lasts.
- Whatever cares asks for `state.cc.stunned`, or for `state.cc` to mean any kind of control.

Neither side needs to know the other. A stun from another mod stops your swing; your immunity keeps out its stun. That only works when everybody uses the same names, which is why ES ships a [standard](#the-standard) and this chapter asks you to use it.

Tags do four jobs:

| Job | Example | Where the tag is | Lasts |
| --- | --- | --- | --- |
| What a body is now | `state.cc.stunned`, `cooldown.my.attack`, `mover.is_in_air` | On the body, counted | While an effect, a running ability, an animation window or the movement holds it |
| What an asset is | `ability.attack` on a swing, `effect.debuff` on a poison | On an ability or an effect, in its **Asset Tags** | As long as the asset says so |
| What happened | `event.death`, `event.hit.taken` | Sent once to one body's **Ability System**, with who did it and how much | Never held: delivered and gone |
| A name for something else | `input.attack` (a key), `data.damage` (a number), `cue.hit` (a look), `team.monsters` (a side) | Wherever that thing is named | |

A held tag is a lamp that stays lit while something keeps it on. An event is a bell that rings once: there is nothing to take off afterwards.

::: tip `data.damage` or `effect.damage`?
`data.damage` names a number: "how much damage", filled in by whoever applies an effect and read by the damage formula. `effect.damage` labels an effect: "this effect deals damage", for immunities, removals and queries to find it by. One names a value, the other sorts assets.
:::

## Tags, Attributes and Effects

Three parts work together. Effects are what change things; tags and attributes are what they change.

| Part | Is | Example | Changed by | Read by |
| --- | --- | --- | --- | --- |
| Attribute | A number of the body | `es:health` 20, `es:armor` 4 | Effects only | Formulas, costs, health bars, scripts |
| Tag | A name the body holds, or an asset carries | `state.poisoned` | Effects that grant it, running abilities, animation windows, the movement, scripts | Abilities, effects, AI, combo links, scripts |
| Effect | A template put on a body: it changes attributes, grants tags, blocks or cancels abilities | `es:stun`, `my_poison` | Applied by abilities, attack windows, scripts, commands | |

```mermaid
flowchart LR
    AP["Effect applied"] --> AT["Attributes change"]
    AP --> TG["Body holds tags"]
    TG --> AB["Abilities start or not"]
    TG --> EF["Effects land or not"]
    TG --> AI["AI and scripts decide"]
    AB --> AP
```

An effect changes numbers through attributes and states through tags. Abilities, the AI and other effects make their decisions by the tags. Attributes are on [Attributes and Attribute Sets](./attributes.md); effects on [Effects](./effects/index.md).

### One Stun, Start to Finish

The built-in `es:stun`, applied by a blow, shows every part at work.

| # | What happens | Through |
| --- | --- | --- |
| 1 | The stun is turned away if the body holds `state.super_armor` or `state.cc_immune`, or has `es:cc_immune` on | The stun's own condition: **Require Tags to Apply/Continue This Effect**, **Block (Application)** `state.super_armor`, `state.cc_immune`. `es:cc_immune`'s **Immunity to Other Effects** refuses anything that grants a tag under `state.cc` |
| 2 | For one second (or the `data.duration` it was given), the body holds `state.cc.stunned` and `state.movement_stopped` | **Grant Tags to Target Actor** |
| 3 | **Character Movement** holds the body's own movement input back: it stands, though pushes and gravity still move it | ES reads `state.movement_stopped` |
| 4 | Abilities whose **Asset Tags** are under `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block` or `ability.parry` cannot start; the running ones are cancelled as it lands. An ability that also carries `ability.behavior.usable_while_cc` is spared | **Block Abilities with Tags**, **Cancel Abilities with Tags**, each with **Except** `ability.behavior.usable_while_cc` |
| 5 | Everything else that asks for `state.cc` or `state.cc.stunned` sees it: your abilities' **Activation Blocked Tags**, an AI's condition, a script | The tag |
| 6 | `es:cleanse` removes it, and so does death | Its asset tags `effect.debuff` and `effect.remove_on_death` |
| 7 | Stunned again, the clock starts over; the time does not add up | Its stacking |

The stun never names your swing, and your swing never names the stun. Try it on yourself in [Example: Being Stunned](./built-ins/index.md#example-being-stunned).

## What a Tag Is

| | |
| --- | --- |
| Name | Lower-case letters, digits, `_` and `-`, in parts joined by dots: `state.cc.stunned`. No spaces, no empty part (two dots together, a dot at either end). Capitals typed into a tag table are saved in lower case |
| Parents | `state.cc.stunned` sits under `state.cc`, which sits under `state`. A body holding `state.cc.stunned` counts as holding all three: a rule asking for `state.cc` is met by every kind of crowd control |
| One way only | A body holding `state` does not hold `state.cc.stunned` |
| Exact checks | A few checks ignore the parents and want the tag itself: they say so (**Exact Match**, `anyExact`, and an ability's **Input Tags**) |
| Exists | The moment something names it. Declaring it in a tag table only gives it a comment and a place in the picker: an undeclared tag still matches, counts and saves |
| Count | A body holds a tag a number of times. Two effects granting `state.poisoned` hold it twice; it goes when the last of them lets go |

## The Standard

ES ships 131 standard tags: a shared vocabulary for what bodies are, what abilities and effects are, what happened, what was pressed. **Use them.** When the standard has a name for what you mean, that name is the one to use, so that your assets work with the built-in effects, with each other, and with other mods:

- Your stun gives `state.cc.stunned` (or simply is `es:stun`): every immunity to control keeps it out, every cleanse removes it, every "not while stunned" rule holds against it.
- Your swing carries `ability.attack`: every built-in crowd control stops it, from any mod.
- Your debuff carries `effect.debuff`: `es:cleanse` removes it with all the others.

A few of these tags the framework itself reads or writes (`state.dead`, `state.invulnerable`, `state.movement_stopped`…), the built-in effects give and check more, and the rest are names that mean what the standard says because everybody uses them that way. Each one, with who gives it, who reads it and an example, is on [Built-in Tags](./built-ins/tags.md).

### The Roots

Each root says one kind of thing. The root tells a reader what a rule is about: a rule on `ability.*` is about what an ability is, one on `state.*` about the body's state right now.

| Root | Says | Kind | Put there by | ES's own, for example |
| --- | --- | --- | --- | --- |
| `ability.*` | What an ability is | Label | An ability's **Asset Tags** | `ability.attack`, `ability.dodge`, `ability.skill` |
| `state.*` | What a body is right now | Held | Effects, animation windows, a running ability's **Activation Owned Tags** | `state.dead`, `state.cc.stunned`, `state.poisoned` |
| `cooldown.*` | What a body is cooling down from | Held | The cooldown effect, while it lasts | (yours: `cooldown.my.attack`) |
| `event.*` | What happened | Sent | ES, attack windows, **Send Gameplay Event To Actor** | `event.death`, `event.kill` |
| `input.*` | Which key was pressed: never what happened | Name | Input actions' **Input Tags** | `input.attack`, `input.dodge` |
| `effect.*` | What an effect is | Label | An effect's **Tags This Effect Has (Asset Tags)** | `effect.damage`, `effect.debuff`, `effect.remove_on_death` |
| `data.*` | The name of a number handed to an effect | Name | Whoever applies the effect: the **Parameters** rows | `data.damage`, `data.duration` |
| `cue.*` | A look and sound to play | Name | Effects, abilities, montages | `cue.hit` |
| `team.*` | A side | Name | **Set Team**, an **AI Controller**'s **Team** | `team.friendly`, `team.monsters` |
| `mover.*` | What the movement says the body is doing | Held | The movement itself: never give these by hand | `mover.is_in_air`, `mover.is_swimming` |

### Naming Your Own

When nothing in the standard means what you need, make your own tag, by these rules:

| # | Rule | Yes | No |
| --- | --- | --- | --- |
| 1 | Lower case, digits, `_` and `-`, parts joined by dots. ES enforces this | `state.cc.knocked_down` | `state..cc` |
| 2 | Start with the root for the kind of thing it says | `state.mymod.frenzy` for a state | `mymod.frenzy` |
| 3 | A standard name carries no mod or character name. Yours go under a part of your own, right after the root | `cooldown.my.fireball`, `state.mymod.frenzy` | `cooldown.fireball`: the next mod's fireball shares your cooldown |
| 4 | Pick the word by the root: a state is a condition (`blocking`, `stunned`, `dead`), an event is what happened (`blocked`, `parried`, `death`), an input is an action (`attack`, `dodge`). Pressing block and blocking a blow are two names | `input.block` pressed, `state.guard.blocking` held up, `event.guard.blocked` a blow stopped | One tag for all three |
| 5 | To narrow a standard name, go under it, not beside it: whatever asks for the standard name still finds yours | `cue.hit.blocked.mymod`, `state.committed.mymod.slash`, `ability.block.mymod.held`, `effect.debuff.mymod.bleed`, `input.skill.1` | `cue.mymod.block_hit` (nothing asking for `cue.hit.blocked` finds it) |
| 6 | When the standard has a name for it, use the standard one | `state.cc.stunned` | `state.mymod.stunned` |

`my` in this chapter's examples is your own part: `cooldown.my.attack`, `cooldown.my.dash`. These are conventions, not rules ES checks: a tag named any other way works the same. Chapter 6's `my.aiming` is one ([Example: `my_tags`](#example-my-tags)).

Declare your tags in a [tag table](#tag-tables), each with a comment, so they show in the picker with what they mean. A mod gives them a short name and a description in its language file ([Short Names From Mods](./built-ins/tags.md#short-names-from-mods)).

### Not in the Standard Yet

| Missing | Today |
| --- | --- |
| A freeze | `state.frozen` is a name only: no built-in effect gives it. Give it from an effect of your own, tagged `effect.debuff` so a cleanse removes it |
| A guard | ES has no built-in block or parry. `state.guard.*`, `event.guard.*`, `event.attack.*`, `cue.hit.blocked` and `cue.hit.parried` are the names your guard should use; `es:guard_broken` is the one built-in piece |
| AI senses as events | `event.ai.seen`, `.heard`, `.lost` are names: ES's **AI Perception** does not send them, a script of yours does |
| Hit events | `event.hit.taken` and `event.hit.landed` are sent only when an attack window's **Event To Target** or **Event To Attacker** names them |
| Looks | No cue asset ships for `cue.hit` or its children: nothing plays until you make one ([Gameplay Cues](./cues.md)) |
| Why an ability failed, in a graph | The `ability.activate_fail.*` reasons reach Java code only |
| Cost and damage kinds | `effect.damage.physical`, `.frost`, `.lightning`, `.magic` and `.unblockable` are on no built-in effect: they are for yours. `effect.cost` is on the built-in costs `es:stamina_cost` and `es:mana_cost` only |
| Sides | Nobody is put on `team.friendly`, `team.monsters` or `team.neutral` by default |

## The Standard at Work

The common jobs, done with the standard names. Each links to the page with the full detail.

### Cooldowns

| You want | Do | Why it works |
| --- | --- | --- |
| A cooldown | On the ability (or a combo move, see [Combos](./combos/index.md)): **Cooldown Seconds** 0.5 and **Cooldown Tags** `cooldown.my.attack` | When the ability commits (a combo move: as the move starts), ES applies `es:cooldown`, which holds your tag for that many seconds (passed to it as `data.duration`). The ability cannot start while the body holds one of its cooldown tags |
| Two abilities on one cooldown | Give both the same cooldown tag | The tag is the cooldown, whichever ability put it on |
| Every cooldown reset at once | **Remove Active Effects With Tags** `effect.cooldown` | `es:cooldown` carries `effect.cooldown`. A **Custom Cooldown Effect** of yours does only if you tag it so |
| The time left | **Get Cooldown Time Remaining** in the ability. The debugger lists each cooldown with the tags it holds | |

A cooldown with seconds and no tag does nothing at all. See [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#cooldowns).

### Costs

| You want | Do | Why it works |
| --- | --- | --- |
| A stamina or mana cost | **Cost** `es:stamina_cost` (or `es:mana_cost`), **Parameters** `data.cost` 4 | It takes 4 off and holds `state.regen_paused.stamina` for `es:stamina_regen_delay` seconds: `es:stamina_regen` adds nothing meanwhile |
| To know the body could not pay | Java hears the refusal with `ability.activate_fail.cost` | |
| A cost of your own: charges, ammunition | An instant effect taking `data.cost` off that attribute ([Modifiers and Magnitudes](./effects/modifiers.md)), tagged `effect.cost` | |
| Your own stamina spending to pause regeneration | Put `es:stamina_regen_pause` in its **Apply Additional Effects** | That is what gives `state.regen_paused.stamina` |

See [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#costs).

### Crowd Control

| Effect | Holds | Body stops moving | Blocks and cancels abilities under |
| --- | --- | --- | --- |
| `es:stun` | `state.cc.stunned` | Yes | `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry` |
| `es:stagger` | `state.cc.staggered` | Yes | The same |
| `es:knockdown` | `state.cc.knocked_down` | Yes | The same |
| `es:knockup` | `state.cc.airborne`, for as long as the throw lasts | Yes | The same. Does not land on a body holding `state.invulnerable` |
| `es:root` | `state.cc.rooted` | Yes | Nothing: a rooted body still acts |
| `es:silence` | `state.cc.silenced` | No | `ability.skill` only: it walks and attacks |

All six are refused by a body holding `state.cc_immune` or `state.super_armor`, are removed by `es:cleanse` and at death, and spare abilities tagged `ability.behavior.usable_while_cc`. An ability tagged only as a reaction (`ability.reaction.*`) or a death (`ability.death`) is never blocked by them. How long each lasts and what else it does: [Built-in Effects and Formulas](./built-ins/effects.md).

| You want | Do |
| --- | --- |
| A stun to stop an ability | Tag the ability with what it is: `ability.attack`, `ability.skill`… An ability with none of the five tags still starts while stunned |
| An ability usable while stunned (a break-free) | **Asset Tags** `ability.skill` and `ability.behavior.usable_while_cc`: still a skill, spared by every built-in control |
| "Cannot cast while controlled" on an ability of yours | **Activation Blocked Tags** `state.cc`: every kind, another mod's included |
| A moment of immunity after getting up | Apply `es:cc_immune` with `data.duration` 1 |
| No flinch during a heavy swing | The swing's **Block Abilities With Tag** `ability.reaction` |

**A crowd control of your own** (a sleep, say) should behave like the built-in ones. The quickest way is to copy `es:stun` ([Starting From a Built-in](./built-ins/index.md#starting-from-a-built-in)) and change what it grants (`state.cc.mymod.asleep`): the copy keeps every rule above. Built from scratch, it needs the components listed on [A Control of Your Own](./built-ins/recommended-usage.md#a-control-of-your-own): a tag under `state.cc`, the asset tags `effect.debuff` and `effect.remove_on_death`, **Block (Application)** `state.super_armor` and `state.cc_immune`, and the five ability tags blocked and cancelled with the `ability.behavior.usable_while_cc` exception.

### Defence and Cleansing

| You want | Do | What it does |
| --- | --- | --- |
| Super armour through a heavy swing | A **Tag Window** `state.super_armor` over the swing, or apply `es:super_armor` | Damage is still taken and poise still worn. No built-in control lands (`es:stun`, `es:stagger`, `es:knockdown`, `es:knockup`, `es:root`, `es:silence`), nor `es:knockback`; **Knock Back Target** and **Knock Up Target** on any effect leave the body where it is, the rest of the effect landing. Pushes that count knockback resistance (a mob's blow, an arrow, a script's **Apply Damage** or **Knock Back**) move it no more; an explosion still does. Checked as each effect lands: a stun already on stays. Controls and pushes of your own check the tag themselves |
| Invulnerable frames on a dodge | A **Tag Window** `state.invulnerable` on the dodge montage, or apply `es:invulnerable` | Every hit is refused (the void and `/kill` aside); effects' knockback and knock-up are refused; poise is not worn. Crowd control still lands: add `state.cc_immune` for that |
| Immune to control | Hold `state.cc_immune` from anything, or apply `es:cc_immune` | Every built-in control is refused. `es:cc_immune` also refuses any other effect that grants a tag under `state.cc` |
| A heavy blow that breaks a guard | Attack window effect `es:guard_broken`, `data.duration` 2 | The target holds `state.guard.broken`; abilities under `ability.block` and `ability.parry` are blocked and cancelled |
| A cleanse | Apply `es:cleanse` | Removes every effect whose asset tags hold `effect.debuff`: the built-in controls, burning, poison, a broken guard, broken poise, and every debuff of yours tagged so |
| A dispel | No built-in: an instant effect with **Remove Other Effects**, **Effect Tag Query** `any(effect.buff)` | `es:invulnerable`, `es:super_armor` and `es:cc_immune` carry `effect.buff` |

A **Tag Window** is the window on an animation's timeline that holds a tag while the playhead is inside: [Combat and Gameplay Windows](../animation/clips/notifies.md#combat-and-gameplay-windows).

### Damage Kinds

| You want | Do |
| --- | --- |
| To say what a blow is | Tag every damage effect of yours `effect.damage`, or a kind under it: `effect.damage.fire`, `.frost`, `.lightning`, `.poison`, `.magic`, `.physical`. `es:damage` carries `effect.damage`; `es:burning` carries `effect.damage.fire`, `es:poison` `effect.damage.poison` |
| Immunity to fire | A lasting effect with **Immunity to Other Effects**, **Effect Tag Query** `any(effect.damage.fire)`. It refuses `es:burning` as well |
| Immunity to Minecraft's own hits | The same with `any(effect.damage.vanilla)`: every hit no effect or script dealt runs the body's **Incoming Damage Effect** with that tag added, whatever the row names (see [Effect Tags](./built-ins/tags.md#effect-tags)) |
| Immunity to all damage | `any(effect.damage)`: `es:damage`, Minecraft's hits, burning, poison and every damage effect of yours tagged under it |
| More damage against burning targets | A second line on the damage effect whose **Only When** → **Target Has** is `state.burning` ([Modifiers and Magnitudes](./effects/modifiers.md#only-when)), or **Has Captured Tag** in a calculation |

### Reactions, Death and Breaks

Events start abilities: an ability whose **Ability Triggers** row names the event starts when the body is sent it ([Triggers](./abilities/granting-and-activation.md#triggers)).

| You want | Do |
| --- | --- |
| A flinch when hit | The attack window's **Event To Target** `event.hit.taken`. A reaction ability: **Asset Tags** `ability.reaction.hit`, **Ability Triggers** `event.hit.taken` |
| A reward for landing a hit | **Event To Attacker** `event.hit.landed`; a passive ability triggered by it |
| A death animation | A death ability: **Asset Tags** `ability.death`, **Ability Triggers** `event.death`, **Activation Owned Tags** `state.dying`, **Net Execution Policy** **Server Initiated** or **Server Only**. A dead body starts nothing else, and stays in the world until `state.dying` goes (30 s at most) |
| A heal on each kill | An ability triggered by `event.kill` that applies `es:healing` with `data.healing` |
| A stagger when poise breaks | An ability triggered by `event.poise.broken` that applies `es:stagger` to its own body. ES only puts the **Ability System**'s **Poise Break Effect** on (`es:poise_broken` unless another is named, holding `state.poise_broken`): it stops nothing by itself |
| A guard of your own | The block ability owns `state.guard.blocking`; a **Tag Window** `state.guard.parry_window` opens its first moment. When a blow is stopped, send `event.guard.blocked` to the defender and `event.attack.blocked` to the attacker with **Send Gameplay Event To Actor**; `event.guard.parried` and `event.attack.parried` for a parry |

Death in full: [Vanilla Health and Damage](./vanilla-health-and-damage.md#death).

### Input

| You want | Do |
| --- | --- |
| A key that starts an ability | Bind the key to an input action in your input context. The action's **Input Tags** carry `input.attack` (the built-in **Attack** action already does). The grant's row lists `input.attack` in its **Input Tags** |
| Several skill keys | `input.skill.1`, `input.skill.2`… under `input.skill`, each on its own action and grant. Input tags match exactly: a grant must name the very tag |
| No abilities from keys during a cutscene | Hold `state.ability_input_blocked` on the body: added on the server with **Should Replicate**, since presses are read on the player's own game. Releases still go through; abilities started by events and scripts still start |
| A confirm and a cancel for aiming | Bind `es_confirm` and `es_cancel`: while a target actor waits, `input.confirm` confirms and `input.cancel` cancels, and nothing else starts |
| One key, one path | A key whose action carries a tag needs no script sending an event or pressing an input id as well: the ability would hear it twice |

See [Granting and Activation](./abilities/granting-and-activation.md#input-tags).

### Movement in Conditions

The movement's own tags are mirrored into the **Ability System**, so any condition can ask them.

| You want | Do |
| --- | --- |
| An attack only in the air | **Activation Required Tags** `mover.is_in_air` |
| No casting while swimming | **Activation Blocked Tags** `mover.is_swimming` |
| A sprint attack | **Activation Required Tags** `mover.is_sprinting` |
| To stand still during an ultimate | **Activation Owned Tags** `state.movement_stopped` |
| Not to land during an air combo | A layered move or a movement modifier carrying `mover.disable_landing`. Not an effect or a **Tag Window**: the landing reads only the movement's own tags ([Added Tags](../movement/moves/tags-and-events.md#added-tags)) |

## Tag Tables

A tag table declares tags: their names and a comment for each. It lives on its own tab of the Resources panel, **Tags**, not under **Gameplay Abilities**.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/tag-table.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/tag-table.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/tag-table.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/tag-table.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_tags</code> made and given its three rows (the last two filled in at speed), then <b>Save</b>. In <code>my_attack</code>, a new <b>Cooldown Tags</b> row's picker searched for <code>my</code>: the three are there, each with its comment and <b>Declared by library</b>.</figcaption>
</figure>

1. **Resources** → **Tags**, and pick your own folder (**global**, or one you added).
2. Right-click empty space → **Add a New Resource**. Right-click it → **Rename**.
3. Double-click it: it opens in a tab of its own, with **Save** and its status (**Saved**, **Unsaved changes**) at the top.

| Row | What it does | Pitfall |
| --- | --- | --- |
| **Tags** | One row per tag the table declares; **+** adds a row. Parents come with their children: declaring `state.my.burning` declares `state.my` and `state` | |
| **Tag** | The name, typed: this is where a tag is created | A name that is not well formed (a space, a trailing dot) is refused as you type |
| **Comment** | What the tag is for. Shown beside it wherever it is offered | |
| **Redirects** | Folded. Old names, and what each now loads as | Renaming a row writes one for you |
| **From** | The old name, typed: nothing declares it any more | |
| **To** | The tag it loads as, picked | |

| Rule | |
| --- | --- |
| Saving | Declares the table's tags at once: no restart. A dedicated server reads every table when it starts |
| Renaming a tag | Edit its **Tag** and save: a redirect from the old name is written, so assets that named it keep working |
| A blank or malformed row | Left out when saved |
| Several tables | All count. Split them by topic as you like |
| ES's own tags | Have no table in the **Tags** tab: browse them in the picker |

Name the rows by [Naming Your Own](#naming-your-own), and write a comment that says what holding the tag means: the comment is what the next person sees in the picker.

## The Tag Picker

Every tag field opens the same picker.

<figure><img src="/assets/entitystudio/gameplay/tag-picker.webp" alt="The Gameplay Tags picker opened from a field holding state.cc.stunned: the tree unfolded down to state.cc, stunned [Stunned] selected, the panel beside it saying state.cc.stunned [Stunned], Cannot move or act., Declared by es, and the name field with Use below"><figcaption>The picker opened from a field holding <code>state.cc.stunned</code>: the tree unfolded to it, the row selected, its description and <b>Declared by es</b> beside the list, the name field and <b>Use</b> below.</figcaption></figure>

| Part | |
| --- | --- |
| The tree | Every declared tag, folded by its dots. A parent is a row too, and can be picked: `state.cc` means any crowd control |
| A row | The tag's last part, with its short name in brackets when it has one: `stunned [Stunned]` |
| **None** | The first row: empties the field |
| Search | Finds tags by name or by short name. A well-formed name nobody declared is offered as `my.thing (undeclared)` |
| The panel beside the list | The tag in full, its description or comment (**No comment.** when there is none), and **Declared by** what declared it: `es` for ES's own, `library` for one of your tag tables. On the list's right, or its left when the picker is near the right edge of the screen |
| The name field | Follows the selected row. Type over it for a name no table declares yet; **Enter** or **Use** chooses it |
| Choosing | Double-click a row, or **Enter** |

In a list of tags, such as an ability's **Asset Tags**, **+** adds the placeholder `new.tag` (then `new.tag2`…): click it to pick the tag you mean. A placeholder left in a list is a real tag, so pick or remove it.

Before typing a new name, search the picker for the idea ("stun", "block", "cost"): the standard tag is usually there, with its description.

## Conditions on Tags

Wherever a rule asks about a body's tags, it is made of the same three parts:

| Part | Passes when | Empty |
| --- | --- | --- |
| All of | The body holds every tag listed (parents count) | Requires nothing |
| None of | The body holds none of them | Forbids nothing |
| A query | The body's tags match the expression | No condition |

| Where | Whose tags | All of | None of | Query |
| --- | --- | --- | --- | --- |
| An ability's **Details** | The body the ability is on | **Activation Required Tags** | **Activation Blocked Tags** | |
| The same, for an ability started by an event | Whoever caused the event, as it was sent | **Source Required Tags** | **Source Blocked Tags** | |
| | Whoever it happened to | **Target Required Tags** | **Target Blocked Tags** | |
| An effect's **Require Tags to Apply/Continue This Effect** component, as it lands | The body it lands on | **Require (Application)** | **Block (Application)** | **Application Query** |
| The same, while it lasts | The body it is on | **Require (Ongoing)** | **Block (Ongoing)** | **Ongoing Query** |
| A link of a combo graph ([Combos](./combos/index.md)) | The body doing the combo | **Required Tags** | **Blocked Tags** | None in the editor (Java can set one) |

A query is typed. The field stays red while the expression does not parse.

| Form | Takes | True when the body |
| --- | --- | --- |
| `any(a, b)` | Tags | Holds at least one of them (parents count) |
| `all(a, b)` | Tags | Holds every one |
| `none(a, b)` | Tags | Holds none |
| `anyExact(a, b)` | Tags | Holds at least one of them exactly: a tag under it does not count |
| `allExact(a, b)` | Tags | Holds every one exactly |
| `anyOf(…)` | Expressions | Makes at least one of them true |
| `allOf(…)` | Expressions | Makes every one true |
| `noneOf(…)` | Expressions | Makes none of them true |

`allOf(any(state.aiming), none(state.cc, state.dead))`: aiming, and neither controlled nor dead.

Ask for the widest standard name that says what you mean: `state.cc` rather than the six controls one by one, so a control added later (a mod's own under `state.cc`) is covered too.

::: warning Does a tag under it count? Three answers
An ability's **Input Tags** match exactly: an action carrying `input.attack.heavy` does not start a grant listening for `input.attack`. An ability's **Ability Triggers** match by parent: `event.hit.critical` starts an ability triggered by `event.hit`. The task **Wait Gameplay Event** matches exactly unless its **Only Match Exact** is turned off. See [Granting and Activation](./abilities/granting-and-activation.md) and [Ability Tasks](./abilities/tasks.md).
:::

## Tags on a Body

A body's tags come from several places. Every rule and node that reads them reads them all together.

| Comes from | For example | Other players' games see it |
| --- | --- | --- |
| An effect's **Grant Tags to Target Actor** component, while the effect is on | `state.poisoned` from a poison | By the **Ability System**'s **Replication Mode**: **Full**, each game works it out from the effects it is sent; **Mixed**, the others are told the tag; **Minimal**, the others are told the tag and the owner is not |
| A cooldown | `cooldown.my.attack` | A cooldown is an effect: as above |
| A running ability's **Activation Owned Tags** | `state.acting` while a swing runs | Told to everyone |
| **Add Loose Gameplay Tag** in a script | | With **Should Replicate**, added on the server: told to everyone. Without it: that copy's alone |
| A **Tag Window** on a playing animation | `state.invulnerable` over a dodge | Never sent: each game that plays the animation adds it itself |
| ES itself | `state.dead` at death | Told to everyone |
| The body's movement: its mode and stance, its layered moves' and modifiers' **Gameplay Tags** | `mover.is_in_air`, `my.aiming` | Never sent: each side's movement holds its own. See [Tags and Events](../movement/moves/tags-and-events.md) |

The movement's tags being here means abilities and effects can ask about them: an ability blocked by `mover.is_in_air` cannot start mid-jump.

To see a body's tags: **F3 + E** and `/es debugger` list them with their counts; `/es tags <targets>` prints them in the chat. See [Debugging the Gameplay Framework](./debugging.md#_5-tags).

## Nodes

### On the Ability System

In the node menu's **Tags** folder. With **Target** unwired they ask the body the script runs on.

| Node | Pins | What it does |
| --- | --- | --- |
| **Has Matching Gameplay Tag** | **Tag To Check** | Whether the body holds the tag, or a tag under it |
| **Has Any Matching Gameplay Tags** | **Tag Container** | Whether it holds at least one of them |
| **Has All Matching Gameplay Tags** | **Tag Container** | Whether it holds every one |
| **Get Gameplay Tag Count** | **Gameplay Tag** | How many times it holds the tag |
| **Get Owned Gameplay Tags** | | Every tag it holds |
| **Matches Gameplay Tag Query** | **Tag Query** | Whether its tags match the query |
| **Add Loose Gameplay Tag** | **Gameplay Tag**, **Count** (1), **Should Replicate** | Holds the tag **Count** times more, until removed as many times. Without **Should Replicate**, on this copy only; with it, on the server and told to everyone. Returns false when refused |
| **Remove Loose Gameplay Tag** | The same | Lets go of it that many times, never below zero. **Should Replicate** as it was added |
| **Add Loose Gameplay Tags**, **Remove Loose Gameplay Tags** | **Gameplay Tags**, **Should Replicate** | The same for each tag of a set, once each |

::: warning A replicated tag is the server's
**Add Loose Gameplay Tag** with **Should Replicate**, run on a player's game, is refused and logged once. Add it from a **Server RPC**, or leave **Should Replicate** off and add it on each side yourself.
:::

### Tags and Sets of Tags

Thirty-one more nodes in the **Tags** folder work on tag values, not on a body:

| Group | Nodes |
| --- | --- |
| One tag | **Matches Tag** (with **Exact Match**), **Matches Any Tags**, **Equal Gameplay Tag**, **Not Equal Gameplay Tag**, **Is Gameplay Tag Valid**, **Get Tag Name**, **Make Literal Gameplay Tag**, **Get Tag Direct Parent**, **Get Tag Depth**, **Get Debug String From Gameplay Tag** |
| A set of tags | **Get Num Gameplay Tags In Container**, **Has Tag**, **Has Any Tags**, **Has All Tags** (each with **Exact Match**), **Filter**, **Equal Gameplay Tag Container**, **Not Equal Gameplay Tag Container**, **Add Gameplay Tag to Container**, **Remove Gameplay Tag from Container**, **Append Gameplay Tag Containers**, **Make Literal Gameplay Tag Container**, **Make Gameplay Tag Container From Array**, **Make Gameplay Tag Container From Tag**, **Break Gameplay Tag Container**, **Get Debug String From Gameplay Tag Container** |
| Queries | **Is Tag Query Empty**, **Does Container Match Tag Query**, **Make Gameplay Tag Query**, **Make Gameplay Tag Query Match Any Tags**, **Make Gameplay Tag Query Match All Tags**, **Make Gameplay Tag Query Match No Tags** |

### Hearing Tags Change

| Node | Where | What it does |
| --- | --- | --- |
| **On Tag Changed** | An entry in a Script, under **Ability System** | Runs each time one of the body's tag counts moves. Its **Tag** option narrows it to one tag, exactly: an entry on `state` hears `state`'s own count move as `state.cc.stunned` comes and goes, and is not told of `state.cc.stunned` itself. Empty hears every tag. Outputs **Tag**, **Count**, and **Held** (false when the last one went) |
| **Wait Gameplay Tag Add To Actor** | **Ability Async**, any script | Fires as the body gains the tag; **Only Trigger Once** to stop after the first |
| **Wait Gameplay Tag Remove From Actor** | **Ability Async** | The same as it loses it |
| **Wait Gameplay Tag Count Changed On Actor** | **Ability Async** | Each time its count moves |
| **Wait Gameplay Tag Query On Actor** | **Ability Async** | Each time the body's tags start (or, by **Trigger Condition**, stop) matching a query |

Inside an ability, the tasks **Wait Gameplay Tag Add**, **Remove**, **Count Change** and **Query** do the same and end with the ability: see [Ability Tasks](./abilities/tasks.md).

## Example: `my_tags`

The tags the rest of this chapter uses, declared with a comment each.

1. Make a tag table `my_tags`, as in [Tag Tables](#tag-tables).
2. **Tags** → **+**, three times:

| **Tag** | **Comment** |
| --- | --- |
| `cooldown.my.attack` | Held while my_attack cools down |
| `cooldown.my.dash` | Held while my_dodge cools down |
| `my.aiming` | Held while the right button aims (a movement modifier's tag) |

3. **Save**.
4. Open any tag field and search `my`: the three come up, and selecting one shows its comment and **Declared by library** beside the list. The first two go on abilities' **Cooldown Tags** in [Costs and Cooldowns](./abilities/costs-and-cooldowns.md).

The two cooldown tags follow the standard: the `cooldown` root, then your own part, then the ability. One more joins them in the combo section: `cooldown.my.heavy`, for the heavy finisher of [Finishers, Holds and Charges](./combos/finishers-and-charges.md#_2-declare-the-cooldown-tag). Every other tag the chapter uses is standard: the swings are `ability.attack`, the dodge `ability.dodge`, the keys `input.attack`, `input.attack.heavy` and `input.dodge`, the poison `state.poisoned` and `effect.debuff`.

`my.aiming` is the tag [Example: Slow While Aiming](../movement/moves/modifiers.md#example-slow-while-aiming) had you declare. It breaks rules 2 and 6 of [Naming Your Own](#naming-your-own): the standard's word for it is `state.aiming`. It works the same, and the examples keep it so the two chapters match; in a project of your own, give the modifier `state.aiming`. If `my.aiming` is already in a table of yours, leave that row where it is or move it here: a tag in two tables is still one tag. It would work in no table at all: declaring a tag only adds the comment and puts it in the picker.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A name will not go into **Tag** | It is not well formed: letters, digits, `_` and `-`, parts joined by single dots |
| Your tag is not in the picker | The table is not saved. Or nothing declares it: type it into the name field and **Use** it, it works undeclared |
| A rule about `state.cc` misses a stun | It should not: parents count. Unless it is an exact check (**Exact Match**, `anyExact`, an ability's **Input Tags**) |
| A stun does not stop one of your abilities | Its **Asset Tags** hold none of `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry` |
| Your own control lands on a body holding `state.cc_immune` | Only `es:cc_immune` turns it away by what it grants. For the tag from any other source, your effect needs **Block (Application)** `state.cc_immune`, as the built-in ones have |
| `es:cleanse` leaves your debuff on | Your effect's asset tags do not hold `effect.debuff` |
| An invulnerable body is still stunned | `state.invulnerable` refuses hits, not crowd control. Add `state.cc_immune` |
| An effect or **Tag Window** giving `mover.disable_landing` does not stop the landing | The landing reads only tags the movement itself holds: give it with a layered move or a movement modifier |
| A key starts nothing, though the grant listens for the parent of the action's tag | **Input Tags** match exactly |
| A death ability never starts on a player | `event.death` is sent on the server: a **Local Predicted** ability never hears it. Make it **Server Initiated** or **Server Only** |
| A tag a script added on the player's game is not seen by the server | A loose tag is the copy's own. Add it on the server, with **Should Replicate** for everyone to see |
| A `new.tag` is on a body or an ability | A list's **+** was left on its placeholder |
| Assets that named a tag stopped matching after you renamed it | The table was not saved after the rename, so no redirect was written |

In Java: [Tags, Attributes and Effects in Java](./java/effects.md).
