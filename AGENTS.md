# AGENTS.md

Notes for Cursor Cloud agents. This workspace under `/agent` also includes `/agent/repos/python-bitvavo-api` (Bitvavo SDK); see that repo's README for SDK-specific setup.

## Cursor Cloud specific instructions

### Python / tooling

- **Python**: 3.12 is available system-wide (`python3.12`). Freqtrade requires **3.11+**.
- **Package manager**: Use **`uv`** (`python3 -m pip install --user uv`; binary in `~/.local/bin`). Match CI: `uv pip install` into this repo's `.venv`.
- Activate with `source .venv/bin/activate`, or use `uv pip install --python .venv/bin/python ...`.

### Install (dev, matches CI)

```bash
cd /agent/repos/freqtrade
[ -d .venv ] || uv venv .venv --python=python3.12
uv pip install --python .venv/bin/python -r requirements-dev.txt
uv pip install --python .venv/bin/python -e ft_client/
uv pip install --python .venv/bin/python -e .
```

### Lint and test

- **Lint**: `ruff check .` / `pre-commit run -a` (after `pre-commit install`).
- **Tests**: `pytest` from repo root; CI uses `pytest --random-order --durations 20 -n auto`.

### Running the application

- **Webserver (API + FreqUI)** — use tmux for long-running processes:

  ```bash
  freqtrade webserver -c config_examples/config_full.example.json
  ```

  API at `http://127.0.0.1:8080` (`/api/v1/ping`); example basic auth: `freqtrader` / `SuperSecurePassword`.

- **Backtest without live exchange**:

  ```bash
  freqtrade backtesting-show --config tests/testdata/config.tests.json --userdir tests/testdata
  ```

- **Live Bitvavo / `download-data`**: Needs outbound HTTPS. If SSL to external hosts fails, use tests and fixtures instead.

### Sibling repo: python-bitvavo-api

Independent venv at `/agent/repos/python-bitvavo-api/.venv`. Freqtrade uses CCXT for Bitvavo, not this SDK.

```bash
cd /agent/repos/python-bitvavo-api
[ -d .venv ] || uv venv .venv --python=python3.12
uv pip install --python .venv/bin/python -e .
```

### Network

Outbound HTTPS (Bitvavo, some PyPI mirrors) may fail with SSL errors in Cloud VMs. Localhost Freqtrade services work normally. Request egress allowlisting for `api.bitvavo.com` and `ws.bitvavo.com` for live SDK or dry-run trading demos.
