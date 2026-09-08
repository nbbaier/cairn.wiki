# Storage engine

Active contributors: Nico Baier

## Purpose

The storage engine is the `cairndb-core` implementation of Cairn's embedded
temporal document database. It owns the SQLite connection, physical schema,
automatic history capture, transaction metadata, document materialization, and
current or time-travel reads. The public behavior is summarized in the
[temporal versioning feature page](features--temporal-versioning) and the
[cairndb-core package page](packages--cairndb-core); this page focuses on
the internal boundaries and invariants.

The engine is intentionally schema-last for documents: creating a logical
table is enough to create its physical structures, and the first insert can
create them automatically. It is not a general-purpose SQL database layer.

## Directory layout

```text
cairndb-core/src/lib.rs         # Module visibility and public re-exports
cairndb-core/src/db.rs          # Database, connection lifecycle, and core API
cairndb-core/src/schema.rs      # Identifier validation, DDL, triggers, indexes
cairndb-core/src/storage.rs     # CRUD, reads, erasure, temporal predicates
cairndb-core/src/versioning.rs  # begin_write, commit, rollback
cairndb-core/src/document.rs    # Document and QueryResult materialization
cairndb-core/src/error.rs       # Core Result and error variants
```

`cairndb-core/src/db.rs` owns one `rusqlite::Connection` behind a
`Mutex`, plus a mutex-protected cache of known logical table names. It
initializes WAL mode and the system tables, then delegates operations to
`cairndb-core/src/schema.rs` and `cairndb-core/src/storage.rs`.

## Key abstractions

### Logical tables and physical tables

A logical table named `events` is represented by:

- `_events_current`, which contains the latest non-erased version of each
  document.
- `_events_history`, an append-only record of superseded current rows.

The current table has `_id`, JSONB `_data`, integer `_valid_from`, and integer
`_txn_id`. History adds integer `_valid_to` and text `_op`. The history index
`_events_history_idx` covers `(_id, _valid_from, _valid_to)`.

`cairndb-core/src/schema.rs` creates both tables with `IF NOT EXISTS`, installs
BEFORE UPDATE and BEFORE DELETE triggers, and caches the logical table name
after successful creation. The cache is an optimization only: the DDL remains
idempotent if a fresh cache is used.

### System tables

Every opened database has these four Cairn-owned tables:

| Table | Role |
| --- | --- |
| `_transactions` | Committed write metadata: autoincrement `txn_id`, epoch-millisecond `timestamp`, and optional metadata. |
| `_schema_registry` | Reserved schema-inference metadata keyed by logical table and JSON key path. |
| `_erasure_log` | Audit record for permanent erasures. |
| `_cairn_tx_context` | The single active write's `txn_id` and timestamp, read by history triggers. |

`_cairn_tx_context` is a regular `main`-schema table, not a temporary table.
SQLite triggers on `main` tables cannot reference `temp` objects. A
single-row context is safe because `cairndb-core/src/db.rs` serializes all
access through the connection mutex.

### Current, history, and temporal reads

`cairndb-core/src/storage.rs` exposes distinct read shapes:

- `query` and `get` read only current rows.
- `query_all` returns history rows followed by current rows. History documents
  expose `_op` and `valid_to`; current documents do not.
- `query_at` includes history rows where
  `_valid_from <= timestamp AND _valid_to > timestamp`, and current rows where
  `_valid_from <= timestamp`. The start boundary is inclusive.
- `query_between` uses the half-open interval `[from, to)`: history rows satisfy
  `_valid_from < to AND _valid_to > from`, and current rows satisfy
  `_valid_from < to`. Reversed or equal bounds return an empty result.

SQLite stores integer epoch milliseconds. The public core methods accept only
the exact UTC form `YYYY-MM-DDTHH:MM:SS.mmmZ`; conversion is performed in
`cairndb-core/src/storage.rs` and document timestamps are formatted in
`cairndb-core/src/document.rs`.

## How it works

### Write protocol

All insert, update, delete, and erase operations use the same transaction
protocol. `cairndb-core/src/versioning.rs` starts a SQLite transaction, clears
stale context, inserts a row into `_transactions`, and writes the resulting
`(txn_id, timestamp)` to `_cairn_tx_context`. The storage operation then runs
its DML. BEFORE UPDATE and BEFORE DELETE triggers copy the old row to history,
using the context values for `_valid_to` and `_txn_id`. Successful writes call
`commit`; DML failures call `rollback`.

```mermaid
sequenceDiagram
    participant API as cairndb-core/src/db.rs
    participant Store as cairndb-core/src/storage.rs
    participant Tx as cairndb-core/src/versioning.rs
    participant Current as _table_current
    participant Trigger as BEFORE UPDATE/DELETE
    participant History as _table_history
    participant SQLite

    API->>Store: insert/update/delete/erase
    Store->>Tx: begin_write()
    Tx->>SQLite: BEGIN; _transactions; _cairn_tx_context
    Store->>Current: DML
    Current->>Trigger: fire for UPDATE or DELETE
    Trigger->>History: copy OLD row with tx metadata
    Store->>Tx: commit() or rollback()
    Tx->>SQLite: COMMIT or ROLLBACK
    Tx->>SQLite: clear _cairn_tx_context after COMMIT
```

