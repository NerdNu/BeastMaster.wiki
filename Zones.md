Start: [[Home]] ⬩ Previous: [[Loot Tables]] ⬩ Next: [[Potion Sets]]<br>
See also: [[Zone Command Reference|Command Reference#zone-commands]]

***

Zones are volumes of space where the following specific plugin behaviours are affected by the BeastMaster configuration:

 * replacement of vanilla mining drops with an item or mob selected by a [[Loot Table|Loot Tables]], and
 * replacement of naturally-spawned mobs, and optionally mob-spawner mobs under the control of a [[Loot Table|Loot Tables]].


## Root Zones and the Zone Hierarchy
Root zones are named after a world and encompass that entire world. BeastMaster automatically creates a root zone for every loaded world. For example, the Minecraft overworld is a world named "world" and the corresponding zone is also called "world".

Each root zone is the root (highest ancestor) of a parent-child hierarchy of zones in a specific world. Each child zone must be created with reference to a specific parent zone, typically a root zone. (They can have their parent zone changed later, using the `/beast-zone parent` command.) Child zones enclose some subset of the spatial volume of their parent. The parent-child hierarchy is arbitrarily deep; that is, child zones can themselves have children, which can also have children, and so on and so forth.


## Applicable Zone at a Location
Consider the following zone hierarchy, where child zones are indented by one level relative to their parent. Zones A, B and C are the first, second and third children of the root zone in the overworld. Zones D and E are children of zone B.

<table style="width: 100%; border:0px solid transparent;">
<tr>
<td>
[[/images/zones.svg]]
</td>

<td>
Hierarchy:
<p>
<ul>
  <li><code>world</code> (root zone)</li>
  <ul>
    <li><code>A</code></li>
    <li><code>B</code></li>
    <ul>
      <li><code>D</code></li>
      <li><code>E</code></li>
    </ul>
    <li><code>C</code></li>
  </ul>
</ul>
</td>
</tr>
</table>

In the scenario depicted above:

 * Location L1 (marked by the star) is in the `world` zone. There are no child zones at that location, so there is only one possibility.
 * Location L2 is in zone `A`. Zone `B`, and its child `D`, also overlap the location, but `A` is the first child of `world` and takes precedence over any subsequent children.
 * Location L3 is in zone `D`. The children of a zone take precedence over the zone, so `D` takes precedence over `B`. Also, among `B`s children, `D` is listed before `E` and so takes precedence over `E`.
 * Location L4 is in zone `C`. This is because it is outside zone `B`, so none of `B`'s children are checked. Zone `E` is a circle that overhangs its parent zone, `B`, but only those parts of the circle that overlap the parent `B` will ever be counted as zone `E`.

> *Note that, as in the example, where zones overlap, the applicable zone will depend on the order of the children. BeastMaster's `/beast-zone move-child` command can be used to change the order of the children of a zone.*

BeastMaster uses a *recursive* algorithm to determine which zone applies at a particular location. Since there is a root zone for every world, which encompasses the whole world, BeastMaster will always find the root zone if no other zone is applicable. The algorithm is:

 1. Start at the root zone of the applicable world.
 1. Consider each of the children of the *"current zone"* in the order they are listed.
    - If the location is within the bounds of the child zone, then the child is the "current zone" to consider. Go back to step 2.
 3. The result is whatever the "current zone" is after all children have been considered.

To determine what zone is applicable at your current location, you can use `/beast-zone get here` when in-game. There are also variations of that command that check the zone where you are looking, or at specific coordinates. Refer to the [[Zone Command Reference|Command Reference#zone-commands]] for details.


## Intuition About the Zone Hierarchy

> *Note that for a location to be within a child zone, that location must also be within that child's parent. For a location to be within a zone, it must be within all of that zone's ancestors, all the way up to the root zone.*

The parent-child relationship between zones is like a logical "AND". With reference to the example hierarchy in the previous section, for a point to be in zone `D` it must be within the volumes encompassed by zone `D` AND zone `B` AND zone `world`.

Also, the sibling relationship between zones is like a logical "OR ELSE". If a point is in the volume of zone `B` then it could be in zone `D`, OR ELSE it could be in zone `E` (but it can't be in `D` and `E` at the same time), OR ELSE it's not in a child of `B` at all - it's just in `B`.


## Zone Inheritance

By default, child zones inherit replacement of mining drops and mob spawns from their parent zone. Inherited replacements are passed on to the children of a given zone.

Inheritance of replaced mobs and mining drops can be disabled for a given zone using the `/beast-zone inherit-replacements` and `/beast-zone inherit-blocks` commands, respectively.


## The Zone Specification Language (ZSL)
BeastMaster uses a custom language called Zone Specification Language (ZSL) to specify the volume encompassed by a zone.

> *ZSL defines a mathematical expression applied to the location of a mined block or newly-spawned mob; if the expression evaluates to "true", then the location is in the corresponding zone.*

The language has two main elements:

 * **Predicates**: these are *functions* that evaluate to either true or false. The parameters to these functions are either numbers (integers or decimals), or strings enclosed in *"double-quotes"*.
 * **Operators**: these combine predicates to produce more complicated expressions. All of the operators currently implemented in ZSL combine one or two Boolean (true/false) values to produce another Boolean value.

### ZSL Predicates
ZSL supports the following predicates:

 * `biome(type)` - Return true if the location is in the specified case-insensitive biome type, which must be specified as a double-quoted string, e.g. `biome("PLAINS")`. The type may contain the wildcard character, `*`, to match zero or more arbitrary characters. For example, `biome("*ocean*")` will match any biome with "ocean" in the name, including the `OCEAN` biome itself.
 * `circle(x,z,radius)` - Return true if the location is within radius blocks of (x,z), e.g. `circle(0.5,0.5,100)`.
 * `donut(x,z,min,max)` - Return true if the location is between min and max blocks of (x,z).
 * `rect(x1,z1,x2,z2)` - Return true if the location is within the rectangle (x1,z1) to (x2,z2).
 * `square(x,z,side)` - Return true if the location is within the square of specified side length centred on (x,z).
 * `wg(name)` - Return true if the location is within the WorldGuard region of the specified case-insensitive name, or "*" to match any region, e.g. `wg("spawn")`. The name may contain the wildcard character, `*`, to match zero or more arbitrary characters. For example, `wg("maze*")` would match any WorldGuard region whose name begins with "maze".
 * `y(min,max)` - Return true if the location Y coordinate is within the range [min,max] (that is, between min and max, inclusive), e.g. `y(10.75,32)`.

> *Note that `wg("*")` is exactly equivalent to the expression `! wg("__global__")`; in both cases, the expression is true if the location is within a WorldGuard region that is not the global region.*


### ZSL Operators
Supported operators are listed below, in descending order of precedence:

 * `(x)` - Parentheses can be used to specify evaluation order. The expression x, in parentheses, is evaluated as a single unit, irrespective of any other expressions outside the parentheses.
 * `!x` - True if expression x is false ("NOT x"), e.g `! biome("PLAINS")` means "anywhere but in the PLAINS biome".
 * `x & y` - True if both expressions x and y are true, e.g. `y(0,15) & circle(0,0,500)` means "any location that is BOTH in the diamond layer AND within 500 blocks of (0,0)".
 * `x | y` - True if either expression x or y is true, e.g. `wg("sky-cage") | y(200,255)` means "EITHER in the WorldGuard region named "sky-cage", OR anywhere else between Y 200 and Y 255".
 * `x ^ y` - True if either expression x or y is true, but not both ("exclusive OR"), e.g. `square(0,0,500) ^ circle(0,0,500)` means "in the square or the circle, but not in both (basically the corners of the square only)".

Higher precedence operators are evaluated before lower precendence ones, rather than evaluating the expression in the order it is written, left-to-right. If you want to be clear beyond doubt, then use parentheses to explicitly specify the evaluation order.

So for example:
```
biome("*OCEAN*") | !wg("*") & biome("RIVER")
```
is evaluated as:
```
biome("*OCEAN*") | (!(wg("*")) & biome("RIVER"))
```
meaning "either in an ocean biome, or in a RIVER biome where there is no WorldGuard region".

> *Note that the expression `rect(x1,z1,x2,z2) & y(y1,y2)` is equivalent to saying "within the axis-aligned rectangular prism defined by opposite corners (x1,y1,z1) and (x2,y2,z2)".*


## Creating Zones

To create a new zone, you specify the new zone's ID (name), the parent zone's ID, and the shape of the new zone in ZSL.

> *Note that if the parent zone is a root zone, then the parent zone ID is just the world name.*


### Example: Simple Geometric Shapes

To create a zone encompassing everywhere within 1500 blocks of the origin (0,0) of world_nether:
```
/beast-zone add inner-nether world_nether circle(0,0,1500)
```

To create a zone encompassing everywhere outside of that 1500 block circle:
```
/beast-zone add outer-nether world_nether !circle(0,0,1500)
```
 * Here, the `!` ("not") operator is used to negate the `circle()` predicate. The parent zone is `world_nether`, so the location must be in that world, but will be outside the circle.

To create a zone encompassing a rectangle in the SW quadrant of The End:
```
/beast-zone add sw-rect world_the_end rect(400,500,800,1000)
```

### Example: Y Coordinate Ranges

To create a zone encompassing the diamond layer in the overworld:
```
/beast-zone add diamond-layer world y(0,16)
```

To create a zone for Y coordinates below 32 or above 128, either:
```
/beast-zone add extreme-y world y(0,31) | y(129,255)
```
Or:
```
/beast-zone add extreme-y world !y(32,128)
```


### Example: WorldGuard Regions
To create a zone that encompasses a WorldGuard region named "dungeon" in the "events" world:
```
/beast-zone add dungeon events wg("dungeon")
```

To create a zone that encompasses everywhere in the overworld above Y60, except where there is a WorldGuard region:
```
/beast-zone add world-y60 world y(60,255) & wg("__global__")
```
or equivalently:
```
/beast-zone add world-y60 world y(60,255) & !wg("*")
```
(note the `!` (NOT) operator).


### Example: Biomes
To create a zone that encompasses all savanna variants:
```
/beast-zone add savannas world biome("SAVANNA") | biome("SAVANNA_PLATEAU") | biome("SHATTERED_SAVANNA") | biome("SHATTERED_SAVANNA_PLATEAU")
```

Using wildcards, a simpler way to define the above zone would be:
```
/beast-zone add savannas world biome("*savanna*")
```


### Example: Intersection and Exclusion of Volumes
The `&` operator computes the intersection of volumes of space. Expressions of the form (a & !b) can be used to carve out exclusions: "wherever a is true, except where b is true". For example, to define a zone that covers everywhere within a 1000 block radius of (0,0) EXCEPT in rivers OR below Y 16 OR in WorldGuard regions:
```
/beast-zone add near-spawn world circle(0,0,1000) & !(biome("RIVER") | y(0,16) | wg("*"))
```


### Example: Parent Child Hierarchy
We define zone `far-lands` to mean everywhere more than 2000 blocks from spawn:
```
/beast-zone add far-lands world !circle(0,0,2000)
```

Within the `far-lands`, there is a child zone called the `far-mountains`, which is any mountain biome in the `far-lands`:
```
/beast-zone add far-mountains far-lands biome("*mountains*") 
```

The `far-mountains` zone has it's own child zone called the `far-mountain-depths` which is anywhere in the `far-mountains` below Y40, provided that there is no WorldGuard protection region at the location:
```
/beast-zone add far-mountain-depths far-mountains y(0,39) & wg("__global__")
```

The zones are arranged in this parent-child hierarchy:

 * `world` (root zone)
   * `far-lands` (>2000 from spawn)
     * `far-mountains` (mountain biomes >2000 from spawn)
       * `far-mountain-depths` (unprotected blocks below Y40 in mountain biomes >2000 from spawn)


## Controlling Mob Replacement

Within a given zone, you can specify a loot table to replace a particular kind of naturally spawned mob. For example:

    /beast-zone replace-mob world_nether pig_zombie nether-mobs

The above example assumes the existence of a loot table for spawning mobs called `nether-mobs`. As noted in [[Implicit Single Selection Contexts (Loot Tables)|Loot Tables#implicit-single-selection-contexts]], in that context, the table operates in single-selection mode; it will select only a single drop entry. 

The second to last command line argument in `/beast-zone replace-mob ...` is the vanilla Minecraft [EntityType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) of the mob that is replaced. Note that the EntityType is different from BeastMaster's idea of "predefined mob types" in that the latter drops underscores from the EntityType names, e.g. EntityType `PIG_ZOMBIE` is mob type `pigzombie`. That may not have been the best choice and those predefined mob types might get renamed in the future, but that's how it is right now.

You can list all of the replacements of vanilla natural spawns within a specified zone:

    /beast-zone list-replacements world_nether

The output will show the EntityType of the natural spawn and the name of the loot table used to select a replacement.

> *Note that "natural spawn" has a specific meaning in Minecraft. It refers to mobs that spawn naturally, typically at low light levels, at least 24 blocks away from the player. There are a range of situations where mobs spawn that are not "natural spawns". For example, mob spawner blocks do not create natural spawns, nor do spawn eggs, nor skeleton traps.*

The Bukkit API defines [SpawnReason](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/entity/CreatureSpawnEvent.SpawnReason.html) constants representing the reason why a mob spawned. For the purposes of mob replacement, BeastMaster considers the following reasons for mob spawning to be "natural" and therefore replaceable:

 * `NATURAL` - All players were far enough away and the light level was low enough.
 * `CHUNK_GEN` - A new chunk was generated.
 * `REINFORCEMENTS` - A zombie summoned a reinforcement.
 * `INFECTION` - A zombie infected a villager.
 * `VILLAGE_INVASION` - A bunch of zombies piled onto a village.
 * `VILLAGE_DEFENSE` - An iron golem spawned to defend a village.
 * `SILVERFISH_BLOCK` - A player mined a block with a silverfish in it.
 * `ENDER_PEARL` - A player threw a pearl, spawning a silverfish.

If you want to disable replacement of a particular mob type in a zone, use `none` as the loot table name:

    /beast-zone replace-mob world_nether pig_zombie none

and then `PIG_ZOMBIE` spawns will not be replaced. However, as with all mob spawns, they will undergo *configuration* per the property settings of the predefined mob types.


## Replacing Mob Spawner Mobs
By default, BeastMaster does not replace mobs spawned by mob spawners. However, you can change this on a per-zone basis, e.g.:
```
/beast-zone replaces-spawner-mobs dungeon-zone yes
```

> *Note that this setting is not inherited from parent zones; you must configure it specifically in each zone where you require it.*


## Mob Replacement Gotchas

Note that in custom-generated worlds, there may be non-vanilla biomes, which will cause mobs to spawn that are appropriate to that biome. Those mobs would not be typical in a vanilla generated world in the same dimension, so don't forget to set up their replacement.


## Controlling Mining Drops

Within a zone, you can specify a custom loot table to drop items or mobs when you mine specific types of blocks:

    /beast-zone add-block world_nether QUARTZ_ORE quartz-ore-drops

The affected type of block is designated by its Bukkit API [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) name. In the example above, the loot table is called `quartz-ore-drops`. Since loot tables can drop mobs as well as items, you can use BeastMaster to make game mechanics similar to how silverfish spawn from mining infested stone.

> *Only naturally generated blocks that have not been placed by a player can have custom drops.*
 
You can remove the custom drops from a particular type of block in a given zone with, e.g.:

    /beast-zone remove-block world_nether QUARTZ_ORE quartz-ore-drops

You can list all of the blocks with custom mining drops using, e.g.:

    /beast-zone list-blocks world_nether

***
Start: [[Home]] ⬩ Previous: [[Loot Tables]] ⬩ Next: [[Potion Sets]]
