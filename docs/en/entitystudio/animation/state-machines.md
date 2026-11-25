# State Machines

A **state machine** splits animation into **states**, such as standing, moving, jumping, and says when to go from one to another. Only the current state plays, apart from a short crossfade while it changes.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/state-machine.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/state-machine.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/state-machine.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/state-machine.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

```mermaid
flowchart LR
    En(["Entry"]) --> I["Idle"]
    I --> M["Move"]
    M --> I
```

| Part | Is |
| --- | --- |
| State | Its own small Anim Graph: usually one clip or one blend space |
| Transition | An arrow from one state to another, with a **rule**: when it is true, the machine crossfades to the other state |
| Entry | Where the machine starts |

## Building One

| To | Do |
| --- | --- |
| Add a state machine | Right-click the Anim Graph → **Add State Machine**. Double-click it to go inside |
| Add a state | Right-click → **Add State**. Or drag a clip or a blend space in: it becomes a state playing it |
| Set the start | Drag from **Entry** to a state |
| Add a transition | Drag from a state's outer frame (it lights green) to another state |
| Edit a state | Double-click it: inside is the pose it plays |
| Edit a transition's rule | Double-click its arrow |
| Rename or delete | Right-click the state or the arrow |

The path at the top of the graph shows where you are; click a part of it to go back up.

## Transitions

Select an arrow to set how it plays:

<figure>
<img src="/assets/entitystudio/animation/transition-settings.webp" alt="A transition's settings: Blend Duration, Has Exit Time, Blend Mode, Priority, Rules and Notifies">
<figcaption>A transition's settings.</figcaption>
</figure>

| Setting | Default | Means |
| --- | --- | --- |
| **Blend Duration** | 0.2 s | How long the crossfade takes |
| **Blend Mode** | Hermite Cubic | The shape of the crossfade; **Custom** follows a curve you draw |
| **Blend Profile** | | Some bones fade faster than others: arms first, legs later |
| **Has Exit Time**, **Exit Time** | Off, 0.9 | Only fire after the state's animation has played this far (0.9 = 90 %) |
| **Priority** | | When several transitions out of a state could fire, the higher one wins |
| **Disabled** | Off | Never fires |
| **Min Time Before Re-entry** | | How soon the machine may come back to this state |
| **Start / End / Interrupt Notify** | | Names sent to the Event Graph's **On Animation Notify** when the crossfade starts, ends or is cut short |

### Rules

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/transition-rule.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/transition-rule.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/transition-rule.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

A rule is a small graph ending in **Result**, whose **Can Enter** pin decides. Read variables there and compare them: `Speed > 0.1` to start moving, `Speed < 0.1` to stop.

| Node | Gives |
| --- | --- |
| **State Time** | Seconds the current state has been playing |
| **Playback Ratio** | How far through its clip the state is, from 0 to 1 |
| Variables, **Greater**, **Less**, **AND**, **NOT**… | Any test of the blueprint's variables |

| Rule | Has Exit Time | Fires |
| --- | --- | --- |
| Wired | Off | As soon as the rule is true |
| Wired | On | When the rule is true and the exit time is reached |
| Not wired | On | When the exit time is reached: "play to the end, then move on" |
| Not wired | Off | Never |

## A Jump in Three States

`jump_start`, `jump_air` and `jump_land` from `es_player.glb` make a jump: three states after the ground state.

```mermaid
flowchart LR
    G["Ground"] --> S["Jump Start"]
    S --> A["In Air"]
    A --> L["Land"]
    L --> G
```

| Transition | Rule |
| --- | --- |
| Ground → Jump Start | `Falling` is true |
| Jump Start → In Air | Not wired, **Has Exit Time** on: once the take-off has played |
| In Air → Land | `Falling` is false |
| Land → Ground | Not wired, **Has Exit Time** on |

`Falling` is a Bool variable the Event Graph sets each update from **Is Falling** on the entity's movement: see [Animation Blueprints](./animation-blueprints.md#event-graph).

## State Notifies

Select a state for its **Notifies**: **Entered Notify**, **Left Notify**, **Fully Blended Notify**. Each is a name sent to the Event Graph's **On Animation Notify** at that moment: play a landing sound when Land is entered.
