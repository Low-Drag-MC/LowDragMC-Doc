# Additive and Dynamic Montages

Two variations on the ordinary montage. An **additive montage** adds its movement on top of whatever the graph plays instead of replacing it: a flinch over a run. A **dynamic montage** is a single clip played as a montage without making a montage asset: what an ability's **Play Anim And Wait** does.

## Additive Montages

A montage is additive when the clip under its playhead is **additive**: a clip whose poses are differences from a base pose rather than poses. Nothing on the montage itself says so; the clip's **Additive** setting does. See [Additive Clips](../clips/additive.md).

| | Ordinary montage | Additive montage |
| --- | --- | --- |
| The slot's **Source** branch | Covered by the montage's weight, not updated at full weight | Keeps full weight and keeps playing |
| The montage's pose | Replaces the source, by its weight | Its difference is added to the result, by its weight |
| A run under a flinch | Stops while the flinch plays | Keeps running, with the flinch on top |
| Order in the slot | Blended first | Added after every ordinary montage of the slot is blended |

| Clip **Additive** | Added how |
| --- | --- |
| **Local space** | Each bone's difference is added in its parent's space: the flinch rides on whatever the bones underneath do |
| **Mesh space rotation** | The rotation differences are added in the model's space: a lean stays a lean in the world whatever the spine under it does |

### Example: A Flinch Over Walking

`hurt` from `es_player.glb` is an ordinary clip. Made additive, it plays once, when hit, over any movement:

