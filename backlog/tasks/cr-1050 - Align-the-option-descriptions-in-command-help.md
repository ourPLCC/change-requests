---
id: CR-1050
title: Align the option descriptions in command help
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:06'
updated_date: '2026-12-24 18:27'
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
- [ ] #1 In the --help output of every installed plcc-* command, all option descriptions start in the same column
- [ ] #2 A test checks this for every command, so a new option cannot bring the mismatch back
- [ ] #3 Help text copied into docs/ matches the new output
<!-- AC:END -->
