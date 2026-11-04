# Enemies and attack patterns

This document describes how the Thargoids behave: common enemies, waves, Interceptor bosses and the final Titan.
The browser version runs the very same Python code, packaged with pygbag (`packaging/web/make_web.py`): everything below applies to both versions.

## Where the code lives

| File | Role |
|---|---|
| `settings/balance.py` | All the numbers: enemy stats (`ENEMIES`), bosses (`BOSSES`), sectors (`LEVELS`) |
| `maelstrom/enemies.py` | `Enemy`, `Interceptor` (boss) and `Titan` classes: movement and attacks |
| `maelstrom/levels.py` | Wave formations and generation of a sector's script |
| `maelstrom/session/combat.py` | Enemy shots, collisions, damage, rewards |
| `maelstrom/session/game.py` | Game loop, sequence of waves, warning, then boss |

Enemies do not touch the session directly: they go through `game.enemy_fire`, `game.spawn_enemy` and `game.target`. In co-op, `game.target` returns the nearest living ship.

## Common rules

- **Hit points**: base value multiplied by `1 + 0.20 x sector index` (`LEVEL_HP_SCALE`). Asteroids also get a size factor, squared.
- **Damage**: contact and shots multiplied by `1 + 0.18 x sector index` (`LEVEL_DAMAGE_SCALE`). An enemy shot deals 18 base damage (`ENEMY_SHOT_DAMAGE`).
- **First shot**: randomly delayed (between 40 % and 100 % of the fire interval), so the shooters of one wave do not all fire at once.
- **Firing zone**: an enemy only fires when it is well on screen (x between 80 and the screen width minus 10).
- **Entry and exit**: enemies come in from the right and move left. They do not wrap around the screen and do not bounce: an enemy that leaves the screen is removed, without counting as a kill.
- **Rewards**: a destroyed enemy yields its alloy (`alloy`) and may drop a container, with a chance equal to its `drop` rate multiplied by the best drop bonus among the ships.

## Common enemies

| Enemy | HP | Speed | Contact | Alloy | Drop | Shots |
|---|---|---|---|---|---|---|
| swarm | 5 | 250 | 14 | 1 | 5 % | No |
| scout | 16 | 140 | 18 | 2 | 22 % | 1 aimed shot / 1.25 s |
| marauder | 26 | 170 (dash 680) | 26 | 3 | 30 % | No |
| berserker | 70 | 120 | 30 | 6 | 65 % | 3-shot fan / 0.95 s |
| mine | 10 | drifts | 20 | 1 | 0 % | No |
| asteroid | 40 (by size) | drifts | 25 | 0 | 12 % | No |

### swarm

- Moves left along a sine wave.
- In some formations, it slides gently towards the player's height while it is still ahead of them (`home` parameter). This is a light vertical homing, not a real chase.
- Attacks by contact only.

### scout

- Moves along a sine wave.
- Fires a single shot aimed at the player every 1.25 s, at 300 px/s.

### marauder

Has no projectile: its attack is a telegraphed dash in four steps.

1. **Entry**: moves in fast to a position between 72 % and 86 % of the screen width.
2. **Tracking**: for 1.1 s, lines up with the player's height.
3. **Aiming**: for 0.45 s, a red line flashes. This is the cue to move away.
4. **Dash**: charges left in a straight line at 680 px/s, without correcting its course.

### berserker

1. **Entry**: reaches a position between 74 % and 86 % of the width.
2. **Hovering**: bobs up and down for 11 s, firing every 0.95 s a fan of 3 shots aimed at the player, at 285 px/s.
3. **Leaving**: flies off to the left, speeding up.

### mine (caustic mine)

- Drifts with the scenery, bobbing slightly.
- Bursts at the slightest contact with the player.
- When destroyed, it leaves a caustic cloud (radius 62, 3.2 s). Flying through it applies the caustic status: 4 damage/s for 6 s to the hull, whether the shield is up or not.

### asteroid

- Destructible obstacle that drifts while spinning. Size 16 to 34; its HP grow with its size.

## Waves and difficulty

### A fixed script per sector

`build_script` (`maelstrom/levels.py`) generates all the waves of a sector from a fixed seed. Every attempt therefore replays the same waves at the same moments: a sector can be learned by heart. Only drops are random.

- The first wave arrives at 2.5 s; the last one starts at the latest 3 s before the end.
- Each wave is drawn among the sector's formations, according to their weights.
- The gap between two waves is `gap x (1 - 0.35 x progress) x random(0.75 to 1.25)`: waves come up to 35 % closer together towards the end of the sector (`GAP_RAMP`).

### Formations

| Formation | Content |
|---|---|
| swarm_line | 5 swarms in a line, slight sine, vertical homing |
| swarm_wave | 6 swarms on a wide sine wave |
| swarm_v | 7 swarms in a V, vertical homing |
| scout_pair | 2 scouts |
| scout_trio | 3 scouts spread over the height |
| marauder | 1 marauder |
| berserker | 1 berserker |
| mines | 4 mines |
| asteroids | 3 to 5 asteroids of various sizes |

### Sectors

