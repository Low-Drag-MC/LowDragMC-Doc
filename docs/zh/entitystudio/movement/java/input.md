# Java 中的输入

作者在资源面板的 **Input**（输入）页里做的一切都能用 Java 做，模组还能加编辑器做不到的东西：自己的触发器和输入修饰器、玩家能改绑的按键、移动请求上新的按钮和值，以及每个 tick 操控身体的 Java 代码。这一页给出每个调用、它运行在哪一端和哪个线程，以及一小段能用的代码。

动作、上下文、触发器和请求是什么，见[输入](../input/index.md)；这一页假定你已经了解它们。下面的包都在 `com.lowdragmc.entitystudio` 之下；输入相关的类在 `runtime.input` 里。

```mermaid
flowchart LR
    K["按键"] --> C["输入上下文"]
    C --> A["输入动作"]
    A --> H["处理器"]
    H --> R["请求"]
    P["输入生产者"] --> R
    R --> M["Mover"]
```

## 输入在哪里运行

| 步骤 | 在哪 | 什么时候 |
| --- | --- | --- |
| 读按键；运行绑定的和动作的触发器与输入修饰器 | 操控这个身体的玩家的客户端 | 每个渲染帧，在客户端线程上 |
| **Input Action**（输入动作）处理器运行，脚本的入口和 Java 监听器都一样 | 同一个客户端，只为它操控的那一个身体 | 动作有动静的每一帧 |
| 向输入生产者要请求（`produceInput`） | 负责操控的那份副本：玩家的身体在玩家的客户端上；没有玩家操控的身体在服务端上 | 每个 tick 一次，在 Mover 的 tick 里 |
| 请求 | 每个 tick 发到服务端，在那里重放，纠正之后在客户端上再重放一次 | |

触发器或输入修饰器从不在服务端运行：服务端只被告知要了什么，从不知道哪些键按着。要对按键做出反应的服务端代码，需要你自己的数据包，或者一个 Server RPC。

## 输入动作

```java
// common setup, both sides
InputActions.register("mymod_parachute", new InputActionDef());   // a button: Triggered while held

HoldTrigger hold = new HoldTrigger();
hold.holdSeconds = 0.3f;
InputActions.register("mymod_prone", new InputActionDef().trigger(hold));

InputActions.register("mymod_dash", new InputActionDef().trigger(new PressedTrigger()));
```

| 调用 | 做什么 |
| --- | --- |
| `InputActions.register(String id, InputActionDef)` | 以 `id` 注册它，之后脚本和上下文就用这个名字指它。同一个 id 注册两次时，保留第一个 |
| `InputActions.get(String)`、`ids()`、`unregister(String)` | 查找一个、列出全部、移除一个 |
| `new InputActionDef()` | **Value Type**（值类型）为 Digital (Bool)，**Accumulation**（累积方式）为 Take Highest Absolute Value，没有触发器，没有输入修饰器，没有 **Input Tags**（输入标签） |
| `.valueType(InputValueType)` | `BOOL`、`AXIS1`、`AXIS2`、`AXIS3`：Digital (Bool)、Axis 1D (Float)、Axis 2D (Vector 2D)、Axis 3D (Vector)。决定动作入口上 **Value**（值）引脚的类型 |
| `.accumulation(ActionAccumulation)` | `HIGHEST_ABSOLUTE` 或 `CUMULATIVE`：一个动作上的几个键怎样合并。Cumulative 让 W 和 S 互相抵消 |
| `.trigger(InputTrigger)`、`.modifier(InputModifier)` | 加到动作自己的链上，它们在每个绑定的链之后运行 |
| `.inputTags(GameplayTag...)`、`.inputTags(GameplayTagContainer)` | 技能输入标签：动作开始触发时按下它们，停止触发时松开 |

::: warning id 里不要有冒号
动作的 id 也是文件名：资源面板里的 **Create Editable Copy**（创建可编辑副本）会把 `<id>_copy` 写到磁盘上，那里有冒号就会失败。用 String 重载，以你的模组 id 作前缀，比如 `mymod_dash`，就像 ES 把自己的叫作 `es_move`。`register(ResourceLocation, ...)` 重载会做出 `mymod:dash`，带着冒号。上下文也是一样。
:::

和 ES 注册自己的动作一样，在 common setup 里注册，两端都要：提到某个动作的脚本，在服务端也会被读取。注册的动作是共享的，之后不能再改。它以只读方式出现在 Input 页的 **registered** 文件夹里，作者可以在那里复制它。

ES 自带的动作是 `BuiltinInputs.MOVE`（`es_move`）、`LOOK`、`JUMP`、`SNEAK`、`SPRINT`、`TOGGLE_FLY`、`ATTACK`、`ATTACK_HEAVY`、`SKILL`、`DODGE`、`BLOCK`、`INTERACT`、`CONFIRM`、`CANCEL`，上下文是 `BuiltinInputs.DEFAULT_CONTROLS`（`es_default_controls`）。每个绑了什么，见[输入动作](../input/input-actions.md)。

