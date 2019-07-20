Start: [[Home]] ⬩ Previous: [[Potion Sets]] ⬩ Next: [[Objectives]]

***
 
Custom mobs can be disguise according to their `disguise` property. That property is a text description of the disguise as defined by the LibsDisguises plugin. You can find some examples of acceptable descriptions on the [Lib's Disguises Project Page](https://www.spigotmc.org/resources/libs-disguises.32453/) and in the [Lib's Disguises Command Documentation](https://www.spigotmc.org/wiki/lib-s-disguises-using-the-commands/). However, some of the examples provided on those pages don't work. You will need to experiment and test the disguise by spawning the custom mob.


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

[[/images/rogue-astronaut.png|frame]]


## Example: Falling Blocks

A magma block:

    /beast-mob set test-mob disguise falling_block magma_block

A glowing chorus flower:

    /beast-mob set test-mob disguise falling_block chorus_flower setglowing

Setting blocks on fire with `setburning` does not seem to work.


***

Start: [[Home]] ⬩ Previous: [[Potion Sets]] ⬩ Next: [[Objectives]]
