Add customization files to `_config/roguelike_dungeons/settings/*`. 

Roguelike Dungeons will load files inside of subdirectories recursively. This enables settings files to be be organized by concern, e.g. `loot/`, or `undead/`.

## Structure
* "name" : String - required - "[domain:]path" if no domain is specified it is set to "default"
* "inherit" : Array - a list of other settings by name.
* "criteria" : Object - see [Criteria)
* "exclusive" : Boolean - (default: false) - If selected, the dungeon will only use these settings and is a candidate for random generation.
* "overrides" : Array - Overrides the specified settings instead of merging. see [Overrides](Overrides)
* "tower" : Object - see [Tower](Tower-Settings)
* "loot_rules" : Array - see [Loot Rules](Loot-Rules)
* "loot_tables" : Array - see [Loot Tables](Loot-Tables)
* "layouts" : Array - see [Layout](Layout#layouts)
* "num_rooms" : Array - see [num_rooms](Layout#num-rooms)
* "scatter" : Array - see [scatter](Layout#scatter)
* "rooms" : Array - see [rooms](Rooms)
* "themes" : Array - see [themes](Themes)
* "segments" : Array - see [segments](Segments)
* "spawners" : Array - see [spawners](Spawner-Settings)
* "filters" : Array - see [filters](Filters)

## Examples
See examples [here](https://github.com/srwaggon/minecraft-roguelike/tree/master/roguelike-core/src/main/resources/settings). Settings files can have any name, though the file extension `.json` is recommended to make the file easier to edit in tools like IntelliJ, VSCode, Atom, or even the infamous Notepad++.
