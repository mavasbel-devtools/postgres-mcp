# Architecture

`postgres-mcp` is one process that serves one MCP tool, `execute_sql`, over
stdio. It owns no state: every call opens a database connection, runs at most
one statement, and closes the connection.

## Product tree

### Root

**N0 postgres-mcp server** — exposes PostgreSQL reads, and opt-in writes, to an
MCP client through one tool whose safety is enforced by code. Input: one SQL
string per `execute_sql` call. Output: one result set or one error envelope.

### Features

| Feature | Purpose | Use cases |
|---|---|---|
| Read path | Serve allowed SQL with bounded cost and bounded output | `read-ok`, `read-catalog`, `read-capped`, `read-timeout` |
| Write gate | Deny every non-read statement and every denylisted function while `PG_ALLOW_WRITES` is not exactly `1` | `write-denied-default`, `write-smuggled`, `dangerous-function`, `write-allowed-when-open`, `single-statement` |
| Configuration | Read all settings from the environment and fail loudly on malformed values | `config-env` |
| Role layer | Make a least-privilege database role the final enforcement layer | `role-readonly`, `role-grant-revoke` |

### Use cases

Each use case is one `.feature` file under `tests/features/` with exactly one
positive and one negative scenario.

| Use case | Input | Positive observable | Negative observable |
|---|---|---|---|
| `read-ok` | `SELECT 1` | rows `[(1,)]` | connection error, nothing runs |
| `read-catalog` | catalog `SELECT` | catalog rows | parse-error text |
| `read-capped` | over-cap `SELECT` | `truncated` true, at most 500 rows | cap bypass still flagged |
| `read-timeout` | slow allowed `SELECT` | rows within budget | `57014` timeout |
| `write-denied-default` | `INSERT` etc., gate closed | denial naming the node type | comment-obfuscated write still denied |
| `write-smuggled` | write hidden in read-shaped syntax | denial naming the node | stacked or utility write path denied |
| `dangerous-function` | `SELECT` calling a denylisted function | function denial | function hidden in `FROM` or schema-qualified, still denied |
| `write-allowed-when-open` | write SQL, gate open | write applied | denylisted function still denied |
| `single-statement` | one statement / two statements | single statement passes | `exactly one statement is required, got 2` |
| `config-env` | process environment | valid config connects | fixed config error |
| `role-readonly` | role credentials | reads return rows; `INSERT` → `42501` | wrong password → `28P01` |
| `role-grant-revoke` | grant then revoke scripts | granted `INSERT` applied | post-revoke `INSERT` → `42501` |

### Components

| Component | Responsibility |
|---|---|
| Classifier | Pure function deciding allow/deny for `(sql, allow_writes)`, no I/O |
| Executor | Run one allowed statement on a fresh connection with bounded cost and output |
| Config loader | Validate `PG_*` values into a frozen typed config |
| stdio adapter | Own the MCP SDK surface; classify, execute, render |
| Role scripts | Create the read-only role idempotently; open and close one write exercise |

## Architecture tree

Module paths are relative to `src/postgres_mcp/`.

| Module | Responsibility | Imports (third party) |
|---|---|---|
| `domain/classifier.py` | `classify(sql, allow_writes) -> Verdict`; `Verdict`; `DENIED_FUNCTIONS`. Walks the parsed tree for denied function calls, rejects `INTO`, locking clauses and non-`SelectStmt` CTE bodies. | `pglast` |
| `domain/config.py` | `PostgresConfig`, `load_config(env) -> PostgresConfig`, `ConfigError`. Defaults, range checks, fixed error texts. | — |
| `application/ports.py` | `ExecutorPort` (abstract, one method) and `QueryResult`. | — |
| `infrastructure/adapters/postgres.py` | `PsycopgExecutor`, the only `ExecutorPort` implementation; constants `TIMEOUT_MS = 15000`, `ROW_CAP = 500`. | `psycopg` |
| `infrastructure/adapters/stdio.py` | `handle_execute_sql(sql, config, executor)`; the only module importing the MCP SDK. | `mcp` |
| `main/server.py` | `build_server()` loads config, builds the executor, registers `execute_sql`; `main()` runs the stdio loop and turns `ConfigError` into exit code 2. | `mcp` |
| `main/__init__.py` | Re-exports `main` as the `postgres-mcp` script entry point. | — |
| `scripts/test_granularity.py` | Checks that every feature file has one positive and one negative scenario and a component and live binding. | — |
| `sql/create_readonly_role.sql` | Creates or refreshes the read-only role: `SELECT`/`USAGE`/`CONNECT` only, `default_transaction_read_only = on`, `statement_timeout = 15s`, revoked dangerous functions and server-file roles. | — |
| `sql/grant_writes.sql` | Grants `INSERT`, `UPDATE`, `DELETE` on one table and sets `default_transaction_read_only = off` for a write exercise. | — |
| `sql/revoke_writes.sql` | Reverses `grant_writes.sql` and restores `default_transaction_read_only = on`. | — |

## Ports and adapters

There is one abstraction in the design: one outbound port. The inbound side is
a concrete handler.

| Side | Seam | Type | Implementation |
|---|---|---|---|
| Inbound | MCP stdio | concrete function, no interface | `infrastructure/adapters/stdio.py` `handle_execute_sql` |
| Outbound | Database executor | abstract base class `ExecutorPort` | `infrastructure/adapters/postgres.py` `PsycopgExecutor` |

`main/server.py` is the only composition root: it constructs `PsycopgExecutor`
and registers the tool closure. Outside these modules, no module constructs an
executor, reads the environment, or imports psycopg or the MCP SDK.

## Request flow

