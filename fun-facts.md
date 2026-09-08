# Cairn fun facts

These are small, verifiable details from the repository rather than invented
complexity scores. For the larger picture, start with the
[overview](overview), then browse the [packages](packages)
and [features](features).

- **The longest Rust file is `cairndb-core/src/storage.rs`.** At the snapshot
  it is 1,809 lines, ahead of `cairndb-core/src/db.rs` at 1,475 lines.
- **The first revision is documentation-only.** The 2026-04-05 initial commit
  contains `docs/spec.md`; the workspace code appears in later April commits.
- **The name changed twice before the title settled.** On 2026-04-08,
  `endb-lite` became `cairn-db`, then `cairn`, followed seconds later by a
  title update to “Cairn.”
- **Automation is visible, but the count is conservative.** The history
  contains 16 explicit bot co-author trailers, reported as a lower bound
  because trailers only capture attribution recorded in visible commits.
- **One logical table has a physical shadow.** A table such as `events` maps
  to `_events_current` and `_events_history`, with triggers preserving
  superseded versions. The [data-model reference](reference--data-models)
  and [temporal versioning feature](features--temporal-versioning) show why
  this makes time travel possible.
- **The database is embedded all the way down.** SQLite is bundled through
  `rusqlite`; Cairn exposes an in-process Rust API rather than starting a
  server. The [architecture page](overview--architecture) covers the
  dependency direction and write flow, while the [background decisions](background--design-decisions)
  explain the scope.
