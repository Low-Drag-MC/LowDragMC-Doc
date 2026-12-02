# Gameplay Cues

A gameplay cue is the part of a hit, a heal or a poison that players see and hear: the spark, the puff of smoke, the sound. Effects, abilities, scripts and montages play a cue by naming a `cue.*` tag. A **Gameplay Cue** asset says what that tag looks and sounds like. Cues change nothing in the game: they are drawn on players' games and in the editor, and the server never plays them.

```mermaid
flowchart LR
  E[Effect: Gameplay Cues] --> T[cue tag]
  A[Ability: cue nodes] --> T
  S[Script: cue nodes] --> T
  N[Montage: cue notify] --> T
  T --> C[Gameplay Cue asset]
  C --> F[FX and sounds on the body]
```

## The Four Moments

Every cue event is one of four moments. Which ones a cue hears depends on what plays it.

| Moment | When | Played by |
| --- | --- | --- |
| **On Active** | The cue goes on: a lasting effect lands or wakes up, **Add GameplayCue** runs | Only players who saw it go on |
| **While Active** | Straight after On Active, and again for a player who comes into view while the cue is on | Every player who can see the body |
| **Executed** | A one-off: an instant effect lands, a periodic effect ticks, **Execute GameplayCue** runs | Every player who can see the body |
| **Removed** | The cue comes off: the effect ends or goes dormant, **Remove GameplayCue** runs | Every player who can see the body |

| What plays it | Moments it sends |
| --- | --- |
| An **Instant** effect | Executed |
| A **Has Duration** or **Infinite** effect | On Active and While Active as it lands, Removed as it ends. Going dormant sends Removed, and waking up sends On Active and While Active again |
| The same effect with a **Period** | The above, and Executed on every tick |
| A stack landing on an effect already there | On Active and While Active again, unless the effect's **Suppress Stacking Cues** is on |

While a lasting effect is on, the body holds its cue tags. **Is Gameplay Cue Active** and every tag condition can read them. Effects are covered in [Effects](./effects/index.md), periods and stacks in [Duration, Period and Stacking](./effects/duration-and-stacking.md).

## The Gameplay Cue Asset

<figure><img src="/assets/entitystudio/gameplay/cue-editor.webp" alt="my_hit_cue open in its tab, Saved: Gameplay Cue Tag cue.hit, Style Burst, Is Override on; Burst Effects open with one Particles row, FX photon:ares_wither_queen/hit, and one Sounds row, Sound minecraft:entity.player.attack.strong with its Preview Play button; Application Effects, Looping Effects, Recurring Effects and Removal Effects folded"><figcaption><code>my_hit_cue</code> from the example below: <b>Burst</b>, one FX and one sound in <b>Burst Effects</b>. The picture still shows the four <b>Looping</b> groups folded below; the editor now hides them for a <b>Burst</b> cue.</figcaption></figure>

Make one in the **Resources** panel: **Gameplay Abilities** → **Gameplay Cues**, your folder, right-click empty space → **Add a New Resource**, and **Rename** it. It is saved as `<name>.es_gameplay_cue.nbt`. Double-click it to open it in a tab of its own, with **Save** and the **Saved** / **Unsaved changes** line, as an effect has. Edits are lost if the tab is closed without saving. A saved cue plays at once in a running game, without a restart.

A cue asset is found by its tag, never by its file name: nothing names the file. The asset has to be in the library of the prefab it plays on.

### The Top Rows

| Row | Default | What it does |
| --- | --- | --- |
| **Gameplay Cue Tag** | Empty | The tag this asset answers. It also answers every child of the tag that no asset of its own answers: a `cue.hit` asset plays for `cue.hit.blocked` too, unless a `cue.hit.blocked` asset exists. Empty: it never plays |
| **Style** | **Burst** | **Burst**: plays its **Burst Effects** on every Executed and keeps nothing. **Looping**: one per body for as long as the cue is on, played from the other four groups |
| **Is Override** | On | On: when this asset answers a child tag, the parent's asset does not play as well. Off: the next parent's asset plays after this one |

### What Each Style Plays

The editor shows only the groups of the chosen **Style**: **Burst Effects** for **Burst**, the other four for **Looping**. Rows in the hidden groups are kept, and are there again when you switch back. Only the groups of the chosen style ever play.

| Group | Style | Plays |
| --- | --- | --- |
| **Burst Effects** | Burst | Once on every Executed. On Active, While Active and Removed play nothing |
| **Application Effects** | Looping | Once as the cue goes on (On Active), only for players who saw it go on |
| **Looping Effects** | Looping | From While Active until Removed. Started once, however many effects play the cue. On Removed, its FX are let fade out and its sounds fade as their rows say |
| **Recurring Effects** | Looping | On every Executed while the cue is on: each tick of a periodic effect |
| **Removal Effects** | Looping | Once as the cue comes off (Removed) |

