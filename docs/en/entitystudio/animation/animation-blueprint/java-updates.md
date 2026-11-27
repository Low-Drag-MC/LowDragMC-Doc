# Java Updates

A **Java Update** is code written in Java that runs before the Event Graph on every update and writes the blueprint's variables: what a graph cannot see for itself, or would take a page of nodes to work out. ES comes with one, **Vanilla Player**, which reads how Minecraft moves a player or a mob. It is what makes a blueprint animate on a prefab worn as **Skin**.

```mermaid
flowchart LR
    MC["Minecraft entity"] --> VP["Vanilla Player"]
    VP --> V["Variables"]
    V --> EG["Event Graph"]
    EG --> AG["Anim Graph"]
```

## Picking One

**Basic Settings** → **Java Updates** → **+**, then pick from the list (type to search). Pick several and drag them to reorder.

<figure>
<img src="/assets/entitystudio/animation/abp-basic-settings.webp" alt="Basic Settings with Vanilla Player picked under Java Updates">
<figcaption><b>Java Updates</b>, with <b>Vanilla Player</b> picked.</figcaption>
</figure>

| What happens | |
| --- | --- |
| Its variables are added | Every variable it writes that the blueprint does not have yet is declared at once, with its default. A variable the blueprint already has, with the same name and type, is taken over |
| They are locked | While it is picked, they cannot be renamed, retyped or deleted; their row shows a link icon, and the Inspector a **Written By** row. Their defaults can still change |
| It runs | Every update, before the Event Graph, in list order. A later one wins over an earlier one; the Event Graph runs last and may read, change or ignore what they wrote |
| Removing it | Unlocks its variables. They stay as ordinary variables, since the graphs may read them |

| Where | Runs |
| --- | --- |
| The game, each player's own copy of each entity it draws | Yes |
| The server | No: the server works out no pose |
| The editor's preview | No: there is no entity to read. The preview plays on the variables' defaults and **Preview Values** |

A Java Update is part of the blueprint's Event Graph run: on a worker thread with it, unless it is not ready for one, which keeps the whole graph on the main thread, with no line in the log. **Vanilla Player** is not ready for one, so every blueprint that picks it runs its Java Updates and Event Graph on the main thread. See [Worker Threads](./index.md#worker-threads).

### Problems

The **Problems** row under **Java Updates** lists, one after another:

| Message | Means | Fix |
| --- | --- | --- |
| `Speed is written by both Vanilla Player and My Update (the later one, My Update, wins)` | Two picked updates write the same variable | Reorder them, or remove one |
| `Vanilla Player writes Speed as Float and cannot write it as it is declared: change its type` | The blueprint has the variable, with another type | Change the variable's **Type** to the one named |
| `my_mod:my_update (not installed)` | The blueprint names an update no installed mod provides | Install the mod, or remove the row |

A variable of the wrong type is not locked, so its type can be changed.

## Vanilla Player

**Vanilla Player** reads what Minecraft says a living entity is doing (a player's or a mob's): how it moves, what is in its hands, where it looks. It moves nothing; Minecraft does that. It only reads what Minecraft sends every player, so each player sees an entity animated the same way its owner does.

The built-in player's blueprint is driven by it, see [The Built-in Player](../../prefabs/built-in-player.md).

### Using It on a Prefab Worn as Skin

A prefab worn as **Skin** is moved by Minecraft, so **Get Owning Movement** finds nothing. Give its blueprint **Vanilla Player** instead:

1. Open `my_anim`. In **Basic Settings** → **Java Updates**, **+**, pick **Vanilla Player**.
2. `Speed` already exists as a `float`: Vanilla Player takes it over. The other variables it writes are added.
3. Save. Once the blueprint is on the prefab, `locomotion`, blended by `Speed`, walks, trots and sprints with you.

