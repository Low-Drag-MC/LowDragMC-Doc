# The Ability Graph

The left half of the ability editor is the ability's graph: what it does once it starts. It is a script graph with entries and functions of its own (commit, end, apply an effect to the targets) and the task nodes that wait. This page covers what the graph holds, its entries, the ability's own functions, the Ability System nodes any script can use, which side runs what, and everything that ends an ability. The tasks have [their own page](./tasks.md).

## What Is in the Graph

| | |
| --- | --- |
| Nodes | Every script node, plus the ability's own. The entries only a **Script** component runs (**On Begin Play**, **On Tick**, **Input Action**, notifies…) are left out: in an ability they would never fire |
| Variables | Belong to the run. **Instanced Per Execution**: fresh for every start. **Instanced Per Actor**: kept from one start to the next. Never sent anywhere: the player's run and the server's run each have their own |
| The body | **Get Host Entity** and an unwired **Object** or **Target** pin mean the body whose **Ability System** runs the ability |

<figure><img src="/assets/entitystudio/gameplay/ability-node-menu.webp" alt="Add Node opened on my_attack's graph (right-click on empty canvas, Add Node), Nodes unfolded to its folders, nine folders highlighted: Ability, Effects, Tags, Gameplay Cues, Abilities, Target Data, Ability Async, Ability Tasks and Targeting"><figcaption><b>Add Node</b> on <code>my_attack</code>'s graph, <b>Nodes</b> unfolded: nine of the folders in the table below are highlighted among the rest. The <b>Attributes</b> folder came later and is not in the picture.</figcaption></figure>

| Node menu folder | Holds | More in |
| --- | --- | --- |
| **Ability** | The entries below, and the ability's own functions | This page |
| **Ability Tasks** | Nodes that wait: montages, delays, events, input | [Ability Tasks](./tasks.md) |
| **Ability Async** | Waits on a body's Ability System that any script can use | [Ability Tasks](./tasks.md#ability-async) |
| **Abilities** | The Ability System's nodes for abilities: start, grant, input; **Send Gameplay Event To Actor** | [Below](#ability-system-nodes-any-script-can-use) |
| **Effects** | Applying, removing and reading effects | [Applying Effects in Scripts](../effects/applying.md) |
| **Attributes** | **Get Float Attribute**, **Get Float Attribute Base**, **Init Attribute Set Defaults** | [Attributes](../attributes.md) |
| **Gameplay Cues** | Firing cues | [Gameplay Cues](../cues.md) |
| **Target Data** | Making and reading target data | [Targeting](../targeting.md) |
| **Targeting** | Targeting presets run from a script | [Targeting](../targeting.md) |
| **Tags** | Asking and changing the body's tags | [Gameplay Tags](../tags.md) |

## Entries and Answers

