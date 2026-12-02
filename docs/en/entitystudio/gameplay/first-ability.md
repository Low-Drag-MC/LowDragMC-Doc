# Your First Ability

A left click that swings `my_character`'s arm and hurts the zombie in front of it. On this page `my_character` gets ES's health, a damage effect `my_damage`, and an ability `my_attack` that plays the `swing` montage and, at the moment the blow lands, puts `my_damage` on whatever the body is looking at. Each part is explained on the pages after this one.

**You need:**

| What | From |
| --- | --- |
| `my_character`, worn as **Replace**, with the context `my_combat` (left click in third person → **Attack**) | [Your First Character](../movement/first-character.md), [Example: the Left Click in Third Person](../movement/input/input-contexts.md#example-the-left-click-in-third-person) |
| The montage `swing` (one `swing_right`) | [Making a Montage](../animation/montages/editor.md#making-a-montage) |
| `my_anim` with a **Slot** node for the slot `swing` plays on (`DefaultSlot`, or `UpperBody` if you followed [An Upper-Body Slot](../animation/montages/slots-and-groups.md#an-upper-body-slot)) | [The Slot Node](../animation/montages/slots-and-groups.md#the-slot-node) |

| Step | You add | It does |
| --- | --- | --- |
| [1](#_1-clear-out-the-lunge) | | Frees the left click from chapter 6's lunge |
| [2](#_2-add-the-ability-system) | An **Ability System** component | Health and the other numbers ES keeps |
| [3](#_3-let-a-zombie-hit-you) | | See health go down in **F3 + E** |
| [4](#_4-make-the-damage) | An effect, `my_damage` | "Take 6 damage" |
| [5](#_5-mark-the-blow-on-swing) | A **Montage Notify** `Hit` on `swing` | The moment the blade lands |
| [6](#_6-make-the-ability) | An ability, `my_attack` | Swing, and at `Hit` damage what is in front |
| [7](#_7-grant-it) | A row in **Abilities** | The left click starts `my_attack` |
| [8](#_8-play-it) | | Four swings kill a zombie |

## 1. Clear Out the Lunge

Chapter 6 made the left click lunge at a villager: an **Input Action** entry for **Attack** (`es_attack`, on **Started**) in `my_controls`, and the **Server RPC** entry `lunge` it calls. From now on the left click belongs to the ability, and both would happen on one click.

1. Open `my_controls`. Delete the **Input Action: Attack** entry and everything hanging off it, and the **Server RPC** entry `lunge` with its nodes. **Save**.
2. The **Motion Warping** component on the root can stay: it does nothing without a window that names a target.

The dash on **V** stays as it is. [Costs and Cooldowns](./abilities/costs-and-cooldowns.md) turns it into an ability later.

## 2. Add the Ability System

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-component.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-component.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-component.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-component.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>The root selected, <b>Add Component</b>, <code>ability</code>, <b>Ability System</b>. Unfolded, nine rows: <b>Attribute Sets</b> already holds <b>Vitals</b>, <b>Combat</b> and <b>Vanilla Rules</b> (<code>es:vitals</code>, <code>es:combat</code> and <code>es:vanilla</code>).</figcaption>
</figure>

1. Open `my_character` and select the root object.
2. **Add Component**, type `ability`, double-click **Ability System** (in **Gameplay**).
3. **File → Save**.

The component starts with three attribute sets in **Attribute Sets**, and that is all this page needs from it:

| Set | Gives the body | More |
| --- | --- | --- |
| `es:vitals` | `es:health` and `es:max_health`, 20 each | [Vanilla Health and Damage](./vanilla-health-and-damage.md#health) |
| `es:combat` | `es:attack_power`, `es:armor` and the other fighting numbers; `es:damage` and `es:healing`, which carry a blow or a heal | [Attributes and Attribute Sets](./attributes.md) |
| `es:vanilla` | Dials for how much of Minecraft's own rules apply: armour, fall damage, knockback… each set to "as Minecraft does it" | [The `es:vanilla` Dials](./vanilla-health-and-damage.md#the-es-vanilla-dials) |

## 3. Let a Zombie Hit You

1. **File → Exit**. You are still wearing the old `my_character`: run `/es reload`, which rebuilds every worn prefab from its saved file. (Not wearing it? `/es mount @s body es:my_character replace`.)
2. `/gamemode survival`, and `/summon minecraft:zombie ~ ~ ~4`: at night, or under a roof, as a zombie burns in daylight. The difficulty must not be Peaceful.
3. Hold **F3** and press **E**. Your card gains an **Ability System** section listing your attributes: `es:health  20`, `es:max_health  20`, and the `es:vanilla_*` dials, all but `es:vanilla_hurt_sound` marked `[server only]`.
4. Let the zombie hit you. Your hearts drop (3 health on Normal), and `es:health` in the card drops with them.

`es:health` is Minecraft's own health, read back every tick: a zombie's punch goes through Minecraft's damage as always, and ES's number follows. `/es attr @s` prints the same numbers in the chat. Turn **F3 + E** off again with **F3 + E**.

## 4. Make the Damage

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-effect.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-effect.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-effect.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-effect.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_damage</code> made in the <b>global</b> folder: <b>Duration</b> left on <b>Instant</b>, one modifier on <code>es:damage — meta</code>, <b>Magnitude</b> 6, then <b>Save</b>.</figcaption>
</figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Effect**, and pick your own folder (**global**, or one you added).
2. Right-click empty space → **Add a New Resource**. Right-click the new asset → **Rename**, and name it `my_damage`.
3. Double-click it. It opens in a tab of its own, with **Save** at the top.
4. **Timing** → **Duration**: leave it on **Instant**.
5. **Modifiers** → **+**. In the new row:

| Row | Set to | Means |
| --- | --- | --- |
| **Attribute** | `es:damage` (the picker lists it as `es:damage  — meta`) | The attribute this line changes |
| **Operation** | **Add (Base)** (the default) | Add to it |
| **Magnitude From** | **Scalable Float** (the default) | A plain number |
| **Magnitude** | 6 | Three hearts |

6. **Save**.

`es:damage` is not a number the body keeps: it is the "how much this blow is worth" slot. Whatever an effect writes into it becomes one real hit on the body (red flash, hurt sound, health lost), then goes back to 0. The hit goes through the body's armour like any other, see [Every Hit, One Route](./vanilla-health-and-damage.md#every-hit-one-route). Writing `es:health` instead would set health with no hit at all. Every row of the effect editor is on [Effects](./effects/index.md).

## 5. Mark the Blow on `swing`

1. Open the montage `swing`.
2. On the **Notifies** row, right-click the track at about 0.15 s, where the arm comes down → **Add Notify...** → **Montage Notify**.
3. In the **Inspector**, set its **Name** to `Hit` (and **Time** to 0.15, to place it exactly). **Save**.

A **Montage Notify** calls back whatever played the montage, by name: the ability will hear `Hit` on its **On Notify Begin**. See [Montage Notify and Montage Notify Window](../animation/montages/notifies-and-curves.md#montage-notify-and-montage-notify-window).

::: tip Keep `swing`'s blends short
`swing` is 0.3 s long. With the default **Blend In** and **Blend Out** of 0.25 s it starts fading out before it has faded in, and only a twitch of the arm shows. Set them to 0.05 and 0.1, see [Short Montages](../animation/montages/blending.md#short-montages). The notify fires either way.
:::

## 6. Make the Ability

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-graph.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-graph.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-graph.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-graph.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption><code>my_attack</code>: <b>Asset Tags</b> <code>ability.attack</code>; <b>Play Montage And Wait</b> on <code>swing</code>; the trace nodes, added at speed; the <b>Ability</b> folder's <b>Apply Gameplay Effect To Target</b> on <code>my_damage</code>; an <b>End Ability</b> on each of the three exits; <b>Save</b>.</figcaption>
</figure>

1. **Resources** → **Gameplay Abilities** → **Gameplay Ability**. In your folder, **Add a New Resource**, rename it `my_attack`, double-click it.
2. It opens as a tab: the ability's graph on the left, already holding **Event Activate Ability**, and its **Details** on the right.
3. **Details** → **Tags** → **Asset Tags** → **+**: click the new `new.tag` row and pick `ability.attack` in the picker.
4. Build the graph:

| Node (right-click → **Add Node**) | Set | Wire |
| --- | --- | --- |
| **Event Activate Ability** (already there) | | Into **Play Montage And Wait** |
| **Play Montage And Wait** (in **Ability Tasks**) | **Montage To Play** `swing`; the rest as they are | **On Notify Begin** into **Line Trace By Channel**. **On Completed**, **On Interrupted** and **On Cancelled** each into an **End Ability** |
| **Get Host Entity** | | Into **Entity Info** |
| **Entity Info**, with the blocks **Eye Position** and **Look Direction** | | |
| **Vector Scale** | **Look Direction** scaled by 3 | Into **Vector Add** |
| **Vector Add** | **Eye Position** + the scaled direction: a point 3 blocks along the look | |
| **Line Trace By Channel** | **Start** ← **Eye Position**, **End** ← **Vector Add**. **Trace Channel** left on **Vanilla Aim** | On into **Apply Gameplay Effect To Target** |
| **Ability Target Data From Hit Result** (in **Target Data**) | Its input ← the trace's **Blocking Hit** | Into **Target Data** below |
| **Apply Gameplay Effect To Target** (in **Ability**) | **Effect** `my_damage` | |
| **End Ability** (in **Ability**), three of them, or one with three wires in | | |

5. **Save**.

<figure><img src="/assets/entitystudio/gameplay/first-ability-graph-done.webp" alt="The finished my_attack graph: Event Activate Ability into Play Montage And Wait on swing, its three exits into End Ability, On Notify Begin into Line Trace By Channel fed from Get Host Entity and Entity Info, the trace's Blocking Hit into Ability Target Data From Hit Result, and Apply Gameplay Effect To Target on my_damage"><figcaption>The finished <code>my_attack</code>. Top: <b>Play Montage And Wait</b> on <code>swing</code>, its three exits into <b>End Ability</b>. Middle: the eyes and the point 3 blocks along the look into <b>Line Trace By Channel</b>, which <b>On Notify Begin</b> starts. Bottom: the trace's <b>Blocking Hit</b> made into target data, and <b>Apply Gameplay Effect To Target</b> on <code>my_damage</code>.</figcaption></figure>

| Why | |
| --- | --- |
| **Asset Tags** `ability.attack` | Says what the ability is. Rules match it: the built-in stun stops abilities tagged `ability.attack`, and leaves an untagged one alone |
| **Play Montage And Wait** | The ability's own way to play a montage: it plays on both sides under the ability's prediction key, and the ability hears its notifies and its end |
| **On Notify Begin** | `Hit` is the only **Montage Notify** on `swing`. With several, **Branch** on its **Notify Name** |
| A 3-block line from the eyes | Minecraft's own reach in survival, along where the player looks. **Get Host Entity** is the body wearing the prefab: here, you |
| **Vanilla Aim** | The channel Minecraft's crosshair asks: blocks and creatures both stop it, so the line ends on the zombie, or on a wall in front of it. The trace leaves your own body out (**Ignore Self** is on) |
| **Ability Target Data From Hit Result** | Turns the hit into **target data**, what an ability applies effects to. A miss, or a block, is target data with nobody in it: nothing is applied |
| **Apply Gameplay Effect To Target** under **Ability** | It takes target data and reaches a body with no Ability System, such as a zombie |
| **End Ability** on all three exits | Reaching the end of the graph does not end an ability. Without **End Ability** it stays running, and the debugger shows it so |

::: warning Take the Ability folder's node
**Apply Gameplay Effect To Target** in the **Ability** folder takes **Target Data**. Its neighbour in **Effects**, **Apply Gameplay Effect To Entity**, takes an entity, and does nothing at all to a body without an Ability System: the zombie would take nothing, and the log would say so once. See [Applying Effects in Scripts](./effects/applying.md).
:::

Hitting along the blade's path, rather than a line from the eyes, is what the combat chapter's attack windows do. <!-- check: link the combat chapter's attack window page once it exists --> Every node used here, and the others, is on [The Ability Graph](./abilities/ability-graph.md).

## 7. Grant It

1. Back on `my_character`, select the root object.
2. **Ability System** → **Abilities** → **+**. In the new **Grant** row:

| Row | Set to |
| --- | --- |
| **Ability** | `my_attack` |
| **Input ID** | -1 (as it comes) |
| **Input Tags** | **+**, then pick `input.attack` |

3. **File → Save**.

The left click in third person presses **Attack**, which carries the input tag `input.attack`; the Ability System starts every grant whose **Input Tags** hold exactly that tag, unless it is already running. See [Granting and Activation](./abilities/granting-and-activation.md#input-tags).

## 8. Play It

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/first-ability-play.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/first-ability-play.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-play.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/first-ability-play.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>Survival at night, third person behind <code>my_character</code>'s shoulder camera, the <b>Ability System</b> rows of <b>F3 + E</b> beside the picture. The zombie's punch takes <code>es:health</code> from 20 to 17; four swings and its bar runs out (it keeps punching meanwhile); a swing at the air and one at a planks block hurt nothing.</figcaption>
</figure>

1. **File → Exit**, `/es reload`.
2. Put a health bar over zombies, to see what they have left:

```mcfunction
/es mount @e[type=zombie] hud es:health_bar additive
```

3. Press **F5** for third person, look at the zombie within three blocks, and left-click.

| You do | What happens |
| --- | --- |
| Left-click the zombie | The arm swings; as it comes down the zombie flashes red, loses 5.904 health and turns on you. It is not pushed back: an effect's damage never shoves |
| Four swings | It dies: 20 health, 5.904 a swing |
| Swing at the air, or at a block | The swing plays; nothing is hurt, no block breaks |
| **F5** back to first person, left-click | Minecraft's own click: `my_combat` is live in third person only |

Why 5.904 and not 6: the zombie's own 2 armour takes a little off. Every hit on a living body goes through its armour, ES's own included, and at 2 armour a 6-point blow loses 1.6%. A zombie that spawned wearing armour pieces takes less. See [Every Hit, One Route](./vanilla-health-and-damage.md#every-hit-one-route). Letting the attack decide how much the blow is worth is the [Calculations](./effects/calculations.md#example-the-attack-decides-the-damage) page's built-in damage formula.

| Something is off | Look at |
| --- | --- |
| A click does nothing at all | The **Abilities** row: **Ability** empty, or **Input Tags** not exactly `input.attack` (a tag under it, such as `input.attack.heavy`, does not count). Or you are in first person |
| A click lunges as well | Chapter 6's **Attack** entry is still in `my_controls`: step 1 |
| The swing does not show, but the zombie is hurt | `my_anim` has no **Slot** node for `swing`'s slot |
| The swing shows, the zombie takes nothing | The **Effects** folder's **Apply Gameplay Effect To Entity** instead of the **Ability** folder's node; the zombie is further than 3 blocks; the notify is not on `swing`, or `swing` was not saved after it; the modifier's **Attribute** is not `es:damage` |
| The zombie takes damage but the swing is a twitch | `swing`'s blends: see the tip in step 5 |
| Your hearts do not drop when the zombie hits | Creative mode, or Peaceful |

A click during a swing starts nothing new: the press goes to the swing already running, and the first click after it ends starts the next one. A cooldown that spaces the swings out is on [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina).

## What You Just Used

| You did | It was | Read more |
| --- | --- | --- |
| Added **Ability System** | The body's tags, attributes, effects and abilities, kept by the server | [Gameplay Framework](./index.md#the-ability-system) |
| Watched `es:health` in **F3 + E** | Minecraft's health, mirrored | [Vanilla Health and Damage](./vanilla-health-and-damage.md) |
| Made `my_damage` | An instant effect with one modifier on `es:damage` | [Effects](./effects/index.md), [Attributes and Attribute Sets](./attributes.md) |
| Added a **Montage Notify** | A named moment in a montage the ability hears | [Notifies and Curves](../animation/montages/notifies-and-curves.md#montage-notify-and-montage-notify-window) |
| Made `my_attack` | An ability graph with a montage task | [Abilities](./abilities/index.md), [Ability Tasks](./abilities/tasks.md#montages) |
| Gave it **Asset Tags** `ability.attack` | What the ability is, for rules to match | [Gameplay Tags](./tags.md) |
| Traced a line, made target data | Who the effect lands on | [Targeting](./targeting.md#ways-to-pick-targets) |
| Added an **Abilities** row with **Input Tags** | A grant the key starts | [Granting and Activation](./abilities/granting-and-activation.md#input-tags) |
| `/es mount … hud es:health_bar additive` | The built-in health bar | [Built-in Assets](./built-ins/index.md#the-health-bar) |

## Next

| Read | For |
| --- | --- |
| [Vanilla Health and Damage](./vanilla-health-and-damage.md) | What changed for your own health, armour and death now that you have an Ability System |
| [Gameplay Tags](./tags.md) | The tags `my_attack` and its cooldown will use, in a table of your own |
| [Costs and Cooldowns](./abilities/costs-and-cooldowns.md) | A swing that costs stamina and waits half a second |
