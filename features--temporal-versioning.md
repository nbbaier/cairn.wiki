# Temporal versioning

Active contributors: Nico Baier

## Purpose

Cairn is an embedded temporal JSON document database: writes automatically
preserve versions so an application can read the current state, reconstruct a
document at a point in time, or inspect changes across a time range. The
application-facing behavior is implemented by `cairndb-core`; the physical
tables and triggers are an internal storage detail.

See the [architecture overview](overview--architecture) for the broader
package model, the [glossary](overview--glossary) for terms such as
current and history, and the [system pages](systems) for system
tables and lifecycle details.

## Relevant directory layout

```text

└── cairndb-core/
    └── src/
        ├── db.rs          # Public core document and temporal operations
        ├── schema.rs      # User-table projections, triggers, validation
        ├── storage.rs     # Reads, writes, and temporal query execution
        └── versioning.rs  # Per-transaction temporal context
```

## Key abstractions

### Current and history projections

For a user table `t`, Cairn owns `_t_current` and `_t_history`. Applications
address the logical user table, not these physical names. BEFORE triggers
maintain version behavior around writes, while the database layer selects the
appropriate projection for current or temporal reads.

### Transaction context and timestamps

Versioning uses the transaction context in `_cairn_tx_context` to associate
writes with a transaction/version boundary. Internal timestamps are integer
epoch milliseconds. The public Rust API exposes UTC ISO 8601 timestamps in the
exact `YYYY-MM-DDTHH:MM:SS.mmmZ` form; conversion happens in Rust, not in
SQLite or application SQL.

### Document operations

The core API supports:

- schema-last insertion of JSON documents;
- JSON Merge Patch updates;
- soft deletion, which removes a document from the current view while
  retaining its version history;
- hard erase, a destructive removal operation distinct from soft deletion;
- current queries, `query_all`, `query_at`, and `query_between`.

The schema registry and erasure log are owned by Cairn along with the current
and history projections. See the [reference pages](reference) for
the public method contract and the [system pages](systems) for the
system-table contract.

## How it works

```mermaid
flowchart TD
    Write[Core write operation] --> Context[Set transaction context]
    Context --> Trigger[BEFORE trigger on logical write]
    Trigger --> Current[Current projection]
    Trigger --> History[History projection]
    Current --> Commit[SQLite transaction commit]
    History --> Commit
    Query[Core temporal query] --> Mode{Read mode}
    Mode -->|current| Current
    Mode -->|at timestamp| History
    Mode -->|between timestamps| History
```

The exact trigger SQL is an implementation detail. The invariant is that
logical writes and version history are coordinated inside SQLite transactions,
with the Rust layer supplying the transaction context and converting public
timestamps.

## Supported behavior

1. **Schema-last insert.** A document can be inserted through the core
   document API without requiring the caller to hand-maintain a separate
   version table. Cairn creates and registers the storage it needs.
2. **Merge-patch update.** Updates apply JSON Merge Patch semantics through the
   core API, producing a new version rather than overwriting the temporal
   record without history.
3. **Soft delete.** A deleted document is absent from current results but can
   remain observable through historical reads.
4. **Hard erase.** Erasure is explicitly separate from a temporal delete and is
   intended for cases where the data must be removed rather than merely made
   non-current.
5. **Temporal reads.** Current reads operate on the current view; `query_at`
   reconstructs the state at a timestamp; `query_between` reads the relevant
   history across a time range.

## Explicit limitations and invariants

- Public timestamps must be UTC and exactly
  `YYYY-MM-DDTHH:MM:SS.mmmZ`; local offsets and alternate timestamp formats
  are not part of the public contract.
- Internal epoch-millisecond values must not leak into the public API.
- User table names must pass `validate_table_name` in
  `cairndb-core/src/schema.rs`. Do not bypass or
  weaken that validation: physical SQL uses validated names in interpolation.
- `_current` and `_history` tables, BEFORE triggers, `_transactions`,
  `_schema_registry`, `_erasure_log`, and `_cairn_tx_context` are
  Cairn-owned implementation details. Application code should use the logical
  table and core API.
- Hard erase is destructive and should not be treated as another spelling of
  soft delete. The public reference should define its retention and recovery
  expectations.
- Temporal storage is implemented by `cairndb-core`; `cairndb-parser` must not
  gain a dependency on core to describe temporal operations.

## Integration points

- `cairndb-core/src/db.rs` is the core API entry
  point and coordinates document operations with storage.
- `cairndb-core/src/schema.rs` creates logical-table
  projections, system tables, triggers, and table-name validation.
- `cairndb-core/src/storage.rs` performs the
  persistence and current/temporal query work.
- `cairndb-core/src/versioning.rs` manages the
  transaction context used by versioning.
- `cairndb/src/sql.rs` is the SQL-facing adapter;
  it should call this API rather than reproduce storage SQL.

## Entry points for modification

- Change core operation semantics in
  `cairndb-core/src/db.rs`.
- Change physical layout, trigger behavior, or identifier validation in
  `cairndb-core/src/schema.rs`.
- Change query construction or row materialization in
  `cairndb-core/src/storage.rs`.
- Change transaction-scoped version metadata in
  `cairndb-core/src/versioning.rs`.
- Add cross-package coverage under
  `cairndb/tests/`, and keep unit tests next to the
  changed core implementation.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb-core/src/db.rs` | Core document API: inserts, merge-patch updates, deletion, erasure, and query modes |
| `cairndb-core/src/schema.rs` | Logical-to-physical schema, triggers, system tables, and `validate_table_name` |
| `cairndb-core/src/storage.rs` | SQLite persistence and current/point-in-time/range query execution |
| `cairndb-core/src/versioning.rs` | Transaction-scoped versioning context |
| `cairndb/src/sql.rs` | SQL adapter that invokes core temporal operations |
