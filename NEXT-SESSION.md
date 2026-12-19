# Next Session

## Completed last session

- [x] ~~Merged Phase 1+2: trap mid/upright temps, Linux `stat` fallback, single-pass `cpdf -page-info` awk, skip a redundant scale-to-fit when all pages share orientation, sync `lib/pdftools-globs.sh`~~
- [x] ~~Released `v1.1.2` and pinned it in `pdftools` `v1.1.5`; suite pin is now `v1.1.6`~~
- [x] ~~Verified: bats 44/44 (unit + real-cpdf integration)~~

## Immediate

- No `pdfa4` work is blocking. Phase 3 suite alignment starts in `pdflogo`, `mdtopdf`, and `pdfocr`; `pdfa4 --check` is Phase 3B.

## Follow-ups / backlog

Details are in the issues — do not re-derive from chat.

| # | Topic |
|---|--------|
| [#1](https://github.com/marekkowalczyk/pdfa4/issues/1) | `--margin` / fit-to-percentage |
| [#2](https://github.com/marekkowalczyk/pdfa4/issues/2) | `--size` for non-A4 targets |
| [#3](https://github.com/marekkowalczyk/pdfa4/issues/3) | Page range |
| [#4](https://github.com/marekkowalczyk/pdfa4/issues/4) | Fill / crop mode |
| [#5](https://github.com/marekkowalczyk/pdfa4/issues/5) | Safer backup when `.bak` exists |
| [#6](https://github.com/marekkowalczyk/pdfa4/issues/6) | Report-only / audit mode (`--check` in suite Phase 3B) |
| [#7](https://github.com/marekkowalczyk/pdfa4/issues/7) | Spike: replace cpdf with Go **pdfcpu** |

## Current state

- GitHub Release is `v1.1.2`, pinned in `pdftools` `v1.1.6`.
- Tool on PATH as `pdfa4`; bats suite includes unit + real-cpdf integration (integration skips if `cpdf` missing).

## Process notes

- **Release order:** commit LICENSE/CHANGELOG/README first; confirm they are in `HEAD`; then tag and `gh release create`.
- Backlog body lives in GitHub Issues; this file only links.
- Suite wiring for new tools: `pdftools` `install.sh` TOOLS + README table + deps (see pdftools `CONVENTIONS.md`).
- Prefer awk for `cpdf -page-info` parsing; verify `/Rotate` against cpdf page-range semantics before relying on `portrait`/`landscape`.
