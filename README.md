# postgres-mcp

An MCP (Model Context Protocol) server that exposes one tool, `execute_sql`,
over stdio for PostgreSQL. Writes are closed by default: a statement must pass
a layered gate before it runs — a parse-based classifier (`pglast`), a
read-only transaction, and a least-privilege database role.

## Why it exists

An AI client can answer questions about a database only if it can query one.
Handing it a full-privilege connection exposes the database to mistakes and to
text planted in query results. This server instead gives the client a single
tool whose safety is decided by code, never by the model: the statement is
parsed and classified before execution, results are bounded, and the database
role is the final layer. The rules are in [docs/architecture.md](docs/architecture.md)
and the binding decisions in [docs/decisions.md](docs/decisions.md).

## Prerequisites

- Python 3.12 or newer (`requires-python` in `pyproject.toml`).
- [uv](https://docs.astral.sh/uv/) for install, run and test commands.
- A PostgreSQL server reachable over TCP and a `LOGIN` role for the server.
  Provision the role with `sql/create_readonly_role.sql`
  (see [docs/operations.md](docs/operations.md)).
- Docker container named `postgres` for the live and e2e test tiers only
  (the tiers skip themselves when it is down).

## Install

```sh
git clone https://github.com/mavasbel-devtools/postgres-mcp
cd postgres-mcp
uv sync
```

## Configure

Configuration comes from the environment only; credentials are never tool
arguments.

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `PG_HOST` | no | `127.0.0.1` | Database host |
| `PG_PORT` | no | `5423` | Database port, 1–65535 |
| `PG_USER` | yes | — | Database role |
| `PG_PASSWORD` | yes | — | Role password |
| `PG_DBNAME` | no | `postgres` | Database name |
| `PG_ALLOW_WRITES` | no | unset | Writes open only when the value is exactly `1` |

A missing `PG_USER` or `PG_PASSWORD`, a non-numeric or out-of-range
`PG_PORT`, or an empty `PG_HOST`/`PG_DBNAME` stops the process with exit
code 2 and one line on stderr.

## Run

```sh
uv run postgres-mcp
```

The process speaks MCP over stdio; startup configuration errors go to stderr,
so they never corrupt the protocol stream. Register it in an MCP client as a
local stdio server; the arguments and environment are the ones above:

```jsonc
{
  "mcp": {
    "servers": {
      "postgres": {
        "type": "local",
        "command": ["uv", "run", "postgres-mcp"],
        "cwd": ".",
        "environment": {
          "PG_HOST": "127.0.0.1",
          "PG_PORT": "5423",
          "PG_USER": "{env:PG_USER}",
          "PG_PASSWORD": "{env:PG_PASSWORD}",
          "PG_DBNAME": "postgres"
        }
      }
    }
  }
}
```

The client field names above follow the OpenCode MCP schema recorded in
`docs/reference/2026-11-23-22-18-opencode-mcp-config.md`; other clients use
the same command, working directory and environment with their own config
syntax.

## Test

```sh
uv run pytest                              # unit + component + e2e, 100 % coverage gate
uv run pytest --no-cov tests/live          # live tier against the real database
uv run python scripts/test_granularity.py   # feature-file inventory check
uv run ruff check src                       # lint
uv run mypy src                             # typecheck
```

`uv run pytest` enforces 100 % line and branch coverage through `addopts` in
`pyproject.toml`. The live tier and the database-backed e2e scenarios skip
with one reason when `docker exec postgres true` fails. Last run in this
checkout with the container down: 256 passed, 67 skipped, exit code 0.

The tiers and their responsibilities are described in
[docs/architecture.md](docs/architecture.md).

## Layout

```
src/postgres_mcp/
  domain/classifier.py        SQL gate: classify(sql, allow_writes) -> Verdict
  domain/config.py            PG_* environment loader
  application/ports.py        ExecutorPort, QueryResult (outbound port)
  infrastructure/adapters/    stdio handler; psycopg executor
  main/server.py              composition root and entry point
sql/                          read-only role plus grant/revoke scripts
tests/                        unit, component, live and e2e tiers
tests/features/               one .feature file per use case
scripts/test_granularity.py   scenario and binding inventory
docs/                         architecture, operations, decisions, reference
```

## Documentation

- [docs/architecture.md](docs/architecture.md) — product tree, modules, ports,
  dependencies, failure modes.
- [docs/operations.md](docs/operations.md) — configuration, role
  provisioning, write exercises, troubleshooting.
- [docs/decisions.md](docs/decisions.md) — binding decisions with date and
  commit.
- `AGENTS.md` — working rules for agents in this repository.
- `docs/reference/` — fetched third-party documentation with URL, date and
  SHA-256.

## License

GPL-3.0-or-later; the full text is in `LICENSE` and the `license` field of
`pyproject.toml`.
