# Input in Java

Everything an author makes in the **Input** page of the Resources panel can be made in Java, and a mod can add what the editor cannot: its own triggers and modifiers, rebindable keys, new buttons and values on the movement request, and Java code that steers a body every tick. This page gives each call, the side and thread it runs on, and a short working snippet.

What actions, contexts, triggers and the request are is on [Input](../input/index.md); this page assumes them. Packages below are under `com.lowdragmc.entitystudio`; the input classes are in `runtime.input`.

```mermaid
flowchart LR
    K["Key"] --> C["Input Context"]
    C --> A["Input Action"]
    A --> H["Handler"]
    H --> R["Request"]
    P["Input producer"] --> R
    R --> M["Mover"]
```

## Where Input Runs

| Step | Where | When |
| --- | --- | --- |
| Keys are read; the binding's and the action's triggers and modifiers run | The client of the player steering the body | Every rendered frame, on the client thread |
| **Input Action** handlers run, a script's entries and Java listeners alike | The same client, for the one body it steers | Every frame an action did something |
| Input producers are asked for the request (`produceInput`) | The copy that steers: the player's client for a player's body; the server for a body no player steers | Once a tick, inside the mover's tick |
| The request | Sent to the server every tick, replayed there, and replayed again on the client after a correction | |

A trigger or modifier never runs on the server: the server is told what was asked for, never which keys were down. Server code that has to react to a key needs a packet of your own or a Server RPC.

## Input Actions

```java
// common setup, both sides
InputActions.register("mymod_parachute", new InputActionDef());   // a button: Triggered while held

HoldTrigger hold = new HoldTrigger();
hold.holdSeconds = 0.3f;
InputActions.register("mymod_prone", new InputActionDef().trigger(hold));

InputActions.register("mymod_dash", new InputActionDef().trigger(new PressedTrigger()));
```

| Call | Does |
| --- | --- |
| `InputActions.register(String id, InputActionDef)` | Registers it under `id`, which scripts and contexts then name. Registering an id twice keeps the first |
| `InputActions.get(String)`, `ids()`, `unregister(String)` | Looks one up, lists them, takes one away |
| `new InputActionDef()` | **Value Type** Digital (Bool), **Accumulation** Take Highest Absolute Value, no triggers, no modifiers, no **Input Tags** |
| `.valueType(InputValueType)` | `BOOL`, `AXIS1`, `AXIS2`, `AXIS3`: Digital (Bool), Axis 1D (Float), Axis 2D (Vector 2D), Axis 3D (Vector). Types the **Value** pin of the action's entry |
| `.accumulation(ActionAccumulation)` | `HIGHEST_ABSOLUTE` or `CUMULATIVE`: how several keys on the action combine. Cumulative lets W and S cancel |
| `.trigger(InputTrigger)`, `.modifier(InputModifier)` | Adds to the action's own chains, which run after each binding's |
| `.inputTags(GameplayTag...)`, `.inputTags(GameplayTagContainer)` | The ability input tags the action presses as it starts triggering and lets go as it stops |

::: warning An id with no colon
An action's id is also a file name: **Create Editable Copy** in the Resources panel writes `<id>_copy` to disk, and a colon there fails. Use the string overload with your mod id as a prefix, `mymod_dash`, the way ES names its own `es_move`. The `register(ResourceLocation, ...)` overload makes `mymod:dash`, which has the colon. The same holds for contexts.
:::

Register from common setup, on both sides, as ES registers its own: the scripts that name an action are read on the server too. A registered action is shared and must not change afterwards. It appears, read-only, in the **registered** folder of the Input page, where an author can copy it.

The actions ES ships are `BuiltinInputs.MOVE` (`es_move`), `LOOK`, `JUMP`, `SNEAK`, `SPRINT`, `TOGGLE_FLY`, `ATTACK`, `ATTACK_HEAVY`, `SKILL`, `DODGE`, `BLOCK`, `INTERACT`, `CONFIRM`, `CANCEL`, and the context `BuiltinInputs.DEFAULT_CONTROLS` (`es_default_controls`). What each binds is on [Input Actions](../input/input-actions.md).

