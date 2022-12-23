Start: [[Home]] ⬩ Previous: [[Potion Sets]] ⬩ Next: [[Objectives]]

***
 
Custom mobs can be disguised according to their `disguise` property. Also, projectiles fired by mobs can be disguised by setting the mob type's `projectile-disguise` property.


## Disguise Property Syntax

Disguise properties are a text description of the disguise as defined by the LibsDisguises plugin. You can find some examples of acceptable descriptions on the [Lib's Disguises Project Page](https://www.spigotmc.org/resources/libs-disguises.32453/) and in the [Lib's Disguises Command Documentation](https://www.spigotmc.org/wiki/lib-s-disguises-using-the-commands/).


## LibsDisguises Help and Testing

LibsDisguises provides a `/dhelp` command that shows help about the properties that can be applied to a particular disguise. These proprties are case-insensitive. They are documented as mixed case (e.g. `setGlowColor`) but you can use all lower-case (`setglowcolor`) if you want.

Some of these properties are specific to the type of entity used for the disguise. For example `/dhelp iron_golem` shows that it has a `setCracks` property that takes a value of type `Golem Cracked`. `/dhelp GolemCracked` shows that it can take one of four values `HEALTH_100`, `HEALTH_75`, `HEALTH_50` and `HEALTH_25`.

You can test a disguise on yourself before applying it to a mob using the `/disguise` command. You can remove that test disguise with `/undisguise`.


## Disguise Sounds

When you disguise a mob as some other type of mob, LibsDisguises will player the damage sounds of the latter mob type. You can suppress those sounds by setting the BeastMaster mob property `silent` to true. Then you can specify the melee and projectile damage sounds by setting the BeastMaster `melee-hurt-sound` and `projectile-hurt-sound` properties.


## Inanimate Object Disguises

In addition to disguising a mob as a different type of mob or a player, LibsDisguises supports disguising entities as `falling_block`s and `dropped_item`s. To use these, you specify the disguise to, for example, `falling_block dirt`.


## Test Mob

For the purposes of testing, we will define a simple test mob based on an endermite. We'll set the `disguise` property of that mob in the examples that follow.

    /beast-mob add test-mob endermite


## Work-Around: setcustomname

At the time of writing, `setbaby` and `setcolor` don't work unless the disguise features the `setcustomname` directive. A custom name that is just the empty string, "", does not work for this purpose; it has to be at least one character long.

The `setcustomnamevisible` directive increases the distance over which the custom name is visible, but omitting it does not completely hide it. It will still be visible up close when the player is looking directly at the mob.


## Spawning the Test Mob

In each of the examples that follow, to see the test mob, spawn it with:

    /beast-mob spawn test-mob here


## Example: Burning Red Baby Sheep

    /beast-mob set test-mob disguise sheep setcolor RED setbaby setburning setcustomname Babby
    

## Example: Hostile Fires of Various Sizes

Short fire:

    /beast-mob set test-mob disguise endermite setburning setinvisible 

Medium fire:

    /beast-mob set test-mob disguise wolf setburning setinvisible 

Tall fire:

    /beast-mob set test-mob disguise zombie setburning setinvisible 


## Example: Herobrine

    /beast-mob set test-mob disguise player Herobrine


## Example: Player Without Skin Outer Layer

For reasons unknown, using a non-existent player account as the basis of a player disguise and then adding a skin with `setskin <player>` suppresses the outer skin layer:

    /beast-mob set test-mob disguise player "Tech Admin" setskin totemo

[[/images/tech-admin.png]]

Note that the LibsDisguises `/disguisehelp player` command lists various modifiers for enabling or disabling skin parts. At the time of writing, these seem to be somewhat buggy.
 

## Example: Player With Skin Outer Layer

For reasons unknown, setting a custom name on the disguise causes the outer skin layer to show. The custom name is otherwise ignored. The name plate of the mob is taken from the name after the `player` directive. We will also set a custom name on the test mob so that death messages will match the name plate:

    /beast-mob set test-mob name Rogue Astronaut
    /beast-mob set test-mob disguise player "Rogue Astronaut" setskin totemo setcustomname doesntmatter

[[/images/rogue-astronaut.png]]


## Example: Falling Blocks and Dropped Items

A magma block:

    /beast-mob set test-mob disguise falling_block magma_block

Setting blocks on fire with `setburning` does not seem to work.

A glowing chorus purple flower:

    /beast-mob set test-mob disguise falling_block chorus_flower setglowing setglowcolor dark_purple

A glowing red dropped redstone torch:

    /beast-mob set test-mob disguise dropped_item redstone_torch setglowing setglowcolor red


## Example: Armour Stand Wearing Armour

For this example we'll create a new mob called `robot`, based on a skeleton, disguised as an armour stand.

To prevent the mob from burning in the sun, we'll set the helmet as the same block as the disguise's head. That's not essential, but it means the disguise's head will appear to drop according to `helmet-drop-chance`. As before, we set the mob's name so that death messages refer to it as a "Robot" rather than a "Skeleton".

    /beast-mob add robot skeleton
    /beast-mob set robot name Robot
    /beast-mob set robot helmet observer

Note that item `observer` must be defined as an observer block using `/beast-item define observer`.

We set the disguise as follows:

    /beast-mob set robot disguise armor_stand setshowarms setnobaseplate setarmor AIR,AIR,AIR,OBSERVER

LibsDisguises expects 4 materials separated by commas after `setarmor`. They must be in upper case letters or you will get an error message. The armour items must be listed in the order boots, leggings, chestplate and finally the helmet.

To prevent the skeleton from shooting a bow, we will empty its main hand:

    /beast-mob set robot main-hand air

We also set a high speed of movement, which combined with the gliding motion of armour stands creates a very disconcerting effect:

    /beast-mob set robot speed 0.5

Finally, we spawn the new mob:

    /beast-mob spawn robot here

[[/images/robot.png]]

***

Start: [[Home]] ⬩ Previous: [[Potion Sets]] ⬩ Next: [[Objectives]]
