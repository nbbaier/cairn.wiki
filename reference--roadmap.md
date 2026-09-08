# Roadmap

The authoritative milestone plan is
[`docs/roadmap.md`](../../docs/roadmap.md). Cairn's long-term target is
Endb SQL compatibility in an embedded, single-file, no-server package.

## Completed

### v0.1a — storage layer

The storage milestone is marked complete. It covers:

- bundled SQLite storage and schema-last JSONB documents;
- UUIDv7 IDs and integer-millisecond timestamps;
- current/history tables and BEFORE-trigger versioning;
- insert, JSON Merge Patch update, soft delete, and hard erase;
- current, full-history, point-in-time, and range queries;
- transaction and erasure logs;
- `Send + Sync` database access through a mutex-protected connection;
- `Document`, `QueryResult`, and the core error surface.

The implementation lives primarily in
[`cairndb-core/src/db.rs`](../../cairndb-core/src/db.rs),
[`cairndb-core/src/storage.rs`](../../cairndb-core/src/storage.rs), and
[`cairndb-core/src/schema.rs`](../../cairndb-core/src/schema.rs).

## Current SQL work

### v0.1b — SQL parser and dispatch

**Roadmap status: next milestone / in progress.** The repository already has
the first SQL slice: `CREATE TABLE`, `SELECT *`, ID lookup,
`FOR SYSTEM_TIME AS OF`, `BETWEEN`, `ALL`, and both one-row column/value and
document-literal `INSERT` forms. These are dispatched through
`cairndb::Database::sql()`.

The remaining v0.1b target includes:

- SQL `UPDATE`, `DELETE`, and `ERASE` dispatch;
- ID-addressed mutations (`WHERE _id = ...`);
- the complete parser IR and facade integration;
- continued rejection of arbitrary filters, projections, and unsupported
  clauses until later milestones.

See the [SQL API](api--sql-api) for the exact implemented subset rather
than assuming the roadmap's target statement table is already complete.

## Future milestones

The following work is **future work**, not part of the currently implemented
API:

| Milestone | Planned scope |
| --- | --- |
| v0.2 — Query expressiveness | Arbitrary `WHERE`, projections, aliases, `ORDER BY`, `LIMIT/OFFSET`, broader mutation filters, multi-row insert, and additional time functions. |
| v0.3 — Document and path features | Bare date/time literals, multi-document inserts, object-list/spread syntax, path navigation and mutation helpers, and conflict handling. |
| v0.4 — Advanced SQL | Joins, subqueries, aggregation, set operations, CTEs, additional operators, and richer pattern matching. |
| v0.5 — Functions, types, and temporal predicates | Function libraries, richer data types, type coercion, and period predicates such as `CONTAINS` and `OVERLAPS`. |
| v0.6 — Schema, views, assertions, and vectors | Information-schema views, SQL views, assertions, and vector distance operators/functions. |

The roadmap also lists these **unversioned future items**: explicit
transactions and savepoints, row literals, computed object fields,
bi-temporal support, history compaction and retention policies, Parquet
history export, active schema inference, JavaScript/WASM, Python and C
bindings, and a possible migration from SQLite triggers to Turso CDC.

## Compatibility direction

The target is incremental Endb SQL compatibility, not replacement of SQLite
for general-purpose workloads. The roadmap explicitly excludes client-server
mode, replication, distributed transactions, full HTAP analytics, and
adaptive indexing.

For feature-level details, see the [SQL API](api--sql-api), the
[architecture overview](overview--architecture), and the design
decisions in [`docs/decisions.md`](../../docs/decisions.md).
