# AGENTS.md

[MLOps Coding Course](https://mlops-coding-course.fmind.dev/) is an open-source Zensical documentation site teaching end-to-end MLOps in Python.

It deploys numbered chapters in `docs/` and runnable PEP 723 labs in `examples/` to GitHub Pages, leaving package templates and full example repos to sibling repositories.

## Principles

- **Numbered chapter ordering**: Keep chapters in `docs/` with numeric filename prefixes because sidebar order derives from prefixes with no explicit `nav:` map.
- **Consistent lesson structure**: Give technical chapter indexes (`1.` through `7.`) an observable checkpoint and evidence question, and structure lessons around What, Why, and How.
- **Single-source PEP 723 labs**: Keep runnable labs in `examples/` with committed `*.py.lock` files and include them via `pymdownx.snippets` rather than copying code into prose.
- **Canonical stack parity**: Keep lessons aligned with [cookiecutter-mlops-package](https://github.com/fmind/cookiecutter-mlops-package) and [mlops-python-package](https://github.com/fmind/mlops-python-package) until sibling course repos migrate together.
- **Preserve URLs and consent**: Keep `use_directory_urls: false`, add `redirects` in `mkdocs.yml` for moved or retired `.html` pages, and retain opt-in EU cookie consent for analytics.
- **Markdown and lock hygiene**: Use `1.` ordered lists in prose, regenerate lockfiles via `uv` or `mise` instead of hand-editing, and never commit secrets to this public repo.

## Commands

- **Install**: `mise trust && mise install && mise run install` (syncs locked `uv` deps and installs `lefthook` hooks).
- **Serve**: `mise run serve` (local Zensical preview with live reload on `127.0.0.1:8000`).
- **Format**: `mise run format` (formats root config and markup via `dprint`, skipping `docs/**`).
- **Checks & labs**: `mise run check` (offline workflows, formatting, leaks, and tasks) and `mise run test` (runs locked labs in `examples/`).
- **Full CI gate**: `mise run all` (runs `check`, `test`, and strict `build` without modifying files). List tasks via `mise tasks`.
- **Online audits**: `mise run secure` (weekly in `security.yml`) and `mise run check:links` (monthly in `links.yml`).

## Layout

- **`docs/`**: Numbered course chapters (`0. Overview` through `7. Observability`), static assets, `CNAME`, and `robots.txt`.
- **`examples/`**: Tested PEP 723 scripts (`configuration.py`, `temporal_evaluation.py`) and their committed `*.py.lock` lockfiles.
- **Site & automation**: `mkdocs.yml`, `pyproject.toml`, `mise.toml`, `dprint.jsonc`, `lefthook.yml`, `trivy.yaml`, and `.github/workflows/`.
- **Docs & policies**: [README.md](README.md), [CHANGELOG.md](CHANGELOG.md), and [LICENSE.txt](LICENSE.txt) (CC-BY-4.0), with community, conduct, PR template, and security defaults inherited from `fmind/.github`.

## Gotchas

- **Repo CI leads course prose**: This repo's CI and `mise.toml` already use `arbitre`, `betterleaks`, `uv audit`, and the fleet Python pin while chapters still document `actionlint`, `zizmor`, `gitleaks`, and `pip-audit` until sibling course repos migrate together.
- **`docs/**` stays unformatted**: `dprint.jsonc` and `lefthook.yml` exclude `docs/**` on purpose, so never force-format chapter Markdown with `dprint`.
- **Per-script lab lockfiles**: Editing dependencies in `examples/*.py` requires updating its sibling `*.py.lock` via `uv lock --script examples/<lab>.py`, not just `uv.lock`.