## 输入上下文

```java
// common setup, both sides
InputContexts.register("mymod_keys", new InputContextDef()
        .priority(1)
        .bind(new InputBinding(KeySpec.vanilla("key.mymod.parachute"), new InputMappingDef("mymod_parachute")))
        .bind(new InputBinding(KeySpec.raw("key.keyboard.c"), new InputMappingDef("mymod_prone")))
        .bind(new InputBinding(KeySpec.raw("key.keyboard.v"), new InputMappingDef("mymod_dash"))));
```

| 调用 | 行 | 做什么 |
| --- | --- | --- |
| `.priority(int)` | **Priority**（优先级） | 默认 0。两个生效的上下文绑了同一个键时，高的拿走它，低的完全看不到它；优先级相同时，归先加入的那个。一个键就是一个物理按键：按键绑定按它现在所在的那个键算（`KeyCatalogue.physicalKey`） |
| `.perspective(PerspectiveFilter)` | **Live In**（生效视角） | `ANY`（默认）、`FIRST_PERSON`、`THIRD_PERSON`。不生效的上下文什么也不绑，什么也不屏蔽 |
| `.bind(InputBinding)` | **Bindings**（绑定） | 一个键送给一个动作 |
| `.suppressing(VanillaInteraction...)` | **Suppress Vanilla**（屏蔽原版） | `BREAK_BLOCK`、`ATTACK_ENTITY`、`SWING_AT_NOTHING`、`USE_BLOCK`、`INTERACT_ENTITY`、`USE_ITEM`、`PICK_BLOCK`：上下文生效时，鼠标按键不再做的事 |
| `InputContexts.register(String, InputContextDef)` | | 和动作一样：id 不带冒号，在 common setup 里，两端都要，保留第一次注册 |

| 部分 | 是 |
| --- | --- |
| `new InputBinding(KeySpec key, InputMappingDef mapping)` | **Bindings** 里的一行 |
| `new InputMappingDef(String actionId)` | 它送给的动作，`.trigger(...)` 和 `.modifier(...)` 只作用于这一个键：一个动作就是这样接四个键的（S 取反，A 用 Swizzle 换到另一个轴上） |
| `KeySpec.vanilla(String)` | **Key Binding**（按键绑定）：按名字指定的 Minecraft 按键绑定，`key.jump`。玩家可以在「按键控制」里改绑 |
| `KeySpec.raw(String)` | **Raw Key**（原始按键）：按输入名指定的物理按键，`key.keyboard.c`、`key.mouse.left`。不能改绑。在不同上下文之间，它和落在它上面的按键绑定是同一个键：一个会挡住另一个 |
| `KeySpec.axis(String)` | **Axis**（轴）：`mouse.x`、`mouse.y`（鼠标；绑了它就接管了摄像机，所以必须有东西用 Add Control Rotation 来转动它）、`view.turned_yaw`、`view.turned_pitch`（视角转了多少）。轴的值在 X 上：要作为二维动作的 Y，就在 `mouse.y` 上放一个 Swizzle |

### 玩家能改绑的按键

作者做的动作只能用原始按键，或者 Minecraft 已有的按键，因为按键绑定是在游戏启动时声明的。模组可以声明自己的按键绑定，按名字绑到它的上下文就能在「按键控制」里改绑，和模组的其他按键列在一起，也会检查冲突：

```java
// client only: a class the dedicated server never loads
public static final KeyMapping PARACHUTE = new KeyMapping(
        "key.mymod.parachute", InputConstants.Type.KEYSYM, GLFW.GLFW_KEY_G, "key.categories.mymod");

modEventBus.addListener(RegisterKeyMappingsEvent.class, event -> event.register(PARACHUTE));
```

这样 `KeySpec.vanilla("key.mymod.parachute")` 就能找到它：ES 按名字在游戏所有的按键绑定里查找，包括模组的。编辑器的 **Key**（按键）选择器里也会列出它。
<!-- check: in game, a context bound to a mod's own KeyMapping follows a rebind in Controls -->

## 你自己的触发器和修饰器

触发器决定动作什么时候触发；输入修饰器改变它的值。两者都是注册表里的类：你自己的种类不需要别的东西，它的 `@Configurable` 字段就是它在检视面板里的行，也是保存下来的内容。

