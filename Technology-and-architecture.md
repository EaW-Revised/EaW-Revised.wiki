# Technology and architecture

## Tech stack

| Area | Choice |
| --- | --- |
| Language | C++20. The core (`src/`, `include/`) has no engine, renderer or OS dependency. |
| Build | CMake 3.25+ with presets; warnings are errors in project code. |
| Compilers | MSVC and clang-cl (Visual Studio 2022) on Windows; GCC 14 and Clang 18 on Linux. |
| Presentation | [Godot 4.7.2](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/architecture-decisions.md#adr-011-godot-presentation) through a C++ GDExtension (godot-cpp 10.0.0). The viewer drives the RenderingServer directly; simulation entities are not scene nodes. |
| Renderer | Godot Forward+ (Vulkan, D3D12 as fallback). Material adapters reproduce the retail Direct3D 9 effects and keep their gamma-space "stored value" colour maths ([rendering](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/rendering.md)). |
| Simulation storage | [EnTT](https://github.com/EaW-Revised/EaW-Revised/blob/main/third_party/entt) 3.15 as private component storage behind stable entity IDs. |
| Data | [pugixml](https://github.com/EaW-Revised/EaW-Revised/blob/main/third_party/pugixml) for the game's XML; own loaders for MEG, ALO/ALA, TED and textures ([asset formats](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/asset-formats.md)). |
| Scripting | Upstream [Lua 5.0.2](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/lua-runtime.md), the version the game uses. Authoritative gameplay scripts run on a [soft-float binary64](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/lua-numeric-profile.md) numeric backend: IEEE doubles computed with integer-only code, so results do not depend on the CPU. |
| Shader tooling | glslang and SPIRV-Tools for the local [shader translation](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/shaders.md) route; its outputs stay on the user's machine. |
| Tooling | Python 3.8+ for test drivers, comparers and inventories; PowerShell 7 for Windows scripts. |
| CI | GitHub Actions ([workflow](https://github.com/EaW-Revised/EaW-Revised/blob/main/.github/workflows/ci.yml)). |

### Platforms

| | Windows x64 | Linux x64 | Linux ARM64 |
| --- | --- | --- | --- |
| Core build and tests in CI | clang-cl | GCC 14, Clang 18 | GCC 14 on a native ARM runner (manual dispatch only) |
| Replay and evidence comparison | Yes | Yes | Yes |
| Viewer | GPU hosts and development machines; the Windows player release | Forward+ software render (Mesa lavapipe) in CI; the Linux player release | — |

CI presets: `windows-clang`, `linux-x64-gcc`, `linux-x64-clang` and `linux-arm64-gcc`; the
others (MSVC, Ninja, online and land variants) are listed in `CMakePresets.json` ([build](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/build.md)).

## Techniques

**Deterministic lockstep simulation.** Authoritative state uses checked signed 64-bit
Q24 fixed point with nearest-even rounding and no float fallback
([fixed point](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/fixed-point.md)). The simulation is compiled under a
[boundary check](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/build.md#simulation-boundary) that rejects floating-point types and
engine or OS includes. Headless replay hashes are the cross-platform determinism oracle:
CI compares per-tick hashes from every built target (the three x64 presets, plus ARM64
when dispatched)
([replay format](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/replay-format.md)).

**Multithreaded, but identical for any worker count.** Per-entity work runs in named
phases over 64 fixed partitions on a persistent worker pool. Workers read immutable
copies and write disjoint staging slots; one ordered serial commit changes state.
The partitioning does not depend on the thread count, so 1, 2, 4, 8 or all
hardware threads give the same hashes. The [phase map](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/simulation.md#workers-and-the-phase-map)
lists every step and why the few serial ones are serial.

**Deterministic Lua.** The authoritative [Lua sandbox](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/lua-sandbox.md) fixes
iteration order, script time and random streams, and schedules scripts per tick, so
scripts can take part in lockstep. Numbers stay IEEE binary64 as in the original and
convert to Q24 with defined rounding at the simulation boundary.

**Clean-room reimplementation.** Original behaviour is established by observing the
running game on a dedicated test machine (screen captures and behaviour traces) and by
studying the Steam release's debug build and published reference material. Findings are
written as plain-language [behaviour notes](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/behaviour/README.md) with test cases,
and code is written from those notes, not translated from the original
([clean-room rule](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/clean-room.md)). The repository contains no original
code, assets or shader source.

**Fidelity testing.** Visual work is judged by eye against screenshots of the original
game taken on the test rig (original captures).
Gameplay work is checked with scenario [traces](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/traces.md): the same scripted
situation is recorded in the original and in the remake, and `tools/compare_traces.py`
compares them frame by frame within stated tolerances.

**Data-driven mod compatibility.** All runtime I/O goes through a case-insensitive
[virtual file system](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/vfs.md) that layers mods over the expansion over the base
game, with loose files overriding archives. Original XML tag names and Lua
API names keep their meaning; extensions are additive, and unsupported features are
reported rather than guessed ([XML model](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/xml-model.md)).

## Architecture

```mermaid
flowchart LR
    subgraph install["Your installation"]
        game["FoC / EaW game data"]
        mods["Mods: XML, Lua, art"]
    end
    game --> vfs
    mods --> vfs
    vfs["VFS<br/>src/vfs"] --> data["Data and assets<br/>src/data, src/assets,<br/>src/units, src/scene"]
    data --> sim["Deterministic simulation<br/>Q24, partitioned phases<br/>src/sim, src/skirmish"]
    script["Lua host and sandbox<br/>src/script"] -.-> sim
    sim -- "immutable snapshots" --> pres["Presentation adapters<br/>src/presentation"]
    data --> pres
    pres --> viewer["Godot 4.7.2 viewer<br/>apps/viewer"]
    subgraph tooling["Tooling, off the runtime path"]
        headless["sim_headless and scanners<br/>apps/"]
        compare["Replay, trace and<br/>evidence comparers"]
    end
```

Immutable snapshots are the only path from the simulation to the renderer. Godot types
and floating-point presentation state never enter authoritative state
([architecture decisions](https://github.com/EaW-Revised/EaW-Revised/blob/main/docs/architecture-decisions.md)).
