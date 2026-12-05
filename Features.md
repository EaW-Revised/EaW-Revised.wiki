# Features

## Status

**Where we are:** v0.3.12 is the latest public release. The releases are an early, playable preview, not yet a full replacement for the original game. The project targets Forces of Corruption only.

What the release package contains:

- **Windows x64 player:** `EAWR.exe` (the launcher in `apps/launcher`) finds the FoC
  installation and starts the bundled patched Godot; `Revised Launcher.exe` chooses a mod setup.
  The Windows programs in v0.3.12 are code-signed, and [docs/releasing.md](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/releasing.md#code-signing) shows how to
  verify it.
- **Linux x64 player:** started with `./play.sh`; no launcher or mod manager
  ([player guide](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/player-guide.md#linux-x64)).
- **Space skirmish against the AI:** map, faction, team and match options; selection, orders,
  combat, station purchasing and upgrades, build pads, abilities, HUD, fog of war and audio.
- **Multiplayer:** LAN lobbies with two to nine human seats and lockstep play with desync
  detection and reconnection; online rooms are an early preview.
- **Galactic Conquest preview:** the campaign map, fleets, production and battle entry, with an
  early galactic AI that is on by default (`--eawr-galactic-ai off` switches it off). Skirmish and
  galactic games can be saved and loaded.
- **Partial:** space hazards (some asteroid, nebula and ion-storm effects are still missing), land
  battles and mod support.

Under the hood:

- Reading a FoC installation: MEG archives and loose files through the virtual file
  system, the XML object registry, maps, models, textures and animations.
- The Godot viewer renders FoC space and land maps with props and units placed from map
  and XML data, particle effects, environment lighting, sky, shadows and bloom.
- A headless deterministic simulation that builds a skirmish start from game data
  and replays recorded commands with identical state hashes on every platform.
- A bounded Lua 5.0.2 script host, a sandboxed authoritative Lua VM for gameplay
  scripts, and the tactical and galactic AI.

The [player guide](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/player-guide.md) describes the player download.

## For mod authors

The compatibility rule is that original XML tags and Lua API names keep their original
meaning; additions never change existing behaviour. The viewer can already
load a mod over FoC, including submod chains ([viewer](https://github.com/EaW-Revised/EaW-Revised/blob/main/apps/viewer/README.md#submod-chains)),
and the [mod HUD survey](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/ui/mod-hud-survey.md) shows how popular mods change the
HUD.
