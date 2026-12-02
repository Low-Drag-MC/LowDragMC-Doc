# Combos in Java

A combo graph is data: a mod can build one in code, register it under an id, and name it from an ability exactly as a file would be named. This page gives the classes that make a graph, its moves and its ways on, the registry, an ability that runs a graph (graph or Java), the hooks that hear each move, the montage notifies a combo reads, and the calls that drive and read a running combo.

What combos are and how they are judged is on [Combos](../combos/index.md); abilities in Java in general on [Abilities and Cues in Java](./abilities.md). Packages below are under `com.lowdragmc.entitystudio`: the graph classes in `core.combo`, the running combo in `runtime.ability.combo`, the registry in `runtime.combat`.

## The Graph

```java
public final class MyCombos {
    public static final String LIGHT = "mymod:light";
    public static final GameplayTag HEAVY_COOLING =
            GameplayTags.define("cooldown.mymod.heavy", "The heavy blow is cooling down", "mymod");

    static ComboGraph light() {
        ComboGraph graph = new ComboGraph();
        ComboMove light1 = graph.addMove(new ComboMove().setName("Light1").setMontage("mymod:swing"));
        ComboMove light2 = graph.addMove(new ComboMove().setName("Light2").setMontage("mymod:swing_back"));
        ComboMove light3 = graph.addMove(new ComboMove().setName("Light3").setMontage("mymod:swing")
                .setLatePress(ComboLatePress.ENTRY));                     // mashing starts the string over
        ComboMove heavy = graph.addMove(new ComboMove().setName("Heavy").setMontage("mymod:heavy")
                .setFinisher(true)
                .setCooldownSeconds(3f)
                .setCooldownTags(GameplayTagContainer.of(HEAVY_COOLING)));

        graph.addLink(new ComboLink(null, light1.id()).setInput(EsGameplayTags.INPUT_ATTACK)); // null: the Entry
        graph.addLink(new ComboLink(light1.id(), light2.id()).setInput(EsGameplayTags.INPUT_ATTACK).setWindow("next"));
        graph.addLink(new ComboLink(light2.id(), light3.id()).setInput(EsGameplayTags.INPUT_ATTACK).setWindow("next"));
        graph.addLink(new ComboLink(null, heavy.id()).setInput(EsGameplayTags.INPUT_ATTACK_HEAVY));
        for (ComboMove from : List.of(light1, light2, light3)) {
            graph.addLink(new ComboLink(from.id(), heavy.id())
                    .setInput(EsGameplayTags.INPUT_ATTACK_HEAVY)
                    .setWindow("next"));
        }
        return graph;
    }
}

// common setup, both sides
ComboGraphs.register(MyCombos.LIGHT, MyCombos.light());
```

<!-- check: compile the graph snippet against the ES API, and try it in game with montages mymod:swing, mymod:swing_back and mymod:heavy registered -->

The montages are named by their reference, as a move's **Montage** row holds it: a montage file of the library, or one registered with `Montages.register` (see [Montages Made in Java](../../animation/montages/playing.md#montages-made-in-java)).

### `ComboGraph`

| Call | Does |
| --- | --- |
| `new ComboGraph()` | An empty graph: no move, no way, the **Entry** at 0, 0 |
| `ComboMove addMove(ComboMove)`, `removeMove(UUID)` | A move, returned; taking one out takes every way to and from it |
| `ComboLink addLink(ComboLink)`, `removeLink(UUID)` | A way on, returned |
| `moveLink(UUID link, int index)` | Moves a way in the graph's order: the order the ways of one move, for one input, are tried in. The editor's **Order** row |
| `moves()`, `links()`, `linksFrom(UUID fromOrNull)` | Read-only lists, in the graph's order; `linksFrom(null)` is the **Entry**'s ways |
| `move(UUID)`, `moveNamed(String)`, `link(UUID)` | Lookups. `moveNamed` returns the first move with the name: keep names unique |
| `selfLink(UUID move)` | The hidden way a move with **Itself (Loop)** starts itself over by. Not in `links()`, not saved |
| `inputs()`, `pressInputs()` | Every input a way takes; those of **Press** ways only, which are what gameplay events can reach |
| `setEntryPosition(x, y)` | Where the **Entry** pill sits on the canvas |

### `ComboMove`

`new ComboMove()` makes a move named `Move` with a fresh id; every setter returns the move.

