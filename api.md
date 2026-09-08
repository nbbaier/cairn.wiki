# API reference

Cairn exposes two public surfaces:

| Surface | Use it for | Reference |
| --- | --- | --- |
| Rust API | CRUD, temporal queries, and direct access to typed `Document` values | [Rust API](api--rust-api) |
| SQL API | The currently implemented SQL subset through `Database::sql()` | [SQL API](api--sql-api) |

The `cairndb` crate is the public facade. It wraps the storage engine from
`cairndb-core` and translates parser output from `cairndb-parser` into core
operations. The two lower-level crates do not depend on one another. See
[architecture](overview--architecture) for the request flow and
[patterns and conventions](how-to-contribute--patterns-and-conventions)
for the dependency rule.

## Quick start

```rust
use cairndb::Database;
use serde_json::json;

fn main() -> Result<(), cairndb::Error> {
    let db = Database::open_in_memory()?;
    let doc = db.insert("events", json!({"kind": "deploy"}))?;
    let current = db.get("events", doc.id())?;

    assert_eq!(current.get("kind"), Some(&json!("deploy")));
    Ok(())
}
```

For a complete setup, including file-backed databases and workspace checks,
see [getting started](overview--getting-started).

## API boundaries

- `cairndb::Database` is the recommended facade and adds `sql()`.
- `cairndb_core::Database` provides the storage API without SQL parsing.
- `Document` and `QueryResult` are re-exported by the facade from
  `cairndb-core`.
- SQL statements return `QueryResult`, including an empty result for
  statements such as `CREATE TABLE`.

The public facade is defined in
[`cairndb/src/lib.rs`](../../cairndb/src/lib.rs). Storage methods are
implemented in [`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs), and
the SQL dispatch boundary is
[`cairndb/src/sql.rs`](../../cairndb/src/sql.rs).
