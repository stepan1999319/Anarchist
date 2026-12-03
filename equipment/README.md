# Equipment and Progression Items

## Armor Sets

One of the add-on's core mechanics, inspired by the **Fargo's Souls** mod for Terraria.

Each armor set provides three effects:
- **Helmet and chestplate:** one shared effect
- **Leggings and boots:** another shared effect
- **Full set:** a unique bonus effect

Set effects are activated simply by wearing the corresponding pieces. Each set can also be crafted into a dedicated set item.

![Armor set mechanics](armor_set.gif)

The add-on also features incomplete armor sets. The **Ancient Set** is currently the only example: it has no leggings and does not have a dedicated set item, making it a unique exception.

![Ancient Set](old_set.gif)

There is no limit on how many different set bonuses can be active at once. The current number of sets is still small, but dedicated limitations and framework systems may be added in the future. Effects from identical sets do not stack, while effects from different sets can stack when they influence the same mechanic.

![Multiple armor sets](sets.gif)

### Set Effects

| Armor Set | Leggings and Boots | Helmet and Chestplate | Full Set |
|---|---|---|---|
| **Leather** | Increases horse movement speed | Regenerates the horse's health | Allows the horse to attack hostile mobs |
| **Rotten*** | Reduces the duration of the Hunger effect | Reduces the effects of Decay* | Restores health equal to 17.5% of the maximum health of a mob killed by the player |
| **Chainmail** | Increases pickaxe durability by 20% | Adds 2 damage to pickaxes | Notifies the player about nearby ores |
| **Forest*** | Increases axe durability by 20% | Adds 2 damage to axes | Fells an entire tree at once |
| **Copper** | Releases an electrical charge when the player takes damage | Releases a charge when the player deals damage | Allows the charge to chain between mobs |
| **Golden** | Reduces the cooldown between healing activations | Increases regeneration by 1* | Increases maximum health by 2 |
| **Iron** | Increases the Iron Defender's movement speed | Increases the Iron Defender's range | Allows the Iron Defender to attack three times in a row* |
| **Ancient** | — | — | Grants 6 seconds of survival after receiving lethal damage |

### Additional Mechanics

- **Rotten Set:** Crafted from Rotten Flesh. The Decay effect is inflicted by zombies with a 1-in-3 chance. While Decay is active, taking damage also deals additional damage equal to 15% of the player's current health.
- **Forest Set:** Crafted from Forest Bark, which becomes available after defeating the Forest Spirit.
- **Regeneration:** Restores 1 health per activation. The interval between activations increases with each additional regeneration level. This system works independently of the vanilla Regeneration effect.
- **Iron Defender:** A unique summon controlled by the Iron Set.

![Iron and Copper Sets](iron_and_copper.gif)

![Leather Set](leather.gif)

## Statue

A structure that appears near the player's spawn point. The statue is indestructible. Hostile mobs do not spawn nearby, and approaching it restores the player's health and hunger.

When the player comes close, the statue also displays a chat message indicating their current progression path. Players following the **Anarchist Path** do not receive health or hunger regeneration from the statue.

![Adam Statue](adam_statue.gif)

## Forest Totem

An item used to farm Acorns. Acorns spawn around the totem at an increased rate.

The Forest Totem is also required to enter the **Anarchist Path** and will serve as a progression item in future content.

![Forest Totem](acorn_totem.gif)

## Anarchist Memory

Granted to the player when they enter the **Anarchist Path**. It provides hints and guidance for progressing through the boss encounters.

For now, the item also activates **Rage**, although this ability is planned to be moved to a different item in the future.

![Anarchist Memory](anarchist_memory.gif)

## Achievements

The player always has access to the **Memories** item in their inventory. Activating it opens a list of achievements that guide the player through the add-on's progression.

Achievements are divided by difficulty and progression path, and each category has its own unlock sound. Some achievements become marked as unavailable when the player has passed the point at which they could have been obtained.

![Achievements interface](atchievments2.gif)

## Light Guides

Items that implement a dynamic lighting system. Each one creates a summoned entity that follows the player and provides moving light.

![Acorn Light Guide](ligt_acorn.gif)

![Light Guide](lightner.gif)

## Wreaths

Wearable equipment that improves the player's survivability. There are currently two wreaths: the **Wreath** and the **Thorny Wreath**.

- **Thorny Wreath:** Obtained after defeating the Forest Spirit. Grants 4 additional health. When the player takes damage, it reduces the healing cooldown by 15% of its current value.
- **Wreath:** Appears at night in flower fields. Equipping it increases maximum health by 2. It also blocks incoming damage after the player has avoided taking damage for 30 seconds.

![Wreath damage blocking](wreath_block.gif)

![Wreath](wreath.gif)

## Underground Items

Items designed to make mining and underground exploration more convenient. The current selection includes two unique items and the Light Guides. More underground content and equipment are planned to make exploration more dynamic and enjoyable.

- **Pocket Furnace:** Drops from the Miner with a 7.5% chance. It smelts ores in the player's inventory and uses coal as fuel.
- **Ore Excavator:** Mines additional ore blocks connected to the first block mined. The additional blocks are mined according to the type of pickaxe held by the player.

![Ore Excavator](ore_excavator.gif)

## Technical Implementation

The add-on replaces the vanilla armor interface with a custom health display showing the player's current health and maximum health.

This change was necessary because the armor and health systems have both been reworked. The custom system allows armor values to exceed the vanilla limit of 20 and provides flexible control over the player's health. This flexibility makes mechanics such as the Wreath and the Ancient Set's lethal-damage protection possible.

![Custom health and armor demonstration](demonstration.gif)