| Setter | Row | Default |
| --- | --- | --- |
| `setName(String)` | **Name** | `Move` |
| `setMontage(String)` | **Montage** | None |
| `setPlayRate(float)` | **Play Rate** (0 or less is taken as 1) | 1 |
| `setCancelPointName(String)` | **Cancel Point**: empty is **Earliest** | Empty |
| `setLatePress(ComboLatePress)` | **After Its Windows**: `NOTHING`, `ENTRY` (**Back to Entry**), `SELF` (**Itself (Loop)**) | `NOTHING` |
| `setFinisher(boolean)` | **Finisher** | Off |
| `setMixMode(MoveMixMode)` | **Root Motion Mix Mode**: `ADDITIVE_VELOCITY`, `OVERRIDE_VELOCITY`, `OVERRIDE_ALL`, `OVERRIDE_EXCEPT_VERTICAL_VELOCITY` | `OVERRIDE_ALL` |
| `setTurn(RootMotionTurn)` | **Turn During Root Motion**: `MOVER_SETTING`, `LOCKED`, `ALLOWED` | `MOVER_SETTING` |
| `setCost(EffectEntry)` | **Cost**, with its parameters: `EffectEntry.of(StandardEffects.STAMINA_COST).with(EsGameplayTags.DATA_COST, 4f)`. No way leads to the move while the body could not pay it; paid as the move starts, after its cooldown | None: free |
| `setCooldownSeconds(float)`, `setCooldownTags(GameplayTagContainer)` | **Cooldown Seconds**, **Cooldown Tags** | 0, none |
| `setCooldownEffect(String)` | **Custom Cooldown Effect** | None: the built-in `es:cooldown` when seconds or tags are set |
| `setStartEffects(List<EffectEntry>)` | **Start Effects**, each with its parameters | None |
| `setCancelAbilitiesWithTag(...)`, `setOwnedTags(...)`, `setCommittedTags(...)` | **Cancel Abilities with Tag**, **Owned Tags**, **Committed Tags** | None |
| `setPosition(x, y)` | Its box on the canvas | 0, 0 |

What each row does is on [Cooldowns, Costs and Tags](../combos/cooldowns-costs-and-tags.md) and [The Combo Graph Editor](../combos/combo-editor.md).

### `ComboLink`

`new ComboLink(UUID from, UUID to)`: `from` null for an **Entry** way. Every setter returns the way.

| Setter | Row | Default |
| --- | --- | --- |
| `setInput(GameplayTag)` | **Input** | None: never taken |
| `setTiming(ComboTiming)` | **Timing**: `PRESS`, `RELEASE`, `HOLD` (**Held**). An **Entry** way takes no `HOLD` | `PRESS` |
| `setMinHeldSeconds(float)` | **Min Held**, for `RELEASE` | 0 |
| `setWindow(String)` | **Window**: a **Combo Window** name on the `from` move's montage; empty is **Whole Move** | Empty |
| `setImmediate(boolean)` | **Immediate** | Off |
| `setRequirements(GameplayTagRequirements)` | **Required Tags**, **Blocked Tags**: `new GameplayTagRequirements(require, ignore, query)` | None |

The third argument of `GameplayTagRequirements` is a tag query: the way's **Tag Query** row. The tags all three read are the attacker's own.

### The Registry

| Call on `ComboGraphs` | Does |
| --- | --- |
| `register(String id, ComboGraph)`, `register(ResourceLocation id, ComboGraph)` | Registers it. A second registration of the id keeps the first |
| `get(String ref)`, `ids()`, `unregister(String id)` | Lookups and removal |

| Rule | |
| --- | --- |
| Both sides | Register in common setup: the player's game judges presses with the same graph the server does |
| Do not change it | A registered graph is shared by every body and every thread that runs it. Build it fully, then register it |
| In the editor | Listed in the **registered** folder of the **Combo Graph** page, read-only, and offered by an ability's **Combo Graph** row like a file |

## The Montages a Combo Reads

A combo reads its moves' timing from the montage's own notify track. For a montage built in Java, put the notifies in its notifies array:

```java
NotifyEvent[] swingNotifies = {
        NotifyEvent.state(1, 0.05f, 0.25f, 0, ComboWindowNotify.named("next")),            // 0.05 s to 0.3 s
        NotifyEvent.instant(2, 0.15f, 1, new MontageNotify("Hit")),                        // onComboMoveNotify hears it
        NotifyEvent.instant(3, 0.2f, 1, new ComboCancelPointNotify()),                     // the cancel point
        NotifyEvent.state(4, 0.2f, 0.1f, 2, new InterruptWindowNotify(List.of("ability.dodge"))), // the recovery
};
```

<!-- check: compile the notify array and pass it as the last argument of the Montage constructor of Montages Made in Java -->

| Call | Is |
| --- | --- |
| `NotifyEvent.state(int id, float time, float duration, int track, StateNotify<?>)`, `NotifyEvent.instant(int id, float time, int track, InstantNotify)` | A window or a point on the montage's track: an id of its own, seconds, the notify track's index |
| `ComboWindowNotify.named(String)` | A **Combo Window** with that **Window Name** |
| `new ComboCancelPointNotify()`, `ComboCancelPointNotify.named(String)` | A **Combo Cancel Point**, unnamed or with the **Name** a move's `setCancelPointName` picks |
| `new InterruptWindowNotify(List<String> abilityTags)` | An **Interruptible Window** with its **Interruptible By** |
| `new MontageNotify(String name)` | A **Montage Notify**: what `onComboMoveNotify` hears |

