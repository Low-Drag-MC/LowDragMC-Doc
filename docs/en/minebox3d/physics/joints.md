# Joints

A joint constrains how two bodies move relative to each other: a hinge, a ball and socket, a rope, a slider. You describe it with a `JointDef` subclass and create it with `world.createJoint(def)`, which returns the matching `Joint` subclass.

```java
RevoluteJoint hinge = world.createJoint(new RevoluteJointDef()
        .bodies(post, door)
        .worldFrame(0, 1, 0, new Quaternionf().rotateX((float) -Math.PI / 2)) // frame z up: a vertical hinge
        .limits(-1.5f, 0));
```

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/joints.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/joints.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/joints.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>A wrecking ball on a chain of seven capsules joined by spherical joints swings into a wall of crates. Then a bridge of planks on revolute joints sags under dropped crates.</figcaption>
</figure>

## Joint Types

| `JointType` | Definition | What it does |
| --- | --- | --- |
| `REVOLUTE` | `RevoluteJointDef` | Body B turns about the frames' shared z axis: hinges, doors, elbows. |
| `SPHERICAL` | `SphericalJointDef` | Body B turns freely about a shared point, within a cone and a twist range: shoulders, hips, chains. |
| `DISTANCE` | `DistanceJointDef` | Keeps two points a length apart, rigidly or as a spring, with limits and a motor: rods, ropes, springs. |
| `WELD` | `WeldJointDef` | Holds the two bodies together, rigidly or as a spring. |
| `PRISMATIC` | `PrismaticJointDef` | Body B slides along frame A's x axis without turning: pistons, sliding doors. |
| `WHEEL` | `WheelJointDef` | A wheel (body B) on a chassis (body A): spin, suspension and steering. |
| `MOTOR` | `MotorJointDef` | Drives body B towards a pose and velocity relative to body A: a body following an animation. |
| `FILTER` | `FilterJointDef` | No constraint. Only stops the two bodies colliding with each other. |
| `PARALLEL` | `ParallelJointDef` | A spring that keeps frame B's z axis parallel to frame A's: keeps a body upright. |
| `MOTION_LOCK` | `MotionLockJointDef` | Locks body B's movement along frame A's axes, and its turning to frame A's z axis. |
| `MOVER` | `MoverJointDef` | Box3D's dynamic character mover drive: a velocity in frame B's xz plane, up to a force. Experimental. |
| `POGO` | `PogoJointDef` | Box3D's dynamic character mover spring, holding the body off the ground. Experimental. |
| `CONSTRAINT` | `ConstraintJointDef` | MineBox3D's configurable joint: each of six degrees of freedom free, limited or locked, with drives. |

## Creating a Joint

### Frames

A joint is measured between two frames, one on each body. Each frame is a position and a rotation in its body's own space, measured from the body's origin (not its centre of mass, which moves when shapes change). Each joint type reads the frames its own way. For example, a revolute joint turns about the z axis the two frames share, and a prismatic joint slides along frame A's x axis.

The usual way to place a joint is `worldFrame(x, y, z, rotation)`. It sets both local frames from one world pose and where the two bodies are now, so the frames coincide and the joint starts at rest. Set the bodies first: `worldFrame` before `bodies` throws `IllegalStateException`.

```java
// a hinge at (4, 2, 0) turning about the world z axis
new RevoluteJointDef().bodies(a, b).worldFrame(4, 2, 0);

// the same hinge turning about the world y axis: the frame's z axis points up
new RevoluteJointDef().bodies(a, b).worldFrame(4, 2, 0, new Quaternionf().rotateX((float) -Math.PI / 2));
```

`localFrameA(x, y, z, rotation)` and `localFrameB(x, y, z, rotation)` set the frames in each body's space directly. Use them when the two frames should not coincide, such as the two anchors of a distance joint.

### Common Fields

Every `JointDef` has these fields, with chained setters:

