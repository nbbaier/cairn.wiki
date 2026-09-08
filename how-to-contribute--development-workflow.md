# Development workflow

Work from the repository root. Read [Getting started](overview--getting-started)
for the public API and [Patterns and conventions](how-to-contribute--patterns-and-conventions)
for crate boundaries, SQL identifier validation, timestamps, and write
transactions.

## 1. Create a focused branch

Use the repository's branch naming convention:

```sh
git switch -c feat/<slug>
# or
git switch -c fix/<slug>
```

Keep the change focused on one behavior or maintenance goal. Commit subjects
are short, imperative, and target `main` when the change is reviewed.

## 2. Locate the owning layer

Use the narrowest layer that can express the change:

| Change | Primary location | Test location |
| --- | --- | --- |
| SQL grammar or supported syntax | `cairndb-parser/src/parse.rs`, `cairndb-parser/src/standard.rs`, or another parser module | Inline `#[cfg(test)]` module under `cairndb-parser/src/` |
| Statement shape | `cairndb-parser/src/ir.rs` | Parser unit tests |
| SQL-to-core dispatch | `cairndb/src/sql.rs` | `cairndb/tests/` when behavior crosses crates |
| Physical tables or triggers | `cairndb-core/src/schema.rs` | Core schema tests |
| CRUD or temporal queries | `cairndb-core/src/storage.rs` and `cairndb-core/src/db.rs` | Core tests, plus facade integration tests when applicable |
| Write transaction behavior | `cairndb-core/src/versioning.rs` | Core transaction and lifecycle tests |

Do not make `cairndb-core` depend on `cairndb-parser`, or the reverse. The
facade in `cairndb/src/` is the dependency boundary.

## 3. Implement with existing invariants

For parser work, return typed `Statement` values rather than raw SQL. For
storage work, validate table names through
`cairndb-core/src/schema.rs::validate_table_name`; use SQLite parameters for
values. For every write in `cairndb-core/src/storage.rs`, preserve the
`begin_write` → DML → `commit` or `rollback` protocol from
`cairndb-core/src/versioning.rs`.

Keep public timestamp parsing and formatting in Rust. The storage layer
accepts the exact `YYYY-MM-DDTHH:MM:SS.mmmZ` UTC form and stores epoch
milliseconds internally.

## 4. Add the smallest proving test

Start with a unit test beside the implementation:

- Parser tests should assert the `cairndb-parser/src/ir.rs` value or the
  concrete parser error.
- Core tests should exercise schema, trigger, timestamp, transaction, or
  storage behavior directly.
- Cross-crate SQL flows belong in `cairndb/tests/`.

Use `Database::open_in_memory()` by default. Use `tempfile` only for file
persistence, WAL, or path validation behavior.

## 5. Verify from the root

Run a focused test while iterating, then the full required checks:

```sh
cargo test -p cairndb-parser
cargo test -p cairndb-core
cargo test -p cairndb

cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

The final `cargo test --workspace` is mandatory even if a focused package
test passed. The CI equivalent is defined in `.github/workflows/ci.yml`.

## 6. Review the local change

Before committing, inspect both the status and the patch:

```sh
git status --short
git diff --check
git diff
```

Confirm that generated physical-table names, timestamps, transaction context,
and parser/facade boundaries remain unchanged unless the change explicitly
requires them. Commit with a short imperative subject after the checks pass.

See [Packages](packages), [Systems](systems), and
[Features](features) for the corresponding repository areas.
