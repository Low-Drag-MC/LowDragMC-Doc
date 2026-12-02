# Effects

A **Gameplay Effect** is anything that happens to a body and can be described in advance: a sword hit, a poison, ten seconds of armour, a stun, a cooldown, the stamina a swing costs. It is the one way anything changes a body's attributes, and the usual way a body gets tags, has its abilities blocked or is pushed. This section explains what an effect is, then covers what it is made of, how long it lasts, what else it can do, the formulas behind damage, and how scripts put one on a body.

| Page | Covers |
| --- | --- |
| [Modifiers and Magnitudes](./modifiers.md) | The **Modifiers** rows, the six operations, the four ways a number is worked out, and the parameters an applier passes in |
| [Duration, Period and Stacking](./duration-and-stacking.md) | **Timing** and **Stacking**: how long, how often, and what a second application does. The poisoned blade |
| [Effect Components](./components.md) | The fifteen kinds of rule an effect can carry besides numbers: tags, immunity, cures, chance, knockback, the damage type… |
| [Calculations](./calculations.md) | **Executions**: the built-in damage formula and formulas of your own |
| [Applying Effects in Scripts](./applying.md) | Which node to use where, specs, removing and reading effects, the events, and what reaches a body with no Ability System |

Before making an effect of your own, look at the 29 ES ships ([Built-in Effects and Formulas](../built-ins/effects.md)) and at how they are meant to be used together ([Using the Standard](../built-ins/recommended-usage.md)).

## What an Effect Is

An effect is a **template**. The asset says what should happen: how long, which attributes change and by how much, which tags the body holds, which abilities are blocked or interrupted. Applying it makes a copy of that template for one body, at one moment, from one applier, and puts the copy on the body. An instant effect does its work and leaves nothing; a lasting one stays on the body as an **active effect** until its time runs out or something removes it.

The same asset can be applied any number of times, to any number of bodies, by anyone: one `es:stun` serves every stun in the game.

### Effects, Attributes and Tags

Three things work together on a body. Effects are the part that acts; attributes and tags are what they act on, and what everything else reads.

```mermaid
flowchart LR
    E["Effect"] --> A["Attributes"]
    E --> T["Tags"]
    E --> B["Blocks abilities"]
    T --> R["Abilities, AI, effects decide"]
    A --> R
```

| Part | Is | What an effect does to it | Example |
| --- | --- | --- | --- |
| [Attributes](../attributes.md) | The body's numbers | Changes them through its **Modifiers** and **Executions** | `es:damage` 6 is a hit of 6, which the body's armour then reduces; `es:armor` +10 for ten seconds |
| [Tags](../tags.md) | Names that mark what is true of the body now | Gives them while it is on (**Grant Tags to Target Actor**); carries tags of its own that say what it is (asset tags) | `es:stun` gives `state.cc.stunned`, and is itself an `effect.debuff` |
| [Abilities](../abilities/index.md) | What the body can do | Blocks or interrupts them by their tags, and can grant new ones | `es:stun` blocks every ability tagged `ability.attack` |

Rules are written against tags, not against effects. An ability says "not while `state.cc` is held", not "not while `es:stun` is on"; a cleanse removes "every `effect.debuff`", not a list of effects. So a new stun, from you or from another mod, is stopped by every immunity and removed by every cleanse that already exists, as long as it uses the standard tags. That is why the built-in effects and the standard tag names are the recommended starting point: see [Using the Standard](../built-ins/recommended-usage.md).

### One Application: the Spec

What actually lands on a body is a **spec**: the effect asset, plus everything about this one application.

| Part of a spec | Set by | For |
| --- | --- | --- |
| The effect | The applier | What to do |
| Its level | The applier (1 by default) | Numbers that grow with the level |
| Where it came from | The applier: who, which ability, which hit | "Scales with the attacker's attack power", kill credit, a formula reading the hit |
| Parameters | The applier, each under a `data.*` tag | The numbers the effect leaves to whoever applies it |
| Added tags | The applier | Extra tags this one application gives, or counts as |

