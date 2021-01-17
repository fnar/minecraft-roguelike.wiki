Loot rules specify a type of treasure chest and loot to put in it. The loot is reliably distributed throughout chests of the specified type throughout the entire dungeon.

## Loot Rule Structure

* [Object](https://www.w3schools.com/js/js_json_objects.asp)
  * "type" : [String](https://www.w3schools.com/js/js_json_datatypes.asp) - Treasure Type (see [Chest Types](Chest-Types) for options)
  * "loot" : [Array](https://www.w3schools.com/js/js_json_arrays.asp) - [Weighted Entry](Weighted-Entry)<[Loot Item](Loot-Items)>
  * "quantity" : [Integer](https://www.w3schools.com/js/js_json_datatypes.asp) (Number of items to add)
  * "each" : [Boolean](https://www.w3schools.com/js/js_json_datatypes.asp) - If true, then this rule will add 'quantity' loot to each chest of this type. otherwise the specified 'quantity' will be distributed among all the chests of the type specified
  * "level" : 
    * [Integer](https://www.w3schools.com/js/js_json_datatypes.asp) - 0-4 the dungeon level that this rule targets
    * [Array](https://www.w3schools.com/js/js_json_arrays.asp) - of levels

### Example Loot Rule
```json
{
  "name": "loot_rules:generic",
  "loot_rules": [
    {
      "level": 2, "type": "TOOLS", "each": true, "quantity": 1,
      "loot": [
        {"weight": 5, "data": {"name": "minecraft:dirt", "meta": 0, "min": 16, "max": 32}},
        {"weight": 1, "data": {"type": "enchanted_book", "ench": 10}},
        {"weight": 1, "data": {"type": "tool", "level": 2}}
      ]
    }
  ]
}
```