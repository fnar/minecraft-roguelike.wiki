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