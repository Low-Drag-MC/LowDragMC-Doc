# Notifies

A **notify** is a marker on a clip's or a montage's timeline that fires when playback reaches it: a footstep sound when a foot lands, a dust puff, a "the sword can hit now" window. A **notify state** covers a stretch of time instead, with a begin and an end.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/notify-add.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/notify-add.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/notify-add.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/notify-add.zh.vtt" srclang="zh" label="中文">
</video>
</figure>

## Adding One

1. Open an editable clip: an imported one needs **Make Copy** first (see [Clips](./clips.md)).
2. In the timeline, **+** beside **Notifies** adds a notify track.
3. Right-click the track where it should fire → **Add Notify...** (a point) or **Add Notify State...** (a stretch) → a type, or **New Notify...** for a named one.
4. Drag it to move it; drag a state's ends to resize it. Select it to set its details.

Right-click a notify to replace it with another type; right-click a track to rename, insert or remove tracks.

## Types

| Type | Kind | Does |
| --- | --- | --- |
| **Notify** | Point | A named event: the Event Graph's **On Animation Notify** receives it |
| **Notify State** | Stretch | A named begin, tick and end: **On Anim Notify State Begin / Tick / End** |
| **Play Sound** | Point | Plays a sound at the entity, or at a bone |
| **Play Photon FX** | Point | Starts a Photon effect, attached to a bone or left where it started |
| **Timed Photon FX** | Stretch | A Photon effect that lasts as long as the stretch |
| **Script**, **Script State** | Point, stretch | Runs a Script asset's **Anim Notify** entry |

Montages have a few more of their own (**Montage Notify**, combo and cue notifies), and the combat notifies (attack windows, input locks, turn windows, motion warping) are covered with combat.

## Details

| Setting | Means |
| --- | --- |
| **Notify Color** | Its colour on the timeline |
| **Trigger Settings** | When it may fire |
| **Trigger Weight Threshold** | Only while the clip counts for at least this much in the blend: a walk fading out does not play its footsteps |
| **Trigger Chance** | The chance it fires each time, for variety |
| **Trigger On Dedicated Server** | Whether a server fires it too: off for sounds and effects |
| **Trigger On Follower** | Whether it fires on a clip that follows another in a sync group |
| **Fire In Editor** | Whether it fires in the editor's previews |

## Receiving One

| Notify | Arrives at |
| --- | --- |
| **Notify**, **Notify State** | The Animation Blueprint's Event Graph: **On Animation Notify** with the notify's name (empty name: all of them), **On Anim Notify State Begin / Tick / End** |
| A state machine's state or transition notifies | The same **On Animation Notify** |
| **Montage Notify** | The montage's own events: **On Montage Notify Begin / End** |
| **Script**, **Script State** | The script asset's **Anim Notify** entries |
| Sound, Photon FX | Nothing: they do their job themselves |
