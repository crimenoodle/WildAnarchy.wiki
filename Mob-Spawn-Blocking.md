We also have some logic to prevent mobs from over-spawning. These are matched to the [limits defined here](https://github.com/sleepylessons/NetherAnarchy/wiki/Mob-Limits-List).

The reason we block mobs spawning in some instances is because we have an entity culling event that happens every 35 seconds that culls mobs that are over limits, but the plugin we use for culling, FarmLimiter, doesn't stop mobs from over-spawning in the first place.

This was leading to problems where many mobs would spawn just to get culled a few moments later. For that reason, we have implemented a plugin we call NetherAnarchyFarms that prevents mobs from spawning in the first place if they're going to be over limits.

## Mob Spawn Blocking List
Below is a list of mobs and their limits. There is an Entity Name, and below the `max` number of mobs that can spawn within a certain `distance` in blocks. For example, ZOMBIFIED_PIGLINs can only spawn if there are less than 3 within a distance of 24 blocks.

```
entities:
  ZOMBIFIED_PIGLIN:
    distance: 24
    max: 7
  ZOMBIE:
    distance: 24
    max: 2
  SKELETON:
    distance: 36
    max: 3
  SPIDER:
    distance: 36
    max: 3
  CAVE_SPIDER:
    distance: 36
    max: 3
  CREEPER:
    distance: 24
    max: 3
  IRON_GOLEM:
    distance: 24
    max: 3
  GHAST:
    distance: 24
    max: 3
  WITHER_SKELETON:
    distance: 24
    max: 7
  HOGLIN:
    distance: 24
    max: 3
  ENDERMAN:
    distance: 24
    max: 3
```