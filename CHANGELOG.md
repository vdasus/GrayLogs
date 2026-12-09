# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/).

## [2.1.1] - 2026-12-09

### Fixed
- After an edit that opens or closes a multi-line logging call, lines above the edit are re-evaluated;
  before, they could keep a stale dimming until scrolled or edited.

### Changed
- Build tools updated: Microsoft.VSSDK.BuildTools 18.12.1606, xunit.v3 4.0.4.
- CI actions are pinned to commit SHAs.

## [2.1.0] - 2026-09-22

### Changed
- The options page is now a table of rules (on/off, name, regular expression, ignore case, style)
  with Add, Remove, Move up/down and Reset to defaults buttons, an on/off checkbox, and a field to test a line of code.
- Settings are stored in a new format; rules customized in 2.0.0 are replaced by the defaults.
- Classification reads and matches each line once per request instead of up to 31 times.

- Style colors and italic are edited in the GrayLog options page (with a color picker and a preview)
  instead of *Fonts and Colors*; the items are no longer listed there.
- Default color is Olive (Style 1 and Style 2, Style 2 italic); Style 3 is Gray.

### Added
- Predefined rules: "Logger calls" (enabled), "Console output" and "Debug / Trace output" (disabled).
- A rule whose regular expression exceeds the 50 ms match timeout is disabled until the settings are changed,
  and a one-time warning is shown.

## [2.0.0] - 2026-09-22

Complete rewrite for Visual Studio 2026.

### Added
- Rules as regular expressions in *Tools > Options > GrayLog > General*, one per line, with comments.
- Three style slots (`GrayLog - Style 1..3`) configurable in *Fonts and Colors*.
- Multi-line calls are dimmed up to the closing parenthesis (limit: 30 lines).
- *Tools > Toggle GrayLog* command, default shortcut `Ctrl+Alt+Shift+G`; the state is persisted.
- Settings changes apply to open documents without restart.
- Unit tests for rule parsing and line matching.

### Removed
- Glyph margin marker.
- Support for Visual Studio 2017/2019 and 2022.

## Legacy versions

Versions 1.0–1.2 (2017–2018) and 2019.1–2019.5 (2019–2020) are the previous implementation
for Visual Studio 2017/2019. They are tagged `legacy/<version>`.

[2.1.1]: https://github.com/vdasus/GrayLogs/releases/tag/v2.1.1
[2.1.0]: https://github.com/vdasus/GrayLogs/releases/tag/v2.1.0
[2.0.0]: https://github.com/vdasus/GrayLogs/releases/tag/v2.0.0
