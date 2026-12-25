# Project Broadcast — SatelliTV

*SatelliTV* (サテライティービー) · PlayStation · Japan · 1998

*SatelliTV* is a management simulation from Nippon Ichi Software. Players run a satellite television company, hire directors, buy programs and promote channels. Each subscriber can sign up for several channels, so the game tracks the size of the audience and the number of channel subscriptions separately.

Project Broadcast English 1.0 is a free English translation for the Japanese PlayStation disc **SLPS-01203**.

[**Download English 1.0**](https://github.com/Crisito87/project-broadcast/releases/download/v1.0/Project_Broadcast_English_1.0.zip) · [Installation guide](INSTALL.md) · [FAQ](FAQ.md) · [Known issues](KNOWN_ISSUES.md) · [Report a bug](https://github.com/Crisito87/project-broadcast/issues)

## Screenshots

English 1.0 · Native resolution, 320 × 240.

<table>
<tr>
<td width="50%" align="center"><img src="images/title.png" alt="Original SatelliTV globe and satellite logo" width="100%"><br><sub>Title screen</sub></td>
<td width="50%" align="center"><img src="images/prologue.png" alt="English prologue explaining satellite transponders" width="100%"><br><sub>How satellite TV works</sub></td>
</tr>
<tr>
<td align="center"><img src="images/secretary.png" alt="Tetsuya Kanai’s English profile and personality notes" width="100%"><br><sub>Choose a secretary</sub></td>
<td align="center"><img src="images/tutorial.png" alt="Tetsuya explains how to choose a genre for the first program" width="100%"><br><sub>Your first broadcast</sub></td>
</tr>
<tr>
<td align="center"><img src="images/director.png" alt="T. Akiba’s director rating, production budget and monthly upkeep" width="100%"><br><sub>Hire a director</sub></td>
<td align="center"><img src="images/channels.png" alt="Four channels on air on the management grid" width="100%"><br><sub>Manage the channel lineup</sub></td>
</tr>
<tr>
<td align="center"><img src="images/subscribers.png" alt="The monthly report shows 402 fewer subscribers and 144 more channel subscriptions" width="100%"><br><sub>Two ways to count your audience</sub></td>
<td align="center"><img src="images/year-end.png" alt="Year-end accounts with income, expenses and remaining funds in yen" width="100%"><br><sub>Close the books</sub></td>
</tr>
</table>

## Gameplay video

[Watch the English 1.0 gameplay video](https://youtu.be/9kcqrn7eNYI) · The recording follows Tetsuya through the first year, annual accounts and a Memory Card reload. It uses one continuous PCSX-ReARMed session with scripted controller inputs and original game audio. There are no save-state jumps or forced events.

## Translation features and coverage

### Status at a glance

| Area | English 1.0 |
| --- | --- |
| Text and interface | All four secretaries, tutorial, office advice, phone calls, events, program choices, 300 director names and their comments |
| Graphics | Illustrated prologue, profiles, menus, program grids, instructions, 165 event headlines, finances, annual reports and Memory Card screens |
| Original presentation | Original opening movie, audio and video files preserved. Japanese branding, channel idents and selected background lettering retained. |
| Gameplay information | Alphabetical director sorting, exact yen amounts, two corrected milestone tips and a corrected monthly report |
| Verification | All 1,716 text entries checked across 1,731 references in the game |
| Testing | Human playtesting and acceptance completed. PCSX-ReARMed play and save exchange verified. Physical hardware, RetroAchievements and some event routes remain unverified. |

### Subscriber reports

The original Japanese monthly report displayed the two changes in reverse order. English 1.0 pairs **Subs** with the change in subscribers and **Ch Subs** with the change in channel subscriptions. The simulation, financial calculations, progression and save format are unchanged.

The annual report already showed the correct figures. Darker blue numbers make the totals and detailed accounts easier to read against the pale paper background.

[Report examples and translation changes](CHANGELOG.md) · [How to read the figures](FAQ.md)

## Installation requirements

Use the original Japanese PlayStation edition of *SatelliTV* (**SLPS-01203**, NTSC-J, no revision suffix). The supported disc has one raw **MODE2/2352** track, 43,766 sectors, in a 102,937,632-byte BIN with a matching CUE. Use the Japanese BIN hash below to identify the supported pressing.

1. Back up the game and Memory Card. Download `Project_Broadcast_English_1.0.zip` under **Assets**, verify its SHA-256 and extract it. GitHub’s automatic source archives omit the patch.
2. Use a BPS patcher such as Floating IPS to apply `Project_Broadcast_English_1.0.bps` once to the verified Japanese BIN. Save the result as a new file.
3. Verify the English BIN. Update the filename in a copy of the CUE and open that copy in a compatible PlayStation emulator.

[Complete installation guide and sample CUE](INSTALL.md)

### Verification hashes

| File | SHA-256 |
|---|---|
| Release ZIP | `28976ff52f6dee817ed120256c8e99a7fb86043a7865e0177e9340600c04a0cf` |
| BPS patch | `ec57d006c386b63f8291500b7da54ca6bcdce5e244543996dc93ff94280e16d3` |
| Japanese BIN · SLPS-01203 | `f95d8719f87054ea6f55f6bcf21ac5e85383391050e0013bfe30f6cdce43d461` |
| English 1.0 BIN | `481d9553621900e49b7c18ff8054718eae373da96139138fbc0813259288e5d6` |

## Compatibility and testing

PCSX-ReARMed testing covered a cold boot, the first year of play, annual reports, saving, loading and exchanging Memory Card saves with the Japanese game. Separate assisted checks covered events and unusual values. Human playtesting and final release acceptance were completed.

[Verification and release notes](RELEASE_NOTES.md)

## Known limitations

DuckStation testing covered an earlier build. English 1.0 remains unverified on DuckStation, physical PlayStation hardware, real Memory Cards, CRT displays and RetroAchievements. The opening movie may start slightly later. Some director name readings remain uncertain. Testing did not cover every event through ordinary play or every Memory Card error in the emulator.

[Compatibility and known issues](KNOWN_ISSUES.md)

## Credits and AI assistance

- **Cris — Project Lead & Localization Director**
- **Íris (ChatGPT / OpenAI) — Project Planning, Localization Strategy & QA Coordination**

### AI assistance

Project Broadcast used extensive AI assistance under human direction. Claude (Anthropic) contributed to translation, reverse engineering, programming, graphical localization and testing. OpenAI Codex contributed financial and visual reviews, report corrections, automated tests, gameplay capture and release preparation.

Separate AI-assisted reviews compared the translation with the original Japanese. The translation has not undergone independent human Japanese-language review.

[Full credits](CREDITS.md) · [Licenses](LICENSES.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## Bug reporting and official links

[Report a bug](https://github.com/Crisito87/project-broadcast/issues) · [English 1.0 release](https://github.com/Crisito87/project-broadcast/releases/tag/v1.0) · [All releases](https://github.com/Crisito87/project-broadcast/releases)

Use the **Bug report** template. Include the patch version, Japanese and English BIN hashes, setup, secretary, in-game date and steps to reproduce the issue. A screenshot helps. Keep game images, BIOS files, saves and personal information private.

## Rights and distribution

Project Broadcast is an unofficial, non-commercial fan translation. The free ZIP contains one BPS patch and documentation. Players must supply their own compatible game. *SatelliTV* and its assets belong to their respective rights holders. Nippon Ichi Software, On DiMand, Sony and the AI providers do not sponsor or endorse this project.
