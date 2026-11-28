# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Changed
- README in the house order (Getting Started with the installer, Status,
  Screenshots, Documentation, License); CHANGELOG.md, ROADMAP.md and
  CONTRIBUTING.md added.

## [0.1.0] - 2026-11-20

### Added
- Stage 1: NT 4.0 SP6a's winmine, notepad and calc lifted on native32 against
  the host's DLLs.
- Stage 2: cmd.exe on NT 4.0's own ntdll, kernel32 and msvcrt, started by its
  own LdrInitializeThunk; `cmd /c ver` prints `Windows NT Version 4.0`.
- `tools/lift_accessories.sh` for NT 4.0's set, with the exes rebased
  unbound.
- Stage 3: winmine, notepad and calc on NT 4.0's own user32 and gdi32, with
  an `interact.py` gate against stage 1; `tools/profile.py` seeds the box's
  shell folders before each run.
- Explorer on NT 4.0's own set: the desktop, taskbar, Start menu and
  Start > Run > winmine, in a `C:\WINNT\Profiles` box with no host network
  providers and a strict host-module check. `tools/hive.py` seeds the
  registry box from NT 4.0's own setup hives; shell32's ICALL seeds.
- `Setup.cmd` and `tools/setup.ps1` for the NT 4.0 CD with SP6a (NT 4.0's
  win32k names, `tools/box.sh`), the file-box check for NT 4.0's cmd, and
  approved goldens for 3840x2160@192.
- The README with screenshots and the hero GIF; docs/survey.md with NT 4.0's
  layouts, a clean-clone setup test (13 minutes, 2.2 GB) and sibling
  regression runs on win2000 and winxp.
- An installer for recomp-launcher: `launcher/launcher.json` and an installer
  workflow that attaches it to a `v*` tag's release; `-Iso` takes a folder
  holding the `.iso`.

### Changed
- The setup clones pcrecomp's `nt4` branch into `../pcrecomp-nt4` (NT 4.0
  support is not in main yet), so it no longer shares `../pcrecomp` with the
  recomps on main.
