BeastMaster has a kind of Object-Oriented command interface. Each concept that BeastMaster can configure is identified by distinct _noun_ that forms part of the name of the command that configures it.

| Concept    | Noun  | Command       |
| :---       | :---  | :---          |
| Zone       | zone  | `/beast-zone` | 
| Item       | item  | `/beast-item` |
| Loot Table | loot  | `/beast-loot` |
| Mob        | mob   | `/beast-mob`  |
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
 * `/beast-<noun> add-<other-noun> ...` will add an element of type `<other-noun>` (in the `/beast-loot add-drop` example above, that would be_drop_) where _\<noun\>_ is the kind of thing that can contain other things (in this case, a _Loot Table_ contains _drops_).


## Getting Command Help

BeastMaster conforms to Bukkit's help conventions. That means you can get a list of all BeastMaster commands by running `/help BeastMaster`, followed by an optional page number. When you know the name of a command, you can get help on that specific command, e.g. `/help /beast-zone`, or equivalently `/help beast-zone` (without the second `/`).

In addition to the usual methods, all BeastMaster commands support `help` as their first argument, e.g. `/beast-loot help`.

Furthermore, some BeastMaster commands also provide additional information pertinent to the current sub-command, when an erroneous or incomplete command is issued. For example, `/beast-mob set` will show the full usage of the `set` sub-command (`/beast-mob set <mob-id> <property> <value>`) and will also list the names of all mob properties that can be set.

## Zone Commands

