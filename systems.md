# Systems

Active contributors: Nico Baier

## Purpose

This section explains the two runtime systems that make Cairn work:

- [Storage engine](systems--storage-engine) describes how `cairndb-core` turns logical
  document tables into SQLite tables, records versions, and serves current and
  temporal reads.
- [Parser and dispatch](systems--parser-dispatch) describes how SQL becomes typed
  `Statement` IR and how the public facade maps that IR to core operations.

For the broader dependency graph and product boundaries, start with the
[architecture overview](overview--architecture). The [package
pages](packages) describe each crate's public role, while the
[feature pages](features) describe user-visible behavior such as
[temporal versioning](features--temporal-versioning) and the
[SQL interface](features--sql-interface).

## Key abstractions

- The **storage engine** owns SQLite state, physical current/history tables,
  triggers, transactions, and temporal predicates.
- The **parser** owns SQL syntax and produces `Statement` IR without knowing
  about SQLite or storage.
- The **facade and dispatch layer** owns the seam between them: it exposes
  `Database::sql`, matches IR variants, and calls the core API.

The dependency direction is `cairndb -> cairndb-parser` and
`cairndb -> cairndb-core`; the parser and core must not depend on each other.

## How it works

The facade is the only crate that depends on both the parser and the storage
engine. A SQL call follows the parser path below; a direct Rust API call
starts at `cairndb/src/lib.rs` and bypasses parsing, but enters the same core
methods.

```mermaid
flowchart LR
    App[Application] --> Facade["cairndb/src/lib.rs"]
    Facade --> Parse["cairndb-parser/src/parse.rs"]
    Parse --> IR["cairndb-parser/src/ir.rs<br/>Statement"]
    IR --> Dispatch["cairndb/src/sql.rs"]
    Dispatch --> Core["cairndb-core/src/db.rs"]
    Core --> Storage["cairndb-core/src/storage.rs"]
    Core --> Schema["cairndb-core/src/schema.rs"]
    Core --> Versioning["cairndb-core/src/versioning.rs"]
    Storage --> SQLite[(SQLite)]
    Schema --> SQLite
    Versioning --> SQLite
```

The parser and core deliberately do not depend on one another. This keeps SQL
grammar tests independent of SQLite and lets storage tests exercise the
temporal model without going through SQL. The facade owns the translation
between the two.

## Integration points

- `cairndb/src/lib.rs` is the public entry point for both direct Rust methods
  and `Database::sql`.
- `cairndb-parser/src/ir.rs` is the parser-to-facade contract.
- `cairndb/src/sql.rs` maps that IR to `cairndb-core/src/db.rs`.
- The storage system then applies the schema and transaction protocols
  described in [storage-engine.md](systems--storage-engine).
- User-facing SQL and temporal behavior are documented in the [SQL
  interface](features--sql-interface) and [temporal
  versioning](features--temporal-versioning) feature pages.

## Directory layout

```text
droid-wiki/
└── systems/
    ├── index.md
    ├── storage-engine.md
    └── parser-dispatch.md

cairndb-core/src/db.rs          # Connection ownership and Rust storage API
cairndb-core/src/schema.rs      # Physical tables, triggers, indexes, system tables
cairndb-core/src/storage.rs     # CRUD, reads, temporal predicates, timestamp parsing
cairndb-core/src/versioning.rs  # Write transaction and trigger context protocol

cairndb-parser/src/parse.rs       # Top-level parser routing
cairndb-parser/src/standard.rs    # Supported CREATE TABLE and SELECT subset
cairndb-parser/src/temporal.rs    # FOR SYSTEM_TIME extraction
cairndb-parser/src/insert.rs      # Column/value and document-literal INSERT
cairndb-parser/src/ir.rs          # Typed statement representation

cairndb/src/lib.rs               # Public Database facade
cairndb/src/sql.rs               # IR-to-core dispatch
```

## Entry points

- Read [storage-engine.md](systems--storage-engine) when changing physical schema,
  version history, CRUD, erasure, timestamps, or write transactions.
- Read [parser-dispatch.md](systems--parser-dispatch) when adding SQL syntax,
  changing parser validation, extending the IR, or dispatching a new statement.
- Read [patterns and conventions](how-to-contribute--patterns-and-conventions)
  before modifying either system; it records the dependency, validation,
  timestamp, and testing rules that both systems must preserve.

## Entry points for modification

- Change storage behavior in `cairndb-core/src/schema.rs`,
  `cairndb-core/src/storage.rs`, or `cairndb-core/src/versioning.rs`; start
  with [storage-engine.md](systems--storage-engine).
- Change SQL syntax or typed semantics in
  `cairndb-parser/src/parse.rs`, `cairndb-parser/src/standard.rs`,
  `cairndb-parser/src/temporal.rs`, `cairndb-parser/src/insert.rs`, or
  `cairndb-parser/src/ir.rs`; start with [parser and
  dispatch](systems--parser-dispatch).
- Change execution mapping in `cairndb/src/sql.rs` only when the IR and core
  operation are ready.

## Key source files

| Source file | Responsibility |
| --- | --- |
| [`cairndb/src/lib.rs`](../../cairndb/src/lib.rs) | Public facade and `Database::sql` entry point. |
| [`cairndb/src/sql.rs`](../../cairndb/src/sql.rs) | Connects parser IR to core operations. |
| [`cairndb-parser/src/ir.rs`](../../cairndb-parser/src/ir.rs) | Shared typed contract for SQL statements and temporal clauses. |
| [`cairndb-parser/src/parse.rs`](../../cairndb-parser/src/parse.rs) | Selects custom INSERT or standard SQL parsing. |
| [`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs) | Core API and SQLite connection ownership. |
| [`cairndb-core/src/storage.rs`](../../cairndb-core/src/storage.rs) | CRUD and current/history/temporal reads. |
| [`cairndb-core/src/schema.rs`](../../cairndb-core/src/schema.rs) | Physical schema, triggers, and table-name validation. |
