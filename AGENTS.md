# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

For contribution conventions — commit-message format, atomic commits, code layout, and
more — follow the guidelines in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Project Overview

ordered-stream provides streams whose items carry an ordering, such as a timestamp or a sequence
number, and a way to join such streams into one that yields their items in that order. A stream of
the crate can tell, when polled, that it will produce no item ordered before a given point
(`PollResult::NoneBefore`), so a joined stream can yield an item without waiting for each of its
other sources to produce one, as a join of plain streams has to.

zbus is its main user: its message, signal and owner-change streams are ordered streams, which it
joins, and its pending method calls are ordered futures. zbus re-exports the crate, so its API is
part of zbus's.

The crate was written by Daniel De Graaf, and moved to the z-galaxy organization, with its history,
in December 2026. It is a single crate at the repository root — not a workspace. It depends on
futures-core, for `Stream`, and on pin-project-lite. The crate is `#![no_std]` and needs neither
std nor alloc: it takes futures-core without its default features, and CI builds it for a target
that has no std, so take any new dependency without the features that need std.

## Architecture Overview

```
src/
├── lib.rs      # OrderedStream, FusedOrderedStream and OrderedFuture, the traits of the crate;
│               # PollResult, what a poll of an ordered stream gives; MaybeBorrowed. The README
│               # is the crate docs
├── adapters.rs # OrderedStreamExt and its adapters (Map, Filter, Then, Peekable and the like),
│               # and the conversions from streams and futures (FromStream, FromSortedStream,
│               # FromFuture) and into streams (IntoStream, IntoTupleStream)
├── join.rs     # join and Join: two ordered streams joined into one
└── multi.rs    # JoinMultiple and JoinMultiplePin: a collection of ordered streams joined into one
```

`join.rs` and `multi.rs` keep their unit tests in a `test` module at their bottom.

## Development Guidelines

- **MSRV**: 1.85.
- **Commit emoji**: copy the emoji that starts a commit message byte for byte from gimoji's
  [`emojis.json`](https://raw.githubusercontent.com/zeenix/gimoji/refs/heads/main/emojis.json)
  rather than typing it: some end with an invisible variation selector (U+FE0F), and commitlint
  fails CI where the summary line doesn't start with one of them, byte for byte.
- **Changelog**: `CHANGELOG.md` is managed by [release-plz] — do **not** hand-edit it. Write a
  good commit message and release-plz will generate the entry at release time.
- **Changelog-skip trailer**: end a commit message with a `Changelog: skip` git trailer to keep it
  out of the user-facing changelog (use for AI-workflow artifacts such as design docs and
  implementation plans).
- **Line length**: 100 chars, in code and docs alike.
- **API stability**: every zbus since 3.10 depends on ordered-stream 0.2, so a change that breaks
  its API (💥) makes the next release 0.3.0, which zbus has to move to. CI checks the API against
  the latest release with cargo-semver-checks.

[release-plz]: https://release-plz.ieni.dev/
