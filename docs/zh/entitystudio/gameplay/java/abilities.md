# Java 中的技能与提示

技能可以是一个 Java 类，而不是一张图表，门槛、预测和节点能做的事都一样：技能图表的每个节点，都只是对 Java 技能拿到的那个对象的一次薄调用。这一页给出模组要用到的每个调用：写技能、连同设置一起注册它、授予它、开始它、给它发事件、从它运行任务、结束和取消技能、监听它们做了什么、播放提示，以及每个调用在哪一端运行。

技能和提示是什么，见[技能](../abilities/index.md)和[Gameplay 提示](../cues.md)；Java 中的标签、属性和效果见[Java 中的标签、属性与效果](./effects.md)。下面的包都在 `com.lowdragmc.entitystudio` 之下；技能类在 `runtime.ability` 里，它们的设置在 `core.ability` 里。

## 哪一端运行什么

技能在哪里运行，由它的 **Net Execution Policy**（网络执行策略）决定，而不是由开始它的那次调用在哪里发出决定。

| `NetExecutionPolicy` | `onActivate` 运行在 |
| --- | --- |
| `LOCAL_PREDICTED`（默认） | 先在操控它的玩家的客户端上立刻运行，再在服务端用同一个预测键运行。服务端拒绝的话，客户端的运行被撤销。对没人操控的身体，只在服务端运行：服务端就是本地那一端 |
| `LOCAL_ONLY` | 只在操控的那一端；服务端从不知道 |
| `SERVER_INITIATED` | 服务端，然后它通知操控的客户端也运行 |
| `SERVER_ONLY` | 只在服务端 |

```mermaid
flowchart LR
    P["按下输入"] --> C["客户端运行"]
    C --> R["请求"]
    R --> S["服务端运行"]
    S --> A["确认"]
    S --> X["拒绝：撤销客户端的运行"]
```

所以对玩家的预测技能，同一个 `onActivate` 会运行两次：一次在玩家的客户端，一次在服务端。每一份运行能做什么：

| 调用 | 服务端的运行 | 预测中的客户端的运行 |
| --- | --- | --- |
| `run.commitAbility()` | 付消耗，开始冷却 | 两者都预测；服务端拒绝的话收回 |
| 对它自己身体的效果 | 应用 | `onActivate` 运行期间预测；之后才运行的代码（比如定时器）已经出了预测范围，什么都加不上 |
| 对另一个有技能系统的身体的效果 | 应用 | 预测，同上 |
| 对没有技能系统的身体（原版生物）的效果 | 应用 | 什么也没有 |
| 授予、收回技能，移除效果 | 执行 | 被拒绝 |
| 提示 | 发给每个客户端 | 立刻播放；服务端在同一个键下的那份不会再播一次 |
| 蒙太奇任务 | 播放 | 立刻播放，用同一个键 |
| `run.timers()` | 自己的时钟 | 自己的时钟，开始得更早 |

