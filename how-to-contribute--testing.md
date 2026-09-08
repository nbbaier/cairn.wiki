# Testing

Cairn uses focused inline unit tests and cross-crate integration tests. Read
[Development workflow](how-to-contribute--development-workflow) for where a change belongs,
and [Patterns and conventions](how-to-contribute--patterns-and-conventions) for the testing
and dependency rules.

## Test layout

| Scope | Location | What it proves |
| --- | --- | --- |
| Parser unit tests | `cairndb-parser/src/` beside the parser module | SQL grammar, typed IR, temporal clauses, and parser errors without SQLite |
| Core unit tests | `cairndb-core/src/` beside schema, storage, database, and versioning code | Physical schema, triggers, CRUD, timestamps, transactions, and temporal queries |
| Facade integration tests | `cairndb/tests/` | SQL parsing, dispatch, and end-to-end behavior across `cairndb-parser`, `cairndb`, and `cairndb-core` |

The current SQL integration suites are
`cairndb/tests/sql_create_table.rs`, `cairndb/tests/sql_insert.rs`, and
`cairndb/tests/sql_select.rs`. Keep new parser and storage tests inline in
their owning modules unless the behavior crosses crate boundaries.

## Choose a database fixture

Use the in-memory database for normal tests:

```rust
let db = cairndb::Database::open_in_memory()?;
```

This avoids filesystem state and is the default for facade and storage
behavior. Use `tempfile::tempdir()` with `Database::open(...)` only when the
test proves file persistence, reopen behavior, WAL mode, or invalid path
handling. The open and WAL setup is implemented in
`cairndb-core/src/db.rs`.

For temporal behavior, retain the returned document timestamps and pass the
exact UTC strings to `query_at` or `query_between`. For lifecycle tests,
assert both current results and history metadata such as `op()` and
`valid_to()`.

## Run tests

Run the complete workspace suite before declaring a change complete:

```sh
cargo test --workspace
```

During iteration, use package or integration-test filters:

```sh
cargo test -p cairndb-parser
cargo test -p cairndb-core
cargo test -p cairndb
cargo test -p cairndb --test sql_create_table
cargo test -p cairndb --test sql_insert
cargo test -p cairndb --test sql_select
```

To keep test output visible while diagnosing a failure:

```sh
cargo test -p cairndb-core -- --nocapture
```

Do not replace the workspace run with only a package run: SQL behavior is
covered in `cairndb/tests/`, while lower-level behavior is covered by inline
tests in the two implementation crates.

## Test the relevant contract

- Parser changes should assert exact `Statement`, `Filter`, or
  `TemporalClause` values from `cairndb-parser/src/ir.rs`, and should
  distinguish `Parse` from `Unsupported`.
- Schema changes should cover valid and invalid names, idempotent creation,
  `_current` and `_history` tables, and versioning triggers in
  `cairndb-core/src/schema.rs`.
- Storage changes should cover current reads, history after update/delete,
  time-travel boundaries, and rollback after failed writes in
  `cairndb-core/src/storage.rs` and `cairndb-core/src/versioning.rs`.
- Facade changes should cover the SQL-to-core path through
  `cairndb/src/sql.rs`, not only the parser output.

## Match CI locally

The required verification set is:

```sh
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

These are the `Format`, `Clippy`, and `Test` steps in
`.github/workflows/ci.yml`. CI runs on pushes to `main` and on pull requests
with a stable Rust toolchain plus the `rustfmt` and `clippy` components.

For repository context, see [Getting started](overview--getting-started),
[Packages](packages), [Systems](systems), and
[Features](features).