```java
/** Press once to start, press again to stop: a toggle on any button. */
public final class ToggleTrigger extends InputTrigger {
    public static final String ID = "mymod:toggle";

    private boolean on; // a trigger may remember: it runs once, on the machine with the keyboard

    @Override
    public String id() {
        return ID;
    }

    @Override
    public TriggerState update(TriggerContext context, InputValue value, float deltaSeconds) {
        boolean pressed = (isActuated(value) && !isActuated(lastValue)) || context.presses() > 0;
        if (pressed) {
            on = !on;
        }
        return on ? TriggerState.TRIGGERED : TriggerState.NONE;
    }

    @Override
    public void reset() {
        super.reset();
        on = false;
    }

    @Override
    public String debugState() {
        return on ? "Toggle:On" : "";
    }

    @Override
    public InputTrigger copy() {
        ToggleTrigger copy = new ToggleTrigger();
        copy.actuationThreshold = actuationThreshold;
        return copy;
    }
}
```

```java
/** Keeps a value no longer than Max Length. */
public final class ClampModifier extends InputModifier {
    public static final String ID = "mymod:clamp";

    @Configurable(name = "mymod.input.max_length", tips = "mymod.input.max_length.tip")
    @ConfigNumber(range = {0, 10}, wheel = 0.1)
    public float maxLength = 1f;

    @Override
    public String id() {
        return ID;
    }

    @Override
    public InputValue modify(InputValue value, float deltaSeconds) {
        float length = value.magnitude();
        return length <= maxLength || length == 0f ? value : value.times(maxLength / length);
    }

    @Override
    public InputModifier copy() {
        ClampModifier copy = new ClampModifier();
        copy.maxLength = maxLength;
        return copy;
    }
}
```

```java
// common setup, both sides: the asset files naming them are read on both
InputTriggers.register(ToggleTrigger.ID, ToggleTrigger::new);
InputModifiers.register(ClampModifier.ID, ClampModifier::new);
```

| `InputTrigger` | 是 |
| --- | --- |
| `String id()` | 它的注册 id，`mymod:toggle`：保存下来的触发器记的就是它 |
| `TriggerState update(TriggerContext, InputValue, float deltaSeconds)` | 对它所在的每个绑定每帧都调用，一帧都不跳过：返回 `NONE`、`ONGOING`（在观察，还没满足：按住还没到时间）或 `TRIGGERED`。各个事件（Started、Triggered、Ongoing、Canceled、Completed）由状态怎样变化得出 |
| `TriggerKind kind()` | `EXPLICIT`（默认：满足任意一个就够）、`IMPLICIT`（必须全部满足）、`BLOCKER`（满足时禁止这个动作） |
| `boolean blocks(TriggerState)` | 这个触发器处于那个状态时，是否直接否决这个动作，不管它是哪一类 |
| `isActuated(InputValue)`、`actuationThreshold`、`lastValue` | 一个值算不算按下（**Actuation Threshold**（驱动阈值），默认 0.5，和值的长度比较）；上一帧的值 |
| `reset()`、`debugState()`、`copy()` | 忘掉它记住的东西；调试器显示的内容；一份新的副本，作者设定的数值相同。每个绑定运行自己的那份副本，所以两个键从不共用一个计时器 |

`TriggerContext` 提供 `stateOf(String actionId)`（另一个动作的状态，如果它还没计算，就晚一帧：组合键读的就是它）、`now()`（秒，单调递增）、`presses()` 和 `releases()`（从上一帧起这个键按下和松开了几次，所以两帧之间的一次轻按不会丢）。它故意不读世界里的任何东西。`TimedTrigger`（`runtime.input.triggers`）是一个基类，在值被驱动时累计 `heldSeconds`。

| `InputModifier` | 是 |
| --- | --- |
| `String id()` | 它的注册 id |
| `InputValue modify(InputValue, float deltaSeconds)` | 这一步的输出。先运行绑定的修饰器，再运行动作的，各自按顺序；它返回的东西在交给下一个之前，会被转回动作的值类型 |
| `reset()`、`copy()` | 和触发器一样 |

`InputValue` 有 `x()`、`y()`、`z()`、`type()`、`magnitude()`、`times(float)`、`withComponents(x, y, z)`，以及每种宽度的 `InputValue.of(...)`。

| 自带的种类 | Id | 字段 |
| --- | --- | --- |
| `DownTrigger` | `es:down` | |
| `PressedTrigger` | `es:pressed` | |
| `ReleasedTrigger` | `es:released` | |
| `HoldTrigger` | `es:hold` | `holdSeconds` 1，`oneShot` false |
| `HoldAndReleaseTrigger` | `es:hold_and_release` | `holdSeconds` 0.5 |
| `TapTrigger` | `es:tap` | `releaseSeconds` 0.2 |
| `RepeatedTapTrigger` | `es:repeated_tap` | `taps` 2，`repeatSeconds` 0.5，`releaseSeconds` 0.2 |
| `RepeatedPressTrigger` | `es:repeated_press` | `presses` 2，`repeatSeconds` 0.3 |
| `PulseTrigger` | `es:pulse` | `triggerOnStart` true，`intervalSeconds` 1，`limit` 0 |
| `ChordTrigger`、`ChordBlockerTrigger` | `es:chord`、`es:chord_blocker` | `chordAction`，一个 `AssetRef`：`AssetRef.of("es_sneak")` |
| `DeadZoneModifier` | `es:dead_zone` | `lower` 0.2，`upper` 1，`shape` `RADIAL` |
| `NegateModifier` | `es:negate` | `x`、`y`、`z`，都是 true |
| `ResponseCurveModifier` | `es:response_curve` | `x`、`y`、`z` 1 |
| `ScalarModifier` | `es:scalar` | `x`、`y`、`z` 1 |
| `ScaleByDeltaTimeModifier` | `es:scale_by_delta_time` | |
| `SmoothModifier` | `es:smooth` | `speed` 10 |
| `SwizzleModifier` | `es:swizzle` | `order` `YXZ` |

