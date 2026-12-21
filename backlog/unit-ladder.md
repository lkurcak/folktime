[← Backlog](../BACKLOG.md)

# One unit ladder, not four

Each style module repeats the same code before it formats anything: a 13-step `if` chain
that picks the leading unit from the seconds, the nanoseconds and the minimum unit, with each
unit's length and label written out in every step. The four copies in
`src/duration/{mini,compact,whole,detailed}.rs` differ only in what each step writes. A new
unit, or a fix to a guard, means four edits, and the tests wouldn't catch a missed one (see
[Test every minimum unit in every style](min-unit-tests.md), which goes first).

`Duration` in `src/duration.rs` repeats `Format` in the same way: it has the same three
fields (`style`, `min_unit`, `greek_mu`) and the same three `with_*` builders, and
`Format::duration` copies the fields across one by one.

## Shape

- `Unit` gets its length in seconds (or nanoseconds) and its label, and the unit that
  `Detailed` shows after it: the next smaller one, except that months are followed by
  days.
- One function picks the leading unit from the duration and the floor. Each style then
  formats that unit: with one or two decimals (`Mini`, `Compact`), as a whole number
  (`Whole`), or as a whole number followed by the next unit (`Detailed`).
- `Duration { duration, format: Format }`, with its builders calling `Format`'s.
- Keep these as they are: the zero case (`0.00s` with no floor), `Compact`'s sub-second
  precision below ten minutes, `Detailed` showing a single unit below a microsecond, and the
  full range of `core::time::Duration`. The public API doesn't change.

## The overflow comments

`fmt_100` and `fmt_10` multiply seconds by 100 or 10. That can only overflow in the last
branch, where the seconds can reach `u64::MAX`. `compact.rs`'s comments say something else:

- The `My` branch shifts both operands right by 1 "to prevent overflow". But the seconds there
  are below `GIGA_YEAR`, and `GIGA_YEAR * 100` (3.2e18) fits in a `u64` (1.8e19), so the
  shift prevents nothing.
- The `Gy` branch says it needs a larger shift "because GIGA_YEAR * 100 exceeds u64::MAX",
  which it doesn't. What overflows is `u64::MAX * 100`.
- `mini.rs` shifts by 4 in its `Gy` branch with no comment at all.

With one place doing this arithmetic, in `u128` (`core` has it) or with the shift explained,
all three go away.
