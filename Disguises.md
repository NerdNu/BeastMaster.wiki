Start: [[Home]] ⬩ Previous: [[Potion Sets]] ⬩ Next: [[Objectives]]

***
 
Custom mobs can be disguised according to their `disguise` property. That property is a text description of the disguise as defined by the LibsDisguises plugin. You can find some examples of acceptable descriptions on the [Lib's Disguises Project Page](https://www.spigotmc.org/resources/libs-disguises.32453/) and in the [Lib's Disguises Command Documentation](https://www.spigotmc.org/wiki/lib-s-disguises-using-the-commands/). However, some of the examples provided on those pages don't work. You will need to experiment and test the disguise by spawning the custom mob.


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


## Example: Falling Blocks

A magma block:

    /beast-mob set test-mob disguise falling_block magma_block

A glowing chorus flower:

    /beast-mob set test-mob disguise falling_block chorus_flower setglowing

Setting blocks on fire with `setburning` does not seem to work.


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