每个怎么表现，见[触发器与输入修饰器](../input/triggers-and-modifiers.md)。在编辑器里，触发器或修饰器那一行的 **Type**（类型）菜单会按名字列出每个注册过的种类，你的和 ES 的放在一起。名字是语言键 `es.input.trigger.mymod_toggle`（修饰器：`es.input.modifier.mymod_clamp`）；没有这个键时，菜单显示 id。

## 运行时的上下文

| 方式 | 调用 | 说明 |
| --- | --- | --- |
| 预制体穿在玩家身上时 | 一个 **Input Context**（输入上下文）组件；`InputContextComponent.setContextRef(String)`、`contextRef()` | 组件运行期间生效；计数，所以两个组件指定同一个上下文时，只绑一次 |
| 你的代码要它的时候 | `MappingContexts.add(String ref)`、`add(ref, boolean ignoreHeldKeys)`；`remove(ref)`、`remove(ref, ignoreHeldKeys)`；`isAdded(ref)` | 只属于本地玩家，在客户端线程上。计数：加两次，就要移除两次。客户端离开它的世界时清空。`ignoreHeldKeys`（默认 true）：变化发生时已经按着的键，在松开之前对开关型动作不起作用 |
| 蒙太奇的一段时间内 | **Input Context Window**（输入上下文窗口）通知 | 见[脚本里的输入](../input/input-in-scripts.md) |

```java
// client thread, while the local player aims
MappingContexts.add("mymod_aiming");
// ...and when they stop
MappingContexts.remove("mymod_aiming");
```

在两端都运行的代码里，只在身体属于本地玩家的地方添加，就像 **Add Mapping Context**（添加映射上下文）节点那样：`body.level().isClientSide() && ESEntityRuntime.isLocallyControlled(body)`。

## 监听动作