::: warning A Burst cue on a lasting effect plays nothing
A **Has Duration** or **Infinite** effect with no **Period** never sends Executed. A **Burst** cue named on it stays silent, and the effect editor says so in yellow under that cue row: *Plays nothing: a Burst cue on a lasting effect*. Give the effect a period, or make the cue **Looping** and fill its **Application Effects** or **Looping Effects**.
:::

Two effects playing the same Looping cue keep it on until the last of them comes off: Removal plays once, at the end.

Each group has a **Particles** list and a **Sounds** list. Press **+** to add a row. A row with no FX or no sound picked is skipped.

### Particle Rows

| Row | Default | What it does |
| --- | --- | --- |
| **FX** | None | The Photon FX to play. Type to search |
| **Bone** | Empty | Where on the body, by bone name, typed by hand. Empty: the body itself. Unused when the cue plays at a hit or a location |
| **Attached** | Off | Follow the body or the bone after spawning. Off: it stays where it spawned. A cue played at a hit or a location never follows |
| **Offset** | 0, 0, 0 | Moves it from where it spawns, in that place's own frame |
| **Rotation** | 0, 0, 0 | Euler degrees, X Y Z, on top of the place it spawns at |
| **Scale** | 1, 1, 1 | Its size |
| **Chance To Play** | 1 | 0 to 1: how likely it is to play each time |
| **Locally Controlled Source** | **Instigator** | Whose control the policy below asks about: **Instigator**, whoever caused the effect, or **Target**, the body it plays on |
| **Locally Controlled Policy** | **Always** | **Always**; **Local Only**, only on the game of the player who controls the source (a flash for that player alone); **Not Local**, on everyone else's game |

### Sound Rows

| Row | Default | What it does |
| --- | --- | --- |
| **Sound** | `minecraft:ui.button.click` | A sound the game has registered, by its id. Type to search. The **Play** button beside it plays it at this row's **Volume** and **Pitch** |
| **Bone** | Empty | As for particles |
| **Attached** | Off | Follow the body or the bone while it plays. A sound played at a hit stays at the hit either way |
| **Volume** | 1 | 0 to 4. 1 is the sound as registered |
| **Pitch** | 1 | 0.5 to 2 |
| **Looping Fade Out Duration** | 0.5 | **Looping Effects** only: seconds the sound takes to fade as the cue comes off. 0 stops it at once |
| **Looping Fade Volume Level** | 0 | **Looping Effects** only: the volume it fades to before it stops |
| **Chance To Play** | 1 | As for particles |
| **Locally Controlled Source** / **Policy** | **Instigator** / **Always** | As for particles |

A new sound row starts on the click sound, so change it before saving.

There is no preview in the cue editor besides the **Play** button: try a cue in the game.

### Where It Plays

Each FX and sound picks its place in this order:

1. **At the hit.** The effect that played it landed by a hit that blocked (a trace, an attack): it plays at the impact point, turned to face out of the surface.
2. **At the location it was given.** **Make Gameplay Cue Parameters From Hit Result** gives one.
3. **On the body**, at **Bone**, or at the body itself (where it stands, its feet) when **Bone** is empty.

### Which Asset Answers

