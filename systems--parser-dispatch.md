# Parser and dispatch

Active contributors: Nico Baier

## Purpose

The parser system turns SQL text into a typed intermediate representation
without touching SQLite. The facade then dispatches that representation to
`cairndb-core`. This keeps syntax decisions in `cairndb-parser`, storage
semantics in `cairndb-core`, and the dependency on both in `cairndb`.

The supported user surface is summarized by the [SQL interface feature
page](features--sql-interface) and the [cairndb-parser package
page](packages--cairndb-parser). This page documents routing, validation,
and the seam where new statements become executable.

## Directory layout

```text
cairndb-parser/src/lib.rs         # Parser module boundaries and public exports
cairndb-parser/src/parse.rs       # Top-level routing
cairndb-parser/src/insert.rs      # INSERT scanner and column/value grammar
cairndb-parser/src/doc_literal.rs # Endb-style document-literal parser
cairndb-parser/src/standard.rs    # sqlparser-rs-backed CREATE TABLE and SELECT checks
cairndb-parser/src/temporal.rs    # FOR SYSTEM_TIME scanner and clause parser
cairndb-parser/src/ir.rs          # Statement, Filter, and TemporalClause
cairndb-parser/src/error.rs       # Parse and unsupported-syntax errors

cairndb/src/lib.rs                # Database::sql public entry point
cairndb/src/sql.rs                # Statement-to-core dispatch
```

## Key abstractions

### Typed statement IR

`cairndb-parser/src/ir.rs` defines:

- `Statement::CreateTable { table }`
- `Statement::Insert { table, data }`
- `Statement::Select { table, filter, temporal }`
- `Statement::Update`, `Statement::Delete`, and `Statement::Erase` variants
  reserved for mutations that are not yet parsed and dispatched.
- `Filter::ById`, currently the only supported SQL filter.
- `TemporalClause::AsOf`, `TemporalClause::Between`, and `TemporalClause::All`.

The parser returns this typed IR, never raw SQL. `serde_json::Map<String,
Value>` carries insert data so dispatch can construct a JSON object for the
core API.

### Top-level routing

`cairndb-parser/src/parse.rs` trims input, rejects empty input, and inspects
the first keyword case-insensitively. `INSERT` is routed to the custom parser
before any temporal preprocessing. Every other statement goes through
`cairndb-parser/src/temporal.rs` and then
`cairndb-parser/src/standard.rs`.

This ordering is intentional. The custom INSERT grammar includes document
literals that are not part of the standard parser path, while
`FOR SYSTEM_TIME` is a non-standard clause that must be removed before
`sqlparser-rs` sees a SELECT.

### Standard grammar boundary

`cairndb-parser/src/standard.rs` uses `sqlparser-rs` with the SQLite dialect,
requires exactly one statement, and converts only the supported subset:

- `CREATE TABLE` with one simple table identifier and no column definitions,
  constraints, `AS SELECT`, temporary/external/like/clone modifiers, or
  temporal clause.
- `SELECT * FROM table` with one unqualified table reference.
- An optional `WHERE _id = '<id>'` filter for ordinary current reads.
- An optional temporal clause for `SELECT`; an ID filter combined with a
  temporal clause is rejected.

The SELECT validator rejects projections, aliases, joins, set operations,
`ORDER BY`, `GROUP BY`, `HAVING`, `LIMIT`, `OFFSET`, `FETCH`, window and other
clauses outside this v0.1 subset. Unsupported syntax produces an explicit
unsupported error instead of being silently ignored.

### Temporal preprocessing

`cairndb-parser/src/temporal.rs` scans for the word-bounded,
case-insensitive `FOR SYSTEM_TIME` sequence outside single-quoted strings,
`--` comments, and `/* ... */` comments. It extracts exactly one of:

- `FOR SYSTEM_TIME ALL`
- `FOR SYSTEM_TIME AS OF '<timestamp>'`
- `FOR SYSTEM_TIME BETWEEN '<from>' AND '<to>'`

It returns the SQL with the clause removed plus a typed
`TemporalClause`. Malformed bodies and duplicate clauses are parse errors.
Timestamp shape and temporal interval semantics remain core concerns; the
parser preserves the quoted values rather than converting them.

### Custom INSERT path

`cairndb-parser/src/insert.rs` uses a character-safe scanner for:

- `INSERT INTO table (column, ...) VALUES (value, ...)`
- `INSERT INTO table {document literal}`

It supports quoted identifiers, single-quoted strings with doubled quotes,
integers, decimals, booleans, `NULL`, one row, and trailing semicolons.
Column/value counts must match, columns must be unique, and table names must
match the core identifier shape. `INSERT ... SELECT` and multi-row values are
explicitly unsupported.

`cairndb-parser/src/doc_literal.rs` parses one nested object, including nested
objects and arrays, single-quoted or bare keys, scalar values, and an optional
trailing semicolon. Multiple document literals are unsupported; malformed
delimiters and trailing content are parse errors.

## How it works

