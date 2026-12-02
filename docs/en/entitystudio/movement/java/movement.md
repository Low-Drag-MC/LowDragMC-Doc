# Movement in Java

Every movement node is a thin layer over a Java method, and some things are Java only: scheduling a layered move, hearing a mode change, adding a movement mode, a rule, a kind of move, effect or modifier. This page gives every call a mod uses to find a body's mover, read it, push it, change its terms, hear what it does, and extend it, with the side each call belongs on.

What the pieces are is on [Character Movement](../character-movement/index.md) and [Moves from Scripts](../moves/index.md); this page assumes them. Packages below are under `com.lowdragmc.entitystudio`.

## Finding the Mover

```java
MovementComponent mover = ESEntityRuntime.drivingMover(entity); // null: Minecraft moves this body
if (mover instanceof CharacterMovementComponent character && character.isOnGround()) {
    // ...
}
```

| Call | Answers |
| --- | --- |
| `ESEntityRuntime.drivingMover(Entity)` | The mover in charge of the body: the first enabled mover on a prefab the entity wears with the `control` switch (**Replace**, **Moves Only**, **Logic**). Null for a body Minecraft moves, such as one wearing its prefab as **Skin**. Ask this before you steer or queue anything |
| `ESEntityRuntime.mover(Entity)` | Any enabled mover on anything the entity wears, one that only watches the body included (wings on a pig read the pig). For reading |
| `esObject.getComponentInChildren(CharacterMovementComponent.class)` | The mover on one prefab's tree |
| `TemporaryMovers.isLent(Entity)` | Whether the body is moved by a mover ES lent it for one move, see [Bodies With No Mover](#bodies-with-no-mover) |

`MovementComponent` (`runtime.movement`) is the mover itself. **Character Movement** is `CharacterMovementComponent`, its one shipped subclass: the six character modes, jumping, and the questions only a body with legs answers. How the prefab is worn decides who moves it, see [How It Is Worn](../../prefabs/in-the-world.md#how-it-is-worn).

## Which Copy, Which Thread

The same body has a mover on the server, on the client of the player steering it, and on every other client that sees it. `mover.role()` says which copy you hold.

| `MovementRole` | The copy | `role().simulates()` |
| --- | --- | --- |
| `AUTHORITY` | The server's. What it decides is what happened | Yes |
| `AUTONOMOUS` | The steering player's client. Moves at once from its own input, and is corrected when the server disagrees, replaying its recent ticks | Yes, and again on every replay |
| `SIMULATED` | Every other client's. Shown the server's frames, a few ticks behind; it reads, it does not decide | No |

How a call reaches the other copies depends on what it changes. The same rule for the nodes is on [Which Side Queues It](../moves/index.md#which-side-queues-it).

| What it changes | Calls | Made on the server alone | Made on the steering client alone |
| --- | --- | --- | --- |
| The replicated state | `queueLayeredMove`, `cancelLayeredMove(s)`, `clearLayeredMoves`, `cancelMovementEffects`, `queueModifier`, `cancelModifier(s)` | Holds. The steering player is corrected once: a small snap, a round trip late | Refused (false, 0, `NO_HANDLE`) and logged once, unless called from inside the simulation |
| The replicated state | `cancelFeaturesWithTag` | Holds. The steering player is corrected once | Undone by the next correction |
| One tick's event | `queueInstantEffect`, `setVelocity`, `scheduleInstantEffect`, `scheduleLayeredMove`, `queueNextMode`, `setGravityOverride`, `setUpDirectionOverride` | Holds. The steering player is corrected once | A prediction: kept only if the server's own code makes the same call for the same frame |
| Both, on the same frame | `scheduleInstantEffectAsAuthority`, `scheduleLayeredMoveAsAuthority` | Holds on the server and the steering client together, about 0.3 s later, with no correction | Refused (false) |
| This copy only | `addGameplayTag(s)`, `removeGameplayTag(s)`, `settings()` numbers, the component's own setters, listeners, a mixer | This copy only: never sent, never rolled back | This copy only |

A call made inside the simulation, from a [pre-simulation or mode-change hook](#hooks-inside-the-simulation), runs on every copy that simulates the tick, from the same request, so the server and the steering client make it together: predicted, with no delay and no correction. That is how **Air Jumps** queues its jumps, and the Java way to start a move off a button of the request.

::: warning Not from the code that hears the key
A player's keys are read on their own client, so code that reacts to a key runs there, and a layered move or modifier queued there would be a guess the server never made. The **Queue Layered Move** and **Queue Movement Modifier** nodes do nothing on a client and say so in the log, once. Send the decision to the server and queue it there, or put a button on the request and queue the move from inside the simulation. A player's own dash is a predicted montage, see [Playing Ahead of the Server](../../animation/montages/multiplayer.md#playing-ahead-of-the-server).
:::

The Java calls hold to the same rule. `queueLayeredMove(LayeredMove)` and `queueModifier(MovementModifier)`, and the calls that cancel moves and modifiers (all but `cancelFeaturesWithTag`), called on a client between ticks are refused (false, `NO_HANDLE`) and log once: `MovementComponent.queueLayeredMove was called on a client, outside the body's simulation, and did nothing`. Called from a [pre-simulation or mode-change hook](#hooks-inside-the-simulation), they are the simulation's and are taken on every copy that runs it.

Call everything here from the game thread of the copy's side: the server thread for the server's copy, the client thread for a client's. A single-player world runs both in one process, each with its own copy of the body. The getters marked thread-safe below may also be read from an Animation Blueprint's [Java Update](../../animation/animation-blueprint/java-updates.md) on a worker thread.

## Reading the Body

| Method | Returns | Thread-safe |
| --- | --- | --- |
| `getVelocity()`, `velocity(Vector3f dest)` | The body's own velocity, blocks per second, world space. A platform's carry is left out. The second form fills `dest` and allocates nothing | ✔ |
| `getWorldVelocity()` | `getVelocity()` plus the platform's velocity where the body stands | |
| `getGroundSpeed()`, `horizontalSpeed()` | Speed along the body's ground, across its own up | ✔ |
| `verticalSpeed()` | Speed along the body's up | |
| `getMaxSpeed()`, `maxSpeed()` | The current mode's top speed as authored, for the stance it is in (flying: **Flight Speed**, times **Flight Sprint Multiplier** only while sprinting): what an animation divides its play rate by | ✔ |
| `modifiedMaxSpeed()` | The same under the running modifiers: what the body actually moves at. Server thread | |
| `getMovementModeName()`, `modeId()` | The mode id, `es:walking` and so on; empty before it has one | ✔ |
| `isMovementMode(String)` | Whether it is in that mode. Prefer tags: a mode added later carries the same tag | ✔ |
| `getMovementIntent()` | Which way the body is trying to go, length 0 to 1. Replicated: every client has it | ✔ |
| `getLastInputVector()` | The push it was last asked for. Zero on a watching client | ✔ |
| `getActorYaw()`, `getActorPitch()`, `getActorRoll()` | Where the body faces, degrees, Minecraft's signs; `orientation(Quaternionf)` as one rotation | ✔ |
| `getControlYaw()`, `getControlPitch()`, `hasControlRotation()` | Where it is told to look; its own facing while nothing steers it | ✔ |
| `getAngularVelocityDegrees()` | How fast it turned over the last tick, (pitch, yaw, roll) degrees per second | ✔ |
| `getMovementBase()`, `getMovementBasePart()`, `getMovementBaseVelocity()` | What it stands on and is carried by, see [Platforms, Gravity and Up](../character-movement/platforms-and-gravity.md) | `getMovementBasePart` only |
| `getGravityAcceleration()`, `getUpDirection()` | What it falls under, blocks per second squared; which way is up for it, never zero. `worldToGravity(Quaternionf)` turns the world's up onto the body's | ✔ |
| `getGameplayTags()`, `hasGameplayTag(GameplayTag, boolean exact)` | The tags it holds, see [Tags](#tags) | `hasGameplayTag` only |
| `hasLayeredMoves()`, `findActiveLayeredMoveByType(Class)` | Whether a move runs; a copy of the first running one of a class | |
| `state()`, `settings()` | The live `MoveState` and `SharedSettings`. Read them; write through the calls on this page | |

The ✔ is for the first method of a row; the other forms there read the same number on the game thread.

`CharacterMovementComponent` adds the questions a body with legs answers. All are thread-safe but the last two.

| Method | True when |
| --- | --- |
| `isOnGround()` | Its mode carries `mover.is_on_ground` (walking) |
| `isAirborne()`, `isFalling()`, `isFlying()`, `isGliding()`, `isSwimming()`, `isClimbing()` | Its mode carries `mover.is_in_air`, `mover.is_falling`, `mover.is_flying`, `mover.is_gliding`, `mover.is_swimming`, `mover.is_climbing` |
| `isCrouching()` | It holds `mover.stance.is_crouching` |
| `isSprinting()` | It is sprinting and something asks it to move |
| `isGrounded()` | Its feet touch a floor, whatever the mode: also while swimming or climbing over one |
| `getGroundNormal()`, `groundNormal(Vector3f)` | The floor's facing, world space; zero off the ground |
| `canActorJump()` | It is on the ground, so a jump may start |
| `tryGetFloorCheckHitResult(FloorCheckResult out)` | This copy's last floor check found one. False on a watching client, which never looks |

For diagnostics: `correctionsApplied()`, `correctionDistance()`, `scheduledReplays()` and `rollbackEpoch()` count the corrections and replays this copy has had, see [Debugging](../character-movement/debugging.md).

## Steering a Body Your Code Drives

These write this copy's input for the next tick, for a body nothing else steers: a mob or a prop your server code moves. For anything that steers every tick, an input producer is the tidier shape, see [Input Producers](./input.md#input-producers).

| Method | Does |
| --- | --- |
| `addInputVector(float x, float y, float z)`, `addInputVector(Vector3fc)` | Adds to this tick's push, world space: length 1 is full speed, and the total is clamped to 1, so two systems each pushing fully do not make double speed. Cleared after each tick: call it every tick. Dropped while the controller's move lock is held |
| `setVelocityInput(Vector3fc)` | Asks for a velocity this tick, blocks per second, world space. Replaces any push; zero means stop. Dropped while the move lock is held |
| `setOrientationIntent(Vector3fc)` | Which way to face this tick, a world direction; zero keeps the facing. Nothing turns a body unless something asks |
| `setControlRotation(float yaw, float pitch)`, `clearControlRotation()` | Where the body looks, apart from where it faces: what aim offsets and the Leashed To Look turn read. Kept until cleared |
| `setSuggestedMovementMode(String)` | A mode to be put in on this tick; the mode's rules still decide |
| `setIntentFlag(int flag, boolean on)` | Holds a `MoveFlags` button down until set off: `JUMP`, `SNEAK`, `SPRINT`, `DESCEND`, `PRONE`, `TOGGLE_FLY`. Input producers on the body rewrite every flag on each tick they ask for anything |
| `commandIntentFlag(int flag, boolean on)` | The same, held over whatever the producers say |
| `pulseIntentFlag(int flag)` | Holds it for exactly one simulated tick: one jump |
| `setJumpHeld(boolean)`, `setSprintHeld(boolean)`, `setSneaking(boolean)` | `CharacterMovementComponent`: `setIntentFlag` for those buttons |
| `jump()` | `CharacterMovementComponent`: queues a jump on this copy's next tick, standing or not, at the jump speed as Minecraft scales it (jump strength, the block, Jump Boost), with a sprinting jump's forward push. As Minecraft's jump does, it posts NeoForge's `LivingJumpEvent`, and on a server player costs food and counts the Jump statistic; not again on a replay. `canActorJump()` says whether it should |
| `setSprinting(boolean)` | `CharacterMovementComponent`: starts or stops the sprint itself, past the sprint rules, on the next tick |
| `isMoveInputIgnored()`, `controller()` | Whether the body's **Controller** holds a move lock; the controller |

::: warning Not for a player's body
A player's walk is made on their own client and only replayed on the server. A push, flag or velocity added on the server is one the player's client never made, so the client is corrected for it. Steer a player's body through its request: [Writing the Request](./input.md#writing-the-request).
:::

## Layered Moves

A layered move is a movement that lasts: a knockback, a launch, a dash, a montage's travel. It lives in the body's state, so it is replayed with everything else. The kinds and how they mix are on [Layered Moves](../moves/layered-moves.md).

```java
// server thread: a boost pad the server decided on
MovementComponent mover = ESEntityRuntime.drivingMover(player);
if (mover != null) {
    LinearVelocityMove boost = LinearVelocityMove.push(
            new Vector3f(0f, 0f, 20f), 0.15f, MoveMixMode.OVERRIDE_EXCEPT_VERTICAL_VELOCITY);
    boost.space = LinearVelocityMove.Space.START_RELATIVE; // +Z is wherever the body faces when it starts
    boost.finish.clampTo(4.3f);                            // hand the body back no faster than a walk
    boost.tagged(GameplayTag.of("mymod.boost"));           // so Cancel Features With Tag can end it
    mover.scheduleLayeredMoveAsAuthority(boost);           // the same frame here and on the player's client
}
```

That carries the body about 3 blocks forward (20 blocks a second for 0.15 s), keeps gravity working, and leaves it at walking speed.

| Method | Does |
| --- | --- |
| `boolean queueLayeredMove(LayeredMove)` | Starts it on this copy's next tick. False when 8 moves already run or wait, and on a client outside the simulation (see above) |
| `boolean scheduleLayeredMove(LayeredMove)` | Starts it on this copy **Event Scheduling Min Delay** from now (0.3 s, rounded up to whole ticks). Two copies that both schedule it from their own code start it on the same frame. False on a watching client, and when the queue is full |
| `boolean scheduleLayeredMoveAsAuthority(LayeredMove)` | Server only: schedules it as above and tells the steering player's client, which starts it on the same frame. False anywhere but the server |
| `boolean cancelLayeredMove(LayeredMove)` | Ends that very move, if it still runs. This and the calls of the next two rows are refused on a client outside the simulation, as `queueLayeredMove` is |
| `boolean cancelLayeredMoves(LayeredMoveType<?>)` | Ends every move of a kind: `LinearVelocityMove.TYPE` |
| `boolean clearLayeredMoves()`, `int cancelMovementEffects()` | End every move, a montage's travel included; the second counts them |
| `boolean cancelFeaturesWithTag(GameplayTag, boolean exact)` | Ends every move and modifier carrying the tag, see [Tags](#tags) |
| `<T extends LayeredMove> T findActiveLayeredMoveByType(Class<T>)` | A copy of the first running one of that class, or null. A copy: change a move by cancelling it and queueing another |

### What Every Move Has

| Field | Default | Is |
| --- | --- | --- |
| `mixMode` | `ADDITIVE_VELOCITY` | How it mixes with the mode: `ADDITIVE_VELOCITY`, `OVERRIDE_VELOCITY`, `OVERRIDE_ALL`, `OVERRIDE_EXCEPT_VERTICAL_VELOCITY` (`MoveMixMode`) |
| `priority` | 0 | Which of two overriding moves wins; a tie goes to the one running longer |
| `duration` | 0 | Seconds. 0 is exactly one tick; negative lasts until cancelled |
| `elapsed` | 0 | Seconds it has run. State: it rolls back |
| `finish` | Maintain | What it leaves behind: `finish.maintain()`, `finish.stop()`, `finish.settleAt(x, y, z)`, `finish.clampTo(maxSpeed)` |
| `gameplayTags`, `tagged(GameplayTag...)` | none | Tags the body holds while it runs, and what Cancel Features With Tag ends it by |

### The Built-in Moves

`core.movement.layered`. The fields named after a factory are public: set them before you queue the move.

| Class | Id | Made with |
| --- | --- | --- |
| `LinearVelocityMove` | `es:linear_velocity` | `impulse(x, y, z)`: one tick, `OVERRIDE_VELOCITY`, a knockback. `push(Vector3f perSecond, float seconds, MoveMixMode)`. Fields `velocity`, `fadeOut`, `space` (`WORLD`, `START_RELATIVE`, `ALWAYS_RELATIVE`) |
| `JumpImpulseMove` | `es:jump_impulse` | `of(float upwardsSpeed, float seconds)` |
| `JumpToMove` | `es:jump_to` | `of(float distance, float height, float seconds)`; `useBodyYaw`, `jumpYaw` |
| `MoveToMove` | `es:move_to` | `between(Vector3dc from, Vector3dc to, float seconds)`; `restrictSpeedToExpected` |
| `MoveToDynamicMove` | `es:move_to_dynamic` | `new MoveToDynamicMove()`, then `start`, `target`, `duration`, `locationEntity` (an entity id to follow), `restrictSpeedToExpected` |
| `RadialImpulseMove` | `es:radial_impulse` | `pushFrom(x, y, z, float radius, float magnitude)`; `push`, `noVerticalVelocity`, `useFixedWorldDirection`, `locationEntity` |
| `LaunchMove` | `es:launch` | `of(x, y, z, String forceMode)` |
| `MultiJumpMove` | `es:multi_jump` | `of(int maximumInAirJumps, float upwardsSpeed)` |
| `MontageRootMotionMove` | `es:montage_root_motion` | Not by hand: the Animation Blueprint of a montage played with a reference asks for it with `requestMontageMove`, which rides the steering client's request so the server starts it on the same tick, see [Root Motion](../../animation/montages/root-motion.md) |

### Queueing an Author's Move

A move an author drew as a movement graph, or any move in the **Queue Layered Move** picker, is made by name, with its parameters by the names its pins have:

```java
LayeredMove jump = LayeredMoveClass.of(MoveGraphs.JUMP_TO.toString()) // or a movement graph's reference, as the Move pin holds it
        .with("Jump Height", 3f)                                      // a parameter left out keeps the move's own default
        .create(body);                                                // null when nothing here has that move
if (jump != null) {
    TemporaryMovers.start(body, jump);
}
```

### Bodies With No Mover

`TemporaryMovers.start(Entity, LayeredMove)` runs a move on any body. One with a mover in charge has it queued; a vanilla mob is lent a small built-in **Character Movement** for the length of the move, its AI and vanilla's knockback suspended, and has it taken away after, see [Bodies Without Character Movement](../moves/index.md#bodies-without-character-movement). Call it on the server: on a client it does nothing and returns false, whether the body has a mover or not. False too for a body that cannot carry a prefab. Instant effects and modifiers are not lent a mover: on such a body there is nothing to queue them on.

## Instant Effects

An instant effect writes the body's state once, before its next tick, and is gone: a teleport, a jump's kick, a mode, gravity. See [Instant Effects](../moves/instant-effects.md).

```java
// server thread: send a player back to the world spawn, facing south
BlockPos spawn = serverLevel.getSharedSpawnPos();
mover.scheduleInstantEffectAsAuthority(
        TeleportEffect.to(spawn.getX() + 0.5, spawn.getY(), spawn.getZ() + 0.5).facing(0f));
```

| Method | Does |
| --- | --- |
| `boolean queueInstantEffect(InstantMoveEffect)` | On this copy's next tick. False on a watching client |
| `boolean scheduleInstantEffect(InstantMoveEffect)` | On this copy, **Event Scheduling Min Delay** from now. Two copies that both schedule it run it on the same frame |
| `boolean scheduleInstantEffectAsAuthority(InstantMoveEffect)` | Server only: on the same frame on the server and the steering client. The cost is the delay; hide it with an animation |
| `boolean queueNextMode(String mode)`, `queueNextMode(String mode, boolean reenter)` | Into that mode on the next tick (a `ChangeModeEffect`). A request: the mode's rules still run after. `reenter` runs its exit and enter even when the body is in it |
| `boolean setGravityOverride(boolean override, Vector3fc gravity)` | Gravity, blocks per second squared, from the next tick; `false` goes back to the world's |
| `boolean setUpDirectionOverride(boolean override, Vector3fc up)` | Which way is up, from the next tick |
| `int teleports()` | How many times the body has been teleported on this copy: by an effect, or by the server itself (a command, a pearl). A change since you last looked is a jump |

| Class | Id | Made with |
| --- | --- | --- |
| `TeleportEffect` | `es:teleport` | `to(x, y, z)`, then `.facing(yaw)` to turn it. Passes through walls, never ends inside one |
| `JumpImpulseEffect` | `es:jump_impulse` | `of(float upwardsSpeed)`; `airMode` |
| `ApplyVelocityEffect` | `es:apply_velocity` | `of(x, y, z)`; `additive`, `forceMode`. An impulse is this: there is no add-impulse call |
| `ChangeModeEffect` | `es:change_mode` | `to(String mode)`, `.reentering(boolean)` |
| `SetGravityEffect` | `es:set_gravity` | `of(x, y, z)`; `cleared()` goes back to the world's |
| `SetUpDirectionEffect` | `es:set_up_direction` | `of(x, y, z)`; `cleared()` |
| `SetSprintingEffect` | `es:set_sprinting` | `of(boolean)` |

## Modifiers

A modifier changes the numbers the mode uses for a while, without moving the body: a slow, a speed cap, a plane to stay on. See [Modifiers](../moves/modifiers.md).

```java
static final GameplayTag AIMING = GameplayTag.of("mymod.aiming");

// server thread, as the player starts aiming
int handle = mover.queueModifier(ScaledSpeedModifier.of(0.4f, -1f).tagged(AIMING));
// ...and as they stop
mover.cancelFeaturesWithTag(AIMING, false); // or mover.cancelModifier(handle)
```

| Method | Does |
| --- | --- |
| `int queueModifier(MovementModifier)` | Active from the next tick for its `duration`. Returns its handle, or `MovementModifier.NO_HANDLE` (0) when 16 already run or wait, when one of the same kind with the same tags is already there (it keeps running, untouched), or on a client outside the simulation |
| `boolean cancelModifier(int handle)` | Ends that one. The handle is the machine's that queued it: a server's handle means nothing on a client. Refused on a client outside the simulation |
| `boolean cancelModifiers(MovementModifierType<?>)` | Ends every one of a kind. Refused on a client outside the simulation |
| `boolean isModifierActiveOrQueued(int handle)` | False once it wore off or was cancelled |
| `findMovementModifier(int handle)`, `findMovementModifierByType(Class<T>)` | A copy, or null |

Every modifier has `duration` (seconds; 0 is one tick; negative until cancelled), `elapsed`, `gameplayTags` and `tagged(GameplayTag...)`.

| Class | Id | Made with |
| --- | --- | --- |
| `ScaledSpeedModifier` | `es:scaled_speed` | `of(float scale, float seconds)`; `speedScale`, `accelerationScale`, `jumpScale` |
| `SpeedCapModifier` | `es:speed_cap` | `of(float maxSpeed, float seconds)` |
| `ScaledTurnModifier` | `es:scaled_turn` | `scaled(float scale, float seconds)` |
| `PlaneConstraintModifier` | `es:plane_constraint` | `of(Vector3f normal, double offset, float seconds)` |

## Tags

"Is it in the air" is asked with tags, not mode names, so a mode added later answers the same. See [Tags and Events](../moves/tags-and-events.md).

| Method | Does |
| --- | --- |
| `GameplayTagContainer getGameplayTags()` | Every tag the body holds, in a new container: its mode's, its stance's, its running moves' and modifiers', and the ones added from outside |
| `boolean hasGameplayTag(GameplayTag, boolean exact)` | Whether it holds the tag; not `exact`, a child of it counts |
| `addGameplayTag(GameplayTag)`, `addGameplayTags(GameplayTagContainer)` | A loose tag, on this copy, until removed. Not counted: added twice, gone on one removal |
| `removeGameplayTag(GameplayTag)`, `removeGameplayTags(GameplayTagContainer)` | Takes off a loose tag. Not one the simulation gives |
| `boolean cancelFeaturesWithTag(GameplayTag, boolean exact)` | Ends every layered move and modifier carrying it, running, queued or scheduled. Never the mode. False on a watching client |
| `boolean hasFeaturesWithTag(GameplayTag, boolean exact)` | Whether a move or modifier carries it |

`MoverTags` holds the tags ES gives: `IS_ON_GROUND`, `IS_IN_AIR`, `IS_FALLING`, `IS_FLYING`, `IS_SWIMMING`, `IS_GLIDING`, `IS_CLIMBING`, `IS_CROUCHING` (`mover.stance.is_crouching`), `IS_PRONE`, `IS_SWIMMING_STANCE` (`mover.stance.is_swimming`, the stroke, not the mode), `IS_SPRINTING`, `ANIM_ROOT_MOTION`, `ANIM_ROOT_MOTION_MONTAGE`, `SKIP_VERTICAL_ANIM_ROOT_MOTION`, `DISABLE_LANDING`.

::: warning A loose tag does not stop a landing
The landing reads only the tags the simulation gives. To keep a body from landing for a while, queue a modifier tagged `MoverTags.DISABLE_LANDING`. Two things do read loose tags, the jump and the vertical part of root motion: on a player's body, add those on both the server and the steering client.
:::

## Events

| Hook | Subscribe | Raised on | During a replay |
| --- | --- | --- | --- |
| Tag added, removed | `addGameplayTagListener(GameplayTagListener)` and `removeGameplayTagListener`; or `MovementComponent.ON_GAMEPLAY_TAG_ADDED` / `ON_GAMEPLAY_TAG_REMOVED` | Every copy, watching clients too, once after each tick it runs. A loose tag at once | A correction's changes come as one round, with `causedByRollback` true |
| Mode changed | `addMovementModeChangedListener((mover, previous, next) -> ...)`, or override `onMovementModeChanged(String, String)` | Inside the simulation | Raised again |
| Before each tick | `addPreSimulationListener((mover, input) -> ...)`, or override `onPreSimulationTick(MoveInput)` | Inside the simulation | Raised again |
| Impact | `Subscription onMovementImpact(Consumer<MovementImpact>)`; `ON_MOVEMENT_IMPACT` | The server and the steering client | Never |
| Platform carried it | `Subscription onBasedMovementApplied(Consumer<BasedMovementApplied>)`; `ON_BASED_MOVEMENT_APPLIED` | The server and the steering client, with **Supports Based Movement** on | Never |
| A jump | NeoForge's `LivingJumpEvent`, as for any jump: a jump of **Handle Jump** or `jump()` | Each copy that runs the jump: the server and the steering client | Never |

A `GameplayTagListener` has two default methods, override either: `onGameplayTagAdded(MovementComponent mover, GameplayTag tag, MoverEventContext context, boolean external)` and `onGameplayTagRemoved(...)`. `context.frame()` is the frame this copy last ran; `external` is true for a loose tag. A `MovementImpact` carries `entity()`, `modeId()`, `normal()`, `attempted()`, `achieved()`, `lostSpeed()` and `landing()`. Close a `Subscription` to stop hearing.

The `ON_...` constants are the same events the script nodes hear, with their filters by name:

```java
// every client draws its own dust as a body lands; no packet needed
Subscription landing = MovementComponent.ON_GAMEPLAY_TAG_ADDED.listen(
        mover, Map.of("tag", "mover.is_on_ground"), change -> {
            Entity body = mover.hostEntity();
            if (body != null && body.level().isClientSide() && !change.causedByRollback()) {
                // spawn the dust at body.position()
            }
        });
```

### Hooks Inside the Simulation

A pre-simulation hook runs just before each tick on every copy that simulates it, from that tick's request, and again on every replay. What it queues is that tick's on every copy: a layered move starts in the same tick, an instant effect is applied before the mode runs. So a move queued here off a button of the request is predicted on the steering client and made by the server from the same request, with no delay and no correction. A mode-change hook works the same way.

```java
static final GameplayTag STOMP = GameplayTag.of("mymod.stomp");

@Override
protected void onPreSimulationTick(MoveInput input) { // in your CharacterMovementComponent subclass
    super.onPreSimulationTick(input);                  // the jump
    if (input.has(MoveFlags.DESCEND) && isFalling() && !hasFeaturesWithTag(STOMP, true)) {
        queueLayeredMove(LinearVelocityMove.push(new Vector3f(0f, -30f, 0f), 0.4f,
                MoveMixMode.OVERRIDE_VELOCITY).tagged(STOMP)); // down, hard, while Descend is held in the air
    }
}
```

::: warning Decide from the state and the request only
These hooks are replayed. Anything they decide has to follow from `state()`, the `MoveInput` and the settings, or the two copies decide differently and the body is corrected. A sound, a particle or a packet sent from here happens again on every replay: do those from a tag event instead.
:::

`MoveInput` carries `has(MoveFlags.X)` for the held buttons, `jumpJustPressed`, `intentBlock(MoveIntentBlockType)` for a feature's own inputs, `dt` (1/20) and `tick`.

## Settings and Rows

The numbers the modes share are bundles in `settings()`; the component's own rows have setters. Both are authored data: never sent, never rolled back. A change made on one copy alone makes the two copies simulate differently, so make it where both run: in the prefab, from Begin Play, or on the server and the steering client together. A change that has to be predicted is a [modifier](#modifiers).

```java
CharacterMovementSettings walk = mover.settings().characterMovement(); // null when no mode reads it
StanceSettings stance = mover.settings().get(StanceSettings.TYPE);
if (walk != null) {
    walk.maxSpeed = 6f;
}
```

| Bundle | `TYPE` id | Fields |
| --- | --- | --- |
| `CharacterMovementSettings` | `es:character_movement` | `maxSpeed`, `acceleration`, `deceleration`, `stopThreshold`, `jumpUpwardsSpeed`, `turningRate`, `shouldRemainVertical`, `useAccelerationForVelocityMove`, `floorSweepDistance`, `allowTurnDuringRootMotion`, `ignoreBaseRotation`, `groundMovementMode`, `airMovementMode`, `swimmingMovementMode` |
| `StanceSettings` | `es:stance` | `sprintMultiplier`, `crouchMultiplier`, `proneMultiplier` |
| `FallingSettings` | `es:falling` | `airControl`, `terminalVelocity` |
| `SwimmingSettings` | `es:swimming` | `swimSpeed`, `verticalSwimSpeed`, `sinkSpeed`, `waterDrag`, `lavaFactor`, `startImmersionDepth`, `outOfWaterSpeed` |
| `FlightSettings` | `es:flight` | `flySpeed`, `sprintMultiplier`, `verticalSpeed`, `drag`, `verticalDrag` |
| `ClimbingSettings` | `es:climbing` | `climbSpeed`, `climbUpSpeed`, `slideSpeed` |
| `PlanarConstraintSettings` | `es:planar_constraint` | `constrainToPlane`, `planeConstraintNormal`, `planeConstraintOffset` |

What each one does, with its row label and default: [Settings](../character-movement/settings.md).

| Row | Get / set |
| --- | --- |
| **Starting Mode** | `startingMovementMode()`, `setStartingMovementMode(String)`. Where a body begins from now on; one that has begun stays |
| **Event Scheduling Min Delay** | `eventSchedulingMinDelay()`, `setEventSchedulingMinDelay(float)` |
| **Up Blend Time** | `upBlendTime()`, `setUpBlendTime(float)` |
| **Pushed By The World** | `isPushedByTheWorld()`, `setPushedByTheWorld(boolean)` |
| **Supports Based Movement** | `isSupportsBasedMovement()`, `setSupportsBasedMovement(boolean)` |
| **Rigid Bodies** | `getRigidBodies()`, `setRigidBodies(RigidBodyInteraction)`: `WALLS`, `PUSHES`, `PHYSICS` |
| **Handle Jump** | `handlesJump()`, `setHandleJump(boolean)` |
| **Air Jumps** | `maximumInAirJumps()`, `setMaximumInAirJumps(int)` |
| **Run Particles** | `runParticles()`, `setRunParticles(boolean)` |
| **Run Particle Speed** | `runParticleSpeed()`, `setRunParticleSpeed(float)` |

### Modes on a Running Mover

| Method | Does |
| --- | --- |
| `List<String> declaredModeIds()` | The modes the class builds, in order. `MovementModes` has the shipped ids: `WALKING`, `FALLING`, `SWIMMING`, `CLIMBING`, `FLYING`, `GLIDING` |
| `MovementMode findMode(String)`, `<T> T findMode(String, Class<T>)` | One of this mover's modes, to read or tune; null when there is none (or not that class) |
| `boolean addMovementMode(MovementMode)` | Puts a mode on the running mover with the rules its `transitions()` brings, replacing one under the same id and installing the settings bundles it reads. Call it on the server and the steering client both |
| `boolean removeMovementMode(String)` | Takes a mode off; a body in it goes to the starting mode |

```java
WalkingMode walking = mover.findMode(MovementModes.WALKING, WalkingMode.class);
if (walking != null) {
    LeashedTurnGenerator leash = new LeashedTurnGenerator();
    leash.leashDegrees = 0f;         // the body stays on the view: strafing
    walking.setTurnGenerator(leash); // on every copy that simulates, as any setting
}
```

## Adding to Movement

Everything a mover can do comes from what its class builds. A kind of mover overrides `buildModes`; each mode and rule it puts on the table declares the settings bundles, state blocks and input blocks it reads, and the mover carries exactly those.

```mermaid
flowchart LR
    S["Common setup"] --> C["Your mover type"]
    C --> B["buildModes"]
    B --> M["Modes"]
    B --> T["Rules"]
    M --> SB["Settings bundles"]
    T --> SB
    M --> K["State blocks"]
    M --> I["Input blocks"]
```

| You add | Extend | Register | Needs both sides |
| --- | --- | --- | --- |
| A kind of mover | `CharacterMovementComponent` (or `MovementComponent`) | `ESComponents.register(ESComponentType.of(id, factory)...)` | Yes |
| A movement mode | `MovementMode`, or a shipped mode such as `FallingMode` | Your mover's `buildModes`, or `addMovementMode` at run time | — |
| A rule between modes | `MoveTransition` | `ModeTable.transition(modeId, rule)` for one mode's, `transition(rule)` for one asked whatever runs, or the mode's `transitions()` | — |
| A settings bundle | `MovementSettings` | `MovementSettingsTypes.register(id, Class, Supplier)` in a static `TYPE`; a mode lists it in `sharedSettingsClasses()` | Yes |
| A mode's memory | `MoveStateBlock` | `MoveStateBlocks.register(id, Supplier, ESStateSchema)`; a mode lists it in `stateBlocks()` | Yes: sent by index |
| A kind of layered move | `LayeredMove` | `LayeredMoves.register(id, Supplier)`; `MoveGraphs.register` to put it in the node's picker | Yes: sent by index |
| A kind of instant effect | `InstantMoveEffect` | `InstantMoveEffects.register(id, Supplier)` | Yes: sent by index |
| A kind of modifier | `MovementModifier` | `MovementModifiers.register(id, Supplier)` | Yes: sent by index |
| A turn generator | `TurnGenerator` | `TurnGenerators.register(id, Supplier)` | Yes |
| A kind of platform | `MovementBaseKind` | `MovementBaseKinds.register(kind)` | Yes: sent by index |
| A button or value on the request | `MoveIntentBlock` | `MoveIntentBlocks.register(id, Supplier, ESStateSchema)`, see [Input Blocks of Your Own](./input.md#input-blocks-of-your-own) | Yes: sent by index |

Register from common setup, on both the client and the dedicated server, before a packet can arrive: the kinds that travel are sent as their place in a list sorted by id, and a side that has not loaded a class has a shorter list. A kind registers when the class holding its static `TYPE` loads, so touch each one there:

```java
modEventBus.addListener(FMLCommonSetupEvent.class, event -> event.enqueueWork(() -> {
    HopMove.TYPE.id();         // a layered move kind: loading the class registers it
    ParachuteInputs.TYPE.id(); // an input block, see the Input page
    ESComponents.register(ESComponentType.of(ParachuteMovement.TYPE, ParachuteMovement::new)
            .category(ESComponentType.MOVEMENT)
            .displayName("mymod.component.parachute_movement")
            .disallowMultiple()
            .tickOrder(ESComponentType.TickOrder.MOVEMENT));
}));
```

Registering an id a second time keeps the first, in every registry here; `TurnGenerators` also says so once in the log.

A component kind registered with `displayName(key)` is named by that key; where no language file has it (or no key was given), the editor names it from its id's path in words: `mymod:parachute_movement` reads **Parachute Movement**, in Add Component, the Inspector and the debugger alike.

### A Movement Mode

A parachute: hold a key while falling and the body comes down slowly; let go and it falls again; landing walks. The key is a button of the mod's own input block, `ParachuteInputs.DEPLOY`, built on [Input Blocks of Your Own](./input.md#input-blocks-of-your-own).

The mode: falling, with the fall capped.

```java
public class ParachuteMode extends FallingMode {
    public static final String ID = "mymod:parachute";
    public static final GameplayTag PARACHUTING = GameplayTag.of("mymod.parachuting");

    /** Blocks per second: the fastest it falls under the canopy. */
    @Configurable(name = "mymod.movement.parachute_fall_speed", tips = "mymod.movement.parachute_fall_speed.tips")
    @ConfigNumber(range = {0, 20}, wheel = 0.1)
    public float fallSpeed = 2f;

    public ParachuteMode() {
        gameplayTags = new GameplayTagContainer(List.of(MoverTags.IS_IN_AIR, PARACHUTING));
    }

    @Override
    public String id() {
        return ID;
    }

    @Override
    public List<MoveIntentBlockType<?>> inputBlocks() {
        return List.of(CharacterIntentBlock.TYPE, ParachuteInputs.TYPE);
    }

    @Override
    public void generateMove(MoveState state, MoveInput input, MoveEnv env, SharedSettings settings, ProposedMove out) {
        super.generateMove(state, input, env, settings, out); // gravity and air control, as falling has them
        if (out.velocity.y < -fallSpeed) {
            out.velocity.y = -fallSpeed;
            out.delta.set(out.velocity).mul(input.dt);
        }
    }

    @Override
    public void simulate(MoveState state, MoveInput input, MoveEnv env, SharedSettings settings,
            ProposedMove proposed, MoveExecutor executor, MoveExecutor.SweepResult scratch) {
        super.simulate(state, input, env, settings, proposed, executor, scratch); // lands into walking
        if (!scratch.onGround && !input.intentBlock(ParachuteInputs.TYPE).deploy) {
            proposed.requestMode(settings.airMode(), 0f); // let go: falling from the next tick
        }
    }
}
```

The rule that opens it, put on falling:

```java
public class DeployParachuteTransition extends MoveTransition {
    public static final String ID = "mymod:deploy_parachute";

    @Override
    public String id() {
        return ID;
    }

    @Nullable
    @Override
    public String evaluate(MoveState state, MoveInput input, MoveEnv env, SharedSettings settings) {
        return state.velocity.y < 0f && input.intentBlock(ParachuteInputs.TYPE).deploy ? ParachuteMode.ID : null;
    }
}
```

The mover, registered as above:

```java
public class ParachuteMovement extends CharacterMovementComponent {
    public static final String TYPE = "mymod:parachute_movement";

    @Override
    public String type() {
        return TYPE; // its own id, or it saves as character_movement and loads back as one
    }

    @Override
    protected ModeTable buildModes(ModeTable table) {
        return super.buildModes(table)                                    // the six character modes and their rules
                .put(new ParachuteMode())
                .transition(MovementModes.FALLING, new DeployParachuteTransition())
                .transition(ParachuteMode.ID, new EnterFluidTransition()); // water ends it, as it ends a fall
    }
}
```

Put **Parachute Movement** on the prefab in place of **Character Movement** (one mover to a body), and have something write `ParachuteInputs.DEPLOY` into the request: a script's **Set Movement Input**, or a Player Input subclass.
<!-- check: compile the parachute example and try it in game -->

| Rule of a mode | Why |
| --- | --- |
| No field it writes during a tick | Modes are replayed. Per-body memory goes in a `MoveStateBlock` it lists in `stateBlocks()` and reaches with `state.block(TYPE)`. Every non-static field must be `@Configurable` (an Inspector row) or `@Persisted`, and a test of the shipped modes holds them to it |
| Read only the arguments | No world, no clock in `generateMove`; the world only through `executor` in `simulate` |
| Declare what it reads | `sharedSettingsClasses()`, `stateBlocks()`, `inputBlocks()`. A bundle not declared is null in `settings`; a state block not declared is not sent |
| Ask by tag, carry tags | `gameplayTags()` is how everything else knows the body is in the air or on the ground |
| Name the next mode through the settings | `settings.groundMode()`, `settings.airMode()`, so a mover that spells its walk differently can reuse it |

`super.buildModes(table)` keeps the shipped modes and rules; `put` under a shipped id (`es:gliding`) replaces that mode and keeps the rules added for the id. A rule added for a mode id is asked only while that mode runs, before the rules asked whatever runs, in the order added; the first that names a mode wins. A mode of your own has none of the shipped rules unless you add them. Each rule has the rows **Allow Mode Reentry** and **First Sub Step Only** (`allowModeReentry`, `firstSubStepOnly`).

A mode's name in the editor (its group's title, the mode pickers) is the lang key `<namespace>.movement_mode.<path>`, under your own namespace: `mymod.movement_mode.parachute`. A rule's is `<namespace>.movement_transition.<path>` (`mymod.movement_transition.deploy_parachute`). Without the key, the id is shown. A mode's rows are its `@Configurable` fields.

### A Settings Bundle

A bundle is a class of `@Configurable` numbers with a static `TYPE`. To extend a shipped one, subclass it: every mode asking for the shipped type is handed yours.

```java
public class GrappleSettings implements MovementSettings {
    public static final MovementSettingsType<GrappleSettings> TYPE =
            MovementSettingsTypes.register("mymod:grapple", GrappleSettings.class, GrappleSettings::new);

    @Configurable(name = "mymod.movement.grapple_range", tips = "mymod.movement.grapple_range.tips")
    public float grappleRange = 24f;

    @Override
    public MovementSettingsType<?> type() {
        return TYPE;
    }

    @Override
    public String displayName() {
        return "mymod.movement.settings.grapple"; // the group's title, a lang key
    }

    @Override
    public void copyFrom(MovementSettings other) {
        grappleRange = ((GrappleSettings) other).grappleRange;
    }
}
```

A subclass of a shipped bundle calls `super.copyFrom(other)` first and copies its own fields only when `other` is one of its own class: it may be filled from the shipped one.

### A Layered Move

```java
public final class HopMove extends LayeredMove {
    public static final LayeredMoveType<HopMove> TYPE = LayeredMoves.register("mymod:hop", HopMove::new);

    public float forwardSpeed = 6f;
    public float upSpeed = 6f;

    public HopMove() {
        mixMode = MoveMixMode.OVERRIDE_ALL;
        duration = 0.5f;
    }

    @Override
    public LayeredMoveType<?> type() {
        return TYPE;
    }

    @Override
    public boolean generateMove(MoveState state, MoveInput input, MoveEnv env, SharedSettings settings, ProposedMove out) {
        double yaw = Math.toRadians(state.yaw);
        // StrictMath: both copies compute this and must get the same bits
        out.velocity.set(
                (float) -StrictMath.sin(yaw) * forwardSpeed,
                upSpeed - elapsed * 2f * upSpeed, // up, then down again over the half second
                (float) StrictMath.cos(yaw) * forwardSpeed);
        return true;
    }

    @Override
    public void write(ESStateOut out) {
        writeBase(out);
        out.f32(forwardSpeed);
        out.f32(upSpeed);
    }

    @Override
    public void read(ESStateIn in) {
        readBase(in);
        forwardSpeed = in.f32();
        upSpeed = in.f32();
    }

    @Override
    public LayeredMove copy() {
        HopMove copy = copyBase(new HopMove());
        copy.forwardSpeed = forwardSpeed;
        copy.upSpeed = upSpeed;
        return copy;
    }
}
```

| Part | Is |
| --- | --- |
| `generateMove(state, input, env, settings, out)` | This slice's contribution: write `out.velocity`, in the body's own frame (its up is +Y; turn a world vector with `MovementUtils.worldToLocal(env.up, v)`). False contributes nothing this slice |
| `onStart(Context)`, `onEnd(Context)` | Once as it starts and ends. `onStart` is for reading the body when the move begins (its facing); write what you read into the move's own fields |
| `isFinished()`, `isFinished(state, input, env, settings)` | By `duration` unless overridden, for a move that ends on a condition |
| `write`, `read` | Exact inverses, `elapsed` included (`writeBase` / `readBase` carry the shared fields): a move that forgets its progress restarts on every correction |
| `copy()` | An independent copy (`copyBase` carries the shared fields) |
| `kindGameplayTags()`, `survivesSave()` | Tags every move of the kind carries; whether a save keeps it (true) |

To offer it in the **Queue Layered Move** picker, register an entry whose parameters become the node's pins; **Mix Mode**, **Priority**, **Duration** and the three finish pins are added after them:

```java
MoveGraphs.register(ResourceLocation.fromNamespaceAndPath("mymod", "hop"), new MoveGraphs.Entry() {
    @Override
    public List<EventParams.Param> parameters() {
        return List.of(
                new EventParams.Param("Forward Speed", TypeHandles.FLOAT, 6f),
                new EventParams.Param("Up Speed", TypeHandles.FLOAT, 6f));
    }

    @Override
    public LayeredMove create(MoveGraphs.Arguments args) {
        HopMove move = new HopMove();
        move.forwardSpeed = args.number("Forward Speed");
        move.upSpeed = args.number("Up Speed");
        return move;
    }
});
```

Register it from common setup, both sides, as the kind: a script names it on the client while it is drawn and on the server when it runs. `TypeHandles` is LDLib2's (`com.lowdragmc.lowdraglib2.nodegraphtookit.api.type`); `KGTypeHandles.VEC3` gives a vector pin. `Arguments` reads pins with `number`, `vector`, `flag`, `entity`, `text`, `choice`, and `body()` is the body the move is queued on.

| Name | Lang key |
| --- | --- |
| The move, in the **Move** picker | `es.registered.<namespace>.<path>` (`es.registered.mymod.hop`). Without it, the id |
| Each of its own pins | `es.layered_move.pin.<pin name in lower case, spaces as _>` (`es.layered_move.pin.forward_speed`), and the same with `.tips` for its tooltip. Add both: the node takes the pin's name from that key |
| The pins every move has | ES's own |

<!-- check: a registered move's pin with no es.layered_move.pin.* key in the mod's lang shows the raw key on the node (MoveGraphs.pinLabel uses Component.translatable with no fallback); confirm in game -->

### An Instant Effect or a Modifier

```java
public final class HaltEffect extends InstantMoveEffect {
    public static final InstantMoveEffectType<HaltEffect> TYPE =
            InstantMoveEffects.register("mymod:halt", HaltEffect::new);

    /** Keep the vertical speed: stop a run, not a fall. */
    @ScriptProperty
    public boolean keepVertical = true;

    @Override
    public InstantMoveEffectType<?> type() {
        return TYPE;
    }

    @Override
    public boolean apply(MoveState state, Context context) {
        state.velocity.set(0f, keepVertical ? state.velocity.y : 0f, 0f);
        return true; // something changed
    }

    @Override
    public void write(ESStateOut out) {
        out.bool(keepVertical);
    }

    @Override
    public void read(ESStateIn in) {
        keepVertical = in.bool();
    }

    @Override
    public InstantMoveEffect copy() {
        HaltEffect copy = new HaltEffect();
        copy.keepVertical = keepVertical;
        return copy;
    }
}
```

```java
public final class IceModifier extends MovementModifier {
    public static final MovementModifierType<IceModifier> TYPE =
            MovementModifiers.register("mymod:ice", IceModifier::new);

    /** The share of the normal braking left. */
    @ScriptProperty
    public float braking = 0.1f;

    @Override
    public MovementModifierType<?> type() {
        return TYPE;
    }

    @Override
    public void applyTo(SharedSettings settings, MoveState state) {
        CharacterMovementSettings walk = settings.characterMovement();
        if (walk != null) {
            walk.deceleration *= braking;
        }
    }

    @Override
    public void write(ESStateOut out) {
        out.f32(braking); // only its own fields: duration, clock and tags travel apart
    }

    @Override
    public void read(ESStateIn in) {
        braking = in.f32();
    }

    @Override
    public MovementModifier copy() {
        IceModifier copy = copyBaseTo(new IceModifier());
        copy.braking = braking;
        return copy;
    }
}
```

| Part | Effect | Modifier |
| --- | --- | --- |
| The work | `apply(MoveState, Context)` writes the state once and returns whether anything changed, the mode above all. `Context` has `teleportTo(x, y, z)`, `reenterMode()`, `hasMode(id)`, `env()`, `settings()` | `applyTo(SharedSettings, MoveState)` changes a fresh copy of the settings every tick it is active: a pure function of the modifier and the settings. `isCeiling()` true applies it after the others |
| Hooks | — | `onStart`, `onEnd`, `onPreMovement`, `onPostMovement`; they run in the simulation, so anything the world would notice waits for `context.resimulating()` to be false |
| In a script | Picked by kind on **Queue Instant Movement Effect** and its siblings | Picked by kind on **Queue Movement Modifier** |

A kind registered here appears in its node's kind picker with no other code: its `@ScriptProperty` fields become the node's pins, named from the field unless a lang key `es.member.<class name>.<field>` says otherwise, and the kind is named from its class (`HaltEffect`, "Halt Effect") unless `es.member.<class name>` does. The pins need ES's script annotation processor in your build.
<!-- check: the published coordinates of the script annotation processor, for a mod's build file -->

### Turn Generators, Platforms, Mixing

| To change | Do |
| --- | --- |
| How a mode turns the body (Walking is the one shipped mode with a **Turn Generator**) | Extend `TurnGenerator`: `id()`, `getTurn(targetYaw, targetPitch, targetRoll, state, input, env, settings, dt, proposed, out)` returning degrees per second, `copy()`, `writeFields()`, `readFields(String[])`. Register with `TurnGenerators.register(id, Supplier)`; its `@Configurable` fields become the rows under **Turn Generator** |
| What a body can stand on and be carried by | Implement `MovementBaseKind` (`id()`, `find(BaseSearch)`, `resolve(level, key, part)`) and register it with `MovementBaseKinds.register`. The shipped kinds are `EntityBaseKind` and `MineBox3DBodyKind` |
| How proposals combine | `setMovementMixer(MovementMixer)`, or override `createMovementMixer()` so both copies make the same one |
| The proposal just before it is carried out | `bindProcessGeneratedMovement(ProcessGeneratedMovement)`: `process(MoveState, MoveInput slice, ProposedMove)`, called every slice, replayed; change `velocity` and `delta` both. `unbindProcessGeneratedMovement()` |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A move or slow queued from client code does nothing, and the log says `was called on a client, outside the body's simulation` | Queued on the steering client. Queue it on the server, or from inside the simulation |
| A server-side push makes the player's body jitter every tick | `addInputVector`, flags or `setVelocity` on a player's body from the server. Steer it through the request |
| A boost the server queues lands a moment late with a small snap | `queueLayeredMove` on a player's body: it reaches their client as a correction. `scheduleLayeredMoveAsAuthority` puts it on the same frame on both, 0.3 s later |
| `queueLayeredMove` returns false | 8 moves already run or wait on that body, or it was called on a client |
| `queueModifier` returns `NO_HANDLE` | 16 modifiers already run or wait, one of the same kind and tags is already there, or it was called on a client |
| A second slow does nothing | Same kind with the same tags as one running: refused, `NO_HANDLE`. Tag them apart |
| Setting `settings()` numbers on the server makes a player rubber-band | Settings are not sent: set them on the steering client too, or use a modifier |
| A velocity set with `setVelocity` on the steering client is undone by a correction | It is queued as an `ApplyVelocityEffect` for the next tick the body simulates: there a prediction, replayed with the tick, kept only if the server's own code sets the same velocity for the same frame. One the server decides alone: `scheduleInstantEffectAsAuthority`, see [Which Copy, Which Thread](#which-copy-which-thread). For an additive push or a forced mode, queue the effect yourself |
| A mode of your own never leaves, or is never entered | It has none of the shipped rules: add them for its id with `transition(modeId, rule)` |
| The prefab loads back with plain Character Movement | Your mover's `type()` does not return its own id |
| A client drops every move of your kind, or decodes the wrong one | The kind was not registered on that side before the packet: touch its `TYPE` in common setup |
| A pre-simulation hook's sound plays several times | It ran again on a replay. Play it from a tag event, which reports a replay's changes once |
