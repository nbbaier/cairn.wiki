# Background

These pages explain why Cairn has its current shape and where its sharp edges
are. They supplement the [overview](overview), which is the
starting point for architecture and usage.

## Read by purpose

- [Design decisions](background--design-decisions) — the numbered choices that define
  the storage model, crate boundaries, parser, and public API.
- [Pitfalls](background--pitfalls) — implementation and usage details that are easy to
  get wrong, including physical names, trigger context, timestamps, temporal
  semantics, parser scope, and erasure.
- [Migration context](background--migration-context) — what is implemented on vanilla
  SQLite today and what a possible future Turso CDC transition would have to
  preserve.
- [Security considerations](security) — concrete controls and
  limitations at the SQL, storage, document, and file boundaries.

## Related documentation

- [Architecture](overview--architecture) follows a request through the
  parser, facade, and storage engine.
- [Getting started](overview--getting-started) covers the build and usage
  path.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions)
  records repository implementation conventions.
- The source design specification is at
  `docs/spec.md`.
- The numbered design log is at
  `docs/decisions.md`.
- Scope and future milestones are at
  `docs/roadmap.md`.

## Current scope in one paragraph

Cairn is an in-process, schema-last document database built on bundled
rusqlite and vanilla SQLite. A logical table owns a current table, an
append-only history table, and BEFORE triggers. The public Rust API and the
incremental SQL facade share the same core storage layer. The parser emits a
typed IR and supports only the statement and value forms described in the
roadmap; it is not a general-purpose SQLite compatibility layer.
