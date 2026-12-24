---
id: CR-1050
title: Align the option descriptions in command help
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 18:36'
labels: []
dependencies: []
references:
  - 'https://github.com/ourPLCC/plcc-ng/issues/318'
  - ../../../plcc-ng/dev-docs/specs/2026-12-24-command-help-text-design.md
  - 'https://github.com/ourPLCC/plcc-ng/pull/355'
type: fix
project: plcc-ng
ordinal: 41000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
In `plcc-scan --help`, option descriptions start in different columns, which makes the text harder to read. `plcc-parse` has the same mismatch, and so do most of the lower-level commands: each writes its own options at one column, while the shared diagnostics options in [verbose.py](../../../plcc-ng/src/plcc/verbose.py) and spec option in [spec.py](../../../plcc-ng/src/plcc/cmd/spec.py) use another.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 In the --help output of every installed plcc-* command, all option descriptions start in the same column
- [x] #2 A test checks this for every command, so a new option cannot bring the mismatch back
- [x] #3 Help text copied into docs/ matches the new output
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Every option description in every command's --help starts in column 28, checked over all installed commands by src/plcc/help_text_test.py. No docs page copies the option text (they use tables); the usage lines they do copy match, checked by tests/docs/usage_line_test.py. Merged in https://github.com/ourPLCC/plcc-ng/pull/355, released in v2.0.9. Verified by running those tests on main.
<!-- SECTION:FINAL_SUMMARY:END -->
