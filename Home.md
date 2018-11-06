# BeastMaster Overview
## High-Level Overview of Features

BeastMaster is a plugin that can change:

 1. what mobs spawn where; their appearance, modifiers, equipment and drops, and
 1. what items drop from mining blocks.

BeastMaster also supports a simple quest objective, which is fulfilled by the player going to specified coordinates within a time limit.

## BeastMaster Concepts

BeastMaster's behaviour is defined in terms of the following concepts:

 * Zones - these are 3-D volumes within a Minecraft world.
 * Mobs - these are custom creatures, created by adding configuration to a vanilla Minecraft mob.
 * Items - these are items that can be dropped by a mob, or a block, and picked up by a player.
 * Loot Tables - assign random probabilities to the spawning of Mobs or Items.
 * Objectives - these are simple quests that the player must fulfil by travelling to a location.


## BeastMaster Command Interface

BeastMaster has a kind of Object-Oriented command interface. Each concept that BeastMaster can configure is identified by distinct _noun_ that forms part of the name of the command that configures it.

| Concept    | Noun  | Command       |
| :---       | :---  | :---          |
| Zone       | zone  | `/beast-zone` | 
| Mob        | mob   | `/beast-mob`  |
| Item       | item  | `/beast-item` |
| Loot Table | loot  | `/beast-loot` |
| Objective  | obj   | `/beast-obj`  |

Instances of the nouns are the objects to be manipulated. Each of the BeastMaster commands supports a set of _verbs_ that can be applied to that specific noun. In order to identify the specific instance of an object that will be affected, the command will also take an identifier or _ID_ of that object. The general form of BeastMaster commands is, therefore:

```
/beast-<noun> <verb> <noun-id> [ <value1> .. <valueN> ]
```

For example:
 * `/beast-loot add my-loot-table` - Add a new Loot Table with the ID "my-loot-table".
 * `/beast-loot add-drop my-loot-table item magic-wand 10` - Add a 10% chance drop to "my-loot-table" which is an item with the ID "magic-wand" (that has presumably been previously defined with `/beast-item`).
 * `/beast-mob list` - List all of the types of Mob.

The BeastMaster command interface strives to be as uniform as possible, to make it easy to learn. To that end, verbs tend to do similar things, regardless of which command implements them:

 * `/beast-<noun> add ...` will add a new _\<noun\>_ to the collection of them managed by BeastMaster.
 * `/beast-<noun> remove ...` will remove a _\<noun\>_ from that collection.
 * `/beast-<noun> list` lists all entries in the collection.
 * `/beast-<noun> add-<other-noun> ...` will add an element of type <other-noun> (in the `/beast-loot add-drop` example above, that would be_drop_) where _\<noun\>_ is the kind of thing that can contain other things (in this case, a _Loot Table_ contains _drops_).


## BeastMaster Design Aesthetics
