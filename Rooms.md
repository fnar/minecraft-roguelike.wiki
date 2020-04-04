Rooms are spawned at corridor intersections, but also as secret rooms off of corridor segments.

## Structure

* Object
  * name : String - Room name
  * frequency : String - "single", "random", or "secret"
    * single : will spawn once
    * random : will be selected using weighted randomness
    * secret : will be added if space is found behind a corridor segment that supports secret rooms
  * level : Integer or Array
    * Integer - 0-4
    * Array - of levels 0-4
  * count : Integer - for "single" or "secret" (default 1)
  * weight : Integer - for "random" (default 1)
  * spawners: String or Array of Strings representing SpawnerTypes
    * See [SpawnerType](https://github.com/srwaggon/minecraft-roguelike/wiki/Spawner-Settings) for options
    * Defaults are set by [room type](https://github.com/srwaggon/minecraft-roguelike/wiki/Rooms#room-list)
  * spawnerId: String - Name of a matching SpawnerSetting
    * See [Spawners](https://github.com/srwaggon/minecraft-roguelike/wiki/Spawner-Settings)

### Example
```json
{
  "name": "rooms:generic",
  "overrides": ["ROOMS"],
  "rooms": [
    {"level": [2], "frequency ": "single", "name": "PRISON", "count": 3},
    {"level": [4], "frequency ": "single", "name": "NETHERFORT", "count": 3},
    {"level": [4], "frequency ": "single", "name": "OBSIDIAN", "count": 1},
    {"level": [4], "frequency ": "single", "name": "DARKHALL", "count": 1},

    {"level": [0, 1, 2, 3, 4], "frequency ": "single", "name": "REWARD", "count": 1},

    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "CORNER", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "DARKHALL", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "FIRE", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "MESS", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "LAB", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "LIBRARY", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "STORAGE", "weight": 5},

    {"level": [1, 2, 3], "frequency ": "random", "name": "PRISON", "weight": 10},
    {"level": [2, 3, 4], "frequency ": "random", "name": "OBSIDIAN", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "single", "name": "BRICK", "spawners": "SLIME", "count": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "single", "name": "BRICK", "spawners": "BLAZE", "count": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "BRICK", "spawners": "ENDERMAN", "weight": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "NETHER", "weight": 15},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "name": "NETHERFORT", "weight": 5},

    {"level": [0, 1, 2, 3, 4], "frequency ": "secret", "name": "REWARD", "count": 1},

    {"level": [0, 1], "frequency ": "secret", "name": "MUSIC", "count": 1},
    {"level": [1, 2, 3], "frequency ": "secret", "name": "SMITH", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "name": "BTEAM", "count": 1},
    {"level": [0, 2, 4], "frequency ": "secret", "name": "BEDROOM", "count": 3},
    {"level": [0, 1], "frequency ": "secret", "name": "CAKE", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "name": "ENCHANT", "count": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "secret", "name": "FIREWORK", "count": 1},
    {"level": [2, 3, 4], "frequency ": "secret", "name": "LIBRARY", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "name": "STORAGE", "count": 1}
  ]
}
```

## Room List
* **ASHLEA**
  * Not yet implemented. Should fail to generate.
* **AVIDIA**
  * dojo by [AvidiaZEN](https://twitter.com/AvidyaZEN)
* **BEDROOM**
  * secret room with bed and starter chest
  * chest: STARTER
* **BLAZE**
  * room with obsidian encased blaze spawner over lava pit
  * spawner: [BLAZE, LAVASLIME, PIGZOMBIE, WITHERSKELETON]
* **BTEAM**
  * [bteam hideout](https://www.youtube.com/watch?v=Duz7WsdthSQ) by [generikb](https://twitter.com/generikb)
* **BRICK**
  * small room with a spawner and chest
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, WEAPONS, TOOLS]
* **CAKE**
  * small room with wood walls and cake
* **CORNER**
  * tiny room with nothing
* **CREEPER**
  * small room with a creeper spawner and trapped chests laced with TNT
  * spawner: CREEPER
  * chest: ORE
* **CRYPT**
  * Large room with tombs and many skeleton/zombie spawner
  * spawner: [SKELETON, ZOMBIE]
  * chest: [ARMOUR, WEAPONS]
* **DARKHALL**
  * large room with high ceiling
* **ENCHANT**
  * Small room with enchanting table
  * chest: ENCHANTING
* **ENDER**
  * Obsidian room with enderman spawner
  * spawner: ENDERMAN
  * chest: enderchest, not typical loot
* **ENIKO**
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, TOOLS, WEAPONS]
* **ETHO**
  * Not yet implemented. Should fail to generate.
* **FIRE**
  * Large room with fireplaces in the corners
* **FIREWORK**
  * secret room with firework launchers
* **FORTRESS**
  * Large room with obsidian pillars and a central carpet of Netherwart. Has spawners and 1-4 chest.
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, ENCHANTING, POTIONS, ORE, TOOLS, WEAPONS]
* **LAB**
  * medium size room with brewing stand
  * chest: BREWING
* **LIBRARY**
  * room with book shelves, desks, and light
* **MESS**
  * medium size room with food chests and "tables"
  * chest: FOOD
* **MUSIC**
  * Medium size room with juke box and music chest
  * chest: MUSIC
* **NETHER**
  * small room with spawners in corners and a chest
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, TOOLS, WEAPONS]
* **OBSIDIAN**
  * large room with several chests and many spawners
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, ENCHANTING, POTIONS, ORE, TOOLS, WEAPONS]
* **OSSUARY**
  * large room with skulls
* **PIT**
  * Small room with pit that goes down to bedrock and sometimes a chest
  * chest: [ARMOUR, TOOLS, WEAPONS]
* **PRISON**
  * large room with jail cells occupied by skeletons or zombies
  * spawner: [SKELETON, ZOMBIE]
* **PYRAMIDCORNER**
  * tiny empty room
* **PYRAMIDSPAWNER**
  * small room with spawner and chest
  * spawner: [SKELETON, SPIDER, ZOMBIE]
  * chest: [ARMOUR, TOOLS, WEAPONS]
* **PYRAMIDTOMB**
  * room with quartz tomb in the middle and zombie spawners
  * spawner: ZOMBIE
  * chest: ORE
* **REWARD**
  * room with a reward chest in the middle
  * chest: REWARD
* **SLIME**
  * Sewer drain room with water
* **SMITH**
  * Secret room with anvil, smelters and smith chest
  * chest: [EMPTY, SMITH]
* **SPIDER**
  * small room with spider webs and cave spider spawner and a chest
  * spawner: CAVESPIDER
  * chest: [ARMOUR, TOOLS, WEAPONS]
* **STORAGE**
  * medium sized room with supply chests
  * chest: [BLOCKS, SUPPLIES]
* **TREETHO**
  * Unknown, but appears implemented.
* **WOOD**
  * Unknown, but appears implemented. Maybe a tree farm.