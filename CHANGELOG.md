# Changelog

All notable changes to CPC 7z SFX Builder. Every published build is listed on [cpcutils.com/changelog](https://cpcutils.com/changelog).

## [1.0.8.59] — 2026-12-28

- Installer (Setup) package on the software portals; the portable version stays available from cpcutils.com

## [1.0.8.58] — 2026-12-27

- Review fixes (F24-F32):
- FIX: signing certificate selection was off by one (wrong certificate used, last entry gave 'automatic').
- FIX: language list in Settings could pair names with the wrong language codes.
- FIX: profile JSON could be invalid (trailing comma with missing files; unescaped control characters).
- FIX: signing now safe when the output path contains an apostrophe (environment variables instead of command text).
- FIX: drag-and-drop copy now detects write errors instead of counting them as success.
- FIX: junctions/symbolic links are no longer followed when deleting or adding folders.
- FIX: 7-Zip arguments quote paths and file names correctly (spaces, apostrophes, trailing backslashes).
- FIX: licence diagnostic message no longer overwritten; retired legacy LIC1 branch removed.

## [1.0.8.55] — 2026-12-26

- stub: marker kozul a kesobbi (Uninstall.exe fix) + authPublisher CPC Utils

## [1.0.8.54] — 2026-12-22

- Update window: the license update period is now shown, and if the latest version was released after that date, the window warns that after installing the update the program starts in FREE mode (renew on the License tab).

## [1.0.8.52] — 2026-12-20

- Update package: the extractor exe now carries the CPC 7z SFX Builder icon.

## [1.0.8.51] — 2026-12-20

- About page: "Check for updates" is now a clickable link (accent purple, semi-bold, hover underline and hand cursor) with extra spacing before the Website row; the repeated version number next to it was removed.

## [1.0.8.50] — 2026-12-20

- Default UI language English on first run; license key dialog DPI and button sizing fixed.

## [1.0.8.48] — 2026-12-19

- UI texts: licence tab help lines and the empty Unpacker hint updated.

## [1.0.8.47] — 2026-12-19

- About page: colons at the end of the labels and a shared value column alignment (Website:, Report an issue:, License & contact:).

## [1.0.8.46] — 2026-12-19

- About page: GitHub page and GitHub Issues links added, plus a dimmer “License & contact” (support@cpcutils.com) row; the issue report now points to GitHub first.

## [1.0.8.45] — 2026-12-18

- About page: the Licence ID row and the Copy link are now baseline-aligned in the same 20 px line.

## [1.0.8.44] — 2026-12-18

- About page: tightened the gap before the Copy link on the Licence ID row.

## [1.0.8.43] — 2026-12-18

- About page redesigned to match the launcher (48 px icon, licence card with click-to-copy Licence ID); language menu now shows language names instead of codes; help footer updated to CPC Utils.

## [1.0.8.40] — 2026-12-18

- Help: packaged help uses the new CPC Utils footer.

## [1.0.8.39] — 2026-12-17

**License ID: click to copy on the License page.**

- On the License page the License ID can be copied to the clipboard with a click; a Copy label appears next to the ID and the copied confirmation replaces it.
- The built-in help (English and Hungarian) explains how the License ID is used on GitHub issues — quote the ID, never the licence key.

## [1.0.8.38] — 2026-11-28

- DPI scaling sweep: the application manifest enables DPI awareness by default (sharp at 125% and 150%), and edit boxes, icons, drop-downs, checkboxes, the tab strip and navigation labels scale with the window.
- The profile / JSON selector is a hand-painted panel with its own geometry; it opens right under the profile chip at every DPI.
