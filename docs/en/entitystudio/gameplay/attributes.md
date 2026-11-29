# Attributes and Attribute Sets

An attribute is one of a body's numbers: `es:health`, `es:attack_power`, `es:stamina`. Attributes are declared in **attribute sets**, and a body has the attributes of the sets its **Ability System** is given. This page covers how an attribute's value is worked out, the attribute set editor, giving sets to a body, the sets ES ships, which attributes drive Minecraft's own, the two sides, and the nodes that read them. The examples give `my_character` ten more hearts, then a stamina bar of its own.

## Base and Current

Every attribute has two values:

| Value | Is | Changed by |
| --- | --- | --- |
| **Base** | What permanent changes have left it at | Instant effects (a blow, a heal, a cost), and a lasting effect's periodic ticks |
| **Current** | The base seen through every modifier the body's lasting effects hold on it. What gameplay reads | Lasting effects coming and going: a ten-second armour buff adds while it lasts, and takes exactly that away as it ends |

One number could not tell a wounded body from a debuffed one; two can, and a buff never has to remember what the value was before it.

Each line of an effect that changes an attribute (a **modifier**) has an **Operation**. All the modifiers on one attribute come to:

```
current = ((base + Add (Base)) × Multiply (Additive) ÷ Divide (Additive) × Multiply (Compound)) + Add (Final)
```

| **Operation** | Counts as | Two of them, 1.5 and 1.5 (or +5 and +5) |
| --- | --- | --- |
| **Add (Base)** | Added to the base, before any multiplying | +5 and +5 add +10 |
| **Multiply (Additive)** | A multiplier whose fractions add up: the **Magnitude** is the multiplier itself, 1.5 for +50 % | ×2.0, not ×2.25 |
| **Divide (Additive)** | The same, dividing | ÷2.0 |
| **Multiply (Compound)** | A multiplier that multiplies with the others of its kind | ×2.25 |
| **Add (Final)** | Added after every multiply: no percentage scales it | +10 |
| **Override** | The value, outright: the first override on the attribute wins, and nothing else counts | |

A base of 10, with **Add (Base)** 5, **Multiply (Additive)** 1.5 and **Add (Final)** 2: (10 + 5) × 1.5 + 2 = 24.5.

| Kind of effect | What a modifier does |
| --- | --- |
| **Instant** | Worked out against the base, and the answer becomes the new base. **Add (Base)** 6 on `es:damage` is a 6-point blow; **Add (Base)** −4 on `es:stamina` takes 4 for good |
| **Has Duration**, **Infinite** | Held on the current value while the effect lasts. **Add (Base)** here does not change the base: it adds at the base's step of the formula |
| Lasting, with a **Period** | Each tick works like an instant effect, on the base |

Every row of a modifier is on [Modifiers and Magnitudes](./effects/modifiers.md).

## The Attribute Set Editor

<figure><img src="/assets/entitystudio/gameplay/attribute-set-editor.webp" alt="my_stamina open in its tab, saved: the Attributes list with four rows, es:max_stamina Base 30 Min 1, es:stamina Base 30 Min 0 Max Attribute es:max_stamina, es:stamina_regen Base 6 Min 0, es:stamina_regen_delay Base 1 Min 0, each with its Level Curve folded under Base"><figcaption><code>my_stamina</code>, from the example at the end of this page: four rows, each unfolded, <b>Level Curve</b> folded under <b>Base</b>. The note in the <b>Max Attribute</b> field, <code>starts at 20.0</code>, is the built-in <code>es:stamina</code> set's value for <code>es:max_stamina</code>, not this set's 30.</figcaption></figure>

**Resources** → **Gameplay Abilities** → **Attribute Set**. Make one as any asset (**Add a New Resource** in your folder, **Rename**, double-click), or start from a built-in: ES's sets are in the read-only **registered** folder; open one and **Create Editable Copy**, or right-click it → **Copy** (see [Starting From a Built-in](./built-ins/index.md#starting-from-a-built-in)). The asset's id is its file name. The tab has **Save** and a status, as an Input Action's does, see [Making One](../movement/input/input-actions.md#making-one).

