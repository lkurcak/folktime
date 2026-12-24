[← Backlog](../BACKLOG.md)

# Honor the width in `{:>8}`

`Display` for `Duration` in `src/duration.rs` hands the formatter to the style, which calls
`write!(f, …)`, and that drops the caller's width, fill and alignment. `{d:>8}`, `{d:<8}` and
`{d:*^9}` all print `2.05m`, with no padding and no warning, where a string or std's own
`Duration` (`{:>8?}`) is padded. Lining up a column, as the README's table of styles does,
takes `d.to_string()` first: an allocation, in a crate whose point is not to need one. No
test or doc mentions it. typr and tend don't use a width, so neither is affected.

## What to do

- With no width given, write straight to the formatter, as now.
- With one, write into a buffer on the stack, then the padding around it. The longest output is
  12 bytes (`100μs 999ns`), from a sweep of every style and floor with the Greek mu:

  | Style      | Characters | Bytes, with `μs` |
  |------------|-----------:|-----------------:|
  | `Mini`     |          5 |                6 |
  | `Compact`  |          6 |                7 |
  | `Whole`    |          5 |                6 |
  | `Detailed` |         11 |               12 |

  The "length bound" item in the backlog needs the same numbers.
- Count characters, not bytes, for the width: `μ` is two bytes.
- Don't use `Formatter::pad`: it takes a precision as a length to cut to, so `{d:>8.1}` would
  print `2`. `width()`, `fill()` and `align()` are enough, and the precision stays ignored.
- With no alignment given, pad on the right (`{:8}` gives `2.05m   `), as std's `Duration` does.
- Tests for each alignment, a fill, a width shorter than the output, `μs`, and a width in
  `tests/no_alloc.rs`. An example in the README, and a line in the changelog: the output
  changes for anyone who passes a width today.

The review tried this in a scratch copy, in about 25 lines: the padding came out right, and
the existing tests passed.
