# Pitfalls and sharp edges

These are the details most likely to cause an incorrect extension or a
surprising result. They are implementation constraints, not recommendations
to bypass the public API.

## Schema-last does not mean schema-free

Logical tables are created lazily or explicitly, but each one owns a physical
current table, history table, index, and triggers. For a logical `events`
table, the names are `_events_current` and `_events_history`. The naming and
creation code is in
`cairndb-core/src/schema.rs`.

Do not:

- interpolate a logical table name without calling `validate_table_name`;
- treat a physical table as a stable public API;
- assume a user document key becomes a SQLite column;
- add a second physical-name convention in a new operation.

The name allowlist is also the SQL-safety invariant. It accepts the
restricted ASCII identifier shape `^[a-zA-Z_][a-zA-Z0-9_]*$`; it is not a
general quoting mechanism. The custom `INSERT` parser repeats the relevant
check after unquoting in
`cairndb-parser/src/insert.rs`.

## Trigger context is part of the write protocol

BEFORE UPDATE and BEFORE DELETE triggers need the current transaction ID and
timestamp to write complete history rows. Those values are staged in the
regular `_cairn_tx_context` system table. A temporary table would not work:
main-schema triggers cannot read SQLite's temp schema.

The write sequence is therefore significant:

1. begin the write transaction;
2. clear and populate `_cairn_tx_context`;
3. perform the current-table mutation;
4. let the trigger capture the before-image;
5. commit or roll back and clear the context.

`cairndb-core/src/versioning.rs` owns transaction
setup and cleanup, while
`cairndb-core/src/schema.rs` defines the triggers.
The single `Mutex<Connection>` serializes this connection-scoped state.
Direct SQL against physical tables or the context table can create missing,
stale, or misleading history. Extensions should use the core write paths and
test both commit and rollback behavior.

## Timestamp format is intentionally strict

The storage layer compares integer epoch milliseconds. The public API accepts
and returns exactly the UTC form `YYYY-MM-DDTHH:MM:SS.mmmZ`; conversion is
performed in
`cairndb-core/src/storage.rs` and
`cairndb-core/src/document.rs`.

Do not pass a local timezone, an offset, an omitted millisecond component, or
an unquoted SQL date and assume it will be normalized. A timestamp-looking
string in a document is just document data unless it is being used as a
temporal API argument. The parser deliberately keeps temporal strings raw in
the IR; the core validates them.

Temporal boundary behavior matters too: an `AS OF` query at the exact
creation timestamp is inclusive, while range behavior has its own interval
rules. Use the core API and its tests rather than recreating comparisons in
the facade.

## Current state and history are different views

An unqualified query reads the latest live row from `_<table>_current`. It
does not scan history. An update copies the superseded row into history and
changes the current row; an ordinary delete removes the current row but
leaves a delete version in history. `query_at`, `query_between`, and
`query_all` intentionally combine current and historical rows according to
their temporal semantics.

Consequences:

- `DELETE` is not erasure.
- history contains superseded versions, not a second independently writable
  copy of the document;
- reading current state and reading full history answer different questions;
- an update or delete must not be implemented as a direct history rewrite.

The behavior is implemented in
`cairndb-core/src/storage.rs`; the physical
contract is documented in
`docs/spec.md`.

## Parser limitations are intentional

The v0.1 SQL layer is not a pass-through SQLite shell. Its supported
statement set and dispatch are documented in
`docs/roadmap.md`. In particular:

- mutations are ID-addressed (`WHERE _id = ...`) only;
- arbitrary mutation predicates, projections, joins, and broad query
  features are future work;
- custom parsing is required for document-literal `INSERT` and `ERASE`;
- document literals support strings, integers, floats, booleans, null,
  objects, and arrays;
- bare date/time literals are deferred;
- parser output is typed IR, not raw SQL.

Do not infer support from the fact that sqlparser-rs can parse a construct.
The facade must explicitly map an IR variant to a core operation, and
unsupported forms should remain errors until the storage semantics exist.
The parser/core boundary is implemented in
`cairndb-parser/src/ir.rs` and
`cairndb/src/sql.rs`.

## Erase has audit metadata and external copies

`ERASE` removes a document's current and historical rows and is intended for
GDPR-style removal. It also writes table, document ID, and erase-time metadata
to `_erasure_log`. This means erasure removes the payload from Cairn's
logical data views but intentionally does not make the event untraceable.

The operation is not a substitute for deleting backups, WAL files, snapshots,
exports, or application caches. It is also distinct from `DELETE`, which is
recoverable through time-travel queries. The implementation and idempotence
behavior are in
`cairndb-core/src/storage.rs`; preserve the
metadata-only audit behavior when changing it.
