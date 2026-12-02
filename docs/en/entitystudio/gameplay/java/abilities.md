# Abilities and Cues in Java

An ability can be a Java class instead of a graph, with the same gates, the same prediction and the same nodes' powers: every ability graph node is a thin call onto the object a Java ability is handed. This page gives every call a mod uses to write an ability, register it with its settings, grant it, start it, send it events, run tasks from it, end and cancel abilities, hear what they do, and play cues, with the side each runs on.

What abilities and cues are is on [Abilities](../abilities/index.md) and [Gameplay Cues](../cues.md); tags, attributes and effects in Java are on [Tags, Attributes and Effects in Java](./effects.md). Packages below are under `com.lowdragmc.entitystudio`; the ability classes are in `runtime.ability`, their settings in `core.ability`.

## Which Side Runs What

Where an ability runs is its **Net Execution Policy**, not where the call that started it was made.

| `NetExecutionPolicy` | `onActivate` runs on |
| --- | --- |
| `LOCAL_PREDICTED` (default) | The steering player's client at once, then the server under the same prediction key. If the server refuses, the client's run is undone. For a body nobody steers, the server alone: it is the local side |
| `LOCAL_ONLY` | The steering side alone; the server never hears of it |
| `SERVER_INITIATED` | The server, which then tells the steering client to run it too |
| `SERVER_ONLY` | The server alone |

```mermaid
flowchart LR
    P["Input pressed"] --> C["Client run"]
    C --> R["Request"]
    R --> S["Server run"]
    S --> A["Confirmed"]
    S --> X["Refused: client run undone"]
```

So the same `onActivate` runs twice for a player's predicted ability: once on their client, once on the server. What each copy's run can do:

| Call | Server's run | Predicting client's run |
| --- | --- | --- |
| `run.commitAbility()` | Pays the cost, starts the cooldown | Predicts both; taken back if the server refuses |
| An effect on its own body | Applied | Predicted while `onActivate` runs; code that runs later (a timer) is past the prediction and puts nothing on |
| An effect on another body with an Ability System | Applied | Predicted, as above |
| An effect on a body without one (a vanilla mob) | Applied | Nothing |
| Granting, revoking, removing effects | Done | Refused |
| A cue | Sent to every client | Played at once; the server's copy under the same key is not played again |
| A montage task | Plays | Plays at once, under the same key |
| `run.timers()` | Its own clock | Its own clock, started earlier |

`run.hasAuthority()` is true on the server's run; `run.isLocallyControlled()` on the copy the body is steered from; `run.isPredictingClient()` on a client's run of a predicted or server-initiated ability. Branch on them for what one side must do alone. A player's own movement in an ability is a predicted montage, see [Playing Ahead of the Server](../../animation/montages/multiplayer.md#playing-ahead-of-the-server).

## An Ability in Java

A heal that lands a second after the key: 4 health, a five-second cooldown, `ability.skill` so a stun or a silence stops it.

```java
public final class Mend implements GameplayAbility {
    public static final String ID = "mymod:mend";
    public static final GameplayTag COOLING =
            GameplayTags.define("cooldown.mymod.mend", "Mend is cooling down", "mymod");

    @Override
    public void onActivate(AbilityActivation run) {
        if (!run.commitAbility()) {      // starts the cooldown; false: cooling down after all
            run.end(true);
            return;
        }
        ESTimers timers = run.timers();
        if (timers == null) {
            run.end(true);
            return;
        }
        timers.set(run.timerOwner(), 1f, () -> {
            if (!run.hasAuthority()) {
                return;                   // the client's run waits: the server's ends them both
            }
            run.applyGameplayEffectToOwner(GameplayEffects.def(StandardEffects.HEALING), run.level(), 1,
                    spec -> spec.setByCaller(EsGameplayTags.DATA_HEALING, 4f));
            run.end(false);
        });
    }
}

// common setup, both sides
GameplayAbilities.register(Mend.ID,
        AbilitySettings.of(GameplayTagContainer.of(EsGameplayTags.ABILITY_SKILL), null, null, null, null, "", "")
                .withCooldown(GameplayTagContainer.of(Mend.COOLING), 5f),
        Mend::new);
```

