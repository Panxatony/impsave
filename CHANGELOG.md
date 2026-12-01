# Changelog

All notable changes to ImpSave are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.28] - 2026-12-01

### Added
- Full screen option: a *Windowed mode* checkbox next to *Update*. Unchecked,
  ImpSave writes the original GOG bytes back to the three windowed-mode
  locations, so the game runs in full screen again with all crash and freeze
  fixes. Both modes count as up to date (MD5 `7ceebaafae07e8713c010dcbd01b4d1e`
  windowed, `92ec69fb73f50f49aabe1c751fb4539c` full screen); switching is
  possible at any time and yields the same binary from every known version.

### Changed
- `Imperialism.exe.old` is only written if it does not exist yet, so the
  original GOG binary is no longer replaced by a patched one when updating or
  switching modes.

## [0.27] - 2026-10-26

### Fixed
- Saves whose name fills the whole 32-byte name field, such as the German
  autosave label " - Automatische Dateisicherung -" in `slotA.imp`, were read
  past the field into the map data. The garbage name contained control
  characters, so writing `imp_save_db.xml` failed with "An invalid XML
  character (Unicode: 0x17)" and no backup metadata was stored. Names are now
  read only within their field (0x0C-0x2B), control characters are dropped,
  and the XML writer removes any character XML cannot represent.

## [0.26] - 2026-10-26

### Fixed
- The Windows bundle (`ImpSave.exe`) did not find the game when the game
  folder path contains spaces, e.g. `C:\Program Files (x86)\GOG Galaxy\Games\Imperialism`.
  It reported "Imperialism not found!" and "Can't find 'Save' folder" because
  the bundle layout was checked on the still URL-encoded path (`GOG%20Galaxy`).
  The JAR location is now decoded via its URI before any check. Regression
  tests cover bundle paths with spaces.
- The window title showed `v0.25-dev` instead of the release version.

### Changed
- A missing `Save` folder is created automatically when `Imperialism.exe` is
  found (a fresh GOG installation has none until the first save). The error
  message now shows the folder ImpSave looked in.

## [0.25] - 2026-09-05

### Added
- Two patches for *Application Hang* (`AppHangB1`) freezes in the GOG
  `Imperialism.exe`, diagnosed from live hang dumps and merged upstream as
  asvitkine/impsave#1:
  - The CD-ROM drive scan (C:-Z:, volume label `IMPERIALISM`) that ran before
    every movie is skipped; on some machines a drive query blocked for seconds
    and froze the game at startup (intro) and at council votes.
  - The turn-end distribution loop that made no progress when a candidate was
    skipped by its flags now has a fail-safe iteration counter, like the
    developers' own guard on the neighbouring loop. This was the "random"
    multiplayer freeze after ending a turn.
  The patched binary now has the MD5 `7ceebaafae07e8713c010dcbd01b4d1e`.
- `tools/watch-hang.ps1`: captures a native 32-bit full dump automatically when
  the game freezes (x86 `cdb`, non-invasive, no admin rights).
- `tools/analyze-hang-dump.py`: locates where the game is stuck from such a dump.
- GitHub Actions: CI on JDK 17 and 21 for every push and pull request, and a
  release workflow (tag `v<version>`) that publishes the portable JAR, a
  Windows bundle with an embedded Java runtime (`jpackage`) and `SHA256SUMS`.
- JUnit sanity tests over the patch table: every patch must map inside the
  binary and its `.text` section, and patches must not overlap.
- README chapters *Installing a release (JAR)* and *Diagnosing freezes*.

### Changed
- Java baseline: the project now compiles with `maven.compiler.release` 17
  (build with JDK 17 or newer, 21 recommended) instead of the 1.7
  `source`/`target` pair, which current JDKs no longer accept. The JAR runs on
  Java 17+; the Windows bundle needs no Java at all.
- Compiler, Surefire and JAR plugins updated; tests live under `test/`.

### Fixed
- `PatchSet.calcJmpOrCall` formatted the jump displacement with `%x`, dropping
  leading zeros and corrupting the jump whenever the displacement's low byte is
  `0x00`. Now `%08x`. No existing patch was affected (reported upstream as
  asvitkine/impsave#2).
- `Context` resolves the game folder correctly when ImpSave runs from the
  Windows bundle (`<game>/ImpSave/app/` next to `runtime/`).

## [0.24] - 2021-12-27

Last upstream release by asvitkine; see
<https://github.com/asvitkine/impsave/releases/tag/v0.24>. Earlier history is
not tracked in this file.

[0.28]: https://github.com/Panxatony/impsave/releases/tag/v0.28
[0.27]: https://github.com/Panxatony/impsave/releases/tag/v0.27
[0.26]: https://github.com/Panxatony/impsave/releases/tag/v0.26
[0.25]: https://github.com/Panxatony/impsave/releases/tag/v0.25
[0.24]: https://github.com/asvitkine/impsave/releases/tag/v0.24
