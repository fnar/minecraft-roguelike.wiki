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