# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-27

### Added
- Unified bilingual UI and output supporting **Simplified Chinese (`zh-CN`)** and **English (`en`)** with an instant toolbar toggle.
- URL query parameter language selection (`?lang=en` / `?lang=zh`), `localStorage` language persistence, and browser locale fallback.
- Automatic **UTC** time-zone conversion in English mode with 12-hour AM/PM formatting and DST-aware abbreviations (retaining Beijing Time / UTC+8 in Simplified Chinese mode).
- Full English localization for all form sections, formatting rules, lint checks, 34-entry genre glossary, 11 common terms, 5-section style guide, and both built-in examples (*The Walking Dead* and *SILENT HILL*).
- Canonical internal data keys with backward-compatible migration for legacy Simplified Chinese `localStorage` drafts and JSON exports.
- Standardized repository files: `README.md`, `README.zh-CN.md`, `LICENSE` (MIT), `CHANGELOG.md`, and `.gitignore`.

### Changed
- Renamed `游戏资料条目生成器.html` to `index.html` as the standard web and GitHub Pages entry point.
- Expanded `settings.limit` input bounds to `0`–`99999` (allowing `0` to disable length limits and higher character limits for English entries).
- Added Latin `Noto Serif` and `Noto Sans` webfont families alongside SC fallbacks.

## [1.0.0] - 2026-12-26

### Added
- Initial release of the standalone Simplified Chinese single-file generator (`游戏资料条目生成器.html`) with automatic weekday/Beijing Time conversion, multi-work support, format linting, genre glossary, quick style guide, JSON import/export, dark mode, and two built-in examples.
