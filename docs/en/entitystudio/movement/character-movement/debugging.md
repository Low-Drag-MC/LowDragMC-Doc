# Debugging Movement

How to see what a body's movement is doing while the game runs: which mode it is in and what may take it out, how fast it goes against how fast it may, what it was asked, what is carrying it, and how often the server has had to correct the player's game. The debugger itself is described on [Debugger](../../editor/debugger.md); this page covers what it shows of movement, the commands, and a table of common symptoms.

## Where to Look

| Tool | Shows | Use it for |
| --- | --- | --- |
| The debugger: `/es debugger`, or **Runtime** while simulating | The **Character Movement** component's **Mover** and **Character Mover** sections; **Player Input** has its own | "Why does the body do that?" with the numbers in front of you |
| **F3 + E** | The same lines, on a card at the right of the screen, for you and the body under your crosshair | A look without opening anything |
| `/es movelog true` | Each correction written to the log, with what the two sides disagreed about first | A player who keeps being pulled back |
| `/es status` | What a body wears, which mover moves it and the id of its mode (`es:walking`), which way it faces | "Is my prefab even driving this body?" |
| **F3 + B** | Every entity's box, which for a body with a **Body Shape** is that box; **F3 + V** steps through the extra outlines ES adds, warp targets among them | Checking the box shrinks in a crouch, or where a warp target is |

The debugger and **F3 + E** need a singleplayer world or operator permission; without it, the chat says `[es] the debugger needs a singleplayer world or operator permission`. What they show is the server's view, read five times a second; one line, marked `this client`, is the player's own game.

## Opening It

1. `/es debugger`, or the **Runtime** tab during a [simulation](../../editor/simulation.md).
2. Unfold your body down to the object that carries **Character Movement** (on `my_character`, the root object).
3. Double-click **Character Movement**. Its tab shows the **Mover** section, then the **Character Mover** section.

The debugger is a window of its own beside the game. Its **Character Movement** tab at three moments:

<figure><img src="/assets/entitystudio/movement/movement-debugger-walk.webp" alt="The debugger's Character Movement tab while walking: Mode Walking, Motion speed 4.32 max 4.32, Input move 0.00, 0.00, 1.00 directional intent, held Look, Tapped"><figcaption>Walking: <code>speed 4.32</code>, the top speed reached, and the push under <b>Input</b>.</figcaption></figure>

<figure><img src="/assets/entitystudio/movement/movement-debugger-jump.webp" alt="The debugger's Character Movement tab mid-jump: Mode Falling, from Walking 6 ticks ago [requested], the leave-by rules of falling"><figcaption>A jump: <code>Mode  Falling</code>, <code>from Walking</code>, and the rules that may take it out of falling.</figcaption></figure>

<figure><img src="/assets/entitystudio/movement/movement-debugger-swim.webp" alt="The debugger's Character Movement tab in water: Mode Swimming, the stance and box lines, the fluid line with eyes under"><figcaption>In a pool: <code>Mode  Swimming</code>, the <code>stance</code> and <code>box</code> lines (<code>swimming</code> and the swimming row only while it sprints under water), and the <code>fluid</code> line under <b>World</b>.</figcaption></figure>

::: info Names and ids
The **Mover**, **Character Mover** and **Player Input** sections follow the game's language, and name modes, rules, held buttons and built-in actions as the editor does (**Walking**, **Leave Ground**, **Jump**). What the **World** and **State** blocks, the layered moves, modifiers and tags list is English and by id (`es:turn_override`, `mover.is_in_air`); only their headings follow the language.
:::

## The Mover Section

Lines are white, grey when they say nothing is happening, light blue when something extra is at work (a layered move, a modifier, a correction), red when something is wrong.

### The Top Lines