Note: BeastMaster's zone support is currently incomplete and only works correctly for a single zone in a given world. A later version will support subdivision of zones into smaller volumes.

 * `/beast-zone` - Configure zones where beasts operate.
   * Usage:    
     * `/beast-zone help` - Show usage help.
     * `/beast-zone add <zone-id> <world>` - Add a new zone in the specified world.
     * `/beast-zone remove <zone-id>` - Remove the definition of the specified zone.
     * `/beast-zone square <zone-id> <x> <z> <radius>` - Set the bounds of the zone to be a square centred on (x,z) with the specified radius (half side-length).
     * `/beast-zone list` - List all zones.
     * `/beast-zone replace-mob <zone-id> <entity-type> <loot-id>` - Set the loot table that defines replacement of newly spawned mobs of the specified [Bukkit entity type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) in this zone. Use `none` as the loot table to disable replacement of a mob.
     * `/beast-zone list-replacements <zone-id>` - List the loot tables responsible for defining mob replacements in the specified zone.
     * `/beast-zone add-block <zone-id> <material> <loot-id>` - Add a block type to watch for break events. When a block of the specified material is broken, consult the specified loot table to see what drops. The material must be a case-insensitive [Bukkit material name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
     * `/beast-zone remove-block <zone-id> <material>` - Remove the custom loot drop for the specified block type. The material must be a case-insensitive [Bukkit material name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).
     * `/beast-zone list-blocks <zone-id>` - List all block types in the zone that drop special loot, and their corresponding loot tables.
   * Permission: `beastmaster.zone`


## Item Commands

 * `/beast-item` - Configure items.
   * Usage:
     * `/beast-item help` - Show usage help.
     * `/beast-item define <item-id>` - Define a new item type as the thing held in the player's main hand. 
     * `/beast-item redefine <item-id>` - Redefine the specified item type as the thing held in the player's main hand. 
     * `/beast-item remove <item-id>` - Remove the definition of the specified item type.
     * `/beast-item get <item-id> [<count>]` - Give the player `<count>` of the item type with the specified, previously defined ID.
     * `/beast-item list` - List all item types.
     * `/beast-item name [<text>]` - Set the displayed name of the item in the player's main hand, including colour codes beginning with '&'. Omitting text clears the name.
     * `/beast-item lore [<text>]` - Set the lore of the item in the player's main hand. Omitting text clears the lore. Multiple lines can be separated by the pipe symbol, '|'. Doubling up the pipe (i.e. '||') inserts a single pipe character.
   * Permission: `beastmaster.item`


## Loot Table Commands

 * `/beast-loot` - Configure loot tables.
   * Usage:    
     * Note that, in the following, `<yes-or-no>` is case insensitive and can be one of yes/no/true/false/t/f/on/off.
     * `/beast-loot help` - Show usage help.
     * `/beast-loot add <loot-id>` - Define a new loot table. 
     * `/beast-loot remove <loot-id>` - Remove the definition of the specified loot table.
     * `/beast-loot info <loot-id>` - Describe the specified loot table.
     * `/beast-loot list` - List all loot tables.
     * `/beast-loot add-drop <loot-id> <drop-type> [<id>] <percentage-chance> [<min>] [<max>]`
       * Create or modify a drop in the loot table.
       * The `<drop-type>` can be nothing, default, item or mob; item and mob types require the `<id>` of the item or mob type to be specified.
       * `<percentage-chance>` is probability of the drop from 0.0 to 100.0.
       * `<min>` is the number of dropped items or mobs, and defaults to 1.
       * `<max>` is the maximum number of dropped items or mobs and defaults to `<min>`.
     * `/beast-loot remove-drop <loot-id> <id>` - Remove the specified drop from the possible drops in the loot table.
     * `/beast-loot list-drops <loot-id>` - List all possible drops from this loot table.
     * `/beast-loot single <loot-id> <yes-or-no>` - Specifies whether the loot table will drop a single drop or multiple independent drops. 
       * If yes, a single drop will be selected to drop and drop chances are interpreted as relative preference weights.
       * If no, multiple drops may drop, according to their drop chances.
     * `/beast-loot objective <loot-id> <item-id> (<obj-id>|none)` - Signify that this drop causes an objective to spawn, or not if the objective ID is "none". Only item drops can trigger an objective.
     * `/beast-loot logged <loot-id> <item-id> <yes-or-no>` - Enables or disables logging of this drop in the console.
     * `/beast-loot sound <loot-id> <item-id> <sound> [<range> <pitch>]` - Signify that this drop causes a sound to play. 
       * `<sound>` is a sound name from the Bukkit API or "none".
       * `<range>` is the range of the sound in blocks.
       * `<pitch>` is playback speed, from 0.5 to 2.0.
       * `<range>` and `<pitch>` can be omitted, in which case they default to 15.0 and 1.0, respectively.
     * `/beast-loot xp <loot-id> <item-id> <xp>` - Signify that this drop will be accompanied by a specified amount of XP, or 0 to suppress the XP. NOTE: This option does not affect XP from vanilla default drops.
     * `/beast-loot invulnerable <loot-id> <yes-or-no>` - Controls whether the specified drop is invulnerable.
     * `/beast-loot glowing <loot-id> <yes-or-no>` - Controls whether the specified drop is glowing. (Default drops are not affected.)
   * Permission: `beastmaster.loot`


## Mob Commands

 * `/beast-mob` - Configure mobs.
   * Usage:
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
   * Permission: `beastmaster.mob`

      
## Objective Commands

 * `/beast-obj` - Configure objectives.
   * Usage:
     * `/beast-obj help` - Show usage help.
     * `/beast-obj add <obj-id>` - Define a new objective type. 
     * `/beast-obj remove <obj-id>` - Remove the definition of the specified objective type.
     * `/beast-obj list` - List all objective types.
     * `/beast-obj info <obj-id>` - Describe the specified objective type.
     * `/beast-obj limit <obj-id> <max>` - Specify the maximum number of objectives of the specified type in its zone.
     * `/beast-obj range <obj-id> <min> <max>` - Specify the minimum and maximum range an objective can spawn from the drop that initiates it.
     * `/beast-obj height <obj-id> <min> <max>` - Specify the minimum and maximum Y coordinate an objective can spawn.
     * `/beast-obj time <obj-id> <speed> <extra-ticks>` - Specify the expected player speed from which objective lifetimes are computed. The `<extra-ticks>` value is a fixed amount of time added to the objective lifetime, irrespective of its range.
   * Permission: `beastmaster.obj`


## Administrative Commands

 * `/beastmaster` - BeastMaster administrative command.
   * Usage:
     * `/beastmaster help` - Show usage help.
     * `/beastmaster reload` - Reload the configuration.
   * Permission: `beastmaster.console`
   * Note: this command is only useful to people who can edit the BeastMaster configuration file.

***
Start: [Home](https://github.com/NerdNu/BeastMaster/wiki) ⬩ Previous: [Overview](https://github.com/NerdNu/BeastMaster/wiki/Overview) ⬩ Next: [Zones](https://github.com/NerdNu/BeastMaster/wiki/Zones)

