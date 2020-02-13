Start: [[Home]] ⬩ Previous: [[Mobs]] ⬩ Next: [[Zones]]
***

BeastMaster uses loot tables to randomly select an [[item|Items]] or a [[mob|Mobs]]. There are no pre-defined loot tables; you create them yourself using `/beast-loot add`.

The properties of a mob can be configured to specify loot tables that randomly select items to be:

 * dropped when a mob dies,
   <br>e.g. `/beast-mob set creeper drops creeper-drops`,
 * worn by a mob as armour or held as weapon
   <br>e.g. `/beast-mob set zombie main-hand zombie-weapons-table`, or
 * dropped when a block is mined,
   <br>e.g. `/beast-zone add-block world_nether quartz_ore quartz-ore-drops`.

Consult the [[Mob Property Reference|Mobs#mob-property-reference]] for mob properties that can be assigned loot table IDs.

[[Zones]] can also be configured to use loot tables to randomly select a replacement for individual types of *naturally spawned* mobs. For example, to replace endermen that spawn naturally in the `world_the_end` zone with a mob that is selected randomly from the `end-mobs` table, use:

    /beast-zone replace-mob world_the_end enderman end-mobs


## Creating Loot Tables


## Adding Drops to Loot Tables


## How Drops Are Selected


## The `default` Drop


## The `nothing` Drop


## Item Drops


## Mob Drops



## Loot Table Command Reference


***
Start: [[Home]] ⬩ Previous: [[Mobs]] ⬩ Next: [[Zones]]
