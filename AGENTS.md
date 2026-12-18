# AGENTS.md

`test_bots` is a Python 3.12 package managed with uv; agents and contributors working in
this repository read this file.

---

## Agent instructions

- Every repository has an `AGENTS.md` at its root. Read the nearest one above the file
  you are editing; the deeper file wins for the paths it covers.
- When unsure how to write something, consult the guidance in
  <https://github.com/ailuracollective/standards/tree/main/todo>; it is advice, never
  contract.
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
- [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/),
  [.github/PULL_REQUEST_TEMPLATE/](.github/PULL_REQUEST_TEMPLATE/) — the standard
  artifacts.

## Repository conventions

- Scope: this file covers the whole repository. `CHANGELOG.md` and
  `.release-please-manifest.json` are generated; do not edit them by hand.
- Stack: Python 3.12 managed with uv. `src/test_bots/` holds the package, `tests/` the
  automated tests, and `pyproject.toml` the metadata and tool configuration.
- Context: never read `uv.lock`, `.git/` or caches as context; scope searches with `rg`.
- Cross-file: a label named in a template or in `policy.yml` must exist in the synced
  label set (the standards set plus `.github/labels.yml`).
- Commands:
  - `uv sync --extra dev` installs dependencies.
  - `uv run test-bots` runs the CLI.
  - Checks: `uv run ruff format --check .`, `uv run ruff check .`, `uv run mypy src/`,
    `uv run pytest`.
- Documentation: user-facing setup, commands and behavior live in `README.md`; update it
  in the same change.
- Pull requests: branches are lowercase `<github-username>/<type>/<description>`; titles
  are Conventional Commits (`type: description`); the body follows the template for the
  title type and references the issue (`Closes #N`); apply exactly one `type:*` label.
  Open as a draft and mark it ready for review to run CI.
- References: `README.md`, `pyproject.toml`, `.github/workflows/`.

## Completion requirements

A repository's `AGENTS.md` is **valid** when every line below holds; this section is not
deleted when the file is completed.

- [ ] No placeholder marker remains anywhere in the file.
- [ ] Every linked file exists at the path given.
- [ ] Every section is true of this repository, with nothing left from the template.
- [ ] Every departure from the standards appears in § Repository conventions with a
      reason.
- [ ] Every command named in § Repository conventions runs here as written.
- [ ] This repository's own definition of done is recorded, if it has one.

Check them by hand:

```sh
grep -nE 'TO[D]O' AGENTS.md                                  # expect no output
grep -oE '\]\([^)]+\)' AGENTS.md | tr -d ']()' | while read -r p; do
  case "$p" in http*|\#*) continue ;; esac
  [ -e "${p%%#*}" ] || echo "MISSING: $p"
done
```
