# Tags, Attributes and Effects in Java

Everything an author makes on the **Tags**, **Attribute Set**, **Gameplay Effect** and **Calculation** pages can be made in Java, and a mod can add what the editor cannot: a number worked out by code, a formula in Java, an effect put on whatever a sword strikes. This page gives every call a mod uses to declare tags, attributes and effects, find a body's Ability System, put effects on, read them, take them off and hear what happens, with the side each call belongs on.

What the pieces are is on [Gameplay Tags](../tags.md), [Attributes and Attribute Sets](../attributes.md) and [Effects](../effects/index.md); this page assumes them. Abilities and cues are on [Abilities and Cues in Java](./abilities.md). Packages below are under `com.lowdragmc.entitystudio`.

## Where It Runs

The server's copy of a body decides its attributes, its effects and the tags they give. Clients are sent the result.

| What | Where to call it |
| --- | --- |
| Declaring tags, registering attribute sets, effects, formulas and magnitudes | Common setup, on both the client and the dedicated server, before a world starts |
| Putting an effect on, taking one off, changing a level or a parameter | The server thread. A client applies only inside an ability's prediction, see [Abilities and Cues in Java](./abilities.md) |
| Reading tags, attributes and effects | Any copy, on its own game thread. A client reads what it was sent |
| Loose tags | Any copy: each holds its own |
| Listeners | The copy you add them on; each says below where it is told |

Called on a client outside an ability, `applyEffectToSelf` returns false and `applyEffect` returns -1: nothing goes on, and the server is not told. The remove, level and parameter calls do nothing there either.

## Registering

```java
public final class MyGameplay {
    public static final GameplayTag BLEEDING =
            GameplayTags.define("state.mymod.bleeding", "Losing blood, a little every second", "mymod");
    public static final String BLEED = "mymod:bleed";

    public static void register() {
        GameplayEffects.register(EffectDef.builder(BLEED)
                .lasting(4.5f)
                .every(1f, true)
                .modifier(EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE,
                        EffectMagnitude.setByCaller(EsGameplayTags.DATA_DAMAGE).withWhenUnset(1f)))
                .component(new EffectComponents.AssetTags(GameplayTagContainer.of(EsGameplayTags.EFFECT_DEBUFF)))
                .component(new EffectComponents.GrantTagsToTarget(GameplayTagContainer.of(BLEEDING)))
                .stacking(Stacking.Type.AGGREGATE_BY_TARGET, 3)
                .build());
    }
}

// in your mod's constructor
modEventBus.addListener(FMLCommonSetupEvent.class, event -> event.enqueueWork(MyGameplay::register));
```

