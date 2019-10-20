Start: [[Home]] ⬩ Previous: [[Items]] ⬩ Next: [[Loot Tables]]
***

BeastMaster allows you to customise the properties of Minecraft mobs and to define new types of mobs. The `/beast-mob` command is used to add (define) or remove new types of mobs, spawn individual mobs and to set, show or clear the properties of mobs. Note that `/beast-mob` does not control natural spawning of mobs in the world; to do that, you need to use a loot table, as discussed in the [[Loot Tables]] section.



For example, you can set the maximum health of all zombies spawned from now on like this:
```
/beast-mob set zombie health 40
```
The above command would set the `generic.maxHealth` [attribute](https://minecraft.gamepedia.com/Attribute) to 40 half-hearts, making zombies twice as resilient to damage (vanilla Minecraft zombies have 20 half-hearts of health). Note that the command only affects zombies that spawn subsequently; pre-existing zombies are unchanged. In the above example, `zombie` is the ID (identifier) of the affected mob type, and `health` is the name of the property that was changed.

New mobs are defined in terms of a pre-existing type of mob, referred to as its "parent" type. The new mob type is the "child" type and "inherits" all of the properties of the parent type. When a property is "inherited", the effect is the same as if the property was set to that value for the child type *except* that if the property is changed in the parent type, then the child automatically gets the new property value from the parent.

So, for example, let's define a new mob type called `buff-zombie`:
```
/beast-mob add buff-zombie zombie
```

## `/beast-mob` Command Help

As with all BeastMaster commands, you can run `/beast-mob help` to see a description of all command options in chat. Equivalently, you can run `/help /beast-mob`, optionally appending a page number. 

If you type an incomplete `/beast-mob` command, you will see an error message describing the parameters of the command.

In the case of `/beast-mob set`, you will also get a list of all properties of mob types that can be set.


## `/beast-mob` Command Reference
 

***
Start: [[Home]] ⬩ Previous: [[Items]] ⬩ Next: [[Loot Tables]]
