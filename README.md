# Breath of Fire III downloads

Native PC and Android ports of *Breath of Fire III*, plus the tools and mod packs around them. You
need your own US PlayStation disc image (`SLUS-00422`). This unofficial fan project ships no disc
data, music, movies, or saves. *Breath of Fire* is a trademark of Capcom.

## Quick start

1. Download **Enhanced** (recommended) or **Classic** for your system from the table below.
2. Extract the archive and start `bof3-launcher` (Enhanced) or `bof3-classic` (Classic). Point it at
   your disc: a `.cue` sheet with its `.bin` tracks, a single `.bin` or `.iso`, or a folder
   extracted from the disc.
3. Play.

## Previews

Browse before/after captures and UI previews in
[bof3-previews](https://raulcorreia7.github.io/bof3-previews/):

- [Modern Assets Wave 4](https://raulcorreia7.github.io/bof3-previews/?view=tracks&track=modern-assets)
- [OpenBOF3 v1.4.1](https://raulcorreia7.github.io/bof3-previews/?view=tracks&track=openbof3-v141-production-hardening)
- [Mods manager and live preview UI](https://raulcorreia7.github.io/bof3-previews/?view=tracks&track=mods-ui)

## Pick an edition

| Edition      | What you get                                                                                          | Platforms                                                | Download                                                              |
| ------------ | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------- |
| **Enhanced** | Widescreen, sharper rendering, a settings overlay, quality-of-life options, a mod store, 13 menu languages | Linux x64, Windows x64, macOS Apple Silicon, Android arm64-v8a | [Latest release](https://github.com/raulcorreia7/bof3-enhanced/releases/latest) |
| **Classic**  | A faithful 1:1 port with the original 4:3 picture and rules                                           | Linux x64, Windows x64, macOS Apple Silicon, Android arm64-v8a | [Latest release](https://github.com/raulcorreia7/bof3-classic/releases/latest)  |

Every release lists its archives, a `SHA256SUMS.txt` file and the changes since the last version.
Check a download with `sha256sum --check --ignore-missing SHA256SUMS.txt`.

- **Linux and Steam Deck:** extract the `.tar.gz` and keep `game.so` beside the executable.
- **Windows:** extract the whole `.zip` into one folder. No extra runtime install is needed.
- **macOS:** extract the `.tar.gz` and start the launcher or executable from the folder.
- **Android:** install the `*-arm64-v8a-test.apk`. It is signed with a test key, so it installs
  directly. The `-unsigned.apk` is for people who sign their own builds. Back up your saves before
  uninstalling.

## Classic or Enhanced

| Feature       | Classic                            | Enhanced                                                                       |
| ------------- | ---------------------------------- | ------------------------------------------------------------------------------ |
| Picture       | Original 4:3 PlayStation rendering | Monitor-native resolution, widescreen, filters and optional lighting           |
| Settings      | Minimal config file                | Full in-game overlay with search, button remapping and quality-of-life options |
| Mods          | None                               | `.pk4` packs, Luau scripts and a built-in mod store                            |
| Menu language | English                            | 13 languages, selectable in the overlay                                        |

Release builds leave out save states, rewind, suspend and crash backup. Use memory cards to keep
your progress.

## More from the project

| Project                                                      | What it does                                                            | Download                                                                             |
| ------------------------------------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [Mod packs](https://github.com/raulcorreia7/bof3-modpacks)   | Menu languages, brightmaps and the widescreen HUD for Enhanced          | [Latest release](https://github.com/raulcorreia7/bof3-modpacks/releases/latest)      |
| [Mod releases](https://github.com/raulcorreia7/bof3-mods)    | The catalog behind Enhanced's mod store, with script packs              | [Latest release](https://github.com/raulcorreia7/bof3-mods/releases/latest)          |
| [Tools](https://github.com/raulcorreia7/bof3-tools)          | Headless Axum Studio server (`bof3-edit`), WebAssembly modpack cookers, and disc/archive CLI (`bof3`) | [Latest release](https://github.com/raulcorreia7/bof3-tools/releases/latest) |
| [Music Player](https://github.com/raulcorreia7/bof3-player)  | Play and export the game's music from your own disc                     | [Latest release](https://github.com/raulcorreia7/bof3-player/releases/latest)        |
| [OpenBOF3](https://github.com/raulcorreia7/openbof3)         | Clean-room C++23 engine refactor (`v1.2.0`, Linux x64 build)            | [Latest release](https://github.com/raulcorreia7/openbof3/releases/latest)           |
| [Decompilation](https://github.com/raulcorreia7/bof3-decomp) | Matching C source for the retail game                                   | Source only                                                                          |
| [Previews](https://raulcorreia7.github.io/bof3-previews/)    | Unified before/after previews, browser Studio workbench, and WebAssembly launcher                     | [View online](https://raulcorreia7.github.io/bof3-previews/)                 |
| [Wiki](https://raulcorreia7.github.io/bof3-wiki/)            | File formats, guides and specifications                                 | [Read online](https://raulcorreia7.github.io/bof3-wiki/)                             |
| [Status](https://raulcorreia7.github.io/bof3-status/)        | Live decompilation progress                                             | [Read online](https://raulcorreia7.github.io/bof3-status/)                           |

Tools and Music Player ship for Linux x64, Windows x64 and macOS Apple Silicon.

This repository is the downloads and links hub. Each project repository owns its binaries and
release notes. Older binary releases here are kept as historical downloads.

This is a links-only repository: no build, no lockfile, and no files outside the clone. Changed
links and prose are reviewed before merge.

## Provenance

This project and the underlying [bof3-decomp](https://github.com/raulcorreia7/bof3-decomp)
decompilation started over from a clean slate and contain no code from `loopyd`. Earlier work by
`loopyd` prior to that restart was limited in scope, consisting mainly of an EMI extractor
(`emi-ex`) alongside early code that required continuous cleanup and removal rather than being
carried forward.

Separately, [loopyd/bof3-decompilation](https://github.com/loopyd/bof3-decompilation) is an
unauthorized external project published from a snapshot of private `rebof3-simple` work (its
earliest 324 commits from April to July 2026 are authored by `raulcorreia7`) without permission. A
pull request to remove that private infrastructure
([loopyd/bof3-decompilation#2](https://github.com/loopyd/bof3-decompilation/pull/2)) was closed
without being merged. That repository is unaffiliated with this project.

## License

All first-party source and documentation use CC0-1.0; see
[LICENSE](LICENSE).

[Contributor workflow and engineering rules](CONTRIBUTING.md) · [Agent guide](AGENTS.md)
