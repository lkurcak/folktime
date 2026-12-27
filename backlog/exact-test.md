[← Backlog](../BACKLOG.md)

# Test every style and minimum unit against the exact value

A test that works out the exact value in `u128` nanoseconds, and compares it with what
folktime shows, covers what the tests miss in one go: all four styles, all 13 minimum units,
and each unit's edges. It needs no knowledge of how `src/` picks the unit, so it's also what
makes [One unit ladder, not four](unit-ladder.md) safe to do.

The review tried it on a scratch copy. `src/` was broken in 229 ways, one at a time: each
minimum unit one step up or down, each boundary between units one second up or down, each
cutoff (10, 100, `US`, `MS`) up or down by one, and each unit's label replaced.

| Broken       | Ways | Missed by today's tests | Missed by the test below |
|--------------|-----:|------------------------:|-------------------------:|
| Minimum unit |   92 |                      71 |                        0 |
| Boundary     |   72 |                      19 |                        0 |
| Cutoff       |   28 |                       6 |                        0 |
| Label        |   37 |                       4 |                        0 |

The six cutoffs are all in `Mini`, and neither of the other two test items has them: where it
drops the decimal, at ten, and where `us` and `ms` start.

It found no bug: a longer run, with 400,000 random durations as well, compared 17.6 million
outputs, and all were exact.

## What to do

- Add the test below as `tests/exact.rs`. It takes 0.04 s, and passes on 1.85 and under CI's
  clippy and rustfmt.
- Keep the tests with literal strings: they're what would notice a wrong length or label
  copied into both `src/` and this test.
- Then take the item on `Mini`'s edges off the backlog, as this does it, and cut
  [Test every minimum unit in every style](min-unit-tests.md) down to what's left: the
  README's table, and the tests' names.

```rust
//! Compares every style and minimum unit with the exact value, computed in `u128` nanoseconds.

use core::time::Duration;
use folktime::duration::{Format, Style, Unit};

const S: u128 = 1_000_000_000;
const YEAR: u128 = 31_557_600 * S;

/// Each unit, its length in nanoseconds, its label, and the unit `Detailed` shows after it.
const UNITS: [(Unit, u128, &str, usize); 13] = [
    (Unit::Nanosecond, 1, "ns", 0),
    (Unit::Microsecond, 1_000, "us", 0),
    (Unit::Millisecond, 1_000_000, "ms", 1),
    (Unit::Second, S, "s", 2),
    (Unit::Minute, 60 * S, "m", 3),
    (Unit::Hour, 3_600 * S, "h", 4),
    (Unit::Day, 86_400 * S, "d", 5),
    (Unit::Week, 604_800 * S, "w", 6),
    (Unit::Month, YEAR / 12, "mo", 6),
    (Unit::Year, YEAR, "y", 8),
    (Unit::KiloYear, 1_000 * YEAR, "ky", 9),
    (Unit::MegaYear, 1_000_000 * YEAR, "My", 10),
    (Unit::GigaYear, 1_000_000_000 * YEAR, "Gy", 11),
];

fn exact(ns: u128, style: Style, floor: usize) -> String {
    // Zero has no leading unit: with no floor, it's shown in seconds.
    let unit = match UNITS.iter().rposition(|u| ns >= u.1) {
        None if floor == 0 => 3,
        i => i.unwrap_or(0).max(floor),
    };
    let (_, len, label, next) = UNITS[unit];
    let whole = ns / len;
    let tenths = ns % len * 10 / len;
    let hundredths = ns % len * 100 / len;
    match style {
        _ if unit == 0 => format!("{whole}{label}"),
        Style::Mini if whole < 10 => format!("{whole}.{tenths}{label}"),
        Style::Compact if whole < 10 => format!("{whole}.{hundredths:02}{label}"),
        Style::Compact if whole < 100 => format!("{whole}.{tenths}{label}"),
        Style::Detailed => format!(
            "{whole}{label} {}{}",
            ns % len / UNITS[next].1,
            UNITS[next].2
        ),
        _ => format!("{whole}{label}"),
    }
}

#[test]
fn every_style_and_minimum_unit_is_exact() {
    let max = u128::from(u64::MAX) * S + S - 1;
    let mut durations = vec![0, max];
    for (_, len, ..) in UNITS {
        // Around each unit's edge, where the decimals change, and where they stop.
        for hundredths in [
            1, 10, 99, 100, 101, 110, 199, 900, 999, 1_000, 1_010, 1_100, 9_990, 10_000, 10_100,
        ] {
            let edge = len * hundredths / 100;
            for by in [0, 1, S] {
                durations.extend([edge.saturating_sub(by), (edge + by).min(max)]);
            }
        }
    }
    for ns in durations {
        let d = Duration::new((ns / S).try_into().unwrap(), (ns % S).try_into().unwrap());
        for style in [Style::Mini, Style::Compact, Style::Whole, Style::Detailed] {
            for (floor, (unit, ..)) in UNITS.into_iter().enumerate() {
                let shown = Format::new()
                    .with_style(style)
                    .with_min_unit(unit)
                    .duration(d);
                assert_eq!(
                    shown.to_string(),
                    exact(ns, style, floor),
                    "{d:?}, {style:?}, {unit:?}"
                );
            }
        }
    }
}
```
