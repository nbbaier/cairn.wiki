# Architecture

Cairn has a narrow dependency direction: the public facade depends on the parser and storage engine, while the parser and storage engine remain independent. SQL becomes a typed IR before it reaches storage. Rust API calls bypass parsing and enter the same core storage functions.

## Components

```mermaid
graph LR
    App[Application] --> Facade[cairndb facade]
    Facade --> Parser[cairndb-parser]
    Facade --> Core[cairndb-core]
    Parser -->|Statement IR| Facade
    Core --> Schema[Physical schema and triggers]
    Core --> Storage[CRUD and temporal queries]
    Core --> Txn[Transaction protocol]
    Schema --> SQLite[(SQLite file or memory)]
    Storage --> SQLite
    Txn --> SQLite
```

- The facade in `cairndb/src/lib.rs` owns the public `Database` wrapper and re-exports `Document` and `QueryResult`.
- The parser in `cairndb-parser/src/parse.rs` chooses the custom INSERT parser or the standard SQL path.
- The core in `cairndb-core/src/db.rs` owns one `rusqlite::Connection` behind a `Mutex`, initializes SQLite, and delegates operations to schema, storage, and versioning modules.
- SQLite is bundled through the `rusqlite` dependency declared in `cairndb-core/Cargo.toml`. There is no server process or external database service.

## SQL request flow

```mermaid
sequenceDiagram
    participant App
    participant Facade as cairndb::Database
    participant Parser as cairndb-parser
    participant Dispatch as cairndb/src/sql.rs
    participant Core as cairndb-core
    participant SQLite

    App->>Facade: sql(query)
    Facade->>Parser: parse(query)
    Parser-->>Facade: Statement IR
    Facade->>Dispatch: execute(IR)
    Dispatch->>Core: query/insert/create_table
    Core->>SQLite: prepared SQL and triggers
    SQLite-->>Core: rows or mutation result
    Core-->>Facade: QueryResult
    Facade-->>App: Result<QueryResult>
```

`cairndb-parser/src/ir.rs` contains `Statement`, `Filter`, and `TemporalClause`. The parser never returns raw SQL for execution. `cairndb/src/sql.rs` currently dispatches `CreateTable`, `Select`, and `Insert`; other parsed statement variants are returned as unsupported by the facade until their dispatch is implemented.

## Write flow

Every core write follows the protocol documented in `cairndb-core/src/versioning.rs`:

1. `begin_write` opens a SQLite transaction, records a row in `_transactions`, and places the current transaction ID and timestamp in `_cairn_tx_context`.
2. `cairndb-core/src/storage.rs` performs the insert, update, delete, or erase.
3. BEFORE UPDATE and BEFORE DELETE triggers in `cairndb-core/src/schema.rs` copy old rows into the logical table's history table.
4. `commit` persists the mutation and clears `_cairn_tx_context`. Errors call `rollback`.

```mermaid
graph TD
    Write[Database write method] --> Begin[begin_write]
    Begin --> Context[_cairn_tx_context]
    Begin --> TxLog[_transactions]
    Write --> DML[Current-table DML]
    DML --> UpdateTrigger[BEFORE UPDATE trigger]
    DML --> DeleteTrigger[BEFORE DELETE trigger]
    UpdateTrigger --> History[_table_history]
    DeleteTrigger --> History
    DML --> Commit[commit or rollback]
    Commit --> Current[_table_current]
```

## Storage shape

Each logical table `events` maps to `_events_current` and `_events_history`. Current rows contain `_id`, JSON `_data`, `_valid_from`, and `_txn_id`. History rows add `_valid_to` and `_op`. The system tables `_transactions`, `_schema_registry`, `_erasure_log`, and `_cairn_tx_context` are created when a database opens.

Internal timestamps are integer epoch milliseconds. Public methods accept ISO 8601 UTC strings in the exact `YYYY-MM-DDTHH:MM:SS.mmmZ` format. Conversion occurs in the Rust layer, primarily in `cairndb-core/src/storage.rs` and `cairndb-core/src/document.rs`.

## Dependency rule

The workspace intentionally prevents a parser/storage cycle:

```text
cairndb  -> cairndb-parser
cairndb  -> cairndb-core
cairndb-parser -/-> cairndb-core
cairndb-core -/-> cairndb-parser
```

This lets parser tests inspect IR without SQLite and lets core tests validate storage without coupling to SQL syntax. See [the package pages](packages) and [the parser dispatch system](systems--parser-dispatch).