The context is present during DML and is empty after either a successful
commit cleanup or rollback. A failed `begin_write` rolls back its own setup.
An insert has no BEFORE INSERT history trigger, so its first version lives in
the current table. An update moves the superseded version to history with
`_op = 'UPDATE'`; a delete moves it with `_op = 'DELETE'`.

`erase` is different from a soft delete: it deletes the current row, removes
all history rows for that document (including any row created by the delete
trigger), and writes `_erasure_log`. It is idempotent for a missing table or
document.

### Read and materialization path

Each storage read validates the logical table name and checks that the
physical current table exists before interpolating a physical table identifier.
Values and document IDs are passed as SQLite parameters. Rows are decoded from
JSON and must materialize as JSON objects; a non-object stored value is
reported as corrupted data rather than silently changing the document shape.

`cairndb-core/src/storage.rs` performs temporal predicates in SQL after parsing
the public ISO timestamp into epoch milliseconds. It does not put ISO parsing
or formatting into SQLite.

## Schema and transaction invariants

These invariants are part of the storage contract:

1. `validate_table_name` in `cairndb-core/src/schema.rs` is the only allowlist
   for interpolated logical table names. It accepts exactly
   `^[a-zA-Z_][a-zA-Z0-9_]*$`; do not bypass or weaken it.
2. Each logical table has separate current and history tables. Current state
   excludes soft-deleted rows; superseded rows remain queryable through
   history until permanently erased.
3. BEFORE UPDATE and BEFORE DELETE triggers must be able to read one
   `_cairn_tx_context` row. Core writes must call `begin_write` before DML and
   `commit` or `rollback` afterward.
4. `_transactions` and document version metadata use integer epoch milliseconds;
   the public boundary uses the exact UTC ISO representation above.
5. The `Database` connection mutex permits one active writer, which makes the
   regular single-row transaction context correct. Changes to connection
   ownership or concurrency must revisit this assumption.
6. Schema creation is idempotent. A failed table-name validation must happen
   before any generated SQL is executed.

## Integration points

- `cairndb/src/lib.rs` wraps `cairndb_core::Database` and exposes the core
  methods as the public Rust API.
- `cairndb/src/sql.rs` dispatches parsed `Select` temporal clauses to
  `query`, `query_at`, `query_between`, or `query_all`, and dispatches
  `Insert` to `insert`.
- `cairndb-parser` does not depend on the core. SQL becomes typed IR before
  this system sees it; see [parser and dispatch](systems--parser-dispatch).
- The [architecture overview](overview--architecture) shows the same
  boundary at workspace level, and [patterns and conventions](how-to-contribute--patterns-and-conventions)
  records the required transaction and validation conventions.

## Entry points for modification

- Change physical table columns, trigger SQL, system tables, or identifier
  validation in `cairndb-core/src/schema.rs`. Update schema tests and check
  every generated identifier path.
- Change CRUD, query semantics, erasure, JSON materialization, or timestamp
  parsing in `cairndb-core/src/storage.rs`. Preserve parameter binding for
  values and the current/history predicates.
- Change transaction setup or cleanup in `cairndb-core/src/versioning.rs`.
  Verify context visibility during triggers, commit cleanup, rollback cleanup,
  and transaction ID monotonicity.
- Change the core Rust surface or connection lifecycle in
  `cairndb-core/src/db.rs`; then update the facade in `cairndb/src/lib.rs` and
  SQL mappings in `cairndb/src/sql.rs` as needed.
- Add behavior tests beside the implementation in
  `cairndb-core/src/`, and add cross-crate coverage in `cairndb/tests/`.
  Run the workspace checks described in [development conventions](how-to-contribute--patterns-and-conventions).

## Key source files

| Source file | Responsibility |
| --- | --- |
| [`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs) | Owns the SQLite connection and table cache; initializes WAL and system tables; delegates the core API. |
| [`cairndb-core/src/schema.rs`](../../cairndb-core/src/schema.rs) | Validates table names and creates physical current/history tables, triggers, indexes, and system tables. |
| [`cairndb-core/src/storage.rs`](../../cairndb-core/src/storage.rs) | Implements insert, update, delete, erase, get, current/history reads, temporal predicates, and ISO parsing. |
| [`cairndb-core/src/versioning.rs`](../../cairndb-core/src/versioning.rs) | Implements `begin_write`, `commit`, `rollback`, and transaction-context lifecycle. |
| [`cairndb-core/src/document.rs`](../../cairndb-core/src/document.rs) | Defines document/query result values and public timestamp materialization. |
| [`cairndb-core/src/error.rs`](../../cairndb-core/src/error.rs) | Defines storage errors such as missing tables/documents, invalid names, timestamps, and corrupted data. |
| [`cairndb/src/lib.rs`](../../cairndb/src/lib.rs) | Public facade that re-exports core document/result types and wraps `cairndb_core::Database`. |
| [`cairndb/src/sql.rs`](../../cairndb/src/sql.rs) | Maps parser IR to core operations. |
