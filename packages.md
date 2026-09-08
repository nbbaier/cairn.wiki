# Packages
Active contributors: Nico Baier

Cairn is a Cargo workspace with three crates. The dependency direction is deliberately one-way: the public `cairndb` facade depends on `cairndb-core` and `cairndb-parser`, while the storage engine and parser remain independent.

```mermaid
graph LR
    App[Application] --> Facade[cairndb]
    Facade --> Core[cairndb-core]
    Facade --> Parser[cairndb-parser]
    Core --> SQLite[(Embedded SQLite)]
```

## Package pages

- [`cairndb-core`](packages--cairndb-core) owns the SQLite-backed storage engine, physical schema, versioning triggers, CRUD, and temporal queries.
- [`cairndb-parser`](packages--cairndb-parser) converts the supported SQL subset into typed `Statement`, `Filter`, and `TemporalClause` IR. It does not access storage.
- [`cairndb`](packages--cairndb) is the public facade. It exposes the Rust API, parses SQL through `cairndb-parser`, and dispatches supported statements to `cairndb-core`.

## Choosing a package

Use `cairndb` for application code. Work in `cairndb-core` when changing document storage, SQLite schema, transaction metadata, or temporal behavior. Work in `cairndb-parser` when adding or tightening SQL grammar and IR. A SQL feature normally crosses the parser and facade: add or extend the typed IR and parser first, then add dispatch in `cairndb`.

The repository contains no service runtime or deployment application; these crates are an embedded library. See [the architecture overview](overview--architecture), [getting started](overview--getting-started), and [patterns and conventions](how-to-contribute--patterns-and-conventions) for workspace-wide boundaries and workflows.
