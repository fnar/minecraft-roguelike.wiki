## How do I add modded loot?
This fork of Roguelike Dungeons should automatically pull from modded loot injections, assuming they inject into default [minecraft loot tables](https://minecraft.gamepedia.com/Loot_table#List_of_loot_tables). This mod prefers the loot table `minecraft:chests/simple_dungeon` over Greymerk's original loot. However, this is entirely configurable, by changing the [loot settings](https://github.com/srwaggon/minecraft-roguelike/wiki/Loot-Rules).

## How do I get better loot?
The **quickest** way is to use Greymerk's original loot. This option is great for a vanilla experience.
The **best** way is to configure loot settings. Directions for how to customise loot configurations can be found in the wiki.

## How do I get Greymerk's original loot?
Create a configuration that overrides the `builtin:loot` setting and inherit from `greymerk:loot`. Here is the body of a file that would do that:
```
{ "name": "builtin:loot", "inherit": ["greymerk:loot"] }
```
This works because most dungeons pull from `builtin:loot` by default. By overriding it, they receive Greymerk's loot instead.

## Why are my dungeons empty?
