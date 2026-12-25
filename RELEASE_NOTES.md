# SatelliTV — English Translation v1.0

[Download the patch ZIP](https://github.com/Crisito87/project-broadcast/releases/download/v1.0/Project_Broadcast_English_1.0.zip) · [Release page](https://github.com/Crisito87/project-broadcast/releases/tag/v1.0) · [Install](INSTALL.md)

English 1.0 is the first public Project Broadcast release. It reproduces the exact image approved by Cris. The [changelog](CHANGELOG.md) explains the translation, two milestone messages, the authorized fix to the original monthly subscriber display and the adjustment to blue figures in annual reports.

## Why there are two text counts

A **record** is a translation entry with a stable identifier. A **slot** is a location in the executable that points to text. Several places can use the same record.

| Record type | Records | Slots |
|---|---:|---:|
| Dialogue | 871 | 876 |
| Director names | 300 | 300 |
| Director comments | 300 | 300 |
| Labels | 245 | 255 |
| **Total** | **1,716** | **1,731** |

Of the 1,716 records, 1,705 have one reference each, eight have two, two have three and one has four. Those 11 shared records account for all 15 extra references. No text was dropped. Text drawn into artwork is tracked separately. The graphical work covers 616 cataloged regions and 165 event headlines.

## Verification

- Independent application of the packaged BPS to the supported Japanese BIN reproduced the approved English BIN byte for byte. An independent reader verified the installed records and pointer slots against the catalog.
- All 43,766 sectors passed integrity checks. The 28 audio and movie files match the original.
- Earlier runtime checks displayed every catalog record and all 190 events with each of the four secretaries. They included controlled fixtures and saved checkpoints. The same script and graphics coverage was carried forward for unchanged material. Targeted checks covered the corrected reports.
- The monthly test distinguishes growth, decline, zero, one flat series and both mixed-sign directions. The Japanese display reverses the five unequal pairs. English 1.0 displays all six correctly. All six annual pairs were already correct.
- An uninterrupted controller-input session in PCSX-ReARMed covered the opening, first year, annual details and Memory Card reload. Five purchases, a resale, a promotion and twelve monthly closes reconciled. That company started at ¥35,000,000, earned ¥28,177,700, spent ¥52,982,500 and closed at ¥10,195,200.
- Cris completed human acceptance and approved publication. [Compatibility and limitations](KNOWN_ISSUES.md) distinguishes emulator evidence from unverified hardware and linguistic coverage.

## SHA-256

| File | SHA-256 |
|---|---|
| Japanese BIN · SLPS-01203 | `f95d8719f87054ea6f55f6bcf21ac5e85383391050e0013bfe30f6cdce43d461` |
| English 1.0 BPS | `ec57d006c386b63f8291500b7da54ca6bcdce5e244543996dc93ff94280e16d3` |
| English 1.0 BIN | `481d9553621900e49b7c18ff8054718eae373da96139138fbc0813259288e5d6` |

The ZIP checksum is on the release page. See [credits and AI assistance](CREDITS.md) for the project’s contributors.