Grant it with **Input Tags** `input.skill` (the built-in **Input Action** `es_skill` carries that tag; bind it a key as on [Input Actions](../../movement/input/input-actions.md)), then press it: one second later the health goes up by 4, and pressing again within five seconds does nothing. `/es ability grant @s mend` grants it with no input; `/es ability activate @s mend` starts it.
<!-- check: verify in game: Mend heals 4 every time it is pressed, on a player in a dedicated-server world -->

::: warning End a waiting ability from the server's run
The client's run ends the server's when it ends (**Server Respects Remote Ability Cancellation**, on by default), and its timer started first. Had both runs called `end` from the timer, the client's end could reach the server before the server's own timer fired, and the server's run would end without healing. Let the server's run do what must land, and end: the end is sent to the client's run.
:::

The start only checked the cooldown and the cost; `commitAbility()` pays them, so reaching `onActivate` pays nothing. Returning from `onActivate` does not end the ability either: a run that never calls `end` stays running, blocking what it blocks.

### The Hooks

`GameplayAbility` has one method to write, `onActivate`. Every other has a default that does what a graph ability does.

| Method | Called |
| --- | --- |
| `void onActivate(AbilityActivation run)` | The ability begins, on each copy that runs it |
| `void onEnd(AbilityActivation run, boolean cancelled)` | It ended, however it ended, once it had begun. `cancelled`: interrupted or cancelled rather than ended; taken away while running counts as ended |
| `void onCommitExecute(AbilityActivation run)` | A whole `commitAbility()` went through |
| `boolean canActivateAbility(AbilityActivation source, GameplayTagContainer relevantTags)` | Last, after every built-in gate passed. False refuses the start; put why into `relevantTags` |
| `boolean shouldRespondToEvent(AbilityActivation run, GameplayEventData payload)` | Before an event or a tag trigger starts it, first of all the questions |
| `boolean doesAbilitySatisfyTagRequirements(source, sourceTags, targetTags, relevantTags)` | The tag gate. Call `GameplayAbility.super.doesAbilitySatisfyTagRequirements(...)` and add to it |
| `checkCost`, `applyCost`, `checkCooldown`, `applyCooldown`, `getCooldownTags`, `getCostGameplayEffect`, `getCooldownGameplayEffect` | The cost and cooldown, each built in by default. Override to pay or cool down some other way |
| `void editSpecValues(AbilityActivation run, EffectSpec spec)` | Every effect spec the ability makes, its cost and cooldown included: fill in parameters here |
| `applyAbilityTagsToGameplayEffectSpec(run, spec, grant)` | What a spec carries from the ability: its asset tags, the grant's tags and numbers |
| `onGiveAbility(instance)`, `onRemoveAbility(instance)`, `onAvatarSet(instance)` | It was given to a body (on the server and the owner's client), taken away, given a body |
| `onInputPressed(run)`, `onInputReleased(run)` | The input its grant answers to, while it runs. On the owner's client; on the server only with **Replicate Input Directly** |
| `onWaitingForConfirmInputBegin(run)`, `onWaitingForConfirmInputEnd(run)` | A task began or stopped waiting on confirm or cancel |
| `onComboMoveStarting`, `onComboMoveStarted`, `onComboMoveNotify`, `onComboMoveEnded` | Its combo graph's moves, see [Combos in Java](./combos.md) |
| `boolean onCustomScriptEvent(run, String name, Map<String, Object> args)` | A custom script event called on the run by name. A timer or a listener a Java ability sets calls back directly and does not need it |

The questions asked before a cast exists (`canActivateAbility`, `shouldRespondToEvent`, the cost and cooldown checks) get the instance that answers for the grant: answer, do not act. An exception from a hook refuses the start, or is logged once and passed over, and never stops the body.

### The Run

`AbilityActivation` is the run: the same object a graph's **Commit Ability** or **End Ability** acts on.

| Method | Does |
| --- | --- |
| `system()`, `spec()`, `level()`, `event()` | The body's Ability System; the grant (`spec().handle()`, `spec().def()`); the grant's level; the event that started it, or null |
| `boolean commitAbility()` | Pays the cost and starts the cooldown, checked again first. False: nothing was paid, end the ability |
| `commitAbilityCost(boolean broadcast)`, `commitAbilityCooldown(boolean broadcast, boolean force)` | One half of the commit |
| `checkAbilityCost()`, `checkAbilityCooldown()` | Whether it could pay; whether it is off cooldown. Both true while `/es ability ignorecosts` or `ignorecooldowns` is on |
| `getCooldownTimeRemaining()`, `getCooldownDuration()`, `getCooldownTags()` | Its cooldown. The owner's client reads the predicted one |
| `boolean end(boolean cancelled)` | Ends it, telling the other side. False when it had already ended |
| `end(boolean cancelled, boolean replicate)` | The same; `false` tells nobody (End Ability Locally) |
| `boolean cancel(boolean replicate)` | Ends it cancelled, unless it may not be cancelled |
| `setCanBeCanceled(boolean)`, `setShouldBlockOtherAbilities(boolean)` | Whether a cancel reaches it; whether its **Block Abilities With Tag** still blocks (a recovery window lets other abilities in) |
| `isActive()`, `hasEnded()`, `wasCancelled()` | Whether a run is under way; whether it has ended (true while it ends); how it ended |
| `hasAuthority()`, `isLocallyControlled()`, `isPredictingClient()` | Which copy this is, see above |
| `applyGameplayEffectToOwner(EffectDef, int level, int stacks)` | An effect on its body, from it; with a fourth argument, a `Consumer<EffectSpec>` to fill the spec first. Handle, 0 for an instant one, -1 when it did not apply |
| `makeOutgoingGameplayEffectSpec(EffectDef, int level, EffectContext)`, `makeEffectContext()` | A spec from the ability, through its `editSpecValues`; a context naming the ability and its level |
| `timers()`, `timerOwner()` | The body's timers, and the owner to set them under: the run's timers are cleared as it ends. `timers()` is null before the body is on a tree |
| `boolean beginTask(ScriptTask)`, `activeTasks()` | Runs a task as the run's, see [Tasks](#tasks) |
| `onGameplayAbilityEnded`, `onGameplayAbilityCancelled` | Delegates on the run, for whoever wants to know it ended |

Effects on other bodies go through the body's Ability System with the run's spec, so the ability's context and prediction come along:

```java
EffectSpec spec = run.makeOutgoingGameplayEffectSpec(damage, run.level(), run.makeEffectContext())
        .setByCaller(EsGameplayTags.DATA_DAMAGE, 6f);
run.system().applySpecToTargets(TargetDataHandle.fromHitResult(hit), spec, null); // hit: ES's own HitResult
```

`hit` is a `runtime.collision.HitResult`, what ES's traces give (the **Line Trace By Channel** node's **Blocking Hit**), not Minecraft's. That reaches a vanilla mob on the server, and predicts on a body with an Ability System. The calls are on [Tags, Attributes and Effects in Java](./effects.md#applying-effects).

