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

```json
{"name": "minecraft:enchanted_book", "nbt": "{\"StoredEnchantments\": [{\"lvl\": 1, \"id\": 0}]}"}
{"name": "minecraft:enchanted_book", "nbt": "{\"StoredEnchantments\": [{\"lvl\": 1, \"id\": 16}]}"}
{"name": "minecraft:enchanted_book", "nbt": "{\"StoredEnchantments\": [{\"lvl\": 1, \"id\": \"sharpness\"}]}"}
{"name": "minecraft:enchanted_book", "nbt": "{\"StoredEnchantments\": [{\"lvl\": 1, \"id\": \"minecraft:sharpness\"}]}"}
```
(for enchantment ID's refer to an [enchantment id list](https://www.minecraftforum.net/forums/minecraft-java-edition/creative-mode/365638-enchantment-id-list) -- thanks again [@kameib](https://github.com/kameib) !)

```json
{"name": "minecraft:Paper", "nbt": "{display:{Name:\"Trading Card\",Lore:[\"Air\",\"Element\",\"Common\",\"#10\"]}}"}
```
  
## Builtin Randomizers

These extend the regular loot items, providing some ease and sane defaults for accessing items.

Types:
- [Enchanted Books](Enchanted-Book-Loot-Items)
- [Equipment](Equipment-Loot-Items)
- [Mixture](Mixture-Loot-Items)
- [Novelty](Novelty-Loot-Items)
- [Potions](Potion-Loot-Items)
- [Specialty](Specialty-Loot-Items)