| Line | Means |
| --- | --- |
| `[observing]` (red) | This mover moves nothing: something else drives the body, and this one only watches it |
| `server: authority, simulated here` | The server moves the body by itself: a mob, a body nobody steers |
| `server: authority, steered by client requests` | A player steers it, and the server runs their requests. `, 3 queued`: requests waiting their turn. `, gone quiet`: requests have stopped coming |
| `this client: autonomous, never corrected` | Your game moves this body ahead of the server, and the two have always agreed |
| `this client: autonomous, corrected 4× (0.31 blocks) — /es movelog true says why` | The server corrected your game 4 times, by 0.31 blocks in all. See [Corrections](#corrections) |
| `; 2 late shove(s) replayed (0.20 blocks)` | Pushes the server gave the body on ticks your game had already run, fitted in by a replay: not a disagreement |
| `this client: simulated` | Your game only draws this body from the server's ticks: another player's, or a mob |

### Mode

| Line | Means |
| --- | --- |
| `Mode  Walking` | The mode now, by its name |
| `from Falling, 12 ticks ago` | The mode before, and how long ago it changed |
| `[requested]` | The mode was entered at the movement's own request (**Queue Next Mode**, an instant effect, a layered move's preferred mode), not by the modes' rules |
| `modes: …` | Every mode this body has |
| `leaves by: …` | The rules that may take it out of this mode, in the order they are asked; `(global)` for rules that hold in every mode |

What the modes and rules are: [Movement Modes](./modes.md).

### Motion

| Line | Means |
| --- | --- |
| `speed 4.32  max 4.32  vertical 0.00` | Speed along the ground, the mode's top speed, and speed along the up. Light blue when the body goes faster than its top speed: a layered move, a modifier or a push is carrying it |
| `velocity …` | Blocks per second, world axes |
| `intent …` | Which way the body decided it is trying to go |
| `facing … pitch … roll …` | Where it faces, degrees |
| `turning …  pitch …  roll … °/s` | How fast it turns, yaw first as on the `facing` line. Only while it turns. See [Turning](./turning.md) |

### World

What the movement sampled about the world for this tick, and where the body stands in it.

| Line | Means |
| --- | --- |
| `at` | Where the body is |
| `stance` | `standing`, `crouching`, `prone`, `swimming` (flat, sprinting under water; wading is `standing`) or `gliding` |
| `box` | Which **Body Shape** box it wears: `standing`, or the tag of its row. See [Body Shape](./body-shape.md) |
| `base`, `on it at`, `base captured`, `carried`, `base speed` | The platform it stands on, where on it, how far it was carried this tick and after the level ticked, and how fast it moves. `(in the air off it, not carried)` after a jump off it. See [Platforms, Gravity and Up](./platforms-and-gravity.md) |
| `after the level  off (Supports Based Movement)` | **Supports Based Movement** is off |
| `floor` | `walkable`, `not walkable` or `none`, how far below, and its normal |
| `gravity` | What it falls under; `(override)` when a script set it; `falling …` when slow falling caps the fall |
| `up` | Its up, shown only when it is not the world's |
| `speed  ×1  block ×1  swim ×1` | What the world multiplies its speed by: effects and attributes, the block it stands on (soul sand, honey), swimming |
| `ground  friction 0.60  step 0.60` | How slippery the ground is (ice is 0.98), and how high it steps |
| `fluid` | How deep in water or lava it is; `eyes under` when the eyes are too |
| `conditions` | `climbable` or `on scaffolding`, `may fly`, `may glide` (an elytra that can fly is worn, and the body rides nothing), `levitating …`, `using an item`, `blind`, `too hungry to sprint` |

### Input, Moves, Modifiers, Tags, State

