# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.2] — 2026-12-19

### Changed

- Parse `cpdf -page-info` in one pass and skip a redundant rewrite when every page already shares orientation
- Track temp files in the global cleanup trap and add a Linux `stat` fallback
- Vendor the faster `lib/pdftools-globs.sh` helper (`./a.pdf` equals `a.pdf`)

## [1.1.1] — 2026-12-11

### Changed

- Expand quoted globs (including `**`) and enforce PDF-only input paths
- Resolve `SCRIPT_DIR` through `/usr/local/bin` symlinks so vendored `lib/pdftools-globs.sh` loads cleanly
- Add `-V` short alias for `--version`
- Fix glob space splitting, multi-level `a/b/**/*.pdf`, and literal filenames with glob metacharacters

## [1.1.0] — 2026-11-08

### Added

- `/Rotate` awareness: orientation and already-A4 checks use displayed size (90°/270° swap width/height)
- `cpdf -upright` before scaling when any page has non-zero rotation
- Real-`cpdf` integration tests (`tests/pdfa4-integration.bats`), skipped when `cpdf` is missing

### Changed

- Version bump to 1.1.0

## [1.0.0] — 2026-11-08

### Added

- Initial release: normalize PDF pages to A4 via `cpdf -scale-to-fit`
- Fit with white pad (aspect ratio preserved); default preserve orientation
- `-p` / `--portrait` and `-l` / `--landscape` force orientation
- Skip rewrite when every page is already A4 (1 pt tolerance)
- Backup to `FILE.bak` by default; `--no-backup` to skip
- Standard suite flags: `-a` / `.`, `-n`, `-v`, `-q`, `--version`, `-h`
- Mock `cpdf` bats suite, Makefile, pre-commit hook

[1.1.0]: https://github.com/marekkowalczyk/pdfa4/releases/tag/v1.1.0
[1.0.0]: https://github.com/marekkowalczyk/pdfa4/releases/tag/v1.0.0