| 方式 | 运行 | 用于 |
| --- | --- | --- |
| 在 [Player Input 子类](#player-input-子类)里重写 `onProduceInput`，读 `action(id)` | 每个 tick 一次，在操控的客户端上 | 持续的状态：按着的东西 |
| `PlayerInputComponent.ON_INPUT_ACTION.listen(input, Map.of("action", id), handler)` | 动作有动静的每一帧，在操控的客户端上 | 和脚本的 **Input Action** 入口做的一样：按下、轻按、事件 |
| `ActionSource.Holder.get().state(String id)` | 客户端上任何地方 | 在身体之外读一个动作；在服务端上什么也不说 |

```java
PlayerInputComponent input = ESEntityRuntime.find(localPlayer, PlayerInputComponent.class);
Subscription dash = PlayerInputComponent.ON_INPUT_ACTION.listen(
        input, Map.of(EsInputNodes.ACTION_OPTION, "mymod_dash"), in -> {
            if (in.action("mymod_dash").fires(TriggerEvent.STARTED)) {
                // the press: tell the server, or write into in.intent()
            }
        });
// close it when the prefab comes off: it listens to that component only
```

一个监听器算作一个在听的脚本：有了它，Player Input 会在每个请求上说明视线和朝向。

| `ActionInstance` | 是 |
| --- | --- |
| `value()` | 这一帧的 `InputValue` |
| `state()` | `TriggerState`：`NONE`、`ONGOING`、`TRIGGERED` |
| `event()`、`fires(TriggerEvent)` | `TriggerEvent`：`NONE`、`STARTED`、`TRIGGERED`、`ONGOING`、`CANCELED`、`COMPLETED`。从什么都没有直接变成已触发的那一帧报告 Triggered，在那一帧上 `fires(STARTED)` 也为 true |
| `elapsedSeconds()`、`triggeredSeconds()` | 它处于进行中或已触发有多久了；已触发有多久了。在 `CANCELED` 或 `COMPLETED` 的那一帧，第一个仍然说明这次按下持续了多久，`COMPLETED` 时第二个说明它触发了多久（`CANCELED` 时为 0）；从下一帧起，两个都回到 0 |

`ActionSource.viewPerspective()` 是这台机器正在用的人称视角（`ViewPerspective`，带 `isFirstPerson()` 和 `isThirdPerson()`）；没有摄像机的地方为 `NONE`。

## 写请求

每个 tick，Mover 都要一个请求：身体这个 tick 想要什么。它每次都从零开始建，所以没人写的就是关的：这个 tick 没人按着的按钮就是松开的，没人给的推动就是停下。一切都通过一个 `MoveIntentBuilder`（`core.movement`）来写它。

| 方法 | 写什么 | 怎样合并 |
| --- | --- | --- |
| `move(float forward, float strafe)` | 推动：forward 沿身体看的方向向前，strafe 向左（A 给 +1），各自 −1 到 1 | 相加；建请求时一次性限制到长度 1 |
| `moveVelocity(float x, float y, float z)` | 用速度代替推动，格每秒，世界空间 | 以最后一次写入为准；胜过 `move` |
| `look(float yaw, float pitch)` | 控制器看向哪里：`move` 以它为参照系，也是让身体算作已瞄准的依据 | 以最后一次写入为准 |
| `orientTo(x, y, z)`、`orientToYaw(float)`、`orientToNothing()` | 这个 tick 朝向哪里（一个世界方向，一个航向），或者故意不转 | 以最后一次写入为准 |
| `suggestMode(String)` | 建议进入的模式；仍由模式的过渡来决定 | 以最后一次写入为准 |
| `flag(int MoveFlags, true)` | 按住按钮：`JUMP`、`SNEAK`、`SPRINT`、`DESCEND`、`PRONE`、`TOGGLE_FLY` | 取或：任何人按着，就算按着。`flag(..., false)` 什么也不清除 |
| `set(MoveInputField, Object... values)` | 按声明写任意块的任意字段，和 **Set Movement Input**（设置移动输入）写的方式一样：`set(CharacterIntentBlock.JUMP, true)`、`set(CharacterIntentBlock.MOVE, new Vector2f(1, 0))` | 按字段自己的规则 |
| `clear(MoveInputField)` | 把一个字段拿掉，不管是谁写的，和锁的作用一样 | |
| `block(MoveIntentBlockType<T>)`、`character()` | 一个可以直接写入的块 | 以最后一次写入为准，而且只在生产者自己的 `produceInput` 里有效 |
| `forward()`、`strafe()`、`yaw()`、`pitch()`、`flags()`、`peek(type)`、`peekCharacter()`、`wrote(field)` | 读到目前为止写了什么，不写入 | |
| `orientationDecided()` | 有没有东西说过朝向哪里，不管是哪种说法 | |
| `touched()`、`contributions()` | 有没有人写过任何东西；到目前为止写了几次 | |

角色块 `CharacterIntentBlock` 的字段，按 **Set Movement Input** 列出的那样：

| 字段 | 行 | 引脚 | 怎样合并 |
| --- | --- | --- | --- |
| `MOVE` | **Move**（移动） | Vector 2D：X 向前，Y 横移 | 相加 |
| `VELOCITY` | **Velocity**（速度） | Vector，格每秒 | 以最后一次写入为准；胜过 Move |
| `ORIENTATION_INTENT` | **Orientation Intent**（朝向意图） | Vector，一个世界方向 | 以最后一次写入为准 |
| `CONTROL_ROTATION` | **Control Rotation**（控制旋转） | **Yaw**（偏航）、**Pitch**（俯仰） | 以最后一次写入为准 |
| `SUGGESTED_MOVEMENT_MODE` | **Suggested Movement Mode**（建议移动模式） | 一个模式 | 以最后一次写入为准 |
| `JUMP`、`CROUCH`、`SPRINT`、`DESCEND`、`TOGGLE_FLIGHT`、`PRONE` | **Jump**（跳跃）、**Crouch**（潜行）、**Sprint**（疾跑）、**Descend**（下降）、**Toggle Flight**（切换飞行）、**Prone**（匍匐） | Boolean，true | 任何人按着，就算按着 |

::: warning 帧缓存只保留字段
每帧运行的处理器写进一个缓存，`intent()` 或 `externalIntent()`，tick 再按字段收取自上一个 tick 以来的各帧：任何一帧按过的按钮，最后一帧的推动和持续值。只有通过 `set` 或那些具名方法写的东西才会被传下去。直接写进 `block(...)` 的东西，只有在生产者自己的 `produceInput` 里才会到达请求。
:::

## 输入生产者

输入生产者是一个组件，Mover 在自己的 tick 里问它身体想要什么。**Player Input**（玩家输入）、**Walk Forward**（向前行走）和 AI 的 **Nav Mover**（导航移动）都是生产者。Mover 对象树上的每个生产者，都按树的顺序写进同一个 builder。

```java
/** Walks a square: forward, then a quarter turn, again and again. */
public class PatrolInput extends InputProducerComponent {
    public static final String TYPE = "mymod:patrol";

    @Configurable(name = "mymod.patrol.leg_ticks", tips = "mymod.patrol.leg_ticks.tips")
    @ConfigNumber(range = {1, 1200}, type = ConfigNumber.Type.INTEGER)
    private int legTicks = 60;

    private int ticks; // a producer may remember anything: only what it emits must stand on its own

    @Override
    public String type() {
        return TYPE;
    }

    @Override
    public void produceInput(int simTick, MoveIntentBuilder out) {
        int leg = ticks++ / legTicks;
        out.orientToYaw(leg % 4 * 90f); // south, west, north, east in turn
        out.move(1f, 0f);               // forward, wherever the body faces now
    }
}

// common setup, both sides
ESComponents.register(ESComponentType.of(PatrolInput.TYPE, PatrolInput::new)
        .category(ESComponentType.CONTROL)
        .displayName("mymod.component.patrol"));
```

| `InputProducerComponent` | 是 |
| --- | --- |
| `produceInput(int simTick, MoveIntentBuilder out)` | 这个 tick 的贡献。`out` 送来时以身体自己的朝向作为视线，所以 forward 就是向前。`simTick` 是这个请求记录时用的编号 |
| `onOrientationOverridden()` | 这个 tick 有一个 Turn Window（转向窗口）推翻了朝向：忘掉你本来要一直要求的那个朝向 |

::: warning 发出要求的东西，而不是世界的样子
请求会被记录并重放：服务端运行它，纠正时再运行一次，都不会再问生产者一遍。读取世界（有没有水，有没有墙）并据此改变请求的生产者，是在一份副本上做出另一份无法重现的决定。发出一个按钮，让移动模式去读世界。这里的东西在旁观的客户端上都不运行。
:::

在玩家的身体上，生产者在玩家的客户端上运行，它们写的东西随请求一起发上去。在没有玩家操控的身体上，它们在服务端运行。

## Player Input 子类

**Player Input** 是把一个人的按键和预制体的脚本变成请求的生产者。继承它，可以在它要求的东西上再加东西，或者换一种朝向方式。

```java
public class LockOnInput extends PlayerInputComponent {
    public static final String TYPE = "mymod:lock_on_input";

    private int targetId = -1; // set from your own client code

    @Override
    public String type() {
        return TYPE; // its own id, or it saves as player_input and loads back as the base class
    }

    public void lockOn(@Nullable Entity target) {
        targetId = target == null ? -1 : target.getId();
    }

    @Override
    protected void produceOrientation(MoveIntentBuilder out) {
        Entity self = hostEntity();
        Entity target = self == null || targetId < 0 ? null : self.level().getEntity(targetId);
        if (target == null || out.orientationDecided()) {
            super.produceOrientation(out); // no lock, or a script said: the usual Orient To Movement
            return;
        }
        out.orientTo((float) (target.getX() - self.getX()), 0f, (float) (target.getZ() - self.getZ()));
    }

    @Override
    protected void onProduceInput(int simTick, MoveIntentBuilder out) {
        super.onProduceInput(simTick, out); // the scripts' entries, the look, then produceOrientation
        if (action("mymod_parachute").state() == TriggerState.TRIGGERED) {
            out.set(ParachuteInputs.DEPLOY, true); // held for as long as the key is
        }
    }

    @Override
    protected void onSteeringInterrupted() {
        super.onSteeringInterrupted();
        targetId = -1;
    }
}

// common setup, both sides
ESComponents.register(PlayerInputComponent.declare(LockOnInput.TYPE, LockOnInput::new));
```

| 部分 | 是 |
| --- | --- |
| `static ESComponentType declare(String id, Supplier<? extends PlayerInputComponent>)` | 要注册的类型。它带着普通注册会丢掉的东西：每个对象只能有一个、第一人称下也运行，以及它在自己旁边加上的 **Input Context** 和 **Controller**（控制器）。类的 `type()` 返回的不是 `id` 时，抛出异常 |
| `String type()` | 必须返回它自己的 id |
| `onProduceInput(int simTick, MoveIntentBuilder out)` | 它这个 tick 要求什么。`super` 取空脚本的各帧，说明视线，运行 `produceOrientation`，开着 **Base Relative Movement**（相对基座移动）时，还会把这一切换算成相对于脚下平台的。没有脚本在听、外面也没有要求时，`super` 什么也不说。重写时不调用 `super`，就完全由 Java 来生成 |
| `produceOrientation(MoveIntentBuilder out)` | 朝向哪里。默认按 **Orient To Movement**（朝向移动方向）和 **Finish Turns**（完成转向）。除非本意就是推翻脚本给的朝向，否则别动它：`out.orientationDecided()` |
| `onSteeringInterrupted()` | 在它负责的那些 tick 里每出现一次中断就调用一次，第一次之前也调用：忘掉属于那段已经停止的操控的东西 |
| `action(String id)` | 这个客户端上那个动作的 `ActionInstance`；在服务端上什么也不说 |
| `intent()`、`externalIntent()` | 处理器写入的帧缓存；其他对象对这个身体的要求，见下 |
| `steeredHere()`、`orientsToMovementNow()`、`inputListenerCount()` | 这台机器是否在操控这个身体；身体此刻是否朝向它的移动方向；有多少个在听：一个脚本不管有几个入口都只算一次，一个 Java 监听器也一样 |

| 行 | 读取 / 设置 |
| --- | --- |
| **Orient To Movement (Third Person)**（朝向移动方向·第三人称） | `orientRotationToMovement()`、`setOrientRotationToMovement(boolean)` |
| **Orient To Movement (First Person)**（朝向移动方向·第一人称） | `orientRotationToMovementFirstPerson()`、`setOrientRotationToMovementFirstPerson(boolean)` |
| **Finish Turns** | `maintainLastInputOrientation()`、`setMaintainLastInputOrientation(boolean)` |
| **Base Relative Movement** | `useBaseRelativeMovement()`、`setUseBaseRelativeMovement(boolean)` |

这些在做出请求的地方读取，也就是操控的玩家的客户端上：要在那里设置。每个做什么：[转向](../character-movement/turning.md)。

## 操控另一个身体

身体的 **Player Input** 上的 `externalIntent()`，就是别的代码对这个身体的要求：载具操控它的乘客，脚本操控召唤出来的宠物。每次写入都记在它到达的那一帧下，按同样的规则和身体自己的合并，由下一个 tick 收取；每个 tick 都要再要一次。

```java
PlayerInputComponent input = ESEntityRuntime.find(pet, PlayerInputComponent.class);
MoveIntentBuilder ask = input == null ? null : input.externalIntent();
if (ask != null) {
    ask.move(1f, 0f);                         // walk forward this tick
    ask.set(CharacterIntentBlock.JUMP, true); // and hold jump
}
```

它在做出身体请求的那份副本上才算数：没有玩家操控的身体在服务端，玩家的身体在玩家自己的客户端。在服务端为玩家的身体写的，永远不会被读到。

## 你自己的输入块

请求由块组成：角色块，以及功能声明的任何块。一个声明了字段的块，不用为它写节点，就会出现在每个 **Set Movement Input** 节点上，随请求发到服务端并经过每次重放，它能锁的字段会在 **Input Lock Window**（锁输入窗口）里列出来。由移动模式来读它。

```java
public final class ParachuteInputs implements MoveIntentBlock {
    public static final ESStateSchema<ParachuteInputs> SCHEMA = ESStateSchema.<ParachuteInputs>builder()
            .bool("deploy", ESStateField.NET, b -> b.deploy, (b, v) -> b.deploy = v)
            .build();
    public static final MoveIntentBlockType<ParachuteInputs> TYPE =
            MoveIntentBlocks.register("mymod:parachute", ParachuteInputs::new, SCHEMA);
    public static final MoveInputField DEPLOY =
            MoveInputField.button(TYPE, "deploy", b -> b.deploy, (b, v) -> b.deploy = v);

    public boolean deploy;

    @Override
    public void copyFrom(MoveIntentBlock other) {
        deploy = ((ParachuteInputs) other).deploy;
    }

    @Override
    public boolean matches(MoveIntentBlock other) {
        return other instanceof ParachuteInputs o && o.deploy == deploy;
    }

    @Override
    public void reset() {
        deploy = false;
    }
}
```

在 common setup 里加载这个类，两端都要，而且要在任何数据包可能到达之前（`ParachuteInputs.TYPE.id();`）：块在它的类加载时注册，而服务端解码请求时从不运行生产者。读它的模式是 [Java 中的移动](./movement.md#一个移动模式)里的降落伞；它在自己的 `inputBlocks()` 里列出 `ParachuteInputs.TYPE`，编辑器就是靠这个知道哪些 Mover 读它，**Set Movement Input** 也是靠这个知道身体上没有东西读它时要发出警告。

| 部分 | 是 |
| --- | --- |
| `MoveIntentBlock` | `copyFrom`（每个字段）、`matches`（每个字段）、`reset`（新请求的值），以及用来钳制从网络收到的值的 `sanitise()`：客户端什么都可能发过来。对只在一个 tick 上要求一次变化、而不是持续值的块，`once()` 为 true |
| `ESStateSchema` | 发到网络上的内容，每个字段都要有：`bool`、`varInt`、`f32`、`vec3f`、`utf`，每个都带 `ESStateField.NET` |
| `MoveIntentBlocks.register(String id, Supplier<T>, ESStateSchema<T>)` | 块的类型。id 带命名空间，`mymod:parachute`；注册两次时保留第一个 |
| `MoveInputField.button(type, id, getter, setter)` | 一个按住的按钮：一帧之内取或，tick 里任何一帧按过就保留；可以锁 |
| `MoveInputField.value(type, id, ValueType, default, getter, setter)` | 由最后一次写入决定的持续值：`BOOL`、`FLOAT`、`INT`、`VECTOR2`、`VECTOR3`、`MOVEMENT_MODE`；可以锁，锁会把它放回默认值 |
| `type.declare(id, Merge, List<Pin>, writer, reader[, clearer[, waitsForRelease]])` | 其他任何形式。没有 clearer 就不能锁；`waitsForRelease` 标记一种按下（比如 Jump），被锁挡住后，要等松开才会再算 |
| `input.intentBlock(TYPE)` | 在模式、过渡或模拟前钩子里：这个 tick 的块，请求没带这个块时就是它的默认值。永远不为 null |

字段和引脚的 id 用小写蛇形命名。它们在编辑器里的名字，是由 id 拼成的语言键，放在你模组自己的命名空间下：块是 `mymod.move_input.parachute`（还有 `.desc`），每个字段是 `mymod.move_input.parachute.deploy`（还有 `.desc`），有多个引脚的字段，每个引脚是 `mymod.move_input.parachute.<field>.<pin>`。

要用一个键按下 Deploy：脚本里 `mymod_parachute` 的 **Input Action** 入口 → **Set Movement Input**，**Input** 设为 Parachute，勾上 **Deploy**；或者用 [Player Input 子类](#player-input-子类)里那个重写的 `onProduceInput`。

## 锁

| 调用 | 在 | 做什么 |
| --- | --- | --- |
| `setIgnoreMoveInput(boolean)`、`resetIgnoreMoveInput()`、`isMoveInputIgnored()` | `ControllerComponent` | 一个计数的行走锁：每个 `true` 都要对应自己的一个 `false`。只锁行走：身体仍然可以跳 |
| `setIgnoreLookInput(boolean)`、`resetIgnoreLookInput()`、`isLookInputIgnored()` | `ControllerComponent` | 一个计数的转视角锁 |
| `resetIgnoreInputFlags()` | `ControllerComponent` | 把两种锁都解开，不管是谁加的 |
| `clientIgnoreMoveInput(boolean)`、`clientIgnoreLookInput(boolean)`、`clientResetIgnoreInputFlags()` | `ControllerComponent` | 从服务端调用：发给这个身体所属的玩家，因为行走和视角是在那里做出来的；对其他身体立刻生效 |
| `getControlRotation()`、`setControlRotation(float yaw, float pitch)`、`addYawInput(float)`、`addPitchInput(float)`、`updateRotation()` | `ControllerComponent` | 身体瞄着哪里。`set` 立刻转过去，不管视角锁。`add` 系列遵守锁，用原版的鼠标单位，一直累积到 `updateRotation()` 把它们用掉。在操控这个身体的客户端上，Player Input 每帧结束时都会把它们用掉，不管有没有东西在听；在这台机器上没有东西操控的身体上，要你自己调用 `updateRotation()` |
| `inputLocks().lock(MoveInputField, boolean)`、`isLocked(field)`、`reset()` | `MovementComponent` | 把一个请求字段从每个请求里拿掉，不管是谁写的：**Input Lock Window** 做的就是这个。锁解除后，一直按着的按下要等松开才算 |

`ESEntityRuntime.drivingController(Entity)` 找到玩家操控的身体的控制器。控制器的锁存在于做出行走的那台机器上：玩家自己的客户端。在服务端那份玩家控制器上加的锁什么也挡不住；`client…` 系列就是为此准备的。请求锁（`inputLocks()`）也是在做出请求的地方才起作用。

## 坑

| 现象 | 原因 |
| --- | --- |
| 对你的动作用 Create Editable Copy 失败 | 它的 id 有冒号：注册 `mymod_dash`，不要用 `mymod:dash` |
| 服务端代码永远听不到按键 | 输入只在玩家的客户端上运行。把服务端需要的发过去：Server RPC、数据包，或者请求上的一个按钮 |
| 你的触发器或修饰器读出来是缺失的 | 读取资产时，那一端还没注册它 |
| 你的 Player Input 子类读回来变成了普通的 Player Input | `type()` 没有返回它自己的 id；用 `declare` 的话，注册时就会抛出异常 |
| 键都绑好了，却什么也不动 | 身体上没有东西在听，外面也没有要求，所以 Player Input 什么也不说。加一个脚本入口、一个监听器，或者重写 `onProduceInput` |
| 在处理器里写的按钮一直到不了 Mover | 直接写进了帧缓存的 `block(...)`。用 `set(field, true)` |
| 负载高时，身体走出去又被拉回来 | 有生产者按它读到的世界改变了请求 |
| 你的触发器漏掉了不到一帧的按下 | 它只看了值。也要数 `context.presses()` |
| 从服务端加的锁对玩家不起作用 | 用 `clientIgnoreMoveInput`，它会送到玩家的客户端 |
