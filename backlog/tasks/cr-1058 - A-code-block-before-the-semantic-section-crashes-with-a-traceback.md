---
id: CR-1058
title: A code block before the semantic section crashes with a traceback
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-25 16:55'
updated_date: '2026-12-26 19:57'
labels: []
dependencies: []
references:
  - >-
    https://github.com/ourPLCC/plcc-ng/blob/main/dev-docs/specs/2026-12-26-reject-misplaced-code-blocks-design.md
type: fix
project: plcc-ng
ordinal: 49000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
A spec author who puts a `%%%` code block in the lexical or syntactic section, for example by leaving out a `%` divider, gets a Python traceback ending in `AttributeError: 'Block' object has no attribute 'string'` instead of an error that points at the mistake.

Reproduced on v2.0.13 with a block at the start of the file, after a token rule, and after a syntactic rule. Both section parsers assume every item is a line of text: `_isBlankOrComment` in [Parser.py](../../../plcc-ng/src/plcc/spec/lexical/Parser.py) and `isSyntacticRule` in [parse_syntactic_spec.py](../../../plcc-ng/src/plcc/spec/syntax/parse_syntactic_spec.py).

Found by running plcc-make on a file in languages-ng that is only meant to be included in other specs.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 plcc-make reports a code block in the lexical section with an error that gives the file and line where the block starts, without a traceback, and exits nonzero
- [ ] #2 plcc-make does the same for a code block in the syntactic section
- [ ] #3 The error says that code blocks belong in the semantic section
- [ ] #4 Specs with code blocks only in the semantic section generate the same output as before
- [ ] #5 A code block that is the first item of the syntactic section is reported the same way instead of being silently dropped
- [ ] #6 The unclosed-block error gives the file and line where the block starts
<!-- AC:END -->
