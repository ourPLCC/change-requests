---
id: CR-1040
title: Stop the devcontainer from installing HLS and Stack
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-12-21 15:47'
updated_date: '2026-12-21 17:16'
labels: []
dependencies: []
type: chore
project: plcc-ng
ordinal: 32000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The devcontainer's postStartCommand sets BOOTSTRAP_HASKELL_INSTALL_HLS=0 and BOOTSTRAP_HASKELL_INSTALL_STACK=0 to skip both. The ghcup installer treats any non-empty HLS value as yes, and has no INSTALL_STACK setting. So every new or rebuilt container downloads and unpacks both. HLS alone takes 2.5 GB, which is slow on a poor connection and helps fill Docker's disk. plcc-ng uses neither.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 In a newly built container, ghc and cabal are installed, and haskell-language-server and stack are not
- [x] #2 The Haskell roundtrip test (bin/test/e2e_haskell_roundtrip.bash) passes in that container
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Discovered: test_emit_generated_main_exits_130_on_sigint (src/plcc/lang/ext/python/emit_test.py) is timing-sensitive. It sleeps 0.1 s before sending SIGINT, and exited 1 instead of 130 once when all test tiers ran at the same time; it passed 5 of 5 runs alone.

Triage: the flaky SIGINT test is now CR-1042.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Changed the devcontainer's postStartCommand to leave BOOTSTRAP_HASKELL_INSTALL_HLS unset and set BOOTSTRAP_HASKELL_INSTALL_NO_STACK=1 (plcc-ng PR #345). Verified in a container rebuilt from the branch on 2026-12-21: ~/.ghcup/bin has ghc 9.10.3 and cabal 3.16.1.0 and no haskell-language-server or stack, and bin/test/e2e_haskell_roundtrip.bash passes. Existing containers keep both until rebuilt.
<!-- SECTION:FINAL_SUMMARY:END -->
