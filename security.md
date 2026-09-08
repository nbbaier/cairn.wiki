# Security considerations

Cairn is an embedded database, not a network service or an authorization
system. The application that opens a database normally has the same access as
the database process and its file. This page records the concrete safety
properties currently present in the implementation and the boundaries that
remain the host application's responsibility. It is not a complete threat
model or a security certification.

For the architecture around these controls, see [the overview](overview)
and [the background index](background).

## Trust boundaries

| Boundary | Current control | Important limitation |
| --- | --- | --- |
| SQL text and identifiers | The parser accepts a deliberately limited statement set. Table names are checked by `validate_table_name` in `cairndb-core/src/schema.rs`. Custom `INSERT` parsing applies the same identifier shape after unquoting in `cairndb-parser/src/insert.rs`. | This validates names; it does not authenticate the caller, authorize tables, or make arbitrary untrusted SQL safe to execute as an application feature. |
| Generated physical table names | Core validates logical table names before constructing names such as `_<table>_current` and `_<table>_history`. The allowlist is the safety invariant behind those interpolated SQL identifiers. | Do not add an interpolation site or bypass validation. A future change to the name grammar requires a fresh review of every generated SQL statement. |
| Values, IDs, and document contents | Values and IDs are passed to SQLite through rusqlite parameters in `cairndb-core/src/storage.rs`. JSON/document materialization checks the expected object shape and reports `Error::CorruptedData` instead of treating malformed stored data as a valid document. | Parameter binding does not validate business meaning, size, sensitive content, or authorization. A caller must still impose resource and data-governance limits. |
| Database file | SQLite transactions, the single `Mutex<Connection>`, and WAL provide local consistency and serialize access through the Cairn API. | There is no encryption, file-integrity signature, sandbox, credential store, or multi-tenant isolation. File permissions, backups, key management, and process isolation belong to the host application. |

## SQL and identifier handling

The safest way to use the SQL interface is to keep user-controlled values in
the value positions supported by the API and let the parser produce its typed
statement IR. The facade dispatches that IR to the core API; the parser does
not emit executable SQL strings. The relevant boundary is implemented in
`cairndb-parser/src/ir.rs` and
`cairndb/src/sql.rs`.

Table names are different from values because SQLite cannot bind an identifier
as a parameter. Every core operation must preserve the allowlist in
`cairndb-core/src/schema.rs` before a logical name is
used to form a physical name. The custom `INSERT` parser also rejects invalid
table identifiers in
`cairndb-parser/src/insert.rs`; quoted identifiers
are unquoted before the restricted shape is checked. This is defense against
SQL injection through generated names, not a permission mechanism.

The parser's limited grammar is also a safety and compatibility constraint,
not a promise to execute the full SQLite language. Unsupported syntax should
be rejected and handled by the caller rather than passed through as raw SQL.
See [parser pitfalls](background--pitfalls#parser-limitations).

## Values and corrupted files

Document data is serialized as JSON/JSONB in the physical current and history
tables. The storage layer binds the serialized value, ID, and temporal
parameters rather than interpolating them. When a physical row cannot be
materialized as the expected object, the core returns `Error::CorruptedData`;
it should not silently turn a scalar or malformed value into a normal
document. The checks and error path are in
`cairndb-core/src/storage.rs` and
`cairndb-core/src/error.rs`.

This is corruption detection at the API boundary, not tamper evidence. A
process with write access to the SQLite file can change or delete data,
triggers, indexes, or system tables. Applications that need stronger
integrity should protect the file and its backups, use operating-system
permissions, and consider an application-level integrity or backup strategy.

## Versioning, history, and erasure

Updates and ordinary deletes are intentionally non-destructive. BEFORE
triggers copy the previous current row into the logical table's history table,
so history is a data-retention surface. The triggers and physical layout are
created in `cairndb-core/src/schema.rs`; the write
paths are in `cairndb-core/src/storage.rs`.

`ERASE` is the explicit destructive operation. It removes the document from
the current and history tables, but `_erasure_log` retains table, document ID,
and erase-time metadata. This supports an audit trail without retaining the
document payload. Logical erasure from one SQLite file does not erase copies
already present in WAL files, filesystem snapshots, backups, exports, or
replicas managed outside Cairn. Plan retention and backup deletion separately
when erasure has regulatory significance.

Transaction context is stored in the regular `_cairn_tx_context` system table,
not a temporary table, because main-schema SQLite triggers cannot read the temp
schema. Access is serialized by the `Mutex<Connection>` design. Code that
directly mutates physical tables or manipulates this system table can defeat
the versioning assumptions; use the public API instead. See [trigger context
pitfalls](background--pitfalls#trigger-context-is-part-of-the-write-protocol).

## What Cairn does not provide

Cairn currently has no:

- user authentication, authorization, roles, or per-table access control;
- network listener, remote protocol, TLS, or service boundary;
- secret management, encryption-at-rest, key rotation, or secure deletion of
  external copies;
- audit/logging/metrics runtime for security events;
- resource quotas or defenses against an application that intentionally
  submits very large documents or queries.

An application exposing Cairn to multiple users must establish those controls
before handing untrusted parties access to a `Database` or its file. Treat the
database file and the process holding the connection as one trust domain.

## Security maintenance checklist

When changing the storage or parser layers:

1. Preserve name validation before every generated physical identifier.
2. Keep values, IDs, patches, and timestamps parameter-bound in
   `cairndb-core/src/storage.rs`.
3. Keep parser output typed and independent from core; do not replace the IR
   boundary with raw SQL generation.
4. Test malformed JSON/document rows as `Error::CorruptedData`.
5. Re-check trigger context setup and cleanup on commit and rollback.
6. Document whether a change affects current rows, history retention, or
   `_erasure_log`.
7. Treat changes to the physical schema or timestamp format as migration and
   compatibility work, not as an internal refactor.
