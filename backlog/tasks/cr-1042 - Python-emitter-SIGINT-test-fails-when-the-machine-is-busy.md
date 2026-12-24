---
id: CR-1042
title: Python emitter SIGINT test fails when the machine is busy
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-21 17:16'
updated_date: '2026-12-24 16:23'
labels: []
dependencies: []
type: test
project: plcc-ng
ordinal: 34000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
test_emit_generated_main_exits_130_on_sigint (src/plcc/lang/ext/python/emit_test.py) starts the generated main.py, sleeps a fixed 0.1 s, and sends SIGINT. On a busy machine the program may not have reached its stdin loop by then, so it exits 1 instead of 130 and the test fails with nothing wrong in the code. Seen once on 2026-12-21, when all the test tiers ran at the same time; it passed 5 of 5 runs alone. A false failure costs a rerun and makes real failures easier to dismiss.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The test sends SIGINT only once the generated program is known to be ready for it, not after a fixed delay
- [x] #2 The test passes in 20 consecutive runs while the other functional tiers run at the same time
- [x] #3 The test still fails if the generated program does not exit 130 on SIGINT
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Changed the Python emitter SIGINT test to send one line of input and wait for its result before interrupting the program, instead of sleeping 0.1 s (plcc-ng PR #352). Verified by 20 consecutive passes while other functional tiers ran at the same time (all five through run 15, at least three through run 20); by the test failing (1 == 130) when the template was temporarily changed to exit 1 on SIGINT; and by all PR checks passing.
<!-- SECTION:FINAL_SUMMARY:END -->
