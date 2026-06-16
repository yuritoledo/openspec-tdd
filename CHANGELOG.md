# Changelog

All notable changes to this project are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/); versioning is [SemVer](https://semver.org/).

## [3.1.0] - 2026-06-16

### Changed

- Removed `tests.md` fallback mode — skill now reads exclusively from `specs/**/*.md`
  (source of truth). `tests.md` does not exist as an OpenSpec artifact.
- Stops with a clear message if no `specs/**/*.md` exist, prompting `opsx:propose` first.
- Removed "Before — placeholder" section from examples; `before-after.md` now shows
  spec input → generated test → report as a single flow.

### Added

- OpenCode install instructions: copy skill to `~/.config/opencode/skills/opsx-tdd`.
- Pi install instructions via `pi install npm:pi-claude-plugins`.

[3.1.0]: https://github.com/yuritoledo/openspec-tdd/releases/tag/v3.1.0

## [3.0.0] - 2026-06-16

### Added

- **specs-direct mode**: when `specs/**/*.md` exist in the change, the skill reads
  scenarios directly from the canonical spec files instead of a parsed `tests.md`
  summary. Parses `#### Scenario:` blocks with their WHEN/THEN clauses and generates
  real test bodies from the THEN assertions. Re-running after spec changes regenerates
  tests from source-of-truth — no manual sync of `tests.md` required.
- **Implementation Map support**: derives test file paths from a markdown table in
  `design.md` (capability → file path). Falls back to project-wide file search, then
  prompts the user via `AskUserQuestion` — never guesses silently.
- **Spec quality gate**: vague THEN clauses (untestable assertions) are flagged in the
  report as spec quality gaps rather than silently padded with stub assertions.

### Changed

- Mode auto-detected from change directory contents — no flags needed.
  specs-direct is preferred; `tests.md` mode is the unchanged fallback.
- Step 2 now announces the active mode and scenario count.
- All examples and the demo SVG rethemed to a turn-based RPG domain.
- Skill metadata version bumped to 3.0.

[3.0.0]: https://github.com/yuritoledo/openspec-tdd/releases/tag/v3.0.0

## [2.0.1] - 2026-06-02

### Fixed

- Step 2 no longer hard-stops when `openspec/changes/<name>/tests.md` is missing.
  Scaffolds an empty `tests.md` with `## Automated` / `## Manual` headers, warns, and
  exits cleanly so parallel sessions / sibling skills can populate scenarios and re-run.

[2.0.1]: https://github.com/yuritoledo/openspec-tdd/releases/tag/v2.0.1

## [2.0.0] - 2026-05-27

First public release.

### Added

- `opsx:tdd` skill — a test-first gate between `opsx:propose` and `opsx:apply` that writes
  **real failing tests** (real render/invoke, real `data-testid`s, real assertions) instead of
  `expect.fail("TDD Red Phase")` placeholders.
- Step 0 **project-convention discovery**: `.openspec-tdd.json` → `CLAUDE.md`/`AGENTS.md` →
  `package.json` → defaults. No hardcoded paths or runner — works in any repo.
- Reference docs: `references/frameworks.md` (vitest/jest/bun/node:test), `references/non-react.md`
  (pure-unit), `references/e2e.md` (Playwright).
- Solid-RED report includes the new `data-testid` contract for the apply phase and honest
  `it.skip` behavior gaps for unreachable branches.
- Distribution as a Claude Code plugin: `marketplace` `yuritoledo`, plugin `openspec-tdd`.
- Contract self-tests (`node --test`) and CI (manifest + markdown validation).

[2.0.0]: https://github.com/yuritoledo/openspec-tdd/releases/tag/v2.0.0
