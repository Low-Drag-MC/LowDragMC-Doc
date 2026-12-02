# Debugging the Gameplay Framework

How to see what a body's **Ability System** holds while the game runs: its attributes and what is changing them, the effects on it and how long they have left, its abilities and why one will not start, its tags. Then the commands that read and change them, the log lines, and a table of common symptoms. The debugger itself is described on [Debugger](../editor/debugger.md).

## Where to Look

| Tool | Shows | Use it for |
| --- | --- | --- |
| **F3 + E** | The Ability System's lines on a card at the left of the screen, for you and the body under your crosshair | A look while you play |
| `/es debugger`, or **Runtime** while simulating | The same lines in the **Ability System** tab of the debugger | Watching one body closely, beside the game |
| `/es attr <targets>` | One chat line per body: attributes, abilities, effects, tags | A quick listing, of several bodies at once |
| `/es tags <targets>` | The tags it holds, by layer | Why a tag condition passes or fails |
| `/es ability …`, `/es effect …` | Lists, and cheats to grant, start, cancel, apply and remove | Trying an ability or effect without wiring anything |
| The game's log | Lines starting `[es]` | Something named that does not exist, or a node used where it does nothing |

**F3 + E** and the debugger show the **server's** reading, refreshed five times a second. They need a singleplayer world or operator permission; without it the section says `the server will not say: debugging needs a singleplayer world or operator permission`.

## F3 + E

Hold **F3** and press **E**. Cards appear for the body you are (`You: …`) and for the body under your crosshair (`Looking at: …`): each body's **Ability System** lines on a card at the left, its movement on one at the right. Press again to hide them. They are not drawn while the F3 screen is up, nor with the interface hidden (**F1**).

<figure><img src="/assets/entitystudio/gameplay/gas-f3e.webp" alt="Wearing my_character with F3 + E on, a moment after /es effect apply @s my_poison: the left card You: Dev, its Player Input, Input Context, Controller and Script lines, then Ability System — body › Root: Attributes from es:armor to es:vanilla_shield with es:health 18 and es:stamina 30, override 0 ← my_no_fall under es:vanilla_fall_damage; Effects my_no_fall, es:stamina_regen tick in 0.25s, my_poison 2.65s left of 4.50s tick in 0.15s with grants state.poisoned and es:damage add_base 1; Abilities my_combo [input.attack] [input.attack.heavy] and my_dodge [input.dodge]; Tags cue.hit, mover.is_on_ground and state.poisoned (from effects)"><figcaption>The left card a moment after <code>/es effect apply @s my_poison</code>: <code>es:health 18</code> after two bites, <code>my_poison  2.65s left of 4.50s  tick in 0.15s</code> with what it grants and changes, and the tags it gives (<code>state.poisoned</code>, and <code>cue.hit</code> from its cue).</figcaption></figure>

The lines are the same as the debugger's, below.

## Opening the Debugger

1. `/es debugger`, or the **Runtime** tab during a [simulation](../editor/simulation.md).
2. Unfold your body down to the object that carries the **Ability System** (on `my_character`, the root object).
3. Double-click **Ability System**.

<figure><img src="/assets/entitystudio/gameplay/gas-debugger-swing.webp" alt="The debugger window: Hierarchy unfolded down to body · my_character, Root, Ability System selected; its tab, server reading: Attributes with es:stamina 26; Effects with es:stamina_regen dormant and es:stamina_regen_pause 0.80s left of 1s granting state.regen_paused.stamina; Abilities: my_combo ▶ running [input.attack] [input.attack.heavy], under it the task line Combo: Light1 @ 0.20; my_dodge [input.dodge]; Tags mover.is_on_ground and state.regen_paused.stamina (from effects)"><figcaption>One click: <code>my_combo  ▶ running</code>, and under it the combo it waits on, <code>Combo: Light1 @ 0.20</code>, the swing a fifth of a second in on the server; <code>es:stamina 26</code> after the cost, and the regeneration paused among the <b>Effects</b>.</figcaption></figure>