| Block | Shows |
| --- | --- |
| **Input** `#…` | The request the server last ran, by tick number. `nothing asked` when there was none. `move …` and how it was asked (`directional intent` or `velocity`); `held:` the buttons (`Jump`, `Crouch`, `Sprint`, `Descend`, `Prone`, `Look`, `Toggle Flight`, `Tapped`); `suggested mode:` by name; `face …`, the facing asked for; then any other part of the request, by its name or by id where it has none, such as `es:turn_override` while a Turn Window is open |
| **Layered moves** | Each move running: its kind, how it mixes, the time run over its duration (`until cancelled` for none), `p…` its priority when not 0, `then …` how it ends when it changes the velocity, and its tags. See [Layered Moves](../moves/layered-moves.md) |
| **Modifiers** | Each modifier: its kind, `#` its handle, the time run, `[queued]` before it starts, its tags. See [Modifiers](../moves/modifiers.md) |
| **Tags** | Every tag the mover holds. See [Tags and Events](../moves/tags-and-events.md) |
| **State** | Every block of the movement's state, field by field: `es:character` holds the legs (on the ground, crouching, swimming flat, sprinting…) |

## The Character Mover Section

What a body with legs adds.

| Line | Means |
| --- | --- |
| `Character` | What it is doing, among `on ground`, `airborne`, `falling`, `swimming`, `flying`, `gliding`, `climbing`, `crouching`, `sprinting`. `—` for none |
| `floor normal …` | The facing of the floor its feet touch |
| `jump ready` / `jump not now` | Whether a jump could start now |
| `jump left to a hook (handle jump off)` | **Handle Jump** is off: something else decides when the body jumps |
| `air jumps 1 left of 1` | With **Air Jumps** above 0: jumps still to spend in the air |

The rows behind these are on [The Character Movement Component](./component.md) and [Jumps and Stances](./stances-and-jumps.md).

## The Player Input Section

**Player Input** has a debugger of its own (double-click it the same way). Its **Steering** block says whether the body is steered from your game and how many **Input Action** entries listen, counted across every script (red when none does: no request is made), the last request's tick, and how the body faces: `faces where it moves` or `where it looks`, `finishes turns`, `relative to what it stands on`. The rest of it, contexts and actions, is on [Input](../input/index.md).

## F3 + E

