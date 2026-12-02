# Duration, Period and Stacking

How long an effect stays on a body, how often it acts while it does, and what happens when it lands on a body that already has it. This page covers every row of the **Timing** and **Stacking** groups, how the clock really runs, recipes for the usual shapes, and the poisoned blade `my_poison`.

## Timing

The rows under **Duration** change with it: an **Instant** effect has none, a lasting one shows the period, and only **Has Duration** shows how long.

| Row | Shown for | Default | What it does | Pitfall |
| --- | --- | --- | --- | --- |
| **Duration** | Always | **Instant** | **Instant**, **Has Duration** or **Infinite**. See [Three Kinds](./index.md#three-kinds) | |
| **Duration Magnitude** | **Has Duration** | **Scalable Float**, **Magnitude** 5 | How long, in seconds. Any of the [four forms](./modifiers.md#the-four-forms): a number, a number by level, one read off an attribute, one the applier passes (`data.duration`) | A **Parameter** nobody passed is 0: the effect ends as it lands. Read the standard `data.duration` and turn on **Default When Unset**, as every built-in does |
| **Max Duration Magnitude** | **Has Duration** | **Scalable Float**, **Magnitude** 0 | The longest it may last, in seconds, a stack that extends it included. 0 or less: no limit | |
| **Period (seconds)** | **Has Duration**, **Infinite** | 0 | How often it executes, and a **Level Curve** under it. 0: it never does, it just holds its modifiers | A curve that brings it to 0 at some level: it cannot tick, and the log says so once |
| **Execute On Application** | A period above 0 | On | Executes once as it lands instead of waiting out its first period, and on the next tick whenever a new stack starts the period over | Off, a poison does nothing for its first second |
| **Period Inhibition Policy** | A period above 0 | **Never Reset** | What the period does when the effect wakes from dormancy. See [Dormant Effects](#dormant-effects) | |

### Holding or executing

| | Lasting, no period | Lasting with a period |
| --- | --- | --- |
| Its modifiers | Sit on the current value while it is on; come off with it | Are never held. Each period they move the base, as an instant effect would |
| `es:armor` **Add (Base)** 10 | +10 for as long as it lasts, then back | +10 to the base every period, kept for good |
| `es:damage` **Add (Base)** 1 | Nothing (see [Modifiers and Magnitudes](./modifiers.md#recipes)) | One damage every period |
| Its formulas (**Executions**) | Never run: a formula runs only when an effect executes | Run every period |
| Where the period runs | | On the server only. A tick is never predicted |

## How the Clock Runs

Both clocks count down on the server, a game tick at a time; a client's copy counts from the moment the server started it, so a buff ends at the same time everywhere. In each tick the period goes first, then the duration.

`my_poison` below: **Has Duration** 4.5, **Period** 1, **Execute On Application** on.

| Time | What happens |
| --- | --- |
| 0 s | It lands and bites at once (**Execute On Application**) |
| 1 s, 2 s, 3 s, 4 s | A bite each |
| 4.5 s | The duration runs out; it comes off. Five bites in all |

A bite that falls due on the very moment the duration runs out still lands, before the effect comes off. So a duration that is a whole number of periods gets one bite more than its seconds: 5 s with a one-second period and **Execute On Application** on bites six times (0 s to 5 s). The built-in `es:poison` (6 s) bites seven times and `es:burning` (4 s) five. `my_poison`'s 4.5 s stops short of the bite at 5 s: five.

A long, slow tick does not swallow bites: every period that fell due in it executes.

### Dormant Effects

An effect whose **Require Tags to Apply/Continue This Effect** component stops being met goes dormant ([Effect Components](./components.md#require-tags-to-apply-continue-this-effect)). While dormant its modifiers, tags and blocks are off, but both clocks keep running: a ten-second buff that sleeps for four has six left when it wakes. Periods that fall due while it sleeps do nothing.

| **Period Inhibition Policy** | When it wakes |
| --- | --- |
| **Never Reset** (default) | The ticks carry on on their old rhythm |
| **Reset Period** | The next tick is a whole period after it wakes |
| **Execute and Reset Period** | It ticks on the next game tick, then a whole period later |

## Stacking

The **Stacking** group (folded) decides what a second application of the same effect does. Its rows appear once **Stack** is not **None**.

| Row | Default | What it does |
| --- | --- | --- |
| **Stack** | **None** | **None**: every application is an effect of its own with its own clock; two poisons bite twice. **Aggregate by Source**: one stack per applier; two archers poison a target separately. **Aggregate by Target**: one stack per body, whoever applied it |
| **Stack Limit** | 0 | The most stacks it holds. 0: no limit |
| **On New Stack (Duration)** | **Refresh on Successful Application** | **Refresh on Successful Application**: the clock starts over. **Never Refresh**: it ends when the first application would have. **Extend Duration**: the new application's duration is added to what is left, up to **Max Duration Magnitude** |
| **On New Stack (Period)** | **Reset on Successful Application** | **Reset on Successful Application**: the period starts over, and with **Execute On Application** it executes on the next tick. **Never Reset**: it keeps its rhythm |
| **On Expiry** | **Clear Entire Stack** | When the clock runs out. **Clear Entire Stack**: all of it goes. **Remove Single Stack and Refresh Duration**: one stack falls off and the clock starts over, so stacks decay one at a time. **Refresh Duration**: the clock starts over and nothing comes off, so it lasts until something removes it |
| **Stacks Scale Modifiers** | On | On: three stacks of a −2 armour line are −6, and a periodic tick bites three times as hard. Off: the count is just a count, the line stays −2 |
| **Overflow** (folded) | | What an application past the limit does. See [Overflow](#overflow) |

::: warning Reset on Successful Application without Execute On Application
Each new stack starts the period over. Reapplied faster than the period, the effect never ticks at all. Keep **Execute On Application** on, or choose **Never Reset**.
:::

### What a New Stack Does

1. The count becomes the old count plus the new application's stacks (one, unless its applier set more), no higher than **Stack Limit**.
2. The effect is now made of the newest application: its level, its parameters, its applier. A stack of burning landed last by you counts as yours.
3. The clock follows **On New Stack (Duration)**; the period follows **On New Stack (Period)**.
4. The modifiers are worked out again for the new count.
5. The effect's cues play again, unless **Suppress Stacking Cues** is on ([Gameplay Cues](../cues.md#from-an-effect)).
6. Components that act on application (knockback, cancelling abilities, additional effects) act again: a stack is an application.

### How Stacks Scale a Line

With **Stacks Scale Modifiers** on, a line worth `m` for one stack is worth, for `n` stacks:

| **Operation** | `n` stacks | 3 stacks of `m` |
| --- | --- | --- |
| **Add (Base)**, **Add (Final)** | `m × n` | 2 → 6 |
| **Multiply (Additive)**, **Divide (Additive)** | `1 + (m − 1) × n` | 1.2 → 1.6 |
| **Multiply (Compound)** | `m` to the power `n` | 1.2 → 1.728 |
| **Override** | `m`, whatever the count | 0 → 0 |

A formula's answer (**Executions**) is multiplied by the count whatever this row says, unless the formula itself says it handled the count: see [Calculations](./calculations.md#your-own-calculation).

### Overflow

| Row | Default | What it does |
| --- | --- | --- |
| **Overflow Effects** | Empty | Effects applied whenever an application would take the stack past its limit (the sixth hit on a stack of five), each given that application's parameters. They fire whether or not the application is then turned away |
| **Deny Overflow Application** | Off | Off: at the limit an application still lands, refreshing the clock as **On New Stack (Duration)** says, with the count held at the limit. On: at the limit it is turned away and changes nothing; short of the limit only the stacks that fit land |
| **Clear Stack On Overflow** | Off | Shown only with **Deny Overflow Application**: the overflowing application takes the whole stack off as well |

## Recipes

| You want | **Stack** | Other rows |
| --- | --- | --- |
| A poison that stacks to three | **Aggregate by Target** | **Stack Limit** 3 (`my_poison`, below) |
| Given again, starts over; never more than one | **Aggregate by Target** | **Stack Limit** 1, **On New Stack (Period)** **Never Reset**. This is how the built-in stun, poison and burning are made |
| Each attacker's bleed ticks on its own | **Aggregate by Source** | |
| Credited to whoever applied it last | **Aggregate by Target** | **Stack Limit** 1: the stack takes on the newest application, applier included |
| Stacks fall off one at a time | **Aggregate by Target** | **On Expiry** **Remove Single Stack and Refresh Duration** |
| Each hit adds time, up to twenty seconds | **Aggregate by Target** | **Stack Limit** 1, **On New Stack (Duration)** **Extend Duration**, **Max Duration Magnitude** 20 |
| Bursts at five stacks | **Aggregate by Target** | **Stack Limit** 5, **Overflow Effects** your burst effect, **Deny Overflow Application** on, **Clear Stack On Overflow** on |
| A mark counted, not made stronger | **Aggregate by Target** | **Stacks Scale Modifiers** off; read the count with **Get Active Gameplay Effect Stack Count** ([Applying Effects in Scripts](./applying.md#reading-and-changing-active-effects)) |
| Every application separate | **None** | |
| A cooldown effect of your own | **None** | Never stack a cooldown: different abilities' cooldowns would merge into one copy, holding only the newest one's tags and time |

### As the Built-ins Do It

The standard effects use a few shapes. Copy the one that matches when you make an effect of the same kind, so yours behaves like the built-ins next to it.

| Shape | **Duration** | **Duration Magnitude** | Period | **Stack** | Built-ins |
| --- | --- | --- | --- | --- | --- |
| A state that restarts when given again | **Has Duration** | **Parameter** `data.duration`, with a **Default** | None | **Aggregate by Target**, **Stack Limit** 1, **On New Stack (Period)** **Never Reset**, the rest as they come | The crowd controls, `es:invulnerable`, `es:super_armor`, `es:cc_immune`, `es:guard_broken`, `es:poise_broken` |
| A damage over time that restarts | **Has Duration** | **Parameter** `data.duration`, with a **Default** | 1 s, **Execute On Application** on | As above, and a **Damage Type** component ([Effect Components](./components.md#damage-type)) | `es:burning`, `es:poison` |
| One copy per use | **Has Duration** | **Parameter** `data.duration`, with a **Default** | None | **None** | `es:cooldown`, `es:timed_state` |
| An always-on regeneration | **Infinite** | | 0.25 s, **Execute On Application** off | **Aggregate by Target**, **Stack Limit** 1 | `es:stamina_regen`, `es:mana_regen`, `es:poise_regen` |
| A pause as long as an attribute says | **Has Duration** | **Attribute Based** on the target's delay attribute | None | As the states | `es:stamina_regen_pause`, `es:mana_regen_pause`, `es:poise_regen_pause` |
| As long as a throw flies | **Has Duration** | **Custom Calculation** `es:knockup_flight_time` | None | As the states | `es:knockup` |

Every one of them is listed with its numbers on [Built-in Effects and Formulas](../built-ins/effects.md).

## Example: a Poisoned Blade

Every slash of `my_attack` also poisons what it hits: one damage a second for 4.5 seconds, stacking to three.

<figure><img src="/assets/entitystudio/gameplay/poison-effect.webp" alt="my_poison open with Timing and Stacking unfolded: Duration Has Duration, Duration Magnitude Scalable Float 4.5, Max Duration Magnitude 0, Period (seconds) 1, Execute On Application on, Period Inhibition Policy Never Reset; Stack Aggregate by Target, Stack Limit 3, Refresh on Successful Application, Reset on Successful Application, Clear Entire Stack, Stacks Scale Modifiers on"><figcaption><code>my_poison</code>'s <b>Timing</b> and <b>Stacking</b>: 4.5 seconds, a bite each second from the moment it lands, stacking by target to 3, the three policies as they come.</figcaption></figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Effect** → **Add a New Resource**, named `my_poison`. Open it.
2. **Timing**: **Duration** **Has Duration**. Leave **Duration Magnitude** on **Scalable Float** and set its **Magnitude** to 4.5. **Period (seconds)** 1. **Execute On Application** stays on.
3. **Modifiers** → **+**: **Attribute** `es:damage`, **Operation** **Add (Base)**, **Magnitude** 1.
4. **Stacking**: **Stack** **Aggregate by Target**, **Stack Limit** 3. Leave the rest.
5. **Components** → **+**: the new row is a **Grant Tags to Target Actor**; set its **Tags** to `state.poisoned`. **+** again, **Kind** **Tags This Effect Has (Asset Tags)**, **Tags** `effect.debuff`, `effect.damage.poison` and `effect.remove_on_death`. See [Effect Components](./components.md).
6. **Save**.
7. Open `my_attack`. After the node that applies `my_damage` to the hit, add another **Apply Gameplay Effect To Target** from the **Ability** folder: **Target Data** from the same target data, **Effect** `my_poison`. **Save**.

| Why | |
| --- | --- |
| 4.5 seconds, not 5 | Five bites, at 0 s to 4 s. With 5 seconds the bite due as it runs out would land too: six. See [How the Clock Runs](#how-the-clock-runs) |
| `es:damage`, not `es:health` | A real hurt: the body flashes red, makes its hurt sound, and knows who hurt it. A line on `es:health` would only set the health |
| No **Damage Type** | Each bite is dealt as your own attack, so the target's armour reduces it as it reduces the slash: 1 through a zombie's 2 armour is 0.94. Add a **Damage Type** component with `es:poison` to bite through armour, as `es:poison` does ([Effect Components](./components.md#damage-type)) |
| **Aggregate by Target**, **Stack Limit** 3 | Three slashes make one effect of three stacks, not three poisons; a fourth keeps it at three and starts its clock over |
| **Execute On Application** with the default **Reset on Successful Application** | Each new stack bites on the next tick, at the new count |
| `state.poisoned` | The standard tag for a poisoned body, the one `es:poison` gives: every rule that asks whether the body is poisoned (an ability's tag requirements, a modifier's **Only When**, a cure) catches yours and the built-in alike. On a vanilla mob the tag is kept in ES's own record of it and only ES's effects see it |
| `effect.debuff`, `effect.damage.poison`, `effect.remove_on_death` | What the effect is, in the standard's words: the built-in `es:cleanse` removes every `effect.debuff`, a poison immunity turns away `effect.damage.poison`, and death takes off `effect.remove_on_death`. The same three `es:poison` carries |
| The **Ability** folder's apply node | It takes the target data, and reaches a zombie. The **Effects** folder's **Apply Gameplay Effect To Entity** does not: see [Applying Effects in Scripts](./applying.md) |

### Try It

In survival, at night, with a zombie in front of you:

| Do | See |
| --- | --- |
| One slash | The blade's hit and the first bite land together; four more bites follow, a second apart, each losing 0.94 (1 through the zombie's 2 armour) and flashing red |
| Three slashes in quick succession | Each slash bites at once, worth the stack count (1, then 2, then 3; through the zombie's armour 0.94, 1.92, 2.94), and every bite after the third is worth 3 (2.94) |
| `/es effect apply @s my_poison` | It bites you, five times. **F3+E** shows it under **Effects**: `my_poison  2.50s left of 4.50s  tick in 0.50s`, with `grants state.poisoned` under it. Applied three times: `my_poison ×3` |

A zombie has 20 health, so three slashes and the bites after them kill it before you can watch. To see the bites of 3 go on, give it more:

```
/summon minecraft:zombie ~ ~ ~3 {NoAI:1b,Health:60f,attributes:[{id:"minecraft:generic.max_health",base:60d}]}
```

The zombie shows no poison cloud or other cue: a body without an Ability System plays no cues for the effects on it. See [Example: Poison Puffs on Each Bite](../cues.md#example-poison-puffs-on-each-bite).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/poison.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/poison.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/poison.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/poison.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Two zombies with no AI and health bars. One slash on the left one: 6 and a bite of 1 together (13), then a bite a second down to 9. Three quick slashes on the 60-health one: 6 and 1, 6 and 2, 6 and 3, then 3 a second, down to 24. Recorded before armour reduced an effect's damage: today the zombies' 2 armour makes the slash 5.904 and the bites 0.94, 1.92 and 2.94, so the left one ends at 9.396 and the right one at 24.728.</figcaption>
</figure>

## Pitfalls

| Symptom | Cause |
| --- | --- |
| One bite more than the seconds it lasts | The duration is a whole number of periods: a bite due as it runs out still lands. Take half a period off for one fewer |
| A bite worth less than its line | The target's armour reduced it: the effect has no **Damage Type**, or names one armour reduces |
| A poison does nothing for its first second | **Execute On Application** is off |
| A fast-reapplied effect never ticks | **On New Stack (Period)** **Reset on Successful Application** with **Execute On Application** off |
| Two applications stack up to twice the effect when you wanted a restart | **Stack** is **None**: each application is its own effect. Use **Aggregate by Target** with **Stack Limit** 1 |
| An effect never comes off | **On Expiry** is **Refresh Duration**, or **Duration** is **Infinite** |
| An effect ends the moment it lands | Its **Duration Magnitude** reads a parameter nobody passed |
| Damage on a lasting effect does nothing | It has no **Period**: a meta attribute needs one. The editor marks the line `Changes nothing: a meta attribute` |
| A poisoned body's bite count looks wrong on a client | Periods run on the server; check **F3+E** or `/es debugger`, which read the server |
