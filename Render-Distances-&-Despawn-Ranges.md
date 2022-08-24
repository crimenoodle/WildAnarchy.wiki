On NetherAnarchy, like many other Paper/Pufferfish servers, we have TWO (2) render distances. There is a `view-distance` and a `no-tick-view-distance`. Below is a description of both.

`view-distance` controls how many chunks around you will TICK; this means mobs and other entities within this distance will tick/perform actions/are available for interaction.

`simulation-distance` controls how many chunks around you that you can SEE; If `no-tick-view-distance` is set to 4, but `view-distance` is set to 3, then you can SEE 4 chunks around you, but only 3 of them are TICKING.

## View Distances

```
view-distance: 3
simulation-distance: 5
```

## Despawn Ranges
paper.yml also allows us to control the despawn ranges for mobs. There is [more detailed information on what these values mean here](https://paper.readthedocs.io/en/latest/server/configuration.html#despawn-ranges), but in short, the "soft" range is the range (in blocks) in which non-permanent mobs will randomly be picked to despawn, and at the "hard" range, all non-permanent mobs will be forcibly despawned.

```
despawn-ranges:
      ambient:
        hard: 128
        soft: 25
      axolotls:
        hard: 128
        soft: 32
      creature:
        hard: 128
        soft: 32
      misc:
        hard: 128
        soft: 32
      monster:
        hard: 128
        soft: 32
      underground_water_creature:
        hard: 128
        soft: 32
      water_ambient:
        hard: 64
        soft: 32
      water_creature:
        hard: 128
        soft: 32
```

## Nether Roof View Distance:

We dynamically change the view distance on the Nether Roof when you are traveling, to reduce the amount of chunks you generate while doing so. This means you won't be able to see as far while you are moving, but if you stop moving, your view distance is restored to the defaults.

When traveling on the Nether Roof, your view and simulation distances are set to `2`.