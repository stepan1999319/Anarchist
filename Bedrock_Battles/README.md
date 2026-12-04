![Character Showcase](menu/person_main2.gif)

# Bedrock Battles

## Menu

The menu uses a keyboard/controller-based navigation system, where every control input is assigned a specific function for interacting with the interface.

### Controls

| Input | Action |
|---|---|
| A / S / W / D | Navigate Left / Down / Up / Right |
| Q / Drop | Reload |
| Space / Jump | Primary Interaction |
| LMB / Attack | Back |
| RMB / Use | Forward |
| Item Slot | Adjust Menu Camera Zoom |

![Menu Controls](menu/buttons.gif)

### Menu Tabs

The menu is divided into three main tabs: **Servers, Characters, and Lobby**.

**Servers**

Allows players to configure and create their own server or select one of the existing servers.

Available settings include:
- Game mode (2 available modes)
- Lobby size
- Map size
- Round duration
- Score limit required to end the round

**Characters**

Allows players to select their character.

Additional customization options and character-specific builds are planned for this tab.

**Lobby**

Displays the current squad and the readiness status of each player.

Server settings are displayed and managed through the Servers tab.

![Character Showcase](menu/person_main.gif)

## Characters

### Homelander

**Laser** — Fires a beam in the direction the player is looking. It deals increased continuous damage on direct contact and reduced damage when the target is behind an obstacle. Sustained use puts the ability on cooldown. Full cooldown: **10 seconds**.

![Homelander Laser](HL/hl_lazer.gif)

**Dash** — Quickly propels the player in the direction they are looking. Colliding with an obstacle creates a crater that deals heavy damage. Cost: **1 XP**.

![Homelander Dash](HL/hl_dash.gif)

**Milk** — Activated by looking upward. After use, it gradually restores the health missing at the moment of activation. The more health that needs to be restored, the longer the process takes. Cooldown: **45 seconds**.

![Homelander Milk](HL/hl_milk.gif)

**Grab** — A short horizontal dash that throws a target forward when it is crossed. The target takes increased damage if it collides with an obstacle. Cost: **2 XP**.

![Homelander Grab](HL/hl_grab.gif)

**Ultimate** — A long, sustained dash in the direction the player is looking. Hitting a target launches them high into the sky and triggers their death scene. Cost: **4 XP**.

The scene changes the sky texture depending on the time of day.

![Homelander Ultimate — Night](HL/hl_scene_night.gif)

![Homelander Ultimate — Day](HL/hl_scene_day.gif)

**Passive Ability** — High-speed collisions create craters regardless of which ability caused the impact. This passive also reduces damage from similar impact-based abilities by **50%**.

### V1

**Pistol** — Fires a single shot that deals high direct damage. Has a moderate interval between shots.

![V1 Pistol](V1/v1_shot.gif)

**Coins** — Throws a coin that acts as a ricochet point for pistol and railgun shots. A ricochet reduces damage by **50%**, but each subsequent coin increases it by **25%**. A coin is destroyed when it touches the ground or is hit by a projectile. Up to **4 coins** can exist at once, with a **3-second cooldown** for each coin.

![V1 Coins](V1/v1_coins.gif)

**Parry** — A short left-hand strike that reduces all incoming damage by **80%** during the action. Projectiles approaching from the front are reflected back with increased force and deal damage on impact. A parried coin is marked with a particle effect and can no longer be destroyed by being hit. If an enemy hits the player during the parry, they are knocked away and take moderate damage. Cost: **1 XP**.

![V1 Parry — Melee](V1/punch_parry.gif)

![V1 Parry — Laser Reflection](V1/lazer_parry.gif)

**Railgun** — Fires a powerful shot that creates a shockwave, damaging and knocking back targets in a large area. The blast also affects the shooter, but with reduced damage and knockback. Both damage and knockback increase closer to the explosion's epicenter. When the shot ricochets, direct-hit damage is not applied; only the explosion damage counts. Cost: **2 XP**.

![V1 Railgun](V1/v1_royalgun.gif)

**Ultimate** — Fires a shotgun blast. On hit, the player dashes toward the target, strikes them, and drives them into the ground. The target then sees a death scene. Cost: **4 XP**.

![V1 Ultimate](V1/v1_ult_use.gif)

![V1 Death Scene](V1/v1_scene.gif)

**Passive Ability** — Dashes consume **20% energy**, with each consecutive dash costing an additional **5%**.

## Mechanics

Each player's experience bar serves as an **energy meter**. Abilities consume this energy, which is replenished through kills, dealing damage, and passive regeneration over time.

Each character has a separate health pool and their own health-recovery mechanics. Homelander can restore health using Milk and also gradually regenerates health when critically low. V1 restores health through blood.

**Blood** drops from opponents when they take damage or die. It can be collected for healing, but disappears after a while.

## Cancelled / Unfinished Mechanics

The add-on already supports the underlying character customization logic, including skins, individual character parts, effects, and scenes.

There is also a completed but not yet implemented system for **stun effects and custom character effects**. These effects were intended to let players customize their builds and adapt each character's playstyle.

For example:
- **V1** could generate blood himself, although his own blood would restore less health. He could also make enemies bleed even if they normally could not.
- **Homelander** could fly, but only for a limited time.
