Spawn Limits Per World (Paper configuration)
---
Below are the spawn limits per-world. Paper allows us to control each world's spawn limits individually. If a spawn limit has a -1, that means it uses the default from `world`. Note that the only main difference is that we allow slightly more monsters to spawn in the Nether, due to the large variety of monster types that spawn in the Nether (to help farming).

```
world:
  spawn-limits:
    water-ambient: 1
    monsters: 12
    animals: 3
    water-animals: 1
    ambient: 1
    axolotls: 1
    water-underground-creature: 1
world_nether:
  spawn-limits:
    water_ambient: -1
    monster: 20
    animals: -1
    water-animals: -1
    ambient: -1
    axolotls: -1
    water-underground-creature: -1
world_the_end:
  spawn-limits:
    water-ambient: -1
    monsters: -1
    animals: -1
    water-animals: -1
    ambient: -1
    axolotls: -1
    water-underground-creature: -1
```

Ticks-Per Mob Spawns (Bukkit configuration)
---
This controls how many ticks there must be between mob spawns of a given type of mob for each player on the server. Refer to [this article](https://bukkit.fandom.com/wiki/Bukkit.yml#ticks-per) for an understanding of how Bukkit ticks-per spawning works.

```
ticks-per:
  animal-spawns: 1200
  monster-spawns: 12
  water-spawns: 1
  water-ambient-spawns: 180
  water-underground-creature-spawns: 1
  axolotl-spawns: 1
  ambient-spawns: 1000
  autosave: 6000
```