Hold **F3** and press **E**. The **Mover** and **Character Mover** lines appear on a card at the right of the screen, for the body you are and the one under your crosshair; **Player Input** gives a summary line and the actions firing. See [F3 + E](../../editor/debugger.md#f3-e).

<figure><img src="/assets/entitystudio/movement/movement-f3e.webp" alt="Mid-jump wearing my_character with F3 + E on: the right-hand card reads Mode Falling, from Walking, the Motion and World lines, the tags mover.is_in_air and mover.is_falling, and Character airborne, falling"><figcaption>Mid-jump with <b>F3 + E</b>: the Character Movement card on the right, <code>Mode  Falling</code>, <code>from Walking</code>, and <code>Character airborne, falling</code>.</figcaption></figure>

## Corrections

The player's game moves its own body at once, from its own keys, and the server runs the same requests a moment later. When the two end a tick in different places, the server sends a correction: the player's game puts the body back and replays its recent ticks, and the player sees a snap. A few small ones on a laggy connection are normal; a steady stream means the two sides are not doing the same thing.

A teleport by the server (`/tp`, an ender pearl, waking in a bed) is not one: the body stops where it is put, with its velocity cleared, the player's game replays its recent ticks from there, and nothing is counted.

| Cause | Fix |
| --- | --- |
| A script queued a layered move or modifier on the player's game | Queue it on the server, from a **Server RPC** entry. **Queue Layered Move** and **Queue Movement Modifier** do nothing in a client's script and say so once in the log: `… ran in a script on a client and did nothing there …`. From Java, `queueLayeredMove` and `queueModifier` refuse a call on a client the same way, outside the body's own simulation |
| A tag added to the mover on one side only | Add it where both sides run it, see [Tags and Events](../moves/tags-and-events.md) |
| A movement setting changed by a script on one side only | Settings are not sent: change them on both, or use a modifier, see [Modifiers](../moves/modifiers.md) |
| A **Body Shape** size set on one side only | Set it on every copy, see [Body Shape](./body-shape.md) |
| **Rigid Bodies** set to **Pushes** on a player's body | Each side pushes crates its own way: use **Walls** or **Physics backend**, see [Rigid Bodies](./rigid-bodies.md) |
| A server-side effect on a player queued with **Queue** | One small snap a round trip later: use **Schedule … As Authority**, see [Instant Effects](../moves/instant-effects.md) |

### The Log

`/es movelog true` writes every correction to the game's log; `/es movelog` alone reports how many the server issued and your game applied. Each correction gives the server's line (`[es][server] correct #…`) and your game's (`[es][client] corrected #…`), and the server's names the first thing that differed, after `BLAME`:

| `BLAME` | The two sides had |
| --- | --- |
| `MODE` | Different modes on that tick |
| `MODIFIERS` | Different modifiers running |
| `MONTAGE PRESENCE` | A montage carrying the body on one side and not the other |
| `MONTAGE PLAYHEAD` | The same montage at different points |
| `FACING` | Different facings, so root motion or a push went different ways |
| `NOTHING UPSTREAM` | The same mode, playhead and facing, and still a different answer: look at the settings and the world the two sampled |

Each line also gives where each side put the body, the yaw and the mode of both, and what moves were carrying it. On a dedicated server, the command turns logging on for the server's side only. `/es movelog false` turns it off.

## Commands

| Command | Does |
| --- | --- |
| `/es movelog true` / `false` | Logs every movement correction, or stops |
| `/es movelog` | How many corrections the server issued and this game applied since logging was turned on |
| `/es status` | You: what you wear, and for each prefab its tree, `mover: character_movement (es:walking, 4.32 b/s), producer: player_input`, `facing: body …, look …, facing the travel` (or `the camera`; `the travel in third person, the camera in first` when **Player Input** turns the body differently in the two), and `driving this entity: true` when it moves you |
| `/es status <target>` | The same for another entity |

Like every `/es` command, they need operator permission. `/es status` reports the server's view, in English whatever the game's language, with the mode by its id: `NO TREE` means the server could not read the prefab.

## Common Symptoms

| Symptom | Look at | Likely cause |
| --- | --- | --- |
| The body does not move | **Player Input** section; `/es status` | No **Input Action** entry listens (`no request is made`); the prefab is worn as **Skin**, so Minecraft moves the body (no `driving this entity` line); **Character Movement** is switched off |
| A key does nothing | **Player Input** section, contexts | The prefab does not move the body (worn as **Skin**, or no enabled **Character Movement**): **Input Action** entries run only while it does. Or the context is not live in this perspective, or one above it binds the same key. See [Input Contexts](../input/input-contexts.md) |
| The camera does not turn | **Player Input** section | A live context binds a mouse axis, which takes the mouse from Minecraft, but nothing wires that action into **Add Control Rotation**. See [Input in Scripts](../input/input-in-scripts.md) |
| The player keeps being pulled back | `this client` line, then `/es movelog true` | See [Corrections](#corrections) |
| The body will not jump | **Character Mover** `jump` line; **Tags** | **Handle Jump** off; **Jump Speed** 0; Walking's tags changed so it no longer holds `mover.is_on_ground` |
| The body will not swim up | **Input** `held:` | Nothing wires **Jump** or **Descend** in the request |
| The body will not fly | **World** `conditions` | No `may fly`: no creative flight or other permission; or nothing wires **Toggle Flight** |
| The body will not sprint | **World** `conditions`; **Input** `held:` | `too hungry to sprint`, `using an item`, `blind`; crouching or prone; not pushing forward enough. See [Jumps and Stances](./stances-and-jumps.md) |
| The box does not shrink in a crouch | **World** `box`; **F3 + B** | No crouch row, or the **Body Shape** is not on Character Movement's object or below it: see [Body Shape](./body-shape.md) |
| The body faces the wrong way | **Motion** `facing`; **Input** `face` | See [Turning](./turning.md) |