## Settings

What the ability's **Details** say, a Java ability says with its registration. `AbilitySettings` is a record; every `with` returns a new one.

| Call | Rows |
| --- | --- |
| `AbilitySettings.of(assetTags, activationRequirements, activationOwnedTags, cancelAbilitiesWithTag, blockAbilitiesWithTag, String costEffect, String cooldownEffect)` | **Asset Tags**; **Activation Required Tags** / **Activation Blocked Tags** as one `GameplayTagRequirements`; **Activation Owned Tags**; **Cancel Abilities With Tag**; **Block Abilities With Tag**; **Cost**; **Custom Cooldown Effect**. Null or `""` for none |
| `AbilitySettings.triggeredBy(AbilityTrigger...)` | Nothing but **Ability Triggers** |
| `AbilitySettings.NONE` | No gates at all |
| `.withCooldown(GameplayTagContainer tags, float seconds)` | **Cooldown Tags** and **Cooldown Seconds**: the built-in `es:cooldown` carries them unless a cooldown effect is named. Seconds without tags block nothing |
| `.withCost(EffectEntry)`, `.withAdditionalCosts(List<EffectEntry>)` | **Cost** with its **Parameters**; **Additional Costs** |
| `.withTriggers(List<AbilityTrigger>)` | **Ability Triggers** |
| `.withSourceRequirements(GameplayTagRequirements)`, `.withTargetRequirements(...)` | **Source Required / Blocked Tags**, **Target Required / Blocked Tags**: for an event start only |
| `.withBufferSeconds(float)`, `.withComboGraph(String)` | **Buffer When Outside a Window**, **Combo Graph**: see [Cancels and Buffering](../combos/cancels-and-buffering.md) and [Combos in Java](./combos.md) |
| `.withNet(AbilityNetSettings)` | The **Advanced** group |