| Sector | Duration | Boss | Initial gap | Formations (weight) |
|---|---|---|---|---|
| merope | 120 s | cyclops | 2.0 s | swarm_line 4, swarm_wave 3, scout_pair 3, asteroids 4, marauder 1 |
| oracle | 150 s | basilisk | 1.75 s | swarm_wave 3, swarm_line 2, scout_pair 3, scout_trio 2, marauder 3, mines 2, asteroids 2 |
| pleiades | 150 s | medusa | 1.55 s | swarm_v 3, swarm_wave 2, scout_trio 3, marauder 3, berserker 2, mines 3 |
| maelstrom | 180 s | hydra | 1.45 s | swarm_v 3, swarm_wave 2, scout_trio 3, marauder 3, berserker 3, mines 2, asteroids 1 |
| titan (hidden finale) | 35 s | titan | 1.7 s | scout_trio 2, marauder 3, berserker 2, swarm_v 2, mines 2 |

The titan sector is not shown in the sector picker: it is reached straight after defeating the Hydra.

### Boss arrival

When the sector's duration is over, the game waits for the last enemy ships to leave the screen, at most 5 s (`BOSS_CLEAR_WAIT`). Mines and asteroids are not waited for. A 9 s warning follows (`BOSS_WARNING`), then the boss enters.

## Bosses: the Interceptors

Each boss has several hearts to destroy one after the other.

### Phases

| Phase | Duration | Effect |
|---|---|---|
| Entry | variable | Glides in from the right to 80 % of the width |
| Armored | 5 s | Petals closed: takes only 9 % of the damage (`BOSS_ARMOR`) |
| Exposed | 6 s | Heart open: full damage, but it fires 1.35 times less often |
| Stagger | 2.2 s | After losing a heart: invulnerable, and a shutdown wave disables the ships for 2 s |

### Movement

It slowly drifts up and down (about a quarter of the screen height on each side of the centre) and a little back and forth.

### Attacks

The boss launches one attack per period, in a **fixed order that loops**, with no random draw.

| Attack | Description |
|---|---|
| aimed | Fan of `5 + 2 x (sector index / 2)` shots aimed at the player, faster than the boss's other shots |
| radial | Ring of `14 + 2 x sector index` shots; the ring rotates a little with each volley |
| spiral | For 1.5 s, two opposite rotating streams of shots, one shot every 0.055 s |
| swarm | Releases 5 swarms in a column in front of it |
| mines | Drops 2 mines, one heading up, the other down |

| Boss | Hearts | HP per heart | Period | Attack order |
|---|---|---|---|---|
| cyclops | 2 | 950 | 1.3 s | aimed, radial, aimed, swarm |
| basilisk | 3 | 1600 | 1.15 s | aimed, radial, swarm, spiral |
| medusa | 4 | 1700 | 1.0 s | radial, spiral, mines, aimed, swarm |
| hydra | 5 | 1800 | 0.92 s | spiral, aimed, radial, swarm, mines, spiral |

### Damage and rewards

- Contact with the boss: 46 (`BOSS_CONTACT`). Boss shots: 260 px/s (`BOSS_SHOT_SPEED`).
- Each heart destroyed: 8 alloy and 2 bonuses dropped.
- Boss death: 30 alloy, all enemy shots vanish, remaining enemies are destroyed and the player is invulnerable during the 2.4 s death animation.

## Final boss: the Titan

The Titan works like the Interceptors, with a few differences.

- **6 red pods** to destroy (the equivalent of hearts), 1100 HP each, 0.9 s period.
- **Movement**: barely moves, centred at mid-height.
- **Two forms**: when all the pods of the first form are destroyed, it rises again, changes colour, its pods get 30 % more HP and it attacks faster (period multiplied by 0.82). Shots on screen vanish and 3 bonuses are dropped. Only the death of the second form wins the campaign.

### Attack order

sweep, beam, radial, caustic, aimed, spiral, sweep, beam, swarm

### Titan-only attacks

| Attack | Description |
|---|---|
| sweep | For 1.4 s, whips a wall of shots across a 1.5 rad arc on the player's side; 3 side-by-side shots every 0.06 s |
| beam | Death ray: locks onto the nearest player, charges for 1 s (visual cue), then stays live for 0.85 s. 32 px wide, 42 damage. Its direction is fixed when it starts: it can be dodged by moving during the charge |
| caustic | Spits 3 mines in a fan (up, straight ahead, down) |
| radial | Denser than the Interceptors' version: 22 shots, 24 in the second form |

The aimed, spiral and swarm attacks are the Interceptors' ones. Since the Titan is in the fifth sector, its aimed attack fires 9 shots.

## Damage taken by the player

| Source | Damage | Note |
|---|---|---|
| Enemy shot | 18 x sector scaling | The shot vanishes when it hits |
| Contact with an enemy | `contact` value from the table x scaling | The enemy loses 30 HP in return (`CONTACT_SELF_DAMAGE`) |
| Contact with a boss | 46 | |
| Titan's beam | 42 | |
| Caustic cloud | 4/s for 6 s | "caustic" malus, ignores the shield |

- The shield absorbs damage before the hull, except for the caustic status.
- After a hit, the ship is invulnerable for 0.6 s (`HIT_INVULN`).
- The ship's hitbox is deliberately small (7 px, `SHIP_HITBOX`), as in shot-dodging games.

## Summary: who attacks how

- **Shoot at the player**: scout (single shot) and berserker (3-shot fan).
- **Attack by collision**: swarm, and above all the marauder, with its dash announced by a red line.
- **Obstacles**: mine (caustic cloud when destroyed) and asteroid.
- **Complex patterns**: reserved for bosses. They always chain their attacks in the same order; the Titan adds the sweep, the death ray and a second form.
