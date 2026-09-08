# cairndb-parser
Active contributors: Nico Baier

## Purpose

`cairndb-parser` converts the supported SQL subset into typed intermediate representation. It is intentionally storage-agnostic: it returns `Statement`, `Filter`, and `TemporalClause` values and never opens SQLite or emits executable storage SQL.

The parser currently handles `CREATE TABLE`, `SELECT`, temporal `SELECT`, and two forms of `INSERT`. The IR also contains `Update`, `Delete`, and `Erase` variants for the wider language boundary, but the current standard parser does not emit those statements and the facade does not dispatch them. See [the SQL interface](features--sql-interface) for the user-facing subset.

## Directory layout

- `cairndb-parser/src/lib.rs` exposes the parser entry point, error type, and IR types.
- `cairndb-parser/src/parse.rs` checks the input and routes INSERT or standard SQL parsing.
- `cairndb-parser/src/insert.rs` parses column/value and document-literal INSERT syntax.
- `cairndb-parser/src/doc_literal.rs` parses nested Endb-style object literals.
- `cairndb-parser/src/temporal.rs` extracts `FOR SYSTEM_TIME` before standard SQL parsing.
- `cairndb-parser/src/standard.rs` uses `sqlparser` for `CREATE TABLE` and `SELECT` validation.
- `cairndb-parser/src/ir.rs` defines the typed statement, filter, and temporal enums.
- `cairndb-parser/src/error.rs` defines parse and unsupported-syntax errors.

## Key abstractions

- `Statement` is the parser-to-facade contract. Its current variants are `CreateTable`, `Insert`, `Select`, `Update`, `Delete`, and `Erase`.
- `Filter::ById` represents the only supported `WHERE` filter: `_id = '<id>'`.
- `TemporalClause` represents `AsOf(timestamp)`, `Between(from, to)`, or `All`.
- The parser returns JSON values in `Insert` data maps, so the facade can pass the map directly to the core document API.
- `Error::Parse` identifies malformed input; `Error::Unsupported` identifies valid-looking syntax outside the implemented subset.

## How it works

`parse` trims the input and rejects empty SQL. It identifies INSERT by its first keyword and sends it to the custom scanner. Every other statement first passes through `strip_system_time`, because `sqlparser` does not understand Cairn's non-standard temporal clause. The remaining SQL and extracted temporal value go to the standard parser.

The custom INSERT parser accepts:

- `INSERT INTO table (column, ...) VALUES (value, ...)`, with strings, integers, floats, booleans, and `NULL`;
- one Endb-style document literal such as `INSERT INTO events {status: 'pending', nested: {ready: true}}`;
- quoted identifiers, escaped single quotes, optional trailing semicolons, and whitespace.

It rejects multi-row VALUES, `INSERT ... SELECT`, duplicate columns, empty lists, and trailing input. Document literals support nested objects and arrays, but multiple document literals and trailing commas are rejected. Document-literal keys may be bare identifiers or single-quoted strings.

The standard path uses SQLite dialect parsing and then narrows the AST. `CREATE TABLE` must be a simple schemaless table name without column definitions. `SELECT` must be `SELECT *` from one unaliased, unqualified table, optionally with the ID-only filter or one temporal clause. Joins, projections, expressions, ordering, grouping, limits, set operations, and other broader SQL features return `Unsupported`.

The temporal scanner is literal- and comment-aware. It ignores `FOR SYSTEM_TIME` text inside strings, line comments, and block comments, rejects duplicate temporal clauses, and accepts only `ALL`, `AS OF '<timestamp>'`, or `BETWEEN '<timestamp>' AND '<timestamp>'`.

## Integration points

- `sqlparser` supplies the general SQL lexer/parser for the standard path.
- `serde_json` supplies the typed values carried by INSERT IR.
- `cairndb` calls `parse` from `Database::sql` and owns all translation from IR to storage methods.
- `cairndb-parser` has no dependency on `cairndb-core`; this lets grammar and IR tests run without SQLite. See the [core package](packages--cairndb-core), [facade package](packages--cairndb), and [architecture overview](overview--architecture).

## Entry points for modification

- Add or change the parser-to-facade contract in `cairndb-parser/src/ir.rs` first.
- Change statement routing or empty-input handling in `cairndb-parser/src/parse.rs`.
- Extend column/value syntax in `cairndb-parser/src/insert.rs`; extend nested literal syntax in `cairndb-parser/src/doc_literal.rs`.
- Change temporal syntax extraction in `cairndb-parser/src/temporal.rs`; keep it aware of literals and comments.
- Change `CREATE TABLE` and `SELECT` acceptance rules in `cairndb-parser/src/standard.rs`.
- When a new statement becomes executable, update `cairndb/src/sql.rs` as well; parser support alone does not make a SQL operation available.
- Keep parser tests next to the module they cover. Add end-to-end SQL tests under `cairndb/tests/`.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb-parser/src/ir.rs` | Typed `Statement`, `Filter`, and `TemporalClause` contract |
| `cairndb-parser/src/parse.rs` | Top-level routing and empty-input validation |
| `cairndb-parser/src/insert.rs` | Column/value INSERT scanner and value conversion |
| `cairndb-parser/src/doc_literal.rs` | Nested document-literal parser |
| `cairndb-parser/src/temporal.rs` | `FOR SYSTEM_TIME` extraction and temporal clause parsing |
| `cairndb-parser/src/standard.rs` | `sqlparser` AST narrowing for CREATE and SELECT |
| `cairndb-parser/src/error.rs` | Parse and unsupported-syntax errors |
| `cairndb-parser/src/lib.rs` | Public parser exports |
