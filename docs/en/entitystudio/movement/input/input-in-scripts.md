# Input in Scripts

A key means nothing until a script says what it means. This page covers the **Input Action** entry where a script hears an action, **Set Movement Input** that turns it into movement, how anything else reaches the server, and the nodes for reading actions, the perspective, the view, the input locks and the montage windows that change input for a while.

All of them are in a Script's **Add Node** menu, most under **Input**. The Script has to be on a prefab that has **Player Input**.

## The Input Action Entry

<figure>
<img src="/assets/entitystudio/movement/input-entry-pins.webp" alt="The Input Action: Move entry selected: its five exits and four pins, and the graph's Inspector panel with its Input Action row, Move, under Options">
<figcaption>The entry <b>Input Action: Move</b>, selected: its five exits and four pins, and the graph's <b>Inspector</b> panel with its <b>Input Action</b> row under <b>Options</b>.</figcaption>
</figure>

Pick its action on the node's own **Input Action** row, or with the entry selected, on the **Input Action** row under **Options** in the graph's **Inspector** panel: click it, or drag an action from Resources. The node is then titled after it: **Input Action: Move**, **Input Action: my_dash**. With no action picked it never runs.

| Exit | Runs |
| --- | --- |
| **Started** | Once, as the action begins: a press. Also on a frame that goes straight to triggered, just before **Triggered** |
| **Triggered** | Every frame the action is met. The one for anything continuous: walking, holding a stance |
| **Ongoing** | Every frame the action is being watched but not met yet: a hold on its way |
| **Canceled** | Once, when it gave up before being met: a hold let go too early |
| **Completed** | Once, when it was met and has stopped: a held key let go |

| Pin | Type | Is |
| --- | --- | --- |
| **Value** | Taken from the action's **Value Type**: Boolean, Float, Vector 2D or Vector | What the action is worth this frame. **Move**'s wires straight into **Set Movement Input**'s **Move** |
| **Elapsed Seconds** | Float | How long the action has been going, ongoing and triggered together: a charge bar. On **Canceled** and **Completed**, how long that press lasted; 0 again from the next one |
| **Triggered Seconds** | Float | How long it has been triggered; less than **Elapsed Seconds** while a hold is still counting. On **Completed**, how long it triggered; on **Canceled**, 0, as it never did |
| **Perspective** | Perspective | The view the action fired in: **First Person**, **Third Person (Back)**, **Third Person (Front)**. Wire it into **Switch On View Perspective** |

