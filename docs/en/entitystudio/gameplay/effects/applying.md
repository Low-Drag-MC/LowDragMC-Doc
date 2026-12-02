# Applying Effects in Scripts

An effect asset does nothing until something applies it. Abilities, ability sets, attack windows and the body's own incoming-damage rows apply effects for you; this page covers applying them from a graph: which node to use in an ability and which in any other script, building a spec first, removing and reading effects, the events, what reaches a vanilla mob, and **Replication Mode**.

## Which Node

Two folders of **Add Node** hold apply nodes. This is the table to keep:

<figure><img src="/assets/entitystudio/gameplay/apply-nodes.webp" alt="Add Node in my_attack's graph searched for apply gameplay effect to, twice: five rows, Apply Gameplay Effect To Target marked 1 and Apply Gameplay Effect To Entity marked 2. Above, row 1 selected, the panel beside it says Ability and lists Target Data among its pins; below, row 2 selected, the panel says Effects and lists Target Entity"><figcaption><b>Add Node</b> searched for <code>apply gameplay effect to</code>. Selecting a row names its folder under the title in the panel beside the list. 1 (above), <b>Apply Gameplay Effect To Target</b>, is the <b>Ability</b> folder's, which takes <b>Target Data</b>; 2 (below), <b>Apply Gameplay Effect To Entity</b>, is the <b>Effects</b> folder's, which takes a <b>Target Entity</b>.</figcaption></figure>

| Node | Folder | Where it works | Who receives | Reaches a vanilla zombie |
| --- | --- | --- | --- | --- |
| **Apply Gameplay Effect To Target** | **Ability** | Ability graphs only | Every body in a **Target Data** | Yes, on the server |
| **Apply Gameplay Effect To Entity** | **Effects** | Any script | One entity (**Target Entity**) | No: nothing happens, and the log says once that it carries no Ability System |
| **Apply Gameplay Effect To Targets** | **Effects** | Any script | Every entity in a list (**Targets**) | Yes, on the server |
| **Apply Gameplay Effect To Owner** | **Ability** | Ability graphs only | The body the ability runs on | |
| **Apply Gameplay Effect To Self** | **Effects** | Any script | The script's own body | |

::: warning In an ability, use the Ability folder's nodes
They take target data from a trace or a targeting request, so a hit on anything lands; and every spec they make carries the ability's **Asset Tags** and goes through its **Edit Spec Values**. The **Effects** folder's **Apply Gameplay Effect To Entity** takes a single entity and skips every body without an Ability System, which is most of Minecraft. See [Targeting](../targeting.md).
:::

### Their pins

| Node | Pins (defaults) | Returns |
| --- | --- | --- |
| **Apply Gameplay Effect To Target** (**Ability**) | **Target Data**, **Effect**, **Gameplay Effect Level** (1), **Stacks** (1) | The handles of the active effects, one per body with an Ability System that took it |
| **Apply Gameplay Effect To Owner** (**Ability**) | **Effect**, **Gameplay Effect Level** (1), **Stacks** (1) | A handle |
| **Apply Gameplay Effect To Self** (**Effects**) | **Effect**, **Level** (1), **Stacks** (1) | A handle |
| **Apply Gameplay Effect To Entity** (**Effects**) | **Effect**, **Target Entity**, **Level** (1), **Stacks** (1) | A handle |
| **Apply Gameplay Effect To Targets** (**Effects**) | **Effect**, **Targets**, **Level** (1), **Stacks** (1) | How many bodies took it |

| Returned handle | Means |
| --- | --- |
| Above 0 | The active effect, for removing or reading it later |
| 0 | An instant effect that applied; nothing stays on the body |
| −1 | It did not apply: refused by a requirement, an immunity or a chance, or not allowed here |

**Stacks** is how many stacks one application is worth: one application of three, which asks the stacking rules once, not three applications. The **Effects** folder's nodes apply from the body whose Ability System they are called on: unwired, the script's own body. To apply from another body, wire its **Get Ability System Component** into the node.

Neither folder's apply node leaves out the caster: a target list or target data that includes the caster applies to it too. Drop it with **Filter Target Data** (**No Self**) or the trace's own option to ignore itself.

