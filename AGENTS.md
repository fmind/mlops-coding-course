# AGENTS.md

[MLOps Coding Course](https://mlops-coding-course.fmind.dev) is a Zensical documentation site teaching end-to-end MLOps in Python, deployed to GitHub Pages from Markdown in `docs/` with executable PEP 723 labs in `examples/`.

## Principles

- **Numbered chapters and consistent structure**: Keep chapters in `docs/` with numeric filename prefixes (sidebar order derives from prefixes with no explicit `nav:`). Give chapter indexes an observable checkpoint and evidence question, and structure pages around What / Why / How.
- **Single-source labs and formatting**: Keep executable PEP 723 labs in `examples/` with committed script lockfiles (`mise run test` executes them) and include them via `pymdownx.snippets` rather than copying code. Use `1.` ordered lists; `dprint` formats config/markup only (`docs/**` stays unformatted).
- **Canonical stack parity**: Keep tool versions, locks, and examples aligned with [cookiecutter-mlops-package](https://github.com/fmind/cookiecutter-mlops-package) and [mlops-python-package](https://github.com/fmind/mlops-python-package). Preserve published `.html` URLs via `redirects` in `mkdocs.yml`.

## Commands

- **Install**: `mise trust && mise install && mise run install`
- **Format**: `mise run format` (`dprint` on config/markup)
- **Serve**: `mise run serve` (live reload)
- **Full gate**: `mise run all` (format, strict checks, lab tests, strict Zensical build; list all via `mise tasks`).

## Layout

- **`docs/` & `examples/`**: Numbered course chapters (`0. Overview` through `7. Observability`), assets, `CNAME`/`robots.txt`, and tested PEP 723 labs.
- **Config & docs**: `mkdocs.yml`, `pyproject.toml`, `mise.toml`, and [README.md](README.md); community, conduct, PR template, and security defaults inherit from `fmind/.github`.
