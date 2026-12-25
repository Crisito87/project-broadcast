# SatelliTV — English Translation v1.0

[Download the patch ZIP](https://github.com/Crisito87/project-broadcast/releases/download/v1.0/Project_Broadcast_English_1.0.zip) · [Release page](https://github.com/Crisito87/project-broadcast/releases/tag/v1.0) · [Install](INSTALL.md)

English 1.0 is the first public English translation of *SatelliTV* from Project Broadcast. It covers the illustrated prologue, four secretaries, tutorials, programs, directors, events, finances and Memory Card prompts. The [changelog](CHANGELOG.md) details the two milestone tips and the report corrections.

## Subscriber reports

The original Japanese monthly report displayed the two changes in reverse order. English 1.0 pairs **Subs** with the change in subscribers and **Ch Subs** with the change in channel subscriptions. The simulation, financial calculations, progression and save format are unchanged.

The annual report already showed the correct figures. Darker blue numbers make the totals and detailed accounts easier to read against the pale paper background.

## Translation coverage

A **record** is a translation entry with a stable identifier. A **slot** is a location in the executable that points to text. Several places can use the same record.

| Record type | Records | Slots |
|---|---:|---:|
| Dialogue | 871 | 876 |
| Director names | 300 | 300 |
| Director comments | 300 | 300 |
| Labels | 245 | 255 |
| **Total** | **1,716** | **1,731** |

Of the 1,716 records, 1,705 have one reference each, eight have two, two have three and one has four. Those 11 shared records account for all 15 extra references. All catalog entries are present. Text drawn into artwork is tracked separately. The graphical work covers 616 cataloged regions and 165 event headlines.

## Verification

- Independent application of the packaged BPS to the supported Japanese BIN reproduced the approved English BIN byte for byte. An independent reader verified the installed records and pointer slots against the catalog.
- All 43,766 sectors passed integrity checks. The 28 audio and movie files match the original.
- Earlier runtime checks displayed every catalog record and all 190 events with each of the four secretaries. They included controlled fixtures and saved checkpoints. Those results apply to unchanged text and artwork. English 1.0 testing focused on the corrected reports.
- The monthly test distinguishes growth, decline, zero, one flat series and both mixed-sign directions. The Japanese display reverses the five unequal pairs. English 1.0 displays all six correctly. All six annual pairs were already correct.
- An uninterrupted [gameplay session](https://youtu.be/9kcqrn7eNYI) with scripted controller inputs in PCSX-ReARMed covered the opening, first year, annual details and Memory Card reload. Five purchases, a resale, a promotion and twelve monthly closes reconciled. That company started at ¥35,000,000, earned ¥28,177,700, spent ¥52,982,500 and closed at ¥10,195,200.
- Human playtesting and final release acceptance were completed. See [compatibility and limitations](KNOWN_ISSUES.md) for details on emulator, hardware and language coverage.

## Verification hashes

| File | SHA-256 |
|---|---|
| Release ZIP | `28976ff52f6dee817ed120256c8e99a7fb86043a7865e0177e9340600c04a0cf` |
| BPS patch | `ec57d006c386b63f8291500b7da54ca6bcdce5e244543996dc93ff94280e16d3` |
| Japanese BIN · SLPS-01203 | `f95d8719f87054ea6f55f6bcf21ac5e85383391050e0013bfe30f6cdce43d461` |
| English 1.0 BIN | `481d9553621900e49b7c18ff8054718eae373da96139138fbc0813259288e5d6` |

[Installation and additional checksums](INSTALL.md) · [Credits and AI assistance](CREDITS.md)
