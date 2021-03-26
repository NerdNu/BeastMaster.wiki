## Contents

 1. [["Truthy" Yes/No Arguments|Command-Reference#truthy-yesno-arguments]]
 1. [[Bukkit API Links|Command-Reference#bukkit-api-links]]
 1. [[Item Commands|Command-Reference#item-commands]]
 1. [[Mob Commands|Command-Reference#mob-commands]]
 1. [[Loot Table Commands|Command-Reference#loot-table-commands]]
 1. [[Zone Commands|Command-Reference#zone-commands]]
 1. [[Potion Set Commands|Command-Reference#potion-set-commands]]
 1. [[Objective Commands|Command-Reference#objective-commands]]
 1. [[Administrative Commands|Command-Reference#administrative-commands]]


## "Truthy" Yes/No Arguments

Several BeastMaster commands accept a `<yes-or-no>` argument that specifies whether a particular option is enabled. These arguments accept the following synonyms for `yes` and `no`:

 * `yes`: `y`, `true`, `t`, `on`
 * `no`: `n`, `false`, `f`, `off`


## Bukkit API Links

Many commands expect arguments that are the standard vanilla Minecraft names of things as defined in the Bukkit plugin API (Application Programming Interface). Accordingly, here are links to lists of those standard names:

 * [EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) - Types of entities. Most of these are mobs, but entities can also be decorative items like paintings or armour stands, minecarts, falling blocks and primed TNT.
 * [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) - Types of blocks and vanilla items.
 * [Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) - Names of sound effects.
 * [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) - Types of potion effects, which includes effects that can't be brewed into vanilla Minecraft potions; for example - beacon effects and dolphin's grace.
 * [SpawnReason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) - Reasons why mobs spawn.


## Item Commands

 * `/beast-item help` - Show usage help.
 * `/beast-item define <item-id>` - Define a new item type as the thing held in the player's main hand. 
 * `/beast-item redefine <item-id>` - Redefine the specified item type as the thing held in the player's main hand. 
 * `/beast-item remove <item-id>` - Remove the definition of the specified item type.
 * `/beast-item get <item-id> [<count>]` - Give the player `<count>` of the item type with the specified, previously defined ID.
 * `/beast-item list` - List all item types.
 * `/beast-item info <item-id>` - Describe the specified item.
 * `/beast-item name [<text>]` - Set the displayed name of the item in the player's main hand, including colour codes beginning with '&'. Omitting text clears the name.
 * `/beast-item lore [<text>]` - Set the lore of the item in the player's main hand. Omitting text clears the lore. Multiple lines can be separated by the pipe symbol, '|'. Doubling up the pipe (i.e. '||') inserts a single pipe character.


## Mob Commands

 * `/beast-mob help` - Show usage help.
 * `/beast-mob add <mob-id> <parent-id>` - Define a new mob type as a subtype of the specified parent mob type. Mob type IDs are case insensitive, and all Bukkit API mob types are pre-defined with underscores omitted from their names. 
 * `/beast-mob remove <mob-id>` - Remove the definition of the specified mob type.
 * `/beast-mob list` - List all mob types.
 * `/beast-mob info <mob-id>` - Describe the specified mob type.
 * `/beast-mob get <mob-id> <property>` - Get the configured value of the specified property of the mob type.
 * `/beast-mob set <mob-id> <property> <value>` - Set the configured value of the specified property of the mob type. The value "default" sets the property to that inherited from the parent mob type.
 * `/beast-mob clear <mob-id> <property>` - Clear the specified property of the mob type, so that it will be inherited from the parent type.
 * `/beast-mob spawn <mob-id> (here|there|<world> <x> <y> <z>)` - Spawn a mob of the specified mob type either "here" (player location), "there" (where the player is looking) or at explicitly specified coordinates in a named world. A player must be in-game to use the "here" or "there" variants.
 * `/beast-mob statue <mob-id> (here|there|<world> <x> <y> <z>)` - Spawn a mob of the specified mob type, as with `/beast-mob spawn ...`, but the spawned mob will have no AI and will therefore not move.


## Loot Table Commands

 * `/beast-loot help` - Show usage help.
 * `/beast-loot add <loot-id>` - Define a new loot table. 
 * `/beast-loot remove <loot-id>` - Remove the definition of the specified loot table.
 * `/beast-loot info <loot-id>` - Describe the specified loot table.
 * `/beast-loot list` - List all loot tables.
 * `/beast-loot add-drop <loot-id> <drop-type> [<id>] <percentage-chance> [<min>] [<max>]` - Create or modify a drop in the loot table.
   * The `<drop-type>` can be `nothing`, `default`, `item` or `mob`; `item` and `mob` types require the `<id>` of the item or mob type to be specified.
   * `<percentage-chance>` is the probability of the drop from 0.0 to 100.0.
   * `<min>` is the number of dropped items or mobs, and defaults to 1.
   * `<max>` is the maximum number of dropped items or mobs and defaults to `<min>`.
 * `/beast-loot remove-drop <loot-id> <id>` - Remove the specified drop from the possible drops in the loot table.
 * `/beast-loot list-drops <loot-id>` - List all possible drops from this loot table.
 * `/beast-loot single <loot-id> <yes-or-no>` - Specifies whether the loot table will drop a single drop or multiple independent drops. 
   * If yes, a single drop will be selected to drop and drop chances are interpreted as relative preferences in a weighted selection.
   * If no, multiple drops may drop, according to their drop chances.
 * `/beast-loot always-fits <loot-id> <id> <yes-or-no>` - When set to true, this drop property allows mobs to spawn regardless of the available space. By default, this property is false, i.e. a mob can only spawn as a drop if there is sufficient space.
 * `/beast-loot direct <loot-id> <item-id> <yes-or-no>` - Controls whether the specified drop is placed straight into the triggering player's inventory.
 * `/beast-loot glowing <loot-id> <id> <yes-or-no>` - Controls whether the specified item or mob drop is glowing. (Default drops are not affected.)
 * `/beast-loot invulnerable <loot-id> <id> <yes-or-no>` - Controls whether the specified drop is invulnerable.
 * `/beast-loot logged <loot-id> <id> <yes-or-no>` - Enables or disables logging of this drop in the console.
 * `/beast-loot objective <loot-id> <item-id> (<obj-id>|none)` - Signify that this drop causes an objective to spawn, or not if the objective ID is "none". Only item drops can trigger an objective.
 * `/beast-loot restricted <loot-id> <id> <yes-or-no>` - Specifies whether an item drop requires player involvement to happen. Only item drops can be restricted. Restricted drops only occur when a player kills a mob; not when it dies of natural causes.
 * `/beast-loot sound <loot-id> <id> <sound> [<range> <pitch>]` - Signify that this drop causes a sound to play. 
   * `<sound>` is a sound name from the [Bukkit Sound API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) or `none`.
   * `<range>` is the range of the sound in blocks.
   * `<pitch>` is playback speed, from 0.5 to 2.0.
   * `<range>` and `<pitch>` can be omitted, in which case they default to 15.0 and 1.0, respectively.
 * `/beast-loot xp <loot-id> <id> <xp>` - Signify that this drop will be accompanied by a specified amount of XP, or 0 to suppress the XP. NOTE: This option does not affect XP from vanilla default drops.


## Zone Commands

 * `/beast-zone help` - Show usage help.
 * `/beast-zone language` - Show Zone Specification Language help. The Zone Specification Language is used to describe the shape of a zone and is the format for the <specification> parameter in the `/beast-zone add` and `/beast-zone spec` commands.
 * `/beast-zone add <zone-id> <parent-id> <specification>` - Add a new zone with the specified parent and specification.
 * `/beast-zone remove <zone-id>` - Remove the definition of the specified zone.
 * `/beast-zone parent <zone-id> <parent-id>` - Change the parent of an existing zone.
 * `/beast-zone spec <zone-id> <specification>` - Change the Zone Specification of an existing zone.
 * `/beast-zone list [ <parent-id> ]` - List all root zones, or list only the zones with the given parent, if specified. A root zone is a zone that has the same name as a world and encompasses that entire world.
 * `/beast-zone move-child <zone-id> <from-pos> <to-pos>` - Move one child of the specified zone from the list position <from-pos> to position <to-pos>, preserving the relative ordering of all other children. Position arguments can be specified as numbers, from 1 to the number of children, or the word "first" as a synonym for "1" and "last" to signify the number of child zones.
 * `/beast-zone get (here | there | <world> <x> <y> <z>)` - Get the zone information where the player is, where the player is looking, or at specified coordinates.
 * `/beast-zone replace-mob <zone-id> <entity-type> <loot-id>` - Set the loot table that defines replacement of newly spawned mobs of the specified [Bukkit entity type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) in this zone. Use `none` as the loot table to disable replacement of a mob.
 * `/beast-zone list-replacements <zone-id>` - List the loot tables responsible for defining mob replacements in the specified zone.
 * `/beast-zone add-block <zone-id> <material> <loot-id>` - Add a block type to watch for break events. When a block of the specified material is broken, consult the specified loot table to see what drops. The material must be a case-insensitive [Bukkit material name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
 * `/beast-zone remove-block <zone-id> <material>` - Remove the custom loot drop for the specified block type. The material must be a case-insensitive [Bukkit material name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
 * `/beast-zone list-blocks <zone-id>` - List all block types in the zone that drop special loot, and their corresponding loot tables.
 * `/beast-zone inherit-replacements <zone-id> <yes-or-no>` - Specify whether the zone inherits custom mob replacements from its parent zone (by default, "yes").
 * `/beast-zone inherit-blocks <zone-id> <yes-or-no>` - Specify whether the zone inherits custom block drops from its parent zone (by default, "yes").
 * `/beast-zone replaces-spawner-mobs <zone-id> <yes-or-no>` - Specify whether the zone replaces mobs spawned by spawner blocks (by default, "no").


## Potion Set Commands

> *Note: you can type `/beast-potion add-potion` to list all available potion types. These correspond to the Bukkit API [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) constants.*

 * `/beast-potion help` - Show usage help.
 * `/beast-potion add <potion-set-id>` - Define a new potion set.
 * `/beast-potion remove <potion-set-id>` - Remove the specified potion set.
 * `/beast-potion list` - List all potion sets.
 * `/beast-potion info <potion-set-id>` - Describe the specified potion set.
 * `/beast-potion add-potion <potion-set-id> <percentage-chance> <seconds> <potion-type> <amplifier> [<particles>] [<ambient>] [<icon>]`
   - Add or modify a potion in the set. Within any potion set, the `<potion-type>` is unique, so adding a new potion of the same type as an existing one overrides the latter. Note that the last three arguments are optional.
     - `<seconds>` is the duration of the potion effect, or use `inf` to signify infinite duration.
     - `<potion-type>` is the effect type, e.g. `BLINDNESS`.
     - `<amplifier>` is the potion level, starting at 1.
     - `<particles>` (truthy) specifies whether particles should be visible.
     - `<ambient>` (truthy) specifies whether the potion is "ambient" (like a beacon). Ambient potion effects have less obtrusive particles.
     - `<icon>` (truthy) specifies whether the potion's icon should be shown in the client.
 * `/beast-potion remove-potion <potion-set-id> <potion-type>` - Remove the potion with the specified type.


## Objective Commands

* `/beast-obj help` - Show usage help.
* `/beast-obj add <obj-id>` - Define a new objective type. 
* `/beast-obj remove <obj-id>` - Remove the definition of the specified objective type.
* `/beast-obj list` - List all objective types.
* `/beast-obj info <obj-id>` - Describe the specified objective type.
* `/beast-obj limit <obj-id> <max>` - Specify the maximum number of objectives of the specified type in its zone.
* `/beast-obj range <obj-id> <min> <max>` - Specify the minimum and maximum range an objective can spawn from the drop that initiates it.
* `/beast-obj height <obj-id> <min> <max>` - Specify the minimum and maximum Y coordinate an objective can spawn.
* `/beast-obj time <obj-id> <speed> <extra-ticks>` - Specify the expected player speed from which objective lifetimes are computed. The `<extra-ticks>` value is a fixed amount of time added to the objective lifetime, irrespective of its range.


## Administrative Commands

> *Note: this command is only useful to people who can edit the BeastMaster configuration file.*

 * `/beastmaster help` - Show usage help.
 * `/beastmaster reload` - Reload the configuration.
