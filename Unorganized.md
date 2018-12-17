# Unorganized Thoughts

Jotting down random things which can be organized into eras later, or discarded completely.

# Devices

- Ethon Storage Tank: Made with some type of magic glass. Stores a large quantity of a single type of ethon. Can be tuned to change type, losing any ethon inside of it.
- Ethon Condenser: Gathers free ethons from the environment and puts them in storage tanks.
- Ethon Reactor: Uses items to raise the regeneration rate of an ethon type. Each ethon type naturally regenerates as they flow in to fill a "vacuum" as it's consumed. Regen rate increases logarithmically with influence. Slows regen rate of opposite type (fire/water, air/earth, light/dark).
- Ethon Crystallizer: Consumes ethon and catalyst (some gem type) to make an ethon crystal

# Items

- Ethon Crystal: Solid version of ethons, can be used in crafting, as ammo, as energy source.

# Mechanics

- Farming: Noted elsewhere, but w/e. Farm device has 5x5 plots of land. Each occupied plot needs 1 water per hour in order to trigger growth ticks, which is manual until irrigation (sprinkler+pipes) is applied. Farm can be manually or automatically (via spreader) fertilized, different fertilizers can improve growth at different rates. Farm can be manually or automatically harvested (via harvester).

```
+------------------+------------------+------------------+------------------+------------------+
|      wheat       |  [select plant]  |                  |                  |                  |
| [water]      67% |                  |                  |                  |                  |
| [fertilize]  53% |                  |                  |                  |                  |
| [harvest]   100% |                  |                  |                  |                  |
+------------------+------------------+------------------+------------------+------------------+
|      wheat       |                  |                  |                  |                  |
| water        67% |                  |                  |                  |                  |
| fertilize    53% |                  |                  |                  |                  |
| harvest     100% |                  |                  |                  |                  |
+------------------+------------------+------------------+------------------+------------------+
|      wheat       |                  |                  |                  |                  |
| water        67% |                  |                  |                  |                  |
| fertilize    53% |                  |                  |                  |                  |
| harvest     100% |                  |                  |                  |                  |
+------------------+------------------+------------------+------------------+------------------+
|      wheat       |                  |                  |                  |                  |
| water        67% |                  |                  |                  |                  |
| fertilize    53% |                  |                  |                  |                  |
| harvest     100% |                  |                  |                  |                  |
+------------------+------------------+------------------+------------------+------------------+
|      wheat       |                  |                  |                  |                  |
| water        67% |                  |                  |                  |                  |
| fertilize    53% |                  |                  |                  |                  |
| harvest     100% |                  |                  |                  |                  |
+------------------+------------------+------------------+------------------+------------------+
| sprinkler   [on] | harvester   [on] | spreader [off]  [pick fertilizer]                      |
+----------------------------------------------------------------------------------------------+
```