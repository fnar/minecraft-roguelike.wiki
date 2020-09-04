Add customization files to `_config/roguelike_dungeons/settings/*`. Roguelike Dungeons will load files inside of subdirectories recursively. This enables settings files to be be organized by concern, e.g. `loot/`, or `undead/`.

See examples [here](https://github.com/srwaggon/fnarpack_server/tree/master/config/roguelike_dungeons/settings). Settings files can have any name, though the file extension `.json` is recommended to make the file easier to edit in tools like IntelliJ, VSCode, Atom, or even the infamous Notepad++.

## Structure
* "name" : String - required - "[domain:]path" if no domain is specified it is set to "default"
* "inherit" : Array - a list of other settings by name.
* "criteria" : Object - see [Criteria](https://github.com/srwaggon/minecraft-roguelike/wiki/Criteria)
* "exclusive" : Boolean - (default: false) - If selected, the dungeon will only use these settings and is a candidate for random generation.
* "overrides" : Array - Overrides the specified settings instead of merging. see [Overrides](https://github.com/srwaggon/minecraft-roguelike/wiki/Overrides)
* "tower" : Object - see [Tower](https://github.com/srwaggon/minecraft-roguelike/wiki/Tower-Settings)
* "loot_rules" : Array - see [Loot](https://github.com/srwaggon/minecraft-roguelike/wiki/Loot-Rules)
* "loot_tables" : Array - see [Loot#tables](https://github.com/srwaggon/minecraft-roguelike/wiki/Loot-Rules#loot-table)
* "layouts" : Array - see [layout#layouts](https://github.com/srwaggon/minecraft-roguelike/wiki/Layout#layouts)
* "num_rooms" : Array - see [layout#num_rooms](https://github.com/srwaggon/minecraft-roguelike/wiki/Layout#num-rooms)
* "scatter" : Array - see [layout#scatter](https://github.com/srwaggon/minecraft-roguelike/wiki/Layout#scatter)
* "rooms" : Array - see [rooms](https://github.com/srwaggon/minecraft-roguelike/wiki/Rooms)
* "themes" : Array - see [themes](https://github.com/srwaggon/minecraft-roguelike/wiki/Themes)
* "segments" : Array - see [segments](https://github.com/srwaggon/minecraft-roguelike/wiki/Segments)
* "spawners" : Array - see [spawners](https://github.com/srwaggon/minecraft-roguelike/wiki/Spawner-Settings)
* "filters" : Array - see [filters](https://github.com/srwaggon/minecraft-roguelike/wiki/Filters)