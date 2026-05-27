# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`vezgo-sdk-python` is the official Python SDK for the [Vezgo](https://vezgo.com) Cryptocurrency API. It provides a Python client for accessing Vezgo's unified crypto-account aggregation API — retrieving balances, transaction history, balance history, orders, and provider metadata across 40+ exchanges, 20+ blockchains, and 250+ wallets.

Published to PyPI as **[`vezgo`](https://pypi.org/project/vezgo/)**.

## Commands

```bash
# Install for development
pip install -e ".[dev]"

# Run tests
pytest

# Run tests with coverage
pytest --cov=vezgo

# Lint / format
black src/ tests/       # Format code
isort src/ tests/       # Sort imports
ruff check src/ tests/  # Lint
mypy src/               # Type check

# Build distribution packages
python -m build         # Creates dist/ (wheel + sdist)
```

Requires Python >= 3.8. Copy `env.example` → `.env` and add Vezgo API credentials before running examples.

## Architecture

```
src/
  vezgo/          # Main package
    __init__.py   # Exposes Vezgo client class
    ...           # Client, auth, resource classes
tests/            # pytest tests
examples/         # Flask demo app showing SDK usage
dist/             # Built distribution artifacts (gitignored)
pyproject.toml    # Build config, dependencies, tool settings
setup.py          # Minimal setup.py (delegates to pyproject.toml)
CHANGELOG.md      # Version history
MANIFEST.in       # Source distribution manifest
```

### Key entry point

```python
from vezgo import Vezgo

vezgo = Vezgo(client_id="...", secret="...")
providers = vezgo.providers.get_list()
team      = vezgo.get_team()
user      = vezgo.for_user("user123")
accounts  = user.accounts.get_list()
```

### Resource APIs

| Resource | Methods |
|---|---|
| `providers` | `get_list()`, `get(provider_id)` |
| `teams` | `get()` |
| `accounts` | `get_list()`, `get(id)`, `sync(id)`, `remove(id)`, `add(...)` |
| `transactions` | `get_list(account_id)`, `get(account_id, tx_id)` |
| `balances` | `get_list(account_id)` |
| `history` | `get(account_id)` |
| `orders` | `get_list(account_id)` |

## Tech Stack

- **Language:** Python >= 3.8
- **HTTP client:** `httpx` >= 0.24.0
- **Auth:** `pyjwt` >= 2.0.0
- **Testing:** pytest + pytest-asyncio + pytest-cov
- **Linting:** black, isort, ruff, mypy
- **Build:** setuptools + wheel via `python -m build`
- **Versioning:** Semantic Versioning (see `CHANGELOG.md`)

## Code Style

- Line length: 100 characters (black + ruff configured)
- Type annotations required (`disallow_untyped_defs = true` in mypy)
- Import sorting via isort (profile: black)
- All new public methods must have docstrings and type hints

## Release Process

Published to PyPI as **`vezgo`** (see `name` in `pyproject.toml`).

### Steps

1. Update the version in `pyproject.toml` (`[project] version = "x.y.z"`).
2. Add a new entry to `CHANGELOG.md`.
3. Commit and push:
   ```bash
   git add pyproject.toml CHANGELOG.md
   git commit -m "vX.Y.Z"
   git tag vX.Y.Z
   git push && git push --tags
   ```
4. Build the distribution:
   ```bash
   python -m build
   # Creates dist/vezgo-X.Y.Z-py3-none-any.whl and dist/vezgo-X.Y.Z.tar.gz
   ```
5. Upload to PyPI:
   ```bash
   twine upload dist/*
   ```
6. Verify the new version is live: https://pypi.org/project/vezgo/

There is no separate staging environment for this package — every published version is immediately available to all consumers via `pip install vezgo`. Test changes locally with `pip install -e .` or in a consumer project before publishing.
