---
id: CR-1044
title: >-
  bin/test/functional.bash and all.bash report success when an earlier tier
  fails
status: In Progress
assignee:
  - '@StoneyJackson'
created_date: '2026-12-22 11:50'
updated_date: '2026-12-23 18:05'
labels: []
dependencies: []
type: fix
project: plcc-ng
ordinal: 36000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
CONTRIBUTING.md tells contributors to run bin/test/functional.bash before pushing, and bin/test/all.bash for the full local check. Both can report success when a tier has failed.

Each runs its tiers inside a function it passes to run_cached, which calls that function as `"$@" 2>&1 | tee "${cache_file}" || exit_code=...` ([_cache.bash](../../../plcc-ng/bin/test/_cache.bash)). Bash ignores `set -e` inside a command on the left of `||`, so when a tier fails, the function goes on to the next tier, and its exit status is that of the last tier alone. A failure in units, commands, integration, or e2e is hidden whenever docs.bash passes; in all.bash, a failure in functional.bash or the Haskell roundtrip is hidden whenever packaging.bash passes.

Seen on 2026-12-22: functional.bash exited 0 after the units tier reported "1 failed, 1290 passed".

CI is not affected: .github/workflows/ci.yml runs each tier script separately. The cache is affected too: run_cached stores the wrong exit status, so a cached replay also reports success.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 bin/test/functional.bash exits nonzero when any tier fails, whichever tier it is
- [ ] #2 bin/test/all.bash exits nonzero when any script it runs fails
- [ ] #3 A cached replay of a run with a failed tier also exits nonzero
- [ ] #4 A test in the commands tier shows a failing first tier making the runner exit nonzero
<!-- AC:END -->