The set is one list, **Attributes**, one row per attribute:

| Row | Default | What it does | Pitfall |
| --- | --- | --- | --- |
| **Id** | Empty | How everything names the attribute, `es:health` style: a namespace, a colon, a name. Saved in lower case | An id is global: see below |
| **Base** | 0 | What a new body starts at. Unfold its **Level Curve** to scale it by the body's level: the base times the curve's value at the **Attribute Level** | A curve with no keys does not scale |
| **Min** | Blank: no floor | The lowest the base and the current value may go | Free text: a typo reads as blank, no floor |
| **Max** | Blank: no ceiling | The highest they may go | Leave it blank for no ceiling, not a very large number. Free text, as **Min** |
| **Max Attribute** | None | A ceiling that is another attribute: `es:stamina` never above `es:max_stamina`. When that one comes down, this one comes down with it, base and all; when it goes up, this one stays | |
| **Initial Only** | Off | On: the level curve sets it only as the body starts, not again when the body gains a level later (health that a level-up does not refill) | Only means something with a level curve |
| **Meta** | Off | A working value that exists only inside one effect's application: `es:damage`, `es:healing`. Never sent, never saved; it is emptied after each use | Ticking it turns **Replicate** off. A lasting effect that holds a modifier on a meta attribute (without a period) does nothing |
| **Replicate** | On | Players' games are sent it, the owner's included. Off: only the server has the real value, and each game works it out from the starting value and the effects it knows of | Health needs it; a number only the server reads does not |
| **Owner Only** | Off | With **Replicate** on: only the owning player's game is sent it, the others work it out. For a number only that player's screen shows: mana, ammunition | Turned off whenever **Replicate** is |

The checkboxes **Meta**, **Replicate** and **Owner Only** turn each other off when saved, as the table says, but go on showing what you ticked until the asset is opened again.

| Rule | |
| --- | --- |
| Ids are global | Two sets that both declare `es:health` declare the same attribute. A body given both has one `es:health`, from the set given first |
| Your own ids | Use a namespace of your own for a new attribute: `my:focus`. Reuse an `es:` id only to give one of ES's attributes other starting numbers |
| Dragging a set | An attribute set dragged from Resources onto any attribute field fills it in. A set with several attributes asks which, with a menu |

## Giving Sets to a Body

Two rows of the **Ability System**:

| Row | Default | What it does |
| --- | --- | --- |
| **Attribute Sets** | `es:vitals`, `es:combat`, `es:vanilla` | The sets the body is given as it loads, in this order. **+** adds one |
| **Attribute Level** | 1 (1 to 10000) | The level the attributes start at: every **Level Curve** is read here. The node **Init Attribute Set Defaults** sets them again at another level, a level gained |

A set the body cannot find is skipped, and the log says so once.

::: warning The list cannot be reordered, and the first set wins
Two sets declaring the same id: the body takes the one given first, without a word. Copy `es:vitals` to `my_vitals`, change its numbers and add it after `es:vitals`, and nothing changes. Remove `es:vitals` from the list first. A set whose ids no other set declares, such as a copy of `es:stamina`, can go anywhere.
:::

## The Built-in Sets

| Set | Given by default | Attributes |
| --- | --- | --- |
| `es:vitals` | Yes | `es:max_health` 20, `es:health` 20 (under `es:max_health`) |
| `es:combat` | Yes | `es:attack_power` 1, `es:armor` 0, `es:armor_toughness` 0, `es:knockback_resistance` 0 (0 to 1), `es:attack_speed` 4, `es:move_speed` 1, `es:jump_height_scale` 1; the meta `es:damage` and `es:healing` |
| `es:vanilla` | Yes | The eleven dials for Minecraft's own rules, see [The `es:vanilla` Dials](./vanilla-health-and-damage.md#the-es-vanilla-dials) |
| `es:stamina` | No | `es:max_stamina` 20, `es:stamina` 20, `es:stamina_regen` 4 a second, `es:stamina_regen_delay` 1 s |
| `es:mana` | No | `es:max_mana` 100, `es:mana` 100, `es:mana_regen` 5 a second, `es:mana_regen_delay` 1 s |
| `es:poise` | No | `es:max_poise` 100, `es:poise` 100, `es:poise_regen` 20 a second, `es:poise_regen_delay` 3 s |

