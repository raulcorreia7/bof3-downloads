# Breath of Fire III — Native Downloads

Bring your own US PlayStation disc image (`SLUS-00422`). This unofficial fan project ships no disc data, music, movies, or saves. *Breath of Fire III* is a trademark of Capcom.

## Latest Releases

| Project | Latest Release | Description |
| --- | --- | --- |
| **Enhanced** | [v0.2.0](https://github.com/raulcorreia7/bof3-enhanced/releases/latest) | Native port with in-game overlay, widescreen, high-res rendering, QoL/cheats, Luau mods, 13 menu languages, and optional lighting/filters |
| **Classic** | [v0.2.0](https://github.com/raulcorreia7/bof3-classic/releases/latest) | Minimal 1:1 faithful PlayStation port with Vulkan and SIMD software rendering |
| **Mods** | [v0.2.0](https://github.com/raulcorreia7/bof3-mods/releases/latest) | Optional `.pk4` packs (Luau gameplay mods, overlay themes, and standalone languages) for Enhanced |
| **Save Editor & CLI** | [v1.1.0](https://github.com/raulcorreia7/bof3-tools/releases/latest) | Memory card save editor (`bof3-edit`) and disc/archive CLI (`bof3`) |
| **Music Player** | [v0.1.5](https://github.com/raulcorreia7/bof3-player/releases/latest) | CLI, terminal (`bof3player-tui`), and desktop (`bof3player-gui`) audio player |
| **Decompilation** | [v0.2.0](https://github.com/raulcorreia7/bof3-decomp/releases/latest) | Matching C source code (`SLUS-00422`) |

## Quick Start

### Linux x64 (glibc >= 2.31 / Steam Deck / SteamOS)

1. Download the `.tar.gz` archive for **Enhanced** or **Classic** from its release page and verify `SHA256SUMS`.
2. Extract the archive and keep `game.so` (and `game_widescreen.so` / `languages/` for Enhanced) beside the executable.
3. Run `./bof3-enhanced /path/to/SLUS-00422.cue` (or `./bof3-classic /path/to/SLUS-00422.cue`).

### Windows (x64 / x86)

1. Download the `.zip` archive (`windows-x64.zip` or `windows-x86.zip`) and verify `SHA256SUMS`.
2. Extract all files to a folder (static MSVC runtime — no extra VC++ redistributable required).
3. Launch `bof3-enhanced.exe` or `bof3-classic.exe` and point it at your US `.cue` / `.bin` disc image (or extracted disc folder).

## Classic vs. Enhanced

| Feature | Classic | Enhanced |
| --- | --- | --- |
| Presentation | Original 4:3 PS1 rendering | Auto monitor-native resolution, widescreen, shaders, optional FSR1 & Radiance Cascades GI |
| Renderer | Vulkan + SIMD software fallback | Vulkan + SIMD software fallback |
| In-game UI | Minimal config file | Full overlay menu, search, remapping, save states, rewind, QoL & cheats |
| Mods & Languages | None (1:1 faithful) | Bundled `languages.pk4` (13 languages) + optional `.pk4` packs & Luau v1 scripts |

## Source & License

- [bof3-enhanced](https://github.com/raulcorreia7/bof3-enhanced)
- [bof3-classic](https://github.com/raulcorreia7/bof3-classic)
- [bof3-decomp](https://github.com/raulcorreia7/bof3-decomp)
- [bof3-tools](https://github.com/raulcorreia7/bof3-tools)
- [bof3-player](https://github.com/raulcorreia7/bof3-player)
- [bof3-mods](https://github.com/raulcorreia7/bof3-mods)
