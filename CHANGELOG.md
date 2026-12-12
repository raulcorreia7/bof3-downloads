# Changelog

## 0.1.0-rc.1 · 2026-12-13

### Classic

- Standalone desktop edition with public C++23 sources, fixed 4:3 output, standard controls and memory cards.
- Accepts the US CUE, raw Mode 2 data track or a complete extracted disc directory.
- Linux x64 now runs on baseline CPUs. Older previews could fail before startup on older systems.

### Enhanced

- Title-screen Settings, keyboard and mouse navigation, separate render and simulation metrics, and optional translation catalogs with bitmap font fallback.
- Vanilla, Vanilla+, Enhanced and Steam Deck presets. Try opt-in motion smoothing for continuous field scrolling. Unmatched geometry and camera cuts keep normal frame timing.
- Adaptive audio buffering, a switchable 8 kHz filter and smoother recovery after buffering faults.
- Per-pack mod toggles, multiple independent Luau scripts, optional profiles and UI themes. Manual state files record a companion mod list and seed.

### Scope

- Desktop x64 for Linux and Windows, plus ARM64 Android test builds. Windows validation used Wine. Android uses a separate integration build and disposable signing keys.
- Use your own US disc. Full campaign coverage, physical-device performance and every wide camera are still under test. Widescreen can expose map edges. Use 4:3 in affected scenes.
- The optional Linux RetroAchievements probe in Enhanced is offline only. It cannot unlock achievements or submit scores.
