---
id: CR-1053
title: plcc-rep --help says files are evaluated before entering interactive mode
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-24 17:48'
updated_date: '2026-12-24 18:27'
labels: []
dependencies: []
references:
  - ../../../plcc-ng/dev-docs/specs/2026-12-24-command-help-text-design.md
  - 'https://github.com/ourPLCC/plcc-ng/pull/355'
type: fix
project: plcc-ng
ordinal: 44000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The SOURCE line in `plcc-rep --help` (src/plcc/cmd/rep.py) says "Source files to evaluate before entering interactive mode." That is not what happens: given files, `plcc-rep` evaluates them and exits. It is interactive only when no SOURCE is given, or SOURCE is `-`, and stdin is a terminal. The docs page docs/cli/commands/plcc-rep.md already describes this correctly, so the help text misleads and disagrees with it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The SOURCE description in plcc-rep --help says files are evaluated and does not say interactive mode follows
- [ ] #2 The help text says how to enter interactive mode, consistently with docs/cli/commands/plcc-rep.md
<!-- AC:END -->
