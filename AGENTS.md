# leetcode_solved: guide for AI agents

Shared rules: [kadeep47/agents-workflow](https://github.com/kadeep47/agents-workflow) `AGENTS.md`. This file adds what is specific to this repo and wins on conflicts.

## Repo notes

- This is a **public** archive of solved LeetCode and GeeksforGeeks problems (primarily C++ online-judge submissions plus one SQL file), synced via LeetHub.
- Do not delete valid solution files. Keep overlapping LeetCode problems consolidated under the 4-digit zero-padded directory name (`NNNN-<slug>/`).
- Do not re-add empty LeetHub placeholder `NOTES.md` files (zero-width space `\u200b` only).
- There is no build system or test runner; verify C++ files with `clang++ -std=c++17 -fsyntax-only` using a temporary competitive-programming preamble (do not commit the preamble or binaries). Note that 3 GFG files use GCC extensions (`__gcd` or VLA initialization) accepted by the GFG judge.
- Keep commits small, conventional, and tracked in `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/`.

## TODO

`TODO.md` tracks this repo's feature and implementation work. Check it before starting work, and keep it current: every entry says why it is needed, when it is needed, and its timeline.
