# Scheduling
Pulses are broken down by tick type, and occur at different intervals:
* _Pulses_ are the base unit of measurement for ticks - by default a _pulse_ occurs every 1/4 of a second ([`merc.h:137`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L137)). Every pulse the update schedule is checked.
* _Violence Pulses_ occur every 3 seconds ([`merc.h:138`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L138))
* _Mob Pulses_ occur every 4 seconds ([`merc.h:139`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L139))
* _Music Pulses_ occur every 6 seconds ([`merc.h:140`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L140))
* _Area Pulses_ occur every 120 seconds ([`merc.h:142`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L142))
* _Point Pulses_ (aka _Ticks_) occur every 60 seconds ([`merc.h:141`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L141))

Note that _Point Pulses_ and _Area Pulses_ have commented-out code that would randomize their duration to a range of 0.5x - 1.5x their stated values above.

# Call Stack of a _Point Pulse_
1. The mechanics for calling a point pulse are:
1. The `main()` method of `comm.c` calls the main game loop method of `comm.c` as the final step of server startup (either `game_loop_unix()` for unix or windows or `game_loop_mac_msdos()` for Macintosh or MS-DOS
1. The game loop method calls the `update_handler()` of `update.c`. This method checks whether a tick is due to take place (by default, a tick occurs every 60 seconds as defined in [`merc.h:137-142`](https://github.com/jhandfield/animated-barnacle/blob/master/ROMSharp/ROM2.4b4/src/merc.h#L137-L142) - commented-out code randomizes the delay to anywhere from 30 to 90 seconds). If a tick is due...
1. The `char_update()` method of `update.c` is called and the tick is performed.

# Mechanics of a _Point Pulse_
1. The variable `save_number` is incremented, reset to 0 when it would hit 30.
1. Characters (PCs and NPCs alike) are iterated over:
    1. If the character has been idle(?) for greater than 30 ticks, the character is automatically disconnected.
    1. If the character's [[Position]] is greater than stunned:
        1. If the character is an NPC, is not in its home area, is not charmed, and passes a 5% test, it returns to its home area
        1. The character's hp (hit points) restores
        1. The character's mp (mana points) restores
        1. The character's mv (movement points) restores
    1. If the character's [[Position]] is equal to stunned, their position is updated (this is because HP may have increased from the previous test, meaning the character may no longer be stunned.)
    1. If the character is a PC and has a [[Level]] lower than that of an Immortal:
        1. If the PC is holding a light source, its lifespan value is decreased by 1 and the room is updated:
            1. If its lifespan has hit zero, the light is removed and the user is informed
            1. If its lifespan is less than 5, the user is warned that it's flickering
        1. If the PC is an Immortal their `timer` is reset to zero.
        1. The PC's `timer` is incremented and tested to be less than or equal to 12 (i.e. has the user been idle for at least 12 _Ticks_). If true, the user is moved to Limbo.
        1. The PC's drunkenness is decreased by 1.
        1. The PC's fullness is decreased by 2 (4 if the PC's `size` is greater than SIZE_MEDIUM)
        1. The PC's thirst is decreased (logically increased) by 1
        1. The PC's hunger is decreased (logically increased) by 1 (2 if the PC's `size` is greater than SIZE_MEDIUM)
    1. Affects' durations are updated
    1. The Plague effect is updated (plagued characters are damaged, un-plagued characters have a chance of contracting the plague)
    1. The Poison effect is updated
    1. Characters whose [[Position]] is Incapacitated (POS_INCAP) take an additional point of damage as they bleed out
    1. Characters whose [[Position]] is Mortally Wounded (POS_MORTAL)
    1. Characters idle for 30 ticks are saved
    1. If the character is marked to be disconnected (idle greater than 30 ticks) have `do_quit()` called on them.