::: info Unwired Target Entity
Left unwired, the **Effects** folder's **Apply Gameplay Effect To Entity** aims at the body the current hit struck: what an **On Hit** entry answers (the combat chapter). With no hit and no target, nothing is applied and the log says so. <!-- check: link the combat chapter's On Hit page once it exists -->
:::

## Making a Spec First

A spec is one application of an effect before it is applied: the effect, its level, where it came from, and the numbers and tags you add to it. Make one when the effect reads a parameter, or when this application should carry something the asset does not.

| Node | Folder | What it does |
| --- | --- | --- |
| **Make Outgoing Gameplay Effect Spec** | **Ability** | A spec from this ability: its context names the ability and its level, it carries the ability's **Asset Tags**, and the ability's **Edit Spec Values** has been through it. Pins **Effect**, **Level** (1) |
| **Make Outgoing Spec** | **Effects** | A spec from the body it is called on. Pins **Effect**, **Level** (1). Nothing when the effect is not in the library |
| **Set Effect Parameter** | **Effects** | **Spec**, **Data Tag**, **Magnitude**: a number the effect reads under that tag ([Parameters](./modifiers.md#parameters)). Returns the same spec |
| **Set Effect Parameter By Name** | **Effects** | The same under a plain name, which only Java-written magnitudes read |
| **Add Granted Tag**, **Add Granted Tags** | **Effects** | This application also grants these tags while it is on and awake |
| **Add Asset Tag**, **Add Asset Tags** | **Effects** | This application also counts as these: `attack.heavy`, read by queries, **Only When** and formulas |
| **Get Granted Tags**, **Get Asset Tags** | **Effects** | What it grants and what it is, the asset's and the added ones |
| **Set Duration** | **Effects** | How long this application lasts, in seconds, whatever the asset says. Only an effect with a duration has one to set |
| **Set Stack Count**, **Set Stack Count To Max** | **Effects** | How many stacks this one application is worth; **To Max** uses the **Stack Limit** (nothing for an effect without one) |
| **Get Effect Context** | **Effects** | Where it came from. The **Effect Context …** nodes of the same folder read it: **Effect Context Get Instigator Actor**, **… Get Effect Causer**, **… Get Source Object**, **… Get Ability**, **… Get Ability Level**, **… Has Hit Result**, **… Get Hit Result**, **… Has Origin**, **… Get Origin**, **… Get Actors** |
| **Apply Gameplay Effect Spec To Target** | **Ability** | **Effect Spec Handle**, **Target Data**: on every body the target data names, each with its own copy |
| **Apply Gameplay Effect Spec To Owner** | **Ability** | **Effect Spec Handle**: on the ability's body |
| **Apply Gameplay Effect Spec To Self** | **Effects** | **Spec**: on the body it is called on |
| **Apply Gameplay Effect Spec To Entity** | **Effects** | **Spec**, **Target Entity**: on one entity with an Ability System |

The make nodes are pure: they have no execution pins. **Set Effect Parameter** and the apply nodes do. The **Effects** folder's spec nodes (**Set Effect Parameter**, the add, get and set nodes above) name their spec pin **Spec**; the **Ability** folder's two spec apply nodes name it **Effect Spec Handle**. The worked example is `my_attack` passing `data.damage` 6 in [Calculations](./calculations.md#example-the-attack-decides-the-damage).

### The Built-ins from a Graph

Most of the time the effect in the spec is a built-in, given its standard parameter. In an ability:

| You want | **Make Outgoing Gameplay Effect Spec** | Then | Apply with |
| --- | --- | --- | --- |
| A blow of 8 | `es:damage` | **Set Effect Parameter** `data.damage` 8 | **Apply Gameplay Effect Spec To Target** |
| A two-second stun | `es:stun` | **Set Effect Parameter** `data.duration` 2 | **Apply Gameplay Effect Spec To Target** |
| A harder push | `es:knockback` | **Set Effect Parameter** `data.knockback` 1.2 | **Apply Gameplay Effect Spec To Target** |
| Heal itself by 6 | `es:healing` | **Set Effect Parameter** `data.healing` 6 | **Apply Gameplay Effect Spec To Owner** |
| Hold `state.casting` for two seconds | `es:timed_state` | **Add Granted Tag** `state.casting`, then **Set Effect Parameter** `data.duration` 2 | **Apply Gameplay Effect Spec To Owner** |

Each spec carries only its own numbers: a blow that damages and stuns is two specs, each with its own **Set Effect Parameter**. `es:timed_state` is the one built-in that needs a script: the rows that name effects elsewhere (an attack window, a **Cost**, an ability set's **Effects**) hand numbers, not tags. Every built-in and what it reads: [Built-in Effects and Formulas](../built-ins/effects.md).

## Removing

Every removal is the server's. On a client these nodes do nothing.

| Node | Pins (defaults) | Takes off |
| --- | --- | --- |
| **Remove Active Gameplay Effect** | **Handle**, **Stacks To Remove** (−1) | The effect with that handle. −1, or as many as it has: the whole effect. Fewer only lower the count, which is not a removal: nothing that comes with one is set off |
| **Remove Active Gameplay Effect By Source Effect** | **Gameplay Effect**, **Instigator Ability System Component**, **Stacks To Remove** (−1) | Every active effect of that asset; with an instigator wired, only the ones it applied |
| **Remove Active Effects With Tags** | **Tags** | Every effect whose asset tags hold any of these |
| **Remove Active Effects With Source Tags** | **Tags** | Every effect whose application carries any of these: its asset tags, ones added as it was applied, and ones its applier passed on (an ability's own **Asset Tags**) |
| **Remove Active Effects With Applied Tags** | **Tags** | Every effect whose asset tags or granted tags hold any of these |
| **Remove Active Effects With Granted Tags** | **Tags** | The same as **With Applied Tags** |
| **Remove Active Effects Matching Query** | **Query** | Every effect whose asset tags match a tag query: what a cure is made of |

The tag and query nodes return how many effects came off; **Remove Active Gameplay Effect** returns whether there was such an effect. A cure inside an effect is the **Remove Other Effects** component ([Effect Components](./components.md#remove-other-effects)).

Remove by the standard tags rather than by effect names, and the removal reaches yours, the built-ins and other mods' effects alike:

| To end | Node | Tags |
| --- | --- | --- |
| Every debuff (a cleanse) | **Remove Active Effects With Tags** | `effect.debuff` |
| Every buff (a dispel) | **Remove Active Effects With Tags** | `effect.buff` |
| Every cooldown | **Remove Active Effects With Tags** | `effect.cooldown` |
| One ability's cooldown | **Remove Active Effects With Granted Tags** | Its cooldown tag, such as `cooldown.my.dash` |
| Every crowd control | **Remove Active Effects With Granted Tags** | `state.cc` |

## Reading and Changing Active Effects

| Node | Pins | Gives |
| --- | --- | --- |
| **Get Active Effects** | **Query** (unwired: all) | The handles of every active effect the query matches, in the order they went on |
| **Get Active Effects With All Tags** | **Tags** | The handles of every effect whose asset tags hold all of these |
| **Make Gameplay Effect Query** | **Owning Tag Query**, **Effect Tag Query**, **Source Spec Tag Query**, **Source Aggregate Tag Query**, **Modifying Attribute**, **Effect Source**, **Effect Definition** | A query; every part set must match, a part unset asks nothing ([An Effect Query](./components.md#an-effect-query)) |
| **Get Gameplay Effect Count** | **Effect** | How many stacks of that effect the body carries. Compare with 0 for "has it?" |
| **Get Active Gameplay Effect Stack Count** | **Active Handle** | Its stacks; 0 for none |
| **Get Active Gameplay Effect Stack Limit Count** | **Active Handle** | Its **Stack Limit** |
| **Get Active Gameplay Effect Remaining Duration** | **Active Handle** | Seconds left; −1 for one that never runs out; 0 for no such effect |
| **Get Active Gameplay Effect Total Duration** | **Active Handle** | How long it lasts in all; −1 for one that never runs out |
| **Get Active Gameplay Effect Start Time**, **… Expected End Time** | **Active Handle** | In world seconds; end −1 for one that never runs out |
| **Get Gameplay Effect Magnitude** | **Handle**, **Attribute** | What one stack of its first modifier on that attribute is worth; −1 for none |
| **Get Gameplay Effect From Active Effect Handle** | **Active Handle** | Which effect asset it is |
| **Get Active Gameplay Effect Debug String** | **Active Handle** | A line: effect, handle, stacks, level, time left |
| **Get Gameplay Effect UI Data** | **Effect** | Its **UI Data** component's name, description and icon; empty for none |
| **Set Active Gameplay Effect Level** | **Active Handle**, **New Level** | Its modifiers worked out again at the new level; its clock untouched. Server only |
| **Set Active Gameplay Effect Level Using Query** | **Query**, **New Level** | The same for every match. Server only |
| **Update Active Effect Parameter** | **Active Handle**, **Parameter**, **New Value** | One parameter changed on an effect already on the body; its modifiers worked out again. Server only |

A client knows only what the server sent it: see [Replication Mode](#replication-mode). A handle is the copy's own: a client's predicted effect has a handle of its own, gone once the server's arrives.

Reading an attribute is **Get Float Attribute** and **Get Float Attribute Base**, also in the **Effects** folder: see [Attributes and Attribute Sets](../attributes.md#in-scripts).

## Events

Entries in the **Ability System** category of a script, each with an optional **Asset Tag** filter (the effect's asset tags, or one under them):

| Entry | Runs when | Outputs | Runs on |
| --- | --- | --- | --- |
| **On Gameplay Effect Applied To Self** | An effect is applied to this body: an instant one, a new lasting one, or a new stack. Not a periodic tick | **Source**, **Effect**, **Spec**, **Active Handle** | Where the application is made: the server, and a client that predicted it |
| **On Gameplay Effect Applied To Target** | This body's effect is applied to a body, right after that body hears the entry above | **Target**, **Effect**, **Spec**, **Active Handle** | The applier's server copy, and its predicting client |
| **On Active Gameplay Effect Added** | A lasting effect's tags and modifiers go on: a new awake effect, and each time a dormant one wakes. Not a stack | **Effect**, **Spec**, **Active Handle** | Every copy of the body |
| **On Gameplay Effect Removed** | An effect comes off, once its tags and modifiers are gone | **Effect**, **Active Handle**, **Removal Info** | Every copy. **Removal Info** says whether it was premature (cured, removed) or ran out; on a client's copy always "ran out" |
| **On Periodic Gameplay Effect Executed** | A periodic effect on this body ticks | **Source**, **Effect**, **Spec**, **Active Handle** | The server only |
| **On Gameplay Effect Blocked By Immunity** | An immunity on this body turns an effect away | **Effect**, **Spec**, **Immunity Handle** | Where the application is made |

For a script that should wait for one application rather than hear every one, **Wait Gameplay Effect Applied To Actor** (**Ability Async**) waits on any body, with filters on the applier, the receiver and the effect's tags, and can stop after the first. In an ability, the effect tasks do the same: see [Ability Tasks](../abilities/tasks.md#effects).

## From a Key: Not on the Client

::: warning Applying in an Input Action entry does nothing
An **Input Action** entry runs on the player's own client, and a client applies an effect only inside an ability's prediction. **Apply Gameplay Effect To Self** there does nothing; the log says so once (`… ran on a client outside a prediction window and did nothing: attributes are the server's`).
:::

| Way | How |
| --- | --- |
| Make it an ability (best) | An ability started by the key's **Input Tags** applies it with **Apply Gameplay Effect To Owner**, predicted at once on the player's client. See [Granting and Activation](../abilities/granting-and-activation.md) |
| Send it to the server | **Input Action** → **Call Server RPC**, and in that **Server RPC** entry **Apply Gameplay Effect To Self**. The effect lands a round trip later |

A script that may run on both sides (an **On Tick**, an **On Begin Play**) should branch on **Has Authority** before applying.

## On a Body Without an Ability System

A vanilla zombie, a cow, another mod's boss: none has an Ability System, yet the **Ability** folder's apply nodes, **Apply Gameplay Effect To Targets** and attack windows still put effects on them. ES keeps its own record of the effects on such a body, on the server.

| | A body with an Ability System | A body without one |
| --- | --- | --- |
| Instant effects | Yes | Yes |
| Lasting and periodic effects | Yes | Yes: ES keeps and ticks them for the body |
| `es:damage`, `es:healing` | A real hurt or heal | A real hurt or heal, with you as the attacker: the mob flashes red and turns on you |
| Attributes a formula reads | The body's own | Its health, max health, armour, toughness, attack damage and knockback resistance, read from Minecraft each tick |
| Lasting modifiers on armour, toughness, attack power, knockback resistance, speed, jump, max health, attack speed | Change the body | Change it too: Minecraft's own numbers follow while the effect lasts, so a zombie an effect took armour from has less armour against a sword |
| A lasting `es:damage_taken` | Scales every hit after armour | The same |
| Other modifiers | Change the body | Kept in ES's record only |
| Tags it grants | On the body, for every rule and script | In ES's record: ES's effects on it see them, `state.invulnerable` refuses its hits and `state.super_armor` stops pushes on it. Nothing else sees them |
| **Knock Back Target**, **Knock Up Target**, **Apply Vanilla Mob Effect**, **Remove Other Effects** | Yes | Yes |
| Blocking, cancelling or granting abilities | Yes | Nothing: it has none |
| Cues | Played | None ([Gameplay Cues](../cues.md#from-an-effect)) |
| Seen by clients | As **Replication Mode** says | No |
| Predicted | Yes, inside an ability | Never: the server's run applies it |
| Saved | No | No |
| Armour, Resistance and Protection on an effect's damage | Reduce it, once | Reduce it, once |
| An effect that takes the last of its health | A death | A death as from any hit: drops, experience, and the kill to whoever applied the effect |

A player wearing no prefab is such a body too: its lasting effects stay with it through a portal. A mob that goes through one comes out with none. Crowd-control effects (a stun) land on a vanilla mob but show nothing: they stop ES's movement, which such a body does not use. See [Built-in Effects and Formulas](../built-ins/effects.md), [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route) and [Vanilla Health and Damage](../vanilla-health-and-damage.md).

## Replication Mode

A row on the **Ability System** component: how much of the body's effect list reaches clients.

| **Replication Mode** | The owner's client | Every other client | For |
| --- | --- | --- | --- |
| **Full** (default) | The effects, and works out their tags and modifiers itself | The same | Any body whose effects a client's script or HUD reads |
| **Mixed** | The effects | Only the tags they give | A player whose own HUD needs the list, when nobody else's does |
| **Minimal** | Nothing | Only the tags | Bodies no player owns, such as AI creatures: the owner would be told nothing |

Both sides read the mode from the prefab; it is never sent. A client's **Get Active Effects**, **Get Gameplay Effect Count** and **F3+E** see only what the mode sends.

## Testing Without a Graph

| Command | Does |
| --- | --- |
| `/es effect apply <targets> <effect> [level]` | Applies it to each target with an Ability System, from that body itself, at the level (1 when left out). It passes no parameters, and says so |
| `/es effect list <targets>` | Lists the active effects with their handles: `[3] my_poison: Active (Stack: 2)` |
| `/es effect remove <targets> <effect or handle>` | A number removes that handle; text removes every effect whose id contains it, every stack |

The effect is found by name: the exact name, else the shortest id containing what you typed. `/es effect apply @s my_poison` finds the asset you made in the editor, and the chat names it by its file: `applied 'file(./ldlib2/assets/ldlib2/resources/global/my_poison.es_effect.nbt)' to …`; `/es effect list` and `/es effect remove` name it by its short name, `my_poison`. Type `poison`, not `es:poison`: a name with a colon has to be quoted, which Tab completion does for you. A target without an Ability System (a zombie) says `has no ability system`. The whole `/es` tree needs operator level 2. More on [Debugging the Gameplay Framework](../debugging.md#commands).