| Setter | Default | Meaning |
| --- | --- | --- |
| `bodies(a, b)` | — | The two bodies. They must be alive, different and in the world creating the joint. |
| `localFrameA`, `localFrameB`, `worldFrame` | Identity at each body's origin | See [Frames](#frames). |
| `collideConnected(boolean)` | `false` | Whether the two bodies still collide with each other. |
| `thresholds(force, torque)` | `Float.MAX_VALUE` | Force (N) and torque (N·m) above which the joint is reported in [joint events](#joint-events). Box3D never breaks a joint itself. |
| `userData(long)` | `0` | Passed to Box3D. |

The fields `constraintHertz` (60) and `constraintDampingRatio` (2) set how stiffly the joint corrects drift. Leave them unless a joint is too soft or jitters.

Bad values throw `IllegalArgumentException` when the joint is created: a missing body, `bodies(a, a)`, bodies of two worlds, a rotation that is not a unit quaternion, a limit range with its lower end above its upper end.

### Changing a Live Joint

Every typed joint has getters and setters for its parameters, such as `RevoluteJoint.setMotorSpeed` or `SphericalJoint.setConeLimit`. All joints share:

| Method | Meaning |
| --- | --- |
| `setLocalFrameA`, `setLocalFrameB` | Move a frame. |
| `setCollideConnected(boolean)` | |
| `setForceThreshold`, `setTorqueThreshold` | |
| `constraintForce(out)`, `constraintTorque(out)` | What the joint applied in the last step, world space. |
| `linearSeparation()`, `angularSeparation()` | How far the joint is pulled past what it allows, m and radians. |
| `wakeBodies()` | Wakes both bodies. |
| `bodyA()`, `bodyB()`, `other(body)` | |

::: warning Changes do not wake bodies
Box3D does not wake the bodies when a joint property changes. A sleeping body given a new motor speed or target stays asleep. Call `joint.wakeBodies()` after the change.
:::

### Lifetime

`joint.destroy(wakeBodies)` removes the joint. A joint also goes with either of its bodies and with the world. Afterwards `isValid()` is false and its methods throw `IllegalStateException`; `destroy` on it does nothing. `body.joints()` lists the joints a body is in.

## Revolute

Body B turns about the z axis that both frames share. The angle is zero where the frames coincide.

| Setter | Meaning |
| --- | --- |
| `limits(lower, upper)` | Radians. Box3D clamps both to ±0.99π. |
| `motor(maxTorque, speed)` | N·m and rad/s. |
| `spring(hertz, dampingRatio, targetAngle)` | Pulls towards `targetAngle`, −π to π. |

`RevoluteJoint.angle()` reads the angle now. `motorTorque()` reads what the motor applied in the last step.

A rope bridge of planks along x, each hinged to the next about the world z axis:

```java
Body left = world.createBody(new BodyDef().position(0, 5, 0));
Body right = world.createBody(new BodyDef().position(10, 5, 0));
Body previous = left;
for (int i = 0; i < 10; i++) {
    double x = i + 0.5; // plank centres, one metre apart
    Body plank = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(x, 5, 0));
    plank.createShape(new ShapeDef().density(600), Geometry.Box.of(0.5f, 0.05f, 0.75f));
    world.createJoint(new RevoluteJointDef().bodies(previous, plank).worldFrame(x - 0.5, 5, 0));
    previous = plank;
}
world.createJoint(new RevoluteJointDef().bodies(previous, right).worldFrame(10, 5, 0));
```

## Spherical

Body B turns freely about a point it shares with body A. The swing is limited to a cone about frame A's z axis, and the twist about frame B's z axis to a range.

| Setter | Meaning |
| --- | --- |
| `coneLimit(angle)` | Radians, 0 to π/2: the widest swing of frame B's z axis away from frame A's. |
| `twistLimits(lower, upper)` | Radians. Box3D clamps both to ±0.99π. |
| `spring(hertz, dampingRatio, target)` | Pulls towards a rotation of frame B relative to frame A. |
| `motor(maxTorque, vx, vy, vz)` | Drives B's angular velocity relative to A, in frame A. |

`SphericalJoint.coneAngle()` and `twistAngle()` read the angles now.

A chain of seven capsules from a static beam, with a heavy ball at its end:

```java
Body previous = beam; // a static body at (0, 10, 0)
for (int i = 0; i < 7; i++) {
    double y = 9.5 - i; // link centres, one metre apart
    Body link = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, y, 0));
    link.createShape(new ShapeDef().density(800), new Geometry.Capsule(0, -0.4f, 0, 0, 0.4f, 0, 0.1f));
    world.createJoint(new SphericalJointDef().bodies(previous, link).worldFrame(0, y + 0.5, 0));
    previous = link;
}
Body ball = world.createBody(new BodyDef().type(BodyType.DYNAMIC).position(0, 2.5, 0));
ball.createShape(new ShapeDef().density(4000), new Geometry.Sphere(0, 0, 0, 0.5f));
world.createJoint(new SphericalJointDef().bodies(previous, ball).worldFrame(0, 3, 0));
```

For a cone limit, turn the frame so its z axis points along the limb. Here it points down:

```java
world.createJoint(new SphericalJointDef()
        .bodies(pivot, arm)
        .worldFrame(0, 5, 0, new Quaternionf().rotateX((float) Math.PI / 2)) // frame z: world -y
        .coneLimit(0.6f)
        .twistLimits(-0.3f, 0.3f));
```

## Distance

A distance joint keeps the origins of the two frames a length apart. With the default frames, those are the two bodies' origins. Do not place it with `worldFrame(x, y, z)`: that puts both anchors at one point.

| Field or setter | Default | Meaning |
| --- | --- | --- |
| `length(float)` | `1` | Rest length, m. Must be positive. |
| `spring(hertz, dampingRatio)` | Off | Without a spring the joint is a rigid rod. |
| `limits(min, max)` | Off | Length range, m. |
| `lowerSpringForce`, `upperSpringForce` | Unlimited | How hard the spring may pull (negative) and push, N. |
| `enableMotor`, `maxMotorForce`, `motorSpeed` | Off | A motor along the line, N and m/s. |

::: info
The limits and the motor act only when the spring is enabled. A rigid distance joint ignores them.
:::

```java
// a rod two metres long, between the bodies' origins
DistanceJoint rod = world.createJoint(new DistanceJointDef().bodies(ceiling, lamp).length(2));

// a rope: a zero-hertz spring pulls with no force, so only the limits hold
DistanceJoint rope = world.createJoint(new DistanceJointDef()
        .bodies(ceiling, lamp)
        .localFrameA(0, -0.5f, 0, new Quaternionf()) // half a metre below the ceiling body's origin
        .spring(0, 0)
        .limits(0.5f, 3));
float now = rope.currentLength();
```

## Weld

A weld holds frame B to frame A in position and rotation. At zero hertz it is as stiff as Box3D can make it.

```java
world.createJoint(new WeldJointDef().bodies(wall, sign).worldFrame(0, 5, 0));

// rigid in position, springy in rotation:
// springs(linearHertz, linearDampingRatio, angularHertz, angularDampingRatio)
world.createJoint(new WeldJointDef().bodies(wall, sign).worldFrame(0, 5, 0).springs(0, 0, 4, 0.5f));
```

::: info
Box3D's solver cannot hold a long chain of welded bodies perfectly rigid. For one rigid object, put all its shapes on one body instead.
:::

## Prismatic

Body B slides along frame A's x axis and does not turn relative to body A. The translation is zero where the frames' origins coincide.

| Setter | Meaning |
| --- | --- |
| `limits(lower, upper)` | m along the axis. |
| `motor(maxForce, speed)` | N and m/s. |
| `spring(hertz, dampingRatio, targetTranslation)` | Pulls towards a translation. |

```java
PrismaticJoint piston = world.createJoint(new PrismaticJointDef()
        .bodies(base, ram)
        .worldFrame(0, 1, 0, new Quaternionf().rotateZ((float) Math.PI / 2)) // frame x points up
        .limits(0, 1.5f)
        .motor(5000, 0.5f)); // up to 5000 N, rising at 0.5 m/s
float extended = piston.translation();
```

## Wheel

Body A is the chassis and body B the wheel. The wheel spins about frame B's z axis and rides a suspension along frame A's x axis.

| Setter or field | Default | Meaning |
| --- | --- | --- |
| `suspension(hertz, dampingRatio)` | On, 1 Hz, 0.7 | The suspension spring. |
| `enableSuspensionLimit`, `lowerSuspensionLimit`, `upperSuspensionLimit` | Off | m along frame A's x. |
| `spinMotor(maxTorque, speed)` | Off | N·m and rad/s. |
| `enableSteering`, `targetSteeringAngle`, `maxSteeringTorque` | Off | Steering about the suspension axis. Off, the wheel points straight ahead. |

```java
WheelJoint axle = world.createJoint(new WheelJointDef()
        .bodies(chassis, wheel)
        .worldFrame(wx, wy, wz, new Quaternionf().rotateZ((float) Math.PI / 2)) // x up, z along the axle
        .suspension(4, 0.7f)
        .spinMotor(200, 10));
```

## Motor

A motor joint drives body B towards frame B coinciding with frame A, by springs of limited force. It also drives towards a velocity relative to A. Move the target by moving frame A.

```java
MotorJoint follow = world.createJoint(new MotorJointDef()
        .bodies(anchor, puppet)
        .linearSpring(4, 1, 1.0e5f)    // hertz, damping ratio, max force (N)
        .angularSpring(4, 1, 1.0e5f)); // hertz, damping ratio, max torque (N·m)

follow.setLocalFrameA(3, 0, 0, new Quaternionf()); // the new target
follow.wakeBodies();
```

::: warning
Each part acts only when its maximum force or torque is above zero, and a spring also needs its hertz above zero. Box3D's defaults are all zero, so a `MotorJointDef` with no settings does nothing.
:::

## Filter and Parallel

A filter joint has no constraint. It only stops its two bodies colliding with each other, for a pair that filter bits cannot single out, such as two overlapping limbs of one ragdoll. Like any joint, it also keeps the bodies in one island, so they sleep and wake together.

```java
world.createJoint(new FilterJointDef().bodies(upperArm, torso));
```

A parallel joint is a spring that turns frame B's z axis back parallel to frame A's. It keeps a body upright without holding its position.

```java
// spring(hertz, dampingRatio, maxTorque)
world.createJoint(new ParallelJointDef().bodies(ground, post).spring(2, 1, 1.0e5f));
```

## Mover and Pogo

`MoverJointDef` and `PogoJointDef` are Box3D's dynamic character mover. The mover joint drives the character (body B) towards a velocity in frame B's xz plane, up to `maxForce`, without turning it. The pogo joint is a spring along frame B's y axis that holds the character `restLength` above the ground point frame A marks. Box3D marks both as experimental.

## Motion Lock

A motion lock joint locks body B's movement along any of frame A's axes, and can restrict its turning to frame A's z axis. Against a static body it keeps a body on a line, a plane or a point, or keeps it upright.

```java
Quaternionf zUp = new Quaternionf().rotationX((float) -Math.PI / 2); // frame z points up
MotionLockJoint lock = world.createJoint(new MotionLockJointDef()
        .bodies(ground, crate) // ground: a static body
        .worldFrame(cx, cy, cz, zUp)
        .lockLinear(false, false, true) // no movement along frame z: stays at this height
        .lockAngularXY(true));          // turns about the vertical only
```

`lock.lockLinear(axis, lock)` (axis `0`, `1` or `2`) and `lock.lockAngular(lock)` change it at run time.

| You want | Use |
| --- | --- |
| A body that never turns | `Body.setFixedRotation(true)` or `BodyDef.fixedRotation`. No joint needed. |
| A body that stays upright but may turn about one axis | A motion lock joint with `lockAngularXY(true)`. |
| A body kept on a line, a plane or a point | A motion lock joint with `lockLinear(…)` against a static body. |
| A body that leans back upright with some give | A [parallel joint](#filter-and-parallel). |

## Constraint Joint

The constraint joint is MineBox3D's own joint type, configured like a physics asset constraint in Unreal Engine. Body A is the parent and body B the child. Each of the six degrees of freedom is free, limited or locked, the limits can be hard or soft, and linear and angular drives pull the child towards a target.

The axes follow Unreal's convention: frame B's x axis is the twist axis, swing 1 turns about frame A's z axis, and swing 2 about frame A's y axis. Linear motion is frame B's anchor along frame A's axes.

### Settings

What the joint does is a `ConstraintJointSettings`. A new one is a ball and socket: the three linear axes `LOCKED`, the three angles `FREE`, limits of π/4 ready to turn on, no drives, mass conditioning on.

| Field | Meaning |
| --- | --- |
| `linearMotionX/Y/Z`, `linearMotion(motion)` | `ConstraintMotion.FREE`, `LIMITED` or `LOCKED` per axis. |
| `linearLimit`, `linearLimitResponse` | How far the anchor may move along the limited axes together (a sphere, a circle or a band), m. |
| `twistMotion`, `swing1Motion`, `swing2Motion`, `angularMotion(motion)` | Per angle. |
| `twistLimits(lower, upper)`, `twistLimit(angle)` | The twist range. Box3D keeps it within ±0.99π. |
| `swingLimits(swing1, swing2)` | Each swing's half angle. Box3D keeps each within 0.97π. |
| `swingLimitShape` | `ELLIPSE` (default) or `PYRAMID` when both swings are limited. |
| `twistLimitResponse`, `swingLimitResponse` | A `ConstraintLimitResponse`: hard by default; `soft(stiffness, damping)` for a spring past the limit; `restitution` for a bounce off a hard one. |
| `parentInverseMassScale` | 0 to 1. `0` means the child never moves the parent. |
| `massConditioning` | Evens out the bodies' inertia for this joint, for steadier chains of very different bodies. On by default. |

A hinge that bends one way only, about frame A's z axis:

```java
ConstraintJointSettings elbow = new ConstraintJointSettings().swingLimits(1.4f, 0);
elbow.twistMotion = ConstraintMotion.LOCKED;
elbow.swing1Motion = ConstraintMotion.LIMITED;
elbow.swing2Motion = ConstraintMotion.LOCKED;

ConstraintJoint joint = world.createJoint(new ConstraintJointDef()
        .bodies(upperArm, forearm)
        .worldFrame(ex, ey, ez, frame)
        .settings(elbow));
```

`joint.setSettings(settings)` swaps everything at once, for example a profile change. Rows that still hold the same thing keep their impulses, so retuning a drive does not jolt the bodies. `joint.settings(out)` reads the settings as Box3D keeps them: twist range ordered, angles clamped, target normalised.

`joint.angles(out)` reads twist, swing 1 and swing 2 now. `joint.linearOffset(out)` reads frame B's anchor from frame A's.

### Drives

A `ConstraintDrive` pulls towards a target position by its `stiffness` and towards a target velocity by its `damping`.

| Field | Default | Meaning |
| --- | --- | --- |
| `positionDrive`, `velocityDrive` | `false` | Which targets the drive pulls towards. |
| `stiffness`, `damping` | `0` | 1/s² and 1/s in acceleration mode; otherwise N/m and N·s/m, or N·m/rad and N·m·s/rad. |
| `accelerationMode` | `true` | The numbers are per unit of mass, so light and heavy bodies follow alike. |
| `maxForce` | `0` | The most force or torque per axis. `0` means no limit, unlike Box3D's motors. |

`drive(stiffness, damping, maxForce)` sets all of these and turns on the position drive if `stiffness > 0` and the velocity drive if `damping > 0`.

| Settings field | Drives |
| --- | --- |
| `linearDriveX/Y/Z` | The anchor along frame A's axes, towards `linearPositionTarget` and `linearVelocityTarget`. A drive on a locked axis does nothing. |
| `slerpDrive` | With `angularDriveMode = SLERP` (default): frame B along the shortest turn towards `angularOrientationTarget`. Drives nothing while any angle is locked. |
| `twistDrive`, `swingDrive` | With `angularDriveMode = TWIST_SWING`: the twist about frame B's x, and both swings. |

```java
ConstraintJointSettings pose = new ConstraintJointSettings();
pose.slerpDrive.drive(200, 30, 0); // 200 1/s², 30 1/s, no force cap
ConstraintJoint shoulder = world.createJoint(new ConstraintJointDef()
        .bodies(torso, upperArm)
        .worldFrame(sx, sy, sz, frame)
        .settings(pose));

// each tick: frame B's rotation relative to frame A from the animation
shoulder.setDriveTargets(0, 0, 0, 0, 0, 0, animRotation, 0, 0, 0);
shoulder.wakeBodies();
```

`setDriveTargets(px, py, pz, vx, vy, vz, orientation, wx, wy, wz)` replaces only the targets: linear position and velocity in frame A, the orientation of frame B relative to frame A, and the angular velocity.

### ConstraintJointBatch

`ConstraintJointBatch` sets the drive targets of many constraint joints of one world in one call, and reads their state in another. Use it to drive a whole ragdoll from an animation every tick.

```java
ConstraintJointBatch batch = new ConstraintJointBatch(joints);
float[] targets = new float[batch.size() * ConstraintJointBatch.TARGET];
for (int i = 0; i < batch.size(); i++) {
    int o = i * ConstraintJointBatch.TARGET; // [px py pz, vx vy vz, qx qy qz qw, wx wy wz]
    Quaternionfc q = animRotations[i];
    targets[o + 6] = q.x();
    targets[o + 7] = q.y();
    targets[o + 8] = q.z();
    targets[o + 9] = q.w();
}
batch.setTargets(targets, true); // true wakes the bodies

float[] state = new float[batch.size() * ConstraintJointBatch.STATE];
batch.readState(state); // per joint: [twist, swing 1, swing 2, offset x y z, linear separation, angular separation]
```

Every joint's orientation must be a unit quaternion, so a zero-filled array is refused. All values are checked before any is stored: a NaN anywhere throws `IllegalArgumentException` and changes nothing. The set of joints is fixed when the batch is made; a destroyed joint makes every call throw `IllegalStateException`.

`BodyBatch` does the same for kinematic bodies; see [Kinematic Bodies](./bodies-and-shapes.md#kinematic-bodies).

## Joint Events

Box3D never breaks a joint. It reports a joint whose force or torque passed its threshold in `world.events().jointEvents()`, once per step it did, while its bodies are awake. Breaking it is your decision:

```java
world.createJoint(new SphericalJointDef()
        .bodies(beam, lamp)
        .worldFrame(0, 5, 0)
        .thresholds(2000, Float.MAX_VALUE)); // report above 2000 N

// after the frame's steps
for (WorldEvents.JointEvent event : world.events().jointEvents()) {
    Joint joint = event.joint(); // null for a joint not made through the API
    if (joint != null && joint.isValid()) {
        joint.destroy(true); // wake the bodies so they fall
    }
}
```

The same joint can appear once for every step of the frame, hence the `isValid()` check. See [World Events](./queries-and-events.md#world-events) for the other events.

## Related Pages

- [Bodies and Shapes](./bodies-and-shapes.md)
- [Queries and Events](./queries-and-events.md)
- [Physics API](./index.md)