That is a bleed: 1 damage a second before armour (or what the applier passes as `data.damage`), the tag `state.mymod.bleeding` while it lasts, up to three stacks that each add a point, and `effect.debuff` so the built-in `es:cleanse` takes it off. How it is put on a struck body is in [Example: a Bleeding Sword](#example-a-bleeding-sword).
<!-- check: verify in game: 4.5 s with a 1 s period and a tick on application gives five ticks of damage; three stacks take 3 a tick -->
<!-- check: compile the snippets of this page against master (MyItems.SERRATED_SWORD stands for a mod's own item) -->

Register on both sides, as ES registers its own in common setup: an effect is predicted on a client and named in what the server sends, an attribute set is held by every copy, and a tag declared on one side only is a different table on the other.

Wherever an author's asset names something by reference (a cost, a grant row, a formula, a conditional effect), the registries are asked first and the body's library second:

```mermaid
flowchart LR
    R["A reference"] --> J["Java registries"]
    J --> L["Library files"]
    L --> N["Neither: warned once"]
```

So a file in a pack cannot take over a name a mod registered. Effects are found through the library of the body that applies them, not the one hit: a mod's effect put on a vanilla zombie still resolves.

| Registry | Registers | A second registration of the id | In the editor |
| --- | --- | --- | --- |
| `GameplayTags.define(name, comment, source)` | A tag and its parents | Keeps the first comment unless the new one has text | In every tag picker, with its comment and **Declared by** its source |
| `AttributeSets.register(AttributeSetDef)` | An attribute set | Replaces it | Read-only in the **registered** folder of the **Attribute Set** page; offered by **Attribute Sets** and every attribute picker |
| `GameplayEffects.register(EffectDef)` | An effect | Replaces it | Read-only in the **registered** folder of the **Gameplay Effect** page; offered by every effect picker |
| `Executions.register(String id, Execution)` | A formula | Replaces it | In the **registered** folder of the **Calculation** page; offered by **Executions** → **Calculation** |
| `CustomMagnitudes.register(String id, Calculation)` | A number worked out in code | Replaces it | Offered when **Magnitude From** is **Custom Calculation** |
| `VanillaRule.register(VanillaRule)` | A Minecraft behaviour as a number, see [A Minecraft Behaviour of Your Own](#a-minecraft-behaviour-of-your-own) | Replaces it | — |

Name everything under your own namespace. ES's own ids (`es:poison`, `es:vitals`) are registered in the same maps during ES's setup, and the same id registered twice is whichever came last, for every body.

## Finding a Body's Ability System

```java
AbilitySystemComponent system = AbilitySystems.of(entity); // null: nothing it wears has one
if (system != null && system.isAuthority()) {
    // the server's copy: the one that decides
}
```

| Call | Answers |
| --- | --- |
| `AbilitySystems.of(Entity)` | The **Ability System** on anything the entity wears, the prefab that controls it first. Null for a vanilla mob, and for a player wearing nothing with one |
| `AbilitySystems.of(Object)` | The same from an object of a prefab tree or one of its components: up the tree first, then across the entity's mounts |
| `system.isAuthority()` | Whether this copy decides: the server's, or a tree in no world (the editor's preview) |
| `system.isLocallyControlled()` | Whether this copy is steered from this side |
| `system.hostEntity()` | The entity it hangs off; null before it is in a world |

A body without an Ability System can still be hit by an effect: see [Applying Effects](#applying-effects).

## Tags

### Declaring

A tag exists as soon as something names it: `GameplayTag.of("state.mymod.bleeding")` makes it. Declaring it adds what naming does not:

| Declared | Not declared |
| --- | --- |
| Listed in every tag picker, with its comment | Typed in by hand, shown **(undeclared)** |
| In the table the server sends each client as it logs in: crosses the wire as a number | Crosses the wire by its full name |

| Call | Does |
| --- | --- |
| `GameplayTag define(String name, String comment, String source)` | Declares the tag and every parent it implies: `state.mymod.bleeding` declares `state.mymod` and `state`. Safe from a static initialiser. Throws for an empty name |
| `GameplayTag define(String name)` | The same with no comment and no source |
| `void redirect(String oldName, String newName)` | The old name resolves to the new one, for everything read after the call: call it in setup, before assets are read. A tag already handed out under the old name stays as it is |
| `GameplayTag lookup(String)` | The tag, if anything has named it yet; null otherwise. Does not make one |
| `List<GameplayTag> registered()`, `children(GameplayTag)`, `descendants(GameplayTag)` | The declared tags, sorted by name |

Declare in common setup: the server builds the table it sends from what is declared as it starts.

A tag's short name and description in the picker are lang keys any mod or resource pack can add: `es.tag.<name>` (shown in brackets after the name) and `es.tag.<name>.desc`. Without a description, the picker shows the comment `define` was given.

```json
{
  "es.tag.state.mymod.bleeding": "Bleeding",
  "es.tag.state.mymod.bleeding.desc": "Losing blood: a point of health every second."
}
```

### Making and Matching

| Call | Does |
| --- | --- |
| `GameplayTag.of(String)` | The tag, lower-cased. Throws `IllegalArgumentException` for a name that is not dot-separated segments of `a-z`, `0-9`, `_` and `-`; an empty or null name is `GameplayTag.NONE` |
| `GameplayTag.tryOf(String)`, `isWellFormed(String)` | Null instead of throwing; whether a name would be accepted |
| `tag.matches(other)` | Hierarchical: `state.cc.stunned` matches `state.cc`, not the other way round. `NONE` matches nothing |
| `tag.matchesExact(other)`, `isChildOf(other)` | The same tag; a strict descendant |
| `name()`, `leaf()`, `parent()`, `depth()`, `root()` | `state.cc.stunned`: `state.cc.stunned`, `stunned`, `state.cc`, 3, `state` |
| `GameplayTagContainer.of(GameplayTag...)`, `GameplayTagContainer.parse(String)` | A set of tags. `parse` takes names separated by commas, semicolons or spaces and skips one that is not well-formed |
| `container.hasTag(t)`, `hasAny(c)`, `hasAll(c)` | Hierarchical, as `matches` |
| `container.hasTagExact(t)`, `hasAnyExact(c)`, `hasAllExact(c)` | Exact |
| `GameplayTagQuery.parse(String)` | The query an author types: `allOf(any(state.armed), none(state.cc.stunned))`. Throws with the position for bad text; `tryParse` gives null instead. Empty text is the empty query, which matches nothing |
| `GameplayTagQuery.matchingAny(c)`, `matchingAll(c)`, `matchingNone(c)` | Queries built in code |
| `query.matches(GameplayTagContainer)` | Whether the tags satisfy it |
| `new GameplayTagRequirements(require, ignore, query)` | A **Require Tags** / **Ignore Tags** / **Tag Query** block. `met(container)`: all of `require`, none of `ignore`, and the query when it is not empty |

`EsGameplayTags` (`runtime.tags`) holds ES's own tags as constants: `EsGameplayTags.DATA_DAMAGE`, `STATE_POISONED`, `EFFECT_DEBUFF`, `INPUT_ATTACK` and the rest. What each means is on [Built-in Tags](../built-ins/tags.md).

### On a Body

Reading:

| Method on `AbilitySystemComponent` | Answers |
| --- | --- |
| `hasTag(GameplayTag)`, `hasTagExact(GameplayTag)` | Whether the body holds it, hierarchically or exactly |
| `hasAny(GameplayTagContainer)`, `hasAll(GameplayTagContainer)` | Any or all of them, hierarchically |
| `tagCount(GameplayTag)` | How many times it is held, children counted |
| `ownedTags()` | Every tag it holds, in a new container |
| `matches(GameplayTagQuery)`, `meets(GameplayTagRequirements)` | Whether its tags satisfy a query; a requirements block (an empty one always does) |

What a body holds is three layers seen as one: tags held on this copy alone, tags the server holds and sends, and the tags of its movement (`mover.*`, see [Movement in Java](../../movement/java/movement.md)). The tags an effect gives reach clients as the body's **Replication Mode** says.

Writing:

| Method | Does |
| --- | --- |
| `addLooseTag(tag)`, `addLooseTag(tag, count)` | Holds it on this copy, `count` more times. Counted: added twice, it needs two removals. Never sent |
| `removeLooseTag(tag)`, `removeLooseTag(tag, count)` | Lets go of it; never below zero |
| `setLooseTagCount(tag, count)` | Holds it exactly `count` times |
| `addLooseTag(tag, count, TagReplicationState)`, `removeLooseTag(tag, count, TagReplicationState)` | On the server, held and told to clients as the state says: `NONE`, `SIMULATED_TAG_ONLY` (everyone but the owner), `TAG_ONLY` (whether it is held, to everyone), `COUNT_TO_OWNER` (held to everyone, the count to the owner), `TAG_AND_COUNT_TO_ALL`. On a client the state means nothing: the tag is that copy's own |
| `boolean addReplicatedTag(tag[, count])`, `removeReplicatedTag(tag[, count])`, `setReplicatedTagCount(tag, count)` | Held by the server and sent with its count to every client. False on a client, with a warning once: make the change on the server, or hold a loose tag |

A loose tag added on the server alone is not seen on the player's client. Something that both sides must see goes on through the server, as a replicated tag or an effect that grants it.

### Hearing a Tag

```java
AbilitySystemComponent.TagRegistration bleeding = system.addTagListener(
        MyGameplay.BLEEDING, GameplayTagCountContainer.EventType.NEW_OR_REMOVED,
        (tag, now, was) -> {
            if (now > 0) {
                // started bleeding
            } else {
                // stopped
            }
        });
// when it no longer matters
system.removeTagListener(bleeding);
```

| Call | Hears |
| --- | --- |
| `addTagListener(GameplayTag, EventType, GameplayTagCountContainer.Listener)` | That tag, children counted. `EventType.NEW_OR_REMOVED`: its count went from 0 to something or back. `ANY_COUNT_CHANGE`: every change. The listener gets `(tag, newCount, oldCount)` |
| `addTagListener(EventType, Listener)` | Every tag |
| `removeTagListener(TagRegistration)` | Stops it |
| `tagListenerCount()` | How many listen: a count that keeps growing is a listener nobody removed |

Told on the copy it was added on, once a change is whole: on the server as it happens, on a client as it learns of it.

## Attributes

### Declaring a Set

```java
public static final String FURY = "mymod:fury";          // the set
public static final String RAGE = "mymod:rage";          // its attributes
public static final String MAX_RAGE = "mymod:max_rage";

AttributeSets.register(AttributeSetDef.of(FURY,
        AttributeDef.of(MAX_RAGE, 100f, 1f, Float.POSITIVE_INFINITY),
        AttributeDef.atLeast(RAGE, 0f, 0f).withMaxAttribute(MAX_RAGE)));
```

| Call | Declares |
| --- | --- |
| `AttributeDef.of(String id, float base, float min, float max)` | A value held between two bounds and sent to every client watching |
| `AttributeDef.atLeast(String id, float base, float min)` | The same with no ceiling |
| `AttributeDef.meta(String id)` | A working number for one calculation, like `es:damage`: never sent or saved |
| `new AttributeDef(id, base, min, max, meta, replicate)` | Every flag: **Meta** turns **Replicate** off |
| `.withMaxAttribute(String ceiling)` | Never above another attribute. As the ceiling falls, the server lowers this base with it |
| `.withBaseCurve(ClipCurve curve, boolean onlyAtFirst)` | Its base is `base × curve(level)` at the body's **Attribute Level**. `onlyAtFirst` is **Initial Only** |
| `.withOwnerOnly(boolean)` | Sent to the owning player's client alone; every other client works it out from the effects it knows of |
| `AttributeSetDef.of(String id, AttributeDef...)` | The set; a duplicate attribute in it keeps the first |

Ids are lower-cased. An attribute id is global: two sets declaring `mymod:rage` are one attribute on a body given both, and the first set given decides its bounds. `AttributeSets` holds ES's ids as constants (`AttributeSets.HEALTH`, `ARMOR`, `DAMAGE`, `DAMAGE_TAKEN`, `VITALS`, `COMBAT`, `VANILLA`...); what they hold is on [Attributes and Attribute Sets](../attributes.md).

### Giving It to a Body

An author adds a registered set to **Attribute Sets** on the **Ability System**, as any other. A prefab built in code says it before the body loads:

```java
AbilitySystemComponent system = new AbilitySystemComponent();
// the list replaces the defaults: keep them
system.setAttributeSets(List.of(AttributeSets.VITALS, AttributeSets.COMBAT, AttributeSets.VANILLA, FURY));
system.setAttributeLevel(1);
```

| Method | Does |
| --- | --- |
| `setAttributeSets(List<String>)`, `attributeSets()` | **Attribute Sets**, in order: the first set to declare an id gives it |
| `setAttributeLevel(int)`, `attributeLevel()` | **Attribute Level**, 1 or more: what level curves read |
| `initAttributeSetDefaults(int level, boolean initialInit)` | Server only: sets every base that has a level curve to its value at `level`; with `initialInit`, the **Initial Only** ones too |

### Reading and Hearing

| Method | Answers |
| --- | --- |
| `system.attribute(String id)` | The current value: the base seen through every modifier on it. What gameplay reads |
| `system.attributes()` | The body's `AttributeContainer` |
| `attributes().current(id)`, `base(id)` | The two values; 0 for an attribute the body has not got |
| `attributes().has(id)`, `def(id)`, `ids()` | Whether it has it; its declaration; every id it has |
| `attributes().addListener(AttributeContainer.Listener)`, `removeListener` | `(owner, def, oldValue, newValue)` after the current value moved, on the copy it was added on: the server as effects change it, a client as it is sent the numbers |

```java
AttributeContainer.Listener lowHealth = (owner, def, was, now) -> {
    if (def.id().equals(AttributeSets.HEALTH) && was >= 6f && now < 6f) {
        // below three hearts
    }
};
system.attributes().addListener(lowHealth);
```

::: warning Change attributes with effects
The way to move an attribute is an effect: an **Instant** one moves the base, a lasting one holds a modifier. That path clamps, tells the listeners, marks the body to be sent, and writes `es:health` through to Minecraft's health bar. `AttributeContainer.setBase` and `addToBase` exist: they clamp, and a replicated attribute moved that way is sent to clients. But `es:health` set that way is copied back from Minecraft's own health on the next tick. There is no other setter, in Java or in scripts.
:::

### A Minecraft Behaviour of Your Own

The `es:vanilla` set turns Minecraft's behaviours into numbers: 1 is as Minecraft does it, 0 not at all. A mod can make one of its own the same way, for an effect to move:

```java
public static final VanillaRule DROWNING =
        VanillaRule.fraction("mymod:vanilla.drowning", "mymod:vanilla_drowning");

// common setup: the attribute must be in a set the body has
AttributeSets.register(AttributeSetDef.of("mymod:vanilla_extra", DROWNING.def()));

// server: your own handler of the behaviour reads it
NeoForge.EVENT_BUS.addListener(LivingIncomingDamageEvent.class, event -> {
    if (event.getSource().is(DamageTypes.DROWN)) {
        AbilitySystemComponent system = AbilitySystems.of(event.getEntity());
        if (system != null) {
            event.setAmount(event.getAmount() * Math.max(0f, system.vanillaFactor(DROWNING)));
        }
    }
});
```

| Call | Does |
| --- | --- |
| `VanillaRule.fraction(String id, String attribute)` | A rule whose attribute defaults to 1, never below 0 |
| `new VanillaRule(id, attribute, defaultValue, min, max[, boolean replicated])` | Any default: ES's hurt cooldown is 20, in ticks. `replicated` sends the number to clients, for a behaviour a client reads: ES's `es:vanilla_hurt_sound` is the one that is |
| `rule.def()` | The attribute's declaration: not sent to clients unless the rule is `replicated` |
| `system.vanillaFactor(VanillaRule)` | The body's number; the rule's default when the body has not got the attribute, so a body without the set behaves as Minecraft does |

ES builds `es:vanilla` from its own eleven rules as it starts. A rule of a mod's is not added to it: put `rule.def()` in a set of your own, as above. ES never reads your rule; your handler does.

## Effects

### Building One

`EffectDef.builder(id)` makes the same thing the **Gameplay Effect** page saves. An effect is shared and never changes once built.

| Builder call | Row | Default |
| --- | --- | --- |
| `duration(EffectDuration)` | **Duration**: `INSTANT`, `HAS_DURATION`, `INFINITE` | `INSTANT` |
| `lasting(float seconds)`, `lasting(EffectMagnitude)` | **Has Duration**, with its **Duration Magnitude** | |
| `infinite()` | **Infinite** | |
| `maxDuration(float)`, `maxDuration(EffectMagnitude)` | **Max Duration Magnitude**; 0 or less is no limit | 0 |
| `every(float seconds, boolean now)`, `every(EffectMagnitude, boolean now)` | **Period (seconds)** and **Execute On Application** | No period |
| `periodInhibitionPolicy(PeriodInhibitionPolicy)` | **Period Inhibition Policy**: `NEVER_RESET`, `RESET_PERIOD`, `EXECUTE_AND_RESET_PERIOD` | `NEVER_RESET` |
| `modifier(EffectModifier)`, `modifiers(List)` | **Modifiers** | None |
| `component(EffectComponent)` | **Components** | None |
| `execution(String id)`, `execution(ExecutionDef)`, `executions(List)` | **Executions** | None |
| `stacking(Stacking.Type, int limit)` | **Stack** (`NONE`, `AGGREGATE_BY_SOURCE`, `AGGREGATE_BY_TARGET`) and **Stack Limit** (0 is none) | `NONE` |
| `stackPolicies(DurationPolicy, PeriodPolicy, ExpirationPolicy)` | **On New Stack (Duration)**, **On New Stack (Period)**, **On Expiry** | Refresh on Successful Application, Reset on Successful Application, Clear Entire Stack |
| `overflow(List<String> effects, boolean deny)`, `clearStackOnOverflow(boolean)` | **Overflow Effects**, **Deny Overflow Application**, **Clear Stack On Overflow** | None, off, off |
| `factorInStackCount(boolean)` | **Stacks Scale Modifiers** | On |
| `cue(EffectCue)`, `cues(List)` | **Gameplay Cues** → **Cues** | None |
| `requireModifierSuccessToTriggerCues(boolean)`, `suppressStackingCues(boolean)` | The two rows under them | On, off |
| `build()` | The effect | |

`EffectDef.instant(String id, EffectModifier...)` is the one-line instant effect:

```java
GameplayEffects.register(EffectDef.instant("mymod:rage_burst",
        EffectModifier.of(MyGameplay.RAGE, ModOp.ADD_BASE, 25f)));
```

What every row does is on [Duration, Period and Stacking](../effects/duration-and-stacking.md) and [Modifiers and Magnitudes](../effects/modifiers.md).

### Modifiers and Magnitudes

| Call | Is |
| --- | --- |
| `EffectModifier.of(String attribute, ModOp op, float magnitude)` | A line with a constant |
| `EffectModifier.of(String attribute, ModOp op, EffectMagnitude magnitude)` | A line with any magnitude |
| `new EffectModifier(AttributeRef, ModOp, EffectMagnitude, sourceTags, targetTags)` | With **Only When**: **Source Has** and **Target Has** (all of them) |

`ModOp` is **Operation**: `ADD_BASE`, `MULTIPLY_ADDITIVE`, `DIVIDE_ADDITIVE`, `OVERRIDE`, `MULTIPLY_COMPOUND`, `ADD_FINAL`. A multiplier is written as the factor: 1.5 for +50%.

| `EffectMagnitude` | **Magnitude From** | Is |
| --- | --- | --- |
| `constant(float)` | **Scalable Float** | A number |
| `scalable(float value, ClipCurve curve)` | **Scalable Float** with a **Level Curve** | `value × curve(level)` |
| `fromAttribute(float coefficient, AttributeCapture capture, float preAdd, float postAdd)` | **Attribute Based** | `coefficient × (preAdd + the captured value) + postAdd` |
| `setByCaller(GameplayTag)`, `setByCaller(GameplayTag, float coefficient)` | **Parameter** | The number the applier passes under the tag, times the coefficient (-1 takes it off) |
| `.withWhenUnset(float)` | **Default When Unset** / **Default** | What it reads when nobody passed one. Without it, an unset parameter reads 0 and is logged once |
| `setByCallerName(String)` | Java only | The number passed under a plain name: see [Specs](#specs) |
| `custom(String id)` | **Custom Calculation** | A registered calculation, see [Custom Magnitudes](#custom-magnitudes) |

`AttributeCapture.of(String attribute, Side side, boolean snapshot)` reads `SOURCE` (who applied it) or `TARGET` (who has it), the current value; `new AttributeCapture(AttributeRef, Side, Calculation, snapshot)` picks `MAGNITUDE`, `BASE_VALUE` or `BONUS_MAGNITUDE`. A snapshot is read once, as the spec is made.

```java
// damage = 1.5 × the attacker's attack power, read as the blow is made
EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE, EffectMagnitude.fromAttribute(
        1.5f, AttributeCapture.of(AttributeSets.ATTACK_POWER, AttributeCapture.Side.SOURCE, true), 0f, 0f));
```

### Components

The fifteen kinds an author picks from are records in `EffectComponents`:

| Class | Component |
| --- | --- |
| `GrantTagsToTarget(GameplayTagContainer)` | **Grant Tags to Target Actor** |
| `AssetTags(GameplayTagContainer)` | **Tags This Effect Has (Asset Tags)** |
| `TargetTagRequirements(GameplayTagRequirements application, GameplayTagRequirements ongoing, GameplayTagQuery removal)` | **Require Tags to Apply/Continue This Effect** |
| `BlockAbilityTags(tags, except)` | **Block Abilities with Tags** |
| `CancelAbilityTags(tags, except)` | **Cancel Abilities with Tags** |
| `Immunity(List<EffectQuery>)` | **Immunity to Other Effects** |
| `RemoveOtherEffects(List<EffectQuery>)` | **Remove Other Effects** |
| `ChanceToApply(EffectMagnitude)` | **Chance To Apply This Effect** |
| `AdditionalEffects(copyData, onApplication, onCompleteAlways, onCompleteNormal, onCompletePrematurely)` | **Apply Additional Effects** |
| `GrantAbilities(List<AbilityGrant>)` | **Grant Gameplay Abilities**; `GrantAbilities.AbilityGrant.of(String ability)`, or `new AbilityGrant(ability, level, inputId, GameplayTagContainer inputTags, removalPolicy)` for one a key starts: `inputTags` is its **Input Tags** |
| `Knockback(EffectMagnitude)` | **Knock Back Target**; null strength is 0.4 |
| `Knockup(EffectMagnitude)` | **Knock Up Target**; null height is 1.5 blocks |
| `UIData(nameKey, descriptionKey, icon)` | **UI Data** |
| `ApplyVanillaMobEffect(String effectId, int amplifier)` | **Apply Vanilla Mob Effect** |
| `DamageType(String damageType)` | **Damage Type**: the damage type its damage is dealt as, `"minecraft:magic"` or `"es:burning"` |

What each does is on [Effect Components](../effects/components.md). `EffectComponents.of(def, Class)` and `first(def, Class)` find an effect's components of a kind; `def.assetTags()` is its asset tags.

A class of your own that implements `EffectComponent` can go in an effect you register: its hooks (`canApply`, `onApplied`, `onAdded`, `onExecuted`, `onInhibitionChanged`, `onRemoved`) are called with the built-in ones. It cannot be saved in an effect asset or picked in the editor, which knows only the fifteen. A component keeps no state of its own: one object serves every application on every body.
<!-- check: verify in game: a custom EffectComponent in a registered effect has its hooks called -->

## Formulas

A formula is what **Executions** → **Calculation** runs: it reads both bodies and asks for changes. ES ships four (`DamageExecution.ID` is `es:damage_execution`, the **Damage Formula**); a mod registers more:

```java
/** The attack's damage, two more against a bleeding target, times the "multiplier" an effect's row may set. */
public final class CruelFormula implements Executions.Execution {
    public static final String ID = "mymod:cruel";

    @Override
    public void run(ExecutionContext context, ExecutionOutput output) {
        float raw = context.setByCaller(EsGameplayTags.DATA_DAMAGE, context.captureSource(AttributeSets.ATTACK_POWER));
        float bonus = context.targetTags().hasTag(MyGameplay.BLEEDING) ? 2f : 0f;
        float dealt = Math.max(0f, (raw + bonus) * context.transientValue("multiplier", 1f));
        output.add(AttributeSets.DAMAGE, dealt); // armour reduces it afterwards, as it reduces every hit
        output.setTriggerConditionalEffects(dealt > 0f); // nothing dealt: no conditional effects
    }

    @Override
    public List<EffectParameter> parameters() {
        // what Parameters It Reads and Fill In list for an effect that runs it
        return List.of(new EffectParameter(EsGameplayTags.DATA_DAMAGE, null, "es.parameter.missing.attack_power"));
    }

    @Override
    public List<String> transientNames() {
        // what the Name list of a scoped modifier offers on a row that runs it
        return List.of("multiplier");
    }
}

// common setup, both sides
Executions.register(CruelFormula.ID, new CruelFormula());
GameplayEffects.register(EffectDef.builder("mymod:cruel_hit")
        .execution(new ExecutionDef(CruelFormula.ID, GameplayTagContainer.EMPTY, List.of(),
                List.of(ConditionalEffect.of(MyGameplay.BLEED)))) // bleeds only when the formula dealt something
        .build());
```

A formula works out what the hit is worth before the target's defences. Armour, Resistance and Protection reduce every hit afterwards, an effect's included, and `es:damage_taken` scales it: see [Every Hit, One Route](../vanilla-health-and-damage.md#every-hit-one-route). A formula that took the target's armour off as well would count it twice. To make a hit ignore armour, give the effect a `DamageType` component naming a damage type armour does not reduce, such as `minecraft:magic`.

| `ExecutionContext` | Answers |
| --- | --- |
| `captureSource(String)`, `captureTarget(String)` | The applier's value as the spec was made; the target's as it is now. 0 for an attribute the body has not got |
| `capture(AttributeCapture)` | Any capture, with the row's **Scoped Modifiers** folded in |
| `setByCaller(GameplayTag, float defaultIfNotFound)`, `setByCallerName(String, float)` | A parameter, or the default. No warning when it is unset |
| `transientValue(String name, float fallback)`, `hasTransient(String)` | A scoped value the row set for this run (the Damage Formula reads `multiplier`). Return the names from `transientNames()`, and the editor offers them in a scoped modifier's **Name** list |
| `sourceTags()`, `targetTags()`, `passedInTags()` | The applier's tags, the target's, the row's **Passed-In Tags** |
| `level()`, `stacks()`, `spec()`, `getEffectContext()` | The spec's level; how many stacks execute; the spec; where it came from |
| `source()`, `target()` | The two attribute containers, to ask whether a body has an attribute. Never write to them |

| `ExecutionOutput` | Does |
| --- | --- |
| `add(String attribute, float)` | Moves the attribute's base by that much: `ADD_BASE` |
| `addOutputModifier(String attribute, ModOp, float)` | Any operation |
| `setTriggerConditionalEffects(boolean)` | Whether the row's **Conditional Effects** follow; on unless turned off |
| `markStackCountHandledManually()` | The formula counted the stacks itself: the output is not multiplied by them |
| `markGameplayCuesHandledManually()` | The formula played the cues itself |

Formulas run on the server only, after the effect's modifiers, and are never predicted. A Java formula reads any attribute it asks for: the **Attributes It Reads** list of a drawn calculation does not apply to it. `ExecutionDef.of(String id)` is a row with nothing but the formula. Its name in the **registered** folder is the lang key `es.calculation.<namespace>.<path>` (`es.calculation.mymod.piercing`), with `.desc` for the description that opens on a double-click; without it, the id shows.

## Custom Magnitudes

A custom magnitude is one number worked out in code, for a modifier, a duration or a chance. An author picks it under **Magnitude From** → **Custom Calculation**; nothing else can make one.

```java
// 2 against a body at full health, up to 8 against one at none
CustomMagnitudes.register("mymod:finisher", (level, source, target, caller) -> {
    if (target == null || target.current(AttributeSets.MAX_HEALTH) <= 0f) {
        return 0f;
    }
    float missing = 1f - target.current(AttributeSets.HEALTH) / target.current(AttributeSets.MAX_HEALTH);
    return 2f + 6f * missing;
});

EffectModifier.of(AttributeSets.DAMAGE, ModOp.ADD_BASE, EffectMagnitude.custom("mymod:finisher"));
```

| `CustomMagnitudes.Calculation` | Is |
| --- | --- |
| `float compute(int level, AttributeContainer source, AttributeContainer target, SetByCallerMagnitudes caller)` | The spec's level, the applier's attributes (null with no applier), the receiver's, and the parameters passed (`caller.get(tag)`, null when unset) |
| `List<EffectParameter> parameters()` | The parameters it reads, for **Parameters It Reads**: override it in a class, as the formula above does |

A name nobody registered reads 0 and is logged once, so an asset that names a calculation from a mod that is not installed loads and goes quiet.

## Applying Effects

```java
// server thread
AbilitySystemComponent source = AbilitySystems.of(player);
EffectDef bleed = GameplayEffects.def(MyGameplay.BLEED);
if (source != null && bleed != null) {
    source.applyEffectToSelf(bleed);                                     // on itself

    AbilitySystemComponent victim = AbilitySystems.of(target);
    if (victim != null) {                                               // on another body with an Ability System
        EffectSpec spec = source.makeOutgoingSpec(bleed, 1, EffectContext.from(player, player))
                .setByCaller(EsGameplayTags.DATA_DAMAGE, 2f);
        int handle = victim.applyEffect(spec, player.getId());
    }

    source.applyEffectToTargets(TargetDataHandle.fromActor(target), bleed, 1); // on anything alive
}
```

The body the call starts from is the source: its attributes, its tags and its library. The receiver is who has the effect afterwards.

| Method | On | Returns |
| --- | --- | --- |
| `boolean applyEffectToSelf(EffectDef[, int level[, int stacks]])` | The body itself, from itself | Whether it applied |
| `EffectSpec makeOutgoingSpec(EffectDef, int level, EffectContext)` | — | A spec from this body, to fill in |
| `int applyEffect(EffectSpec, int sourceId)` | This body, called on the receiver | The active effect's handle; 0 for an instant one; -1 refused |
| `int applyEffectToTargets(TargetDataHandle, EffectDef, int level[, int stacks])` | Every body the target data names, from this one | How many it landed on |
| `int applySpecToTargets(TargetDataHandle, EffectSpec, List<Integer> handles)` | The same with a spec you filled in; each handle added to the list | How many it landed on |

`applyEffectToTargets` is the one that reaches a body with no Ability System, a vanilla zombie, on the server: ES keeps lasting and periodic effects for it and ticks them, but plays no cues for it, sends nothing about them and saves nothing. Their modifiers really apply: armour, toughness, attack, knockback resistance, speed, jump, max health and attack speed are put on Minecraft's own attributes while they last, and `es:damage_taken`, `state.invulnerable` and `state.super_armor` count. An effect that takes its health to 0 kills it as a hit would, and its killer, when it has an Ability System, is sent `event.kill`. It does not leave the source out: a target list that names the caster hits the caster. `TargetDataHandle.fromActor(Entity)`, `fromActors(List, boolean onePerEntry)` and `fromHitResult(HitResult)` (ES's `runtime.collision.HitResult`, what its traces give) make the list; the ability side of target data is on [Abilities and Cues in Java](./abilities.md).

`sourceId` is the source entity's id (`getId()`), 0 for none: what aggregating by source counts. `EffectContext.from(Entity instigator, Entity causer)` says who did it and with what; it is what kill credit and the death message read.

### Specs

| `EffectSpec` | Does |
| --- | --- |
| `setByCaller(GameplayTag, float)` | Passes a parameter: what a **Parameter** magnitude reads under that tag |
| `setByCallerName(String, float)` | Passes one under a plain name, for `EffectMagnitude.setByCallerName` and `ExecutionContext.setByCallerName`. Java only: no node and no row passes names |
| `withStacks(int)` | How many stacks this one application is worth, asked of the stacking rules once |
| `setDuration(float)` | How long it lasts, whatever its own duration says |
| `addDynamicGrantedTags(GameplayTagContainer)`, `addDynamicAssetTags(...)` | Tags this application grants, or carries, on top of the effect's own. `es:timed_state` grants nothing but these |
| `level()`, `stacks()`, `def()`, `context()`, `callerMagnitudes()` | What it holds |

### Effects an Author Made

`GameplayEffects.def(id)` reads the registry alone. An effect a body's library has as a file is found the way an author's reference is:

```java
String ref = damageRef; // the effect's reference, as an effect picker holds it
EffectDef damage = GameplayAssets.get(ESAssetKinds.EFFECT, system, ref); // registries, then this body's library
```

Resolve through the body that applies the effect: its library is the one that has the file.

## Reading and Removing Effects

```java
List<ActiveEffect> bleeds = system.effects().matching(EffectQuery.ofDefinition(MyGameplay.BLEED));
if (!bleeds.isEmpty()) {
    ActiveEffect bleed = bleeds.getFirst();
    int stacks = bleed.stacks();
    float left = system.effects().timeRemaining(bleed); // -1 for one that never runs out
}
// server: a bandage
system.removeActiveEffects(EffectQuery.ofDefinition(MyGameplay.BLEED), -1);
```

| Reading | Answers |
| --- | --- |
| `system.effects().list()` | The body's list as it stands, one on its way off included |
| `system.effects().matching(EffectQuery)` | Those a query answers, awake or dormant, in the order they went on, leaving out one on its way off; `EffectQuery.EMPTY` answers all |
| `system.effects().byHandle(int)` | One by its handle, or null |
| `system.effects().timeRemaining(ActiveEffect)` | Seconds left; -1 for one that does not run out |
| `ActiveEffect`: `handle()`, `def()`, `spec()`, `stacks()`, `isInhibited()`, `periodSeconds()`, `untilNextTick()`, `durationSeconds()` | What it is and where its clocks stand. Dormant is `isInhibited()` |
| `system.getGameplayEffectMagnitude(int handle, AttributeRef)` | One stack of its first modifier on that attribute; -1 for none |

| `EffectQuery` | Answers effects |
| --- | --- |
| `ofDefinition(String id)` | Of that effect |
| `matchAnyEffectTags(c)`, `matchAllEffectTags(c)`, `matchNoEffectTags(c)` | By its asset tags |
| `ofEffectTags(GameplayTagQuery)` | By its asset tags, against a query |
| `matchAnyOwningTags(c)`, `matchAllOwningTags(c)`, `matchNoOwningTags(c)` | By its asset tags and the tags it gives, together |
| `matchAnySourceSpecTags(c)` (and `All`, `No`) | By the tags its source's spec carried: an ability's asset tags |
| `matching(Predicate<ActiveEffect>)` | By anything |
| `query.ignoring(List<Integer> handles)` | The same, leaving those out |

Removing and changing, all on the server; elsewhere they do nothing:

| Method | Does |
| --- | --- |
| `boolean removeActiveGameplayEffect(int handle[, int stacksToRemove])` | Takes it off; fewer stacks than it has only take the count down. -1 is all |
| `int removeActiveEffects(EffectQuery, int stacksToRemove)` | Every effect the query answers; how many matched |
| `removeActiveEffectsWithTags(c)`, `removeActiveEffectsWithSourceTags(c)` | Any of these among its asset tags; among its source's spec tags |
| `removeActiveEffectsWithAppliedTags(c)`, `removeActiveEffectsWithGrantedTags(c)` | Any of these among its asset tags and the tags it gives. The two are the same query |
| `int removeEffectsMatching(GameplayTagQuery)` | By asset tags against a query: a cure |
| `setActiveGameplayEffectLevel(int handle, int level)`, `setActiveGameplayEffectLevelUsingQuery(query, level)` | A new level; its duration and period stay as they were |
| `updateActiveGameplayEffectSetByCallerMagnitude(handle, tag, value)` | One parameter, its modifiers worked out again |
| `updateActiveGameplayEffectSetByCallerMagnitudes(int handle, Map<GameplayTag, Float>)` | Several at once. Java only |

These read and change a body's Ability System. What ES keeps for a body without one is not reached through them.

## Hearing Effects

```java
Subscription hits = system.onGameplayEffectAppliedToSelf().add(applied -> {
    if (applied.spec().allAssetTags().hasTag(EsGameplayTags.EFFECT_DAMAGE)) {
        Entity attacker = applied.body(); // the applier's body, or null
    }
});
// when the prefab comes off
hits.close();
```

| Delegate on `AbilitySystemComponent` | Told | On |
| --- | --- | --- |
| `onGameplayEffectAppliedToSelf()` | An effect applied to this body: an instant one, a new lasting one, a stack. `EffectApplied(abilitySystem, spec, activeHandle)`: the applier's system | Where the application is made: the server, or the client predicting it |
| `onGameplayEffectAppliedToTarget()` | This body applied one to a body with an Ability System; the receiver's system | The same |
| `onActiveGameplayEffectAddedToSelf()` | A lasting effect went on awake, or woke | Every copy |
| `onPeriodicGameplayEffectExecuteOnSelf()`, `...OnTarget()` | A period ticked | The server |
| `onAnyGameplayEffectRemoved()` | An effect came off: `EffectRemovalInfo(prematureRemoval, predictionRejected, stackCount, effectContext, activeEffect)` | Every copy; `prematureRemoval` is always false on a client |
| `onImmunityBlockGameplayEffect()` | An immunity on this body turned one away: `ImmunityBlocked(blockedSpec, immunity)` | Where it was refused |
| `activeEffectEvents(int handle)` | One effect's `onEffectRemoved`, `onStackChanged`, `onTimeChanged`, `onInhibitionChanged`; null when no effect has the handle | The copy holding it |

Each `add` returns a `Subscription`; `close()` stops it, and closing twice is harmless. Every hit on a body with an Ability System is also an application of its **Incoming Damage Effect**, and every heal Minecraft gives an application of its **Incoming Healing Effect**. One ES did not make (Minecraft's, another mod's) carries `effect.damage.vanilla` or `effect.healing.vanilla` among its asset tags, on that application only.

## Example: a Bleeding Sword

A sword of your mod makes whatever it strikes bleed, an Ability System or not. The effect is `mymod:bleed` from [Registering](#registering); the player's prefab carries an **Ability System**.

```java
// common setup
NeoForge.EVENT_BUS.addListener(AttackEntityEvent.class, event -> {
    Player player = event.getEntity();
    if (player.level().isClientSide() || !player.getMainHandItem().is(MyItems.SERRATED_SWORD)) {
        return; // the server decides
    }
    AbilitySystemComponent attacker = AbilitySystems.of(player);
    EffectDef bleed = GameplayEffects.def(MyGameplay.BLEED);
    if (attacker != null && bleed != null) {
        attacker.applyEffectToTargets(TargetDataHandle.fromActor(event.getTarget()), bleed, 1);
    }
});
```

Three swings in a row bleed 3 a second: the stacks scale the modifier. Armour reduces each bite, as every hit: a zombie's own 2 armour leaves 2.94. On a player wearing the prefab, F3+E shows the effect with its stacks and its clock, and `/es effect apply @s bleed` puts it on yourself to look at (a name with a colon needs quotes: `"mymod:bleed"`).
<!-- check: verify in game: /es effect apply @s bleed finds mymod:bleed -->

A blow that comes from an ES ability is better given through the ability: [Applying Effects in Scripts](../effects/applying.md) and [Abilities and Cues in Java](./abilities.md). This listener hears Minecraft's own melee only.

## What Only Java Does

| Java | Not in the editor or scripts |
| --- | --- |
| `CustomMagnitudes.register` | A magnitude worked out by code |
| `EffectSpec.setByCallerName`, `EffectMagnitude.setByCallerName` | Parameters by a plain name |
| `updateActiveGameplayEffectSetByCallerMagnitudes` | Several parameters of an active effect at once |
| A class implementing `EffectComponent` | A rule beyond the fifteen, in an effect registered from Java |
| `VanillaRule` | A Minecraft behaviour as a number |
| `GameplayTags.redirect` from code | A redirect without a tag table |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| `applyEffectToSelf` returns false, nothing happens | Called on a client, outside an ability's prediction. Call it on the server |
| An effect on a vanilla mob does nothing | Applied with `applyEffect` or `applyEffectToSelf`, which need an Ability System. Use `applyEffectToTargets` |
| A parameter reads 0, and the log says so once | The applier passed nothing under that tag and the magnitude has no `withWhenUnset` |
| `es:health` changed with `setBase` goes back the next tick | Moved outside the effect path: Minecraft's health is copied onto it. Use an effect |
| A rule registered with `VanillaRule.register` reads its default on every body | Its attribute is in no set the body has: register a set with `rule.def()` and add it |
| A set of yours with `es:health` in it changes nothing | `es:vitals` is given first and declares `es:health`; the first set to declare an id wins |
| A tag listener keeps firing after the body is gone, `tagListenerCount()` grows | It was never removed: `removeTagListener` |
| A replicated tag added on a client is not held | Clients cannot hold replicated tags (false, warned once). Add it on the server |
| An effect of yours behaves like ES's, or ES's like yours | The same id registered twice: the last one is kept. Use your own namespace |
| A Java formula's effect does nothing on the client that predicted it | Formulas are not predicted: the server's run of it is what lands |
