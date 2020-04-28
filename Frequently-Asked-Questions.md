## Is this an addon or a replacement for [Roguelike Dungeons](https://github.com/Greymerk/minecraft-roguelike)?
This is a fork, meaning that it is a replacement. It is intended to be an upgrade with additional features and bug fixes since the original version has stopped being maintained by the original author.

## How can I migrate from Greymerk's Roguelike Dungeons?
I'm writing a [migration guide](https://github.com/srwaggon/minecraft-roguelike/wiki/Migration-Guide)!

## Coming to 1.14 / 1.15?
I'd love to. It's a lot of work. I'll see what I can do. 😀

## How do I add modded loot?
This fork of Roguelike Dungeons should automatically pull from modded loot injections, assuming they inject into default [minecraft loot tables](https://minecraft.gamepedia.com/Loot_table#List_of_loot_tables). This mod prefers the loot table `minecraft:chests/simple_dungeon` over Greymerk's [original loot](https://github.com/Greymerk/minecraft-roguelike/blob/master/src/main/java/greymerk/roguelike/dungeon/settings/base/SettingsLootRules.java). However, this is entirely configurable, by changing the [loot settings](https://github.com/srwaggon/minecraft-roguelike/wiki/Loot-Rules).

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
The original mod has some quirky bugs that I'm still discovering.

One reason dungeons generate empty is because there could be an issue in your configurations.

Another reason which causes empty dungeons is due to "partial" dungeons being asked to generate. You can see a list of your dungeon settings via the command `/roguelike settings list`. Only settings which are listed as "[exclusive](https://github.com/srwaggon/minecraft-roguelike/wiki/Dungeon-Settings)" __should__ generate, but I continue to find surprises in the original piece of art.

Another issue which causes empty dungeons is if they are generated in an inappropriate biome, e.g. a dungeon generated in an ocean or a river biome but no ocean- or river-biome dungeons are defined. In this case, I believe that the "base" dungeon is used, and it is empty. Sad times. I'll work on that when I can. An easy work around is to configure your own dungeons and make sure that there is at least one configuration that will generate in any biome.

## Are there examples of configured dungeons?
Examples for how to customise dungeon configurations are here: https://github.com/srwaggon/minecraft-roguelike/tree/master/run/config/roguelike_dungeons/settings
