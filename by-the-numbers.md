# Cairn by the numbers

This is a measured snapshot of `main` as of **2026-07-11**, at commit
`1f9cd4d` (`main` and `origin/main` point to the same commit). It complements
the [overview](overview), [package guide](packages), and
[feature map](features).

| Measure | Value | Counting rule |
| --- | ---: | --- |
| Workspace crates | 3 | `cairndb`, `cairndb-core`, and `cairndb-parser` |
| Rust source lines | 7,301 | `wc -l` across every `.rs` file in the three crates, including integration tests |
| Survey source files | 21 | 18 Rust files under crate `src/` directories plus 3 crate `Cargo.toml` files; integration tests are not included in this file count |
| Integration test files | 3 | The three files under `cairndb/tests/` |
| Commits on `main` | 86 | `git rev-list --count main` at the snapshot commit |
| Explicit bot co-author entries | 16 visible entries, lower bound | `Co-authored-by` trailers for bots in the visible history; this is an attribution lower bound, not a total of all automation involved |

The line count measures the repository's Rust surface, not a complexity score:
comments, tests, and blank lines are included. The source-file survey is kept
separate because it intentionally excludes integration-test files. For the
design context behind the shape of the workspace, see the [background design
decisions](background--design-decisions), and for the current scope see the
[roadmap](reference--roadmap).
