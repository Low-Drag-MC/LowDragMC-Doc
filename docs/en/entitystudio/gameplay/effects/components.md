# Effect Components

Everything an effect does besides changing numbers is a component: the tags it gives, what it requires, what it makes a body immune to, what it cures, the abilities it blocks, the push it gives, the kind of damage it deals. This page covers how components are added, all fifteen kinds with every row, and the knockback on `my_damage`.

## Adding One

**Components** (folded) → **+** adds a row. Its first row is **Kind**, a dropdown of the fifteen kinds; a new row starts as **Grant Tags to Target Actor**. Under **Kind** are only the rows that kind reads. Switching the kind keeps what you typed for the old one, should you switch back; the other kind's rows are simply not used.

An effect may hold any number of components, several of one kind included. They act in the order the list shows them; drag a row to reorder.

<figure><img src="/assets/entitystudio/gameplay/component-kinds.webp" alt="An effect's Components group with one new row, its Kind list open on the fourteen kinds, from Grant Tags to Target Actor to Apply Vanilla Mob Effect"><figcaption><b>Components</b> → <b>+</b>, and the new row's <b>Kind</b> list. The list shows five at a time and scrolls; here it is drawn whole. The picture was taken before the fifteenth kind, <b>Damage Type</b>, which now ends the list.</figcaption></figure>