| Case | What plays |
| --- | --- |
| An asset for the exact tag | That one |
| None for the tag, one for its parent | The parent's: a `cue.hit` asset plays for `cue.hit.spark` |
| An asset for the tag and one for its parent | The tag's. With its **Is Override** off, the parent's plays after it |
| Two assets with the same tag | Whichever the library lists first. Saving one whose tag another asset already answers shows a **Cue Tag Already Answered** notice naming the other, and the game's log says which plays. Keep one asset per tag |
| A cue registered from Java for the same tag | The Java one. See [Abilities and Cues in Java](./java/abilities.md#registering-one) |
| No asset for the tag or any parent | Nothing, and nothing is logged |

## Four Ways to Play a Cue

### From an Effect

An effect's **Gameplay Cues** group:

| Row | Default | What it does |
| --- | --- | --- |
| **Cues** | Empty | One row per cue. Each row plays its **Cue Tags** at the moments the effect sends, see [The Four Moments](#the-four-moments) |
| → **Cue Tags** | Empty | The tags to play, `cue.something` by convention |
| → **Magnitude Attribute**, **Min Level**, **Max Level** | Empty, 0, 0 | Numbers handed to the cue (how much the hit did, the level scaled from 0 to 1). A **Gameplay Cue** asset does not read them; only a cue written in Java does |
| **Require Modifier Success To Trigger Cues** | On | An execution plays its cues only if something it did landed: a hit on a body without the attribute plays nothing. An effect with nothing to execute always plays them |
| **Suppress Stacking Cues** | Off | Off: a second application stacking onto this one plays On Active and While Active again. On: only the first does |

::: warning Effects on a body without an Ability System play no cues
A vanilla zombie has no **Ability System**: effects still hurt it, but none of their cues play on it. A spark on a zombie has to come from the attacker's ability, as in [the first example](#example-a-spark-where-the-blade-lands). See [Vanilla Health and Damage](./vanilla-health-and-damage.md#an-es-hit).
:::

### From an Ability

In an ability graph's **Gameplay Cues** folder. They play on the ability's own body.

| Node | Pins | Moment |
| --- | --- | --- |
| **Execute GameplayCue On Owner** | **Gameplay Cue Tag**, **Effect Context** (unwired: this ability on its body) | Executed |
| **Execute GameplayCueWithParams On Owner** | **Gameplay Cue Tag**, **Gameplay Cue Parameters** | Executed, with the ability's level |
| **Add GameplayCue To Owner** | **Gameplay Cue Tag**, **Effect Context**, **Remove On Ability End** (on) | On Active and While Active, until removed |
| **Add GameplayCueWithParams To Owner** | **Gameplay Cue Tag**, **Gameplay Cue Parameters**, **Remove On Ability End** (on) | The same, with the parameters given and the ability's level |
| **Remove GameplayCue From Owner** | **Gameplay Cue Tag** | Removed |

On the player's own game, a cue played by a predicted ability plays at once. The server sends it to everyone else, and the player's game does not play the server's copy a second time. See [Abilities](./abilities/index.md#two-sides-predicted-and-decided) for how a predicted ability runs.

### From Any Script

| Node | What it does |
| --- | --- |
| **Execute GameplayCue On Actor (Burst)** | Plays an Executed on **Target** (unwired: the script's own body), with the **Parameters** given |
| **Add GameplayCue On Actor (Looping)** | Puts the cue on **Target** until it is taken off |
| **Remove GameplayCue On Actor (Looping)** | Takes it off |
| **Make Gameplay Cue Parameters From Hit Result** | Parameters that play the cue where a hit landed, facing along the surface. Feed it a trace's **Blocking Hit** |
| **Is Gameplay Cue Active** | Whether the body holds the cue's tag, from an effect or from Add |

**Target** is an ES object, so these nodes cannot reach a vanilla mob. On a body with an **Ability System** they play only when the script runs on the server, which sends the cue to every player. On a player's game they do nothing, and the log says so once for each node. On a body without one, they play on the game that ran the script and nowhere else.

### From a Montage

The **GameplayCue (Burst)** and **GameplayCue (Looping)** notifies play a cue on the body the montage animates. Each game that plays the montage plays the cue itself, and nothing is sent. See [GameplayCue (Burst) and GameplayCue (Looping)](../animation/montages/notifies-and-curves.md#gameplaycue-burst-and-gameplaycue-looping).

## Example: a Spark Where the Blade Lands

The ability on your left click already traces a line and hurts what it hits: `my_combo`, at every move's `Hit` ([Your First Combo](./combos/first-combo.md#_4-make-the-ability)), or `my_attack` if you skipped the combo section ([Your First Ability](./first-ability.md)). The chain is the same in both. Now the hit gets a spark and a sound.

1. **Resources** → **Gameplay Abilities** → **Gameplay Cues**: in your folder, **Add a New Resource**, rename it `my_hit_cue`, double-click it.
2. **Gameplay Cue Tag**: `cue.hit` (in the picker under `cue`, shown as `cue.hit [Hit]`). **Style**: **Burst**.
3. **Burst Effects** → **Particles** → **+**. **FX**: type `hit` and pick `photon:ares_wither_queen/hit`, the hit burst from the animation chapter's [es-wiki-fx.zip](/assets/entitystudio/animation/es-wiki-fx.zip).
4. **Burst Effects** → **Sounds** → **+**. **Sound**: `minecraft:entity.player.attack.strong`. Press **Play** to hear it.
5. **Save**.
6. Open that ability (`my_combo`). Carry on from the last node the trace leads into (the one that applies `my_poison`, or the one that applies `my_damage` if the poison is not there):

   | Node | Settings / wired to |
   | --- | --- |
   | **Branch** | On the **Hit** of **Line Trace By Channel**. **True** → Execute GameplayCueWithParams On Owner |
   | **Make Gameplay Cue Parameters From Hit Result** | **Hit Result** ← the trace's **Blocking Hit** |
   | **Execute GameplayCueWithParams On Owner** | **Gameplay Cue Tag** `cue.hit`; **Gameplay Cue Parameters** ← the node above |

7. **Save**.

In the game, swing at a zombie: the burst and the sound go off where the line met it. A swing at a wall sparks on the wall, because the trace stops on blocks. A swing at nothing plays nothing: without the **Branch**, a miss would play the cue at your own feet, since a missed trace gives the parameters no location.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/hit-spark.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/hit-spark.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/hit-spark.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/hit-spark.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Steps 1 to 5 in the editor: <code>my_hit_cue</code> made, <code>cue.hit</code>, <b>Burst</b>, the hit burst and the strong attack sound, <b>Save</b>. Then in the game, with step 6 done: the burst where the line meets the zombie, on the wall where it meets a wall, and nothing for a swing at the air.</figcaption>
</figure>

The cue is played by the attacker's ability, on the attacker's body, at the place the hit gives. That is why it shows on a zombie: an effect's cue would be played on the zombie, which has no **Ability System** and plays none.

## Example: Poison Puffs on Each Bite

`my_poison` ([Example: a Poisoned Blade](./effects/duration-and-stacking.md#example-a-poisoned-blade)) bites once a second. Each bite can play `my_hit_cue` too.

1. Open `my_poison`. **Gameplay Cues** → **Cues** → **+**. **Cue Tags**: `cue.hit`. **Save**.
2. Poison yourself: `/es effect apply @s my_poison`. Each bite plays the burst at your feet and the sound. With **F3 + E** on, the **Effects** line shows the time to the next tick counting down.
3. Swing at a zombie: the spark from the first example still plays where the blade lands, but the bites after it play nothing on the zombie: it only flashes red once a second as the poison bites.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/poison-cue.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/poison-cue.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/poison-cue.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/poison-cue.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>/es effect apply @s my_poison</code>: a burst at your feet with each of its five bites, the <b>Effects</b> line of <b>F3 + E</b> counting down. Then two swings at a zombie: the first example's spark where the blade lands, and the bites after it play nothing on the zombie, which only flashes red.</figcaption>
</figure>

The poison is periodic, so each bite sends Executed, which a **Burst** cue answers. On yourself the bite has no hit to play at, so it plays on the body, at its feet. On the zombie the bite still lands, as damage, but the zombie has no **Ability System** and plays no cues.

## Recipes

| Want | Do |
| --- | --- |
| A spark on whatever a blow hits, vanilla mobs included | From the ability: **Make Gameplay Cue Parameters From Hit Result** → **Execute GameplayCueWithParams On Owner**, as in the first example |
| Smoke for as long as a body is poisoned | A **Looping** cue with the smoke in **Looping Effects**, **Attached** on; the poison's **Cue Tags** names it. Shows on bodies with an **Ability System** only |
| A flash as a buff starts and a puff as it ends | A **Looping** cue: **Application Effects** and **Removal Effects** |
| A glow for as long as an ability runs | **Add GameplayCue To Owner** with **Remove On Ability End** on |
| A flash only the player who did it sees | **Locally Controlled Policy** **Local Only**, **Locally Controlled Source** **Instigator** |
| A whoosh on every swing | A **GameplayCue (Burst)** notify on the montage, see [GameplayCue (Burst) and GameplayCue (Looping)](../animation/montages/notifies-and-curves.md#gameplaycue-burst-and-gameplaycue-looping) |
| One spark in five | **Chance To Play** 0.2 |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| Nothing plays on a zombie | The effect's cues do not play on a body without an **Ability System**. Play the cue from the attacker's ability |
| Nothing plays from a lasting effect | A **Burst** cue on an effect without a **Period**: see [What Each Style Plays](#what-each-style-plays) |
| Nothing plays at all | No asset answers the tag, the asset's **Gameplay Cue Tag** is empty, or the asset is not in the prefab's library. Nothing is logged for a cue nobody answers |
| A different asset plays than expected | Two assets have the same tag, or the tag's own asset is missing and a parent's answers |
| A **Execute GameplayCue On Actor** node does nothing | It ran on a player's game for a body with an **Ability System** (the log says so): run it on the server |
| The cue plays at the attacker's feet | It was played with no hit and no location: a missed trace, or **Execute GameplayCue On Owner** without parameters |
| Two sparks on one hit | The ability plays the cue and the effect names it too, on a target that has an **Ability System**. Keep one |
| **Magnitude Attribute** changes nothing | A **Gameplay Cue** asset does not read it |

There is no debugger view or command for cues. To check that a cue fires, give it a loud sound first.
