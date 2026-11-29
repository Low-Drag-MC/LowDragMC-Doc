# Effect Components

Everything an effect does besides changing numbers is a component: the tags it gives, what it requires, what it makes a body immune to, what it cures, the abilities it blocks, the push it gives. This page covers how components are added, all fourteen kinds with every row, and the knockback on `my_damage`.

## Adding One

**Components** (folded) → **+** adds a row. Its first row is **Kind**, a dropdown of the fourteen kinds; a new row starts as **Grant Tags to Target Actor**. Under **Kind** are only the rows that kind reads. Switching the kind keeps what you typed for the old one, should you switch back; the other kind's rows are simply not used.

An effect may hold any number of components, several of one kind included. They act in the order the list shows them; drag a row to reorder.

<figure><img src="/assets/entitystudio/gameplay/component-kinds.webp" alt="An effect's Components group with one new row, its Kind list open on the fourteen kinds, from Grant Tags to Target Actor to Apply Vanilla Mob Effect"><figcaption><b>Components</b> → <b>+</b>, and the new row's <b>Kind</b> list. The list shows five at a time and scrolls; here it is drawn whole.</figcaption></figure>

## The Fourteen Kinds

| **Kind** | Rows | What it does | When |
| --- | --- | --- | --- |
| [Grant Tags to Target Actor](#grant-tags-to-target-actor) | **Tags** | The body holds these tags | While awake |
| [Tags This Effect Has (Asset Tags)](#tags-this-effect-has-asset-tags) | **Tags** | Says what the effect is, for queries, cures and immunity | Always; given to nobody |
| [Require Tags to Apply/Continue This Effect](#require-tags-to-apply-continue-this-effect) | **Require (Application)**, **Block (Application)**, **Application Query**, **Require (Ongoing)**, **Block (Ongoing)**, **Ongoing Query**, **Remove When** | Lands only on a body with the right tags; sleeps or comes off as they change | As it lands; as the tags change |
| [Block Abilities with Tags](#block-abilities-with-tags) | **Tags**, **Except** | Matching abilities may not start | While awake |
| [Cancel Abilities with Tags](#cancel-abilities-with-tags) | **Tags**, **Except** | Matching running abilities are cancelled | Each application |
| [Immunity to Other Effects](#immunity-to-other-effects) | **Effect Queries** | Matching effects are turned away | While awake |
| [Remove Other Effects](#remove-other-effects) | **Effect Queries** | Matching effects on the body come off | Each application |
| [Chance To Apply This Effect](#chance-to-apply-this-effect) | **Chance** | It lands only some of the time | As it lands |
| [Apply Additional Effects](#apply-additional-effects) | **Copy Data From Original Spec**, **On Application Gameplay Effects**, **On Complete Always / Normal / Prematurely** | More effects, with it and as it comes off | Each application; as it comes off |
| [Grant Gameplay Abilities](#grant-gameplay-abilities) | **Abilities Granted** | The body has these abilities | While awake |
| [Knock Back Target](#knock-back-target) | **Strength** | Shoves the body away from the applier | Each application |
| [Knock Up Target](#knock-up-target) | **Height** | Throws the body straight up | Each application |
| [UI Data](#ui-data) | **Text**, **Description**, **Icon** | A name, a description and an icon for a buff bar to show | Read by a script |
| [Apply Vanilla Mob Effect](#apply-vanilla-mob-effect) | **Text**, **Amplifier** | Gives Minecraft's own potion effect alongside | While awake |

"While awake" means while the effect is on and not dormant. A dormant effect (see [Require Tags to Apply/Continue This Effect](#require-tags-to-apply-continue-this-effect)) holds none of these. "Each application" means every time the effect lands: an instant one, a lasting one, and every new stack.

These fourteen are all there are. A component a mod writes in Java cannot be saved in an effect asset or picked here: see [Tags, Attributes and Effects in Java](../java/effects.md#components).

## Grant Tags to Target Actor

| Row | Default | What it does |
| --- | --- | --- |
| **Tags** | Empty | The tags the body holds while the effect is awake. **+** adds a `new.tag` row; click it to pick the tag |

The usual way to give a body a state: a stun grants `state.cc.stunned`, and everything that asks for that tag (an ability's **Activation Blocked Tags**, a modifier's **Only When**) reacts without knowing the stun exists. The tags come off as the effect sleeps or comes off. One effect holds each tag once, however many stacks it has; two separate effects granting one tag hold it twice, and it stays until both are gone.

On a body without an Ability System (a vanilla zombie) the tags are kept in ES's own record of that body: ES's effects on it see them, nothing else does.

## Tags This Effect Has (Asset Tags)

| Row | Default | What it does |
| --- | --- | --- |
| **Tags** | Empty | What the effect is: `effect.debuff`, `effect.damage.poison`. Given to nobody |

Asset tags are how other rules find an effect without naming it:

| Who reads them | Example |
| --- | --- |
| [Remove Other Effects](#remove-other-effects) and [Immunity to Other Effects](#immunity-to-other-effects) | The built-in `es:cleanse` removes every effect tagged `effect.debuff` |
| The remove nodes and **Get Active Effects With All Tags** | **Remove Active Effects With Tags** `effect.debuff`. See [Applying Effects in Scripts](./applying.md#removing) |
| The **Asset Tag** filter of the effect events | **On Gameplay Effect Applied To Self** for poisons only |

## Require Tags to Apply/Continue This Effect

Three requirements, all asked of the body that has the effect:

| Row | Default | What it does | Checked |
| --- | --- | --- | --- |
| **Require (Application)** | Empty | Tags the body must hold for the effect to land at all | Once, as it lands |
| **Block (Application)** | Empty | Tags that stop it landing | Once, as it lands |
| **Application Query** | Empty | A tag query the body must also match, such as `allOf(any(state.armed), none(state.stunned))`. Empty asks nothing | Once, as it lands |
| **Require (Ongoing)** | Empty | Tags the body must keep holding. Failing makes the effect **dormant**, not removed | Each time one of these tags comes or goes |
| **Block (Ongoing)** | Empty | Tags that make it dormant while held | Each time one comes or goes |
| **Ongoing Query** | Empty | A query the body must keep matching, or it sleeps | Each time one of its tags comes or goes |
| **Remove When** | Empty | A query that, once matched, takes the effect off for good | Each time one of its tags comes or goes |

Tags match by parent: **Require (Application)** `state` is met by `state.armed`.

| Dormant (ongoing failed) | Removed (**Remove When** matched) |
| --- | --- |
| Stays on the body; its clocks keep running; it keeps its stacks | Gone |
| Its modifiers, granted tags, blocks, potion effects and granted abilities are off; its periodic ticks are skipped | Everything it held comes off; **On Complete Prematurely** effects fire |
| Wakes when the requirement is met again (its period then follows **Period Inhibition Policy**, see [Dormant Effects](./duration-and-stacking.md#dormant-effects)) | Has to be applied again |
| "Suspended while stunned" | "Cured by a potion" |

::: warning Ongoing and Remove When are easy to swap
Mixing them up gives a buff that never comes back, or one that never goes away. **F3+E** marks a sleeping effect `[dormant]`.
:::

An effect whose **Remove When** already matches as it lands is refused, as if its application requirement had failed. Removal by tags is the server's; a client's copy only sleeps and wakes.

## Block Abilities with Tags

| Row | Default | What it does |
| --- | --- | --- |
| **Tags** | Empty | While the effect is awake, an ability whose **Asset Tags** match any of these (by parent: `ability.attack` blocks `ability.attack.heavy`) may not start |
| **Except** | Empty | Abilities with any of these tags are let through all the same. The built-in crowd controls let `ability.behavior.usable_while_cc` through, so a cleanse can still be used while stunned |

What is already running is not stopped; that is the next kind. The block holds on the player's client too, so the client does not start an ability the server would refuse. **Except** covers only this component's block: another effect blocking the same tags without the exception still stops the ability.

::: warning An ability with no asset tags is never blocked
A stun blocks `ability.attack`; an attack ability without that tag in its **Asset Tags** still starts while stunned. See [The Ability Editor](../abilities/ability-editor.md).
:::

## Cancel Abilities with Tags

| Row | Default | What it does |
| --- | --- | --- |
| **Tags** | Empty | Each time the effect lands, every running ability whose asset tags match any of these is cancelled |
| **Except** | Empty | Running abilities with any of these tags are spared |

On the server only. It acts on an instant effect too: an instant stagger still interrupts. "Being stunned stops you casting" is a block; "being stunned interrupts what you are casting" is a cancel. The built-in crowd controls carry both.

## Immunity to Other Effects

| Row | Default | What it does |
| --- | --- | --- |
| **Effect Queries** | Empty | While this effect is awake, an incoming effect that any of these queries matches is turned away |

It guards against other effects, not itself: "immune to poison for ten seconds" is a ten-second effect carrying this component. A dormant immunity, or one on its way off, protects nothing. A turned-away effect runs the body's **On Gameplay Effect Blocked By Immunity**. The built-in `es:cc_immune` turns away anything that grants a `state.cc` tag.

### An Effect Query

Each query row has six parts. Every part that is filled must match; a part left empty asks nothing. A query with every part empty is not saved.

| Row | Asked of the other effect's |
| --- | --- |
| **Owning Tag Query** | Asset tags and the tags it grants, its own and those its application added |
| **Effect Tag Query** | Asset tags, its own and those its application added |
| **Source Spec Tag Query** | What its application says about itself: its asset tags, and the tags it carries from whatever applied it (an ability's own **Asset Tags**) |
| **Source Aggregate Tag Query** | The applier's own tags as they were when it was applied, together with the above |
| **Modifying Attribute** | Whether it has a modifier on this attribute |
| **Effect Definition** | Whether it is this effect asset |

The four queries are typed as text, in the tag query grammar (`any(…)`, `all(…)`, `none(…)`, `anyOf(…)`…; see [Conditions on Tags](../tags.md#conditions-on-tags)). Examples:

| You want | Query row |
| --- | --- |
| Every debuff | **Effect Tag Query** `any(effect.debuff)` |
| Everything that stuns | **Owning Tag Query** `any(state.cc.stunned)` |
| Whatever slows | **Modifying Attribute** `es:move_speed` |
| One particular effect | **Effect Definition** `my_poison` |
| Poison from skills only | **Effect Tag Query** `any(effect.damage.poison)` and **Source Spec Tag Query** `any(ability.skill)` in the same row |

## Remove Other Effects

| Row | Default | What it does |
| --- | --- | --- |
| **Effect Queries** | Empty | Each time this effect lands, every effect on the body that any query matches comes off, every stack of it. Queries as [above](#an-effect-query) |

A cure, a dispel, a stance that replaces another. It never takes off its own effect, so a stance that removes "every stance" leaves itself on. On the server only. Usually an **Instant** effect: an antidote is `Instant` with this component and **Effect Tag Query** `any(effect.damage.poison)`.

## Chance To Apply This Effect

| Row | Default | What it does |
| --- | --- | --- |
| **Chance** | 1 | 0 is never, 1 is always, 0.25 one time in four |
| **Level Curve** (folded) | No keys | The chance by the effect's level: a stun likelier the stronger the hit |

Rolled as the effect lands, after the body's immunities and before anything of it takes hold: a failed roll is as if it were never applied. The server rolls; a client predicting the application rolls its own, and the server's answer replaces it.

::: warning Clearing the field gives 0
Emptying the **Chance** box makes it 0, and the effect never lands. Type 1 for always.
:::

## Apply Additional Effects

More effects, brought along by this one: a fire attack that also burns, a freeze that leaves a slow behind when it wears off.

| Row | Default | What it does |
| --- | --- | --- |
| **Copy Data From Original Spec** | Off | Off: what **On Application Gameplay Effects** applies is made afresh from this application's level and where it came from. On: made from the application itself, its parameters included |
| **On Application Gameplay Effects** | Empty | Applied with each application of this one, a stack included. Rows below |
| → **Effect** | Empty | The effect, picked from the library |
| → **Required Source Tags** | Empty | Applied only when the applier holds these tags. Empty: always |
| → **Removal Policy** | **Granted Effect Controls Own Lifetime** | **Granted Effect Controls Own Lifetime**: it lasts as it lasts. **Remove Granted Effect On End**: when this effect comes off, so does every effect of that kind on the body, whoever applied it |
| → **Stack Count To Remove** | −1 | Shown with **Remove Granted Effect On End**: how many stacks come off. −1: all |
| **On Complete Always** | Empty | Applied as this effect comes off, however it ended |
| **On Complete Normal** | Empty | Applied as it runs out: "when the freeze wears off, they are slowed" |
| **On Complete Prematurely** | Empty | Applied as it is taken off early, cured or removed: "a freeze broken early shatters" |

The three **On Complete** lists carry this effect's parameters to what they apply, and mean something only on a lasting effect: an instant one never comes off. The effects are looked up in the library of whoever applied this one, so they still exist when the body hit is a vanilla mob.

## Grant Gameplay Abilities

| Row | Default | What it does |
| --- | --- | --- |
| **Abilities Granted** | Empty | One row per ability the body has while this effect is awake |
| → **Ability** | Empty | The ability, from the library |
| → **Level** | 1 | What it is granted at, and a **Level Curve** by this effect's level. Rounded down to a whole level |
| → **Input ID** | −1 | The input id it answers to, as **Give Ability**'s; −1 for none |
| → **Removal Policy** | **Cancel Ability Immediately** | When the effect sleeps or comes off. **Cancel Ability Immediately**: taken away at once, ending it if it runs. **Remove Ability On End**: taken away once it stops running, so a cast under way finishes. **Do Nothing**: kept for good |

On the server only, never for a prediction; the player's client hears of the grant as of any other. There is no **Input Tags** row here: an ability an effect grants starts from a trigger, a script, or **Press Input ID**. Inside the granted ability, **Remove Granted By Effect** takes the effect off. See [Granting and Activation](../abilities/granting-and-activation.md).

## Knock Back Target

| Row | Default | What it does |
| --- | --- | --- |
| **Strength** | **Scalable Float**, **Magnitude** 0.4 | How hard the body is shoved away from whoever applied the effect, in Minecraft's knockback units: 0.4 is a vanilla melee hit. 0 or less moves nothing. Any of the [four forms](./modifiers.md#the-four-forms): a **Parameter** `data.knockback` lets each attack give its own |

Once each time the effect lands, on the server. An effect's damage never shoves by itself; a blow that should push carries this component. The body's knockback resistance and its `es:vanilla_knockback` scale the shove ([Vanilla Health and Damage](../vanilla-health-and-damage.md)); a body holding `state.invulnerable` is not moved. It works on vanilla mobs too.

## Knock Up Target

| Row | Default | What it does |
| --- | --- | --- |
| **Height** | **Scalable Float**, **Magnitude** 1.5 | How high the body is thrown straight up, in blocks. It lands where it rose from; the flight lasts as long as a fall from that height. 0 or less throws nothing |

Once each time the effect lands, on the server. A vanilla mob is lent a mover for the flight ([Moves from Scripts](../../movement/moves/index.md#bodies-without-character-movement)).

::: warning It refuses the whole effect on a body it cannot throw
On a body holding `state.invulnerable`, or one Minecraft keeps from harm (a creative player), the effect does not land at all: its damage and tags included. Keep a knock-up on an effect of its own if the rest should land anyway.
:::

## UI Data

| Row | Default | What it does |
| --- | --- | --- |
| **Text** | Empty | The effect's name: a lang key, or plain text |
| **Description** | Empty | What it does, the same way |
| **Icon** | Empty | A texture, as a resource location |

ES shows none of these anywhere. They are for your own buff bar: **Get Gameplay Effect UI Data** reads them, so a HUD can show the right name and icon for whatever effect is on the body ([Applying Effects in Scripts](./applying.md#reading-and-changing-active-effects)).

## Apply Vanilla Mob Effect

| Row | Default | What it does |
| --- | --- | --- |
| **Text** | Empty | The Minecraft effect's id, typed: `minecraft:glowing`, `minecraft:slowness` |
| **Amplifier** | 0 | Its level, counted from 0 as Minecraft counts them (0 is Slowness I). 0 to 255 |

A lasting effect gives the Minecraft effect while it is awake, for as long as it has left (for good, if it is **Infinite**), and takes it back as it sleeps or comes off. Particles, milk and other mods' checks then agree with it. When several effects give the same Minecraft effect, the body holds the strongest level until the last of them lets go. An **Instant** effect gives only an instant Minecraft effect (Instant Health) and nothing that lasts. It works on vanilla mobs too.

::: info The row is called Text
The id goes in the row labelled **Text**, shared with **UI Data**. There is no picker: type the id exactly.
:::

## Example: Knockback on Every Hit

`my_damage` from [Your First Ability](../first-ability.md) only hurts: the zombie flashes red where it stands. Give it a shove.

1. Open `my_damage`.
2. **Components** → **+** → **Kind** **Knock Back Target**. Leave **Strength** at **Scalable Float**, **Magnitude** 0.4.
3. **Save**.

Slash a zombie: it is pushed away from you, about two blocks, as a vanilla sword hit pushes. The change counts from the next slash, with no `/es reload`. Use a zombie without `NoAI` for this: a mob with no AI is not moved at all.

| Why | |
| --- | --- |
| On `my_damage`, not on a separate effect | Every hit that deals the damage pushes, whatever applies it |
| 0.4 | A vanilla melee hit. 0.8 throws it twice as far |
| Not **Knock Up Target** | That one refuses the whole effect on a body it cannot throw, damage included |

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/knockback.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/knockback.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/knockback.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/knockback.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The same slash on a zombie twice (its walking speed set to 0, so it stays where each slash leaves it): with <code>my_damage</code> as it was it flashes red and stays put; with <b>Knock Back Target</b> added and saved it is thrown back about two blocks.</figcaption>
</figure>

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The effect never lands | **Require (Application)** not met; **Remove When** already matched; **Chance** 0 (the field cleared); an immunity on the body; **Knock Up Target** on a body it cannot throw |
| A buff stops working but is still listed | It is dormant: **Require (Ongoing)** or **Block (Ongoing)**. **F3+E** marks it `[dormant]` |
| A stun does not stop an ability | The ability has no matching **Asset Tags**, or carries the **Except** tag |
| A cure removed nothing | Its query asks the wrong thing: asset tags are asked by **Effect Tag Query**, granted tags by **Owning Tag Query** |
| Granted tags, blocks or abilities stay after the effect sleeps | They do not: they come off as it sleeps. Check whether another effect holds the same |
| A granted ability cannot be started from a key | Effect grants have no **Input Tags**; start it another way |
