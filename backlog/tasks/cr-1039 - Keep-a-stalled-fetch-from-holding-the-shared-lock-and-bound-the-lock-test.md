---
id: CR-1039
title: 'Keep a stalled fetch from holding the shared lock, and bound the lock test'
status: To Do
assignee: []
created_date: '2026-12-20 23:15'
labels: []
dependencies:
  - CR-1036
type: fix
project: plcc-ng-devcontainer
ordinal: 31000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
This repo's bin/install/shared-clones.bash and its lock test are copies of plcc-ng's, made in CR-1030. They have the same two defects that plcc-ng's fix (CR-1036) corrects: a fetch that stalls holds the shared lock, blocking tracker pushes in every container and delaying the SSH socket's removal, and the lock test can hang instead of failing. Port that fix.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 bin/install/shared-clones.bash is byte-identical to plcc-ng's after its fix
- [ ] #2 This repo has a test showing that a fetch that hangs gives up, releases the lock, and lets the script exit 0
- [ ] #3 The lock test fails, rather than hangs, when its background holder never takes the lock
<!-- AC:END -->
