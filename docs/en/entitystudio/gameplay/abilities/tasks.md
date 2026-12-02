# Ability Tasks

A **task** is a node that waits inside an ability: for a montage to play out, a delay to pass, an event to arrive, a key to come up. The graph goes on at once past it, and each of its result outputs runs later, when that result happens. Most abilities are built from a few tasks. This page covers what a task node looks like, how long a task lives, and every task by what it waits for.

## What a Task Node Looks Like

<figure><img src="/assets/entitystudio/gameplay/play-montage-and-wait.webp" alt="A Play Montage And Wait node with Montage To Play swing: on the left Trigger and the inputs from Task Instance Name to Turn During Root Motion; on the right Next, Async Task, On Completed, On Blended In, On Blend Out, On Interrupted, On Cancelled, On Notify Begin, On Notify End and Notify Name"><figcaption><b>Play Montage And Wait</b> in <code>my_attack</code>'s graph: the exec input and the inputs on the left; on the right <b>Next</b>, <b>Async Task</b>, one exec output per result and the value output <b>Notify Name</b>.</figcaption></figure>

| Part | |
| --- | --- |
| The exec input | Starts a new task each time the flow reaches it |
| The inputs | What to wait for, and how |
| The exec output | Runs at once, as the task starts: the graph does not wait here |
| **Async Task** | The task itself |
| One exec output per result | **On Completed**, **On Finish**, **Event Received**…: each runs when that happens, later, perhaps many times |
| Value outputs | What the result hands over (**Notify Name**, **Payload**, **Time Held**…), read from the result's outputs |

