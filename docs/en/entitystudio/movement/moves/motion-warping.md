# Motion Warping

A montage's root motion moves the body exactly as far as its clip does. Three notify windows change that travel while the playhead is inside them: **Motion Warping** bends it so the body ends on a target (a lunge that lands in front of its victim, a climb whose hands reach the ledge), **Root Motion Scale** multiplies it, and **Script Root Motion** lets a script write each tick's travel itself (a dash made from a clip that runs on the spot). This page covers the three windows, the **Motion Warping** component and its warp targets, switch-off conditions, the events, multiplayer, and two worked examples.

The windows act only on travel a movement component carries: a montage on its first slot track, with clips that have **Enable Root Motion** on, played on a body with **Character Movement**. How that travel moves the body, mixes with walking and ends is on [Montage Root Motion](../../animation/montages/root-motion.md).

| Window | Kind | Placed on | Needs |
| --- | --- | --- | --- |
| **Motion Warping** | Window | A clip or a montage | A warp target of the name it gives, on the body's **Motion Warping** component |
| **Root Motion Scale** | Window | A clip or a montage | Nothing |
| **Script Root Motion** | Window | A clip or a montage | A script with an **On Root Motion** entry of the window's **Event** |

Add one as any notify window: right-click a notify track → **Add Notify State...**, see [Notifies](../../animation/clips/notifies.md#adding-one). Windows on the clips of the montage's first slot track count too; on other slot tracks they do nothing, as their clips' travel is not taken.

```mermaid
flowchart LR
    S["Script sets target"] --> C["Motion Warping component"]
    M["Montage window names it"] --> W["Travel bent"]
    C --> W
    W --> B["Body lands on target"]
```

## The Motion Warping Component

Add Component → **Gameplay** → **Motion Warping**, on any object of the prefab (one per prefab). It holds the body's **warp targets**: named places, up to 16. A window whose target the body does not have plays the animation as authored.

::: info It has no rows
The component has nothing to set: in the Inspector it shows one line saying so, as it only holds what scripts put in it. Its contents are listed by `/es warp` and the debugger, see [Debugging](#debugging).
:::

| | |
| --- | --- |
| Found by | Every warp node, from any script on the body, without wiring; the body's **Character Movement** reads it before every move |
| A body without one | The warp nodes do nothing and say so once; windows play as authored |
| The server's targets | Are sent to every player |
| A player's game's own targets | Its guess, replaced whole when the server's arrive |

### Warp Targets

Under Add Node → **Motion Warping**.

| Node | Pins | What it does |
| --- | --- | --- |
| **Add Or Update Warp Target From Location** | **Name**, **Location** | A target at a fixed place, with no particular facing. Replaces one of that name |
| **Add Or Update Warp Target From Location And Yaw** | **Name**, **Location**, **Yaw** | The same, facing **Yaw** (degrees, a body yaw) |
| **Add Or Update Warp Target From Entity** | **Name**, **Entity**, **Bone**, **Follow**, **Direction**, **Offset**, **Rotation Offset** | A target at an entity, or at one of its bones. See below |
| **Remove Warp Target** | **Name** | Removes it and its switch-off conditions. Returns whether there was one |
| **Remove Warp Targets** | **Names** | The same for a list. Returns how many there were |
| **Remove All Warp Targets** | | Every target and their conditions. Returns how many |
| **Find Warp Target** | **Name** | The target as it stands, or nothing. Read it with **Get Warp Target Location**, **Get Warp Target Yaw**, **Is Warp Target Following** |

The three **Add** nodes return false when refused: an empty **Name**, no **Entity**, or 16 targets already (the log says so once).

| **From Entity** pin | Default | What it does |
| --- | --- | --- |
| **Name** | | The name a window's **Warp Target** gives. Names must match exactly |
| **Entity** | | The entity to warp to |
| **Bone** | Empty | A bone of it; empty for the entity itself |
| **Follow** | Off | On: read again every tick while the warp runs, so the lunge tracks a target that moves. Off: read once, at the next move |
| **Direction** | **Target Forward** | How **Offset** is read. **Target Forward**: along the entity's own facing. **Target to Owner**: along the line from the entity to the warped body, so a positive forward offset stops short of it from whichever side the body comes. **World**: world axes <!-- check: confirm the default Direction shown on the node is Target Forward --> |
| **Offset** | 0, 0, 0 | X forward, Y up, Z right, as **Direction** says |
| **Rotation Offset** | 0 | Degrees added to the target's facing |

A target is kept until removed. Remove it when the attack is over, or reuse one name and let each attack replace it.

## The Motion Warping Window

<figure>
<img src="/assets/entitystudio/movement/motion-warping-window.webp" alt="The montage editor on lunge: on the Notifies row a window from 0 to 0.2 s labelled target, selected; the editor's Inspector shows its Motion Warping settings, Warp Target target and Rotation Type Facing, then Time 0 and Duration 0.2">
<figcaption>A <b>Motion Warping</b> window over <code>lunge</code>'s first 0.2 s, selected: the bar shows its <b>Warp Target</b>, and the montage editor's <b>Inspector</b> its settings, here <b>Rotation Type</b> <b>Facing</b>.</figcaption>
</figure>

| Setting | Default | What it does |
| --- | --- | --- |
| **Warp Target** | Empty | The name of the warp target this window lands on. The bar shows it |
| **Warp Point** | **None** | Which point of the animation goes to the target. **None**: the root itself. **Static**: the place below, in the animation's own space. **Bone**: the bone below, where it is at the end of the window: a climb whose hands must land on the ledge names the hand |
| **Warp Point Position** | 0, 0, 0 | With **Static**: the point, in the animation's model space (the model facing −Z) |
| **Warp Point Yaw** | 0 | With **Static**: its facing, degrees (−180 to 180) |
| **Warp Point Bone** | Empty | With **Bone**: the bone |
| **Warp Translation** | On | Bend the window's travel to end on the target. Off: only the turn is warped |
| **Ignore Vertical** | On | Ignore the target's height and keep the animation's own. Off for a climb |
| **Added Translation Easing** | **Hermite Cubic** | When the window has no travel of its own, the body is moved to the target over the window with this easing |
| **Added Translation Curve** | | The shape for **Custom** easing |
| **Warp Rotation** | On | Turn the body over the window |
| **Rotation Type** | **Default** | **Default**: end up facing the way the target faces. **Facing**: end up facing the target |
| **Rotation Method** | **Slerp** | **Slerp**: turn evenly over what is left of the window. **Slerp with Clamped Rate**: the same, never faster than **Max Rotation Rate**. **Constant Rate**: exactly **Max Rotation Rate** until there. **Scale**: stretch the clip's own turn to land on the target (needs a clip that turns) |
| **Arrive At Animation End** | Off | Aim short by the travel the animation still has after the window, so the body reaches the target when the animation ends rather than when the window does |
| **Additional Rotation Offset** | 0 | Degrees added to the facing aimed at. 180 ends facing the other way |
| **Rotation Time Multiplier** | 1 | Below 1 turns earlier (0.01 to 10); the target is still reached by the window's end |
| **Max Rotation Rate** | 0 | Degrees per second, for the two rate methods (0 to 3600). Ignored by **Slerp** |
| **Max Speed Clamp Ratio** | 0 | At most this many times faster than the animation's own speed (0 to 20). 2: a far target is reached only as far as twice the lunge's speed allows. 0: no limit |

### Two Ways to the Target

| The clip, inside the window | The warp |
| --- | --- |
| Travels (a lunge) | Each tick's travel is stretched and turned so the end lands on the target: the animation's timing and shape stay, only where it ends changes. Re-aimed every tick from where the body really is, so a body pushed aside still arrives |
| Stands still (a swing on the spot, as all of `es_player.glb`'s clips) | The body is moved from where it was when the window opened to the target, over the window, by **Added Translation Easing** |

So a still clip with **Enable Root Motion** on can still carry the body onto a target. The window should cover the part of the move where the body travels: before the strike, not across it.

A **Turn Window** set to **Warp Target** turns the body toward a warp target too, without moving it; see the combat chapter. <!-- check: link the combat chapter's Turn Window page once it exists -->

## Switch-off Conditions

A condition on a warp target stops, pauses or lets go of the warp when it holds: stop chasing a target that ran too far, stop turning once behind it. Make one with a **Create Switch Off … Condition** node, then attach it with **Add Switch Off Condition** (**Target Name**, **Condition**). **Remove Switch Off Conditions** (**Target Name**) drops them. They are judged every tick while the body moves.

| Create node | Pins | Holds when |
| --- | --- | --- |
| **Create Switch Off Distance Condition** | **Effect**, **Operator** (**Less Than** / **Greater Than**), **Axes** (**All Axes** / **Ignore Vertical** / **Only Vertical**), **Distance**, **Use Warp Target**, **Entity** | The body is nearer or farther than **Distance** from the location |
| **Create Switch Off Angle To Target Condition** | **Effect**, **Operator**, **Angle**, **Ignore Vertical**, **Use Warp Target**, **Entity** | The location is more or less than **Angle** degrees off where the body faces |
| **Create Switch Off Composite Condition** | **Effect**, **A**, **Logic** (**Or** / **And**), **B**, **Use Warp Target**, **Entity** | **A** or / and **B** holds, against the same location. This one's **Effect** applies |
| **Create Switch Off Script Condition** | **Effect**, **Event**, **Use Warp Target**, **Entity** | The script says so: an **On Warp Condition** entry of that **Event** answers with **Set Warp Condition** |

**Use Warp Target** (on by default): measure against the warp target the condition sits on; off, against **Entity**.

| **Effect** | While or once the condition holds |
| --- | --- |
| **Cancel Follow** | A following target stops following and stays where it was this tick |
| **Cancel Warping** | The target is removed, with its conditions; the window goes quiet |
| **Pause Warping** | While it holds, the animation plays as authored |
| **Pause Root Motion** | While it holds, the animation plays in place |

## Root Motion Scale

| Setting | Default | What it does |
| --- | --- | --- |
| **Scale** | 1, 1, 1 | Multiplies the travel per axis, in the clip's own space, over the window. `×2` makes a lunge go twice as far; the bar shows the factor |

The editor's previews travel by it too.

## Script Root Motion

| Setting | Default | What it does |
| --- | --- | --- |
| **Event** | Empty | The name of the **On Root Motion** entry that writes the travel. The bar shows it |

For every tick the playhead is inside the window, each script on the body with an **On Root Motion** entry of that **Event** runs, with the tick's travel on its pins; **Set Root Motion** downstream replaces it.

| **On Root Motion** | |
| --- | --- |
| **Event name** (filter) | Only windows whose **Event** is this. Empty hears every one |
| **Delta** | This tick's travel, in the animation's model space and its own units: −Z forward, +Y up, +X right; blocks, for a prefab at its normal scale |
| **Yaw** | This tick's turn, body degrees |
| **Dt** | The tick's length, seconds |
| **Body** | Where the body is |
| **Body Yaw** | Which way it faces |

| **Set Root Motion** | |
| --- | --- |
| **Travel** | The tick's travel, as **Delta** |
| **Yaw** | The tick's turn. Pass **Yaw** through to keep the clip's own |

| | |
| --- | --- |
| Not answered | The travel passes through unchanged, and the log says once that nothing answered the window's event |
| Several answers | The last one stands |
| Where it runs | On the server and on the steering player's game, and again on every replay of a correction: it is part of the movement. Use only its pins and constants, nothing random or from the world, or the two sides disagree |
| Turning | The travel is turned into the body's facing afterwards: "forward" is always where the body faces |

## Events

| Entry | Fires | Outputs |
| --- | --- | --- |
| **On Warp Begin** | A **Motion Warping** window the playhead entered starts bending the travel. Not on a replay | **Target**, **Source** (the montage or clip the window is on), **Start**, **End** (the window, montage seconds), **Index** |
| **On Warp Update** | Once per tick while a window bends the travel | As above |
| **On Warp End** | The window stops bending the travel: the playhead left it, it went quiet for want of its target, or the montage ended | As above |
| **On Root Motion** | Each tick of a **Script Root Motion** window, see above | **Delta**, **Yaw**, **Dt**, **Body**, **Body Yaw** |
| **On Warp Condition** | A script condition is judged | **Owner**, **Owner Yaw**, **Location**, **Location Yaw**, **Distance**. Answer with **Set Warp Condition** (**Holds**); not answering means it does not hold |

The three window entries take a **Warp target** filter: only windows on that target's name; empty hears all. They run on the server and the steering player's game.

## Asking a Montage

| Node | Pins | Gives |
| --- | --- | --- |
| **Extract Root Motion From Animation** | **Animation**, **Start Time**, **End Time** | Where the montage's root motion takes a body between two of its times, in the animation's space, as imported (the prefab's scale not applied). Read whether or not its clips have **Enable Root Motion**. "Where would this attack land", asked before a target is looked for there |
| **Extract Root Motion Yaw From Animation** | **Animation**, **Start Time**, **End Time** | How far it turns the body in that time, degrees |
| **Get Motion Warping Windows From Animation** | **Animation** | Every **Motion Warping** window of the montage, its clips' included, as **Start Time**, **End Time**, **Warp Target Name** |
| **Get Motion Warping Windows For Warp Target From Animation** | **Animation**, **Warp Target Name** | Only the windows that warp toward that target |

## In Multiplayer

A player's own attack is played ahead on the player's game under a prediction key and played on the server under the same key, see [Playing Ahead of the Server](../../animation/montages/multiplayer.md#playing-ahead-of-the-server). Its warp targets follow the same rule:

| Where | Set the target |
| --- | --- |
| On the player's game, where the attack starts | Yes: that game warps toward its own target at once |
| On the server, in the **Server RPC** that plays the montage | Yes, under the same name: the server holds the player's warp to its own target, no further off than the followed body can have moved. A target is not a way to move a player anywhere the server would not |
| For a mob's attack | On the server only: its targets reach every player |

## Example: a Dash

`my_character` dashes two and a half to three blocks forward on **V**. The player's game plays the dash at once; the server plays the same montage under the same prediction key; the travel comes from a **Script Root Motion** window, because `sprint_forward`, like every clip of `es_player.glb`, runs on the spot. No delay, no pull-back.

```mermaid
flowchart LR
    V["V pressed"] --> P["Play Montage, key made"]
    P --> R["Call Server RPC with Key"]
    R --> S["Server: Play Montage, same key"]
    P --> T["On Root Motion writes travel"]
    S --> T
```

1. **The clip.** Resources → **Animation** → **Animation Clip**: right-click `sprint_forward` → **Create Editable Copy**, name it `dash_run`. Open it, tick **Enable Root Motion**, **Save**.
2. **The montage.** A new montage `dash`. Drag `dash_run` onto **DefaultSlot**; select the segment and set its **End Time** to 0.3: a short piece. See [Segment Settings](../../animation/montages/editor.md#segment-settings). In **Basic Settings**, set **Blend In** **Time** and **Blend Out** **Time** to 0.05, see [Blend In and Blend Out](../../animation/montages/blending.md#blend-in-and-blend-out).
3. **The window.** On the montage's **Notifies** row, **Add Notify State...** → **Script Root Motion**, from 0 to 0.3 s. **Event**: `dash`. **Save**.
4. **The key.** A new Input Action `my_dash` (**Digital (Bool)**, trigger **Pressed**), bound in your context `my_keys` to the raw key `key.keyboard.v`. See [Input Actions](../input/input-actions.md).
5. **The player's game.** In `my_controls`, an **Input Action** entry for `my_dash` → **Triggered** → **Play Montage**: **Montage To Play** `dash`, **Prediction Key** 0 → **Call Server RPC** `dash`, with an Integer parameter `Key` wired from the **Key** of **Play Montage**'s **Async Task**.
6. **The server.** A **Server RPC** entry `dash` with the Integer parameter `Key` → **Play Montage**: **Montage To Play** `dash`, **Prediction Key** ← `Key`.
7. **The travel.** An **On Root Motion** entry, **Event name** `dash` → **Set Root Motion**: **Travel** ← **Make Vector** (0, 0, −10 × **Dt**); leave **Yaw** at 0.

| Why | |
| --- | --- |
| −10 × **Dt** on Z | −Z is forward in the animation's space: 10 blocks a second. The travel runs from the tick after the press to the tick the montage ends, five or six ticks of its 0.3 s: 2.5 to 3 blocks |
| **Blend In**, **Blend Out** 0.05 | At the default 0.25 s each, a 0.3 s montage never gets above about a fifth of its pose: the body would slide with its legs hardly moving. The travel does not depend on them |
| **Yaw** 0 | No turn: the body keeps its facing during the dash. Passing **On Root Motion**'s **Yaw** through would keep `sprint_forward`'s own slight turn, about 1° a dash, and the dashes would drift off line |
| The same script on both sides | **On Root Motion** runs on the server and on the player's game; both write the same travel, so the server agrees with what the player saw |
| **Prediction Key** | Without it the server's play arrives as a second play and cuts the player's own short, see [Multiplayer](../../animation/montages/multiplayer.md#playing-ahead-of-the-server) |

The dash is stopped by walls like walking is. Off a ledge it keeps its forward travel while gravity pulls (falling leaves the height to the mode). `my_anim` needs a **Slot** node for `DefaultSlot` to show the montage's pose, see [Slots and Groups](../../animation/montages/slots-and-groups.md); the travel happens either way.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/dash.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/dash.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/dash.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/dash.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The entries of steps 5 to 7 in <code>my_controls</code>, then the game in third person: V, and the body runs two and a half blocks at once, the run pose at full weight; V again toward a wall, and the dash stops at it. The server's copy travelled the same on every tick, with no correction.</figcaption>
</figure>

## Example: a Lunge onto a Villager

A left click lunges `my_character` to just in front of the villager it looks at, turned to face it.

1. Add **Motion Warping** to the root of `my_character`.
2. **Create Editable Copy** of `swing_right` → `swing_right_rm`; tick **Enable Root Motion**, **Save**. A montage `lunge` with it on **DefaultSlot**.
3. On `lunge`'s **Notifies** row, a **Motion Warping** window over the wind-up, before the strike (about the first 0.2 s). **Warp Target** `target`, **Rotation Type** **Facing**. **Save**.
4. In `my_controls`, the **Input Action** entry for the attack (`es_attack`, bound to the left button in [Input Contexts](../input/input-contexts.md)) → **Started**. Not **Triggered**: Attack has no trigger of its own, so it triggers on every frame the button is held, and each would start the lunge again.
   - Where the eyes look: **Get Host Entity** → **Entity Info** with the blocks **Eye Position** and **Look Direction**. **Vector Scale** the direction by 8 and **Vector Add** it to the eyes: the end of the line.
   - **Line Trace By Channel** from the eyes to that end. Leave **Trace Channel** at its default, **Vanilla Aim**, the channel Minecraft's crosshair asks: blocks and creatures both stop it, so the line ends on the villager (**Visibility** would pass through every creature). Then a **Branch** on its **Hit**, and **Break Hit Result** on its **Blocking Hit**: the **Actor** is the entity looked at. <!-- check: link the scripting chapter's trace page once it exists -->
   - On **True**: **Add Or Update Warp Target From Entity**: **Name** `target`, **Entity** that actor, **Follow** on, **Direction** **Target to Owner**, **Offset** (1, 0, 0): one block short of it.
   - **Play Montage** `lunge` → **Call Server RPC** `lunge` with the **Key** of its **Async Task** and the actor.
5. **Server RPC** `lunge` with two parameters, an Integer `Key` and an Entity `Target`: the same **Add Or Update Warp Target From Entity** with **Target**, then **Play Montage** `lunge` with **Prediction Key** ← `Key`.

A click on a block is a hit with no actor: no target is set, and the swing plays where the body stands (the log says once that the window has no target of that name).

`swing_right` stands still, so the window moves the body to the target over the window with **Added Translation Easing**, and turns it to face the villager. With F3+B on, the target is marked while the window warps toward it. The player sees no correction: the server sets the same target from the entity it was sent and carries its own copy the same way, tick for tick.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/warp-lunge.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/warp-lunge.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/warp-lunge.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/warp-lunge.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Behind the shoulder camera with <b>F3 + B</b> on, looking at a villager five blocks off: a left click, the target is marked, and the body slides to a block short of it in a fifth of a second as the swing plays. The window itself is the still above.</figcaption>
</figure>

## Debugging

| Tool | Shows |
| --- | --- |
| `/es warp <targets>` | Each body's warp targets, their conditions, and the windows its montage has open now. "no motion warping component" on a body without one |
| F3+B | A marker at each warp target while a window warps toward it, a tick for its facing, and a line from the body to where the window is bending the travel. A paused target is faded |
| The [debugger](../character-movement/debugging.md) | A **Motion Warping** section for the body: targets, conditions, open windows |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The montage plays as authored, no warp | The body has no **Motion Warping** component; no target of exactly the window's name; the target was added after the window opened (a window that found no target stays quiet until it passes) |
| The body turns to face the villager's own facing | **Rotation Type** **Default**: use **Facing** |
| The body ends inside the target | **Offset** 0: use **Target to Owner** and a forward offset |
| A far target is reached at an absurd speed | Set **Max Speed Clamp Ratio** |
| A window on a montage does nothing | Its clips have **Enable Root Motion** off, it is on a second slot track, or the body has no **Character Movement** |
| The dash does nothing, the log says nothing answered | No **On Root Motion** entry with that **Event**, or it never reaches **Set Root Motion** |
| The dash goes backwards | **Travel** Z positive: forward is −Z |
| The dash is pulled back on a server | The server did not play the montage under the player's key, or **On Root Motion** gives different travel on the two sides (something random or from the world) |
| The lunge is pulled short on a server | The target was set on the player's game only: set it in the **Server RPC** too |
| A target lingers between attacks | Targets stay until removed: **Remove Warp Target** at the end, or reuse the name |