`es:stamina`, `es:mana` and `es:poise` are each the name of a set and of an attribute in it; `es:damage` and `es:healing` are each an attribute and a built-in effect. Which one a field means is which kind of thing it asks for. Bounds and every detail: [Built-in Assets](./built-ins/index.md#attribute-sets).

## Linked to Minecraft

Some attributes drive Minecraft's own, on a living body:

| ES attribute | Minecraft's | What reaches Minecraft |
| --- | --- | --- |
| `es:max_health` | Max Health | Its base is Minecraft's base, kept in step both ways; effects add on top of it. See [Health](./vanilla-health-and-damage.md#health) |
| `es:health` | Health | The same number, read back every tick |
| `es:move_speed` | Movement Speed | The current value, as a multiplier on Minecraft's. It also scales **Character Movement**'s speeds |
| `es:jump_height_scale` | Jump Strength | Jumps this many times as high. It also scales **Character Movement**'s jump |
| `es:attack_power` | Attack Damage | What effects add to it: current minus base |
| `es:armor` | Armor | The same |
| `es:armor_toughness` | Armor Toughness | The same |
| `es:knockback_resistance` | Knockback Resistance | The same |
| `es:attack_speed` | Attack Speed | The same |

Only what effects add is pushed for the last five, as a modifier of its own on Minecraft's attribute: worn armour, potions and other mods go on counting on top, and a set's own `es:armor` base of 10 is ES's alone (the Damage Formula reads it; the armour bar does not show it). Minecraft caps its own side as usual: armour at 30.

## Two Sides

| | |
| --- | --- |
| The server | Holds the real values |
| A replicated attribute | Every game that sees the body is sent its base and current value. A game that is also sent the effect list (all of them under **Replication Mode** **Full**, the owner's under **Mixed**) works the current value out from its effects; the others show what they were sent |
| Not replicated (**Replicate** off, the `es:vanilla_*` dials) | Each game works it out from the starting value and the effects it knows of |
| Meta | Never sent |
| In a predicted ability | The player's game may put an effect on its own body early; the attributes it changes move at once, and move back if the server refuses |
| Saved | Never: a reload starts the body from its sets' numbers. See [Not Saved](./vanilla-health-and-damage.md#not-saved) |

## In Scripts

| Node | Folder | Pins | What it does |
| --- | --- | --- | --- |
| **Get Float Attribute** | **Effects** | **Attribute** | The current value. 0 for an attribute the body has not got. A player's game reads what it was sent |
| **Get Float Attribute Base** | **Effects** | **Attribute** | The base |
| **Init Attribute Set Defaults** | **Effects** | **Level**, **Initial Init** | Sets every base that has a level curve to its value at **Level**: a level gained. **Initial Init** also sets the **Initial Only** ones, as a body starting over. Server only |
| **Wait For Attribute Changed** | **Ability Async**, any script | **Target Actor** (self), **Attribute**, **Only Trigger Once** | Fires each time the current value changes, with **Attribute**, **New Value** and **Old Value**. A HUD bar listens with this |

There is no node that sets an attribute: an effect changes it, so the change can be predicted, stacked, removed and shown. To set a value outright, apply an effect with an **Override** modifier. Inside an ability, the tasks **Wait For Attribute Change** and its variants wait on a value, see [Ability Tasks](./abilities/tasks.md#attributes). Showing attributes on a HUD is in the UI chapter.

## Example: Ten More Hearts

`my_character` gets a second row of hearts while an effect is on.

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/gameplay/more-hearts.webp" style="width: 100%">
<source src="/assets/entitystudio/gameplay/more-hearts.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.en.vtt" srclang="en" label="English" default>
<track kind="captions" src="/assets/entitystudio/gameplay/more-hearts.zh.vtt" srclang="zh" label="中文">
</video>
<figcaption>In survival with <b>F3 + E</b> on: <code>my_more_hearts</code> applied, a second row of empty hearts and <code>es:max_health  40  (base 20)</code> with <code>add_base 20  ← my_more_hearts</code> under it; Instant Health fills four of them (28 health); removed, one row again and health cut to 20.</figcaption>
</figure>

1. A new Gameplay Effect, `my_more_hearts`: **Duration** **Infinite**; **Modifiers** → **+**: **Attribute** `es:max_health`, **Operation** **Add (Base)**, **Magnitude** 20. **Save**.
2. In your world:

```mcfunction
/es effect apply @s my_more_hearts
```

3. A second row of hearts appears, empty: the effect raised the most you can have, not what you have, and they fill as you heal. **F3 + E**: `es:max_health  40  (base 20)`, and under it `add_base 20  ← my_more_hearts`.
4. Take it off:

```mcfunction
/es effect remove @s my_more_hearts
```

Back to one row; health above 20 is cut to 20.

| Why | |
| --- | --- |
| An effect, not a set with a higher `es:max_health` | A player's max health is taken from the sets only the first time they wear an Ability System; Minecraft keeps it after that, see [Health](./vanilla-health-and-damage.md#health). An effect works on every body, every time |
| **Infinite** | Held until removed, then taken back exactly. An **Instant** one would raise the base for good |
| **Add (Base)** 20 | Adds 20 on the current value while it lasts; the base stays 20 |

## Example: Stamina of Your Own

`my_character` gets the built-in stamina numbers, with a larger pool and faster regeneration.

1. **Resources** → **Gameplay Abilities** → **Attribute Set** → **registered**: double-click `es:stamina`. It opens read-only.
2. **Create Editable Copy**: in the dialog, set **Copy to** to your folder and **Name** to `my_stamina`, and confirm. Close the read-only tab, and double-click `my_stamina` in your folder.
3. Change three **Base** rows, then **Save**:

| **Id** | **Base** |
| --- | --- |
| `es:max_stamina` | 30 |
| `es:stamina` | 30 |
| `es:stamina_regen` | 6 |
| `es:stamina_regen_delay` | 1 (as it is) |

4. On `my_character`'s root: **Ability System** → **Attribute Sets** → **+** → `my_stamina`. **File → Save**, then `/es reload` in your world.

**F3 + E** lists four more attributes: `es:max_stamina  30`, `es:stamina  30`, `es:stamina_regen  6`, `es:stamina_regen_delay  1`.

<!-- check: verify in the editor that Create Editable Copy on the registered es:stamina set shows the Copy Resource To dialog (Copy to, Name) and puts the copy in the folder picked -->

| Why | |
| --- | --- |
| A copy of `es:stamina` | The ids stay ES's own, so the built-in stamina cost and regeneration effects work with it |
| Nothing removed from **Attribute Sets** | `es:stamina` is not given by default: no other set on the body declares these ids |
| It does not refill yet | Stamina comes back only while the regeneration effect is on the body. [Costs and Cooldowns](./abilities/costs-and-cooldowns.md#example-1-a-swing-that-costs-stamina) puts it on, and makes the swing spend 4 |

## Pitfalls

| Symptom | Cause |
| --- | --- |
| A copy of a built-in set with new numbers changes nothing | The built-in is still in **Attribute Sets**, given first: remove it |
| An effect on `es:stamina` does nothing | The body has no set declaring `es:stamina`: add `es:stamina` or your copy. A modifier on an attribute the body has not got is skipped without a word |
| **Min** or **Max** seems ignored | A typo in the field reads as no bound |
| A value goes over its ceiling | **Max Attribute** is set on the ceiling instead of on the value it bounds |
| An armour base of 10 does not show on the armour bar | Only what effects add is pushed to Minecraft: [Linked to Minecraft](#linked-to-minecraft) |
| A buff to `es:damage` with a duration does nothing | `es:damage` is meta: change it from an instant effect or a periodic tick |
| Another player's game shows a different number | **Replicate** is off for it, or **Owner Only** is on |
| Attributes back to their starting numbers after a reload | They are not saved |

In Java: [Tags, Attributes and Effects in Java](./java/effects.md).
