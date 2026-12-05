# Console commands

The console is enabled by default; open it with the key left of `1` and below Esc. Names are case-insensitive; quote names containing spaces. In multiplayer, the host must enable cheats when creating the game. The first applied cheat marks the game and is recorded; local commands do not mark it. Replays and watched battles take no commands.

SP = single-player skirmish; MP = multiplayer skirmish with host cheats enabled; GC = campaign galaxy map. Tactical commands currently work in skirmishes, not campaign battles. Space-only commands are marked below; land skirmishes also accept money, kill, reveal and speed.

## General

| Syntax | Aliases | Effect | Where |
| --- | --- | --- | --- |
| `help [command]` | `?` | Lists the commands you can use here, or explains one. | SP, MP, GC, tactical |
| `list <kind> [prefix]` | `ls` | Lists the names the current game offers for an argument kind. | SP, MP, GC, tactical |
| `clear` | `cls` | Empties the console output. | SP, MP, GC, tactical |
| `history [n]` | none | Shows your last commands. | SP, MP, GC, tactical |
| `fps [enabled]` | `perf` | Switches the performance overlay (the F3 overlay) on or off. With no argument it toggles. | SP, MP, GC, tactical; no menu overlay |
| `version` | `ver` | Shows the game version. | SP, MP, GC, tactical |
| `cheats` | none | Says whether cheats are permitted in this game and whether any have been used. | SP, MP, GC, tactical |

## Galactic map

| Syntax | Aliases | Effect | Where |
| --- | --- | --- | --- |
| `money <amount> [faction]` | `cash`, `$` | Adds credits to a faction. | GC |
| `spawn <type> [count] [faction] [planet]` | `su` | Creates objects of a type in orbit around a planet. | GC |
| `kill [target]` | `destroy` | Removes fleets or objects at once, without a battle. | GC |
| `owner <planet> [faction]` | `conquer` | Gives a planet to a faction. | GC |
| `tech [level] [faction]` | `techup`, `TechLevel` | Sets a faction's tech level, raising its maximum when needed. With no level it adds one. | GC |
| `speed <factor>` | `sp` | Sets the galactic game speed through the same order the clock bar sends. | GC |
| `reveal [shown]` | `fow`, `RevealAll` | Shows the whole galaxy on your screen. With no argument it toggles. | GC |
| `complete <player>` | none | Makes each owned planet queue front due for normal production. | GC |
| `victory <faction>` | none | Forces victory after removing enemy units. | GC |

## Skirmish tactical

| Syntax | Aliases | Effect | Where |
| --- | --- | --- | --- |
| `money <amount> [faction]` | `cash`, `$` | Adds credits to a faction's ledger for the rest of the battle. | SP, MP tactical |
| `spawn <type> [count] [faction] [at]` | `su` | Creates units at a point; they stand in a centred grid 250 world units apart. | SP, MP tactical (space only) |
| `kill [target] [-silent]` | `destroy` | Destroys a unit so that it dies as in combat; `-silent` removes it with no death. | SP, MP tactical |
| `reveal [faction] [shown]` | `fow`, `RevealAll` | Reveals the whole map to a faction until `reveal off` puts its own fog back. | SP, MP tactical |
| `damage [shown]` | `ObjectsDamaged` | Switches damage to every object on or off for the whole battle; the echo names the new state, or `toggled` when no word was given. | SP, MP tactical (space only) |
| `ceasefire [shown]` | none | Stops all weapons firing for the whole battle until switched off again. | SP, MP tactical (space only) |
| `victory <faction>` | none | Removes every object that is hostile to a faction (no deaths, no losses counted) and decides the battle in its favour at once, replacing a countdown that is running. | SP, MP tactical (space only) |
| `endbattle [faction]` | `endgame` | Ends the battle at once in favour of a faction; nothing is removed. | SP, MP tactical (space only) |
| `remove <type>` | `removeunit` | Removes the first object of a type, whoever owns it and whether or not you can see it, with no death. One object per command. | SP, MP tactical (space only) |
| `speed <factor>` | `sp` | Sets the battle speed. | SP, MP tactical |
| `selected` | none | Lists the selected units: id, name, faction and health. | SP, MP tactical |

