# Operations

This server runs as a local stdio process against a PostgreSQL instance. It
opens a connection per call, keeps no state between calls and listens on no
port; all data stays in the database it connects to.

## Configuration

There is no configuration file and no command-line flag. The six `PG_*`
environment variables listed under Configure in `README.md` are the whole
configuration; the server reads them once at startup.

Operational requirements on the database side:

- The role named by `PG_USER` can log in with a password over TCP from the
  host that runs the server.
- The role holds `CONNECT` on the database, `USAGE` on the schema, and
  `SELECT` on the tables the client may read (the provisioning script below
  grants these).
- The role is not a member of `pg_read_server_files`, `pg_write_server_files`,
  `pg_execute_server_program` or `pg_signal_backend`, and holds no `EXECUTE`
  on the functions revoked by the provisioning script.

## Provision the role

```sh
psql -v role=curso_mcp -v password="$(openssl rand -base64 24)" \
     -v schema=public -f sql/create_readonly_role.sql
```

The script is idempotent: re-running it resets the role's password, flags,
grants and settings. It takes three psql variables — `role`, `password`,
`schema` — and does the following:

- creates or alters the role as `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE`;
- grants `CONNECT` on the current database, `USAGE` on the schema, and
  `SELECT` on all present and future tables in the schema;
- revokes `CREATE` on the schema;
- sets `default_transaction_read_only = on` and `statement_timeout = 15s` for
  the role (the timeout matches the executor constant `TIMEOUT_MS`);
- revokes the server-file and signal role memberships, and `EXECUTE` on the
  dangerous functions it finds in `pg_catalog`.

Functions granted to `PUBLIC` cannot be fenced by a per-role `REVOKE`; the
classifier denylist covers those.

Generate the password outside this repository and keep it in the environment
of the MCP client only. Never pass it as a tool argument.

## Write exercises

Writes are closed by default. To exercise a write path with the gate open,
grant on one table, run the exercise, then revoke:

```sh
psql -v role=curso_mcp -v table=public.cuenta_p07 -f sql/grant_writes.sql
# run the exercise with PG_ALLOW_WRITES=1
psql -v role=curso_mcp -v table=public.cuenta_p07 -f sql/revoke_writes.sql
```

Both scripts take `role` and `table`; the table may be bare or
schema-qualified. The grant covers `INSERT`, `UPDATE` and `DELETE` on that one
table and sets the role's `default_transaction_read_only = off`; the revoke
removes exactly those grants and restores `default_transaction_read_only = on`.
Re-running a revoke over an already revoked table warns and exits 0.

Opening `PG_ALLOW_WRITES` without the grant leaves the role as the last layer:
the write fails with `42501`.

## Run and verify

```sh
PG_HOST=127.0.0.1 PG_PORT=5423 PG_USER=curso_mcp PG_PASSWORD="$PG_PASSWORD" \
  uv run postgres-mcp
```

A missing or invalid variable prints one line to stderr and exits with code 2,
for example:

```
postgres-mcp: missing required variable: PG_USER
```

Verification, in order:

1. The process starts and stays in the stdio loop (no exit within a few
   seconds, no stderr line).
2. The client lists one tool, `execute_sql`.
3. `execute_sql` with `SELECT 1` returns one row.
4. `execute_sql` with `INSERT INTO t VALUES (1)` while writes are closed
   returns `rejected: InsertStmt is not allowed while PG_ALLOW_WRITES is
   closed`.

## Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| Exit code 2, `missing required variable: <NAME>` | Variable unset or empty | Set it in the client environment |
| Exit code 2, `invalid PG_PORT '<value>': must be 1-65535` | Port not an integer in range | Correct `PG_PORT` |
| Tool error starting `28P01` | Wrong password or unknown role | Reset the password with the provisioning script |
| Tool error starting `42501` | Role lacks the privilege for the statement | Grant `SELECT`/`USAGE` as needed; grant writes only for an exercise |
| Tool error starting `25006` | Write attempted in a read-only session | Expected while writes are closed; run `grant_writes.sql` for the exercise |
| Tool error starting `57014` | Statement exceeded 15 s | Narrow the query; the timeout is a constant |
| Tool error starting `42601` | More than one statement, or invalid SQL reaching the server | Send one statement per call |
| Tool error `? <message>` | Driver raised without a SQLSTATE, usually an unreachable host or port | Check that the host and port accept TCP connections |
| Result has `truncated: true` | More than 500 rows matched | Aggregate or narrow the query |
| A write is rejected while `PG_ALLOW_WRITES=1` | A denylisted function or a blocked statement type | Read the denial; the open gate still blocks `SET`, `DISCARD`, `DO` and transactions |
| Client cannot start the process | Wrong working directory or command | Register `uv run postgres-mcp` with the repository as the working directory |

## State, backup and restore

The server stores nothing: no cache, no queue, no file, no session state. All
data and all backups belong to the PostgreSQL instance it connects to, so
backup and restore follow that instance's own procedure and are outside this
repository.

The only objects the repository's scripts create or change are the database
role named by `PG_USER` and its grants and role-level settings. To restore
that access after a loss, re-run `sql/create_readonly_role.sql`. To close a
write exercise that was left open, run `sql/revoke_writes.sql`.

## Live and e2e test environment

The live tier and the database-backed e2e scenarios expect a Docker container
named `postgres` that answers `docker exec postgres true`, accepts
`docker exec postgres psql -U postgres` over its local socket, and serves TCP
on `127.0.0.1:5423`. They use only the `postgres` database, create only
temporary roles and tables of their own (`pgmcp_live_*`, `pgmcp_e2e_*`), keep
the generated password in memory, and drop everything at teardown. When the
container is down, both tiers skip with the reason recorded in
`tests/live/conftest.py` (`REASON_DOWN`).
