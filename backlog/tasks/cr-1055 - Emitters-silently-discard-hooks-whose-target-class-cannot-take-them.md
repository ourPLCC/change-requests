---
id: CR-1055
title: Emitters silently discard hooks whose target class cannot take them
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 21:15'
updated_date: '2026-12-25 16:36'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-25-reject-misplaced-hooks-design.md
type: fix
project: plcc-ng
ordinal: 46000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A spec author who writes a hook on a class that cannot take it gets no error: the emitter drops the block and exits 0, and the author is left to work out why their code has no effect.

Confirmed by running the emitters on a model with these fragments:

| Hook | Silently dropped by |
| --- | --- |
| `:init` on an abstract class | Java, JavaScript |
| `:top`, `:import` or `:init` on a class that is not in the grammar, such as a misspelled name | Java, JavaScript, Python |

Haskell already rejects a hook on a name that is not one of its modules, in [validate.py](../../../plcc-ng/src/plcc/lang/ext/haskell/validate.py). Python renders `:init` on an abstract class, so it is not affected by the first case. An unmodified block on an unknown class name is a separate file, and is meant to work.

Specs that contain one of these ignored blocks build today and will start failing.

Found while working on CR-1054, which covers hooks that a language does not support on any class. Related: CR-197 (hook vocabulary).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 plcc-java-emit and plcc-javascript-emit reject an ':init' fragment on an abstract class with an error naming the class and the hook, and exit nonzero
- [x] #2 plcc-java-emit, plcc-javascript-emit and plcc-python-emit reject a hook on a class that is not in the grammar with an error naming the class and the hook, and exit nonzero
- [x] #3 Specs without such hooks, including ones with standalone files, generate the same output as before
- [x] #4 Every emitter rejects a ':file' fragment on a class that is in the grammar with an error naming the class and the hook, and exits nonzero
- [x] #5 The language guides say which hooks are errors on which classes
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
The Java, JavaScript and Python emitters now reject a hook on a name that is not in the grammar, Java and JavaScript reject ':init' on an abstract class, and all four emitters reject ':file' on a grammar class. Each offending block is reported by class and hook, nothing is written, and the exit status is 1. The language guides say which hooks are errors. Merged in https://github.com/ourPLCC/plcc-ng/pull/359 and tagged v2.0.13. Verified by new unit tests for the shared check, the model builder and each emitter, a byte-identical comparison of all four emitters' output with v2.0.12 on sample specs that include standalone files, and passing CI, including the Java corpus, Haskell roundtrip and packaging tests.
<!-- SECTION:FINAL_SUMMARY:END -->
