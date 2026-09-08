# Design decisions

Cairn's durable design rationale is recorded in the numbered log at
`docs/decisions.md`. This page is a navigational
explanation of the decisions most relevant to implementation and review. The
decision numbers below are the source of truth; the links point to the
corresponding entries in that log.

## Foundation: local SQLite first

**Decision 1 — [Vanilla SQLite](../../docs/decisions.md#1-foundation-vanilla-sqlite)**
chooses an embedded SQLite foundation and leaves Turso for a possible later
transition. This keeps the early project focused on temporal storage and SQL
translation rather than on a server or beta engine dependency.

**Decision 5 — [rusqlite with bundled SQLite](../../docs/decisions.md#5-sqlite-binding-rusqlite-with-bundled)**
keeps the Rust boundary familiar while making the SQLite dependency
self-contained for consumers. The current runtime is a local `Connection`, not
a daemon or network endpoint.

**Decision 13 — [a Mutex-wrapped connection](../../docs/decisions.md#13-concurrency-mutex-wrapped-connection)**
provides a simple `Send + Sync` public database without introducing a pool
before the workload requires one. Serialization is intentional; a future
reader/writer design must preserve the public behavior and temporal invariants.

## Temporal storage model

**Decision 6 — [UUIDv7 IDs](../../docs/decisions.md#6-document-ids-uuidv7)** and
**Decision 7 — [integer millisecond timestamps](../../docs/decisions.md#7-timestamps-integer-milliseconds-since-epoch)**
separate storage efficiency from the public API. IDs are stored as readable
text, while internal time comparisons use epoch milliseconds. The Rust layer
converts the public strict ISO 8601 representation at the boundary.

**Decision 8 — [SQLite BEFORE triggers](../../docs/decisions.md#8-versioning-mechanism-sqlite-before-triggers)**
keeps before-image capture atomic with the update or delete. Cairn owns the
physical schema, so the trigger approach is practical despite the general
fragility of trigger-based versioning on user-controlled schemas. The history
table shape is deliberately useful if the versioning mechanism changes later.

**Decision 9 — [a regular transaction-context table](../../docs/decisions.md#9-transaction-context-regular-system-table)**
records the transaction ID and timestamp where main-schema triggers can see
them. A temporary table was rejected because SQLite main-schema triggers cannot
read the temp schema. The table is cleared around writes, and the
`Mutex<Connection>` makes the connection-scoped protocol safe for the current
single-connection design.

**Decision 10 — [lazy and explicit table creation](../../docs/decisions.md#10-table-creation-both-lazy-and-explicit)**
supports the schema-last experience without removing an explicit setup path.
Both paths converge on the same `ensure_table` behavior, so the physical
schema is not duplicated between insert and create operations.

## Crate and API boundaries

**Decision 3 — [a three-crate Cargo workspace](../../docs/decisions.md#3-project-structure-cargo-workspace)**
keeps `cairndb-core` and `cairndb-parser` independent. Only the
`cairndb` facade depends on both. This is a dependency rule as well as an
architecture rule: storage should not know SQL syntax, and parsing should not
know physical tables.

**Decision 20 — [typed intermediate representation](../../docs/decisions.md#20-compilation-target-intermediate-representation)**
means the parser returns `Statement` values rather than raw SQL. **Decision 22
— [facade dispatch](../../docs/decisions.md#22-sql-dispatch-cairndb-facade-crate)**
puts the mapping from that IR to core operations in the public facade. This
keeps trigger management, timestamp conversion, validation, and storage
details in one place.

**Decision 11 — [one error enum](../../docs/decisions.md#11-error-handling-single-enum-with-thiserror)**
and **Decision 12 — [a custom Document type](../../docs/decisions.md#12-query-results-custom-document-type)**
make the public Rust surface small and document-oriented. Callers do not need
to know that a result came from `_data`, `_valid_from`, or a physical history
table.

## Parser scope and compatibility

**Decision 15 — [Endb SQL as the long-term dialect](../../docs/decisions.md#15-target-sql-dialect-endb-sql-compatibility)**
sets direction without claiming full compatibility in v0.1.
**Decision 17 — [sqlparser-rs as a dependency](../../docs/decisions.md#17-base-parser-sqlparser-rs-as-dependency)**
and **Decision 18 — [hybrid parsing](../../docs/decisions.md#18-parsing-strategy-hybrid-custom-sqlparser-rs)**
make the implementation incremental: custom code handles document-literal
`INSERT` and `ERASE`, while standard SQL constructs use sqlparser-rs and
temporal clauses are preprocessed.

**Decision 19 — [the medium document-literal value set](../../docs/decisions.md#19-document-literal-value-types-medium-set)**
accepts strings, numbers, booleans, null, nested objects, and arrays. Bare
dates remain deferred because they conflict with ordinary SQL arithmetic
syntax. **Decisions 21 and 23 — [the extensible IR](../../docs/decisions.md#21-ir-design-extensible-statement-enum)
and [both INSERT forms](../../docs/decisions.md#23-insert-syntax-columnvalue-and-document-literal)**
keep the current syntax useful while leaving room for future filters and
document features.

## Deliberate non-actions

**Decision 24 — [the v0.1 audit](../../docs/decisions.md#24-v01-audit-deliberate-non-actions)**
is important context when reviewing apparent omissions. Identifier quoting
defense-in-depth, pagination, reserved-name checks, concurrency stress tests,
and several refactors were intentionally deferred or rejected because the
current invariants already cover the present scope. Revisit triggers are part
of that decision; do not turn a deferred item into an accidental compatibility
break.

**Decision 25 — [INSERT identifier and duplicate-column semantics](../../docs/decisions.md#25-insert-identifier-and-duplicate-column-semantics)**
clarifies that quoted identifiers are accepted for compatibility with
sqlparser-rs, but the table allowlist still applies after unquoting. Duplicate
column names are rejected instead of silently overwriting data in a JSON map.

## Where to check implementation truth

The design log explains intent, while the implementation defines current
behavior. For the principal seams, read:

- `cairndb-core/src/schema.rs` for physical names,
  system tables, and triggers;
- `cairndb-core/src/versioning.rs` for transaction
  context setup and cleanup;
- `cairndb-core/src/storage.rs` for CRUD, temporal
  queries, parameter binding, and erasure;
- `cairndb-parser/src/insert.rs` and
  `cairndb-parser/src/ir.rs` for custom parsing and
  the typed IR;
- `cairndb/src/sql.rs` for facade dispatch.
