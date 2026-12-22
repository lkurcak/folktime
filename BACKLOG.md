# Backlog

## Now

## Later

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

- Merging a version bump releases it, and when to is up to the agent, as in auburn.
- A review of folktime: five findings, four under Later and one for the owner under Now.