**Parameters** make one asset serve many uses. An effect whose number is set to **Magnitude From** **Parameter** reads it from the spec: this blow passes `data.damage` 3 and that one 8, this stun `data.duration` 0.5 and that one 2. The built-in effects all read their numbers this way, each with a default for when nothing is passed (a stun without `data.duration` lasts a second). Each effect gets only the numbers given to it, and the effect editor's **Parameters It Reads** lists what it expects. See [Parameters](./modifiers.md#parameters) for the rows and the standard names, and [Making a Spec First](./applying.md#making-a-spec-first) for building one in a script.

Wherever an effect is named to be applied (an attack window, a combo move's **Start Effects** ([Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md)), an ability's **Cost**, an ability set's **Effects**), the row has a **Parameters** list for exactly this.

## Three Kinds

The **Duration** row at the top of an effect decides what kind it is. It also decides what its **Modifiers** do to an attribute's two numbers, its base and its current value (see [Attributes and Attribute Sets](../attributes.md)).

| **Duration** | What its modifiers do | Lasts | Typical use | Built-in examples |
| --- | --- | --- | --- | --- |
| **Instant** (default) | Move the attribute's **base** once. Nothing stays on the body | One moment | A hit (`my_damage`), a potion, a resource spent | `es:damage`, `es:healing`, `es:stamina_cost`, `es:knockback`, `es:cleanse` |
| **Has Duration** | Sit on the **current** value while the effect is on, and come off with it. The base never moves | **Duration Magnitude** seconds | Ten seconds of armour, a stun | `es:stun`, `es:cooldown`, `es:invulnerable` |
| **Infinite** | The same as Has Duration | Until something takes it off | A passive bonus (`my_more_hearts`) | Only with a period: the regenerations |

A lasting effect (**Has Duration** or **Infinite**) given a **Period** is **periodic**, and works differently: its modifiers are not held at all. Every period it moves the base, as an instant effect would, again and again. That is a damage over time (`my_poison`, `es:poison`, `es:burning`) or a regeneration (`es:stamina_regen`: **Infinite**, a period of 0.25 seconds). See [Duration, Period and Stacking](./duration-and-stacking.md).

| Kind | In one sentence |
| --- | --- |
| Instant | Happens once and leaves nothing |
| Lasting | Holds something (numbers, tags, blocks) for as long as it is on |
| Periodic | Happens again every period for as long as it is on |

| | Example | Kind | Its modifier |
| --- | --- | --- | --- |
| One hit | `my_damage` ([Your First Ability](../first-ability.md#_4-make-the-damage)) | **Instant** | `es:damage` **Add (Base)** 6 |
| Never hurt by a fall | `my_no_fall` ([Vanilla Health and Damage](../vanilla-health-and-damage.md#example-no-fall-damage)) | **Infinite** | `es:vanilla_fall_damage` **Override** 0 |
| Ten more hearts | `my_more_hearts` ([Attributes and Attribute Sets](../attributes.md#example-ten-more-hearts)) | **Infinite** | `es:max_health` **Add (Base)** 20 |
| A poisoned blade | `my_poison` ([Duration, Period and Stacking](./duration-and-stacking.md#example-a-poisoned-blade)) | **Has Duration** 4.5 s, **Period** 1 s | `es:damage` **Add (Base)** 1, each second |

::: info There is no "set attribute" node
A script changes an attribute only by applying an effect. The nodes that read attributes are on [Attributes and Attribute Sets](../attributes.md#in-scripts); the ones that apply effects are on [Applying Effects in Scripts](./applying.md).
:::

## What Happens When One Lands

```mermaid
flowchart LR
    A["Apply"] --> I["Immunity"]
    I --> C["Components allow"]
    C --> X["Instant: execute"]
    C --> S["Lasting: stack or new"]
    S --> W["Awake or dormant"]
    X --> D["Applied"]
    W --> D
```

| Step | What happens | Can stop it here |
| --- | --- | --- |
| Immunity | Every awake effect on the body with an **Immunity to Other Effects** component is asked whether it turns this one away | An immunity. The body's **On Gameplay Effect Blocked By Immunity** runs |
| Components allow | Each component may refuse: **Require Tags to Apply/Continue This Effect** checks the body's tags, **Chance To Apply This Effect** rolls its dice, **Knock Up Target** refuses a body that cannot be thrown | Any one of them |
| Instant: execute | An instant effect moves the base values, runs its formulas, plays its cues, and is over. Nothing is left on the body | |
| Lasting: stack or new | A lasting effect that stacks lands on the one already there, if any (see [Stacking](./duration-and-stacking.md#stacking)); otherwise it goes on as a new active effect | A stack at its limit that denies overflow |
| Awake or dormant | It goes on awake: its modifiers, tags and blocks take hold. If the body fails its **Require (Ongoing)** tags, it goes on dormant instead: present, counting down, doing nothing until the tags allow it | |
| Applied | Every component that acts "on application" runs (knockback, cancelling abilities, removing other effects, additional effects), then the body's **On Gameplay Effect Applied To Self** | |

## Making One

<figure><img src="/assets/entitystudio/gameplay/effect-editor.webp" alt="A new effect, my_effect, open in its own tab with every group folded and numbered 1 to 7: Parameters It Reads, Timing, Modifiers, Stacking, Gameplay Cues, Components, Executions; Save and the status Saved boxed at the top"><figcaption>A new effect in its tab, every group folded: the numbers are those of <a href="#the-seven-groups">The Seven Groups</a> below. Boxed at the top: <b>Save</b> and the status.</figcaption></figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Effect**, and pick your own folder.
2. Right-click empty space → **Add a New Resource**. Right-click the new asset → **Rename**. The name is the effect's id: `my_damage.es_effect.nbt` is `my_damage`.
3. Double-click it. It opens in a tab of its own, as an input action does.
4. Set its rows, then **Save**.

| Part of the tab | |
| --- | --- |
| **Save** | Writes the asset. Until you press it the edits live only in this tab, and the status says **Unsaved changes** |
| Status | **Saved**, **Unsaved changes**, or **Read-only (built-in)** |
| **Create Editable Copy** | Only on a built-in effect: asks for a folder you can write to and a name, puts the copy there, and opens the copy in a tab of its own, ready to edit |

The built-in effects (`es:damage`, `es:stun`, `es:poison`…) are in the **registered** folder of the same page and open read-only. A file of your own with the same name does not replace a built-in: copy it under a name of its own, and use the copy. See [Starting From a Built-in](../built-ins/index.md#starting-from-a-built-in) and [Built-in Effects and Formulas](../built-ins/effects.md).

### The Seven Groups

| # | Group | Open at first | What it holds | Page |
| --- | --- | --- | --- | --- |
| 1 | **Parameters It Reads** | Yes | Nothing to edit: a readout of every number this effect expects its applier to pass, where it is read, and what it is worth when nobody passes it | [Parameters](./modifiers.md#parameters) |
| 2 | **Timing** | Yes | **Duration**, and under it the duration, the period and their rows | [Duration, Period and Stacking](./duration-and-stacking.md) |
| 3 | **Modifiers** | Yes | One row per attribute it changes | [Modifiers and Magnitudes](./modifiers.md) |
| 4 | **Stacking** | No | What a second application does | [Stacking](./duration-and-stacking.md#stacking) |
| 5 | **Gameplay Cues** | No | Which cue tags play as it goes on, ticks and comes off | [Gameplay Cues](../cues.md#from-an-effect) |
| 6 | **Components** | No | Every rule that is not a number | [Effect Components](./components.md) |
| 7 | **Executions** | No | Formulas run after the modifiers | [Calculations](./calculations.md) |

Rows left half-filled (a modifier with no **Attribute**, an execution with no formula and no effects, a cue row with no tags) are dropped when the effect is saved.

## Who Can Apply One

Attributes are the server's, so applying is the server's too.

| Where the apply node runs | What happens |
| --- | --- |
| On the server | It applies |
| In an ability, on the client of the player who started it | It applies at once as a prediction, to the player's own body or to a target that has an Ability System, and the server's run applies it for real. See [Abilities](../abilities/index.md) |
| Anywhere else on a client (an **Input Action** entry, a client's **On Tick**) | Nothing happens. The log says so once (`… ran on a client outside a prediction window and did nothing`) |

Even inside a predicted ability, three parts are the server's alone: a periodic effect's ticks, formulas (**Executions**), and anything applied to a body without an Ability System, such as a vanilla zombie. A prediction the server does not agree with is taken back.

## Next

Start with [Modifiers and Magnitudes](./modifiers.md): every number on the other pages is worked out the way it describes.