Putting the blueprint on the prefab, with a video of the whole thing, is on [The Component](./component.md#putting-a-blueprint-on-a-prefab).

You only need to use the variables you want: a blueprint that reads `Speed` and `Direction` animates walking; add a state machine on `Base` for jumping, swimming and the rest.

::: tip Any vanilla mob
Vanilla Player works on any living entity, not only players. A prefab worn as Skin by a zombie animates by the zombie's own movement. Only a player's body turning (`BodyTurn`) and stepping round on the spot (`TurnAngle`) are left at 0 on a mob.
:::

### Every Variable It Writes

Numbers in degrees are turns for a **Modify Bone**, added on, in the body's own space. `Vector3` angles are (X, Y, Z).

| Variable | Type | Default | Means |
| --- | --- | --- | --- |
| `Base` | `int` | 0 | What the legs are doing, see [Base](#base) |
| `Speed` | `float` | 0 | Speed over the ground, blocks per second: how far it moved over the last tick |
| `Direction` | `float` | 0 | Degrees from where the body faces to where it moves: 0 ahead, +90 right, −90 left, ±180 back. Kept while standing |
| `Rate` | `float` | 1 | How fast the legs' clip should play, see [Rate](#rate) |
| `RightAction` | `int` | 0 | What the right arm does, see [Arm Actions](#arm-actions) |
| `RightWeight` | `float` | 0 | How much of `RightAction` to show, 0 to 1 |
| `LeftAction` | `int` | 0 | What the left arm does |
| `LeftWeight` | `float` | 0 | How much of `LeftAction` to show |
| `UpperAction` | `int` | 0 | What both arms and the chest do together, see [Upper Body Actions](#upper-body-actions) |
| `UpperWeight` | `float` | 0 | How much of `UpperAction` to show, 0 to 1 |
| `AimPitch` | `float` | 0 | Where the view points up or down, degrees, down positive, between −60 and 60: a bow's aim |
| `ActionRate` | `float` | 1 | Play rate for an upper-body clip that follows the item: a crossbow's charge (between 0.5 and 4). 1 otherwise |
| `HeadPitch` | `Vector3` | 0 | The head tipped by the view's pitch: (−pitch, 0, 0), pitch between −90 and 90 |
| `HeadYaw` | `Vector3` | 0 | The head turned from the body: (0, −yaw, 0), yaw between −75 and 75. Apply after `HeadPitch` |
| `HeadWeight` | `float` | 1 | 1 where the head follows the view; eases to 0 lying down (swimming, crawling, gliding, riptide, sleeping, dying) |
| `BodyTilt` | `Vector3` | 0 | The whole body tipped with the view while swimming, in a riptide and on an elytra, and banked in elytra turns |
| `BodyTurn` | `Vector3` | 0 | From Minecraft's body facing to the one drawn, about the vertical: a sideways step that does not flip back and forth, steps round on the spot. Apply to the root after everything else. Players only |
| `TurnAngle` | `float` | 0 | How far the step round on the spot being played turns, degrees, right positive; 0 when not stepping |
| `RightArmAim` | `Vector3` | 0 | The right upper arm as Minecraft poses it for a raised shield, a drawn trident, a horn, with the view and crouch included |
| `RightArmAimWeight` | `float` | 0 | 1 while the right arm does one of those, eased in and out |
| `LeftArmAim` | `Vector3` | 0 | The same for the left arm |
| `LeftArmAimWeight` | `float` | 0 | The same for the left arm |
| `CapeTurn` | `Vector3` | 0 | The cape's angle against the chest, as Minecraft swings it |
| `CapeOffset` | `Vector3` | 0 | The cape moved back off a chestplate, in blocks; 0 without one |
| `LeftWingTurn` | `Vector3` | 0 | The left elytra wing's angle |
| `RightWingTurn` | `Vector3` | 0 | The right elytra wing's angle |

Arms and the upper body fade in and out over about an eighth of a second; a swing, a cast and a reel start at full weight at once.

#### Base

`Base` is an index, in the order of the pins of a **Blend Poses by Int**: give it 23 pose pins and wire a clip to each.

| `Base` | State | When |
| --- | --- | --- |
| 0 | Stand | On the ground, still for a tenth of a second |
| 1 | Locomotion | On the ground, moving (0.25 blocks a second or more) |
| 2 | Sneak stand | Crouching, still |
| 3 | Sneak | Crouching, moving |
| 4 | Jump start | The first 0.35 s after a jump |
| 5 | Jump air | In the air: after a jump start, or 0.15 s after walking off a ledge |
| 6 | Jump land | 0.22 s after landing from a fall longer than 0.4 s, moving slower than 3 blocks a second, not crouching |
| 7 | Swim idle | In water, off the ground, not swimming |
| 8 | Swim | Swimming |
| 9 | Crawl | In the swimming pose out of water: crawling under a slab |
| 10 | Climb up | On a ladder or vine, going up |
| 11 | Climb down | Going down |
| 12 | Climb idle | Holding still |
| 13 | Fly | Creative or spectator flight |
| 14 | Glide | On an elytra |
| 15 | Riptide | Spinning with a riptide trident |
| 16 | Ride | Sitting on something |
| 17 | Row | Rowing a boat |
| 18 | Sleep | In a bed |
| 19 | Death | Dying (half of all entities) |
| 20 | Death forward | Dying (the other half) |
| 21 | Turn | Standing, stepping round after the view |
| 22 | Sneak turn | Crouching, stepping round after the view |

The first that fits, top of this list first: death, sleep, riding, riptide, glide, fly, swim or crawl, swim idle, climb, jump, land, then sneak or stand and locomotion.

Turn and Sneak turn only happen for players, and only if the blueprint plays clips that carry the curves `TurnYaw`, `TurnPhase` and `TurnYawWeight` (the built-in player's turn clips do). Without them the body turns as Minecraft turns it.

#### Rate

| `Base` | `Rate` |
| --- | --- |
| Stand, Locomotion | Below 1.6 blocks a second, speed ÷ 1.6 (slows the stride as the body stops). Above, speed ÷ 5.612, between 1 and 2 |
| Sneak stand, Sneak | Speed ÷ 1.295, at most 2.5 |
| Crawl | 1 when nearly still, else faster with speed |
| Swim | Speed ÷ 3, between 0.6 and 1.8 |
| Climb up / Climb down | Climbing speed ÷ 2.35 / ÷ 3, between 0.5 and 1.6 |
| Everything else | 1 |

Wire it into the play rate of the clip or blend space for that state, so feet keep to the ground.

#### Arm Actions

For `RightAction` and `LeftAction`, each in the order of a **Blend Poses by Int**'s pins:

| Value | Action | Weight |
| --- | --- | --- |
| 0 | Hold | 0.5 with something in that hand, 0 with nothing |
| 1 | Swing | 1, at once |
| 2 | Eat | 1 |
| 3 | Drink | 1 |
| 4 | Block (a shield) | 1 |
| 5 | Spyglass | 1 |
| 6 | Horn | 1 |
| 7 | Brush | 1 |
| 8 | Spear (a trident drawn) | 1 |
| 9 | Fishing (a line out) | 1 |
| 10 | Cast (a rod) | 1, at once |
| 11 | Reel | 1, at once |

While `UpperAction` has something to do, both arms' weights go to 0: the upper body action owns the arms.

#### Upper Body Actions

| Value | Action |
| --- | --- |
| 0 | Bow aim, right hand |
| 1 | Bow shoot, right hand (0.45 s after letting go) |
| 2 | Crossbow charge, right hand |
| 3 | Crossbow hold, right hand |
| 4 | Throw, right hand (0.6 s after letting a trident go) |
| 5 | Bow aim, left hand |
| 6 | Bow shoot, left hand |
| 7 | Crossbow charge, left hand |
| 8 | Crossbow hold, left hand |
| 9 | Throw, left hand |
| 10 | Hurt (0.35 s after taking damage, when not swinging or using an item) |

`UpperWeight` is 1 while one of these is going on, and eases to 0 after.

::: warning Read from the last tick
`Speed` and `Direction` come from how far the entity moved over the last game tick: Minecraft does not send a player's velocity. A teleport reads as one very fast step.
:::

## Your Own

A mod can register Java Updates of its own; they then appear in the **Java Updates** list of every blueprint, beside **Vanilla Player**, under the name the mod gives them. A Java Update is an `EventGraphRunner` registered under an id with the variables it writes:

```java
public final class LeanUpdate implements EventGraphRunner {
    public static final ResourceLocation ID = ResourceLocation.fromNamespaceAndPath("mymod", "lean");
    public static final List<BlueprintJavaUpdates.Variable> VARIABLES =
            List.of(new BlueprintJavaUpdates.Variable("Lean", VarType.FLOAT));

    @Override
    public void run(AnimGraphInstance instance, float deltaSeconds) {
        int slot = BlueprintJavaUpdates.slot(instance, "Lean", VarType.FLOAT);
        if (slot >= 0) { // -1: this blueprint does not declare Lean as a float
            instance.setParamRaw(slot, 0f /* what only Java can work out */);
        }
    }
}

// from common setup, so both sides have it
BlueprintJavaUpdates.register(LeanUpdate.ID, LeanUpdate::new, LeanUpdate.VARIABLES);
```

| Part | Is |
| --- | --- |
| `BlueprintJavaUpdates.register(ResourceLocation, Supplier<EventGraphRunner>, List<BlueprintJavaUpdates.Variable>)` | Registers it. The supplier makes a fresh runner for each animated body, so a runner may keep that body's memory (timers, smoothed values). Registering an id twice keeps the first |
| `new BlueprintJavaUpdates.Variable(name, VarType[, default])` | A variable it writes: what a blueprint picking it declares and locks. `VarType.FLOAT`, `INT`, `BOOL`, `VECTOR`; the default, 0 if not given, is what the editor's preview plays on |
| `EventGraphRunner.run(AnimGraphInstance, float)` | Called every update, before the Event Graph. The number is the time owed since it last ran, not the frame time: under **Update Rate Optimization** skipped frames add up into it |
| `BlueprintJavaUpdates.slot(instance, name, type)`, then `instance.setParamRaw(slot, value)` | Where a variable is written. `slot` is -1 when the blueprint lacks the variable or declares it with another width: check before writing |
| `readyForWorker()` | Default false: the update keeps the whole Event Graph on the main thread, with no log line. Return true only when `run` is safe beside the game, see [Worker Threads](./index.md#worker-threads) |
| `initialize`, `beginPlay`, `tick`, `postEvaluate`, `onNotify`… | Optional: the blueprint's life, heard as the Event Graph hears it |
| The name in the list | The lang key `es.abp.java_update.<namespace>.<path>` (`es.abp.java_update.mymod.lean`); the same key with `.tips` is its tooltip |

A callback that throws is logged once and switches the update off for that body; the rest of the chain and the Event Graph run on. The Java API chapter covers writing mods against ES in full. <!-- link: Java API chapter, the page on blueprint Java updates, when it exists -->

## Next

- [The Animation Blueprint Component](./component.md): putting the blueprint on a prefab.
