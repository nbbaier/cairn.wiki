# Cairn lore

Cairn's history is a progression from a storage-first design to a deliberately
small SQL surface. The [architecture overview](overview--architecture)
explains the resulting crate boundaries; the [feature
map](features) tracks what those milestones delivered.

## April 2026 — Identity and the storage foundation

- **2026-04-05 — Documentation before implementation.** The repository's
  earliest surviving revision, `8ab234d`, is an initial commit containing
  `docs/spec.md`. The project began with its temporal-database vision written down.
- **2026-04-08 — The name settles.** Three closely spaced commits renamed the
  project from `endb-lite` to `cairn-db`, then from `cairn-db` to `cairn`, and
  finally updated the document title to “Cairn.” The [background design
  record](background--design-decisions) gives the broader rationale.
- **2026-04-09 — Storage comes first.** The workspace scaffold, `Database::open`,
  schema infrastructure, transaction versioning, CRUD operations, and
  time-travel queries landed together in the core milestone. This established
  the SQLite tables, history triggers, and Rust API described in the
  [data-model reference](reference--data-models).

## 2026-04-29 to 2026-05 — The SQL entry point takes shape

- **2026-04-29 — The parser arrives.** `Add parser scaffold and CREATE TABLE
  end-to-end (#13)` introduced the parser crate's first end-to-end SQL path
  without coupling the parser to storage.
- **2026-05-17 — Inspiration is made explicit.** The README was updated to
  clarify the project's inspiration source, keeping the product's identity
  distinct from the systems it studies.

## 2026-07-01 to 2026-07-03 — Quality baseline and temporal SELECT

- **2026-07-01 — CI becomes a project boundary.** The repository added its
  GitHub Actions workflow, fixed formatting drift, and marked the CI baseline
  complete. The [contributor workflow](how-to-contribute--development-workflow)
  records the checks that define a healthy change.
- **2026-07-03 — Core robustness is tightened.** The project handled mutex
  poisoning, replaced a reachable `unreachable!` path with
  `Error::CorruptedData`, bounded a clock cast, and added a regression test for
  malformed stored data.
- **2026-07-03 — Temporal SELECT reaches the facade.** A
  `FOR SYSTEM_TIME` stripper, SELECT parser routing, facade dispatch, and
  integration tests connected temporal SQL to the core query API. See the
  [SQL interface](features--sql-interface) and [temporal versioning
  feature](features--temporal-versioning).

## 2026-07-06 — Planning moves to issues

- **2026-07-06 — Local plans retire.** Planning documents were synchronized
  with the GitHub-issue blueprint, then `docs/plans` was retired in favor of
  GitHub Issues. The [reference roadmap](reference--roadmap) is the durable
  scope view; issue-level work is tracked outside the repository.

## 2026-07-10 to 2026-07-11 — INSERTs become expressive

- **2026-07-10 — Column/value INSERT lands.** A custom parser path, quoted
  identifier handling, duplicate-column rejection, facade dispatch, and
  end-to-end tests added standard
  `INSERT INTO table (columns) VALUES (values)` support.
- **2026-07-10 — INSERT semantics are clarified.** Follow-up work documented
  identifier behavior and aligned the new parser with the existing typed
  statement IR. The [package guide](packages) describes why this
  remains a parser-to-facade-to-core flow.
- **2026-07-11 — The recent history shows a focused collaboration burst.**
  In the latest 47 commits through this snapshot, 42 were authored by Nico
  Baier and 5 by Claude. This is a dated sample of commit authorship, not a
  complete contributor census.
- **2026-07-11 — Document literals arrive.** Endb-style object syntax such as
  `INSERT INTO events {status: 'pending'}` was added, reviewed, and then
  consolidated into the current trailing-syntax form. This is the newest
  completed SQL milestone in the snapshot; the [roadmap](reference--roadmap)
  lists the remaining mutation and query work.
