# Contributing to Cairn

Cairn is a Rust Cargo workspace with three crates:

- `cairndb-core` is the SQLite storage engine, physical schema, versioning,
  CRUD, and temporal query layer.
- `cairndb-parser` converts SQL text into typed statement IR.
- `cairndb` is the public facade and the only crate that depends on both
  lower-level crates.

Start with [Getting started](overview--getting-started) for the build,
database API, and current SQL surface. Then read
[Patterns and conventions](how-to-contribute--patterns-and-conventions) before changing
storage, parser, or facade code.

## Contribution map

- [Development workflow](how-to-contribute--development-workflow) covers branches, change
  placement, verification, and commits.
- [Testing](how-to-contribute--testing) explains the inline unit-test and cross-crate
  integration-test layout.
- [Debugging](how-to-contribute--debugging) maps actual error types to their parser, facade,
  and storage code paths.
- [Tooling](how-to-contribute--tooling) documents Cargo, rustfmt, Clippy, CI, and the
  repository's `.factory` configuration.

For broader repository context, see [Packages](packages),
[Systems](systems), and [Features](features).
[Architecture](overview--architecture) shows the dependency direction
and SQL/write flows.

## Before editing

Run commands from the repository root:

```sh
cargo build --workspace
cargo test --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

The workspace-wide test is required because facade SQL integration tests live
in `cairndb/tests/`, while parser and storage behavior is tested in each
crate's source tree. The same checks run in
`.github/workflows/ci.yml`.

## Keep the boundaries intact

Parser changes should produce or extend the typed IR in
`cairndb-parser/src/ir.rs` and parsing modules under `cairndb-parser/src/`.
They must not call SQLite. Storage changes belong under `cairndb-core/src/`;
the public SQL-to-core dispatch belongs in `cairndb/src/sql.rs`.

Preserve the existing safety and temporal invariants:

- Validate interpolated table identifiers with
  `cairndb-core/src/schema.rs::validate_table_name`.
- Keep timestamp conversion in the Rust layer; public timestamps use the
  exact UTC format documented by `cairndb-core/src/storage.rs`.
- Route writes through `cairndb-core/src/versioning.rs` so triggers receive
  transaction context and failed writes roll back cleanly.
