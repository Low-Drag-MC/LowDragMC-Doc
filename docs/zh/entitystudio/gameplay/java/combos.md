# Java 中的连招

连招图是数据：模组可以在代码里构建一张，用一个 id 注册，然后在技能里像指定文件那样指定它。这一页给出构建连招图及其招式和接法的类、注册表、运行连招图的技能（图表技能或 Java 技能）、听每一招的钩子、连招读取的蒙太奇通知，以及驱动和读取正在进行的连招的调用。

连招是什么、怎么判断，见[连招](../combos/index.md)；Java 中技能的一般用法见 [Java 中的技能与提示](./abilities.md)。下面的包都在 `com.lowdragmc.entitystudio` 之下：连招图的类在 `core.combo`，正在进行的连招在 `runtime.ability.combo`，注册表在 `runtime.combat`。

## 连招图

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

蒙太奇按引用指定，和招式的 **Montage**（蒙太奇）行里存的一样：资源库里的蒙太奇文件，或用 `Montages.register` 注册的蒙太奇（见[用 Java 做的蒙太奇](../../animation/montages/playing.md#用-java-做的蒙太奇)）。

### `ComboGraph`

| 调用 | 作用 |
| --- | --- |
| `new ComboGraph()` | 一张空的连招图：没有招式、没有接法，**Entry**（入口）在 0, 0 |
| `ComboMove addMove(ComboMove)`、`removeMove(UUID)` | 一个招式，返回它；拿掉一个招式，会拿掉所有进出它的接法 |
| `ComboLink addLink(ComboLink)`、`removeLink(UUID)` | 一根接法，返回它 |
| `moveLink(UUID link, int index)` | 移动一根接法在连招图顺序里的位置：一个招式对一个输入的接法，就按这个顺序试。即编辑器里的 **Order**（顺序）行 |
| `moves()`、`links()`、`linksFrom(UUID fromOrNull)` | 只读列表，按连招图的顺序；`linksFrom(null)` 是 **Entry** 的接法 |
| `move(UUID)`、`moveNamed(String)`、`link(UUID)` | 查找。`moveNamed` 返回第一个有这个名字的招式：名字要保持唯一 |
| `selfLink(UUID move)` | 带 **Itself (Loop)**（自身（循环））的招式用来重新开始自己的那根隐藏接法。不在 `links()` 里，不保存 |
| `inputs()`、`pressInputs()` | 接法接的每个输入；只算 **Press**（按下）接法的，也就是 Gameplay 事件能到达的那些 |
| `setEntryPosition(x, y)` | **Entry** 药丸形块在画布上的位置 |

### `ComboMove`

`new ComboMove()` 做出一个名叫 `Move`、带新 id 的招式；每个 setter 都返回这个招式。

| Setter | 行 | 默认 |
| --- | --- | --- |
| `setName(String)` | **Name**（名字） | `Move` |
| `setMontage(String)` | **Montage** | 无 |
| `setPlayRate(float)` | **Play Rate**（播放速率），0 或更小当作 1 | 1 |
| `setCancelPointName(String)` | **Cancel Point**（接招点）：空即 **Earliest**（最早的那个） | 空 |
| `setLatePress(ComboLatePress)` | **After Its Windows**（窗口过了再按）：`NOTHING`、`ENTRY`（**Back to Entry**（回入口））、`SELF`（**Itself (Loop)**） | `NOTHING` |
| `setFinisher(boolean)` | **Finisher**（终结招） | 关 |
| `setMixMode(MoveMixMode)` | **Root Motion Mix Mode**（根运动混合模式）：`ADDITIVE_VELOCITY`、`OVERRIDE_VELOCITY`、`OVERRIDE_ALL`、`OVERRIDE_EXCEPT_VERTICAL_VELOCITY` | `OVERRIDE_ALL` |
| `setTurn(RootMotionTurn)` | **Turn During Root Motion**（根运动时转向）：`MOVER_SETTING`、`LOCKED`、`ALLOWED` | `MOVER_SETTING` |
| `setCost(EffectEntry)` | **Cost**（消耗），带参数：`EffectEntry.of(StandardEffects.STAMINA_COST).with(EsGameplayTags.DATA_COST, 4f)`。身体付不起时，没有接法能到这一招；在招式开始时、冷却之后支付 | 无：免费 |
| `setCooldownSeconds(float)`、`setCooldownTags(GameplayTagContainer)` | **Cooldown Seconds**（冷却秒数）、**Cooldown Tags**（冷却标签） | 0、无 |
| `setCooldownEffect(String)` | **Custom Cooldown Effect**（自定义冷却效果） | 无：设了秒数或标签时，用内置的 `es:cooldown` |
| `setStartEffects(List<EffectEntry>)` | **Start Effects**（开始时效果），各带参数 | 无 |
| `setCancelAbilitiesWithTag(...)`、`setOwnedTags(...)`、`setCommittedTags(...)` | **Cancel Abilities with Tag**（取消带这些标签的技能）、**Owned Tags**（持有标签）、**Committed Tags**（出手段标签） | 无 |
| `setPosition(x, y)` | 它在画布上的方框 | 0, 0 |

每一行做什么，见[冷却、消耗与标签](../combos/cooldowns-costs-and-tags.md)和[连招图编辑器](../combos/combo-editor.md)。

### `ComboLink`

`new ComboLink(UUID from, UUID to)`：**Entry** 的接法 `from` 为 null。每个 setter 都返回这根接法。

| Setter | 行 | 默认 |
| --- | --- | --- |
| `setInput(GameplayTag)` | **Input**（输入） | 无：永远不走 |
| `setTiming(ComboTiming)` | **Timing**（时机）：`PRESS`、`RELEASE`、`HOLD`（**Held**（按住着））。**Entry** 的接法不接 `HOLD` | `PRESS` |
| `setMinHeldSeconds(float)` | **Min Held**（至少按住），用于 `RELEASE` | 0 |
| `setWindow(String)` | **Window**（窗口）：`from` 招式的蒙太奇上一个 **Combo Window**（连招窗口）的名字；空即 **Whole Move**（整招） | 空 |
| `setImmediate(boolean)` | **Immediate**（立刻接） | 关 |
| `setRequirements(GameplayTagRequirements)` | **Required Tags**（需要的标签）、**Blocked Tags**（挡住的标签）：`new GameplayTagRequirements(require, ignore, query)` | 无 |

`GameplayTagRequirements` 的第三个参数是标签查询：接法的 **Tag Query**（标签查询）行。三者读的都是攻击者自己的标签。

### 注册表

| 在 `ComboGraphs` 上调用 | 作用 |
| --- | --- |
| `register(String id, ComboGraph)`、`register(ResourceLocation id, ComboGraph)` | 注册它。同一个 id 第二次注册时，保留第一个 |
| `get(String ref)`、`ids()`、`unregister(String id)` | 查找和移除 |

| 规则 | |
| --- | --- |
| 两端都要 | 在 common setup 里注册：玩家的游戏要用和服务端同一张连招图判断按键 |
| 别再改它 | 注册的连招图被每个运行它的身体和每个线程共享。先完整构建好，再注册 |
| 在编辑器里 | 列在 **Combo Graph**（连招图）页的 **registered** 文件夹里，只读；技能的 **Combo Graph** 行像对文件一样提供它 |

## 连招读取的蒙太奇

连招从蒙太奇自己的通知轨道读各招的时机。用 Java 构建的蒙太奇，把通知放进它的通知数组：

```java
NotifyEvent[] swingNotifies = {
        NotifyEvent.state(1, 0.05f, 0.25f, 0, ComboWindowNotify.named("next")),            // 0.05 s to 0.3 s
        NotifyEvent.instant(2, 0.15f, 1, new MontageNotify("Hit")),                        // onComboMoveNotify hears it
        NotifyEvent.instant(3, 0.2f, 1, new ComboCancelPointNotify()),                     // the cancel point
        NotifyEvent.state(4, 0.2f, 0.1f, 2, new InterruptWindowNotify(List.of("ability.dodge"))), // the recovery
};
```

<!-- check: compile the notify array and pass it as the last argument of the Montage constructor of Montages Made in Java -->

| 调用 | 是 |
| --- | --- |
| `NotifyEvent.state(int id, float time, float duration, int track, StateNotify<?>)`、`NotifyEvent.instant(int id, float time, int track, InstantNotify)` | 蒙太奇轨道上的一个窗口或一个点：它自己的 id、秒数、通知轨道的索引 |
| `ComboWindowNotify.named(String)` | 带这个 **Window Name**（窗口名）的 **Combo Window** |
| `new ComboCancelPointNotify()`、`ComboCancelPointNotify.named(String)` | 一个 **Combo Cancel Point**（接招点），不带名字，或带着招式的 `setCancelPointName` 选的那个 **Name** |
| `new InterruptWindowNotify(List<String> abilityTags)` | 一个 **Interruptible Window**（可被打断窗口），带它的 **Interruptible By**（可被谁打断） |
| `new MontageNotify(String name)` | 一个 **Montage Notify**（蒙太奇通知）：`onComboMoveNotify` 收到的就是它 |

四个通知类在 `runtime.notify`，`NotifyEvent` 在 `core.notify`。蒙太奇里片段上的窗口，连招不读：只读蒙太奇自己的通知。

## 运行它的技能

设置里指定了连招图的任何技能都会运行它：`AbilitySettings.withComboGraph(String ref)`，即 **Combo Graph** 行。技能自己的主体（它的图表，或它的 Java 类）先运行，然后连招开始。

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

找出谁被打中的追踪，以及对原版生物应用效果，见 [Java 中的技能与提示](./abilities.md#运行)。不写 Java 也行：技能资产上的 **Combo Graph** 行，和这里的 `AbilitySettings…withComboGraph(ref)` 作用一样。

| 规则 | |
| --- | --- |
| `onActivate` | 最先运行，在运行技能的每一端。在里面结束这次运行，意味着一个招式都不播 |
| 授予的输入标签 | 必须列出连招图的接法接的每个输入：连招只听得到授予响应的那些标签的按键 |
| 设置里的门槛 | 消耗、冷却、**Activation Required Tags**（激活所需标签）等等，只在第一次按下时检查 |
| 设置里的消耗和冷却 | 整串只付一次：连招在第一招开始时自己提交技能。提交不成功，就在任何招式播放之前结束技能。自己调了 `commitAbility()` 的 `onActivate` 不会被扣两次 |
| 每一招的 **Cost** 和冷却 | 在走到这一招的接法之前检查（不管是按键还是 `tryActivateComboAt`）；在招式开始时支付 |
| `withBufferSeconds(float)` | **Buffer When Outside a Window**（窗口外被挡住时缓冲），给切断连招的那些技能用，见[取消与缓冲](../combos/cancels-and-buffering.md) |

### 钩子

`GameplayAbility` 的方法，默认都是空的；图表技能的四个 **Event On Combo Move …** 入口就是同样的调用。

| 方法 | 什么时候调用 |
| --- | --- |
| `onComboMoveStarting(AbilityActivation run, String move, String from)` | 一招即将开始：上一招已经结束，它的蒙太奇还没播。`from` 是前一招，第一招时为空。只有在这里调用 `run.setComboMoveTurn(RootMotionTurn)` 才有效。在这一招的预测键之外运行 |
| `onComboMoveStarted(run, move, from)` | 招式已经开始：蒙太奇、标签、冷却、消耗和开始时效果都已加上 |
| `onComboMoveNotify(run, move, notify)` | 正在播的招式的一个 **Montage Notify** 触发了，在播它的每一端 |
| `onComboMoveEnded(run, move, boolean interrupted)` | 它结束了：下一招接手或它播完了（`false`），或者技能在它播放时结束或被取消了（`true`） |

钩子抛出的异常会记一次日志，然后跳过。

| 在 `AbilityActivation` 上调用 | 作用 |
| --- | --- |
| `boolean setComboMoveTurn(RootMotionTurn)` | 对即将开始的招式，只在这一次播放中覆盖它的 **Turn During Root Motion**：比如瞄准找到目标后用 `LOCKED`。在 `onComboMoveStarting` 之外返回 false |
| `ComboRun combo()` | 这次运行的连招，或 null：没有连招图，或还没开始 |

## 驱动和读取连招

| 在 `AbilitySystemComponent` 上调用 | 作用 | 哪一端 |
| --- | --- | --- |
| `boolean tryActivateComboAt(GameplayTagContainer abilityTags, String move)` | **Try Activate Combo At**（尝试从某招激活连招）：在第一个带有全部 `abilityTags`、连招图里又有 `move` 的授予上，从那一招开始它的连招；或者让它正在进行的连招马上跳到那一招。招式在冷却、或身体付不起它时拒绝。标签为 null 或空：身体上的任何连招 | 技能能被触发器启动的那一端：生物在服务端，玩家预测的连招在玩家的游戏里。永远不会让玩家预测的连招跳转 |
| `String getComboMove(GameplayTagContainer abilityTags)` | **Get Combo Move**（获取连招当前招式）：正在播的招式的名字，或空 | 两端都行 |
| `ComboRun goingCombo(AbilitySpec spec)` | 一条授予正在进行的连招，或 null | 两端都行 |
| `pressInputTag(GameplayTag)`、`releaseInputTag(GameplayTag)` | 按键做的事：从 **Entry** 开始一个连招，或交给正在进行的连招；松开时带上按了多久 | 判断按键的那一端 |
| `boolean isInputTagHeld(GameplayTag)`、`List<GameplayTag> heldInputTags()` | 现在按着什么，和 **Held** 接法看到的一样 | |
| `int handleGameplayEvent(GameplayEventData)` | 标签被某根 **Press** 接法接（或在它之下）的事件，会对连招按下一次 | 技能运行的那一端 |

```java
// server: a boss's brain opens with the heavy blow when no string is going
AbilitySystemComponent system = AbilitySystems.of(boss);
GameplayTagContainer attacks = GameplayTagContainer.of(EsGameplayTags.ABILITY_ATTACK);
if (system != null && system.getComboMove(attacks).isEmpty()) {
    system.tryActivateComboAt(attacks, "Heavy");
}
```

### `ComboRun`

正在进行的连招是一个技能任务（名叫 `Combo`），由 `run.combo()` 或 `goingCombo(spec)` 交回。

| 方法 | 是 |
| --- | --- |
| `isGoing()` | 还在进行：有招式在播，技能没结束 |
| `move()`、`pendingMove()` | 正在播的 `ComboMove`；有按键排入接招点、正在等的那一招，或 null |
| `position()` | 正在播的招式的蒙太奇播放头，单位秒 |
| `play()`、`graph()` | 正在播的 `MontageInstance`；连招图 |
| `boolean press(ComboPress)` | 像按下一样判断一个输入：接上或排入时返回 true。只在判断按键的那一端有效：服务端上对玩家的连招返回 false |
| `boolean goTo(String move)` | 马上跳到指定名字的招式。招式在冷却、身体付不起它、或是玩家预测的连招时返回 false |
| `clientPressesHeld()` | 在服务端：它扣着、还没判断的玩家按键有几个 |

| 常量 | 值 |
| --- | --- |
| `ComboRun.CLIENT_PRESS_PATIENCE_SECONDS` | 1：领先于服务端自己播放头的按键，服务端最多扣住多久 |
| `ComboRun.MAX_CLIENT_PRESSES_HELD` | 8 |
| `AbilitySystemSettings.interruptWindowSlackSeconds` | 0.25：服务端给玩家领先量的余量，连招和 **Interruptible Window** 都用它。是一个可以改的 static，在服务端改 |

### 自己问规则

规则是一个纯函数，工具和测试都能用：

| 调用 | 是 |
| --- | --- |
| `ComboRules.decide(graph, currentMoveOrNull, position, windows, input, takeable, slack)` | 一个 `Decision(kind, link)`：`NONE`、`NOW`、`AT_CANCEL`，以及走哪根接法。`takeable` 是 `Predicate<ComboLink>`（标签、冷却和消耗）；`slack` 为 0 |
| `ComboWindows.of(Montage)` | 蒙太奇上标了什么：`windows()`（名字、开始、结束）、`cancelPoint(name)`（没有接招点时为结尾）、`cancelPointNames()`、`isOpen(name, position, slack)` |
| `ComboPress.inputPressed(tag)`、`release(tag, heldSeconds)`、`held(tag)` | 按键的输入：完全匹配 |
| `ComboPress.press(tag)` | Gameplay 事件的按下：按标签或它的上级标签匹配 |

连招招式没有 NeoForge 事件：通过上面的钩子监听，或者用 `onAbilityActivated` / `onAbilityEnded` 监听整串（见[监听技能](./abilities.md#监听技能)）。

## 坑

| 现象 | 原因 |
| --- | --- |
| 技能启动了，什么都不播 | `onActivate` 结束了这次运行，或者连招图在那一端没注册（日志会说资源库里没有它） |
| 一个招式不播，日志说蒙太奇播不了 | 它的蒙太奇引用指向的东西既没注册、也不在资源库里 |
| 接法从不走 | 它的窗口名不在 `from` 招式的蒙太奇上，或者窗口放在片段上；或者授予不响应它的输入 |
| 改了注册的连招图后，行为很奇怪 | 它是共享的：改成在加载时构建一张新的 |
| `tryActivateComboAt` 在服务端对玩家返回 false | 玩家预测的连招在玩家那边开始，而且永远不跳转 |
| `press` 在服务端对玩家的连招返回 false | 服务端从不判断玩家的按键：它们来自玩家的游戏 |
