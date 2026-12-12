# Breath of Fire III desktop downloads

[Download Classic and Enhanced](https://github.com/raulcorreia7/bof3-downloads/releases) · [Changes](CHANGELOG.md) · [Classic source](https://github.com/raulcorreia7/bof3-classic)

Bring your own US PlayStation disc image (SLUS-00422). These downloads contain no game disc,
music, movies or saves. This is an unofficial fan project. Breath of Fire III belongs to Capcom.

| Edition | Choose it for |
| --- | --- |
| **Classic** | A small native port with the original 4:3 presentation, gamepad or keyboard input and memory cards. |
| **Enhanced** | Configurable graphics, an in-game overlay, quality-of-life options and [optional PK4 mods](https://github.com/raulcorreia7/bof3-mods/releases). |

## Desktop

1. Download one archive from Releases. Choose the Windows x64 ZIP or Linux x64 tar.gz. GitHub's automatic source archives here contain release documentation only.
2. Extract into a fresh folder. Keep the CUE file together with both BIN tracks.
3. Launch with the CUE path. For example, on Linux run `./bof3-classic "/games/BOF3/game.cue"` or `./bof3-enhanced "/games/BOF3/game.cue"`. On Windows use the corresponding `.exe`.
4. Save on a separate memory card when trying a new version. Back up your cards before switching versions or enabling gameplay mods.

RC1 requires Vulkan. Linux x64 targets baseline x86-64 and glibc 2.38 or newer. Enhanced also needs zlib. A baseline CPU does not guarantee a compatible graphics driver.

Enhanced adds **Settings** below New Game and Load Game. Choose **Display → Look Preset** for Vanilla, Vanilla+, Enhanced or Steam Deck. Pick Message Speed under Game. Open **Game → Mods** to toggle trusted packs. See the included guides for controls, settings, localization and scripting.

## Android tests

The ARM64 test APKs use Android 7 (API 24) or newer, Vulkan and a temporary test signature. Select the local folder containing the verified US CUE and both tracks. Each edition imports its own copy. These are development builds. A different signing key can require uninstalling an earlier build, which deletes its private saves and imported data. Back up first.

## Verification

Each release includes SHA-256 checksums. On Linux run `sha256sum -c SHA256SUMS.txt --ignore-missing` in the download folder. On Windows use `Get-FileHash -Algorithm SHA256` with the downloaded filename and compare the result. Keep the included notices with the binaries.
