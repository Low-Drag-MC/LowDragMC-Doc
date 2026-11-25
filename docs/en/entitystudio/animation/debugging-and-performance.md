# Debugging and Performance

## Watching It Run

### In the Animation Blueprint Editor

The graphs follow the preview as it plays:

| You see | Means |
| --- | --- |
| Pose wires thick and flowing | How much that branch counts in the final pose: a thin, still wire adds nothing right now |
| A bar filling under a player node | Where that clip is in its playback |
| A state glowing | How much of that state is in the pose; two glow during a crossfade |
| A transition lit | It is crossfading now |

**Preview Values** in the Blueprint tab sets the variables of the running preview, for instance **Speed**, to watch the graph react without a game. Nothing there is saved.

### On an Entity in the Game

| Tool | Shows |
| --- | --- |
| `/es debugger`, the **Animation Blueprint** section | Pick an entity in its Hierarchy, double-click its Animation Blueprint component: each state machine's current state and weights, the variables, and the blueprint's graphs with the same live wires and glows |
| **F3+E** | Over the entity you look at: the state of each state machine, the playing montages, the variables |

See [Debugger](../editor/debugger.md) for the window itself. To read one bone's position and rotation, put an **Observe Bone** node in the graph.

## Performance

The settings are on the **Animation Blueprint** component:

| Setting | Default | Does |
| --- | --- | --- |
| **Update Rate Optimization** | Off | Entities small on screen or out of sight update their pose less often, in between interpolated. Saves the most when there are many entities |
| **Pose Graph on Worker** | On | The Anim Graph is worked out on other threads, beside the game |
| **Event Graph on Worker** | On | The same for the Event Graph. A graph that calls something only safe on the game's own thread stays on it, whatever this says |
| **Server Pose Evaluation** | Never | Whether the server works out poses: **Never**, or **While a Montage Plays**, for when the server needs bones where the animation puts them, such as hit boxes on a swinging weapon |

Skeletal controls have their own **LOD Threshold**: with Update Rate Optimization on, a foot-placement or Anim Dynamics node can stop running on entities too small on screen to notice.

| Costs the most | Why |
| --- | --- |
| Many skeletal controls, IK and physics nodes | Each runs every frame on every entity |
| Large blend spaces and many-state machines blending at once | Each blended clip is sampled |
| Event Graphs that call heavy functions every update | They run once per entity per frame |