Tasks are under **Ability Tasks** in the node menu, and only an ability's graph has them. Every script's waits on an Ability System are under **Ability Async**, see [below](#ability-async).

## How Long a Task Lives

| | |
| --- | --- |
| Ends by itself | When its result is final: a montage played out, a delay passed, a one-time wait answered |
| Goes on | A wait that answers many times (every event, every change) lasts until the ability ends, unless its **Only Trigger Once** / **Trigger Once** pin is on |
| The ability ends | Every task still waiting is cancelled, the last started first. A cancelled task says nothing more, except as its own row below says |
| By name | **Confirm Task By Instance Name**, **End Task By Instance Name** and **Cancel Task By Instance Name** reach tasks given a **Task Instance Name**: **Play Montage And Wait**, **Play Anim And Wait**, **Wait Target Data**, **Visualize Targeting**; a **Start Ability State** is named by its **State Name**. See [Tasks and States](./ability-graph.md#tasks-and-states) |
| Testing | `/es ability globalscale` scales the play rate of **Play Montage And Wait** and of a combo's moves, and the time of **Wait Delay**. **Play Anim And Wait** keeps its own rate |

| Tasks that make the server wait for the player | |
| --- | --- |
| **Wait Input Press**, **Wait Input Release**, **Wait Net Sync**, **Wait Cancel**, **Wait Confirm Cancel**, **Wait Target Data** | The server's run of a player's ability waits for what the player's game sends. If the player's run has already ended, nothing is coming: the server's run is cancelled rather than left waiting |

The debugger lists each running task under its ability, with what it waits for, such as `WaitDelay. Time: 2.00. TimeLeft: 0.85`. See [Debugging the Gameplay Framework](../debugging.md#_4-abilities).

## Time

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Delay** | **Time** (seconds) | **On Finish** | 0 or less waits until the next tick. Unlike the script's **Delay**, which an ability also has, reaching it again while it waits starts a second wait beside the first |
| **Repeat Action** | **Time Between Actions**, **Total Action Count** | **On Perform Action** (**Action Number**, from 0), **On Finished** (**Action Number** -1) | The first action at once, then one each interval. A count of 0 finishes at once. With no time between, one action a tick |

## Events

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Gameplay Event** | **Event Tag**; **Optional External Target** (unwired: this body); **Only Trigger Once** (off); **Only Match Exact** (on) | **Event Received** (**Payload**: the Event Data, read with **Break Gameplay Event Data**) | Every matching event until the ability ends. With **Only Match Exact** on, a tag under **Event Tag** does not count: off, `event.hit.critical` wakes a wait on `event.hit`. Gameplay events: [Granting and Activation](./granting-and-activation.md#gameplay-events) |

## Tags

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Gameplay Tag Add** | **Tag**, **Optional External Target**, **Only Trigger Once** (off) | **Added** | The tag or one under it. At once when the body already holds it; then each time it comes back |
| **Wait Gameplay Tag Remove** | The same | **Removed** | At once when the body does not hold it; then each time it leaves |
| **Wait Gameplay Tag Count Change** | **Tag**, **Optional External Target** | **Tag Count Changed** (**Tag Count**) | Every change up or down, the tags under it counted too. Nothing as it starts; never ends by itself |
| **Wait Gameplay Tag Query** | **Tag Query**, **Optional External Target**, **Trigger Condition** (when it comes to match / when it stops matching), **Only Trigger Once** | **Triggered** | Each time the answer crosses into the condition, and at once when it is already there. An empty query never triggers |

The query language: [Gameplay Tags](../tags.md).

## Attributes

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait For Attribute Change** | **Attribute**, **With Tag**, **Without Tag**, **Trigger Once** (on), **Optional External Target** | **On Change** | Any move of the current value. It hands nothing over: read the attribute behind it. With **With Tag** set, only a change an effect carrying that tag made |
| **Wait For Attribute Change With Comparison** | **Attribute**, **With Tag**, **Without Tag**, **Comparison Type**, **Comparison Value**, **Trigger Once** (on), **Optional External Target** | **On Change** | The same, only when the new value passes the comparison |
| **Wait For Attribute Change Threshold** | **Attribute**, **Comparison Type**, **Comparison Value**, **Trigger Once** (off), **Optional External Target** | **On Change** (**Matches Comparison**, **Current Value**) | Says once as it starts, then each time the answer flips. **Trigger Once** stops at the first flip |
| **Wait For Attribute Change Ratio Threshold** | **Attribute Numerator**, **Attribute Denominator**, **Comparison Type**, **Comparison Value**, **Trigger Once** (off), **Optional External Target** | **On Change** (**Matches Comparison**, **Current Ratio**) | One attribute over another: `es:health` over `es:max_health` less than 0.25, for a low-health stance. Looked at a tick after a change, so a maximum moving before the value it caps is not taken for a crossing |

The comparisons: none (always passes), greater than, less than, greater than or equal to, less than or equal to, not equal to, exactly equal to. <!-- check: see in the editor how the Comparison Type dropdown and Wait Gameplay Tag Query's Trigger Condition dropdown label their choices (they may show raw ids such as greater_than and when_true) -->

## Effects

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Gameplay Effect Applied To Self** | **Source Filter**; **Source**, **Target**, **Asset** and **Granted Tag Requirements**; **Trigger Once** (off); **Optional External Target**; **Listen For Periodic Effect** (off) | **On Applied** (**Source**, **Spec**, **Active Handle**) | An effect put on this body that passes every filter. **Active Handle** is 0 for an instant effect. Heard where effects are applied: the server, and the player's game for its own guesses |
| **Wait Gameplay Effect Applied To Target** | **Target Filter**, the same four requirements, **Trigger Once**, **Optional External Target**, **Listen For Periodic Effect** | **On Applied** (**Target**, **Spec**, **Active Handle**) | An effect this body put on another |
| … **Query** versions of both | Four **Tag Query** pins in place of the requirements | **On Applied** | An empty query asks nothing |
| **Wait Gameplay Effect Blocked By Immunity** | **Source Tag Requirements**, **Target Tag Requirements**, **Optional External Target**, **Only Trigger Once** | **Blocked** (**Blocked Spec**, **Immunity Gameplay Effect Handle**) | An immunity on the body turned an effect away. On the server only: the player's run waits on nothing |
| **Wait For Gameplay Effect Removed** | **Handle**, **Optional External Target** | **On Removed** (**Premature Removal**, **Prediction Rejected**, **Stack Count**, **Effect Context**), **Invalid Handle** | Once. A handle naming nothing (an instant effect's 0, a refused one's -1) is **Invalid Handle** at once; one already gone is **On Removed** at once |
| **Wait For Gameplay Effect Stack Change** | **Handle**, **Optional External Target** | **On Change** (**Active Handle**, **New Stack Count**, **Previous Stack Count**), **Invalid Handle** | Every change while the ability runs; does not end when the effect comes off |

**Handle** is what an apply node returned. Effects: [Effects](../effects/index.md).

## Input

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Input Press** | **Test Already Pressed** (off) | **On Press** (**Time Waited**) | The grant's own input, its input tag or input id, goes down. On: goes on at once if it is already held |
| **Wait Input Release** | **Test Already Released** (off) | **On Release** (**Time Held**) | It comes up. **Time Held** counts from when the wait began, not from the press: a charge started with the ability starts its wait at once |

Both sides wait: the player's game for the key, the server's run for the player's game to say so. What follows **On Press** or **On Release** on the player's game is predicted again, under a new key. Each side times the wait by its own clock.

## Montages

| Task | Notes |
| --- | --- |
| **Play Montage And Wait** | Plays a montage as the ability's own. Every pin and output: [Play Montage And Wait](../../animation/montages/playing.md#play-montage-and-wait) |
| **Play Anim And Wait** | Plays one clip on a slot as a montage, without a montage asset. Every pin and output: [Play Anim And Wait](../../animation/montages/additive-and-dynamic.md#play-anim-and-wait) |

What matters inside an ability:

| | |
| --- | --- |
| **Prediction Key** | Leave it 0: the ability's own key is used, so the player's run and the server's run play one montage, not two |
| **Stop When Ability Ends** (on) | The ability ending first stops the montage, while it is still the ability's. Wire **On Completed**, **On Interrupted** and **On Cancelled** into **End Ability** rather than ending early |
| **On Notify Begin**, **On Notify End** | Fire for each **Montage Notify** and **Montage Notify Window** of this play, with **Notify Name**. `my_attack` finds its target on the `Hit` notify. Compare **Notify Name** when the montage has several |
| The ability cancelled | The montage is stopped over its blend out, and **On Interrupted** fires |
| The task cancelled by name | **On Cancelled**; the montage plays on |
| The server refused the player's prediction | The montage is taken back over 0.25 s |
| **Play Anim And Wait**'s **Slot Name** | `DefaultSlot` unless changed: the name a new **Slot** node starts with. Emptied, nothing plays, **On Cancelled** fires, and the task waits on until the ability ends. A name no **Slot** node in the Animation Blueprint has shows nothing |
| The montage functions | **Montage Jump To Section**, **Montage Set Next Section Name**, **Montage Stop** act on the montage the ability's last montage task played, see [The Montage](./ability-graph.md#the-montage) |

## Movement

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Movement Mode Change** | **New Mode** (none: any change) | **On Change** (**New Movement Mode**) | Once: the first change into that mode, or any change. The mode the body is in as it starts is not looked at. A body without **Character Movement** never answers |
| **Wait Velocity Change** | **Direction**, **Minimum Magnitude** | **On Velocity Change** | Each tick, the body's speed along **Direction** (blocks a second); once it is more than **Minimum Magnitude**, it fires and ends. A body without **Character Movement** ends on the first tick, saying so in the log |

No task moves the body: a dash is a montage, see [A Player's Own Movement](./index.md#a-player-s-own-movement).

## Sides and Overlaps

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait Net Sync** | **Sync Type**: **Both Wait**, **Only Server Wait**, **Only Client Wait** | **On Sync** | Goes on once both runs reached this point, as the type says who waits for whom. Where there is nobody to wait for (a body the server steers, a run that is not predicted) it goes on at once |
| **Wait For Overlap** | **Volume** (unwired: the whole body) | **On Overlap** (**Target Data**) | Once: the body, or that one collider of it, starts overlapping another body |

## Other Abilities

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Wait For Ability Activate** | **With Tag**, **Without Tag**, **Include Triggered Abilities** (off), **Trigger Once** (on) | **On Activate** (**Activated Ability**) | This body starts an ability (this one included) whose **Asset Tags** have **With Tag** and not **Without Tag**. Abilities with triggers are skipped unless **Include Triggered Abilities** |
| **Wait For Ability Activate With Tag Requirements** | **Tag Requirements**, **Include Triggered Abilities**, **Trigger Once** | The same | Asset tags against a requirements block |
| **Wait For Ability Activate Query** | **Query**, **Include Triggered Abilities**, **Trigger Once** | The same | Asset tags against a query |
| **Wait For New Ability Commit** | **With Tag**, **Without Tag**, **Trigger Once** (on) | **On Commit** (**Activated Ability**) | This body commits an ability. Also told by **Commit Ability Cost** / **Cooldown** with **Broadcast Commit Event** on |
| **Wait For New Ability Commit Query** | **Query**, **Trigger Once** | The same | |

## Confirm and Cancel

| Task | Results | Notes |
| --- | --- | --- |
| **Wait Confirm** | **On Confirm** | On a player's game still predicting, waits until the server confirms the run; anywhere else at once. A refusal never reaches it: a refused run ends |
| **Wait Cancel** | **On Cancel** | The player cancels: **Input Cancel**, or an action carrying `input.cancel` |
| **Wait Confirm Cancel** | **On Confirm**, **On Cancel** | The player confirms (**Input Confirm**, `input.confirm`) or cancels; the first ends it |

`input.confirm` and `input.cancel` go to these first while one waits, see [Input Tags](./granting-and-activation.md#input-tags). The built-in **Confirm** and **Cancel** actions carry them but are bound to no key.

## States and Spawning

| Task | Inputs | Results | Notes |
| --- | --- | --- | --- |
| **Start Ability State** | **State Name**, **End Current State** (on) | **On State Ended**, **On State Interrupted** | A named stretch of the ability ("charging", "aiming") until **End Ability State** ends it (**On State Ended**) or the ability is cancelled (**On State Interrupted**). The ability ending says **On State Ended**. **End Current State** ends the states the ability is already in first |
| **Spawn Actor** | **Target Data**, **Class** (a prefab, with its spawn pins below it), **Body** (**Auto**) | **Success**, **Did Not Spawn** (**Spawned Actor**) | Spawns the prefab where the target data's first entry says. On the server only: the player's run says **Did Not Spawn**. **Body**: **Auto** spawns a living body when the prefab has an **Ability System** anywhere in it, a non-living one otherwise; **Living** and **Non-living** force it. Only a living body takes Minecraft's hits, see [Which Bodies Can Be Hurt](../vanilla-health-and-damage.md#which-bodies-can-be-hurt) |

## Targeting

**Perform Targeting Request**, **Perform Filtering Request**, **Wait Target Data**, **Wait Target Data Using Actor**, **Visualize Targeting** and **Visualize Targeting Using Actor** find targets: see [Targeting](../targeting.md).

## Ability Async

Seven waits on a body's Ability System that any script can use, not only an ability: a HUD, a body's own script, a state tree node's graph. They are under **Ability Async**.

| Node | Waits for |
| --- | --- |
| **Wait For Attribute Changed** | An attribute to change |
| **Wait Gameplay Effect Applied To Actor** | An effect put on the body |
| **Wait Gameplay Event To Actor** | A gameplay event sent to the body |
| **Wait Gameplay Tag Add To Actor** | A tag to be on the body |
| **Wait Gameplay Tag Remove From Actor** | A tag to leave the body |
| **Wait Gameplay Tag Count Changed On Actor** | A tag's count to change |
| **Wait Gameplay Tag Query On Actor** | The body's tags to match a query |

They last as long as the run holding them: in an ability, until the ability ends. **End Action** ends one early. Pointed at a body without an Ability System, one ends as it starts and says nothing.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A result output never runs | The ability ended first and cancelled the task: end the ability from the task's own results |
| Two delays run at once | **Wait Delay** reached twice. The script's **Delay** lets the first one run on instead |
| **Wait Gameplay Event** never hears `event.hit.critical` | It waits on `event.hit` with **Only Match Exact** on |
| **Wait Gameplay Tag Add** fires the moment it starts | The body already held the tag |
| The server's run is cancelled while the player holds the key | The player's run ended first, while the server's waited on **Wait Input Release** |
| **Play Anim And Wait** never plays | **Slot Name** empty or not a **Slot** in the Animation Blueprint |
| The montage keeps playing after **Cancel Task By Instance Name** | As intended: cancelling the task by name leaves the montage. Use **Montage Stop** |
