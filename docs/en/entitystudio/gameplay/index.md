# Gameplay Framework

How a body's numbers and actions are kept: its health and stamina, the states it is in, the skills it has, and what happens when one of them hits something. Give a prefab an **Ability System** component, and the body has ES's attributes, effects and abilities; a body without one (a vanilla zombie) can still take ES's effects, but has no abilities of its own.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/overview.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/overview.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/overview.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/overview.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>my_character as the chapter leaves it, the left click on the combo my_combo: a spark and a push, a three-hit string with the poison stacking, strings until stamina runs out, the dash and its cooldown, one swing through two zombies.</figcaption>
</figure>

## What Lives Where

```mermaid
flowchart LR
    subgraph ASC["Ability System"]
        T["Tags"]
        A["Attributes"]
        E["Active effects"]
        G["Granted abilities"]
    end
    G --> R["Ability runs"]
    TG["Targeting"] --> R
    R --> AP["Effect applied"]
    AP --> E
    E --> A
    E --> T
    T --> G
    AP --> C["Cues"]
    R --> C
```

| Part | Is | Read |
| --- | --- | --- |
| **Ability System** | The component that holds all of the below for one body. The server decides what is in it | [The Ability System](#the-ability-system) |
| Tags | Dotted names a body holds while something is true of it: `state.cc.stunned`, `cooldown.my.attack` | [Gameplay Tags](./tags.md) |
| Attributes | The body's numbers: `es:health`, `es:attack_power`, `es:stamina` | [Attributes and Attribute Sets](./attributes.md) |
| Active effects | Effects on the body now: a poison ticking, a ten-second armour buff, a cooldown | [Effects](./effects/index.md) |
| Granted abilities | What the body can do: a swing, a dash, a heal. Started by a key, an event or a script | [Abilities](./abilities/index.md) |
| Targeting | Who an ability hits: a line, an area, a spot the player picks | [Targeting](./targeting.md) |
| Cues | What a player sees and hears of it: a spark where a blow lands, smoke over a poisoned body | [Gameplay Cues](./cues.md) |

## The Parts

### The Ability System

One component per prefab (**Add Component** → **Gameplay** → **Ability System**), usually on the root. When the body loads, it is given what the component lists: attribute sets, abilities, ability sets. Everything a rule asks of a body ("is it stunned?", "can it pay?", "how much armour?") is asked of this component, and every other gameplay part works through it: an attack window applies its effects through the attacker's Ability System, a **Boss Bar** reads the health it holds, `es:move_speed` scales **Character Movement**.

Its nine rows, and where each is explained:

| Row | Default | What it is | Read |
| --- | --- | --- | --- |
| **Attribute Sets** | `es:vitals`, `es:combat`, `es:vanilla` | Which groups of numbers the body has | [Attributes and Attribute Sets](./attributes.md#giving-sets-to-a-body) |
| **Attribute Level** | 1 | The level those numbers start at | [Attributes and Attribute Sets](./attributes.md#giving-sets-to-a-body) |
| **Abilities** | Empty | Abilities given to the body, each with the input that starts it | [Granting and Activation](./abilities/granting-and-activation.md#the-ability-system-s-rows) |
| **Ability Sets** | Empty | Ready-made groups of abilities and standing effects | [Granting and Activation](./abilities/granting-and-activation.md#ability-sets) |
| **Incoming Damage Effect** | Empty | An effect every hit on the body is run through, ES's own and Minecraft's, after armour | [Vanilla Health and Damage](./vanilla-health-and-damage.md#the-three-rows) |
| **Incoming Healing Effect** | Empty | The same for every heal Minecraft gives | [Vanilla Health and Damage](./vanilla-health-and-damage.md#the-three-rows) |
| **Poise Break Effect** | `es:poise_broken` | The effect put on the body when its poise is worn to 0: how long a break lasts | [Using the Standard](./built-ins/recommended-usage.md#poise) |
| **Clear On Death** | Off | Whether dying cancels every ability and removes every effect | [Vanilla Health and Damage](./vanilla-health-and-damage.md#death) |
| **Replication Mode** | **Full** | How much of the body's effect list players' games are sent | [Applying Effects in Scripts](./effects/applying.md#replication-mode) |

### Gameplay Tags

A tag is a dotted, lower-case name: `state.cc.stunned`. It is hierarchical one way: a body holding `state.cc.stunned` holds `state` and `state.cc` too, but one holding `state` does not hold `state.cc.stunned`. Rules are written against tags, never against the name of an effect or ability: "abilities tagged `ability.attack` cannot start while the body holds `state.cc`" keeps working for every stun anyone adds later. A tag exists as soon as something names it; a tag table only gives it a comment and a place in the picker. See [Gameplay Tags](./tags.md).

### Attributes

Every attribute has a **base** and a **current** value. The base is what permanent changes left it at; the current is the base seen through every modifier the body's effects hold on it. A ten-second armour buff moves the current value and goes away cleanly; a hit moves the base of health for good. Attributes come in sets, and a body has the attributes of the sets it is given. See [Attributes and Attribute Sets](./attributes.md).

### Effects

An effect is the only way to change an attribute, and the usual way to give a tag. Three kinds:

| **Duration** | Does | For |
| --- | --- | --- |
| **Instant** | Changes base values once, and is over | A blow, a potion's heal, a cost paid |
| **Has Duration** | Holds its changes on current values for some seconds, then lets go | A ten-second armour buff, a stun |
| **Infinite** | The same, until something removes it | A passive bonus, a standing regeneration |

A lasting effect with a **Period** instead changes the base once every period, as an instant effect would: a poison biting once a second. See [Effects](./effects/index.md).

### Abilities

An ability is a graph with a start and an end: play a montage, wait for the moment the blade lands, find who is in front, put a damage effect on them. Before it starts, its cooldown, cost and tags are checked; the **Commit Ability** node inside it is what pays the cost and starts the cooldown (a combo ability commits itself as its first move starts). Reaching the end of the graph does not end it: **End Ability** does. See [Abilities](./abilities/index.md).

### Cues

A cue is the part of a hit that is only for the eyes and ears: particles and sounds, played by a `cue.*` tag. The server never plays them; each player's game does. See [Gameplay Cues](./cues.md).

### Targeting

Who an ability's effect lands on. A line traced along the look, an area in front, or a spot the player picks and confirms: each ends as **target data**, which the ability's **Apply Gameplay Effect To Target** takes. See [Targeting](./targeting.md).

## Bodies Without an Ability System

A vanilla zombie, cow or another mod's boss has no Ability System, and is still the most common thing a blow lands on. ES lets an effect reach it:

| On a body without an Ability System | |
| --- | --- |
| Instant effects | Land. Its armour, health and attack damage are read from Minecraft for the effect's arithmetic, and the hit goes through its armour |
| Lasting and periodic effects | Land too: ES keeps and ticks them for the body on the server, and what they change in armour, speed, attack, max health and the other linked attributes reaches Minecraft's own while they last |
| Cues | None play on it |
| Sent to players, saved | Neither |
| Control effects (a stun) | Hold their tags but stop nothing: the mob moves by Minecraft's AI |

How such a hit is reduced, and the other differences, are on [Vanilla Health and Damage](./vanilla-health-and-damage.md#each-kind-of-body).

## Two Sides

A world runs on a server, even in single player, and each player's game is a client. The server decides health, effects, tags and which abilities may run. An ability started by the player's own key is **predicted**: it starts on the player's game at once, without waiting for the server.

```mermaid
flowchart LR
    K["Key pressed"] --> P["Player's game runs the ability"]
    P --> U["Request sent up"]
    U --> S["Server checks, runs the same graph"]
    S --> Y["Agreed: both runs stand"]
    S --> N["Refused: player's run undone"]
```

| Who | Does |
| --- | --- |
| The player's game | Starts the ability the moment the key goes down, under a new prediction key, and sends the request. Its montage, cues, tags and the effects it puts on its own body (or on a body with an Ability System) show at once |
| The server | Checks cooldown, cost and tags again, and runs the same graph under the same key. What it does is what stands |
| Refused | Everything the player's game did under that key is taken back: effects and tags removed, the montage faded out over 0.25 s, the run ended |
| Every other player's game | Sees the montage through the Animation Blueprint, and the effects and tags as **Replication Mode** sends them |
| A body no player steers (a mob) | Its abilities run on the server, which counts as the steering side |

Two rules every author meets:

| Rule | Because |
| --- | --- |
| An effect on a vanilla mob is put on by the server only | Nothing on the player's game could be taken back from a body that has no Ability System |
| Attributes change only through effects | There is no "set attribute" node. An effect can be predicted, removed, stacked and shown; a raw write could not |

The prediction itself is covered in the multiplayer chapter. How each ability chooses where it runs is on [Abilities](./abilities/index.md).

## One Click, Step by Step

A left click in third person, swinging at a zombie. The table follows `my_attack`, the single swing of [Your First Ability](./first-ability.md), with the cost and cooldown [Costs and Cooldowns](./abilities/costs-and-cooldowns.md) gives it and the spark of [Gameplay Cues](./cues.md):

| # | What happens | Where | Read |
| --- | --- | --- | --- |
| 1 | `my_combat` binds the left button to **Attack** (`es_attack`), which carries the input tag `input.attack` | Player's game | [Input Contexts](../movement/input/input-contexts.md#example-the-left-click-in-third-person) |
| 2 | The Ability System finds the grant whose **Input Tags** hold `input.attack`: `my_attack` starts at once, and the request goes to the server | Player's game, then the server | [Granting and Activation](./abilities/granting-and-activation.md#input-tags) |
| 3 | Cooldown, stamina and tags are checked; **Commit Ability** takes the stamina and starts the half-second cooldown | Both | [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#checking-and-paying) |
| 4 | **Play Montage And Wait** plays `swing`, under the same prediction key on both sides | Both | [Ability Tasks](./abilities/tasks.md#montages) |
| 5 | At the `Hit` notify, a target is found in front of the body | Both, each its own | [Targeting](./targeting.md#ways-to-pick-targets) |
| 6 | `my_damage` is put on the zombie | Server only | [Effects](./effects/index.md#who-can-apply-one) |
| 7 | `es:damage` becomes Minecraft's own hurt: the zombie flashes red, loses health, turns on you | Server | [Vanilla Health and Damage](./vanilla-health-and-damage.md#an-es-hit) |
| 8 | `cue.hit` throws sparks where the blow landed | Your game at once; the others when the server says | [Gameplay Cues](./cues.md#example-a-spark-where-the-blade-lands) |
| 9 | The montage ends; **End Ability** ends the run | Both | [The Ability Graph](./abilities/ability-graph.md#ending) |

From [Your First Combo](./combos/first-combo.md) on, the left click starts `my_combo` instead: one ability plays a whole string of swings and a combo graph picks each next move. Steps 2 and 3 happen once per string: the combo pays the ability's cost and cooldown itself as its first move starts. Each move can also have a cost and a cooldown of its own, paid as that move starts. Steps 5 to 8 happen at every move's `Hit`. See [Combos](./combos/index.md).

## Where to Go

| You want | Read |
| --- | --- |
| A swing that hurts, made from start to finish | [Your First Ability](./first-ability.md) |
| To know what still works as in Minecraft: armour, potions, fall damage, death | [Vanilla Health and Damage](./vanilla-health-and-damage.md) |
| Tags of your own, with comments | [Gameplay Tags](./tags.md) |
| More hearts, a stamina bar, numbers of your own | [Attributes and Attribute Sets](./attributes.md) |
| Damage, buffs, a poison, a stun | [Effects](./effects/index.md) |
| A skill on a key, with a cost and a cooldown | [Abilities](./abilities/index.md) |
| Three swings on one key, a heavy finisher, a dodge that cuts the string | [Combos](./combos/index.md) |
| Sparks, sounds, smoke on a hit | [Gameplay Cues](./cues.md) |
| A swing that hits everything in front | [Targeting](./targeting.md) |
| The stuns, poisons, regenerations and tags ES ships | [Built-in Assets](./built-ins/index.md) |
| The recommended way to do cooldowns, costs, stuns, damage, knockback, poise, regeneration and input | [Using the Standard](./built-ins/recommended-usage.md) |
| To see why an ability will not start, what effects a body has | [Debugging the Gameplay Framework](./debugging.md) |
| All of it from Java | [Tags, Attributes and Effects in Java](./java/effects.md), [Abilities and Cues in Java](./java/abilities.md), [Combos in Java](./java/combos.md) |

## In This Chapter

| Section | Covers |
| --- | --- |
| [Your First Ability](./first-ability.md) | `my_character` gets health and a left-click swing that hurts a zombie: component, effect, ability, grant |
| [Vanilla Health and Damage](./vanilla-health-and-damage.md) | What changes once a body has an Ability System: hits, healing, death, and the dials for Minecraft's own rules |
| [Gameplay Tags](./tags.md) | Tag names, tag tables, the picker, conditions on tags, the tag nodes |
| [Attributes and Attribute Sets](./attributes.md) | Base and current values, the attribute set editor, the sets ES ships, what reaches Minecraft |
| [Effects](./effects/index.md) | Modifiers and numbers, duration, period and stacking, the effect components, formulas, applying effects from scripts |
| [Abilities](./abilities/index.md) | The ability editor, granting and starting, costs and cooldowns, the graph's nodes, tasks |
| [Combos](./combos/index.md) | Combo graphs: a string of moves on one ability, the combo editor, how the next move is chosen, finishers and charges, the montages' windows, cancels and buffering, multiplayer |
| [Gameplay Cues](./cues.md) | The cue asset and the four ways to play one |
| [Targeting](./targeting.md) | Traces, targeting presets, aiming |
| [Built-in Assets](./built-ins/index.md) | The effects, formulas and tags ES ships, how to copy one, and the recommended way to use them together |
| [Debugging the Gameplay Framework](./debugging.md) | **F3 + E**, `/es debugger`, the `/es` commands, the log, common symptoms |
| [Tags, Attributes and Effects in Java](./java/effects.md), [Abilities and Cues in Java](./java/abilities.md), [Combos in Java](./java/combos.md) | Every call behind the nodes |

| You are | Read |
| --- | --- |
| Making content in the editor | From [Your First Ability](./first-ability.md) on, in order. Each page builds on `my_character` |
| A mod developer | This page, [Effects](./effects/index.md), [Abilities](./abilities/index.md) and [Combos](./combos/index.md), then the three Java pages |
