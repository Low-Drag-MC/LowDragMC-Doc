# The Built-in Player

ES comes with a player model of its own, `es:player`: the same model as `es_player.glb`, set up with every animation a vanilla player has: walking, sneaking, swimming, flying with elytra, eating, using a bow, a shield, a trident… It follows the wearer's skin, armour, cape and held items.

```
/es mount @s body es:player
```

It is worn as **Skin** unless you say otherwise: your own model is hidden, and Minecraft moves you as always.

A player joining a world for the first time is put in it already, as `body`. Only that once: `/es unmount @s body` takes it off for good, and so does wearing something else as `body`. The server setting `players.wearBuiltInPlayerOnFirstJoin` (in the world's `serverconfig/es-server.toml`) turns this off.

## What It Is Made Of

| Part | Is |
| --- | --- |
| Meshes | One **Skinned Mesh Renderer** per mesh: body, wide and slim arms, the skin's outer layer, armour, cape, elytra |
| **Animation Blueprint** | On the root. Its variables are written from what the player is doing, each tick |
| **Player Skin** | Shows the parts that match the wearer's skin, see below |
| Held items | An **Inventory Renderer** on each hand's grip and on the head: whatever the wearer holds or wears there |

Its assets are listed under **built-in** on each Resources page, read only.

## Starting Your Own from It

**File → New → Prefab → Player (Built-in Template)** opens a copy of it as a new prefab. The copy is yours: change it, save it under your own name. It is no longer linked to the built-in one, so a later version of ES does not change it.

<figure>
<img src="/assets/entitystudio/prefabs/player-template.webp" alt="The Player template open in the editor, with its Player Skin component unfolded in the Inspector">
<figcaption>The template, with <b>Player Skin</b> unfolded.</figcaption>
</figure>

## Player Skin

**Player Skin** shows or hides objects to match the player wearing the prefab, as a vanilla player's model does. On anything that is not a player it uses your own skin.

| Setting | Lists the objects |
| --- | --- |
| **Skin** | Drawn with the wearer's skin. Hidden while the wearer is invisible |
| **Wide Arms** | Shown only for a skin with wide (4 pixel) arms |
| **Slim Arms** | Shown only for a skin with slim (3 pixel) arms |
| **Hat**, **Jacket**, **Left Sleeve**, **Right Sleeve**, **Left Pants Leg**, **Right Pants Leg** | Shown only while the wearer has that part turned on in Skin Customization |
| **Auto Detect** → **Detect** | Fills every list from the prefab's meshes, by their material: a mesh drawn with the player's skin is part of the skin, a blended one is the outer layer |

Add **Player Skin** to your own prefab from `es_player.glb` to get the same behaviour: give the meshes a material that uses the player's skin first, then press **Detect**.
