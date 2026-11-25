# Montages

A **montage** is a one-off move played on top of whatever the Anim Graph is doing: a sword swing, drinking a potion, a hit reaction, a roll. It blends in, plays, and blends back out by itself, so the graph does not need a state for every action. This page says what a montage is, when to use one, and how the pieces fit; each piece has its own page.

```mermaid
flowchart LR
    L["Locomotion"] --> S["Slot: DefaultSlot"]
    M["Montage: swing"] -.-> S
    S --> O["Output Pose"]
```

The graph needs a **Slot** node where a montage may take over. While nothing plays in that slot, the pose passes straight through; while a montage plays, it covers the pose by its blend weight.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-in-game.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-in-game.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-in-game.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-in-game.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_first_entity</code> worn as Skin and walking, <code>swing</code> (Blend In 0.05 s, Blend Out 0.15 s) played on it three times. On <code>DefaultSlot</code> the whole body takes the swing and the legs stop for it; on an <code>UpperBody</code> slot under a <b>Layered Blend Per Bone</b>, the legs keep walking.</figcaption>
</figure>

## What a Montage Is Made Of

| A montage has | Which is | Page |
| --- | --- | --- |
| Slot tracks | One row of clips per slot it plays on: `DefaultSlot`, an upper-body slot… | [The Montage Editor](./editor.md#slot-tracks-and-segments) |
| Segments | The clips on a slot track, end to end. Each plays a window of one clip, at a rate, a number of times | [Segment Settings](./editor.md#segment-settings) |
| Sections | Named points along it. Each says which section plays after it: combos, loops, endings | [Sections](./sections.md) |
| Blend In, Blend Out | How it fades in over the graph's pose and back out, with a shape and an optional per-bone profile | [Blending In and Out](./blending.md) |
| Notifies and curves | Its own, on top of the ones inside its clips, and a few kinds only a montage can carry | [Notifies and Curves](./notifies-and-curves.md) |
| Group and Tags | Which montages stop each other, and what kind of montage this is | [Slots and Groups](./slots-and-groups.md) |

A montage is an asset you make in the editor, or in Java. It has no length setting: it is as long as its furthest segment.

## Montage or Anim Graph?

| You want | Use | Why |
| --- | --- | --- |
| Walk, run, fall: what the body is doing, decided every frame from variables | A state machine or a blend space in the Anim Graph | The graph follows the variables all the time |
| An action that starts on a command and ends on its own: an attack, a drink, a wave | A montage | Started from a script or an ability, it ends and hands back by itself |
| A move made of stages and steered while it plays: a three-hit combo, aim, hold, release | A montage with [sections](./sections.md) | Sections can loop, chain and be redirected while it plays |
| Something only the upper body does while the legs keep walking | A montage on an [upper-body slot](./slots-and-groups.md#an-upper-body-slot) | The slot sits under a Layered Blend Per Bone |
| A flinch added over whatever plays | An [additive montage](./additive-and-dynamic.md#additive-montages) | Added on top instead of replacing |
| Gameplay at exact moments of the animation: a damage window, an input window | A montage with notifies | Montages also run on the server; the graph does not |
| A move that carries the body: a lunge, a dodge roll | A montage whose clips have root motion | Montages move the body by default; graph clips do not. See [Root Motion](./root-motion.md) |
| One clip on a loop, nothing else: a flag, a door | The **Animation** component | No graph, no slots, no montages. See [The Component](../animation-blueprint/component.md#the-animation-component) |

::: info Montages play on the Animation Blueprint component
Only the **Animation Blueprint** component plays montages. The plain **Animation** component has no slots and cannot.
:::

## The Whole Flow

```mermaid
flowchart LR
    A["Montage asset"] --> P["Play: script, ability, Java"]
    P --> C["Animation Blueprint component"]
    C --> S["Slot node"]
    S --> O["Pose on screen"]
    C --> E["Events and notifies"]
```

1. **Make the montage.** Resources → **Animation** → **Montage** → **Add a New Resource**, name it `swing`, drop `swing_right` on its **DefaultSlot** row. See [Making a Montage](./editor.md#making-a-montage).
2. **Give the graph a slot.** In `my_anim`, put a **Slot** node (**Slot Name** `DefaultSlot`) after the locomotion and before **Output Pose**. See [The Slot Node](./slots-and-groups.md#the-slot-node).
3. **Play it.** From a Script with **Play Montage**, from an ability with **Play Montage And Wait**, or from Java. See [Playing a Montage](./playing.md).
4. **React to it.** The **Play Montage** node's own outputs, the montage events, or notifies on the montage. See [Montage Events](./events.md) and [Notifies and Curves](./notifies-and-curves.md).
5. **In multiplayer**, decide which side plays it. See [Multiplayer](./multiplayer.md).

## Words Used in This Section

| Word | Means |
| --- | --- |
| Play | One run of a montage. Playing `swing` twice makes two plays, each with its own **Instance Id** |
| Weight | How much of the slot's pose the montage covers right now: rising from 0 as it starts, 1 once blended in, back to 0 as it ends |
| Blending in, blending out | The weight rising over the **Blend In** time, falling over the **Blend Out** time |
| Active | Started and not yet blending out, paused or parked on its last frame included. A montage that has begun blending out no longer answers the calls that steer it, see [Component Functions](./playing.md#component-functions) |
| Interrupted | Ended by something other than reaching its end: a stop, another montage, an ability ending |
| Section | A named stretch of the montage, and the link to the one played after it |
| Slot | The name that ties a montage's track to a **Slot** node in the graph |
| Group | Montages of one group stop each other when a new one starts |

## In This Section

| Page | Covers |
| --- | --- |
| [The Montage Editor](./editor.md) | Every pane, the preview, the timeline, slot tracks, segments, **Basic Settings** |
| [Sections](./sections.md) | Making sections, chains, loops, branches, **Montage Jump To Section** and **Montage Set Next Section**, a three-hit example |
| [Slots and Groups](./slots-and-groups.md) | The **Slot** node, slot names, several montages at once, an upper-body slot, groups and tags |
| [Blending In and Out](./blending.md) | Blend times and shapes, blend profiles, how a montage ends, interruptions, stopping |
| [Additive and Dynamic Montages](./additive-and-dynamic.md) | Montages added on top; a single clip played as a montage without an asset |
| [Notifies and Curves](./notifies-and-curves.md) | Montage-only notifies, branching points, notifies while blending, curves on a montage |
| [Playing a Montage](./playing.md) | **Play Montage**, **Play Montage And Wait**, the component functions, the Java API |
| [Montage Events](./events.md) | Started, blended in, section changed, blending out, ended, notify begin and end |
| [Root Motion](./root-motion.md) | Montages that move the body: mix modes, turning, what moves it |
| [Multiplayer](./multiplayer.md) | Who plays a montage, how the others see it, prediction keys |
