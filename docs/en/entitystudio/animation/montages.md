# Montages and Slots

A **montage** is a one-off move played on top of whatever the Anim Graph is doing: a sword swing, drinking a potion, a hit reaction. It blends in, plays, and blends back out by itself, so the graph does not need a state for every action.

```mermaid
flowchart LR
    L["Locomotion"] --> S["Slot: DefaultSlot"]
    M["Montage: swing"] -.-> S
    S --> O["Output Pose"]
```

The graph needs a **Slot** node where the montage may take over. While nothing plays in that slot, the pose passes straight through.

## The Montage Editor

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

1. Resources → **Animation** → **Montage**, right-click a folder → **Add a New Resource**, rename it, double-click it.
2. A new montage has one slot track, **DefaultSlot**, and one section, **Default**.
3. Drag a clip (here `swing_right`) onto the **DefaultSlot** row of the timeline.
4. Play it in the preview. **Save**.

| Timeline row | Holds |
| --- | --- |
| **Sections** | Named parts of the montage. Right-click → **New Montage Section at…**. Each section says which plays next, for combos and loops |
| A slot track (**DefaultSlot**) | The clips the montage plays in that slot. **+** on **Montage** adds another slot: the upper body and the full body at once |
| **Notifies** | As on a clip, see [Notifies](./notifies.md) |
| **Curves** | As on a clip, see [Curves](./curves.md) |

Select a clip on a track to set where it starts and ends, its play rate and how often it loops.

## Basic Settings

| Setting | Default | Means |
| --- | --- | --- |
| **Blend In**, **Blend Out** | 0.25 s, Hermite Cubic | How it fades in and out |
| **Blend Out Trigger Time** | -1 | Seconds before the end the blend out starts. -1 uses the blend out time, so the blend ends with the montage |
| **Auto Blend Out** | On | Blend out on reaching the end of a section that leads nowhere. Off, the montage holds its last frame until stopped |
| **Group** | DefaultGroup | Montages of the same group stop each other: a new swing cuts the old one |
| **Link Sections In Order** | | **Create Default** chains every section to the next; **Clear** unlinks them |
| **Preview Slot** | | Which slot the preview shows |

## Playing a Montage

| From | How |
| --- | --- |
| An ability | **Play Montage And Wait**: see the gameplay framework |
| A script or the Event Graph | **Play Montage**, with pins for play rate, start section and root motion, and outputs for when it blends out, ends or is interrupted |
| The Animation Blueprint component | **Montage Play**, **Montage Stop**, **Montage Jump To Section**, **Montage Set Next Section**, **Montage Is Playing**… |

A montage moves the entity by its clips' root motion when they have **Enable Root Motion** on: a lunge goes forward by exactly what the animation does. See [Root Motion](./clips.md#root-motion).

## Slots

| Slot node setting | Means |
| --- | --- |
| **Slot Name** | Which slot it is: `DefaultSlot` unless you add others |

Put the Slot after the locomotion and before skeletal controls. For a montage that should only move the upper body, put a second slot into the blend branch of a [Layered Blend Per Bone](./blending.md#layered-blend-per-bone) and play the montage on that slot.
