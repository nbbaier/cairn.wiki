# Patterns and conventions

Cairn keeps the storage, parser, and facade layers separate. New code should preserve that direction, use the existing error types, and test behavior at the narrowest layer that can prove it.

## Keep crate boundaries one-way

`cairndb-core` and `cairndb-parser` must not depend on one another. The `cairndb` crate is the only place that imports both. Parser changes should produce or extend the typed IR in `cairndb-parser/src/ir.rs`; they should not call SQLite. Storage changes belong in `cairndb-core/src/` and should be testable through the Rust API.

## Validate names before interpolating SQL

Physical table names are built with `format!` in `cairndb-core/src/schema.rs` and `cairndb-core/src/storage.rs`. The allowlist in `validate_table_name` accepts only names matching the shape `^[a-zA-Z_][a-zA-Z0-9_]*$`. Do not add another interpolation path that skips this validation or weaken the allowlist.

Values use rusqlite parameters. SQL identifiers and values are separate concerns: identifier validation protects generated physical table names, while parameters protect document data and IDs.

## Use the existing error surface

The core error enum in `cairndb-core/src/error.rs` covers SQLite, JSON, paths, timestamps, missing tables and documents, invalid names, and corrupted stored data. The parser error enum in `cairndb-parser/src/error.rs` distinguishes parse failures from unsupported syntax. The facade in `cairndb/src/error.rs` converts both into one public error type.

Avoid panics in reachable library paths. The storage materialization code returns `Error::CorruptedData` when stored `_data` is not an object. `unwrap` and `expect` are appropriate in tests or where an invariant has been established locally, not as a substitute for a public error path.

## Keep time conversion in Rust

SQLite stores timestamps as integer epoch milliseconds. Public methods use exactly formatted ISO 8601 UTC strings. Conversion helpers live in `cairndb-core/src/storage.rs` and `cairndb-core/src/document.rs`. Do not move timestamp formatting into generated SQL or accept a looser public format without updating the documented invariant and tests.

## Use the transaction protocol for writes

Core writes must use `versioning::begin_write`, perform DML, and then call `commit` or `rollback`. The transaction context is required by the BEFORE UPDATE and BEFORE DELETE triggers. Bypassing the protocol can create history rows with missing metadata or leave transaction state behind.

## Prefer small, focused tests

- Put parser grammar and IR tests beside the parser module.
- Put schema, trigger, timestamp, and storage tests in `cairndb-core/src/`.
- Put facade behavior and SQL-to-core flows in `cairndb/tests/`.
- Use `Database::open_in_memory()` unless a test proves persistence, WAL mode, or file path handling.

The workspace CI contract is `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and `cargo test --workspace`. See [testing](how-to-contribute--testing) for the full test layout and [development workflow](how-to-contribute--development-workflow) for the change cycle.
