# SQL API

`cairndb::Database::sql(&self, query: &str) -> Result<QueryResult>` parses one
SQL statement and dispatches its typed IR to the Rust storage API. It is not a
general-purpose SQLite execution method: the current facade supports a small,
document-oriented subset.

The public entry point is in
[`cairndb/src/lib.rs`](../../cairndb/src/lib.rs); parsing is in
[`cairndb-parser/src/parse.rs`](../../cairndb-parser/src/parse.rs), and
dispatch is in [`cairndb/src/sql.rs`](../../cairndb/src/sql.rs).

## Supported statements

| SQL form | Result and dispatch |
| --- | --- |
| `CREATE TABLE table` | Calls `create_table`; returns an empty `QueryResult`. Tables are schemaless, so column definitions are not allowed. |
| `INSERT INTO table (columns) VALUES (values)` | Calls `insert`; supports exactly one row. |
| `INSERT INTO table {key: value, ...}` | Calls `insert` with one Endb-style document literal. |
| `SELECT * FROM table` | Calls `query` for current, non-deleted documents. |
| `SELECT * FROM table WHERE _id = 'id'` | Calls `get` and returns a one-document result. |
| `SELECT * FROM table FOR SYSTEM_TIME AS OF 'timestamp'` | Calls `query_at`. |
| `SELECT * FROM table FOR SYSTEM_TIME BETWEEN 'from' AND 'to'` | Calls `query_between`. |
| `SELECT * FROM table FOR SYSTEM_TIME ALL` | Calls `query_all`. |

Keywords are case-insensitive. A trailing semicolon is accepted. Table names
must still satisfy the core allowlist
`^[a-zA-Z_][a-zA-Z0-9_]*$`; double-quoted simple identifiers are accepted
before that validation is applied.

### Examples

```rust
use cairndb::Database;

let db = Database::open_in_memory()?;

db.sql("CREATE TABLE events")?;
db.sql("INSERT INTO events (kind, ok) VALUES ('deploy', TRUE)")?;
db.sql("INSERT INTO events {service: 'api', attempt: 1}")?;

let current = db.sql("SELECT * FROM events")?;
let all_versions = db.sql("SELECT * FROM events FOR SYSTEM_TIME ALL")?;
# let _ = (current, all_versions);
# Ok::<(), cairndb::Error>(())
```

The document-literal parser accepts strings, integers, floats, booleans,
`null`, nested objects, and arrays:

```sql
INSERT INTO stores {
    brand: 'Alonzo Analog Synthesizers',
    addresses: [
        {city: 'New Jersey', country: 'United States'},
        {city: 'Göttingen', country: 'Germany'}
    ]
};
```

Column/value `INSERT` accepts single-quoted strings, integer and floating
point literals, `TRUE`, `FALSE`, and `NULL`. Duplicate columns, mismatched
column/value counts, multi-row `VALUES`, and `INSERT ... SELECT` are rejected.
Dates and timestamps in document data must currently be quoted strings.

## Temporal syntax

Timestamps in temporal SQL use exactly
`YYYY-MM-DDTHH:MM:SS.mmmZ`, for example
`'2026-04-01T00:00:00.000Z'`.

```sql
-- Current state (the default)
SELECT * FROM events;

-- State at an inclusive point in time
SELECT * FROM events
FOR SYSTEM_TIME AS OF '2026-04-01T00:00:00.000Z';

-- Versions active during [from, to)
SELECT * FROM events
FOR SYSTEM_TIME BETWEEN
    '2026-04-01T00:00:00.000Z'
    AND '2026-04-09T00:00:00.000Z';

-- History plus current rows
SELECT * FROM events FOR SYSTEM_TIME ALL;
```

`WHERE _id = 'id'` cannot be combined with `FOR SYSTEM_TIME`. Temporal
queries are dispatched to the corresponding core methods and therefore use
the same inclusive point and half-open range semantics as the Rust API.

## Current limitations

The parser and facade currently reject or do not dispatch:

- SQL `UPDATE`, `DELETE`, and `ERASE` (use the Rust methods for mutations).
- Arbitrary `WHERE` expressions; only `_id = 'id'` is supported.
- Projections other than `SELECT *`.
- Joins, table aliases, qualified table names, `ORDER BY`, `LIMIT`, `OFFSET`,
  `GROUP BY`, `HAVING`, set operations, CTEs, and other advanced SQL clauses.
- Multi-row inserts and `INSERT ... SELECT`.
- SQL parameter binding through `Database::sql`; the method accepts a query
  string and the currently supported ID filter is a quoted literal.

The parser IR already has `Update`, `Delete`, and `Erase` variants, but the
current standard parser and facade dispatch do not make those statements
executable. Planned expansion is tracked in the
[roadmap](reference--roadmap).

## Errors and execution model

`sql()` returns `cairndb::Error::Parse` for malformed or unsupported SQL and
`cairndb::Error::Core` for storage errors such as an invalid timestamp, missing
table, or missing document. SQL is parsed into the typed `Statement` enum
defined in [`cairndb-parser/src/ir.rs`](../../cairndb-parser/src/ir.rs); raw
SQL is never sent to the core API.

## Related pages

- [Rust API](api--rust-api) for full CRUD and temporal operations.
- [Parser and dispatch architecture](overview--architecture).
- [SQL feature page](features--sql-interface) for the feature-level view.