```java
AbilitySettings settings = AbilitySettings.of(
                GameplayTagContainer.of(EsGameplayTags.ABILITY_SKILL),
                new GameplayTagRequirements(GameplayTagContainer.EMPTY,
                        GameplayTagContainer.of(MyGameplay.BLEEDING), null), // not while bleeding
                null, null, null, "", "")
        .withCost(EffectEntry.of(StandardEffects.STAMINA_COST).with(EsGameplayTags.DATA_COST, 4f))
        .withCooldown(GameplayTagContainer.of(Mend.COOLING), 5f);
```

| `AbilityTrigger` | **Trigger Source** |
| --- | --- |
| `AbilityTrigger.onEvent(String tag)` | **Gameplay Event**: an event with the tag reached the body; a child tag counts |
| `AbilityTrigger.onTagAdded(String tag)` | **Owned Tag Added**: the body gained the tag; starts once |
| `AbilityTrigger.whileTagPresent(String tag)` | **Owned Tag Present**: starts as the body gains it, cancelled as it loses it |

| `AbilityNetSettings` | Row | Default |
| --- | --- | --- |
| `AbilityNetSettings.DEFAULT` | All five below | |
| `.withExecutionPolicy(NetExecutionPolicy)` | **Net Execution Policy** | `LOCAL_PREDICTED` |
| `.withInstancingPolicy(InstancingPolicy)` | **Instancing Policy**: `INSTANCED_PER_EXECUTION`, `INSTANCED_PER_ACTOR` | Per Execution |
| `.withRetriggerInstancedAbility(boolean)` | **Retrigger Instanced Ability** | Off |
| `.withReplicateInputDirectly(boolean)` | **Replicate Input Directly** | Off |
| `new AbilityNetSettings(executionPolicy, securityPolicy, serverRespectsRemoteAbilityCancellation, retriggerInstancedAbility, replicateInputDirectly, instancingPolicy)` | Every row, the two with no `with` among them: **Net Security Policy** (`CLIENT_OR_SERVER`, `SERVER_ONLY_EXECUTION`, `SERVER_ONLY_TERMINATION`, `SERVER_ONLY`) and **Server Respects Remote Ability Cancellation** | Client or Server, on |

