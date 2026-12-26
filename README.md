[English](README.md) | [简体中文](README.zh-CN.md)

# Game Data Entry Generator

A zero-dependency, offline-capable single-file HTML tool that helps you quickly draft clean, consistently formatted plain-text game data entries — with built-in **Simplified Chinese ↔ English** switching.

---

## Features

- **Bilingual UI & Output (`zh-CN` / `en`)**: Switch seamlessly between Simplified Chinese and English from the top toolbar. Your custom edits are preserved across switches, while unmodified preset notes and built-in examples localize automatically.
- **Automatic Time-Zone Conversion & DST Detection**:
  - **English mode**: Converts official announcement times across 13 time zones to **UTC** using 12-hour AM/PM format and DST-aware abbreviations (`PDT`, `EST`, `BST`, `JST`, etc.).
  - **Simplified Chinese mode**: Converts official times to **Beijing Time (`UTC+8`)** following standard Chinese prose conventions.
- **Single & Episodic Release Support**: Handles standalone launches, episodic release windows, bonus episodes/DLC, and multi-platform ordering (`PC → console → handheld → mobile`).
- **Built-in Formatting & Style Checks**: Flags missing required titles, missing times for time-zone conversion, invalid date ranges, character limits, mismatched ending counts, unverified superlatives (`first`, `only`, `earliest`), and punctuation issues.
- **Genre Glossary & Quick Style Guide**: Includes a searchable bilingual reference of 34 game genres and 11 common industry terms, plus a side-by-side style guide.
- **Local Persistence & JSON Portability**: Drafts auto-save in `localStorage`. Export or import full drafts as `.json` files anytime (compatible with legacy v1 Simplified Chinese exports).
- **Zero Dependencies & Dark Mode**: Runs directly in any modern browser with automatic light/dark theme support and no build step required.

## Quick Start

1. **Run locally**: Download or clone this repository and double-click `index.html` to open it in your browser.
2. **Choose language via URL (optional)**:
   - English: `index.html?lang=en`
   - Simplified Chinese: `index.html?lang=zh`
   - Otherwise, the tool restores your last selected language or falls back to your browser language.
3. **Host on GitHub Pages**: Go to your repository **Settings → Pages**, set **Source** to `Deploy from a branch`, and select `main` / `/ (root)`.

## Built-in Examples

Two sample datasets are bundled to demonstrate single/episodic releases, time-zone conversion, company renames, and ending formats:

- **Telltale's *The Walking Dead* Series** — episodic release periods, bonus episode (`400 Days`), variable details, and branching endings.
- ***SILENT HILL* Series** — multi-timezone announcements (`SILENT HILL Transmission`, `State of Play`), company history (`Screen Burn Interactive` renamed from `No Code`), key staff credits, and spoiler-light ending counts.

## Repository Structure

| File | Description |
| :--- | :--- |
| `index.html` | Single-file bilingual application (HTML, CSS, and JavaScript) |
| `README.md` | English documentation (this file) |
| `README.zh-CN.md` | Simplified Chinese documentation |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT License |
| `.gitignore` | OS and editor ignore rules |

## Assistant

The .html file was conceived and designed by Fantasia Skadi Candy, created by Claude Opus 5.5, and organized and uploaded to GitHub by Gemini 4 Neon.

## License

Released under the [MIT License](LICENSE). Copyright © 2026 CandiFantasia.
