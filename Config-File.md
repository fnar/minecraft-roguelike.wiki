The roguelike.cfg file is auto-generated the first time a chunk is loaded. it contains the following fields.

* dimensionBL=
  * Black list of dimensions to exclude (None if left blank)
* dimensionWL=0
  * White list of dimensions in which dungeons will spawn (All if left blank)
* doNaturalSpawn=true
  * If set to false dungeons will not naturally spawn, however may still be spawned in using a command.
* doNoveltySpawn=true
  * unused at this time.
* encase=false
  * add a solid shell to the dungeon, preventing holes from surrounding caves, ravines, etc.
* furniture=true
  * add objects such as beds and crafting tables
* generous=true
  * Whether helpful features like brewing stands, ender chests, enchanting stations, anvils should generate.
* levelMaxRooms=30
  * The maximum number of rooms that will spawn in a dungeon
* levelRange=80
  * The distance from the stairs dungeon levels will spread
* levelScatter=10
  * how far apart the rooms should be
* looting=0.085
  * A scale of the probability of mob drops. if set to 0 will require looting enchant to get drops.
* lowerLimit=60
  * Adjust the lower limit on dungeon surface spawning (the tower)
* preciousBlocks=true
  * If set to false, precious blocks like diamond/gold/lapis blocks will be omitted from dungeon generation. (unless included by a theme)
* random=false
  * make dungeon generation absurdly random.
* rogueSpawners=true
  * enable modded control over spawners. Otherwise vanilla spawners (with vanilla custom metadata) are used.
* spawnChance=1.0
  * This is a percentage between 0.0 - 1.0 (effectively 0-100%) of whether a dungeon will or will not generate once a chunk has been elected as a "dungeon chunk."
* spawnFrequency=10
  * This value effectively determines how spread apart the dungeons are. A lower value here produces a higher occurrence of dungeons, whereas a higher value produces dungeons less frequently. A roughly inverse logarithmic scale value. see table below
* upperLimit=100
  * Adjust the upper limit on dungeon surface spawning (the tower)


## Spawn Frequency Table

Based on a python simulation of how many dungeons would spawn in a 300 chunk square area (4800 blocks) given different values for frequency.

This is also assuming that every biome can support the dungeons, which is not the case. So this number is higher than it would be in the actual game.

You can loosely calculate how many dungeons you'll encounter as # of Dungeons = # of chunks / (3*spawnFrequency)^2. For example, across 10000 chunks (rectangle bound by 1600 blocks in each direction from a given point), you'll encounter 1111 dungeons with a spawn Frequency of 1, 278 with a spawn frequency of 2, , 123 with a spawn frequency of 3, 44 with a spawnFrequency of 5, 11 with a spawn frequency of 10, and 2.7 with a spawn frequency of 20.

| Spawn Frequency Value | Dungeons generated per 10000 chunks |
|:-|:-|
| 1 | 1111 |
| 2 | 278 |
| 3 | 123 |
| 4 | 69 (nice) |
| 5 | 44|
| 10 | 11 |
| 20 | 2.7 |