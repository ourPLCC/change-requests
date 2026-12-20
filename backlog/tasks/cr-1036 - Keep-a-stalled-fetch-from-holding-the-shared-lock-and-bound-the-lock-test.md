---
id: CR-1036
title: 'Keep a stalled fetch from holding the shared lock, and bound the lock test'
status: To Do
assignee: []
created_date: '2026-12-20 23:15'
labels: []
dependencies: []
type: fix
project: plcc-ng
ordinal: 28000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
bin/install/shared-clones.bash fetches dev while holding the lock on the ourplcc-dev volume, which dev's bin/push.bash also takes. On a network that stalls without disconnecting, the fetch can hang for minutes. Meanwhile, bin/push.bash fails in every ourPLCC container on the machine, and postStartCommand doesn't finish, which delays the postAttachCommand that removes the forwarded SSH socket. Separately, the lock test in tests/bats/commands/shared-clones.bats waits for its background lock holder in a loop that never gives up, so a broken lock hangs the test instead of failing it. languages-ng, plcc-ng-demo and plcc-ng-devcontainer copied both; their own CRs port this fix.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 When the fetch of dev makes no progress, shared-clones.bash gives up within a bounded time, releases the lock, warns that dev may be out of date, and exits 0, as it does for any other failed fetch
- [ ] #2 A test shows criterion 1 with a fetch that hangs
- [ ] #3 The lock test fails, rather than hangs, when its background holder never takes the lock
<!-- AC:END -->
