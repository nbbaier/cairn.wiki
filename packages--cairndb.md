# cairndb
Active contributors: Nico Baier

## Purpose

`cairndb` is Cairn's public facade crate. It exposes the application-facing `Database`, re-exports `Document` and `QueryResult`, converts parser and storage errors into one public error type, and provides the `Database::sql` entry point.

The facade is the only crate that depends on both `cairndb-core` and `cairndb-parser`. It contains no independent storage model: direct Rust methods and supported SQL statements converge on the same core operations. See the [package index](packages) and [architecture overview](overview--architecture) for the dependency boundary.

## Directory layout

- `cairndb/src/lib.rs` defines the public `Database` wrapper and direct Rust methods.
- `cairndb/src/sql.rs` parses SQL and dispatches supported IR variants.
- `cairndb/src/error.rs` combines core and parser errors into the public `Error`.
- `cairndb/tests/sql_create_table.rs` tests SQL table creation through the facade.
- `cairndb/tests/sql_insert.rs` tests column/value and document-literal INSERT flows.
- `cairndb/tests/sql_select.rs` tests current, ID-filtered, and temporal SELECT flows.

## Key abstractions

- `Database` owns an inner `cairndb_core::Database` and delegates all direct storage calls.
- The direct API supports open, table creation, insert, update, delete, erase, get, current query, all-version query, point-in-time query, and range query.
- `Database::sql` is a narrow adapter: it invokes `cairndb_parser::parse`, matches typed IR, and calls the corresponding direct method.
- `Document` and `QueryResult` are re-exported from `cairndb-core`, so SQL and direct Rust callers consume the same result types.
- `Error` wraps either a core error or a parser error. A successful `CREATE TABLE` returns an empty `QueryResult`; an INSERT returns a one-document `QueryResult`.

## How it works

### Direct Rust path

`Database::open` and `Database::open_in_memory` construct the core database and wrap it. `create_table`, `insert`, `update`, `delete`, `erase`, `get`, `query`, `query_all`, `query_at`, and `query_between` forward their arguments and map core errors into the facade error type. There is no second connection or duplicate transaction layer in this crate.

### SQL path

`Database::sql` sends the query to the parser, then dispatches the resulting IR:

| Parsed statement | Facade operation |
| --- | --- |
| `CreateTable` | `Database::create_table`, returning an empty result |
| `Insert` | `Database::insert` with the IR map wrapped as a JSON object |
| `Select` without a clause | `query`, or `get` for `WHERE _id = '<id>'` |
| `Select ... FOR SYSTEM_TIME AS OF` | `query_at` |
| `Select ... FOR SYSTEM_TIME BETWEEN` | `query_between` |
| `Select ... FOR SYSTEM_TIME ALL` | `query_all` |

The parser rejects an ID filter combined with a temporal clause before dispatch. The match in `cairndb/src/sql.rs` retains a defensive error for that impossible combination. The IR's update, delete, and erase variants are not currently implemented by this dispatcher, so SQL mutation beyond INSERT is not available through `Database::sql`.

The currently supported SQL shape is intentionally small: `SELECT *` from one table, optional ID lookup or temporal clause, schemaless `CREATE TABLE`, and single-row INSERT in either column/value or document-literal form. See [the SQL interface](features--sql-interface) for examples and limitations.

## Integration points

- `cairndb-core` supplies the embedded SQLite-backed database and all document behavior.
- `cairndb-parser` supplies typed SQL IR and parser errors; it never receives a core connection.
- `serde_json` converts parser INSERT maps into the core's JSON object input.
- Applications should depend on this crate rather than reaching through the facade for normal use. The core package remains useful for direct storage-oriented Rust callers.
- There is no service runtime, HTTP layer, deployment app, or remote database integration in this crate.

## Entry points for modification

- Add or change public Rust methods and re-exports in `cairndb/src/lib.rs`.
- Add SQL dispatch only after the parser emits a stable typed variant; implement the match arm in `cairndb/src/sql.rs`.
- Keep error conversion in `cairndb/src/error.rs`; do not leak parser or core implementation details into a new public path accidentally.
- Add cross-crate SQL behavior tests under `cairndb/tests/`. Parser grammar belongs beside `cairndb-parser/src/`, while storage behavior belongs beside `cairndb-core/src/`.
- Preserve the dependency rule: this facade may depend on both lower-level crates, but neither lower-level crate may depend on `cairndb`.

## Key source files

| File | Responsibility |
| --- | --- |
| `cairndb/src/lib.rs` | Public `Database`, direct API, and core result re-exports |
| `cairndb/src/sql.rs` | Parser invocation and typed IR dispatch |
| `cairndb/src/error.rs` | Public error conversion for core and parser failures |
| `cairndb/tests/sql_create_table.rs` | End-to-end CREATE TABLE coverage |
| `cairndb/tests/sql_insert.rs` | End-to-end INSERT coverage |
| `cairndb/tests/sql_select.rs` | End-to-end current, filtered, and temporal SELECT coverage |
