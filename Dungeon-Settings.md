Add customization files to `_config/roguelike_dungeons/settings/*`. 

Roguelike Dungeons will load files inside of subdirectories recursively. This enables settings files to be be organized by concern, e.g. `loot/`, or `undead/`.

## Structure
- Object
  - "name" : String - required - "[domain:]path" if no domain is specified it is set to "default". See [Name](Name)
  - "inherit" : Array - a list of other settings by name. See [Inherit](Inherit)
  - "overrides" : Array - Overrides the specified settings instead of merging. see [Overrides](Overrides)
  - "criteria" : Object - see [Criteria](Criteria)
  - "exclusive" : Boolean - (default: false) - If selected, the dungeon will only use these settings and is a candidate for random generation. See [Exclusive](Exclusive)
  - "filters" : Array - see [filters](Filters)
  - "lootRules" : Array - see [Loot Rules](Loot-Rules)
  - "lootTables" : Array - see [Loot Tables](Loot-Tables)
  - "layouts" : Array - see [Layout](Layout#layouts)
  - "numRooms" : Array - see [num_rooms](Layout#num-rooms)
  - "scatter" : Array - see [scatter](Layout#scatter)
  - "rooms" : Array - see [rooms](Rooms)
  - "segments" : Array - see [segments](Segments)
  - "spawners" : Array - see [spawners](Spawner-Settings)
  - "themes" : Array - see [themes](Themes)
  - "tower" : Object - see [Tower](Tower-Settings)

## Examples
See examples [here](https://github.com/srwaggon/minecraft-roguelike/tree/master/roguelike-core/src/main/resources/settings). Settings files can have any name, though the file extension `.json` is recommended to make the file easier to edit in tools like IntelliJ, VSCode, Atom, or even the infamous Notepad++.
