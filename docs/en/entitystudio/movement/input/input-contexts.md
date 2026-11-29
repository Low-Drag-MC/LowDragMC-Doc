# Input Contexts

An **Input Context** says which key feeds which [Input Action](./input-actions.md) while it is live. Contexts stack: a character's own keys, a weapon's, an aiming mode's, each live while its prefab is worn or its script wants it. This page goes through **Default Controls** row by row, every row of a context, the three kinds of key, how two contexts share a key, and how to take the mouse buttons from Minecraft.

Make one as you make an action: **Resources** → **Input** → **Input Context**, your own folder, right-click → **Add a New Resource**, rename it, double-click to open it in a tab, **Save**. The tab works as on [Making One](./input-actions.md#making-one).

## Default Controls, Row by Row

<figure>
<img src="/assets/entitystudio/movement/default-controls.webp" alt="Default Controls open read-only, the S and D bindings unfolded with their modifiers, Suppress Vanilla all unticked">
<figcaption><b>Default Controls</b>, read-only, the second binding (S) and the fourth (D) unfolded. The <b>Action</b> row shows <b>Move</b>.</figcaption>
</figure>

**Default Controls** (`es_default_controls`), in the **registered** folder, is what a new **Input Context** component names. **Priority** 0, **Live In** **Any**, nothing suppressed, eight bindings, every one a **Key Binding**:

| Key | **Key** row | **Action** | **Modifiers** | Gives |
| --- | --- | --- | --- | --- |
| W | Walk Forwards (`key.forward`) | **Move** | None | (1, 0) |
| S | Walk Backwards (`key.back`) | **Move** | **Negate**, X only | (−1, 0) |
| A | Strafe Left (`key.left`) | **Move** | **Swizzle**, **YXZ (swap X and Y)** | (0, 1) |
| D | Strafe Right (`key.right`) | **Move** | **Negate**, X only, then **Swizzle**, **YXZ (swap X and Y)** | (0, −1) |
| Space | Jump (`key.jump`) | **Jump** | None | true |
| Space | Jump (`key.jump`) | **Toggle Flight** | None | true; the action's **Repeated Press** decides when it fires |
| Shift | Sneak (`key.sneak`) | **Sneak** | None | true |
| Ctrl | Sprint (`key.sprint`) | **Sprint** | None | true |

How four keys make one 2D value:

| Step | |
| --- | --- |
| Every key gives 1, on X | So without modifiers all four would push forward |
| S is negated | −1 on X: backward |
| A is swizzled | **YXZ** swaps X and Y: the 1 moves to Y, to the left |
| D is negated, then swizzled | −1 on X, then moved to Y: to the right. The other order would move the 1 to Y first and then negate the empty X, so D would push left like A |
| **Move** is **Cumulative** | The four are added: W and A held give (1, 1), W and S give 0 |

A push longer than 1, such as (1, 1), is cut to length 1 when the body takes it, so walking diagonally is not faster.

These are Minecraft's own key mappings, so a player who moved Walk Forwards to another key in Controls walks with that key here too.

## Every Row

| Row | Default | What it does |
| --- | --- | --- |
| **Priority** | 0 | Of two live contexts that bind the same key, the higher takes it and the lower does not see it at all; at equal priority, the one added first keeps it. Only between contexts; within one, a key feeds every action it is bound to. See [Sharing a Key](#sharing-a-key) |
| **Live In** | **Any** | **Any**, **First Person**, or **Third Person** (either view **F5** gives behind or in front). A context that is not live binds nothing and suppresses nothing: its keys go to a lower context, or back to Minecraft. See [Live In](#live-in) |
| **Bindings** | Empty | Which key feeds which action. The **+** adds a row with no key and no action |
| **Suppress Vanilla** | All off | What Minecraft's mouse clicks stop doing while this context is live. See [Left and Right Clicks](#left-and-right-clicks) |

### A Binding

Each row of **Bindings** is a binding, titled by its key and its action as the player knows them: **Space → Jump**, **C → my_prone**. A **Key Binding** is titled by the key it is on now, so a player's rebind in Controls shows there too. A row with no key and no action yet reads **Binding**.

| Row | Default | What it does |
| --- | --- | --- |
| **Key Source** | **Key Binding** | Which kind of key, see [Key Sources](#key-sources). Changing it clears the **Key**: pick one of the new kind below. Until you do, the row has no key and takes none from a lower context |
| **Key** | Empty | The key. Type to search by name or by id: `walk` finds Walk Forwards (`key.forward`). The list shows the name with the id after it |
| **Action** | None | The action it feeds: click to pick, or drag one from Resources. Left empty, the key does nothing, and no context below this one sees it either |
| **Triggers** | Empty | When this key alone counts: a **Hold** here makes only this key need holding. Run before the action's own. The **+** adds a **Pressed** |
| **Modifiers** | Empty | Shaping for this key alone, before the action's own: what lets S negate and A swizzle while both feed **Move**. The **+** adds a **Negate**, all three axes ticked |

Changing the action of a binding keeps its triggers and modifiers.

## Key Sources

| **Key Source** | The **Key** is | The player can rebind it | Notes |
| --- | --- | --- | --- |
| **Key Binding** | One of Minecraft's key mappings, by name: `key.jump`, `key.attack`. Every mod's mappings are in the list too | Yes, in Controls, with Minecraft's conflict warnings | Minecraft still does whatever else it does with that key: bound to `key.drop`, the key still drops the held item too. Only the mouse clicks can be stopped, with **Suppress Vanilla** |
| **Raw Key** | A physical key or button by its name: `key.keyboard.c`, `key.mouse.left` | No | Minecraft's own use of that key goes on beside it. Reads as up while a screen is open, so typing in chat presses nothing |
| **Axis** | One of the four axes below | No | |

::: info Your own action cannot get a key the player rebinds
A key mapping has to exist when the game starts, before any asset is read, so an action you make in the editor can only use a **Raw Key**, or one of the key mappings Minecraft and the installed mods already have. A key of its own that shows in Controls takes a few lines of Java: [Keys the Player Can Rebind](../java/input.md#keys-the-player-can-rebind).
:::

## The Four Axes

| **Key** | Id | Its value, each frame | For |
| --- | --- | --- | --- |
| **Mouse X** | `mouse.x` | How far the mouse asks the view to turn sideways, in Minecraft's mouse units, after the player's sensitivity, smoothing and inverted Y | Turning the view yourself. Bound in a live context, it takes the view from Minecraft |
| **Mouse Y** | `mouse.y` | The same, up and down | As **Mouse X** |
| **View Turned Yaw** | `view.turned_yaw` | How far the view actually turned sideways since the last frame, in degrees: a result, not a request | Reacting to the view moving, while Minecraft still turns it: a lean, a flick to dodge |
| **View Turned Pitch** | `view.turned_pitch` | The same, up and down | As **View Turned Yaw** |

Every axis gives its value on X. Bound to the Y of a 2D action (**Look**'s up and down), it needs a **Swizzle**, **YXZ**.

::: warning Mouse axes take the camera
While a live context binds **Mouse X** or **Mouse Y**, Minecraft stops turning the player: the view turns only through **Add Control Rotation**. Bind them and wire nothing, and the camera stops. Do not wire the **View Turned** axes into **Add Control Rotation**: the turn feeds back into itself and the view keeps going after the mouse stops. See [Turning the View Yourself](./input-in-scripts.md#turning-the-view-yourself).
:::

## Making a Context Live

| Way | Live | Notes |
| --- | --- | --- |
| An **Input Context** component | While the prefab is worn by the player and the component runs | Several per object. Two components naming the same context bind it once, and taking one away leaves the other's keys. A new component names **Default Controls** |
| **Add Mapping Context**, **Remove Mapping Context** | From the moment a script adds it until it removes it | On the player's own game only. Counted: added twice, removed twice. Not removed when the prefab comes off: remove it yourself. Gone when the player leaves the world. See [Contexts From a Script](./input-in-scripts.md#contexts-from-a-script) |
| An **Input Context Window** in a clip or montage | While the playhead is inside the window | See [Windows in a Montage](./input-in-scripts.md#windows-in-a-montage) |

Only the player's own body counts: an **Input Context** component on a mob, on a horse, on anything but a prefab the player wears, binds nothing. It works however the prefab is worn, but the **Input Action** entries that hear the keys run only while it is worn as **Replace**, see [Two Rules](./index.md#two-rules).

## Sharing a Key

```mermaid
flowchart LR
    H["Highest priority"] --> M["Next"]
    M --> L["Lowest"]
    L --> V["Minecraft"]
```

Contexts are given their keys highest **Priority** first. The first live context that binds a key keeps it.

| Case | Result |
| --- | --- |
| Two live contexts bind the same key | The higher **Priority** takes it. The lower one's binding of that key does nothing, whatever action it feeds (the Input Context debugger says `masked by`) |
| One context binds a key to two actions | Both get it. Default Controls puts Space on **Jump** and on **Toggle Flight** |
| The same physical key, two sources | The same key: a **Key Binding** counts as the key it is on now. A **Raw Key** `key.keyboard.space` masks the **Key Binding** `key.jump` while Jump is on Space, and the other way round. Rebound in Controls, the binding is its new key's |
| The higher context is not live in this perspective | It masks nothing; the lower one gets the key |
| A binding has no action | It swallows the key: taken from every context below, and nothing fires. On purpose, with no warning; the Input Context debugger says `swallowed`. With a high **Priority**, this is how a context blocks a key |
| A binding's action cannot be found | The key is still taken from every context below it, and the log says so once. The Input Context debugger says `action not found` |
| Two contexts with the same **Priority** bind one key | The one that went live first keeps it. Two that go live together: **Input Context** components before contexts a script added, each in the order they come. Different priorities say it outright |

A context that overlays the default one (aiming, riding, a menu) gets a higher **Priority** and binds only the keys it changes: every other key falls through to the contexts below.

## Your Own Keys

The actions of this chapter live in a context of your own, `my_keys`, beside Default Controls:

1. Make the Input Context `my_keys`. Leave **Priority** 0 and **Live In** **Any**.
2. Under **Bindings**, **+** once per row, and set **Key Source** **Raw Key**:

   | **Key** | **Action** | Used on |
   | --- | --- | --- |
   | `key.keyboard.c` | `my_prone` | [Jumps and Stances](../character-movement/stances-and-jumps.md) |
   | `key.keyboard.v` | `my_dash` | [Example: a Dash](../moves/motion-warping.md#example-a-dash) |
   | `key.mouse.right` | `my_aim` | [Example: Slow While Aiming](../moves/modifiers.md#example-slow-while-aiming) |
   | `key.keyboard.g` | `my_wall` | [Platforms, Gravity and Up](../character-movement/platforms-and-gravity.md) |

3. **Save**.
4. Open `my_character`, select the root object, **Add Component** → **Input Context**, and set its **Input Context** row to `my_keys`. The first Input Context stays on **Default Controls**.

Add each binding when you reach the page that needs it; an action that does not exist yet cannot be picked.

| Key | In Minecraft's default controls |
| --- | --- |
| V, G | Free |
| C | Save Hotbar Activator, which does something only together with a number key, in creative |
| Right button | Use Item / Place Block: it still does that while you aim, unless a context ticks the right-click rows of [Suppress Vanilla](#left-and-right-clicks) |

A player who moves one of Minecraft's keys that Default Controls binds (Jump, Sneak, Sprint, the walk keys) onto C, V or G has two contexts binding one key: only one of them gets it, see [Sharing a Key](#sharing-a-key).

<!-- check: verify in the Key picker that the raw key list offers key.mouse.right and key.keyboard.g under these names -->

## Left and Right Clicks

Binding a mouse button to an action does not stop what Minecraft does with the click: with `key.mouse.left` on **Attack** alone, the click presses **Attack** and still breaks the block. Tick what the context should stop under **Suppress Vanilla**:

| **Suppress Vanilla** | Stops |
| --- | --- |
| **Break Block (left click a block)** | Starting, and going on, breaking the block under the crosshair |
| **Attack Entity (left click a mob)** | Minecraft's melee hit, its damage and knockback |
| **Swing At Nothing (left click air)** | The empty swing |
| **Use Block (right click a block)** | Opening the block, placing against it, and using the held item at a block: Minecraft tries the block first and falls through to the item |
| **Interact With Entity (right click a mob)** | Mounting, trading, feeding, leashing |
| **Use Item (right click air)** | Eating, drinking, drawing a bow, throwing |
| **Pick Block (middle click)** | Creative's pick block |

| Rule | |
| --- | --- |
| Before anything is sent | A stopped click never reaches the server, and the arm does not swing |
| Only the click that starts something | An interaction already under way when the context goes live (a bow being drawn) finishes on release |
| Only while the context is live | A context with **Live In** **Third Person** stops nothing in first person: the clicks are Minecraft's again |
| Pressing **F5** | Changes which contexts are live. An action held at that moment that loses its binding ends with **Canceled** or **Completed** |

### Example: the Left Click in Third Person

`my_character`'s left click becomes **Attack** behind the shoulder and stays Minecraft's in first person.

1. Make the Input Context `my_combat`. **Live In**: **Third Person**.
2. **Bindings** → **+**: **Key Source** **Raw Key**, **Key** `key.mouse.left`, **Action** **Attack** (`es_attack`).
3. **Suppress Vanilla**: tick **Break Block (left click a block)**, **Attack Entity (left click a mob)** and **Swing At Nothing (left click air)**. **Save**.
4. On `my_character`'s root, one more **Input Context** component, set to `my_combat`.

In third person a left click now breaks nothing and swings nothing; it presses **Attack**, which presses the input tag `input.attack`. Press **F5** into first person and the left button mines again.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/context-left-click.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/context-left-click.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/context-left-click.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/context-left-click.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>In the game with <b>F3 + E</b> on, its <b>Player Input</b> lines in the corner. Third person: the left button held on a plank reads <code>Attack  Triggered</code>, and the plank stays. First person, where <code>my_combat</code> is off: the same click breaks it.</figcaption>
</figure>

<!-- check: seen in game for a block: in third person no break, no swing, es_attack triggered; in first person broken. Attack Entity and Swing At Nothing were not tried on their own -->

What the click does next is yours: an ability granted with `input.attack` (see [Granting and Activation](../../gameplay/abilities/granting-and-activation.md#input-tags), and [Your First Ability](../../gameplay/first-ability.md) for the whole swing), or an **Input Action** entry for **Attack** that plays a montage, see [Playing a Montage](../../animation/montages/playing.md).

## Live In

| **Live In** | Live while the player looks through |
| --- | --- |
| **Any** | Any view |
| **First Person** | The eyes |
| **Third Person** | Behind the body, or in front of it looking back |

The perspective is the player's own, read on their game. One context for one perspective is the whole tool: its keys and its suppression both follow it, so they cannot disagree. A script that does one thing in each perspective, rather than nothing in one, reads the **Perspective** pin instead, see [Perspective](./input-in-scripts.md#perspective). The rest of what follows the perspective (the camera, what is drawn, which way the body faces) is on [First and Third Person](../camera/first-and-third-person.md#movement-and-input).

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A key does nothing | A higher-priority live context binds the same key; or the binding has no action; or the context is not live in this perspective. The Input Context debugger names which |
| A key fires two actions you meant as one or the other | Both bindings are in one context: within a context a key feeds every action bound to it, a **Raw Key** and the **Key Binding** on the same key too. Use a [Chord Blocker](./triggers-and-modifiers.md#chord-and-chord-blocker), or move one into a context of its own |
| The left click still breaks blocks | Binding a mouse button stops nothing by itself: tick **Suppress Vanilla** |
| The left click is Minecraft's in first person | **Live In** is **Third Person**, as intended. Use **Any** to take it in both |
| The camera stopped turning | A live context binds **Mouse X** or **Mouse Y** and nothing wires **Look** into **Add Control Rotation** |
| Your change to Default Controls did nothing | It is read-only. **Create Editable Copy**, then point the **Input Context** component at the copy |
| Keys stay bound after the prefab came off | They were added by **Add Mapping Context**, which only **Remove Mapping Context** undoes |
| A binding stays deaf right after it went live | Its key was already down as it went live, and its action is **Digital (Bool)**: it waits for the key to come up (the debugger says `held over`). On purpose, so the click that closed an aim does not also swing |

In Java: [Input Contexts](../java/input.md#input-contexts) and [Contexts at Run Time](../java/input.md#contexts-at-run-time).
