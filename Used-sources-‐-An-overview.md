Here's the overview, built from `origin/main` (80637a8f) plus the off-repo reference folder `E:/Claude/eawr-reference`. The project's first commit is dated 2026-09-20.

## 1. Original game and debug build
| Source | Used for |
|---|---|
| **Retail FoC/EaW (Steam)**: MEG, XML, Lua, ALO/ALA, TED, MTD, textures, audio | Data loaders, inventories, reference maps. Each player supplies their own install; nothing is redistributed. An unpacked research copy is in `eawr-reference/foc-data`. |
| **FoC debug build `StarWarsI.exe` + PDB** (the Steam debug build) | Main behaviour source: Ghidra research, console commands, logs, fidelity recordings. Installed on the GTX rig and PWL12. |
| **Community guide to the debug executable** (shared by you on 09-28) | Console commands, log files and hotkeys. Kept local only, never committed. |
| **Retail `StarWarsG.exe`** | Font extraction (local only); target for original-game captures. |
| **Petroglyph's published FoC shader source** (`foc_shaders.zip`) | Shader translation reference; not committed. |
| **Petroglyph EaW Terrain Editor** | Two research launches for numeric ranges. |
| **GlyphX-Reference** (AlamoEngine-Tools) | Engine reference, used for documentation only and never committed. |

## 2. Reverse-engineering tooling
- **Ghidra**, both headless and interactive through **GhidrAssist MCP**.
- **eaw-lua-debugger** by Andrew Fullard (MIT, pinned commit): the client for the debug build's `luadebug`.
- **Airtest**: drives the menus for retail captures on the rig.
- **Your earlier repo `EmpireAtWar-MultiThreaded`**: the behaviour recorder used for recordings S-10..S-19.

## 3. Community docs and guides
- **evilbobthebob, "Advanced Modding – Empire at War AI"** (Steam guide): tactical AI notes.
- **Focumentation wiki** (Fandom, CC BY-SA): 154 pages cross-checked and paraphrased in `docs/research/focumentation/` (#2163–#2171).
- Listed as leads only and not actually used: Drieck's petrolution AI guide, the modtools.petrolution.net editors, DataMiner, the ModDB tools, the Blender ALAMO plugin, the alo-viewer forks. **eaw-doc-pages** is cloned locally, but I found nothing that cites it.
- Microsoft D3D9 docs, the Godot docs, the LuaJIT docs, and the FFmpeg/Bink licence pages.

## 4. Format specs and schemas
- **eaw-schema** (AlamoEngine-Tools, MIT): the XML tag inventory and classification. A draft upstream contribution is ready and waiting for your sign-off on #567.
- ALO/ALA/MEG/MTD/TED layouts were taken from the tools in section 5, then checked against retail data.

## 5. Community tools and projects
| Project | Licence | Used for |
|---|---|---|
| **alo-viewer** (AlamoEngine-Tools) | MIT | Code derived from it: MEG reader, ALO/ALA readers, particles, SH lighting |
| **pg-starwarsgame-lsp** ("EAW Editor") | MIT | XML variant resolution, MTD layout, VFS patch order, Lua-debugger wire tests |
| **PetroglyphTools** | MIT | Cross-checking MTD records |
| **Remake 4.0, Republic at War, Fall of the Republic (EaWX)** and other Workshop mods | — | Mod-compatibility corpus (only counts and inventories recorded) and the Remake feasibility study |
| **OpenEAW** | — | A survey was planned, but no output was found and nothing references it |
| **godot-ai** MCP add-on | MIT | Editor tooling only |

## 6. Third-party code libraries
- **Vendored:** Lua 5.0.2 (one patch), EnTT 3.15.0, pugixml 1.15. All MIT.
- **Downloaded at build time:** Godot 4.7.2 and godot-cpp 10.0.0. Both MIT.
- **Build/CI only, not shipped:** glslang, SPIRV-Tools, Mesa lavapipe, sccache/ccache, gitleaks, CMake, Ninja, Python and pytest packages.
- **Deliberately not shipped:** FFmpeg and Bink. The player converts the HUD movies with their own FFmpeg.
- **Attribution:** `LICENSE` (MIT) and `THIRD_PARTY_NOTICES.md`. There's no CREDITS file yet.

## 7. Footage and captures
- **Your recordings**, in `eawr-reference/owner-footage`: daily folders from 09-27 to 10-12.
- **Rig captures of retail FoC:** reference maps, menus, fidelity recordings S-01..S-93, and the 10-07 capture set.
