# CPC 7z SFX Builder

**Self-extracting 7-Zip packages, built visually.** Point it at a folder or an existing archive, and it produces one portable `.exe` that unpacks itself on the target machine — with installer mode, password protection and a Check page that says *Passed* only when every line is green.

[![Latest release](https://img.shields.io/github/v/release/cpcutils/cpc-7z-sfx-builder?label=latest)](https://github.com/cpcutils/cpc-7z-sfx-builder/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-blue)](LICENSE.md)
[![Platform](https://img.shields.io/badge/platform-Windows%2064--bit-informational)](#system-requirements)

![CPC 7z SFX Builder building a package](media/hero.png)

## What it is

CPC 7z SFX Builder is a Windows application that turns a program folder or an existing archive into a single self-extracting executable. The result needs no archiver, no admin rights, no .NET and no runtime on the target machine: it extracts itself and — when configured — starts the program, runs preparation steps, or walks the user through an installer wizard.

Typical jobs: WinPE and recovery tool packages (diagnostic tools, scripts, VMD/RAID drivers), portable applications for a USB stick, and installers for small internal tools.

## Features

**Source — folder or archive.** Sources can be 7z, zip, rar, tar, gz, bz2, xz, cab and iso. After selection the content is scanned automatically; the file list shows root files first, then folders A to Z, with a running file count and total size. Type a few letters and the selection jumps to the first matching name — no scrolling past thousands of DLLs. Files and folders can be renamed, deleted or added directly in the list, even inside an archive.

**Profiles — one JSON file per project.** Save, load, rename and switch projects from the drop-down in the top bar. The base template `profiles\_base.json` is reloaded unchanged at startup and is never listed or overwritten. Settings live next to the executable, so the whole folder can be copied to a stick or another workstation.

**Output.** Destination folder, file name, compression level (0, 1, 3, 5, 7, 9), icon and conflict handling (overwrite, skip, rename). Both self-extracting stubs are built into the application, so they cannot go missing or become outdated.

**Password and package appearance.** A password is asked for before extraction (AES-256). The running package can show a progress bar or run silent; the splash screen can be turned off with a PRO licence.

**Run after extraction.** Choose the program to start, its parameters, a finish message, the extraction folder (Temp, a user folder, ProgramData or beside the package), pre-install files (`.cmd`, `.exe`, `.reg` files that run after extraction and before the main program in the order you list them), and a separate switch to delete the temporary files afterwards.

**Installer mode.** One switch turns the same project into a Windows installer: a 3-step wizard, target folder, architecture, desktop and Start-menu shortcuts, uninstall entry, AppId and "run after installation". Turn the switch off and the package is portable again.

**Code signing.** The finished package can be signed with a code-signing certificate from the Windows certificate store, including a timestamp — the target machine then sees your publisher name instead of an unknown publisher.

**Integrity protection.** The configuration is signed with Ed25519 and the payload is sealed with a SHA-256 hash. Any change to the package after the build fails validation at run time and blocks extraction (PRO can turn this off, Free always has it on).

**Build-page options (PRO).** *Hide package* keeps the payload and configuration hidden from archive tools; *Watermark (build id)* embeds an identifier in the package so a leaked build can be traced back.

**Check page.** Static analysis without running the code: build, date, size, SHA-256 and type, followed by the Config, Payload, Stub and Integrity rows and the final Result. It says *Passed* only when every line is green. A non-CPC file is still identified by format and its embedded archive is inspected.

**Unpacker.** Extracts the contents of a finished package without executing it — for inspecting what a package carries, and for recovering files from a package you must not run.

**Languages.** 12 interface languages, each a single text file: German, English, Hungarian, Polish, French, Spanish, Portuguese (Brazil), Italian, Czech, Romanian, Russian and Turkish. The built-in help is in English and Hungarian.

## Screenshots

| | |
|---|---|
| ![Building a package](media/hero.png) | ![The Check page](media/verify.png) |
| Building a package: live log, progress and file count | The Check page — every line green before you ship |
| ![Installer mode](media/installer.png) | ![Run page](media/run.png) |
| Installer mode: wizard, shortcuts and uninstall entry | Run page: program, extraction folder and pre-install entries |
| ![Source file list](media/filelist.png) | ![Unpacker](media/unpacker.png) |
| Thousands of files, counted while scanning | Unpacker: look inside a package without running it |

## Quick start

1. Download the latest release — the `.7z` package is portable and contains everything (application, languages, help, packer).
2. Unpack it to a folder of your choice and start `cpcbuilder.exe`.
3. Pick a Source, give the Output a file name, press **Build Now**. The Check page verifies the result.

## Editions

| | Free | Pro — $29.90 |
|---|---|---|
| Build packages | yes | yes |
| Installer mode (shortcuts, uninstaller, UAC) | — | yes |
| Splash screen in the generated package | yes | no |
| Integrity protection | mandatory | configurable |
| Silent package (no window) | — | yes |
| Updates and technical support | — | 12 months from purchase |

PRO is a licence key activated in the program; the Free edition has no time limit. See the [pricing page](https://cpcutils.com/buy) and the [License chapter](https://cpcutils.com/docs/en/12-license).

## Download

- **Latest release (this repository):** [github.com/cpcutils/cpc-7z-sfx-builder/releases/latest](https://github.com/cpcutils/cpc-7z-sfx-builder/releases/latest)
  - `cpc-7z-sfx-builder_<version>_<date>.7z` — the full portable package
  - `sfx-builder_<version>.exe` — the bare application (replaces `cpcbuilder.exe` in an existing folder)
- **Product page:** [cpcutils.com/sfx-builder](https://cpcutils.com/sfx-builder)
- **Download page:** [cpcutils.com/download](https://cpcutils.com/download)

Every release carries its SHA-256 checksums in the release notes.

## Documentation

Full guide (13 chapters): [cpcutils.com/docs/en/01-what-is-it](https://cpcutils.com/docs/en/01-what-is-it)

<details>
<summary>Chapters</summary>

1. [Purpose of the Application](https://cpcutils.com/docs/en/01-what-is-it)
2. [The window at a glance](https://cpcutils.com/docs/en/02-interface)
3. [Profiles](https://cpcutils.com/docs/en/03-profiles)
4. [Source](https://cpcutils.com/docs/en/04-source)
5. [Output](https://cpcutils.com/docs/en/05-output)
6. [Password](https://cpcutils.com/docs/en/06-password)
7. [Run](https://cpcutils.com/docs/en/07-run)
8. [Installer mode](https://cpcutils.com/docs/en/08-installer)
9. [Build](https://cpcutils.com/docs/en/09-build)
10. [Unpacker](https://cpcutils.com/docs/en/10-unpacker)
11. [Verify a package](https://cpcutils.com/docs/en/11-verify)
12. [License](https://cpcutils.com/docs/en/12-license)
13. [Troubleshooting and FAQ](https://cpcutils.com/docs/en/13-faq)

</details>

## Reporting an issue

Open an issue on the [issue tracker](https://github.com/cpcutils/cpc-7z-sfx-builder/issues). The templates ask for the version, the edition (Free or PRO), your Windows version and the steps to reproduce.

**Licence ID (PRO):** the License page shows the Licence ID of the activated licence; click it to copy it to the clipboard. Paste it into the Licence ID field. **Issues that quote a valid Licence ID are handled first.** The ID is a reference, not the key — never post your licence key or licence files.

## Support

- E-mail: support@cpcutils.com
- Changelog: [cpcutils.com/changelog](https://cpcutils.com/changelog) · [CHANGELOG.md](CHANGELOG.md)

## License

Proprietary software © 2026 Central PC Service Bt. — see [LICENSE.md](LICENSE.md) and the [End User License Agreement](https://cpcutils.com/legal/eula). Bundled third-party components are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

This repository holds release downloads, documentation links and the issue tracker. The source code is not published.