## Input Contexts

```java
// common setup, both sides
InputContexts.register("mymod_keys", new InputContextDef()
        .priority(1)
        .bind(new InputBinding(KeySpec.vanilla("key.mymod.parachute"), new InputMappingDef("mymod_parachute")))
        .bind(new InputBinding(KeySpec.raw("key.keyboard.c"), new InputMappingDef("mymod_prone")))
        .bind(new InputBinding(KeySpec.raw("key.keyboard.v"), new InputMappingDef("mymod_dash"))));
```

| Call | Row | Does |
| --- | --- | --- |
| `.priority(int)` | **Priority** | Default 0. Of two live contexts binding one key, the higher takes it and the lower does not see it at all; at equal priority, the one added first. One key is one physical key: a key binding counts as the key it is on now (`KeyCatalogue.physicalKey`) |
| `.perspective(PerspectiveFilter)` | **Live In** | `ANY` (default), `FIRST_PERSON`, `THIRD_PERSON`. A context that is not live binds nothing and suppresses nothing |
| `.bind(InputBinding)` | **Bindings** | One key feeding one action |
| `.suppressing(VanillaInteraction...)` | **Suppress Vanilla** | `BREAK_BLOCK`, `ATTACK_ENTITY`, `SWING_AT_NOTHING`, `USE_BLOCK`, `INTERACT_ENTITY`, `USE_ITEM`, `PICK_BLOCK`: what the mouse buttons stop doing while the context is live |
| `InputContexts.register(String, InputContextDef)` | | As for actions: an id with no colon, common setup, both sides, first registration kept |

| Part | Is |
| --- | --- |
| `new InputBinding(KeySpec key, InputMappingDef mapping)` | One row of **Bindings** |
| `new InputMappingDef(String actionId)` | The action it feeds, with `.trigger(...)` and `.modifier(...)` for this key alone: how one action takes four keys (S negated, A swizzled onto the other axis) |
| `KeySpec.vanilla(String)` | **Key Binding**: a Minecraft key mapping by its name, `key.jump`. The player can rebind it in Controls |
| `KeySpec.raw(String)` | **Raw Key**: a physical key by its input name, `key.keyboard.c`, `key.mouse.left`. Not rebindable. Between contexts it is the same key as a key binding that is on it: one masks the other |
| `KeySpec.axis(String)` | **Axis**: `mouse.x`, `mouse.y` (the mouse; binding one takes the camera over, so something must turn it with Add Control Rotation), `view.turned_yaw`, `view.turned_pitch` (how far the view turned). An axis's value is on X: put a Swizzle on `mouse.y` for the Y of a 2D action |

### Keys the Player Can Rebind

An authored action can only use a raw key or a key Minecraft already has, since key mappings are declared as the game starts. A mod can declare its own, and a context bound to it by name is then rebindable in Controls, listed with the mod's other keys, and checked for conflicts:

```java
// client only: a class the dedicated server never loads
public static final KeyMapping PARACHUTE = new KeyMapping(
        "key.mymod.parachute", InputConstants.Type.KEYSYM, GLFW.GLFW_KEY_G, "key.categories.mymod");

modEventBus.addListener(RegisterKeyMappingsEvent.class, event -> event.register(PARACHUTE));
```

`KeySpec.vanilla("key.mymod.parachute")` then finds it: ES looks a key binding up by name among every mapping the game has, a mod's included. The editor's **Key** picker lists it too.
<!-- check: in game, a context bound to a mod's own KeyMapping follows a rebind in Controls -->

## Triggers and Modifiers of Your Own

A trigger decides when an action fires; a modifier shapes its value. Both are classes in a registry: a kind of your own needs nothing else, and its `@Configurable` fields become its rows in the Inspector and what is saved.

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

