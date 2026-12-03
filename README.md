# Anarchist
My Minecraft Bedrock solo addon project

In this add-on, I’ve stuck close to the vanilla style, aiming not to stray too far from it. I created the entire thing myself, and it is currently in a very early stage of development.
Listed below are my additions, which include mobs, bosses, reworks of various game mechanics, weapons, events, and items.
The primary focus was on expanding the vanilla survival experience—reminiscent of *Terraria* mods—where the main objective is to defeat challenging bosses through a structured yet diverse progression system. The add-on introduces a storyline with three distinct paths; however, this is not yet fully implemented due to a limited amount of content.

![Anarchist Add-on icon](pack_icon.png)

#### Mobs

#### Vanilla Mob Additions

#### Zombie with a Sack

A vanilla zombie carrying a sack on its back. When killed, it spawns 1–2 baby zombies. You can see this mob in the combat system footage.

#### Daytime Mobs

#### Acorn

Spawns near the player during the day when oak leaves are nearby. The Acorn moves toward the player in clumsy bursts and can smash into the ground if the player dodges it.

**Drops:** Acorn.

![Acorn](mobs/acorn.gif)

#### Cactus

Spawns in the desert during the day. It moves by rolling and cannot climb blocks. The Cactus is clumsy and bursts into spikes when killed.

**Drops:** Cactus blocks and a Cactus Boomerang.

![Cactus](mobs/cactus.gif)

#### Ice Spirit

Spawns in icy biomes during the day. It jumps at the player and freezes them.

**Drops:** Soul Shard.

![Ice Spirit](mobs/ice_spirit.gif)

#### Sinker

Spawns in shallow water in swamps during the day. Currently, this mob is an ambient creature.

![Sinker](mobs/sinker.gif)

#### Jungle Spores

Spawns in jungles during the day. When other mobs approach, it releases a cloud that inflicts the Spore effect. It also releases a cloud when damaged.

The Spore effect deals damage to mobs that are not moving.

![Jungle Spores](mobs/spore.gif)

#### Underground Mobs

#### Miner

Spawns underground. The Miner is neutral and ignores the player unless attacked.

If given raw ore, it will usually throw back an ingot of that ore, less often an item made from that ore, and very rarely a unique item. When damaged, it emits steam.

![Miner — mining](mobs/miner1.gif)

![Miner — interaction](mobs/miner2.gif)

#### Torch Stealer

Spawns underground and steals the player's torches. The more torches there are near the player, the higher the chance of it spawning.

If the player is far enough away and has not attacked it, the Torch Stealer immediately burrows underground and disappears. When attacking, it moves by rolling and shoots molten coal.

![Torch Stealer — movement](mobs/torch_stealer1.gif)

![Torch Stealer — attack](mobs/torch_stealer2.gif)

#### Hammer Skeleton

Spawns underground, usually in groups of 1–2. It is hostile toward the player and attacks with powerful hammer strikes enhanced by a Weight, which pulls the player toward it. When his health drops below 50%, he creates a freezing zone.

![Hammer Skeleton](mobs/hammer_skeleton.gif)

#### Progression Mobs

#### Forest Sprout

Spawns in forests during the day after the Forest Spirit, the first boss, has been defeated. It attacks by shooting projectiles, but cannot attack if the player moves quickly around it, confusing it. When approached, it creates a thorny area.

**Drops:** Forest Bark, as well as any item from the Forest Spirit's bag except Forest Bark, with a very low chance.

![Forest Sprout](mobs/fof.gif)

A cold variant of this mob appears in the taiga. It attacks by creating eruptions from the ground. It becomes enraged if the player escapes from it, triggering frequent attacks for a short period. It also creates a thorny area when approached and has the same loot table.

![Cold Forest Sprout](mobs/fof_c.gif)

#### Frost Souls

Spawn in groups in snowy biomes at night after the Forest Spirit has been defeated. When the player approaches, they fly away. They cannot be attacked and do not interact with the world, but a Casket can be used to create a Frost Key.

They disappear at daytime, and only one group can exist at a time.

![Frost Souls — flight](mobs/snow_fairy1.gif)

![Frost Souls — key interaction](mobs/snow_fairy2.gif)

#### Event Mobs

#### Skeleton Guard

