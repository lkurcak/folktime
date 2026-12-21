[← Backlog](../BACKLOG.md)

# The README as the crate's docs

docs.rs opens on one line: "Tiny `no_std`, zero-allocation formatter for
`core::time::Duration`." The guide is in the README: the styles and their comparison table,
the minimum unit, `Format`, the Greek mu, and the notes that months and years are Julian
(365.25 days a year) and that values are truncated, not rounded. `src/lib.rs` includes the
README only under `cfg(doctest)`, to test its examples, and copies most of them again into the
docs of `Folktime::duration`. `src/duration.rs` has the minimum-unit and mu examples a third
time. Nowhere in the API docs does it say how long a month is: `Unit::Month` is "Months
(`mo`)."

## What to do

- Put `#![doc = include_str!("../README.md")]` in `src/lib.rs`, in place of the
  `readme_doctests` module. Crate docs are doctested anyway.
- Cut `Folktime::duration`'s docs down to what it does, with one example. Keep each type's and
  method's own example.
- `Unit::Month` and `Unit::Year`: say they're a twelfth of a Julian year and a Julian year
  (30.4375 and 365.25 days).
- `Style::Detailed` says "two whole-number units", but below a microsecond it shows one
  (`999ns`), so say that. `Duration`'s docs name `with_style` and `with_min_unit` as the ways
  to customize it, and leave out `with_greek_mu`.

If the owner's other libraries do the same, this could be a forge check, since forge already
reads Cargo manifests through the API: a library whose `lib.rs` has a line or two of crate
docs while its README has the examples.
