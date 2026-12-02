# Input Actions

An **Input Action** is one thing a player can do, named apart from any key: Move, Jump, Prone. Scripts listen to actions, never to keys, and an [Input Context](./input-contexts.md) says which key feeds which action. This page covers making an action, every row it has, the fourteen built-in ones, and the two actions the rest of the chapter uses, `my_prone` and `my_dash`.

## Making One

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/movement/input-action-new.webp" style="width: 100%">
<source src="/assets/entitystudio/movement/input-action-new.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/movement/input-action-new.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/movement/input-action-new.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_prone</code> made in the <b>global</b> folder, given a <b>Hold</b> trigger of 0.3 s, and saved.</figcaption>
</figure>

1. **Resources** → **Input** → **Input Action**, and pick your own folder (**global**, or one you added).
2. Right-click empty space → **Add a New Resource**. Right-click the new asset → **Rename**, and name it.
3. Double-click it. It opens in a tab of its own.
4. Set its rows (below), then **Save**.

<figure>
<img src="/assets/entitystudio/movement/input-action-editor.webp" alt="my_prone open in its tab, saved: Digital (Bool), one Hold trigger with Hold Time 0.3, no modifiers, no input tags">
<figcaption><code>my_prone</code> in its tab, saved: one <b>Hold</b> trigger, <b>Hold Time</b> 0.3.</figcaption>
</figure>

| Part of the tab | |
| --- | --- |
| **Save** | Writes the asset. Until you press it the edits live only in this tab; the title shows `*` and the status **Unsaved changes**. Closing the tab with unsaved edits asks first |
| Status | **Saved**, **Unsaved changes**, or **Read-only (built-in)** |
| **Create Editable Copy** | Only on a built-in: asks for a folder and a name, and puts the copy there |

The built-in actions are in the **registered** folder of the same page. They open read-only: the rows unfold but take no edit, and **Save** stays off. To change one, **Create Editable Copy** and use the copy everywhere instead: a context and an entry that name the built-in keep using the built-in.

A saved change reaches a game that is running at once, without reloading the world. A hold halfway through when you save starts again.

