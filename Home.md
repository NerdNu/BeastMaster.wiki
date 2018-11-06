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

BeastMaster has a kind of Object-Oriented command line interface. Each concept that BeastMaster can configure is identified by distinct _noun_ that forms part of the name of the command that configures it.

| Concept    | Noun  | Command       |
| :---       | :---  | :---          |
| Zone       | zone  | `/beast-zone` | 
| Mob        | mob   | `/beast-mob`  |
| Item       | item  | `/beast-item` |
| Loot Table | loot  | `/beast-loot` |
| Objective  | obj   | `/beast-obj`  |

The nouns are the objects to be manipulated. Each of the BeastMaster commands supports a set of _verbs_ that can be applied to that specific noun. In order to identify the specific instance of an object that will be affected, the command will also take an identifier or _ID_ of that object. The general form of BeastMaster commands is, therefore:

```
/beast-<noun> <verb> <noun-id> [ <value1> .. <valueN> ]
```


## BeastMaster Design Aesthetics
