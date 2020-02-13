Start: [[Home]] ⬩ Previous: [[Mobs]] ⬩ Next: [[Zones]]
***

BeastMaster uses loot tables to randomly select an [[item|Items]] or a [[mob|Mobs]]. There are no pre-defined loot tables; you create them yourself using `/beast-loot add`. As with all BeastMaster commands, `/beast-loot help` will describe all of the available options of the `/beast-loot` command.

----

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

## Demonstration Mob

In order to demonstrate loot table concepts, we'll define a test mob (a type of wither skeleton) called a `knight`:

    /beast-mob add knight witherskeleton

And we'll define some test items:

 * Holding a red leather chest plate, define the `red-chest` item with: <br>`/beast-item define red-chest`.
 * Holding a blue leather chest plate, define the `blue-chest` item with: <br>`/beast-item define blue-chest`.
 * Holding a gold nugget, define `knight-gold` with: <br>`/best-item define knight-gold`
 * Holding an iron nugget, define `knight-silver` with: <br>`/best-item define knight-silver`


## Creating a Loot Table to Select Worn Armour

For our demonstration mob, we want to use a loot table to randomly select the chest plate worn by our knight, so we run the following commands:

    /beast-loot add knight-chest
    /beast-loot add-drop knight-chest item red-chest 30
    /beast-loot add-drop knight-chest item blue-chest 30

Those commands create a the `knight-chest` loot table with a 30% chance of selecting the `red-chest` item and a 30% chance of selecting the `blue-chest` item.

We can then configure the knight to wear whatever that table selects with:

    /beast-mob set knight chest-plate knight-chest

Finally, we can spawn an inert statue of our new mob with:

    /beast-mob statue knight here


## Single vs Multiple Selection Loot Tables



## Listing Loot Tables and their Contents

We can list all of the loot tables defined so far with:

    /beast-loot list

And we can get a description of our new 


## Adding Drops to Loot Tables


## How Drops Are Selected


## The `default` Drop


## The `nothing` Drop


## Item Drops


## Mob Drops



## Loot Table Command Reference


***
Start: [[Home]] ⬩ Previous: [[Mobs]] ⬩ Next: [[Zones]]
