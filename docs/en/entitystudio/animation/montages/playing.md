# Playing a Montage

A montage plays when something tells a body's **Animation Blueprint** component to play it: a Script, an ability, the blueprint's own Event Graph, or Java code. This page covers every node and function that starts, steers or asks about a montage, and the Java API they are built on.

## Ways to Play

| From | Use | Calls back |
| --- | --- | --- |
| A Script, or the Animation Blueprint's Event Graph | [Play Montage](#play-montage) | Yes: blended in, blend out, completed, interrupted, notifies |
| An ability | [Play Montage And Wait](#play-montage-and-wait) | Yes, and ties the montage to the ability |
| An ability, one clip without a montage asset | [Play Anim And Wait](./additive-and-dynamic.md#play-anim-and-wait) | Yes, without notifies |
| Anywhere a script runs, a notify's Script included | [Montage Play](#component-functions) on the Animation Blueprint component | No: returns the length |
| Java | [`MontagePlayer.play`](#java-api) | Through a `MontageListener` |

All of them play on an **Animation Blueprint** component, and every montage is named by its place in Resources (its reference), not by its **Name**.

| A node's **Object** / **Target** | Plays on |
| --- | --- |
| An object | Its own Animation Blueprint component, else the first one below it |
| A component | That component |
| Unwired, in a Script | The script's own object, the same way |
| Unwired, in an Animation Blueprint's Event Graph | That blueprint's own component |

::: info Which side plays it
Played on the server, a montage reaches every player who sees the body. Played only on a player's game, it stays on that game. The player steering a body can play it ahead of the server, and the two plays are matched up as one. See [Multiplayer](./multiplayer.md).
:::

## Play Montage

<figure style="max-width: 720px">
<img src="/assets/entitystudio/animation/play-montage-node.webp" alt="A Play Montage node with Montage To Play set to swing; On Completed and On Interrupted each run a Print, and On Notify Begin runs a Print fed by Notify Name">
<figcaption><b>Play Montage</b> in a Script. Each <b>On …</b> output runs later, when that happens to the play.</figcaption>
</figure>

**Play Montage** (node menu → **Montage**) starts the montage and goes on at once; its **On …** outputs fire later, as the play goes.

| Input | Default | What it does |
| --- | --- | --- |
| **Object** | This script's object | Whose Animation Blueprint plays it: the object's own, else the first one below it |
| **Montage To Play** | | The montage. Empty plays nothing and says so in the log once |
| **Play Rate** | 1 | How fast. Negative plays it backwards (start it at its end, see **Starting Position**) |
| **Starting Position** | 0 | Where to start, in seconds |
| **Starting Section** | Empty | The section to start at. When it names a section, it wins over Starting Position; a name that is no section is logged and ignored |
| **Should Stop All Montages** | On | Stop whatever else plays in the montage's [group](./slots-and-groups.md#groups) first |
| **Prediction Key** | 0 | Leave 0. On the player's game that steers the body a key is made; to have the server's play be the same play, send the **Key** output up with a Server RPC and feed it in here on the server. See [Multiplayer](./multiplayer.md#playing-ahead-of-the-server) |
| **Root Motion Mix Mode** | **Override All** | How this play's root motion combines with the movement, see [Mix Modes](./root-motion.md#mix-modes) |
| **Turn During Root Motion** | **Character Movement's Setting** | Whether the movement may still turn the body while this play carries it. **Character Movement's Setting**: the Character Movement's **Allow Turn During Root Motion** decides. **Locked**: the clip owns the facing. **Allowed**: both turns add up |

| Output | Fires | Hands over |
| --- | --- | --- |
| (exec) | At once, after the play started | |
| **Async Task** | | The task itself, with **Instance ID** (this play, what the montage events name it by; -1 when nothing played), **Length** (the montage's length in seconds) and **Key** (the prediction key it was made under) |
| **On Blended In** | The blend in finished: the montage is fully on | |
| **On Blend Out** | It began blending out at its end, not interrupted | |
| **On Completed** | It played to its end and finished blending out | |
| **On Interrupted** | Something cut it short, or it could not play at all | |
| **On Notify Begin** | A **Montage Notify** of this play fired, or a **Montage Notify Window** opened | **Notify Name** |
| **On Notify End** | A **Montage Notify Window** of this play closed | **Notify Name** |

```mermaid
flowchart LR
    P["Play"] --> I["On Blended In"]
    I --> B["On Blend Out"]
    B --> C["On Completed"]
    P -.-> X["On Interrupted"]
```

An interrupted play says **On Interrupted** once and never **On Completed**. **On Notify Begin** and **On Notify End** hear only this play's notifies, not another montage's of the same name. The node keeps listening until its play has ended.

::: warning It plays nothing, and says On Interrupted at once, when
There is no Animation Blueprint at or below **Object**; **Montage To Play** is empty or names no montage; or the montage has no segments. The first three say so in the log once; a montage with no segments plays nothing without a log line. Each run of the node starts another play: reached again while the first still plays, with **Should Stop All Montages** on, the first one is interrupted.
:::

## Play Montage And Wait

The ability system's version, an ability task. It plays the montage as the ability's own, so the ability's montage functions act on it, and an ability that ends stops it.

| Input | Default | What it does |
| --- | --- | --- |
| **Task Instance Name** | Empty | A name to end or cancel the task by |
| **Montage To Play** | | The montage |
| **Play Rate** | 1 | How fast |
| **Start Section** | Empty | The section to start at |
| **Stop When Ability Ends** | On | Stop the montage if the ability ends first, while it is still the ability's |
| **Start Time Seconds** | 0 | Where to start, when no section is named |
| **Allow Interrupt After Blend Out** | Off | Still say **On Interrupted** for an interruption after the blend out began |
| **Object** | The ability's body | As on Play Montage |
| **Stop All Montages** | On | As **Should Stop All Montages** |
| **Prediction Key** | 0 | Leave 0: the ability's own key is used, so its two copies (player and server) file the play under the same one |
| **Root Motion Mix Mode**, **Turn During Root Motion** | **Override All**, **Character Movement's Setting** | As on Play Montage |

Its outputs are Play Montage's (**Async Task**, **On Completed**, **On Blended In**, **On Blend Out**, **On Interrupted**, **On Notify Begin**, **On Notify End**, **Notify Name**) plus **On Cancelled**.

| Compared with Play Montage | |
| --- | --- |
| Could not play | Says **On Cancelled**, not On Interrupted |
| Interrupted | Says **On Interrupted** and the task ends at once: nothing more is heard from it |
| The ability is cancelled while the montage is its own | The montage is stopped over its own blend out, and **On Interrupted** |
| The task is cancelled by its name | **On Cancelled**; the montage plays on |
| Blending out at its end | The ability stops being "the one animating": its **Montage Jump To Section** no longer reaches the montage |
| A player's prediction refused by the server | The montage is taken back over 0.25 s |

The ability's own montage functions act on the montage it is playing, only while that montage is still the body's current one:

| Ability function | Does |
| --- | --- |
| **Get Current Montage** | The montage the ability's last Play Montage And Wait played; empty once the body lets the ability go |
| **Montage Jump To Section** | Jumps it to a section; from a player's game, also asks the server. An ability running on both sides jumps on both, and the server jumps again when the player's request arrives: what opens at the section's start opens twice there |
| **Montage Set Next Section Name** | Relinks a section; from a player's game, also asks the server. A next name the montage has not got unlinks |
| **Montage Stop** | Stops it (**Override Blend Out Time**, -1: its own). Not asked of the other side |

What this task does inside an ability is on [Ability Tasks](../../gameplay/abilities/tasks.md#montages); abilities themselves are on [Abilities](../../gameplay/abilities/index.md).

## Component Functions

The **Animation Blueprint** component has the montage calls a script uses to steer what plays (node menu → **Montage**). Each has a **Target**: the component, or an object meaning the first Animation Blueprint at or below it; unwired, the script's own object.

A **Montage** pin left empty means every montage, or the one playing. One naming a montage that cannot be found does nothing (and says so in the log once): a renamed montage must not turn a **Montage Stop** into "stop everything".

| Function | Inputs | Returns | Does |
| --- | --- | --- | --- |
| **Montage Play** | **Montage To Play**; **Play Rate** (1); **Return Value Type** (**Montage Length** or **Duration**); **Start Time** (0); **Stop All Montages** (on) | Number | Plays the montage, with no callbacks: what a notify's script uses, where a task cannot be held. Returns its length, or with **Duration** the length over the rate. 0 when nothing played |
| **Montage Stop** | **Blend Out Time** (-1: the montage's own); **Montage** | | Blends the montage out, or every playing one when empty. Counts as interrupted |
| **Montage Jump To Section** | **Section Name**; **Montage** | | Jumps to the section's start, or its end when playing backwards |
| **Montage Set Next Section** | **Section Name To Change**; **Next Section**; **Montage** | | Changes which section plays after another, for this play. Empty Next Section unlinks; a name that is no section is refused and the link kept |
| **Montage Is Playing** | **Montage** | Yes / no | Playing and not blending out. Empty: whether any is |
| **Montage Is Active** | **Montage** | Yes / no | On and not blending out, paused or not |
| **Montage Set Play Rate** | **Montage**; **New Play Rate** (1) | | Changes the speed of a montage already playing; empty, of every active one. Below 0 plays backwards |
| **Montage Get Play Rate** | **Montage** | Number | Its speed; 0 when it is not playing (and when it is frozen at 0: Montage Is Playing tells the two apart) |
| **Montage Get Position** | **Montage** | Number | Where it is, in seconds; 0 when it is not playing |
| **Montage Set Position** | **Montage**; **New Position** | | Moves a playing montage to a point, in seconds. The notifies jumped over do not fire |
| **Montage Get Current Section** | **Montage** | Text | The section it is in; empty when it is not playing |
| **Is Any Montage Playing** | | Yes / no | Whether any montage is on at all, paused or blending out included |
| **Is Montage Window Open** | **Window** | Yes / no | Whether a **Montage Notify Window** (or an attack window) of that name is open on any montage of the body right now. Closed by the montage on every way out of the window: its end, a jump, a stop |

::: warning A montage blending out is not playing
Every function that names a montage (or leaves **Montage** empty) looks only at montages that have not begun blending out. Once the automatic blend out starts, **Montage Jump To Section**, **Montage Set Next Section**, **Montage Set Play Rate**, **Montage Set Position** and **Montage Stop** do nothing to it, and the getters answer 0 or empty. See [Sections](./sections.md#changing-links-while-it-plays).
:::

### Playing, Active, Any

| The montage is | **Montage Is Playing** | **Montage Is Active** | **Is Any Montage Playing** | **Montage Get Position** |
| --- | --- | --- | --- | --- |
| Blending in, or fully on | Yes | Yes | Yes | Its position |
| At play rate 0 | Yes | Yes | Yes | Its position |
| Parked on its last frame (**Auto Blend Out** off) | No | Yes | Yes | Its position |
| Paused from Java | No | Yes | Yes | Its position |
| Blending out | No | No | Yes | 0 |
| Gone | No | No | No | 0 |

### From a Notify's Script

A **Script** notify on a montage runs on the server and on each player's game that plays the montage. **Montage Play** called from it plays on every one of them, separately. To play a follow-up once, for everyone, put **Switch Has Authority** in front of it so only the server plays it, and let the server's play reach the players. Which notifies fire on which side: [Where Montage Notifies Fire](./notifies-and-curves.md#where-montage-notifies-fire).

<figure>
<img src="/assets/entitystudio/animation/montage-component-functions.webp" alt="A Script graph: an Input Action entry for es_attack, Started into a Branch on Montage Is Playing (Montage combo); False runs Play Montage combo; True goes into a second Branch on Is Montage Window Open (Window Window1), whose True runs Montage Set Next Section with Hit1, Hit2 and Montage combo">
<figcaption>The combo's attack key in a Script: not playing, <b>Play Montage</b> <code>combo</code>; playing with <code>Window1</code> open, <b>Montage Set Next Section</b> <code>Hit1</code> → <code>Hit2</code>.</figcaption>
</figure>

## Java API

Java is a first-class way to play montages: every node above is a thin layer over the same calls. The montages of a body live on its Animation Blueprint component, in a `MontagePlayer`.

```java
AnimationBlueprintComponent abp = object.getComponentInChildren(AnimationBlueprintComponent.class);
MontagePlayer montages = abp.montages();
String ref = swingRef; // the montage's reference, as a Play Montage pin holds it
Montage swing = object.tree().assets().get(ESAssetKinds.MONTAGE, ref);

int id = montages.play(swing, ref, 1f, 0f, true); // -1: nothing to play
montages.addListener(new MontageListener() {
    @Override
    public void onMontageEnded(Montage montage, String assetRef, int instanceId, boolean interrupted) {
        if (instanceId == id) {
            montages.removeListener(this);
            // completed when !interrupted
        }
    }
});
```

### MontagePlayer

| Method | Does |
| --- | --- |
| `int play(Montage, String ref, float rate, float startAt, boolean stopAllInGroup)` | Plays it, stopping its group first if asked. Returns the play's id, -1 for a montage with nothing to play. Start at a section by passing that section's start time |
| `int play(…, int predictionKey)` | The same, under a prediction key (0 for none) |
| `int play(…, int predictionKey, RootMotionMix mix)` | The same, with a root motion mix mode and turn rule: `new RootMotionMix(MoveMixMode.OVERRIDE_ALL, RootMotionTurn.LOCKED)` |
| `int play(Montage, float rate, float startAt, boolean stopAllInGroup)` | Without a reference: it plays, but cannot be sent to other players and its root motion cannot be carried by a movement component |
| `static int nextPredictionKey()` | A new prediction key, from the same counter abilities use |
| `void stop(float blendOutTime, Montage m)` | **Montage Stop**: the montage's active play, or every active one for `null`. Below 0: its own Blend Out |
| `boolean stopInstance(int id, float blendOutTime)` | Stops one play by its id |
| `void setPaused(boolean paused, Montage m)` | Pauses or resumes. No node does this; a pause is not sent to other players, only the position it is held at |
| `boolean jumpToSection(String section, Montage m)` | **Montage Jump To Section** |
| `boolean setNextSection(String from, String to, Montage m)` | **Montage Set Next Section**; `""` unlinks |
| `boolean setPlayRate(float rate, Montage m)`, `float playRate(Montage m)` | **Montage Set / Get Play Rate**. `null` sets every active montage's |
| `boolean setPosition(float seconds, Montage m)`, `float position(Montage m)` | **Montage Set / Get Position** |
| `boolean isPlaying(Montage m)`, `boolean isActive(Montage m)` | **Montage Is Playing**, **Montage Is Active**. `null`: any |
| `boolean hasInstanceOf(Montage m)` | Whether a play of it exists at all, blending out included. `null`: **Is Any Montage Playing** |
| `String currentSection(Montage m)` | **Montage Get Current Section** |
| `boolean isWindowOpen(String name)` | **Is Montage Window Open** |
| `MontageInstance activeInstance(Montage m)`, `MontageInstance instance(int id)`, `List<MontageInstance> instances()` | The plays themselves. `instances()` is live: do not change it |
| `void addListener(MontageListener)`, `void removeListener(MontageListener)` | Hear every play's events, see [Montage Events](./events.md#in-java) |
| `void terminateAll()` | Ends every play at once, with no blend |

`Montage m` may be `null` wherever the matching node's **Montage** pin may be empty. The component advances the player itself; do not call `advance`, `snapshotForEvaluation` or `consumeRootMotion` from outside. Call the player from the game's main thread.

### MontageInstance

One play, as `play` / `instance(id)` / a listener hands it over.

| Method | Answers |
| --- | --- |
| `montage()`, `assetRef()`, `instanceId()` | Which montage, by what reference, which play |
| `position()`, `playRate()`, `weight()` | Where it is, how fast, its blend weight now |
| `currentSection()`, `currentSectionIndex()`, `nextSectionIndex(int)` | Its section, and where a section leads in this play |
| `isPlaying()`, `isActive()`, `isStopped()`, `isValid()`, `isInterrupted()` | Advancing; not blending out; blending out; not yet ended; cut short |
| `hasRootMotion()`, `rootMotionMix()`, `predictionKey()` | Whether it moves the body, how, and under which key it was played |
| `stopAt(float seconds, Runnable handler)` | A branching point of this play only: at that position, playing forwards, the playhead stops and `handler` runs inside the step, as a branching-point notify would. One at a time; `clearStopPoint()` takes it back |

### Montages Made in Java

A montage can be built in code and registered under an id; it is then named by that id wherever a montage file's reference would go (a **Montage To Play** pin, a filter, a replicated play) and opens **Read-only** in the editor.

```java
Montage dodge = new Montage(
        "dodge", Montage.DEFAULT_GROUP,
        List.of(new MontageSlotTrack(MontageSlotTrack.DEFAULT_SLOT,
                List.of(new MontageSegment(rollClipRef, 0f, rollClipLength)))),
        Montage.defaultSections(),
        new MontageBlend(0.1f), new MontageBlend(0.2f),
        Montage.BLEND_OUT_TRIGGER_DEFAULT, true,
        "", 0, new NotifyEvent[0]);
Montages.register(ResourceLocation.fromNamespaceAndPath("mymod", "dodge"), dodge); // played as "mymod:dodge"
```

| Type | Is |
| --- | --- |
| `Montage(name, group, slotTracks, sections, blendIn, blendOut, blendOutTriggerTime, autoBlendOut, syncGroup, syncSlotIndex, notifies)` | The asset. Further constructors add notify tracks, curves and tags. Immutable: share it, never change it |
| `MontageSlotTrack(slot, segments)` | One slot's row |
| `MontageSegment(clipRef, startPos, animStart, animEnd, playRate, loopCount)`, `MontageSegment(clipRef, startPos, clipLength)` | One clip on it; the short form is the whole clip once |
| `MontageSection(name, time, next)` | A section; `MontageSection.NONE` (`""`) leads nowhere |
| `MontageBlend(time)`, `MontageBlend(time, AlphaBlendOption, blendProfile)` | A blend in or out |
| `Montages.register(id, montage)`, `Montages.get(id)`, `Montages.unregister(id)` | The registry. Registering an id twice keeps the first |
| `DynamicMontage(clipRef, slot, blendIn, blendOut, playCount).ref()` | A clip played as a montage, see [Dynamic Montages](./additive-and-dynamic.md#dynamic-montages) |

The Java API chapter covers writing mods against ES in full. <!-- link: Java API chapter, when it exists -->

## Pitfalls

| Symptom | Cause |
| --- | --- |
| **On Interrupted** at once, nothing plays | See the warning under [Play Montage](#play-montage); the log says which |
| It plays (events fire) but nothing shows | No Slot node of that name in the graph, see [When a Montage Does Not Show](./slots-and-groups.md#when-a-montage-does-not-show) |
| **Montage Stop** on one montage stops another | One of them was played from Java without a reference, and the two share a **Name**: the Name is then all that tells them apart, see [Basic Settings](./editor.md#basic-settings) |
| A second press restarts the attack instead of continuing it | Each run of Play Montage is a new play. Check **Montage Is Playing** first, and steer the running one with sections |
| Played from Java, no root motion and other players do not see it | Played without a reference |
