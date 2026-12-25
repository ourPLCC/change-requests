---
id: CR-1054
title: JavaScript and Haskell silently discard hooks they do not support
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 21:08'
updated_date: '2026-12-25 15:40'
labels: []
dependencies: []
references:
  - >-
    ../../../plcc-ng/dev-docs/specs/2026-12-24-reject-unsupported-hooks-design.md
type: fix
project: plcc-ng
ordinal: 45000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A spec author who writes a hook the target language does not support gets no error: the block is accepted, carried into model.json, and dropped, and the emitter exits 0. The author is left to work out why their code has no effect.

Confirmed by running the emitters on a model with these fragments:

| Target | Silently dropped |
| --- | --- |
| JavaScript | `:class` |
| Haskell | `:class`, `:init` |

These languages have nowhere to put those hooks (the JavaScript guide says it has no `class` hook), so the fix is to report an error, not to render them. Haskell already validates fragments in [validate.py](../../../plcc-ng/src/plcc/lang/ext/haskell/validate.py), but does not reject these kinds; [javascript/emit.py](../../../plcc-ng/src/plcc/lang/ext/javascript/emit.py) never selects `class` fragments.

Specs that contain one of these ignored blocks build today and will start failing.

Found while working on CR-196, which fixed the same silent discard for Java's `top`. Related: CR-197 (hook vocabulary).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 plcc-javascript-emit rejects a ':class' fragment with an error naming the class and the hook, and exits nonzero
- [x] #2 plcc-haskell-emit rejects ':class' and ':init' fragments with an error naming the class and the hook, and exits nonzero
- [x] #3 Specs that do not use those hooks generate the same output as before
- [x] #4 The JavaScript and Haskell guides say that using an unsupported hook is an error
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
plcc-javascript-emit now rejects ':class' fragments, and plcc-haskell-emit rejects ':class' and ':init', instead of dropping them: each offending block is reported by class and hook, nothing is written, and the exit status is 1. The JavaScript and Haskell guides say that using such a hook is an error. Merged in https://github.com/ourPLCC/plcc-ng/pull/358 and tagged v2.0.12. Verified by new unit tests for the shared check and both emitters, a byte-identical comparison of both emitters' output with main on sample models without these hooks, and passing CI, including the Haskell roundtrip and packaging tests. Hooks dropped because of the class they target are CR-1055.
<!-- SECTION:FINAL_SUMMARY:END -->
