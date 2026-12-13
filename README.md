# Breath of Fire III | Native downloads

[**Download a build**](https://github.com/raulcorreia7/bof3-downloads/releases) · [What's new](CHANGELOG.md) · [Optional mods](https://github.com/raulcorreia7/bof3-mods) · [Classic source](https://github.com/raulcorreia7/bof3-classic)

Bring your own US PlayStation disc image (`SLUS-00422`). This unofficial fan project ships no disc,
music, movies or saves. Breath of Fire III belongs to Capcom.

## Pick an edition

| | Classic | Enhanced |
| --- | --- | --- |
| Picture | Original 4:3 presentation | Presets, widescreen, sharpening and optional motion smoothing |
| Setup | Keyboard or gamepad, memory cards | In-game settings, control remapping and quality-of-life options |
| Graphics | Vulkan with experimental software fallback in 0.1.0 | Vulkan required |
| Mods | Base game | Optional PK4 packs, scripts and overlay translations |

### 0.1.0 availability

| System | Classic | Enhanced |
| --- | --- | --- |
| Linux x64 | Desktop | Desktop (0.1.0-rc.2) |
| Windows x64 | Desktop | Desktop (0.1.0-rc.2) |
| Linux ARM64 | Desktop | — |
| macOS 15+ on Apple Silicon or Intel | Desktop | — |
| Android 7+ ARM64 with Vulkan | — | Test APK (0.1.0-rc.2) |

The 0.1.0 release is Classic-only and contains desktop binaries only. Enhanced remains at 0.1.0-rc.2.

Classic's macOS archives contain command-line builds without Developer ID notarization. Choose `macos-arm64` for Apple Silicon
or `macos-x64` for Intel. Hardware playtesting is still in progress.

## Start playing

1. On the [Releases page](https://github.com/raulcorreia7/bof3-downloads/releases), expand **Assets** and choose the archive for your edition, system and processor. The automatic source archives here contain release notes and guides.
2. Extract into a fresh folder. Keep your CUE file together with both BIN tracks. Back up existing memory cards before testing a new version.
3. Launch Enhanced and drop the CUE into the disc prompt. For Classic, pass the path on the command line or put a single CUE with its tracks next to the executable.

<details>
<summary>Launch examples for desktop</summary>

From the extracted folder, substitute the actual path to your CUE. Choose one line.

**Linux or macOS**, where available

```sh
./bof3-classic "/games/BOF3/game.cue"
./bof3-enhanced "/games/BOF3/game.cue"
```

**Windows PowerShell**

```powershell
.\bof3-classic.exe "D:\Games\BOF3\game.cue"
.\bof3-enhanced.exe "D:\Games\BOF3\game.cue"
```

</details>

## Controls and settings

| In Classic | Keyboard |
| --- | --- |
| Move | Arrow keys |
| Cross, Circle, Square, Triangle | Z, X, A, S |
| L1, R1, L2, R2 | Q, W, 1, 2 |
| Start, Select | Enter, Backspace |
| Fullscreen, quit | F11, Escape |

In Enhanced, choose **Settings** on the title screen, press **Escape** during play, or click both controller sticks together. Move with the arrows or D-pad. Press **Enter** to select and **Escape** to go back.

- **Game → Language** follows the system by default. Switch any time. Keep `languages/` beside Enhanced. These menus work offline.
- **Game → Game Fixes** offers two optional changes for desert directions and gear lost on battle cancellation. Both start off.
- **Controls → Controller Vibration** adds a pulse when the party loses HP during battle. Increase the strength from zero to try it.
- **Display → Look Preset** offers Vanilla, Vanilla+, Enhanced and Steam Deck. Return to 4:3 if a wide camera reveals map edges.
- **Game → Message Speed** changes how quickly dialogue appears.
- **Game → Mod Store** in RC2 downloads [optional packs](https://github.com/raulcorreia7/bof3-mods). Open **Game → Mods** to enable them. Keep modded saves separate.
- Read the included guide for save folders, controller bindings and recovery steps. Set `BOF3_SAVE_DIR` to choose a different save folder.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Linux reports a CPU ISA error | Extract the current x64 build into a fresh folder. Older previews required newer CPU instructions. The x64 Linux releases target baseline x86-64 and glibc 2.38 or newer. |
| Graphics fail at startup | Update the Vulkan driver. In Classic RC2, try `BOF3_RENDERER=software`. The [Classic guide](https://github.com/raulcorreia7/bof3-classic#choose-a-renderer) includes examples. |
| Mod Store cannot refresh | Check your connection. Linux Enhanced needs libcurl 7.85+ with HTTPS support. You can also install trusted PK4s manually. |
| A save reports a different mod list | Keep its matching `.mods` file with it. Restore the original selection before continuing. |

### Android test builds

The release includes separate ARM64 test APKs for Android 7 (API 24) or newer with Vulkan. Select the local folder containing the verified CUE and both tracks. Each edition imports its own copy. The desktop store and Classic software fallback are unavailable on Android. These builds use temporary signing keys. Back up first. Uninstalling to switch keys deletes private saves and imported data.

### Verify downloads

Download `SHA256SUMS.txt` from the same release. On Linux, run `sha256sum -c SHA256SUMS.txt --ignore-missing`. On macOS, run `shasum -a 256` with the filename. On Windows, use `Get-FileHash -Algorithm SHA256` with the filename. Compare the digest with the matching line in the file. Keep notices with the binaries.
