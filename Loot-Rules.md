Loot rules specify a type of treasure chest and loot to put in it. The loot is reliably distributed throughout chests of the specified type throughout the entire dungeon.

## Loot Rule Structure

* Object
  * "type" : String - Treasure Type (see [Chest Types](Chest-Types) for options)
  * "loot" : Array - [Loot Item](Loot-Items)
  * "quantity" : Integer (Number of items to add)
  * "each" : Boolean - If true, then this rule will add 'quantity' loot to each chest of this type. otherwise the specified 'quantity' will be distributed among all the chests of the type specified
  * "level" : 
    * Integer - 0-4 the dungeon level that this rule targets
    * Array - of levels

### Example Loot Rule
```json
{
  "name": "loot_rules:generic",
  "loot_rules": [
    {
      "level": 2, "type": "TOOLS", "each": true, "quantity": 1,
      "loot": [
        {"data": {"type": "tool", "level": 2}, "weight": 1}
      ]
    }
  ]
}
```

## Loot table

* Object
  * table : String - Resource Location
  * type : String - Treasure Type (if missing, targets all types)
  * level : Array or Integer
    * Integer - 0-4
    * Array - of levels
