---
id: CR-541
title: >-
  OBJ Java spec carries 26 redundant :import blocks; head-of-file block order
  diverges
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-08-12'
updated_date: '2026-12-24 22:13'
labels: []
dependencies: []
references:
  - >-
    ../../../languages-ng/dev-docs/specs/2026-12-24-obj-spec-readability-design.md
type: refactor
project: languages-ng
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
### Summary

26 `:import` blocks across OBJ's Java prims contain only `import
runtime.LanguageError;`, which plcc-ng auto-injects into grammar-derived
classes — verified deletable in a scratch tree with identical output, 1,407
bytes lighter. Separately, OBJ's Python and Java specs open with
`Program`/`Eval`/`Define` rather than the free-standing value classes that
SET, TYPE1, REF, and OBJ's own JavaScript spec open with. Zero behavioral
impact; matters for reading the six predecessor specs side by side.

### Description

Two zero-behavior-impact cleanups in `src/OBJ/java/spec.plcc`, found
during the final whole-branch review and filed together since both are
about that file's readability rather than its correctness.

**26 redundant `:import` blocks.** Every prim from `AddPrim:import`
(`java:1275`) through `AppendPrim:import` (`:1717`), plus
`ErrorExp:import` (`:1145`) and `PerrorExp:import` (`:1162`), contains
only `import runtime.LanguageError;` — which plcc-ng auto-injects into
grammar-derived Java classes, making the explicit block redundant.
`src/SET/java/spec.plcc` uses `LanguageError` 13 times with zero such
blocks, confirming the auto-injection covers this case. The reviewer
verified deletion is safe by stripping all 26 in a scratch tree and
re-running a probe covering the object system, an arity error, `error`,
`perror`, `reverse`, and `puts`: identical output, 1,407 bytes lighter.
This also brings OBJ's Java spec in line with its own JavaScript spec,
which correctly omits the equivalent blocks per R9.

**The `import runtime.LanguageError;` lines inside free-standing class
bodies (`Val`, `ProcVal`, `ListNode`, `Reserved`) are required and must
stay** — auto-injection only covers grammar-derived classes, not
these.

**Head-of-file block order diverges from six predecessors.** OBJ's
Python and Java specs open with `Program`/`Eval`/`Define` and put `Val`
after (`python:53`, `java:69`); SET, TYPE1, and REF all open with the
free-standing value classes, and OBJ's own JavaScript spec follows that
convention (`Val` at `:7`). Java is additionally inconsistent with
itself: `Program:import` follows `Program` (`:19`) while `Eval:import`
precedes `Eval` (`:25`). Zero behavioral impact; matters only because
these spec files are meant to be read side by side with their six
predecessors.

### Notes

Found during the final whole-branch review of the OBJ migration
(issue CR-535). Both fixes are mechanical (deletion / reordering) and
carry no risk to generated output — verify with the seven-case
three-target cross-check described in that review rather than a full
`bin/test.bash` run.

Migrated from languages-ng #041.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 src/OBJ/java/spec.plcc has no :import block containing only import runtime.LanguageError;
- [x] #2 OBJ's Java and Python specs place Program/Eval/Define after the free-standing value classes, as the JavaScript spec does
- [x] #3 In src/OBJ/java/spec.plcc every :import block precedes the other blocks of its class
- [x] #4 Generated Python source is unchanged, and generated Java source differs only by 26 removed duplicate LanguageError imports
- [x] #5 The full test suite passes
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Deleted 26 redundant LanguageError :import blocks from OBJ's Java spec, moved Program/Eval/Define after the free-standing value classes in the Java and Python specs, and put every Java :import block before its class. Verified by comparing generated source (Python identical; Java differs only by the 26 duplicate imports), all 217 tests passing locally, and green CI on https://github.com/ourPLCC/languages-ng/pull/30 (merged as 73539e1).
<!-- SECTION:FINAL_SUMMARY:END -->
