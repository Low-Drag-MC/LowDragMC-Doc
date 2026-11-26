# Entities

Minecraft entities and the level's bodies meet both ways. An entity pushes the bodies it walks into, and a body that runs into an entity pushes it back by mass. Entities are stopped by bodies, step onto them, and ride on them.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/minebox3d/videos/entities.webp" style="width: 100%">
<source src="/assets/minebox3d/videos/entities.mp4" type="video/mp4">
<track kind="captions" src="/assets/minebox3d/videos/entities.en.vtt" srclang="en" label="English" default>
</video>
<figcaption>A minecart on powered rails ploughs through three stacks of crates.</figcaption>
</figure>

```mermaid
flowchart LR
    E["Minecraft entity"] -- "EntityProxies:<br/>a proxy body driven each tick" --> P["Proxy"]
    P -- "pushes" --> B["Dynamic body"]
    B -- "pushes back:<br/>EntityPushedByBodyEvent" --> E
    E -- "Entity.move: stopped, steps up,<br/>pushes by mass (EntityCollisions)" --> B
    B -- "carries what stands on it<br/>(EntityBases)" --> E
```

| Part | Class | What it does |
| --- | --- | --- |
| Proxies | `EntityProxies` | Entities near bodies become bodies in the world |
| Shapes | `EntityShapes` | Which shape and mass a proxy has, and which entities get none |
| Moves | `EntityCollisions` | An entity's own move is stopped by bodies, steps onto them and pushes them |
| Bases | `EntityBases` | An entity standing on a body is carried with it |
| Authority | `EntityAuthority` | Whose word an entity's position is: its client's or the server's |

## Entities as proxy bodies

Every tick, before the steps, each entity near a body that is pushed by entities gets a **proxy**: a kinematic body with the entity's shape. "Near" is within `reach` (two blocks) of the body's bounds. By default every dynamic body is pushed by entities, so a crate in a field brings proxies for the sheep around it.

- **Driven, not placed.** A proxy is driven by velocity to where its entity will be when the tick's steps end. A crate the player walks into is pushed aside, not overlapped. A player's proxy goes to where the player is, since its client moves it.
- **Teleports are jumps.** An entity that moved more than `teleportDistance` (two blocks) in a tick is put there instead, so `/tp` does not fling everything on the way.
- **Gone when not needed.** A proxy goes when its entity is removed, changes level, or has been away from every body for `keepTicks` (20 ticks).
- **Resized in place.** An entity that changes size, crouching or growing up, keeps its proxy with new shapes and a new mass.
- **Entities only.** Proxies collide with neither terrain nor each other. Minecraft's own collision handles entities against blocks.

`physics.entities().proxyOf(entity)` is an entity's proxy, if it has one. `EntityProxies.entityOf(body)` is the entity a proxy stands for, or `null` for any other body.

::: tip Hearing about entities
Proxy shapes have hit events on, so `world().events().contactHits()` also lists bodies hitting entities faster than the world's hit threshold. Use `EntityProxies.entityOf(shape.body())` to tell which hits are entities. Proxies do not ask for contact begin and end events; enable them on your own body's shapes to hear when it touches an entity. See [Queries and Events](../physics/queries-and-events.md).
:::

### Shapes and masses

`EntityShapes` decides what a proxy is. By default it is the entity's collision box, standing on the entity's position, and the entity's mass is that box's volume times `entityDensity`. The default density, 110 kg/m³, makes a player about 70 kg.

