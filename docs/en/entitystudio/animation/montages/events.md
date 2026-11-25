# Montage Events

Anything that wants to know what a body's montages are doing, whoever played them, listens to the **montage events**: a montage started, blended in, changed section, began blending out, ended, or crossed a montage notify. This page lists every event, its outputs and filters, the order they come in, and how to hear them from Java.

<figure style="max-width: 460px">
<img src="/assets/entitystudio/animation/montage-event-node.webp" alt="An Event node set to On Montage Notify Begin: Notify Hit, Which montage By tag ability.attack; outputs Next, Montage, Montage Ref, Instance Id, Name">
<figcaption>An <b>Event</b> set to <b>On Montage Notify Begin</b>, waiting for <code>Hit</code> on any montage tagged <code>ability.attack</code>.</figcaption>
</figure>

Add an **Event** node and pick the event in its **Event** row, in a Script or in the Animation Blueprint's [Event Graph](../animation-blueprint/event-graph.md#montage-events). It hears the montages of its own object's Animation Blueprint, else the first one below it.

## The Events

| Event | Fires when | Its own outputs |
| --- | --- | --- |
| **On Montage Started** | A montage begins, whoever played it | |
| **On Montage Blended In** | It reaches full weight (with no blend in, on the update after it started) | |
| **On Montage Section Changed** | It enters another section: a link, a jump, or a loop back into the same one. Not for the section it starts in | **Section**, **Looped** |
| **On Montage Blending Out** | It begins blending out, at its end or because something stopped it. The place to hand control back | **Interrupted** |
| **On Montage Ended** | It has finished blending out and is gone. Later than Blending Out: use it to clean up | **Interrupted** |
| **On Montage Notify Begin** | A **Montage Notify** fires, or a **Montage Notify Window** (or an **Attack Window**) opens | **Name** |
| **On Montage Notify End** | A **Montage Notify Window** closes, by playing past its end or by the montage being stopped inside it | **Name** |

Every one also hands over:

| Output | Is |
| --- | --- |
| **Next** | Runs once per firing |
| **Montage** | The montage's **Name** (from its Basic Settings) |
| **Montage Ref** | Its place in Resources: what a **Montage To Play** pin holds, and the identity two montages cannot share |
| **Instance Id** | The play, as Play Montage's **Instance ID**: tells two plays of the same montage apart |
| **Interrupted** | True when it was stopped rather than finished |
| **Section**, **Looped** | The section entered; true when a section linked back into itself |
| **Name** | The notify's **Name** |

## Filters