| Node | Outputs | Runs | Notes |
| --- | --- | --- | --- |
| **Event Activate Ability** | **Level** | When the ability starts | **Level** is what it was granted at. Reaching it does not commit; returning from it does not end the ability. A new ability holds one |
| **Event Activate Ability From Event** | **Event Data** | Instead of the one above, when an event or a tag trigger started it | An ability with only this entry, started by name or by a key, is cancelled at once with a warning in the log |
| **Event On End Ability** | **Was Cancelled** | Once, however the run ended | **Was Cancelled** is true for a cancel (interrupted, cancelled by another ability, an effect or its own **Cancel Ability**), false for an end. A grant taken away while it runs is an end. Undo here what the ability set up: almost everything must be undone both ways |
| **Event Commit Execute** | | After a whole **Commit Ability** went through | Not after **Commit Ability Cost** or **Commit Ability Cooldown** alone |
| **Edit Spec Values** | **Spec** | On every effect spec the ability makes, before it is used: its cost, its cooldown, **Make Outgoing Gameplay Effect Spec**, **Apply Gameplay Effect To Owner** and **To Target** | Change the spec here (a parameter, a tag). Its stack count is set after it. Do nothing else: no commit, no wait, no end |
| **Should Ability Respond To Event** | **Payload** | Before an event starts the ability, first of all the checks | Answer with a **Return Node**: true starts it, false refuses. Without this entry it answers every event its triggers name |
| **Can Activate Ability** | **Handle** | Last of all the checks, once everything built in passed | Answer with a **Return Node**: true lets it start; false refuses, and **Relevant Tags** say why. The debugger asks it too |
| **Return Node** | in: **Return Value**, **Relevant Tags** | Where the two questions above are answered | The first one reached answers. It does not stop the flow: put nothing with an effect after it. Reached anywhere else it answers nobody, and the log says so |
| **Is Locally Controlled** | **True**, **False** | Where it is placed | Branches: **True** on the side that steers the body, see [Which Side Runs What](#which-side-runs-what) |
| **Has Authority** | **True**, **False** | Where it is placed | Branches: **True** on the server's run |

The four combo entries (**Event On Combo Move Starting**, **Started**, **Notify**, **Ended**) belong to an ability with a **Combo Graph**: see [Combos](../combos/index.md).

::: warning The two questions are asked of no run
**Should Ability Respond To Event** and **Can Activate Ability** are asked before any run exists, on an instance kept for asking (or, **Instanced Per Actor**, on the one instance, which may be running). Answer and do nothing else. A flow that reaches no **Return Node**, or breaks, refuses.
:::

## The Ability's Own Functions

In the **Ability** folder, except the cue nodes, which are in **Gameplay Cues**.

### Effects

| Node | Pins | Does | Returns |
| --- | --- | --- | --- |
| **Apply Gameplay Effect To Target** | **Target Data**, **Effect**, **Gameplay Effect Level** (1), **Stacks** (1) | Puts the effect on every body the target data names, from this ability. Each body's context carries its own hit. On the server it reaches bodies without an Ability System too (a vanilla zombie) | The handles, one per body with an Ability System that took it |
| **Apply Gameplay Effect To Owner** | **Effect**, **Gameplay Effect Level** (1), **Stacks** (1) | Puts the effect on the ability's own body | The handle; 0 for an instant effect, -1 when it did not apply |
| **Make Outgoing Gameplay Effect Spec** | **Effect**, **Level** (1) | A spec to fill in before applying it: **Set Effect Parameter**, tags, duration | The spec |
| **Apply Gameplay Effect Spec To Owner** | **Effect Spec Handle** | Applies a spec to the body | The handle |
| **Apply Gameplay Effect Spec To Target** | **Effect Spec Handle**, **Target Data** | Applies a spec to every body the target data names | The handles |
| **Remove Granted By Effect** | | Takes away the effect that granted this ability, on the server | |

**Apply Gameplay Effect To Target** leaves nobody out, not even the caster: a sphere around the body includes it. Drop it with **Filter Target Data**, fed a **Make Filter Handle** whose **Self Filter** is **No Self**, or with the targeting preset's own setting, see [Targeting](../targeting.md).

::: warning To Target, not To Entity
**Apply Gameplay Effect To Target** in the **Ability** folder takes **Target Data** and reaches a vanilla zombie. **Apply Gameplay Effect To Entity** in the **Effects** folder takes one entity and does nothing to a body without an Ability System. In an ability, use the **Ability** one. **Apply Gameplay Effect Spec To Target** and **Apply Gameplay Effect Spec To Entity** are the same pair. See [Applying Effects in Scripts](../effects/applying.md).
:::

### Commit and Cooldown

**Commit Ability**, **Commit Ability Cost**, **Commit Ability Cooldown**, **Check Ability Cost**, **Check Ability Cooldown**, **Get Cooldown Time Remaining**, **Get Cooldown Duration**: see [Costs and Cooldowns](./costs-and-cooldowns.md#the-nodes).

### Cues and Events

| Node | Pins | Does |
| --- | --- | --- |
| **Execute GameplayCue On Owner**, **Execute GameplayCueWithParams On Owner**, **Add GameplayCue To Owner**, **Add GameplayCueWithParams To Owner**, **Remove GameplayCue From Owner** | | Fire or hold a cue on the ability's body, see [Gameplay Cues](../cues.md) |
| **Send Gameplay Event** | **Event Tag**, **Payload** | Sends a gameplay event to the ability's own body: how one ability starts another, see [Gameplay Events](./granting-and-activation.md#gameplay-events) |

### Ending

| Node | Pins | Does |
| --- | --- | --- |
| **End Ability** | | The ability is finished. The flow after it still runs |
| **Cancel Ability** | | The ability gives up: an end with **Was Cancelled** true. Does nothing while **Set Can Be Canceled** is off |
| **End Ability Locally** | | Ends this side's run only, without telling the other side: the other run goes on until it ends itself |
| **Set Can Be Canceled** | **Can Be Canceled** | Off: every cancel passes the ability by (another ability's, an effect's, its own **Cancel Ability**). **End Ability**, taking the grant away and the other side's cancel still end it. For the part of a swing past the point of no return |
| **Set Should Block Other Abilities** | **Should Block Abilities** | Off: stops blocking what **Block Abilities With Tag** names, while the run goes on; on blocks again. Cancels nothing. How a recovery lets the next swing in |
| **Is Ability Ending** | | Whether something has ended this run already: what a chain resuming after a wait can ask |
| **Invalidate Client Prediction Key** | | Drops the prediction key in force, so nothing done after it in this run is filed as predicted |

### The Montage

These act on the montage the ability's last **Play Montage And Wait** (or **Play Anim And Wait**) played, only while it is still the body's current montage.

| Node | Pins | Does |
| --- | --- | --- |
| **Get Current Montage** | | The montage the ability is playing |
| **Montage Jump To Section** | **Section Name** | Jumps it to a section, on this side and, from a player's game, on the server |
| **Montage Set Next Section Name** | **From Section Name**, **To Section Name** | Relinks which section plays after another |
| **Montage Stop** | **Override Blend Out Time** (-1: its own) | Stops it. Not asked of the other side |

What each does to the montage in detail: [Play Montage And Wait](../../animation/montages/playing.md#play-montage-and-wait).

### Information

| Node | Gives |
| --- | --- |
| **Get Ability Level** | The level it was granted at |
| **Get Triggering Event Data** | The event that started it; empty when no event did |
| **Get Avatar Actor From Actor Info**, **Get Owning Actor From Actor Info** | The body the ability runs on (both the same) |
| **Get Ability System Component From Actor Info** | Its Ability System |
| **Get Skeletal Mesh Component From Actor Info** | The body's first **Skinned Mesh Renderer** |
| **Get Context From Owner** | A context of this ability's own (the body, the ability, its level), with **Optional Target Data** written on it |
| **Make Target Location Info From Owner Actor**, **… From Owner Skeletal Mesh Component** (**Socket Name**) | Where a targeting search starts: the body, or one of its bones |

### Tasks and States

| Node | Pins | Does |
| --- | --- | --- |
| **Confirm Task By Instance Name** | **Instance Name**, **End Task** | Confirms every task of this run with that name, now (a **Wait Target Data** hands back its data); **End Task** ends it too |
| **End Task By Instance Name** | **Instance Name** | Ends them on the next tick, without cancelling |
| **Cancel Task By Instance Name** | **Instance Name** | Cancels them on the next tick: a **Play Montage And Wait** says **On Cancelled** and its montage plays on |
| **End Ability State** | **Optional State Name To End** | Ends a **Start Ability State**, by name, or every one when empty |

## Ability System Nodes Any Script Can Use

In the **Abilities** folder. Their **Target** is an Ability System; unwired, the script's own body's.

| Use | Nodes |
| --- | --- |
| Start | **Try Activate Ability By Class**, **Try Activate Abilities By Tag**, **Try Activate Ability** (by handle), see [By Name or Tag from a Script](./granting-and-activation.md#by-name-or-tag-from-a-script) |
| End | **End Ability By Class** (**Ability**): ends a running grant of that ability from outside it |
| Ask | **Is Ability Active** (**Ability**), **Get All Abilities**, **Find All Abilities With Input ID**, **Find All Abilities With Tags** (**Exact Match** on), **Find All Abilities Matching Query**, **Are Ability Tags Blocked** |
| Grant (server only) | **Give Ability**, **Give Ability And Activate Once**, **Clear Ability**, **Clear All Abilities**, **Clear All Abilities With Input ID**, see [From a Script](./granting-and-activation.md#from-a-script) |
| Input | **Press Input Tag**, **Release Input Tag**, **Is Input Tag Held**, **Press Input ID**, **Release Input ID**, **Input Confirm**, **Input Cancel**, **Target Confirm**, **Target Cancel** |
| Hold everything off | **Set User Ability Activation Inhibited**, **Get User Ability Activation Inhibited**: while on, the player's body starts no ability (a menu open) |
| The component | **Get Ability System Component** |

::: info Cancelling other abilities is Java only
No node cancels another ability by tag, or every ability at once. In a graph, an ability can cancel itself (**Cancel Ability**), end another by name (**End Ability By Class**), or interrupt others as it starts (**Cancel Abilities With Tag** in its Details). Java has the rest, see [Abilities and Cues in Java](../java/abilities.md).
:::

## Which Side Runs What

A **Local Predicted** ability on a player's body runs twice: once on the player's game, once on the server. Two branch nodes tell the runs apart.

| Run | **Has Authority** | **Is Locally Controlled** |
| --- | --- | --- |
| A player's body, on the player's game | False | True |
| A player's body, on the server | True | False |
| A body nobody steers (a mob), on the server | True | True |

| To | Branch on |
| --- | --- |
| Spawn something, queue a layered move, grant, remove an effect: what only the server may do | **Has Authority** **True** |
| Change what the player sees: their camera, their screen | **Is Locally Controlled** **True** |
| Do it once per player press, wherever it is seen | Nothing: both runs do it and are matched by the prediction key (montages, cues, the cost and cooldown) |

**Has Authority** asks the run, not the side: a player's game's run is never the authority, even once the server has confirmed it. The script node **Switch Has Authority** asks the side.

## What Else Ends an Ability

Besides its own **End Ability** and **Cancel Ability**:

| What | Ends or cancels |
| --- | --- |
| Another ability starting with a matching **Cancel Abilities With Tag** | Cancels |
| An effect's **Cancel Abilities with Tags** component. The built-in stuns cancel abilities tagged under `ability.attack`, `.skill`, `.dodge`, `.block` and `.parry`, except those tagged `ability.behavior.usable_while_cc` | Cancels |
| A trigger with **Owned Tag Present** whose tag the body loses | Cancels |
| Death, with the **Ability System**'s **Clear On Death** on, except abilities tagged `ability.behavior.survives_death` | Cancels |
| `/es ability cancel <targets> <ability>` | Cancels |
| The grant taken away: **Clear Ability**, the ability set or the granting effect removed | Ends |
| The other side's run ending or cancelling, with **Server Respects Remote Ability Cancellation** on | Ends the server's run |
| The server refusing the player's prediction | Ends the player's run, undoing it |

A cancel passes by an ability whose **Set Can Be Canceled** is off. As a run ends, however it ends:

| | |
| --- | --- |
| Its tasks | Cancelled, the last started first. A **Play Montage And Wait** with **Stop When Ability Ends** stops its montage if it is still the ability's; on a cancel it says **On Interrupted** |
| Its tags and blocks | **Activation Owned Tags** taken off, **Block Abilities With Tag** lifted |
| Its cues | Those added with **Remove On Ability End** on are removed |
| **Event On End Ability** | Runs, with **Was Cancelled** |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The zombie takes no damage | The **Effects** folder's **Apply Gameplay Effect To Entity** was used: use the **Ability** folder's **Apply Gameplay Effect To Target** |
| The caster hurts itself | **Apply Gameplay Effect To Target** with target data that includes the caster: **Filter Target Data** with a **No Self** filter |
| The ability stays running | A path through the graph never reaches **End Ability**: a montage output left unwired, a **Branch** **False** left open |
| Something happens twice in multiplayer | It ran on both runs and is not matched by a key (a spawn, a message): put it behind **Has Authority** |
| An ability with only **Event Activate Ability From Event** ends at once | It was started by a key or by name: add **Event Activate Ability** |
| A **Return Node** answers nothing | It is not after **Should Ability Respond To Event** or **Can Activate Ability** |
