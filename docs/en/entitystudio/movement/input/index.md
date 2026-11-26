# Input

How a key the player presses becomes an event a script hears: the keys, the actions they feed, the components that take part, and the two rules that catch people out. The pages after this one go through each part.

| Page | Covers |
| --- | --- |
| [Input Actions](./input-actions.md) | The things a player can do, the built-in ones, and making your own |
| [Input Contexts](./input-contexts.md) | Which key feeds which action, Default Controls row by row, priorities, perspectives, taking the mouse buttons from Minecraft |
| [Triggers and Modifiers](./triggers-and-modifiers.md) | Holds, taps, double presses, chords; negating, swizzling, smoothing a value |
| [Input in Scripts](./input-in-scripts.md) | The **Input Action** entry, **Set Movement Input**, the view, the locks, the montage windows |

## From a Key to an Entry

```mermaid
flowchart LR
    K["Key"] --> B["Binding"]
    B --> A["Input Action"]
    A --> E["Event"]
    E --> S["Input Action entry"]
    S --> R["Request"]
```

| Stage | What happens | Set in |
| --- | --- | --- |
| Key | A key, a mouse button, or one of four mouse axes gives a number: 1 while a key is down, the mouse's movement for an axis | [Key Sources](./input-contexts.md#key-sources) |
| Binding | One row of a live Input Context: this key feeds this action. The binding's own triggers and modifiers run first, on this key alone | [Input Contexts](./input-contexts.md) |
| Input Action | The values of every key bound to it are combined, then the action's own modifiers and triggers run | [Input Actions](./input-actions.md) |
| Event | How the action's state changed since the last frame: **Started**, **Triggered**, **Ongoing**, **Canceled** or **Completed** | [Events](#events) |
| **Input Action** entry | A script's entry for that action runs the exit of each event that fired, with the action's **Value** | [Input in Scripts](./input-in-scripts.md) |
| Request | **Set Movement Input** in the entry writes what the press means (push forward, jump) into what the body asks for this tick | [Set Movement Input](./input-in-scripts.md#set-movement-input) |

## Events

Each frame an action ends up in one of three states: nothing, **Ongoing** (being watched, not yet met: a hold that has not reached its time) or **Triggered** (met). The event is the change from the last frame's state to this one's.

| Last frame | This frame | Event |
| --- | --- | --- |
| Nothing | Ongoing | **Started** |
| Nothing | Triggered | **Started**, then **Triggered**, both in the same frame |
| Ongoing | Ongoing | **Ongoing**, every frame |
| Ongoing | Triggered | **Triggered** |
| Ongoing | Nothing | **Canceled**: given up before it was met, a hold let go too early |
| Triggered | Triggered | **Triggered**, every frame |
| Triggered | Ongoing | **Ongoing** |
| Triggered | Nothing | **Completed**: it was met and has stopped, a held key let go |
| Nothing | Nothing | None: the entry does not run |

An action with no triggers anywhere is **Triggered** whenever its value is not zero. That is why a plain key bound to **Jump** fires **Started** and **Triggered** on the press, **Triggered** every frame it is held, and **Completed** on the release. Triggers change this; each one's events are on [Triggers and Modifiers](./triggers-and-modifiers.md#the-triggers).

## The Components

All of them are in **Add Component** → **Control**.

| Component | Rows | What it does |
| --- | --- | --- |
| **Player Input** | **Orient To Movement (Third Person)**, **Orient To Movement (First Person)**, **Finish Turns**, **Base Relative Movement**; see [Turning](../character-movement/turning.md) | Lets the player at the keyboard steer this body. It knows no keys: a Script's **Input Action** entries say what each action means. Adding it adds an **Input Context** and a **Controller** too. Needs **Character Movement** on its object or one above it |
| **Input Context** | **Input Context**, default **Default Controls** | Makes one context's keys live while the prefab is worn, and takes them away when it comes off. Several per object; see [Input Contexts](./input-contexts.md) |
| **Controller** | None; the Inspector shows a line saying what it is for | Holds where the body is aimed (for a player, their camera) and the two input locks. Nothing to set; scripts use it, see [The View](./input-in-scripts.md#the-view) and [Input Locks](./input-in-scripts.md#input-locks) |
| **Walk Forward** | **Speed**, default 0 | Walks the body straight ahead at **Speed** blocks a second with nobody steering: a test dummy, a moving prop. At 0 it asks for nothing. Never more than **Walk Speed**. Beside Player Input, their pushes add up, to no more than a full push |
| **Script** | **Script** | Holds the graph whose **Input Action** entries hear the actions. It has to be in a prefab that has Player Input |

## Two Rules

::: warning Input runs on one machine only
Keys are read, triggers run and **Input Action** entries fire only on the game of the player steering the body. Never on the server, never for an AI, never on another player's game watching you. The server is sent the request **Set Movement Input** wrote, never which keys were down; anything else the entry does stays on that game unless it calls the server itself. See [Reaching the Server](./input-in-scripts.md#reaching-the-server).
:::

::: warning Input runs every frame; movement runs every tick
Actions are evaluated once per rendered frame, so a tap shorter than a tick is not lost. The body moves 20 times a second and takes, each tick, the buttons pressed on any frame since the last tick and the push of the last frame. A key pressed and let go between two ticks still jumps. An entry's **Triggered** exit runs once per frame, not once per tick: something it adds up (a counter, a sound) goes faster at a higher frame rate.
:::

One more condition, easy to miss: **Input Action** entries run only while the prefab moves the body, that is worn as **Replace** with a **Character Movement**. Worn as **Skin** or **Additive**, Minecraft moves the player and the entries stay silent. See [Vanilla or ES Movement](../vanilla-and-es-movement.md).

While a screen is open (chat, the inventory, a menu), nothing triggers: an action that was triggering ends with **Completed**, one on its way ends with **Canceled**.

## The Mouse

| Your contexts | Who turns the view |
| --- | --- |
| Bind no mouse axis (Default Controls binds none) | Minecraft, as usual: sensitivity, smoothing and inverted Y all work |
| A live context binds the axis **Mouse X** or **Mouse Y** | Your script. Minecraft stops turning the player; the view turns only through **Add Control Rotation**. Bound and not wired, the camera stops |

How to wire it, and why not to use the other two axes for it: [Turning the View Yourself](./input-in-scripts.md#turning-the-view-yourself).

## What Is Built In

| | | Read |
| --- | --- | --- |
| Six actions every character has | **Move**, **Look**, **Jump**, **Sneak**, **Sprint**, **Toggle Flight** | [The Built-in Actions](./input-actions.md#the-built-in-actions) |
| Eight fighting actions | **Attack**, **Heavy Attack**, **Skill**, **Dodge**, **Block**, **Interact**, **Confirm**, **Cancel**, each pressing an ability input tag | [The Built-in Actions](./input-actions.md#the-built-in-actions) |
| One context, **Default Controls** (`es_default_controls`) | Move on W A S D, Jump and Toggle Flight on Space, Sneak on Shift, Sprint on Ctrl, all through Minecraft's own key mappings | [Default Controls, Row by Row](./input-contexts.md#default-controls-row-by-row) |
| Left unbound on purpose | **Look** and the eight fighting actions: no default is right for every game | [Your Own Keys](./input-contexts.md#your-own-keys) |

Built-ins are read-only. To change one, copy it (**Create Editable Copy**) and use the copy.

## Watching Input

<figure><img src="/assets/entitystudio/movement/input-debugger.webp" alt="The debugger window on my_character's Player Input while W and Space are held: Steering, steered from this client and its last request; This Client's Input, Third Person (Back), vanilla off for Break Block, Attack Entity and Swing At Nothing; Contexts Default Controls, my_keys and my_combat, each p=0 ×1 component; Actions with Jump Triggered (true) and Move Triggered (X=1.000 Y=0.000), the others none"><figcaption>The debugger on <code>my_character</code>'s <b>Player Input</b> while W and Space are held: <b>Move</b> and <b>Jump</b> triggered, the three contexts the body adds, and the clicks its <code>my_combat</code> context turns off.</figcaption></figure>

Open the [debugger](../../editor/debugger.md) on the body you steer and double-click a component:

| Component | Shows |
| --- | --- |
| **Player Input** | Whether this game steers the body and how many **Input Action** entries listen, counted entry by entry across every script (none is shown in red: the body is asked for nothing). Under **This Client's Input**: the perspective, `mouse taken` when a context binds a mouse axis, which Minecraft clicks are off. Every context added, highest priority first, with how many things added it (a component, a graph), dimmed when it is off in this perspective. Every action being evaluated: its event this frame, seconds, value, and what its own triggers say (`Hold:0.10/0.30`) |
| **Input Context** | The context this component names, whether it is live, its priority and **Live In**, and each binding: `live`, `masked by` another context, `held over` (went live with its key already down and waits for the release), `swallowed` (a binding with no action, taking its key from every context below), `action not found`, or `off in this perspective` |
| **Controller** | Where the body is aimed, and how many locks on walking and on the view are held on this game and on the server |

**F3 + E** shows a line for Player Input: how many scripts listen (`1 listening`, however many entries the script has), and the actions doing something right now.

The **Player Input** section follows the game's language and calls built-in actions and contexts by their names (**Move**, **Default Controls**); actions and contexts of your own appear by their file names (`my_keys`). The **Input Context** section is English only and uses ids (`es_move`).

## Not in ES

| | |
| --- | --- |
| Gamepads | No: keyboard and mouse only |
| Rebinding your own actions in Minecraft's Controls | Only through Minecraft's existing key mappings; a key of your own is a raw key, which the player cannot change. See [Key Sources](./input-contexts.md#key-sources) |
| An entry that runs once per tick instead of per frame | No: every **Input Action** entry runs per frame |

For Java (registering actions and contexts, triggers and modifiers of your own, input producers), see [Input in Java](../java/input.md).
