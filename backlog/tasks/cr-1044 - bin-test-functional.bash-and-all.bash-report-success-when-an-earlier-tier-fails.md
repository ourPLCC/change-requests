---
id: CR-1044
title: >-
  bin/test/functional.bash and all.bash report success when an earlier tier
  fails
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-22 11:50'
updated_date: '2026-12-23 18:31'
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
- [x] #1 bin/test/functional.bash exits nonzero when any tier fails, whichever tier it is
- [x] #2 bin/test/all.bash exits nonzero when any script it runs fails
- [x] #3 A cached replay of a run with a failed tier also exits nonzero
- [x] #4 A test in the commands tier shows a failing first tier making the runner exit nonzero
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Fixed in plcc-ng PR #350 (merge b303f25c). run_cached in bin/test/_cache.bash ran each runner's command on the left of `||`, where bash ignores `set -e`, so functional.bash and all.bash went past a failed tier and cached the last tier's status. It now runs the command with `set -e` in a subshell of its own on every path, and reads the status from PIPESTATUS.

Evidence: tests/bats/commands/cache.bats shows a command whose middle step fails stops there and fails the run, on a cache miss, a cached replay (AC #3), with PLCC_NO_TEST_CACHE=1, and without git. tests/bats/commands/test-runners.bats runs the real functional.bash (AC #1, #4) and all.bash (AC #2) with a failing first stand-in and shows each exits nonzero and runs nothing after it. All CI checks passed on the PR.

Side effect: on a cached run, every runner now stops at its first failure (e.g. docs.bash skips its bats half after the identity check fails), matching how they already ran uncached and in CI.
<!-- SECTION:FINAL_SUMMARY:END -->