The four notify classes are in `runtime.notify`, `NotifyEvent` in `core.notify`. A window on a clip inside the montage is not read by the combo: the montage's own notifies only.

## An Ability That Runs It

Any ability whose settings name a graph runs it: `AbilitySettings.withComboGraph(String ref)`, the **Combo Graph** row. The ability's own body (its graph, or its Java class) runs first, then the combo starts.

```java
public final class LightCombo implements GameplayAbility {
    public static final String ID = "mymod:light_combo";

    @Override
    public void onActivate(AbilityActivation run) {
        // runs before the first move; the combo starts once this returns, and pays the settings'
        // cost and cooldown, once per string, as its first move starts.
        // Play no montage here, and do not end the run, or no move plays
    }

    @Override
    public void onComboMoveNotify(AbilityActivation run, String move, String notify) {
        if (!"Hit".equals(notify)) {
            return;
        }
        float damage = "Heavy".equals(move) ? 12f : 6f;
        EffectSpec spec = run.makeOutgoingGameplayEffectSpec(
                        GameplayEffects.def(StandardEffects.DAMAGE), run.level(), run.makeEffectContext())
                .setByCaller(EsGameplayTags.DATA_DAMAGE, damage);
        // find who the blow reaches (an ES trace's HitResult), then:
        // run.system().applySpecToTargets(TargetDataHandle.fromHitResult(hit), spec, null);
    }
}

// common setup, both sides
GameplayAbilities.register(LightCombo.ID,
        AbilitySettings.of(GameplayTagContainer.of(EsGameplayTags.ABILITY_ATTACK), null, null, null, null, "", "")
                .withCost(EffectEntry.of(StandardEffects.STAMINA_COST).with(EsGameplayTags.DATA_COST, 4f))
                .withComboGraph(MyCombos.LIGHT),
        LightCombo::new);
AbilitySets.register("mymod:fighter", new AbilitySetDef("mymod:fighter",
        List.of(new AbilitySetDef.Entry(LightCombo.ID,
                EsGameplayTags.INPUT_ATTACK, EsGameplayTags.INPUT_ATTACK_HEAVY)), // every input the graph takes
        List.of()));
```

<!-- check: compile LightCombo and its registration, grant mymod:fighter, and try the light string and the heavy key in game -->