## Every Row

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Value Type** | **Digital (Bool)** | What shape the action's value is. Sets the type of the **Value** pin on its script entry. See [Value Type](#value-type) | Changed after the entry was wired, the entry's **Value** pin changes type and its wire may no longer fit <!-- check: whether an existing Input Action entry redefines its Value pin when the action's Value Type changes after it was placed --> |
| **Accumulation** | **Take Highest Absolute Value** | How the values of several keys bound to this action combine. See [Accumulation](#accumulation) | Left as it is on a move made of opposite keys, the key held last does not win: the larger value does |
| **Triggers** | Empty | When the action fires, however it was bound. They run after each binding's own triggers and can only make it stricter: a **Down** here does not make a key whose binding has a **Hold** fire early. The **+** adds a **Pressed** | See [Triggers and Modifiers](./triggers-and-modifiers.md) |
| **Modifiers** | Empty | Shape the combined value, after each binding's own modifiers. Order matters. The **+** adds a **Negate** | A **Negate** added by **+** flips all three axes; untick the ones you do not mean |
| **Input Tags** | Empty | The ability input tags this action is. See [Input Tags](#input-tags) | Empty: no ability hears the action except through a script |

### Value Type

| **Value Type** | **Value** pin | What a key gives | For |
| --- | --- | --- | --- |
| **Digital (Bool)** | Boolean: true while the value is not zero | 1 while held | A button: jump, prone, dash |
| **Axis 1D (Float)** | Float | 1 while held; an axis, its movement | One axis: a key and its opposite (one negated), one mouse axis |
| **Axis 2D (Vector 2D)** | Vector 2D | 1, on X | Two axes: **Move** from four keys, **Look** from the mouse |
| **Axis 3D (Vector)** | Vector | 1, on X | Three axes, such as a flying move with up and down |

Every key gives a single number, on X. A key's value, and the value after every modifier, is cut down to the action's type: a Digital or 1D action keeps X only, a 2D action X and Y. So a **Swizzle** that moves a key onto Y gives nothing on a 1D action, and a 2D action needs one to put a key on its Y at all.

A Digital action still carries how far a key or axis moved, so a trigger's **Actuation Threshold** can be compared with it.

### Accumulation

| **Accumulation** | Several keys on the action | Use it for |
| --- | --- | --- |
| **Take Highest Absolute Value** | Per axis, the value furthest from zero wins | One action on two keys (jump on Space and on a mouse button): both held is still one press |
| **Cumulative** | Added, per axis | Opposite keys on one action: W gives +1 and S −1 on **Move**, so both held is 0 and the body stops |

### Input Tags

Pick tags such as `input.attack`. As the action starts triggering, the ability system of the body the player steers is told each tag went down: abilities granted with that input tag start, or hear the press if they are already running. As the action stops triggering (**Completed**, or back to **Ongoing**), it is told the tag came up. Two actions with the same tag press it once, and it comes up when the last one stops.

The eight fighting actions below come with their tag. How an ability answers to an input tag is on [Granting and Activation](../../gameplay/abilities/granting-and-activation.md#input-tags).

## The Built-in Actions

All of them are **Digital (Bool)** with **Take Highest Absolute Value**, no modifiers, no triggers, unless the table says otherwise.

| Action | Id | Differs | Input tag | In **Default Controls** |
| --- | --- | --- | --- | --- |
| **Move** | `es_move` | **Axis 2D (Vector 2D)**, **Cumulative**. X forward, Y to the left | | W, S, A, D |
| **Look** | `es_look` | **Axis 2D (Vector 2D)**, **Cumulative**. X turns left and right, Y up and down | | Not bound |
| **Jump** | `es_jump` | | | Space |
| **Sneak** | `es_sneak` | | | Shift |
| **Sprint** | `es_sprint` | | | Ctrl |
| **Toggle Flight** | `es_toggle_fly` | Trigger **Repeated Press**: two presses within 0.3 s, the double tap Minecraft flies with | | Space |
| **Attack** | `es_attack` | | `input.attack` | Not bound |
| **Heavy Attack** | `es_attack_heavy` | | `input.attack.heavy` | Not bound |
| **Skill** | `es_skill` | | `input.skill` | Not bound |
| **Dodge** | `es_dodge` | | `input.dodge` | Not bound |
| **Block** | `es_block` | | `input.block` | Not bound |
| **Interact** | `es_interact` | | `input.interact` | Not bound |
| **Confirm** | `es_confirm` | | `input.confirm` | Not bound |
| **Cancel** | `es_cancel` | | `input.cancel` | Not bound |

The Resources panel, asset rows, tab titles, an **Input Action** entry's title (**Input Action: Jump**) and the debugger's **Player Input** section show the name; Java and the debugger's **Input Context** section use the id.

| Why | |
| --- | --- |
| **Look** is not bound | Binding the mouse takes the view from Minecraft, and the other two axes only report how far the view turned. No default suits everyone: see [Turning the View Yourself](./input-in-scripts.md#turning-the-view-yourself) |
| The fighting actions are not bound | Which key fights is your game's to say, in a context of your own. They have no trigger, so they are held while the key is: a running block hears its key come up. A tap or a hold goes on the binding |
| **Jump** and **Toggle Flight** share Space | One wants the key held (a level), the other a double press (an edge), as in Minecraft. A body that jumps but must not fly binds only the first |

## Example: `my_prone` and `my_dash`

The rest of the chapter uses two actions of your own:

| Action | **Value Type** | **Triggers** | Bound to | Used on |
| --- | --- | --- | --- | --- |
| `my_prone` | **Digital (Bool)** | **Hold**, **Hold Time** 0.3, **One Shot** off | Raw key C in `my_keys` | Lying down and crawling through a one-block gap, see [Jumps and Stances](../character-movement/stances-and-jumps.md) |
| `my_dash` | **Digital (Bool)** | **Pressed** | Raw key V in `my_keys` | The dash, see [Example: a Dash](../moves/motion-warping.md#example-a-dash) |

1. Make `my_prone` as in [Making One](#making-one): **Triggers** → **+** → open the new row's **Type** and pick **Hold** → **Hold Time** 0.3. **Save**.
2. Make `my_dash` the same way: **Triggers** → **+** adds a **Pressed**, which is what it needs. **Save**.
3. Bind both in your context `my_keys`: [Your Own Keys](./input-contexts.md#your-own-keys).
4. In `my_controls`, an **Input Action** entry for `my_prone`: **Triggered** → **Set Movement Input** with **Prone** ticked.

| Why | |
| --- | --- |
| **Hold** 0.3 on `my_prone` | A tap of C does nothing; held for 0.3 s the action triggers, and keeps triggering every frame while C stays down, so the body stays prone. Let go and the entry stops asking: it stands up |
| **One Shot** off | On, the action would trigger for one frame and the body would get up again |
| **Pressed** on `my_dash` | **Triggered** fires once, on the frame V goes down. With no trigger it would fire every frame V is held, and play the dash again and again |
| The triggers on the action, not on the binding | Bound to a second key later, it holds or presses the same way |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| The entry never runs | No live context binds the action; or the prefab is worn as **Skin** or **Additive**, see [Input](./index.md#two-rules) |
| Editing a built-in does nothing | It is read-only. **Create Editable Copy**, then point the bindings and the entries at the copy |
| W and S together walk one way | **Accumulation** is **Take Highest Absolute Value**. Use **Cumulative** |
| A swizzled key adds nothing | The action is **Digital** or **Axis 1D**: Y is dropped. Make it **Axis 2D (Vector 2D)** |
| A new trigger row makes the action stop firing | A **Chord** with no **Chord Action**: it refuses the action. **+** adds a **Pressed**; change the **Type** only to the trigger you mean |
| An ability does not start on the key | **Input Tags** is empty, or no ability is granted with that tag |

In Java: [Input Actions](../java/input.md#input-actions).
