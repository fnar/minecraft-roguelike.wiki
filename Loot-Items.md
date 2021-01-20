Loot is the value of the ''data'' field in a [Weighted](Weighted-Entry) Loot object. These values may be basic items, or various kinds of specialized loot providers. 

## Basic Loot item

- Object: 
  - "name": String - Item/Block name
  - "meta": int - Item damage/metadata
  - "min": int - min stack size
  - "max": int - max stack size
  - "ench" : int - level of random enchants (same mechanism as enchanting table)
  - "nbt": Object or String
    - String - [NBT String](https://minecraft.gamepedia.com/Tutorials/Command_NBT_tags)
    - Object - [NBT](NBT)

### Example Basic Loot Item
```json
{"name": "minecraft:wheat"}
```
```json
{"name": "minecraft:stone", "meta": 0, "min": 4, "max": 16}
```
  
## Builtin Randomizers

These extend the regular loot items, providing some ease and sane defaults for accessing items.

Types:
- potion
- mixture
- weapon
- specialty
- novelty
- tool
- armour
- enchanted_book

