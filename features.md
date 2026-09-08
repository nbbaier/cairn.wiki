# Features

Active contributors: Nico Baier

## Purpose

This section explains Cairn's user-visible feature boundaries and the
implementation path behind them. It complements the [overview](overview),
[architecture](overview--architecture), [getting started guide](overview--getting-started),
and [glossary](overview--glossary). Package ownership, system-table details,
and public API reference material belong in the [package pages](packages),
[system pages](systems), and [reference pages](reference).

## Feature navigation

- [Temporal versioning](features--temporal-versioning) — automatic current/history
  storage, point-in-time reads, ranges, deletion, and erasure.
- [SQL interface](features--sql-interface) — parsing SQL into typed IR and dispatching
  the currently supported SQL statements through the public facade.

## Relevant directory layout

```text

├── cairndb/                 # Public facade and SQL execution boundary
│   └── src/sql.rs
├── cairndb-core/            # Temporal storage engine and database API
│   └── src/
│       ├── db.rs
│       ├── schema.rs
│       ├── storage.rs
│       └── versioning.rs
└── cairndb-parser/          # SQL text -> typed intermediate representation
    └── src/ir.rs
```

## Key abstractions

- `cairndb-parser` owns SQL grammar and emits the typed `Statement` IR. It
  does not know about storage.
- `cairndb` is the only package that depends on both the parser and core. Its
  SQL boundary turns parsed statements into calls to the core API.
- `cairndb-core` owns document storage, physical schema, triggers, version
  history, temporal reads, and destructive data operations.
- The physical representation separates each user table into current and
  history projections. The feature pages describe the behavior without making
  that representation part of the application-facing API.

## How the features cross package boundaries

```mermaid
flowchart LR
    Client[Application] --> Facade[cairndb facade]
    Facade --> Parser[cairndb-parser\nStatement IR]
    Facade --> Core[cairndb-core\nDatabase API]
    Core --> Schema[Schema and triggers]
    Core --> Versioning[Versioning context]
    Core --> Storage[Storage and temporal queries]
```

The SQL path crosses all three packages: text is parsed in
`cairndb-parser/`, dispatched in
`cairndb/src/sql.rs`, and executed by
`cairndb-core/`. Direct core API users skip the parser
and call the temporal database API directly.

## Integration points

- New temporal behavior belongs in core and must preserve the current/history
  physical schema and transaction-context invariants.
- New SQL syntax starts in the parser IR, then requires an execution branch in
  the facade before it can affect storage.
- Cross-package behavior should be covered from `cairndb/tests/`;
  package-local behavior belongs beside the implementation.
- Table-name validation and timestamp conversion remain core/Rust concerns;
  callers should not interpolate names into physical SQL or manage epoch
  milliseconds themselves.

## Entry points for modification

1. Start with the relevant feature page and the [patterns and conventions](how-to-contribute--patterns-and-conventions).
2. For temporal storage, follow [Temporal versioning](features--temporal-versioning)
   into `cairndb-core/src/db.rs`,
   `cairndb-core/src/schema.rs`,
   `cairndb-core/src/storage.rs`, and
   `cairndb-core/src/versioning.rs`.
3. For SQL, follow [SQL interface](features--sql-interface) into the parser IR and
   the facade dispatcher.
4. Update the package, system, or reference page for a contract change rather
   than duplicating that contract here.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb/src/sql.rs` | SQL parsing/dispatch boundary |
| `cairndb-core/src/db.rs` | Core document and temporal API |
| `cairndb-core/src/schema.rs` | Physical tables, validation, and triggers |
| `cairndb-core/src/storage.rs` | Storage and temporal query execution |
| `cairndb-core/src/versioning.rs` | Transaction versioning context |
| `cairndb-parser/src/ir.rs` | Typed SQL statement IR |

## Current scope

The feature pages document behavior that is implemented today, not the whole
roadmap. In particular, the SQL dispatcher currently handles `CREATE TABLE`,
`SELECT` (including temporal forms), and document-literal `INSERT`. Parser IR
variants for `UPDATE`, `DELETE`, and `ERASE` do not yet have corresponding
facade dispatch paths.
