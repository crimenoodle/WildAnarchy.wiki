We have multiple Speed Limits implemented to allow players to go faster/slower depending on where they are and what they are doing.

## Speed Limits List
There are limits for ground on foot, gliding with elytra, different types of vehicles such as horses and donkeys, specific speed limits for different kinds of boats, when riptiding, and finally a special limit for the Nether Roof. The limits are in BPS (blocks per second). The comments (Text with `#` in front of it) indicate what the "true" vanilla top speed would be.
```yml
gliding: 45
riptiding: 40
walking: 12
nether-roof: 12
vehicles:
  donkey: 16 # true max speed 14.5 bps
  horse: 16 # true max speed 14.5 bps
  llama: 16 # true max speed 14.5 bps
  minecart: 16 # true max speed 8-11.3 bps
  mule: 16 # true max speed 14.5 bps
  pig: 8 # true max speed 5.2 bps
  skeleton_horse: 12 # true max speed 2.9 bps
  strider: 8 # true max speed 4.14 bps
  boats:
    water: 10 # true max speed 8 bps
    land: 10 # true max speed 3 bps due to friction, 8bps when falling in air
    ice: 40 # true max speed 40 bps
    blue-ice: 75 # true max speed 72.125 bps
```