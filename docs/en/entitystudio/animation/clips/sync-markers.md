# Sync Markers

A **sync marker** is a named moment in a clip, such as the moment the left foot lands. Nothing happens when the playhead crosses one: it is a landmark that other clips line up by, so that a walk and a trot blended together put their feet down at the same time even though their steps fall at different points of their loops. This page covers adding markers on a clip and what they do in a sync group; the sync group itself is set on the players in the Anim Graph, see [Playing Clips and Blend Spaces](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md).

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/clip-sync-markers.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/clip-sync-markers.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/clip-sync-markers.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>In <code>walk_forward</code> the right foot lands at frame 6 and the left at 18; in <code>trot_forward</code> the left lands at frame 1 and the right at 14. Same two names in both clips, at different frames.</figcaption>
</figure>

| | A sync marker | A notify |
| --- | --- | --- |
| Has | A name and a time | A type, settings, a time, maybe a length |
| When the playhead crosses it | Nothing happens | It fires |
| Is for | Other clips in the same sync group | Sounds, effects, events |
| Row | **Sync Markers**, one row per clip | **Notifies**, as many tracks as you like |

Want both, a footstep sound and a footstep landmark? Place both, at the same frame.

## Why Markers

Without markers, a sync group keeps its clips at the same fraction of their loops: 40 % through the walk is matched with 40 % through the trot. That is enough when both loops have the same shape. It is not when they do not:

| Clip | Right foot lands | Left foot lands |
| --- | --- | --- |
| `walk_forward` | frame 6 | frame 18 |
| `trot_forward` | frame 14 | frame 1 |

The walk puts its right foot down first, the trot its left. Kept at the same fraction of their loops, the two clips' feet do not come down together: blended, the leg swings cancel into a shuffle. With markers, the group says "40 % of the way from `LeftFoot` to `RightFoot`", and each clip finds that point between its own two markers of those names. The feet agree however differently the two loops are timed.

## Adding and Editing Markers

