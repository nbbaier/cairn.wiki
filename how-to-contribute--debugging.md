# Debugging

Start by identifying which layer produced the error. The public facade wraps
parser and core failures, so the variant tells you which code path to inspect.
Use [Testing](how-to-contribute--testing) for focused test commands and
[Patterns and conventions](how-to-contribute--patterns-and-conventions) for invariants that
must survive a fix.

## Reproduce from the failing layer

Run the smallest relevant test with output enabled:

```sh
cargo test -p cairndb-parser -- --nocapture
cargo test -p cairndb-core -- --nocapture
cargo test -p cairndb --test sql_select -- --nocapture
```

Then rerun the full workspace suite:

```sh
cargo test --workspace
```

## Parser and SQL failures

`cairndb-parser/src/parse.rs` trims input, rejects empty input, routes
`INSERT` to the custom parser, and sends other statements through
`cairndb-parser/src/standard.rs`. The parser error type is
`cairndb_parser::Error`:

- `Error::Parse` means the input could not be parsed, had the wrong number of
  statements, or violated a parser-level form such as a misplaced
  `FOR SYSTEM_TIME` clause.
- `Error::Unsupported` means the SQL parsed but is outside the implemented
  subset. Examples include projections other than `SELECT *`, arbitrary
  `WHERE` expressions, `ORDER BY`, joins, and column definitions in
  `CREATE TABLE`.

If parsing succeeds but SQL execution fails, inspect
`cairndb/src/sql.rs`. It dispatches `CreateTable`, `Select`, and `Insert`;
other parsed statement variants return an `Unsupported` facade error.

The public error in `cairndb/src/error.rs` preserves the source:

- `cairndb::Error::Parse(...)` wraps `cairndb_parser::Error`.
- `cairndb::Error::Core(...)` wraps `cairndb_core::Error`.

## Core error paths

The core error enum is defined in `cairndb-core/src/error.rs`. Use the
operation and error together to choose the next file:

| Error | Actual source path and likely cause |
| --- | --- |
| `TableNotFound` | `cairndb-core/src/storage.rs` read/update/delete/query methods; the logical table has not been created. `insert` auto-creates it. |
| `DocumentNotFound` | `cairndb-core/src/storage.rs` could not find the requested ID in the current table. |
| `InvalidTableName` | `cairndb-core/src/schema.rs::validate_table_name`; names must match `^[a-zA-Z_][a-zA-Z0-9_]*$`. |
| `InvalidTimestamp` | `cairndb-core/src/storage.rs::iso8601_to_epoch_ms` or epoch conversion in `cairndb-core/src/versioning.rs`; use exactly `YYYY-MM-DDTHH:MM:SS.mmmZ`, including `Z` and three millisecond digits. |
| `InvalidPath` | `cairndb-core/src/db.rs::Database::open`; the parent directory must exist and the path must be representable as UTF-8. |
| `Json` | JSON serialization or deserialization failed, commonly a non-object value passed to insert/update or malformed stored JSON. |
| `CorruptedData` | `cairndb-core/src/storage.rs` materialized `_data` as valid JSON but not as an object; inspect the database file for external modification. |
| `Sqlite` | SQLite initialization or a generated physical-table query failed; inspect the operation in `cairndb-core/src/schema.rs` or `cairndb-core/src/storage.rs`. |

For time-travel failures, check that the table exists, timestamps are in the
exact public format, `query_at` uses an inclusive `_valid_from` boundary, and
`query_between` uses the half-open `[from, to)` interval.

## Versioning and history failures

All core writes must follow the protocol in
`cairndb-core/src/versioning.rs`:

```text
begin_write -> DML -> commit
                         \-> rollback on DML error
```

The BEFORE UPDATE and BEFORE DELETE triggers in
`cairndb-core/src/schema.rs` read `_cairn_tx_context`. If history rows have
missing transaction metadata, or a failed write affects later writes, inspect
the matching operation in `cairndb-core/src/storage.rs` and verify that it
calls `commit` on success and `rollback` on error. A successful commit clears
the context; rollback restores the pre-write state.

For file-backed failures, use a temporary database fixture and inspect the
physical names (`_<table>_current` and `_<table>_history`) rather than
assuming a user table exists. There is no server or external database
process to restart.

See [Getting started](overview--getting-started), [Packages](packages),
[Systems](systems), and [Features](features) for
repository context.
