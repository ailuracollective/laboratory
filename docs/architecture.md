# Architecture

What this repository is and where each piece lives. Reasoning and trade-offs:
[background.md](background.md).

## What this repository is

A small Python 3.12 package, `test-bots`, used to exercise tooling (uv,
release-please, ucache, GitHub workflows and labels) rather than to run bots in
production.

## Code map

| Path                       | Owns                                                                                    |
| -------------------------- | --------------------------------------------------------------------------------------- |
| `src/test_bots/cli.py`     | the `test-bots` Typer CLI: provider/model commands and the JSON config in `~/.config/test-bots/config.json` |
| `src/test_bots/config.py`  | `BotConfig`: name, timeout, retries and tags, with validation                            |
| `src/test_bots/runner.py`  | async bot execution, single (`run_bot`) and concurrent (`run_bots`)                      |
| `src/test_bots/utils.py`   | logging setup, `ping`, `farewell` and name helpers                                       |
| `tests/`                   | the pytest suite                                                                        |
| `pyproject.toml`           | dependencies, the `test-bots` entry point (`test_bots.cli:app`) and tool configuration   |

## Automation map

| Path                                            | Owns                                                        |
| ----------------------------------------------- | ----------------------------------------------------------- |
| `.github/workflows/ci.yml`                       | ruff, mypy and pytest on pull requests                       |
| `.github/workflows/policy.yml`                   | the contribution gate (`ailuracollective/actions`)           |
| `.github/workflows/release-please.yml`           | release pull requests and tags                              |
| `.github/workflows/labels.yml`                   | label sync from the standards set plus `.github/labels.yml`  |
| `.github/workflows/ucache-*.yml`                 | ucache end-to-end and cache reuse                           |
| `ucache.toml`                                   | ucache components                                           |
| `release-please-config.json`, `.release-please-manifest.json` | release type and current version                |

## Flows

- Checks: CI runs ruff, mypy and pytest; the exact commands are in `AGENTS.md`.
- Gate: `policy.yml` validates title, template headings, type label and linked
  issue; it never runs code from the pull-request head.
- Release: release-please accumulates Conventional Commits on `main` into a
  release pull request; merging it writes the tag, changelog and manifest.
- Labels: `.github/labels.yml` adds project labels on top of the canonical set
  read from `ailuracollective/standards`; the workflow applies the union and
  deletes anything else.
