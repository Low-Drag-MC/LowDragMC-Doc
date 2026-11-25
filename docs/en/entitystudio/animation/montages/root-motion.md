# Root Motion

A montage can move the body by the travel recorded in its clips: a lunge goes forward exactly as far as the animation does, a roll ends where the roll lands. This page covers which montages move the body, what moves it, how the travel mixes with the character's own movement and turning, and how it ends. The clip side (what the import takes out of a clip, **Enable Root Motion**, **Force Root Lock**) is in [Root Motion](../clips/root-motion.md#in-a-montage).

```mermaid
flowchart LR
    C["Clip travel"] --> M["Montage, first slot track"]
    M --> V["Character Movement"]
    V --> B["Body moves"]
```

## What It Takes

| | Needed | Where |
| --- | --- | --- |
| The clip's travel | Taken out of the clip at import (**Extract Root Motion**, on by default) | [Import Settings](../clips/root-motion.md#import-settings) |
| **Enable Root Motion** | On, on the clip | [On the Clip](../clips/root-motion.md#on-the-clip) |
| The montage | The clip on its **first** slot track | [The Montage Editor](./editor.md#slot-rows) |
| The blueprint's **Root Motion Mode** | **Root Motion from Montages Only** (the default) or **Root Motion from Everything** | [Root Motion Mode](../animation-blueprint/editor.md#root-motion-mode) |
| The play | Made by reference: every node does; Java must pass the reference | [Playing a Montage](./playing.md#java-api) |

| Rule | |
| --- | --- |
| Which montages have root motion | One with any segment, on any slot, whose clip has **Enable Root Motion** on. While it plays, with the default mix mode, it owns the body's movement |
| Where the travel comes from | The first slot track only. A root-motion clip on another track keeps its travel in its pose |
| A clip whose root never moves | With **Enable Root Motion** on, it holds the body where it stands: how a stance is played |
| One at a time | A new montage with root motion stops the one already moving the body, whatever its group |
| The blend weight | Not applied to the travel: from its first frame a montage moves the body by its full travel, whatever its blend |
| The montage's play rate | Followed: at rate 2 it travels the same distance in half the time |

## What Moves the Body

| The body has | The montage's travel |
| --- | --- |
| A movement component (**Character Movement**) | Is handed to it as a move inside its own step. Walls, slopes and steps stop it as they stop walking, and the movement mode decides about height (see below). Between the server and players it is kept in step like the rest of the movement |
| No movement component | Moves the object the Animation Blueprint component is on, directly, in its parent's space. In a prefab the entity itself stays where it is <!-- check: AnimationBlueprintComponent.applyRootMotion moves owner.transform().localPosition, so on a prefab with no mover the model object moves away from its entity (and its hitbox); confirm this is the intended no-mover behaviour --> |
| A prefab worn as **Skin** (Minecraft moves it) | There is no movement component of ES's: the model object is moved inside the player. Leave **Enable Root Motion** off for montages played on such prefabs |

| The movement mode | Height from the montage |
| --- | --- |
| Walking | Not taken: after each step the body is put back on the floor below it (down to 0.4 blocks); with no floor there it starts falling |
| Falling | Not taken: gravity keeps pulling, the montage moves the body sideways |
| Flying | Taken: a montage that rises carries the body up. Play a montage that leaves the ground in a flying mode |

## Mix Modes

**Root Motion Mix Mode** on **Play Montage** and **Play Montage And Wait** says how the travel meets what the movement would have done:

| Root Motion Mix Mode | The montage's travel | Use it for |
| --- | --- | --- |
| **Override All** (default) | Replaces everything the movement proposed: speed and turn. While falling, and while the montage blends out at its end, it leaves the vertical speed alone so gravity still pulls | Attacks, rolls, climbs: the animation decides where the body goes. Knockbacks added by other moves are held off while it plays |
| **Override Except Vertical Velocity** | Replaces the horizontal speed only: gravity, a jump still rising, a lift still carrying stay | A move made in the air, or on a platform |
| **Override Velocity** | Replaces the speed; the turn too, only if the montage turns | A move whose facing the movement should keep |
| **Additive Velocity** | Is added to what the movement proposed | A shove while running: the player keeps steering |

A montage that blends out at its end hands the height back to the movement as its blend out starts (not with a **Blend Out** time of 0, nor with **Auto Blend Out** off). An interrupted one does not need to: its travel ends at the cut.

## Turning

The clip owns the facing while it carries the body: a clip that turns turns the body (a spin attack spins it), and one that does not turn holds the facing still, so the camera cannot steer a character mid-attack.

| Setting | Where | Default | Lets the movement turn the body too |
| --- | --- | --- | --- |
| **Allow Turn During Root Motion** | The **Character Movement** component | Off | On: the movement's own turn and the clip's add up, for every montage of that body |
| **Turn During Root Motion** | **Play Montage**, **Play Montage And Wait**, per play | `MOVER_SETTING` | `MOVER_SETTING`: as the Character Movement says. `LOCKED`: never, for this play. `ALLOWED`: always, for this play |

<!-- check: RootMotionTurn has no lang entries, so the Turn During Root Motion picker shows the raw constant names MOVER_SETTING / LOCKED / ALLOWED -->

Only turns that come out of animation are affected: a move that proposes a turn of its own under an override still overrides.

## Sections, Jumps and Rate Changes

The travel is read from the section the playhead is in, from where it was when the travel started, at the play's rate. Each change starts it again from the new place:

| Happens | The travel |
| --- | --- |
| The play starts at a **Starting Section** | Starts at that section: the first frame already carries that section's travel |
| A link leads to another section, or loops | Starts again at the new section |
| **Montage Jump To Section** | Starts again where the jump landed |
| **Montage Set Play Rate** | Starts again at the new rate, so the body and the animation keep the same pace |

A dodge whose backward roll is the montage's second section carries the body backwards from the moment that section is entered, wherever it sits on the timeline.

## How the Travel Ends

| The montage | Its travel |
| --- | --- |
| Reaches its end and blends out | Goes on carrying the body through the blend out, to the montage's end |
| Is interrupted (stopped, cut by another montage, its ability ended) | Stops at the moment of the cut, while the picture fades: the next movement step is the movement's own, keys and all |
| Is replaced by another root-motion montage | Stops; the new one's travel starts |
| Lands | The body stops where the clip stops: it does not slide on at the last frame's speed |

## Bending the Travel

Notify windows on the montage (or on its clips) change the travel while the playhead is inside them: **Root Motion Scale** multiplies it, **Motion Warping** bends it to end on a target, **Script Root Motion** lets a script rewrite it. They act on travel carried by a movement component. See [Changing the Travel](../clips/root-motion.md#changing-the-travel).

## Root Motion Mode and the Server

| Blueprint **Root Motion Mode** | On a player's game | On the server |
| --- | --- | --- |
| **Root Motion from Montages Only**, **Root Motion from Everything** | Montages move the body | Montages move the body |
| **Ignore Root Motion**, **No Root Motion Extraction** | Montages do not move the body | Montages **still** move the body: the server runs no graph and always lets montages carry it |

::: warning To keep a montage from moving a body, turn its clips' Enable Root Motion off
The blueprint's mode is only known where the graph runs. On the server, a montage whose clips have **Enable Root Motion** moves the body whatever the blueprint says, and the player's game is corrected to it.
:::

## In Multiplayer

| Played | The travel |
| --- | --- |
| On the server, for a body the server moves (a mob) | Moved there; the players see it with the rest of the body's movement |
| Predicted by the player steering the body, under a prediction key, and played on the server under the same key | Rides the player's movement requests: both sides start it on the same step. The server checks it against its own play |
| On the steering player's game only | Runs there at first, but the server has no play to check it against: after half a second it takes the travel back and the player is pulled to where the server has the body. The log says why |
| On the server only, for a body a player steers | The server moves the body. The player's own game does not predict that travel (it drops it, with a line in the log) and is corrected to the server's <!-- check: a server-only root-motion montage on a player-steered body: the owning client's copy has no prediction key, so MontageRootMotionBridge.carry drops the travel there and the server's move corrects the client; confirm this is the intended experience --> |
| On another player's game (a copy it watches) | Never moved there: the server's movement is shown |

See [Multiplayer](./multiplayer.md#root-motion) for what the server checks and why a travel can be taken back.

::: info The clips of es_player.glb walk on the spot
Their travel is none: Minecraft's own movement moves a player. A `swing` montage made of `swing_right` therefore moves no one. With **Enable Root Motion** on, it would hold a body with Character Movement still for the length of the swing; left off, the body keeps walking, so put such a swing on an [upper-body slot](./slots-and-groups.md#an-upper-body-slot). To see root motion, use a clip that really travels, such as a roll or lunge from another model.
:::

<!-- media: video, montage-root-motion, a roll or lunge montage from a model whose clip really travels (not es_player.glb): played in game with Override All, the body carried forward and stopped by a wall; then with Additive Velocity while holding W, the travel added to walking -->

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The animation lunges, the body stays put | **Enable Root Motion** off; or the clip is on the second slot track; or the clip was imported with **Extract Root Motion** off (its travel is still in its pose) |
| The body is held still for the whole montage | **Enable Root Motion** on a clip that does not travel: that is a stance. Turn it off if the body should walk |
| The mesh walks off and snaps back | The travel was left in the pose: re-import with extraction on, or turn on **Force Root Lock** on the clip |
| A player's lunge is pulled back | Played on the player's game without the server playing it under the same key, see [Multiplayer](./multiplayer.md#root-motion) |
| The log says `has root motion but was played without a reference` | Played from Java without a reference: the animation plays, the travel is not applied |
| The log says `the mover's layered move group is full` | Too many moves at once on that body: the montage's travel is dropped |
| The body turns with the camera mid-attack | **Allow Turn During Root Motion** is on, or the play said `ALLOWED` |
| The body cannot be turned during a long move | Expected: the clip owns the facing. Use `ALLOWED` for that play |