Markers go on an editable clip: a clip imported with a model is read only, so **Make Copy** first, see [Read-Only Clips and Copies](./index.md#read-only-clips-and-copies).

| To | Do |
| --- | --- |
| Add a marker at the playhead | **+** on the **Sync Markers** group |
| Add one somewhere else | Double-click the lane there, or right-click the lane → **Add sync marker at …** (the time is where you clicked) |
| Name it | Select it: **Name** and **Time** are in the **Inspector**. New markers are called `Marker` |
| Move it | Drag it, or type its **Time**. It snaps to frames while **Snap to Frames** is on; hold **Ctrl** for none |
| Select several | Drag a box on the lane. **Shift** or **Ctrl** + click adds or removes one |
| Read its name on the lane | Hold **Ctrl**, or hover it: the tooltip gives its name and time |
| Delete it | **Delete**, or right-click it → **Delete Selection** |
| Copy it to another clip | **Ctrl+C**, then **Ctrl+V** in the other clip: they land at its playhead, spacing and names kept |
| Undo | **Ctrl+Z**: each add, move, rename, paste or delete is one step |

Markers are drawn in blue. A marker cannot be pasted into a notify track, or a notify into the marker lane. An empty **Name** becomes `Marker` again: every marker has a name.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/sync-marker-editing.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/sync-marker-editing.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/sync-marker-editing.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/sync-marker-editing.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><b>+</b> at frame 6 makes <code>RightFoot</code>, a double-click at frame 18 makes <code>LeftFoot</code>; hovering a marker gives its name and time; a drag one frame later is taken back with <b>Ctrl+Z</b>.</figcaption>
</figure>

::: warning A marker dragged past the end makes the clip longer
The clip's length grows to reach anything on its timeline, markers included. See [Duration](./index.md#duration).
:::

## How a Group Uses Them

When several players share a **Sync Group** in an Anim Graph, the one that counts most in the blend leads, and the others follow it. Every frame:

```mermaid
flowchart LR
    L["Leader playhead"] --> P["Between two markers"]
    P --> F["Follower finds its pair"]
    F --> T["Follower time"]
```

1. The leader works out where it is: the marker it last passed, the next one, and how far it is between them, such as `LeftFoot` → `RightFoot`, 40 %.
2. Each follower looks in its own clip for a marker of the first name followed by one of the second, and puts itself 40 % of the way between them.
3. A follower that cannot, follows by fraction instead: the same fraction of its loop as the leader.

| The leader's clip | The followers line up by |
| --- | --- |
| Has sync markers | The markers, as above |
| Has none, or the leader is a blend space | How far through its loop the leader is |

| A follower | |
| --- | --- |
| Has a marker of the leader's previous name, followed by one of its next name | Follows by marker |
| Lacks either name, or (on a clip that does not loop) has them only in the other order | Follows by fraction |
| Has the pair more than once (two steps per loop, both `LeftFoot` → `RightFoot`) | Takes the pair nearest where it already is |
| Would have to step backwards to reach its point | Waits where it is until the leader catches up, rather than playing its notifies and travel again |

### Loops and Ends

| Clip | Before the first marker, after the last |
| --- | --- |
| Looping | The stretch wraps round: after the last marker, the next is the first marker of the next loop. The whole loop is covered |
| Not looping | The clip's start and end count as the boundaries. A follower cannot match those, so there it follows by fraction |

A follower whose pair wraps round its own loop point is handled the same way: the "next" marker may be the first marker of its next loop.

### Where Markers Are Not Used

| Situation | Why |
| --- | --- |
| Between the samples of one blend space | A blend space keeps its own samples in step by fraction. See [Sync Between Samples](../blend-spaces/index.md#sync-between-samples) |
| A blend space leading a group | It plays several clips at once and has no one set of markers to share |
| The clip editor's preview | One clip plays alone; there is nothing to line up with. See the effect in the Animation Blueprint's preview |
| Clips in no sync group | Markers do nothing on their own |

## Rules for Markers

::: tip Names must match exactly
`LeftFoot` and `left_foot` are different markers. The follower looks for exactly the leader's names, upper and lower case included.
:::

| Rule | Because |
| --- | --- |
| Mark every clip of a set (walk, trot, run, and their 8-way versions) with the same names | A follower without the leader's names falls back to fraction |
| Put them at the same moment of the step in each clip | The marker is the claim "this is the same moment": the foot touching down, not the frame number |
| Put a marker for each foot in every clip | One is enough to lock a looping clip by the lap (from that marker round to it again); one per foot locks each step. More (a toe-off, a passing pose) lock the feet more tightly |
| With more than two names, keep their order the same in every clip | A follower looks for the leader's two names in that order. With two names on a looping clip the order does not matter: the pair wraps round the loop |
| On a clip that does not loop, mark the first and last steps too | Before its first marker and after its last, a follower can only follow by fraction |

## Example: Walk and Trot in Step

1. Make editable copies of `walk_forward` and `trot_forward`.
2. In the walk copy, add `RightFoot` at frame 6 and `LeftFoot` at frame 18. **Save**.
3. In the trot copy, add `LeftFoot` at frame 1 and `RightFoot` at frame 14. **Save**.
4. In `my_anim`, put Sequence Players for both copies under a **Blend**, and give both the same **syncGroup**, `Feet`. See [Playing Clips and Blend Spaces](../animation-blueprint/anim-graph/playing-clips-and-blend-spaces.md) for the sync group settings and the rest of this example.

Below half and half the walk leads and the trot follows it by marker; above, the other way round. Either way the feet land together.

::: info Notifies in a sync group
By default only the leader's notifies fire, so a footstep notify on both clips plays once per step, not twice. A notify's **Trigger On Follower** makes it fire from followers too. See [Sync Groups](./notifies.md#sync-groups).
:::

## Pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| Feet still slide in the blend | One clip lacks a name the other has, or the names differ in case | Same names, exactly, in every clip of the group |
| Markers seem to do nothing | The players are not in one sync group, or a blend space leads it | Give the players the same **syncGroup**; markers are not used under a blend space leader |
| A follower stalls for a moment | It ran ahead of the leader's marker point and waits for it | Check the markers sit at the same moments of the step in both clips |
| The clip got longer | A marker was dragged past the end | Drag it back inside the white line |
