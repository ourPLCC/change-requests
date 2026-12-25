---
id: CR-1056
title: An unknown hook name is silently accepted
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-25 15:45'
updated_date: '2026-12-25 16:36'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-25-reject-misplaced-hooks-design.md
type: fix
project: plcc-ng
ordinal: 47000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A spec author who misspells a hook name gets no error. The build exits 0 and the code goes somewhere the author did not ask for, so the mistake surfaces later, if at all, as a confusing runtime error.

Reproduced on v2.0.12 with a Python spec whose grammar defines `Prog`:

| Locator | Result |
| --- | --- |
| `Prog:imprt` | exit 0; the block is placed in the body of class `Prog`, as if it were `Prog:body` |
| `Helper:imprt` | exit 0; the block becomes a separate file, `Helper.py`, as if it were plain `Helper` |

`_compute_kind` in [build_model.py](../../../plcc-ng/src/plcc/model/build_model.py) recognises only `top`, `import`, `class` and `init`; any other name falls through to `body` or `file`. That includes `body` itself, which works only by falling through, so a fix must keep accepting it. A name with a capital letter, such as `Prog:Import`, is already rejected by [validation.py](../../../plcc-ng/src/plcc/spec/semantics/validation.py) as an invalid class name.

This should land before any new hook names are added (CR-197). Otherwise a spec that uses a new name, such as `Prog:before`, builds cleanly on an older plcc-ng with the code in the wrong place.

Specs that contain an unknown hook name build today and will start failing.

Related: CR-197 (hook vocabulary), where this was first noted, and CR-1055 (hooks whose target class cannot take them).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 plcc-make rejects a locator whose hook name is not top, import, class, init, body or file with an error that shows the offending line, and exits nonzero, for classes in the grammar and for other names
- [x] #2 Specs that use only known hook names, including ':body', ':file' on a name not in the grammar, and locators with no hook name, generate the same output as before
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
The semantic validator now rejects a hook name other than top, import, class, init, body or file, so plcc-make shows the offending line, lists the valid names and exits 1. ':file' is accepted because the language guides document it. Merged in https://github.com/ourPLCC/plcc-ng/pull/359 and tagged v2.0.13. Verified by new validator unit tests, a plcc-make command test covering a grammar class and another name, a byte-identical comparison of all four emitters' output with v2.0.12 on sample specs using the known hooks, and passing CI.
<!-- SECTION:FINAL_SUMMARY:END -->
