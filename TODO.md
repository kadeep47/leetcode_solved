# TODO

## Basic information

This file tracks what this project still needs: features to build and
implementation work to do. Every entry, in either section, must say:

- **Why** — why this is needed at all.
- **When** — when it is needed (the trigger, milestone or date that makes it due).
- **Timeline** — the expected timeline to do it once it is due.

Add new entries under the right section, keep the checkboxes honest, and move
finished entries to the bottom with the date they were done. Record the work in
the commits and in `CHANGELOG.md` where this repo has one.

## Features

Feature work: new capabilities this project should gain. One entry per feature.

<!--
### <Feature name>

- [ ] <What to build, in one or two lines.>
  - **Why:** <why this feature is needed>
  - **When:** <when it is needed — trigger, milestone or date>
  - **Timeline:** <expected timeline once due>
-->

_No feature entries yet._

## Implementation

Implementation work: building, fixing, cleaning up and improving what exists.
One entry per piece of work, each with why, when and timeline as above.

- [ ] **Standardise remaining 21 unpadded LeetCode directories** — rename
  legacy non-overlapping `<N>-<slug>/` directories (e.g. `100-same-tree/`,
  `15-3sum/`) to 4-digit zero-padded `NNNN-<slug>/` if a future cleanup pass
  wants full naming consistency across all LeetCode directories.
  - **Why:** LeetHub v1 and v2 used different number padding; the 13
    overlapping pairs were consolidated on 2026-12-29, leaving 21 unpadded
    non-overlapping directories.
  - **When:** next time this repo is reorganised or indexed by script.
  - **Timeline:** single small PR (under 30 minutes).

- [ ] **Backfill or prune 23 README-only problem directories** — decide whether
  to add the missing solution code or remove the 23 directories (10 LeetCode,
  13 GFG) that only contain `README.md`.
  - **Why:** LeetHub/GFG synced problem statements without solution files for
    these entries.
  - **When:** next time the owner reviews solved problems.
  - **Timeline:** optional incremental cleanup.

## Completed

- [x] **Codebase cleanup, tech-debt removal and optimisation** (done
  `2026-12-29`) — removed all 101 empty LeetHub placeholder `NOTES.md` files
  (containing only a zero-width space `\u200b`) and the 6 empty directories
  left behind; consolidated all 13 overlapping unpadded/zero-padded LeetCode
  directory pairs into canonical `NNNN-<slug>/` without losing any unique
  `.cpp` or `README.md` (moved missing `README.md` for `#26`, `#35`, `#704`
  and missing `.cpp` for `#121`, `#191`; kept cleaner 1-indexed binary search
  for `#278` and optimal `O(log n)` binary search for `#704` with dead
  commented-out code removed); added `.gitignore`, `CLAUDE.md`, `GEMINI.md`,
  `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/`; updated
  `README.md` and `AGENTS.md` with accurate verified counts and conventions.
  - **Verified:** `clang++ -std=c++17 -fsyntax-only` syntax check passed on
    **208/211** `.cpp` files (remaining 3 are GFG files using GCC extensions
    `__gcd` or VLA initialization); zero secrets or files > 5 MB found.
  - **Why:** every idea here has gone through multiple iterations and changes
    without a dedicated cleanup pass, so debt and misalignment accumulate.
  - **When:** before the next feature iteration on this repo, or whenever an
    agent next picks this repo up — whichever comes first.
  - **Timeline:** one focused pass; small repos in a single sitting, larger
    ones split into reviewed commits on the same branch.
