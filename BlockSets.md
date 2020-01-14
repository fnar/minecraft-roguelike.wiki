A BlockSet is a container for a collection of blocks used in building. Includes: Wall, Floor, Stair, Pillar, Door, LightBlock, and Liquid.

## Structure

All fields are optional

* Object
  * "walls" : BlockFactory
  * "pillar" : BlockFactory
  * "stair" : MetaBlock (Stair block that supports standard minecraft stair BlockStates)
  * "floor" : BlockFactory
  * "door" : MetaBlock Shorthand (Door block that supports standard minecraft door BlockStates)
  * "lightblock" : BlockFactory
  * "liquid" : BlockFactory
