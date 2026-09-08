# Rust API

The Rust API is available from both `cairndb` and `cairndb-core`. The facade
(`cairndb`) is the normal application entry point; it exposes the core
operations and also provides [`Database::sql`](api--sql-api). The core crate
provides the same database operations without a parser dependency.

Source: [`cairndb/src/lib.rs`](../../cairndb/src/lib.rs) and
[`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs).

## Opening a database

| Signature | Behavior |
| --- | --- |
| `Database::open(path: impl AsRef<Path>) -> Result<Database>` | Opens or creates a file-backed SQLite database. The parent directory must already exist and the path must be valid UTF-8. |
| `Database::open_in_memory() -> Result<Database>` | Creates an in-memory SQLite database. |

Opening initializes the system tables and configures WAL mode through the core
database initialization path. A file-backed database can be dropped and
reopened to recover its documents and history.

```rust
use cairndb::Database;

let memory = Database::open_in_memory()?;
let persistent = Database::open("cairn.db")?;
# let _ = (memory, persistent);
```

## Database methods

All methods return `cairndb::Result<T>` on the facade. The corresponding
`cairndb_core::Database` methods return `cairndb_core::Result<T>`.

| Method | Signature | Semantics |
| --- | --- | --- |
| Create | `create_table(&self, name: &str) -> Result<()>` | Creates the logical table's physical current/history tables and triggers. Idempotent. |
| Insert | `insert(&self, table: &str, data: Value) -> Result<Document>` | Inserts a JSON object, assigns a UUIDv7 ID and system timestamp, and auto-creates the table. |
| Update | `update(&self, table: &str, id: &str, patch: Value) -> Result<Document>` | Applies an RFC 7396 JSON Merge Patch and returns the new current version. |
| Soft delete | `delete(&self, table: &str, id: &str) -> Result<()>` | Removes the current row while preserving a `DELETE` history version. |
| Erase | `erase(&self, table: &str, id: &str) -> Result<()>` | Permanently removes current and history rows and records the erasure in `_erasure_log`. Idempotent. |
| Get | `get(&self, table: &str, id: &str) -> Result<Document>` | Reads one non-deleted current document by ID. |
| Current query | `query(&self, table: &str) -> Result<QueryResult>` | Returns all current, non-deleted documents. |
| Full-history query | `query_all(&self, table: &str) -> Result<QueryResult>` | Returns history rows plus current rows for every version. |
| Point-in-time query | `query_at(&self, table: &str, timestamp_iso: &str) -> Result<QueryResult>` | Returns the state at an inclusive ISO 8601 UTC timestamp. |
| Range query | `query_between(&self, table: &str, from_iso: &str, to_iso: &str) -> Result<QueryResult>` | Returns versions active during the half-open range `[from, to)`. Equal or reversed ranges are empty. |

Table names must match `^[a-zA-Z_][a-zA-Z0-9_]*$`. This validation is
performed by [`cairndb-core/src/schema.rs`](../../cairndb-core/src/schema.rs)
before names are interpolated into physical-table SQL.

### Insert and update data

`insert` accepts only a JSON object. Arrays, scalars, and `null` return a
JSON error. An empty object is valid.

`update` also requires an object patch. Keys not present in the patch are
preserved; setting a key to `null` removes it:

```rust
use cairndb::Database;
use serde_json::json;

let db = Database::open_in_memory()?;
let original = db.insert("events", json!({
    "status": "pending",
    "attempts": 1
}))?;

let updated = db.update(
    "events",
    original.id(),
    json!({
        "status": "complete",
        "attempts": null
    }),
)?;

assert_eq!(updated.get("status"), Some(&json!("complete")));
assert!(updated.get("attempts").is_none());
# Ok::<(), cairndb::Error>(())
```

## `Document`

`Document` is a versioned JSON object with system metadata. Its data remains a
`serde_json::Map<String, serde_json::Value>`; storage columns such as `_data`
and `_valid_from` are not exposed as ordinary user fields.

| Method | Signature | Returns |
| --- | --- | --- |
| `id` | `id(&self) -> &str` | The hyphenated UUIDv7 document ID. |
| `data` | `data(&self) -> &Map<String, Value>` | The complete JSON object. |
| `get` | `get(&self, key: &str) -> Option<&Value>` | One value from the data object. |
| `system_time` | `system_time(&self) -> String` | The version's `YYYY-MM-DDTHH:MM:SS.mmmZ` UTC timestamp. |
| `txn_id` | `txn_id(&self) -> i64` | The transaction that created or last modified the version. |
| `op` | `op(&self) -> Option<&str>` | `Some("UPDATE")` or `Some("DELETE")` for history rows; `None` for current rows. |
| `valid_to` | `valid_to(&self) -> Option<i64>` | Internal epoch-millisecond end time for history rows; `None` for current rows. |

`system_time()` is the public representation of the internal
epoch-millisecond `_valid_from` value. Timestamp parsing and formatting are
implemented in [`cairndb-core/src/storage.rs`](../../cairndb-core/src/storage.rs)
and [`cairndb-core/src/document.rs`](../../cairndb-core/src/document.rs).

## `QueryResult`

`QueryResult` wraps a collection of `Document` values.

| Method | Signature | Behavior |
| --- | --- | --- |
| `len` | `len(&self) -> usize` | Number of documents. |
| `is_empty` | `is_empty(&self) -> bool` | Whether the result has no documents. |
| `documents` | `documents(&self) -> &[Document]` | Borrows all documents as a slice. |
| `into_documents` | `into_documents(self) -> Vec<Document>` | Consumes the result and returns its vector. |

`QueryResult` implements `IntoIterator` for both an owned result and a
borrowed result.

```rust
let results = db.query("events")?;
for document in &results {
    println!("{} at {}", document.id(), document.system_time());
}
# Ok::<(), cairndb::Error>(())
```

## Errors

The facade error in [`cairndb/src/error.rs`](../../cairndb/src/error.rs)
preserves the crate boundary:

| Variant | Meaning |
| --- | --- |
| `cairndb::Error::Core(cairndb_core::Error)` | Storage, SQLite, JSON, path, timestamp, table, document, or corruption error. |
| `cairndb::Error::Parse(cairndb_parser::Error)` | SQL parsing or unsupported SQL syntax error. |

Core errors in
[`cairndb-core/src/error.rs`](../../cairndb-core/src/error.rs) include
`Sqlite`, `Json`, `InvalidPath`, `InvalidTimestamp`, `TableNotFound`,
`DocumentNotFound`, `InvalidTableName`, and `CorruptedData`.

`get`, `update`, and `delete` distinguish a missing table from a missing
document. `erase` intentionally returns success when the table or document is
already absent.

## Concurrency

`Database` is `Send + Sync`. The core stores one SQLite connection behind a
`Mutex`, so operations are serialized through that connection and the same
instance can be shared through `Arc<Database>`.
