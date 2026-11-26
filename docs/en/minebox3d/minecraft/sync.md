# Sync

The server simulates and the clients show. A body marked synced is copied to every client that can see it, as a **replica**: a kinematic body in the client level's physics, driven a tick at a time to where the server says. Players stand on replicas, step onto them and push them, and what they do is told to the server.

```mermaid
sequenceDiagram
    participant S as Server LevelPhysics
    participant C as Client LevelPhysics
    participant M as Your client code
    S->>S: tick: steps
    S->>C: BodySyncPayload: new bodies, changed states, removals
    C->>M: SyncedBodyEvent.Added for each new replica
    C->>C: next tick: each replica driven to its next state
    M->>C: draw with renderPosition / renderRotation
    C->>S: where the player stands on a body, pushes it gave
```

## Syncing a body

```java
LevelBodies.setSynced(crate, true);
```

Only bodies of a server level's own physics are synced. Syncing is off by default; `setSynced(body, false)` or destroying the body takes it away from every client. A private physics is never synced, and a body made on a client is never sent anywhere.

The [minimal example](./index.md#a-minimal-example) makes a synced crate, and [Draw it](../getting-started.md#draw-it) draws its replicas.

## Who receives what

At the end of each server tick, after the steps, every synced body is offered to the players in its level whose client:

- runs MineBox3D with Box3D loaded, so it has the sync channel, and
- has the chunk the body's position is in: from the moment that chunk has reached the client until it leaves the player's view.

Each such client gets at most one payload per level per tick, holding only what changed for it:

| Part | When |
| --- | --- |
| Spawn | The body is new to this client: its shapes, name, mass and state |
| State | The body moved, turned or changed speed. A body at rest sends nothing |
| Removal | The body was destroyed, unsynced, or left the client's view |
| Tuning | A dynamic body's damping, gravity scale or fixed rotation changed |

A change to a body's shapes, type or mass removes its replica and sends it again.

What a replica carries:

| Copied | Not copied |
| --- | --- |
| `name()`, `userData()`, `tag()`, `ignoredTag()` | Joints |
| Sphere, capsule, box and hull shapes, with their filter, sensor flag, friction, restitution, rolling resistance and `StepUpOn` | Mesh and height-field shapes. A synced body with one logs a warning, once |
| Position, rotation, linear and angular velocity | Attachments, and anything else your mod keeps on the body |
| For a dynamic body: its mass and centre of mass | Events: contacts, hits, sensors |

::: tip Tell your bodies apart
`name` and `userData` are what the client sees of your mod's intent. Make your bodies with a name like `"mymod:crate"` or a `userData` id, and look them up on the client by that.
:::

What a client was sent is kept per connection. A player who respawns in the same dimension keeps its replicas. One who changes dimension or logs out is sent everything again when it next sees it.

## Replicas on the client

A replica is made in the client level's physics when its body arrives. The client level's `LevelPhysics` is made then if it did not exist yet.

- **Kinematic, never asleep.** It is moved, not simulated, and it never falls asleep, so it rests exactly where the server's body rests.
- **A short queue.** The server's states wait in a queue of at most three; older ones are dropped. Each client tick takes one, and drives the replica there over the tick. A tick with two states and a tick with none, which jitter and unsynchronised ticks cause, do not make it stop and lunge.
- **Coasting.** With no state waiting, the replica carries on at the server's velocity for up to two ticks, its rotation held, then holds still.
- **Snapping.** A replica more than eight blocks from its next state jumps there instead of being driven.
- **Self-contained.** A replica needs no terrain and brings no entity proxies, unless it is simulated here (see [Client prediction](#client-prediction)).

So a replica runs one to three ticks behind the server, plus the network delay. Draw it with `renderPosition` and `renderRotation`, like any other body.

::: warning Treat replicas as read-only
A replica follows the server. Moving one is undone by the next state, and a replica you destroy is not made again until the server sends that body anew. Change the server's body instead.
:::

### Reading a replica

A replica's own `linearVelocity` is how it is being driven, which lags the network. Ask `SyncedBodies` for what the server said:

| Call | Side | Answer |
| --- | --- | --- |
| `SyncedBodies.isReplica(body)` | Client | Whether the body is a replica |
| `SyncedBodies.networkId(body)` | Both | The body's number on the network: a synced body's on the server, a replica's on the client; `-1` for any other |
| `SyncedBodies.serverVelocity(replica, out)` | Client | The server body's velocity as of the state last taken, m/s |
| `SyncedBodies.serverAngularVelocity(replica, out)` | Client | The same for its turn, rad/s |
| `SyncedBodies.serverPointVelocity(replica, x, y, z, out)` | Client | How fast the server's body moves at a world point |
| `SyncedBodies.serverMass(replica, out)` | Client | The server body's mass, if entities push it; `false` otherwise |
| `SyncedBodies.isDynamicOnServer(body)` | Client | Whether the server simulates the body |
| `physics.sync().replica(id)`, `replicas()` | Client | One replica by number, or all of them |
| `physics.sync().serverBody(id)` | Server | The synced body with that number |
| `physics.sync().knows(player, id)` | Server | Whether that player's client has been sent the body |

The `server…` calls and `isDynamicOnServer` return zero or `false` for a body that is not a replica, rather than throwing.

## SyncedBodyEvent

`SyncedBodyEvent` says when a replica comes and goes. It is fired on `NeoForge.EVENT_BUS`, on the client thread.

| Event | When |
| --- | --- |
| `SyncedBodyEvent.Added` | A replica was made: the player started seeing the body, or it was sent anew |
| `SyncedBodyEvent.Removed` | A replica is about to go: the body was destroyed or unsynced, the player stopped seeing it, or it is being sent anew |

`getReplica()` is the replica, `getNetworkId()` its number, which is the same on every client in the level, and `getLevel()` the client level. `Removed` is fired before the replica is destroyed, so it is still readable.

```java
private static final Int2ObjectMap<Body> CRATES = new Int2ObjectOpenHashMap<>();

@SubscribeEvent
public static void onReplicaAdded(SyncedBodyEvent.Added event) {
    if (Crates.NAME.equals(event.getReplica().name())) {
        CRATES.put(event.getNetworkId(), event.getReplica());
    }
}

@SubscribeEvent
public static void onReplicaRemoved(SyncedBodyEvent.Removed event) {
    CRATES.remove(event.getNetworkId());
}
```

A body whose shapes change is removed and added again under the same number, so a map like this stays right.

## Players on synced bodies

The server takes a client's word for where its player is, as Minecraft does. A client sees bodies a few ticks late, so MineBox3D sends positions on bodies in the body's frame, both ways:

- **Standing.** A client carries its own player, and the vehicle it steers, on the replica it stands on. Before each move packet it tells the server where on that body it stands. The server places the move at that point of its own body before Minecraft checks it, so the speed, flying and sneaking checks run as the client saw them. A point too far from the client's own move is not taken.
- **Pushing.** The server does not check a player's moves against bodies, so the push a client worked out against a replica is told to the server and given there. At most eight pushes a tick are taken, each within three blocks of the player and up to 20 m/s.
- **Others.** The server tells each client where the other entities on synced bodies stand, and the client keeps them on its replicas.
- **Arriving.** After a teleport, a respawn or joining, a client holds its player still until the server says the bodies around it have been sent, for at most 100 ticks. A deck whose chunk arrives a tick before the deck would otherwise let the player fall through.

## Client prediction

By default a client only shows the server's bodies. Prediction lets a client simulate the bodies around its own player instead, so what the player does to them shows at once. It takes a mod on each side.

```mermaid
flowchart TD
    A["Server: SyncedBodies.setPrediction<br/>which frame each player ran, and where"] --> B["Bodies near a predicting player<br/>sent every tick, tagged with the frame"]
    C["Client: sync().setPredictor<br/>where it predicts, its own body"] --> D["Replicas near the centre<br/>simulated here, not driven"]
    B --> E["LevelRewind.know:<br/>server state vs. what this client ran"]
    D --> E
    E -->|"within 0.1 block and 4°"| F["Nothing to do"]
    E -->|"further off"| G["Put there, ticks since run again"]
```

**On the server**, `SyncedBodies.setPrediction(prediction)` sets one `Prediction`, from common setup. One mod at a time.

| `Prediction` method | Answer |
| --- | --- |
| `frameOf(player)` | The client's number for the input frame the server ran for this player this tick, or `BodySyncPayload.NO_FRAME` |
| `centreOf(player)` | Where the player's client predicts now, or `null` |
| `ownBodyOf(player)` | The body the client predicts as its own, or `null` (the default) |

Within ten blocks of a predicting player's centre, every synced body is sent every tick, moved or not, so its client can check each one.

**On the client**, `physics.sync().setPredictor(predictor)` sets a `Predictor` on the client level's physics; `null` stops predicting.

| `Predictor` method | Answer |
| --- | --- |
| `centre()` | Where bodies are simulated here, or `null` for nowhere now |
| `localTickOf(frame)` | The client physics tick that ran that frame, or `Long.MIN_VALUE` |
| `isOwn(tag, name)` | Whether a synced body is the client's own. No replica is made of it |
| `simulates(tag, name)` | Whether a replica near the centre is simulated here. Default `true`; say `false` for another player's predicted body |
| `ownBody()` | The client's own body, to hold the server's states of it against |

While a predictor is set:

- A replica within eight blocks of `centre()` becomes dynamic and is simulated here, with the server's mass and last velocity, if the server simulates it and the client has everything it touches and every joint that holds it. While it is, it needs terrain like any dynamic body, and the blocks around it are loaded the tick it starts. `SyncedBodies.isSimulated(replica)` says which.
- Every server state of such a body is compared with where this client had it at the matching tick. Off by more than 0.1 block or 4°, the body is put where the server said and the ticks since are simulated again.
- The ticks run again only touch the bodies near the centre. Where a body was drawn fades into where it is over six frames.

## Rewind and resimulation

`LevelRewind`, from `physics.rewind()`, rolls a level's bodies back and simulates past ticks again. Prediction uses it, and a mod can use it directly on either side. It runs on the level's thread.

- **Watch.** `watch(key, centre)` records, at the end of every tick, the bodies within `BUBBLE_RADIUS` (8 blocks) of a point, for `HISTORY_TICKS` (20 ticks). `unwatch(key)` stops. Nothing is recorded while nothing is watched.
- **Run again.** `resimulate(from)` puts the recorded bodies back as they were at the end of tick `from - 1` and runs the ticks from `from` up to the last recorded one. `requestResimulation(from)` asks for that at the start of the next tick, before anything is given its new targets. `canResimulateFrom(from)` says whether the ticks are still held.
- **Correct.** `know(tick, body, x, y, z, qx, qy, qz, qw, vx, vy, vz, wx, wy, wz)` gives where a body really was at the end of a tick. If that is further than `POSITION_THRESHOLD` (0.1 block) or `ROTATION_THRESHOLD_DEGREES` (4°) from the record, the body is put there and a run from the next tick is requested.

During a run, the other bodies of the world are taken out of the simulation and put back as they were afterwards. Kinematic bodies are driven along their recorded paths. Contacts, hits and joint events the run raises are dropped. Each tick run again tells the tick listeners `beforeResimTick` and `afterResimTick`, so a mod can give that tick's inputs again:

```java
LevelRewind rewind = physics.rewind();
rewind.watch("mymod:arena", () -> arenaCentre);

// later: an input for tick 120 arrives late
physics.addTickListener(new LevelPhysics.TickListener() {
    @Override
    public void beforeResimTick(LevelPhysics p, long tick) {
        if (tick == 120) {
            crate.applyLinearImpulseToCenter(0, 200, -150);
        }
    }
});
rewind.requestResimulation(120);
```

The recording itself is a `RewindHistory`, from `com.lowdragmc.minebox3d.physics`: each body's position, rotation, velocities and sleep state at the end of each tick, in a ring. `rewind.history()` is the level's. You can also make one of your own, `new RewindHistory(ticks)`, and use `record`, `restore`, `position` and `rotation` for your own rollback. Joints and contacts are not recorded, so a run again meets them afresh.

## Limits

- **A client without MineBox3D gets nothing.** The sync channel is optional, so a vanilla client, or one where Box3D could not load, can still join. It sees no bodies, and its player walks through them, because the server takes its word for where it is.
- **Same version on both sides.** The sync payloads carry a protocol version. A client whose MineBox3D speaks another version is refused when it connects, so run the same MineBox3D release on the server and the clients.
- **Only the level's own physics.** Private physics is never synced, and nothing goes from a client's bodies to the server.
- **No joints.** A client sees where bodies are, not what holds them. Make joints on the client yourself if a client-side effect needs them.
- **Bandwidth.** Every moving synced body is a state per player per tick. Sync what players see and touch, and keep effects that only look good on the client.

## Related

- [Entities](./entities.md): how players and other entities meet bodies.
- [Debugging](./debugging.md): replicas show in cyan in the debug view.
- [Threading](../physics/threading.md): why every call above runs on the level's thread.
