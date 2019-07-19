Potions Sets randomly select one or more potion effects to apply to a mob or player. They are like Loot Tables, except that they only drop potion effects. Unlike Loot Tables, Potion Sets do not support the weighted selection of just a single option; Potion Sets always process the probabilities of all entries in the set independently and therefore can select multiple entries.

## Command Interface Overview

The `/beast-potion` command manipulates Potion Sets. You use `/beast-potion add <potion-set-id>` to create a new Potion Set and then add potion effects to it with `/beast-potion add-potion ...`.

You can show the current contents of a Potion Set with `/beast-potion info <potion-set-id>` and list all existing Potion Sets with `/beast-potion list`.

For a custom mob to utilise a Potion Set, you must set its `potion-buffs` and/or `attack-potions` properties to the identifier of the Potion Set that selects potion effects to apply.


## Command Reference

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
     - `<particles>` (yes/no/y/n/true/false/t/f/on/off) specifies whether particles should be visible.
     - `<ambient>` (yes/no/y/n/true/false/t/f/on/off) specifies whether the potion is "ambient" (like a beacon). Ambient potion effects have less obtrusive particles.
     - `<icon>` (yes/no/y/n/true/false/t/f/on/off) specifies whether the potion's icon should be shown in the client.
 * `/beast-potion remove-potion <potion-set-id> <potion-type>` - Remove the potion with the specified type.

You can type `/beast-potion add-potion` to list available potion types. As of Minecraft 1.14.3, the available potion types are: `absorption`, `bad_omen`, `blindness`, `conduit_power`, `confusion`, `damage_resistance`, `dolphins_grace`, `fast_digging`, `fire_resistance`, `glowing`, `harm`, `heal`, `health_boost`, `hero_of_the_village`, `hunger`, `increase_damage`, `invisibility`, `jump`, `levitation`, `luck`, `night_vision`, `poison`, `regeneration`, `saturation`, `slow`, `slow_digging`, `slow_falling`, `speed`, `unluck`, `water_breathing`, `weakness`, `wither`


## Example: Potion Buffs Applied to a Mob


## Example: Attack Potions Applied to a Mob



***
Start: [Home](https://github.com/NerdNu/BeastMaster/wiki) ⬩ Previous: [Loot Tables](https://github.com/NerdNu/BeastMaster/wiki/Loot-Tables) ⬩ Next: [Command Interface](https://github.com/NerdNu/BeastMaster/wiki/Objectives)