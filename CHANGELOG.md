# Changelog

All notable changes to this repository are documented here, newest first.

## 2026-12-29

### Added
- `.gitignore` covering build outputs, compiled binaries, `.env*`, OS/editor artifacts, and personal agent overrides.
- `CLAUDE.md` and `GEMINI.md` importing `@AGENTS.md` for agent-agnostic workflow support.
- `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/README.md`, and `docs/prompts/2026-12-29_codebase-cleanup-tech-debt.md`.

### Changed
- Consolidated 13 overlapping LeetCode directory pairs into canonical 4-digit zero-padded `NNNN-<slug>/` directories:
  - Preserved missing `README.md` files for `#26`, `#35`, and `#704`.
  - Preserved missing `.cpp` solutions for `#121` and `#191`.
  - Replaced `0278-first-bad-version/0278-first-bad-version.cpp` (dead comments + `lo = 0`) with the clean 1-indexed binary search from `278-first-bad-version/`.
  - Cleaned dead commented-out code from `0704-binary-search/0704-binary-search.cpp` while keeping the `O(log n)` binary search over `704-binary-search/`'s `O(n)` `std::find`.
- Updated `README.md` with accurate verified counts (235 dirs, 211 `.cpp`, 1 `.sql`) and repository conventions.
- Updated `AGENTS.md` with repo-specific rules and verification guidance.
- Updated `TODO.md` to mark the cleanup task complete (moving it to Completed) and list optional follow-ups.

### Removed
- Removed all 101 blank LeetHub placeholder `NOTES.md` files (each contained only a UTF-8 zero-width space `\u200b`, 3 bytes).
- Removed 6 empty directories left after deleting placeholder `NOTES.md` files (`0002-add-two-numbers`, `0036-valid-sudoku`, `0226-invert-binary-tree`, `0242-valid-anagram`, `0455-assign-cookies`, `1720-decode-xored-array`).
- Removed the 13 duplicate unpadded LeetCode directories after merging unique files into their zero-padded counterparts.
