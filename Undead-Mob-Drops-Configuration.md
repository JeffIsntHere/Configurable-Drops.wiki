This configuration enables monsters to drop loot based off how hard it is to kill them.

If there are any questions, feel free to create an issue.

## Power

An estimation of how strong a monster is. It is calculated using this formula:

`(1 + armor toughness) * maxHealth * attackDamage * attackSpeed * movementSpeed / 3 / 20 / 0.23000000417232513`

If the monster does not have armor toughness, armor toughness will be considered as 0.

If the monster does not have attack speed, attack speed will be considered as 1.

## Configuration

### Item

The item that you want to drop. It supports nbt as well. 

Examples:
* `item:{minecraft:air}` this is the default.
* `item:{minecraft:green_wool}`
* `item:{netherite_sword[enchantments={levels:{'sweeping_edge':3,'sharpness':5,'fire_aspect':2,'looting':2,'unbreaking':3,'mending':1}}]}`

### Quota

Defined as `chance * 1/power`, it is used in calculating amount of items to be dropped.

On calculating, this value is multiplied by the mob's power + Adder [read below on Adder]. 

Then it will be compared against a random decimal [the decimal is within 0.0 to 1.0 inclusive.].
If this value is higher than the decimal, it will increase the drop amount by 1.

Then the value will be reduced by that random decimal, followed up by the reducer.

This process repeats until this value is less than the random decimal.

Examples:
* `quota:{0.0}` this is the default.
* `quota:{0.1}`
* `quota:{1.2}`

### Reducer

It reduces quota additionally. Can be used to limit drop amounts. 

Examples:
* `reducer:{1.0}` this is the default.
* `reducer:{99999.34}` setting the number to very high values effectively limits the amount of drops to 1.

### Minimum Power

How much power a monster needs to be to be able to drop this.

Examples:
* `minimumPower:{0.0}` this is default.
* `minimumPower:{3.2}` 

### Adder

How much quota should be added by. Can be used to set minimum amount of items to be dropped.

Examples:
* `adder:{0.0}` this is the default.
* `adder:{1.0}` 

### List

Used to include or exclude entities from this loot drop.

Examples:
* `list:{ALL}` this is the default.
* `list:{{ALL}{minecraft:husk}}` this excludes husk from dropping this loot
* `list:{minecraft:husk}` this only allows husks to drop this loot.

## Examples

Make sure to put the text in configurable_drops/loot

==== example one ====
```
{
    item:{minecraft:green_wool}
    quota:{1.0}
}
```
==== example one ====

==== example two ====
```
{
    item:{minecraft:green_wool}
    quota:{0.5}
}
{
    item:{minecraft:red_wool}
    quota:{0.5}
}
```
==== example two ====

==== example three ====
```
{
    item:{netherite_sword[enchantments={levels:{'sweeping_edge':3,'sharpness':5,'fire_aspect':2,'looting':2,'unbreaking':3,'mending':1}}]}
    quota:{1.0}
    reducer:{100000.0}
    minimumPower:{2.0}
}
```
This example effectively limits the amount of drops to 1.

==== example three ====

==== example four ====
```
{
    item:{minecraft:green_wool}
    quota:{1.0}
    list:{{ALL}{minecraft:husk}{minecraft:zombie}}
}
```
This example excludes husks and zombies from dropping green wool.

==== example four ====

==== example five ====
```
{
    item:{minecraft:green_wool}
    quota:{1.0}
    list:{{minecraft:husk}{minecraft:zombie}}
}
```
This example only allows husks and zombies to drop green wool.

==== example five ====

## Note
### All examples are in minecraft version 1.21 [1.20 examples and 1.21 examples are different]
### The ordering does not matter.
These two examples below will be treated the same.
```
{
    item:{minecraft:green_wool}
    quota:{1.0}
}
```
```
{
    quota:{1.0}
    item:{minecraft:green_wool}
}
```
### Aliases support
All configs can be shortened to the first letter
* ```i``` is an alias for item
* ```q``` is an alias for quota
* ```r``` is an alias for reducer
* ```m``` is an alias for minimumPower
* ```a``` is an alias for adder
* ```l``` is an alias for list
This also makes processing faster

Alias example:
```
{
    q:{1.0}
    i:{minecraft:green_wool}
}
```
