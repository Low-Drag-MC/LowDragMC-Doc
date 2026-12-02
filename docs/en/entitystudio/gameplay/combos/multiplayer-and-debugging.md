# Multiplayer and Debugging

A player's combo is predicted: their game picks and plays each next move at once, and the server judges every press again behind it. This page covers what each side does, the server's rules and its allowance for a player's lead, what happens when it refuses, combos the server runs (a mob's, an AI's), how to watch a combo in the debugger, the log lines, and a table of symptoms.

## Who Does What

```mermaid
flowchart LR
    K["Press"] --> J["Player's game judges it"]
    J --> P["Next move plays at once"]
    J --> T["Server told"]
    T --> H["Server holds it"]
    H --> R["Server judges it again"]
    R --> Y["Same way: same move"]
    R --> N["Refused: taken back"]
```

| Side | Does |
| --- | --- |
| The player's game | Judges every press from its own playhead, with the rules of [How the Next Move Is Chosen](./choosing-the-next-move.md). A press it takes is played under a new prediction key: at once, or at the cancel point for a queued one. It tells the server straight away: which input (and how long it was held, for a release), in which move it was made, where that move's playhead was, which way it took |
| The player's game, a queued press | Tells the server at once, and again when the queued move actually starts |
| The server, for a player's combo | Never judges a press of its own: it takes the player's presses in the order they were made and judges each again, as described below |
| The server, for a body nobody steers | Judges every press itself: no prediction, nothing to wait for |
| Other players' games | Play the montages the server plays, as for any ability montage. They hold none of the moves' tags |

This is the ability's **Net Execution Policy** at work: **Local Predicted**, the default, is the only one in which a player's game judges presses. See [Two Sides: Predicted and Decided](../abilities/index.md#two-sides-predicted-and-decided).

## The Server's Judgement

For each press the player's game sends, in order:

| # | The server asks | If not |
| --- | --- | --- |
| 1 | Was it made in the move the server is playing? | Made in a move the server has still to go on to: it waits for that. In a move the server never went to (one it refused): refused |
| 2 | Is the server's own playhead close enough? A player's playhead runs ahead of the server's by about the time the message took | More than 0.25 s ahead: the server holds the press for up to 1 s while its own play catches up, then refuses it. Anything else the player's game sends meanwhile (another ability, an end, a montage message, an input) answers the held presses at once: they were made before it |
| 3 | The same rules, at the playhead the player's game gave, with the tags, cooldowns and attributes the server's body holds: do they take the same way? | Refused. A cooldown or a tag the player's game had not heard of yet is the usual reason; a move's **Cost** the server's body cannot pay is another |
| 4 | For a way that names a window: is the server's own play still within 0.25 s of the end of that window? | Refused: the press came too late for the server |
| 5 | Does it hold fewer than 8 presses of this player? | The ninth is refused |

A press that passes goes on under the player's key, so the server's move is filed as the one the player's game already plays. It goes on at once if the player's game went on at once (after the cancel point, an **Immediate** way); otherwise at the server's own cancel point, or as soon as the player's game says it started the move, whichever comes first.

| Also | |
| --- | --- |
| A move that played out on the server with nothing queued | The server waits up to 0.25 s more before it ends the combo: a press made just before the end on the player's game may still be on its way. The debugger shows ` (played out)` meanwhile; in a single-player world, for a tick or three |
| The 0.25 s | The same allowance the server gives a player's start inside an **Interruptible Window**: one setting for both (in Java, `AbilitySystemSettings.interruptWindowSlackSeconds`) |
| Tags, cooldowns and costs | Judged by what the server's body holds. A move's cooldown and **Cost** are put on both sides, so the player's game refuses a cooling move, or one it cannot pay for, itself, without asking |

## When the Server Refuses

| The press was | On the player's game |
| --- | --- |
| Still queued for the cancel point | It is dropped. The move plays on, and nothing follows it |
| Already played: the player's game went on to the next move | The combo ends on the player's game. What it did under that move's key is taken back: the montage fades out, the move's **Cost**, cooldown and **Start Effects** are taken back. The server refuses every press made after it too |

The string is over either way: the next press starts a new one from the **Entry**.

## What Each Side Keeps to Itself

| Thing | Where |
| --- | --- |
| A move's **Owned Tags** and **Committed Tags** | Held on each side that runs the combo: the player's game and the server. Not sent; other players' games never hold them |
| A move's **Cost**, cooldown and **Start Effects** | Put on under the move's prediction key: the player's guess at once, the server's for real. Taken back with the move if refused |
| The ability's own **Cost** and **Cooldown** | Paid once for the whole string, as its first move starts, under the press that started it: the player's guess at once, the server's for real. Taken back with the start if the server refuses it |
| **Event On Combo Move Starting** | Runs outside the move's prediction key, on each side. Do per-move work in **Event On Combo Move Started** or **Event On Combo Move Notify**; keep Starting for how the move is played (**Set Combo Move Turn**) |
| **Event On Combo Move Notify** | Heard on each side that plays the move, as a **Montage Notify** fires. Apply damage through the **Ability** folder's **Apply Gameplay Effect To Target**: it reaches a body without an Ability System on the server only, as in [Your First Ability](../first-ability.md) |
| The ability's **Activation Owned Tags** | As for any ability: held on both sides and sent to everyone |

## Combos the Server Runs

A mob, a placed NPC, or a boss with a combo ability: nobody's game is in front of the server, so the server is the side that steers it and judges every press itself.

| Way to drive it | Does | Notes |
| --- | --- | --- |
| **Press Input Tag**, **Release Input Tag** | What a key does: a press of the tag starts the combo, or goes to the running one; the release goes to it with how long it was held | The grant's **Input Tags** must list the tag. **Held** ways see the tag while it is down: **Is Input Tag Held** asks |
| **Send Gameplay Event To Actor** with a tag a **Press** way takes | A press, taken by a way on that tag or on a tag above it | **Release** and **Held** ways never answer an event. The events a graph answers follow the graph as last saved: no need to grant it again after editing its inputs |
| **Try Activate Combo At** | Pins **Ability Tags** and **Move**. Starts the combo at the named move, or makes the running combo go to it now | Refused for a move the graph has not got, one cooling down, or one whose **Cost** the body cannot pay. The ability's gates are still asked at a start. Returns whether it went |
| **Get Combo Move** | Pin **Ability Tags**. The name of the move playing, or empty | Empty **Ability Tags**: any combo of the body |

| Policy on a player's body | A press on the player's game |
| --- | --- |
| **Local Predicted** (default) | Judged there, as above |
| **Server Initiated**, **Server Only** | Cannot start it: the log says so once. Press the tag on the server (**Press Input Tag** in a server-side script) or send the event there |
| **Local Only** | Judged and played on the player's game alone; the server never runs it |

| Limit | |
| --- | --- |
| **Try Activate Combo At** on a player's predicted combo | Can start it at a move (on that player's game, which may start it), but cannot make a running one jump: the server would never hear of the jump. It answers false |
| `/es ability activate` | Refuses a combo ability, as it would start with no press and nothing to take from the **Entry**: `'…' is a combo ability and was not started on …: a combo ability starts from a press — use its key, or Try Activate Combo At` |
| A state tree | Has no combo task: use **Try Activate Combo At** from a task's graph |

