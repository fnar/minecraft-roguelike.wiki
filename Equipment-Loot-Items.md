### Equipment

These are the common equipment pieces which may or may not be enchanted. Quality and enchantment levels are influenced by the specified level. 

- Object
  - "type": String - "armour" or "weapon" or "tool"
  - "level": Integer - Required, Accepts values inclusive [0-4], representing the Dungeon level.
  - "equipment": String - Optional, one [Equipment](Loot-Item-Equipment) as a String. Chooses one at random if left absent.
  - "quality": String - Optional, one [Quality](Loot-Item-Quality) as a String. Chooses one at random if left absent.
  - "ench": Determines whether this piece of equipment *might* be enchanted at the given level
    - Boolean - Optional, default true
    - enchanted at Minecraft Levels [[0,5], [1,10], [5,19], [15,29], [30,40]] respectively for provided levels [0,1,2,3,4] (usually mirrors dungeon depth level)

#### Example Equipment Loot Items
```json
{"type": "armour", "level": 0}
```
```json
{"type": "weapon", "level": 0, "ench": true}
```
```json
{"type": "tool", "level": 0, "quality": "wood"}
```