1. `execute_sql(sql)` calls `handle_execute_sql`.
2. `classify(sql, config.allow_writes)` returns a `Verdict`. A denial raises
   `ToolError` with the verbatim denial text; nothing reaches the database.
3. An allowed callback calls `executor.execute(sql, read_only=not allow_writes)`.
4. Any executor exception becomes a `ToolError` carrying
   `<sqlstate> <message>`, where `sqlstate` falls back to `?`.
5. Success returns `{columns, rows, truncated, row_count}`.

The tool description tells the client that every value in the result is
untrusted data and must not be followed as instructions.

## Gate rules

Both gates parse with `pglast.parse_sql` and require exactly one statement, so
keywords hidden in comments, quoted identifiers or string literals cannot
smuggle a statement type or a function name past the check.

| Gate | State | Allowed statement | Denied |
|---|---|---|---|
| Closed | `PG_ALLOW_WRITES` is anything but exactly `1` | one `SELECT` (covers `VALUES` and `TABLE`), or one `EXPLAIN` with no options over such a `SELECT`; no `INTO`, no locking clause, every CTE body a `SELECT` | every other top-level node |
| Open | `PG_ALLOW_WRITES` is exactly `1` | one statement of any type | `TransactionStmt`, `VariableSetStmt`, `DiscardStmt`, `DoStmt` |

The function denylist applies in both gates. A call is matched by the
lowercased last part of its qualified name:

```
pg_read_file pg_read_binary_file pg_ls_dir pg_stat_file set_config
pg_terminate_backend pg_cancel_backend pg_reload_conf pg_rotate_logfile
pg_sleep pg_signal_backend nextval currval setval lastval lo_* dblink*
```

Entries ending in `*` match as a prefix.

The executor enforces the single-statement rule again: `prepare=True` with
`prepare_threshold = 0` makes the server parse the input as one prepared
statement, so stacked input fails at Parse with `42601` and nothing runs.

## Result and error contract

Success: `{columns: [str], rows: [[value]], truncated: bool, row_count: int}`.
At most `ROW_CAP` (500) rows are returned; `truncated` is true when the server
held a 501st row. A statement with no result set returns empty `columns` and
`rows` and `row_count` from the cursor's row count, floored at 0.

Error texts, produced in one place each:

| Kind | Text |
|---|---|
| Denied statement | `rejected: <NodeType> is not allowed while PG_ALLOW_WRITES is closed` |
| Denied function | `rejected: function <name> is not allowed while PG_ALLOW_WRITES is closed` |
| More than one statement | `rejected: exactly one statement is required, got <n>` |
| Unparsable SQL | `rejected: could not parse SQL: <detail>` |
| Database error | `<sqlstate> <message>` |
| Missing environment value | `missing required variable: <NAME>` |
| Invalid port | `invalid PG_PORT '<value>': must be 1-65535` |

Denials and database errors reach the client as `isError` results. Config
errors stop the process before the stdio loop starts.

## External dependencies

| Dependency | Version | Used in | Why this one |
|---|---|---|---|
| `mcp` | 2.3.0 | `infrastructure/adapters/stdio.py`, `main/server.py` | Provides the stdio transport and the `MCPServer` tool API |
| `pglast` | 8.9 | `domain/classifier.py` | Exposes real PostgreSQL node types and function calls, so classification is structural rather than textual |
| `psycopg[binary]` | 3.3.9 | `infrastructure/adapters/postgres.py` | Extended-protocol `execute` and the `read_only` connection attribute |
| `hatchling` | unpinned | `pyproject.toml` | Builds the wheel from `src/postgres_mcp` |

No other runtime dependency exists: no ORM, no connection pool, no retry, no
migration framework, no validation library. Development tools (pytest, pytest
asyncio, pytest-cov, pytest-bdd, ruff, mypy) are pinned exactly in
`dependency-groups.dev`.

## Failure modes

| Failure | Detected by | Client sees | Containment |
|---|---|---|---|
| Missing or malformed configuration | `load_config` | one stderr line, process exit code 2 | Server never starts |
| SQL does not parse | `classify` | `rejected: could not parse SQL: …` | Nothing runs |
| More than one statement | `classify`; `psycopg` Parse | `exactly one statement is required` or `42601` | Nothing runs |
| Denied statement type | `classify` | node denial | Nothing runs |
| Denylisted function | `classify` | function denial | Nothing runs |
| Database unreachable | `psycopg.connect` | `<sqlstate> <message>`, or `? <message>` when the driver exposes no SQLSTATE | No statement runs |
| Authentication failure | `psycopg.connect` | `<sqlstate> <message>`, for example `28P01` | No statement runs |
| Permission denied by the role | PostgreSQL | `42501` plus message | Final layer holds even with the gate open |
| Write attempted in a read-only session | PostgreSQL | `25006` plus message | Server-side check |
| Statement exceeds 15 s | PostgreSQL | `57014` plus message | `statement_timeout` on the connection |
| Result exceeds the cap | `PsycopgExecutor` | `truncated: true`, 500 rows | Bounded context use |

## Tests

| Tier | Directory | Scope |
|---|---|---|
| Unit | `tests/unit` | One behaviour per module, no I/O |
| Component | `tests/component` | Feature scenarios with a scripted fake `ExecutorPort`; `features/` binds the `.feature` files |
| Live | `tests/live` | Real PostgreSQL through the executor, against the `postgres` database of the local container |
| E2E | `tests/e2e` | Real composition root; each database scenario runs in-process and again over stdio through the official MCP client |

`pyproject.toml` sets `testpaths` to unit, component and e2e and enforces
100 % line and branch coverage on every run. The live tier is opt-in. The live
and e2e fixtures skip themselves, with one reason, when `docker exec postgres
true` fails. `scripts/test_granularity.py` fails when a feature file lacks a
scenario polarity or a component or live binding.
