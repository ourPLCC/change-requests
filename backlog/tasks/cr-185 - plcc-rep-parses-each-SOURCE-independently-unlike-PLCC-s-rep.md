---
id: CR-185
title: 'plcc-rep parses each SOURCE independently, unlike PLCC''s `rep`'
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-08-11'
updated_date: '2026-12-24 17:55'
labels: []
dependencies: []
type: docs
project: plcc-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`plcc-rep` parses each `SOURCE` argument as an independent token stream.
Old PLCC's `rep` joined its file arguments into a single stream, so a
program split across two files parsed as one program. Under plcc-ng the
same invocation fails.

This is not a defect — per-source parsing is the design issue
CR-8 settled on ("Each source
is parsed independently, producing one or more trees per source"), and
[`SourceRunner.run`](../../../plcc-ng/src/plcc/cmd/source_runner.py) implements it
uniformly for `plcc-scan`, `plcc-parse`, and `plcc-rep`. But it is an
undocumented breaking change: [docs/migration.md](../../../plcc-ng/docs/migration.md)'s
command table maps `rep [-t] [-n] [file...]` → `plcc-rep [file...]` with an
empty notes column, which reads as "same behavior, new name."

Splitting one program across files is a real course-material pattern — an
exercise that hands students a partial program in one file and the
remainder in another — so this silently changes what an existing
demonstration does, and does it with a parse error rather than a diagnosis.

### Steps to Reproduce

1. With a spec for a simple expression language, put `+(3` in `p1` and
   `,4)` in `p2`:

   ```
   $ plcc-rep p1 p2
   plcc-parser-table: -:1:3: error: expected 'RPAREN', got end of file
   plcc-parser-table: -:1:1: error: unexpected 'COMMA', no production for 'Program'
   ```

2. Concatenating first works as expected:

   ```
   $ cat p1 p2 | plcc-rep
   7
   ```

### Notes

The minimum fix is documentation: add a **Breaking behavior changes** entry
and fill in the `rep` row's notes column in
[docs/migration.md](../../../plcc-ng/docs/migration.md), stating that each `SOURCE` is
its own token stream and that `cat f1 f2 | plcc-rep` reproduces the old
behavior. Issue
CR-159 is the
precedent for that shape.

Worth deciding at the same time whether the divergence is wanted at all for
`plcc-rep` specifically. `plcc-scan` and `plcc-parse` have a clear reason to
keep sources separate — their output is per-source records carrying a
`source` field. `plcc-rep`'s output is the *program's* result, where "these
files are one program" is at least as plausible a reading as "these files
are separate programs." If joining is the wanted behavior, it is a `feat` on
top of this docs entry, not a replacement for it: the divergence has already
shipped and still needs a migration-guide note.

Found while migrating a set of course languages to plcc-ng, where the
affected example is a two-file program built exactly this way.

Migrated from plcc-ng #185.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 docs/migration.md has a Breaking behavior changes entry saying each SOURCE is parsed separately, with cat f1 f2 | plcc-rep as the way to get the old behavior
- [x] #2 The rep row of the migration command table notes the change
- [x] #3 The plcc-scan, plcc-parse, and plcc-rep pages say each SOURCE is handled separately
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Decided with Stoney 2026-12-24: document the difference; plcc-rep keeps parsing each SOURCE separately. Done in one PR with CR-1052.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Documented that plcc-ng handles each source file separately, unlike PLCC's rep: a breaking-change entry and a rep row note in docs/migration.md, and a line on the plcc-scan, plcc-parse, and plcc-rep pages. No behavior change. Merged in https://github.com/ourPLCC/plcc-ng/pull/354. Verified by running the two-file example through plcc-rep, the documentation example tests, and reading the merged pages on main.
<!-- SECTION:FINAL_SUMMARY:END -->
