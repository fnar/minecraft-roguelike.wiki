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

### Potions
- Object:
  - Type: String - "potion"
  - Name: String - potion type (e.g. "long_regeneration", "swiftness", "healing", "strong_strength", etc.)
  - Form: String - One of "regular", "splash", or "lingering"

#### Example Potion Loot Items
```json
{"type": "potion", "name": "healing"}
```
```json
{"type": "potion", "name": "strong_strength", "min": 0, "max": 3}
```
```json
{"type": "potion", "name": "long_night_vision", "form": "splash"}
```

### Mixtures

- Object:
  - Type: String - "mixture"
  - Name: String - Mixture name as a String

- Mixture Names
  - VILE: Random effects
  - LAUDANUM: Regen, nausia, fatigue, weakness, slowness
  - TEQUILA: Strength, fatigue
  - MOONSHINE: Damage, blindness, resistance
  - ABSINTHE: Poison, night vision, jump
  - RAGE: Strength, blindness, wither
  - STOUT: Regen, resistance, saturation
  - STAMINA: Saturation, jump, resistance
  - NECTAR: resistance, health
  - COFFEE: Mining, run speed
  - AURA: glowing

#### Example Mixture Loot Items

```json
{"type": "mixture", "name": "stout"}
```
```json
{"type": "mixture", "name": "vile"}
```
```json
{"type": "mixture", "name": "stamina"}
```

### Equipment

These are the common equipment pieces which may or may not be enchanted. Quality and enchantment levels are influenced by the specified level. 

- Object
  - type: String - "armour" or "weapon" or "tool"
  - level: Integer - Required, Accepts values inclusive [0-4]
  - equipment: String - Optional, one Equipment as String (see table)
  - quality: String - Optional, one Quality as a String (see table)

- Equipment values
  - "bow"
  - "sword"
  - "helmet"
  - "chest"
  - "legs"
  - "feet"
  - "pick"
  - "axe"
  - "shovel"

- Quality values
  - "wood"
  - "stone"
  - "iron"
  - "gold"
  - "diamond"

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

### Specialty

Specialty items are the named variants of equipment, such as Surplus Pantaloons

- Object
  - type: String - "specialty"
  - equipment: String - Optional, one of "sword", "bow", "helmet", "chest", "legs", "feet", "pick", "axe", "shovel". Chooses at random if left absent.
  - quality: String - Optional, one of "wood", "stone", "iron", "gold", "diamond". Chooses at random if left absent.
  - level: Integer - 0-4


#### Example Specialty Item Loot
```json
{"type": "specialty", "level": 3}
```
```json
{"type": "specialty", "equipment": "helmet", "level": 0}
```
```json
{"type": "specialty", "equipment": "sword", "quality": "iron", "level": 1}
```

