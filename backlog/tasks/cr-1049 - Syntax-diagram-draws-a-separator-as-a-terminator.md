---
id: CR-1049
title: Syntax diagram draws a **= separator as a terminator
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 19:03'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/326'
  - >-
    ../../../plcc-ng/dev-docs/specs/2026-12-24-syntax-diagram-separator-design.md
type: fix
project: plcc-ng
ordinal: 40000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
For `<List> **= <NUM> +COMMA`, the syntax diagram shows a COMMA after every NUM, including the last. The language accepts `1,2,3`, but the diagram says `1,2,3,`, so it teaches the wrong grammar.

`_render_repeating` in [emit.py](../../../plcc-ng/src/plcc/diagram/syntax_diagram/plantuml/emit.py) emits `{ NUM, COMMA }`. The test `test_repeating_rule_with_separator` in [emit_test.py](../../../plcc-ng/src/plcc/diagram/syntax_diagram/plantuml/emit_test.py) expects that wrong output, so it must change too.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The diagram for a **= rule with a separator accepts zero items, one item, and several items with the separator only between them
- [x] #2 The diagram for a **= rule without a separator is unchanged
- [x] #3 A **= rule with a separator that shares its nonterminal with an empty or another alternative still produces a correct diagram
- [x] #4 PlantUML renders the example from the issue without a syntax error
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Changed the PlantUML syntax-diagram emitter to render a **= rule with a separator as [ item, { SEP, item } ], so the separator appears only between items. Verified by unit tests for the separated, multi-symbol, no-separator, and shared-nonterminal cases, a command test running the grammar from the issue, passing CI on https://github.com/ourPLCC/plcc-ng/pull/356 (merged 2026-12-24), and rendering the issue's example on plantuml.com without a syntax error.
<!-- SECTION:FINAL_SUMMARY:END -->