| Entity | Default |
| --- | --- |
| Most entities | The collision box; mass from its volume |
| Paintings, item frames, leash knots | Infinite mass: no body moves them |
| Mobs with no AI | Infinite mass: they never travel, so pushes would only pile up |
| Markers, interactions, displays | Infinite mass |
| Part entities (an ender dragon's parts) | No proxy, unless a provider gives one |
| Spectators | No proxy |

A **provider** changes this for the entities it knows. Providers are asked newest first, and the first that answers wins.

```java
EntityShapes.register(new EntityShapes.Provider() {
    @Override
    public List<Geometry> shapes(Entity entity) {
        if (entity instanceof Slime slime) {
            float r = slime.getBbWidth() / 2;
            return List.of(new Geometry.Sphere(0, r, 0, r)); // in the entity's frame: origin at its feet
        }
        return null; // not ours: the next provider, or the collision box
    }

    @Override
    public float mass(Entity entity) {
        return entity instanceof IronGolem ? 600 : Float.NaN; // NaN: the next provider, or the box's volume
    }
});

EntityShapes.exclude(entity -> entity instanceof ItemEntity); // dropped items never get a proxy
```

| Provider method | Return |
| --- | --- |
| `shapes(entity)` | The shapes; `null` to pass; an empty list for no proxy |
| `yawFollows()` | Whether the shapes turn with the entity's yaw. Default `false`; say `true` for anything asymmetric |
| `mass(entity)` | kg, more than 0; `Float.NaN` to pass; `Float.POSITIVE_INFINITY` for an entity no body moves |

::: warning Register at startup
Register providers and exclusions once, during mod setup. They are asked on the level's thread whenever a proxy is made or resized, on both sides, so give the same answer on the client as on the server.
:::

### Proxy settings

`physics.entities().settings()` holds one set per world.

| Setting | Default | Meaning |
| --- | --- | --- |
| `reach(float)` | `2.0` | Blocks around a body's bounds within which entities get proxies |
| `keepTicks(int)` | `20` | Updates a proxy stays after its entity left every body's reach |
| `teleportDistance(double)` | `2.0` | A move longer than this in one tick, in blocks, is a teleport |
| `pushEntities(boolean)` | `true`; `false` in a private physics | Whether bodies push the entities they run into |
| `entityDensity(float)` | `110` | kg/m³ of collision box, for entities without a provider's mass |
| `strength(float)` | `300` (`LevelPhysics.ENTITY_STRENGTH`); `0` in a private physics | The [force cap](#the-force-cap), N per kg of the entity |

## Bodies push entities

After the tick's steps, each body that ran into an entity is settled as an inelastic collision of the two. The body keeps the part of its momentum the entity's lightness lets it keep, and the entity's velocity changes by the rest before its next move. Momentum is kept and no energy is made. A light crate slid into a player nudges it; a block of iron hardly slows and pushes the player ahead.

- Only a body moving at the entity pushes it. An entity that walks into a resting body is not pushed back.
- An entity that cannot give is met as a wall: one standing on the ground is not pushed down into it, and one that was pushed and hardly moved, against a wall or a fence, is held that way for a tick.
- This happens on the server only, and only while `pushEntities` is on.

### EntityPushedByBodyEvent

`EntityPushedByBodyEvent` is fired on `NeoForge.EVENT_BUS`, on the server's level thread, once per entity per tick, just before the push is added to the entity's motion.

| Method | Meaning |
| --- | --- |
| `getBody()` | The body that pushed hardest this tick. It may have been destroyed since |
| `getApproachSpeed()` | How fast the body came at the entity, m/s; the fastest of the tick |
| `getImpulse()` | The momentum the entity takes, kg·m/s, before any listener changed it |
| `getVelocityChange()` / `setVelocityChange(Vec3)` | What is added to the entity's velocity, m/s. Minecraft's motion is a twentieth of it |
| `setCanceled(true)` | Leave the entity where it is |

MineBox3D does no damage on its own. A mod that wants a falling crate to hurt does it here:

```java
@SubscribeEvent
public static void onPushedByBody(EntityPushedByBodyEvent event) {
    if (event.getEntity() instanceof LivingEntity living && event.getApproachSpeed() > 10) {
        living.hurt(living.damageSources().generic(), event.getApproachSpeed() - 10);
    }
    if (event.getEntity() instanceof Player) {
        event.setVelocityChange(event.getVelocityChange().scale(0.5)); // players are pushed half as hard
    }
}
```

A cancelled push is remembered: the next tick the entity is a wall in that direction, instead of the body being handed back a velocity every tick for a push that never happens.

## Entities blocked by and standing on bodies

### Stopped, pushing, pushed out

An entity's own move, `Entity.move`, is stopped by the level's bodies as by blocks, one axis at a time as Minecraft moves. A box resting on a body or sliding along its side is not stopped by it.

- **Which bodies.** Bodies of the level's own physics, with shapes that accept the `ENTITY` category, that are not sensors and do not [ignore the entity](#one-ignored-entity-per-body). A private physics changes nothing of the level.
- **Pushing by mass.** A body that is dynamic and pushed by entities is pushed when the entity walks into it, as an inelastic collision along the move. A 5 kg crate goes along with a player at nearly its pace; two tonnes of iron stay put. Other bodies are walls.
- **Pinned is a wall.** A body held from the far side by terrain, a static body or a kinematic body is a wall: pushing would only squeeze it.
- **Weight.** Landing on a body pushes nothing, but an entity standing on a body it can push presses on it with its weight. A plank on a pivot tips under whoever stands on its end.
- **Pushed out.** A body the entity cannot push that moves into it, a kinematic door or a rising lift, pushes it out the shortest way.
- **Edges and flying.** A sneaking player stops at a body's edge, and a player standing on a body is not kicked for flying.

### Stepping up, per shape

The tops of bodies join Minecraft's step-up. An entity walking into a body whose top is within its step height, and flat enough to stand on (up to about 45°), steps onto it. Stepping over a body does not push it.

Each shape says whether it may be stepped onto, with `EntityCollisions.setStepUpOn(shape, value)`:

| `StepUpOn` | Meaning |
| --- | --- |
| `YES` | The default. It may be stepped onto, if its owner lets it |
| `NO` | Walking into it stops the entity, or pushes it if it can be pushed. An entity that lands on it still walks on it |
| `OWNER` | As its owner says |

```java
Shape top = deck.createShape(new ShapeDef(), Geometry.Box.of(2, 0.25f, 2));
EntityCollisions.setStepUpOn(top, StepUpOn.NO);

// a mod's answer for all its bodies; null for bodies that are not its own
EntityCollisions.registerStepUpOwner((body, mover) -> "mymod:ragdoll".equals(body.name()) ? Boolean.FALSE : null);
```

A shape that does not say `NO` still asks the owners, in the order they were registered, and steps up when none has a say. The setting is copied to clients with the shape, since a client moves its own player.

### Standing on bodies

An entity whose move ends on a body's top has that body as its **base**.

- Right after the steps, it is carried to where its spot on the body went, and turned as far as the body turned about the vertical. The carry collides with blocks and other bodies like any move, so a platform never carries it into a wall.
- A jump is carried for up to 20 ticks, so a jump on a moving deck comes down where it went up.
- Stepping off onto blocks, or staying in the air longer, it keeps the velocity of the spot it stood on, as when jumping off a moving cart. Landing on another body, it gets the difference.
- It loses its base when it is teleported more than a block, sits in a vehicle, or its body is destroyed or jumps more than eight blocks.
- Only the level's own physics carries entities.

`EntityBases.baseOf(entity)` is the body an entity stands on, or `null`. `EntityBases.baseVelocity(entity, out)` is how fast its spot on the base moves, in m/s. A mod that carries entities on their bases itself registers an `EntityBases.Carrier`; MineBox3D then only keeps track of the base.

::: warning Players go by their client
The server takes a client's word for where its player is, as Minecraft does. So on the server a player's move is not checked against bodies. Its client checks it against the bodies the client has: [synced](./sync.md) replicas and client-side bodies. Sync every body that players should bump into, step onto or stand on. A body that is not synced is still pushed by the player's proxy on the server, but the player walks through it.
:::

## EntityAuthority

`EntityAuthority` says whose word an entity's position is. Everything in this page that treats players differently asks it.

| Question | Default | When false |
| --- | --- | --- |
| `clientMoves(entity)` | A player, or what a player steers | The server sweeps it among bodies and keeps its base. Its proxy is driven to where it will be |
| `pushesBodies(entity)` | Yes | Bodies are walls and floors to it, and its weight presses on nothing. Bodies still push it |
| `pushesShowLate(entity)` | Same as `clientMoves` | A push given to it shows in its position on its next move |

A mod overrides these with a provider. Providers are asked in the order they were registered; the first that does not return `null` decides. Give the same answer on both sides.

```java
EntityAuthority.register(new EntityAuthority.Provider() {
    @Override
    public Boolean clientMoves(Entity entity) {
        return null; // Minecraft's rule
    }

    @Override
    public Boolean pushesBodies(Entity entity) {
        return entity.getTags().contains("mymod:ghost") ? Boolean.FALSE : null;
    }
});
```

A mod that moves players on the server and only lets their clients predict says `clientMoves` is `false` for them. Such a mod usually says `pushesBodies` is `false` too: a body pushed on the server would go where the client cannot foresee.

## Turning an entity's physics off

`EntityShapes.setPhysicsCollision(entity, false)` takes an entity out of the bodies' way entirely: its proxy goes at the next update, its moves pass through bodies, and it is no longer carried by a base. This is what a game does to a character when its ragdoll takes over. `setPhysicsCollision(entity, true)` turns it back on, and `hasPhysicsCollision(entity)` reads it.

::: warning This side only
The switch is set on one side and is not saved. Set it on the level's thread. For a player, set it on both the server and its client, since the client moves the player.
:::

## One ignored entity per body

`LevelBodies.setIgnoredEntity(body, entity)` makes one body and one entity never meet. The entity's proxy does not touch the body, the entity's moves pass through it, and it is never the entity's base. Every other entity meets the body as usual. Its replicas on clients ignore the entity too. Pass `null` to clear it.

```java
// a ragdoll and the zombie it belongs to: the zombie's box would push the ragdoll out of itself
for (Body part : ragdollParts) {
    LevelBodies.setIgnoredEntity(part, zombie);
}
```

A body ignores one entity at most. `LevelBodies.ignores(body, entity)` asks whether it ignores this one.

It works through Box3D's body tags: a proxy is tagged `EntityShapes.tagOf(entity)`, the entity's id with bit 62 set, and the body's ignored tag is set to it. If you tag your own bodies with `Body.setTag`, keep bit 62 clear.

## LevelBodies flags

What a body wants from the level is kept on the body itself. Read and set it on the thread that uses the world.

| Flag | Default | Effect |
| --- | --- | --- |
| `needsTerrain` / `setNeedsTerrain(body, Boolean)` | Dynamic bodies | Terrain is streamed in around it, and it is parked over unloaded chunks. See [Terrain](./terrain.md#on-demand-streaming) |
| `pushedByEntities` / `setPushedByEntities(body, Boolean)` | Dynamic bodies | Entities near it get proxies, and entities walking into it push it. Off, it is a wall to them |
| `synced` / `setSynced(body, boolean)` | Off | Copied to the clients that see it. See [Sync](./sync.md) |
| `setIgnoredEntity(body, Entity)` | None | It never meets that entity |

For the two `Boolean` flags, `null` goes back to the default, which follows the body's type. A kinematic body is not pushed by entities by default. A kinematic platform still pushes out entities it moves into, and carries the ones standing on it.

## The force cap

A kinematic proxy is immovable. Driven into a body that cannot get away, such as a crate against a wall or a crate tipped under a landing player, it squeezes it, and Box3D lets the body out at tens of metres a second.

So the tick a proxy is about to sweep near a dynamic body, it becomes **force-capped**. It turns dynamic, with its entity's mass, and is pulled after its entity by a motor joint of at most `strength × mass`, kept upright. A body that cannot give then stops it. It turns kinematic again a few ticks after it last touched a body, once it has caught up with its entity. If it lags a quarter block behind and nothing it pushes is there, it is put back on its entity at once.

| Physics | `strength` |
| --- | --- |
| The level's own | `LevelPhysics.ENTITY_STRENGTH`, 300 N/kg: about 21 kN for a player, which keeps up within centimetres and gives way to a crate held against a wall |
| Private | `0`: always kinematic |

```java
physics.entities().settings().strength(500); // stronger entities; 0 turns the cap off
```

An entity whose moves push no body (`EntityAuthority.pushesBodies` is `false`) is never force-capped. Its proxy is put where it is every tick.

## For mods that move their own entities

A mod with its own movement can meet bodies the way Minecraft's moves do. These `EntityCollisions` methods use the same filter, skip sensors and ignored bodies, and return nothing off the level's thread:

| Method | Use |
| --- | --- |
| `shapesNear(level, region, mover, out)` | The shapes that stop entities in an area |
| `sweep(level, geometry, x, y, z, rotation, tx, ty, tz, mover, out)` | Box3D's cast of a box or hull, stopping a few millimetres short |
| `sweepBox(...)` | An exact sweep of a turned box that stops where it touches |
| `anyBodyIn(level, box, mover)` | Whether a body touches or overlaps a box |

## Related

- [Sync](./sync.md): how players stand on synced bodies, and what the server checks.
- [Terrain](./terrain.md): the other half of what bodies collide with.
- [Joints](../physics/joints.md): the motor and motion-lock joints the force cap uses.
