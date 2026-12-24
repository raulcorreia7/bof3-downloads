# Changelog

All notable changes to the BOF3 downloads hub are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Current product downloads are listed
in `README.md` and published by each product repository; older binary assets remain on this
repository's historical releases.

## [Unreleased]

### Changed

- Updated the downloads hub for these releases:
  - Enhanced [v0.6.0](https://github.com/raulcorreia7/bof3-enhanced/releases/tag/v0.6.0): canonical
    schema v2 settings, look and atmosphere presets, frame-limit pacing, selectable 4× texture
    packs, MMPX-only upscaling, haptics and async SPU worker.
  - Classic [v0.4.3](https://github.com/raulcorreia7/bof3-classic/releases/tag/v0.4.3): GCC release
    builds keep decompiled overlay array-bounds diagnostics as warnings.
  - Mod Packs [v0.3.0](https://github.com/raulcorreia7/bof3-mods/releases/tag/v0.3.0): nine script
    packs, the 4× texture pack builder, canonical remaster profiles, theme and language bundles.
  - Tools [v1.3.0](https://github.com/raulcorreia7/bof3-tools/releases/tag/v1.3.0) updates the shared
    player dependencies to 0.1.6.
  - Music Player [v0.1.6](https://github.com/raulcorreia7/bof3-player/releases/tag/v0.1.6): CI and
    documentation updates with no player or library behavior changes.
- Rewrote `README.md` around a three-step quick start and `releases/latest` links, so it no longer
  needs a version bump for every release. It now covers Linux x64, Windows x64, macOS Apple
  Silicon and Android arm64-v8a for Enhanced and Classic, and adds the Mod packs, Mod releases,
  Tools, Music Player, OpenBOF3, Wiki and Status projects.
- Decompilation is source-only and has no tagged GitHub release.

## [0.1.0] - 2026-12-13

### Added

- First stable Classic release: desktop archives for Linux x64 and ARM64, macOS 15+ on Intel and
  Apple Silicon, and Windows x64. Built from
  [Classic `1c2715d`](https://github.com/raulcorreia7/bof3-classic/tree/1c2715d9852eb8a3f8a127200c9740b5f9cec7d9)
  with bumped pins (decomp `2d653ef`, SDL 3.4.22, minicoro `02dad0f`; PsyZ unchanged at its newest
  revision). The binary reports version `0.1.0`.
- Includes every 0.1.0-rc.2 Classic change below. This release has no Android APK; Enhanced stays
  on 0.1.0-rc.2.

## [0.1.0-rc.2] - 2026-12-13

### Added

- Classic adds Linux ARM64 and macOS 15+ for Intel and Apple Silicon alongside Linux x64 and
  Windows x64.
- Classic desktop tries Vulkan first, then an experimental software renderer if Vulkan cannot
  start. Select `BOF3_RENDERER=software` to force CPU drawing. Interlace, shading and timing can
  differ from the console.
- Linux x64 and Windows x64 add **Game → Mod Store**. Refresh the official catalog or configure up
  to four trusted HTTPS stores. Confirm downloads and enable each pack separately. Manual offline
  installation remains available.
- **Game → Language** switches 337 menu strings offline. Choose English, European or Brazilian
  Portuguese, Spanish, French, German, Italian, Polish, Russian, Japanese, Korean, Simplified
  Chinese or Traditional Chinese. Some actions, diagnostics and mod descriptions remain in English.
  Original game dialogue is unchanged.
- Under **Game → Game Fixes**, opt in to corrected desert notes or preserve gear when cancelling a
  queued battle item after changing equipment. Under **Game → Gameplay**, choose original rolls or
  PCG Mix. Save states remember the roll mode.
- Set Controller Vibration above zero for party damage feedback. Use the wheel to adjust radial
  settings or return to center to cancel. Confirmation prompts reflect the available actions.
- The included guides separate playing, creating a first PK4, translating menus and scripting
  events.

### Changed

- Shortened the silent loading pause between the logo and intro. For the original desktop timing,
  set `BOF3_RETAIL_TITLE_TIMING=1` in Classic or turn off Faster Title Load in Enhanced.
- Reduced repeated archive reads, file seeks and the CPU cost of snapshot checksums. The desktop
  store uses libcurl. Linux needs libcurl 7.85 or newer. Windows includes it.
- Manual save states warn when a companion pack list belongs to another snapshot. Empty mod lists
  show only the Back hint.
- Desktop sources and build checks are in
  [Classic](https://github.com/raulcorreia7/bof3-classic).
- Both Android ARM64 test APKs require API 24+ and Vulkan. Test signatures change across builds.
  Back up saves before uninstalling. These apps use the Android integration path without the
  desktop store or CPU renderer.
- Enhanced desktop needs Vulkan. Linux x64 targets baseline CPU instructions and glibc 2.38+.
  Windows Enhanced was tested under Wine. Classic's hosted builds check startup and packaging.
  Physical hardware and full campaign validation remain open.
- Only menu languages are included with Enhanced. Bring your own US disc and install any gameplay
  or graphics packs separately. RetroAchievements remains an offline probe. Use 4:3 if a wide scene
  exposes map edges.

### Fixed

- Fixed a crash when the camp diary fills the entire memory-card title field.
- Fixed a Windows crash when the background logger shut down.

## [0.1.0-rc.1] - 2026-12-13

### Added

- Classic standalone desktop edition with public C++23 sources, fixed 4:3 output, standard
  controls and memory cards.
- Classic accepts the US CUE, raw Mode 2 data track or a complete extracted disc sequence.
- Linux x64 now runs on baseline CPUs. Older previews could fail before startup on older systems.
- Enhanced title-screen Settings, keyboard and mouse navigation, separate render and simulation
  metrics, and optional translation catalogs with bitmap font fallback.
- Vanilla, Vanilla+, Enhanced and Steam Deck presets. Try opt-in motion smoothing for continuous
  field scrolling. Unmatched geometry and camera cuts keep normal frame timing.
- Adaptive audio buffering, a switchable 8 kHz filter and smoother recovery after buffering faults.
- Per-pack mod toggles, multiple independent Luau scripts, optional profiles and UI themes. Manual
  state files record a companion mod list and seed.

### Changed

- Desktop x64 for Linux and Windows, plus ARM64 Android test builds. Windows validation used Wine.
  Android uses a separate integration build and disposable signing keys.
- Use your own US disc. Full campaign coverage, physical-device performance and every wide camera
  are still under test. Widescreen can expose map edges. Use 4:3 in affected scenes.
- The optional Linux RetroAchievements probe in Enhanced is offline only. It cannot unlock
  achievements or submit scores.
