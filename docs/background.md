# Background

Why this repository is shaped this way. The map is in
[architecture.md](architecture.md).

## A testbed, not a product

`test_bots` exists to exercise tooling end to end: packaging with uv,
conventional-commit releases, cache workflows, and the organization's issue and
pull request standard. The bots are intentionally simple (`asyncio.sleep`), and
nothing here is meant to run in production.

## uv

One tool for dependencies, the virtual environment and the entry point.
`pyproject.toml` is the single source of configuration and `uv.lock` pins the
resolution.

## release-please

Releases are derived from Conventional Commits instead of hand-edited
versions. release-please owns `CHANGELOG.md` and
`.release-please-manifest.json`, so neither is edited by hand.

## ucache workflows

The two ucache workflows verify the action end to end: one stores the cache,
the other reuses it. They are test infrastructure, not a build pipeline.

## Labels read from standards

The organization label set is canonical in `ailuracollective/standards` and is
fetched by URL at sync time. `.github/labels.yml` holds only this repository's
additions (the `ai:*` family) and the `/`-to-`:` rename aliases. One owner for
the shared labels instead of a drifting copy.