Spawns during the Night Fog event and is hostile toward both the player and the golem. It attacks with a spear. When killed, it turns into a ghost until all Guards have been killed.

**Drops:** Ancient Armor pieces and an Ancient Shield.

![Skeleton Guard — combat](mobs/guard1.gif)

![Skeleton Guard — ghost form](mobs/guard2.gif)

#### Skeleton Sniper

Spawns during the Night Fog event and attacks from long range with a crossbow, telegraphing its shots with a flash. When the player gets close, it runs away instead of attacking.

![Skeleton Sniper](mobs/sniper.gif)

#### Bosses & Progression

This section showcases the boss encounters, progression restrictions, and the two currently available progression paths in **Anarchist**.

#### Forest Spirit

The Forest Spirit is the first mandatory boss. Until it is defeated, the player cannot hold, equip, or use metal items.

#### Progression Restrictions

Before the Forest Spirit is defeated, descending below Y-level 55 applies the **Vines** effect. The player must return above this level or die.

The Vines effect prevents the use of certain items, deals damage, and limits visibility. The underground is also covered in fog until the Forest Spirit is defeated, making the area restriction visible to the player.

![Underground restriction](bosses/underground1.gif)

![Underground fog](bosses/underground2.gif)

#### Boss Fight

After the Music Box is activated, the Forest Spirit appears when the player moves away from it or when the melody ends. The entire fight is synchronized with the track **Relayouter Instrumental**.

Whenever the boss reaches certain health thresholds, it summons two additional Acorns. As long as at least one Acorn remains alive, the boss has **100% defense**.

![Forest Spirit — Acorns](bosses/for_spi_1.gif)

The Forest Spirit can only be summoned during the day. It leaves when night falls or when the track ends, and its attacks stop along with it.

An aura surrounds the boss and creates an arena boundary that prevents the player from leaving the fight area. At one point during the encounter, this boundary shrinks.

![Forest Spirit — Arena](bosses/for_spi_2.gif)

**Boss drops:**
- **Forest Bark** — crafting material.
- **Forest Cane** — weapon.
- **Thorny Wreath** — equipment.
- **Glowing Acorn** — navigation item.
- **Acorn** — healing item and crafting material.

![Forest Spirit — Loot](bosses/for_spi_3.gif)

#### The Anarchist Path

The Anarchist Path is one of the three progression paths in the add-on. It challenges the player with a different set of encounters.

To enter this path, the player must use the Forest Totem near the statue. They must then defeat the Forest Spirit from beginning to end without taking damage more than five times.

![Entering the Anarchist Path](bosses/totem_to_anarch.gif)

After defeating the Forest Spirit on the Anarchist Path, the player can no longer fight the Creatures — the bosses belonging to the Player Path. Instead, a unique boss becomes available at the end of each chapter.

![Forest Spirit — Anarchist Path](bosses/for_spi_anarchist.gif)

Defeating each Anarchist Path boss unlocks a new ability. The Forest Spirit grants **Rage**: it builds up as the player deals damage and is reset when the player takes damage.

While active, Rage increases damage by **15%**. Its duration is extended whenever the player kills a mob while Rage is active.

![Rage ability](bosses/rage.gif)

#### The Player Path

On this path, the player faces additional bosses built around smaller combat challenges.

#### Creature Cage No. 618

The first of these bosses is **Creature Cage No. 618**. It is summoned using the Dark Blade, which is obtained by activating the Music Box underground.

![Creature Cage No. 618 — Summoning](bosses/plr618_spawn.gif)

**Phase 1**

The boss has five attacks that are selected in a random order. During this phase, it has increased defense and can move around.

![Creature Cage No. 618 — Phase 1](bosses/plr618_1.gif)

**Phase 2**

The boss becomes stationary and creates orbits around itself. They rotate counterclockwise while moving closer to and farther away from the Cage.

During phases 2 and 3, the player is forced to rotate clockwise. Pillars also appear near Creature Cage No. 618 and deal heavy damage.

![Creature Cage No. 618 — Phase 2](bosses/plr618_2.gif)

**Phase 3**

Another set of orbits appears. It moves toward and away from the Cage asynchronously with the first set.

During this phase, the pillars strike less frequently but cover a larger area. The boss has **100% defense**, so the player must survive for 30 seconds to complete the phase.

At the 15-second mark, a chain-explosion attack is created near the player, preventing them from simply standing still until the phase ends.

