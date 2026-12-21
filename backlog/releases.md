[← Backlog](../BACKLOG.md)

# Who releases folktime, and when?

folktime is on crates.io, and typr (`folktime = "0.5"`) and tend depend on it. Nothing says
when a change reaches them. `.github/workflows/release.yml` runs only on a pushed `vX.Y.Z`
tag, so a version ships when someone pushes one by hand, and `CLAUDE.md` doesn't say who. A
session that finishes an item wouldn't know whether to bump the version, write the
CHANGELOG, or publish. The first item where this matters is the rename of `with_min_unit`
in Later, which changes the API. A published version can be yanked, but not taken back.

auburn settled the same question on 27 Nov 2026: releases are up to the agent, and merging a
version bump releases it. That needs `release.yml` to run on pushes to `main` too, as forge's
`callers/rust-release.yml` shows.

## Options

Choose one.

1. **The agent, on a version bump.** As in auburn: `release.yml` also runs on pushes to
   `main` (and takes `workflow_dispatch`), and merging a pull request that bumps
   `Cargo.toml`'s version tags and publishes it. A session bumps the version and the
   CHANGELOG, in a pull request of its own, when its change is worth shipping.
2. **The agent, by tag.** `release.yml` stays as it is. After landing a version bump, the
   session pushes the `vX.Y.Z` tag itself. The same as 1, with one more step to remember.
3. **The owner.** Sessions write their changes under `## [Unreleased]` in CHANGELOG.md and
   stop there. The owner bumps the version and pushes the tag when they want a release.

## Pick

1: it's how auburn works, so the release is the reviewed pull request and not a step after
it. The API-changing rename in Later needs an answer before it lands.
