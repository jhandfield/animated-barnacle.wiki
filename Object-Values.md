# Background
Every object contains an array of five `int` values (in the original source, in this app the values are all `object`s) that describe varied attributes of the object. The use of each value for each object type is not always particularly obvious, but I found the exercise of setting up unit tests for parsing one of each type of object to be really helpful in understanding what the values are for. The value usage is detailed below.

# Contents

<table><tr><td><a href="#boat">Boat</a></td><td><a href="#clothing">Clothing</a></td><td><a href="#container">Container</a></td><td><a href="#drink-container">Drink Container</a></td><td><a href="#food">Food</a></td><td><a href="#furniture">Furniture</a></td><td><a href="#gems">Gems</a></td><td><a href="#jewelry">Jewelry</a></td></tr>
<tr><td><a href="#jukeboxes">Jukeboxes</a></td><td><a href="#keys">Keys</a></td><td><a href="#maps">Maps</a></td><td><a href="#money">Money</a></td><td><a href="#npc-corpse">NPC Corpse</a></td><td><a href="#pc-corpse">PC Corpse</a></td><td><a href="#pills">Pills</a></td><td><a href="#portals">Portals</a></td></tr>
<tr><td colspan="2"><a href="#potions">Potions</a></td><td colspan="2"><a href="#protect">Protect</a></td><td colspan="2"><a href="#trash">Trash</a></td><td colspan="2"><a href="#warpstones">Warp Stones</a></td></tr></table>

# Value Usage
## Boat
It's a boat, it floats. Not much more to describe than that.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Clothing
Clothing appears to be exclusively decorative and has no value usage. It doesn't appear affect modifiers on these objects would apply either.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Container
Objects that hold other objects... Hey dawg.

| Index | Usage |
| ----- | ----- |
| 0 | Capacity |
| 1 | Container flags - see `ROMSharp.Enums.ContainerFlag` |
| 2 | Unused |
| 3 | Maximum weight |
| 4 | Weight multiplier - containers can increase or decrease their contents' weight |

## Drink Container
Containers that hold liquids, for drinking. The amount removed from `[1]` when the player drinks from the object is an attribute of the liquid it contains, the fifth (last) value of the Affects. For example, water subtracts `16` from the current capacity for each drink.

| Index | Usage |
| ----- | ----- |
| 0 | Capacity |
| 1 | Fill level |
| 2 | Liquid contents |
| 3 | Unused |
| 4 | Unused |

## Food
Food, that satisfies players' hunger. Also optionally poisoned.

| Index | Usage |
| ----- | ----- |
| 0 | Fullness impact |
| 1 | Hunger impact |
| 2 | Poisoned? (!= 0 for true) |
| 3 | Unused |
| 4 | Unused |

## Fountain
A fountain of some liquid that can be drunk (drank?) from.

| Index | Usage |
| ----- | ----- |
| 0 | Capacity - Not really used, although the original code would decrement this value in fountains as other containers, the values `[0]` and `[1]` are never checked to decide whether you can drink. |
| 1 | Fill level - Not relevant, never checked |
| 2 | Liquid contents |
| 3 | Poison flag (!= 0 for true)
| 4 | Unused |

## Furniture

| Index | Usage |
| ----- | ----- |
| 0 | Maximum occupancy (1 = 1 mobile, 5 = 5 mobiles, etc.) |
| 1 | Unknown - appears to be unused |
| 2 | Furniture flags - see `ROMSharp.Enums.FurnitureFlag` |
| 3 | Heal rate (e.g. 100 = normal, 150 = 150% of normal) |
| 4 | Mana rate (e.g. 100 = normal, 150 = 150% of normal) |

## Gems
Gems are basically just a vehicle for storing wealth in a small, light package; nothing more. Some of the oldstyle gems in the stock area have a value in the first position, but nothing new does so it looks unused.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Jewelry
Jewelry is non-armor ornamental clothing, basically a vehicle to apply stat modifiers to characters (and store wealth, as they're usually valuable.) No values for these.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Jukeboxes
Jukeboxes play music, and have no metadata

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Key
Keys, that unlock things. A few keys in the stock area files have values in the first position, but the code doesn't seem to make use of them anywhere; probably a leftover from one of the earlier systems.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Maps
Maps are... maps of areas. Presumably they contain an ASCII map of an area, but nothing says they need to.

| Index | Usage |
| ----- | ----- |
| 0 | Unknown - most of the maps in the stock areas have a 1 in this position. The only reference I can find to `values[0]` in the context of a map is a portion of a condition inside of `fwrite_obj()` that "castrates storage containers" and aborts the method early. |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Money
Money money money money... Money!

| Index | Usage |
| ----- | ----- |
| 0 | Amount of silver |
| 1 | Amount of gold |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## NPC Corpse
Corpse of an NPC. Might have stuff in it. Doesn't have metadata though.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Container flags |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## PC Corpse
Corpse of a PC. Might have stuff in it, and interestingly it can be closed...

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Container flags |
| 2 | Unused |
| 3 | Used? VNUM #11 (the only PC_CORPSE in the stock areas) has a 1 in here, but I can't find a reference in the source |
| 4 | Unused |

## Pills
Pills that contain 0...4 spells

| Index | Usage |
| ----- | ----- |
| 0 | Level of the spells in the pill |
| 1 | Spell #1 |
| 2 | Spell #2 |
| 3 | Spell #3 |
| 4 | Spell #4 |

## Portals
Portals allow for travel from one room to another via objects rather than via room exits; these typically are created as part of spells or the like; there's only one portal object in the stock area files and it's just a prototype.

The majority of portal behavior is defined in the function `do_enter()` in `act_enter.c` in the original source.

| Index | Usage |
| ----- | ----- |
| 0 | Charges remaining - portals can have a finite number of uses before they fade out of existence, this tracks that. When entering a portal, if its charges are `> 0` the value is reduced by `1`; if the value drops to `0` in the process, it's then set to `-1` and, later in the function, destroyed. |
| 1 | Exit flags - See `ROMSharp.Enums.ExitFlag` |
| 2 | Gate flags - See `ROMSharp.Enums.GateFlag` |
| 3 | Destination room VNUM - if not a valid room enum, the player will not be able to enter |
| 4 | Key VNUM - VNUM of the object acting as the key, for lockable portals |

## Potions
Potions can contain up to two spells `[1]` and `[2]` of level `[0]`

| Index | Usage |
| ----- | ----- |
| 0     | Spell level |
| 1     | Spell 1 - see `ROMSharp.Consts.Skills.SkillTable` |
| 2 | Spell 2 - see `ROMSharp.Consts.Skills.SkillTable` |
| 3 | Unused |
| 4 | Unused |

## Protect
This item type (`ITEM_PROTECT`) is defined in `merc.h` in the original source, but the only reference to it is in defining the `item_table` in `const.c`, so it's entirely unused. As such, I've removed it from ROMSharp.

## Trash
Not a whole lot of metadata needed to describe trash...

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Warp Stones
Warp Stones are required components for the `portal` and `nexus` spells. Though some warp stones in the stock area files have a value in the first position, it doesn't appear they're used for anything.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |