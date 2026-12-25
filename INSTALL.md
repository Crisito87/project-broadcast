# Installing SatelliTV English 1.0

## What you need

- Your own Japanese *SatelliTV* disc, **SLPS-01203**, PlayStation, NTSC-J. The supported dump is the original edition with no revision suffix observed. Match the raw track hash below. Other pressings and reissues are unverified.
- A single raw BIN with its CUE. Track 01 is MODE2/2352, 43,766 sectors, INDEX 01 at 00:00:00. Both the Japanese and English BIN are **102,937,632 bytes**.
- A BPS patcher such as Floating IPS (Flips). The patcher is separate from the download.
- [Project Broadcast English 1.0](https://github.com/Crisito87/project-broadcast/releases/tag/v1.0). Download `Project_Broadcast_English_1.0.zip`, compare its SHA-256 with the release page and extract it.

## Check the files

Hash the raw BIN, excluding its CUE. The name of the file can change without affecting its checksum. Keep your original files and saves backed up.

| File | SHA-256 |
|---|---|
| Japanese BIN | `f95d8719f87054ea6f55f6bcf21ac5e85383391050e0013bfe30f6cdce43d461` |
| Project_Broadcast_English_1.0.bps | `ec57d006c386b63f8291500b7da54ca6bcdce5e244543996dc93ff94280e16d3` |
| English BIN | `481d9553621900e49b7c18ff8054718eae373da96139138fbc0813259288e5d6` |

| BIN | SHA-1 | MD5 |
|---|---|---|
| Japanese | `23a87b50307d2d450ab03f1cc3d562dcc6b8a0b0` | `96928d7dec2797f4feced79ec7e1f3b3` |
| English | `e59fd19ad3df41df8f77677a49c27c09c521e1d1` | `67e4ca4fd00c1e74d5620eb1010d8922` |

To calculate SHA-256, substitute the actual filename in the command for your system.

- Windows PowerShell — `Get-FileHash -Algorithm SHA256 "SatelliTV (Japan).bin"`
- macOS — `shasum -a 256 "SatelliTV (Japan).bin"`
- Linux — `sha256sum "SatelliTV (Japan).bin"`

## Apply the patch

1. Start from a clean Japanese image. If you have a CHD, first extract the raw track and CUE with a CD-aware tool such as chdman. Verify the extracted BIN. Never apply the BPS to a CHD, CUE, ISO or previous translation.
2. In Flips, choose **Apply Patch**. Select `Project_Broadcast_English_1.0.bps`, then select the verified Japanese BIN. Save the result separately as `SatelliTV (English 1.0).bin`. If the patcher rejects the source, stop and check the dump.
3. Match the new BIN’s size and SHA-256 to the table. A mismatch means the file is unsuitable for this release.
4. Copy your CUE to `SatelliTV (English 1.0).cue` in the same directory as the English BIN. In the copy, edit only the quoted filename on the FILE line. For the supported layout it should read as follows.

```text
FILE "SatelliTV (English 1.0).bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

5. Open the English **CUE** in a compatible PlayStation emulator with your own system files. Use normal NTSC timing and 4:3 display. Boot from the beginning. Use the directional pad to move, Circle to confirm and Cross to back out or open management on the grid.
6. To save, use the in-game Memory Card option. Wait for the completion message before quitting. For an existing company, load from a copy of your card instead of resuming an emulator state.

English includes the original opening film and title branding. Check the English prologue or the secretary profiles to confirm you loaded the translation. See [FAQ](FAQ.md) and [compatibility notes](KNOWN_ISSUES.md).
