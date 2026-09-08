# Tooling

Cairn is a Cargo workspace, not a web service. Run commands from the
repository root. See [Getting started](overview--getting-started) for
the normal setup and [Development workflow](how-to-contribute--development-workflow) for the
change cycle.

## Cargo workspace

The workspace is declared in `Cargo.toml` and contains `cairndb`,
`cairndb-core`, and `cairndb-parser`. The core crate bundles SQLite through
the dependency configuration in `cairndb-core/Cargo.toml`; no system SQLite
installation or database service is required.

Common commands:

```sh
cargo build --workspace
cargo check --workspace
cargo test --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

Use package filters for iteration:

```sh
cargo test -p cairndb-parser
cargo test -p cairndb-core
cargo test -p cairndb
```

The workspace lockfile is `Cargo.lock`. Avoid adding a second build system or
dependency direction: `cairndb-core` and `cairndb-parser` remain independent,
and `cairndb` owns their composition.

## rustfmt and Clippy

`cargo fmt --check` verifies formatting without changing files. If formatting
needs to be applied locally, run `cargo fmt`, then rerun the check.

Clippy is run with all targets and warnings denied:

```sh
cargo clippy --workspace --all-targets -- -D warnings
```

Fix the underlying warning rather than weakening the lint command. Run both
commands before the final workspace test.

## GitHub Actions

`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests. Its
`check` job uses Ubuntu, checks out the repository, installs the stable Rust
toolchain with `rustfmt` and `clippy`, enables the Swatinem Rust cache, and
runs:

```sh
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

These are the repository's authoritative local checks.

## Factory configuration

The `.factory` directory provides local automation configuration:

- `.factory/services.yaml` defines `build` as `cargo build --workspace`,
  `test` as `cargo test --workspace`, `clippy` as
  `cargo clippy --all-targets`, and `check` as `cargo check --workspace`.
- `.factory/services.yaml` has `services: {}`, so no long-running service is
  provisioned.
- `.factory/init.sh` runs
  `cargo check --workspace 2>/dev/null || cargo fetch` to check or fetch
  workspace dependencies.

The `.factory` shortcuts do not replace the CI Clippy command: use
`--workspace --all-targets -- -D warnings` for the full check.

## No app development server

Cairn is an embedded library. There is no `cargo run` application, HTTP
server, deployment process, monitor runtime, or service port to start. Use
Rust tests and in-memory SQLite for normal development. File-backed behavior
is exercised with `tempfile` and `Database::open` in
`cairndb-core/src/db.rs`.

For repository orientation, see [Packages](packages),
[Systems](systems), and [Features](features).
For code placement and invariants, see
[Patterns and conventions](how-to-contribute--patterns-and-conventions).
