# Multiplayer

In a multiplayer game every player's game has its own copy of each body, and the server has one more. This page says which copy plays a montage, how the others come to show it, how the player steering a body can play a montage ahead of the server without it playing twice, and what the server checks when a montage carries that body.

```mermaid
flowchart LR
    O["Steering player's game"] --> S["Server"]
    S --> W["Other players' games"]
    S --> O
```

## Who Runs What

| | Server | The steering player's game | Other players' games |
| --- | --- | --- | --- |
| Advances montages | Yes, on the game tick | Yes, every frame (on the tick while nothing draws the body, as in first person) | Yes, every frame |
| Fires montage notifies | Yes | Yes | Yes |
| Works out the pose | No, unless **Server Pose Evaluation** says so | Yes | Yes |
| Moves the body by root motion | Yes | Yes, for montages it predicted | No: shows the server's movement |
| Runs the Animation Blueprint's Event Graph | No | Yes | Yes |
| Sends montages to the others | Yes | No: a player's game never sends its montages | No |

The server is the one that decides. A montage the server plays reaches everyone; a montage a player's game plays stays on that game, unless the server plays it too.

## Playing on the Server

Play the montage from something that runs on the server: a Script's **Server RPC** entry, a script reacting to a hit or to the AI, an ability's server run, Java on the server side.

| | |
| --- | --- |
| Who sees it | Every player whose game has the body. A player who starts seeing the body later gets the montage at the position the server has it |
| When it is sent | At once on every change (a play, a stop, a jump, a relink, a rate, a section boundary, an end), and once a second while anything plays |
| What is sent, per play | The montage's reference, the play's id and prediction key, its position (to a thousandth of a second), rate, whether it is blending out and over how long, its section and every section's link |
| Groups | Each player's copy stops the montages of its group, even if the server played it with **Should Stop All Montages** off |

### What the Other Players' Games Do

| | |
| --- | --- |
| Start | A body the player does not steer is drawn a few frames behind the server, so its montages are started when that delayed picture reaches the moment they started: a swing lands together with the lunge carrying it |
| Drift | Each copy plays on its own clock. When it is more than 0.1 s from the server's position, it is moved there; moved forward, the notifies in between fire; moved back, none fire twice |
| Sections | When the server is in another section, the copy goes to the start of that section, unless it has already moved on to where the server's own link leads |
| Links, rate | The server's links and rate are taken as sent |
| Stop | When the server stops a montage, the copy stops it over the same blend. When the server no longer lists a play at all, the copy stops it over the montage's own **Blend Out** |
| A montage the copy cannot find | Not played, and logged once (`a replicated montage names … which this side cannot resolve`): every player needs the montage asset |

## Playing on a Player's Game Only

A montage played on one player's game stays there: the Event Graph of a blueprint (which only runs on players' games), a script entry that runs only on the client (an **Input Action** entry), Java on the client side.

| Good for | Not for |
| --- | --- |
| Something only that player needs to see: a cosmetic fidget, a menu pose | Anything the others must see, anything that decides gameplay |

