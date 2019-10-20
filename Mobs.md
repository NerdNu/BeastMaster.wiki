Start: [[Home]] ⬩ Previous: [[Items]] ⬩ Next: [[Loot Tables]]
***

The `/beast-mob` command allows you to customise the properties of Minecraft mobs and to define new types of mobs. 


## Mob Types
Every mob spawned by BeastMaster has an associated mob type that defines the properties of the mob. Custom mobs are created by defining a new mob type in terms of some pre-existing type, and then configuring custom values for one or more of the new type's properties.

The `/beast-mob list` command enumerates all mob types, starting with a list of all vanilla Minecraft mob types, which are predefined:

[[/images/predefined-mob-types.png]]

The names of all of the predefined mob types are computed by converting the Bukkit API EntityType constants for mobs to lower case and removing underscores.


## Mob Type Ancestry and Inheritance

New custom mob types are defined in terms of some existing type, which is referred to as its "parent type". The newly defined type is the "child" of the "parent". 

Mob types "inherit" the properties of their parent type (and all of its ancestors) as defaults. The child type is free to override these inherited default values.

> *Or, to put it another way, the default value of any property of a mob type is that specified by the nearest ancestor (parent, grandparent, great grandparent, etc) of the type. The default property value applies only when the property is not overridden by the mob type itself.*

For example, consider a mob type `ppp` (based on the predefined type `zombie`) and another mob type `ccc` based on `ppp`:
```
/beast-mob add ppp zombie
/beast-mob add ccc ppp
```
In this example, `ppp` is the "parent" of `ccc`, and `ccc` is the "child" of `ppp`. The predefined type `zombie` is the grandparent of `ccc`.
 
We can inspect the properties of `ccc` by running `/beast-mob info ccc`:

[[/images/ccc1.png]]

> *Note that the child type, `ccc`, inherited the `entity-type` property from the grandparent type, `zombie`. The line: `entity-type: zombie: ZOMBIE` means that the `entity-type` property has the value `ZOMBIE`, which it inherited from type `zombie`. The `entity-type` property cannot be changed. It's always inherited directly or indirectly from the oldest ancestor, which is always one of the predefined, built-in, vanilla Minecraft mobs and defines the 3-D model of the mob and its basic behaviours. You can, however, change `parent-type` property of custom mobs, and that will change the `entity-type` accordingly.*

If we then set the `health` property of the `ppp` mob type by running `/beast-mob set ppp health 50`:

[[/images/ppp-health.png]]

then when we inspect `ccc` again (`/beast-mob info ccc`), we see that `ccc` has inherited the parent's health value:

[[/images/ccc2.png]]

The `/beast-mob info <mob-id>` command shows the origin of the value of each property listed. In the above image, we can see that the `health` value was inherited from the parent type `ppp` and the `entity-type` property was inherited from the predefined type `zombie`.

If we were to change the value of the `health` property in type `ppp`, that change would immediately be reflected in `ccc`. Similarly, if we were to set additional properties of `ppp`, those will also immediately be inherited by `ccc`.

If we want to override the inherited value of a property (say `health`) then we simply set the property to a specific value on the type where it applies:

```
/beast-mob set ccc health 100
```

In the above example, mob type `ccc` has 100 health (in half-hearts), irrespective of the `health` value inherited from its parent type `ppp`.


## Special Properties: `parent-type` and `entity-type`
When a new mob type is defined, with `/beast-mob add <mob-id> <parent-id>`, the `parent-type` property of the new type is set to the identifier (ID) of the parent type specified in the command. If you set the `parent-type` property of a mob type, it will inherit default values for its properties from the new parent. (Any prop

## Unset Properties


## Temporal Scope of Properties


The `/beast-mob` command is used to:
 
 * add (define) or new types of mobs,
 * remove custom mob type definitions,
 * spawn individual mobs, and
 * to set, show or clear the properties of mobs. 

Note that `/beast-mob` does not control natural spawning of mobs in the world; to do that, you need to use a loot table, as discussed in the [[Loot Tables]] section.

## Mob Properties

TBD General discussion

## Mob Types

TBD, including `/beast-mob list`, discussion of inheritance...


So, for example, let's define a new mob type called `buff-zombie`:
```
/beast-mob add buff-zombie zombie
```

New mobs are defined in terms of a pre-existing type of mob, referred to as its "parent" type. The new mob type is the "child" type and "inherits" all of the properties of the parent type. When a property is "inherited", the effect is the same as if the property was set to that value for the child type *except* that if the property is changed in the parent type, then the child automatically gets the new property value from the parent.

For example, you can set the maximum health of all zombies spawned from now on like this:
```
/beast-mob set zombie health 40
```
The above command would set the `generic.maxHealth` [attribute](https://minecraft.gamepedia.com/Attribute) to 40 half-hearts, making zombies twice as resilient to damage (vanilla Minecraft zombies have 20 half-hearts of health). Note that the command only affects zombies that spawn subsequently; pre-existing zombies are unchanged. In the above example, `zombie` is the ID (identifier) of the affected mob type, and `health` is the name of the property that was changed.

## Property Reference

TBD


## `/beast-mob` Command Help

As with all BeastMaster commands, you can run `/beast-mob help` to see a description of all command options in chat. Equivalently, you can run `/help /beast-mob`, optionally appending a page number. 

If you type an incomplete `/beast-mob` command, you will see an error message describing the parameters of the command.

In the case of `/beast-mob set`, you will also get a list of all properties of mob types that can be set.


## `/beast-mob` Command Reference

 * `/beast-mob help` - Show usage help.

 * `/beast-mob add <mob-id> <parent-id>` - Define a new mob type as a subtype of the specified parent mob type. Mob type IDs are case insensitive, and all Bukkit API mob types are pre-defined with underscores omitted from their names. 

 * `/beast-mob remove <mob-id>` - Remove the definition of the specified mob type.

 * `/beast-mob list` - List all mob types.

 * `/beast-mob info <mob-id>` - Describe the specified mob type.

 * `/beast-mob get <mob-id> <property>` - Get the configured value of the specified property of the mob type.

 * `/beast-mob set <mob-id> <property> <value>` - Set the configured value of the specified property of the mob type. The value `default` sets the property to that inherited from the parent mob type. That is equivalent to using `/beast-mob clear ...`.

 * `/beast-mob clear <mob-id> <property>` - Clear the specified property of the mob type, so that it will be inherited from the parent type.

 * `/beast-mob spawn <mob-id> (here|there|<world> <x> <y> <z>)` - Spawn a mob of the specified mob type either `here` (player location), `there` (where the player is looking) or at explicitly specified coordinates in a named world. A player must be in-game to use the `here` or `there` variants. Examples:
   * `/beast-mob spawn zombie here`
   * `/beast-mob spawn zombie there`
   * `/beast-mob spawn zombie world_the_end 10 64 20`

 * `/beast-mob statue <mob-id> (here|there|<world> <x> <y> <z>)` - Spawn a mob of the specified mob type, as with `/beast-mob spawn ...`, but the spawned mob will have no AI and will therefore not move.


***
Start: [[Home]] ⬩ Previous: [[Items]] ⬩ Next: [[Loot Tables]]