::: warning A trigger fires where the policy runs
A `LOCAL_PREDICTED` ability on a player's body is started by a trigger only on that player's client. An event sent on the server alone (ES's `event.death`, an event your server code sends) never starts it. Make an ability that answers server events `SERVER_INITIATED` or `SERVER_ONLY`.
:::

## Registering

```java
AbilityDef def = GameplayAbilities.register(Mend.ID, settings, Mend::new);
```

| Call | Does |
| --- | --- |
| `AbilityDef register(String id, AbilitySettings settings, Supplier<GameplayAbility> factory)` | Registers it. A second registration of the id replaces the first |
| `register(String id, Supplier<GameplayAbility> factory)` | With `AbilitySettings.NONE` |
| `def(String id)`, `has(String id)`, `all()` | The definition to grant; whether one is registered; every id |

The factory is called as the **Instancing Policy** says: once per activation for Per Execution (fields are that cast's own, and several casts may run at once), and once more per grant for the object the grant-time questions are asked of; once per grant for Per Actor (fields kept between activations, one run at a time). A factory that returns the same object every time is fine for an ability with no fields.

Register in common setup on both sides: the client runs the ability too. A registered ability is listed in the **registered** folder of the **Gameplay Ability** page and offered by every ability picker, so an author grants it like an asset; it cannot be copied there, since its logic is a class. A file of the same name does not take its place.

## Granting

| Way | Call | Side |
| --- | --- | --- |
| The **Abilities** row | A **Grant** with **Ability**, **Input ID**, **Input Tags**; in a prefab built in code, `setAbilityEntries(List<AbilitySetDef.Entry>)` before it loads | The server grants as the body loads, at level 1, and tells the owner's client |
| The **Ability Sets** row | `setAbilitySetRefs(List<String>)` before it loads | The same |
| At run time | `int grantAbility(AbilityDef, int level[, int inputId])` or `grantAbility(AbilitySpec.Grant)` | Server. Returns the grant's handle; 0 on a client, warned once |
| A set at run time | `AbilitySetHandles giveAbilities(AbilitySetDef)`, `takeAbilitySet(AbilitySetHandles)` | Server: every row granted and every effect put on; taken back together |
| Taking one away | `boolean revokeAbility(int handle)` | Server. A running run ends (not cancelled) |
| An effect | **Grant Gameplay Abilities**: `EffectComponents.GrantAbilities` | Server |

```java
// server: a relic grants Mend, answering the skill key, while it is held
AbilitySystemComponent system = AbilitySystems.of(player);
int mend = system.grantAbility(AbilitySpec.Grant.of(GameplayAbilities.def(Mend.ID))
        .withDynamicSpecSourceTags(GameplayTagContainer.of(EsGameplayTags.INPUT_SKILL)));
// ...and as it is put away
system.revokeAbility(mend);
```

| `AbilitySpec.Grant` | Sets |
| --- | --- |
| `Grant.of(AbilityDef)` | Level 1, no input |
| `.withLevel(int)`, `.withInputId(int)` | Its level; an **Input ID** (-1 for none) |
| `.withDynamicSpecSourceTags(GameplayTagContainer)` | Its **Input Tags**: the tags whose press starts it. They are also put on every spec it makes |
| `.withSetByCallerTagMagnitudes(Map<GameplayTag, Float>)` | Parameters every spec it makes carries |
| `.withSourceObject(Object)` | What it came from (a weapon): every effect it makes says so. Held weakly |
| `.withDynamicAbilityTriggers(List<AbilityTrigger>)` | Triggers of this grant's own |

Granting the same ability twice gives two grants, so taking a weapon's away leaves a trinket's.

### Ability Sets

```java
AbilitySets.register("mymod:kit", new AbilitySetDef("mymod:kit",
        List.of(new AbilitySetDef.Entry(Mend.ID, EsGameplayTags.INPUT_SKILL)),
        List.of(EffectEntry.of(StandardEffects.STAMINA_REGEN))));
```

| Call | Is |
| --- | --- |
| `new AbilitySetDef(String id, List<Entry> abilities, List<EffectEntry> effects)` | The set: its **Abilities** and its **Effects** |
| `new AbilitySetDef.Entry(String ability, GameplayTag... inputTags)`, `Entry(String ability, int inputId)` | One **Grant** row |
| `AbilitySets.register(String id, AbilitySetDef)`, `get(String)`, `ids()`, `unregister(String)` | The registry. Unlike the others on these pages, a second registration of the id keeps the first |

A registered set is offered by the **Ability Sets** row as a file would be.

## Starting

| Call on `AbilitySystemComponent` | Starts |
| --- | --- |
| `boolean tryActivateAbility(int handle[, boolean allowRemoteActivation])` | A grant by its handle. Where it runs is its policy: asked on the server, a predicted ability of a player's body is handed to their client. True when it started or was sent |
| `boolean tryActivateAbilityByClass(String ability, boolean allowRemoteActivation)` | The first grant of that ability |
| `boolean tryActivateAbilitiesByTag(GameplayTagContainer tags, boolean allowRemoteActivation)` | Every grant whose **Asset Tags** carry all of them |
| `pressInputTag(GameplayTag)`, `releaseInputTag(GameplayTag)` | What an **Input Action** with that **Input Tags** row does: every grant answering the tag exactly starts, or one running is told. Nothing while the body holds `state.ability_input_blocked` |
| `int handleGameplayEvent(GameplayEventData)` | Every ability triggered by the event's tag, then whatever waits on it; how many started |
| `isAbilityActive(String ability)`, `abilities()`, `ability(int handle)`, `findAbilitySpecFromClass(AbilityDef)`, `findAbilitySpecFromInputID(int)` | What is granted and running |

Each start is asked, in order: is the component on, may this copy run it, does its **Net Security Policy** allow it, is starting abilities switched off on the body, is the body dead (only `ability.death` abilities start then), the cooldown, the cost, the tags, a blocked input, the interruptible windows, and last the ability's own `canActivateAbility`. The full list is on [Granting and Activation](../abilities/granting-and-activation.md).

## Events

```java
// server: a ground slam hits the body; anything it was granted that answers the event starts
GameplayEventData slam = GameplayEventData.of(GameplayTag.of("event.mymod.slammed"), attacker, victim, 3f);
AbilitySystemComponent system = AbilitySystems.of(victim);
if (system != null) {
    system.handleGameplayEvent(slam);
}

// in the ability it starts
float force = run.event() == null ? 0f : run.event().magnitude();
```

| `GameplayEventData` | Is |
| --- | --- |
| `GameplayEventData.of(GameplayTag)` | An event with nothing but its tag |
| `GameplayEventData.of(GameplayTag tag, Entity instigator, Entity target, float magnitude)` | With who caused it, who it happened to, and a number |
| `new GameplayEventData(tag, instigator, target, magnitude, instigatorTags, targetTags, context, targetData, optionalObject, optionalObject2)` | Every field: the two tag sets are what **Source / Target Required Tags** read |
| `withTag(GameplayTag)` | The same event under another tag |

From Java, the event goes as you made it. The **Send Gameplay Event** nodes fill an empty instigator with the sender and an empty target with the receiver; `handleGameplayEvent` does not.

ES sends `event.death` to a body with an Ability System as it dies, and `event.kill` to its killer when the killer has one too, whatever it killed: a vanilla zombie that dies is sent nothing, its killer still `event.kill`. Both on the server only.

## Ending and Cancelling

| Call | Ends |
| --- | --- |
| `run.end(boolean cancelled)`, `run.cancel(boolean replicate)` | That run, from inside |
| `endAbilityByClass(String ability)` | The running grant of that ability, ended |
| `int cancelAbilitiesWithTags(GameplayTagContainer[, AbilityActivation except])` | Every running ability whose **Asset Tags** have any of them and that may be cancelled |
| `int cancelAbilityHandle(int handle)`, `cancelAbility(AbilityDef)` | Every run of a grant; of every grant of an ability |
| `int cancelAbilities(withTags, withoutTags, AbilityActivation ignore)`, `cancelAllAbilities(AbilityActivation ignore)` | Everything matching; everything |
| `blockAbilitiesWithTags(GameplayTagContainer)`, `unBlockAbilitiesWithTags(...)` | Not an end: abilities with these tags may not start until unblocked, counted. This copy's count: on a player's body, block on the server and on their client both |
| `areAbilityTagsBlocked(GameplayTagContainer)` | Whether such a start would be blocked now |

Cancelling another ability by tag, cancelling everything, and blocking from outside are Java only: a script can end or cancel only its own run, or end one ability by name.

## Hearing Abilities

```java
Runnable stop = system.onAbilityFailed(failed -> {
    if (failed.failureReason().hasTag(AbilitySystemSettings.ACTIVATE_FAIL_COOLDOWN)) {
        // tell the player it is not ready
    }
});
// later
stop.run();
```

| Listener on `AbilitySystemComponent` | Told | Returns |
| --- | --- | --- |
| `onAbilityActivated(Consumer<AbilityActivation>)` | A run started, on every copy that runs it, predictions included | A `Runnable` that removes it |
| `onAbilityCommitted(Consumer<AbilityActivation>)` | A commit | The same |
| `onAbilityEnded(Consumer<AbilityActivation>)`, `onAbilityEndedWithData(Consumer<AbilityEndedData>)` | A run ended; the second with `wasCancelled` | The same |
| `onAbilityFailed(Consumer<AbilityFailed>)` | A start was refused, on the copy that refused it: `AbilityFailed(spec, ability, failureReason)` | The same |
| `onAbilitySpecDirtied(Consumer<AbilitySpec>)` | A grant changed, on the server | The same |

`failureReason` holds one of the `ability.activate_fail.*` tags (constants on `AbilitySystemSettings`) and the tags that refused it:

| Tag | Refused because |
| --- | --- |
| `ability.activate_fail.cooldown` | On cooldown |
| `ability.activate_fail.cost` | It cannot pay |
| `ability.activate_fail.tags_blocked` | A tag blocks it: a stun, another ability's block |
| `ability.activate_fail.tags_missing` | A tag it needs is missing |
| `ability.activate_fail.networking` | Not this copy's to start |
| `ability.activate_fail.is_dead` | The body is dead and this is no death ability |
| `ability.activate_fail.interrupt_window` | What it would cancel is not in a window that lets it |
| `ability.activate_fail.can_activate` | Its own `canActivateAbility` said no |

No script event hears a refusal: this listener is the only way. A client whose request the server refuses hears only that its predicted run ended.

## Tasks

A task is a wait that belongs to the run: it ends with the run, last started first. `run.beginTask(task)` starts one and holds it; a run that has ended cancels it at once and returns false. Subscribe to a task's delegates before beginning it: it may answer at once.

```java
@Override
public void onActivate(AbilityActivation run) {
    if (!run.commitAbility()) {
        run.end(true);
        return;
    }
    PlayMontageAndWaitTask play = PlayMontageAndWaitTask.playMontageAndWait(
            run, "", slamRef, 1f, "", true, 0f, false, // slamRef: the montage's reference, as a Montage To Play pin holds it
            run.system().owner(), true, 0, MoveMixMode.OVERRIDE_ALL, RootMotionTurn.MOVER_SETTING);
    play.onCompleted.add(event -> run.end(false));
    play.onInterrupted.add(event -> run.end(true));
    play.onCancelled.add(event -> run.end(true));
    play.onNotifyBegin.add(event -> {
        if ("Hit".equals(event.notifyName())) {
            // the blow lands: find the targets and apply the effect
        }
    });
    run.beginTask(play);
}
```

The arguments are the **Play Montage And Wait** pins in order: **Task Instance Name**, **Montage To Play**, **Play Rate**, **Start Section**, **Stop When Ability Ends**, **Start Time Seconds**, **Allow Interrupt After Blend Out**, **Object** (the body: its own **Animation Blueprint**, else the first below it), **Stop All Montages**, **Prediction Key** (0 is the run's own), **Root Motion Mix Mode**, **Turn During Root Motion** (`MOVER_SETTING` is the movement's own setting). What each does is on [Playing a Montage](../../animation/montages/playing.md#play-montage-and-wait) and [Ability Tasks](../abilities/tasks.md#montages). Both copies play it under the run's key, so the player sees it at once and the server plays the same.
<!-- check: compile and try the montage task snippet in game -->

The other task nodes are classes in `runtime.ability.tasks` with a static factory of the node's name and pins and a public delegate per exit. For a plain wait, `run.timers()` is shorter, as in Mend.

## Cues

A cue is what is only seen and heard: played on clients, never on the server. A mod plays an author's cue assets by tag, or registers its own.

### Registering One

```java
public static final GameplayTag BLEED_CUE = GameplayTags.define("cue.mymod.bleed", "A drop of blood", "mymod");

// common setup, both sides
GameplayCueManager.register(BLEED_CUE, new GameplayCueNotifyDef(
        BLEED_CUE, GameplayCueNotifyDef.Style.BURST, true,
        new CueEffects(List.of(CueParticle.of("mymod:blood_drip", "", false)),  // a Photon FX
                List.of(CueSound.of("minecraft:entity.player.hurt_sweet_berry_bush"))),
        null, null, null, null));
```

| Call | Is |
| --- | --- |
| `GameplayCueManager.register(GameplayTag, GameplayCueNotify)`, `unregister(GameplayTag)` | What plays the tag and its children no notify of their own plays. A registered notify wins over a **Gameplay Cues** asset with the same tag |
| `GameplayCueNotifyDef.burst(GameplayTag, List<CueParticle>)`, `looping(GameplayTag, List<CueParticle>)` | The asset's two **Style**s with FX only |
| `new GameplayCueNotifyDef(tag, style, isOverride, burst, application, looping, recurring, removal)` | Every row: **Is Override** and the five groups (**Burst Effects** for Burst; the other four for Looping), each a `CueEffects` |
| `new CueEffects(List<CueParticle>, List<CueSound>)`, `CueEffects.of(List<CueParticle>)` | A group's **Particles** and **Sounds** |
| `CueParticle.of(String fx, String bone, boolean attached)` | An FX row; the full constructor has **Offset**, **Rotation**, **Scale**, **Chance To Play**, **Locally Controlled Source** / **Policy** |
| `CueSound.of(String sound)` | A sound row at the body; the full constructor has the rest |

Where it plays: at the point a blocking hit in its effect context struck; else at the parameters' location; else on the body, at the bone or its feet.

A notify can also be code. `GameplayCueNotify.handle(ESObject target, GameplayCueEvent event, GameplayCueParameters parameters)` plays each event and keeps nothing; `instantiate(ESObject target)` returns an `Instance` kept per body while the cue is on, for something that runs until it is removed:

```java
GameplayCueManager.register(BLEED_CUE, new GameplayCueNotify() {
    @Override
    public void handle(ESObject target, GameplayCueEvent event, GameplayCueParameters parameters) {
        if (event == GameplayCueEvent.EXECUTED) {
            // client side: draw it at the body, or at parameters.location()
        }
    }
});
```

`GameplayCueEvent` is `ON_ACTIVE`, `WHILE_ACTIVE` (also told to a player who arrives later), `EXECUTED` and `REMOVED`.

### Playing One

| Way | Call | Side |
| --- | --- | --- |
| With an effect | `EffectDef.Builder.cue(EffectCue.of(GameplayTagContainer.of(BLEED_CUE)))` | Each period tick or instant application is **Executed**; a lasting effect is **On Active** … **Removed**. On a body with an Ability System only |
| Once | `system.executeGameplayCue(GameplayTag, GameplayCueParameters)` or `(GameplayTag, EffectContext)` | The server sends it to every client; a client plays it only as a prediction, inside an ability's run |
| Held | `system.addGameplayCue(tag, parameters)`, `removeGameplayCue(tag)` | The same, until removed. Clients that arrive later see it |
| On this copy alone | `GameplayCueManager.executeNonReplicated(ESObject target, GameplayTag, GameplayCueParameters)` | What a montage's cue notify does on each copy that plays it |

| `GameplayCueParameters` | Is |
| --- | --- |
| `GameplayCueParameters.of(EffectContext)` | From who did it, with no place |
| `GameplayCueParameters.of(HitResult)` | At the hit, facing out of what was struck: ES's `runtime.collision.HitResult` |
| `GameplayCueParameters.NONE` | Nothing said: on the body |

::: warning A vanilla mob plays no cues
An effect on a body without an Ability System plays none of its cues, and a cue cannot be aimed at such a body. Play a hit spark from the attacker's side, at the hit:

```java
attacker.executeGameplayCue(EsGameplayTags.CUE_HIT, GameplayCueParameters.of(hit)); // server: every client sees it at the hit
```
:::

ES gives cue tags names (`cue.hit`, `cue.hit.blocked`, `cue.hit.parried`) but plays nothing under them by itself, and ships no cue assets: a tag plays only once an asset or a registered notify answers it.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The ability runs once and never again | It never called `end`: a run is not over when `onActivate` returns |
| A cost or cooldown is never paid | `commitAbility()` was not called |
| An effect after a wait does nothing on the player's screen until the server's arrives | Past the prediction: only the server's run puts it on. That is expected; only what `onActivate` does is predicted |
| A delayed effect sometimes never lands | Both runs ended from a timer: the client's end reached the server first. End from the server's run |
| Granting returns 0 and the log says a client asked | Granting is the server's |
| An ability answering `event.death`, or an event your server code sends, never starts on a player | It is `LOCAL_PREDICTED`: triggers fire only on the player's client. Use `SERVER_INITIATED` or `SERVER_ONLY` |
| `onInputPressed` is never called on the server | Input reaches the server only with **Replicate Input Directly** |
| `tryActivateAbility` while it runs starts a second run | **Instanced Per Execution** runs side by side: block its own asset tags with **Block Abilities With Tag**, or use Per Actor. An input press while it runs starts nothing: the running grant is told (`onInputPressed`) |
| An event-started ability reads a null instigator | `handleGameplayEvent` from Java sends the event as made: fill in who did it |
| A hit spark on a zombie never shows | Played by the zombie's effect: it has no Ability System. Play it from the attacker |
| An ability set registered twice keeps the old rows | `AbilitySets.register` keeps the first registration |
| A montage task does nothing and ends at once with **On Cancelled** | The montage was not found, or the object has no **Animation Blueprint** |
| A montage task plays (its events come) but nothing moves | The body's Animation Blueprint has no **Slot** node for the montage's slot |