`run.hasAuthority()` 在服务端的运行上为 true；`run.isLocallyControlled()` 在操控这个身体的那一份上为 true；`run.isPredictingClient()` 在客户端运行预测技能或服务端发起的技能时为 true。只能由一端做的事，按它们分支。技能里玩家自己的位移是一个预测的蒙太奇，见[抢在服务端之前播放](../../animation/montages/multiplayer.md#抢在服务端之前播放)。

## 用 Java 写一个技能

按键一秒后生效的治疗：4 点生命，五秒冷却，带 `ability.skill`，这样眩晕或沉默能挡住它。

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

用 **Input Tags**（输入标签）`input.skill` 授予它（内置的 **Input Action**（输入动作）`es_skill` 带着这个标签；照[输入动作](../../movement/input/input-actions.md)给它绑一个键），然后按下：一秒后生命加 4，五秒内再按什么也不做。`/es ability grant @s mend` 不带输入地授予它；`/es ability activate @s mend` 开始它。
<!-- check: verify in game: Mend heals 4 every time it is pressed, on a player in a dedicated-server world -->

::: warning 在服务端的运行里结束等待中的技能
客户端的运行结束时，会把服务端的也结束掉（**Server Respects Remote Ability Cancellation**（服务端遵从远程技能取消），默认开），而它的定时器又先开始。如果两份运行都在定时器里调用 `end`，客户端的结束可能在服务端自己的定时器触发之前就到达服务端，服务端的运行就会没治疗就结束了。让服务端的运行去做必须生效的事，然后结束：结束会发给客户端的运行。
:::

开始时只检查了冷却和消耗；付它们的是 `commitAbility()`，所以走到 `onActivate` 并不会付任何东西。从 `onActivate` 返回也不会结束技能：从不调用 `end` 的运行会一直在运行，一直挡着它挡的东西。

### 钩子

`GameplayAbility` 只有一个必须写的方法：`onActivate`。其他每个方法都有默认实现，做的就是图表技能做的事。

| 方法 | 什么时候调用 |
| --- | --- |
| `void onActivate(AbilityActivation run)` | 技能开始，在运行它的每一份上 |
| `void onEnd(AbilityActivation run, boolean cancelled)` | 它结束了，不管怎么结束，只要它开始过。`cancelled`：是被打断或取消的，而不是正常结束；运行中被收回算作正常结束 |
| `void onCommitExecute(AbilityActivation run)` | 一次完整的 `commitAbility()` 成功了 |
| `boolean canActivateAbility(AbilityActivation source, GameplayTagContainer relevantTags)` | 最后，在每个内置门槛都通过之后。false 拒绝开始；把原因放进 `relevantTags` |
| `boolean shouldRespondToEvent(AbilityActivation run, GameplayEventData payload)` | 在事件或标签触发器开始它之前，所有问题里第一个问 |
| `boolean doesAbilitySatisfyTagRequirements(source, sourceTags, targetTags, relevantTags)` | 标签门槛。调用 `GameplayAbility.super.doesAbilitySatisfyTagRequirements(...)`，再加上你自己的 |
| `checkCost`、`applyCost`、`checkCooldown`、`applyCooldown`、`getCooldownTags`、`getCostGameplayEffect`、`getCooldownGameplayEffect` | 消耗和冷却，默认都是内置的做法。要用别的方式付消耗或冷却就重写 |
| `void editSpecValues(AbilityActivation run, EffectSpec spec)` | 技能做出的每个效果规格，包括它的消耗和冷却：在这里填参数 |
| `applyAbilityTagsToGameplayEffectSpec(run, spec, grant)` | 规格从技能带上什么：它的资产标签、授予的标签和数值 |
| `onGiveAbility(instance)`、`onRemoveAbility(instance)`、`onAvatarSet(instance)` | 它被授予给一个身体（在服务端和拥有者的客户端上）、被收回、被设定了身体 |
| `onInputPressed(run)`、`onInputReleased(run)` | 它运行期间，它的授予响应的那个输入。在拥有者的客户端上；只有开了 **Replicate Input Directly**（直接复制输入）才也在服务端 |
| `onWaitingForConfirmInputBegin(run)`、`onWaitingForConfirmInputEnd(run)` | 一个任务开始或停止等待确认或取消 |
| `onComboMoveStarting`、`onComboMoveStarted`、`onComboMoveNotify`、`onComboMoveEnded` | 它的连招图的招式，见[Java 中的连招](./combos.md) |
| `boolean onCustomScriptEvent(run, String name, Map<String, Object> args)` | 按名字在这份运行上调用的自定义脚本事件。Java 技能自己设的定时器或监听器会直接回调，不需要它 |

在一次施放存在之前问的问题（`canActivateAbility`、`shouldRespondToEvent`、消耗和冷却检查）拿到的是代表这份授予来回答的那个实例：只回答，不要做事。钩子抛出的异常会拒绝这次开始，或者在日志里记一次后跳过，永远不会让身体停下来。

### 运行

`AbilityActivation` 就是一次运行：和图表里的 **Commit Ability**（提交技能）或 **End Ability**（结束技能）作用的是同一个对象。

| 方法 | 做什么 |
| --- | --- |
| `system()`、`spec()`、`level()`、`event()` | 身体的技能系统；授予（`spec().handle()`、`spec().def()`）；授予的等级；开始它的事件，或者 null |
| `boolean commitAbility()` | 付消耗并开始冷却，付之前再检查一次。false：什么都没付，结束技能 |
| `commitAbilityCost(boolean broadcast)`、`commitAbilityCooldown(boolean broadcast, boolean force)` | 提交的其中一半 |
| `checkAbilityCost()`、`checkAbilityCooldown()` | 是否付得起；是否不在冷却中。`/es ability ignorecosts` 或 `ignorecooldowns` 开着时两者都为 true |
| `getCooldownTimeRemaining()`、`getCooldownDuration()`、`getCooldownTags()` | 它的冷却。拥有者的客户端读到的是预测的那个 |
| `boolean end(boolean cancelled)` | 结束它，并通知另一端。已经结束过时返回 false |
| `end(boolean cancelled, boolean replicate)` | 同上；`false` 不通知任何人（**End Ability Locally**（本地结束技能）） |
| `boolean cancel(boolean replicate)` | 以取消的方式结束它，除非它不允许被取消 |
| `setCanBeCanceled(boolean)`、`setShouldBlockOtherAbilities(boolean)` | 取消能不能到达它；它的 **Block Abilities With Tag**（阻止带标签的技能）是否还在阻止（收招窗口放别的技能进来） |
| `isActive()`、`hasEnded()`、`wasCancelled()` | 是否有运行在进行；是否已经结束（结束过程中也为 true）；是怎么结束的 |
| `hasAuthority()`、`isLocallyControlled()`、`isPredictingClient()` | 这是哪一份，见上文 |
| `applyGameplayEffectToOwner(EffectDef, int level, int stacks)` | 对它的身体应用一个效果，来源是它；带第四个参数时，那是一个 `Consumer<EffectSpec>`，先填好规格。返回句柄，瞬时效果为 0，没应用上为 -1 |
| `makeOutgoingGameplayEffectSpec(EffectDef, int level, EffectContext)`、`makeEffectContext()` | 从技能做出的规格，会经过它的 `editSpecValues`；一个写明技能和它等级的上下文 |
| `timers()`、`timerOwner()` | 身体的定时器，以及设定时器时用的拥有者：这份运行结束时，它的定时器会被清掉。身体还没在对象树上时，`timers()` 为 null |
| `boolean beginTask(ScriptTask)`、`activeTasks()` | 把一个任务作为这份运行的任务运行，见[任务](#任务) |
| `onGameplayAbilityEnded`、`onGameplayAbilityCancelled` | 运行上的委托，给想知道它结束了的人用 |

对其他身体的效果，用这份运行的规格经由身体的技能系统应用，这样技能的上下文和预测都会一起带上：

```java
EffectSpec spec = run.makeOutgoingGameplayEffectSpec(damage, run.level(), run.makeEffectContext())
        .setByCaller(EsGameplayTags.DATA_DAMAGE, 6f);
run.system().applySpecToTargets(TargetDataHandle.fromHitResult(hit), spec, null); // hit: ES's own HitResult
```

`hit` 是一个 `runtime.collision.HitResult`，也就是 ES 的追踪给出的东西（**Line Trace By Channel**（按通道线条追踪）节点的 **Blocking Hit**（阻挡命中）），不是 Minecraft 的。这样在服务端能打到原版生物，在有技能系统的身体上会做预测。这些调用见[Java 中的标签、属性与效果](./effects.md#应用效果)。

## 设置

技能的 **Details**（细节）里写的东西，Java 技能在注册时说。`AbilitySettings` 是一个 record；每个 `with` 都返回一个新的。

| 调用 | 行 |
| --- | --- |
| `AbilitySettings.of(assetTags, activationRequirements, activationOwnedTags, cancelAbilitiesWithTag, blockAbilitiesWithTag, String costEffect, String cooldownEffect)` | **Asset Tags**（资产标签）；**Activation Required Tags**（激活所需标签）/ **Activation Blocked Tags**（激活阻止标签）合成一个 `GameplayTagRequirements`；**Activation Owned Tags**（激活时拥有的标签）；**Cancel Abilities With Tag**（取消带标签的技能）；**Block Abilities With Tag**；**Cost**（消耗）；**Custom Cooldown Effect**（自定义冷却效果）。不要的填 null 或 `""` |
| `AbilitySettings.triggeredBy(AbilityTrigger...)` | 只有 **Ability Triggers**（技能触发器） |
| `AbilitySettings.NONE` | 完全没有门槛 |
| `.withCooldown(GameplayTagContainer tags, float seconds)` | **Cooldown Tags**（冷却标签）和 **Cooldown Seconds**（冷却秒数）：没有指定冷却效果时，由内置的 `es:cooldown` 带着它们。只有秒数没有标签，什么都挡不住 |
| `.withCost(EffectEntry)`、`.withAdditionalCosts(List<EffectEntry>)` | **Cost** 和它的 **Parameters**（参数）；**Additional Costs**（额外消耗） |
| `.withTriggers(List<AbilityTrigger>)` | **Ability Triggers** |
| `.withSourceRequirements(GameplayTagRequirements)`、`.withTargetRequirements(...)` | **Source Required / Blocked Tags**（来源所需 / 阻止标签）、**Target Required / Blocked Tags**（目标所需 / 阻止标签）：只用于由事件开始的情况 |
| `.withBufferSeconds(float)`、`.withComboGraph(String)` | **Buffer When Outside a Window**（窗口外被挡住时缓冲）、**Combo Graph**（连招图）：见[取消与缓冲](../combos/cancels-and-buffering.md)和[Java 中的连招](./combos.md) |
| `.withNet(AbilityNetSettings)` | **Advanced**（高级）组 |

```java
AbilitySettings settings = AbilitySettings.of(
                GameplayTagContainer.of(EsGameplayTags.ABILITY_SKILL),
                new GameplayTagRequirements(GameplayTagContainer.EMPTY,
                        GameplayTagContainer.of(MyGameplay.BLEEDING), null), // not while bleeding
                null, null, null, "", "")
        .withCost(EffectEntry.of(StandardEffects.STAMINA_COST).with(EsGameplayTags.DATA_COST, 4f))
        .withCooldown(GameplayTagContainer.of(Mend.COOLING), 5f);
```

| `AbilityTrigger` | **Trigger Source**（触发来源） |
| --- | --- |
| `AbilityTrigger.onEvent(String tag)` | **Gameplay Event**（Gameplay 事件）：带这个标签的事件到达了身体；子标签也算 |
| `AbilityTrigger.onTagAdded(String tag)` | **Owned Tag Added**（获得标签时）：身体获得了这个标签；开始一次 |
| `AbilityTrigger.whileTagPresent(String tag)` | **Owned Tag Present**（拥有标签期间）：身体获得它时开始，失去它时取消 |

| `AbilityNetSettings` | 行 | 默认 |
| --- | --- | --- |
| `AbilityNetSettings.DEFAULT` | 下面全部五个 | |
| `.withExecutionPolicy(NetExecutionPolicy)` | **Net Execution Policy** | `LOCAL_PREDICTED` |
| `.withInstancingPolicy(InstancingPolicy)` | **Instancing Policy**（实例化策略）：`INSTANCED_PER_EXECUTION`、`INSTANCED_PER_ACTOR` | 按执行实例化 |
| `.withRetriggerInstancedAbility(boolean)` | **Retrigger Instanced Ability**（重新触发实例化技能） | 关 |
| `.withReplicateInputDirectly(boolean)` | **Replicate Input Directly** | 关 |
| `new AbilityNetSettings(executionPolicy, securityPolicy, serverRespectsRemoteAbilityCancellation, retriggerInstancedAbility, replicateInputDirectly, instancingPolicy)` | 每一行，包括没有 `with` 的那两行：**Net Security Policy**（网络安全策略），取值 `CLIENT_OR_SERVER`、`SERVER_ONLY_EXECUTION`、`SERVER_ONLY_TERMINATION`、`SERVER_ONLY`；以及 **Server Respects Remote Ability Cancellation** | 客户端或服务端；开 |

::: warning 触发器在策略运行的那一端触发
玩家身体上的 `LOCAL_PREDICTED` 技能，只会在那个玩家的客户端上被触发器开始。只在服务端发送的事件（ES 的 `event.death`、你的服务端代码发的事件）永远开始不了它。要响应服务端事件的技能，设成 `SERVER_INITIATED` 或 `SERVER_ONLY`。
:::

## 注册

```java
AbilityDef def = GameplayAbilities.register(Mend.ID, settings, Mend::new);
```

| 调用 | 做什么 |
| --- | --- |
| `AbilityDef register(String id, AbilitySettings settings, Supplier<GameplayAbility> factory)` | 注册它。同一个 id 第二次注册会替换第一次的 |
| `register(String id, Supplier<GameplayAbility> factory)` | 用 `AbilitySettings.NONE` |
| `def(String id)`、`has(String id)`、`all()` | 拿来授予的定义；是否已注册；所有 id |

工厂按 **Instancing Policy** 说的方式调用：按执行实例化时，每次激活调用一次（字段属于那一次施放，几次施放可以同时运行），另外每份授予再调用一次，做出回答授予时那些问题的对象；按 Actor 实例化时，每份授予调用一次（字段在多次激活之间保留，一次只有一份运行）。没有字段的技能，工厂每次返回同一个对象也没问题。

在 common setup 里注册，两端都要：客户端也会运行这个技能。注册的技能会列在 **Gameplay Ability**（Gameplay 技能）页的 **registered** 文件夹里，每个技能选择器里也都有它，所以作者可以像资产一样授予它；在那里不能复制它，因为它的逻辑是一个类。同名的文件不会取代它。

## 授予

| 方式 | 调用 | 哪一端 |
| --- | --- | --- |
| **Abilities**（技能）行 | 一行 **Grant**（授予），带 **Ability**（技能）、**Input ID**（输入 ID）、**Input Tags**；在代码搭建的预制体里，在它加载前调用 `setAbilityEntries(List<AbilitySetDef.Entry>)` | 服务端在身体加载时以等级 1 授予，并通知拥有者的客户端 |
| **Ability Sets**（技能集）行 | 加载前调用 `setAbilitySetRefs(List<String>)` | 同上 |
| 运行时 | `int grantAbility(AbilityDef, int level[, int inputId])` 或 `grantAbility(AbilitySpec.Grant)` | 服务端。返回这份授予的句柄；在客户端上返回 0，并警告一次 |
| 运行时授予一个技能集 | `AbilitySetHandles giveAbilities(AbilitySetDef)`、`takeAbilitySet(AbilitySetHandles)` | 服务端：每一行都授予、每个效果都加上；收回时一起收回 |
| 收回一个 | `boolean revokeAbility(int handle)` | 服务端。正在进行的运行会结束（不算取消） |
| 效果 | **Grant Gameplay Abilities**（授予 Gameplay 技能）：`EffectComponents.GrantAbilities` | 服务端 |

```java
// server: a relic grants Mend, answering the skill key, while it is held
AbilitySystemComponent system = AbilitySystems.of(player);
int mend = system.grantAbility(AbilitySpec.Grant.of(GameplayAbilities.def(Mend.ID))
        .withDynamicSpecSourceTags(GameplayTagContainer.of(EsGameplayTags.INPUT_SKILL)));
// ...and as it is put away
system.revokeAbility(mend);
```

| `AbilitySpec.Grant` | 设置 |
| --- | --- |
| `Grant.of(AbilityDef)` | 等级 1，没有输入 |
| `.withLevel(int)`、`.withInputId(int)` | 它的等级；一个 **Input ID**（-1 表示没有） |
| `.withDynamicSpecSourceTags(GameplayTagContainer)` | 它的 **Input Tags**：按下就开始它的那些标签。它们也会加到它做出的每个规格上 |
| `.withSetByCallerTagMagnitudes(Map<GameplayTag, Float>)` | 它做出的每个规格都带着的参数 |
| `.withSourceObject(Object)` | 它来自什么（比如一件武器）：它做出的每个效果都会写明。以弱引用持有 |
| `.withDynamicAbilityTriggers(List<AbilityTrigger>)` | 这份授予自己的触发器 |

同一个技能授予两次就是两份授予，所以收回武器给的那份，饰品给的那份还在。

### 技能集

```java
AbilitySets.register("mymod:kit", new AbilitySetDef("mymod:kit",
        List.of(new AbilitySetDef.Entry(Mend.ID, EsGameplayTags.INPUT_SKILL)),
        List.of(EffectEntry.of(StandardEffects.STAMINA_REGEN))));
```

| 调用 | 是 |
| --- | --- |
| `new AbilitySetDef(String id, List<Entry> abilities, List<EffectEntry> effects)` | 技能集：它的 **Abilities** 和 **Effects**（效果） |
| `new AbilitySetDef.Entry(String ability, GameplayTag... inputTags)`、`Entry(String ability, int inputId)` | 一行 **Grant** |
| `AbilitySets.register(String id, AbilitySetDef)`、`get(String)`、`ids()`、`unregister(String)` | 注册表。和这几页上的其他注册表不同，同一个 id 第二次注册会保留第一次的 |

注册的技能集会像文件一样出现在 **Ability Sets** 行的选项里。

## 开始

| `AbilitySystemComponent` 上的调用 | 开始什么 |
| --- | --- |
| `boolean tryActivateAbility(int handle[, boolean allowRemoteActivation])` | 按句柄开始一份授予。在哪里运行看它的策略：在服务端调用时，玩家身体上的预测技能会交给他的客户端。开始了或者发出去了时返回 true |
| `boolean tryActivateAbilityByClass(String ability, boolean allowRemoteActivation)` | 那个技能的第一份授予 |
| `boolean tryActivateAbilitiesByTag(GameplayTagContainer tags, boolean allowRemoteActivation)` | **Asset Tags** 包含全部这些标签的每一份授予 |
| `pressInputTag(GameplayTag)`、`releaseInputTag(GameplayTag)` | 和 **Input Tags** 行写着这个标签的 **Input Action** 做的一样：每份正好响应这个标签的授予都会开始，或者通知正在运行的那份。身体持有 `state.ability_input_blocked` 时什么也不做 |
| `int handleGameplayEvent(GameplayEventData)` | 由事件的标签触发的每个技能，然后是在等这个事件的东西；返回开始了几个 |
| `isAbilityActive(String ability)`、`abilities()`、`ability(int handle)`、`findAbilitySpecFromClass(AbilityDef)`、`findAbilitySpecFromInputID(int)` | 授予了什么、在运行什么 |

每次开始都按顺序问：组件是否启用，这一份能不能运行它，它的 **Net Security Policy** 是否允许，身体上是否关掉了开始技能，身体是否已死（这时只有 `ability.death` 技能能开始），冷却，消耗，标签，被挡住的输入，可被打断窗口，最后是技能自己的 `canActivateAbility`。完整的列表见[授予与激活](../abilities/granting-and-activation.md)。

## 事件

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

| `GameplayEventData` | 是 |
| --- | --- |
| `GameplayEventData.of(GameplayTag)` | 只有标签的事件 |
| `GameplayEventData.of(GameplayTag tag, Entity instigator, Entity target, float magnitude)` | 带上是谁引起的、发生在谁身上，以及一个数 |
| `new GameplayEventData(tag, instigator, target, magnitude, instigatorTags, targetTags, context, targetData, optionalObject, optionalObject2)` | 每个字段：两个标签集就是 **Source / Target Required Tags** 读的东西 |
| `withTag(GameplayTag)` | 同一个事件换一个标签 |

从 Java 发，事件就是你做出来的样子。**Send Gameplay Event**（发送 Gameplay 事件）节点会用发送者填上空着的发起者、用接收者填上空着的目标；`handleGameplayEvent` 不会。

有技能系统的身体死亡时，ES 给它发 `event.death`；如果凶手也有技能系统，不管它杀的是什么，都给凶手发 `event.kill`：死掉的原版僵尸什么也收不到，杀它的凶手照样收到 `event.kill`。两者都只在服务端。

## 结束与取消

| 调用 | 结束什么 |
| --- | --- |
| `run.end(boolean cancelled)`、`run.cancel(boolean replicate)` | 那份运行，从内部 |
| `endAbilityByClass(String ability)` | 那个技能正在运行的授予，正常结束 |
| `int cancelAbilitiesWithTags(GameplayTagContainer[, AbilityActivation except])` | **Asset Tags** 里有其中任意一个、并且允许取消的每个正在运行的技能 |
| `int cancelAbilityHandle(int handle)`、`cancelAbility(AbilityDef)` | 一份授予的每份运行；一个技能所有授予的每份运行 |
| `int cancelAbilities(withTags, withoutTags, AbilityActivation ignore)`、`cancelAllAbilities(AbilityActivation ignore)` | 所有匹配的；全部 |
| `blockAbilitiesWithTags(GameplayTagContainer)`、`unBlockAbilitiesWithTags(...)` | 不是结束：带这些标签的技能在解除阻止之前不能开始，按次数计。计数是这一份自己的：在玩家的身体上，要在服务端和他的客户端上都阻止 |
| `areAbilityTagsBlocked(GameplayTagContainer)` | 现在这样开始会不会被阻止 |

按标签取消别的技能、全部取消、从外部阻止，都只有 Java 能做：脚本只能结束或取消它自己的运行，或者按名字结束一个技能。

## 监听技能

```java
Runnable stop = system.onAbilityFailed(failed -> {
    if (failed.failureReason().hasTag(AbilitySystemSettings.ACTIVATE_FAIL_COOLDOWN)) {
        // tell the player it is not ready
    }
});
// later
stop.run();
```

| `AbilitySystemComponent` 上的监听器 | 通知什么 | 返回 |
| --- | --- | --- |
| `onAbilityActivated(Consumer<AbilityActivation>)` | 一份运行开始了，在运行它的每一份上，包括预测 | 一个移除它的 `Runnable` |
| `onAbilityCommitted(Consumer<AbilityActivation>)` | 一次提交 | 同上 |
| `onAbilityEnded(Consumer<AbilityActivation>)`、`onAbilityEndedWithData(Consumer<AbilityEndedData>)` | 一份运行结束了；第二个带 `wasCancelled` | 同上 |
| `onAbilityFailed(Consumer<AbilityFailed>)` | 一次开始被拒绝了，在拒绝它的那一份上：`AbilityFailed(spec, ability, failureReason)` | 同上 |
| `onAbilitySpecDirtied(Consumer<AbilitySpec>)` | 一份授予变了，在服务端 | 同上 |

`failureReason` 里有一个 `ability.activate_fail.*` 标签（常量在 `AbilitySystemSettings` 上），以及拒绝它的那些标签：

| 标签 | 拒绝的原因 |
| --- | --- |
| `ability.activate_fail.cooldown` | 冷却中 |
| `ability.activate_fail.cost` | 付不起消耗 |
| `ability.activate_fail.tags_blocked` | 被某个标签挡住：眩晕、别的技能的阻止 |
| `ability.activate_fail.tags_missing` | 缺少需要的标签 |
| `ability.activate_fail.networking` | 不该由这一份来开始 |
| `ability.activate_fail.is_dead` | 身体已经死了，而这不是死亡技能 |
| `ability.activate_fail.interrupt_window` | 它要打断的东西不在允许它的窗口里 |
| `ability.activate_fail.can_activate` | 它自己的 `canActivateAbility` 说不行 |

没有脚本事件能收到拒绝：这个监听器是唯一的办法。请求被服务端拒绝的客户端，只会收到它预测的那份运行结束了。

## 任务

任务是属于这份运行的一次等待：它随运行一起结束，后开始的先结束。`run.beginTask(task)` 开始一个任务并持有它；已经结束的运行会立刻取消它并返回 false。在开始任务之前就订阅它的委托：它可能立刻就有回应。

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

参数依次是 **Play Montage And Wait**（播放蒙太奇并等待）的引脚：**Task Instance Name**（任务实例名称）、**Montage To Play**（要播放的蒙太奇）、**Play Rate**（播放速率）、**Start Section**（起始分段）、**Stop When Ability Ends**（技能结束时停止）、**Start Time Seconds**（起始时间（秒））、**Allow Interrupt After Blend Out**（混出后仍允许打断）、**Object**（对象，指身体：用它自己的 **Animation Blueprint**（动画蓝图），没有就用它下面的第一个）、**Stop All Montages**（停止所有蒙太奇）、**Prediction Key**（预测键，0 表示这份运行自己的）、**Root Motion Mix Mode**（根运动混合模式）、**Turn During Root Motion**（根运动时转向，`MOVER_SETTING` 表示用移动组件自己的设置）。每个做什么见[播放蒙太奇](../../animation/montages/playing.md#play-montage-and-wait)和[技能任务](../abilities/tasks.md#蒙太奇)。两份都在这份运行的键下播放它，所以玩家立刻就能看到，服务端播的也是同一个。
<!-- check: compile and try the montage task snippet in game -->

其他任务节点都是 `runtime.ability.tasks` 里的类，各有一个和节点同名、参数就是节点引脚的静态工厂方法，每个出口有一个公开的委托。只是单纯等一会儿的话，`run.timers()` 更短，就像 Mend 里那样。

## Gameplay 提示

提示是只给人看、给人听的东西：在客户端播放，从不在服务端播放。模组可以按标签播放作者做的提示资产，也可以注册自己的。

### 注册一个

```java
public static final GameplayTag BLEED_CUE = GameplayTags.define("cue.mymod.bleed", "A drop of blood", "mymod");

// common setup, both sides
GameplayCueManager.register(BLEED_CUE, new GameplayCueNotifyDef(
        BLEED_CUE, GameplayCueNotifyDef.Style.BURST, true,
        new CueEffects(List.of(CueParticle.of("mymod:blood_drip", "", false)),  // a Photon FX
                List.of(CueSound.of("minecraft:entity.player.hurt_sweet_berry_bush"))),
        null, null, null, null));
```

| 调用 | 是 |
| --- | --- |
| `GameplayCueManager.register(GameplayTag, GameplayCueNotify)`、`unregister(GameplayTag)` | 播放这个标签，以及它下面那些没有自己通知的子标签的东西。注册的通知优先于同标签的 **Gameplay Cues**（Gameplay 提示）资产 |
| `GameplayCueNotifyDef.burst(GameplayTag, List<CueParticle>)`、`looping(GameplayTag, List<CueParticle>)` | 资产的两种 **Style**（类型），只有特效 |
| `new GameplayCueNotifyDef(tag, style, isOverride, burst, application, looping, recurring, removal)` | 每一行：**Is Override**（覆盖父级）和五个组（一次性用 **Burst Effects**（一次性表现）；持续用另外四个），每个组都是一个 `CueEffects` |
| `new CueEffects(List<CueParticle>, List<CueSound>)`、`CueEffects.of(List<CueParticle>)` | 一个组的 **Particles**（粒子）和 **Sounds**（声音） |
| `CueParticle.of(String fx, String bone, boolean attached)` | 一行特效；完整的构造函数还有 **Offset**（偏移）、**Rotation**（旋转）、**Scale**（缩放）、**Chance To Play**（播放概率）、**Locally Controlled Source**（本地控制判定对象）/ **Policy**（本地控制策略） |
| `CueSound.of(String sound)` | 在身体处播放的一行声音；完整的构造函数有其余各项 |

在哪里播放：效果上下文里有阻挡命中时，在命中的那个点；没有的话在参数给的位置；再没有就在身体上，在骨骼处或脚下。

通知也可以是代码。`GameplayCueNotify.handle(ESObject target, GameplayCueEvent event, GameplayCueParameters parameters)` 播放每个事件，什么都不保留；`instantiate(ESObject target)` 返回一个 `Instance`，在提示生效期间每个身体保留一个，用于一直运行到被移除的东西：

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

`GameplayCueEvent` 有 `ON_ACTIVE`、`WHILE_ACTIVE`（之后才到的玩家也会收到）、`EXECUTED` 和 `REMOVED`。

### 播放一个

| 方式 | 调用 | 哪一端 |
| --- | --- | --- |
| 随效果 | `EffectDef.Builder.cue(EffectCue.of(GameplayTagContainer.of(BLEED_CUE)))` | 每个周期 tick 或每次瞬时应用都是 **Executed**；持续效果是 **On Active** … **Removed**。只在有技能系统的身体上 |
| 一次 | `system.executeGameplayCue(GameplayTag, GameplayCueParameters)` 或 `(GameplayTag, EffectContext)` | 服务端发给每个客户端；客户端只在技能的运行里、作为预测播放它 |
| 持续 | `system.addGameplayCue(tag, parameters)`、`removeGameplayCue(tag)` | 同上，直到被移除。之后才到的客户端也能看到 |
| 只在这一份上 | `GameplayCueManager.executeNonReplicated(ESObject target, GameplayTag, GameplayCueParameters)` | 蒙太奇的提示通知在每一份播放它的副本上做的就是这个 |

| `GameplayCueParameters` | 是 |
| --- | --- |
| `GameplayCueParameters.of(EffectContext)` | 带上是谁做的，没有位置 |
| `GameplayCueParameters.of(HitResult)` | 在命中处，朝向从被打中的东西表面向外：ES 的 `runtime.collision.HitResult` |
| `GameplayCueParameters.NONE` | 什么都没给：在身体上 |

::: warning 原版生物不播放提示
对没有技能系统的身体应用的效果，不会播放它的任何提示，提示也不能对准这样的身体。命中火花要从攻击者那边、在命中处播放：

```java
attacker.executeGameplayCue(EsGameplayTags.CUE_HIT, GameplayCueParameters.of(hit)); // server: every client sees it at the hit
```
:::

ES 给提示标签起了名字（`cue.hit`、`cue.hit.blocked`、`cue.hit.parried`），但自己不在它们下面播放任何东西，也不自带提示资产：只有当某个资产或注册的通知响应一个标签时，它才会播放。

## 坑

| 现象 | 原因 |
| --- | --- |
| 技能运行一次就再也不运行了 | 它从没调用 `end`：`onActivate` 返回时，运行并没有结束 |
| 消耗或冷却从来没付 | 没调用 `commitAbility()` |
| 等待之后的效果在玩家屏幕上没反应，直到服务端的到达 | 已经出了预测范围：只有服务端的运行会加上它。这是正常的；只有 `onActivate` 里做的事才会被预测 |
| 延迟的效果有时从来没生效 | 两份运行都在定时器里结束：客户端的结束先到了服务端。从服务端的运行里结束 |
| 授予返回 0，日志说是客户端请求的 | 授予是服务端的事 |
| 响应 `event.death` 或你的服务端代码发的事件的技能，在玩家身上从来不开始 | 它是 `LOCAL_PREDICTED`：触发器只在玩家的客户端上触发。用 `SERVER_INITIATED` 或 `SERVER_ONLY` |
| 服务端上从来不调用 `onInputPressed` | 只有开了 **Replicate Input Directly**，输入才会到达服务端 |
| 运行中调用 `tryActivateAbility` 会开始第二份运行 | **Instanced Per Execution**（按执行实例化）会并排运行：用 **Block Abilities With Tag** 阻止它自己的资产标签，或者改用按 Actor 实例化。运行中按下输入不会开始任何东西：会通知正在运行的那份授予（`onInputPressed`） |
| 由事件开始的技能读到的发起者是 null | Java 里的 `handleGameplayEvent` 按做出来的样子发送事件：要自己填上是谁做的 |
| 僵尸身上的命中火花从来不显示 | 它是由僵尸身上的效果播放的：僵尸没有技能系统。从攻击者那边播放 |
| 注册了两次的技能集保留着旧的行 | `AbilitySets.register` 保留第一次注册 |
| 蒙太奇任务什么也不做，立刻以 **On Cancelled**（取消时）结束 | 找不到蒙太奇，或者对象没有 **Animation Blueprint** |
| 蒙太奇任务在播（它的事件都来了），但什么都没动 | 身体的动画蓝图里没有对应蒙太奇槽位的 **Slot**（槽位）节点 |
