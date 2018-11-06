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

BeastMaster's design is guided by the following principles:

 * BeastMaster should eschew the use of NMS classes, since they are a maintenance obstacle.
 * BeastMaster should avoid hard dependencies on other plugins. It should degrade gracefully in their absence.
 * Configuration should be performed with in-game commands rather than by editing configuration files.

The last point deserves to be expanded upon in detail.

A lot of plugins require that the administrator edit a configuration file of some sort - usually YAML syntax. A couple of things can go wrong here:

 * A simple typo - such as a misplaced apostrophe - can easily prevent the server from loading the whole YAML configuration.
 * Syntactically valid YAML can be semantically invalid, and resolving multiple errors can require multiple reloads to resolve them one at a time.
 * Sometimes, for brevity, plugin designers will opt to wedge a custom configuration language into YAML strings. These languages tend to be poorly documented. Typically, there is usually no EBNF specification of what constitutes valid syntax.

By contrast, mutating the configuration by commands ensures that each small change is validated by plugin code, rather than at some far future point by a generic configuration parser. Which is not to say that configuring BeastMaster only with commands does not have any drawbacks: the chief disadvantage is that it is difficult to visualise a complex configuration as text seen through the limited-size window of the Minecraft chat box. A possible remedy would be to have BeastMaster generate a web page summarising the configuration after each change.