<figure><img src="/assets/entitystudio/gameplay/gas-debugger-poison.webp" alt="The same tab after /es effect apply @s my_poison: es:health 19; Effects my_poison 3.60s left of 4.50s tick in 0.10s, grants state.poisoned, es:damage add_base 1; Abilities my_combo and my_dodge idle; Tags cue.hit, mover.is_on_ground, state.poisoned (from effects)"><figcaption>After <code>/es effect apply @s my_poison</code>: <code>my_poison  3.60s left of 4.50s  tick in 0.10s</code> with its lines under it, <code>es:health 19</code> after the first bite. Modifiers that last, such as <code>override 0 ← my_no_fall</code>, show under their attribute.</figcaption></figure>

## The Ability System Section

Up to six blocks, each only when it has something to say. A body with an **Ability System** and nothing on it reads `an ability system with nothing on it`.

| Colour | Means |
| --- | --- |
| Yellow | A heading |
| White | A plain value |
| Light blue | Something is acting on it: an attribute not at its base, an ability running |
| Grey | Quiet: a dormant effect, a reason an idle ability cannot start, the lines under an entry |
| Purple | `[server only]`, see [What It Cannot Show](#what-it-cannot-show) |
| Red | Look at this: the cheats, a meta attribute that is not 0, an ability whose input is blocked, a blocked tag |

### 1. Cheats

`Cheats on the server:  cooldowns ignored  costs ignored  ability scale ×0.50`, in red, when any of the [cheats](#cheats) is on. It comes first because it changes what everything below means.

### 2. Attributes

| Line | Means |
| --- | --- |
| `es:health  17` | The attribute and its current value |
| `es:max_health  40  (base 20)` | Current and base differ: something is acting on it (light blue). The base is what instant effects left; the current is the base through every modifier |
| `      add_base 20  ← my_more_hearts` | Under it, each modifier and the effect it comes from. The operation is one of `add_base`, `multiply_additive`, `divide_additive`, `multiply_compound`, `add_final`, `override` |
| `← (no active effect)` | A modifier whose effect is gone (red): something is wrong |
| `es:damage  6  [meta]` | A meta attribute. Shown only when not 0, which between two hits it should be |
| `es:vanilla_armor  1  [server only]` | An attribute not sent to players' games: the `es:vanilla_*` dials, all but `es:vanilla_hurt_sound` |

Numbers are whole when they are, otherwise two decimals: `es:stamina  25.50`.

### 3. Effects

Headed by who holds a copy of the list, which the **Ability System**'s **Replication Mode** decides:

| Heading | Replication Mode |
| --- | --- |
| `Effects` | **Full**: every player's game has the list |
| `Effects  [server and owner]` | **Mixed**: the server and the player whose body it is |
| `Effects  [server only]` | **Minimal** |

| Part | Means |
| --- | --- |
| `my_poison` | The effect |
| ` ×2` | Its stacks, when more than one |
| `  2.50s left of 4.50s` | Time left of its duration. An **Infinite** one reads `0s left of 0s` today (it is meant to say `forever`): it is not about to run out |
| `  tick in 0.50s` | Time to its next periodic tick, for an effect with a **Period** |
| `  level 2` | Its level, when not 1 |
| `  [dormant]` | Asleep: its conditions are not met. The line turns grey |
| `      grants state.poisoned` | Under it, the tags it gives |
| `      es:damage  add_base 1` | Under it, each of its modifiers |

### 4. Abilities

Headed `Abilities  [server only]`. One line per granted ability:

| Part | Means |
| --- | --- |
| `my_attack` | The ability |
| `  level 2` | Its level, when not 1 |
| `  ▶ running` / `▶ running ×2` | It is running; `×2`, two runs at once (an **Instanced Per Execution** ability started again by a trigger, a script or a command; a key press on a running grant starts nothing) |
| `  — its input is blocked` | The body holds `state.ability_input_blocked` (red) |
| `  — on cooldown` | It is not running, and this is the first reason it could not start now (grey). See the table below |
| `  cooldown 1.40/2s` | Its cooldown: left / total. `cooldown forever` for one that never ends |
| `  [input 3, held]` | Granted with **Input ID** 3, and that id is pressed |
| `  [input.attack]` | Granted with **Input Tags**: each input tag it answers to |
| `  ← my_buff` | Granted by that effect |
| `      run 1`, `      run 2` | Under an ability running more than once, each run. One run gets no line of its own: its tasks follow straight under the ability |
| `        PlayMontageAndWait. MontageToPlay: …  (Currently Playing): …` | Under each run, every task it is waiting on, as the task describes itself: `WaitDelay. Time: 2.00. TimeLeft: 0.85`. A combo ability's run waits on its combo: `Combo: Light2 @ 0.14 → Light3`, see [Watching a Combo](./combos/multiplayer-and-debugging.md#watching-a-combo) |

| Reason | Means |
| --- | --- |
| `on cooldown` | Its cooldown tags are held |
| `cannot afford the cost` | A **Cost** or **Additional Costs** effect cannot be paid |
| `blocked by another ability` | A running ability's **Block Abilities With Tag** matches its **Asset Tags** |
| `blocked by an effect` | An effect's **Block Abilities with Tags** matches them: a stun |
| `tag requirements not met` | **Activation Blocked Tags** held, or **Activation Required Tags** missing |
| `the body is dead` | `state.dead` is held and the ability is not tagged `ability.death` |
| `its Can Activate Ability said no` | Its graph's **Can Activate Ability** answered false |
| `what it would cancel is outside the windows that let it` | Its **Cancel Abilities With Tag** would end the ability playing the body's montage, and that montage's **Interruptible Window**s do not let it in at this point. With **Buffer When Outside a Window** the press waits for one instead. See [Cancels and Buffering](./combos/cancels-and-buffering.md) |
| `the user's ability activation is inhibited` | A script called **Set User Ability Activation Inhibited** |
| `its ability system is switched off` | The component is switched off |

Only the first reason found is shown. The checks and the order they run in are on [What Is Checked Before It Starts](./abilities/granting-and-activation.md#what-is-checked-before-it-starts).

### 5. Tags

Every tag the body holds, with ` ×3` when held more than once. A tag marked `[server only]` is held in a layer that is not sent: tags added by a script without **Should Replicate**, tags given by effects, and the movement's `mover.*` tags, which each side works out for itself. Under **Replication Mode** **Full**, a tag an effect gives reads `(from effects)` instead: every player's game has the effects and works it out.

### 6. Blocked Ability Tags

Headed `Blocked ability tags  [server only]`. Tags no ability may start with right now, and who says so: `ability.dodge  by an ability running` or `ability.attack (except ability.behavior.usable_while_cc)  by an effect`. The crowd-control effects show five such lines.

### What It Cannot Show

::: info Limits of the reading
- It is the server's. Your own game's predicted run of an ability is not shown, nor what your game thinks the cooldown is.
- The lines are in English whatever the game's language.
- There is no view for gameplay cues.
:::

## Commands

All of `/es` needs operator permission (level 2). Their output is the server's view, in English.

### Reading

| Command | Prints |
| --- | --- |
| `/es attr <targets>` | One line per body: `#<entity id> <name>`, then every attribute sorted by id as `es:health=17.0`, with `(base 20.0)` when the base differs; every ability with `[ready]`, `[waiting]` or `[active]` (`x2` for two runs); every effect with ` x2` for stacks, its seconds left for a **Has Duration** one, and `[dormant]`; then `tags [ … ]` |
| `/es tags <targets>` | `#<entity id> <name> local { … } replicated { … }`: the tags held in each layer, with counts |
| `/es ability list <targets>` | `granted abilities of <name>:`, then each as `my_attack (LOCAL_PREDICTED - CLIENT_OR_SERVER)`, with `**ACTIVE**` when running |
| `/es effect list <targets>` | `active gameplay effects on <name>:`, then each as ` [<handle>] my_poison: Active (Stack: 1)` or `Inhibited` |

An ability's three states in `/es attr`:

| State | Means |
| --- | --- |
| `[ready]` | Not running |
| `[waiting]` | Running, and every run is waiting on a task or a delay: a montage playing, a cooldown wait |
| `[active]` | Running, and some run is waiting on nothing. If it stays like this, its graph reached a dead end without **End Ability**, and the ability will never end by itself |

A body without an **Ability System** answers `#… …: no ability system`.

An asset of your own library is printed by its short name, `my_attack`, as the debugger and **F3 + E** print it. The answers of `/es ability grant`, of `/es ability activate` given a name, and of `/es effect apply` still print its whole reference, the file it is in: `applied 'file(./ldlib2/assets/ldlib2/resources/global/my_poison.es_effect.nbt)' to Dev [3]`.

### Granting, Starting, Applying

| Command | Does |
| --- | --- |
| `/es ability grant <targets> <ability>` | Grants it at level 1, with no input. Says so if already granted |
| `/es ability activate <targets> <ability>` | Starts it as if by name, from the server. Not granted: grants it for one run. When the text is a tag something has already named, starts the granted abilities carrying it instead. A combo ability is refused, as it starts from a press: `'…' is a combo ability and was not started on Dev: a combo ability starts from a press — use its key, or Try Activate Combo At`. By tag, combo abilities are left out; when all it matches are combos, it is refused the same way |
| `/es ability cancel <targets> <text>` | Cancels every running ability whose id holds the text |
| `/es effect apply <targets> <effect> [level]` | Applies it from the body itself, at the level (1). Passes **no parameters**: each one the effect reads is its default, or 0, and the chat says so |
| `/es effect remove <targets> <effect or handle>` | A number is a handle from `/es effect list`; text removes every effect whose id holds it, every stack |

Names are found the way you would hope: the name itself if one has it, else the shortest id that holds what you typed. `/es effect apply @s poison` finds `es:poison`; `/es effect apply @s my_poison` finds yours.

::: warning Ids with a colon need quotes
`/es effect apply @s es:poison` is not accepted: the colon breaks the word. Type `poison`, or `"es:poison"` in quotes. **Tab** completes names and quotes them for you.
:::

### Cheats

| Command | Does |
| --- | --- |
| `/es ability ignorecooldowns <true/false>` | Cooldowns no longer stop an ability starting. A full **Commit Ability** still puts the cooldown on; **Commit Ability Cooldown** alone puts none on. A combo move's cooldown is neither asked nor put on |
| `/es ability ignorecosts <true/false>` | Costs no longer stop an ability starting. A full **Commit Ability** still pays them; **Commit Ability Cost** alone pays nothing. A combo move's **Cost** is neither asked nor paid |
| `/es ability globalscale <0–100>` | Scales the play rate of the montages **Play Montage And Wait** plays and of a combo's moves, and the time **Wait Delay** waits: 0.5 plays them at half speed, to watch a swing closely. 1 is normal. **Play Anim And Wait** is not scaled: lower its **Play Rate** instead |
| `/es ability ignorecooldowns` (no value) | Says what the three are set to |

They are for testing. They apply to every body in the world, every player's game is told, and while one is on, the red line tops every **Ability System** section. Set them back when you are done: they are not saved, and leaving a world does not reset them. In single player they stay set until the game is closed, so the next world you open starts with them on; a dedicated server keeps them until it stops.

## The Log

Lines from the gameplay framework start with `[es]`. Each is written once per game session, however often it happens, so a line from earlier still describes a problem that is still there.

| Line | Means |
| --- | --- |
| `no attribute set called '…', in the registry or the library — this body has none of its attributes` | **Attribute Sets** names a set that does not exist |
| `no ability asset called '…' — this body was not granted it` | An **Abilities** row names an ability that does not exist |
| `no ability set asset called '…' — this body was not given it` | **Ability Sets** names a set that does not exist |
| `ability set '…' names an ability '…' the library does not have — that row was not granted` | A row of an ability set |
| `… names '…', which is not an effect in the library` | An apply node names an effect that does not exist |
| `… was aimed at a …, which carries no Ability System component; it has no attributes to change` | The **Effects** folder's **Apply Gameplay Effect To Entity** was given a body without an **Ability System**: it applies nothing. In an ability, use the **Ability** folder's **Apply Gameplay Effect To Target**, which takes Target Data |
| `… ran on a client outside a prediction window and did nothing: attributes are the server's. Gate the graph on Has Authority.` | An effect applied in a script on a player's game, outside an ability: apply it on the server |
| `the cost '…' spends '…', which this body has no attribute set for — it can never pay it` | A stamina cost on a body without the `es:stamina` set |
| `nothing set the magnitude '…' this effect asked for; using 0` | An effect reads a parameter nobody passed, and has no default: `es:stamina_cost` without `data.cost` |
| `the cooldown effect '…' grants no tags and none were given beside it, …` | **Cooldown Seconds** without **Cooldown Tags**: nothing is cooling down |
| `the ability '…' has no Activate Ability entry in its graph, so there is nothing to run — open the asset and add one` | The ability's graph lost its **Event Activate Ability** |
| `'…' declares a period that evaluated to …, so it cannot tick — …` | A **Period** that worked out to 0 or less |
| `no effect asset called '…' — this body's incoming … is Minecraft's` | **Incoming Damage Effect** or **Incoming Healing Effect** names an effect that does not exist |
| `Perform Targeting names a targeting preset the library cannot resolve: '…'` | See [Targeting](./targeting.md) |

A cue that nothing answers, a tag nobody declared and a modifier on an attribute the body has not got are skipped without a line.

## Common Symptoms

| Symptom | Look at | Likely cause |
| --- | --- | --- |
| Left click does nothing | **Abilities** block; `/es attr @s` | Not granted. The grant's **Input Tags** is not the exact tag the action carries (`input.attack`, not a parent or child). First person: `my_combat` only works in third person. Blocked by a tag, on cooldown, or short of stamina: the reason is on the line |
| `my_attack` is listed twice | **Abilities**; `/es ability list @s` | Granted twice, by the **Abilities** row and by an ability set: one click starts both grants. Keep one |
| An ability starts again while running | `▶ running ×2` | **Instanced Per Execution**, started again by a trigger, a script or a command (a key press on a running grant starts nothing): give it **Block Abilities With Tag** with its own asset tag, see [Two Kinds of Instance](./abilities/ability-editor.md#two-kinds-of-instance) |
| An ability never ends | `/es attr`: `[active]` that stays | The graph reaches no **End Ability** on some path: wire **On Completed**, **On Interrupted** and **On Cancelled** |
| The zombie takes no damage | The log | The **Effects** folder's **Apply Gameplay Effect To Entity** was used; the trace missed (too short, wrong channel); the effect is not in the library |
| The zombie barely takes damage | The ability's graph | `es:damage` was given no `data.damage`, and hits with an attack power of 1: 0.94 through a zombie's armour of 2. See [Example: The Attack Decides the Damage](./effects/calculations.md#example-the-attack-decides-the-damage) |
| The cooldown does not stop a second press | **Abilities**: no `cooldown` | **Cooldown Seconds** set without **Cooldown Tags** |
| Stamina never comes back | **Effects**: no `es:stamina_regen` | The regeneration is not on the body (put it in an ability set's **Effects**), or the body has no `es:stamina` set |
| More max health in the set changes nothing | **Attributes**: `es:max_health` | A body already in the world takes the set's change the next time its **Ability System** loads: leave and rejoin, or put the prefab on again. To raise it during play, use an effect, see [Example: Ten More Hearts](./attributes.md#example-ten-more-hearts) |
| No spark on a zombie | | The cue is named on the effect, and the zombie has no **Ability System**: play it from the ability, see [Example: a Spark Where the Blade Lands](./cues.md#example-a-spark-where-the-blade-lands) |
| The dash plays twice, or the player is pulled back | `my_controls` | Chapter 6's `my_dash` entry and its Server RPC `dash` are still there beside the ability. Delete them; keep the **On Root Motion** entry |
| A stunned body still attacks | **Blocked ability tags**; the ability's **Asset Tags** | The ability has none of `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry` |
| Numbers are back to default after rejoining | | Attributes, effects and tags are not saved: see [Not Saved](./vanilla-health-and-damage.md#not-saved) |
| A combo's second click does nothing, or a swing fades out at once | The combo's task line | See the combo section's [Symptoms](./combos/multiplayer-and-debugging.md#symptoms) |