```mermaid
sequenceDiagram
    participant App
    participant Facade as cairndb/src/lib.rs
    participant Parse as cairndb-parser/src/parse.rs
    participant IR as cairndb-parser/src/ir.rs
    participant Dispatch as cairndb/src/sql.rs
    participant Core as cairndb-core/src/db.rs

    App->>Facade: Database::sql(query)
    Facade->>Parse: parse(query)
    alt INSERT
        Parse->>Parse: insert.rs / doc_literal.rs
    else other statement
        Parse->>Parse: temporal.rs
        Parse->>Parse: standard.rs
    end
    Parse-->>IR: typed Statement
    IR-->>Dispatch: Statement
    Dispatch->>Core: create_table/query/query_at/query_between/query_all/insert
    Core-->>Dispatch: QueryResult or error
    Dispatch-->>Facade: Result<QueryResult>
    Facade-->>App: SQL result
```

The current dispatch mapping in `cairndb/src/sql.rs` is:

| IR shape | Core call |
| --- | --- |
| `CreateTable { table }` | `Database::create_table` |
| `Select` with no filter or temporal clause | `Database::query` |
| `Select` with `Filter::ById` | `Database::get` and conversion to `QueryResult` |
| `Select` with `TemporalClause::AsOf` | `Database::query_at` |
| `Select` with `TemporalClause::Between` | `Database::query_between` |
| `Select` with `TemporalClause::All` | `Database::query_all` |
| `Insert { table, data }` | `Database::insert` with `Value::Object(data)` |
| `Update`, `Delete`, `Erase` | Unsupported by dispatch until implemented |

The parser rejects an ID filter combined with a temporal clause, and dispatch
keeps a defensive error for that impossible IR combination rather than
panicking. Core performs table validation, timestamp validation, transaction
management, and temporal predicates after dispatch.

## Integration points

- `cairndb/src/lib.rs` exposes `Database::sql`, while direct Rust methods such
  as `Database::insert` and `Database::query_at` bypass SQL parsing.
- `cairndb/src/sql.rs` is the only translation layer from parser IR to the
  core facade. It imports both `cairndb-parser` and `cairndb-core`.
- `cairndb-core/src/db.rs` provides the operations used by dispatch. The
  storage engine owns physical schema and transactions; see
  [storage-engine.md](systems--storage-engine).
- `cairndb-parser/src/ir.rs` is independent of SQLite and core types. Keep the
  one-way dependency rule: `cairndb-parser` and `cairndb-core` must not depend
  on each other.
- SQL integration tests belong in `cairndb/tests/`; parser grammar and IR
  tests belong beside the parser modules. See [patterns and
  conventions](how-to-contribute--patterns-and-conventions).

## Entry points for modification

- Add or change top-level routing in `cairndb-parser/src/parse.rs`. Preserve
  the empty-input check and the custom-INSERT-before-temporal ordering.
- Extend the typed contract in `cairndb-parser/src/ir.rs` when a statement
  needs information not represented by the current IR. Then update parser
  construction and facade dispatch together.
- Change accepted `CREATE TABLE` or `SELECT` syntax in
  `cairndb-parser/src/standard.rs`; keep rejection messages specific and
  ensure unsupported sqlparser AST variants do not fall through as valid IR.
- Change `FOR SYSTEM_TIME` scanning or clause forms in
  `cairndb-parser/src/temporal.rs`. Maintain literal/comment awareness and
  leave timestamp validation to `cairndb-core/src/storage.rs`.
- Extend column/value or document-literal syntax in
  `cairndb-parser/src/insert.rs` and `cairndb-parser/src/doc_literal.rs`.
  Convert values into the existing `Statement::Insert` shape unless the
  execution contract genuinely changes.
- Implement a parsed mutation in `cairndb/src/sql.rs` only after the
  corresponding core operation and IR data are available. Do not make the
  parser call SQLite or core directly.
- Add parser unit tests beside the changed module and SQL-to-core behavior
  tests in `cairndb/tests/`; run the full workspace test suite before
  declaring the change complete.

## Key source files

| Source file | Responsibility |
| --- | --- |
| [`cairndb-parser/src/parse.rs`](../../cairndb-parser/src/parse.rs) | Validates input and chooses the custom INSERT or standard/temporal route. |
| [`cairndb-parser/src/ir.rs`](../../cairndb-parser/src/ir.rs) | Defines `Statement`, `Filter`, and `TemporalClause`, the parser-to-facade contract. |
| [`cairndb-parser/src/insert.rs`](../../cairndb-parser/src/insert.rs) | Parses column/value INSERTs and routes document literals. |
| [`cairndb-parser/src/doc_literal.rs`](../../cairndb-parser/src/doc_literal.rs) | Parses one nested Endb-style document literal into JSON data. |
| [`cairndb-parser/src/standard.rs`](../../cairndb-parser/src/standard.rs) | Validates the supported SQLite-dialect CREATE TABLE and SELECT AST subset. |
| [`cairndb-parser/src/temporal.rs`](../../cairndb-parser/src/temporal.rs) | Extracts `FOR SYSTEM_TIME` outside strings/comments. |
| [`cairndb-parser/src/error.rs`](../../cairndb-parser/src/error.rs) | Defines parse versus unsupported-syntax errors. |
| [`cairndb-parser/src/lib.rs`](../../cairndb-parser/src/lib.rs) | Exports the parser, IR types, and parser error. |
| [`cairndb/src/lib.rs`](../../cairndb/src/lib.rs) | Public `Database::sql` entry point and Rust facade. |
| [`cairndb/src/sql.rs`](../../cairndb/src/sql.rs) | Dispatches typed IR to core operations and returns query results. |
| [`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs) | Core API consumed by the dispatch layer. |
