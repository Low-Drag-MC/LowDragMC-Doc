# Gameplay Tags

A gameplay tag is a dotted name, `state.cc.stunned`, that a body holds while something is true of it, or that says what an ability or an effect is. Rules are written against tags: "abilities tagged `ability.attack` may not start while the body holds `state.cc`". This page covers what a tag is, the naming roots, tag tables (where you declare your own, with comments), the tag picker, conditions written over tags, where a body's tags come from, and the nodes that read and change them.

## What a Tag Is

| | |
| --- | --- |
| Name | Lower-case letters, digits, `_` and `-`, in parts joined by dots: `state.cc.stunned`. No spaces, no empty part (two dots together, a dot at either end). Capitals typed into a tag table are saved in lower case |
| Parents | `state.cc.stunned` sits under `state.cc`, which sits under `state`. A body holding `state.cc.stunned` counts as holding all three: a rule asking for `state.cc` is met by every kind of crowd control |
| One way only | A body holding `state` does not hold `state.cc.stunned` |
| Exact checks | A few checks ignore the parents and want the tag itself: they say so (**Exact Match**, `anyExact`, and an ability's **Input Tags**) |
| Exists | The moment something names it. Declaring it in a tag table only gives it a comment and a place in the picker: an undeclared tag still matches, counts and saves |
| Count | A body holds a tag a number of times. Two effects granting `state.poisoned` hold it twice; it goes when the last of them lets go |

## The Roots

Each root says one kind of thing. The convention keeps rules readable: a rule about what an ability is reads `ability.*`, one about the body's state reads `state.*`.

| Root | Says | ES's own, for example |
| --- | --- | --- |
| `ability.*` | What an ability is: matched by other abilities' cancel and block lists and by effects that block or cancel abilities | `ability.attack`, `ability.dodge`, `ability.skill` |
| `state.*` | What a body is right now | `state.dead`, `state.cc.stunned`, `state.poisoned` |
| `event.*` | What happened: the tag of a gameplay event | `event.death`, `event.kill` |
| `input.*` | Which input was pressed: carried by Input Actions, answered by grants | `input.attack`, `input.dodge` |
| `cooldown.*` | What a body is cooling down from | (yours: `cooldown.my.attack`) |
| `effect.*` | What an effect is: matched by immunity, cleansing, removal | `effect.damage`, `effect.debuff`, `effect.remove_on_death` |
| `data.*` | The name of a number handed to an effect | `data.damage`, `data.cost` |
| `cue.*` | A look and sound to play | `cue.hit` |
| `team.*` | A side | `team.monsters` |

Put your own tags under a part of your own: `state.my.burning`, `cooldown.my.attack`. It is a convention, not a rule: chapter 6's `my.aiming` is a root of its own and works the same. ES ships 131 tags, and reads or writes some of them itself (`state.dead`, `state.invulnerable`, `ability.death`…): see [Built-in Tags](./built-ins/tags.md).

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

## Conditions on Tags

Wherever a rule asks about a body's tags, it is made of the same three parts:

| Part | Passes when | Empty |
| --- | --- | --- |
| All of | The body holds every tag listed (parents count) | Requires nothing |
| None of | The body holds none of them | Forbids nothing |
| A query | The body's tags match the expression | No condition |

| Where | All of | None of | Query |
| --- | --- | --- | --- |
| An ability's **Details** | **Activation Required Tags** | **Activation Blocked Tags** | |
| An effect's **Require Tags to Apply/Continue This Effect** component, as it lands | **Require (Application)** | **Block (Application)** | **Application Query** |
| The same, while it lasts | **Require (Ongoing)** | **Block (Ongoing)** | **Ongoing Query** |
| A link of a combo graph | **Require Tags** | **Ignore Tags** | **Tag Query** |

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

`allOf(any(state.armed), none(state.stunned, state.dead))`: armed, and neither stunned nor dead.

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
| A **Tag Window** on a playing animation | `state.uncancelable` over a swing's commit | Never sent: each game that plays the animation adds it itself |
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

`my.aiming` is the tag [Example: Slow While Aiming](../movement/moves/modifiers.md#example-slow-while-aiming) had you declare. If it is already in a table of yours, leave that row where it is or move it here: a tag in two tables is still one tag. It would work in no table at all: declaring a tag only adds the comment and puts it in the picker.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A name will not go into **Tag** | It is not well formed: letters, digits, `_` and `-`, parts joined by single dots |
| Your tag is not in the picker | The table is not saved. Or nothing declares it: type it into the name field and **Use** it, it works undeclared |
| A rule about `state.cc` misses a stun | It should not: parents count. Unless it is an exact check (**Exact Match**, `anyExact`, an ability's **Input Tags**) |
| A key starts nothing, though the grant listens for the parent of the action's tag | **Input Tags** match exactly |
| A tag a script added on the player's game is not seen by the server | A loose tag is the copy's own. Add it on the server, with **Should Replicate** for everyone to see |
| A `new.tag` is on a body or an ability | A list's **+** was left on its placeholder |
| Assets that named a tag stopped matching after you renamed it | The table was not saved after the rename, so no redirect was written |

In Java: [Tags, Attributes and Effects in Java](./java/effects.md).
