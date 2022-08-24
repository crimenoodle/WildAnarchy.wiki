## Overview
Limits on all mobs work in a similar way, but the limits for some mobs/entities are lower than others. The plugin that is used to manage mob limits is called [Farm Limiter](https://www.spigotmc.org/resources/farm-limiter.1419/). Instead of limiting mobs per-chunk, Farm Limiter uses a _distance & grouping_ based system. This can be a bit difficult for new players to understand, so we'll break it down below in as easy a way to understand as possible.

---

### Why limit mobs?
Minecraft servers cannot generally handle large amounts of mobs at one time. This is because it is mostly single-threaded, meaning the game can only take advantage of 1 CPU core to run most of its functions. While there have been many optimizations made for servers by different projects such as Paper, Tuinity, and Airplane, all major servers must limit mobs to keep running. Without our mob limits, the server would become entirely unplayable in a matter of days. We do our best to limit mobs / entities as little as possible, but some mobs (such as Villagers and Withers) are particularly resource intensive and must be limited more heavily.

---

### How the Distance & Grouping System works
With Farm Limiter, mobs are put into "groups" based on their closeness to one another. If a "group" exceeds its limit, excess mobs will be culled (removed). Each mob type has two main values that limit how many can exist in an area. This is the **Distance** and the **Cap**. 

- The **Distance** value controls how close mobs must be together to be considered one "group"
- The **Cap** value controls how many mobs can exist in one "group" before they are culled

Distance can be the trickier part to understand, as mobs can be "chained" together into a group by their closeness, so I'll give you an example using Withers to make it a bit easier. Keep in mind that Distance is taken into account in all directions/dimensions, x,y,z. 

Imagine we had a **Distance** value of **10** and a **Cap** value of **2** on Withers (these are not the true Distance or Cap values for Withers on NA, just example values -- the real values for limits can be found [here](https://github.com/sleepylessons/NetherAnarchy/wiki/Mob-Limits-List)). The effect of this would be that only 2 Withers can exist in an area of 10 x 10 blocks, provided they were standing on the same block. But weird stuff starts happening if we start to space them out and try to spawn more of them.

If I spawn a Wither (Let's call it `Wither A`) at 0,0,0 in the OW, and another Wither (`Wither B`) at 10,0,0, neither will get culled, because they are under the **Cap** of 2

But if I spawn another Wither (`Wither C`) at 20,0,0, one of my Withers ends up getting culled. Why is this? 

Well, this is due to how the "chaining" works. Because `Wither A` is within 10 blocks of `Wither B`, they are considered as one "group". But `Wither B` is also within 10 blocks of `Wither C`, so it is ALSO grouped in with `Wither C`. In this way, `Wither C` becomes "chained" into a group with `Wither A`, via `Wither B`; all three are considered one "group".

If I were to have spawned `Wither C` at 21,0,0 which is 11 blocks away from `Wither B`, it would be considered its own group, and therefore would not get culled. In this way, you can hopefully begin to see how there must be a specific Distance between the "edges" of groups of mobs. I will include a graphic below that also helps to illustrate this:

![Farm Limiter Graphic](https://proxy.spigotmc.org/65ccf4f6fb9cd40d3a1a2ade342bfa6fbbe03a89?url=https%3A%2F%2Ffiloghost.me%2Fdata%2Ffarm-limiter%2Fgroups-visualized.jpg)

You can find a full list of the limits on individual mobs types [here](https://github.com/sleepylessons/NetherAnarchy/wiki/Mob-Limits-List).