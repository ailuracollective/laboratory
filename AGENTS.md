# AGENTS.md

`test_bots` is a Python 3.12 package managed with uv; agents and contributors working in
this repository read this file.

---

## Agent instructions

- Every repository has an `AGENTS.md` at its root. Read the nearest one above the file
  you are editing; the deeper file wins for the paths it covers.
- When unsure how to write something, see
  [how to do](https://github.com/ailuracollective/standards/tree/main/todo); it is advice,
  never contract.
- Open every pull request as a draft.
- Record repository-specific rules, and every departure from the organization
  standards, in this file with a reason.

## Security and workflows

- Workflow permissions are minimal: each job declares only what it needs.
- A workflow that executes code from a pull-request head never receives secrets, and a
  policy check does not execute the code under review.
- Every workflow job sets `timeout-minutes`.
- Checkout sets `persist-credentials: false` unless credentials are required.

## Defaults

Link these; do not restate them:

- [.github/workflows/policy.yml](.github/workflows/policy.yml) — the gate.
- [.github/workflows/ci.yml](.github/workflows/ci.yml) — this repository's checks.
- [.github/workflows/release-please.yml](.github/workflows/release-please.yml) — releases.
- [.github/workflows/standard-sync.yml](.github/workflows/standard-sync.yml) — keeps the
  standard copies current.
- [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/),
  [.github/PULL_REQUEST_TEMPLATE/](.github/PULL_REQUEST_TEMPLATE/) — the standard
  artifacts.

## Repository conventions

- Scope: `CHANGELOG.md` and `.release-please-manifest.json` are generated; do not edit
  them by hand.
- Stack: Python 3.12 with uv; `src/test_bots/` is the package, `tests/` its tests.
- Context: never read `uv.lock`, `.git/` or caches as context; scope searches with `rg`.
- Cross-file: a label named in a template or in `policy.yml` must exist in the synced
  label set (the standards set plus `.github/labels.yml`).
- Standard sync: `.github/workflows/standard-sync.yml` copies the shared
  files and opens a draft PR; reconcile `policy.yml` inputs and this file by
  hand.
- Commands: `uv sync --extra dev`; `uv run test-bots`; checks: `uv run ruff format --check .`,
  `uv run ruff check .`, `uv run mypy src/`, `uv run pytest`.
- Documentation: keep `README.md` (entry point), `docs/architecture.md` (map) and
  `docs/background.md` (why) current in the same change.