| Filter pin | On | Hears |
| --- | --- | --- |
| **Which montage** | Every event | **Any montage**, **This montage** (one asset), **By tag** (every montage carrying the tag or one under it), **By name** (the montage's Name). Empty hears every montage |
| **Notify** | The two notify events | Only notifies of this name, exactly (upper and lower case count). Empty hears every montage notify; branch on **Name** |

| **Which montage** | Value | Matches |
| --- | --- | --- |
| **Any montage** | Empty | Everything on the body |
| **This montage** | A montage picked from Resources | That asset only, by its reference. The safest: a rename of its Name or a copy elsewhere does not change it |
| **By tag** | A tag, shown as `#ability.attack` | Every montage tagged `ability.attack`, `ability.attack.light`… See [Tags](./slots-and-groups.md#tags) |
| **By name** | Text | Every montage whose **Name** is that. Every montage left at the default Name `Montage` matches `Montage` |

On the notify events the two filters both apply: **Notify** `Hit` with **Which montage** **By tag** `ability.attack` hears `Hit` on attacks only, not a `Hit` on a dodge.

## Order and Timing

```mermaid
flowchart LR
    S["Started"] --> I["Blended In"]
    I --> C["Section Changed"]
    C --> O["Blending Out"]
    O --> E["Ended"]
```

| Event | Delivered |
| --- | --- |
| **On Montage Started** | At once, inside the play call: before **Play Montage**'s next node runs |
| **On Montage Blending Out**, **On Montage Blended In**, **On Montage Section Changed**, **On Montage Ended** | After every montage of the body has been advanced for the update, in that order. A listener never sees a montage half way through its step |
| **On Montage Notify Begin / End** | When the notify is delivered: on its exact frame, inside the montage's step (both montage notify types are [branching points](./notifies-and-curves.md#branching-points)) |

Within one update, several events can arrive together: a short montage can blend out and end on the same update another montage blends in.

## Interrupted, by Cause

| Ended by | **Interrupted** |
| --- | --- |
| Reaching the end of a section that leads nowhere | False |
| **Montage Stop**, an ability's **Montage Stop**, its ability ending or cancelled | True |
| Another montage of its group, or another root-motion montage, starting | True |
| On another player's game: the server stopped it, or no longer lists it | True |
| A player's predicted play refused by the server | True |
| The Animation Blueprint component disabled, or its blueprint rebuilt | **On Montage Ended** at once, with no **On Montage Blending Out** before it <!-- check: MontagePlayer.terminateAll ends plays with the interrupted flag as it stood, so a montage that was never stopped reports Interrupted false here (and Play Montage says On Completed); confirm this is intended --> |

See [Ways a Montage Ends](./blending.md#ways-a-montage-ends) for the blends each one uses.

## Where to Listen

| Listen in | Runs on | Use it for |
| --- | --- | --- |
| A Script on the prefab | The server and each player's game | Gameplay: damage in a window, the next combo step, handing control back. Check you are on the server (**Switch Has Authority**) before applying anything that must happen once |
| The Animation Blueprint's Event Graph | Each player's game only | The look: setting a blueprint variable while a montage plays, switching a layer |
| **Play Montage**'s own outputs | Wherever that node ran | Following one play you started yourself |

| | **Play Montage** outputs | Montage events |
| --- | --- | --- |
| Hears | The one play it started | Every play on the body, from anyone: a script, an ability, the server, another player's prediction |
| Notifies | Only this play's | Every montage's, filtered by **Notify** and **Which montage** |
| Section changes, Started | No | Yes |
| On a player's game, a montage the server played | No node to call back | Yes |

::: tip Where to react
The Animation Blueprint's Event Graph runs on the players' machines only, to drive the look. To make something happen in the game (damage in a window, the next combo step), listen in a Script on the prefab, which runs on the server too, and check you are on the server before applying it.
:::

A script hears its own object's montages only: an event in the sword's script does not hear the montages of the character holding it, unless the sword's object is the character or contains its Animation Blueprint.

## Example: A Damage Window on Every Attack

1. Tag every attack montage with a tag under `ability.attack` (**Basic Settings** → **Tags**).
2. On each, add a **Montage Notify Window** named `Hit` over the frames the blade connects.
3. In the character's Script: an **Event** set to **On Montage Notify Begin**, **Notify** `Hit`, **Which montage** **By tag** `ability.attack`. Then **Switch Has Authority**, and on the server, whatever the hit does.
4. A second Event, **On Montage Notify End** with the same filters, to close it.

One pair of entries serves every attack, present and future: a new attack only needs the tag and the window.

<!-- media: still, montage-events-damage-window, a Script graph: On Montage Notify Begin (Notify Hit, Which montage By tag ability.attack) into Switch Has Authority into a Print of Montage and Instance Id; below it On Montage Notify End with the same filters -->

## In Java

`MontagePlayer.addListener(MontageListener)` hears the same moments; every method has a default, so implement only what you need. See [Java API](./playing.md#java-api).

| `MontageListener` method | Called |
| --- | --- |
| `onMontageStarted(MontageInstance)` | At once, inside `play` |
| `onMontageBlendedIn(MontageInstance)` | After the update, when it reached full weight |
| `onMontageSectionChanged(MontageInstance, String section, boolean looped)` | After the update |
| `onMontageBlendingOut(MontageInstance, boolean interrupted)` | After the update; once, on the first stop |
| `onMontageEnded(Montage, String assetRef, int instanceId, boolean interrupted)` | After the update. The play is gone by then, so its montage, reference and id are handed over instead |
| `onMontagePlayRateChanged(MontageInstance, float rate)` | At once, when a running play's rate is changed to a different one. No node hears this |
| `onMontageNotifyBegin(int instanceId, String name, NotifyFire)`, `onMontageNotifyEnd(…)` | When a montage notify fires or a window opens / closes |

A listener may play, stop or steer montages from inside these calls. Remove it (`removeListener`) when it is done, or it hears every montage the body ever plays.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| An entry never runs | The filter names the montage by **Name** and the montage's Name is still `Montage`, or the tag is not on the montage. Try **This montage** |
| An entry runs for the wrong montage | **By name** with two montages sharing a Name; or no **Which montage** on a notify event, and another montage has a notify of the same name |
| Damage applied twice in multiplayer | The entry runs on the server and on the players' games. Put **Switch Has Authority** in front |
| Nothing heard in the Event Graph on a server-only test | The Event Graph never runs on the server |
| **On Montage Section Changed** not heard at the start | It is not sent for the section a play starts in |
