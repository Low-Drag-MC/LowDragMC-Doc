# Triggers and Modifiers

A **trigger** decides when an action fires: a press, a hold, a double tap, two keys together. A **modifier** shapes its value: negated, swizzled onto another axis, scaled, smoothed. Both go in lists, on an [action](./input-actions.md) (for every key bound to it) or on one [binding](./input-contexts.md#a-binding) (for that key alone). This page is the reference for all eleven triggers and seven modifiers, with recipes.

Each row of a list starts with **Type**, a menu of every kind, and the kind's own rows below it. Picking another **Type** replaces the row with a fresh one of that kind. The **+** on a trigger list adds a **Pressed**, on a modifier list a **Negate**.

## How Triggers Combine

```mermaid
flowchart LR
    K["Each key"] --> BM["Binding modifiers"]
    BM --> BT["Binding triggers"]
    BT --> C["Keys combined"]
    C --> AM["Action modifiers"]
    AM --> AT["Action triggers"]
    AT --> E["Event"]
```

| Step | |
| --- | --- |
| Each binding | Its modifiers shape its key's value, then its triggers judge that value |
| Between the bindings of one action | The values combine by the action's **Accumulation**. The triggers do not: bindings are alternatives, and the one furthest along (triggered, then ongoing, then nothing) decides |
| The action | Its modifiers shape the combined value, then its triggers judge it |
| The answer | When any binding had triggers, the action's triggers can make the answer stricter, never looser: a **Down** on the action does not make a key with a **Hold** fire early |

Every trigger has a kind. You do not pick it; it comes with the trigger:

| Kind | Rule | Triggers |
| --- | --- | --- |
| Explicit | Any one of them met is enough | Every trigger but the two below |
| Implicit | All of them must be met | **Chord** |
| Blocker | Met, it refuses the action, whatever the others say | **Chord Blocker**, and **Chord** while its action is not triggered |

| A list holds | The action is triggered when |
| --- | --- |
| No triggers, here or on any binding | Its value is not zero |
| Explicit triggers only | At least one is met |
| Implicit triggers only | All are met |
| Both | All the implicit ones, and at least one explicit one |
| A blocker that is met | Never, for as long as it is met |

Otherwise, while any trigger is watching (a hold on its way), the action is **Ongoing**.

Every trigger has one shared row:

| Row | Default | What it does |
| --- | --- | --- |
| **Actuation Threshold** | 0.5, from 0 to 1 | How far the value has to move to count as pressed, compared with its length. A key is 0 or 1, so any threshold counts it; it matters for an axis |

Every trigger is updated every frame, even while another one blocks the action, so a hold keeps counting. Each binding runs its own copy of a trigger: two keys bound to one action never share a hold timer.

## The Triggers

| Trigger | Rows (default) | **Ongoing** while | **Triggered** | A press and release gives |
| --- | --- | --- | --- | --- |
| **Down** | | Never | Every frame the key is down | **Started** and **Triggered**, **Triggered** each frame, **Completed** on release |
| **Pressed** | | Never | The one frame the key goes down | **Started** and **Triggered**, then **Completed** the next frame |
| **Released** | | The key is down | The frame it comes up | **Started**, **Ongoing** each frame, **Triggered** on release, **Completed** the next frame |
| **Hold** | **Hold Time** 1.0 s, **One Shot** off | The key is down, before **Hold Time** | Every frame once held for **Hold Time** (with **One Shot**, only the first) | **Started**, **Ongoing**…, **Triggered**…, **Completed** on release. Let go early: **Canceled** |
| **Hold And Release** | **Hold Time** 0.5 s | The key is down | The frame it comes up, if it was held for **Hold Time** | **Started**, **Ongoing**…, **Triggered** on release, **Completed** the next frame. Let go early: **Canceled** |
| **Tap** | **Release Within** 0.2 s | The key is down, within **Release Within** | The frame it comes up, if within **Release Within** | **Started**, **Ongoing**, **Triggered** on release, **Completed**. Held too long: **Canceled**, while still down |
| **Repeated Tap** | **Taps** 2, **Tap Window** 0.5 s, **Release Within** 0.2 s | From the first tap to the last, the gaps between included | The release of the last tap | **Started**, **Ongoing**…, **Triggered**, **Completed**. Too slow, or a tap held too long: **Canceled** |
| **Repeated Press** | **Presses** 2, **Press Window** 0.3 s | From the first press to the last | The frame the last press goes down, however long it is held | **Started**, **Ongoing**…, **Triggered**, **Completed** the next frame. Too slow: **Canceled** |
| **Pulse** | **Fire Immediately** on, **Interval** 1.0 s, **Repeat Limit** 0 | The key is down, between pulses | One frame per pulse | **Started** and **Triggered**, **Ongoing**…, **Triggered** at each pulse…, and on release usually **Canceled** |
| **Chord** | **Chord Action** empty | | While the other action is triggered | See [Chord and Chord Blocker](#chord-and-chord-blocker) |
| **Chord Blocker** | **Chord Action** empty | | | Refuses the action while the other action is triggered |

The **Type** menu lists them by id, which is close to alphabetical: Chord, Chord Blocker, Down, Hold, Hold And Release, Pressed, Pulse, Released, Repeated Press, Repeated Tap, Tap.

### Hold

| Row | Default | What it does |
| --- | --- | --- |
| **Hold Time** | 1.0 s, from 0 to 10 | How long the key must be held before the action fires |
| **One Shot** | Off | On: fire once on reaching **Hold Time**, then **Completed** while still held, and nothing more until the key is let go and pressed again. Off: keep firing every frame while held |

Off is what a stance wants: `my_prone` stays triggered while C is held, so the script asks for **Prone** every tick and the body stays down. On is for something that happens once after a long press.

### Hold And Release

| Row | Default | What it does |
| --- | --- | --- |
| **Hold Time** | 0.5 s, from 0 to 10 | How long the key must be held before letting go counts. Let go sooner and it ends **Canceled** |

The charged attack: **Ongoing** draws the charge bar from **Elapsed Seconds**; on **Triggered**, **Elapsed Seconds** is how long the key was held. On **Canceled** and **Completed** both read 0.

### Tap and Repeated Tap

| Row | Trigger | Default | What it does |
| --- | --- | --- | --- |
| **Release Within** | Both | 0.2 s, from 0 to 2 | How quickly each press must be let go to be a tap. Held longer: nothing fires, and the sequence starts over |
| **Taps** | **Repeated Tap** | 2, from 1 to 8 | How many taps. Two is a double tap |
| **Tap Window** | **Repeated Tap** | 0.5 s, from 0 to 5 | How long the next tap may take to come. The timer restarts on each tap: it is the gap between taps, not a budget for all of them |

**Repeated Tap** fires on the release of the last tap. A double tap whose second press is held (the way a Minecraft player double-taps Space and holds it to rise) never fires: that is **Repeated Press**.

### Repeated Press

| Row | Default | What it does |
| --- | --- | --- |
| **Presses** | 2, from 1 to 8 | How many presses. Two is Minecraft's double tap |
| **Press Window** | 0.3 s, from 0 to 5 | How long the next press may take to come; restarts on each press. Minecraft's double tap on Space allows six ticks, 0.3 s |

It fires the moment the last press goes down, however long any press is held. The built-in **Toggle Flight** uses it with these defaults.

### Pulse

| Row | Default | What it does |
| --- | --- | --- |
| **Fire Immediately** | On | On: the first pulse as the key goes down. Off: one **Interval** later |
| **Interval** | 1.0 s, from 0 to 10 | Seconds between pulses while held. 0 fires every frame |
| **Repeat Limit** | 0, from 0 to 100 | How many pulses per press. 0 is no limit |

Between pulses the action is **Ongoing**, so letting go almost always ends it with **Canceled**, and only with **Completed** if the release lands on a pulse frame. Wire both if something has to happen at the end.

### Chord and Chord Blocker

| Row | Default | What it does |
| --- | --- | --- |
| **Chord Action** | Empty | The other action, typed by its reference: a built-in's id (`es_sneak`), or for one of yours its path, as right-click → **Copy Path** in Resources gives it <!-- check: verify that a Copy Path of an authored action pasted into Chord Action matches it in game --> |

| Trigger | The action |
| --- | --- |
| **Chord** | May fire only while the **Chord Action**'s action is triggered. While it is not, the action is refused outright |
| **Chord Blocker** | Is refused while the **Chord Action**'s action is triggered |

::: warning Chord Action is free text
A typo, or an empty row, matches nothing and nothing says so: a **Chord** then refuses its action for good, a **Chord Blocker** never blocks. The other action must also be bound in a live context; one nobody binds is never triggered.
:::

::: warning A Chord alone ignores its own key
A **Chord** with no other trigger beside it fires whenever the other action is triggered, key down or not. Put a **Pressed** (once per press) or a **Down** (while held) next to it. With **Pressed** and **Chord**, holding the chord's key alone makes the action **Ongoing**, which fires **Started**: wire **Triggered**, not **Started**.
:::

Shift + Space for a dodge, Space alone for a jump, in an editable copy of **Default Controls** (the copy is needed because the Jump binding changes):

| Binding | **Triggers** |
| --- | --- |
| **Key Binding** `key.jump` → `my_dodge` (new) | **Pressed**, **Chord** with **Chord Action** `es_sneak` |
| **Key Binding** `key.jump` → **Jump** (already there) | **Chord Blocker** with **Chord Action** `es_sneak` |

Without the blocker, Shift + Space would dodge and jump at once. The chord reads the other action as it stood this frame or, if that one has not been worked out yet, the frame before: chord on something held, like Shift, not on an action that triggers for a single frame.

## How Modifiers Run

| Order | |
| --- | --- |
| 1 | Each binding's modifiers, top to bottom, on that key's value |
| 2 | The keys' values combined by **Accumulation** |
| 3 | The action's modifiers, top to bottom, on the combined value |

After every modifier the value is cut down to the action's **Value Type**: a Digital or 1D action keeps X only, a 2D action X and Y. Order matters: a **Dead Zone** before a **Response Curve** feels different from one after it, and **Negate** with only X ticked does nothing after a **Swizzle** has moved the value to Y.

## The Modifiers

| Modifier | Rows (default) | What it does | Use it for |
| --- | --- | --- | --- |
| **Dead Zone** | **Dead Zone** 0.2, **Saturation** 1.0, **Shape** **Radial** | Below **Dead Zone** reads as nothing; between the two is stretched to 0–1; at or above **Saturation** reads as full | An axis that should ignore small movements. A key, 0 or 1, passes through unchanged |
| **Negate** | **Negate X**, **Negate Y**, **Negate Z**, all on | Flips the sign of each ticked axis | S backward on **Move** |
| **Response Curve** | **Curve X**, **Curve Y**, **Curve Z**: 1, from 0.01 to 10 | Raises each axis to its exponent, keeping the sign. 1 changes nothing. On a value from −1 to 1, above 1 makes small movements finer while full stays full. The mouse axes go past 1, so there above 1 makes fast movements faster | Mouse acceleration on **Look** |
| **Scalar** | **Scale X**, **Scale Y**, **Scale Z**: 1, from −100 to 100 | Multiplies each axis | Sensitivity, per axis |
| **Scale By Delta Time** | | Multiplies by the seconds since the last frame | An action whose value is a rate, per second. Rarely right for walking, which already happens per tick |
| **Smooth** | **Smoothing Speed** 10, from 0 to 100 | Chases the raw value instead of jumping to it: lower is smoother and slower. The same number feels the same at any frame rate. 0 jumps | A keyboard push that eases in and out like a stick, so a blend space does not pop from idle to walk |
| **Swizzle** | **Axis Order** **YXZ (swap X and Y)** | Reorders the axes | A and D onto **Move**'s Y; **Mouse Y** onto **Look**'s Y |

### Dead Zone Shapes

| **Shape** | |
| --- | --- |
| **Radial** | The axes together, by the value's length, then stretched. The default |
| **Axial** | Each axis on its own. Pushed diagonally, the value reads shorter than pushed straight |
| **Unscaled Radial** | The axes together: below **Dead Zone** nothing, above **Saturation** cut to it, in between unchanged |

### Swizzle Orders

| **Axis Order** | X, Y, Z become |
| --- | --- |
| **YXZ (swap X and Y)** | Y, X, Z |
| **ZYX (swap X and Z)** | Z, Y, X |
| **XZY (swap Y and Z)** | X, Z, Y |
| **YZX (X takes Y, Y takes Z, Z takes X)** | Y, Z, X |
| **ZXY (X takes Z, Y takes X, Z takes Y)** | Z, X, Y |

### Negate, Ticked

A **Negate** added with **+** flips all three axes. Every key gives its value on X, so all three flip a key whether the Negate comes before a **Swizzle** or after it. With only **Negate X** ticked (as Default Controls has it on S and D), it has to come first.

### Smooth Holds On

**Smooth** keeps its own value, per binding. Let go of a smoothed key and the value takes a moment to fall to zero: the action keeps triggering and the body keeps walking briefly. That is the stick feel it is for; on a button (**Digital (Bool)**) it only delays the release.

## Recipes

| You want | Do |
| --- | --- |
| Something on a long press | **Hold**. **One Shot** on for once, off for as long as it is held |
| A tap that is not a hold | **Tap** |
| Hold to charge, let go to release | **Hold And Release**; read **Elapsed Seconds** on **Triggered** |
| Minecraft's double tap: fires on the second press, holding it is fine | **Repeated Press** |
| A double tap of two quick taps, fired as the second comes up | **Repeated Tap** |
| Two keys together | **Pressed** (or **Down**) and **Chord** on the combined key; **Chord Blocker** on the same key's plain action |
| Repeat while held | **Pulse** |
| Only one of two keys needs holding | The **Hold** on that key's binding, not on the action |
| Mouse sensitivity | **Scalar** on the **Mouse X** and **Mouse Y** bindings |
| Inverted mouse Y | **Negate** on the **Mouse Y** binding |
| Opposite keys on one axis | **Cumulative** on the action, **Negate** on one key's binding |
| A key on the Y of a 2D action | **Swizzle** **YXZ** on its binding |

## Watching Triggers

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/trigger-hold.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/trigger-hold.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/trigger-hold.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/trigger-hold.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_prone</code> with <b>F3 + E</b> on, its <b>Player Input</b> lines in the corner: held, the line counts <code>Hold:…/0.30</code> while <code>ongoing</code>, turns <code>triggered</code> and the body lies down; let go, <code>completed</code> for a frame and it stands. Let go at 0.15 s, the line reads <code>canceled</code> for a frame and the body stays up.</figcaption>
</figure>

The debugger and **F3 + E** show what each trigger is counting:

| Trigger | Shows |
| --- | --- |
| **Hold** | `Hold:0.10/0.30`: held so far, of **Hold Time** |
| **Tap**, **Hold And Release** | `Held:0.12`: held so far |
| **Pressed** | `Pressed:Held`: still down, so it will not fire again until let go |
| **Released** | `Released:Held`: down, waiting to be let go |
| **Repeated Tap** | `Repeated Taps:1/2` |
| **Repeated Press** | `Repeated Presses:1/2` |
| **Pulse** | `Triggers:1/0, Interval:0.53/1.00`: pulses so far of **Repeat Limit**, how far to the next |

An action's own triggers are on its line in the **Player Input** section (`Triggers: …`); a binding's are on the binding's line in the **Input Context** section. See [Watching Input](./index.md#watching-input). `canceled` and `completed` last a single frame; after it, **F3 + E** drops the line (it lists only the actions doing something) and the debugger shows `none`.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The action never fires after adding a trigger | A **Chord** with an empty or mistyped **Chord Action** |
| A chorded action fires without its key | A **Chord** with no **Pressed** or **Down** beside it |
| The combination fires both actions | No **Chord Blocker** on the plain action |
| **Started** fires on a chord when only the chord key is pressed | **Pressed** + **Chord** is **Ongoing** while only the chord holds. Wire **Triggered** |
| A Down on the action does not make a held key fire sooner | The action's triggers only narrow the binding's |
| A press-and-hold double tap does nothing | **Repeated Tap** needs quick taps. Use **Repeated Press** |
| The end of a **Pulse** is never heard on **Completed** | It ends **Canceled** between pulses. Wire both |
| **Elapsed Seconds** is 0 on release | It is 0 on **Canceled** and **Completed**. Read it on **Triggered** (a **Hold And Release** triggers on the release frame) or keep it from the last **Ongoing** |
| **Negate** does nothing | Only **Negate X** ticked, after a **Swizzle** moved the value to Y |
| The body walks on after the key comes up | **Smooth** on the push |

Triggers and modifiers of your own are Java: [Triggers and Modifiers of Your Own](../java/input.md#triggers-and-modifiers-of-your-own).
