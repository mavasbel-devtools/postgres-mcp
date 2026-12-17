# Decisions

Binding decisions, newest evidence first. Each line is a decision with the
date it took effect and the commit that introduced it. Commit SHAs are full.

- **2026-11-24** · `f3a318153d28447a02930135ea1435abfbd4964f` — License the
  project GPL-3.0-or-later, declared in `LICENSE` and `pyproject.toml`.
- **2026-11-24** · `dcfb71f85953f46d543ebd5627f2426b782ef547` — Pin three
  runtime dependencies exactly (`mcp==2.3.0`, `pglast==8.9`,
  `psycopg[binary]==3.3.9`), require Python 3.12 or newer, and add no other
  runtime dependency.
- **2026-11-24** · `dcfb71f85953f46d543ebd5627f2426b782ef547` — Enforce
  100 % line and branch coverage on every default `pytest` run through
  `addopts` in `pyproject.toml`.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Use the
  hexagonal layout: a pure domain package, one outbound port `ExecutorPort`,
  the stdio handler as inbound adapter and only MCP SDK importer, and
  `main/server.py` as the single composition root.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Close writes
  by default; only the exact value `1` in `PG_ALLOW_WRITES` opens them.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Decide the
  gate on parsed node types from `pglast`, not on SQL text; while closed,
  allow one `SELECT` or one option-less `EXPLAIN` over it, with no `INTO`,
  no locking clause and only `SelectStmt` CTE bodies.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Keep the
  dangerous-function denylist enforced in both gates; the open gate lifts only
  the statement-type restriction.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Require
  exactly one statement per call, enforced twice: `n_stmts == 1` in the
  classifier and extended-protocol prepare (`prepare=True`,
  `prepare_threshold = 0`) in the executor.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Open one new
  connection per call, use a read-only transaction while the gate is closed,
  roll back when closed, and close the connection on every path.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Fix
  `ROW_CAP = 500` and `TIMEOUT_MS = 15000` as module constants rather than
  configuration.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Make the
  database role the final enforcement layer, provisioned by
  `sql/create_readonly_role.sql` with paired `grant_writes.sql` and
  `revoke_writes.sql` exercises.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Read
  configuration from the environment only, require `PG_USER` and
  `PG_PASSWORD`, default host `127.0.0.1`, port `5423` and database
  `postgres`, and never accept credentials as tool arguments.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Return
  failures as `isError` envelopes: denials verbatim, database errors as
  SQLSTATE plus message, and configuration errors as process exit code 2 with
  one stderr line.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — State in the
  tool description that result values are untrusted data and must not be
  followed as instructions.
- **2026-11-24** · `5f90853a6c786dd74842d14191c4af9acfa9d702` — Run four test
  tiers (unit, component, live, e2e), confine live and e2e database work to
  the local `postgres` container and the `postgres` database, and always drop
  temporary roles.
- **2026-11-24** · `f0b53511b2767a71770a4488396bc036f556d3b9` — Keep one
  `.feature` file per use case with exactly one positive and one negative
  scenario, and check the inventory with `scripts/test_granularity.py`.
