# Getting started

Cairn is a Rust workspace. Use `cargo` from the repository root to build all crates and run the full test suite. The public crate is `cairndb`; `cairndb-core` is useful when an application needs the storage API directly.

## Prerequisites

- A stable Rust toolchain with Cargo.
- A filesystem path whose parent directory already exists when opening a file-backed database.

The core crate uses `rusqlite` with the `bundled` feature in `cairndb-core/Cargo.toml`, so a system SQLite installation is not required.

## Build and test

```sh
cargo build --workspace
cargo test --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

The same format, Clippy, and workspace test commands run in `.github/workflows/ci.yml`. Run `cargo test --workspace`, rather than testing only one crate, because SQL integration tests live in `cairndb/tests/`.

## Open a database

The public facade in `cairndb/src/lib.rs` supports memory and file-backed databases:

```rust
use cairndb::Database;
use serde_json::json;

fn main() -> Result<(), cairndb::Error> {
    let db = Database::open_in_memory()?;
    let doc = db.insert("events", json!({
        "kind": "deploy",
        "status": "pending"
    }))?;

    let current = db.get("events", doc.id())?;
    assert_eq!(current.get("status"), Some(&json!("pending")));
    Ok(())
}
```

Use `Database::open("data.db")` for a persistent file. `cairndb-core/src/db.rs` validates the parent path, enables WAL mode, and initializes system tables during open. `Database` is `Send + Sync` because its connection is protected by a mutex.

## Use temporal operations

The core API in `cairndb-core/src/db.rs` exposes current, historical, and time-window reads:

```rust
let updated = db.update("events", doc.id(), json!({"status": "done"}))?;
let snapshot = db.query_at("events", &doc.system_time())?;
let history = db.query_between(
    "events",
    "2026-01-01T00:00:00.000Z",
    "2026-12-31T00:00:00.000Z",
)?;
let all_versions = db.query_all("events")?;
db.delete("events", doc.id())?; // soft delete
db.erase("events", doc.id())?;  // permanent removal
```

`update` uses JSON Merge Patch semantics. A `null` value removes a key. `delete` preserves the prior document in history. `erase` removes current and history rows and records the table and document ID in `_erasure_log`.

## Use SQL

The facade's `Database::sql()` accepts the currently implemented subset:

```rust
let db = Database::open_in_memory()?;
db.sql("CREATE TABLE events")?;

let inserted = db.sql(
    "INSERT INTO events {kind: 'deploy', status: 'pending'}"
)?;

let now = db.sql("SELECT * FROM events")?;
let history = db.sql("SELECT * FROM events FOR SYSTEM_TIME ALL")?;
```

The parser also accepts standard column/value INSERT syntax:

```sql
INSERT INTO events (kind, status) VALUES ('deploy', 'pending');
```

Current SQL limitations include ID-only `WHERE` filters, `SELECT *` only, no SQL `UPDATE`, `DELETE`, or `ERASE` dispatch in the facade, no projections, and no arbitrary expressions. See [SQL interface](features--sql-interface) and [the roadmap](reference--roadmap).

## Where to make changes

- Add storage behavior in `cairndb-core/src/storage.rs`, with schema changes in `cairndb-core/src/schema.rs`.
- Add SQL syntax or IR in `cairndb-parser/src/`, then add facade dispatch in `cairndb/src/sql.rs`.
- Add cross-crate behavior tests under `cairndb/tests/`.

Read [testing](how-to-contribute--testing) before changing a behavior that spans crates.
