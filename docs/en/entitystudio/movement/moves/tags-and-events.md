# Tags and Events

A moving body holds **gameplay tags** that say what it is doing: on the ground, in the air, swimming, crouching, carried by a montage. Scripts and Animation Blueprints ask for these tags instead of comparing mode names, and scripts hear an event when one arrives or goes. This page lists the tags, the nodes that read and change them, and the movement events: tag changes, impacts, and a platform carrying the body.

## The Tags

| Tag | Held while | Given by |
| --- | --- | --- |
| `mover.is_on_ground` | The mode puts the body on the ground | Walking |
| `mover.is_in_air` | The mode has it in the air | Falling, Flying, Gliding |
| `mover.is_falling` | Falling | Falling |
| `mover.is_flying` | Flying | Flying |
| `mover.is_swimming` | In the Swimming mode, wading and treading water included | Swimming |
| `mover.is_gliding` | Gliding on a wing | Gliding |
| `mover.is_climbing` | On a ladder, a vine or scaffolding | Climbing |
| `mover.stance.is_crouching` | Crouching | The legs (the **Crouch** request) |
| `mover.stance.is_prone` | Flat on the ground | The legs (the **Prone** request) |
| `mover.stance.is_swimming` | Lying flat in the water, swimming: sprinting with the head under, see [Swimming Flat](../character-movement/stances-and-jumps.md#swimming-flat). Shown as **Swimming Stroke** | The legs |
| `mover.is_sprinting` | Sprinting: a state that holds once started, not a key held | The legs |
| `mover.anim_root_motion` | Never held itself: a parent. Asking for it (not exactly) finds the one below | |
| `mover.anim_root_motion.montage` | A montage's root motion is carrying the body | The montage's travel |
| `mover.skip_vertical_anim_root_motion` | A montage's travel leaves the height to the mode, so gravity keeps pulling | Falling, Gliding |
| `mover.disable_landing` | Falling does not land: the floor still stops the body, which rests on it in the air mode until the tag goes | Nothing by default: a modifier or layered move you tag with it |

Also held: the tags on every running layered move and modifier (their **Gameplay Tags** pin), and any tag a script added from outside.

::: tip Ask for the tag, not the mode
"Is it in the air" is `mover.is_in_air`, not "is the mode `es:falling`": a mode added later that is also in the air (a dive, a wall run) carries the tag and every reader keeps working. The same goes for an Animation Blueprint's state machine, see [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads).
:::

::: warning Changing a mode's tags changes its behaviour
The jump, the landing and the montage height rules read these tags. A Walking mode without `mover.is_on_ground` cannot jump. See [Movement Modes](../character-movement/modes.md).
:::

## Reading and Changing Tags

Under Add Node → **Movement**. With **Target** unwired, each asks the movement driving the body this script's prefab is on.

| Node | Pins | What it does |
| --- | --- | --- |
| **Get Gameplay Tags** | | Every tag the body holds, as a new container |
| **Has Gameplay Tag** | **Tag To Find**, **Exact Match** | Whether the body holds the tag. Without **Exact Match**, a tag under it counts too: `mover` finds `mover.is_falling` |
| **Add Gameplay Tag** | **Tag To Add** | Gives the body a tag from outside the movement, see [Added Tags](#added-tags) |
| **Add Gameplay Tags** | **Tags To Add** | The same, for each tag of a set |
| **Remove Gameplay Tag** | **Tag To Remove** | Takes off a tag **Add Gameplay Tag** put on. Not one the mode, stance, moves or modifiers give |
| **Remove Gameplay Tags** | **Tags To Remove** | The same, for each tag of a set |
| **Has Features With Tag** | **Tag To Find**, **Require Exact Match** | Whether a layered move or modifier (running, queued or scheduled) carries the tag |
| **Cancel Features With Tag** | **Tag To Cancel**, **Require Exact Match** | Ends every layered move and modifier carrying the tag; never the mode. See [Cancelling](./layered-moves.md#cancelling) |

On **Character Movement**, ready-made questions that read the tags: **Is On Ground**, **Is Airborne**, **Is Falling**, **Is Swimming**, **Is Flying**, **Is Gliding**, **Is Climbing**, **Is Crouching**, **Is Sprinting**, and **Is Grounded** (the feet touch something walkable, whatever the mode). Their table is on [Movement Reads](../../animation/animation-blueprint/event-graph.md#movement-reads).

### Added Tags

A tag from **Add Gameplay Tag** is not part of the movement's state:

| | A tag the movement gives | A tag added from outside |
| --- | --- | --- |
| Sent to other players | Yes | No: this copy's alone |
| Undone by a correction | Replayed with everything else | Not touched |
| Saved | Yes | No |
| Counted | | No: added twice, it goes on one removal |
| Read by the landing (`mover.disable_landing`) | Yes | No |
| Read by the jump and by a montage's height rule | Yes | Yes: on a body a player steers, add it on both the server and the player's game, or the two disagree and the player is corrected |

To stop a body landing for a while, queue a modifier or layered move carrying `mover.disable_landing`, not an added tag.

A tag of your own (such as `my.aiming`) is declared in a Tags asset, which gives it a comment and a place in the tag picker; see [Tag Tables](../../gameplay/tags.md#tag-tables).

## Events

Under Add Node → the **Movement** entries.

### On Mover Tag Added / On Mover Tag Removed

| | |
| --- | --- |
| **Tag** (filter) | Which tags to hear: this one and every tag under it. Empty hears every tag |
| Fires | After each tick this copy runs the body, once the tick has settled; at once for a tag added or removed from outside |
| Where | Every copy of the body: the server, the steering player's game, other players' games |
| Heard by | Scripts on any prefab the body wears: the event follows the movement driving the body |
| Order | Removals first, then additions. A tag that came and went inside one tick was never held, and is not told |

| Output | What it hands over |
| --- | --- |
| **Tag** | The tag |
| **External** | Added or removed with **Add / Remove Gameplay Tag**, not by the movement |
| **Caused By Rollback** | This copy was rewound and replayed since the last round (a correction), so the change may be a guess taken back rather than anything new |

| To hear | Listen for |
| --- | --- |
| Landing | **On Mover Tag Added**, `mover.is_on_ground` |
| Leaving the ground (jump or walk off) | **On Mover Tag Removed**, `mover.is_on_ground` |
| Into the water | **On Mover Tag Added**, `mover.is_swimming` |
| The stroke starts / stops | **Added** / **Removed**, `mover.stance.is_swimming` |
| Crouch, stand | **Added** / **Removed**, `mover.stance.is_crouching` |
| A montage starts / stops carrying the body | **Added** / **Removed**, `mover.anim_root_motion` |
| Your slow starts and ends | **Added** / **Removed**, the slow's own tag |

There is no On Landed, On Jumped or On Movement Mode Changed entry: the tag events above are the way. An ability can wait for a mode with the **Wait Movement Mode Change** task (its **New Mode** pin, empty for any change; **On Change** hands over **New Movement Mode**). Java can listen for mode changes directly, see [Java: Movement](../java/movement.md).

### On Movement Impact

The body was stopped by something: for a thud, dust, a stagger, a wall jump, a charge that breaks what it runs into. The movement already slides the body along the wall; this is for reacting.

| Output | What it hands over |
| --- | --- |
| **Self** | Who was stopped |
| **Normal** | Which way the obstruction pushed back, pointing at the body. Axis aligned: a wall gives its face, a corner the diagonal |
| **Lost Speed** | How much speed it took, blocks per second. Branch on this: brushing a corner and running into a wall raise the same event |
| **Landing** | True when this was the body meeting the ground after being in the air |
| **Mode** | The movement mode that was running |
| **Attempted** | What the tick asked to move, blocks |
| **Achieved** | What the world allowed, blocks |

| | |
| --- | --- |
| Not an impact | Standing on the floor. While the body starts a tick on the ground, only what it lost sideways counts. The tick it lands on does count, with **Landing** true |
| Too small to tell | Anything under half a block per second is not reported |
| Where | Only where the tick was worked out: the server, and the steering player's game. Never during a correction's replay. Other players' games do not hear it |
| Heard by | Scripts on the prefab that has the **Character Movement** |

### On Based Movement Applied

The body's platform (a boat, a minecart, a lift, a moving rigid body) carried it, after each tick in which it moved. For keeping something in step with what the body rides: a camera that turns with the ship, an aim that should not slide off.

| Output | What it hands over |
| --- | --- |
| **Translation** | How far the platform carried the body, blocks, world axes |
| **Turn** | How far it turned the body's facing, degrees of yaw, positive turning right |
| **Delta Time** | The seconds since it was last told: a tick, two on a server that ran two of a player's ticks at once |

Stepping off a platform, onto another or off altogether is told once with nothing in it. Raised where the tick was worked out (the server, the steering player's game), never in a replay, and never with **Supports Based Movement** off on **Character Movement**. See [Platforms, Gravity and Up](../character-movement/platforms-and-gravity.md).

## Example: Dust on Landing

`my_character` leaves a puff of dust where it lands.

1. In `my_controls`, add the entry **On Mover Tag Added**. Set its **Tag** to `mover.is_on_ground`.
2. Wire it into a **Branch** on **Caused By Rollback**, and go on from **False** only: a correction that rewinds a landing should not puff twice.
3. On **False**: **Spawn FX**. **Fx**: your dust effect (the hit burst `ares_wither_queen/hit` from the animation chapter's [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip) stands in for one; the node's field writes it `photon:ares_wither_queen/hit`). Leave **Attach To** unwired: the script's own object, the root, at the feet. **Attached** off, so the dust stays on the ground. **Scale** 0.5.

<!-- check: the FX id was typed into the field, not picked: confirm the Spawn FX picker lists the zip's hit effect under that id -->

Jump off a two-block ledge: the dust puffs as the feet touch. It runs on every player's game, because the tag event fires on every copy; on the server, **Spawn FX** does nothing.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/landing-event.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/landing-event.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/landing-event.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/landing-event.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The three nodes in <code>my_controls</code>, then the game: off a two-block platform, the burst standing in for dust goes off where the feet land; a jump on the spot lands with another. Seen from the player's own game only.</figcaption>
</figure>

::: tip Only hard landings
The tag arrives on every landing, a one-block drop included. For dust only when the body lands hard, use **On Movement Impact** with **Landing** true and **Lost Speed** above, say, 8. That event fires only on the server and the steering player's game, so on its own it shows the dust to that player alone.
:::

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A state machine breaks when a new air mode is added | It compares mode names. Ask for `mover.is_in_air` |
| An added tag is missing on the server, or the player is corrected | Added on one copy only: added tags are never sent |
| A landing effect plays twice after lag | Not gated on **Caused By Rollback** |
| **On Movement Impact** never fires on other players' games | Expected: it fires only where the tick was worked out. Use the tag events for something everyone should see |
| **Remove Gameplay Tag** does not remove `mover.is_falling` | Only added tags can be removed; the mode's tags are the movement's |
| An added `mover.disable_landing` does nothing | The landing reads only the movement's own tags. Put the tag on a modifier or layered move |
| Nothing fires on a body worn as **Skin** | Minecraft moves that body: there is no **Character Movement** to raise the events |
