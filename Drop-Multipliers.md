Due to our need to limit mobs so heavily on Wild Anarchy, we have implemented a custom solution to make farming more viable on the server. We simply multiply the drops & exp of some farmable mobs to get them closer to normal rates. While this makes it "easier" to get drops from one mob (versus the amount of killing you have to do), we view it as necessary due to how scarce mobs can be / low their spawn rates are. Even though it takes less killing work to get the drops, it takes more time to "source" the mobs, and therefore we view it as justifiable to compensate players with extra drops.

This is accomplished via a plugin we have named WildAnarchyLoot. Below is a list of mobs that have drop/exp multipliers applied to them, pasted directly from the config. Any mob under "drop_settings" has its DROPS multiplied by the number listed after its name. For example, ZOMBIFIED_PIGLIN has a rate of "5", so it drops 5 times the "normal" amount. Essentially, killing one ZPiglin should give you the drops of killing 5.

Any mob under "xp_settings" has its EXP multiplied in the same way that drops are. Usually, the drop and exp rates are the same per-mob.

# General Mob Drop Multiplier Settings
```
drop_settings:
  'ZOMBIFIED_PIGLIN': 5
  'CREEPER': 5
  'IRON_GOLEM': 5
  'GHAST': 5
  'WITHER_SKELETON': 5
  'HOGLIN': 5
  'SKELETON': 3
  'SPIDER': 3
  'CAVE_SPIDER': 3
  'ENDERMAN': 3
  'SLIME': 3
  'GUARDIAN': 3
  'SQUID': 3
xp_settings:
  'ZOMBIFIED_PIGLIN': 5
  'CREEPER': 5
  'IRON_GOLEM': 5
  'GHAST': 5
  'WITHER_SKELETON': 5
  'HOGLIN': 5
  'SKELETON': 3
  'SPIDER': 3
  'CAVE_SPIDER': 3
  'ENDERMAN': 3
  'SLIME': 3
  'GUARDIAN': 3
  'SQUID': 3
```

# Sheep Shearing & Turtle Scute Drops
We also have some special rules for Sheep and Turtles, for when you Shear them or when baby Turtles drop scutes. Under "sheep_drop_settings", you'll see the minimum (min) amount a sheep will drop per-shear, and the maximum (max). This means each time a sheep is sheared, it will drop a number of wool between these two values.

Turtle Scute drops work exactly the same. We do this, again, due to the fact that mobs are heavily limited on our server and farming Sheep and Turtle Scutes is complicated by the need to separate large groups of these mobs.

Here is the config:
```
sheep_drop_settings:
  min: 3
  max: 9
turtle_drop_settings:
  min: 3
  max: 6
```