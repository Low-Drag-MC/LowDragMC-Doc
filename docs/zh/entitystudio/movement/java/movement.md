# Java 中的移动

每个移动节点都只是 Java 方法外面薄薄的一层，还有些事只有 Java 能做：调度分层移动、监听模式变化、添加移动模式、过渡、新种类的移动、效果或修饰器。这一页列出模组用来找到身体的 Mover、读取它、推动它、改变它的条件、监听它做了什么以及扩展它的每个调用，并说明每个调用该在哪一端调。

这些部分是什么，见[角色移动](../character-movement/index.md)和[脚本里的移动](../moves/index.md)；这一页假定你已经了解它们。下面的包都在 `com.lowdragmc.entitystudio` 之下。

## 找到 Mover

```java
MovementComponent mover = ESEntityRuntime.drivingMover(entity); // null: Minecraft moves this body
if (mover instanceof CharacterMovementComponent character && character.isOnGround()) {
    // ...
}
```

| 调用 | 回答 |
| --- | --- |
| `ESEntityRuntime.drivingMover(Entity)` | 掌管这个身体的 Mover：实体以带 `control` 开关的方式（**Replace**（替换）、**Moves Only**（只驱动移动）、**Logic**（逻辑））穿着的预制体上，第一个启用的 Mover。由 Minecraft 移动的身体（比如按 **Skin**（皮肤）穿着预制体的）为 null。操控或排入任何东西之前，先问它 |
| `ESEntityRuntime.mover(Entity)` | 实体穿着的任何东西上任意一个启用的 Mover，包括只观察身体的那种（猪身上的翅膀读的是猪）。用于读取 |
| `esObject.getComponentInChildren(CharacterMovementComponent.class)` | 一个预制体对象树上的 Mover |
| `TemporaryMovers.isLent(Entity)` | 身体是否正由 ES 为一次移动借给它的 Mover 移动，见[没有 Mover 的身体](#没有-mover-的身体) |

`MovementComponent`（`runtime.movement`）就是 Mover 本身。**Character Movement**（角色移动）是 `CharacterMovementComponent`，它唯一自带的子类：六种角色模式、跳跃，以及只有长腿的身体才回答的问题。预制体怎么穿决定由谁移动它，见[怎么穿](../../prefabs/in-the-world.md#怎么穿)。

## 哪份副本，哪个线程

同一个身体在服务端上、在操控它的玩家的客户端上、在看得到它的其他每个客户端上，各有一个 Mover。`mover.role()` 说明你拿着的是哪一份。

| `MovementRole` | 副本 | `role().simulates()` |
| --- | --- | --- |
| `AUTHORITY` | 服务端的。它决定的就是实际发生的 | 是 |
| `AUTONOMOUS` | 操控的玩家的客户端。按自己的输入马上移动，服务端不同意时被纠正，重放最近的那些 tick | 是，每次重放时还会再跑一遍 |
| `SIMULATED` | 其他每个客户端的。显示服务端的帧，落后几个 tick；它只读，不做决定 | 否 |

一个调用怎样传到其他副本，取决于它改的是什么。节点的同一条规矩见[由哪一端排入](../moves/index.md#由哪一端排入)。

| 它改什么 | 调用 | 只在服务端调用 | 只在操控的客户端上调用 |
| --- | --- | --- | --- |
| 复制的状态 | `queueLayeredMove`、`cancelLayeredMove(s)`、`clearLayeredMoves`、`cancelMovementEffects`、`queueModifier`、`cancelModifier(s)` | 生效。操控的玩家会被纠正一次：小小地跳动一下，晚一个来回 | 被拒绝（false、0、`NO_HANDLE`）并记一次日志，除非是在模拟内部调用的 |
| 复制的状态 | `cancelFeaturesWithTag` | 生效。操控的玩家会被纠正一次 | 被下一次纠正撤销 |
| 一个 tick 的事件 | `queueInstantEffect`、`setVelocity`、`scheduleInstantEffect`、`scheduleLayeredMove`、`queueNextMode`、`setGravityOverride`、`setUpDirectionOverride` | 生效。操控的玩家会被纠正一次 | 是一次预测：只有服务端自己的代码为同一帧做了同样的调用，才会保留 |
| 两端，在同一帧上 | `scheduleInstantEffectAsAuthority`、`scheduleLayeredMoveAsAuthority` | 在服务端和操控的客户端上一起生效，大约 0.3 秒后，没有纠正 | 被拒绝（false） |
| 只有这份副本 | `addGameplayTag(s)`、`removeGameplayTag(s)`、`settings()` 的数值、组件自己的 setter、监听器、混合器 | 只有这份副本：从不发送，从不回退 | 只有这份副本 |

在模拟内部、从[模拟前钩子或模式变化钩子](#模拟内部的钩子)里做的调用，会在每个模拟这个 tick 的副本上、按同一个请求运行，所以服务端和操控的客户端会一起做出它：是预测的，没有延迟，也没有纠正。**Air Jumps**（空中跳跃次数）就是这样排入它的跳跃的，这也是 Java 里由请求上的一个按钮发起移动的方法。

::: warning 不要从听按键的代码里调用
玩家的按键在他自己的客户端上读取，所以对按键做出反应的代码在那里运行，在那里排入的分层移动或修饰器，就是服务端从没做过的猜测。**Queue Layered Move**（排入分层移动）和 **Queue Movement Modifier**（排入移动修饰器）节点在客户端上什么也不做，并在日志里说一次。把决定发给服务端、在那里排入；或者在请求上加一个按钮，从模拟内部排入移动。玩家自己的冲刺是一个预测的蒙太奇，见[抢在服务端之前播放](../../animation/montages/multiplayer.md#抢在服务端之前播放)。
:::

Java 调用遵守同一条规矩。`queueLayeredMove(LayeredMove)` 和 `queueModifier(MovementModifier)`，以及取消移动和修饰器的调用（除了 `cancelFeaturesWithTag`），在客户端上于两个 tick 之间调用时会被拒绝（false、`NO_HANDLE`），并记一次日志：`MovementComponent.queueLayeredMove was called on a client, outside the body's simulation, and did nothing`。从[模拟前钩子或模式变化钩子](#模拟内部的钩子)里调用时，它们属于模拟，会在每个运行这次模拟的副本上被采用。

这里的一切都要在那份副本所在端的游戏线程上调用：服务端的副本用服务端线程，客户端的副本用客户端线程。单人世界在一个进程里同时运行两端，各有一份身体的副本。下面标为线程安全的 getter，也可以在工作线程上从动画蓝图的 [Java 更新](../../animation/animation-blueprint/java-updates.md)里读取。

## 读取身体

| 方法 | 返回 | 线程安全 |
| --- | --- | --- |
| `getVelocity()`、`velocity(Vector3f dest)` | 身体自己的速度，格每秒，世界空间。不包括平台带着走的部分。第二种写法填进 `dest`，不分配内存 | ✔ |
| `getWorldVelocity()` | `getVelocity()` 加上身体所站之处平台的速度 | |
| `getGroundSpeed()`、`horizontalSpeed()` | 沿身体的地面、与它自己的上方向垂直的速度 | ✔ |
| `verticalSpeed()` | 沿身体上方向的速度 | |
| `getMaxSpeed()`、`maxSpeed()` | 当前模式按作者设定的最高速度，按它所处的姿态（飞行时：**Flight Speed**（飞行速度），只在疾跑时乘上 **Flight Sprint Multiplier**（飞行疾跑倍率））：动画用来除播放速率的那个数 | ✔ |
| `modifiedMaxSpeed()` | 同上，但算上正在运行的修饰器：身体实际移动的速度。服务端线程 | |
| `getMovementModeName()`、`modeId()` | 模式 id，`es:walking` 等等；还没有模式时为空 | ✔ |
| `isMovementMode(String)` | 是否处于那个模式。尽量用标签：以后加的模式会带同样的标签 | ✔ |
| `getMovementIntent()` | 身体想往哪个方向走，长度 0 到 1。会复制：每个客户端都有 | ✔ |
| `getLastInputVector()` | 最近一次要求它的推动。在旁观的客户端上为零 | ✔ |
| `getActorYaw()`、`getActorPitch()`、`getActorRoll()` | 身体的朝向，度，用 Minecraft 的符号；`orientation(Quaternionf)` 把它作为一个旋转给出 | ✔ |
| `getControlYaw()`、`getControlPitch()`、`hasControlRotation()` | 让它看向哪里；没有东西操控它时，就是它自己的朝向 | ✔ |
| `getAngularVelocityDegrees()` | 上一个 tick 它转得有多快，(俯仰, 偏航, 翻滚) 度每秒 | ✔ |
| `getMovementBase()`、`getMovementBasePart()`、`getMovementBaseVelocity()` | 它站在什么上、被什么带着走，见[平台、重力和上方向](../character-movement/platforms-and-gravity.md) | 只有 `getMovementBasePart` |
| `getGravityAcceleration()`、`getUpDirection()` | 它受的重力，格/秒²；对它来说哪边是上，永远不为零。`worldToGravity(Quaternionf)` 把世界的上方向转到身体的上方向 | ✔ |
| `getGameplayTags()`、`hasGameplayTag(GameplayTag, boolean exact)` | 它持有的标签，见[标签](#标签) | 只有 `hasGameplayTag` |
| `hasLayeredMoves()`、`findActiveLayeredMoveByType(Class)` | 是否有移动在运行；某个类第一个正在运行的移动的副本 | |
| `state()`、`settings()` | 实时的 `MoveState` 和 `SharedSettings`。读它们；写要通过这一页上的调用 | |

✔ 指的是一行里的第一个方法；那一行的其他写法在游戏线程上读同一个数。

`CharacterMovementComponent` 加上了只有长腿的身体才回答的问题。除了最后两个，都是线程安全的。

| 方法 | 为真的时候 |
| --- | --- |
| `isOnGround()` | 它的模式带着 `mover.is_on_ground`（行走） |
| `isAirborne()`、`isFalling()`、`isFlying()`、`isGliding()`、`isSwimming()`、`isClimbing()` | 它的模式带着 `mover.is_in_air`、`mover.is_falling`、`mover.is_flying`、`mover.is_gliding`、`mover.is_swimming`、`mover.is_climbing` |
| `isCrouching()` | 它持有 `mover.stance.is_crouching` |
| `isSprinting()` | 它在疾跑，而且有东西要它移动 |
| `isGrounded()` | 它的脚碰到地面，不管是什么模式：在地面上方游泳或攀爬时也算 |
| `getGroundNormal()`、`groundNormal(Vector3f)` | 地面的朝向，世界空间；不在地面上时为零 |
| `canActorJump()` | 它在地面上，所以可以起跳 |
| `tryGetFloorCheckHitResult(FloorCheckResult out)` | 这份副本上一次地面检测找到了地面。在旁观的客户端上为 false，因为它从不检测 |

诊断用：`correctionsApplied()`、`correctionDistance()`、`scheduledReplays()` 和 `rollbackEpoch()` 统计这份副本经历过的纠正和重放，见[调试](../character-movement/debugging.md)。

## 操控由你的代码驱动的身体

这些方法为下一个 tick 写入这份副本的输入，用于没有别的东西操控的身体：由你的服务端代码移动的生物或道具。对每个 tick 都要操控的东西，输入生产者是更整洁的做法，见[输入生产者](./input.md#输入生产者)。

| 方法 | 做什么 |
| --- | --- |
| `addInputVector(float x, float y, float z)`、`addInputVector(Vector3fc)` | 加到这个 tick 的推动上，世界空间：长度 1 是全速，总和会被限制到 1，所以两个系统各自全力推也不会变成两倍速度。每个 tick 之后清空：每个 tick 都要调用。控制器的移动锁被持有时，会被丢弃 |
| `setVelocityInput(Vector3fc)` | 这个 tick 要求一个速度，格每秒，世界空间。替换任何推动；零表示停下。移动锁被持有时会被丢弃 |
| `setOrientationIntent(Vector3fc)` | 这个 tick 朝向哪里，一个世界方向；零表示保持朝向。没有东西要求，就不会有东西转动身体 |
| `setControlRotation(float yaw, float pitch)`、`clearControlRotation()` | 身体看向哪里，和它朝向哪里分开：瞄准偏移和 Leashed To Look 转向读的就是它。一直保留到清除 |
| `setSuggestedMovementMode(String)` | 这个 tick 建议进入的模式；仍由模式的过渡来决定 |
| `setIntentFlag(int flag, boolean on)` | 把一个 `MoveFlags` 按钮一直按着，直到设为关：`JUMP`、`SNEAK`、`SPRINT`、`DESCEND`、`PRONE`、`TOGGLE_FLY`。身体上的输入生产者在它们要求任何东西的每个 tick，都会重写每个标记 |
| `commandIntentFlag(int flag, boolean on)` | 同上，但不管生产者怎么说都保持 |
| `pulseIntentFlag(int flag)` | 正好按住一个模拟 tick：一次跳跃 |
| `setJumpHeld(boolean)`、`setSprintHeld(boolean)`、`setSneaking(boolean)` | `CharacterMovementComponent`：这几个按钮的 `setIntentFlag` |
| `jump()` | `CharacterMovementComponent`：在这份副本的下一个 tick 排入一次跳跃，不管是否站在地上，跳跃速度按 Minecraft 的方式缩放（跳跃力度、方块、跳跃提升），疾跑跳时带向前的推动。和 Minecraft 的跳跃一样，它会发出 NeoForge 的 `LivingJumpEvent`，在服务端玩家身上消耗饥饿值并计入跳跃次数统计；重放时不会再来一次。`canActorJump()` 说明该不该跳 |
| `setSprinting(boolean)` | `CharacterMovementComponent`：在下一个 tick 直接开始或停止疾跑，绕过疾跑规则 |
| `isMoveInputIgnored()`、`controller()` | 身体的 **Controller**（控制器）是否持有移动锁；控制器 |

::: warning 不要用在玩家的身体上
玩家的行走是在他自己的客户端上做出来的，服务端只是重放。在服务端加的推动、标记或速度，是玩家的客户端从没做过的，所以客户端会因此被纠正。要通过请求来操控玩家的身体：[写请求](./input.md#写请求)。
:::

## 分层移动

分层移动是持续一段时间的移动：一次击退、一次弹射、一次冲刺、蒙太奇的位移。它存在身体的状态里，所以会和其他一切一起被重放。有哪些种类、它们怎样混合，见[分层移动](../moves/layered-moves.md)。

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

这会把身体往前带大约 3 格（每秒 20 格，持续 0.15 秒），重力照常起作用，结束时让它保持行走速度。

| 方法 | 做什么 |
| --- | --- |
| `boolean queueLayeredMove(LayeredMove)` | 在这份副本的下一个 tick 开始。已经有 8 个移动在运行或等待时，以及在模拟之外的客户端上（见上），返回 false |
| `boolean scheduleLayeredMove(LayeredMove)` | 在这份副本上，从现在起过 **Event Scheduling Min Delay**（事件调度最小延迟，0.3 秒，向上取整到整 tick）后开始。两份副本都从自己的代码里调度它时，会在同一帧开始。在旁观的客户端上，以及队列满时，返回 false |
| `boolean scheduleLayeredMoveAsAuthority(LayeredMove)` | 只在服务端：像上面那样调度，并告诉操控的玩家的客户端，让它在同一帧开始。除了服务端，在其他地方都返回 false |
| `boolean cancelLayeredMove(LayeredMove)` | 结束那个移动本身，如果它还在运行。这一行和下面两行的调用，在模拟之外的客户端上会被拒绝，和 `queueLayeredMove` 一样 |
| `boolean cancelLayeredMoves(LayeredMoveType<?>)` | 结束某一种的所有移动：`LinearVelocityMove.TYPE` |
| `boolean clearLayeredMoves()`、`int cancelMovementEffects()` | 结束所有移动，包括蒙太奇的位移；第二个返回结束的个数 |
| `boolean cancelFeaturesWithTag(GameplayTag, boolean exact)` | 结束所有带这个标签的移动和修饰器，见[标签](#标签) |
| `<T extends LayeredMove> T findActiveLayeredMoveByType(Class<T>)` | 那个类第一个正在运行的移动的副本，或者 null。是副本：要改一个移动，就取消它再排入另一个 |

### 每个移动都有的

| 字段 | 默认 | 是 |
| --- | --- | --- |
| `mixMode` | `ADDITIVE_VELOCITY` | 它怎样和模式混合：`ADDITIVE_VELOCITY`、`OVERRIDE_VELOCITY`、`OVERRIDE_ALL`、`OVERRIDE_EXCEPT_VERTICAL_VELOCITY`（`MoveMixMode`） |
| `priority` | 0 | 两个覆盖型移动中哪个胜出；相同时归运行得更久的那个 |
| `duration` | 0 | 秒。0 正好是一个 tick；负数一直持续到被取消 |
| `elapsed` | 0 | 已经运行的秒数。属于状态：会回退 |
| `finish` | Maintain | 它结束后留下什么：`finish.maintain()`、`finish.stop()`、`finish.settleAt(x, y, z)`、`finish.clampTo(maxSpeed)` |
| `gameplayTags`、`tagged(GameplayTag...)` | 无 | 它运行期间身体持有的标签，也是 Cancel Features With Tag（取消带标签的移动功能）用来结束它的依据 |

### 内置的移动

`core.movement.layered`。工厂方法后面列出的字段都是 public 的：在排入移动之前设置它们。

| 类 | Id | 怎么做出来 |
| --- | --- | --- |
| `LinearVelocityMove` | `es:linear_velocity` | `impulse(x, y, z)`：一个 tick，`OVERRIDE_VELOCITY`，一次击退。`push(Vector3f perSecond, float seconds, MoveMixMode)`。字段 `velocity`、`fadeOut`、`space`（`WORLD`、`START_RELATIVE`、`ALWAYS_RELATIVE`） |
| `JumpImpulseMove` | `es:jump_impulse` | `of(float upwardsSpeed, float seconds)` |
| `JumpToMove` | `es:jump_to` | `of(float distance, float height, float seconds)`；`useBodyYaw`、`jumpYaw` |
| `MoveToMove` | `es:move_to` | `between(Vector3dc from, Vector3dc to, float seconds)`；`restrictSpeedToExpected` |
| `MoveToDynamicMove` | `es:move_to_dynamic` | `new MoveToDynamicMove()`，然后设 `start`、`target`、`duration`、`locationEntity`（要跟随的实体 id）、`restrictSpeedToExpected` |
| `RadialImpulseMove` | `es:radial_impulse` | `pushFrom(x, y, z, float radius, float magnitude)`；`push`、`noVerticalVelocity`、`useFixedWorldDirection`、`locationEntity` |
| `LaunchMove` | `es:launch` | `of(x, y, z, String forceMode)` |
| `MultiJumpMove` | `es:multi_jump` | `of(int maximumInAirJumps, float upwardsSpeed)` |
| `MontageRootMotionMove` | `es:montage_root_motion` | 不要手动做：以引用方式播放的蒙太奇，它的动画蓝图会用 `requestMontageMove` 要求它，这个要求跟着操控的客户端的请求走，所以服务端会在同一个 tick 开始它，见[根运动](../../animation/montages/root-motion.md) |

### 排入作者做的移动

作者画成移动图表的移动，或者 **Queue Layered Move** 选择器里的任何移动，都按名字来做，参数按它引脚的名字给：

```java
LayeredMove jump = LayeredMoveClass.of(MoveGraphs.JUMP_TO.toString()) // or a movement graph's reference, as the Move pin holds it
        .with("Jump Height", 3f)                                      // a parameter left out keeps the move's own default
        .create(body);                                                // null when nothing here has that move
if (jump != null) {
    TemporaryMovers.start(body, jump);
}
```

### 没有 Mover 的身体

`TemporaryMovers.start(Entity, LayeredMove)` 在任何身体上运行一个移动。有 Mover 掌管的身体会把它排入；原版生物会在这次移动期间借到一个内置的小 **Character Movement**，它的 AI 和原版击退暂停，移动结束后再收回，见[没有 Character Movement 的身体](../moves/index.md#没有-character-movement-的身体)。要在服务端调用：在客户端上它什么也不做并返回 false，不管身体有没有 Mover。不能带预制体的身体也返回 false。即时移动效果和修饰器不会借到 Mover：在这样的身体上，没有东西可以排入它们。

## 即时移动效果

即时移动效果在身体的下一个 tick 之前写一次它的状态，然后就没了：一次传送、一次起跳的冲力、一个模式、重力。见[即时移动效果](../moves/instant-effects.md)。

```java
// server thread: send a player back to the world spawn, facing south
BlockPos spawn = serverLevel.getSharedSpawnPos();
mover.scheduleInstantEffectAsAuthority(
        TeleportEffect.to(spawn.getX() + 0.5, spawn.getY(), spawn.getZ() + 0.5).facing(0f));
```

| 方法 | 做什么 |
| --- | --- |
| `boolean queueInstantEffect(InstantMoveEffect)` | 在这份副本的下一个 tick。在旁观的客户端上返回 false |
| `boolean scheduleInstantEffect(InstantMoveEffect)` | 在这份副本上，从现在起过 **Event Scheduling Min Delay** 后。两份副本都调度它时，会在同一帧运行 |
| `boolean scheduleInstantEffectAsAuthority(InstantMoveEffect)` | 只在服务端：在服务端和操控的客户端上同一帧运行。代价是那段延迟；用动画把它藏起来 |
| `boolean queueNextMode(String mode)`、`queueNextMode(String mode, boolean reenter)` | 下一个 tick 进入那个模式（一个 `ChangeModeEffect`）。只是请求：之后模式的过渡照样会运行。`reenter` 让身体已经在这个模式里时，也运行它的退出和进入 |
| `boolean setGravityOverride(boolean override, Vector3fc gravity)` | 从下一个 tick 起的重力，格/秒²；`false` 回到世界的重力 |
| `boolean setUpDirectionOverride(boolean override, Vector3fc up)` | 从下一个 tick 起哪边是上 |
| `int teleports()` | 身体在这份副本上被传送过多少次：由效果，或者由服务端自己（命令、末影珍珠）。和你上次看时相比变了，就说明发生过一次跳变 |

| 类 | Id | 怎么做出来 |
| --- | --- | --- |
| `TeleportEffect` | `es:teleport` | `to(x, y, z)`，再用 `.facing(yaw)` 转向。会穿过墙，但从不停在墙里 |
| `JumpImpulseEffect` | `es:jump_impulse` | `of(float upwardsSpeed)`；`airMode` |
| `ApplyVelocityEffect` | `es:apply_velocity` | `of(x, y, z)`；`additive`、`forceMode`。冲量就用它：没有单独的加冲量调用 |
| `ChangeModeEffect` | `es:change_mode` | `to(String mode)`、`.reentering(boolean)` |
| `SetGravityEffect` | `es:set_gravity` | `of(x, y, z)`；`cleared()` 回到世界的重力 |
| `SetUpDirectionEffect` | `es:set_up_direction` | `of(x, y, z)`；`cleared()` |
| `SetSprintingEffect` | `es:set_sprinting` | `of(boolean)` |

## 修饰器

修饰器在一段时间内改变模式用的数值，本身不移动身体：减速、速度上限、只能待在一个平面上。见[修饰器](../moves/modifiers.md)。

```java
static final GameplayTag AIMING = GameplayTag.of("mymod.aiming");

// server thread, as the player starts aiming
int handle = mover.queueModifier(ScaledSpeedModifier.of(0.4f, -1f).tagged(AIMING));
// ...and as they stop
mover.cancelFeaturesWithTag(AIMING, false); // or mover.cancelModifier(handle)
```

| 方法 | 做什么 |
| --- | --- |
| `int queueModifier(MovementModifier)` | 从下一个 tick 起生效，持续它的 `duration`。返回它的句柄；已有 16 个在运行或等待、已经有一个同种类同标签的（那个继续运行，不受影响），或者在模拟之外的客户端上时，返回 `MovementModifier.NO_HANDLE`（0） |
| `boolean cancelModifier(int handle)` | 结束那一个。句柄属于排入它的那台机器：服务端的句柄在客户端上没有意义。在模拟之外的客户端上被拒绝 |
| `boolean cancelModifiers(MovementModifierType<?>)` | 结束某一种的所有修饰器。在模拟之外的客户端上被拒绝 |
| `boolean isModifierActiveOrQueued(int handle)` | 它到期或被取消后为 false |
| `findMovementModifier(int handle)`、`findMovementModifierByType(Class<T>)` | 一个副本，或者 null |

每个修饰器都有 `duration`（秒；0 是一个 tick；负数一直到被取消）、`elapsed`、`gameplayTags` 和 `tagged(GameplayTag...)`。

| 类 | Id | 怎么做出来 |
| --- | --- | --- |
| `ScaledSpeedModifier` | `es:scaled_speed` | `of(float scale, float seconds)`；`speedScale`、`accelerationScale`、`jumpScale` |
| `SpeedCapModifier` | `es:speed_cap` | `of(float maxSpeed, float seconds)` |
| `ScaledTurnModifier` | `es:scaled_turn` | `scaled(float scale, float seconds)` |
| `PlaneConstraintModifier` | `es:plane_constraint` | `of(Vector3f normal, double offset, float seconds)` |

## 标签

「在不在空中」要用标签来问，而不是用模式名，这样以后加的模式也会给出同样的回答。见[标签和事件](../moves/tags-and-events.md)。

| 方法 | 做什么 |
| --- | --- |
| `GameplayTagContainer getGameplayTags()` | 身体持有的每个标签，放在一个新容器里：它的模式的、姿态的、正在运行的移动和修饰器的，以及从外面加上的 |
| `boolean hasGameplayTag(GameplayTag, boolean exact)` | 是否持有这个标签；不是 `exact` 时，它的子标签也算 |
| `addGameplayTag(GameplayTag)`、`addGameplayTags(GameplayTagContainer)` | 一个外加标签，加在这份副本上，直到被移除。不计数：加两次，移除一次就没了 |
| `removeGameplayTag(GameplayTag)`、`removeGameplayTags(GameplayTagContainer)` | 取下一个外加标签。模拟给的标签取不下来 |
| `boolean cancelFeaturesWithTag(GameplayTag, boolean exact)` | 结束带着它的每个分层移动和修饰器，不管是在运行、已排入还是已调度。从不结束模式。在旁观的客户端上返回 false |
| `boolean hasFeaturesWithTag(GameplayTag, boolean exact)` | 是否有移动或修饰器带着它 |

`MoverTags` 里是 ES 给的标签：`IS_ON_GROUND`、`IS_IN_AIR`、`IS_FALLING`、`IS_FLYING`、`IS_SWIMMING`、`IS_GLIDING`、`IS_CLIMBING`、`IS_CROUCHING`（`mover.stance.is_crouching`）、`IS_PRONE`、`IS_SWIMMING_STANCE`（`mover.stance.is_swimming`，是泳姿，不是模式）、`IS_SPRINTING`、`ANIM_ROOT_MOTION`、`ANIM_ROOT_MOTION_MONTAGE`、`SKIP_VERTICAL_ANIM_ROOT_MOTION`、`DISABLE_LANDING`。

::: warning 外加标签挡不住着地
着地只读模拟给的标签。要让身体在一段时间内不着地，就排入一个带 `MoverTags.DISABLE_LANDING` 标签的修饰器。有两样东西确实会读外加标签：跳跃，以及根运动的竖直部分。在玩家的身体上，这些标签要在服务端和操控的客户端上都加。
:::

## 事件

| 钩子 | 订阅 | 在哪里触发 | 重放时 |
| --- | --- | --- | --- |
| 标签加上、移除 | `addGameplayTagListener(GameplayTagListener)` 和 `removeGameplayTagListener`；或者 `MovementComponent.ON_GAMEPLAY_TAG_ADDED` / `ON_GAMEPLAY_TAG_REMOVED` | 每份副本，旁观的客户端也是，在它运行的每个 tick 之后一次。外加标签马上触发 | 一次纠正带来的变化作为一轮到来，`causedByRollback` 为 true |
| 模式变了 | `addMovementModeChangedListener((mover, previous, next) -> ...)`，或者重写 `onMovementModeChanged(String, String)` | 在模拟内部 | 再次触发 |
| 每个 tick 之前 | `addPreSimulationListener((mover, input) -> ...)`，或者重写 `onPreSimulationTick(MoveInput)` | 在模拟内部 | 再次触发 |
| 撞击 | `Subscription onMovementImpact(Consumer<MovementImpact>)`；`ON_MOVEMENT_IMPACT` | 服务端和操控的客户端 | 从不 |
| 平台带着它走了 | `Subscription onBasedMovementApplied(Consumer<BasedMovementApplied>)`；`ON_BASED_MOVEMENT_APPLIED` | 服务端和操控的客户端，需要开着 **Supports Based Movement**（支持基座移动） | 从不 |
| 一次跳跃 | NeoForge 的 `LivingJumpEvent`，和任何跳跃一样：**Handle Jump**（处理跳跃）或 `jump()` 的跳跃 | 运行这次跳跃的每份副本：服务端和操控的客户端 | 从不 |

`GameplayTagListener` 有两个默认方法，重写哪个都行：`onGameplayTagAdded(MovementComponent mover, GameplayTag tag, MoverEventContext context, boolean external)` 和 `onGameplayTagRemoved(...)`。`context.frame()` 是这份副本最后运行的那一帧；外加标签的 `external` 为 true。`MovementImpact` 带着 `entity()`、`modeId()`、`normal()`、`attempted()`、`achieved()`、`lostSpeed()` 和 `landing()`。关闭 `Subscription` 就不再监听。

`ON_...` 常量就是脚本节点听的那些事件，按名字带着它们的过滤条件：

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

### 模拟内部的钩子

模拟前钩子在每个模拟这个 tick 的副本上、在每个 tick 即将开始时运行，依据的是这个 tick 的请求，每次重放时还会再运行。它排入的东西在每份副本上都属于这个 tick：分层移动在同一个 tick 开始，即时移动效果在模式运行之前应用。所以在这里根据请求上的按钮排入的移动，会在操控的客户端上被预测，服务端也按同一个请求做出它，没有延迟，也没有纠正。模式变化钩子也是一样。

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

::: warning 只根据状态和请求来决定
这些钩子会被重放。它们决定的任何事，都必须能由 `state()`、`MoveInput` 和设置推出来，否则两份副本会做出不同的决定，身体就会被纠正。从这里发出的声音、粒子或数据包，每次重放都会再来一次：这些改为从标签事件里做。
:::

`MoveInput` 带着：表示按着的按钮的 `has(MoveFlags.X)`、`jumpJustPressed`、取某个功能自己输入的 `intentBlock(MoveIntentBlockType)`、`dt`（1/20）和 `tick`。

## 设置和行

各模式共用的数值是 `settings()` 里的设置包；组件自己的行有 setter。两者都是作者设定的数据：从不发送，从不回退。只在一份副本上改，两份副本就会模拟得不一样，所以要在两边都运行的地方改：在预制体里、从 Begin Play（开始运行）里，或者在服务端和操控的客户端上一起改。需要被预测的改动，就用[修饰器](#修饰器)。

```java
CharacterMovementSettings walk = mover.settings().characterMovement(); // null when no mode reads it
StanceSettings stance = mover.settings().get(StanceSettings.TYPE);
if (walk != null) {
    walk.maxSpeed = 6f;
}
```

| 设置包 | `TYPE` id | 字段 |
| --- | --- | --- |
| `CharacterMovementSettings` | `es:character_movement` | `maxSpeed`、`acceleration`、`deceleration`、`stopThreshold`、`jumpUpwardsSpeed`、`turningRate`、`shouldRemainVertical`、`useAccelerationForVelocityMove`、`floorSweepDistance`、`allowTurnDuringRootMotion`、`ignoreBaseRotation`、`groundMovementMode`、`airMovementMode`、`swimmingMovementMode` |
| `StanceSettings` | `es:stance` | `sprintMultiplier`、`crouchMultiplier`、`proneMultiplier` |
| `FallingSettings` | `es:falling` | `airControl`、`terminalVelocity` |
| `SwimmingSettings` | `es:swimming` | `swimSpeed`、`verticalSwimSpeed`、`sinkSpeed`、`waterDrag`、`lavaFactor`、`startImmersionDepth`、`outOfWaterSpeed` |
| `FlightSettings` | `es:flight` | `flySpeed`、`sprintMultiplier`、`verticalSpeed`、`drag`、`verticalDrag` |
| `ClimbingSettings` | `es:climbing` | `climbSpeed`、`climbUpSpeed`、`slideSpeed` |
| `PlanarConstraintSettings` | `es:planar_constraint` | `constrainToPlane`、`planeConstraintNormal`、`planeConstraintOffset` |

每个字段做什么、它的行名和默认值：[设置](../character-movement/settings.md)。

| 行 | 读取 / 设置 |
| --- | --- |
| **Starting Mode**（起始模式） | `startingMovementMode()`、`setStartingMovementMode(String)`。从现在起身体从哪个模式开始；已经开始的身体不变 |
| **Event Scheduling Min Delay** | `eventSchedulingMinDelay()`、`setEventSchedulingMinDelay(float)` |
| **Up Blend Time**（上方向混合时间） | `upBlendTime()`、`setUpBlendTime(float)` |
| **Pushed By The World**（可被世界推动） | `isPushedByTheWorld()`、`setPushedByTheWorld(boolean)` |
| **Supports Based Movement** | `isSupportsBasedMovement()`、`setSupportsBasedMovement(boolean)` |
| **Rigid Bodies**（和刚体的关系） | `getRigidBodies()`、`setRigidBodies(RigidBodyInteraction)`：`WALLS`、`PUSHES`、`PHYSICS` |
| **Handle Jump** | `handlesJump()`、`setHandleJump(boolean)` |
| **Air Jumps** | `maximumInAirJumps()`、`setMaximumInAirJumps(int)` |
| **Run Particles**（奔跑粒子） | `runParticles()`、`setRunParticles(boolean)` |
| **Run Particle Speed**（奔跑粒子速度） | `runParticleSpeed()`、`setRunParticleSpeed(float)` |

### 运行中的 Mover 上的模式

| 方法 | 做什么 |
| --- | --- |
| `List<String> declaredModeIds()` | 这个类搭出的模式，按顺序。`MovementModes` 里有自带模式的 id：`WALKING`、`FALLING`、`SWIMMING`、`CLIMBING`、`FLYING`、`GLIDING` |
| `MovementMode findMode(String)`、`<T> T findMode(String, Class<T>)` | 这个 Mover 的某个模式，用来读取或调整；没有时（或者不是那个类）为 null |
| `boolean addMovementMode(MovementMode)` | 把一个模式放到运行中的 Mover 上，带上它的 `transitions()` 带来的过渡，替换同一 id 下的模式，并装上它要读的设置包。在服务端和操控的客户端上都要调用 |
| `boolean removeMovementMode(String)` | 取下一个模式；处于这个模式的身体会去起始模式 |

```java
WalkingMode walking = mover.findMode(MovementModes.WALKING, WalkingMode.class);
if (walking != null) {
    LeashedTurnGenerator leash = new LeashedTurnGenerator();
    leash.leashDegrees = 0f;         // the body stays on the view: strafing
    walking.setTurnGenerator(leash); // on every copy that simulates, as any setting
}
```

## 扩展移动

Mover 能做的一切，都来自它的类搭出来的东西。一种 Mover 重写 `buildModes`；它放进表里的每个模式和过渡，都声明自己要读的设置包、状态块和输入块，Mover 就正好带着这些。

```mermaid
flowchart LR
    S["common setup"] --> C["你的 Mover 类型"]
    C --> B["buildModes"]
    B --> M["模式"]
    B --> T["过渡"]
    M --> SB["设置包"]
    T --> SB
    M --> K["状态块"]
    M --> I["输入块"]
```

| 你要加 | 继承 | 注册 | 两端都要 |
| --- | --- | --- | --- |
| 一种 Mover | `CharacterMovementComponent`（或 `MovementComponent`） | `ESComponents.register(ESComponentType.of(id, factory)...)` | 是 |
| 一个移动模式 | `MovementMode`，或者自带的模式，比如 `FallingMode` | 你的 Mover 的 `buildModes`，或者运行时用 `addMovementMode` | — |
| 模式之间的过渡 | `MoveTransition` | 某个模式的过渡用 `ModeTable.transition(modeId, rule)`，不管运行什么模式都要问的用 `transition(rule)`，或者模式自己的 `transitions()` | — |
| 一个设置包 | `MovementSettings` | 在静态 `TYPE` 里 `MovementSettingsTypes.register(id, Class, Supplier)`；模式在 `sharedSettingsClasses()` 里列出它 | 是 |
| 模式的记忆 | `MoveStateBlock` | `MoveStateBlocks.register(id, Supplier, ESStateSchema)`；模式在 `stateBlocks()` 里列出它 | 是：按序号发送 |
| 一种分层移动 | `LayeredMove` | `LayeredMoves.register(id, Supplier)`；用 `MoveGraphs.register` 把它放进节点的选择器 | 是：按序号发送 |
| 一种即时移动效果 | `InstantMoveEffect` | `InstantMoveEffects.register(id, Supplier)` | 是：按序号发送 |
| 一种修饰器 | `MovementModifier` | `MovementModifiers.register(id, Supplier)` | 是：按序号发送 |
| 一个转向生成器 | `TurnGenerator` | `TurnGenerators.register(id, Supplier)` | 是 |
| 一种平台 | `MovementBaseKind` | `MovementBaseKinds.register(kind)` | 是：按序号发送 |
| 请求上的一个按钮或值 | `MoveIntentBlock` | `MoveIntentBlocks.register(id, Supplier, ESStateSchema)`，见[你自己的输入块](./input.md#你自己的输入块) | 是：按序号发送 |

要在 common setup 里注册，客户端和专用服务端都要，而且要在任何数据包可能到达之前：会传输的种类，是按它在一个按 id 排序的列表里的位置发送的，没加载某个类的那一端，列表就短一截。一个种类在持有它静态 `TYPE` 的类加载时注册，所以要在那里碰一下每一个：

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

在这里的每个注册表里，同一个 id 注册第二次时都保留第一个；`TurnGenerators` 还会在日志里说一次。

用 `displayName(key)` 注册的组件种类以这个键命名；哪个语言文件里都没有这个键（或者没给键）时，编辑器会把它 id 的路径拆成单词当名字：`mymod:parachute_movement` 显示为 **Parachute Movement**，在添加组件、检视面板和调试器里都一样。

### 一个移动模式

一个降落伞：下落时按住一个键，身体就慢慢下降；松开就再次下落；着地后行走。这个键是模组自己的输入块上的一个按钮 `ParachuteInputs.DEPLOY`，在[你自己的输入块](./input.md#你自己的输入块)里搭建。

模式：下落，但限制下落速度。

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

打开它的过渡，放在下落上：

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

Mover，按上面那样注册：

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

在预制体上用 **Parachute Movement** 代替 **Character Movement**（一个身体只有一个 Mover），再让某个东西把 `ParachuteInputs.DEPLOY` 写进请求：脚本的 **Set Movement Input**（设置移动输入），或者一个 Player Input 子类。
<!-- check: compile the parachute example and try it in game -->

| 模式的规矩 | 为什么 |
| --- | --- |
| 不在 tick 中写任何字段 | 模式会被重放。每个身体各自的记忆，放在它在 `stateBlocks()` 里列出、用 `state.block(TYPE)` 取到的 `MoveStateBlock` 里。每个非静态字段都必须是 `@Configurable`（检视面板里的一行）或 `@Persisted`，自带的模式有一个测试专门检查这一点 |
| 只读参数 | `generateMove` 里不碰世界，也不碰时钟；`simulate` 里只通过 `executor` 碰世界 |
| 声明它读什么 | `sharedSettingsClasses()`、`stateBlocks()`、`inputBlocks()`。没声明的设置包在 `settings` 里为 null；没声明的状态块不会发送 |
| 按标签问，带上标签 | 其他一切都是靠 `gameplayTags()` 知道身体在空中还是在地面上 |
| 通过设置说出下一个模式 | `settings.groundMode()`、`settings.airMode()`，这样把行走模式叫成别的名字的 Mover 也能重用它 |

`super.buildModes(table)` 保留自带的模式和过渡；用自带的 id（`es:gliding`）`put`，会替换那个模式，并保留为这个 id 加的过渡。为某个模式 id 加的过渡只在那个模式运行时才问，排在不管运行什么都要问的过渡之前，按加入的顺序；第一个说出模式的过渡胜出。你自己的模式没有任何自带的过渡，除非你把它们加上。每个过渡都有 **Allow Mode Reentry**（允许重新进入模式）和 **First Sub Step Only**（仅第一个子步）这两行（`allowModeReentry`、`firstSubStepOnly`）。

模式在编辑器里的名字（它分组的标题、模式选择器）是语言键 `<namespace>.movement_mode.<path>`，放在你自己的命名空间下：`mymod.movement_mode.parachute`。过渡的是 `<namespace>.movement_transition.<path>`（`mymod.movement_transition.deploy_parachute`）。没有这个键时，显示 id。模式的行就是它的 `@Configurable` 字段。

### 一个设置包

设置包是一个由 `@Configurable` 数值组成、带一个静态 `TYPE` 的类。要扩展自带的设置包，就继承它：每个要那个自带类型的模式，拿到的都会是你的。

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

自带设置包的子类要先调用 `super.copyFrom(other)`，只在 `other` 是它自己的类时，才复制自己的字段：它可能是从自带的那个填进来的。

### 一个分层移动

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

| 部分 | 是 |
| --- | --- |
| `generateMove(state, input, env, settings, out)` | 这一段的贡献：写 `out.velocity`，用身体自己的坐标系（它的上方向是 +Y；世界向量用 `MovementUtils.worldToLocal(env.up, v)` 转换）。返回 false，表示这一段不贡献任何东西 |
| `onStart(Context)`、`onEnd(Context)` | 开始和结束时各一次。`onStart` 用来在移动开始时读身体（它的朝向）；把读到的东西写进移动自己的字段 |
| `isFinished()`、`isFinished(state, input, env, settings)` | 除非重写，否则按 `duration` 判断；重写它，用于按条件结束的移动 |
| `write`、`read` | 严格互逆，包括 `elapsed`（`writeBase` / `readBase` 处理共有的字段）：忘了自己进度的移动，每次纠正都会从头开始 |
| `copy()` | 一份独立的副本（`copyBase` 复制共有的字段） |
| `kindGameplayTags()`、`survivesSave()` | 这一种的每个移动都带的标签；存档是否保留它（true） |

要让它出现在 **Queue Layered Move** 的选择器里，就注册一个条目，它的参数会变成节点的引脚；**Mix Mode**（混合方式）、**Priority**（优先级）、**Duration**（持续时间）和三个收尾引脚会加在它们后面：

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

和这个种类一样，在 common setup 里注册，两端都要：脚本在客户端上显示时要用到它的名字，在服务端运行时也要。`TypeHandles` 是 LDLib2 的（`com.lowdragmc.lowdraglib2.nodegraphtookit.api.type`）；`KGTypeHandles.VEC3` 给出一个向量引脚。`Arguments` 用 `number`、`vector`、`flag`、`entity`、`text`、`choice` 读引脚，`body()` 是这个移动排入的那个身体。

| 名字 | 语言键 |
| --- | --- |
| **Move**（移动）选择器里的这个移动 | `es.registered.<namespace>.<path>`（`es.registered.mymod.hop`）。没有时显示 id |
| 它自己的每个引脚 | `es.layered_move.pin.<pin name in lower case, spaces as _>`（`es.layered_move.pin.forward_speed`），以及同一个键加 `.tips` 作为提示。两个都要加：节点从这个键取引脚的名字 |
| 每个移动都有的引脚 | ES 自己的 |

<!-- check: a registered move's pin with no es.layered_move.pin.* key in the mod's lang shows the raw key on the node (MoveGraphs.pinLabel uses Component.translatable with no fallback); confirm in game -->

### 一个即时移动效果或修饰器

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

| 部分 | 效果 | 修饰器 |
| --- | --- | --- |
| 做的事 | `apply(MoveState, Context)` 写一次状态，返回有没有东西变了，尤其是模式。`Context` 有 `teleportTo(x, y, z)`、`reenterMode()`、`hasMode(id)`、`env()`、`settings()` | `applyTo(SharedSettings, MoveState)` 在它生效的每个 tick 改一份新的设置副本：是修饰器和设置的纯函数。`isCeiling()` 为 true 时，它在其他修饰器之后应用 |
| 钩子 | — | `onStart`、`onEnd`、`onPreMovement`、`onPostMovement`；它们在模拟里运行，所以任何世界会注意到的事，都要等 `context.resimulating()` 为 false 时再做 |
| 在脚本里 | 在 **Queue Instant Movement Effect**（排入即时移动效果）及同类节点上按种类选 | 在 **Queue Movement Modifier** 上按种类选 |

在这里注册的种类不需要别的代码，就会出现在它节点的种类选择器里：它的 `@ScriptProperty` 字段变成节点的引脚，按字段命名，除非语言键 `es.member.<class name>.<field>` 另有说法；种类按它的类命名（`HaltEffect` 显示为「Halt Effect」），除非 `es.member.<class name>` 另有说法。这些引脚需要你的构建里有 ES 的脚本注解处理器。
<!-- check: the published coordinates of the script annotation processor, for a mod's build file -->

### 转向生成器、平台、混合

| 要改 | 做法 |
| --- | --- |
| 模式怎样转动身体（Walking 是唯一带 **Turn Generator**（转向生成器）的自带模式） | 继承 `TurnGenerator`：`id()`、返回度每秒的 `getTurn(targetYaw, targetPitch, targetRoll, state, input, env, settings, dt, proposed, out)`、`copy()`、`writeFields()`、`readFields(String[])`。用 `TurnGenerators.register(id, Supplier)` 注册；它的 `@Configurable` 字段会变成 **Turn Generator** 下面的行 |
| 身体能站在什么上、被什么带着走 | 实现 `MovementBaseKind`（`id()`、`find(BaseSearch)`、`resolve(level, key, part)`），用 `MovementBaseKinds.register` 注册。自带的种类是 `EntityBaseKind` 和 `MineBox3DBodyKind` |
| 各个提议怎样合并 | `setMovementMixer(MovementMixer)`，或者重写 `createMovementMixer()`，让两份副本做出同样的混合器 |
| 执行前一刻的提议 | `bindProcessGeneratedMovement(ProcessGeneratedMovement)`：`process(MoveState, MoveInput slice, ProposedMove)`，每一段都调用，会被重放；`velocity` 和 `delta` 要一起改。`unbindProcessGeneratedMovement()` |

## 坑

| 现象 | 原因 |
| --- | --- |
| 从客户端代码排入的移动或减速什么也不做，日志里说 `was called on a client, outside the body's simulation` | 是在操控的客户端上排入的。在服务端排入，或者从模拟内部排入 |
| 服务端的推动让玩家的身体每个 tick 都抖 | 从服务端对玩家的身体用了 `addInputVector`、标记或 `setVelocity`。要通过请求来操控它 |
| 服务端排入的加速晚一点才到，还带着一下小跳动 | 对玩家的身体用了 `queueLayeredMove`：它以纠正的形式到达他的客户端。`scheduleLayeredMoveAsAuthority` 让它在两端的同一帧发生，晚 0.3 秒 |
| `queueLayeredMove` 返回 false | 那个身体上已经有 8 个移动在运行或等待，或者是在客户端上调用的 |
| `queueModifier` 返回 `NO_HANDLE` | 已有 16 个修饰器在运行或等待，已经有一个同种类同标签的，或者是在客户端上调用的 |
| 第二个减速不起作用 | 和正在运行的一个种类相同、标签也相同：被拒绝，`NO_HANDLE`。给它们不同的标签 |
| 在服务端设置 `settings()` 的数值，让玩家被来回拉扯 | 设置不会发送：在操控的客户端上也设，或者改用修饰器 |
| 在操控的客户端上用 `setVelocity` 设的速度，被纠正抹掉了 | 它作为一个 `ApplyVelocityEffect` 排到身体模拟的下一个 tick：在那里是一次预测，会随那个 tick 一起重放，但只有服务端自己的代码为同一帧设了同样的速度，才会保留。由服务端单独决定的速度：用 `scheduleInstantEffectAsAuthority`，见[哪份副本，哪个线程](#哪份副本，哪个线程)。要叠加的推动或强制模式，自己排这个效果 |
| 你自己的模式从不离开，或者从不进入 | 它没有任何自带的过渡：用 `transition(modeId, rule)` 为它的 id 加上 |
| 预制体读回来时变成了普通的 Character Movement | 你的 Mover 的 `type()` 没有返回它自己的 id |
| 客户端丢掉你这一种的每个移动，或者解码成了别的 | 数据包到达之前，那一端还没注册这个种类：在 common setup 里碰一下它的 `TYPE` |
| 模拟前钩子里的声音播了好几次 | 重放时它又运行了。改从标签事件里播，标签事件只把一次重放的变化报告一次 |
