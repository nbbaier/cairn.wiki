# Cairn overview

Cairn is an embedded temporal document database built on SQLite. It stores JSON documents in a single in-process database, keeps prior versions automatically, and exposes both a Rust API and an incremental SQL interface.

The repository is a Cargo workspace with three crates:

| Crate | Role |
| --- | --- |
| `cairndb-core` | Storage engine, physical schema, versioning triggers, CRUD, and temporal queries |
| `cairndb-parser` | SQL text to typed statement IR |
| `cairndb` | Public facade that dispatches parser IR to the core API |

The storage layer is the complete v0.1a milestone. The SQL layer is in the v0.1b milestone: `CREATE TABLE`, `SELECT`, temporal `SELECT`, and both column/value and document-literal `INSERT` are implemented. The remaining mutation statements and broader query syntax are planned in `docs/roadmap.md`.

## Start here

- [Architecture](overview--architecture) explains the crate boundaries and write/query flows.
- [Getting started](overview--getting-started) shows how to build, test, open a database, and use the Rust and SQL APIs.
- [Packages](packages) describes each workspace crate.
- [Features](features) groups the user-visible database capabilities.
- [API reference](api) lists the public Rust and SQL surfaces.
- [Data models](reference--data-models) documents logical documents and physical SQLite tables.

## What Cairn provides

- Schema-last JSON document storage. Inserting into a new logical table creates its physical tables automatically through `cairndb-core/src/schema.rs`.
- UUIDv7 document IDs and millisecond system timestamps, materialized as ISO 8601 UTC strings by `cairndb-core/src/document.rs`.
- Non-destructive `update` and `delete` operations. BEFORE triggers copy superseded rows into history in `cairndb-core/src/schema.rs`.
- `query_at`, `query_between`, and `query_all` time-travel methods implemented in `cairndb-core/src/storage.rs`.
- Explicit `erase`, which removes current and historical rows and writes an audit record to `_erasure_log`.
- `Database::sql()` in `cairndb/src/lib.rs`, which parses SQL and dispatches the typed IR through `cairndb/src/sql.rs`.

## Scope

Cairn is intentionally not a server, replication system, or general-purpose SQLite replacement. It does not bind a port or start a daemon. The design targets local-first applications, personal data stores, developer tools, and other workloads that need a small temporal store inside one process. See [the design specification](background--design-decisions) and [the roadmap](reference--roadmap) for the current scope and future milestones.