When a frame fires **Started** and **Triggered** together, the **Started** chain runs to its end first, then the **Triggered** one. Which events each trigger gives is on [The Triggers](./triggers-and-modifiers.md#the-triggers).

### Where and When It Runs

| Condition | |
| --- | --- |
| The player's own game | Only on the game of the player steering the body. Never on the server, never on another player's game |
| A prefab with **Player Input** | The entry hears the **Player Input** in its own prefab |
| Worn as **Replace** | Only while the prefab moves the body: worn as **Replace**, with a **Character Movement**. Worn as **Skin** or **Additive**, the entries never run |
| A live context binds the action | An action no live context binds never fires |
| Per frame | Each rendered frame its action does something; a frame with nothing pressed runs nothing |

### Which Exit to Use

| You want | Wire |
| --- | --- |
| Something held: walking, a stance, aiming | **Triggered**, and nothing on the release: see [No Release Needed](#no-release-needed) |
| Something once per press: a dash, a jump sound, a montage | **Started**, or give the action a **Pressed** trigger and use **Triggered** |
| Something at the end of a press | **Completed** and **Canceled** both, unless the trigger can only end one way |
| A charge | **Ongoing** reads **Elapsed Seconds** for the bar; **Triggered** of a **Hold And Release** fires the charged move |

::: warning Triggered runs every frame
On an action with no trigger, **Triggered** runs every frame the key is down: a **Play Montage** there starts the montage again each frame. Use **Started**, or a **Pressed** trigger, for anything that should happen once.
:::

## Set Movement Input

<figure>
<img src="/assets/entitystudio/movement/set-movement-input.webp" alt="Set Movement Input (Character Input: Crouch, Descend) wired from a Sneak entry's Triggered, selected; the Inspector panel below with Mover, Input and the Fields checklist">
<figcaption><b>Set Movement Input (Character Input: Crouch, Descend)</b>, run by a <b>Sneak</b> entry's <b>Triggered</b>, selected: below, the graph's <b>Inspector</b> panel with <b>Mover</b>, <b>Input</b> and the <b>Fields</b> checklist, <b>Crouch</b> and <b>Descend</b> ticked.</figcaption>
</figure>

**Set Movement Input** writes fields of the movement request: what the body asks for this tick. It is the only thing a script does that reaches the server by itself.

| On the node or in the Inspector | Default | What it does |
| --- | --- | --- |
| **Mover** | **Every mover** | Narrows the **Input** list to what one kind of mover reads |
| **Input** | **Character Input** | Which part of the request: **Character Input** is what every character has; a mod can add more. Click the help beside it for what each field means and which movers read it |
| **Fields** | None ticked | In the Inspector only. Each ticked field becomes a pin on the node. Ticked is written, zero included; unticked is left alone. The title follows: **Set Movement Input (Character Input: Crouch, Descend)** |
| **Target** | The script's own body | Whose request to write: an object with a Player Input at or below it |

### The Fields of Character Input

| Field | Pin | Pin default | Several writes | What it asks for |
| --- | --- | --- | --- | --- |
| **Move** | Vector 2D | (0, 0) | Added up | The push: X forward, Y to the left, each from −1 to 1, measured from where the player looks. Cut to length 1, so diagonal is not faster. Wire **Move**'s **Value** straight in |
| **Velocity** | Vector | (0, 0, 0) | Last write wins | A velocity instead of a push, blocks a second, in world space. Replaces **Move** for the tick, and zero means stop, not nothing. Never faster than the current mode's top speed |
| **Orientation Intent** | Vector | (0, 0, 0) | Last write wins | Which way the body tries to face, as a direction in the world. Zero means deliberately do not turn. Wins over Player Input's **Orient To Movement** for the tick: a lock-on |
| **Control Rotation** | **Yaw**, **Pitch** | 0, 0 | Last write wins | Where the controller looks, which is what **Move** is measured from. Player Input states it from the camera every tick; set it only when forward should not mean "where I look" (a vehicle, a fixed camera). It does not move the camera |
| **Suggested Movement Mode** | Movement mode | None | Last write wins | A mode to be put into this tick. A request, not an order: the mode's rules still decide. A mode the body does not have is ignored, and the log says so once |
| **Jump** | Boolean | true | Held if anyone holds it | Held, not pressed: the movement takes the moment it goes down. Also up while swimming or flying |
| **Crouch** | Boolean | true | Held if anyone holds it | Minecraft's sneak: a crouch on the ground. Ignored while flying |
| **Sprint** | Boolean | true | Held if anyone holds it | Minecraft's sprint key: held while moving forward, it starts a sprint; letting go does not end it |
| **Descend** | Boolean | true | Held if anyone holds it | Down while swimming or flying: **Jump**'s opposite there |
| **Toggle Flight** | Boolean | true | Held if anyone holds it | Turns creative flight on or off, where the game allows flight. Holding it flips once. Where flight is not allowed it does nothing, and is not saved up for later |
| **Prone** | Boolean | true | Held if anyone holds it | Lying down: slower than a crouch, and it wins over one. Ignored while flying |

What each field does to the body: [Movement Modes](../character-movement/modes.md), [Jumps and Stances](../character-movement/stances-and-jumps.md), [Turning](../character-movement/turning.md).

| Rule | |
| --- | --- |
| A button pin starts at true | Tick **Jump** and leave the pin alone: while the node runs, Jump is held |
| A button pressed on any frame counts | A press shorter than a tick still jumps |
| A push or a level: the last frame's | **Move** is what the key said on the last frame before the tick, not a sum of the frames |
| Ticked means written | **Orientation Intent** ticked and unwired asks the body not to turn; **Control Rotation** unwired points forward at yaw 0; **Velocity** unwired stops the body |

### No Release Needed

The request is built from nothing every tick. A button nobody pressed this tick is up, a push nobody made is zero. Wire **Triggered** and nothing else: when the key comes up, the entry stops running, and the body stops asking.

### Where the Write Goes

| Set Movement Input runs in | **Target** | It lands | Counts |
| --- | --- | --- | --- |
| An **Input Action** entry of this body | Unwired | In this frame's part of the request | On the next tick |
| **Tick**, **Begin Play**, any other entry | Unwired | In what others ask of this body, kept until its next tick | On the copy that makes the body's request: the player's game for a player's body, the server for a body no player steers |
| Anywhere | Wired to another object | In what others ask of that body | As above |

So a server's script can steer a body no player rides: give it **Player Input** and **Set Movement Input** in its **Tick**. Written on the server for a player's body, it is never read.

If the body's mover reads nothing of the **Input** picked, the request carries it and nothing acts on it; the log says so once.

## Reaching the Server

An **Input Action** entry runs on the player's game only. What it writes with **Set Movement Input** goes up with the request every tick. Nothing else it does reaches the server.

```mermaid
flowchart LR
    E["Input Action entry"] --> M["Set Movement Input"]
    M --> Q["Request, every tick"]
    E --> C["Call Server RPC"]
    C --> S["Server RPC entry"]
    S --> W["Server does it"]
```

| In an **Input Action** entry | Reaches the server |
| --- | --- |
| **Set Movement Input** | By itself, with the request |
| A press of an action with **Input Tags** | The ability system hears the tag; see the abilities chapter |
| Anything else: a variable, damage, a layered move, a modifier | No. **Call Server RPC**, and do it in the **Server RPC** entry it calls |
| **Play Montage** | Plays on the player's game only. A player's own move plays here at once with a prediction key and is played again by the server under the same key, see [Example: a Dash](../moves/motion-warping.md#example-a-dash) |

<!-- check: link the scripting chapter's RPC page (Call Server RPC, Server RPC) once it exists -->

::: warning A layered move in an Input Action entry does nothing
**Queue Layered Move** and **Queue Movement Modifier** run on the server only, and so do **Cancel Modifier From Handle**, **Cancel Movement Effects** and **Schedule Instant Movement Effect As Authority**. In an **Input Action** entry they do nothing, and the log says once: `… ran in a script on a client and did nothing there`. Queue them in a **Server RPC** entry, and do not use them for the player's own dash at all: see [Which Side Queues It](../moves/index.md#which-side-queues-it).
:::

## Reading Actions

| Node | Pins | Gives |
| --- | --- | --- |
| **Get Action Value** | **Target**; the action in the Inspector | **Value**, typed from the action, and **Magnitude**, its length. Whatever the action is doing: a hold halfway through has a value. For asking about another action inside an entry: on **Jump** triggered, is **Sprint** held? |
| **Get Action Elapsed Seconds** | **Target** (the Player Input), **Action** | How long that action has been going, ongoing and triggered together; 0 for one doing nothing |
| **Get Action Triggered Seconds** | **Target**, **Action** | How long it has been triggered; 0 for one not firing |

They read the player's own game. On the server, and for an action no live context binds, the value is false or zero and the seconds 0.

## Perspective

| Node | Pins | Does |
| --- | --- | --- |
| **Get View Perspective** | None | The view this game looks through: **First Person**, **Third Person (Back)**, **Third Person (Front)**, or **None** where there is no camera (the server) |
| **Switch On View Perspective** | **Perspective**: unwired, this game's | Runs one exit: **First Person**, **Third Person Back**, **Third Person Front** or **None**. For "either third-person view", wire both into the same node |

These are for one handler that does different things in each view. To keep a key out of a view altogether, set its context's **Live In** instead, see [Live In](./input-contexts.md#live-in). Never decide on them anything the server has to agree with: the server has no view. The **None** exit is there so a server-side run does not take a first-person branch.

## Contexts From a Script

| Node | Pins | Does |
| --- | --- | --- |
| **Add Mapping Context** | **Mapping Context**; **Ignore All Pressed Keys Until Release**, on | Makes a context live for the player, until removed. Its **Priority** decides against the others |
| **Remove Mapping Context** | The same | Takes back one of the times it was added. Removing one never added does nothing |

| Rule | |
| --- | --- |
| The player's game only | They act only on the game of the player steering the script's body. On the server, or another player's game, they do nothing; run them from an **Input Action** entry, **Begin Play**, or a **Client RPC** |
| Counted | Added twice, it needs removing twice |
| Yours to undo | Taking the prefab off does not remove them; leaving the world does |
| **Ignore All Pressed Keys Until Release** | On: a key already down as the change happens means nothing to an on/off action until it is let go, so the click that ended an aim is not also a swing. Off: a key held through the change acts at once |

The other ways to make a context live are on [Making a Context Live](./input-contexts.md#making-a-context-live).

## The View

The **Controller** holds where the body is aimed: for a player, their camera.

| Node | Pins | Does |
| --- | --- | --- |
| **Get Control Rotation** | **Target** | Where the body looks, in degrees: X pitch (negative looking up), Y yaw (0 looks south, 90 west), Z 0. Not the way the body faces; the two differ whenever it strafes |
| **Set Control Rotation** | **Target**, **New Rotation** (X pitch, held within ±90; Y yaw) | Points the view outright: a cutscene's framing, a snap onto a target. Not stopped by the look lock. It takes effect where it runs: on the player's game it turns their view, on the server it aims a mob |
| **Add Control Rotation** | **Target**, **Look** (X sideways, Y up and down) | Turns the view by **Look**, in Minecraft's mouse units (0.15° each), so **Look**'s value wires straight in. From the body's own **Input Action** entry it is spent at the end of that frame; from anywhere else at once. Stopped by the look lock. Its pitch is held within the camera's limits, see [Pitch Limits](../camera/camera-component.md#pitch-limits) |

**Target**: the Controller, or an object with one at or below it. Unwired, the script's own object, the same way.

### Turning the View Yourself

Bind the mouse and the view turns only when your script turns it: for a sensitivity curve of your own, the camera's **Pitch Min** and **Pitch Max**, or a view only some keys may turn.

1. Make the Input Context `my_look` with two bindings, both **Key Source** **Axis**:

   | **Key** | **Action** | **Modifiers** |
   | --- | --- | --- |
   | **Mouse X** | **Look** (`es_look`) | None |
   | **Mouse Y** | **Look** (`es_look`) | **Swizzle**, **YXZ (swap X and Y)** |

2. On `my_character`'s root, one more **Input Context** component, set to `my_look`.
3. In `my_controls`: an **Input Action** entry for **Look**, **Triggered** → **Add Control Rotation**, its **Value** into **Look**.

The view now turns as Minecraft's does: the mouse axes already carry the player's sensitivity, smoothing and inverted Y. A **Scalar** on the bindings changes the sensitivity, a **Response Curve** adds acceleration. <!-- check: verify in game that with my_look the view turns exactly as without it, and that the camera's Pitch Min / Max now apply -->

::: warning Bound and not wired, the camera stops
While `my_look` is live, Minecraft does not turn the view at all. A missing **Add Control Rotation**, or one the look lock holds, leaves the camera still. And do not bind **View Turned Yaw** or **View Turned Pitch** to **Look** for this: they report the turn the view made, so feeding them back into **Add Control Rotation** makes the view run on after the mouse stops.
:::

## Input Locks

Locks stop the body walking, or the view turning, for a while: a stun, a cutscene, a channelled spell.

| Node | Pins | Does |
| --- | --- | --- |
| **Set Ignore Move Input** | **New Move Input** | True takes a lock on walking, false gives one back. Walking only: **Move** and **Velocity** are taken out of the request, but the body can still jump and still be aimed |
| **Reset Ignore Move Input** | | Frees every lock on walking, however many were taken |
| **Is Move Input Ignored** | | Whether anything holds one |
| **Set Ignore Look Input** | **New Look Input** | The same for the view: the mouse and **Add Control Rotation** stop turning it. **Set Control Rotation** still works |
| **Reset Ignore Look Input**, **Is Look Input Ignored** | | As for walking |
| **Reset Ignore Input Flags** | | Frees both, whoever took them: for the end of something that owns the whole screen |
| **Client Ignore Move Input**, **Client Ignore Look Input** | **Ignore** | From the server: the lock is taken on the game of the player whose body it is; for any other body, at once. Returns whether it was taken or sent |
| **Client Reset Ignore Input Flags** | | Frees both, there |

| Rule | |
| --- | --- |
| Locks stack | Each one taken needs its own release, so two things holding the controls at once do not free each other |
| Where it counts | A player's walk and view are made on their own game. A lock taken in a server's script (a **Server RPC** entry, an ability on the server) on a player's controller stops nothing: use the **Client** forms |
| A lock never given back | Leaves the body stuck. `/es lock reset` frees the player who types it; `/es lock move true`, `/es lock look false` and so on take or give one, sent to their game. Switching the Controller off frees every lock |
| Each body its own | Locking a rider does not lock what they ride |

The Controller's debugger shows how many of each are held, on this game and on the server, see [Watching Input](./index.md#watching-input).

## Windows in a Montage

Two notify windows change input for a span of a clip or montage. Add them as any notify, see [Notifies](../../animation/clips/notifies.md#combat-and-gameplay-windows).

**Input Context Window**: a context added to the player's keys while the playhead is inside.

| Row | Default | What it does |
| --- | --- | --- |
| **Input Context** | None | The context added at the start of the window and taken away at its end. Its **Priority** decides: a key it binds is not seen by any context below it, so a binding with no action swallows a key for the span |
| **Ignore Held Keys** | On | A key already down as the window opens or closes means nothing to an on/off action until let go: the key that started the move is not also an action of the context it opens |

It acts on the player's own game, for the body they steer, and nowhere else. For an AI, or for what the body may do whoever steers it, use the lock below. The bar shows the context's name.

**Input Lock Window**: parts of the request held back while the playhead is inside, whoever makes them.

| Row | Default | What it does |
| --- | --- | --- |
| **Locked** | **Move**, **Velocity**, **Jump**, **Crouch** | What the body may not do: a checklist of the request's fields (**Move**, **Velocity**, **Suggested Movement Mode**, **Jump**, **Crouch**, **Sprint**, **Descend**, **Toggle Flight**, **Prone**, and any a mod adds). Taken out of every request, a player's keys and an AI's path alike. Walking is two rows: **Move** is the keys' push, **Velocity** what a path follower asks with |
| **Move Ends It After** | Off | Once the window has been passed in full, the first request to move ends the move: the ability playing the montage ends, or a montage no ability plays stops with its own blend out. Walking out of the tail of a swing, with no script |
| **Steered By** | **Anyone** | Which bodies it holds: **Anyone**, **Player** (a body a player steers), **Not Player** (a mob, a boss) |

A **Jump** or **Toggle Flight** held through the window waits for the key to come up before it counts again. **Orientation Intent** and **Control Rotation** cannot be locked; turning in a window is the **Turn Window**'s job. The bar reads what is locked (`move · jump`), with `→` when **Move Ends It After** is on.

## Pitfalls

| Symptom | Cause |
| --- | --- |
| No entry runs, the body stands still | No entry listens (the Player Input debugger says so in red); the prefab is worn as **Skin** or **Additive**; or no live context binds the action |
| The body stands still with the entry running | **Set Movement Input** has no field ticked; or **Velocity** is ticked and unwired, which asks for a stop |
| The body walks toward the south whatever the camera does | **Control Rotation** is ticked and unwired: yaw 0 |
| The body never turns | **Orientation Intent** is ticked and unwired: zero means do not turn |
| A dash or a damage call does nothing on the server | The entry runs on the player's game. **Call Server RPC**; for the player's own dash, a predicted montage |
| A montage restarts every frame | Played from **Triggered** of an action with no trigger. Use **Started** |
| The camera froze | A live context binds **Mouse X** or **Mouse Y** and **Look** is not wired into **Add Control Rotation**, or a look lock is held |
| A lock from an ability does nothing to the player | Taken on the server. Use **Client Ignore Move Input** |
| Keys stay live after the prefab came off | **Add Mapping Context** with no **Remove Mapping Context** |
| A server **Tick** steering the player does nothing | **Set Movement Input** for a player's body counts only on that player's game |

In Java, the same from code: [Hearing Actions](../java/input.md#hearing-actions), [Writing the Request](../java/input.md#writing-the-request), [Locks](../java/input.md#locks).