![Creature Cage No. 618 — Phase 3](bosses/plr618_3.gif)

After defeating the boss, the player sees a cutscene in which Adam, one of the add-on's characters, speaks to them. The player then officially enters the Player Path.

The Dark Dagger becomes available after this encounter. It currently has no unique abilities; these will be added in a future update.

![Creature Cage No. 618 — Cutscene](bosses/plr618_scene.gif)

#### In Progress

#### Frost Guardian

The Frost Guardian is the second mandatory boss. It is summoned using the **Frost Key**, which is obtained by activating the Music Box near the Frost Souls.

![Frost Guardian — In Progress](bosses/made_in_progress.png)

![Frost Guardian — In Progress](bosses/made_in_progress2.png)

#### Trader

The Trader is the second boss on the Player Path. Unlike other encounters, this boss is created by the player themselves — and then fought.

![Trader](bosses/traider_normal.png)

#### Equipment and Progression Items

#### Armor Sets

One of the add-on's core mechanics, inspired by the **Fargo's Souls** mod for Terraria.

Each armor set provides three effects:
- **Helmet and chestplate:** one shared effect
- **Leggings and boots:** another shared effect
- **Full set:** a unique bonus effect

Set effects are activated simply by wearing the corresponding pieces. Each set can also be crafted into a dedicated set item.

![Armor set mechanics](equipment/armor_set.gif)

The add-on also features incomplete armor sets. The **Ancient Set** is currently the only example: it has no leggings and does not have a dedicated set item, making it a unique exception.

![Ancient Set](equipment/old_set.gif)

There is no limit on how many different set bonuses can be active at once. The current number of sets is still small, but dedicated limitations and framework systems may be added in the future. Effects from identical sets do not stack, while effects from different sets can stack when they influence the same mechanic.

![Multiple armor sets](equipment/sets.gif)

#### Set Effects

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

#### Additional Mechanics

- **Rotten Set:** Crafted from Rotten Flesh. The Decay effect is inflicted by zombies with a 1-in-3 chance. While Decay is active, taking damage also deals additional damage equal to 15% of the player's current health.
- **Forest Set:** Crafted from Forest Bark, which becomes available after defeating the Forest Spirit.
- **Regeneration:** Restores 1 health per activation. The interval between activations increases with each additional regeneration level. This system works independently of the vanilla Regeneration effect.
- **Iron Defender:** A unique summon controlled by the Iron Set.

![Iron and Copper Sets](equipment/iron_and_copper.gif)

![Leather Set](equipment/leather.gif)

#### Statue

A structure that appears near the player's spawn point. The statue is indestructible. Hostile mobs do not spawn nearby, and approaching it restores the player's health and hunger.

When the player comes close, the statue also displays a chat message indicating their current progression path. Players following the **Anarchist Path** do not receive health or hunger regeneration from the statue.

![Adam Statue](equipment/adam_statue.gif)

#### Forest Totem

An item used to farm Acorns. Acorns spawn around the totem at an increased rate.

The Forest Totem is also required to enter the **Anarchist Path** and will serve as a progression item in future content.

![Forest Totem](equipment/acorn_totem.gif)

#### Anarchist Memory

Granted to the player when they enter the **Anarchist Path**. It provides hints and guidance for progressing through the boss encounters.

For now, the item also activates **Rage**, although this ability is planned to be moved to a different item in the future.

![Anarchist Memory](equipment/anarchist_memory.gif)

#### Achievements

The player always has access to the **Memories** item in their inventory. Activating it opens a list of achievements that guide the player through the add-on's progression.

Achievements are divided by difficulty and progression path, and each category has its own unlock sound. Some achievements become marked as unavailable when the player has passed the point at which they could have been obtained.

![Achievements interface](equipment/atchievments2.gif)

#### Light Guides

Items that implement a dynamic lighting system. Each one creates a summoned entity that follows the player and provides moving light.

![Acorn Light Guide](equipment/ligt_acorn.gif)

![Light Guide](equipment/lightner.gif)

#### Wreaths

Wearable equipment that improves the player's survivability. There are currently two wreaths: the **Wreath** and the **Thorny Wreath**.

