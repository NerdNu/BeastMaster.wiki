Start: [[Home]] ⬩ Previous: [[Loot Tables]] ⬩ Next: [[Potion Sets]]<br>
See also: [[Zone Command Reference|Command Reference#zone-commands]]

***

Zones are volumes of space where plugin behaviours are enabled. The implementation of zones in BeastMaster is currently incomplete. A complete implementation of zones would be analogous to WorldGuard *regions*, with a parent-child hierarchy and inheritance of behaviours (such as spawning custom mobs). However, at the moment, zones only work reliably in scenarios where a zone encompasses the entirety of a world.


## Creating Zones

To create a new zone, use `/beast-zone add`:

    /beast-zone add world_nether world_nether

The third argument is the name of the zone and the final argument is the name of the world where the zone exists. Since the current implementation doesn't allow worlds to be sliced up into smaller areas it makes sense to just name the zone the same as the world.

Zones have a bounding shape. In the current implementation only square is supported:

    /beast-zone square world_nether 0 0 3500

The above command says that the zone named `world_nether` is a square of "radius" 3500 (diameter 7000), centred on (0,0).


## Controlling Mob Replacement

Within a given zone zone, you can specify a loot table to replace a particular kind of naturally spawned mob. For example:

    /beast-zone replace-mob world_nether pig_zombie nether-mobs

The above example assumes the existence of a loot table for spawning mobs called `nether-mobs`. As noted in [[Implicit Single Selection Contexts (Loot Tables)|Loot Tables#implicit-single-selection-contexts]], in that context, the table operates in single-selection mode; it will select only a single drop entry. 

The second to last command line argument in `/beast-zone replace-mob ...` is the vanilla Minecraft [EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) of the mob that is replaced. Note that the EntityType is different from BeastMaster's idea of "predefined mob types" in that the latter drops underscores from the EntityType names, e.g. EntityType `PIG_ZOMBIE` is mob type `pigzombie`. That may not have been the best choice and those predefined mob types might get renamed in the future, but that's how it is right now.

You can list all of the replacements of vanilla natural spawns within a specified zone:

    /beast-zone list-replacements world_nether

The output will show the EntityType of the natural spawn and the name of the loot table used to select a replacement.

> *Note that "natural spawn" has a specific meaning in Minecraft. It refers to mobs that spawn naturally, typically at low light levels, at least 24 blocks away from the player. There are a range of situations where mobs spawn that are not "natural spawns". For example, mob spawner blocks do not create natural spawns, nor do spawn eggs, nor skeleton traps.*

The Bukkit API defines [SpawnReason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) constants representing the reason why a mob spawned. For the purposes of mob replacement, BeastMaster considers the following reasons for mob spawning to be "natural" and therefore configurable:

 * `NATURAL` - All players were far enough away and the light level was low enough.
 * `CHUNK_GEN` - A new chunk was generated.
 * `REINFORCEMENTS` - A zombie summoned a reinforcement.
 * `INFECTION` - A zombie infected a villager.
 * `VILLAGE_INVASION` - A bunch of zombies piled onto a village.
 * `VILLAGE_DEFENSE` - An iron golem spawned to defend a village.
 * `SILVERFISH_BLOCK` - A player mined a block with a silverfish in it.
 * `ENDER_PEARL` - A player threw a pearl, spawning a silverfish.

***
Start: [[Home]] ⬩ Previous: [[Loot Tables]] ⬩ Next: [[Potion Sets]]