| `InputTrigger` | Is |
| --- | --- |
| `String id()` | Its registry id, `mymod:toggle`: what a saved trigger names |
| `TriggerState update(TriggerContext, InputValue, float deltaSeconds)` | Called every frame for every binding it is on, with nothing skipped: `NONE`, `ONGOING` (watched, not yet met: a hold below its time) or `TRIGGERED`. The events (Started, Triggered, Ongoing, Canceled, Completed) come from how the state changes |
| `TriggerKind kind()` | `EXPLICIT` (default: any one met is enough), `IMPLICIT` (all must be met), `BLOCKER` (met forbids the action) |
| `boolean blocks(TriggerState)` | Whether this trigger in that state vetoes the action outright, whatever its kind |
| `isActuated(InputValue)`, `actuationThreshold`, `lastValue` | Whether a value counts as pressed (**Actuation Threshold**, default 0.5, against its length); the value of the previous frame |
| `reset()`, `debugState()`, `copy()` | Forget what it remembered; what the debugger shows; a fresh copy with the same authored numbers. Each binding runs its own copy, so two keys never share a timer |

`TriggerContext` gives `stateOf(String actionId)` (another action's state, a frame late if it has not been evaluated yet: what a chord reads), `now()` (seconds, monotonic), `presses()` and `releases()` (how often the key went down and up since the last frame, so a tap between two frames is not lost). It reads nothing of the world on purpose. `TimedTrigger` (`runtime.input.triggers`) is a base that counts `heldSeconds` while the value is actuated.

| `InputModifier` | Is |
| --- | --- |
| `String id()` | Its registry id |
| `InputValue modify(InputValue, float deltaSeconds)` | This step's output. The binding's modifiers run first, then the action's, each in order; whatever it returns is turned back into the action's value type before the next |
| `reset()`, `copy()` | As for a trigger |

`InputValue` has `x()`, `y()`, `z()`, `type()`, `magnitude()`, `times(float)`, `withComponents(x, y, z)`, and `InputValue.of(...)` for each width.

| Shipped kind | Id | Fields |
| --- | --- | --- |
| `DownTrigger` | `es:down` | |
| `PressedTrigger` | `es:pressed` | |
| `ReleasedTrigger` | `es:released` | |
| `HoldTrigger` | `es:hold` | `holdSeconds` 1, `oneShot` false |
| `HoldAndReleaseTrigger` | `es:hold_and_release` | `holdSeconds` 0.5 |
| `TapTrigger` | `es:tap` | `releaseSeconds` 0.2 |
| `RepeatedTapTrigger` | `es:repeated_tap` | `taps` 2, `repeatSeconds` 0.5, `releaseSeconds` 0.2 |
| `RepeatedPressTrigger` | `es:repeated_press` | `presses` 2, `repeatSeconds` 0.3 |
| `PulseTrigger` | `es:pulse` | `triggerOnStart` true, `intervalSeconds` 1, `limit` 0 |
| `ChordTrigger`, `ChordBlockerTrigger` | `es:chord`, `es:chord_blocker` | `chordAction`, an `AssetRef`: `AssetRef.of("es_sneak")` |
| `DeadZoneModifier` | `es:dead_zone` | `lower` 0.2, `upper` 1, `shape` `RADIAL` |
| `NegateModifier` | `es:negate` | `x`, `y`, `z`, all true |
| `ResponseCurveModifier` | `es:response_curve` | `x`, `y`, `z` 1 |
| `ScalarModifier` | `es:scalar` | `x`, `y`, `z` 1 |
| `ScaleByDeltaTimeModifier` | `es:scale_by_delta_time` | |
| `SmoothModifier` | `es:smooth` | `speed` 10 |
| `SwizzleModifier` | `es:swizzle` | `order` `YXZ` |

How each behaves: [Triggers and Modifiers](../input/triggers-and-modifiers.md). In the editor, the **Type** menu of a trigger or modifier row lists every registered kind, yours among ES's, by name. The name is the lang key `es.input.trigger.mymod_toggle` (a modifier: `es.input.modifier.mymod_clamp`); with no such key, the menu shows the id.

## Contexts at Run Time

| Way | Call | Notes |
| --- | --- | --- |
| While a prefab is on the player | An **Input Context** component; `InputContextComponent.setContextRef(String)`, `contextRef()` | Live while the component runs; counted, so two components naming one context bind it once |
| While your code wants it | `MappingContexts.add(String ref)`, `add(ref, boolean ignoreHeldKeys)`; `remove(ref)`, `remove(ref, ignoreHeldKeys)`; `isAdded(ref)` | The local player's alone, on the client thread. Counted: added twice, removed twice. Cleared as the client leaves its world. `ignoreHeldKeys` (default true): a key already down as the change happens means nothing to an on/off action until it is let go |
| For a span of a montage | The **Input Context Window** notify | See [Input in Scripts](../input/input-in-scripts.md) |

```java
// client thread, while the local player aims
MappingContexts.add("mymod_aiming");
// ...and when they stop
MappingContexts.remove("mymod_aiming");
```

From code that runs on both sides, add only where the body is the local player's, as the **Add Mapping Context** node does: `body.level().isClientSide() && ESEntityRuntime.isLocallyControlled(body)`.

## Hearing Actions

| Way | Runs | For |
| --- | --- | --- |
| Override `onProduceInput` in a [Player Input subclass](#player-input-subclasses) and read `action(id)` | Once a tick, on the steering client | A level: something held |
| `PlayerInputComponent.ON_INPUT_ACTION.listen(input, Map.of("action", id), handler)` | Every frame the action did something, on the steering client | What a script's **Input Action** entry does: presses, taps, events |
| `ActionSource.Holder.get().state(String id)` | Anywhere on the client | Reading an action outside a body; silent on a server |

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

A listener counts as a script listening: with it, Player Input states the look and the facing on every request.

| `ActionInstance` | Is |
| --- | --- |
| `value()` | The `InputValue` this frame |
| `state()` | `TriggerState`: `NONE`, `ONGOING`, `TRIGGERED` |
| `event()`, `fires(TriggerEvent)` | `TriggerEvent`: `NONE`, `STARTED`, `TRIGGERED`, `ONGOING`, `CANCELED`, `COMPLETED`. A frame that goes straight from nothing to triggered reports Triggered, and `fires(STARTED)` is true on it as well |
| `elapsedSeconds()`, `triggeredSeconds()` | How long it has been ongoing or triggered; how long triggered. On the frame it is `CANCELED` or `COMPLETED`, the first still says how long the press lasted, and on `COMPLETED` the second how long it triggered (0 on `CANCELED`); both are 0 again from the next frame |

`ActionSource.viewPerspective()` is the perspective this machine looks through (`ViewPerspective`, with `isFirstPerson()` and `isThirdPerson()`); `NONE` where there is no camera.

## Writing the Request

Every tick the mover asks for a request: what the body wants this tick. It is built from nothing each time, so what nobody writes is off: a button nobody holds this tick is up, and a push nobody makes is a stop. Everything writes it through a `MoveIntentBuilder` (`core.movement`).

| Method | Writes | Combines |
| --- | --- | --- |
| `move(float forward, float strafe)` | The push: forward along where the body looks, strafe to the left (A gives +1), each −1 to 1 | Added; clamped to length 1 once, when the request is built |
| `moveVelocity(float x, float y, float z)` | A velocity instead of a push, blocks per second, world space | Last write; wins over `move` |
| `look(float yaw, float pitch)` | Where the controller looks: the frame `move` is measured in, and what makes the body count as aimed | Last write |
| `orientTo(x, y, z)`, `orientToYaw(float)`, `orientToNothing()` | Which way to face this tick (a world direction, a heading), or deliberately do not turn | Last write |
| `suggestMode(String)` | A mode to be put in; the mode's rules still decide | Last write |
| `flag(int MoveFlags, true)` | Holds buttons: `JUMP`, `SNEAK`, `SPRINT`, `DESCEND`, `PRONE`, `TOGGLE_FLY` | Or: anybody holding it holds it. `flag(..., false)` clears nothing |
| `set(MoveInputField, Object... values)` | Any field of any block by its declaration, the way **Set Movement Input** writes: `set(CharacterIntentBlock.JUMP, true)`, `set(CharacterIntentBlock.MOVE, new Vector2f(1, 0))` | The field's own rule |
| `clear(MoveInputField)` | Takes a field back out, whatever wrote it, as a lock does | |
| `block(MoveIntentBlockType<T>)`, `character()` | A block to write into directly | Last write, and only in a producer's own `produceInput` |
| `forward()`, `strafe()`, `yaw()`, `pitch()`, `flags()`, `peek(type)`, `peekCharacter()`, `wrote(field)` | Reads what is written so far, without writing | |
| `orientationDecided()` | Whether anything said where to face, either way | |
| `touched()`, `contributions()` | Whether anybody wrote anything; how many writes so far | |

The fields of the character block, `CharacterIntentBlock`, as **Set Movement Input** lists them:

| Field | Row | Pin | Combines |
| --- | --- | --- | --- |
| `MOVE` | **Move** | Vector 2D: X forward, Y strafe | Added |
| `VELOCITY` | **Velocity** | Vector, blocks per second | Last write; beats Move |
| `ORIENTATION_INTENT` | **Orientation Intent** | Vector, a world direction | Last write |
| `CONTROL_ROTATION` | **Control Rotation** | **Yaw**, **Pitch** | Last write |
| `SUGGESTED_MOVEMENT_MODE` | **Suggested Movement Mode** | A mode | Last write |
| `JUMP`, `CROUCH`, `SPRINT`, `DESCEND`, `TOGGLE_FLIGHT`, `PRONE` | **Jump**, **Crouch**, **Sprint**, **Descend**, **Toggle Flight**, **Prone** | Boolean, true | Held by anybody, held |

::: warning A frame cache keeps only fields
A handler that runs every frame writes into a cache, `intent()` or `externalIntent()`, and the tick takes the frames since the last one field by field: a button any frame pressed, the last frame's push and levels. Only what went through `set` or the named methods is handed on. A direct write into `block(...)` reaches the request only from a producer's own `produceInput`.
:::

## Input Producers

An input producer is a component the mover asks, inside its own tick, what the body wants. **Player Input**, **Walk Forward** and an AI's **Nav Mover** are producers. Every producer on the mover's tree writes into the same builder, in tree order.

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

| `InputProducerComponent` | Is |
| --- | --- |
| `produceInput(int simTick, MoveIntentBuilder out)` | This tick's contribution. `out` arrives with the body's own facing as its look, so forward means forward. `simTick` is the number the request is recorded under |
| `onOrientationOverridden()` | A Turn Window overruled the facing this tick: forget a facing you were going to keep asking for |

::: warning Emit what was asked, not what the world is
The request is recorded and replayed: the server runs it, and a correction runs it again, without asking the producer twice. A producer that reads the world (is there water, is there a wall) and changes the request by it decides on one copy what the other cannot reproduce. Emit a button and let a movement mode do the reading. Nothing here runs on a watching client.
:::

On a player's body the producers run on the player's client and their writes go up with the request. On a body no player steers they run on the server.

## Player Input Subclasses

**Player Input** is the producer that turns a person's keys and the prefab's scripts into the request. Subclass it to add to what it asks, or to face some other way.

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

| Part | Is |
| --- | --- |
| `static ESComponentType declare(String id, Supplier<? extends PlayerInputComponent>)` | The type to register. It brings what a plain registration would lose: one to an object, running in first person too, and the **Input Context** and **Controller** it adds beside itself. Throws when the class's `type()` does not answer `id` |
| `String type()` | Must return its own id |
| `onProduceInput(int simTick, MoveIntentBuilder out)` | What it asks for this tick. `super` drains the scripts' frames, states the look, runs `produceOrientation` and, with **Base Relative Movement**, re-expresses it all against the platform underfoot. With no script listening and nothing asked from outside, `super` says nothing. Override without calling `super` to produce entirely from Java |
| `produceOrientation(MoveIntentBuilder out)` | Where to face. The default follows **Orient To Movement** and **Finish Turns**. Leave a script's facing alone unless overruling it is the point: `out.orientationDecided()` |
| `onSteeringInterrupted()` | Called once per gap in the ticks it spoke for, and before the first: forget anything that belonged to the steering that stopped |
| `action(String id)` | The action's `ActionInstance` on this client; silent on a server |
| `intent()`, `externalIntent()` | The frame cache the handlers write into; what other objects ask of this body, see below |
| `steeredHere()`, `orientsToMovementNow()`, `inputListenerCount()` | Whether this machine steers the body; whether the body faces its movement right now; how many listen: a script counts once however many entries it has, as a Java listener does |

| Row | Get / set |
| --- | --- |
| **Orient To Movement (Third Person)** | `orientRotationToMovement()`, `setOrientRotationToMovement(boolean)` |
| **Orient To Movement (First Person)** | `orientRotationToMovementFirstPerson()`, `setOrientRotationToMovementFirstPerson(boolean)` |
| **Finish Turns** | `maintainLastInputOrientation()`, `setMaintainLastInputOrientation(boolean)` |
| **Base Relative Movement** | `useBaseRelativeMovement()`, `setUseBaseRelativeMovement(boolean)` |

These are read where the request is made, on the steering player's client: set them there. What each does: [Turning](../character-movement/turning.md).

## Steering Another Body

`externalIntent()` on a body's **Player Input** is what other code asks of that body: a vehicle steering its passenger, a script steering a summoned pet. Each write is filed under the frame it arrived in, combined with the body's own by the same rules, and taken by the next tick; ask again every tick.

```java
PlayerInputComponent input = ESEntityRuntime.find(pet, PlayerInputComponent.class);
MoveIntentBuilder ask = input == null ? null : input.externalIntent();
if (ask != null) {
    ask.move(1f, 0f);                         // walk forward this tick
    ask.set(CharacterIntentBlock.JUMP, true); // and hold jump
}
```

It counts on the copy that makes the body's request: the server for a body no player steers, a player's own client for theirs. Written on the server for a player's body, it is never read.

## Input Blocks of Your Own

The request is made of blocks: the character block, and any block a feature declares. A block with declared fields is on every **Set Movement Input** node with no node written for it, travels with the request to the server and through every replay, and its lockable fields are offered by the **Input Lock Window**. A movement mode reads it.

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

Load the class in common setup, on both sides, before a packet can arrive (`ParachuteInputs.TYPE.id();`): a block registers as its class loads, and the server decodes requests without ever running a producer. The mode that reads it is the parachute on [Movement in Java](./movement.md#a-movement-mode); it lists `ParachuteInputs.TYPE` in its `inputBlocks()`, which is how the editor knows which movers read it and how **Set Movement Input** knows to warn when nothing on the body does.

| Part | Is |
| --- | --- |
| `MoveIntentBlock` | `copyFrom` (every field), `matches` (every field), `reset` (a fresh request's values), and `sanitise()` to clamp what came off the wire: a client can send anything. `once()` true for a block that asks for a change on one tick rather than a level |
| `ESStateSchema` | What goes on the wire, every field: `bool`, `varInt`, `f32`, `vec3f`, `utf`, each with `ESStateField.NET` |
| `MoveIntentBlocks.register(String id, Supplier<T>, ESStateSchema<T>)` | The block's type. Ids are namespaced, `mymod:parachute`; registering twice keeps the first |
| `MoveInputField.button(type, id, getter, setter)` | A held button: or'd within a frame, kept by any frame of the tick that pressed it; lockable |
| `MoveInputField.value(type, id, ValueType, default, getter, setter)` | A level the last write decides: `BOOL`, `FLOAT`, `INT`, `VECTOR2`, `VECTOR3`, `MOVEMENT_MODE`; lockable, a lock putting it back to the default |
| `type.declare(id, Merge, List<Pin>, writer, reader[, clearer[, waitsForRelease]])` | Any other shape. Without a clearer it is not lockable; `waitsForRelease` marks a press (like Jump) that a lock holds back until it is let go |
| `input.intentBlock(TYPE)` | In a mode, a rule or a pre-simulation hook: this tick's block, or its defaults when the request carried none. Never null |

Field and pin ids are lower snake case. Their names in the editor are lang keys built from the ids, under your mod's own namespace: the block `mymod.move_input.parachute` (with `.desc`), each field `mymod.move_input.parachute.deploy` (with `.desc`), and each pin of a field with several, `mymod.move_input.parachute.<field>.<pin>`.

To press Deploy from a key: a script's **Input Action** entry for `mymod_parachute` → **Set Movement Input** with **Input** Parachute and **Deploy** ticked; or the `onProduceInput` override in [Player Input Subclasses](#player-input-subclasses).

## Locks

| Call | On | Does |
| --- | --- | --- |
| `setIgnoreMoveInput(boolean)`, `resetIgnoreMoveInput()`, `isMoveInputIgnored()` | `ControllerComponent` | A counted lock on walking: each `true` needs its own `false`. The walk only: the body may still jump |
| `setIgnoreLookInput(boolean)`, `resetIgnoreLookInput()`, `isLookInputIgnored()` | `ControllerComponent` | A counted lock on turning the view |
| `resetIgnoreInputFlags()` | `ControllerComponent` | Frees both, whoever took them |
| `clientIgnoreMoveInput(boolean)`, `clientIgnoreLookInput(boolean)`, `clientResetIgnoreInputFlags()` | `ControllerComponent` | From the server: sent to the player whose body it is, where the walk and the view are made; taken at once for any other body |
| `getControlRotation()`, `setControlRotation(float yaw, float pitch)`, `addYawInput(float)`, `addPitchInput(float)`, `updateRotation()` | `ControllerComponent` | Where the body is aimed. `set` turns it at once and ignores the look lock. The `add` forms respect the lock, take vanilla's mouse units and collect until `updateRotation()` spends them. On the client steering the body, Player Input spends them at the end of every frame, whether or not anything listens; on a body nothing steers from this machine, call `updateRotation()` yourself |
| `inputLocks().lock(MoveInputField, boolean)`, `isLocked(field)`, `reset()` | `MovementComponent` | Takes one request field out of every request, whoever wrote it: what an **Input Lock Window** does. A held press waits for its release after the lock goes |

`ESEntityRuntime.drivingController(Entity)` finds the controller of the body a player steers. The controller's locks live on the machine that makes the walk: a player's own client. A lock taken on the server's copy of a player's controller stops nothing; that is what the `client…` forms are for. Request locks (`inputLocks()`) bite where the request is made, too.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| Create Editable Copy of your action fails | Its id has a colon: register `mymod_dash`, not `mymod:dash` |
| Server code never hears the key | Input runs on the player's client only. Send what the server needs: a Server RPC, a packet, or a button on the request |
| A trigger or modifier of yours loads as missing | Not registered on that side when the asset was read |
| Your Player Input subclass loads back as plain Player Input | `type()` does not return its own id; `declare` would have thrown at registration |
| Every key bound, nothing moves | Nothing listens on the body and nothing is asked from outside, so Player Input says nothing. Add a script entry, a listener, or override `onProduceInput` |
| A button written in a handler never reaches the mover | Written straight into `block(...)` in a frame cache. Use `set(field, true)` |
| The body walks, then snaps back, under load | A producer that changes the request by what it reads of the world |
| A press shorter than a frame is lost by your trigger | It looked at the value only. Count `context.presses()` too |
| A lock from the server does nothing to a player | Use `clientIgnoreMoveInput`, which reaches their client |