- **Thorny Wreath:** Obtained after defeating the Forest Spirit. Grants 4 additional health. When the player takes damage, it reduces the healing cooldown by 15% of its current value.
- **Wreath:** Appears at night in flower fields. Equipping it increases maximum health by 2. It also blocks incoming damage after the player has avoided taking damage for 30 seconds.

![Wreath damage blocking](equipment/wreath_block.gif)

![Wreath](equipment/wreath.gif)

#### Underground Items

Items designed to make mining and underground exploration more convenient. The current selection includes two unique items and the Light Guides. More underground content and equipment are planned to make exploration more dynamic and enjoyable.

- **Pocket Furnace:** Drops from the Miner with a 7.5% chance. It smelts ores in the player's inventory and uses coal as fuel.
- **Ore Excavator:** Mines additional ore blocks connected to the first block mined. The additional blocks are mined according to the type of pickaxe held by the player.

![Ore Excavator](equipment/ore_excavator.gif)

#### Technical Implementation

The add-on replaces the vanilla armor interface with a custom health display showing the player's current health and maximum health.

This change was necessary because the armor and health systems have both been reworked. The custom system allows armor values to exceed the vanilla limit of 20 and provides flexible control over the player's health. This flexibility makes mechanics such as the Wreath and the Ancient Set's lethal-damage protection possible.

![Custom health and armor demonstration](equipment/demonstration.gif)

#### Combat System

This section showcases the custom weapons, combat mechanics, and equipment interactions in **Anarchist**.

![Combat system — hammer and lunge](battle/hammer_and_lunge.gif)

#### Parrying

Parrying can be triggered by using a shield just before taking damage. It can also be performed while the player is executing a lunge.

Fall damage can be parried as well: look downward and use the shield just before hitting the ground.

![Parrying](battle/parrys.gif)

#### Projectile Deflection

Boomerangs can be deflected by other projectiles, including other boomerangs. A successful deflection sends the boomerang flying again. This is especially useful because boomerangs have a cooldown between throws.

![Boomerang](battle/boomerang.gif)

![Boomerang parry](battle/boomerang_parry.gif)

#### Tomes

A Tome can be equipped in the off-hand. Once summoned, it follows the player and automatically attacks hostile mobs.

While the Tome is on cooldown, the player can attack manually. This allows the Tome to launch its next attack a little earlier.

![Tomes](battle/books.gif)

#### Hammers

Hammers share the Mace's core mechanic, but also create an additional area-of-effect strike.

When the player wears Weights, a hammer creates an extra wave that pulls nearby enemies toward the player. The hammer's cooldown also progresses more slowly while the player is standing still.

![Hammer — Weight wave](battle/weights1.gif)

![Hammer — additional attack](battle/weights2.gif)

#### Spears

Spears can be enhanced by equipping a Cloak. Cloaks increase the player's speed while running with the right mouse button held.

A regular spear attack can also impale mobs. The attack knocks back mobs behind the initial target, extending its reach.

![Spear](battle/spear1.gif)

![Cloak](battle/cloacks.gif)

#### Blades

Blades deal additional damage when striking a mob from behind. Strong back attacks have a short cooldown.

A dedicated parry mechanic is planned for the future: the player will dodge an incoming attack and counter with a critical hit.

![Blade](battle/dagger.gif)

#### Canes

When the player finishes using a Cane, it creates a chain attack. If the attack hits, it spawns a sprout that heals the player for **2 HP**.

![Forest Cane](battle/cane.gif)

Currently, the Forest Cane is the only Cane available. It drops from the Forest Spirit.

In the future, Canes will become a separate weapon class focused on healing. They will have a long cooldown and a lengthy use time, leaving the player vulnerable. In exchange, their attacks will be relatively easy to land and deal considerable damage.

#### Lunges

Lunges are performed when the player uses a sword while wearing Scabbards. Lunges have a cooldown, but with dual Scabbards the player can perform an additional lunge before the cooldown has finished.

Soul Scabbards create projectiles that home in on nearby mobs. On hit, these projectiles deal damage and slow their target.

![Scabbards](battle/scabbards.gif)

#### In Progress

A two-handed weapon system is currently in development. Equipping a two-handed weapon will lock the off-hand slot.

These weapons will have a wind-up before attacking and will create an area of attack instead of dealing direct damage. They will also feature combo chains, with follow-up attacks similar to those found in RPGs.

![Two-handed weapon system — in progress](battle/made_in_progress.gif)

