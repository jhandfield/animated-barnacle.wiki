# Background
Every object contains an array of five `int` values (in the original source, in this app the values are all `object`s) that describe varied attributes of the object. The use of each value for each object type is not always particularly obvious, but I found the exercise of setting up unit tests for parsing one of each type of object to be really helpful in understanding what the values are for. The value usage is detailed below.

# Contents

| [Container](#container) | [Trash](#trash) | |
| [Furniture](#furniture) | [Clothing](#clothing) | [Potions](#potions) |

# Value Usage
## Container
Objects that hold other objects... Hey dawg.

| Index | Usage |
| ----- | ----- |
| 0 | Capacity |
| 1 | Container flags - see `ROMSharp.Enums.ContainerFlag` |
| 2 | Unused |
| 3 | Maximum weight |
| 4 | Weight multiplier - containers can increase or decrease their contents' weight |

## Trash
Not a whole lot of metadata needed to describe trash...

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Furniture

| Index | Usage |
| ----- | ----- |
| 0 | Maximum occupancy (1 = 1 mobile, 5 = 5 mobiles, etc.) |
| 1 | Unknown - appears to be unused |
| 2 | Furniture flags - see `ROMSharp.Enums.FurnitureFlag` |
| 3 | Heal rate (e.g. 100 = normal, 150 = 150% of normal) |
| 4 | Mana rate (e.g. 100 = normal, 150 = 150% of normal) |

## Clothing
Clothing appears to be exclusively decorative and has no value usage. It doesn't appear affect modifiers on these objects would apply either.

| Index | Usage |
| ----- | ----- |
| 0 | Unused |
| 1 | Unused |
| 2 | Unused |
| 3 | Unused |
| 4 | Unused |

## Potions
Potions can contain up to two spells `[1]` and `[2]` of level `[0]`

| Index | Usage |
| ----- | ----- |
| 0     | Spell level |
| 1     | Spell 1 - see `ROMSharp.Consts.Skills.SkillTable` |
| 2 | Spell 2 - see `ROMSharp.Consts.Skills.SkillTable` |
| 3 | Unused |
| 4 | Unused |