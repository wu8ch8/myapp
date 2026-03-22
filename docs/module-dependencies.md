# Module Dependency Map

No circular dependencies detected. All arrows indicate import direction (A → B means A imports from B).

```mermaid
flowchart LR
    subgraph entry["Entry Point"]
        main["__main__.py"]
    end

    subgraph pkg["second_brain/"]
        init["__init__.py\n(empty)"]
        cli["cli.py"]
        app["app.py"]
        notes["notes.py"]
    end

    subgraph ext["Third-Party"]
        pkg_click["click"]
        pkg_loguru["loguru"]
    end

    subgraph tests["tests/"]
        conftest["conftest.py"]
        test_app["test_app.py"]
        test_cli["test_cli.py"]
        test_notes["test_notes.py"]
    end

    subgraph scripts["scripts/"]
        serve_docs["serve_docs.py\n(stdlib only)"]
    end

    main -->|cli| cli

    cli -->|configure_logging| app
    cli -->|create_note| notes
    cli -->|CLI framework| pkg_click

    app -->|logger| pkg_loguru

    test_app -->|console_format, main| app
    test_cli -->|cli| cli
    test_notes -->|slugify, build_note_path, create_note| notes
```

## What you can safely change

| Module | Safe to change? | Notes |
|---|---|---|
| `notes.py` | Yes — leaf node | Only stdlib imports; nothing in `src/` depends on it except `cli.py` |
| `app.py` | Yes — leaf node | Only stdlib + loguru; nothing in `src/` depends on it except `cli.py` |
| `cli.py` | Yes, with care | Imports from both `app` and `notes`; `__main__` depends on it |
| `__main__.py` | Yes — entry point | Only imports `cli`; no other module depends on it |
| `__init__.py` | Yes — empty | No imports or exports |
| `conftest.py` | Yes — test fixture only | No production code depends on it |
| `test_*.py` | Yes — isolated | Each test file only touches one production module |
| `serve_docs.py` | Yes — isolated script | stdlib only; entirely standalone |

## Circular dependencies

None detected.
