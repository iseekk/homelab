# Homelab — agent instructions

Private Raspberry Pi (ARM64) server: **Tailscale** + **Vaultwarden** (Tailnet only) + **scheduler** (Vaultwarden backups). Deployment and backup details: [README.md](README.md).

Working philosophy (minimal diff, no speculation): `.cursor/rules/ponytail.mdc`, `.cursor/rules/karpathy-guidelines.mdc`.

## Repository layout

| Path | Role |
|------|------|
| `docker-compose.yml` | Tailscale, Vaultwarden (`network_mode: service:tailscale`), scheduler |
| `.env` | Secrets and runtime config (**do not commit**) |
| `.env-example` | Variable template |
| `scheduler/` | Only application code (Python 3.14, `scheduler` package) |
| `vw-data/`, `ts-data/`, `backups/` | Runtime data on the Pi (**do not commit**) |

Scheduler code: `scheduler/src/scheduler/` — `main.py` (`schedule` loop), `config.py` (Pydantic Settings), `backup/archiver.py`, `backends/storage/*`, `backends/monitoring/*`.

## Scheduler — dev and verification

Run all commands from `scheduler/` (same as [CI](.github/workflows/ci.yml)):

```bash
cd scheduler
uv sync --frozen
uv run --frozen ruff format --check
uv run --frozen ruff check
uv run --frozen ty check
uv run --frozen pytest -s -vv --cov=src --cov-report=term-missing tests
```

After dependency changes: update `uv.lock` (`uv lock`); the Dockerfile must still build with `--locked`.

Style: Ruff (line-length 120, D1 docstrings ignored), ty with `dynamic-function-decorator-return`, `missing-type-argument`, and `unsound-return` as errors and `possibly-unresolved-reference` as a warning. Match existing patterns (Protocols in `backends/*/base.py`, factories in `main.py`).

## Scheduler changes — scope

- **Schedule / retention**: `config.py`, `include_extended` logic in `main.py`, tests under `tests/`.
- **Archive contents / SQLite hot backup**: `backup/archiver.py`, `tests/test_archiver.py`.
- **Local vs S3**: `S3_BUCKET` set in env → S3; otherwise `./backups` in the container. Backends: `backends/storage/local.py`, `s3.py`.
- **Healthchecks**: optional `HEALTHCHECKS_PING_URL`; ping failures do not abort the backup.

Do not add dependencies for a few lines of code. Do not refactor docker-compose or image tags unless the user asks.

## Docker / production

- Images use **pinned versions** (tags in `docker-compose.yml`) — do not bump versions for small fixes unless the user wants that.
- Scheduler: build from `scheduler/Dockerfile`, `CMD`: `python -m scheduler.main`; mount `vw-data` ro, `backups` rw.
- Vaultwarden is only reachable via the Tailscale stack; do not suggest exposing ports on the LAN.

## Security (non-negotiable)

- Never commit `.env`, Tailscale keys, archive passwords, AWS credentials, `vw-data/` dumps, or backups.
- Do not log `SecretStr` values, passwords, or tokens.
- Empty `ARCHIVE_PASSWORD` = unencrypted archive (only deliberately, per README).
- After first Vaultwarden signup: `SIGNUPS_ALLOWED=false` (on the Pi, not in the repo).

## Git

Commit and push only when the user explicitly asks. Use `gh` for PRs if they request it.

## Test map

- `tests/test_config.py` — env / validation
- `tests/test_archiver.py` — backup packaging
- `tests/test_main.py` — schedule and job
- `tests/backends/` — storage and monitoring
