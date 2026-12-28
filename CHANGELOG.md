# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with versions numbered
`<major>.<minor>` and a two-digit minor (v1.00, v1.01 ... v1.10) to match the release folder names.

## [Unreleased]

## [1.09] - 2026-12-28

### Added
- **F1** opens Help, like the other Home apps. The Help button says so when you point at it.

## [1.08] - 2026-12-27

### Changed
- **Help** has a new look, like Download Queue Board's: buttons along the top for each topic (Getting started, The list, Your TV and More), a big title for the page, headings in the app's colour, and lists with bullets and numbers so the steps are easier to follow. The wording is the same, just grouped into pages.

## [1.07] - 2026-12-26

### Changed
- Behind the scenes only: notes in the code now explain each place where the app ignores a problem on purpose (for example when it can't read the Windows light or dark setting, it simply uses the light look). Nothing works differently.
- Easier-to-see scrollbars in the light look: the scrollbar handle is darker, so it stands out from the page. The dark look is unchanged.

## [1.06] - 2026-12-25

### Changed
- **Help** now names every button: Add folder..., Copy the command, and the HEVC (H.265), HDR10 / HLG, DTS sound and TrueHD sound ticks.

## [1.05] - 2026-12-13

### Changed
- Choosing a folder now opens Windows' own Explorer-style folder window (Quick access, search, New folder and a Select Folder button) instead of the old "Browse For Folder" tree. It still opens on the folder already set, or the nearest one above it that still exists.

## [1.04] - 2026-12-07

### Fixed
- The taskbar and title bar icon is sharp and full size: Windows now gets every size of the icon, not just the small one.

## [1.03] - 2026-11-23
### Changed
- The TV choice in **Settings** starts as the **Sony BRAVIA XR-42A90K (2022)**, with its ticks, instead of the
  typical 4K HDR smart TV. Any other choice (or your own ticks) can still be picked and is kept.

## [1.02] - 2026-11-22

### Added
- **Remove folder...** beside Add folder...: pick a folder from the menu to take it off the list.
  The folder and its files stay where they are.

## [1.01] - 2026-11-22

### Changed
- **Roomier window**: it opens over most of the screen, with bigger text and rows. Long names and
  problems wrap so they can be read in full, and the details panel widens with the window.
- **Export CSV** and **HTML report** are two buttons, instead of file types inside Export...
- **Excel-safe CSV**: names such as 1917, 007 or 3-10 aren't turned into numbers or dates, and names
  starting with = + or - can't run as a formula.
- The status line says when an export holds only some of the videos (Problems only or a search),
  and an export with nothing to save says why.

## [1.00] - 2026-11-22
First release.

### Added
- **Video details** read with ffprobe: resolution, video format and bit depth, HDR10, HDR10+, HLG and
  Dolby Vision, every sound track, subtitles, size, length and bit rate.
- **TV checks**, red and amber, following what your TV plays (set in Settings...): HEVC, AV1, VP9, 4K,
  HDR, Dolby Vision, DTS (in any file or MKV only), TrueHD and FLAC sound, a sound system on eARC, and a bit-rate limit; plus
  10-bit H.264, bigger than 4K, old XviD/AVI/WMV files, sound the TV can't decode and picture-only
  subtitles.
- **Your TV**: ready-made choices that set the ticks: Sony BRAVIA XR-42A90K (2022) (formats from
  Sony's Help Guide for that TV), and general guides for a typical 4K HDR smart TV, a recent 4K TV with AV1 and
  Dolby Vision, and an older HD TV; or your own choice.
- **File-type checks** while the XR-42A90K is picked: the video, sound, picture size and built-in
  subtitles each file type can hold, from Sony's list for that TV's own player.
- **Export...** as an HTML report (red, amber and green, with search, sorting and Problems only, prints
  cleanly, light or dark) or as a CSV file for Excel.
- Four files read at a time in the background, Stop, and results kept so a later scan only reads new
  or changed files (Scan all again reads everything).
- Totals, Problems only, search, details panel, Play, Open folder, a note with the
  winget command when ffprobe isn't found, light, dark and auto looks, Help and an About box. Listed
  in the Home Launcher's Media tab.
