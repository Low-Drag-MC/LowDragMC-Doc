# Blending In and Out

A montage never pops on or off: it fades in over the graph's pose, and fades back out when it ends or is stopped. This page covers the blend settings, per-bone blend profiles, every way a montage can end, and what an interruption changes.

```mermaid
flowchart LR
    P["Play"] --> I["Blend In"]
    I --> F["Full weight"]
    F --> O["Blend Out"]
    O --> E["Ended"]
```

## Blend In and Blend Out

**Blend In** and **Blend Out** in **Basic Settings** are two groups of the same four rows:

| Row | Default | What it does |
| --- | --- | --- |
| **Time** | 0.25 | Seconds the blend takes. 0 cuts straight in or out |
| **Blend Option** | **Hermite Cubic** | The shape of the blend, each drawn beside its name. The same fifteen shapes a transition's Blend Mode offers: **Linear**, **Cubic**, **Hermite Cubic**, **Sinusoidal**, **Quadratic In Out**, **Cubic In Out**, **Quartic In Out**, **Quintic In Out**, **Circular In**, **Circular Out**, **Circular In Out**, **Exponential In**, **Exponential Out**, **Exponential In Out**, **Custom**. See [Blend Mode](../animation-blueprint/anim-graph/state-machines.md#blend-mode) for what each looks like |
| **Custom Curve** | Linear | Shown with **Custom** only. Left to right is the blend's progress, bottom to top how far in the montage is, kept between 0 and 1. Edited like any curve field, see [Editing a Curve Field](../clips/curves.md#editing-a-curve-field). Kept when another shape is picked, so going back to Custom does not lose it |
| **Blend Profile** | **None** | A per-bone table on the skeleton, by name: the bones it lists blend sooner or harder than the rest, so the sword arm arrives before the legs. Only **Time Factor** and **Weight Factor** profiles are offered. See [Blend Profiles](#blend-profiles) |

The blend out shape is the same whether the montage ends by itself or is stopped; a stop may ask for its own time.

| Shape | Feels |
| --- | --- |
| **Hermite Cubic** (default) | Eases in and out: soft at both ends |
| **Linear** | Even all the way; the start and end of the blend can be seen |
| **Exponential Out**, **Circular Out** | Fast at first, then settles: an attack that should snap into place |
| **Exponential In**, **Circular In** | Slow at first, then quick: a recovery that lingers before letting go |

## What the Weight Does

The **weight** is how much of its slot a montage covers: rising from 0 to 1 over **Blend In**, held at 1, falling to 0 over **Blend Out**.

| A 1 s montage, 0.25 s blends | Weight |
| --- | --- |
| 0 to 0.25 s | Rising, in the **Blend In** shape |
| 0.25 to 0.75 s | 1: the montage alone on its slot. **On Montage Blended In** fires as it arrives |
| 0.75 to 1.0 s | Falling, in the **Blend Out** shape. **On Montage Blending Out** fires as it starts |
| 1.0 s | 0: gone. **On Montage Ended** fires |

| Reads the weight | |
| --- | --- |
| The pose in the slot | Montage over source, by the weight. See [What a Slot Does Each Frame](./slots-and-groups.md#what-a-slot-does-each-frame) |
| Curves | Added in by the weight |
| Notifies | Fire as long as the weight is above their **Trigger Weight Threshold** (almost 0 by default), from the montage's first frame. See [Notifies While Blending](./notifies-and-curves.md#notifies-while-blending) |
| Root motion | Does **not** follow the weight: the travel is applied whole, from the first frame, whatever the blend |

## Short Montages

With the default **Blend Out Trigger Time** (-1), a montage starts blending out **Blend Out** time before its end. If that moment comes before it has finished blending in, it never reaches full weight: the blend out starts from wherever the blend in got to.

| `swing` (one `swing_right`, 0.3 s) | Blend In 0.25, Blend Out 0.25 (defaults) | Blend In 0.05, Blend Out 0.1 |
| --- | --- | --- |
| Blend out starts at | 0.05 s | 0.2 s |
| Weight there | About 0.1 | 1 |
| On screen | A faint twitch of the arm | The whole swing |

<!-- check: confirm in the preview that `swing` with the default 0.25 / 0.25 blends barely shows (MontageInstance.advance starts the auto blend out when 0.25 s remain) -->

::: tip Rule of thumb
Keep **Blend In** + **Blend Out** at or under the montage's length, and much shorter for fast moves. For a montage of several sections, the blend out counts from the end of the section it ends in, not the end of the montage.
:::

## How a Montage Ends

A montage plays section after section along their links. It ends where it reaches the end of a section whose **Next Section** is **None** (see [Sections](./sections.md)).

| Auto Blend Out | Blend Out Trigger Time | At the end |
| --- | --- | --- |
| On | -1 | The blend out starts **Blend Out** time before the end and finishes exactly as the montage does |
| On | 0 or more | The blend out starts that many seconds before the end and takes the **Blend Out** time. If that runs past the end, the last frame is held while it fades |
| Off | Not used | The montage stays on its last frame at full weight until something stops it |

| A 1 s montage, **Blend Out** 0.25 | Blend out runs | The montage is gone at |
| --- | --- | --- |
| Trigger -1 | 0.75 to 1.0 s | 1.0 s |
| Trigger 0 | 1.0 to 1.25 s, on the last frame | 1.25 s |
| Trigger 0.5 | 0.5 to 0.75 s | 0.75 s: the last quarter never shows, and its notifies never fire |
| **Auto Blend Out** off | Never, by itself | When stopped |

::: warning A montage that never ends by itself
With **Auto Blend Out** off, the montage only ends when stopped, so a **Play Montage** node never reaches **On Completed**: it hears **On Interrupted** instead. Parked on its last frame it answers **Montage Is Playing** false but **Montage Is Active** true.
:::

Played backwards, a montage ends at the start of a section nothing leads to, and blends out the same way.

## Ways a Montage Ends

| What ends it | Interrupted | Blends out over |
| --- | --- | --- |
| It reaches the end of a section leading nowhere | No | Its own **Blend Out**, timed as in the table above |
| **Montage Stop** | Yes | Its own **Blend Out** shape and profile, for **In Blend Out Time** seconds (-1: its own time) |
| Another montage of its group starts | Yes | The newcomer's **Blend In**: its time, shape and profile. The two crossfade |
| Another montage with root motion starts | Yes | The newcomer's **Blend In** |
| The ability playing it ends or is cancelled, or the ability calls **Montage Stop** | Yes | Its own **Blend Out** (or the time the ability's Montage Stop asks for) |
| The server refuses an ability a player's game predicted | Yes | 0.25 s |
| On another player's game: the server stopped it | Yes | The time the server's stop used |
| On another player's game: the server no longer lists the play at all | Yes | Its own **Blend Out** |
| The **Animation Blueprint** component is disabled, or its blueprint is rebuilt | As it stood <!-- check: MontagePlayer.terminateAll ends plays with the interrupted flag as it stood, so a montage that was never stopped reports Interrupted false here (and Play Montage says On Completed); confirm this is intended --> | Nothing: every montage ends at once, **On Montage Ended** with no **On Montage Blending Out** before it |

Stopping a montage that is already blending out only ever shortens its blend: a second stop with a longer time changes nothing, and it does not report blending out again.

## Interrupted or Not

| | Ended at its end | Interrupted |
| --- | --- | --- |
| **Play Montage** says | **On Blend Out**, then **On Completed** | **On Interrupted** |
| **On Montage Blending Out**, **On Montage Ended** | **Interrupted** false | **Interrupted** true |
| Notifies while it blends out, **Is Montage Window Open** | Still fire; open windows stay open | None fire from the cut; windows close. In full: [Notifies While Blending](./notifies-and-curves.md#notifies-while-blending) |
| Root motion | Keeps carrying the body through the blend out | Stops at the moment of the cut, while the picture fades. See [Root Motion](./root-motion.md#how-the-travel-ends) |
| On screen | The same either way: the pose fades over the blend | |

## Stopping a Montage

| Call | Stops |
| --- | --- |
| **Montage Stop** (component) | The montage named, or every playing one when **Montage** is empty. See [Component Functions](./playing.md#component-functions) |
| **Montage Stop** (ability) | The montage the ability is playing, only while it is still the body's current one |
| `MontagePlayer.stop` / `stopInstance` (Java) | One montage, every montage, or one play by its id. See [Java API](./playing.md#java-api) |

| **In Blend Out Time** | |
| --- | --- |
| -1 (default) | The montage's own **Blend Out** time |
| 0 | Cut: gone on the next update |
| Any other | That many seconds, in the montage's own **Blend Out** shape |

**Montage Stop** reaches only montages that are not already blending out (see [A montage blending out is not playing](./playing.md#component-functions)). A montage blending out cannot be hurried by it; a newcomer of its group re-times it when the newcomer's **Blend In** is shorter than this montage's blend out time: the weight then fades from where it is over the newcomer's **Blend In**.

## Blend Profiles

A **blend profile** is a named table on the skeleton that gives some bones their own blend: the sword arm arrives at the swing before the legs do, or leaves it last. Profiles are made in the skeleton's editor, on a skeleton of your own (an imported one is read only). See [Skeletons](../../assets-and-import/model-assets.md#skeletons).

A montage takes **Time Factor** and **Weight Factor** profiles; what a bone's number means in each (and that bones the profile does not list blend with the montage) is under [Blend Profile](../animation-blueprint/anim-graph/state-machines.md#blend-profile). What is particular to montages is which profile a blend uses:

| Which profile is used | |
| --- | --- |
| While blending in | The **Blend In** group's **Blend Profile** |
| While blending out at its end, or on **Montage Stop** | The **Blend Out** group's |
| When pushed out by another montage of its group | The newcomer's **Blend In** profile |
| Once a blend has finished | None: at full weight every bone is the montage's |

**Example.** On a copy of the `es_player` skeleton, add a **Time Factor** profile `RightArmFirst` that gives `shoulder_r` and the bones under it 0.4. Make a montage `bow_draw` of `bow_aim_right` with a **Blend In** of 1 s, point its **Preview Skeleton** at that copy, then set its **Blend In** → **Blend Profile** to `RightArmFirst`: the right arm is fully in after 40% of the blend in, and the rest of the body follows over the whole second. A held pose like the bow's shows it best; in a swing the arm moves all through the blend anyway, which hides when it arrives. In the game, the **Animation Blueprint** component's **Skeleton** must be that copy too.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-blend-profile.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-blend-profile.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-blend-profile.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-blend-profile.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>bow_draw</code> blending in, played at x0.25: with <b>Blend Profile</b> None the whole body eases in together; with <code>RightArmFirst</code> the right arm is in after 40% of the blend and the rest follows.</figcaption>
</figure>

::: warning Blend profile pitfalls
- **The name is looked up on the skeleton the montage plays on.** The list shows the profiles of the preview's skeleton; a skeleton without a profile of that name blends every bone alike, and says so once in the log. The **Animation Blueprint** component's **Skeleton** is the one that counts in the game.
- **A Weight Factor below 1 makes a jump.** It holds a bone back during the blend, but when the blend finishes the profile is dropped and the bone goes straight to full weight. Use factors above 1, or a **Time Factor**, to make bones differ.
- **A blend of Time 0 has no profile to apply**: a cut has no crossfade.
- **Only the pose is per bone.** Curves, notifies and the **On Montage Blended In** moment follow the montage's own weight.
- A blend mask named in a montage file is refused when it plays (logged): the montage blends as if it named none.
:::

Blend masks are left out on purpose: a mask gives the bones it does not list no weight at all, and a montage blending by one would drop them.

## Next

- [Notifies and Curves](./notifies-and-curves.md): what fires while a montage blends.
- [Montage Events](./events.md): the moments above as events.
