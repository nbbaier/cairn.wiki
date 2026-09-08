# Dependencies

Cairn is a Cargo workspace with three crates and a deliberate one-way
dependency graph. The authoritative manifests are
[`Cargo.toml`](../../Cargo.toml),
[`cairndb/Cargo.toml`](../../cairndb/Cargo.toml),
[`cairndb-core/Cargo.toml`](../../cairndb-core/Cargo.toml), and
[`cairndb-parser/Cargo.toml`](../../cairndb-parser/Cargo.toml).

## Workspace graph

```text
cairndb
├── cairndb-core
└── cairndb-parser

cairndb-core  -/-> cairndb-parser
cairndb-parser -/-> cairndb-core
```

`cairndb` is the only crate that depends on both lower-level crates. This
keeps the parser independent of SQLite and lets the core be tested without
SQL syntax.

## Direct dependencies

| Crate | Runtime dependencies | Development dependencies | Role |
| --- | --- | --- | --- |
| `cairndb` | `cairndb-core` (path), `cairndb-parser` (path), `serde_json = "1"`, `thiserror = "2"` | `tempfile = "3"` | Public facade, SQL entry point, and facade error conversion. |
| `cairndb-core` | `rusqlite = "0.34"` with `bundled`, `serde = "1"` with `derive`, `serde_json = "1"`, `thiserror = "2"`, `uuid = "1"` with `v7` | `tempfile = "3"` | SQLite storage, versioning, JSON documents, UUIDv7 IDs, and temporal queries. |
| `cairndb-parser` | `sqlparser = "0.55"`, `serde_json = "1"`, `thiserror = "2"` | None declared | SQL parsing, document literals, temporal clause extraction, and typed IR. |

The manifest version constraints above are the declared requirements, not a
promise that every transitive package resolves to the same version forever.
`Cargo.lock` records the workspace's resolved dependency graph.

## Why these dependencies exist

- **`rusqlite` with `bundled`** embeds SQLite and avoids requiring a system
  SQLite installation. It is used only by `cairndb-core`.
- **`serde` and `serde_json`** represent document maps and values and provide
  `Document` serialization.
- **`uuid` with `v7`** generates time-sortable document IDs.
- **`thiserror`** defines the core, parser, and facade error surfaces.
- **`sqlparser`** parses standard SQL constructs while Cairn's custom parser
  handles document-literal `INSERT` and temporal preprocessing handles
  `FOR SYSTEM_TIME`.
- **`tempfile`** is test-only for file-backed persistence and WAL tests.

The parser emits the `Statement` IR from
[`cairndb-parser/src/ir.rs`](../../cairndb-parser/src/ir.rs), not raw SQL.
The facade maps that IR to core methods in
[`cairndb/src/sql.rs`](../../cairndb/src/sql.rs).

## Upgrade and validation surface

Dependency updates affect the workspace through Cargo manifests and the
committed lockfile. Validate changes with the repository's full checks:

```sh
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

The CI workflow runs the same format, Clippy, and workspace test commands. Do
not add a parser-to-core or core-to-parser dependency to bypass the workspace
boundary; extend the IR or facade instead.
