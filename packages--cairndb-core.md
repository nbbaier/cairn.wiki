# cairndb-core
Active contributors: Nico Baier

## Purpose

`cairndb-core` is Cairn's storage engine. It owns the `rusqlite` connection, system tables, per-logical-table current and history tables, versioning triggers, CRUD operations, and temporal reads. It exposes a Rust API without knowing anything about SQL parsing or the public facade.

The crate is schema-last: an insert into a valid new logical table creates its physical tables automatically. Documents are JSON objects with generated UUIDv7 IDs. See [data models](reference--data-models) for the logical and physical representations and [temporal versioning](features--temporal-versioning) for the user-visible history model.

## Directory layout

- `cairndb-core/src/db.rs` defines the public storage `Database` and coordinates the connection and table cache.
- `cairndb-core/src/schema.rs` validates logical names and builds physical tables, indexes, triggers, and system-table DDL.
- `cairndb-core/src/storage.rs` implements insert, update, delete, erase, point lookup, current queries, and temporal queries.
- `cairndb-core/src/versioning.rs` implements the write transaction protocol and transaction context.
- `cairndb-core/src/document.rs` defines `Document`, `QueryResult`, and timestamp formatting.
- `cairndb-core/src/error.rs` defines the core error surface.
- `cairndb-core/src/lib.rs` exposes the public types and keeps schema, storage, and versioning modules private.

## Key abstractions

- `Database` wraps one `rusqlite::Connection` in a `Mutex` and caches known logical table names. It is `Send + Sync`; all public operations serialize access to the connection.
- `Document` contains an ID, JSON object data, the version's system time, and transaction ID. History documents additionally expose `op()` and `valid_to()`.
- `QueryResult` owns zero or more `Document` values and supports length, emptiness, borrowed iteration, and consuming iteration.
- A logical table named `events` maps to `_events_current` and `_events_history`. Current rows contain `_id`, `_data`, `_valid_from`, and `_txn_id`; history rows add `_valid_to` and `_op`.
- The system tables are `_transactions`, `_schema_registry`, `_erasure_log`, and `_cairn_tx_context`. The schema registry exists for future metadata use; the transaction context is consumed by versioning triggers.
- `validate_table_name` accepts only the shape `^[a-zA-Z_][a-zA-Z0-9_]*$`. This allowlist is required before any generated SQL interpolates a logical name.

## How it works

### Opening and creating schema

`Database::open` validates that a file path's parent exists, opens SQLite, enables WAL mode, and initializes system tables. `open_in_memory` follows the same initialization path without a file. `create_table` calls the idempotent schema builder; `insert` uses the same builder to auto-create a logical table.

### Writing

Every insert, update, delete, and erase follows the transaction protocol:

1. `versioning::begin_write` starts a SQLite transaction, records a row in `_transactions`, and writes the current transaction ID and epoch-millisecond timestamp to `_cairn_tx_context`.
2. `storage` performs DML against the logical table's current table.
3. BEFORE UPDATE and BEFORE DELETE triggers copy the old row into the history table with the operation and end-of-validity timestamp.
4. `versioning::commit` commits and clears the context. DML failures call `rollback`.

Inserts generate UUIDv7 IDs and require a JSON object. Updates use JSON Merge Patch semantics, so a `null` patch value removes a key while omitted keys remain. `delete` is a soft delete: it removes current state but leaves a DELETE history row. `erase` removes current and all history rows and records an audit entry in `_erasure_log`; it is idempotent for missing tables or documents.

### Reading

`get` and `query` read only current, non-deleted rows. `query_all` returns history rows followed by current rows, preserving history metadata without adding it to the user JSON object. `query_at` selects versions valid at an inclusive timestamp. `query_between` selects versions active during the half-open interval `[from, to)`. Public timestamps use exactly `YYYY-MM-DDTHH:MM:SS.mmmZ`; SQLite stores integer epoch milliseconds and conversion stays in Rust.

The public methods are `open`, `open_in_memory`, `create_table`, `insert`, `update`, `delete`, `erase`, `get`, `query`, `query_all`, `query_at`, and `query_between`.

## Integration points

- `rusqlite` with the bundled SQLite feature provides the embedded database and JSON-capable SQL operations. There is no network database or service process.
- `serde_json` is the document boundary; the storage invariant is that `_data` materializes as a JSON object.
- `uuid` generates time-sortable UUIDv7 document IDs.
- `cairndb` calls this crate for both direct Rust methods and SQL dispatch, and re-exports `Document` and `QueryResult`.
- `cairndb-core` must not depend on `cairndb-parser`; parser-to-storage translation belongs in the facade. See the [parser package](packages--cairndb-parser) and [facade package](packages--cairndb).

## Entry points for modification

- Change physical names, indexes, triggers, system tables, or table-name validation in `cairndb-core/src/schema.rs`.
- Change DML, materialization, merge-patch behavior, or temporal predicates in `cairndb-core/src/storage.rs`.
- Change transaction IDs, timestamps, context cleanup, or rollback behavior in `cairndb-core/src/versioning.rs`.
- Change the public storage API or database initialization in `cairndb-core/src/db.rs`; change returned document types or public time formatting in `cairndb-core/src/document.rs`.
- Add storage-focused unit tests beside the implementation. Use `cairndb/tests/` for behavior that must prove parser, facade, and storage integration.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb-core/src/db.rs` | Public `Database`, initialization, table cache, and method-level delegation |
| `cairndb-core/src/schema.rs` | Logical-name validation, physical DDL, system tables, indexes, and versioning triggers |
| `cairndb-core/src/storage.rs` | CRUD, document materialization, current/history reads, and timestamp parsing |
| `cairndb-core/src/versioning.rs` | Begin/commit/rollback protocol and transaction context |
| `cairndb-core/src/document.rs` | `Document`, `QueryResult`, accessors, serialization, and ISO 8601 formatting |
| `cairndb-core/src/error.rs` | SQLite, JSON, path, timestamp, table, document, and corruption errors |
| `cairndb-core/src/lib.rs` | Public exports and module visibility |