A montage the server plays later in the same group stops it, as on any copy. A root-motion montage played this way on a body the player steers is pulled back, see [Root Motion](#root-motion).

## Playing Ahead of the Server

The player steering a body should not wait a round trip for their own attack. Their game plays the montage at once under a **prediction key**; the server plays the same montage under the same key; when the server's report comes back, the player's game recognises its own play by the key and does not start a second one.

```mermaid
flowchart LR
    K["Key pressed"] --> P["Play Montage, key made"]
    P --> R["Server RPC with Key"]
    R --> S["Server: Play Montage, same key"]
    S --> W["Others: played"]
    S --> M["Owner: matched"]
```

| From | How |
| --- | --- |
| An ability | Nothing to do: **Play Montage And Wait** files both copies of the ability under the ability's own key |
| A Script | **Play Montage** on the player's game, with **Prediction Key** 0: a key is made, read it from the **Async Task**'s **Key**. Send it up: **Call Server RPC** with an Integer parameter, and in that **Server RPC** entry run **Play Montage** with the key in its **Prediction Key** |
| **Montage Play** (component function) | Cannot be predicted this way: it hands back no key |

<!-- check: link the scripting chapter's RPC page (Server RPC, Call Server RPC, Switch Has Authority) once it exists -->

| On the steering player's game, its own play | |
| --- | --- |
| Position | Never corrected: it is meant to be ahead of the server by the round trip |
| Stopped by the server's reports | No: the server ending the montage on its own clock does not cut the player's copy |
| Sections the server names | Obeyed, except right after the player jumped or relinked (see below) |
| Taken back | Only when the server refuses an ability the player predicted: faded out over 0.25 s |

::: warning Without the key
A montage played on both sides with no key is two plays to the player's game: the server's report arrives as a new play, which stops the player's own as interrupted. Attacks then start twice and **On Interrupted** fires on the first.
:::

### Steering Ahead of the Server

| Called on the steering player's game | There | The server |
| --- | --- | --- |
| **Montage Jump To Section** (component) | Jumps at once. The server's older reports, still naming the section it left, are ignored until one arrives at the new section | Not told: send your own Server RPC and jump there too |
| **Montage Set Next Section** (component) | Relinks at once, and keeps its link against the server's reports until one shows the same link | Not told: relink there too, as early as you can |
| **Montage Set Play Rate** (component) | Changes at once, and keeps its rate against the server's reports until one shows the same rate | Not told: change it there |
| **Montage Stop** (component) | Stops it there only. A predicted play stopped this way is not started again by the server's reports | Not told |
| An ability's **Montage Jump To Section**, **Montage Set Next Section Name** | At once, held against the server's older reports | Asked automatically |
| An ability's **Montage Stop** | There only | Not asked |

A rate or link set by the server reaches the other players on its next report.

## Root Motion

Who moves a body by a montage's travel depends on who played the montage and who steers the body:

| Played | The travel |
| --- | --- |
| On the server, for a body the server moves (a mob) | Moved there; the players see it with the rest of the body's movement |
| Predicted by the player steering the body, under a prediction key, and played on the server under the same key | Rides the player's movement requests, checked by the server as below |
| On the steering player's game only | Runs there at first, but the server has no play to check it against: after half a second it takes the travel back and the player is pulled to where the server has the body. The log says why |
| On the server only, for a body a player steers | The server moves the body. The player's own game does not predict that travel (it drops it, with a line in the log) and is corrected to the server's <!-- check: a server-only root-motion montage on a player-steered body: the owning client's copy has no prediction key, so MontageRootMotionBridge.carry drops the travel there and the server's move corrects the client; confirm this is the intended experience --> |
| On another player's game (a copy it watches) | Never moved there: the server's movement is shown |

The travel of a montage the steering player predicted rides that player's movement requests, so the player's game and the server start carrying the body on the same movement step. Only the timing is the player's to give: which montage, how fast and from where are checked against the server's own play under the same key.

| The server | |
| --- | --- |
| Rate and mix mode | Always its own play's |
| Turning | The stricter of the two: a player may lock its own turning, not unlock what the server's play locks |
| Position | Must be within 0.5 s of the server's play |
| Its play has not happened yet | The travel runs on the player's word, no faster than normal, for up to half a second, waiting for the server's play to bear it out |
| Its play ended | The player's game has a second to say the travel ended too, then the server ends it itself |

| Refused when | The log line contains | Usual cause |
| --- | --- | --- |
| The request carries no key | `carried no prediction key` | Played without a key: the server cannot hold it to anything |
| The server's play under that key is another montage | `is another montage` | Two different montages passed |
| An earlier travel on this body was refused, and this one's play has not reached the server yet | `since an earlier travel on this body came to nothing` | The refusal before it: the server is waiting for a travel it can match on arrival |
| No play under the key within half a second | `nothing there played it under prediction key` | The script did not send the **Key** to the server's **Play Montage** |
| The play ended and no end followed within a second | `the owner's cancel did not follow` | |

A refused travel is taken back: the player is pulled to where the server has the body. After a refusal the server runs nothing on that player's word again until a travel matches its play the moment it arrives. Each kind of refusal is written to the log once.

## Notifies on Each Side

Montage notifies fire on the server and on every player's game that plays the montage: anything that must happen once goes behind **Switch Has Authority**. Which notify does what on each side: [Where Montage Notifies Fire](./notifies-and-curves.md#where-montage-notifies-fire).

## What Is Not Sent

| | |
| --- | --- |
| A montage played from Java without a reference | Plays on that side only |
| A montage played on a player's game | Stays there |
| A pause from Java | Only the position it holds is sent |
| Gameplay cues on montage notifies | Each side plays its own |
| Curves, the pose | Each player's game works them out |
| The editor's preview | Not in a world |

A player's combo attack, as the three games see it over time (each column runs downwards):

```mermaid
flowchart TB
    subgraph O["Other player's game"]
        O1["A few frames later: the swing starts with the lunge"] --> O2["Hit2 follows the server's link"]
    end
    subgraph S["Server"]
        S1["Play Montage under the same key"] --> S2["Report to every player"]
        S2 --> S3["Hit1 relinked to Hit2"]
        S3 --> S4["Next report carries the link"]
    end
    subgraph A["Attacker's game"]
        A1["Attack key: the swing starts at once, key made"] --> A2["Server RPC with the key"]
        A2 --> A3["Server's report matched by the key"]
        A3 --> A4["Window1 open: Hit1 relinked to Hit2"]
        A4 --> A5["Server RPC: relink"]
    end
    A2 --> S1
    S2 --> A3
    S2 --> O1
    A5 --> S3
    S4 --> O2
```

## Checklist

| You want | Do |
| --- | --- |
| A mob's attack everyone sees | Play it on the server |
| A player's attack, responsive and seen by all | An ability with **Play Montage And Wait**, or Play Montage on the player's game plus a Server RPC carrying the **Key** to a Play Montage on the server |
| A combo continued by the player | Relink or jump on the player's game for responsiveness, and do the same on the server through a Server RPC (an ability's own functions do both) |
| Damage in a window | **On Montage Notify Begin** in a Script, behind **Switch Has Authority** |
| A purely cosmetic animation for one player | Play it on their game only |
