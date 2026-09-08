# Migration context

Cairn currently targets a single-process, vanilla SQLite implementation. A
future migration to Turso CDC is a possible design direction, not a current
deployment mode or a promise of replication. This page separates those two
states so that compatibility work does not accidentally depend on an
unimplemented future.

## Current implementation: vanilla SQLite

Today the stack is:

- `rusqlite` with SQLite bundled into the Rust dependency;
- one SQLite connection behind `Mutex<Connection>`;
- WAL enabled by the core for file-backed operation;
- logical tables backed by `_<table>_current` and `_<table>_history`;
- BEFORE UPDATE and BEFORE DELETE triggers for before-image capture;
- `_transactions` for transaction metadata and
  `_cairn_tx_context` for trigger-visible write context;
- integer epoch-millisecond timestamps internally, converted to strict UTC ISO
  8601 at the API boundary;
- a typed parser IR dispatched by the `cairndb` facade.

The physical schema and write protocol are implemented in
`cairndb-core/src/schema.rs`,
`cairndb-core/src/versioning.rs`, and
`cairndb-core/src/storage.rs`. The parser remains
independent in
`cairndb-parser/src/ir.rs`; the facade boundary is
in `cairndb/src/sql.rs`.

This is local storage. There is no current CDC stream, replication protocol,
remote server, or multi-process coordination contract. The roadmap explicitly
keeps client-server mode and replication out of the current goals.

## Future plan: possible Turso CDC transition

The original design considered Turso CDC and the numbered decisions leave it
as a future option. If that option becomes valuable and stable enough, the
likely change is to replace trigger-based version capture with database
change-data capture while keeping the public temporal model.

This is a **future plan**, not implemented behavior:

1. Keep the logical current/history model and its query semantics as the
   compatibility target.
2. Map committed CDC events to the same before-image/history records,
   transaction IDs, operation markers, and millisecond validity boundaries.
3. Replace `_cairn_tx_context` as the trigger transport because CDC would
   receive transaction context from the engine rather than from a trigger
   lookup table.
4. Re-run atomicity, rollback, ordering, delete, update, and crash-recovery
   tests against the new engine.
5. Establish an explicit database/schema migration story before claiming
   existing SQLite files are portable.

The history table schema was chosen so that changing the capture mechanism can
be a controlled migration rather than a redesign. That does not mean a
drop-in engine swap is guaranteed: CDC event ordering, transaction
boundaries, before-image availability, SQLite compatibility, locking, and
file-format details all need verification.

## Seams that should remain stable

Future storage work should preserve these boundaries unless a deliberate
compatibility decision says otherwise:

- callers use the public `Database` and `Document` behavior rather than
  physical table names;
- the parser emits typed IR and does not depend on the storage engine;
- the facade maps SQL semantics to core operations;
- public timestamps remain strict ISO 8601 UTC while internal comparison may
  remain integer milliseconds;
- `UPDATE` and ordinary `DELETE` remain versioned, while `ERASE` remains the
  explicit destructive operation;
- current queries remain distinct from historical queries.

The dependency and API rationale is summarized in [design
decisions](background--design-decisions) and recorded in Decisions 1, 8, 9, 20, and 22
at `docs/decisions.md`.

## Migration risks and non-goals

A Turso-oriented change must not silently introduce:

- a server requirement for applications that currently open a local file;
- a different timestamp or transaction ordering model;
- history gaps when CDC is delayed or unavailable;
- a second parser/storage dependency that violates the three-crate boundary;
- an assumption that existing SQLite files can be opened without migration;
- replication or sync semantics that the current API does not define.

Until those questions are resolved, treat the vanilla SQLite path as the only
supported implementation. Track scope changes in
`docs/roadmap.md` and record new compatibility
choices as numbered entries in
`docs/decisions.md`.
