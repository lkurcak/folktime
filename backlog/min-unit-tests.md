[← Backlog](../BACKLOG.md)

# Test every minimum unit in every style

`with_min_unit` picks the leading unit through a ladder of 13 guards
(`secs < DAY && min <= Unit::Hour`, …), copied into each of
`src/duration/{mini,compact,whole,detailed}.rs`. The tests set a floor of `Nanosecond`,
`Microsecond` (in `Detailed` only, through `tests/format.rs`), `Millisecond`, `Second` or
`Minute`, and never anything higher. The README and the API docs don't either.

The review shifted each guard's unit one step up or down, one shift at a time, and ran
`cargo test`: 71 of the 92 shifts passed. In every style, every guard from `Hour` to
`MegaYear` can name the wrong unit without a test failing, so `with_min_unit(Unit::Day)`
could render hours, or weeks, and nobody would notice. Every shift that failed was at a guard
from `Microsecond` to `Minute`.

## What to do

- A table-driven test, one row per style, floor and duration, across all 13 units: a duration
  below the floor (shown in the floor unit, like `0.00h`), one at the floor, and one past the
  next unit up (where the floor no longer matters). Keep the expected strings literal, as the
  other tests do.
- A test of the README's style comparison table, row by row. Nothing checks it today. The
  review checked it by hand, and it matches 0.5.0.
- While there, give `test` and `test2` in `tests/{compact,whole,detailed}.rs` real names.
  `compact.rs`'s `w_6` checks the output character by character, where it could just compare
  it with `"4.34w"`.
- Run the check below again: every shift should now fail a test.

## The check

Run it from outside a scratch copy of the repo: it rewrites the copy's sources and restores
them.

```python
import pathlib, re, subprocess, sys

root = pathlib.Path(sys.argv[1])
units = ["Nanosecond", "Microsecond", "Millisecond", "Second", "Minute", "Hour", "Day",
         "Week", "Month", "Year", "KiloYear", "MegaYear", "GigaYear"]
survivors = []
for style in ["mini", "compact", "whole", "detailed"]:
    path = root / "src/duration" / f"{style}.rs"
    orig = path.read_text()
    for m in re.finditer(r"min <= Unit::(\w+)", orig):
        i = units.index(m.group(1))
        for j in (i - 1, i + 1):
            if not 0 <= j < len(units):
                continue
            path.write_text(orig[:m.start()] + f"min <= Unit::{units[j]}" + orig[m.end():])
            if subprocess.run(["cargo", "test", "-q"], cwd=root, capture_output=True).returncode == 0:
                line = orig[:m.start()].count("\n") + 1
                survivors.append(f"{style}.rs:{line} {units[i]} -> {units[j]}")
    path.write_text(orig)
print(len(survivors), "survived", *survivors, sep="\n")
```

Once [One unit ladder, not four](unit-ladder.md) has folded the four ladders into one, the
check needs rewriting for the new code. `cargo mutants` does the same thing more generally.
