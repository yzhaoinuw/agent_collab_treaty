# Project Overview

This document orients a new agent or human collaborator to the Agent Collab Treaty codebase. Keep it current when the active CLI, template layout, or release process changes.

## What This Repo Is

`agent-collab-treaty` is a small Python package that publishes the `treaty` CLI. The CLI installs and updates a Copier template containing a shared documentation contract for human + multi-agent collaboration on any codebase.

The product is not an agent runtime. It is the coordination layer agents read before doing work: `AGENTS.md` and `project_overview.md` at the repo root, plus `treaty_conventions.md`, `next_steps.md`, `work_log.md`, `work_log_archive/`, and a folder `README.md` under `agent_worklog/` (the `docs_dir` default since v0.11.0; `treaty_docs/` before).

## Active Runtime Path

### 1. Package entry point

[`pyproject.toml`](pyproject.toml)

- Defines package metadata for `agent-collab-treaty`.
- Requires Python 3.10+.
- Declares the console script: `treaty = "agent_collab_treaty.cli:app"`.
- Uses Hatchling to build the wheel from `src/agent_collab_treaty`.

### 2. CLI module

[`src/agent_collab_treaty/cli.py`](src/agent_collab_treaty/cli.py)

- Defines the Typer app, a top-level `--version` callback, and the `treaty init`, `treaty update`, `treaty diff`, and `treaty validate` commands.
- `treaty --version` prints the CLI version, plus the pinned `_commit` and `_src_path` when run inside an installed project. It is an eager callback, so it works without a subcommand and leaves `no_args_is_help` intact.
- `treaty init` prints non-destructive adoption preflight notices for existing treaty files, case-mismatched treaty-looking files, and common overlapping project/agent docs before calling `copier.run_copy(...)` with the official template source by default: `gh:yzhaoinuw/agent_collab_treaty`; matching treaty template paths are passed through Copier's `skip_if_exists`, and noncanonical treaty-looking paths block init until the user resolves them.
- `treaty update` calls `copier.run_update(...)` with `overwrite=True`; the target must be a git-tracked Copier subproject. It refuses to start when `status.showUntrackedFiles=no` or a `*.rej` ignore rule would hide Copier's rejected hunks from it (issue #25), and fails if a new `.rej` survives the merge anyway.
- The update summary counts a file as updated only when `git diff HEAD` sees a content change: under `core.autocrlf=true`, `git status` keeps flagging files the merge rewrote with CRLF (issue #31). Its commit hint names every touched path, `.copier-answers.yml` included, rather than `git add -A`.
- When `work_log.md` conflicts, update and preview both say which side holds the history: the template's side is intro text, and adopters' newest entries sit on the other.
- `treaty update --dry-run --diff` prints the unified diff of every file the preview changed, new files included (intent-to-add in the disposable clone).
- On a project whose recorded `docs_dir` is `.`, update and preview end with a one-line pointer to `treaty relocate`. Update itself never moves docs (Copier applies a move as delete-plus-create), so without it the folder layout is invisible to the 13 flat adopters.
- `treaty init` deletes the "Other sections below are background or paused" line from a `next_steps.md` it just created (#26). The template keeps the line because it is frozen, and Copier's `_copier_operation` is not visible to file content (measured 2026-10-23), so a copy-only render isn't possible. A `next_steps.md` that existed before init is left alone.
- `treaty diff` renders the pinned template into a temp dir via `_render_pristine(...)` and reports section-level drift; read-only, and it needs no clean tree.
- `treaty validate` reports line-numbered treaty-doc issues and exits non-zero by default (issues marked `warning:` print but never fail; they cover setup problems, unfilled placeholders, and template text in `work_log.md`/`next_steps.md` that adopters must fix in their own copy, since those templates are frozen); `--warn-only` keeps it advisory, and `--migration-hints` prints non-destructive overlap hints for legacy project docs.
- `_parse_data(...)` turns repeatable `--data key=value` arguments into the dict passed to Copier.

### 2b. Drift module

[`src/agent_collab_treaty/diff.py`](src/agent_collab_treaty/diff.py)

- Splits Markdown on `##` headings and classifies each section as untouched, modified, removed, added, or renamed.
- Rename detection pairs a removed heading with an added one when their bodies are at least `RENAME_SIMILARITY` similar, because a rename is the one drift a three-way merge cannot auto-resolve.
- `ADOPTER_OWNED` exempts `work_log.md` and `next_steps.md` from the risk total (matched by filename, so it holds in either layout) — their drift is the point of the treaty, not a hazard.
- Pure functions throughout; the Copier render lives in `cli._render_pristine` so tests never need the network.

### 3. Adoption preflight module

[`src/agent_collab_treaty/adoption.py`](src/agent_collab_treaty/adoption.py)

- Detects existing docs that may affect adoption without changing them.
- Groups findings into concise notices for existing canonical treaty paths, noncanonical treaty-looking paths, and common overlapping project or agent docs.
- Keeps migration policy conservative: surface what exists, preserve matching template paths, block case-mismatched treaty paths that would collide, then let the user decide what to bridge, rename, or archive.
- Also formats validation-time migration hints while filtering out ordinary existing canonical treaty files.

### 4. Validator module

[`src/agent_collab_treaty/validation.py`](src/agent_collab_treaty/validation.py)

- Checks required treaty paths with canonical casing, `work_log.md` session metadata, verification subsections, date rotation, duplicate dates, and `next_steps.md` Currently Hot anchors (built the way GitHub builds them, which keeps `_` and runs of `-`; a broken link names the closest real anchor).
- Reports case-only legacy path mismatches or collisions before validating file contents, so older files such as `Work_Log.md` do not produce noisy work-log format errors.
- Returns structured issues with file, line, code, and message fields for CLI output and tests.

### 5. Copier template configuration

[`copier.yml`](copier.yml)

- Points Copier at the `template/` subdirectory.
- Requires Copier 9.0+.
- Defines the current template questions: `integration_branch`, `env_activation`, `verification_command`, `has_releases`, `uses_precommit`, `include_git_ownership_note`, `agent_pointers`, and `include_treaty_badge`.
- Carries `test_command` as a `when: false` legacy alias so pre-v0.5.0 answers migrate to `verification_command`. It must stay declared last — see the reminder in `AGENTS.md`.
- Prints post-copy guidance about filling placeholders and wiring agent pointer files.

### 6. Installable treaty template

[`template/`](template/)

- Contains the files installed into downstream projects.
- `template/AGENTS.md.jinja` is rendered with the Copier answers. It holds what adopters customize; upstream keeps its bodies short.
- `template/{{ docs_dir }}/treaty_conventions.md.jinja` holds the mechanics we maintain (work-log criteria, rotation/dating, branch handoff, release gate, update procedure). Adopters are told not to edit it, which is what keeps `treaty update` close to conflict-free.
- `template/.copier-answers.yml.jinja` records the source, commit, and answers so `treaty update` can work later. It sits at the template root, *outside* `template/{{ docs_dir }}/`, so it always renders to the adopter's repo root — Copier reads it from there, and it is what records `docs_dir` in the first place.
- Optional pointer templates render `CLAUDE.md`, `.cursor/rules/treaty.mdc`, `.windsurf/rules/treaty.md`, and `.aider.conf.yml` when selected.
- Other template docs are plain Markdown starting points for project-specific context.

### 7. Release automation

[`.github/workflows/test-publish.yml`](.github/workflows/test-publish.yml) and [`.github/workflows/release.yml`](.github/workflows/release.yml)

- TestPyPI dry-runs are manual via `workflow_dispatch`.
- Real PyPI releases happen on `v*` tag pushes.
- The GitHub Release body comes from [`scripts/release_notes.py`](scripts/release_notes.py): commit messages since the previous tag plus the template files that changed (#32). It leaves out release bumps, `[bot]` commits, and commits that touch only this repo's own treaty docs (`agent_worklog/`, or `treaty_docs/` before v0.11.0). GitHub's generated notes list merged PRs only, and most changes land without one.
- Both workflows use PyPI Trusted Publishing (OIDC); no API token should be added to repo secrets.

## Repo Structure Map

```text
project_root/
|- .github/workflows/
|  |- release.yml
|  |- test-publish.yml
|  `- update-adopters-badge.yml
|- src/agent_collab_treaty/
|  |- __init__.py
|  |- adoption.py
|  |- cli.py
|  |- relocate.py
|  `- validation.py
|- template/
|  |- .copier-answers.yml.jinja
|  |- AGENTS.md.jinja
|  |- project_overview.md.jinja
|  `- {{ docs_dir }}/          <- literal dir name; Copier renders it
|     |- README.md (folder layouts only; conditional filename)
|     |- treaty_conventions.md.jinja
|     |- next_steps.md
|     |- work_log.md
|     `- work_log_archive/
|- scripts/
|  |- count_adopters.sh
|  `- release_notes.py
|- agent_worklog/
|  |- README.md
|  |- next_steps.md
|  |- work_log.md
|  `- work_log_archive/
|- ADOPTERS.md             <- generated weekly; the adopters badge links here
|- AGENTS.md
|- CITATION.cff
|- CONTRIBUTING.md
|- copier.yml
|- LICENSE
|- project_overview.md
|- pyproject.toml
`- README.md
```

## What Looks Active vs. Legacy

### Active / relevant now

- [`src/agent_collab_treaty/cli.py`](src/agent_collab_treaty/cli.py) - active CLI implementation.
- [`src/agent_collab_treaty/versions.py`](src/agent_collab_treaty/versions.py) - compares the CLI version with a project's pinned `_commit`; `update` and `validate` warn when the CLI is older.
- [`src/agent_collab_treaty/relocate.py`](src/agent_collab_treaty/relocate.py) - `treaty relocate`: moves the working docs between layouts in one pass (move, link rewrite, answers update, gitignore check), then stages its own rewrites so the index never mixes staged moves with unstaged edits (#22). It also carries the folder README: it moves it between folders, writes it when leaving the root, and deletes an unedited one when flattening. The README text lives twice, in the template and in `_FOLDER_README_TEXT`, and `test_relocating_a_fresh_install_matches_a_fresh_install_there` fails if they drift.
- [`copier.yml`](copier.yml) - active Copier configuration and template questions.
- [`template/`](template/) - active installable treaty content.
- [`README.md`](README.md) - public user documentation.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - contributor front door and maintainer release/publishing mechanics.
- [`CITATION.cff`](CITATION.cff) - citation metadata; Zenodo reads it when archiving a release, and its `version:`/`date-released:` are bumped as part of the release checklist.
- [`.github/workflows/`](.github/workflows/) - active PyPI/TestPyPI release automation.
- Root [`AGENTS.md`](AGENTS.md), this file, and [`agent_worklog/`](agent_worklog/) ([`next_steps.md`](agent_worklog/next_steps.md), [`work_log.md`](agent_worklog/work_log.md)) - dogfooded docs for maintaining this repo.

### Likely older or secondary

- There are no known legacy code paths yet.
- [`agent_worklog/work_log_archive/`](agent_worklog/work_log_archive/) is historical context, not active code.
- Local pointer files such as `CLAUDE.md`, `CODEX.md`, and `GEMINI.md` are intentionally ignored if created locally.

## Authored vs. Derived

Which files are written by hand here, and which are produced by something else.

### Authored — hand-edit these

- Everything under [`src/`](src/), [`tests/`](tests/), [`template/`](template/), [`copier.yml`](copier.yml), and the root treaty docs.
- [`assets/`](assets/) badge SVGs, including the `adopters` badge's static parts.

### Derived — never hand-edit

- The `adopters` count in the README badge and the repo list in [`ADOPTERS.md`](ADOPTERS.md) that the badge links to. [`scripts/count_adopters.sh`](scripts/count_adopters.sh) computes both (`--write-list ADOPTERS.md`) and the weekly `update-adopters-badge` workflow rewrites them directly on `main`. Editing either by hand is reverted on the next run — change the script instead.
- A downstream project's `.copier-answers.yml`. Copier owns it; it is regenerated on every `treaty init` / `treaty update`.
- `__pycache__/` and build output under `dist/`.

## Tests And Fixtures

The committed test suite:

- [`tests/test_validation.py`](tests/test_validation.py) - temporary project fixtures for valid docs, missing metadata/verification, work-log rotation, and broken Currently Hot anchors.
- [`tests/test_diff.py`](tests/test_diff.py) - section splitting, classification, rename detection, and report formatting; all pure, no Copier or network.
- [`tests/test_cli.py`](tests/test_cli.py) - Typer runner tests with Copier and git mocked out.
- [`tests/test_release_notes.py`](tests/test_release_notes.py) - `scripts/release_notes.py` against a real past tag.
- [`tests/test_docs_dir.py`](tests/test_docs_dir.py) - both layouts: the flat rendering's frozen path set (against v0.7.0), the frozen `work_log.md`/`next_steps.md` templates (against v0.9.3), link rewriting, and behavioral merge tests for flat-layout content changes.
- [`tests/test_update_integration.py`](tests/test_update_integration.py) - **real** Copier three-way merges over git-backed scratch projects: clean updates, surviving local edits, conflicts with non-zero exit, upstream file additions, answer reuse, the hidden-alias migration, the hidden-`.rej` refusal and backstop, and line-ending-only rewrites under `core.autocrlf`. Uses a synthetic throwaway template, not this repo's own, so the tests do not depend on release history or on tags surviving a shallow CI checkout. `CopierConfigContractTests` in the same file asserts the properties of our real `copier.yml` that the migration depends on.

These spawn real git and Copier processes, so the suite runs ~13s instead of ~0.2s. For a fast inner loop, `TREATY_SKIP_INTEGRATION=1` skips them while keeping the config-contract tests, which are pure YAML parsing.

Beyond the suite, template rendering is still smoke-test based:

- Install editable package into a venv.
- Run `treaty --help`, `treaty init --help`, and `treaty update --help`.
- Run `python -m unittest discover -s tests -v`.
- Run `treaty validate .`.
- Render `treaty init` into a scratch directory using `--source . --ref HEAD --defaults --data ...`. **`--ref HEAD` is required** to render uncommitted template edits; without it Copier renders the source repo's last commit.
- For update behavior, use a git-tracked scratch project because Copier requires git for three-way updates. To test uncommitted template edits, call `copier.run_update(dst_path=..., vcs_ref="HEAD", defaults=True, overwrite=True)` directly — `treaty update` has no ref override.
- Run `git diff --check` before committing.

The most important future test fixtures will be temporary downstream projects rendered from `template/` and then updated across template revisions.

## User Data Expectations

The CLI has no external data model beyond Copier answers.

Current template inputs:

- `integration_branch`: target branch name for downstream project handoff guidance. Default: `main`.
- `env_activation`: downstream project's environment activation command. May be blank and filled later.
- `test_command`: downstream project's CI-equivalent test command. May be blank and filled later.
- `agent_pointers`: optional list of agent-specific pointer files to generate. Default: none.

Non-interactive callers pass answers with repeatable `--data key=value` options.

## Practical Mental Model

If you only want to understand the current product, read files in this order:

1. [`README.md`](README.md)
2. [`src/agent_collab_treaty/cli.py`](src/agent_collab_treaty/cli.py)
3. [`copier.yml`](copier.yml)
4. [`template/AGENTS.md.jinja`](template/AGENTS.md.jinja)
5. [`template/{{ docs_dir }}/treaty_conventions.md.jinja`](template/%7B%7B%20docs_dir%20%7D%7D/treaty_conventions.md.jinja)
6. [`template/project_overview.md`](template/project_overview.md)
7. [`agent_worklog/next_steps.md`](agent_worklog/next_steps.md)
8. [`agent_worklog/work_log.md`](agent_worklog/work_log.md)

The key idea: `treaty init` copies the template into a target repo, and `treaty update` later applies upstream template changes using Copier metadata. Everything else is documentation quality, update safety, and agent-discovery ergonomics.

## Questions Worth Clarifying Later

- What minimum broader CLI/template test suite should gate future releases.
- Whether the GitHub-URL install fallback should remain prominent now that the package is on PyPI.
- Whether the package should include a first-run command that audits an existing repo and suggests project-specific values before rendering the treaty.
