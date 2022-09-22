### Mob/Entity Type Limits
Below is a list of the Limits on each individual type of Mob/Entity in the game. This list is subject to change but is up to date as of late August 2022. This is a direct copy/paste from the Farm Limiter config to make this list easier for me to maintain. I have multiple different rules set to control different types of entities, and some mobs share limits and are therefore included together. Here's a description of each of the config keys / values to help you read the config:
- entities: the entities that should be included in the check. "all" means all living entities. 
- exclude: entities that should be excluded from this check; only used with checks that use "all"; all mobs EXCEPT these will be limited this way
- worlds: the worlds this check should be run in, always "all"
- distance: This is the **Distance** value described [here](https://github.com/crimenoodle/WildAnarchy/wiki/How-Mob-Limits-Work#how-the-distance--grouping-system-works).
- max-amount: This is the **Cap** value described [here](https://github.com/crimenoodle/WildAnarchy/wiki/How-Mob-Limits-Work#how-the-distance--grouping-system-works).
- soft-max-amount: This is a custom setting we've added to the plugin. It is always greater than the `max-amount`. If mobs are over the `soft-max-amount` limit, their AI will be temporarily removed until they are under this limit again. You can also right-click the mob to restore its AI temporarily, although if it remains over limit then it will have its AI removed again. This gives u a chance to move mobs before they are despawned.

List of mob rules:
```
- entities: villager
  worlds: all
  distance: 24
  max-amount: 12
  soft-max-amount: 6
- entities: zombified piglin, ghast, iron golem, bee, turtle, magma cube, husk, piglin, hoglin, enderman, snowman
  worlds: all
  distance: 24
  max-amount: 6
- entities: wither skeleton, zombified piglin
  worlds: all
  distance: 24
  max-amount: 8
- entities: skeleton, spider, cave spider, rabbit, strider
  worlds: all
  distance: 36
  max-amount: 2
- entities: zombie, creeper, drowned
  worlds: all
  distance: 24
  max-amount: 4
- entities: dropped item
  worlds: all
  distance: 32
  max-amount: 72
- entities: snowball, thrown exp bottle, experience orb
  worlds: all
  distance: 32
  max-amount: 12
- entities: minecart, minecart chest, minecart command, minecart furnace, minecart mob spawner, minecart tnt, minecart hopper, ender crystal
  worlds: all
  distance: 1
  max-amount: 16
```