## The Fifteen Kinds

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
| [Apply Vanilla Mob Effect](#apply-vanilla-mob-effect) | **Mob Effect**, **Amplifier** | Gives Minecraft's own potion effect alongside | While awake |
| [Damage Type](#damage-type) | **Damage Type** | The Minecraft damage type the effect's damage is dealt as | Each time its damage is dealt |

"While awake" means while the effect is on and not dormant. A dormant effect (see [Require Tags to Apply/Continue This Effect](#require-tags-to-apply-continue-this-effect)) holds none of these. "Each application" means every time the effect lands: an instant one, a lasting one, and every new stack.

These fifteen are all there are. A component a mod writes in Java cannot be saved in an effect asset or picked here: see [Tags, Attributes and Effects in Java](../java/effects.md#components).

## Components and the Standard

Most components take tags, and the tags are where your effect meets everyone else's. Use the standard names, and the rules already built around them apply to your effect too:

| Component | Use | So that |
| --- | --- | --- |
| **Grant Tags to Target Actor** | A standard state: `state.cc.*` for a control, `state.movement_stopped` to hold the body still, `state.burning`, `state.poisoned`… | Abilities, AI and other effects that ask for the state see yours |
| **Tags This Effect Has (Asset Tags)** | `effect.debuff` or `effect.buff`, a damage type `effect.damage.*`, `effect.remove_on_death` | Cleanses, dispels, immunities and death find it |
| **Block Abilities with Tags**, **Cancel Abilities with Tags** | The ability categories `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry`; **Except** `ability.behavior.usable_while_cc` | It stops the same abilities a built-in control stops, and spares a break-free |
| **Require Tags to Apply/Continue This Effect** | **Block (Application)** `state.cc_immune` and `state.super_armor` on a control of your own | Immunity and super armour work against it, as against the built-in controls. Super armour refuses only the built-in ones by itself |

A full control made this way is on [Using the Standard](../built-ins/recommended-usage.md#a-control-of-your-own); every standard tag is on [Built-in Tags](../built-ins/tags.md).

## Grant Tags to Target Actor

| Row | Default | What it does |
| --- | --- | --- |
| **Tags** | Empty | The tags the body holds while the effect is awake. **+** adds a `new.tag` row; click it to pick the tag |

The usual way to give a body a state: a stun grants `state.cc.stunned`, and everything that asks for that tag (an ability's **Activation Blocked Tags**, a modifier's **Only When**) reacts without knowing the stun exists. The tags come off as the effect sleeps or comes off. One effect holds each tag once, however many stacks it has; two separate effects granting one tag hold it twice, and it stays until both are gone.

| To give the body | Grant | What ES does with it |
| --- | --- | --- |
| A crowd control | A tag under `state.cc` (`state.cc.stunned`…; your own as `state.cc.<your mod>.<name>`) | `es:cc_immune` turns away any effect granting one |
| No moving | `state.movement_stopped` | Holds back the body's own movement under **Character Movement** |
| No harm | `state.invulnerable` | Every hit refused (but the void and `/kill`); no push, no throw, no poise worn |
| No reeling | `state.super_armor` | No built-in control lands (`es:stun`, `es:stagger`, `es:knockdown`, `es:knockup`, `es:root`, `es:silence`, `es:knockback`), and no **Knock Back Target**, **Knock Up Target**, mob's blow or arrow moves the body (an explosion still does). The rest of each effect lands, its damage and poise wear included |
| No crowd control | `state.cc_immune` | The built-in controls do not land |
| A status | `state.burning`, `state.poisoned`, `state.guard.broken`… | Nothing itself: for your rules to ask |
| A state of your own | `state.<your mod>.<name>` | Nothing: for your rules to ask |

On a body without an Ability System (a vanilla zombie) the tags are kept in ES's own record of that body: ES's effects on it see them, `state.invulnerable` refuses its hits and `state.super_armor` stops pushes on it; nothing else sees them.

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

The standard asset tags:

| Asset tag | Put it on | Read by |
| --- | --- | --- |
| `effect.debuff` | Anything bad for the body: controls, damage over time, a broken guard | `es:cleanse` removes every one |
| `effect.buff` | Anything good for it: `es:invulnerable`, `es:super_armor`, `es:cc_immune` carry it | A dispel of yours (**Remove Other Effects**, `any(effect.buff)`) |
| `effect.damage` | Every damage effect; `es:damage` carries it | Immunities and removals of your own |
| `effect.damage.physical`, `.fire`, `.frost`, `.lightning`, `.poison`, `.magic` | What the damage is made of; `es:burning` carries `.fire`, `es:poison` `.poison` | Immunities and reductions: a fire immunity turns away `any(effect.damage.fire)` |
| `effect.damage.unblockable` | Damage a guard should let through | Your blocking logic |
| `effect.damage.vanilla`, `effect.healing.vanilla` | Never by hand: ES adds them to the **Incoming Damage Effect** or **Incoming Healing Effect** each time it runs for a hit or a heal no effect or script made, on a body with an Ability System ([The Three Rows](../vanilla-health-and-damage.md#the-three-rows)) | An immunity to "everything Minecraft does": `any(effect.damage.vanilla)` |
| `effect.healing` | Every heal; `es:healing` carries it | Your own rules |
| `effect.cost` | Every cost effect; `es:stamina_cost` and `es:mana_cost` carry it | Your own rules |
| `effect.cooldown` | A cooldown effect; `es:cooldown` carries it | Removing every `effect.cooldown` ends every cooldown at once |
| `effect.remove_on_death` | Anything that should not outlive the body; every built-in control, burning, poison and the poise break carry it | ES removes it when the body dies, even when **Clear On Death** is off |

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

Block by the standard ability categories, not by your own ability names, so every ability tagged by the standard answers to your effect:

| Block or cancel | Stops |
| --- | --- |
| `ability.attack`, `ability.skill`, `ability.dodge`, `ability.block`, `ability.parry` | Every action: what the built-in stun, stagger, knockdown and knock-up block |
| `ability.skill` | Skills only: what `es:silence` blocks |
| `ability.block`, `ability.parry` | Defending: what `es:guard_broken` blocks |
| **Except** `ability.behavior.usable_while_cc` | Spares a break-free, as the built-in controls do |

Do not block the whole `ability` root: hit reactions (`ability.reaction`) and death abilities (`ability.death`) should still run.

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
| Every crowd control, anyone's (what `es:cc_immune` asks) | **Owning Tag Query** `any(state.cc)` |
| Everything that stuns | **Owning Tag Query** `any(state.cc.stunned)` |
| Fire damage | **Effect Tag Query** `any(effect.damage.fire)` |
| Minecraft's own hurts (falls, lava, arrows) | **Effect Tag Query** `any(effect.damage.vanilla)` |
| Whatever slows | **Modifying Attribute** `es:move_speed` |
| One particular effect | **Effect Definition** `my_poison` |
| Poison from skills only | **Effect Tag Query** `any(effect.damage.poison)` and **Source Spec Tag Query** `any(ability.skill)` in the same row |

## Remove Other Effects

| Row | Default | What it does |
| --- | --- | --- |
| **Effect Queries** | Empty | Each time this effect lands, every effect on the body that any query matches comes off, every stack of it. Queries as [above](#an-effect-query) |

A cure, a dispel, a stance that replaces another. It never takes off its own effect, so a stance that removes "every stance" leaves itself on. On the server only. Usually an **Instant** effect: an antidote is `Instant` with this component and **Effect Tag Query** `any(effect.damage.poison)`.

| You want | Query row |
| --- | --- |
| A cleanse (what `es:cleanse` does) | **Effect Tag Query** `any(effect.debuff)` |
| A dispel | **Effect Tag Query** `any(effect.buff)` |
| Every cooldown over | **Effect Tag Query** `any(effect.cooldown)` |
| Every crowd control off, nothing else | **Owning Tag Query** `any(state.cc)` |

## Chance To Apply This Effect

| Row | Default | What it does |
| --- | --- | --- |
| **Chance** | 1 | 0 is never, 1 is always, 0.25 one time in four. Emptying the box makes it 1 |
| **Level Curve** (folded) | No keys | The chance by the effect's level: a stun likelier the stronger the hit |

Rolled as the effect lands, after the body's immunities and before anything of it takes hold: a failed roll is as if it were never applied. The server rolls; a client predicting the application rolls its own, and the server's answer replaces it.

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
| → **Input Tags** | Empty | The keys that start it: input tags such as `input.attack`, matched exactly, as an ability set's row lists them. An input action carrying one, pressed, starts the ability if it is not running and tells it the press if it is; let go, it tells it the release. A combo ability hears presses only of the tags listed here. Empty: no key starts it this way |
| → **Removal Policy** | **Cancel Ability Immediately** | When the effect sleeps or comes off. **Cancel Ability Immediately**: taken away at once, ending it if it runs. **Remove Ability On End**: taken away once it stops running, so a cast under way finishes. **Do Nothing**: kept for good |

On the server only, never for a prediction; the player's client hears of the grant as of any other. An ability an effect grants starts from a key through **Input Tags**, or from a trigger, a script, or **Press Input ID**. Inside the granted ability, **Remove Granted By Effect** takes the effect off. See [Granting and Activation](../abilities/granting-and-activation.md).

## Knock Back Target

| Row | Default | What it does |
| --- | --- | --- |
| **Strength** | **Scalable Float**, **Magnitude** 0.4 | How hard the body is shoved away from whoever applied the effect, in Minecraft's knockback units: 0.4 is a vanilla melee hit. 0 or less moves nothing. Any of the [four forms](./modifiers.md#the-four-forms): a **Parameter** `data.knockback` lets each attack give its own |

Once each time the effect lands, on the server. An effect's damage never shoves by itself; a blow that should push carries this component. The body's knockback resistance and its `es:vanilla_knockback` scale the shove ([Vanilla Health and Damage](../vanilla-health-and-damage.md)). A body holding `state.invulnerable`, or one Minecraft keeps from harm (a creative player), is not moved. Nor is one in super armour (`state.super_armor`), but there the rest of the effect, its damage included, still lands. It works on vanilla mobs too.

The built-in `es:knockback` is this component reading `data.knockback` (0.4 unset): applied beside a damage effect, it gives every blow its push without an effect of your own. It also carries **Block (Application)** `state.super_armor`, `state.invulnerable`, so on such a body it does not land at all.

## Knock Up Target

| Row | Default | What it does |
| --- | --- | --- |
| **Height** | **Scalable Float**, **Magnitude** 1.5 | How high the body is thrown straight up, in blocks. It lands where it rose from; the flight lasts as long as a fall from that height. 0 or less throws nothing |

Once each time the effect lands, on the server. A vanilla mob is lent a mover for the flight ([Moves from Scripts](../../movement/moves/index.md#bodies-without-character-movement)). A body in super armour (`state.super_armor`) is not thrown, but the rest of the effect, its damage included, still lands.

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
| **Mob Effect** | Empty | The Minecraft effect, Minecraft's or another mod's: a search box over every one registered, by its name or its id (`minecraft:glowing`, `minecraft:slowness`) |
| **Amplifier** | 0 | Its level, counted from 0 as Minecraft counts them (0 is Slowness I). 0 to 255 |

A lasting effect gives the Minecraft effect while it is awake, for as long as it has left (for good, if it is **Infinite**), and takes it back as it sleeps or comes off. Particles, milk and other mods' checks then agree with it. When several effects give the same Minecraft effect, the body holds the strongest level until the last of them lets go. An **Instant** effect gives only an instant Minecraft effect (Instant Health) and nothing that lasts. It works on vanilla mobs too.

## Damage Type

| Row | Default | What it does |
| --- | --- | --- |
| **Damage Type** | Empty | The Minecraft damage type this effect's damage is dealt as, each bite of a periodic one included: a registered id such as `minecraft:magic` or `es:burning`, typed |

The damage type's own tags decide what Minecraft does with the hit: whether armour reduces it (`minecraft:bypasses_armor`), whether Fire Resistance refuses it (`minecraft:is_fire`), the death message. The applier is still the attacker, for the kill and the mob's anger.

| **Damage Type** | The effect's damage |
| --- | --- |
| Empty | Is dealt as the applier's own kind of attack: a player's or a mob's, which armour reduces. With neither (an effect a body put on itself, or one nobody applied), `es:generic`, which armour reduces too |
| `minecraft:magic` | Goes through armour |
| `es:poison` | Goes through armour; what `es:poison` bites with |
| `es:burning` | Goes through armour, and Fire Resistance refuses it; what `es:burning` bites with |

An id that is not registered is treated as empty, and the log says so once. An effect's damage never shoves, whatever its type; see [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route) for everything else a hit goes through.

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
| Super armour | A body in super armour takes the slash's damage and is not pushed. The standard push, `es:knockback` applied beside the damage, does the same: see [Knockback and Knock-up](../built-ins/recommended-usage.md#knockback-and-knock-up) |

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
| A granted ability cannot be started from a key | Its row's **Input Tags** is empty, or names a tag no input action carries (matched exactly) |
| `es:cleanse` does not remove your debuff | It has no `effect.debuff` asset tag |
| Your control lands on a body holding `state.cc_immune` | The tag alone stops only effects that ask for it: add **Block (Application)** `state.cc_immune`. (`es:cc_immune` itself also turns away anything granting a `state.cc` tag, so grant yours under `state.cc`) |
| Your control lands on a body in super armour | Super armour refuses only the built-in controls by itself: add **Block (Application)** `state.super_armor` to yours |
| A hit with your effect ignores armour, or Fire Resistance refuses it | Its **Damage Type** names a type that bypasses armour, or a fire type. Empty deals it as the applier's own attack |
| Your debuff stays on a dead body | It has no `effect.remove_on_death` asset tag, and **Clear On Death** is off |
