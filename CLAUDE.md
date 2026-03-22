# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies
uv sync

# Run the CLI
uv run second_brain new "My note title"
uv run second_brain list
uv run second_brain show 1

# Run with dev env vars
uv run --env-file .env second_brain new "Some thought"

# Tests
uv run pytest
uv run pytest tests/test_notes.py            # single file
uv run pytest tests/test_notes.py::test_foo  # single test
uv run pytest --cov                          # with coverage (must stay ≥ 80%)

# Lint / format
uv run ruff check .
uv run ruff format .

# Docs
uv run python scripts/serve_docs.py  # live preview (logs to mkdocs.log)
uv run mkdocs build
```

## Architecture

`src/second_brain/` contains three modules with a clear dependency order:

- **`notes.py`** — pure business logic, no internal deps. `slugify()` converts titles to filename-safe slugs; `build_note_path()` resolves collisions with numeric suffixes; `create_note()` writes the markdown file.
- **`app.py`** — logging setup only. `configure_logging()` removes loguru's default handler and wires stderr + rotating file handlers driven by `LOG_LEVEL` / `LOG_FILE` env vars. `console_format()` is a loguru callable format that emits 3-letter level codes.
- **`cli.py`** — Click group (`cli`) with three subcommands (`new`, `list`, `show`). Reads `SECOND_BRAIN_DIR` (default `~/second_brain`) from the environment. Depends on both `app` and `notes`.
- **`__main__.py`** — calls `cli()` so `python -m second_brain` works.

## Testing conventions

- `conftest.py` has an `autouse` fixture that redirects `LOG_FILE` to a `tmp_path` for every test.
- `tmp_note_dir` fixture redirects `SECOND_BRAIN_DIR` to a temp dir; use it in any test that touches the filesystem.
- `.env.test` is loaded automatically by `pytest-env`; do not rely on `.env` in tests.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `SECOND_BRAIN_DIR` | `~/second_brain` | Notes storage directory |
| `LOG_LEVEL` | `INFO` | Console log level |
| `LOG_FILE` | `app.log` | Log file path |

Copy `.env.example` → `.env` for local development.

## Tooling notes

- **Ruff** is the only linter/formatter (line length 88, rules E/F/B/I/UP, E501 ignored).
- **mkdocstrings** renders docstrings; use Google-style docstrings.
- No pre-commit hooks or CI are configured.