## Watching a Combo

**F3 + E**, or `/es debugger` → the body → **Ability System**: the **Abilities** block shows the running combo and its task line. These are the server's readings, five times a second.

| Line | Means |
| --- | --- |
| `my_combo  ▶ running  [input.attack]` | The combo ability is running: one string, from its first move to its end. In brackets, the input tags its grant lists (`[input.attack]  [input.attack.heavy]` once [Finishers, Holds and Charges](./finishers-and-charges.md) adds **R**) |
| `      run 1`, `      run 2` | Only when the ability runs more than once at a time: the tasks of each run under its own line. A single run has no line of its own |
| `        Combo: Light2 @ 0.15` | The task the run waits on: the move playing, and where its montage's playhead is on the server, in seconds |
| `        Combo: Light2 @ 0.15 → Light3` | A press is queued: `Light3` starts at `Light2`'s cancel point |
| `        Combo: Light3 @ 0.30 (played out)` | The move played out on the server; it keeps the combo up to 0.25 s for a late press from the player. In a single-player world the line shows for a tick or three |
| `my_dodge  — what it would cancel is outside the windows that let it  [input.dodge]` | The dodge was refused by the swing's **Interruptible Window**s. With **Buffer When Outside a Window**, the line stays while the press waits |

<figure><img src="/assets/entitystudio/gameplay/combo-debugger-task-line.webp" alt="The F3 + E card mid-string: under Effects, es:cooldown 1.35s left of 3s granting cooldown.my.heavy; under Abilities, my_combo running with [input.attack] and [input.attack.heavy], the task line Combo: Light2 @ 0.15 → Light3 under it, and my_dodge [input.dodge]"><figcaption>Mid-string, soon after a heavy: the task line with a queued press, and the heavy's cooldown under Effects.</figcaption></figure>

