---
id: CR-1004
title: Move dev's workflows off the deprecated Node.js 20 runtime
status: Done
assignee:
  - '@StoneyJackson'
created_date: '2026-10-09 11:39'
updated_date: '2026-12-24 19:23'
labels: []
dependencies: []
type: chore
project: dev
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
GitHub Actions annotates every run of the `check` workflow ([check.yml](../../../dev/.github/workflows/check.yml)) and the `decisions` workflow ([decisions.yml](../../../dev/.github/workflows/decisions.yml)) with a warning: actions they use target Node.js 20, which is deprecated, and are being forced onto a newer runtime. `check` also pins `node-version: "20"` for installing the `backlog` CLI. Once Node.js 20 support is removed, CI could break or silently run on an untested runtime, and the ourPLCC Decisions project could stop being updated.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 In both workflows, `actions/checkout`, `actions/setup-python`, and `actions/setup-node` are on releases that run on a supported Node.js runtime
- [x] #2 In `check`, `setup-node` installs a supported Node.js LTS, and the version pinned in `.backlog-version` still installs and passes `backlog doctor` on it
- [x] #3 The `check` and `decisions` workflows each pass on main with no Node.js deprecation annotation
- [x] #4 `decisions` gets its App token with `client-id` instead of the deprecated `app-id`, and a run on main succeeds with no `app-id` deprecation warning
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
The client-id switch needs the ourPLCC Decisions bot App's client ID, probably as a new org secret available only to dev; the maintainer must add it before the change merges. Once a run on main succeeds, the DECISIONS_APP_ID secret can be deleted.

Outcome: the client ID is an org variable, DECISIONS_APP_CLIENT_ID, not a secret, since a client ID is not confidential. The maintainer deletes the unused DECISIONS_APP_ID secret by hand.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Moved checkout, setup-python, and setup-node to v7 (Node.js 24 runtime), check's Node.js to 26 LTS, and decisions to client-id, in ourPLCC/dev#23. Verified by check run 51652069037 and decisions run 51652120185 on main: both passed with no Node.js or app-id deprecation warnings, and backlog doctor passed on Node.js 26.
<!-- SECTION:FINAL_SUMMARY:END -->
