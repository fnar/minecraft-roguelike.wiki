Rooms are spawned at corridor intersections, but also as secret rooms off of corridor segments.

## Structure

* Object
  * name : String - Room name
  * type : String - "single", "random", or "secret"
    * single : will spawn once
    * random : will be selected using weighted randomness
    * secret : will be added if space is found behind a corridor segment that supports secret rooms
  * level : Integer or Array
    * Integer - 0-4
    * Array - of levels 0-4
  * count : Integer - for "single" or "secret" (default 1)
  * weight : Integer - for "random" (default 1)

## Room List
*  AVIDIA - () - dojo by [AvidiaZEN](https://twitter.com/AvidyaZEN)
*  BEDROOM - (chest: STARTER) - secret room with bed and starter chest
*  BLAZE - (spawner: BLAZE) - room with obsidian encased blaze spawner over lava pit
*  BTEAM - () - [bteam hideout](https://www.youtube.com/watch?v=Duz7WsdthSQ) by [generikb](https://twitter.com/generikb)
*  BRICK - (spawner: [SKELETON, SPIDER, ZOMBIE]) - (chest: [ARMOUR, WEAPONS, TOOLS]) - small room with a spawner and chest
*  CAKE - () - small room with wood walls and cake
*  CORNER - () - tiny room with nothing
*  CREEPER - (spawner: CREEPER) - (chest: ORE)- small room with a creeper spawner and trapped chests laced with TNT
*  CRYPT - (spawner: [SKELETON, ZOMBIE]) - (chest: [ARMOUR, WEAPONS]) Large room with tombs and many skeleton/zombie spawners
*  DARKHALL - () - large room with high ceiling
*  ENCHANT - (chest: ENCHANTING) - Small room with enchanting table
*  ENDER - (spawner: ENDERMAN) - (chest: enderchest, not typical loot) - Obsidian room with enderman spawner
*  FIRE - () - Large room with fireplaces in the corners
*  FIREWORK - () - secret room with firework launchers
*  LAB - (chest: BREWING) - medium size room with brewing stand
*  LIBRARY - () - room with book shelves, desks, and light
*  MESS - (chest: FOOD) - medium size room with food chests and "tables"
*  MUSIC - (chest: MUSIC) - Medium size room with juke box and music chest
*  NETHER - (spawner: [SKELETON, SPIDER, ZOMBIE]) - (chest: [ARMOUR, TOOLS, WEAPONS]) - small room with spawners in corners and a chest
*  NETHERFORT - (spawner: ZOMBIE) - Large room with obsidian pillars and spawners
*  OBSIDIAN - (spawner: [SKELETON, SPIDER, ZOMBIE]) - (chest: [ARMOUR, ORE, WEAPONS]) - large room with several chests and many spawners
*  OSSUARY - () - large room with skulls
*  PIT - (chest: [ARMOUR, TOOLS, WEAPONS]) - Small room with pit that goes down to bedrock and sometimes a chest
*  PRISON - (spawner: [SKELETON, ZOMBIE]) - large room with jail cells occupied by skeletons or zombies
*  PYRAMIDCORNER - () - tiny empty room
*  PYRAMIDSPAWNER - (spawner: [SKELETON, SPIDER, ZOMBIE]) - (chest: [ARMOUR, TOOLS, WEAPONS]) - small room with spawner and chest
*  PYRAMIDTOMB - (spawner: ZOMBIE) - (chest: ORE) - room with quartz tomb in the middle and zombie spawners
*  REWARD - (chest: REWARD) - room with a reward chest in the middle
*  SLIME - () - Sewer drain room with water
*  SMITH - (chest: [EMPTY, SMITH]) - Secret room with anvil, smelters and smith chest
*  SPIDER - (spawner: CAVESPIDER) - (chest: [ARMOUR, TOOLS, WEAPONS]) - small room with spider webs and cave spider spawner and a chest
*  STORAGE - (chest: [BLOCKS, SUPPLIES]) - medium sized room with supply chests