1. Make the additive copy `hurt_additive` (**Additive** **Local space**, **Base Pose** **Frame of this animation**, **Base Frame** 0), as in steps 1 and 2 of [Example: A Flinch Over Walking](../clips/additive.md#example-a-flinch-over-walking).
2. Make a montage `hurt_flinch`. Drop `hurt_additive` on **DefaultSlot**. **Blend In** **Time** 0.05, **Blend Out** **Time** 0.15.
3. Play `hurt_flinch` while the character walks, for example from the script that hears the hit: the walk goes on, the body jerks back on top of it, once.

The same clip as an ordinary montage (`hurt` on **DefaultSlot**) would stop the walk for its length: the slot gives the whole pose to it.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/animation/montage-additive-flinch.webp" style="width: 100%">
<source src="/assets/entitystudio/animation/montage-additive-flinch.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/animation/montage-additive-flinch.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/animation/montage-additive-flinch.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Walking: <code>hurt</code> as an ordinary montage on <code>DefaultSlot</code> takes the whole body for its length; <code>hurt_flinch</code>, made of <code>hurt_additive</code>, is added on top and the legs keep walking.</figcaption>
</figure>

### Rules

| Situation | What happens |
| --- | --- |
| A slot track mixing additive and ordinary segments | Decided segment by segment, by the one under the playhead: the montage switches between replacing and adding as it plays |
| An additive montage beside an ordinary one on the same slot | Both play. When their weights add up to more than 1, each is divided by the total, the additive one included, so the flinch is diluted |
| A blend profile on an additive montage | Applied per bone to the added difference; no dividing by the total then |
| Its root motion | As an ordinary segment's: on the first slot track with **Enable Root Motion** on, it moves the body by the difference's travel (one measured against a base animation, only by what it travels beyond that base). Otherwise its travel stays in the difference |
| Its notifies | As any montage's |
| Its curves | Added in by the montage's weight, as differences against its base, as an additive clip's are |
| Its **Base Animation** clip cannot be found | The difference is measured from the rig's rest pose instead, and the log says so once |
| On the server, with **Server Pose Evaluation** set to **While a Montage Plays** | The difference is added to the rig's rest pose, since there is no graph pose there |

::: tip Additive or upper-body slot?
An [upper-body slot](./slots-and-groups.md#an-upper-body-slot) gives some bones wholly to the montage. An additive montage changes every bone a little and leaves the rest of the animation alive. A hit reaction, a recoil, a breath: additive. A sword swing: an upper-body slot.
:::

For additives inside the Anim Graph (**Apply Additive**, **Apply Mesh Space Additive**, **Make Dynamic Additive**), see [Blending](../animation-blueprint/anim-graph/blending.md#additive-animation).

## Dynamic Montages

A **dynamic montage** is a clip played as a montage, made on the spot from a recipe: the clip, the slot, the two blend times and how many times it plays. No asset is made or saved; every machine that plays it builds the same montage from its own copy of the clip.

| Made from the recipe | |
| --- | --- |
| Slot tracks | One, on the slot named |
| Segments | The clip once per whole play; less than one play plays part of it; a fraction past the last whole play adds that part of the clip at the end |
| Sections | One, **Default**, at 0 |
| **Blend In**, **Blend Out** | The times given, **Hermite Cubic**, no blend profile |
| **Auto Blend Out**, **Blend Out Trigger Time** | On, -1 |
| **Group** | Always `DefaultGroup`: playing one stops the `DefaultGroup` montages |
| Name and reference | The recipe written out, `dynamic_montage(<slot>;<blend in>;<blend out>;<play count>;<clip>)`. That is what the montage events report as **Montage** and **Montage Ref** |
| Longest | An hour; more plays than fit are cut there |

| Use a dynamic montage for | Use a montage asset for |
| --- | --- |
| One clip, played once or a few times, from an ability | Several clips, sections, links |
| No montage-only notifies needed | **Montage Notify**, combat windows, gameplay cues on the montage |
| | A blend shape or a blend profile, a group of its own, tags |

### Play Anim And Wait

An ability task: it plays a clip as a montage and waits for it. Like **Play Montage And Wait**, the montage becomes the one the ability is playing, so the ability's own **Montage Jump To Section**, **Montage Set Next Section Name** and **Montage Stop** act on it. It plays on the object the ability system is on: its Animation Blueprint, else the first one below it.

| Input | Default | What it does |
| --- | --- | --- |
| **Task Instance Name** | Empty | A name to end or cancel the task by |
| **Clip To Play** | | The clip |
| **Slot Name** | `DefaultSlot` (on a node placed earlier, it may be empty) | The slot it plays on. **Required**: left empty, nothing plays, the log says `no slot named — name the Slot node it is to play on`, and the task says **On Cancelled** |
| **Blend In Time** | 0.25 | Seconds |
| **Blend Out Time** | 0.25 | Seconds |
| **Play Rate** | 1 | How fast |
| **Start Time Seconds** | 0 | Where to start |
| **Stop When Ability Ends** | On | Stop the montage if the ability ends first, while it is still the ability's |
| **Play Count** | 1 | How many times the clip plays; 2.5 plays it two and a half times; above 0 |

| Output | Fires |
| --- | --- |
| **On Blend In** | The blend in finished |
| **On Blend Out** | It began blending out at its end |
| **On Completed** | It played to its end and finished blending out. The task ends |
| **On Interrupted** | Something cut it short, or the ability was cancelled while the montage was its own. The task waits on until the montage has ended |
| **On Cancelled** | It could not play (it then waits until the ability ends), or the task was cancelled by its name (the montage plays on) |

It has no notify outputs: a dynamic montage has no montage notifies. The clip's own notifies fire as usual.

| Compared with Play Montage And Wait | |
| --- | --- |
| Interrupted | Says **On Interrupted** and goes only when the montage has ended; Play Montage And Wait ends at once |
| Cut after it began blending out | Says neither **On Interrupted** nor **On Completed** |
| Which montage is "its own" | Any made of the same clip: an older task of the same ability can stop a newer play of that clip |
| Group, prediction key, root motion mix | Not chosen: `DefaultGroup`, the ability's own key, **Override All** |

What this task does inside an ability is on [Ability Tasks](../../gameplay/abilities/tasks.md#montages); abilities themselves are on [Abilities](../../gameplay/abilities/index.md).

### Other Places That Play Clips as Montages

| | |
| --- | --- |
| A sequence's animation track | Plays each clip on its track as a dynamic montage on the track's slot, enough times to fill the section |
| Java | `new DynamicMontage(clipRef, "DefaultSlot", 0.1f, 0.2f, 1f).ref()` is a reference the asset library turns into the montage, as it does a montage file's. See [Java API](./playing.md#java-api) |

### Pitfalls

| Symptom | Cause |
| --- | --- |
| Nothing plays, **On Cancelled** at once | **Slot Name** empty, a clip that cannot be found or has no length, or a play count of 0 or less. The log says which |
| It plays and nothing shows | The slot named has no **Slot** node in the graph, see [Slots and Groups](./slots-and-groups.md#when-a-montage-does-not-show) |
| It stops another montage | It is in `DefaultGroup`. Give that other montage a group of its own |
| An event filter by name never matches | Its name is the long recipe text, not the clip's name. Filter by tag is not possible either (it has no tags): leave the filter empty and compare **Montage Ref** |
