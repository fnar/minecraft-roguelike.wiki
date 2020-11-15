Rooms are spawned at corridor intersections, but also as secret rooms off of corridor segments.

## Structure

* Object
  * type: String - Room type
  * frequency : String - "single", "random", or "secret"
    * single : will spawn once
    * random : will be selected using weighted randomness
    * secret : will be added if space is found behind a corridor segment that supports secret rooms
  * level : Integer or Array
    * Integer - 0-4
    * Array - of levels 0-4
  * count : Integer - for "single" or "secret" (default 1)
  * weight : Integer - for "random" (default 1)
  * spawnerId: String - Name of a matching SpawnerSetting
    * See [Spawners](https://github.com/srwaggon/minecraft-roguelike/wiki/Spawner-Settings)
    * Defaults mobs are set by [room type](https://github.com/srwaggon/minecraft-roguelike/wiki/Rooms#room-list) if no spawnerId is provided
  * **treasureType** (optional) : `String` - Name for the types of treasure that should be used when generating chests in this room

### Example RoomSetting
```json
{
  "level": [0, 1, 2, 3, 4],
  "frequency": "single",
  "type": "BRICK",
  "count": 1,
  "spawnerId": "BLAZE",
  "treasureType": "COMMON"
},
```

## Room Types
* **ASHLEA**
  * Not yet implemented. Should fail to generate.
* **AVIDIA**
  * dojo by [AvidiaZEN](https://twitter.com/AvidyaZEN)
* **BEDROOM**
  * secret room with bed and starter chest
  * treasure: `STARTER`
* **BLAZE**
  * room with obsidian encased blaze spawner over lava pit
  * spawner: [`BLAZE`, `LAVASLIME`, `PIGZOMBIE`, `WITHERSKELETON`]
* **BTEAM**
  * [bteam hideout](https://www.youtube.com/watch?v=Duz7WsdthSQ) by [generikb](https://twitter.com/generikb)
* **BRICK**
  * small room with a spawner and chest
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `COMMON`
* **CAKE**
  * small room with wood walls and cake
* **CORNER**
  * tiny room with nothing
* **CREEPER**
  * small room with a creeper spawner and trapped chests laced with TNT
  * spawner: `CREEPER`
  * treasure: `ORE`
* **CRYPT**
  * Large room with tombs and many skeleton/zombie spawner
  * spawner: [`SKELETON`, `ZOMBIE`]
  * treasure: [`ARMOUR`, `WEAPONS`]
* **DARKHALL**
  * large room with high ceiling
* **ENCHANT**
  * Small room with enchanting table
  * treasure: `ENCHANTING`
* **ENDER**
  * Obsidian room with enderman spawner
  * spawner: `ENDERMAN`
  * treasure: enderchest, not typical loot
* **ENIKO**
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `COMMON`
* **ETHO**
  * Not yet implemented. Should fail to generate.
* **FIRE**
  * Large room with fireplaces in the corners
* **FIREWORK**
  * secret room with firework launchers
* **FORTRESS**
  * Large room with obsidian pillars and a central carpet of Netherwart. Has spawners and 1-4 chest.
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `RARE`
* **LAB**
  * medium size room with brewing stand
  * treasure: `BREWING`
* **LIBRARY**
  * room with book shelves, desks, and light
* **MESS**
  * medium size room with food chests and "tables"
  * treasure: `FOOD`
* **MUSIC**
  * Medium size room with juke box and music chest
  * treasure: `MUSIC`
* **NETHER**
  * small room with spawners in corners and a chest
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `COMMON`
* **OBSIDIAN**
  * large room with several chests and many spawners
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `RARE`
* **OSSUARY**
  * large room with skulls
* **PIT**
  * Small room with pit that goes down to bedrock and sometimes a chest
  * treasure: `COMMON`
* **PRISON**
  * large room with jail cells occupied by skeletons or zombies
  * spawner: [`SKELETON`, `ZOMBIE`]
* **PYRAMIDCORNER**
  * tiny empty room
* **PYRAMIDSPAWNER**
  * small room with spawner and chest
  * spawner: [`SKELETON`, `SPIDER`, `ZOMBIE`]
  * treasure: `COMMON`
* **PYRAMIDTOMB**
  * room with quartz tomb in the middle and zombie spawners
  * spawner: `ZOMBIE`
  * treasure: `ORE`
* **REWARD**
  * room with a reward chest in the middle
  * treasure: `REWARD`
* **SLIME**
  * Sewer drain room with water
* **SMITH**
  * Secret room with anvil, smelters and smith chest
  * treasure: [`EMPTY`, `SMITH`]
* **SPIDER**
  * small room with spider webs and cave spider spawner and a chest
  * spawner: `CAVESPIDER`
  * treasure: `COMMON`
* **STORAGE**
  * medium sized room with supply chests
  * treasure: [`BLOCKS`, `SUPPLIES`]
* **TREETHO**
  * Unknown, but appears implemented.
* **WOOD**
  * Unknown, but appears implemented. Maybe a tree farm.

### Example
```json
{
  "name": "rooms:generic",
  "overrides": ["ROOMS"],
  "rooms": [
    {"level": [2], "frequency ": "single", "type": "PRISON", "count": 3},
    {"level": [4], "frequency ": "single", "type": "NETHERFORT", "count": 3},
    {"level": [4], "frequency ": "single", "type": "OBSIDIAN", "count": 1},
    {"level": [4], "frequency ": "single", "type": "DARKHALL", "count": 1},

    {"level": [0, 1, 2, 3, 4], "frequency ": "single", "type": "REWARD", "count": 1},

    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "CORNER", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "DARKHALL", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "FIRE", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "MESS", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "LAB", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "LIBRARY", "weight": 5},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "STORAGE", "weight": 5},

    {"level": [1, 2, 3], "frequency ": "random", "type": "PRISON", "weight": 10},
    {"level": [2, 3, 4], "frequency ": "random", "type": "OBSIDIAN", "weight": 10},
    {"level": [0, 1, 2, 3, 4], "frequency ": "single", "type": "BRICK", "spawnerId": "BLAZE", "count": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "BRICK", "spawnerId": "ENDERMAN", "weight": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "NETHER", "weight": 15},
    {"level": [0, 1, 2, 3, 4], "frequency ": "random", "type": "NETHERFORT", "weight": 5},

    {"level": [0, 1, 2, 3, 4], "frequency ": "secret", "type": "REWARD", "count": 1},

    {"level": [0, 1], "frequency ": "secret", "type": "MUSIC", "count": 1},
    {"level": [1, 2, 3], "frequency ": "secret", "type": "SMITH", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "type": "BTEAM", "count": 1},
    {"level": [0, 2, 4], "frequency ": "secret", "type": "BEDROOM", "count": 3},
    {"level": [0, 1], "frequency ": "secret", "type": "CAKE", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "type": "ENCHANT", "count": 1},
    {"level": [0, 1, 2, 3, 4], "frequency ": "secret", "type": "FIREWORK", "count": 1},
    {"level": [2, 3, 4], "frequency ": "secret", "type": "LIBRARY", "count": 1},
    {"level": [1, 3], "frequency ": "secret", "type": "STORAGE", "count": 1}
  ]
}

```