| Elsewhere | Shows |
| --- | --- |
| **Effects** | A move's cooldown, as `es:cooldown` with `grants cooldown.my.heavy` under it; lasting **Start Effects** |
| **Tags** | A move's **Owned Tags** and **Committed Tags** while they are held on the server, marked `[server only]`: `state.super_armor  [server only]` while `Heavy` plays |
| `/es attr @s` | `my_combo` as `[waiting]` while a string runs |
| The montage editor | The **Combo Window**s light up as the preview's playhead crosses them |
| `/es ability globalscale 0.5` | Every move of a string at half speed, as every **Play Montage And Wait** montage, to watch it slowly: windows and cancel points come at the same montage times. Not **Play Anim And Wait**. `/es ability globalscale 1` puts it back |

| Not there | Instead |
| --- | --- |
| The player's own predicted string | The debugger shows the server's: the playhead it reads is behind the player's screen |
| A highlight of the playing move on the combo editor's canvas | The task line |
| A play button in the combo editor | Try it in the game |

## The Log

Each line starts with `[es]` and is written once per game session.

| Line | Means |
| --- | --- |
| `the ability '…' names the combo graph '…', which its library does not have; it does nothing` | **Combo Graph** names a graph that is not there: the ability is cancelled as it starts |
| `the ability '…' names the combo graph '…', which this library does not have; nothing presses it` | The same, seen as the ability is granted: no event will reach it |
| `the combo ability '…' was started with no press and no move — started by a press its graph takes, or at a move with Try Activate Combo At; it does nothing` | Started by name or by tag from a script, with no press: use a press, or **Try Activate Combo At** |
| `the combo of '…' was asked to start at '…', which its graph has no move called` | **Try Activate Combo At** with a name the graph has not got: names are matched exactly |
| `the combo of '…' could not play the montage '…' of its move '…'; the combo ends` | The move has no montage, or one that is not in the library, or the body has no **Animation Blueprint** to play it on |
| `the combo ability '…' runs on the server, so an input tag pressed on a client cannot start it — run it locally predicted, or press the tag on the server` | A **Server Initiated** or **Server Only** combo on a player, pressed with a key |
| `the combo ability '…' is started where its player is, so an input tag pressed on the server cannot start it — press the tag on the player's client` | **Press Input Tag** on the server, for a player's **Local Predicted** combo |

The other gameplay log lines are on [Debugging the Gameplay Framework](../debugging.md#the-log).

## Symptoms

| Symptom | Look at | Likely cause |
| --- | --- | --- |
| The first click does nothing | **Abilities** line; the grant's **Input Tags** | The grant does not list `input.attack`; the **Entry** has no way on that input, or its move is cooling down, cannot be paid for, or its **Required Tags** are not met; a gate of the ability refused it, its own cooldown or **Cost** among them (the reason is on the line) |
| The second click does nothing | The way's **Window**; the montage | Clicked before the window opened (the press is not kept); the way names a window the montage has not got, which is never open (red under the way's **Window** row); the **Combo Window** was put on a clip, which the graph does not read |
| The next swing waits for the end of the last one | The move's **Cancel Point** | The montage has no **Combo Cancel Point** (`Plays out (the montage marks none)`), or names one it has not got (red) |
| Mashing breaks the string | The windows | Only the first queued press counts; an own key pressed when no window takes it, before its windows are past, does nothing; see [How the Next Move Is Chosen](./choosing-the-next-move.md) |
| A swing starts, then fades out at once, and the string ends | The server's view | The server refused the press: a cooldown or tag only it knew of, or the player's game was more than 0.25 s ahead of a window. Common on a laggy connection with short windows |
| The last swing ends a moment later on the server than on screen | | The server's 0.25 s wait for a late press |
| No damage | The ability's graph | The damage is on **Play Montage And Wait**'s **On Notify Begin**: a combo has none, use **Event On Combo Move Notify**; the notify is not a **Montage Notify**, or its name differs from the one the graph checks |
| The swings fight each other, or the string never starts | **Event Activate Ability** | It plays a montage, or reaches **End Ability** |
| Other players do not see a move's tag | | **Owned Tags** and **Committed Tags** are not sent |
| A mob's combo never starts on **Press Input Tag** | The grant | Its **Input Tags** do not list the tag; or the script ran on a player's game rather than the server |
