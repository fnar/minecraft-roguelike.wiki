### Specialty

Specialty items are the named variants of equipment, such as Surplus Pantaloons

- Object
  - "type": String - "specialty"
  - "level": Integer - Required, Accepts values inclusive [0-4], representing the Dungeon level.
  - "equipment": String - Optional, one [Equipment](Loot-Item-Equipment) as a String. Chooses one at random if left absent.
  - "quality": String - Optional, one [Quality](Loot-Item-Quality) as a String. Chooses one at random if left absent.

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