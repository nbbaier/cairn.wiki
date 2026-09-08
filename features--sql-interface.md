# SQL interface

Active contributors: Nico Baier

## Purpose

The SQL interface is Cairn's text boundary. It parses supported SQL into a
typed intermediate representation, then the public `cairndb` facade dispatches
that representation to `cairndb-core`. Parsing and execution are intentionally
separate: `cairndb-parser` knows SQL syntax but not storage, while the facade
knows how to connect parser output to the core database API.

See the [architecture overview](overview--architecture) for package
ownership, [temporal versioning](features--temporal-versioning) for the storage
behavior behind temporal statements, and the [package pages](packages)
and [reference pages](reference) for package/API detail.

## Relevant directory layout

```text

├── cairndb-parser/
│   └── src/
│       └── ir.rs       # Typed Statement IR
├── cairndb/
│   └── src/
│       └── sql.rs      # SQL entry point and dispatcher
└── cairndb-core/
    └── src/
        └── db.rs       # Executed document and query operations
```

## Key abstractions

### Typed statement IR

The parser emits the typed `Statement` IR in
`cairndb-parser/src/ir.rs`, never raw SQL. This
keeps storage execution from depending on parser internals or re-parsing
untrusted text.

### Two parsing paths

- Custom parsers handle Cairn's document-oriented `INSERT` syntax and document
  literals.
- `sqlparser-rs` handles standard `CREATE TABLE` and `SELECT` syntax. Before
  delegating a temporal query, Cairn strips the `FOR SYSTEM_TIME` clause and
  retains the temporal intent in its own IR.

### Facade dispatcher

`cairndb/src/sql.rs` matches the parsed statement and
calls the corresponding core API. It is the only package boundary that joins
`cairndb-parser` and `cairndb-core`; neither package may depend on the other.

## Supported statements

The current SQL dispatcher supports:

- `CREATE TABLE`;
- ordinary `SELECT`;
- temporal `SELECT` forms using Cairn's `FOR SYSTEM_TIME` syntax;
- document-literal `INSERT`.

`SELECT` execution ultimately uses core current or temporal query behavior.
`INSERT` execution uses the core document API, so versioning, schema-last
behavior, validation, and transaction handling remain centralized in core.

## Explicit limitations

- `UPDATE`, `DELETE`, and `ERASE` IR variants exist, but the facade does not
  dispatch them yet. Their presence in parser IR does not mean their SQL
  execution path is available.
- The custom document-literal `INSERT` grammar is not a promise of full
  SQL `INSERT` compatibility. Extend the parser and dispatcher together when
  adding another form.
- Temporal syntax is an adapter concern. `FOR SYSTEM_TIME` is removed before
  standard `SELECT` parsing; SQL text must not address `_current`, `_history`,
  or other Cairn-owned system tables directly.
- The SQL interface does not replace the core API. Features not dispatched by
  `cairndb/src/sql.rs` remain available only through
  the supported Rust/core entry points, if exposed there.
- Table-name validation and timestamp conversion remain Rust/core concerns;
  SQL callers must use the public forms and must not rely on physical-name
  interpolation or internal epoch milliseconds.

## How it works

```mermaid
flowchart LR
    Text[SQL text] --> Parse{Parser path}
    Parse -->|document INSERT| Custom[Custom Cairn parser]
    Parse -->|CREATE TABLE / SELECT| Standard[sqlparser-rs]
    Custom --> IR[Typed Statement IR]
    Standard --> IR
    IR --> Dispatch[cairndb facade dispatcher]
    Dispatch --> Core[cairndb-core Database API]
    Core --> Result[Rows or operation result]
```

For temporal `SELECT`, the parser recognizes the Cairn temporal clause,
removes it from the SQL passed to `sqlparser-rs`, and preserves the temporal
selection in the typed statement. The dispatcher then selects the appropriate
core query mode.

## Integration points

- `cairndb-parser/src/ir.rs` is the contract between
  parsing and execution.
- `cairndb/src/sql.rs` is the execution switchboard.
- `cairndb-core/src/db.rs` owns the actual operation
  semantics and temporal behavior.
- End-to-end SQL behavior belongs under
  `cairndb/tests/`; parser-only grammar behavior
  belongs next to `cairndb-parser/`.
- The [patterns and conventions](how-to-contribute--patterns-and-conventions)
  page describes the repository's testing and dependency rules.

## Entry points for modification

1. Add or change syntax and parsed data in the parser implementation and
   `cairndb-parser/src/ir.rs`.
2. Add the corresponding match arm and core call in
   `cairndb/src/sql.rs`.
3. Keep storage behavior in
   `cairndb-core/src/db.rs` and its supporting
   modules; do not embed physical SQL in the facade.
4. Add parser unit coverage and a cross-crate test under
   `cairndb/tests/`.
5. Update the [reference pages](reference) when the public SQL
   grammar or result contract changes.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb-parser/src/ir.rs` | Typed `Statement` intermediate representation |
| `cairndb/src/sql.rs` | SQL entry point, temporal-clause handling, and statement dispatch |
| `cairndb-core/src/db.rs` | Core operations invoked by SQL |
| `cairndb-core/src/schema.rs` | Core-owned table validation and physical schema used by dispatched statements |
| `cairndb/tests/` | Cross-crate SQL behavior tests |