The trace that finds who is hit, and applying to a vanilla mob, are on [Abilities and Cues in Java](./abilities.md#the-run). A graph ability needs no Java at all: `AbilitySettings…withComboGraph(ref)` on a registered Java ability, or the **Combo Graph** row on an ability asset, does the same.

| Rule | |
| --- | --- |
| `onActivate` | Runs first, on each side that runs the ability. Ending the run in it means no move plays |
| The grant's input tags | Must list every input the graph's ways take: a combo hears presses only of the tags its grant answers to |
| The settings' gates | Cost, cooldown, **Activation Required Tags** and the rest are asked at the first press only |
| The settings' cost and cooldown | Paid once for the whole string: the combo commits the ability itself as its first move starts. A commit that cannot go through ends it before any move plays. An `onActivate` that calls `commitAbility()` itself is not charged twice |
| Each move's **Cost** and cooldown | Asked before a way to the move is taken, by a press or by `tryActivateComboAt`; paid as the move starts |
| `withBufferSeconds(float)` | **Buffer When Outside a Window**, for the abilities that cut a combo, see [Cancels and Buffering](../combos/cancels-and-buffering.md) |

### The Hooks

`GameplayAbility` methods, all with empty defaults; a graph ability's four **Event On Combo Move …** entries are the same calls.

| Method | Called |
| --- | --- |
| `onComboMoveStarting(AbilityActivation run, String move, String from)` | A move is about to start: the last one has ended, its montage is not playing yet. `from` is the move before, empty for the first. The only place `run.setComboMoveTurn(RootMotionTurn)` is heard. Runs outside the move's prediction key |
| `onComboMoveStarted(run, move, from)` | The move has started: montage, tags, cooldown, cost and start effects are on |
| `onComboMoveNotify(run, move, notify)` | A **Montage Notify** of the playing move fired, on each side that plays it |
| `onComboMoveEnded(run, move, boolean interrupted)` | It ended: the next move took over or it played out (`false`), or the ability ended or was cancelled under it (`true`) |

An exception from a hook is logged once and passed over.

| Call on `AbilityActivation` | Does |
| --- | --- |
| `boolean setComboMoveTurn(RootMotionTurn)` | For the move starting, overrides its **Turn During Root Motion** for this one play: `LOCKED` once an aim found its target. False outside `onComboMoveStarting` |
| `ComboRun combo()` | The run's combo, or null: no graph, or not begun |

## Driving and Reading a Combo

| Call on `AbilitySystemComponent` | Does | Side |
| --- | --- | --- |
| `boolean tryActivateComboAt(GameplayTagContainer abilityTags, String move)` | **Try Activate Combo At**: starts the combo of the first grant carrying all of `abilityTags` whose graph has `move`, at that move; or makes its running combo go to it now. Refused for a move cooling down or one the body cannot pay for. Null or empty tags: any combo of the body | Where the ability may be started by a trigger: the server for a mob, the player's game for a player's predicted combo. Never jumps a player's predicted combo |
| `String getComboMove(GameplayTagContainer abilityTags)` | **Get Combo Move**: the playing move's name, or empty | Either |
| `ComboRun goingCombo(AbilitySpec spec)` | The running combo of a grant, or null | Either |
| `pressInputTag(GameplayTag)`, `releaseInputTag(GameplayTag)` | What a key does: starts a combo from the **Entry**, or goes to the running one; a release carries how long it was held | The side that judges presses |
| `boolean isInputTagHeld(GameplayTag)`, `List<GameplayTag> heldInputTags()` | What is down now, as **Held** ways see it | |
| `int handleGameplayEvent(GameplayEventData)` | An event whose tag a **Press** way takes (or a tag under it) presses the combo | Where the ability runs |

```java
// server: a boss's brain opens with the heavy blow when no string is going
AbilitySystemComponent system = AbilitySystems.of(boss);
GameplayTagContainer attacks = GameplayTagContainer.of(EsGameplayTags.ABILITY_ATTACK);
if (system != null && system.getComboMove(attacks).isEmpty()) {
    system.tryActivateComboAt(attacks, "Heavy");
}
```

### `ComboRun`

The running combo is an ability task (named `Combo`), as `run.combo()` or `goingCombo(spec)` hands it back.

| Method | Is |
| --- | --- |
| `isGoing()` | Still running: a move playing, the ability not ended |
| `move()`, `pendingMove()` | The `ComboMove` playing; the one a press is queued for at the cancel point, or null |
| `position()` | The playing move's montage playhead, seconds |
| `play()`, `graph()` | The playing `MontageInstance`; the graph |
| `boolean press(ComboPress)` | Judges an input as a press would: true when it went on, or is queued. Only on the side that judges presses: false on the server for a player's combo |
| `boolean goTo(String move)` | Goes to the named move now. False for a move cooling down or one the body cannot pay for, or a player's predicted combo |
| `clientPressesHeld()` | On the server: how many of the player's presses it holds, not yet judged |

| Constant | Value |
| --- | --- |
| `ComboRun.CLIENT_PRESS_PATIENCE_SECONDS` | 1: how long the server holds a press made ahead of its own playhead |
| `ComboRun.MAX_CLIENT_PRESSES_HELD` | 8 |
| `AbilitySystemSettings.interruptWindowSlackSeconds` | 0.25: the server's allowance for a player's lead, for combos and **Interruptible Window**s alike. A static you may change, on the server |

### Asking the Rules Yourself

The rules are a pure function, usable by tools and tests:

| Call | Is |
| --- | --- |
| `ComboRules.decide(graph, currentMoveOrNull, position, windows, input, takeable, slack)` | A `Decision(kind, link)`: `NONE`, `NOW`, `AT_CANCEL`, along which way. `takeable` is a `Predicate<ComboLink>` (tags, cooldown and cost); `slack` 0 |
| `ComboWindows.of(Montage)` | What a montage says: `windows()` (name, start, end), `cancelPoint(name)` (its end when it marks none), `cancelPointNames()`, `isOpen(name, position, slack)` |
| `ComboPress.inputPressed(tag)`, `release(tag, heldSeconds)`, `held(tag)` | A key's input: matched exactly |
| `ComboPress.press(tag)` | A gameplay event's press: matched by the tag or one above it |

There is no NeoForge event for combo moves: listen through the hooks above, or `onAbilityActivated` / `onAbilityEnded` for the whole string (see [Hearing Abilities](./abilities.md#hearing-abilities)).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The ability starts and nothing plays | `onActivate` ended the run, or the graph is not registered on that side (the log says the library does not have it) |
| A move does not play, and the log says the montage could not be played | Its montage reference names nothing registered or in the library |
| A way is never taken | Its window name is not on the `from` move's montage, or the window is on a clip; or the grant does not answer to its input |
| Changing a registered graph does strange things | It is shared: build a new one instead, at load |
| `tryActivateComboAt` returns false on the server for a player | A player's predicted combo starts where the player is, and never jumps |
| `press` returns false on the server for a player's combo | The server never judges a player's presses: they come from the player's game |
