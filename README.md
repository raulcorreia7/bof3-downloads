# Breath of Fire III — Native Downloads

Bring your own US PlayStation disc image (`SLUS-00422`). This unofficial fan project ships no disc data, music, movies, or saves. *Breath of Fire III* is a trademark of Capcom.

## Pick an edition

| Project | Latest Release | Description |
| --- | --- | --- |
| **Enhanced** | [v0.6.0](https://github.com/raulcorreia7/bof3-enhanced/releases/latest) | Native port (Linux x64/arm64, macOS x64/arm64, Windows x64) with in-game overlay, widescreen, high-res rendering, QoL/cheats, built-in GitHub Mod Store, Luau mods, optional 13-language pack from the Mods release, and optional lighting/filters |
| **Classic** | [v0.4.3](https://github.com/raulcorreia7/bof3-classic/releases/latest) | Minimal 1:1 faithful PlayStation port (Linux x64/arm64, macOS x64/arm64, Windows x64) with Vulkan and SIMD software rendering |
| **Mods** | [v0.3.0](https://github.com/raulcorreia7/bof3-mods/releases/latest) | Optional `.pk4` packs (nine Luau script packs, theme and language bundles, and the Remaster kit) for Enhanced |
| **Save Editor & CLI** | [v1.3.0](https://github.com/raulcorreia7/bof3-tools/releases/latest) | Memory card save editor (`bof3-edit`) and disc/archive CLI (`bof3`) |
| **Music Player** | [v0.1.6](https://github.com/raulcorreia7/bof3-player/releases/latest) | CLI, terminal (`bof3player-tui`), and desktop (`bof3player-gui`) audio player |
| **Decompilation** | [Source](https://github.com/raulcorreia7/bof3-decomp) | Matching C source code (`SLUS-00422`); build from source |

This repository is the downloads and links hub. Each product repository owns its binaries and
release notes; older binary releases on this repository are kept as historical downloads.

## Quick Start

### Linux (x64 / arm64, Steam Deck / SteamOS)

1. Download the `.tar.gz` archive for **Enhanced** or **Classic** from its release page (`bof3-enhanced-<version>-linux-x64.tar.gz`, `bof3-enhanced-<version>-linux-arm64.tar.gz`, or the matching `bof3-classic-...` archive) and verify `SHA256SUMS.txt`.
2. Extract the archive and keep `game.so` beside the executable.
3. Run `./bof3-enhanced /path/to/SLUS-00422.cue` (or `./bof3-classic /path/to/SLUS-00422.cue`).

### Windows (x64)

1. Download the `.zip` archive (`bof3-enhanced-<version>-windows-x64.zip` or `bof3-classic-<version>-windows-x64.zip`) and verify `SHA256SUMS.txt`.
2. Extract all files to a folder (the C/C++ runtime is linked statically; no extra runtime install is required).
3. Launch `bof3-enhanced.exe` or `bof3-classic.exe` and point it at your US `.cue` / `.bin` disc image (or extracted disc folder).

### macOS (Apple Silicon / Intel)

1. Download `bof3-enhanced-<version>-macos-arm64.tar.gz` or `bof3-enhanced-<version>-macos-x64.tar.gz` (or the matching `bof3-classic-...` archive) and verify `SHA256SUMS.txt`.
2. Extract the archive and run `./bof3-classic` or `./bof3-enhanced` with `/path/to/SLUS-00422.cue` as the argument.

## Classic vs. Enhanced

| Feature | Classic | Enhanced |
| --- | --- | --- |
| Presentation | Original 4:3 PS1 rendering | Auto monitor-native resolution, widescreen, shaders, optional FSR1 & Radiance Cascades GI |
| Renderer | Vulkan + SIMD software fallback | Vulkan + SIMD software fallback |
| In-game UI | Minimal config file | Full overlay menu, search, remapping, QoL & cheats |
| Mods & Languages | None (1:1 faithful) | Optional `.pk4` packs & Luau v1 scripts; optional 13-language pack from the Mods release (older 397-string menu catalog; new 0.6 settings may fall back to English) |

Release builds do not include save states, rewind, suspend or crash backup; use memory cards to keep progress.

## Source & License

All first-party source and documentation use the MIT + NO CLAUDE License (MITNC-1.0); see [LICENSE](LICENSE).

- [bof3-enhanced](https://github.com/raulcorreia7/bof3-enhanced)
- [bof3-classic](https://github.com/raulcorreia7/bof3-classic)
- [bof3-decomp](https://github.com/raulcorreia7/bof3-decomp)
- [bof3-tools](https://github.com/raulcorreia7/bof3-tools)
- [bof3-player](https://github.com/raulcorreia7/bof3-player)
- [bof3-mods](https://github.com/raulcorreia7/bof3-mods)

[Contributor workflow and engineering rules](CONTRIBUTING.md) · [Agent guide](AGENTS.md)
