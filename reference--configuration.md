# Configuration

Cairn has no runtime configuration file, environment-variable contract, or
server process. Configuration is intentionally small: choose the Cargo crate
and choose whether to open SQLite in memory or at a path. The database owns
its schema, triggers, timestamp representation, and WAL initialization.

## Cargo and build configuration

The workspace is declared in [`Cargo.toml`](../../Cargo.toml):

```toml
[workspace]
members = ["cairndb", "cairndb-core", "cairndb-parser"]
resolver = "2"
```

The workspace targets Rust edition 2021. Build, format, lint, and test checks
are the commands in [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml):

```sh
cargo build --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

The core crate enables the `bundled` feature for `rusqlite`, so the SQLite
library is built with the project rather than requiring a system SQLite
installation. See [dependencies](reference--dependencies) for the complete manifest
surface.

## Database opening modes

The facade offers two constructors:

```rust
use cairndb::Database;

let ephemeral = Database::open_in_memory()?;
let persistent = Database::open("data/cairn.db")?;
# let _ = (ephemeral, persistent);
# Ok::<(), cairndb::Error>(())
```

`Database::open(path)` creates the database file if needed. If the path has a
parent component, that parent must already exist; Cairn does not create
directories. The path must be representable as UTF-8, otherwise the operation
returns `InvalidPath`.

`Database::open_in_memory()` creates an isolated SQLite database that lasts
until the `Database` value is dropped. Use it for tests and short-lived
workloads. Use a file-backed path when data and history must survive a close
and reopen.

The opening and initialization behavior is implemented in
[`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs).

## SQLite initialization

Every database open:

1. creates a single SQLite connection;
2. requests WAL journal mode;
3. creates `_transactions`, `_schema_registry`, `_erasure_log`, and
   `_cairn_tx_context` if they do not exist.

There is no public option to disable WAL, supply a connection pool, change the
journal mode, or provide custom SQLite pragmas. The connection is protected
by a mutex and the resulting `Database` is `Send + Sync`.

The core initialization path is in
[`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs), while system-table
DDL is in [`cairndb-core/src/schema.rs`](../../cairndb-core/src/schema.rs).

## What is not configurable

The following are fixed implementation policies rather than runtime settings:

- logical table names use the allowlist
  `^[a-zA-Z_][a-zA-Z0-9_]*$`;
- documents are JSON objects stored in Cairn-managed physical tables;
- document IDs are UUIDv7 strings;
- internal timestamps are epoch milliseconds;
- public timestamps use `YYYY-MM-DDTHH:MM:SS.mmmZ`;
- update and delete history is captured by Cairn-owned BEFORE triggers;
- schema-last table creation is automatic on first insert, with optional
  idempotent `create_table`.

These policies are described in the [data model](reference--data-models), not
overridden by environment variables.
