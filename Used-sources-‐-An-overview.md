An overview of the sources the project uses and how each one is used.

## 1. Original game and debug build
| Source | Used for |
|---|---|
| **Retail FoC/EaW (Steam)**: MEG, XML, Lua, ALO/ALA, TED, MTD, textures, audio | Data loaders, inventories, reference maps. Each player supplies their own install; nothing is redistributed. |
| **FoC debug build `StarWarsI.exe` + PDB** (the Steam debug build) | Main behaviour source: Ghidra research, console commands, logs, fidelity recordings. |
| **Community guide to the debug executable** | Console commands, log files and hotkeys. Not redistributed. |
| **Retail `StarWarsG.exe`** | Font extraction (not redistributed); target for original-game captures. |
| **Petroglyph's published FoC shader source** (`foc_shaders.zip`) | Shader translation reference; not redistributed. |
| **Petroglyph EaW Terrain Editor** | Two research launches for numeric ranges. |
| **GlyphX-Reference** (AlamoEngine-Tools) | Engine reference, used for documentation only; not redistributed. |

## 2. Reverse-engineering tooling
- **Ghidra**, both headless and interactive through **GhidrAssist MCP**.
- **eaw-lua-debugger** by Andrew Fullard (MIT, pinned commit): the client for the debug build's `luadebug`.
- **Airtest**: drives the menus for captures of the original game.
- **EmpireAtWar-MultiThreaded** (an earlier project of the project lead): the behaviour recorder used for recordings S-10..S-19.

## 3. Community docs and guides
- **evilbobthebob, "Advanced Modding – Empire at War AI"** (Steam guide): tactical AI notes.
- **Focumentation wiki** (Fandom, CC BY-SA): 154 pages cross-checked and paraphrased in `docs/research/focumentation/`.
- Looked at as leads, not used: Drieck's petrolution AI guide, the modtools.petrolution.net editors, DataMiner, the ModDB tools, the Blender ALAMO plugin, the alo-viewer forks, eaw-doc-pages.
- Microsoft D3D9 docs, the Godot docs, the LuaJIT docs, and the FFmpeg/Bink licence pages.

## 4. Format specs and schemas
- **eaw-schema** (AlamoEngine-Tools, MIT): the XML tag inventory and classification.
- ALO/ALA/MEG/MTD/TED layouts were taken from the tools in section 5, then checked against retail data.

## 5. Community tools and projects
| Project | Licence | Used for |
|---|---|---|
| **alo-viewer** (AlamoEngine-Tools) | MIT | Code derived from it: MEG reader, ALO/ALA readers, particles, SH lighting |
| **pg-starwarsgame-lsp** ("EAW Editor") | MIT | XML variant resolution, MTD layout, VFS patch order, Lua-debugger wire tests |
| **PetroglyphTools** | MIT | Cross-checking MTD records |
| **Remake 4.0, Republic at War, Fall of the Republic (EaWX)** and other Workshop mods | — | Mod-compatibility corpus (only counts and inventories recorded) and the Remake feasibility study |
| **godot-ai** MCP add-on | MIT | Editor tooling only |

## 6. Third-party code libraries
- **Vendored:** Lua 5.0.2 (one patch), EnTT 3.15.0, pugixml 1.15 (all MIT), stb_image 2.30 (MIT or public domain).
- **Downloaded at build time:** Godot 4.7.2 and godot-cpp 10.0.0 (both MIT); for online play, GameNetworkingSockets 1.6.1 and protobuf 3.21.12 (both BSD-3-Clause).
- **Build/CI only, not shipped:** glslang, SPIRV-Tools, Mesa lavapipe, sccache/ccache, gitleaks, CMake, Ninja, Python and pytest packages.
- **Deliberately not shipped:** FFmpeg and Bink. The player converts the HUD movies with their own FFmpeg.
- **Attribution:** `LICENSE` (GPL-3.0-or-later) and `THIRD_PARTY_NOTICES.md`.

## 7. Footage and captures
- **Gameplay recordings of the original game** by the project lead.
- **Captures of the original game** on test machines: reference maps, menus, fidelity recordings S-01..S-93.
