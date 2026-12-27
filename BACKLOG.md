# Backlog

## Now

## Later

- [Test every style and minimum unit against the exact value](backlog/exact-test.md): one test,
  tried and ready to add, catches all 229 ways the review broke `src/`, where today's tests miss
  100. It covers the two test items below, and goes before the unit ladder.
- Light: set `no-std: true` in `.github/workflows/ci.yml`, as split-paragraphs does. Nothing
  builds folktime without std today: an `extern crate std` in `src/lib.rs` passes CI's tests and
  clippy. A `#![no_std]` crate whose CI doesn't set it could be a forge check.
- [Honor the width in `{:>8}`](backlog/width.md): `Display` drops width, fill and alignment
  without a word, so lining up a column takes a `to_string()`, which allocates.
- Test `Mini` at each unit's edges, as `tests/compact.rs` does: moving any of its boundaries from
  a minute up by a second, or mislabeling `d`, `y`, `ky` or `My`, passes the suite. `Compact`
  lacks only the last second before `1.00ky`.
- Light: `exclude` `/.github`, `/BACKLOG.md`, `/backlog` and `/CLAUDE.md` in `Cargo.toml` before
  the next release, which would be the first to put the backlog and the notes for agents on
  crates.io. split-paragraphs has the same item, so this could be a forge check.
- [Test every minimum unit in every style](backlog/min-unit-tests.md): no test sets a floor
  above `Minute`, and 71 of 92 one-unit shifts of the floors' guards pass the suite.
- [One unit ladder, not four](backlog/unit-ladder.md): each style copies the same 13-step
  choice of unit, and `Duration` copies `Format`'s fields and builders. After the tests above.
- [The README as the crate's docs](backlog/crate-docs.md): docs.rs opens on one line, and only
  the README says that months and years are Julian.
- Light: CHANGELOG.md lacks 0.2.1 (ky, My and Gy in `Whole` and `Detailed`) and 0.3.1 (docs),
  both on crates.io. A changelog missing a published version could be a forge check.
- Rename `with_min_unit` to `with_min_primary_unit` (or `with_leading_unit_floor`): it floors the
  leading unit, not the smallest unit shown, and `Detailed` may still add a smaller one (was #19).
- A length bound: `Format::max_len()`, or a documented and tested maximum length for each style
  and configuration, for terminals, tables, logs and badges (was #20).

## Done

- A third review of folktime: two findings, both under Later.
- A second review of folktime: three findings, all under Later.
- Merging a version bump releases it, and when to is up to the agent, as in auburn.
- A review of folktime: five findings, four under Later and one for the owner under Now.
